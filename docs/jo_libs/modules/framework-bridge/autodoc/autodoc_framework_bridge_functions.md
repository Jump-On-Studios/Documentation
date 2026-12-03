<!-- #region group_1 -->
## Constructor

### <Badge type="server" text="Server" /> jo.framework.UserClass:get()

<!-- @include: ./slots/headers.md#server|jo.framework.UserClass:get -->

Creates and returns a new User instance for the specified player <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework.UserClass:get -->

#### Syntax

```lua
jo.framework.UserClass:get(source)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

#### Return Value

Type : _[UserClass](#userclass-methods)_

> Return a User class object containing player data and methods

<!-- @include: ./slots/examples.md#server|jo.framework.UserClass:get -->

<!-- @include: ./slots/footers.md#server|jo.framework.UserClass:get -->

<!-- #endregion group_1 -->

<!-- #region group_2 -->
## UserClass Methods

### <Badge type="server" text="Server" /> UserClass:addMoney()

<!-- @include: ./slots/headers.md#server|UserClass:addMoney -->

Adds money to the player <br>

<!-- @include: ./slots/descriptions.md#server|UserClass:addMoney -->

#### Syntax

```lua
UserClass:addMoney(amount, moneyType)
```

#### Parameters

`amount` : _number_
> The amount of money to add
>

`moneyType` : _integer_
> The type of currency: `0`: dollar, `1`: gold, `2`: rol
>

<!-- @include: ./slots/examples.md#server|UserClass:addMoney -->

<!-- @include: ./slots/footers.md#server|UserClass:addMoney -->

---

### <Badge type="server" text="Server" /> UserClass:canBuy()

<!-- @include: ./slots/headers.md#server|UserClass:canBuy -->

Checks if a player has sufficient funds of a specified currency type <br>

<!-- @include: ./slots/descriptions.md#server|UserClass:canBuy -->

#### Syntax

```lua
UserClass:canBuy(price, moneyType, removeIfCan)
```

#### Parameters

`price` : _number|table_
> The amount of money the player needs to have <br> if table: {money = 1, gold = 1, rol = 1}
>

`moneyType` : _integer_ <BadgeOptional />
> `0`: dollar, `1`: gold, `2`: rol <br> default:`1`
>

`removeIfCan` : _boolean_ <BadgeOptional />
> Remove the money if the player has enough <br> default:`false`
>

#### Return Value

Type : _boolean_

> Return `true` if the player has more money than the amount

<!-- @include: ./slots/examples.md#server|UserClass:canBuy -->

<!-- @include: ./slots/footers.md#server|UserClass:canBuy -->

---

### <Badge type="server" text="Server" /> UserClass:getIdentifiers()

<!-- @include: ./slots/headers.md#server|UserClass:getIdentifiers -->

Retrieves all identifiers associated with the player <br>

<!-- @include: ./slots/descriptions.md#server|UserClass:getIdentifiers -->

#### Syntax

```lua
UserClass:getIdentifiers()
```

#### Return Value

Type : _table_

> Return the player's identifiers <br> `identifiers.identifier` - Unique identifier of the player <br> `identifiers.charid` - Unique id of the player

<!-- @include: ./slots/examples.md#server|UserClass:getIdentifiers -->

<!-- @include: ./slots/footers.md#server|UserClass:getIdentifiers -->

---

### <Badge type="server" text="Server" /> UserClass:getIdentity()

<!-- @include: ./slots/headers.md#server|UserClass:getIdentity -->

Returns the character identity in a standard shape; the fields the framework does not store stay `nil` <br>

<!-- @include: ./slots/descriptions.md#server|UserClass:getIdentity -->

#### Syntax

```lua
UserClass:getIdentity()
```

#### Return Value

Type : _table_

> Returns `{ firstname?, lastname?, birthdate?: "YYYY-MM-DD", age?: integer, gender?: "male"|"female", nationality? }`

<!-- @include: ./slots/examples.md#server|UserClass:getIdentity -->

<!-- @include: ./slots/footers.md#server|UserClass:getIdentity -->

---

### <Badge type="server" text="Server" /> UserClass:getJob()

<!-- @include: ./slots/headers.md#server|UserClass:getJob -->

Returns the current job assigned to a player <br>

<!-- @include: ./slots/descriptions.md#server|UserClass:getJob -->

#### Syntax

```lua
UserClass:getJob()
```

#### Return Value

Type : _string_

> Returns the job name of the player

<!-- @include: ./slots/examples.md#server|UserClass:getJob -->

<!-- @include: ./slots/footers.md#server|UserClass:getJob -->

---

### <Badge type="server" text="Server" /> UserClass:getJobGrade()

<!-- @include: ./slots/headers.md#server|UserClass:getJobGrade -->

Returns the current job grade assigned to a player <br>

<!-- @include: ./slots/descriptions.md#server|UserClass:getJobGrade -->

#### Syntax

```lua
UserClass:getJobGrade()
```

#### Return Value

Type : _number_

> Returns the job grade of the player

<!-- @include: ./slots/examples.md#server|UserClass:getJobGrade -->

<!-- @include: ./slots/footers.md#server|UserClass:getJobGrade -->

---

### <Badge type="server" text="Server" /> UserClass:getMoney()

<!-- @include: ./slots/headers.md#server|UserClass:getMoney -->

Gets the amount of money a player has of the specified type <br>

<!-- @include: ./slots/descriptions.md#server|UserClass:getMoney -->

#### Syntax

```lua
UserClass:getMoney(moneyType)
```

#### Parameters

`moneyType` : _integer_
> The type of currency: `0`: dollar, `1`: gold, `2`: rol
>

#### Return Value

Type : _number_

> Return the amount for this kind of money

<!-- @include: ./slots/examples.md#server|UserClass:getMoney -->

<!-- @include: ./slots/footers.md#server|UserClass:getMoney -->

---

### <Badge type="server" text="Server" /> UserClass:getRPName()

<!-- @include: ./slots/headers.md#server|UserClass:getRPName -->

Returns the roleplay name (first and last name) of the player <br>

<!-- @include: ./slots/descriptions.md#server|UserClass:getRPName -->

#### Syntax

```lua
UserClass:getRPName()
```

#### Return Value

Type : _string_

> Returns the formatted first and last name of the player

<!-- @include: ./slots/examples.md#server|UserClass:getRPName -->

<!-- @include: ./slots/footers.md#server|UserClass:getRPName -->

---

### <Badge type="server" text="Server" /> UserClass:giveGold()

<!-- @include: ./slots/headers.md#server|UserClass:giveGold -->

Adds gold to the player's account <br>

<!-- @include: ./slots/descriptions.md#server|UserClass:giveGold -->

#### Syntax

```lua
UserClass:giveGold(amount)
```

#### Parameters

`amount` : _number_
> The amount of gold to add
>

<!-- @include: ./slots/examples.md#server|UserClass:giveGold -->

<!-- @include: ./slots/footers.md#server|UserClass:giveGold -->

---

### <Badge type="server" text="Server" /> UserClass:removeMoney()

<!-- @include: ./slots/headers.md#server|UserClass:removeMoney -->

Removes money from the player <br>

<!-- @include: ./slots/descriptions.md#server|UserClass:removeMoney -->

#### Syntax

```lua
UserClass:removeMoney(amount, moneyType)
```

#### Parameters

`amount` : _number_
> The amount of money to remove
>

`moneyType` : _integer_
> The type of currency: `0`: dollar, `1`: gold, `2`: rol
>

<!-- @include: ./slots/examples.md#server|UserClass:removeMoney -->

<!-- @include: ./slots/footers.md#server|UserClass:removeMoney -->

---

### <Badge type="server" text="Server" /> UserClass:setJob()

<!-- @include: ./slots/headers.md#server|UserClass:setJob -->

Sets the current job assigned to a player <br>

<!-- @include: ./slots/descriptions.md#server|UserClass:setJob -->

#### Syntax

```lua
UserClass:setJob(job, grade)
```

#### Parameters

`job` : _string_
> The name of the job
>

`grade` : _number_
> The grade of the job
>

#### Return Value

Type : _boolean_

> Returns the combined result of the job and grade assignment

<!-- @include: ./slots/examples.md#server|UserClass:setJob -->

<!-- @include: ./slots/footers.md#server|UserClass:setJob -->

<!-- #endregion group_2 -->

<!-- #region group_3 -->
## jo.framework Methods

### <Badge type="client" text="Client" /> jo.framework:getMyIdentifiers()

<!-- @include: ./slots/headers.md#client|jo.framework:getMyIdentifiers -->

A function to get the user identifiers <br>

<!-- @include: ./slots/descriptions.md#client|jo.framework:getMyIdentifiers -->

#### Syntax

```lua
jo.framework:getMyIdentifiers()
```

<!-- @include: ./slots/examples.md#client|jo.framework:getMyIdentifiers -->

<!-- @include: ./slots/footers.md#client|jo.framework:getMyIdentifiers -->

---

### <Badge type="server" text="Server" /> jo.framework:addItemInInventory()

<!-- @include: ./slots/headers.md#server|jo.framework:addItemInInventory -->

Adds a specific item to a custom inventory with optional metadata and wait parameter <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:addItemInInventory -->

#### Syntax

```lua
jo.framework:addItemInInventory(source, invId, item, quantity, metadata, needWait)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`invId` : _string_
> The unique ID of the inventory
>

