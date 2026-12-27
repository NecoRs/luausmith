# Detection, incidents and account safety

## Detecting cheats

- Watch the rate of gain, impossible completion times, refused requests, failed saves and repeated item IDs.
- Collect several signals before acting. One signal is not proof, and lag looks like cheating.
- A decoy remote that no legitimate script fires is a strong signal. Log first, and make sure that your own code never calls it.

Respond in steps: log, cancel the effect, suspend trading, kick, then `Players:BanAsync`. No automatic permanent ban from one signal or from anything the client reported. Give players a way to appeal.

## When an exploit is live

1. Switch off only the affected system. Trading and shops need a switch that works without a new release.
2. Save the logs before changing anything.
3. Find the cause, fix it, and test the fix with the exact attack.
4. List the affected players from the logs, and propose a recovery plan to the user.
5. Older data store versions expire 30 days after a new write replaces them, so do not wait. Try the recovery on one account first, with the user's yes.
6. Offer the user a short note of the cause and the fix for the project.

Server crashes that go on although remotes are limited: capture a server MicroProfiler dump during the attack, note who joined just before it, and help the user write a private report to Roblox. The user sends it. The method should not be made public.

## The developer's own account

Whole games have been stolen through the owner's computer, not through the game. Mention this list once per project. Never ask for a password or a code.

- Turn on Enhanced Protection with a passkey in the Roblox security settings, and keep the backup codes off the computer.
- Do not open a file, plugin or code library sent by someone who offers a job or a partnership. Such files steal the browser session, which gets around two-step verification.
- Do not paste code into the browser console, and do not share cookies or exported network logs.
- Few browser extensions.
- The account that owns the group is not the one used for daily work.
- Each member gets the least access that works. No Edit access for strangers.
- Open Cloud keys: one purpose, one game, few permissions, an expiry date.
- A local copy of the place every week, and the original art files. They are the proof of ownership.

If the account is stolen: from a clean device, change the email password and then the Roblox password, sign out all sessions, revoke the Open Cloud keys, contact Roblox support with the proof of ownership, and warn the group.
