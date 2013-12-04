<table>
  <tr>
    <th>Command</th><th>Description</th>
  </tr>
  <tr>
    <td>/br Info</td><td>Information about your own drunkenness </td>
  </tr>
  <tr>
    <td>/br Info [Player]</td><td>Information about the drunkenness of [Player]</td>
  </tr>
  <tr>
    <td>/br [Player] [Drunkenness] [Quality]</td><td>Set Player-values. Drunkenness in %, Quality from 1-10.</td>
  </tr>
  <tr>
    <td>/br UnLabel</td><td>Hides the detailled numbers on the label of the Potion in your hand forever</td>
  </tr>
  <tr>
    <td>/br Copy [Quantity]</td><td>Copies the potion in your hand. Optional you can specify the amount of copies</td>
  </tr>
  <tr>
    <td>/br Delete</td><td>Deletes the potion in your hand</td>
  </tr>
  <tr>
    <td>/br Wakeup Add</td><td>Set a new Wakeup Point at your Position</td>
  </tr>
  <tr>
    <td>/br Wakeup List [Page]</td><td>List alle Wakeup Points at [Page]</td>
  </tr>
  <tr>
    <td>/br Wakeup List [Page] [World]</td><td>List alle Wakeup Points at [Page] of a specific [World]</td>
  </tr>
  <tr>
    <td>/br Wakeup Check</td><td>Teleports to every Wakeup Point to check them</td>
  </tr>
  <tr>
    <td>/br Wakeup Check [id]</td><td>Teleports to the Wakeup Point with the [id] to check it</td>
  </tr>
  <tr>
    <td>/br Wakeup Remove [id]</td><td>Removes the Wakeup Point with [id]</td>
  </tr>
  <tr>
    <td>/br Reload</td><td>Reload Config including Recipes</td>
  </tr>
</table>

**If you have WorldEdit installed and it conflicts with the command /br, it is possible to use /brew or /brewery instead!**

## Permissions

<table>
  <tr>
    <th>Permission</th><th>Accessible Command</th><th>Description</th>
  </tr>
  <tr>
    <td>brewery.cmd.unlabel</td><td>UnLabel</td><td>Remove Parts of the Potionlabel</td>
  </tr>
  <tr>
    <td>brewery.cmd.info</td><td>Info</td><td>Information about your own drunkeness</td>
  </tr>
  <tr>
    <td>brewery.cmd.infoOther</td><td>Info [Player]</td><td>Information about the drunkeness of [Spieler]</td>
  </tr>
  <tr>
    <td>brewery.cmd.player</td><td>[Player] *</td><td>Set Player-values</td>
  </tr>
  <tr>
    <td>brewery.cmd.wakeup</td><td>Wakeup *</td><td>Set, Check and Remove Wakeup Points</td>
  </tr>
  <tr>
    <td>brewery.cmd.copy</td><td>Copy</td><td>Copy Potions</td>
  </tr>
  <tr>
    <td>brewery.cmd.delete</td><td>Delete</td><td>Delete Potions</td>
  </tr>
  <tr>
    <td>brewery.cmd.reload</td><td>Reload</td><td>Reload config</td>
  </tr>
  <tr>
    <td>brewery.bypass.logindeny</td><td></td><td>Can always login, even with extreme drunkeness</td>
  </tr>
  <tr>
    <td>brewery.bypass.overdrink</td><td></td><td>Will despite config-setting not be kicked on overdrink</td>
  </tr>
    <td>brewery.bypass.teleport</td><td></td><td>Will despite config-setting not be teleported on login</td>
  </tr>
</table>