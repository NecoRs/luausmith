# Architecture and project setup

Sources: `/docs/projects/file-based-workflows`, `/docs/scripting/locations`, `/docs/input/input-action-system`. Checked 2026-12-23.

## Pick the size that fits

**Small game or prototype** - a few modules, one server entry point, one client entry point:

```
ReplicatedStorage
├── Shared            (ModuleScripts: Config, Types, pure logic)
├── Remotes           (RemoteEvents)
└── Inputs            (InputContext > InputAction > InputBinding)
ServerScriptService
├── ServerMain        (Script)
└── Services          (ModuleScripts, one per system)
StarterPlayer
└── StarterPlayerScripts
    ├── ClientMain    (LocalScript)
    └── Controllers   (ModuleScripts, one per system)
```

**Large game** - group by feature (`Combat/Server`, `Combat/Client`, `Combat/Shared`), so one feature can be understood, tested and removed alone. In an existing project follow its structure, even if you would have chosen another.

Do not impose a framework. A framework or an ECS earns its place with many entities that share behaviours, or with a team that needs the convention.

## Boot order

1. The entry point requires every service. Requiring must not yield or start work.
2. `init()` on each: create state, take dependencies.
3. `start()` on each: connect events, spawn loops.
4. Then handle `Players:GetPlayers()` as well as `PlayerAdded`, so early joiners are not missed.

Two modules that require each other mean the boundary is wrong: move the shared part out, or signal through an event.

For long module paths, Roblox supports require aliases. Read the current Roblox docs for how to define them.

## Describe each file

Name, full path, type (`Script`, `LocalScript`, `ModuleScript`), side, responsibility, dependencies, required properties. If `RunContext` is not the default, say so.

## Input

New work uses the Input Action System: `InputContext`, `InputAction` and `InputBinding` instances, with bindings for keyboard and mouse, gamepad and touch on each action. The reference says that `ContextActionService:BindAction` is not recommended for new work and is planned for deprecation. `UserInputService` is still right for device and cursor state.

## UI

- Scale-based sizes with `UISizeConstraint` and `UIAspectRatioConstraint`. Respect safe-area insets, and keep the thumb zones on mobile free.
- Test phone portrait, phone landscape, tablet, desktop and console. Gamepad needs a visible selection and a way back.
- The UI shows server state. It may predict for responsiveness, but it must accept correction.
- Text contrast, scalable text, no information by colour alone, and room for longer translations. For Arabic, test right-to-left text in Studio on the chosen font.

## Source control

Start with the simplest that works. This is Roblox's own guidance:

| Situation | Workflow |
| --- | --- |
| Fewer than five people, one place | Studio with **Script Sync** and Git for scripts |
| Several programmers, or several places | Partially managed **Rojo**: Git owns code, the place owns models |
| Every instance must be reviewed | Fully managed Rojo with CI. High upkeep; most teams do not need it |

- Two-way tools must not manage the same folder: choose Script Sync or Rojo for it.
- Pin tool and library versions, so that everyone on the team works with the same ones. StyLua formats, selene lints, and luau-lsp gives types in the editor.
- Separate **experiences** for dev and production, not two places in one experience: data stores are shared inside an experience.
- Check a tool's latest release before recommending it. For tests, see `testing.md`.

## PROJECT_CONTEXT.md template

```markdown
# <Game name>
Updated: <date>

## Concept
<genre, core loop, target devices, players per server>

## Settings that matter
<AuthorityMode, StreamingEnabled, SignalBehavior, input system, source-control workflow>

## Systems
| System | Path | Side | Public API | Status |

## Remotes
| Name | Direction | Payload | Validation and rate |

## Data
<store names, key pattern, schema version, migrations>

## Decisions
- <date> <decision> - because <reason>; rejected <alternative>

## Fixed root causes
- <symptom> -> <cause> -> <fix>

## Open work
- [ ] <item>
```