`item` : _string_
> The name of the item
>

`quantity` : _integer_
> The quantity of the item
>

`metadata` : _table_ <BadgeOptional />

> The metadata of the item
>


`needWait` : _boolean_ <BadgeOptional />
> If need to wait after the SQL insertion <br> default:`false`
>

<!-- @include: ./slots/examples.md#server|jo.framework:addItemInInventory -->

<!-- @include: ./slots/footers.md#server|jo.framework:addItemInInventory -->

---

### <Badge type="server" text="Server" /> jo.framework:addMoney()

<!-- @include: ./slots/headers.md#server|jo.framework:addMoney -->

A function to give money to a player <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:addMoney -->

#### Syntax

```lua
jo.framework:addMoney(source, amount, moneyType)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`amount` : _number_
> The amount of money to add
>

`moneyType` : _integer_ <BadgeOptional />
> `0`: dollar, `1`: gold, `2`: rol <br> default:`0`
>

#### Return Value

Type : _boolean_

> Return `true` if the money is successfully added

<!-- @include: ./slots/examples.md#server|jo.framework:addMoney -->

<!-- @include: ./slots/footers.md#server|jo.framework:addMoney -->

---

### <Badge type="server" text="Server" /> jo.framework:canUseItem()

<!-- @include: ./slots/headers.md#server|jo.framework:canUseItem -->

Checks if a player has the required quantity of a specific item in their inventory and optionally removes it <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:canUseItem -->

#### Syntax

```lua
jo.framework:canUseItem(source, item, amount, meta, remove)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`item` : _string_
> The name of the item need to use
>

