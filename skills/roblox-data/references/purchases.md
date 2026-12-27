# Currency and purchases

Source: `https://create.roblox.com/docs/reference/engine/classes/MarketplaceService`. Checked 2026-12-27.

## Soft currency

- One server module changes balances. Every change has a reason and is logged, so gains can be rate-checked.
- Whole, finite, positive amounts only, refused at that boundary.
- Check and subtract with no yield between them. One operation per player at a time.
- Every reward has an ID that is used once (quest and period, code, receipt), stored in the profile.
- Plan where money leaves the game together with where it enters, or inflation decides the balance.

## Developer products

- `MarketplaceService:BindReceiptHandler` is the newer way, and the only one that covers Robux transfers. `ProcessReceipt` still works and receives what no bound handler claims. Do not handle one product in both.
- Never grant from `PromptProductPurchaseFinished`: it does not prove payment and can be faked.
- Store the `PurchaseId` in the same data as the reward.
- Confirm only after the save. With ProfileStore, that means the `PurchaseId` has appeared in `LastSavedData`.
- Keep all product IDs in one file.

```lua
MarketplaceService:BindReceiptHandler(Enum.ReceiptType.DeveloperProduct, function(receipt)
	local player = Players:GetPlayerByUserId(receipt.PlayerId)
	local profile = if player then PlayerData.waitForLoaded(player) else nil
	if not profile then
		return Enum.ReceiptDecision.NotProcessedYet -- redelivered later
	end

	if not profile:hasReceipt(receipt.PurchaseId) then
		local grant = Products[receipt.ProductId]
		if not grant then
			warn(`No grant defined for product {receipt.ProductId}`)
			return Enum.ReceiptDecision.NotProcessedYet
		end
		-- No yield between these two: both land in the same save.
		grant(profile)
		profile:recordReceipt(receipt.PurchaseId)
	end

	-- Processed only after the data store confirms the save.
	return if profile:saveAsync() then Enum.ReceiptDecision.Processed else Enum.ReceiptDecision.NotProcessedYet
end)
```

`PlayerData`, `Products` and the profile methods stand for the project's own data module: write them out in full when you deliver a system.

## Game passes

Check ownership on the server with `UserOwnsGamePassAsync` in a `pcall`, and cache the answer for the session. A failed call is not a "no": try again before refusing. A check in the interface or in a client module only hides a button.

## Abuse checks

- Two purchases in the same moment, with money for one
- The same receipt delivered twice
- Leaving between payment and grant
- A negative, fractional or NaN quantity
- A prompt that offers a product ID which is not in the file: treat it as a backdoor
