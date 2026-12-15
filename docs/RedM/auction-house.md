---
outline: [2,4]
---

# ⚖️ Auction House

Documentation related to the `jo_auction_house` script.

`jo_auction_house` gives players a market run from auction houses across the map. Players sell items at a fixed price or at auction, post buy orders for items they want and check the median price exchanged before trading. Purchased items, unsold lots and money earned wait in a private chest at the auction house.

<BuyScript script="redm/auction-house" />

## 1. Installation

`jo_auction_house` works on all frameworks compatible with `jo_libs` ([the list](/jo_libs/modules/framework-bridge/#compatible-frameworks)). It requires `jo_libs` 2.18.0 or later and [oxmysql](https://overextended.dev/oxmysql).

To install `jo_auction_house`:

1. Download the latest [`jo_libs`](https://github.com/Jump-On-Studios/RedM-jo_libs/releases/latest/download/jo_libs.zip) release.
2. Unzip it and place the `jo_libs` folder in your resources folder.
3. Download `jo_auction_house` from your [account](https://jumpon-studios.com/account).
4. Unzip it and place the `jo_auction_house` folder in your resources folder.
5. Start the resources in this order in your `server.cfg`, after your framework and inventory:

```cfg
ensure oxmysql
ensure jo_libs
ensure jo_auction_house
```

:::tip 💡 No SQL file
The script creates its database tables on its first startup. Your database must use the InnoDB engine.
:::

:::warning Choose the market mode before the first start
`Config.marketMode` decides whether each auction house has its own market (`"local"`, default) or all of them share one (`"global"`). The mode is saved in the database on the first start and cannot be changed afterwards: the resource refuses to start if the configuration no longer matches.
:::

To let administrators use the removal commands, grant them the `jo_auction_house.admin` permission:

```cfg
add_ace group.admin jo_auction_house.admin allow
```

The **Auction House** script is now ready to use.

## 2. Usage

Each auction house has a clerk and a chest next to it, and usually a blip on the map. The script ships with auction houses in Valentine, Saint Denis and Blackwater. A location can also have no visible clerk (`npc.model = false`): its prompt still shows at the clerk position.

- In **local** mode, each auction house has its own lots, buy orders and prices. Items and money are collected at the auction house where the trade happened.
- In **global** mode, every auction house shows the same market. Items and money can be collected at any chest.

Approach the clerk and press `ENTER` to open the auction house. The interface is split into counters: **Market**, **Wanted**, **Sell**, **My sales** and **History**. Press `Q` and `E` to change counter and `ESC` to close.

### For players

##### Buy and sell

:::: tabs
::: tab 🛒 Buy
1. Open the **Market** counter. Filter by category, search by name (`F`), choose between fixed prices and auctions, keep the auctions with a buy-now price, hide your own lots, and sort by newest, price or ending time.
2. Select a lot to open its sheet. It shows the price per unit, the seller's remaining quantity and a market verdict against the median price exchanged.
3. Choose the quantity, then select **Buy** and confirm.

Some lots show a sheet written by the script that owns the item, such as a [house title deed](/RedM/housing#title-deed): a title, a description, a few fields and buttons (**Visit**, **Show on map**).

The price is taken from your wallet at once. For a lot tagged **Trade**, the items asked are taken from your satchel instead. The items you bought wait in the chest of the auction house: open it to receive them.

A lot priced in money can be bought in parts when partial trades are enabled (`Config.allowPartialTrades`). Trade lots and auctions are bought whole. Your own fixed-price lots cannot be bought unless the server allows it (`Config.canBuyOwnListing`). You can never bid on your own auction.
:::

::: tab 💰 Sell
1. Open the **Sell** counter. It lists the items of your satchel that can be traded.
2. Select an item, then the quantity and the category.
3. Under **Fixed price**, enter a price per unit in dollars, gold or both. When barter is enabled (`Config.allowBarter`), switch the price to **Items** to ask for one catalogue item instead.
4. Select the sale button and check the receipt: gross price, commission and what you receive.
5. Confirm to publish the lot.

The items leave your satchel at once. A lot cannot be edited: cancel it from **My sales** and publish it again.

The commission is deducted from what the seller receives. Trade lots pay no commission. A lot that is not sold before it expires returns to your chest.
:::

::: tab 🔨 Auction
##### Start an auction

1. In the **Sell** counter, select an item and switch the form to **Auction**.
2. Choose the currency, the starting price, an optional buy-now price and the duration.
3. Confirm the receipt to publish the auction.

An auction can be cancelled only while nobody has bid on it.

##### Bid

1. In the **Market** counter, select a lot tagged **Auction**.
2. Select **Place a bid**. The amount is prefilled with the next minimum bid.
3. Confirm the receipt.

The bid is taken from your wallet when you place it. Raising your own bid only charges the difference. When another player outbids you, your bid is returned as money to collect at the chest, never directly to your wallet. Bidders stay anonymous, and late bids do not extend the auction.

##### Buy now and closing

**Buy now** closes the auction at once, as long as no bid has reached the buy-now price. When an auction ends, the highest bidder wins: the lot waits in their chest and the seller collects the money at theirs. An auction without bids returns to the seller's chest.
:::

::: tab 📜 Buy orders
##### Post a buy order

1. Open the **Wanted** counter and select **Post a buy order**.
2. Search for the item. You do not need to own it.
3. Choose the quantity and the price per unit in dollars, gold or both. When barter is enabled, switch to **Items** to offer a stack from your satchel for the whole order.
4. Choose the duration and confirm the receipt.

The total is taken from your wallet (or the items from your satchel) when the order is posted and held until it is supplied. Supplied items wait in your chest. Cancel an order from its sheet or from **My sales → My orders**: what remains held is returned at the chest. An expired order is refunded the same way.

##### Supply an order

1. Open the **Wanted** counter. **Only those I can supply** keeps the orders matching your satchel.
2. Select an order, choose the quantity and confirm.

The items are taken from one stack of your satchel. The money, after commission, waits at the chest. For an order paid in items, the offered items wait in your chest instead, with no commission. Buy orders priced in money can be supplied in parts when partial trades are enabled. You cannot supply your own order unless the server allows it (`Config.canFulfillOwnOrder`).
:::

::::

##### Follow your trades

:::: tabs

::: tab 📦 Chest & money
The chest next to the clerk is private to each character.

- Press `ENTER` near the chest to open it. Purchased items, won auctions, supplied orders, cancelled or expired lots, items received from a trade and items offered in an order that closed unsupplied are added before it opens.
- Press `R` to **Collect your money**. The prompt appears only when money is owed and shows the amount.

Money from sales, supplied orders and refunds (outbid, cancelled or expired orders, removed lots) is never paid automatically: it is collected at the chest. In local mode, collect it at the auction house where the trade happened.

When the chest is full, the remaining items stay waiting until there is room. Online players are notified of their sales; reminders of what waits at which auction house are sent at character selection.
:::

::: tab 📈 Market prices
Lot sheets, order sheets and both forms show a market line: the median price per unit exchanged over the default period, its trend when the previous period has enough exchanges, and a verdict on the price. The forms also suggest prices you can apply with one click.

Open the **Item sheet** with its button or with `I` to see:

- the lots for sale and the orders wanted for that item, with the best offer of each;
- the median exchanged price per currency, its trend and the volume over 7, 30 or 90 days;
- a chart of the price and the units exchanged, or the figures as a table.

From two letters typed in the **Market** or **Wanted** search, an **Item sheets** row opens the sheet of any tradable item, even one nobody sells.

Prices come from concluded exchanges only and are computed separately for dollars and gold. A price appears once an item has 5 exchanges in that currency (`Config.statsMinTrades`). In local mode, prices come from the exchanges of that auction house only. Trades for items and mixed dollar-and-gold exchanges count in the volume, not in the price.
:::

::: tab 🗂️ My sales & history
**My sales** has three views:

- **My lots**: your open lots, with cancellation, then your closed lots (sold, cancelled or expired).
- **My bids**: the auctions you bid on, leading or outbid.
- **My orders**: your buy orders, with cancellation, then the closed ones.

**History** lists your completed trades: purchases, sales, auctions and supplied orders. Switch to **All trades** to see every exchange of this market, without names.
:::
::::

#### Default controls

| Key | Context | Action |
| --- | --- | --- |
| `ENTER` | Clerk | Open the auction house |
| `ENTER` | Chest | Open the chest |
| `R` | Chest | Collect the money owed |
| `Q` / `E` | Interface | Change counter |
| `F` | Interface | Search |
| `I` | Interface | Open the item sheet of the selected lot, order or item |
| `ENTER` | Interface | Run the main action of the selected line |
| `ESC` | Interface | Close the receipt, the item sheet, then the interface |

The prompt keys are set in `keys.lua`.

### For administrators

| Command | Who | Effect |
| --- | --- | --- |
| `/auctionHouse [id]` | Players allowed by the server | Opens an auction house without walking to it. In local mode, pass the auction house `id`; in global mode, it opens the first configured auction house. Nobody can use it remotely until the [`canUseAuctionHouseRemotely`](#canuseauctionhouseremotely) filter allows them. The name is set by `Config.auctionHouseCommand`; `false` removes the command. |
| `/auctionremove <listing id>` | Console or `jo_auction_house.admin` | Returns an active lot to its seller's chest. The leader of an auction gets their bid back at the chest. |
| `/orderremove <order id>` | Console or `jo_auction_house.admin` | Closes an active buy order and returns what it held to the buyer's chest. |

The chest is never remote: items and money are always collected at an auction house.

## 3. Configuration

<ScriptConfig scriptPath="redm/auction-house" />

To change a setting, copy its file from `config/_default.lock/` into `config/custom/` and keep only the settings you change: the others keep their default value. Then run `refresh` and `ensure jo_auction_house`.

| File | Settings |
| --- | --- |
| `global.lua` | Market mode, chest capacity, page size, interface sounds, the remote command and debug logs |
| `market.lua` | Currencies, commission, barter, partial trades, free lots, price and quantity limits, durations of lots, auctions and buy orders, market statistics |
| `items.lua` | Which items can be traded, the categories and the category preselected for each item |
| `locations.lua` | Auction houses: id, clerk, chest and blip of each one |
| `keys.lua` | Prompt keys at the clerk and the chest |
| `lang.lua` | Every text shown to players: translate the script here |

A few points to check for your server:

- `Config.itemCategories` (`items.lua`) ships with VORP item names. Adapt them to your inventory.
- On VORP, the chest capacity counts every unit, not slots: keep `Config.chestMaxSlots` well above `Config.listingMaxQuantity`.
- On RSG, gold amounts must be whole numbers. Gold bid steps are rounded up to a whole unit.
- Every new category needs a `Lang.category_<id>` name. A lot whose category no longer exists is shown under `Config.defaultCategory`.

## 4. FAQ

:::details The prompts are not working!
1. **Keyboard layout**: the script uses the [raw keys](/jo_libs/modules/raw-keys/) module: [set the keyboard layout](/jo_libs/modules/raw-keys/client#setting-keyboard-layout).
2. **Key conflicts**: another resource may use the same key. Change the keys in `keys.lua` (copy it into `config/custom/`).
3. **Distance**: get closer. The clerk prompt shows within 2 meters and the chest prompts within 1.5 meters (`promptDistance` of each auction house in `locations.lua`).
4. **Installation**: check that your framework is [compatible with jo_libs](/jo_libs/modules/framework-bridge/#compatible-frameworks) and that `jo_libs` starts before `jo_auction_house`.
:::

:::details The resource refuses to start after I changed the market mode
The market mode is recorded in the database on the first start because local and global chests hold different contents. Restore the recorded `Config.marketMode`. Switching modes on an existing database is not supported.
:::

:::details Lots or chest contents disappeared after I edited an auction house
Every lot and waiting item is saved with the auction house `id`. Renaming or removing a location hides its lots and chest contents. Restore the previous `id`. Each `id` must be unique and use lowercase letters, digits, `_` or `-` (50 characters at most), or the resource stops at startup.
:::

:::details My money was not added to my wallet after a sale
Money from sales and refunds is never paid automatically. Go to the chest and press `R` to collect it. In local mode, use the chest of the auction house where the trade happened.
:::

:::details I cannot find an item in the Sell counter
The item must be allowed by `Config.itemFilter`. Inventory entries of type weapon are never offered. Items already listed have left your satchel.
:::

:::details I cannot open the auction house with the command
The command works near the clerk by default. To use it from anywhere, register the [`canUseAuctionHouseRemotely`](#canuseauctionhouseremotely) filter, as in the [integration examples](#allow-the-remote-command-with-an-ace-permission). In local mode, also pass the auction house `id`.
:::

:::details What happens to buy orders when I disable them?
With `Config.enableBuyOrders = false`, the **Wanted** counter and every order action disappear, and expiry pauses. Existing orders stay in the database: they are not cancelled or refunded automatically. Settle them before disabling the feature.
:::

## 5. For developers

Every hook is registered from your own resource with the exports of `jo_auction_house`: `exports.jo_auction_house:registerAction(name, callback)` and `exports.jo_auction_house:registerFilter(name, callback)`, on the side shown by the badge of each hook. `source` is the player who triggered the operation. Hook arguments are copied tables: use their fields (`listing.item`, `listing.quantity`, `order.locationId`…), not class methods. Prices are copies of `jo.pricing` tables. The callbacks and network events used by the interface are not part of the public API.

:::warning Restarting jo_auction_house
The hooks are stored by `jo_auction_house`: they are lost when `jo_auction_house` restarts alone. With `jo_libs` in your resource, register them in `jo.onResourceStart("jo_auction_house", function() ... end)`, as in the [integration examples](#integration-examples), so they are registered again. The examples that use `jo.framework` need `jo_libs` in your resource (`@jo_libs/init.lua` and the `framework-bridge` module).
:::

:::warning Hooks never bypass server checks
Identity, distance, ownership, quantities and payment are always checked by the server, whatever a filter returns.
:::

### Integrating your items

A resource that owns an item can describe its lots, add buttons to the lot sheet and withdraw the lots of an item that lost its value. The [Housing](/RedM/housing#title-deed) title deed uses all three.

#### Describe your lots

<Badge type="server" text="Server" /> Filter `listingDetails`

Describes the lots of your own items: a title, a description, an image, up to 8 fields and up to 3 buttons. Return `details` unchanged for items that are not yours.

It is called for each stack on the **Sell** counter (without buttons) and once at publication: the sheet is then stored with the lot and does not change. Too long texts or a wrong format discard the whole result, with an error in the server console; without a result, the `description` metadata of the item is shown (`Config.showMetadataDescription`).

```lua
-- @param details - false, or the result of a previous filter
-- @param source - serverID of the player
-- @param item - string: item name
-- @param metadata - table: copy of the item metadata
-- @param quantity - integer: units
-- @return table|false
exports.jo_auction_house:registerFilter("listingDetails", function(details, source, item, metadata, quantity)
    if item ~= "my_item" then return details end
    return {
        resource = "my_resource",                -- required when there are buttons
        label = "Abe's farmhouse",               -- 60 characters
        description = "Furnished house near Valentine", -- 200 characters
        image = "nui://my_resource/images/item.png", -- optional
        fields = { { label = "Rooms", value = "5" } }, -- label 30, value 60 characters
        actions = { { label = "Visit", event = "my_resource:visit", closeInterface = true } },
    }
end)
```

#### Add buttons to the lot sheet

Each entry of `actions` above becomes a button. A button fires its event **on the server only**, for a player within 10 meters of the clerk, at most once every 2 seconds. Listen to it with `AddEventHandler`, never `RegisterNetEvent`, and check again everything that concerns your item:

```lua
AddEventHandler("my_resource:visit", function(source, listing, location)
    -- listing: copy of the lot, with its metadata; location: { id, coords } of the auction house
end)
```

#### Remove the lots of an invalid item

<Badge type="server" text="Server" /> Export `removeListings`

Removes every active lot of an item whose metadata holds all the given values, as `/auctionremove` does: the items go back to the seller's chest and the leading bid of an auction is refunded. Use it when your item lost its value (a cancelled deed, for example). A lot being bought or bid on at that moment is skipped, so keep refusing the invalid item in your own filters.

```lua
-- @param item - string: item name
-- @param match - table: metadata values the lots must hold (compared as text), never empty
-- @return integer: number of lots removed
local removed = exports.jo_auction_house:removeListings("my_item", { houseId = 42 })
```

### Actions

[Actions](/DeveloperResources/actions) run after an operation has been saved. Their callbacks do not return a replacement value.

#### <Badge type="client" text="Client" /> auctionHouseOpened
After the interface opens for the local player.

```lua
-- @param location - table: the configured auction house (id, name, npc, chest, blip)
exports.jo_auction_house:registerAction("auctionHouseOpened", function(location)
end)
```

#### <Badge type="server" text="Server" /> auctionSettled
After an auction closes for a buyer: when it ends with bids, or when a player uses buy-now. An auction ending without bids does not trigger it.

```lua
-- @param listing - table: the closed auction; listing.price is the final price
-- @param buyer - table: { identifier = string, charid = string } of the winner
-- @param buyNow - boolean: closed by buy-now
exports.jo_auction_house:registerAction("auctionSettled", function(listing, buyer, buyNow)
end)
```

#### <Badge type="server" text="Server" /> bidPlaced
After a bid was paid and saved.

```lua
-- @param listing - table: the auction with its new current bid
-- @param source - serverID of the bidder
-- @param amount - number: the bid, in the auction currency
exports.jo_auction_house:registerAction("bidPlaced", function(listing, source, amount)
end)
```

#### <Badge type="server" text="Server" /> listingActionTriggered
After a button of a lot sheet fired its event (see [Add buttons to the lot sheet](#add-buttons-to-the-lot-sheet)).

```lua
-- @param source - serverID of the player who clicked
-- @param listing - table: copy of the lot
-- @param actionIndex - integer: position of the button
exports.jo_auction_house:registerAction("listingActionTriggered", function(source, listing, actionIndex)
end)
```

#### <Badge type="server" text="Server" /> listingCancelled
After the seller cancelled a lot. Expiry and `/auctionremove` do not trigger it.

```lua
-- @param listing - table: the cancelled lot
-- @param source - serverID of the seller
exports.jo_auction_house:registerAction("listingCancelled", function(listing, source)
end)
```

#### <Badge type="server" text="Server" /> listingPublished
After a fixed-price lot or an auction was saved and its items left the seller's inventory.

```lua
-- @param listing - table: the published lot; listing.type is "direct" or "auction"
-- @param source - serverID of the seller
exports.jo_auction_house:registerAction("listingPublished", function(listing, source)
end)
```

#### <Badge type="server" text="Server" /> listingRemoved
After each lot removed by [`removeListings`](#remove-the-lots-of-an-invalid-item).

```lua
-- @param listing - table: copy of the removed lot
-- @param resource - string: the resource that called removeListings
exports.jo_auction_house:registerAction("listingRemoved", function(listing, resource)
end)
```

#### <Badge type="server" text="Server" /> listingSold
After each purchase of a fixed-price lot. On a partial purchase, `listing` holds the remaining quantity; its `status` becomes `"sold"` when nothing remains. Auctions trigger `auctionSettled` instead.

```lua
-- @param listing - table: the lot after the purchase
-- @param buyerSource - serverID of the buyer
-- @param quantity - integer: units bought
exports.jo_auction_house:registerAction("listingSold", function(listing, buyerSource, quantity)
end)
```

#### <Badge type="server" text="Server" /> moneyCollected
After the money owed was credited to the player's wallet at a chest.

```lua
-- @param source - serverID of the player
-- @param collected - table: jo.pricing copy of the amount paid
exports.jo_auction_house:registerAction("moneyCollected", function(source, collected)
end)
```

#### <Badge type="server" text="Server" /> orderClosed
When a buy order closes before being fully supplied. What it still held is returned to the buyer's chest.

```lua
-- @param order - table: the closed buy order
-- @param reason - "cancelled", "expired" or "removed" (/orderremove)
exports.jo_auction_house:registerAction("orderClosed", function(order, reason)
end)
```

#### <Badge type="server" text="Server" /> orderCreated
After a buy order was saved and its total or offered items were taken.

```lua
-- @param order - table: the posted buy order
-- @param source - serverID of the buyer
exports.jo_auction_house:registerAction("orderCreated", function(order, source)
end)
```

#### <Badge type="server" text="Server" /> orderFulfilled
After each supply. On a partial supply, `order` holds the remaining quantity; its `status` becomes `"fulfilled"` when nothing remains.

```lua
-- @param order - table: the buy order after the supply
-- @param supplierSource - serverID of the supplier
-- @param quantity - integer: units supplied
exports.jo_auction_house:registerAction("orderFulfilled", function(order, supplierSource, quantity)
end)
```

### Filters

[Filters](/DeveloperResources/filters) synchronously control permissions or replace values. Return the value expected by each filter. The `can…` filters receive `true` (`false` for `canUseAuctionHouseRemotely`): return `false` to refuse, return the value received to keep it. Another resource may have refused before yours, so keep its refusal (`if not allowed then return false end`). A filter may run several times for one operation: do not rely on side effects.

#### <Badge type="server" text="Server" /> canBuyListing
Before a fixed-price lot is paid. Also called before an auction buy-now, with the whole quantity.

```lua
-- @param allowed - boolean: true
-- @param source - serverID of the buyer
-- @param listing - table: copy of the lot
-- @param quantity - integer: units to buy
-- @return boolean
exports.jo_auction_house:registerFilter("canBuyListing", function(allowed, source, listing, quantity)
    return allowed
end)
```

#### <Badge type="server" text="Server" /> canCollectMoney
Before the money owed is collected at a chest. Refusing keeps the money owed; the filter cannot change the amount.

```lua
-- @param allowed - boolean: true
-- @param source - serverID of the player
-- @param owed - table: jo.pricing copy of the amount owed at this chest
-- @return boolean
exports.jo_auction_house:registerFilter("canCollectMoney", function(allowed, source, owed)
    return allowed
end)
```

#### <Badge type="server" text="Server" /> canCreateOrder
Before a buy order is posted and its total taken.

```lua
-- @param allowed - boolean: true
-- @param source - serverID of the buyer
-- @param data - table: { locationId, item, quantity, price, barter, duration }
--   price: jo.pricing copy of the total held, or of the offered items when barter is true
--   duration: integer, in seconds
-- @return boolean
exports.jo_auction_house:registerFilter("canCreateOrder", function(allowed, source, data)
    return allowed
end)
```

#### <Badge type="server" text="Server" /> canFulfillOrder
Before a buy order is supplied and the supplier's items taken.

```lua
-- @param allowed - boolean: true
-- @param source - serverID of the supplier
-- @param order - table: copy of the buy order
-- @param quantity - integer: units to supply
-- @return boolean
exports.jo_auction_house:registerFilter("canFulfillOrder", function(allowed, source, order, quantity)
    return allowed
end)
```

#### <Badge type="client" text="Client" /> canOpenAuctionHouse
Before the interface opens for the local player. This is a client-side convenience: the server still checks every request.

```lua
-- @param allowed - boolean: true
-- @param location - table: the configured auction house
-- @return boolean
exports.jo_auction_house:registerFilter("canOpenAuctionHouse", function(allowed, location)
    return allowed
end)
```

#### <Badge type="server" text="Server" /> canPlaceBid
Before a bid is paid.

```lua
-- @param allowed - boolean: true
-- @param source - serverID of the bidder
-- @param listing - table: copy of the auction
-- @param amount - number: the bid, in the auction currency
-- @return boolean
exports.jo_auction_house:registerFilter("canPlaceBid", function(allowed, source, listing, amount)
    return allowed
end)
```

#### <Badge type="server" text="Server" /> canPublishListing
Before a lot or an auction is published and its items leave the seller's inventory.

```lua
-- @param allowed - boolean: true
-- @param source - serverID of the seller
-- @param data - table: { locationId, item, quantity, metadata, category, price, type, buyNowPrice, expiresAt }
--   price: jo.pricing copy of the lot total (or of the items asked), or the starting price of an auction
--   type: "direct" or "auction"
--   buyNowPrice: number|nil, the buy-now price of an auction
--   expiresAt: integer, end of the lot (Unix time in seconds)
-- @return boolean
exports.jo_auction_house:registerFilter("canPublishListing", function(allowed, source, data)
    return allowed
end)
```

#### <Badge type="client" text="Client" /> canSeeAuctionHouseBlip
When the blips are created, for each auction house that has one.

```lua
-- @param allowed - boolean: true
-- @param location - table: the configured auction house
-- @return boolean
exports.jo_auction_house:registerFilter("canSeeAuctionHouseBlip", function(allowed, location)
    return allowed
end)
```

#### <Badge type="server" text="Server" /> canUseAuctionHouseRemotely
When a player farther than 10 meters from the clerk uses the auction house: by the `/auctionHouse` command and by each interface request made from a distance. It never applies to the chest.

```lua
-- @param allowed - boolean: false
-- @param source - serverID of the player
-- @param locationId - string: id of the auction house
-- @return boolean
exports.jo_auction_house:registerFilter("canUseAuctionHouseRemotely", function(allowed, source, locationId)
    return allowed
end)
```

#### <Badge type="server" text="Server" /> overwriteCommission
Replaces the commission rate of a fixed-price lot, an auction or a buy order. Called when the receipt is quoted and again at confirmation; the operation is refused if the two rates differ. The rate is rounded to three decimals, then stored with the lot or order. Lots and orders paid in items pay no commission and never call it.

```lua
-- @param rate - number: percentage, Config.commissionPercent by default
-- @param source - serverID of the seller, or of the buyer for a buy order
-- @param locationId - string: id of the auction house
-- @param item - string: item name
-- @param quantity - integer: units
-- @param price - table: jo.pricing copy of the lot total, the auction starting price or the order total
-- @return number: percentage from 0 to 100; any other value refuses the operation
exports.jo_auction_house:registerFilter("overwriteCommission", function(rate, source, locationId, item, quantity, price)
    return rate
end)
```

### Integration examples

#### Allow the remote command with an ACE permission
Players with the `jo_auction_house.remote` permission can use `/auctionHouse` from anywhere. Add `add_ace group.vip jo_auction_house.remote allow` (or another group) to your `server.cfg`.

```lua
-- server side
jo.onResourceStart("jo_auction_house", function()
    exports.jo_auction_house:registerFilter("canUseAuctionHouseRemotely", function(allowed, source, locationId)
        return allowed or IsPlayerAceAllowed(source, "jo_auction_house.remote")
    end)
end)
```

#### Lower the commission for a job
Traders pay half the commission. The same rate is returned at quote and at confirmation, so the receipt stays valid.

```lua
-- server side
jo.onResourceStart("jo_auction_house", function()
    exports.jo_auction_house:registerFilter("overwriteCommission", function(rate, source, locationId, item, quantity, price)
        if jo.framework:getJob(source) == "trader" then
            return rate / 2
        end
        return rate
    end)
end)
```

#### Keep buy orders for one job
Only merchants can post buy orders. Earlier refusals are kept.

```lua
-- server side
jo.onResourceStart("jo_auction_house", function()
    exports.jo_auction_house:registerFilter("canCreateOrder", function(allowed, source, data)
        if not allowed then return false end
        return jo.framework:getJob(source) == "merchant"
    end)
end)
```
