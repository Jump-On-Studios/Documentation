---
outline: [2,4]
---

# 🗒 MDT

Documentation related to the `jo_mdt` script.

A sheriff clipboard to register citizens, write incident reports with jail sentences and share them between lawmen, per station or per MDT.

<BuyScript script="redm/sheriff-mdt" />

## 1. Installation

`jo_mdt` works on all frameworks compatible with jo_libs ([the list](/jo_libs/)). It requires `oxmysql` and `jo_libs` 2.8.1 or newer.

To install `jo_mdt`:

1. Download the latest [`jo_libs`](https://github.com/Jump-On-Studios/RedM-jo_libs/releases/latest/download/jo_libs.zip) release.
2. Unzip it and place the `jo_libs` folder in your resources folder.
3. Download `jo_mdt` from your [keymaster](https://keymaster.fivem.net/asset-grants?search=mdt).
4. Unzip it and place the `jo_mdt` folder in your resources folder.
5. Start the resources in this order in your `server.cfg`:

```cfg
ensure oxmysql
ensure jo_libs
ensure jo_mdt
```

The script creates its database tables (`jo_mdt_citizens` and `jo_mdt_reports`) on its first start.

Create the two items in your inventory, with the names set in the configuration (`mdt` and `mdt_report` by default). The `mdt` item is needed when the MDT opens with an item, and `mdt_report` when reports are stored in inventories.

:::details For RedEM:RP (old)
Add these shared functions in `redemrp_inventory/server/sv_main.lua`
```lua:line-numbers=902
  end
  return data
end

function SharedInventoryFunctions.addItemLocker(name, amount, meta, lockerId) -- [!code ++]
  if not Locker[lockerId] then Locker[lockerId] = {} end -- [!code ++]
  return addItemLocker(name, amount, meta, lockerId) -- [!code ++]
end -- [!code ++]
function SharedInventoryFunctions.getLocker(lockerId) -- [!code ++]
  return PrepareToOutput(Locker[lockerId]) -- [!code ++]
end -- [!code ++]

----=======================SHARED FUNCTIONS  ================================
```
:::
:::details For RedEM:RP (2023)
Add these shared functions in `redemrp_inventory/server/main.lua`
```lua:line-numbers=1558
  end
  return data
end

function SharedInventoryFunctions.addItemStash(source, name, amount, meta, stashId) -- [!code ++]
    if not Stash[stashId] then Stash[stashId] = {} end -- [!code ++]
    addItemStash(source, name, amount, meta, stashId) -- [!code ++]
end -- [!code ++]
function SharedInventoryFunctions.getStash(stashId) -- [!code ++]
    return PrepareToOutput(Stash[stashId]) -- [!code ++]
end -- [!code ++]

RegisterServerEvent("redemrp_inventory:deleteInv",
```
:::

## 2. Usage

Lawmen open the MDT as a clipboard in their hands to manage citizens and reports. Citizens and reports are saved in the database.

:::: tabs
::: tab 📋 Opening the MDT
##### With the item

1. Go to a sheriff station and use the **Get a MDT** prompt. The MDT is linked to this station.
2. Use the `mdt` item from your inventory to open it.

The station prompts are only shown to the jobs allowed for that station, and only when reports are stored per station or per MDT. When reports are shared globally, give the `mdt` item another way, for example with an admin command.

##### With the command

Type `/mdt` to open the MDT.

##### Clipboard controls

- Press `Escape` to close the MDT.
- Click the clip at the top to lower the clipboard and look around. Use the **Back to clipboard** prompt to bring it up again, or **Close**.

The home page lists the latest reports and jail sentences. Use the side buttons to switch between **Reports** and **Citizens**.
:::

::: tab 🤠 Citizens
1. Open **Citizens**, then **New**.
2. Fill in the identity and description: name, alias, age, eye and hair color, marks.
3. Click a silhouette to add a front or side photo from an image URL. Right-click a photo to delete it.
4. Press **Save**.

A citizen page shows the history of their reports and jail sentences. **New** next to the reports creates a report for this citizen.
:::

::: tab 📝 Reports
1. Open **Reports**, then **New**, or create it from a citizen page.
2. Select the citizen, then fill in the title, the summary (255 characters max) and the report content.
3. Optionally set a jail duration in days, hours and minutes.
4. Press **Save**.

To delete a report, press **Delete** on it and type its title to confirm.
:::

::: tab 🗄️ Sharing reports
Who sees which citizens and reports depends on the sync modes of the configuration:

- **Global**: every MDT shows all reports.
- **Station**: each new report is stored as an `mdt_report` item in the file locker of the MDT's station. The MDT shows the reports of its station.
- **MDT**: each new report is stored in the MDT's own inventory, opened with the **Inventory** button. Near a station, the MDT also shows the reports stored in that station's file locker. Use the **Open file locker** prompt at the station to move reports in and out.

Citizens can also be shared globally or per station. Station modes need the MDT to be opened with an item.
:::
::::

## 3. Configuration

<ScriptConfig scriptPath="redm/sheriff-mdt" />

## 4. For developers

Register hooks from another resource with the `jo_mdt` exports, or from a file of `config/custom/` with `jo.hook`. Server hooks receive `source`, the server ID of the player.

### Actions

[Actions](/DeveloperResources/actions) run at specific points in the script. Their callbacks do not return a replacement value.

#### <Badge type="server" text="Server" /> citizenCreated

Fires after a new citizen is saved in the database.

```lua
-- @param source - integer: server ID of the player
-- @param citizen - table: { id, station, firstname, lastname, alias, age, eyecolor, haircolor, marks, pictureFace, pictureSide }
exports.jo_mdt:registerAction("citizenCreated", function(source, citizen)
  print(("Citizen #%d created by %d"):format(citizen.id, source))
end)
```

#### <Badge type="server" text="Server" /> citizenUpdated

Fires after a citizen is updated in the database.

```lua
-- @param source - integer: server ID of the player
-- @param citizen - table: the citizen after the update
-- @param changes - table: the fields sent by the MDT, with the citizen `id`
exports.jo_mdt:registerAction("citizenUpdated", function(source, citizen, changes)
end)
```

#### <Badge type="server" text="Server" /> fileLockerOpened

Fires after a player opens the file locker of a station.

```lua
-- @param source - integer: server ID of the player
-- @param stationId - string: `id` of the station in Config.stations
exports.jo_mdt:registerAction("fileLockerOpened", function(source, stationId)
end)
```

#### <Badge type="server" text="Server" /> mdtGiven

Fires after a player takes an MDT at a station.

```lua
-- @param source - integer: server ID of the player
-- @param metadata - table: { station, mdt_id, description } of the given item
-- @param station - table: the station from Config.stations
exports.jo_mdt:registerAction("mdtGiven", function(source, metadata, station)
end)
```

#### <Badge type="server" text="Server" /> pictureDeleted

Fires after a citizen's photo is deleted.

```lua
-- @param source - integer: server ID of the player
-- @param citizen - table: the citizen after the deletion
-- @param side - string: "pictureFace" or "pictureSide"
exports.jo_mdt:registerAction("pictureDeleted", function(source, citizen, side)
end)
```

#### <Badge type="server" text="Server" /> reportCreated

Fires after a new report is saved in the database, and after its item is created when reports are stored in inventories.

```lua
-- @param source - integer: server ID of the player
-- @param report - table: { id, citizen, title, summary, content, jail }
exports.jo_mdt:registerAction("reportCreated", function(source, report)
  print(("Report #%d \"%s\" created by %d"):format(report.id, report.title, source))
end)
```

#### <Badge type="server" text="Server" /> reportDeleted

Fires after a report is deleted from the database.

```lua
-- @param source - integer: server ID of the player
-- @param report - table|nil: the deleted report, nil if it was not loaded
exports.jo_mdt:registerAction("reportDeleted", function(source, report)
end)
```

#### <Badge type="server" text="Server" /> reportUpdated

Fires after a report is updated in the database.

```lua
-- @param source - integer: server ID of the player
-- @param report - table: the report after the update
-- @param changes - table: the fields sent by the MDT, with the report `id`
exports.jo_mdt:registerAction("reportUpdated", function(source, report, changes)
end)
```

#### <Badge type="client" text="Client" /> mdtClosed

Fires after the MDT is closed.

```lua
exports.jo_mdt:registerAction("mdtClosed", function()
end)
```

#### <Badge type="client" text="Client" /> mdtOpened

Fires after the MDT is opened.

```lua
exports.jo_mdt:registerAction("mdtOpened", function()
end)
```

### Filters

[Filters](/DeveloperResources/filters) synchronously control permissions or replace values. Return the value expected by each filter.

#### <Badge type="server" text="Server" /> canDeleteReport

Fires before a report is deleted.

```lua
-- @param canDelete - boolean
-- @param source - integer: server ID of the player
-- @param reportId - integer: ID of the report
-- @return boolean - false to refuse the deletion
exports.jo_mdt:registerFilter("canDeleteReport", function(canDelete, source, reportId)
  return canDelete
end)
```

#### <Badge type="server" text="Server" /> canGetMDT

Fires before an MDT is given to a player at a station.

```lua
-- @param canGet - boolean
-- @param source - integer: server ID of the player
-- @param stationKey - integer: index of the station in Config.stations
-- @return boolean - false to refuse the MDT
exports.jo_mdt:registerFilter("canGetMDT", function(canGet, source, stationKey)
  return canGet
end)
```

#### <Badge type="server" text="Server" /> canManageFileLocker

Fires when a player enters a station, to decide if the **Get a MDT** and **Open file locker** prompts are shown. `canManage` is `true` when the player has one of the station's `jobs`, or when the list is empty.

```lua
-- @param canManage - boolean
-- @param source - integer: server ID of the player
-- @return boolean - false to hide the station prompts
exports.jo_mdt:registerFilter("canManageFileLocker", function(canManage, source)
  return canManage
end)
```

#### <Badge type="server" text="Server" /> canSaveCitizen

Fires before a citizen is created or updated.

```lua
-- @param canSave - boolean
-- @param source - integer: server ID of the player
-- @param data - table: the fields sent by the MDT; `id` is "new" for a creation
-- @param isNew - boolean: true for a creation
-- @return boolean - false to refuse the save
exports.jo_mdt:registerFilter("canSaveCitizen", function(canSave, source, data, isNew)
  return canSave
end)
```

#### <Badge type="server" text="Server" /> canSaveReport

Fires before a report is created or updated.

```lua
-- @param canSave - boolean
-- @param source - integer: server ID of the player
-- @param data - table: the fields sent by the MDT; `id` is "new" for a creation
-- @param isNew - boolean: true for a creation
-- @return boolean - false to refuse the save
exports.jo_mdt:registerFilter("canSaveReport", function(canSave, source, data, isNew)
  return canSave
end)
```

#### <Badge type="server" text="Server" /> canUseMDT

Fires when the MDT opens and before every server operation of the MDT: loading citizens and reports, saving, deleting, opening the MDT inventory or a file locker. Use it to restrict the MDT to some jobs, see [Restrict the MDT to some jobs](#restrict-the-mdt-to-some-jobs).

```lua
-- @param canUse - boolean
-- @param source - integer: server ID of the player
-- @return boolean - false to refuse access to the MDT
exports.jo_mdt:registerFilter("canUseMDT", function(canUse, source)
  return canUse
end)
```

#### <Badge type="server" text="Server" /> deletePicture

Fires before a citizen's photo is deleted.

```lua
-- @param canDelete - boolean
-- @param source - integer: server ID of the player
-- @param citizenId - integer: ID of the citizen
-- @param side - string: "pictureFace" or "pictureSide"
-- @return boolean - false to refuse the deletion
exports.jo_mdt:registerFilter("deletePicture", function(canDelete, source, citizenId, side)
  return canDelete
end)
```

#### <Badge type="client" text="Client" /> canOpenMDT

Fires on the client before the MDT opens. It only hides the interface; use [canUseMDT](#canusemdt) to secure the access.

```lua
-- @param canOpen - boolean
-- @return boolean - false to keep the MDT closed
exports.jo_mdt:registerFilter("canOpenMDT", function(canOpen)
  return canOpen
end)
```

#### <Badge type="client" text="Client" /> updateLangForNUI

Fires before the translations are sent to the interface.

```lua
-- @param lang - table: the translation strings
-- @return table
exports.jo_mdt:registerFilter("updateLangForNUI", function(lang)
  return lang
end)
```

### Snippets

#### Restrict the MDT to some jobs

Create a file `config/custom/jobLock.lua` with this code. Players without one of these jobs can't open the MDT or read, save or delete anything.

```lua
if IsDuplicityVersion() then
  local allowedJobs = { sheriff = true, marshal = true }
  jo.hook.registerFilter("canUseMDT", function(canUse, source)
    return canUse and allowedJobs[jo.framework:getJob(source)] == true
  end)
end
```

#### Send a Discord webhook when a report is created

Add this code to a server script of your own resource. Replace the URL with your webhook.

```lua
local webhook = "https://discord.com/api/webhooks/..."

exports.jo_mdt:registerAction("reportCreated", function(source, report)
  local message = ("**%s** wrote the report #%d: %s"):format(GetPlayerName(source), report.id, report.title)
  PerformHttpRequest(webhook, function() end, "POST", json.encode({ content = message }), { ["Content-Type"] = "application/json" })
end)
```
