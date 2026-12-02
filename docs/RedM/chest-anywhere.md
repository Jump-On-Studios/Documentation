---
outline: [2,4]
---

# <img src='/images/chest.webp' /> Chest Anywhere

Documentation related to the `jo_chest` script.

Players buy a chest from a vendor, place it anywhere in the world and protect it with a 4-digit code. Anyone who knows the code can open its storage; others can try to pick its lock.

<BuyScript script="redm/chest-anywhere" />

## 1. Installation

`jo_chest` works on all frameworks compatible with `jo_libs` ([the list](/jo_libs/modules/framework-bridge/#compatible-frameworks)). It requires `jo_libs` 2.12.0 or later and [oxmysql](https://overextended.dev/oxmysql).

To install `jo_chest`:

1. Download the latest [`jo_libs`](https://github.com/Jump-On-Studios/RedM-jo_libs/releases/latest/download/jo_libs.zip) release.
2. Unzip it and place the `jo_libs` folder in your resources folder.
3. Download `jo_chest` from your [portal](https://portal.cfx.re/assets/granted-assets?search=chest).
4. Unzip it and place the `jo_chest` folder in your resources folder.
5. Start the resources in this order in your `server.cfg`:

```cfg
ensure oxmysql
ensure jo_libs
ensure jo_chest
```

:::tip 💡 No SQL file
The script creates its database table on startup.
:::

### Items

Two items are used:

- `chest`: the chest players buy and place (`Config.items.chest`). It must be **usable**: using it starts the placement.
- `lockpick`: needed to [pick the lock](#_3-lockpicking) of a chest, one is removed on each failure. Lockpicking is enabled by default. Many servers already have this item. Set `Config.lockpickItem = nil` to let players lockpick without any item, or `Config.enableLockpick = false` to remove lockpicking.

:::: tabs

::: tab Example: VORP Framework
Add the missing items to your `items` database table:

```sql
INSERT INTO `items` (`item`, `label`, `limit`, `can_remove`, `type`, `usable`, `groupId`, `desc`, `weight`)
VALUES ('chest', 'Chest', '10', '1', 'item_standard', '1', '1', 'A chest to place anywhere', '1.00');

INSERT INTO `items` (`item`, `label`, `limit`, `can_remove`, `type`, `usable`, `groupId`, `desc`, `weight`)
VALUES ('lockpick', 'Lockpick', '5', '1', 'item_standard', '0', '1', 'A handy tool used for picking locks', '0.25');
```
:::

::: tab Example: RSG Framework V2
Add the missing items to your RSG `items` file:

```lua
chest = {
    name = "chest",
    label = "Chest",
    weight = 1000,
    type = "item",
    image = "your_chest_image.png",
    unique = false,
    useable = true,
    shouldClose = true,
    description = "A chest to place anywhere"
},
lockpick = {
    name = "lockpick",
    label = "Lockpick",
    weight = 250,
    type = "item",
    image = "your_lockpick_image.png",
    unique = false,
    useable = false,
    shouldClose = false,
    description = "A handy tool used for picking locks"
},
```
:::

::::

The prompts use the [raw keys](/jo_libs/modules/raw-keys/) module. If a prompt does not react, [set the keyboard layout](/jo_libs/modules/raw-keys/client#setting-keyboard-layout).

## 2. Usage

A chest stays where it was placed, in the instance (routing bucket) of the player who placed it: a chest placed inside an instanced interior is only visible there. The keys given on this page are the default ones.

:::: tabs

::: tab 💰 Buy
1. Go to a chest vendor, shown on the map by a blip.
2. Press **E** ("Open shop") next to the vendor.
3. Select a chest type: each vendor sells its own list of chests.
4. Hold **E** to pay in dollars, or **G** to pay in gold when the chest has a gold price.

The chest item is added to your inventory. You are refunded if your inventory is full.
:::

::: tab 📦 Place
1. Use the chest item from your inventory.
2. A preview of the chest follows your mouse: aim where you want it, within 100 meters. Rotate it with the mouse wheel.
3. Hold the "Place chest" key to confirm, or the "Cancel" key to give up.
4. Choose the 4-digit code of the chest on the padlock.

The item is removed and the chest appears for every player in your instance.
:::

::: tab 🔑 Open
1. Walk up to the chest.
2. Press **E** ("Open").
3. Enter the 4-digit code on the padlock.

A right code opens the chest storage. The owner types the code too: knowing the code is what gives access. With several chests close together, the prompts have one page per chest: switch page to choose the chest.

A server can let the client remember a right code for a while (`Config.codeCacheTimeMs`, off by default), so it is not asked again.
:::

::: tab 🔓 Lockpick
Players who do not know the code can pick the lock:

1. Walk up to the chest.
2. Hold **L** ("Lockpick").
3. Play the lockpick minigame.

A success opens the chest storage once; the code stays secret. A lockpick is needed and one is lost on each failure, Escape included. See [Lockpicking](#_3-lockpicking) for the rules and the settings.
:::

::: tab 🗑️ Remove
1. Walk up to your chest.
2. Hold **X** ("Remove").

The chest goes back to your inventory. Only the player who placed it (same character) can remove it, and its storage must be empty.
:::

::::

## 3. Lockpicking

Players can pick the lock of a chest instead of typing its code, for thefts or police searches. The prompt is shown to everyone near a chest, the owner included.

### How it works

An attempt goes through three steps:

1. **The server checks** that lockpicking is enabled, that the chest exists and is in the player's instance, that the player holds `Config.lockpickItem`, then asks the [`canLockpickChest`](#canlockpickchest) filter. If refused, nothing happens.
2. **The player plays the minigame**: `Config.lockpickMinigame(chest)`, run on the player's client. By default, the lockpick minigame of `jo_libs`.
3. **The server records the result** and fires the [`chestLockpicked`](#chestlockpicked) action. On a failure, one `Config.lockpickItem` is removed (if the player still has one). On a success, the chest storage opens **once**, through the [`canOpenChestInventory`](#canopenchestinventory) filter like after a right code.

An attempt expires 2 minutes after the server accepted it: a result sent later is ignored, without removing an item or firing the action. A refused attempt costs nothing.

- Canceling the minigame (Escape) or an error in a custom minigame counts as a failure.
- An attempt is used once: it cannot be replayed, nor used on another chest.
- If the chest is removed, or the player changes instance, during the minigame, the attempt is refused: nothing opens and no item is removed.
- A lockpick cannot start while the code padlock is open.

:::warning
The minigame runs on the player's computer: the server cannot verify its result, and a modified client could claim a success. The server does check who may try, the item, the instance, and that each attempt opens the chest only once.
:::

### Settings

The lockpick settings are in `lockpick.lua` (see [Configuration](#_4-configuration)), and its key in `global.lua` (`Config.keys.lockpick`). They are changed as explained in [the config folder](/DeveloperResources/scripts-configuration/config-folder).

- `Config.enableLockpick`: `false` removes lockpicking: the prompt is hidden and the server refuses every attempt.
- `Config.lockpickItem`: the item needed to start, one removed on each failure; `nil` for no item.
- `Config.lockpickMinigame`: the minigame, see below.

### Change the difficulty

The default minigame is [`jo.minigame.lockpick`](/jo_libs/modules/minigame/client) of `jo_libs`. Pass it options to change its difficulty, for example harder big chests:

```lua
-- config/custom/lockpick.lua
Config.lockpickMinigame = function(chest)
    local big = chest.label == "Big Chest"
    return jo.minigame.lockpick({
        pins = 2,                      -- lockpicks available before the attempt fails
        solvePadding = big and 2 or 5, -- angle tolerance in degrees: lower is harder
        pinDamage = big and 30 or 15,  -- damage when forcing at a wrong angle
    }) == "success"
end
```

Other options: `pinHealth`, `pinDamageInterval`, `maxDistFromSolve`, `cylRotSpeed`, `animPostFx` (`false` to remove the screen effect) and `onPinBroken`. The function receives the chest as the client knows it: `id`, `label`, `description`, `location`, `model` and `instance`. `jo.minigame.lockpick` returns `"success"`, `"failed"`, `"canceled"` or `"busy"`: only `"success"` is a success.

Do not remove items in `onPinBroken`: the script already removes `Config.lockpickItem` on a failure.

### Replace the minigame

`Config.lockpickMinigame(chest)` runs on the client. It waits for the player and must **return `true` on success**: any other value, or an error, is a failure. It must return within 2 minutes, or the attempt expires: give your minigame a time limit. The examples below use an invented `my_minigames` resource: adapt them to the API of your minigame.

::: code-group

```lua [Export returning the result]
-- config/custom/lockpick.lua
Config.lockpickMinigame = function(chest)
    return exports.my_minigames:lockpick("normal") == true
end
```

```lua [Callback]
-- config/custom/lockpick.lua
Config.lockpickMinigame = function(chest)
    local result, finished = promise.new(), false
    local function finish(success)
        if finished then return end
        finished = true
        result:resolve(success == true)
    end
    exports.my_minigames:startLockpick({
        difficulty = 3,
        onFinish = finish,
    })
    -- Never wait forever: a failure after 100 seconds (close your minigame here if its API allows it)
    SetTimeout(100000, function() finish(false) end)
    return Citizen.Await(result)
end
```

```lua [Event]
-- config/custom/lockpick.lua
Config.lockpickMinigame = function(chest)
    local result, finished = promise.new(), false
    local function finish(success)
        if finished then return end
        finished = true
        result:resolve(success == true)
    end
    local handler = AddEventHandler("my_minigames:lockpickFinished", finish)
    TriggerEvent("my_minigames:openLockpick", { level = 3 })
    SetTimeout(100000, function() finish(false) end) -- never wait forever
    local success = Citizen.Await(result)
    RemoveEventHandler(handler)
    return success
end
```

:::

If the player changes instance during the minigame, the `jo_libs` minigame is canceled; a replacement minigame must handle it itself.

### Restrict who can lockpick

The [`canLockpickChest`](#canlockpickchest) filter runs on the server before the minigame, once per attempt. Keep the value received when you do not refuse:

```lua
-- server side of your resource, with jo_libs
local lastAttempt = {}

jo.onResourceStart("jo_chest", function()
    exports.jo_chest:registerFilter("canLockpickChest", function(canLockpick, source, chestId)
        if not canLockpick then return false end
        -- No lockpicking for doctors
        if jo.framework:getJob(source) == "doctor" then return false end
        -- One attempt every 30 seconds per player
        if lastAttempt[source] and GetGameTimer() - lastAttempt[source] < 30000 then return false end
        lastAttempt[source] = GetGameTimer()
        return true
    end)
end)
```

### React to an attempt

The [`chestLockpicked`](#chestlockpicked) action runs on the server at the end of each attempt, success or failure:

```lua
-- server side of your resource, with jo_libs
jo.onResourceStart("jo_chest", function()
    exports.jo_chest:registerAction("chestLockpicked", function(source, chest, success)
        if success then
            -- Alert the police with your dispatch script
            TriggerEvent("my_dispatch:alert", "A chest was broken into", chest.location.xyz)
        end
    end)
end)
```

A canceled minigame arrives as a failure (`success = false`). If your minigame manages the lockpick items itself, set `Config.lockpickItem = nil` so the script removes nothing more.

### Disable lockpicking

```lua
-- config/custom/lockpick.lua
Config.enableLockpick = false
```

## 4. Configuration

<ScriptConfig scriptPath="redm/chest-anywhere" />

The chest types (`chests.lua`) define the model, the prices and the storage of each chest; the `default` type is used for an unknown type and must not be removed. Each vendor of `shops.lua` lists the types it sells.

## 5. FAQ

:::details The prompts are not working!
1. **Keyboard layout**: the script uses the [raw keys](/jo_libs/modules/raw-keys/) module: [set the keyboard layout](/jo_libs/modules/raw-keys/client#setting-keyboard-layout).
2. **Key conflicts**: another resource may use the same key. Change the keys in `global.lua` (copy it into `config/custom/`).
3. **Distance**: get closer. The chest prompts show within 1.5 meters (`Config.distanceShowChestPrompt`).
4. **Installation**: check that your framework is [compatible with jo_libs](/jo_libs/modules/framework-bridge/#compatible-frameworks) and that `jo_libs` starts before `jo_chest`.
:::

:::details I cannot see my chest
A chest is only visible in the instance where it was placed. If you placed it inside an instanced interior (a house, for example), go back there.
:::

:::details A player forgot the code of their chest
There is no way to change the code in game. The code is stored in the `code` column of the `jo_chest` database table; the chest can also be [lockpicked](#_3-lockpicking).
:::

:::details Can I rename the chest item or give chests from another script?
Set the item name in `Config.items.chest` (`global.lua`). Give chests from your own scripts with the [`giveChest`](#givechest) export: the item gets the metadata of the chest type.
:::

## 6. For developers

Every hook is registered on the server from your own resource with the exports of `jo_chest`: `exports.jo_chest:registerAction(name, callback)` and `exports.jo_chest:registerFilter(name, callback)`. `source` is the player who triggered the operation. In the actions and in the filters that receive a `chest` from the server, it is the chest as the server holds it: `id`, `identifier` and `charid` (owner), `chestKey`, `label`, `description`, `location` (`vector4`), `instance` and `storage`. Do not modify it.

:::warning Restarting jo_chest
The hooks are stored by `jo_chest`: they are lost when `jo_chest` restarts alone. With `jo_libs` in your resource, register them in `jo.onResourceStart("jo_chest", function() ... end)`, as in the [integration examples](#integration-examples), so they are registered again. The examples that use `jo.framework` need `jo_libs` in your resource (`@jo_libs/init.lua` and the `framework-bridge` module).
:::

### Actions

[Actions](/DeveloperResources/actions) run at specific points of the script. Their callbacks do not return a replacement value.

#### <Badge type="server" text="Server" /> chestBought
After a chest was paid and its item given.

```lua
-- @param source - serverID of the buyer
-- @param chestKey - string: key of the chest in Config.chests
-- @param moneyType - "money" or "gold"
-- @param price - number: amount paid (after the chestPrice filter)
exports.jo_chest:registerAction("chestBought", function(source, chestKey, moneyType, price)
end)
```

#### <Badge type="server" text="Server" /> chestCodeChecked
After each code entered on a chest, right or wrong, before the storage opens. Useful to log or alert on wrong codes.

```lua
-- @param source - serverID of the player
-- @param chest - table: the chest
-- @param isValid - boolean: the code is right (after the isCheckCodeValid filter)
exports.jo_chest:registerAction("chestCodeChecked", function(source, chest, isValid)
end)
```

#### <Badge type="server" text="Server" /> chestLockpicked
At the end of each lockpick attempt, success or failure (a canceled minigame is a failure), before the storage opens.

```lua
-- @param source - serverID of the player
-- @param chest - table: the chest
-- @param success - boolean: the lock was picked
exports.jo_chest:registerAction("chestLockpicked", function(source, chest, success)
end)
```

#### <Badge type="server" text="Server" /> chestOpened
When the chest storage opens for a player, one second after the right code or the picked lock.

```lua
-- @param source - serverID of the player
-- @param chest - table: the chest
-- @param method - "code" or "lockpick"
exports.jo_chest:registerAction("chestOpened", function(source, chest, method)
end)
```

#### <Badge type="server" text="Server" /> chestPlaced
After a chest was placed: saved in the database and shown to the players.

```lua
-- @param source - serverID of the player who placed it
-- @param chest - table: the new chest
exports.jo_chest:registerAction("chestPlaced", function(source, chest)
end)
```

#### <Badge type="server" text="Server" /> chestRemoved
After a chest was removed: deleted with its storage, and its item given back.

```lua
-- @param source - serverID of the owner
-- @param chest - table: the removed chest
exports.jo_chest:registerAction("chestRemoved", function(source, chest)
end)
```

### Filters

[Filters](/DeveloperResources/filters) synchronously control permissions or replace values. Return the value expected by each filter. The `can…` filters and `isCheckCodeValid` receive the decision of the script first: return `false` to refuse, return the value received to keep the decision of the script. Returning `true` can allow what the script refused, so do it only for players you trust (an admin, for example).

#### <Badge type="server" text="Server" /> canBuyChest
Before a chest is paid.

```lua
-- @param canBuy - boolean: true
-- @param source - serverID of the buyer
-- @param chestKey - string: key of the chest in Config.chests
-- @return boolean
exports.jo_chest:registerFilter("canBuyChest", function(canBuy, source, chestKey)
    return canBuy
end)
```

#### <Badge type="server" text="Server" /> canLockpickChest
Before a lockpick attempt starts, once per attempt (see [Restrict who can lockpick](#restrict-who-can-lockpick)).

```lua
-- @param canLockpick - boolean: true (lockpicking enabled, chest in the player's instance, item held)
-- @param source - serverID of the player
-- @param chestId - number: id of the chest
-- @return boolean
exports.jo_chest:registerFilter("canLockpickChest", function(canLockpick, source, chestId)
    return canLockpick
end)
```

#### <Badge type="server" text="Server" /> canOpenChestInventory
Before the chest storage opens, after a right code or a picked lock. A refusal notifies "Not allowed" and nothing opens; a picked lock still counts as used.

```lua
-- @param canOpen - boolean: true
-- @param source - serverID of the player
-- @param chest - table: the chest
-- @param method - "code" or "lockpick"
-- @return boolean
exports.jo_chest:registerFilter("canOpenChestInventory", function(canOpen, source, chest, method)
    return canOpen
end)
```

#### <Badge type="server" text="Server" /> canOpenShop
Before the menu of a vendor opens.

```lua
-- @param canOpen - boolean: true
-- @param source - serverID of the player
-- @param shop - table: the vendor, from Config.shops
-- @return boolean
exports.jo_chest:registerFilter("canOpenShop", function(canOpen, source, shop)
    return canOpen
end)
```

#### <Badge type="server" text="Server" /> canPlaceChest
Before a chest is placed, before its item is removed.

```lua
-- @param canPlace - boolean: true
-- @param source - serverID of the player
-- @param metadata - table: chestKey, label, description, model, storage
-- @param coords - vector3: position of the chest
-- @param heading - number: heading of the chest
-- @return boolean
exports.jo_chest:registerFilter("canPlaceChest", function(canPlace, source, metadata, coords, heading)
    return canPlace
end)
```

#### <Badge type="server" text="Server" /> canRemoveChest
Before a chest is removed. Its storage must still be empty.

```lua
-- @param isOwner - boolean: the player placed this chest (same character)
-- @param source - serverID of the player
-- @param chest - table: the chest as sent by the client, only its id is reliable
-- @return boolean
exports.jo_chest:registerFilter("canRemoveChest", function(isOwner, source, chest)
    return isOwner
end)
```

#### <Badge type="server" text="Server" /> canUseChest
When a player uses a chest item, before the placement starts.

```lua
-- @param canUse - boolean: true
-- @param source - serverID of the player
-- @param metadata - table: chestKey, label, description, model, storage
-- @return boolean
exports.jo_chest:registerFilter("canUseChest", function(canUse, source, metadata)
    return canUse
end)
```

#### <Badge type="server" text="Server" /> chestPrice
The price of a chest, before the payment. The returned amount is the one paid, and refunded if the item cannot be given.

```lua
-- @param price - number: price of Config.chests for this currency
-- @param source - serverID of the buyer
-- @param chestKey - string: key of the chest in Config.chests
-- @param moneyType - "money" or "gold"
-- @return number
exports.jo_chest:registerFilter("chestPrice", function(price, source, chestKey, moneyType)
    return price
end)
```

#### <Badge type="server" text="Server" /> chestStorage
The capacity of the chest storage, read each time it opens.

```lua
-- @param storage - table: a copy of the storage of the chest type (maxWeight, maxSlots...)
-- @param source - serverID of the player opening it
-- @param chest - table: the chest
-- @return table
exports.jo_chest:registerFilter("chestStorage", function(storage, source, chest)
    return storage
end)
```

#### <Badge type="server" text="Server" /> isCheckCodeValid
After a code was compared to the code of the chest.

```lua
-- @param isValid - boolean: the code is right
-- @param source - serverID of the player
-- @param code - the code entered
-- @param chest - table: the chest as sent by the client, only its id is reliable
-- @return boolean
exports.jo_chest:registerFilter("isCheckCodeValid", function(isValid, source, code, chest)
    return isValid
end)
```

### Exports

#### <Badge type="server" text="Server" /> giveChest
Gives a chest item to a player, with the metadata of its type.

```lua
-- @param source - serverID of the player
-- @param chestKey - string: key of the chest in Config.chests (default if unknown)
-- @return the result of giving the item through your framework
exports.jo_chest:giveChest(source, chestKey)
```

### Integration examples

#### Alerts and logs

Alert the police on each picked lock, and log wrong codes and openings:

```lua
-- server side of your resource, with jo_libs
jo.onResourceStart("jo_chest", function()
    exports.jo_chest:registerAction("chestLockpicked", function(source, chest, success)
        if success then
            TriggerEvent("my_dispatch:alert", "A chest was broken into", chest.location.xyz)
        end
    end)

    exports.jo_chest:registerAction("chestCodeChecked", function(source, chest, isValid)
        if not isValid then
            print(("[chest] wrong code by %s on chest %s"):format(GetPlayerName(source), chest.id))
        end
    end)

    exports.jo_chest:registerAction("chestOpened", function(source, chest, method)
        print(("[chest] %s opened chest %s (%s)"):format(GetPlayerName(source), chest.id, method))
    end)
end)
```

#### Job discount

```lua
-- server side of your resource, with jo_libs
jo.onResourceStart("jo_chest", function()
    -- 20% off for traders, in dollars only
    exports.jo_chest:registerFilter("chestPrice", function(price, source, chestKey, moneyType)
        if moneyType == "money" and jo.framework:getJob(source) == "trader" then
            return math.floor(price * 0.8 * 100) / 100
        end
        return price
    end)
end)
```

#### Customize lockpicking

See [Lockpicking](#_3-lockpicking): [change the difficulty](#change-the-difficulty), [replace the minigame](#replace-the-minigame), [restrict who can lockpick](#restrict-who-can-lockpick), [react to an attempt](#react-to-an-attempt) and [disable lockpicking](#disable-lockpicking).
