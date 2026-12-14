# OVVC developer wiki

OVVC (open voice 'n video chat) is a peer-to-peer Discord replacement. A
**commune** is a guild whose signed event log every member stores and verifies
locally. Voice and video are peer to peer; there is no required server, no
central account and no central message store.

## Start here

- **[Architecture](Architecture)** — the crate-level graph and data paths.
- **[Protocol](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/PROTOCOL.md)**
  — wire formats, events, sync and control frames.
- **[Media](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/MEDIA.md)**
  — call topology, Opus profiles and media encryption.
- **[Roadmap](https://github.com/connythecreator/open-voice-video-chat/blob/main/docs/ROADMAP.md)**
  — what ships next.

## The short version

- **Local-first.** A commune keeps working with no reachable peer and fills gaps
  on the next sync.
- **Signed history.** Every durable change is a signed event in an append-only
  log; the redb files are indexes.
- **One daemon.** The GUI, TUI, CLI and IRC gateway share one daemon over a
  uid-checked local socket.
- **Peer-to-peer media.** Small calls mesh; larger calls use an elected star
  hub.

## Contributing

- Read `CONTRIBUTING.md` and `docs/BRANCHING.md` before changing code.
- Keep the Windows cross-check green.
- A feature is done when the documented user path reaches it and a real test
  proves it.
- Do not add a required server or a central account.
