# Architecture

OVVC is a local-first group chat and voice system. A **commune** is a guild:
a named group with channels, categories, members and policy. Every commune is a
signed append-only event log that each member stores and verifies locally.
There is no required server, no central account and no central message store.
Members find each other with libp2p, sync the log directly, and carry voice and
video over WebRTC or a sealed UDP fallback.

The design goal is that a commune keeps working when no other member is
reachable. Networking is an optimisation for convergence and presence, not a
precondition for reading or writing.

## High-level graph

```mermaid
flowchart TB
  subgraph FE["Frontends — one daemon, many clients"]
    GUI["ovvc-gui<br/>egui desktop"]
    TUI["ovvc-tui<br/>ratatui terminal"]
    CLI["ovvc-cli<br/>headless commands"]
    IRC["ovvc-irc<br/>IRCv3 gateway"]
    REM["ovvc-remote<br/>daemon facade"]
  end

  subgraph DA["ovvc-daemon — one per user and data directory"]
    IPC["ovvc-ipc<br/>Unix socket + postcard<br/>uid-checked"]
    DAEMON["daemon<br/>identity · store · net · call · plugins"]
    CTRL["ovvc-control<br/>signed ephemeral frames<br/>presence · typing · signalling · election"]
    PLUG["ovvc-plugin host<br/>signed manifests · policy · sandbox"]
  end

  subgraph CORE["Core and storage"]
    CORE["ovvc-core<br/>identity · signed events · policy<br/>timeline · Storage trait"]
    STORE["ovvc-store<br/>redb index shards<br/>append-only event logs"]
    ERAS["ovvc-erasure<br/>standalone Reed-Solomon<br/>not wired into the store"]
    CFG["ovvc-config + ovvc-theme<br/>layered TOML · shared palette"]
  end

  subgraph NET["Networking"]
    NET["ovvc-net<br/>libp2p TCP + Noise + Yamux<br/>request-response /ovvc/5"]
    NAT["ovvc-nat<br/>UPnP · PCP · NAT-PMP"]
    RELAY["ovvc-server<br/>optional libp2p relay"]
  end

  subgraph MEDIA["Media"]
    MEDIA["ovvc-media<br/>call state · topology · codecs<br/>jitter · loopback"]
    AUDIO["ovvc-audio<br/>Opus 48 kHz · devices<br/>mesh engine · star mixer"]
    RTC["ovvc-rtc<br/>WebRTC + sealed UDP"]
    CRYPTO["ovvc-crypto<br/>X-Wing KEM · ChaCha20-Poly1305<br/>epochs · replay window"]
  end

  PEERS["Other commune members"]

  GUI --> REM
  TUI --> REM
  CLI --> REM
  IRC --> REM
  REM --> IPC
  IPC --> DAEMON
  DAEMON --> CORE
  DAEMON --> STORE
  DAEMON --> NET
  DAEMON --> CTRL
  DAEMON --> MEDIA
  DAEMON --> PLUG
  CORE --> STORE
  STORE -.-> ERAS
  NET --> NAT
  NET --> RELAY
  NET <--> PEERS
  CTRL --> NET
  MEDIA --> AUDIO
  AUDIO --> CRYPTO
  CRYPTO --> RTC
  RTC <--> PEERS
  CFG -.-> GUI
  CFG -.-> TUI
```

Solid arrows are runtime paths. Dotted arrows are optional or not yet wired:
`ovvc-erasure` is a library only, `ovvc-server` is an optional relay, and
configuration is read by the frontends.

### ASCII fallback

