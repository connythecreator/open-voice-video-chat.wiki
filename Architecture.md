# Architecture

OVVC is a local-first commune chat and call system. Each member stores and
verifies the signed event log; there is no required server. This page is at
crate level. Dependency direction is downwards.

## Graph

```mermaid
flowchart TB
  subgraph FE["Frontends"]
    GUI["ovvc-gui"]
    TUI["ovvc-tui"]
    CLI["ovvc-cli"]
    IRC["ovvc-irc"]
  end

  subgraph IPC["Local boundary"]
    REM["ovvc-remote"]
    SOCK["ovvc-ipc"]
    CLIENT["ovvc-client"]
  end

  subgraph DA["Daemon"]
    DAEMON["ovvc-daemon"]
    CTRL["ovvc-control"]
    PLUG["ovvc-plugin"]
  end

  subgraph CORE["Core and storage"]
    CORE["ovvc-core"]
    STORE["ovvc-store"]
    ERAS["ovvc-erasure"]
  end

  subgraph NET["Network"]
    NET["ovvc-net"]
    NAT["ovvc-nat"]
    RELAY["ovvc-server"]
  end

  subgraph MEDIA["Media"]
    MEDIA["ovvc-media"]
    AUDIO["ovvc-audio"]
    CRYPTO["ovvc-crypto"]
    RTC["ovvc-rtc"]
  end

  CFG["ovvc-config"]
  THEME["ovvc-theme"]
  PEERS["Commune peers"]

  GUI --> REM
  TUI --> REM
  CLI --> REM
  IRC --> REM
  REM --> SOCK
  SOCK --> DAEMON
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
  CFG -.-> DAEMON
  THEME -.-> GUI
  THEME -.-> TUI
```

Solid edges are runtime paths. Dotted edges are optional or not wired:
`ovvc-erasure` is a library only, and `ovvc-server` is an optional relay.

## Layers

| Layer | Crates |
| --- | --- |
| Frontends | `ovvc-gui`, `ovvc-tui`, `ovvc-cli`, `ovvc-irc` |
| Local boundary | `ovvc-remote`, `ovvc-ipc`, `ovvc-client` |
| Daemon | `ovvc-daemon`, `ovvc-control`, `ovvc-plugin` |
| Core and storage | `ovvc-core`, `ovvc-store`, `ovvc-erasure` |
| Network | `ovvc-net`, `ovvc-nat`, `ovvc-server` |
| Media | `ovvc-media`, `ovvc-audio`, `ovvc-crypto`, `ovvc-rtc` |
| Shared | `ovvc-config`, `ovvc-theme` |

## Paths

- **Event:** frontend → `ovvc-ipc` → daemon → `ovvc-core` signs → `ovvc-store`
  appends → `ovvc-net` forwards → peers verify and index.
- **Sync:** peer → `ovvc-net` → `ovvc-store` imports and validates → daemon
  forwards the new events.
- **Control:** frontend → `ovvc-control` signs a frame → `ovvc-net` → peer.
  Ephemeral only; nothing is logged.
- **Media:** `ovvc-audio` → `ovvc-crypto` seals → `ovvc-rtc` → peer. Mesh up to
  six; a star hub above six.

## Boundaries

- The daemon checks the frontend's OS uid before accepting the local socket.
- Events, control frames and IPC frames are bounded and signed; the store
  verifies before indexing.
- Inbound network requests pass the guild membership gate.
- Each call uses X-Wing key agreement and per-direction ChaCha20-Poly1305 keys.
- Plugins never own identity or write events; treat third-party plugins as
  untrusted until sandbox hardening is complete.

## Related

- [Protocol](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/PROTOCOL.md)
- [Media](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/MEDIA.md)
- [Architecture source](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/ARCHITECTURE.md)