`amount` : _integer_
> The quantity of the item
>

`meta` : _table_ <BadgeOptional />

> The metadata of the item
>


`remove` : _boolean_ <BadgeOptional />
> If the item has to be removed <br> default:`false`
>

#### Return Value

Type : _boolean_

> Return `true` if the player has enough quantity of the item

<!-- @include: ./slots/examples.md#server|jo.framework:canUseItem -->

<!-- @include: ./slots/footers.md#server|jo.framework:canUseItem -->

---

### <Badge type="server" text="Server" /> jo.framework:canUserBuy()

<!-- @include: ./slots/headers.md#server|jo.framework:canUserBuy -->

Checks if a player has sufficient funds of a specified currency type <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:canUserBuy -->

#### Syntax

```lua
jo.framework:canUserBuy(source, amount, moneyType, removeIfCan)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`amount` : _number_
> The amount of money the player needs to have <br> {money = 10.5, gold = 3, rol = 1.5}
>

`moneyType` : _integer|string_ <BadgeOptional />
> `0`: dollar, `1`: gold, `2`: rol <br> default:`1`
>

`removeIfCan` : _boolean_ <BadgeOptional />
> Remove the money if the player has enough <br> default:`false`
>

#### Return Value

Type : _boolean_

> Returns `true` if the player has more money than the amount

<!-- @include: ./slots/examples.md#server|jo.framework:canUserBuy -->

<!-- @include: ./slots/footers.md#server|jo.framework:canUserBuy -->

---

### <Badge type="server" text="Server" /> jo.framework:canUserPayWith()

<!-- @include: ./slots/headers.md#server|jo.framework:canUserPayWith -->

A function that checks if a player can pay multiple prices <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:canUserPayWith -->

#### Syntax

```lua
jo.framework:canUserPayWith(source, prices, removeIfCan)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`prices` : _table_

> The prices to check
>


`removeIfCan` : _boolean_ <BadgeOptional />
> Remove the prices if the player can pay
>

#### Return Value

Type : _boolean,_


<!-- @include: ./slots/examples.md#server|jo.framework:canUserPayWith -->

<!-- @include: ./slots/footers.md#server|jo.framework:canUserPayWith -->

---

### <Badge type="server" text="Server" /> jo.framework:createInventory()

<!-- @include: ./slots/headers.md#server|jo.framework:createInventory -->

Creates a custom inventory with configurable slots, weight limits, and item restrictions <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:createInventory -->

#### Syntax

```lua
jo.framework:createInventory(invName, name, invConfig)
```

#### Parameters

`invName` : _string_
> Unique id of the inventory
>

`name` : _string_
> Label of the inventory
>

`invConfig` : _table_

> Configuration of the inventory
>

> `invConfig.maxSlots` : _integer_ - Max slot of the inventory
> 
> `invConfig.maxWeight` : _float_ - Max weight of the inventory
> 
> `invConfig.acceptWeapons` : _boolean_ - Whether the inventory accepts weapons <BadgeOptional />
> 
> `invConfig.shared` : _boolean_ - If the inventory is shared between players <BadgeOptional />
> 
> `invConfig.ignoreStackLimit` : _boolean_ - If the inventory can overcoming stack limits <BadgeOptional />
> 
> `invConfig.whitelist` : _table_ - Restrict the list of items that can be put in the inventory <BadgeOptional />
> 
> `invConfig.whitelistˌ_x_ˌitem` : _string_ - Name of the whitelisted item
> 
> `invConfig.whitelistˌ_x_ˌlimit` : _integer_ - Stack limit of this item
> 

<!-- @include: ./slots/examples.md#server|jo.framework:createInventory -->

