# Trading and duplication

Most duplication has one of three causes: no session lock, a save that was made to fail, or a trade that finished on one side only.

## Rare items

- Give each one a unique ID with `HttpService:GenerateGUID(false)`, and keep a history of owners.
- The same ID in two inventories is proof of duplication. Check on load and at each trade, and log it.

## The trade

1. Both players have loaded data and an active session. Otherwise refuse.
2. Any change to an offer cancels both confirmations.
3. When both have confirmed, freeze the offers and lock both inventories against sales, use and other trades.
4. Check everything for both sides: ownership of each item, room, limits.
5. Apply both sides with no yield in between. Never one side, then a wait, then the other.
6. Ask for a save of both.
7. Release the locks on every path, including errors.

Leaving before step 5 cancels the trade as a whole. Leaving after it changes nothing: both sides already have the result.

## What the session lock does not cover

If the server dies after one side was saved and before the other was, the two profiles disagree. Record each trade under its own ID with its items and state, in both profiles, so that the next load can finish or undo it. Tell the user about this gap when a design leaves it open. Trades between two servers need this record from the start.

## Limits on abuse

- A minimum level or play time, and a daily limit: this makes spare accounts useless.
- A value warning for very uneven trades, against scams.
- A `TradingEnabled` switch that stops trades on all servers without a new release.
- Watch for one account that receives from many new accounts.

## If duplication happens

Switch trading off, keep the logs, fix the cause, then find the copies through the item IDs. Follow the incident steps in the `roblox-security` skill. Removing items or restoring data needs the user's yes.
