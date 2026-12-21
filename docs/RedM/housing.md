---
outline: [2,4]
---

# :house: Housing

Documentation related to the `jo_housing` script.

Players buy or rent houses, furnish them, share them with other players and pay an optional recurring tax. Three kinds of houses can be created in game: **Shell** houses (a ready-made interior spawned for the player), **MLO** houses (an existing game interior with its doors) and **Zone** houses (an area drawn on the map).

<BuyScript script="redm/housing" />

## 1. Installation

`jo_housing` works on all frameworks compatible with `jo_libs` ([the list](/jo_libs/modules/framework-bridge/#compatible-frameworks)). It requires `jo_libs` 2.17.0 or later and [oxmysql](https://overextended.dev/oxmysql).

To install `jo_housing`:

1. Download the latest [`jo_libs`](https://github.com/Jump-On-Studios/RedM-jo_libs/releases/latest/download/jo_libs.zip) release.
2. Unzip it and place the `jo_libs` folder in your resources folder.
3. Download `jo_housing` from your [account](https://jumpon-studios.com/account).
4. Unzip it and place **both** `jo_housing` **and** `jo_housing_interiors` in your resources folder.
5. Start the resources in this order in your `server.cfg` (`jo_housing_interiors` is started automatically as a dependency of `jo_housing`):

```cfg
ensure oxmysql
ensure jo_libs
ensure jo_housing
```

:::tip 💡 No SQL file
The script creates and updates all its database tables on startup.
:::

### Items

Two items may be needed in your inventory:

- `house_key`: only if you enable the [key mode](#key-mode-or-access-list) (`Config.enableKeyMode`).
- `house_deed`: the [title deed](#title-deed) item, needed while `Config.enableTitleDeed` is on (default). It must be usable.
- `lockpick`: needed to [pick a lock](#_3-lockpicking), one is removed on each failure. Lockpicking is enabled by default. Many servers already have this item. Set `Config.lockpickItem = nil` to let players lockpick without any item, or `Config.enableLockpick = false` to remove lockpicking.

:::: tabs

::: tab Example: VORP Framework
Add the missing items to your `items` database table:

```sql
INSERT INTO `items` (`item`, `label`, `limit`, `can_remove`, `type`, `usable`, `groupId`, `desc`, `weight`)
VALUES ('house_key', 'House key', '10', '1', 'item_standard', '0', '1', 'A house key', '0.10');

INSERT INTO `items` (`item`, `label`, `limit`, `can_remove`, `type`, `usable`, `groupId`, `desc`, `weight`)
VALUES ('house_deed', 'House title deed', '10', '1', 'item_standard', '1', '1', 'A house title deed', '0.10');

INSERT INTO `items` (`item`, `label`, `limit`, `can_remove`, `type`, `usable`, `groupId`, `desc`, `weight`)
VALUES ('lockpick', 'Lockpick', '5', '1', 'item_standard', '0', '1', 'A handy tool used for picking locks', '0.25');
```
:::

::: tab Example: RSG Framework V2
Add the missing items to your RSG `items` file:

```lua
house_key = {
    name = "house_key",
    label = "A house key",
    weight = 0,
    type = "item",
    image = "your_key_image.png",
    unique = true,
    useable = false,
    shouldClose = false,
    description = "A house key"
},
house_deed = {
    name = "house_deed",
    label = "House title deed",
    weight = 0,
    type = "item",
    image = "your_deed_image.png",
    unique = true,
    useable = true,
    shouldClose = true,
    description = "A house title deed"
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

### Integrations to connect

:::danger 🔗 Stable, wagon and wardrobe
**Stable, wagon and wardrobe** are not included. Connect them to your other scripts with `Config.openStable`, `Config.openWagon` and `Config.openWardrobe`: see [Connect wardrobe, stable and wagon](#connect-wardrobe-stable-and-wagon).
:::

The prompts use the [raw keys](/jo_libs/modules/raw-keys/) module. If a prompt does not react, [set the keyboard layout](/jo_libs/modules/raw-keys/client#setting-keyboard-layout).

## 2. Usage

| House type | What it is | How players get in |
| --- | --- | --- |
| **Shell** | A ready-made interior (propset) from the [gallery](#_4-interior-gallery), spawned for the player at the place chosen by the admin. | From the front door marker, the player is teleported into a private instance of the interior. |
| **MLO** | An existing interior of the map. | Through its doors, registered by the admin. Players walk in once a door is open. |
| **Zone** | An area drawn on the map, with its doors. | Same as MLO houses. |

MLO and Zone houses share the same outside flow: buy menu, door menu, quick door prompt, inside / outside detection and build mode. The keys given on this page are the default ones.

### For administrators

Houses are created and managed in game with the `/houseManager` command.

:::warning 🔒 Restrict the admin tools
By default, any player can open `/houseManager`. Restrict it, and the server actions behind it, as shown in [Restrict house administration](#restrict-house-administration).
:::

:::: tabs

::: tab 🔨 Create
1. Use the `/houseManager` command.
2. Select **Create a new house**, then choose the type: `Shell`, `MLO` or `Zone`.
3. Fill in the settings common to every type, then the settings of the type (below).
4. Press the "Create House" key when every required field is set. For `MLO` and `Zone` houses, go outside the house first.

##### Common settings

- **Name**: the name shown to players.
- **Contract type**: one-time **sale** or **rent**. For a rent, choose **daily** or **weekly** periods.
- **Price**: a [price group](/DeveloperResources/price-generator). Each option can cost money, gold, ROL or items, and several options can be offered (`OR`): the buyer chooses one.
- **House tax** (sale houses only): enable a recurring [tax](#house-tax), with its price and, in the rolling schedule, its period in days.
- **Features**:
  - **Stable**: place the stable marker and the spawn point of the horses.
  - **Storage**: enable the storage and set its maximum weight and number of slots. The owner places it in [build mode](#build-mode).
  - **Wagon**: place the wagon marker and the spawn point of the wagons.
  - **Dressing room**: enable the wardrobe. The owner places it in build mode.

##### Shell houses

- **Category**, **Rooms amount** and **Interior**: choose an interior of the [gallery](#_4-interior-gallery).
- **Shell location**: place the interior in the world (out of sight, players are teleported into it).
- **Front door location**: place the entrance marker.
- **Visit mode** (R): preview the interior before validating.

> [!TIP] 💡 Several flats behind one door
> Houses created with the same front door location are grouped in one location menu: this creates a building with several flats behind one entrance. The units are listed by name.

##### MLO houses

- **Interior**: go inside the MLO and press `Enter` to set it.
- **Add doors**: while this item is selected, walk around the house and register its doors. Every registered door is an access point: it shows the prompt and the marker (if enabled), and it is used by the door menu and the quick door prompt.

##### Zone houses

- **Zone**: add the points of the area with the zone creator. The zone is also used to detect when a player is inside, to keep build mode inside the house and to validate furniture placement.
- **Add doors**: same as MLO houses.

##### Validation

The house cannot be created until:

- the name is set;
- `Shell`: an interior, the shell location and the front door location are set;
- `MLO`: the interior is set and at least one door is registered;
- `Zone`: the zone is set and at least one door is registered;
- when enabled, the stable and the wagon both have their marker and spawn point;
- prices are not negative.
:::

::: tab ✏️ Update
1. Use the `/houseManager` command and select **Manage houses**.
2. Choose the house and press "Edit House" (E).
3. Change the settings and press "Update House". Nothing is saved if nothing changed.

Some settings cannot be changed after creation:

- <Badge type="tip" text="Shell" />: category, rooms amount, interior and house type.
- <Badge type="tip" text="MLO" />: house type and interior.
- <Badge type="tip" text="Zone" />: house type.

Visit mode is available while editing a Shell house.
:::

::: tab 🗑️ Delete or remove owner
In `/houseManager` > **Manage houses**, choose the house, then:

- **Delete House** (hold R for 2 seconds): the house is permanently deleted with all its data (owner, furniture, access list, resale listing). Players inside are taken out, and the doors of an MLO or Zone house are opened.
- **Remove Owner** (hold X for 2 seconds, only on an owned house): the house goes back on the market. Its furniture and access list are kept.
:::

::::

### For players

##### Your house

:::: tabs

::: tab 🔍 Visit
1. Find the houses with their map blips, then go to a front door.
2. Press "Open House Menu" (E) to open the menu of this entrance.
3. If several houses share the entrance, choose one: the menu shows its price, contract type and features.
4. A `Shell` house without owner can be visited before buying: press "Visit House" (R). The visit shows the empty interior, without furniture or management menu.
:::

::: tab 💰 Buy or rent
1. Open the menu of the house: the front door menu for a `Shell` house, the buy menu at a door for an unowned `MLO` or `Zone` house.
2. If the house has several price options, press "Switch price" (B) to choose the one to pay.
3. For a rent, choose the number of days or weeks with the slider.
4. Hold "Buy house" / "Rent house" (ENTER) for 1 second.

The buyer receives a house key in [key mode](#key-mode-or-access-list). A taxed house comes with its first tax period already paid.
:::

::: tab 📅 Rent and tax
##### Rent

A rent must be renewed before it ends: open the house menu, then **Manage my house** > **Pay Rent**. The new period starts from the current end of the rent. The house menu shows the rent status:

- 🟢 Green: plenty of time left.
- 🟠 Orange: the rent ends soon (less than 24 hours).
- 🔴 Red: the rent is over and the grace period has started.

When the grace period is over, the tenant loses the house and it goes back on the market. This is checked the next time the house is looked at (house menu opened, rent status requested, rent paid), not at the exact end of the grace period. The furniture is kept.

##### House tax

The tax is an optional recurring payment of houses **for sale**; rented houses are never taxed. In the house menu, **Manage my house** > **Pay House Tax** shows the date until which the tax is paid (`Tax Paid Until`) and lets the owner pay one or several periods, up to the advance limit set by the server. If the tax has several price options, "Switch price" (B) chooses the one to pay. Paying early extends the paid period; paying late starts from today, so a missed period is never charged twice. See [House tax](#house-tax) for the schedules and the eviction.
:::

::: tab 🚪 Enter
##### Shell houses

1. At the front door, hold "Enter House" (ENTER).
2. You are teleported into your private instance of the interior.
3. Near the inside door, press "Open House Menu" (E) to manage the house, or hold "Leave House" (R) to go out.

##### MLO and Zone houses

1. At a registered door, press E to open the door menu. Depending on your access, it shows: **Open / Close the door**, **Manage my house**, **Enter build mode**, **Knock on House** and [Lockpick the door](#_3-lockpicking).
2. Close to a door you may open, the quick door prompt (ENTER) opens or closes the nearest door without the menu. Its label switches between "Open door" and "Close door".
3. Door states are synchronized between players. A double door opens and closes both leaves.

Who may enter or toggle the doors depends on the [access settings](#key-mode-or-access-list). In key mode, the house key item used from the inventory near a door of the house also opens or closes it.

##### House features

- **Storage**: near the storage, press "Open Storage" (E).
- **Dressing room**\*: near the dressing location, press E.
- **Stable**\* and **Wagon**\*: use the markers outside the house.

\* Not included: the server connects them to its own scripts ([how](#connect-wardrobe-stable-and-wagon)).
:::

::: tab 🛠️ Furnish
##### Build mode

1. Open the menu of your house: the inside menu of a `Shell` house, or the door menu of an `MLO` / `Zone` house.
2. Select **Enter build mode**. For `MLO` and `Zone` houses, it is only available while you are inside the house.
3. In build mode:
   - "Add Furnitures" (A): buy and place furniture.
   - "Edit Furnitures" (E): move, duplicate or delete furniture.
   - Set the storage (O) and dressing room (K) locations, if the house has them (owner only).
4. Hold "Leave Build Mode" (R) to exit.

Build mode is open to the owner and to the players allowed to add or edit furniture ([permissions](#key-mode-or-access-list)). Furniture is kept inside the house: around the interior of a `Shell`, inside the interior of an `MLO`, inside the area of a `Zone` (its boundaries are shown during build mode). Leaving the house closes build mode. Opening build mode in an `MLO` closes its doors.

Each interior has a maximum number of furniture items, set in the configuration.
:::

::::

##### Sharing, selling and other houses

:::: tabs

::: tab 🔐 Share
The way a house is shared depends on the server: see [Key mode or access list](#key-mode-or-access-list).

##### Access list (key mode off)

1. In the house menu, select **Manage my house** > **Manage Access**.
2. Choose who has access:
   - **Only me**: only the owner enters.
   - **List**: the owner and the players of the access list enter and use the doors of an `MLO` / `Zone` house.
   - **Everyone**: any player enters and uses the doors.
3. Add or remove players of the access list. Select a player to set their permissions:
   - Can access storage
   - Can access wardrobe
   - Can add furniture
   - Can edit furniture (move and delete; it also allows adding furniture)

Storage and wardrobe permissions apply when the house is set to **List** or **Everyone**: with **Only me**, only the owner opens them. With **Everyone**, any player enters, but only the players of the access list get their permissions. Changes apply immediately to online players, inside or outside the house.

##### Keys (key mode on)

1. In the house menu, select **Manage my house** > **Manage Access**.
2. **Who has access**:
   - **Anyone with a key**: players holding a valid key of the house enter and toggle its doors.
   - **Everyone**: any player enters and toggles the doors, without a key.
3. **Key holders permissions**: choose what key holders may do (storage, wardrobe, add furniture, edit furniture), then **Save**. By default, key holders open the storage and the wardrobe and cannot touch the furniture. Changes apply immediately, even to key holders inside the house.
4. **Buy a new key**: buy a copy to give to another player.
5. **Change lock**: every existing key stops working, **the owner's included**. Buy a new key afterwards.

All the keys of a house are identical, so the key holders permissions apply to everyone holding one. The owner keeps their rights (management, storage, wardrobe, build mode) without a key, but needs one to enter and to toggle the doors, unless the house is set to **Everyone**.

If a change is not allowed, the player receives an error notification.
:::

::: tab 👥 Visitors
1. A visitor knocks on an owned house: "Knock on House" (K) at the front door of a `Shell` house, or **Knock on House** in the door menu of an `MLO` / `Zone` house.
2. `Shell`: the players inside who have access receive a notification and can let the visitor in directly.
3. `MLO` / `Zone`: the players inside are told someone is at the door and go open it.

For a permanent access, add the player to the access list or give them a key.
:::

::: tab 📤 Transfer or sell
In the house menu, **Manage my house** offers, depending on the server settings:

- **Transfer House**: enter the server ID of the player who receives the house. The rent end date and the keys are kept: existing key copies keep working until the lock is changed. A taxed house starts a new paid tax period.
- **Leave house**:
  - for a house **for sale**: sell it back to the market at once. The owner is refunded a share of the price paid;
  - for a **rented** house: end the rent, without refund.

  In both cases, the furniture is removed.
- **List House for Resale** (sale houses only): set your own prices and choose to keep or remove the furniture. The house goes back on the market at once at these prices, and you are no longer its owner. When another player buys it, the price they pay is sent to you, or kept until your next connection if you are offline.
- **Get the title deed** (sale houses only): turn the house into an item you can sell, for example at the [Auction House](/RedM/auction-house), or give. Whoever uses it becomes the owner: see [Title deed](#title-deed).

The access list of a house is not cleared when its owner changes.
:::

::: tab 🔓 Lockpick
Players can pick the lock of a house they cannot open:

- **Shell house**: at the front door, hold "Lockpick the door" (L), next to "Knock on House". A success teleports you inside.
- **MLO or Zone house**: in the door menu of a closed door, select **Lockpick the door**. A success opens the door, which stays open.
- **Storage**: inside a house that is not yours, near a storage you have no permission to open, hold "Lockpick the storage" (L). A success opens it once.

A lockpick is needed and one is lost on each failure. See [Lockpicking](#_3-lockpicking) for the rules and the settings.
:::

::::

#### Key mode or access list

`Config.enableKeyMode` chooses how houses are shared on the server. Changing it needs a restart of the resource.

| | Access list (`false`, default) | Key mode (`true`) |
| --- | --- | --- |
| Shared with | Players added by the owner in **Manage Access** | Anyone holding a key item of the house |
| Permissions | Set player by player (storage, wardrobe, add furniture, edit furniture) | Set once for every key holder |
| Owner without a key | Enters and uses everything | Keeps the management, storage, wardrobe and build mode, but needs a key to enter and toggle doors (unless **Everyone**) |
| Revoking | Remove the player from the list | **Change lock**: every key stops working |
| Item needed | None | `house_key` ([installation](#items)) |

The buyer of a house receives a key in key mode. Houses created before key mode was enabled keep their setting: **Only me** and **List** both behave as **Anyone with a key**.

#### House tax

The tax applies to houses for sale on which the admin enabled it. The owner pays it from the house menu ([how](#for-players)).

| Schedule | `Config.taxSchedule` | A period is | Due |
| --- | --- | --- | --- |
| Rolling (default) | `"rolling"` | The number of days set on the house | Each house on its own date, counted from its purchase |
| Monthly | `"monthly"` | One calendar month | Every house on the same day of the month (`Config.taxDueDayOfMonth`), at midnight server time |

- Buying, receiving by transfer or enabling the tax on an owned house gives a first paid period. In the monthly schedule, the period up to the next due day is either added at prorata to the first payment, or offered up to that day (`Config.taxProrateFirstMonth`). Example, due on the 1st, house bought on November 20th with prorata: paid until December 20th; paying one month then covers December 20th to February 1st, at 1.39 times the monthly price.
- The owner can pay ahead up to a limit (in days for the rolling schedule, in months for the monthly one). Once the due date is reached, one period can always be paid, as long as the owner is not evicted.
- The house menu shows the tax status: 🟢 paid, 🟠 due soon (warning period), 🔴 overdue within the grace period, **eviction suspended** (by the [`canEvictForUnpaidTax`](#canevictforunpaidtax) filter) or **eviction processed**.
- When the grace period is over, the owner is evicted: notified if online, occupants taken out, furniture and resale listing removed, house back on the market. Evictions are checked when the resource starts and when the house menus are opened.
- A new buyer or a transferee never inherits the tax debt of the previous owner.

The amounts, periods and limits are in the configuration (`tax.lua`).

#### Title deed

The owner of a house **for sale** can turn it into an item, the title deed, and sell or give it like any item. Whoever uses it becomes the owner.

1. In the house menu, **Manage my house** > **Get the title deed** (hold Enter 1 s). The deed may have a price.
2. While the deed is out, the owner still lives in the house, but its furniture is locked and the house can be neither sold back, transferred, listed for resale nor rented. Nobody else can buy or visit it.
3. The player who uses the deed from their inventory becomes the owner: the furniture and the storage are kept, the access list is cleared and the lock changes. An overdue tax must be paid at that moment.

The owner cancels the deed by using it, or with **Cancel the title deed** while carrying it. An admin cancels it with T in `/houseManager`, or with `/cancelHouseDeed <house id>` from the server console or with the ACE permission `jo_housing.admin`. The house ID is written on the deed. A deed expires after `Config.titleDeedValidityDays`; a cancelled or expired deed is worthless.

##### At the Auction House

With the [Auction House](/RedM/auction-house) running, a deed sells there with a sheet describing the house and two buttons:

- **Show on map**: a route and a temporary blip to the house.
- **Visit**: the player visits the house in a private instance for a few minutes, then comes back to the counter (hold R, leave the house, or wait). Storage, wardrobe, build mode and doors are not available during the visit.

Deeds that would expire before the end of the sale, deeds asked or offered in barter and buy orders of deeds are refused. The lots of a cancelled or expired deed are removed.

## 3. Lockpicking

Players can pick the lock of an owned house they cannot open, for burglaries or police raids. It works the same in key mode and with the access list.

### How it works

| Target | Where | A success |
| --- | --- | --- |
| Door of a `Shell` house | "Lockpick the door" (hold L) at the front door, next to "Knock on House" | Teleports the player inside, once |
| Door of an `MLO` or `Zone` house | **Lockpick the door** in the door menu, when the nearest door is closed | Opens this door (and its other leaf), which stays open until someone closes it |
| Storage of any house | "Lockpick the storage" (hold L) near the storage, for players who are not the owner and have no storage permission | Opens the storage once |

An attempt goes through three steps:

1. **The server checks** that lockpicking is enabled, that the house has an owner (and a storage for a storage attempt), that the player holds `Config.lockpickItem`, then asks the [`canLockpickDoors`](#canlockpickdoors) or [`canLockpickStorage`](#canlockpickstorage) filter. If refused, nothing happens.
2. **The player plays the minigame**: `Config.lockpickMinigame(house, target)`, run on the player's client. By default, the lockpick minigame of `jo_libs`.
3. **The server records the result** and fires the [`houseLockpicked`](#houselockpicked) action. On a failure, one `Config.lockpickItem` is removed (if the player still has one). On a success, the player may open a door or the storage of this house **once**, within 10 seconds: the client does it right away. The usual filters (`canEnterHouse`, `canToggleHouseDoor`, `canOpenHouseStorage`) still apply.

An attempt expires 2 minutes after the server accepted it: a result sent later is ignored, without removing an item or firing the action. A refused attempt costs nothing.

- Canceling the minigame (Escape) or an error in a custom minigame counts as a failure.
- An attempt is used once: it cannot be replayed, nor used on another house or on the storage after a door (or the reverse).
- The burglar gets no other right: no build mode, no wardrobe, and the storage only through a lockpick of its own.

:::warning
The minigame runs on the player's computer: the server cannot verify its result, and a modified client could claim a success. The server does check who may try, the item, and that each attempt opens one door or storage only once.
:::

### Settings

The lockpick settings are in `lockpick.lua` (see [Configuration](#_5-configuration)), and its key in `keys.lua` (`Config.keys.lockpick`). They are changed as explained in [the config folder](/DeveloperResources/scripts-configuration/config-folder).

- `Config.enableLockpick`: `false` removes lockpicking: the prompts and the menu item are hidden and the server refuses every attempt.
- `Config.lockpickItem`: the item needed to start, one removed on each failure; `nil` for no item.
- `Config.lockpickMinigame`: the minigame, see below.

### Change the difficulty

The default minigame is [`jo.minigame.lockpick`](/jo_libs/modules/minigame/client) of `jo_libs`. Pass it options to change its difficulty, for example a harder storage:

```lua
-- config/custom/lockpick.lua
Config.lockpickMinigame = function(house, target)
    return jo.minigame.lockpick({
        pins = 2,                                   -- lockpicks available before the attempt fails
        solvePadding = target == "storage" and 2 or 5, -- angle tolerance in degrees: lower is harder
        pinDamage = target == "storage" and 30 or 15,  -- damage when forcing at a wrong angle
    }) == "success"
end
```

Other options: `pinHealth`, `pinDamageInterval`, `maxDistFromSolve`, `cylRotSpeed`, `animPostFx` (`false` to remove the screen effect) and `onPinBroken`. The function receives the house (`house.id`, `house:getName()`…), so the difficulty can also depend on the house. `jo.minigame.lockpick` returns `"success"`, `"failed"`, `"canceled"` or `"busy"`: only `"success"` is a success.

Do not remove items in `onPinBroken`: the housing already removes `Config.lockpickItem` on a failure.

### Replace the minigame

`Config.lockpickMinigame(house, target)` runs on the client. It waits for the player and must **return `true` on success**: any other value, or an error, is a failure. It must return within 2 minutes, or the attempt expires: give your minigame a time limit. `target` is `"door"` or `"storage"`. The examples below use an invented `my_minigames` resource: adapt them to the API of your minigame.

::: code-group

```lua [Export returning the result]
-- config/custom/lockpick.lua
Config.lockpickMinigame = function(house, target)
    return exports.my_minigames:lockpick(target == "storage" and "hard" or "normal") == true
end
```

```lua [Callback]
-- config/custom/lockpick.lua
Config.lockpickMinigame = function(house, target)
    local result, finished = promise.new(), false
    local function finish(success)
        if finished then return end
        finished = true
        result:resolve(success == true)
    end
    exports.my_minigames:startLockpick({
        difficulty = target == "storage" and 5 or 3,
        onFinish = finish,
    })
    -- Never wait forever: a failure after 100 seconds (close your minigame here if its API allows it)
    SetTimeout(100000, function() finish(false) end)
    return Citizen.Await(result)
end
```

```lua [Event]
-- config/custom/lockpick.lua
Config.lockpickMinigame = function(house, target)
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

### Restrict who can lockpick

The [`canLockpickDoors`](#canlockpickdoors) and [`canLockpickStorage`](#canlockpickstorage) filters run on the server before the minigame. Keep the value received when you do not refuse:

```lua
-- server side of your resource, with jo_libs
local lastAttempt = {}

jo.onResourceStart("jo_housing", function()
    exports.jo_housing:registerFilter("canLockpickDoors", function(canLockpick, source, houseId)
        if not canLockpick then return false end
        -- No lockpicking for doctors
        if jo.framework:getJob(source) == "doctor" then return false end
        -- One attempt every 30 seconds per player
        if lastAttempt[source] and GetGameTimer() - lastAttempt[source] < 30000 then return false end
        lastAttempt[source] = GetGameTimer()
        return true
    end)

    exports.jo_housing:registerFilter("canLockpickStorage", function(canLockpick, source, houseId)
        if not canLockpick then return false end
        return jo.framework:getJob(source) ~= "doctor"
    end)
end)
```

### React to an attempt

The [`houseLockpicked`](#houselockpicked) action runs on the server at the end of each attempt, success or failure:

```lua
-- server side of your resource, with jo_libs
jo.onResourceStart("jo_housing", function()
    exports.jo_housing:registerAction("houseLockpicked", function(source, house, target, success)
        if success then
            -- Alert the police with your dispatch script
            TriggerEvent("my_dispatch:alert", ("Burglary at %s"):format(house:getName()), house:getFrontdoorLocation())
        elseif math.random(3) == 1 then
            -- One failure out of three is heard by the neighbours
            TriggerEvent("my_dispatch:alert", ("Noise at %s"):format(house:getName()))
        end
    end)
end)
```

A canceled minigame arrives as a failure (`success = false`). If your minigame manages the lockpick items itself, set `Config.lockpickItem = nil` so the housing removes nothing more.

### Disable lockpicking

```lua
-- config/custom/lockpick.lua
Config.enableLockpick = false
```

## 4. Interior gallery

The interiors available for `Shell` houses, chosen in `/houseManager` when creating a house:

:::details The gallery
<InteriorGallery />
:::

More interiors are available with the [Housing - More interiors](housing-more-interiors) add-on, or can be added with the [`addInteriors`](#addinteriors) filter.

## 5. Configuration

<ScriptConfig scriptPath="redm/housing" />

## 6. FAQ

:::details It's raining or snowing in my house!
Since version 1.7.0, `Shell` interiors keep rain and snowfall out by themselves, whatever your weather script: no snow on the floor and no drops or flakes falling inside, while the real weather stays visible through the windows. During the stay, the rain and snowfall are also stopped outside for this player only; they come back when the player leaves. A floor that was already wet dries slowly. `MLO` houses are interiors of the game and already shelter the player.

If your weather script forces other effects inside, disable its sync with the [`houseEntered`](#houseentered) and [`houseLeft`](#houseleft) actions:

```lua
-- server side
exports.jo_housing:registerAction("houseEntered", function(source, house, isVisiting)
    TriggerClientEvent("weathersync:setSyncEnabled", source, false) -- weathersync by kibook
end)

exports.jo_housing:registerAction("houseLeft", function(source, house)
    TriggerClientEvent("weathersync:setSyncEnabled", source, true)
end)
```
:::

:::details Can I add custom interiors?
Yes, for `Shell` houses: add propsets to the catalogue with the [`addInteriors`](#addinteriors) filter, then preview them with the visit mode of `/houseManager`. Set their furniture limit in the configuration (`interiors.lua`). An MLO already placed in the world does not need this: create an `MLO` house on it.
:::

:::details Can I add custom furniture (props)?
Yes: add categories and props with the [`addFurnitures`](#addfurnitures-1) export from your own resource, and their prices with [`addFurnituresPrices`](#addfurnituresprices). See [Add furniture from a resource](#add-furniture-from-a-resource). The [Housing - More furniture](housing-more-furniture) add-on is built this way.
:::

:::details Can I disable the build mode?
A limit of `0` furniture for an interior prevents players from placing furniture there, but players can still open build mode and edit the existing furniture. To refuse build mode, use the [`canEnterBuildMode`](#canenterbuildmode) filter:

```lua
-- server side: nobody enters build mode
exports.jo_housing:registerFilter("canEnterBuildMode", function(canEnter, source, houseId)
    return false
end)
```

The limits are in `interiors.lua`: `Config.mloMaxFurnitures` for `MLO` houses; for `Shell` houses, `Config.interiorsMaxFurnitures` by interior, then `Config.interiorsCategoriesMaxFurnitures` by category, then its `default` value. `Zone` houses use this `default` value.
:::

:::details The prompts are not working!
1. **Keyboard layout**: the script uses the [raw keys](/jo_libs/modules/raw-keys/) module: [set the keyboard layout](/jo_libs/modules/raw-keys/client#setting-keyboard-layout).
2. **Key conflicts**: another resource may use the same key. Change the keys in `keys.lua` (copy it into `config/custom/`).
3. **Distance**: get closer. The distances are in `global.lua` (2 meters for the house prompts).
4. **Installation**: check that your framework is [compatible with jo_libs](/jo_libs/modules/framework-bridge/#compatible-frameworks) and that `jo_libs` starts before `jo_housing`.
:::

## 7. For developers

Every hook is registered from your own resource with the exports of `jo_housing`, on the side given by its badge: `exports.jo_housing:registerAction(name, callback)` and `exports.jo_housing:registerFilter(name, callback)`. Unless stated otherwise, `source` is the player who triggered the operation and `house` is the house object (`HouseClass`). Prices received by the hooks are `jo.pricing` prices (`PriceClass`, or `PriceGroupClass` for a group of options); the prices given to `addFurnituresPrices` use the [price syntax](/DeveloperResources/price-generator). Permissions are tables of booleans (`storage`, `wardrobe`, `addFurnitures`, `editFurnitures`).

:::warning Restarting jo_housing
The hooks are stored by `jo_housing`: they are lost when `jo_housing` restarts alone. With `jo_libs` in your resource, register them in `jo.onResourceStart("jo_housing", function() ... end)`, as in the [integration examples](#integration-examples), so they are registered again. The examples that use `jo.framework` or `jo.notif` need `jo_libs` in your resource (`@jo_libs/init.lua` and the `framework-bridge` / `notification` modules).
:::

### Actions

[Actions](/DeveloperResources/actions) run at specific points of the script. Their callbacks do not return a replacement value. Several actions run before the outcome is known and receive it as an argument (`success`, `transferDone`, `ownerRemoved`): read it before reacting. `houseCreated`, `houseUpdated` and `houseDeleted` run before the database write is finished.

#### <Badge type="server" text="Server" /> accessibilityChanged
After the owner changed who has access to the house.

```lua
-- @param source - serverID of the house owner
-- @param house - the house object
-- @param accessibilityType - "onlyMe", "list" or "everyone"
exports.jo_housing:registerAction("accessibilityChanged", function(source, house, accessibilityType)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> buildModeEntered
When a player is allowed to enter build mode, before build mode opens on their client.

```lua
-- @param source - serverID of the player
exports.jo_housing:registerAction("buildModeEntered", function(source)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> dressingLocationSet
When the owner sets the dressing room location.

```lua
-- @param source - serverID of the player
-- @param house - the house object
-- @param coords - coordinates of the dressing location
exports.jo_housing:registerAction("dressingLocationSet", function(source, house, coords)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> furnitureBought
After a player bought and placed a piece of furniture.

```lua
-- @param source - serverID of the player
-- @param house - the house object
-- @param furniture - model name of the furniture
-- @param price - price paid
-- @param priceIndex - selected price option index
exports.jo_housing:registerAction("furnitureBought", function(source, house, furniture, price, priceIndex)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> furnitureDeleted
When a player is allowed to delete a piece of furniture, before it is deleted.

```lua
-- @param source - serverID of the player
-- @param house - the house object
-- @param furnitureId - ID of the deleted furniture
exports.jo_housing:registerAction("furnitureDeleted", function(source, house, furnitureId)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> furnitureMoved
When a player is allowed to move a piece of furniture, before it is moved.

```lua
-- @param source - serverID of the player
-- @param house - the house object
-- @param furnitureId - ID of the moved furniture
exports.jo_housing:registerAction("furnitureMoved", function(source, house, furnitureId)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseBought
After a player bought or rented a house.

```lua
-- @param source - serverID of the buyer
-- @param house - the house object
-- @param price - price paid
-- @param priceIndex - selected price option index
exports.jo_housing:registerAction("houseBought", function(source, house, price, priceIndex)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseCreated
When a house is created with `/houseManager`.

```lua
-- @param source - serverID of the admin
-- @param house - the new house object
exports.jo_housing:registerAction("houseCreated", function(source, house)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseDeedCancelled
When the [title deed](#title-deed) of a house is cancelled, by its owner or by an admin.

```lua
-- @param source - serverID of the player, 0 from the server console
-- @param house - the house object
-- @param byAdmin - true when an admin cancelled it
exports.jo_housing:registerAction("houseDeedCancelled", function(source, house, byAdmin)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseDeedExpired
When an expired title deed is taken out of circulation. Expiry is applied when the house is used (menu opened, deed checked) and at startup, not at the exact date.

```lua
-- @param house - the house object
-- @param hadOwner - false when the house lost its owner while the deed was out (back on the market, furniture removed)
exports.jo_housing:registerAction("houseDeedExpired", function(house, hadOwner)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseDeedIssued
When the owner received the title deed of the house.

```lua
-- @param source - serverID of the owner
-- @param house - the house object
exports.jo_housing:registerAction("houseDeedIssued", function(source, house)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseDeedRedeemed
When a player used a title deed and became the owner. [`houseOwnerChanged`](#houseownerchanged) also fires, with the reason `deedRedeemed`.

```lua
-- @param source - serverID of the new owner
-- @param house - the house object
-- @param previousOwner - the previous owner ({ identifier, charid, ... }), or false
exports.jo_housing:registerAction("houseDeedRedeemed", function(source, house, previousOwner)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseDeleted
When a house is deleted with `/houseManager`.

```lua
-- @param source - serverID of the admin
-- @param house - the deleted house object
exports.jo_housing:registerAction("houseDeleted", function(source, house)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseEntered
When a player is allowed to enter a house, before they are moved inside.

```lua
-- @param source - serverID of the player
-- @param house - the house object
-- @param isVisiting - true when the player visits an unowned house
exports.jo_housing:registerAction("houseEntered", function(source, house, isVisiting)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseKeyBought
After the owner bought a new key (key mode).

```lua
-- @param source - serverID of the player buying the key
-- @param house - the house object
-- @param price - price paid
-- @param priceIndex - selected price option index
exports.jo_housing:registerAction("houseKeyBought", function(source, house, price, priceIndex)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseLeft
When a player leaves a `Shell` house.

```lua
-- @param source - serverID of the player
-- @param house - the house object
exports.jo_housing:registerAction("houseLeft", function(source, house)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseListedForResale
After the owner listed the house for resale.

```lua
-- @param source - serverID of the previous owner
-- @param house - the house object
-- @param priceGroup - the resale prices (price group)
exports.jo_housing:registerAction("houseListedForResale", function(source, house, priceGroup)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseLocationMenuOpened
When a player opens the menu of a front door.

```lua
-- @param source - serverID of the player
-- @param houses - houses of this entrance
exports.jo_housing:registerAction("houseLocationMenuOpened", function(source, houses)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseLockChanged
When the owner changes the lock (key mode).

```lua
-- @param source - serverID of the house owner
-- @param house - the house object
-- @param price - price paid
-- @param priceIndex - selected price option index
-- @param success - true when the lock was changed
exports.jo_housing:registerAction("houseLockChanged", function(source, house, price, priceIndex, success)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseLockpicked
At the end of each [lockpick](#_3-lockpicking) attempt, success or failure, before the door or storage is opened. A canceled minigame is a failure. On a failure, one `Config.lockpickItem` has already been removed. An attempt refused before the minigame, or expired, does not trigger it.

```lua
-- @param source - serverID of the player
-- @param house - the house object
-- @param target - "door" or "storage"
-- @param success - true when the lock was picked
exports.jo_housing:registerAction("houseLockpicked", function(source, house, target, success)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseOwnerChanged
Every time the owner of a house changes, whatever the reason. Use it to react to every change in one place, for example to empty the house storage (inventory ID `jo_housing_<houseId>`).

| `reason` | When |
| --- | --- |
| `bought` | A player bought the house (including a house listed for resale) |
| `rented` | A player rented the house |
| `transferred` | The owner transferred the house to another player |
| `sold` | The owner sold the house back to the market |
| `rentCancelled` | The tenant ended the rent |
| `listedForResale` | The owner listed the house for resale |
| `adminRemoved` | An admin removed the owner |
| `rentExpired` | The rent expired and the grace period is over |
| `taxEvicted` | The owner was evicted for unpaid tax |
| `deedRedeemed` | A player used the [title deed](#title-deed) of the house |
| `removed` | Any other removal of the owner |

```lua
-- @param house - the house object
-- @param previousOwner - the previous owner ({ identifier, charid, ... }), or false
-- @param newOwner - the new owner ({ identifier, charid, ... }), or false
-- @param reason - why the owner changed (see the table above)
exports.jo_housing:registerAction("houseOwnerChanged", function(house, previousOwner, newOwner, reason)
    if reason == "rentExpired" then
        local invId = "jo_housing_" .. house.id
        -- Empty the storage invId here
    end
end)
```

:::tip
An expired rent is processed the next time the house status is checked (house menu opened, rent status requested or rent paid), not at the exact end of the grace period.
:::

#### <Badge type="server" text="Server" /> houseOwnerRemoved
When an admin removes the owner of a house.

```lua
-- @param source - serverID of the admin
-- @param house - the house object
-- @param ownerRemoved - true when the owner was removed
exports.jo_housing:registerAction("houseOwnerRemoved", function(source, house, ownerRemoved)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseSold
When the owner sells the house back to the market or ends the rent.

```lua
-- @param source - serverID of the previous owner
-- @param house - the house object
-- @param refundPrice - price refunded (nothing for a rent)
exports.jo_housing:registerAction("houseSold", function(source, house, refundPrice)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseStorageOpened
When a player opens the house storage.

```lua
-- @param source - serverID of the player
-- @param house - the house object
-- @param invId - ID of the opened inventory
exports.jo_housing:registerAction("houseStorageOpened", function(source, house, invId)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseTaxEvicted
After an owner lost a house because its tax stayed unpaid beyond the grace period.

```lua
-- @param house - the house object
-- @param ownerIdentifier - identifier of the previous owner
-- @param ownerCharId - character ID of the previous owner
-- @param ownerSource - serverID of the previous owner, or false if offline
exports.jo_housing:registerAction("houseTaxEvicted", function(house, ownerIdentifier, ownerCharId, ownerSource)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseTaxPaid
After a tax payment was processed.

```lua
-- @param source - serverID of the player
-- @param house - the house object
-- @param price - total price for the selected periods
-- @param priceIndex - selected price option index
-- @param numPeriods - number of periods paid
-- @param success - true when the payment was recorded
exports.jo_housing:registerAction("houseTaxPaid", function(source, house, price, priceIndex, numPeriods, success)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseTransfered
When the owner transfers the house to another player.

```lua
-- @param source - serverID of the current owner
-- @param toPlayerSrc - serverID of the new owner
-- @param house - the house object
-- @param transferDone - true when the transfer was done
exports.jo_housing:registerAction("houseTransfered", function(source, toPlayerSrc, house, transferDone)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseUpdated
When a house is updated with `/houseManager`.

```lua
-- @param source - serverID of the admin
-- @param house - the updated house object
-- @param changeset - table of the changed fields
exports.jo_housing:registerAction("houseUpdated", function(source, house, changeset)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> houseWardrobeOpened
When a player is allowed to open the wardrobe, before `Config.openWardrobe` runs on their client.

```lua
-- @param source - serverID of the player
-- @param house - the house object
exports.jo_housing:registerAction("houseWardrobeOpened", function(source, house)
    -- Your code here
end)
```

#### <Badge type="tip" text="Shared" /> interiorsInitialized
Once the interior catalogue is complete, custom interiors included. Runs on the client and the server.

```lua
exports.jo_housing:registerAction("interiorsInitialized", function()
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> keyHoldersPermissionsChanged
When the owner changes the key holders permissions (key mode).

```lua
-- @param source - serverID of the house owner
-- @param house - the house object
-- @param permissions - { storage, wardrobe, addFurnitures, editFurnitures }
exports.jo_housing:registerAction("keyHoldersPermissionsChanged", function(source, house, permissions)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> knockedOnHouse
When a player knocks on a house.

```lua
-- @param source - serverID of the player knocking
-- @param house - the house object
-- @param foundSources - serverIDs notified (Shell: players inside with access; MLO / Zone: other players)
exports.jo_housing:registerAction("knockedOnHouse", function(source, house, foundSources)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> playerAddedToHouse
When the owner adds a player to the access list.

```lua
-- @param source - serverID of the house owner
-- @param house - the house object
-- @param playerSrc - serverID of the added player
-- @param playerName - name entered for the player
exports.jo_housing:registerAction("playerAddedToHouse", function(source, house, playerSrc, playerName)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> playerPermissionsChanged
When the owner changes the permissions of a player of the access list.

```lua
-- @param source - serverID of the house owner
-- @param house - the house object
-- @param accessibilityId - ID of the access list entry
-- @param permissions - { storage, wardrobe, addFurnitures, editFurnitures }
exports.jo_housing:registerAction("playerPermissionsChanged", function(source, house, accessibilityId, permissions)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> playerRemovedFromHouse
When the owner removes a player from the access list.

```lua
-- @param source - serverID of the house owner
-- @param house - the house object
-- @param accessibilityId - ID of the removed entry
-- @param success - true when the entry was removed
exports.jo_housing:registerAction("playerRemovedFromHouse", function(source, house, accessibilityId, success)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> rentPaid
When a tenant pays the rent.

```lua
-- @param source - serverID of the tenant
-- @param house - the house object
-- @param numPeriods - number of days or weeks paid
-- @param isDaily - true for a daily rent, false for a weekly rent
-- @param totalPrice - total price paid
-- @param priceIndex - selected price option index
-- @param success - true when the payment was recorded
exports.jo_housing:registerAction("rentPaid", function(source, house, numPeriods, isDaily, totalPrice, priceIndex, success)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> storageLocationSet
When the owner sets the storage location.

```lua
-- @param source - serverID of the player
-- @param house - the house object
-- @param coords - coordinates of the storage location
exports.jo_housing:registerAction("storageLocationSet", function(source, house, coords)
    -- Your code here
end)
```

### Filters

[Filters](/DeveloperResources/filters) synchronously control permissions or replace values. Return the value expected by each filter. The `can…` filters run after the checks of the script (existence of the house, ownership, payment…) and receive its decision first: return `false` to refuse, return the value received to keep the decision of the script. Returning `true` can allow what the script refused, so do it only for players you trust (an admin, for example).

#### <Badge type="tip" text="Shared" /> addFurnitures
Adds furniture categories and props to the catalogue. Read once, 1 second after the resource starts, on the client and the server: register it on both sides. Prefer the [`addFurnitures` export](#addfurnitures-1).

```lua
-- @param customFurnitures - empty table
-- @return table - { categoryKey = { modelName, ... } }
exports.jo_housing:registerFilter("addFurnitures", function(customFurnitures)
    customFurnitures.custom_electronics = { "p_tv01x", "p_radio01x", "p_lamp_handheld01x" }
    customFurnitures.outdoor_furniture = { "p_bench05x", "p_campfire01x", "p_tent01x" }
    return customFurnitures
end)
```

Give the new categories a price in `furnitures.lua` (`Config.furnituresCategoriesPrices`, or `Config.furnituresPrices` by prop), or with the [`addFurnituresPrices`](#addfurnituresprices) export.

#### <Badge type="tip" text="Shared" /> addInteriors
Adds interiors to the catalogue of `Shell` houses. Read 2 seconds after the resource starts, on the client and the server: register it on both sides.

```lua
-- @param customInteriors - empty table
-- @return table - { interiorKey = interior }
exports.jo_housing:registerFilter("addInteriors", function(customInteriors)
    customInteriors.my_custom_cabin = {
        entries = {
            vec4(2.022125, -0.556265, 1.696404, 91.094) -- main door, relative to the interior origin
        },
        propset = "my_custom_cabin", -- propset name
        category = "shack",          -- house, shack, manor, flat, rock_shack or worker
        numberRoom = 2,
        insideDoors = {              -- optional: interior doors that players can open
            { model = "p_door04x", position = vec3(0.062589, -4.6552873, 0.738253) },
            { model = "p_door04x", position = vec3(-1.473662, -4.661302, 0.738253) },
        }
    }

    customInteriors.luxury_penthouse = {
        entries = { vec4(0.0, 0.0, 2.0, 180.0) },
        propset = "luxury_penthouse",
        category = "manor",
        numberRoom = 8,
    }

    return customInteriors
end)
```

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `entries` | `table` | ✅ | The main door spawn point (`vec4` with heading), relative to the interior origin. Only the first entry is used. |
| `propset` | `string` | ✅ | Name of the propset. |
| `category` | `string` | ✅ | `house`, `shack`, `manor`, `flat`, `rock_shack`, `worker`, or a new category (its name is the text `int_cat_<category>`, see [`addLang`](#addlang)). |
| `numberRoom` | `number` | ✅ | Number of rooms, used to sort the interiors in `/houseManager`. |
| `insideDoors` | `table` | ❌ | Interior doors left free, `{ model, position? }`: with a position, only the door at this position; without, every door of this model. |

Set the furniture limit of the new interiors in `interiors.lua` (`Config.interiorsMaxFurnitures`, or by category with `Config.interiorsCategoriesMaxFurnitures`). Preview their placement with the visit mode of `/houseManager`.

#### <Badge type="server" text="Server" /> canAddPlayerToHouse
Before the owner adds a player to the access list.

```lua
-- @param canAdd - decision of the script (owner only)
-- @param source - serverID of the house owner
-- @param houseId - ID of the house
-- @param playerSrc - serverID of the player to add
-- @param playerName - name entered for the player
-- @return boolean
exports.jo_housing:registerFilter("canAddPlayerToHouse", function(canAdd, source, houseId, playerSrc, playerName)
    return canAdd
end)
```

#### <Badge type="server" text="Server" /> canBuyFurniture
Before a player buys a piece of furniture, once the price is resolved.

```lua
-- @param canBuy - decision of the script (owner or furniture permission, payment possible)
-- @param source - serverID of the player
-- @param furniture - model name of the furniture
-- @param houseId - ID of the house
-- @param price - price to pay
-- @param priceIndex - selected price option index
-- @param categoryKey - category of the furniture
-- @return boolean
exports.jo_housing:registerFilter("canBuyFurniture", function(canBuy, source, furniture, houseId, price, priceIndex, categoryKey)
    return canBuy
end)
```

#### <Badge type="server" text="Server" /> canBuyHouse
Before a player buys or rents a house, once the price is resolved.

```lua
-- @param canBuy - decision of the script (house without owner, payment possible)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @param price - price to pay
-- @param priceIndex - selected price option index
-- @param period - number of days or weeks for a rent
-- @return boolean
exports.jo_housing:registerFilter("canBuyHouse", function(canBuy, source, houseId, price, priceIndex, period)
    return canBuy
end)
```

#### <Badge type="server" text="Server" /> canDeleteFurniture
Before a piece of furniture is deleted.

```lua
-- @param canDelete - decision of the script (owner or "edit furniture" permission)
-- @param source - serverID of the player
-- @param furnitureId - ID of the furniture
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canDeleteFurniture", function(canDelete, source, furnitureId, houseId)
    return canDelete
end)
```

#### <Badge type="server" text="Server" /> canDeleteHouse
Before a house is deleted with `/houseManager`. **Allowed by default**: restrict it to your admins ([example](#restrict-house-administration)).

```lua
-- @param canDelete - true by default
-- @param source - serverID of the player
-- @param house - the house object
-- @return boolean
exports.jo_housing:registerFilter("canDeleteHouse", function(canDelete, source, house)
    return canDelete
end)
```

#### <Badge type="server" text="Server" /> canEnterBuildMode
Before a player enters build mode.

```lua
-- @param canEnter - decision of the script (owner or furniture permission)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canEnterBuildMode", function(canEnter, source, houseId)
    return canEnter
end)
```

#### <Badge type="server" text="Server" /> canEnterHouse
Before a player enters a house. By default: the owner, the access list when the house is set to **List**, everyone when it is set to **Everyone**; in key mode, a valid key unless the house is set to **Everyone**; a player let in after knocking, or after picking the lock. Only houses without owner can be visited. The doors of `MLO` and `Zone` houses use [`canToggleHouseDoor`](#cantogglehousedoor).

```lua
-- @param canEnter - decision of the script
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canEnterHouse", function(canEnter, source, houseId)
    return canEnter
end)
```

#### <Badge type="server" text="Server" /> canEvictForUnpaidTax
Before an owner is evicted for unpaid tax. Return `false` to suspend the eviction: the owner keeps the house and the menu shows "eviction suspended".

```lua
-- @param canEvict - true by default
-- @param house - the overdue house object
-- @param ownerIdentifier - identifier of the owner
-- @param ownerCharId - character ID of the owner
-- @return boolean
exports.jo_housing:registerFilter("canEvictForUnpaidTax", function(canEvict, house, ownerIdentifier, ownerCharId)
    -- ex: protect some characters, or every owner during an event
    if exports.your_staff_system:isTaxProtected(ownerIdentifier, ownerCharId) then
        return false
    end
    return canEvict
end)
```

#### <Badge type="server" text="Server" /> canGetPlayersAccessibilityList
Before the access list is sent to a player.

```lua
-- @param canGet - decision of the script (owner only)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canGetPlayersAccessibilityList", function(canGet, source, houseId)
    return canGet
end)
```

#### <Badge type="server" text="Server" /> canIssueHouseDeed
Before the owner gets the [title deed](#title-deed). The contract, the ownership, the deed already out and an overdue tax are checked anyway.

```lua
-- @param canIssue - false when the owner cannot pay
-- @param source - serverID of the owner
-- @param houseId - ID of the house
-- @param price - the price to pay, or false when the deed is free
-- @param priceIndex - index of the chosen price
-- @return boolean
exports.jo_housing:registerFilter("canIssueHouseDeed", function(canIssue, source, houseId, price, priceIndex)
    return canIssue
end)
```

#### <Badge type="server" text="Server" /> canListHouseForResale
Before the owner lists a house for resale, once its prices are validated.

```lua
-- @param canList - true (the owner is already checked)
-- @param source - serverID of the owner
-- @param houseId - ID of the house
-- @param priceGroup - the resale prices (price group)
-- @return boolean
exports.jo_housing:registerFilter("canListHouseForResale", function(canList, source, houseId, priceGroup)
    return canList
end)
```

#### <Badge type="server" text="Server" /> canLockpickDoors
Before a player starts to [pick the lock](#_3-lockpicking) of a house door (`Shell` entrance, `MLO` or `Zone` door). Allowed by default. Lockpicking must be enabled, the house must have an owner and the player must hold `Config.lockpickItem`, whatever the filter returns. Called once per attempt.

```lua
-- @param canLockpick - decision of the script (true when allowed)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canLockpickDoors", function(canLockpick, source, houseId)
    if jo.framework:getJob(source) == "doctor" then return false end
    return canLockpick
end)
```

#### <Badge type="server" text="Server" /> canLockpickStorage
Before a player starts to [pick the lock](#_3-lockpicking) of a house storage. Same rules as [`canLockpickDoors`](#canlockpickdoors), and the house must have a storage.

```lua
-- @param canLockpick - decision of the script (true when allowed)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canLockpickStorage", function(canLockpick, source, houseId)
    return canLockpick
end)
```

#### <Badge type="server" text="Server" /> canMoveFurniture
Before a piece of furniture is moved.

```lua
-- @param canMove - decision of the script (owner or "edit furniture" permission)
-- @param source - serverID of the player
-- @param furnitureId - ID of the furniture
-- @param houseId - ID of the house
-- @param relPos - new position, relative to the house
-- @param relRot - new rotation
-- @return boolean
exports.jo_housing:registerFilter("canMoveFurniture", function(canMove, source, furnitureId, houseId, relPos, relRot)
    return canMove
end)
```

#### <Badge type="server" text="Server" /> canOpenHouseLocationMenu
Before the menu of a front door opens.

```lua
-- @param canOpen - true by default
-- @param source - serverID of the player
-- @param houses - houses of this entrance
-- @return boolean
exports.jo_housing:registerFilter("canOpenHouseLocationMenu", function(canOpen, source, houses)
    return canOpen
end)
```

#### <Badge type="server" text="Server" /> canOpenHouseStorage
Before the house storage opens.

```lua
-- @param canOpenStorage - decision of the script (access and storage permission, or a picked lock)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canOpenHouseStorage", function(canOpenStorage, source, houseId)
    return canOpenStorage
end)
```

#### <Badge type="server" text="Server" /> canOpenHouseWardrobe
Before the house wardrobe opens.

```lua
-- @param canOpen - decision of the script (access and wardrobe permission)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canOpenHouseWardrobe", function(canOpen, source, houseId)
    return canOpen
end)
```

#### <Badge type="server" text="Server" /> canPayHouseTax
Before a tax payment, once the price is resolved.

```lua
-- @param canPay - decision of the script (payment possible)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @param price - total price for the selected periods
-- @param priceIndex - selected price option index
-- @param numPeriods - number of periods selected
-- @return boolean
exports.jo_housing:registerFilter("canPayHouseTax", function(canPay, source, houseId, price, priceIndex, numPeriods)
    return canPay
end)
```

#### <Badge type="server" text="Server" /> canPlaceFurniture
Before a piece of furniture is paid and placed.

```lua
-- @param canPlace - decision of the script (owner or furniture permission, furniture limit, payment possible)
-- @param source - serverID of the player
-- @param furniture - model name of the furniture
-- @param houseId - ID of the house
-- @param relPos - position, relative to the house
-- @param relRot - rotation
-- @param price - price to pay
-- @param priceIndex - selected price option index
-- @param categoryKey - category of the furniture
-- @return boolean
exports.jo_housing:registerFilter("canPlaceFurniture", function(canPlace, source, furniture, houseId, relPos, relRot, price, priceIndex, categoryKey)
    return canPlace
end)
```

#### <Badge type="server" text="Server" /> canRedeemHouseDeed
Before a valid title deed makes its bearer the owner. The token and the validity of the deed are checked anyway.

```lua
-- @param canRedeem - true by default
-- @param source - serverID of the bearer
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canRedeemHouseDeed", function(canRedeem, source, houseId)
    return canRedeem
end)
```

#### <Badge type="server" text="Server" /> canRemoveHouseOwner
Before an admin removes the owner of a house. **Allowed by default**: restrict it to your admins ([example](#restrict-house-administration)).

```lua
-- @param canRemove - true by default
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canRemoveHouseOwner", function(canRemove, source, houseId)
    return canRemove
end)
```

#### <Badge type="server" text="Server" /> canRemovePlayerFromHouse
Before the owner removes a player from the access list.

```lua
-- @param canRemove - decision of the script (owner only)
-- @param source - serverID of the house owner
-- @param houseId - ID of the house
-- @param accessibilityId - ID of the entry to remove
-- @return boolean
exports.jo_housing:registerFilter("canRemovePlayerFromHouse", function(canRemove, source, houseId, accessibilityId)
    return canRemove
end)
```

#### <Badge type="client" text="Client" /> canSeeBlipForHouse
Before the blip of a house is created on the client, after [`canSeeHousesBlips`](#canseehousesblips) allowed the blips.

```lua
-- @param canSee - true by default
-- @param house - the house object
-- @return boolean
exports.jo_housing:registerFilter("canSeeBlipForHouse", function(canSee, house)
    if not canSee then return false end
    -- ex: only show the houses owned by the player
    return house:isOwner()
end)
```

#### <Badge type="server" text="Server" /> canSeeHousesBlips
Whether a player sees the housing blips at all. Called once, when the houses are sent to the player.

```lua
-- @param canSee - true by default
-- @param source - serverID of the player
-- @return boolean
exports.jo_housing:registerFilter("canSeeHousesBlips", function(canSee, source)
    return canSee
end)
```

#### <Badge type="server" text="Server" /> canSellHouse
Before the owner sells the house back to the market or ends the rent.

```lua
-- @param canSell - decision of the script (owner only)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canSellHouse", function(canSell, source, houseId)
    return canSell
end)
```

#### <Badge type="server" text="Server" /> canSetDressingLocation
Before the dressing room location is saved.

```lua
-- @param canSet - decision of the script (owner only)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @param coords - coordinates of the dressing location
-- @return boolean
exports.jo_housing:registerFilter("canSetDressingLocation", function(canSet, source, houseId, coords)
    return canSet
end)
```

#### <Badge type="server" text="Server" /> canSetStorageLocation
Before the storage location is saved.

```lua
-- @param canSet - decision of the script (owner only)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @param coords - coordinates of the storage location
-- @return boolean
exports.jo_housing:registerFilter("canSetStorageLocation", function(canSet, source, houseId, coords)
    return canSet
end)
```

#### <Badge type="server" text="Server" /> canToggleHouseDoor
Before a player opens or closes a door of an owned `MLO` or `Zone` house. By default: in key mode, a valid key (owner included) unless the house is set to **Everyone**; otherwise **Everyone**, the owner, or the access list when the house is set to **List**; or a picked lock.

```lua
-- @param canToggle - decision of the script
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canToggleHouseDoor", function(canToggle, source, houseId)
    return canToggle
end)
```

#### <Badge type="server" text="Server" /> canTransferHouse
Before the owner transfers the house.

```lua
-- @param canTransfer - decision of the script (owner only)
-- @param source - serverID of the current owner
-- @param toPlayerSrc - serverID of the player receiving the house
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canTransferHouse", function(canTransfer, source, toPlayerSrc, houseId)
    return canTransfer
end)
```

#### <Badge type="server" text="Server" /> canUpdateAccessibility
Before the owner changes who has access to the house.

```lua
-- @param canUpdate - decision of the script (owner only)
-- @param source - serverID of the player
-- @param accessibilityType - "onlyMe", "list" or "everyone"
-- @param houseId - ID of the house
-- @return boolean
exports.jo_housing:registerFilter("canUpdateAccessibility", function(canUpdate, source, accessibilityType, houseId)
    return canUpdate
end)
```

#### <Badge type="server" text="Server" /> canUpdateKeyHoldersPermissions
Before the owner changes the key holders permissions (key mode).

```lua
-- @param canUpdate - decision of the script (owner only)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @param permissions - { storage, wardrobe, addFurnitures, editFurnitures }, already cleaned
-- @return boolean
exports.jo_housing:registerFilter("canUpdateKeyHoldersPermissions", function(canUpdate, source, houseId, permissions)
    return canUpdate
end)
```

#### <Badge type="server" text="Server" /> canUpdatePlayerPermissions
Before the owner changes the permissions of a player of the access list.

```lua
-- @param canUpdate - decision of the script (owner only)
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @param accessibilityId - ID of the access list entry
-- @param permissions - { storage, wardrobe, addFurnitures, editFurnitures }, already cleaned
-- @return boolean
exports.jo_housing:registerFilter("canUpdatePlayerPermissions", function(canUpdate, source, houseId, accessibilityId, permissions)
    return canUpdate
end)
```

#### <Badge type="server" text="Server" /> canUpsertHouse
Before a house is created or updated with `/houseManager`. **Allowed by default**: restrict it to your admins ([example](#restrict-house-administration)).

```lua
-- @param canUpsert - true by default
-- @param source - serverID of the player
-- @param houseId - ID of the house, nil for a creation
-- @param changesetOrHouseData - changed fields, or the full data of a new house
-- @return boolean
exports.jo_housing:registerFilter("canUpsertHouse", function(canUpsert, source, houseId, changesetOrHouseData)
    return canUpsert
end)
```

#### <Badge type="server" text="Server" /> canUseHouseManagerCommand
Whether a player may open `/houseManager`. It only protects the command: protect the server actions with [`canUpsertHouse`](#canupserthouse), [`canDeleteHouse`](#candeletehouse) and [`canRemoveHouseOwner`](#canremovehouseowner).

```lua
-- @param canUse - true by default
-- @param source - serverID of the player
-- @return boolean
exports.jo_housing:registerFilter("canUseHouseManagerCommand", function(canUse, source)
    return canUse and exports.your_permission_system:isAdmin(source)
end)
```

#### <Badge type="server" text="Server" /> canVisitHouseFromAuction
Before a player visits a house from its title deed lot at the [Auction House](/RedM/auction-house). A valid deed, `Config.deedAllowVisit`, a player alive, not already visiting and not inside a `Shell` house are checked anyway. No combat check is built in: add one here, for example.

```lua
-- @param canVisit - true by default
-- @param source - serverID of the player
-- @param houseId - ID of the house
-- @param listing - copy of the auction house lot
-- @return boolean
exports.jo_housing:registerFilter("canVisitHouseFromAuction", function(canVisit, source, houseId, listing)
    -- ex: no visit right after a fight
    if exports.your_combat_script:isInCombat(source) then
        return false
    end
    return canVisit
end)
```

#### <Badge type="client" text="Client" /> furnitureThumbnail
The image shown for a piece of furniture in the build mode catalogue.

```lua
-- @param thumbnail - URL of the image
-- @param furniture - model name of the furniture
-- @param categoryKey - category of the furniture
-- @return string - URL of the image
exports.jo_housing:registerFilter("furnitureThumbnail", function(thumbnail, furniture, categoryKey)
    if categoryKey == "custom_electronics" then
        return ("nui://my_resource/images/%s.png"):format(furniture)
    end
    return thumbnail
end)
```

#### <Badge type="server" text="Server" /> houseTaxPrice
The total price of a tax payment, for example for discounts or tax-free events. The prorata of the monthly schedule is already included. The returned price is validated again before the payment.

```lua
-- @param price - total price for the selected periods
-- @param source - serverID of the player
-- @param house - the house object
-- @param numPeriods - number of periods selected
-- @param priceIndex - selected price option index
-- @return price
exports.jo_housing:registerFilter("houseTaxPrice", function(price, source, house, numPeriods, priceIndex)
    return price
end)
```

#### <Badge type="server" text="Server" /> resalePaymentAmount
What the previous owner receives when a house listed for resale is bought (to take a commission, for example).

```lua
-- @param amount - price paid by the buyer, without the items kept
-- @param previousOwnerSource - serverID of the previous owner, or false if offline
-- @param previousOwnerIdentifier - identifier of the previous owner
-- @param previousOwnerCharId - character ID of the previous owner
-- @param buyerSource - serverID of the buyer
-- @param house - the house object
-- @param priceIndex - selected price option index
-- @return price
exports.jo_housing:registerFilter("resalePaymentAmount", function(amount, previousOwnerSource, previousOwnerIdentifier, previousOwnerCharId, buyerSource, house, priceIndex)
    return amount
end)
```

### Exports

#### <Badge type="tip" text="Shared" /> addFurnitures
Adds furniture to the catalogue from your resource. The props are added to the category of the same name (created if needed), without duplicates, and removed when your resource stops. Call it on the client and the server, each time `jo_housing` starts ([example](#add-furniture-from-a-resource)).

```lua
-- @param furnitures - { categoryKey = { modelName, ... } }
-- @param categoriesIcons - optional, { categoryKey = image URL } for the category icons
exports.jo_housing:addFurnitures(furnitures, categoriesIcons)
```

#### <Badge type="tip" text="Shared" /> addFurnituresPrices
Sets the prices of furniture categories and props, like `Config.furnituresCategoriesPrices` and `Config.furnituresPrices`.

```lua
-- @param categoriesPrices - optional, { categoryKey = price }
-- @param furnituresPrices - optional, { modelName = price }
exports.jo_housing:addFurnituresPrices(categoriesPrices, furnituresPrices)
```

#### <Badge type="tip" text="Shared" /> addLang
Adds or replaces texts of the script (texts of an add-on, or a translation).

```lua
-- @param lang - { key = text }
exports.jo_housing:addLang({ fur_cat_western_decor = "Western decor" }) -- category names are "fur_cat_<categoryKey>"
```

#### <Badge type="tip" text="Shared" /> getInteriors
Export of `jo_housing_interiors`: the catalogue of the `Shell` interiors, read by `jo_housing` on startup.

```lua
-- @return table - { interiorKey = interior }
local interiors = exports.jo_housing_interiors:getInteriors()
```

### Integration examples

#### Restrict house administration

`canUseHouseManagerCommand` only hides the command: restrict the server actions as well.

```lua
-- server side of your resource, with jo_libs
local allowedJobs = { realtor = true, houseManager = true }

local function isHouseAdmin(source)
    return allowedJobs[jo.framework:getJob(source)] == true
end

jo.onResourceStart("jo_housing", function()
    exports.jo_housing:registerFilter("canUseHouseManagerCommand", function(canUse, source)
        if not isHouseAdmin(source) then
            jo.notif.rightError(source, "You don't have the right job to use the house manager")
            return false
        end
        return canUse
    end)

    exports.jo_housing:registerFilter("canUpsertHouse", function(canUpsert, source)
        return canUpsert and isHouseAdmin(source)
    end)

    exports.jo_housing:registerFilter("canDeleteHouse", function(canDelete, source)
        return canDelete and isHouseAdmin(source)
    end)

    exports.jo_housing:registerFilter("canRemoveHouseOwner", function(canRemove, source)
        return canRemove and isHouseAdmin(source)
    end)
end)
```

#### Connect wardrobe, stable and wagon

These functions are in `global.lua` and run on the client: the wardrobe once the server allowed the player, the stable and the wagon when the player uses their marker.

```lua
-- config/custom/global.lua
Config.openWardrobe = function()
    exports.jo_clothingstore:openWardrobe() -- ex: JumpOn Clothing Store
end

Config.openStable = function(stableLocation, stableSpawnLocation)
    TriggerEvent("your_stable_resource:openStable", stableLocation, stableSpawnLocation)
end

Config.openWagon = function(wagonLocation, wagonSpawnLocation)
    TriggerEvent("your_wagon_resource:openWagon", wagonLocation, wagonSpawnLocation)
end
```

#### Add furniture from a resource

The [Housing - More furniture](housing-more-furniture) add-on works this way. In a shared script of your resource (client and server), with `jo_libs`:

```lua
-- Sent on each start of jo_housing: it drops them when your resource stops
jo.onResourceStart("jo_housing", function()
    exports.jo_housing:addFurnitures(
        { western_decor = { "p_spittoon01x", "p_horseshoe01x", "p_banjo01x" } },
        { western_decor = "nui://my_resource/images/western_decor.webp" }
    )
    exports.jo_housing:addFurnituresPrices(
        { western_decor = { money = 75, gold = 1 } }, -- price of the category
        { p_banjo01x = { money = 150 } }             -- price of one prop
    )
    exports.jo_housing:addLang({ fur_cat_western_decor = "Western decor" }) -- name of the category
end)
```

#### Customize lockpicking

See [Lockpicking](#_3-lockpicking): [change the difficulty](#change-the-difficulty), [replace the minigame](#replace-the-minigame), [restrict who can lockpick](#restrict-who-can-lockpick), [react to an attempt](#react-to-an-attempt) and [disable lockpicking](#disable-lockpicking).