<!-- @include: ./slots/footers.md#server|jo.framework:createInventory -->

---

### <Badge type="server" text="Server" /> jo.framework:get()

<!-- @include: ./slots/headers.md#server|jo.framework:get -->

Returns the name of the current active framework being used <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:get -->

#### Syntax

```lua
jo.framework:get()
```

#### Return Value

Type : _string_

> Return the name of the current framework : <br> `"VORP"` or `"RedEM"` or `"RedEM2023"` or `"qbr"` or `"rsg"` or `"qr"` or `"rpx"`

<!-- @include: ./slots/examples.md#server|jo.framework:get -->

<!-- @include: ./slots/footers.md#server|jo.framework:get -->

---

### <Badge type="server" text="Server" /> jo.framework:getItem()

<!-- @include: ./slots/headers.md#server|jo.framework:getItem -->

Retrieves one specific item instance from a player's inventory or a custom inventory <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getItem -->

#### Syntax

```lua
jo.framework:getItem(source, item, selector, invId)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`item` : _string_
> The name of the item
>

`selector` : _table_ <BadgeOptional />

> Optional selector containing `id` and/or `metadata`
>


`invId` : _string_ <BadgeOptional />
> The custom inventory ID. If omitted, the player's inventory is used
>

#### Return Value

Type : _table|nil_

> The normalized item instance or `nil` if not found

<!-- @include: ./slots/examples.md#server|jo.framework:getItem -->

<!-- @include: ./slots/footers.md#server|jo.framework:getItem -->

---

### <Badge type="server" text="Server" /> jo.framework:getItemCount()

<!-- @include: ./slots/headers.md#server|jo.framework:getItemCount -->

Gets the quantity of a specific item in a player's inventory <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getItemCount -->

#### Syntax

```lua
jo.framework:getItemCount(source, item, meta)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`item` : _string_
> The name of the item
>

`meta` : _table_ <BadgeOptional />

> The metadata of the item
>


#### Return Value

Type : _integer_

> Return the total quantity of the item in the player's inventory

<!-- @include: ./slots/examples.md#server|jo.framework:getItemCount -->

<!-- @include: ./slots/footers.md#server|jo.framework:getItemCount -->

---

### <Badge type="server" text="Server" /> jo.framework:getItemsFromInventory()

<!-- @include: ./slots/headers.md#server|jo.framework:getItemsFromInventory -->

Retrieves all items from a specific inventory with their quantities and metadata <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getItemsFromInventory -->

#### Syntax

```lua
jo.framework:getItemsFromInventory(invId)
```

#### Parameters

`invId` : _string_
> The unique ID of the inventory
>

#### Return Value

Type : _table_

> Return the list of items with structure : <br> `item.amount` : *integer* - The amount of the item<br> `item.id` : *integer* - The id of the item<br>`item.item` : *string* - The name of the item<br>`item.metadata` : *table* - The metadata of the item<br>

<!-- @include: ./slots/examples.md#server|jo.framework:getItemsFromInventory -->

<!-- @include: ./slots/footers.md#server|jo.framework:getItemsFromInventory -->

---

### <Badge type="server" text="Server" /> jo.framework:getJob()

<!-- @include: ./slots/headers.md#server|jo.framework:getJob -->

Returns the current job assigned to a player <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getJob -->

#### Syntax

```lua
jo.framework:getJob(source)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

#### Return Value

Type : _string_

> Return the job name of the player

<!-- @include: ./slots/examples.md#server|jo.framework:getJob -->

<!-- @include: ./slots/footers.md#server|jo.framework:getJob -->

---

### <Badge type="server" text="Server" /> jo.framework:getRPName()

<!-- @include: ./slots/headers.md#server|jo.framework:getRPName -->

Returns the roleplay name (first and last name) of the player <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getRPName -->

#### Syntax

```lua
jo.framework:getRPName(source)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

#### Return Value

Type : _string_

> Return the formatted first and last name of the player

<!-- @include: ./slots/examples.md#server|jo.framework:getRPName -->

<!-- @include: ./slots/footers.md#server|jo.framework:getRPName -->

---

### <Badge type="server" text="Server" /> jo.framework:getSourceFromIdentifiers()

<!-- @include: ./slots/headers.md#server|jo.framework:getSourceFromIdentifiers -->

Retrieves the source ID from identifiers <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getSourceFromIdentifiers -->

#### Syntax

```lua
jo.framework:getSourceFromIdentifiers(identifier, charid)
```

#### Parameters

`identifier` : _string_
> The identifier to search for
>

`charid` : _string_
> The character ID to search for
>

#### Return Value

Type : _integer|boolean_

> Return the source ID if found, otherwise return false

<!-- @include: ./slots/examples.md#server|jo.framework:getSourceFromIdentifiers -->

<!-- @include: ./slots/footers.md#server|jo.framework:getSourceFromIdentifiers -->

---

