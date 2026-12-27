# Backdoors in models and plugins

A backdoor is a script that gives someone else control of the server. It arrives in a free model, or a Studio plugin plants it.

## Search the whole place

Include interface objects, parts and hidden objects. With Studio MCP, `script_grep` returns 50 matches at most: search one term at a time, and split the search when it reaches 50.

- `require` with a number, a variable or a calculation
- `getfenv`, `setfenv`, `loadstring`
- `string.reverse`, `string.char`, and strings of escapes such as `\114\101`
- `IsStudio`: some infected code hides in Studio, some works only there
- `HttpService`, `InsertService`, `TeleportService`
- Purchase prompts, and `UserId` lists written by hand
- Encoded code, a small interpreter inside a simple model, very long lines, or code pushed off-screen by spaces

More signs:

- A dull or official-sounding name in an odd place, such as a welding or light configuration script inside a button
- A script that returns after it is deleted. The usual cause is a plugin
- Strangers using admin commands in a game that has none
- Purchase windows that the user did not make. Keep every product ID in one file; a prompt with any other ID is critical

## Judge

A term on the list is not proof, and a clean search is not a guarantee. Libraries use `require` and `HttpService` too. Read the context, follow where the value comes from, and say how sure you are.

## Clean up, with the user's yes

1. Save a version of the place.
2. Turn off plugins, then remove the script and everything it created.
3. Search again after reopening Studio. If it returned, find the plugin.
4. Check admin lists, purchase prompts and data written while it was active.
5. Change every key that was in the place.

## Prevention

- A new model goes to a test place first. Remove its scripts if they are not needed.
- After adding a plugin, search the place again.
- Few plugins, from known publishers, with the fewest permissions.
- Libraries from their official repository at a fixed release.
- `Sandboxed` with `Capabilities` can restrict a model's scripts. It was still experimental when checked on 2026-12-27, so treat it as an extra layer.
