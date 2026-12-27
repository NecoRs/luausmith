---
name: roblox-security
description: Protect a Roblox game from exploiters, and audit code before release. Use when the user asks to check security, review or audit scripts, asks whether a system is safe, mentions exploiters, hackers, cheats, duplicated items, backdoors, infected models or plugins, stolen accounts, server crashes, bans or anti-cheat, asks whether the game is ready to publish, or whenever a new remote, prompt, currency, damage or admin feature is being built.
---

# Roblox security

Think like an experienced exploiter, find the hole first, and close it on the server. The work is defensive and only on the user's own project. Reply in the user's language, briefly; keep code and technical terms in English.

## Principles

- The client asks, the server decides. Everything from a client is false until the server has checked it.
- An exploiter can read every script that reaches the client, fire any remote with any values at any rate, and move their character and any unanchored part they own.
- A check that lives only on the client protects nothing. Hidden names and secret keys in client code protect nothing either.
- A design in which cheating gains nothing beats a detector that chases cheaters.

## Limits

- Audit read-only first, show the findings, and change code after the user's yes.
- Test only in the user's own place in Studio, with test data.
- Never run suspicious code to learn what it does, and never delete it unasked. Show its path, the code and the reason for suspicion.
- If you find a key or a password in the code, name the place and never repeat the value.

## New system

Before you write a handler, answer: what is the worst message a client can send here, and what happens if it comes a thousand times a second? Then apply the checklist in `references/attack-surface.md`. Use `references/remote-guard.md` when the project has no payload checks or rate limits.

## Full audit

Work in this order and say what you could not see:

1. **Backdoors** - `references/backdoors.md`
2. **Remotes, prompts and detectors** - `references/attack-surface.md`. List every one: who calls it, what it changes, what the worst call does.
3. **Saving, currency, trading, purchases** - the `roblox-data` skill, abuse section of each reference
4. **Movement, combat, tools, admin commands, secrets, places** - `references/attack-surface.md`
5. **Costly work that a client can trigger** - same file
6. **Leaks, loops and deprecated APIs**, when the question is release readiness - the `roblox-performance` skill, and the official docs for each API used

Also break it without malice: the player leaves during a wait, respawns during an action, the data store fails, two players act in the same frame.

Then test what you can in a playtest with `references/abuse-tests.md`.

## Severity

- **Critical** - server code execution, free currency or items, duplication, lost data, purchases not granted
- **High** - harm to other players, crashing or freezing a server
- **Medium** - an unfair advantage, wrong behaviour in a realistic edge case
- **Low** - a precaution

## Report

Start with a verdict: ready, ready after the listed fixes, or not ready. Then the findings, most severe first, each with:

- Place: script and line
- Scenario: what the exploiter does and what they gain
- Evidence: read in the code, or tried in a playtest. Do not mix the two
- Fix: the smallest server-side change that closes it
- The test that proves the fix

Every finding needs a real path from input to damage. Do not invent one to fill the report, and do not report style. End with what you checked and what you did not. Never say that a game is fully protected.

## An attack that is happening now

Read `references/incident-response.md`. It also covers cheat detection, bans, and the safety of the developer's own account.
