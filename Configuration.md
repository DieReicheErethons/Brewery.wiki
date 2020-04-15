The config.yml contains:

* Settings
* Custom Items
* Cauldron
* Recipes
* Words

It can be freely edited at will. The changes will be applied after the command _reload_ or after a server restart.

All parts of the config are commented. The comments contain descriptions and samples.

The already existing Recipes, Words and Settings are also Samples to create additional, or your own Recipes etc.
#
**Custom Items**  
In this section you can define custom items to use in recipes further down.  
You can either define items that are recognised by their Material, Custom Name or Lore.
If matchAny: true, only one of the defined properties has to match the item, otherwise all properties have to match.  
#

**Cauldron**  
In the Cauldron Section, you can define Cauldron-Recipes. These are used right after the first Brewing step, when taking the stuff out of the Cauldron with a Bottle. These are Base-Potions, not finished Brews yet.
This basically only says what name and color the base potions of certain ingredients should have.
#

**Recipes**  
This Section contains the Recipes for the different Potions. Already existent Recipes may be edited and new ones can be added.  

The Recipes can set all Properties of the created Potions and the Brewing process. If and how long they have to age, their color, distill-time and -runs, effects when drinking, amount of alcohol, commands, messages, etc. Left out entries will not be used, or use defaults values. If you for example leave out the amount of distillruns, the Potion will not need to be distilled.

If you change the Name of a Recipe after already having brewed potions from it, those have to be Aged/Brewed further (thus updated) to receive the new name.  
#

**Words**  
Words are a list of words, sentences and letters that, according to the drunkeness of the player, may influence his Chat and change his Words. As sample every "a" may be changed into "b" etc.

Using the descriptions and samples, Words can be changed, deleted and added here.

### Change Item Textures
Here is an example Resource Pack that changes the Potion with Custom Model Data 557 to a Beer Glass  
[Download Resourcepack](https://zebradrive.de/index.php/s/hLuDo3sdFUmo6Od)