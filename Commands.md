<table>
  <tr>
    <th>Command</th><th>Description</th>
  </tr>
  <tr>
    <td>/brew ...</td><td></td>
  </tr>
  <tr>
    <td>Info</td><td>Information about your own drunkenness </td>
  </tr>
  <tr>
    <td>Info [Player]</td><td>Information about the drunkenness of [Player]</td>
  </tr>
  <tr>
    <td>/brew [Player] [Drunkenness] [Quality]</td><td>Set Player-values. Drunkenness in %, Quality from 1-10.</td>
  </tr>
  <tr>
    <td>UnLabel</td><td>Hides the detailled numbers on the label of the Potion in your hand forever</td>
  </tr>
  <tr>
    <td>Copy [Quantity]</td><td>Copies the potion in your hand including brew data. Optional you can specify the amount of copies</td>
  </tr>
  <tr>
    <td>Delete</td><td>Deletes the potion in your hand including brew data</td>
  </tr>
  <tr>
    <td>Create [Name] [Quality]</td><td>Creates a Brew, optional with given Quality<br>These Created Brews are static/unchangeable by default</td>
  </tr>
  <tr>
    <td>Static</td><td>Makes the potion in your hand unchangeable, it cannot be changed by aging or distilling anymore. Command again reverts it</td>
  </tr>
  <tr>
    <td>Persist</td><td>Makes Brewdata of of the Potion in your hand persistent -> Can be used, copied, sold in shops, deleted and used by other plugins just like any other Item, but its data will never be deleted. Command again reverts it<br>Complete Description on the Bottom of this Page!</td>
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
    <td>Configname</td><td>Display the name of the item in your hand for use in recipes</td>
  </tr>
  <tr>
    <td>Reload</td><td>Reload Config including Recipes</td>
  </tr>
</table>

**If you have WorldEdit installed and it conflicts with the command /br, it is possible to use /brew or /brewery instead!**

### Persistent Brew Data:

A Brew with persistent Data (/brew persist) can be used, copied, sold in shops, deleted and used by other plugins just like any other Item, but its data will never be deleted

**Explanation:**
Every Brew has its on unique ID. The Plugin keeps a database entry for each ID that contains all important data like Quality, Ingredients, Aging time, etc.  
Drinking or Destroying a Brew obviously also deletes the data for its ID.  
But if a Brew is copied or duplicated by, say, a shop plugin, every copy of it will have the **same ID** (Except copies made by /brew copy, they get their own).  
Now if just _one_ if these copies is being used or destroyed, the data with its ID is deleted and **every Copy** with the same ID becomes useless, as the plugin does not know the quality or alcohol level anymore.

Using the Command /brew persist, the ID of the Brew is marked persistent and the data is never deleted. Now multiple Brews with the same ID may be used or destroyed, without deleting the data.

Persistent Brews cannot be aged or distilled further, much like static/unchangeable brews.

Copies from /brew copy get their _own_ unique ID, which is _not_ persistent: So even if the Brew being copied is persistent, these copies wont be, by default.