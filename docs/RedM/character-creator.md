---
outline: [2,4]
---

# :cowboy_hat_face: Character Creator

Documentation related to the `jo_character_creator` script.

`jo_character_creator` replaces the character creation of your framework. On a theatre stage, a new player chooses a sex, fills in an identity, shapes the face and the body, picks an outfit, and the character is created in your framework.

<BuyScript script="redm/character-creator" />

## 1. Installation

`jo_character_creator` works with **VORP** and **RSG**.

The script requires:

- the latest version of `jo_libs`
- `oxmysql`
- OneSync
- a server build `6231` or newer

To install `jo_character_creator`:

1. Download the latest [`jo_libs`](https://github.com/Jump-On-Studios/RedM-jo_libs/releases/latest/download/jo_libs.zip) release.
2. Unzip it and place the `jo_libs` folder in your resources folder.
3. Download `jo_character_creator` from your [account](https://jumpon-studios.com/account).
4. Unzip it and place the `jo_character_creator` folder in your resources folder.
5. Start the resources in this order in your `server.cfg`:

```cfg
ensure oxmysql
ensure jo_libs
ensure jo_character_creator
```

6. Edit the character script of your framework so that it opens this creator, as explained below. The creator of your framework is used again when `jo_character_creator` is stopped.

:::: details For VORP

Edit two files of `vorp_character`: the first one opens the creator, the second one shows the full appearance of the characters on the selection screen.

::: code-group
```lua:line-numbers=189 [vorp_character/client/createCharacter.lua]
RegisterNetEvent("vorpcharacter:startCharacterCreator")
AddEventHandler("vorpcharacter:startCharacterCreator", function()
	if GetResourceState("jo_character_creator") == "started" then -- [!code ++]
		ShutdownLoadingScreen() -- [!code ++]
		return TriggerServerEvent("jo_character_creator:server:requestOpen") -- [!code ++]
	end -- [!code ++]
	exports.weathersync:setSyncEnabled(false)
```
<!--@include: ../snippets/vorp-character-editing.md-->
:::

::::

:::: details For RSG

Edit two files of `rsg-character`: the first one opens the creator for new characters, the second one hides the loading screen of the character selection.

::: code-group
```lua:line-numbers=63 [rsg-character/server/sv_appearance.lua]
function RSG.OpenCreatorFor(src, data)
    CreatorSessions[src] = { cid = data and data.cid, isNew = data ~= nil, created = false }
    RSG.SetPrivateBucket(src)
    if data and GetResourceState('jo_character_creator') == 'started' then -- [!code ++]
        return TriggerEvent('jo_character_creator:server:open', src, { cid = data.cid }) -- [!code ++]
    end -- [!code ++]
    TriggerClientEvent('rsg-character:client:OpenCreator', src, data, data == nil)
end
```
```lua:line-numbers=283 [rsg-character/client/creator.lua]
RegisterNetEvent('rsg-character:client:OpenCreator', function(data, empty)
    Cid = data and data.cid or nil
    PendingSelectedSex = data and data.selectedSex or nil
    Skinkosong = (not data and empty) and true or false

    StartCreator()

end)

RegisterNetEvent('jo_character_creator:client:open', function() -- [!code ++]
    UI.HideLoadingScreen() -- [!code ++]
end) -- [!code ++]
```
:::

An existing character without appearance keeps the creator of `rsg-character`.

::::

The **Character Creator** script is now ready to use.

## 2. Usage

The creator opens by itself when a player has to create a character. Each player is alone in a private instance until the character is created.

:::: tabs
::: tab 🎬 Opening the creator
- **VORP** — The creator opens for a player without any character, and when a player chooses an empty slot on the character selection.
- **RSG** — The creator opens when a player chooses an empty slot on the character selection.

##### Try it as an administrator

1. Set `Config.debugMode = true`.
2. Restart the script.
3. Use the `/openCC` command in game. It requires the `command.openCC` ACE permission.

On VORP, confirming creates a real additional character. On RSG, this command only lets you look at the creator: `rsg-character` refuses a new character while another one is loaded.
:::

::: tab 🎭 Choosing the sex
Two characters with a random appearance wait on the stage.

1. Press `←` for the male character or `→` for the female one. The camera moves to the selected character.
2. Press `↓` to go back to the view of both characters.
3. Press `ENTER` to continue with the selected character.

From the main menu, press `BACKSPACE` to come back to this choice.
:::

::: tab 📝 Filling in the identity
The first lines of the main menu are the identity of the character.

1. Open **Name** and enter the first name and the last name.
2. Fill in the other fields:
   - **VORP** — Nickname and description, both optional.
   - **RSG** — Nationality and birth date, both required.
   - The [custom fields](#_4-custom-fields) added by your server, if any.

The server checks each entry. When it refuses one, the window opens again with the reason and the text already typed.

**Appearance** and **Outfit** stay locked until the name and the required fields are filled in.
:::

::: tab 🧔 Shaping the appearance
Open **Appearance** to edit the character:

- **Randomize All** — Draw a new random appearance. Hold `R` to confirm, all the current settings are replaced.
- **Heritage** and **Skin tone** — Choose the base face and the color of the skin.
- **Age** — Set the age. The wrinkles follow it.
- **Head** — Eye color, eyebrows, teeth, head shape, lifestyle (ageing, acne, complexion, skin mottling, freckles, moles, spots) and scars. Several scars can be combined.
- **Body** — Height, build, weight, torso shape and legs shape.
- **Hair** — Hairstyle, facial hair and their color. The eyebrows follow the color of the hair.
- **Makeup** — Foundation, blusher, eyeshadow, eyeliner and lipstick, with their colors and opacity.

Press `TAB` to hide the clothes and see the body.

On RSG, the settings that the framework cannot restore (right eyelid, left eyelid and lower lip depth) are not displayed.
:::

::: tab 👔 Choosing an outfit
1. Open **Outfit**. Each tile shows a premade outfit of the game.
2. Move between the tiles with the arrow keys. The character tries on the current outfit.
3. Change the colorway with `Q` and `E`.
4. Press `ENTER` to choose it. A tick marks the chosen outfit.

An outfit is required to finish the creation.
:::

::: tab ✅ Confirming the character
Select **Confirm** in the main menu. It is available once the identity is complete and an outfit is chosen.

The server checks the whole character before the creator closes. If something is refused, a notification gives the reason and the player stays in the creator.

The character is then created in the framework, and the player appears at `Config.locations.first_spawn`. On RSG, the player then chooses a spawn point in the framework's own menu.
:::
::::

##### Default controls

| Key | Context | Action |
| --- | --- | --- |
| `←` / `→` | Sex choice | Select the male or the female character |
| `↑` / `↓` | Menu | Move in the menu |
| `←` / `→` | Menu | Adjust the first slider |
| `Q` / `E` | Menu | Adjust the second slider |
| `W` `A` `S` `D` | Shape settings | Move the cursor of the setting |
| Arrow keys | Outfit | Move between the outfits |
| `Q` / `E` | Outfit | Change the colorway |
| `ENTER` | Everywhere | Select |
| `BACKSPACE` | Menu | Go back |
| `R` (hold) | Randomize All | Draw a new random appearance |
| `TAB` | Appearance | Hide or show the clothes |
| Left click | Menu | Turn the head |
| Right click | Everywhere | Zoom on the mouse position |

:::tip Clothing Store
If you also use the [Clothing Store](/RedM/clothing-store), its `Config.openStoreNewCharacter` option opens the store right after the creation of a character.
:::

## 3. Configuration

<ScriptConfig scriptPath="redm/character-creator" />

## 4. Custom fields

Ask your players for more than a name: a birthplace, a background, a former occupation... Each custom field adds a line to the main menu of the creator, below the name and the fields of your framework.

The creator displays the fields and the server checks their values, but **the creator does not store them**. You receive them in the [characterCreated](#charactercreated) action, and you decide what to do with them.

### Add the fields

Copy `config/_default.lock/config.lua` into `config/custom/` and fill in the `fields` list at the end of `Config.form`:

```lua [config/custom/config.lua]
fields = {
  { id = "birthplace", type = "text",     label = "Birthplace",             maxLength = 40, required = true },
  { id = "background", type = "textarea", label = "Background",             maxLength = 500 },
  { id = "siblings",   type = "number",   label = "Brothers and sisters",   min = 0, max = 12, step = 1 },
  { id = "arrival",    type = "date",     label = "Arrival in the state",   yearRange = { 1880, 1899 } },
  { id = "literate",   type = "boolean",  label = "Can read and write" },
  { id = "occupation", type = "select",   label = "Former occupation",      required = true, options = {
    { value = "farmer", label = "Farmer" },
    { value = "hunter", label = "Hunter" },
    { value = "doctor", label = "Doctor" },
  } },
},
```

Each field has a unique `id`: it is the name you use to read its value later.

| `type` | In the menu | Value you receive |
| --- | --- | --- |
| `text` | Window with one line of text | _string_ |
| `textarea` | Window with several lines of text | _string_ |
| `number` | Window with a number | _number_ between `min` and `max` |
| `date` | Window with a date | _string_ as `YYYY-MM-DD` |
| `boolean` | Slider: Yes / No | _boolean_ |
| `select` | Slider with the options | The `value` of the option, not its `label` |

- **Required fields** — With `required = true`, **Appearance**, **Outfit** and **Confirm** stay locked until the player fills in the field. For a `boolean`, both Yes and No are valid answers.
- **Optional fields** — A field left empty is `nil` in the values you receive.
- **Translation** — Remove `label` to use the language key `Lang.field_<id>` instead, for example `Lang.field_birthplace`.
- **Fields for some players only** — Add or remove fields for each player with the [identityFields](#identityfields) filter.

:::tip A field is missing in the menu?
A field with a mistake (unknown type, `id` already used, `select` without options...) is left out. The reason is displayed in the server console when a player opens the creator.
:::

### Use the values

The values are in `data.fields`, by field `id`, when the [characterCreated](#charactercreated) action is triggered. With the fields above, `data.fields` looks like this:

```lua
{
  birthplace = "Valentine",
  background = "Raised on a small farm...",
  siblings = 3,
  arrival = "1894-05-12",
  literate = true,
  occupation = "farmer",
}
```

Write your code in your own resource, not in `jo_character_creator`. The examples below use a resource named `my_character_fields`, started after `jo_character_creator`:

```lua [my_character_fields/fxmanifest.lua]
fx_version "cerulean"
game "rdr3"
rdr3_warning "I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships."
lua54 "yes"

shared_script "@jo_libs/init.lua"

server_scripts {
  "@oxmysql/lib/MySQL.lua",
  "server.lua",
}

jo_libs {
  "framework-bridge",
}

dependencies {
  "oxmysql",
  "jo_libs",
  "jo_character_creator",
}
```

#### Example: save the values

Save all the fields of the character in your own table. `getUserIdentifiers` returns the identifiers of the new character on every framework.

```lua [my_character_fields/server.lua]
MySQL.ready(function()
  MySQL.query.await([[
    CREATE TABLE IF NOT EXISTS my_character_fields (
      identifier VARCHAR(50) NOT NULL,
      charid INT NOT NULL,
      fields LONGTEXT NOT NULL,
      PRIMARY KEY (identifier, charid)
    )
  ]])
end)

exports.jo_character_creator:registerAction("characterCreated", function(source, data, created)
  -- The framework can still refuse the character
  if not created then return end

  local identifiers = jo.framework:getUserIdentifiers(source)
  MySQL.insert.await("INSERT INTO my_character_fields (identifier, charid, fields) VALUES (?, ?, ?)", {
    identifiers.identifier,
    identifiers.charid,
    json.encode(data.fields),
  })
end)
```

#### Example: read the values later

Load the saved values each time a player selects a character, and share them with your other scripts through the player state.

```lua [my_character_fields/server.lua]
jo.framework:onCharacterSelected(function(source)
  local identifiers = jo.framework:getUserIdentifiers(source)
  local fields = MySQL.scalar.await("SELECT fields FROM my_character_fields WHERE identifier = ? AND charid = ?", {
    identifiers.identifier,
    identifiers.charid,
  })
  Player(source).state:set("characterFields", fields and json.decode(fields) or {}, true)
end)
```

Any script can then read them:

```lua
-- Client
local fields = LocalPlayer.state.characterFields
if fields and fields.literate == false then
  print("You cannot read this letter")
end

-- Server
local fields = Player(source).state.characterFields
print(fields and fields.birthplace)
```

:::warning
The player state is visible to all the clients. Do not share a value that must stay secret this way.
:::

#### Example: give a bonus based on a choice

Give some starting money that depends on the former occupation:

```lua [my_character_fields/server.lua]
local startingMoney = {
  farmer = 20,
  hunter = 15,
  doctor = 50,
}

exports.jo_character_creator:registerAction("characterCreated", function(source, data, created)
  if not created then return end

  local amount = startingMoney[data.fields.occupation]
  if amount then
    jo.framework:addMoney(source, amount, 0) -- 0: dollars
  end
end)
```

### Add your own rules

The server already checks the type, the length and the limits of each value. Use the [isValidIdentity](#isvalididentity) filter for any other rule. The text you return is displayed to the player:

```lua [my_character_fields/server.lua]
exports.jo_character_creator:registerFilter("isValidIdentity", function(valid, source, identity)
  if valid ~= true then return valid end

  -- nil while the player has not filled in the field yet
  local background = identity.fields.background
  if background and #background < 50 then
    return "Your background is too short, tell us more about your character"
  end
  return true
end)
```

## 5. FAQ

:::details Why does the creator of my framework open instead of this one?

Your framework has not been edited yet, or an update of its character script removed the edit. Follow the steps for your framework in [Installation](#_1-installation), and make sure that `jo_character_creator` is started.
:::

:::details Why is Confirm locked?

The name, all the required fields and an outfit are needed. Complete the identity first: it unlocks **Appearance** and **Outfit**. Then choose an outfit with `ENTER`, moving over it is not enough.
:::

:::details Why is the name refused on RSG?

`rsg-character` only accepts names of 2 to 20 letters, with a capital first letter followed by lowercase letters. The creator applies the same rule. `rsg-character` also has its own list of forbidden words: a name from this list is only refused after the confirmation, and the player goes back to the character selection.
:::

:::details Why is there a curtain where I moved the creator?

The curtain belongs to the theatre used by default. Set `Config.curtain = false` when `Config.locations` places the characters somewhere else.
:::

:::details Where are the values of my own fields saved?

The creator checks them but does not store them. See [Custom fields](#_4-custom-fields) to save and use them.
:::

## 6. For developers

`jo_character_creator` exposes [Actions](/DeveloperResources/actions) and [Filters](/DeveloperResources/filters) through the hook system. A hook must be registered on the side shown by its badge. Client hooks change what the player sees, use the server ones for any rule that must be enforced.

### Actions

Actions run at specific points in the script. Their callbacks do not return a value.

#### <Badge type="client" text="Client" /> afterSave

Triggered once the server has accepted the character and the creator has closed, while the framework creates the character. Use [characterCreated](#charactercreated) to know the result.

```lua
-- @param character - table the character sent to the server
--   character.firstname, character.lastname - string
--   character.fields - table values of the identity fields by id
--   character.skin - table appearance
--   character.comps - table clothes
exports.jo_character_creator:registerAction("afterSave", function(character)
    -- Your code here
end)
```

#### <Badge type="client" text="Client" /> beforeSave

Triggered each time the player confirms, before the character is sent to the server. The server can still refuse it.

```lua
-- @param character - table same content as in afterSave
exports.jo_character_creator:registerAction("beforeSave", function(character)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> characterCreated

Triggered after the framework has answered to the creation. Always check `created` before giving anything to the player. See [Custom fields](#_4-custom-fields) for complete examples.

```lua
-- @param source - integer server ID of the player
-- @param data - table the created character
--   data.firstname, data.lastname - string
--   data.age - integer
--   data.nickname, data.charDescription - string|nil (VORP)
--   data.nationality, data.birthdate - string (RSG), birthdate as YYYY-MM-DD
--   data.fields - table values of your custom fields by id
--   data.skin, data.comps - table appearance and clothes, already converted for the framework
-- @param created - boolean true when the framework created the character
exports.jo_character_creator:registerAction("characterCreated", function(source, data, created)
    if not created then return end
    -- Your code here
end)
```

#### <Badge type="client" text="Client" /> creatorClosed {#creatorclosed-client}

Triggered when the creator closes on the client.

```lua
-- @param reason - string "confirmed" (the player is at the spawn location, before the screen fades in) or "stopped" (the script was stopped)
exports.jo_character_creator:registerAction("creatorClosed", function(reason)
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> creatorClosed {#creatorclosed-server}

Triggered once at the end of each creation.

```lua
-- @param source - integer server ID of the player
-- @param reason - string "confirmed" (just before the framework creates the character), "dropped" (the player left) or "stopped" (the script was stopped)
exports.jo_character_creator:registerAction("creatorClosed", function(source, reason)
    -- Your code here
end)
```

#### <Badge type="client" text="Client" /> creatorOpened {#creatoropened-client}

Triggered at the very beginning of the opening, before the screen fades out.

```lua
exports.jo_character_creator:registerAction("creatorOpened", function()
    -- Your code here
end)
```

#### <Badge type="server" text="Server" /> creatorOpened {#creatoropened-server}

Triggered when the server has accepted to open the creator, after the [canOpenCreator](#canopencreator) filter.

```lua
-- @param source - integer server ID of the player
-- @param data - table data given by the framework ({ cid } on RSG, empty on VORP)
exports.jo_character_creator:registerAction("creatorOpened", function(source, data)
    -- Your code here
end)
```

#### <Badge type="client" text="Client" /> sexSelected

Triggered when the player validates the sex of the character, and again each time the player comes back to this choice and validates it.

```lua
-- @param model - string "mp_male" or "mp_female"
exports.jo_character_creator:registerAction("sexSelected", function(model)
    -- Your code here
end)
```

### Filters

Filters replace a value or decide a permission. Always return a value, changed or not.

#### <Badge type="client" text="Client" /> appearanceMenuItems

Fires each time the **Appearance** menu is built, to add, remove or change its lines ([menu items](/jo_libs/modules/menu/items)).

The lines of the creator are identified by `data.id`: `randomizeAll`, `heritage`, `skinTone`, `age`, `head`, `body`, `hair` and `makeup`. Do not rely on their position.

```lua
-- @param items - table list of menu items
-- @param model - string "mp_male" or "mp_female"
-- @return table the list of menu items
exports.jo_character_creator:registerFilter("appearanceMenuItems", function(items, model)
    -- Example: remove the makeup
    for i = #items, 1, -1 do
        if items[i].data and items[i].data.id == "makeup" then
            table.remove(items, i)
        end
    end
    return items
end)
```

#### <Badge type="server" text="Server" /> canOpenCreator

Fires before the creator opens for a player.

A refused player who has no loaded character is disconnected with your text, because the character selection is already closed. A player who is already playing only receives a notification.

```lua
-- @param allowed - boolean|string current decision
-- @param source - integer server ID of the player
-- @param data - table data given by the framework ({ cid } on RSG, empty on VORP)
-- @return boolean|string true to open, false to refuse with the default text, or the text of the refusal
exports.jo_character_creator:registerFilter("canOpenCreator", function(allowed, source, data)
    if allowed ~= true then return allowed end
    if not IsPlayerAceAllowed(source, "character.create") then
        return "You are not allowed to create a character"
    end
    return true
end)
```

#### <Badge type="server" text="Server" /> characterData

Fires when a confirmed character has passed all the checks, before its creation. Use it to change what the framework receives.

The result is not checked again. It is ignored when `firstname`, `lastname`, `skin` or `comps` is missing. The character slot (`cid`) cannot be changed.

```lua
-- @param data - table the character
--   data.firstname, data.lastname - string
--   data.age - integer
--   data.nickname, data.charDescription - string|nil (VORP)
--   data.nationality, data.birthdate - string (RSG), birthdate as YYYY-MM-DD
--   data.fields - table values of your own fields by id
--   data.skin, data.comps - table appearance and clothes
-- @param source - integer server ID of the player
-- @return table the character
exports.jo_character_creator:registerFilter("characterData", function(data, source)
    return data
end)
```

#### <Badge type="server" text="Server" /> identityFields

Fires when the creator opens, to add or remove fields for a player. A field has the same format as in `Config.form.fields`. The fields required by the framework are not in this list and always stay in the menu.

```lua
-- @param fields - table list of your own fields
-- @param source - integer server ID of the player
-- @return table the list of fields
exports.jo_character_creator:registerFilter("identityFields", function(fields, source)
    fields[#fields + 1] = {
        id = "birthplace",
        type = "text",
        label = "Birthplace",
        maxLength = 40,
        required = true,
    }
    return fields
end)
```

#### <Badge type="server" text="Server" /> isValidIdentity

Fires after the checks of the script, for each entry of the player and again at the confirmation. While the player is still typing, `firstname`, `lastname` or a field can be `nil`.

```lua
-- @param valid - boolean|string current decision
-- @param source - integer server ID of the player
-- @param identity - table
--   identity.firstname, identity.lastname - string|nil
--   identity.fields - table values of all the fields by id, framework ones included
-- @return boolean|string true to accept, false to refuse with the default text, or the text shown to the player
exports.jo_character_creator:registerFilter("isValidIdentity", function(valid, source, identity)
    if valid ~= true then return valid end
    if identity.lastname == "Morgan" then
        return "This last name is already taken"
    end
    return true
end)
```

#### <Badge type="client" text="Client" /> mainMenuItems

Fires when the main menu is built, after each choice of the sex, to add, remove or change its lines ([menu items](/jo_libs/modules/menu/items)).

The lines of the creator are identified by `data.id` (`name`, `appearance`, `outfit`, `confirm`), and the identity fields by `data.field`. Do not rely on their position. The player cannot finish the creation without the **Confirm** line, the **Outfit** line and the lines of the required fields.

Set `disabledIfNoName = true` on your own line to lock it until the identity is complete.

```lua
-- @param items - table list of menu items
-- @param model - string "mp_male" or "mp_female"
-- @return table the list of menu items
exports.jo_character_creator:registerFilter("mainMenuItems", function(items, model)
    table.insert(items, 1, {
        title = "Server rules",
        data = { id = "serverRules" },
        onClick = function()
            -- Your code here
        end,
    })
    return items
end)
```

#### <Badge type="client" text="Client" /> outfitsList

Fires when the creator opens, once for each sex, to change the outfits offered to the player.

An outfit without `components` is left out. An empty list is ignored, because an outfit is required.

```lua
-- @param outfits - table list of colorways by outfit name
--   outfits[name][i].components - table list of component hashes
--   outfits[name][i].image - string|nil URL or nui:// path of the thumbnail, for your own outfits
-- @param model - string "mp_male" or "mp_female"
-- @return table the outfits
exports.jo_character_creator:registerFilter("outfitsList", function(outfits, model)
    if model == "mp_male" then
        outfits["Farmer"] = {
            {
                components = {
                    joaat("CLOTHING_ITEM_M_SHIRT_002_TINT_001"),
                    joaat("CLOTHING_ITEM_M_PANTS_001_TINT_003"),
                    joaat("CLOTHING_ITEM_M_BOOTS_000_TINT_004"),
                },
            },
        }
    end
    return outfits
end)
```

#### <Badge type="client" text="Client" /> randomSkin

Fires each time a random appearance is drawn: for the two characters of the sex choice and for **Randomize All**.

The age and the height are kept within the limits of `Config.parameters`, and the model cannot be changed.

```lua
-- @param skin - table the random appearance
-- @param model - string "mp_male" or "mp_female"
-- @return table the appearance
exports.jo_character_creator:registerFilter("randomSkin", function(skin, model)
    skin.age = 25
    return skin
end)
```

#### <Badge type="server" text="Server" /> spawnLocation

Fires at the confirmation, after [characterData](#characterdata), to choose where the player appears. On RSG, the spawn menu of the framework opens afterwards.

```lua
-- @param location - vector4 Config.locations.first_spawn
-- @param source - integer server ID of the player
-- @param data - table the character returned by characterData
-- @return vector4 the spawn location
exports.jo_character_creator:registerFilter("spawnLocation", function(location, source, data)
    return location
end)
```

### Events

Use these events to open the creator from your own character selection.

#### <Badge type="server" text="Server" /> jo_character_creator:server:open

Opens the creator for a player. This is a local server event, clients cannot trigger it.

```lua
-- @param source - integer server ID of the player
-- @param data - table|nil { cid = integer } character slot, for RSG
TriggerEvent("jo_character_creator:server:open", source, data)
```

#### <Badge type="client" text="Client" /> jo_character_creator:server:requestOpen

Asks the server to open the creator for the local player. The request is ignored when the player already has a loaded character.

```lua
TriggerServerEvent("jo_character_creator:server:requestOpen")
```
