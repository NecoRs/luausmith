---
name: roblox-updates
description: Research and summarize the current state of Roblox Studio, the engine and Luau for a developer. Use when the user asks what is new in Roblox, whether a feature is released or in beta, what a release or weekly recap contains, whether an API is deprecated, or how recent changes affect their game.
---

# Roblox platform updates

Answer from sources opened now, not from memory. Reply in the user's language, briefly; keep names of features and APIs in English.

## Where to look

1. Index of all release notes: `https://create.roblox.com/docs/release-notes/llms.txt`. Weekly updates are at `https://create.roblox.com/docs/updates/<YYYY-MM-DD>.md`, dated by the **Monday** of the week
2. Not live yet: `https://create.roblox.com/docs/updates/pending.md`. By version: `https://create.roblox.com/docs/release-notes/release-notes-<N>.md`
3. DevForum announcements and the *Weekly Recap* posts: `https://devforum.roblox.com/c/updates/45`
4. Roadmap: `https://create.roblox.com/roadmap` - plans, not releases
5. Reference and guides: `https://create.roblox.com/docs`, source at `https://github.com/Roblox/creator-docs`
6. Luau: `https://luau.org` and `https://github.com/luau-lang/luau/releases`

Search for the newest items first, then open the pages. A search summary is a lead: confirm dates and status on the page.

## Rules

- Give every item a **date**, a **status** and a **link**. Status is one of: Released, Rolling out, Beta (Studio or Client), Early Access, Announced, Planned for deprecation, Deprecated.
- A version page lists what a version introduced, not what is live. For that, use the weekly page and its status: none or Live, Studio (Studio only), Pending (not for everyone yet).
- A feature announced by Luau is not automatically available in Roblox. Confirm it on Roblox's side.
- When sources conflict, show both dates and say which one you rely on and why.
- Third-party sites are not evidence for a release.
- If a page could not be opened, say that the item is unconfirmed.

## Output

A short lead with the changes that need action, then a table: change, date, status, what to do. Group by impact on the user's game when it is known (security, data, input, tooling, monetization), and leave out what does not matter to a developer. Finish with one to three recommendations for their project, and the sources.