```text
+----------+  +----------+  +----------+  +----------+
| ovvc-gui |  | ovvc-tui |  | ovvc-cli |  | ovvc-irc |
+----+-----+  +----+-----+  +----+-----+  +----+-----+
     \              |              |              /
      +-------------+--------------+-------------+
                    |  ovvc-remote / ovvc-ipc
                    |  Unix socket, postcard, uid-checked
              +-----+------+
              | ovvc-daemon|
              +--+--+--+--++
                 |  |  |  |
     +-----------+  |  |  +------------+
     |              |  |               |
+----+-----+  +-----+--+-----+  +-----+------+
| core +   |  | ovvc-control |  | ovvc-plugin|
| store    |  | presence ... |  | host       |
+----+-----+  +------+-------+  +------------+
     |               |
+----+-----+  +------+-------+       +--------+
| redb +   |  | ovvc-net     |<----->| peers  |
| event    |  | libp2p       |       +--------+
| logs     |  +------+-------+
+----------+         |
              +------+-------+
              | ovvc-server  |
              | optional     |
              +--------------+

mic -> ovvc-audio -> ovvc-crypto -> ovvc-rtc <-> peers
```

## What the graph means

### One daemon owns state

One `ovvc-daemon` per user and data directory owns the identity, the redb store
and every libp2p node. It exposes a Unix domain socket, checks the peer's OS uid,
and is the only process that opens the store. That keeps redb single-writer and
lets the GUI, TUI, CLI and IRC gateway run side by side against one identity.

Frontends never open the event store. They send requests and receive events over
`ovvc-ipc`; `ovvc-remote` gives them a daemon-attached facade with the same
shape as the in-process `ovvc-client` API. The GUI starts a daemon when none is
listening; the CLI and TUI attach to an existing one or start a sibling.

### Events are the durable unit

A guild creation, channel creation, message, reply, edit, delete, reaction,
read marker, join, profile update and DM announcement all use the same signed
event envelope. Each event carries a version, guild and optional channel id,
author id, per-author sequence, Lamport clock, timestamp, the author's previous
event id and a signed body.

The store verifies the signature, supported version, guild/channel relationship,
per-kind structure, size caps, Lamport range, `seq`/`prev` shape, head linkage
and timestamp skew before an event enters the index. Canonical postcard encoding
plus an exact re-encode check stops a non-canonical value claiming an identity.
Version 2 keeps unknown event kinds as `(tag, payload)` so an older peer can
preserve what it does not understand.

### Storage is indexes over canonical logs

The append-only event directories are the canonical record. The redb files are
indexes and can be rebuilt from the logs, except the blob shards, which hold the
attachment bytes and are primary storage.

```text
<data dir>/
  identity.key
  guilds/<guild_hex>/events/      canonical append-only logs
  index.redb                       guild meta + global EVENTS_BY_ID
  shards/<guild_hex>.redb          rebuildable per-commune indexes
  blobs/<nn>.redb                  attachment bytes, 16 buckets, primary
```

Every member still replicates the full event log. `ovvc-erasure` implements
Reed-Solomon shard coding and a Merkle shard manifest, but it is not wired into
the store yet. There is no history split across peers and no erasure-coded
storage in the running system.

### Networking is convergence, not authority

`ovvc-net` builds one libp2p node per connected commune: TCP with Noise and
Yamux, a request-response sync protocol (`/ovvc/5`), mDNS for local discovery,
Kademlia for wider discovery, relay and DCUtR for NAT traversal, and `ovvc-nat`
for explicit UPnP, PCP and NAT-PMP port mapping.

Every inbound `Sync`, `Deliver`, `Control`, `Blob` and `Media` request passes a
membership gate. The author derived from the peer id must be on the guild
roster, or the connection must present a valid `Hello` admission proof. A peer
that is neither is refused. Rate limits are applied per peer, per remote IP and
process-wide; a saturated peer cannot block the queue.

### Control is ephemeral and signed

Presence, typing, call membership, codec negotiation, SDP/ICE exchange, media
key announcements and the master/backup election are latency-sensitive and would
bloat a log every member replicates forever. They travel as signed control
frames instead of events: versioned, bounded, timestamped, nonced, replay-guarded
and rate-limited. Session ids are derived deterministically from the guild or
from the guild and channel.

`ovvc-control` contains no networking. The daemon decides how a frame reaches a
peer; `ovvc-control` decides what it means.

### Media is peer to peer

