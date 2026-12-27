# Libraries

Versions checked on their official pages on 2026-12-27. Check again before recommending one.

## Rules

- Use what the project already has. Add a library only for a clear need, and with the user's yes.
- Never write a library's code from memory. Ask the user to add it from its official repository at a fixed release, then read the file in the project and write against the API that is really there.
- Copies with near-identical names exist. Match the publisher, not only the name.
- Keep the license file and the copyright notice.
- Do not use a branch such as `main` as a version, and do not load code at runtime from an asset ID.
- One library per job: one UI library, one cleanup library, one save library.

## Checked list

| Job | Library | Publisher and version | Note |
| --- | --- | --- | --- |
| Player data | ProfileStore | `lm-loleris/profilestore` 1.0.3 | Session lock included; see the `roblox-data` skill |
| Server state to UI | Replica | `MadStudioRoblox/Replica` on GitHub | No official package; copies exist |
| Cleanup | Trove | `sleitnick/trove` 1.8.0 | |
| Events between modules | Signal | `sleitnick/signal` 2.0.3 | |
| Type checks | t | `osyrisrblx/t` 3.1.1 | Checks types, not ownership or limits |
| Work that waits or is cancelled | Promise | `evaera/promise` 4.0.0 | |
| Tables | TableUtil | `sleitnick/table-util` 1.2.1 | |
| Behaviour by tag | Component | `sleitnick/component` 2.4.10 | |
| Regular ticks | Timer | `sleitnick/timer` 2.0.0 | |
| Starting modules | Loader | `sleitnick/loader` 2.0.0 | |
| Creating remotes | Net | `sleitnick/net` 0.2.0 | Does not validate payloads |
| Smaller payloads | ByteNet | `ffrostfall/ByteNet` 0.4.3 on GitHub | Only for a measured need |
| UI | React | `roblox/react` and `roblox/react-roblox` 17.3.15 | Choose this or Fusion |
| UI | Fusion | `elttob/fusion` 0.3.0 | Choose this or React |
| Tests | Jest | `roblox/jest` 3.21.0 | Development only, never published with the game |

A sensible start for most games: ProfileStore, Trove, Signal and t.