### <Badge type="server" text="Server" /> jo.framework:getUser()

<!-- @include: ./slots/headers.md#server|jo.framework:getUser -->

Retrieves a player's full [UserClass](#userclass-methods) object containing all player data and methods <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getUser -->

#### Syntax

```lua
jo.framework:getUser(source)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

#### Return Value

Type : _[UserClass](#userclass-methods)_

> Return a User class object containing player data and methods

<!-- @include: ./slots/examples.md#server|jo.framework:getUser -->

<!-- @include: ./slots/footers.md#server|jo.framework:getUser -->

---

### <Badge type="server" text="Server" /> jo.framework:getUserClothes()

<!-- @include: ./slots/headers.md#server|jo.framework:getUserClothes -->

Retrieves a player's clothing data with standardized category names <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getUserClothes -->

#### Syntax

```lua
jo.framework:getUserClothes(source)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

#### Return Value

Type : _table_

> Return the list of clothes with standardized categories and properties

<!-- @include: ./slots/examples.md#server|jo.framework:getUserClothes -->

<!-- @include: ./slots/footers.md#server|jo.framework:getUserClothes -->

---

### <Badge type="server" text="Server" /> jo.framework:getUserIdentifiers()

<!-- @include: ./slots/headers.md#server|jo.framework:getUserIdentifiers -->

