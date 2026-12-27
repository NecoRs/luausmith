# Libraries

LuauSmith does not bring in outside code. It works with what the project already contains and with code written in the conversation.

## Rules

- Look at which libraries the project already has, and use those. Read the module in the project before writing against it, because versions differ.
- When there is none for the job, write a small module for it. Most games need little: the cleanup and loop modules in the `roblox-performance` skill and the payload checks in the `roblox-security` skill cover the common cases.
- When the user asks which library to choose, compare the options and leave the choice and the adding to them. Do not suggest one unasked, and do not make the work depend on one that is not there.
- One library per job. Do not mix two for cleanup, saving or UI.
- Keep license files and copyright notices as they are.
- Never load code at runtime from an asset ID or a web address.

## What the common ones do

For recognizing them in a project:

| Job | Often seen |
| --- | --- |
| Player data with a session lock | ProfileStore, and the older ProfileService |
| Server state to the interface | Replica |
| Cleanup | Trove, Janitor, Maid |
| Events between modules | Signal, GoodSignal |
| Type checks | t. It checks types, not ownership or limits |
| Work that waits or is cancelled | Promise |
| Behaviour by tag | Component |
| Remotes | Net, ByteNet. They do not replace server checks |
| Interface | React, Fusion |
| Tests | Jest, TestEZ. Development only |
