Permission Groups are written in **Bold**, permissions below them are included in the Group.

The Group `brewery.user` is the default Group and given to all Players. Included Permissions, or the whole group, can be revoked. Depending on the permission plugin this is possible by:
* Setting the permission to false: `brewery.createbarrel.big: false`
* Using the prefix '**-**' : `-brewery.createbarrel.big`

| Permission | Description | Info |
|-------------|-------------|-----|
| **brewery.user** | **Access to everything needed for brewing** | **Default Group**
| brewery.cmd.unlabel | Remove Parts of the Potionlabel | _cmd:_ `UnLabel` |
| brewery.createbarrel | Allow to create all types of Barrels |
| brewery.createbarrel.small | Allow to create small Barrels |
| brewery.createbarrel.big | Allow to create big Barrels |
| brewery.openbarrel | Allow to open all types of Barrels |
| brewery.openbarrel.small | Allow to open small Barrels |
| brewery.openbarrel.big | Allow to open big Barrels |
| brewery.openbarrel.mc | Allow to open Minecraft Barrels |
| brewery.cauldron.time | View the current Cooking time of a cauldron with a watch |
| brewery.cauldron.insert | Add Ingredients to the Cauldron |
| brewery.cauldron.fill | Fill a Bottle from a Cauldron with a brewery brew |
|  |  |
|  |  |
|  |  |
| **brewery.mod** | **Allow to maintain Wakeup Points and to login even if overdrunken** | **_Allows teleports to Wakeup-points!_** |
| _Everything from brewery.user_ |
| brewery.cmd.wakeup | Set, Check and Remove Wakeup Points | _cmd:_ `Wakeup *`
| brewery.bypass.logindeny | Can always login, even with extreme drunkeness |
|  |  |
|  |  |
|  |  |
| **brewery.admin** | **Gives access to Every Command and most bypasses** | **Default for OP** |
| _Everything from brewery.user_ |  |
| _Everything from brewery.mod_ |  |
| brewery.cmd.seal | Open the Brew Sealer by command | _cmd:_ `seal` |
| brewery.cmd.info | Information about your own drunkeness | _cmd:_ `Info`
| brewery.cmd.infoOther | Information about the drunkeness of [Player] | _cmd:_ `Info [Player]`
| brewery.cmd.player | Set Player-values | _cmd:_ `[Player] *`
| brewery.cmd.wakeup | Setzen, Überprüfen und Entfernen von Aufwachpunkten | cmd: `Wakeup *`
| brewery.cmd.copy | Copy Potions | _cmd:_ `Copy`
| brewery.cmd.delete | Delete Potions | _cmd:_ `Delete`
| brewery.cmd.create | Create Brews by command | _cmd:_ `Create`
| brewery.cmd.drink | Simulate drinking a recipe by command | _cmd:_ `Drink`
| brewery.cmd.drinkOther | Simulate other Players drinking a recipe by command | _cmd:_ `Drink`
| brewery.cmd.puke | Makes you Puke by command | _cmd:_ `Puke`
| brewery.cmd.pukeOther | Makes other players Puke by command | _cmd:_ `Puke`
| brewery.cmd.persist | Make Brew persistent | _cmd:_ `Persist`
| brewery.cmd.static | Make Brew static | _cmd:_ `Static`
| brewery.cmd.reload | Reload config | _cmd:_ `Reload`
|  |  |
|  |  |
|  |  |
| **brewery.*** | **Gives Access to every Permission, including bypasses and overrides** | |
| _Everything from brewery.user_ |  |
| _Everything from brewery.mod_ |  |
| _Everything from brewery.admin_ |  |
| brewery.bypass.overdrink | Will despite config-setting not be kicked on overdrink
| brewery.bypass.teleport | Will despite config-setting not be teleported on login