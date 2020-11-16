Parameters in **[]** are optional

<table>
  <tr>
    <th>Command</th><th>Description</th>
  </tr>
  <tr>
    <td>/brew ...</td><td></td>
  </tr>
  <tr>
    <td>Reload</td><td>Reload Config including Recipes</td>
  </tr>
  <tr>
    <td>Info</td><td>Information about your own drunkenness </td>
  </tr>
  <tr>
    <td>Info [Player]</td><td>Information about the drunkenness of [Player]</td>
  </tr>
  <tr>
    <td>/brew (Player) (Drunkenness) [Quality]</td><td>Set Player-values. Drunkenness in %, Quality from 1-10.</td>
  </tr>
  <tr>
    <td>Create (Recipe) [Quality] [Player]</td><td>Creates a Brew, optional with [Quality] from 1-10<br>These Created Brews are static/unchangeable by default<br>Specifying a [Player] gives the created Brew to the Player</td>
  </tr>
    <td>Drink (Recipe) [Quality] [Player]</td><td>Simulates drinking a Brew, adding drunkeness and effects, optional with given Quality<br>Specifying a [Player] will make him drink the Brew</td>
  </tr>
  <tr>
    <td>ItemName</td><td>Display the name of the item in your hand for use in recipes</td>
  </tr>
  <tr>
    <td>Seal</td><td>Open the Brew Sealing Table without crafting it, seal Brews for selling in shops</td>
  </tr>
  <tr>
    <td>UnLabel</td><td>Hides the detailled numbers on the label of the Potion in your hand forever</td>
  </tr>
  <tr>
    <td>Static</td><td>Makes the potion in your hand unchangeable, it cannot be changed by aging or distilling anymore. Command again reverts it</td>
  </tr>
  <tr>
    <td>Puke [Player] [Amount]</td><td>Makes you or the specified Player Puke, as if drunken too much. Optional, [Amount] of items to puke</td>
  </tr>
  <tr>
    <td>Wakeup Add</td><td>Set a new Wakeup Point at your Position</td>
  </tr>
  <tr>
    <td>Wakeup List [Page]</td><td>List alle Wakeup Points at [Page]</td>
  </tr>
  <tr>
    <td>Wakeup List [Page] [World]</td><td>List alle Wakeup Points at [Page] of a specific [World]</td>
  </tr>
  <tr>
    <td>Wakeup Check</td><td>Teleports to every Wakeup Point to check them</td>
  </tr>
  <tr>
    <td>Wakeup Check [id]</td><td>Teleports to the Wakeup Point with the [id] to check it</td>
  </tr>
  <tr>
    <td>Wakeup Remove [id]</td><td>Removes the Wakeup Point with [id]</td>
  </tr>
  <tr>
    <td>Copy [Quantity]</td><td>Copies the potion in your hand including brew data. Optional you can specify the amount of copies</td>
  </tr>
  <tr>
    <td>Delete</td><td>Deletes the potion in your hand including brew data</td>
  </tr>
</table>

If you have WorldEdit installed and it conflicts with the command /br, it is possible to use /brew or /brewery instead
