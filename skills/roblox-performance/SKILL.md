---
name: roblox-performance
description: Keep a Roblox game smooth, light and free of memory leaks. Use when the user mentions lag, low FPS, stutter, high ping, memory growth, a leak, a slow or heavy script, many NPCs or players, streaming, or weak phones, and when a new system has loops, per-player state, effects or many instances.
---

# Roblox performance

Measure, find the bottleneck, change one thing, and measure again in the same scene on the same device. Report "expected" and "measured" separately. Reply in the user's language, briefly; keep code and technical terms in English.

## Rule one: everything has an owner and an end

Before each `Connect`, loop, new instance or table entry, answer: who owns it, when does it end, and who cleans it up?

| Lifetime | Ends at |
| --- | --- |
| Server or session | Never; its count must not grow with play |
| Player | `PlayerRemoving` |
| Character | `CharacterRemoving` |
| Round, enemy, projectile, window | Its own end |

Use the project's cleanup library if it has one. Otherwise use the modules in `references/lifetime-modules.md`.

## Known leaks

| Problem | Remedy |
| --- | --- |
| A temporary object connects to something long-lived (`RunService`, `Players`, a remote) | Disconnect with the object: the connection keeps everything it uses alive |
| `Connect` inside a function that repeats, such as opening a window or `CharacterAdded` | One connection outside, or a new cleaner each time |
| A table keyed by player, `UserId` or instance | Remove the entry at the end of its life, in every table |
| A log or cache that only grows | A maximum size |
| An endless loop per player or per object | One loop for all, or cancel the thread with its owner |
| `Parent = nil` in place of `Destroy()` | `Destroy()`, then clear the variable |
| `LoadAnimation` on every attack | Load once per character and replay the track |

Roblox now destroys the `Player` and character by itself after the player leaves: `Workspace.PlayerCharacterDestroyBehavior` is on by default since 2026-11-11, and the way to opt out was announced to end in February 2027. It does not clean your tables, loops or connections to other objects. Read what you need from a leaving player before the first yield.

With StreamingEnabled a distant part leaves the client without being destroyed, so do not rely on `Destroying`. Use the `CollectionService` added and removed signals with a cleaner per object.

## Light scripts

At 60 FPS a frame has 16.67 ms for the engine and all scripts together.

- Events before loops. Per-frame work only for the camera and visible motion.
- One loop per system over all its objects, never one loop inside each.
- The slowest rate that works. Update distant NPCs less often.
- Do not search inside a loop: no `GetDescendants`, no repeated `FindFirstChild`. Compute once and keep the result.
- Players against NPCs is a multiplication: use spatial queries with `OverlapParams`.
- Split heavy work over several frames.
- `--!native` and Parallel Luau only for heavy pure computation, after a profile shows the need.

Never remove a server check to gain speed.

## Network

- Send the change, not the whole state, and only to those who need it.
- Effects and tweens run on the client. A server tween replicates a stream of changes.
- `UnreliableRemoteEvent` for continuous cosmetic data only: 1,000 bytes at most, no promise of delivery or order.

## Devices

- Ask once which weakest phone to support, and write it in `PROJECT_CONTEXT`.
- StreamingEnabled on, and client code that tolerates missing parts.
- Reuse the same mesh and texture. 512x512 is enough for most textures; a 1024 one takes four times the memory.
- Anchor what does not move. `Box` or `Hull` collision. Turn off `CanCollide`, `CanTouch` and `CanQuery` where unused.
- Less transparency, fewer shadow-casting lights, particles with a limit and an end.
- Pool only what is created many times a second.
- Phone-first interface: create a window once, hide it, reuse it, and update only the part that changed.
- As a starting budget for a weak phone, the Roblox docs use under 1,000 draw calls and 1,000,000 triangles as an example.

## Find the cause

| Symptom | Tool |
| --- | --- |
| Frame spikes | MicroProfiler, with `debug.profilebegin` and `debug.profileend` labels |
| A slow script | Script Profiler |
| Memory growth | `references/leak-test.md` |
| Network load | Developer Console network view |
| Draw calls, triangles | Render stats (Shift+F2), Scene Analysis |

Studio runs client and server together, so its memory figures are inflated. The Device Simulator imitates screen size, graphics quality and memory, not the phone's processor. Do not say "smooth on phones" before a test on a real one, and never promise an FPS number or a game without any leak.
