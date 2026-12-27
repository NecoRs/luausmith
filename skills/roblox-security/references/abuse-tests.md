# Abuse tests

Only in the user's own place, in a playtest, with test data and a mock save store. Send from the client with `execute_luau` (`datamodel_type` Client), then read the result on the server.

## Every remote

- `nil`, a wrong type, a table in place of an Instance
- Zero, negative, fraction, huge number, NaN, infinity
- A very long string, and a string that is not valid UTF-8
- An item that the player does not own, from far away, and while dead
- The same request many times in one moment

## Economy

- Two purchases at once, with money for one
- Leaving during a trade
- Changing the offer after the confirmation
- The same receipt twice
- A save that is made to fail: nothing may be duplicated or lost
- Leaving and rejoining quickly after giving an item away

## Pass

The server refused, the data did not change, Output shows no error, and no other player was affected. Report each test as passed, failed or not run.