`ovvc-media` owns transport-free call state, topology, codec profiles, the media
packet, the jitter buffer and the loopback harness. `ovvc-audio` owns Opus and
the device backends, the mesh engine, the star hub mixer and the call service.
`ovvc-crypto` owns X-Wing hybrid key agreement, per-direction ChaCha20-Poly1305
sealing, epochs and the replay window. `ovvc-rtc` owns the WebRTC and sealed UDP
transports.

A two-member call is a direct pair. An `Auto` scope keeps a mesh up to six
members and then moves to a flat star; an explicit `Star` scope moves as soon as
a third member joins. In a star, a leaf sends only to the hub and receives only
from the hub. The hub decodes each leaf once, mixes a separate downlink for each
listener, and never sends a leaf another leaf's encrypted frame.

### Plugins are outside the core path

`ovvc-plugin` provides signed manifests, a policy floor, a bubblewrap sandbox
and a host runtime. The daemon loads configured plugin directories and exposes a
slash-command hook and a notification hook. A plugin never owns identity and
never writes an event. Isolation is still being hardened; treat third-party
plugins as untrusted until the sandbox work is complete.

## Crate layers

Dependency direction is downwards. `ovvc-core` has no internal dependency, and
no frontend depends on a transport or a device API directly.

| Layer | Crates | Responsibility |
| --- | --- | --- |
| Frontends | `ovvc-gui`, `ovvc-tui`, `ovvc-cli`, `ovvc-irc` | Render and input; no store access |
| Facades and IPC | `ovvc-remote`, `ovvc-ipc`, `ovvc-client` | Daemon-attached facade, local protocol, in-process facade |
| Daemon | `ovvc-daemon`, `ovvc-control`, `ovvc-plugin` | Own state, networking, calls and plugin host |
| Core | `ovvc-core` | Identity, signed events, ids, invites, attachments, policy, timeline, `Storage` trait |
| Storage | `ovvc-store`, `ovvc-erasure` | redb indexes, append-only logs, optional shard coding |
| Media | `ovvc-media`, `ovvc-audio`, `ovvc-rtc`, `ovvc-crypto` | Call state, Opus and devices, transports, E2EE |
| Network | `ovvc-net`, `ovvc-nat`, `ovvc-server` | libp2p, port mapping, optional relay |
| Shared | `ovvc-config`, `ovvc-theme` | Layered TOML and the shared palette |

## Data paths

**Write an event.** Frontend → `ovvc-ipc` → daemon → `ovvc-core` signs and
validates → `ovvc-store` appends to the canonical log and updates the indexes →
`ovvc-net` forwards the event to connected members → each peer verifies before
indexing.

**Join and sync.** Peer → `ovvc-net` `/ovvc/5` request → membership gate →
`ovvc-store` imports and validates each event → the daemon forwards newly
learned events to other members → a periodic low-priority resync fills gaps.

**Control.** Frontend action → daemon → `ovvc-control` signs a frame → daemon
chooses a peer → `ovvc-net` delivers it → the peer verifies the frame and
updates ephemeral state. Nothing is appended to the log.

**Media.** Microphone → `ovvc-audio` (Opus) → `ovvc-media` (call, topology,
codec) → `ovvc-crypto` (seal) → `ovvc-rtc` (WebRTC or sealed UDP) → peer. The
reverse path opens and decodes. Media keys arrive in signed control frames.

## Trust boundaries

- The daemon checks the frontend peer's OS uid before accepting a Unix socket
  connection.
- Every event, control frame and IPC frame is bounded and parsed with a maximum
  size; signatures are checked before state changes.
- The store verifies before indexing; a fork, duplicate or invalid event is
  refused rather than silently applied.
- Inbound network requests pass the guild membership gate.
- Each call has fresh X-Wing keys, per-direction keys and counters, an epoch
  header and a replay window. Media stays refused until key confirmation.
- Names and message bodies are sanitised before they reach a terminal or log.

## Related pages

- [Protocol](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/PROTOCOL.md)
- [Media](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/MEDIA.md)
- [Architecture source](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/ARCHITECTURE.md)
- [Roadmap](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/ROADMAP.md)
