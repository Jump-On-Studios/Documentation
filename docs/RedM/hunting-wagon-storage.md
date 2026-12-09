# :deer: Hunting wagon Storage
Documentation related to the `jo_hunterwagon` script.

<BuyScript script="redm/hunting-wagon" />

## 1. Installation
`jo_hunterwagon` is a standalone script: it works with all the frameworks (VORP, RSG, RedEM:RP, …). It requires [`jo_libs`](https://github.com/Jump-On-Studios/RedM-jo_libs/releases/latest/download/jo_libs.zip) 2.18.1 or later.

- Drag and drop the `jo_hunterwagon` folder in your resources folder
- Add this ensure in your server.cfg, after `jo_libs`:
```cfg
ensure jo_libs
ensure jo_hunterwagon
```
- Congratulation, the Hunting Wagon storage script is ready to be use !

:::tip 💡 Save the carcasses in the database
With our [Horse Stable](https://jumpon-studios.com/redm/horse-stable) script and [oxmysql](https://overextended.dev/oxmysql), the content of each wagon is saved in the database (`Config.saveCarcassInDB`). The table is created on the first start: no SQL file to import. Without them, the script works the same but the content is not saved.
:::

### Configuration files
The configuration is in `jo_hunterwagon/config/_default.lock`. To edit a file, copy it into `jo_hunterwagon/config/custom` and edit the copy: it replaces the default file, and your changes are kept when you update the script.

:::details Update from 1.2.x
* The resource is renamed `jo_hunterwagon`: delete the `kd_hunterwagon` folder and replace `ensure kd_hunterwagon` with `ensure jo_hunterwagon` in your server.cfg.
* `overwriteConfig.lua` and `overwriteLang.lua` are replaced by the `config` folder. Copy your changes into the matching files of `config/custom` (`global.lua` and `lang.lua`).
* The carcasses saved in the database are kept.
:::

## 2. Usage
Carry a carcass or a pelt and go at the back of a compatible wagon to store it. <br>
Go back at the back of the wagon to take it out when you are arrived where you want.

The compatible wagons and their capacity are listed in `Config.wagonsCapacity`. By default: `huntercart01`, `cart03` and `supplywagon`. The tarp only shows on the `huntercart01`.

### Debug commands
Copy `config/_default.lock/global.lua` into `config/custom` and set `Config.Debug = true` in the copy. Then restart the script: a red marker shows the drop zone at the back of the wagon, and these commands are available:
* `/spawnWagon [model]`: spawns a compatible wagon in front of you (default: `huntercart01`)
* `/spawnCarcass`: spawns a deer carcass in your arms

## 3. Configuration
<ScriptConfig scriptPath="redm/hunting-wagon" />