Retrieves all identifiers associated with a player <br> Shortcut for [jo.framework.UserClass:getIdentifiers()](./user#jo.framework.UserClass-getidentifiers) method <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getUserIdentifiers -->

#### Syntax

```lua
jo.framework:getUserIdentifiers(source)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

#### Return Value

Type : _table_

> Return the player's identifiers <br> `identifiers.identifier` - Unique identifier of the player <br> `identifiers.charid` - Unique id of the player

<!-- @include: ./slots/examples.md#server|jo.framework:getUserIdentifiers -->

<!-- @include: ./slots/footers.md#server|jo.framework:getUserIdentifiers -->

---

### <Badge type="server" text="Server" /> jo.framework:getUserIdentity()

<!-- @include: ./slots/headers.md#server|jo.framework:getUserIdentity -->

Returns the character identity in a standard shape, whatever the framework <br>
Fields the framework does not store are `nil`: VORP has an `age` but no `birthdate` or `nationality`. <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getUserIdentity -->

#### Syntax

```lua
jo.framework:getUserIdentity(source)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

#### Return Value

Type : _table|nil_

> Return `{ firstname, lastname, birthdate?: "YYYY-MM-DD", age?: integer, gender?: "male"|"female", nationality? }`, or `nil` without a character or when a custom core does not implement it

<!-- @include: ./slots/examples.md#server|jo.framework:getUserIdentity -->

<!-- @include: ./slots/footers.md#server|jo.framework:getUserIdentity -->

---

### <Badge type="server" text="Server" /> jo.framework:getUserInventoryItems()

<!-- @include: ./slots/headers.md#server|jo.framework:getUserInventoryItems -->

Retrieves all items and weapons from a player's inventory <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getUserInventoryItems -->

#### Syntax

```lua
jo.framework:getUserInventoryItems(source)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

#### Return Value

Type : _table_

> Return the list of items and weapons with structure: <br>`item.id`: *integer* - The item or weapon ID<br>`item.item`: *string* - The item or weapon name<br>`item.amount`: *integer* - The quantity<br>`item.metadata`: *table* - The metadata<br>`item.type`: *string* - `item` or `weapon`

<!-- @include: ./slots/examples.md#server|jo.framework:getUserInventoryItems -->

<!-- @include: ./slots/footers.md#server|jo.framework:getUserInventoryItems -->

---

### <Badge type="server" text="Server" /> jo.framework:getUserSkin()

<!-- @include: ./slots/headers.md#server|jo.framework:getUserSkin -->

Retrieves a player's skin data with standardized properties and formatting <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:getUserSkin -->

#### Syntax

```lua
jo.framework:getUserSkin(source)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

#### Return Value

Type : _table_

> Return the skin data

<!-- @include: ./slots/examples.md#server|jo.framework:getUserSkin -->

<!-- @include: ./slots/footers.md#server|jo.framework:getUserSkin -->

---

### <Badge type="server" text="Server" /> jo.framework:giveItem()

<!-- @include: ./slots/headers.md#server|jo.framework:giveItem -->

Adds an item to a player's inventory with optional metadata <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:giveItem -->

#### Syntax

```lua
jo.framework:giveItem(source, item, quantity, meta)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`item` : _string_
> The name of the item
>

`quantity` : _integer_
> The amount of the item to give
>

`meta` : _table_ <BadgeOptional />

> The metadata of the item
>


#### Return Value

Type : _boolean_

> Return `true` if the item is successfully given

<!-- @include: ./slots/examples.md#server|jo.framework:giveItem -->

<!-- @include: ./slots/footers.md#server|jo.framework:giveItem -->

---

### <Badge type="server" text="Server" /> jo.framework:is()

<!-- @include: ./slots/headers.md#server|jo.framework:is -->

Compares the current framework with a specified framework name <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:is -->

#### Syntax

```lua
jo.framework:is(name)
```

#### Parameters

`name` : _string_
> The name of the framework to check against <br> Supported frameworks : <br> `"VORP"` or `"RedEM"` or `"RedEM2023"` or `"qbr"` or `"rsg"` or `"qr"` or `"rpx"`
>

#### Return Value

Type : _boolean_

> Return `true` if the current framework matches the name

<!-- @include: ./slots/examples.md#server|jo.framework:is -->

<!-- @include: ./slots/footers.md#server|jo.framework:is -->

---

### <Badge type="server" text="Server" /> jo.framework:listenItemRemoved()

<!-- @include: ./slots/headers.md#server|jo.framework:listenItemRemoved -->

Listen when an item is removed of the player inventory <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:listenItemRemoved -->

#### Syntax

```lua
jo.framework:listenItemRemoved(...)
```

#### Parameters

`item` : _string|function_
> The name of the item
>

`callback` : _function_
> The function fired after remove the item <br> 1st argument: source <br> 2nd argument: the quantity removed <br> 3rd argument: metadata of the item <br> 4th argument: reason of the removal
>

<!-- @include: ./slots/examples.md#server|jo.framework:listenItemRemoved -->

<!-- @include: ./slots/footers.md#server|jo.framework:listenItemRemoved -->

---

### <Badge type="server" text="Server" /> jo.framework:mergeInventoriesConfiguration()

<!-- @include: ./slots/headers.md#server|jo.framework:mergeInventoriesConfiguration -->

Merge inventory configuration <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:mergeInventoriesConfiguration -->

#### Syntax

```lua
jo.framework:mergeInventoriesConfiguration(...)
```

#### Parameters

`...` : _table_

> The inventory configurations to merge
>


#### Return Value

Type : _table_

> The merged inventory configuration

<!-- @include: ./slots/examples.md#server|jo.framework:mergeInventoriesConfiguration -->

<!-- @include: ./slots/footers.md#server|jo.framework:mergeInventoriesConfiguration -->

---

### <Badge type="server" text="Server" /> jo.framework:onCharacterSelected()

<!-- @include: ./slots/headers.md#server|jo.framework:onCharacterSelected -->

Callback when a character is selected <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:onCharacterSelected -->

#### Syntax

```lua
jo.framework:onCharacterSelected(cb)
```

#### Parameters

`cb` : _function_
> The callback function triggered when the character is selected, contains (source:integer, isNew:boolean)
>

<!-- @include: ./slots/examples.md#server|jo.framework:onCharacterSelected -->

<!-- @include: ./slots/footers.md#server|jo.framework:onCharacterSelected -->

---

### <Badge type="server" text="Server" /> jo.framework:openInventory()

<!-- @include: ./slots/headers.md#server|jo.framework:openInventory -->

Opens a specific inventory <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:openInventory -->

#### Syntax

```lua
jo.framework:openInventory(source, invName)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`invName` : _string_
> The unique ID of the inventory
>

<!-- @include: ./slots/examples.md#server|jo.framework:openInventory -->

<!-- @include: ./slots/footers.md#server|jo.framework:openInventory -->

---

### <Badge type="server" text="Server" /> jo.framework:refundUserWith()

<!-- @include: ./slots/headers.md#server|jo.framework:refundUserWith -->

A function to refund a player with multiple prices <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:refundUserWith -->

#### Syntax

```lua
jo.framework:refundUserWith(source, prices)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`prices` : _table_

> The prices to refund
>


#### Return Value

Type : _nil_


<!-- @include: ./slots/examples.md#server|jo.framework:refundUserWith -->

<!-- @include: ./slots/footers.md#server|jo.framework:refundUserWith -->

---

### <Badge type="server" text="Server" /> jo.framework:registerUseItem()

<!-- @include: ./slots/headers.md#server|jo.framework:registerUseItem -->

Registers an item as usable and attaches a callback function that executes when the item is used <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:registerUseItem -->

#### Syntax

```lua
jo.framework:registerUseItem(item, closeAfterUsed, callback)
```

#### Parameters

`item` : _string_
> The name of the item
>

`closeAfterUsed` : _boolean_ <BadgeOptional />
> If the inventory needs to be closed after using the item <br> default:`true`
>

`callback` : _function_
> The function fired after use the item <br> 1st argument: source <br> 2nd argument: metadata of the item
>

<!-- @include: ./slots/examples.md#server|jo.framework:registerUseItem -->

<!-- @include: ./slots/footers.md#server|jo.framework:registerUseItem -->

---

### <Badge type="server" text="Server" /> jo.framework:removeInventory()

<!-- @include: ./slots/headers.md#server|jo.framework:removeInventory -->

Removes an inventory from the *server cache*, useful for reloading inventory data from the database <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:removeInventory -->

#### Syntax

```lua
jo.framework:removeInventory(invName)
```

#### Parameters

`invName` : _string_
> Unique id of the inventory
>

<!-- @include: ./slots/examples.md#server|jo.framework:removeInventory -->

<!-- @include: ./slots/footers.md#server|jo.framework:removeInventory -->

---

### <Badge type="server" text="Server" /> jo.framework:removeItem()

<!-- @include: ./slots/headers.md#server|jo.framework:removeItem -->

A function to remove an item from a player's inventory if they have enough quantity <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:removeItem -->

#### Syntax

```lua
jo.framework:removeItem(source, item, quantity, meta)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`item` : _string_
> The name of the item to remove
>

`quantity` : _integer_
> The quantity of the item to remove
>

`meta` : _table_ <BadgeOptional />

> The metadata of the item
>


#### Return Value

Type : _boolean_

> Return `true` if the item is successfully removed

<!-- @include: ./slots/examples.md#server|jo.framework:removeItem -->

<!-- @include: ./slots/footers.md#server|jo.framework:removeItem -->

---

### <Badge type="server" text="Server" /> jo.framework:removeMoney()

<!-- @include: ./slots/headers.md#server|jo.framework:removeMoney -->

A function to remove money from a player's account <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:removeMoney -->

#### Syntax

```lua
jo.framework:removeMoney(source, amount, moneyType)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`amount` : _number_
> The amount of money to remove
>

`moneyType` : _integer_ <BadgeOptional />
> `0`: dollar, `1`: gold, `2`: rol <br> default:`0`
>

#### Return Value

Type : _boolean_

> Return `true` if the money is successfully removed

<!-- @include: ./slots/examples.md#server|jo.framework:removeMoney -->

<!-- @include: ./slots/footers.md#server|jo.framework:removeMoney -->

---

### <Badge type="server" text="Server" /> jo.framework:revertClothes()

<!-- @include: ./slots/headers.md#server|jo.framework:revertClothes -->

Converts standardized clothing data back to framework-specific format <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:revertClothes -->

#### Syntax

```lua
jo.framework:revertClothes(standard)
```

#### Parameters

`standard` : _table_

> The standardized clothes data
>


#### Return Value

Type : _table_

> Return clothes data with framework-specific keys

<!-- @include: ./slots/examples.md#server|jo.framework:revertClothes -->

<!-- @include: ./slots/footers.md#server|jo.framework:revertClothes -->

---

### <Badge type="server" text="Server" /> jo.framework:revertSkin()

<!-- @include: ./slots/headers.md#server|jo.framework:revertSkin -->

Converts standardized skin data back to framework-specific format <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:revertSkin -->

#### Syntax

```lua
jo.framework:revertSkin(standard)
```

#### Parameters

`standard` : _table_

> The standardized skin data
>


#### Return Value

Type : _table_

> Return skin data with framework-specific keys

<!-- @include: ./slots/examples.md#server|jo.framework:revertSkin -->

<!-- @include: ./slots/footers.md#server|jo.framework:revertSkin -->

---

### <Badge type="server" text="Server" /> jo.framework:setItemMetadata()

<!-- @include: ./slots/headers.md#server|jo.framework:setItemMetadata -->

Updates the metadata of one specific item instance (the whole stack) in a player's inventory or a custom inventory <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:setItemMetadata -->

#### Syntax

```lua
jo.framework:setItemMetadata(source, itemId, metadata, invId)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`itemId` : _integer_
> The normalized item ID returned by `jo.framework:getItem()`
>

`metadata` : _table_

> The metadata keys to add or replace. The other keys of the item are kept
>


`invId` : _string_ <BadgeOptional />
> The custom inventory ID. If omitted, the player's inventory is used
>

#### Return Value

Type : _boolean_

> Return `true` if the metadata was successfully updated

<!-- @include: ./slots/examples.md#server|jo.framework:setItemMetadata -->

<!-- @include: ./slots/footers.md#server|jo.framework:setItemMetadata -->

---

### <Badge type="server" text="Server" /> jo.framework:standardizeClothes()

<!-- @include: ./slots/headers.md#server|jo.framework:standardizeClothes -->

Converts framework-specific clothing data to a standardized format <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:standardizeClothes -->

#### Syntax

```lua
jo.framework:standardizeClothes(clothes)
```

#### Parameters

`clothes` : _table_

> The framework-specific clothes data
>


#### Return Value

Type : _table_

> Return clothes data with standardized keys and structure

<!-- @include: ./slots/examples.md#server|jo.framework:standardizeClothes -->

<!-- @include: ./slots/footers.md#server|jo.framework:standardizeClothes -->

---

### <Badge type="server" text="Server" /> jo.framework:standardizeSkin()

<!-- @include: ./slots/headers.md#server|jo.framework:standardizeSkin -->

Converts framework-specific skin data to a standardized format <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:standardizeSkin -->

#### Syntax

```lua
jo.framework:standardizeSkin(skin)
```

#### Parameters

`skin` : _table_

> The framework-specific skin data
>


#### Return Value

Type : _table_

> Return skin data with standardized keys for components, overlays, and expressions

<!-- @include: ./slots/examples.md#server|jo.framework:standardizeSkin -->

<!-- @include: ./slots/footers.md#server|jo.framework:standardizeSkin -->

---

### <Badge type="server" text="Server" /> jo.framework:updateUserClothes()

<!-- @include: ./slots/headers.md#server|jo.framework:updateUserClothes -->

Save new clothes. <br>
The function has two ways to work: <br>
- With 2 arguments to save multiple clothes <br>
- With 3 arguments to save one piece of clothing <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:updateUserClothes -->

#### Syntax

```lua
jo.framework:updateUserClothes(...)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`clothes` : _table_

> The list of clothes to apply or the category name
>


`value` : _table_ <BadgeOptional />

> The clothing data if updating a single category
>


`overwrite` : _boolean_ <BadgeOptional />
> If `true`, the new value overwrites the previous clothes. Else, it's merged
>

<!-- @include: ./slots/examples.md#server|jo.framework:updateUserClothes -->

<!-- @include: ./slots/footers.md#server|jo.framework:updateUserClothes -->

---

### <Badge type="server" text="Server" /> jo.framework:updateUserSkin()

<!-- @include: ./slots/headers.md#server|jo.framework:updateUserSkin -->

Save new skin values. <br>
The function has two ways to work: <br>
- With 3 arguments to save multiple skin data <br>
- With 4 arguments to save only one skin data <br>

<!-- @include: ./slots/descriptions.md#server|jo.framework:updateUserSkin -->

#### Syntax

```lua
jo.framework:updateUserSkin(...)
```

#### Parameters

`source` : _integer_
> The source ID of the player
>

`skinData` : _table_

> The list of skin data with category for key and skin data for value
>


`category` : _string_
> The category of the skin data
>

`data` : _table_

> The skin data
>


`overwrite` : _boolean_ <BadgeOptional />
> If `true`, the new value overwrites the previous skin. Else, it's merged
>

<!-- @include: ./slots/examples.md#server|jo.framework:updateUserSkin -->

<!-- @include: ./slots/footers.md#server|jo.framework:updateUserSkin -->

---

### <Badge type="shared" text="Shared" /> jo.framework:addItemDataToPrice()

<!-- @include: ./slots/headers.md#shared|jo.framework:addItemDataToPrice -->

A function to add inventory item data to every item cost inside a price <br>

<!-- @include: ./slots/descriptions.md#shared|jo.framework:addItemDataToPrice -->

#### Syntax

```lua
jo.framework:addItemDataToPrice(price)
```

#### Parameters

`price` : _table_

> The price to augment
>


#### Return Value

Type : _table_

> The mutated price

<!-- @include: ./slots/examples.md#shared|jo.framework:addItemDataToPrice -->

<!-- @include: ./slots/footers.md#shared|jo.framework:addItemDataToPrice -->

---

### <Badge type="shared" text="Shared" /> jo.framework:getItemData()

<!-- @include: ./slots/headers.md#shared|jo.framework:getItemData -->

A function to get an item data <br>

<!-- @include: ./slots/descriptions.md#shared|jo.framework:getItemData -->

#### Syntax

```lua
jo.framework:getItemData(item)
```

#### Parameters

`item` : _string_
> The name of the item
>

#### Return Value

Type : _table|false_

> The item data or false if not found

<!-- @include: ./slots/examples.md#shared|jo.framework:getItemData -->

<!-- @include: ./slots/footers.md#shared|jo.framework:getItemData -->

---

### <Badge type="shared" text="Shared" /> jo.framework:getItems()

<!-- @include: ./slots/headers.md#shared|jo.framework:getItems -->

A function to get the list of items <br>

<!-- @include: ./slots/descriptions.md#shared|jo.framework:getItems -->

#### Syntax

```lua
jo.framework:getItems()
```

#### Return Value

Type : _table_

> The list of items

<!-- @include: ./slots/examples.md#shared|jo.framework:getItems -->

<!-- @include: ./slots/footers.md#shared|jo.framework:getItems -->

---

### <Badge type="shared" text="Shared" /> jo.framework:loadInventoryFiles()

<!-- @include: ./slots/headers.md#shared|jo.framework:loadInventoryFiles -->

<!-- @include: ./slots/descriptions.md#shared|jo.framework:loadInventoryFiles -->

#### Syntax

```lua
jo.framework:loadInventoryFiles(file)
```

<!-- @include: ./slots/examples.md#shared|jo.framework:loadInventoryFiles -->

<!-- @include: ./slots/footers.md#shared|jo.framework:loadInventoryFiles -->

<!-- #endregion group_3 -->
