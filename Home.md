# OVVC developer wiki

OVVC (open voice 'n video chat) is a peer-to-peer Discord replacement. A
**commune** is a guild whose signed event log every member stores and verifies
locally. Voice and video are peer to peer; there is no required server, no
central account and no central message store. A relay is optional and only
matters past roughly fifteen users, for NAT and coordination.

## Start here

- **[Architecture](Architecture)** — the high-level graph, crate layers, data
  paths and trust boundaries.
- **[Protocol](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/PROTOCOL.md)**
  — wire formats, event envelopes, sync and control frames.
- **[Media](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/MEDIA.md)**
  — call topology, Opus profiles, media encryption and limits.
- **[Architecture source](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/ARCHITECTURE.md)**
  — the long-form architecture document.
- **[Roadmap](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/ROADMAP.md)**
  — what ships next.

## The short version

- **Local-first.** A commune keeps working with no reachable peer and fills gaps
  on the next sync.
- **Signed history.** Every durable change is a signed event in an append-only
  log. The redb files are indexes; the logs are the record.
- **One daemon.** The GUI, TUI, CLI and IRC gateway share one daemon over a
  uid-checked local socket. Frontends never open the store.
- **Peer-to-peer media.** Voice and video travel over WebRTC or a sealed UDP
  path. Small calls mesh; larger calls use an elected star hub.
- **No central account.** The Ed25519 identity key is the account. The same key
  derives the libp2p transport identity.

## Repository map

| Path | What lives there |
| --- | --- |
| `crates/ovvc-core` | Identity, signed events, policy, timeline, `Storage` trait |
| `crates/ovvc-store` | redb indexes and append-only event logs |
| `crates/ovvc-net` | libp2p transport, sync, discovery, relay and NAT traversal |
| `crates/ovvc-control` | Signed ephemeral control frames and the media election |
| `crates/ovvc-media`, `ovvc-audio`, `ovvc-rtc`, `ovvc-crypto` | Call state, Opus, transports and E2EE |
| `crates/ovvc-daemon` | The process that owns state, networking, calls and plugins |
| `crates/ovvc-gui`, `ovvc-tui`, `ovvc-cli`, `ovvc-irc` | Frontends |
| `crates/ovvc-plugin` | Signed manifests, policy, sandbox and host runtime |
| `docs/` | Protocol, media, packaging and testing references |

## Contributing

- Read `CONTRIBUTING.md` and `docs/BRANCHING.md` in the repository before
  changing code.
- Keep the Windows cross-check green; do not assume a Unix-only path.
- Treat evidence as part of the change: a feature is done when the documented
  user path reaches it and a real test proves it.
- Do not add a required server or a central account. A relay is optional.
