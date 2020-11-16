Permission-Gruppen steht in **Bold** geschrieben, darunter liegende Permissions sind in der Gruppe enthalten.

Die Gruppe `brewery.user` ist die Standard Gruppe und wird an alle Spieler vergeben. Einzelne Permissions können entzogen werden. Abhängig vom Permission Plugin ist dies möglich durch:
* Setzen der Permission auf false: `brewery.createbarrel.big: false`
* Oder durch den prefix '**-**' : `-brewery.createbarrel.big`

| Permission | Beschreibung | Info |
|-------------|-------------|-----|
| **brewery.user** | **Zugriff auf alles nötige um Tränke zu brauen** | **Standardgruppe**
| brewery.cmd.unlabel | Teile der Trankbeschriftung verstecken | _cmd:_ `UnLabel` |
| brewery.createbarrel | Erstellen von allen Arten von Fässern |
| brewery.createbarrel.small | Erstellen von kleinen Fässern |
| brewery.createbarrel.big | Erstellen von großen Fässern |
| brewery.openbarrel | Öffnen von allen Arten von Fässern |
| brewery.openbarrel.small | Öffnen von kleinen Fässern |
| brewery.openbarrel.big | Öffnen von großen Fässern |
| brewery.openbarrel.mc | Öffnen von Minecraft Fässern |
| brewery.cauldron.time | Gährzeit des Bottichs mit einer Uhr ablesen |
| brewery.cauldron.insert | Zutaten in einen Bottich geben |
| brewery.cauldron.fill | Flaschen mit Brewery Sud vom Bottich abfüllen |
|  |  |
|  |  |
|  |  |
| **brewery.mod** | **Das Setzen und überprüfen von Aufwachpunkten,  sowie einloggen auch bei stärkster Trunkenheit** | **_Erlaubt Teleports zu Aufwachpunkten!_** |
| _Alles aus brewery.user_ |
| brewery.cmd.wakeup | Setzen, Überprüfen und Entfernen von Aufwachpunkten | _cmd:_ `Wakeup *`
| brewery.bypass.logindeny | Kann sich auch bei stärkster Trunkenheit einloggen |
|  |  |
|  |  |
|  |  |
| **brewery.admin** | **Zugriff auf jeden Befehl und den meisten Umgehungen** | **Standard für OP** |
| _Alles aus brewery.user_ |  |
| _Alles aus brewery.mod_ |  |
| brewery.cmd.seal | Den Trankversiegler per Command öffnen | _cmd:_ `Seal` |
| brewery.cmd.info | Informationen über die eigene Trunkenheit | _cmd:_ `Info`
| brewery.cmd.infoOther | Informationen über Trunkenheit von [Spieler] | _cmd:_ `Info [Spieler]`
| brewery.cmd.player | Setzen der Spielerwerte | _cmd:_ `[Spieler] *`
| brewery.cmd.wakeup | Setzen, Überprüfen und Entfernen von Aufwachpunkten | cmd: `Wakeup *`
| brewery.cmd.copy | Kopieren von Tränken per Command | _cmd:_ `Copy`
| brewery.cmd.delete | Entfernen von Tränken per Command | _cmd:_ `Delete`
| brewery.cmd.create | Erstellen von Tränken per Command | _cmd:_ `Create`
| brewery.cmd.drink | Simuliert trinken eines Rezeptes per Command | _cmd:_ `Drink`
| brewery.cmd.drinkOther | Lässt andere Spieler ein Rezept per Command trinken | _cmd:_ `Drink`
| brewery.cmd.puke | Bringt dich zum erbrechen per Command | _cmd:_ `Puke`
| brewery.cmd.pukeOther | Bringt andere Spieler zum erbrechen per Command | _cmd:_ `Puke`
| brewery.cmd.persist | Trank persistent machen | _cmd:_ `Persist`
| brewery.cmd.static | Trank unveränderlich machen | _cmd:_ `Static`
| brewery.cmd.reload | Config neuladen | _cmd:_ `Reload`
|  |  |
|  |  |
|  |  |
| **brewery.*** | **Zugriff auf alle Rechte, inkl. Umgehungen und Überschreibungen** | |
| _Alles aus brewery.user_ |  |
| _Alles aus brewery.mod_ |  |
| _Alles aus brewery.admin_ |  |
| brewery.bypass.overdrink | Wird trotz Config-Einstellung beim Übertrinken nicht gekickt
| brewery.bypass.teleport | Wird trotz Config-Einstellung beim Login nicht teleportiert