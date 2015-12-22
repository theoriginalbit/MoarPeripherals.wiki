| ![Firework Launcher](https://cloud.githubusercontent.com/assets/12162603/11949693/b4477a56-a8d5-11e5-8bff-db17e2aa1e61.png) |
| ------ |
| Type: fireworklauncher |
| ID No.: 3482 |
| Name: MoarPeripherals:blockFireworkLauncher |

The **Firework Launcher** is a peripheral block that can be used to craft and launch firework rockets. It offers functions to craft firework stars and firework rockets, move them back and forth between it's internal buffer and player accessible inventory, as well as launch the completed firework rockets.  Also available in creative mode is a creative version of the Firework Launcher: it operates identically to the standard launcher with the exception that it requires no materials to construct stars and rockets and has no inventory so it cannot load pre-made stars or rockets.

An example firework builder and launcher, ["StarCaster"](https://github.com/theoriginalbit/MoarPeripherals/wiki/StarCaster), is included with MoarPeripherals.

This MoarPeripherals version of the Firework Launcher is similar to that seen in the MiscPeripherals mod (which is only compatible with older builds of ComputerCraft).

##Functions

| Name | Returns | Description
| ---- | ------- | -----------
| isCreativeLauncher() | _boolean_ answer | Returns true if the launcher is creative or false if survival.
| craftFireworkStar(_number_ color(s), _number_ shape _1_, _number_ effect _2_) | _boolean_ success, _number_ starID | Crafts a firework star with the color(s), shape, and effect specified and one gun powder, then stores it in the launcher's internal buffer.
| craftFireworkRocket(_number_ launchHeight[1-3], _table_ starIDTable) | _boolean_ success, _number_ rocketID | Crafts a ready-to-launch firework rocket and stores it in the launcher's internal buffer.
| getInventorySize() | _number_ of slots | Returns the number of slots in the player accessible inventory
| getStackInSlot(_number_ slot) | _table_ stackInfo | Returns a table of information about the item stack
| getFireworkStarIds() | _table_ starIDs | Returns a table of firework star IDs
| getFireworkRocketIds() | _table_ rocketIDs | Returns a table of firework rocket IDs
| inspectFireworkRocket(_number_ rocketID) | _string_ contents | Returns a serialized table of the contents of the firework rocket
| inspectFireworkStar(_number_ starID) | _string_ contents | Returns a serialized table of the contents of the firework star
| load(_number_ slot number) | _boolean_ success | Loads a firework star or firework rocket from player accessible inventory to the launcher's internal buffer.
| canLaunch() | _boolean_ success | Determines if a valid firework rocket is loaded and ready to launch.
| launch() | _boolean_ success | Launches the next firework rocket in the launcher's internal buffer.
| unloadFireworkStar(_number_ starID) | _boolean_ success | Moves the specified firework star from the launcher's internal buffer to player accessible inventory or drops it into the world if no inventory spaces are available.
| unloadFirworkRocket(_number_ rocketID) | _boolean_ success | Moves the specified firework rocket from the launcher's internal buffer to player accessible inventory or drops it into the world if no inventory spaces are available.

_1_

| Number | Shape | Ingredient
| ---- | ------- | -----------
| 0 | Standard Ball | none
| 1 | Large Ball | Fire Charge
| 2 | Star Shape | Gold Nugget
| 3 | Creeper Face | Head (any)
| 4 | Burst | Feather

_2_

| Number | Effect | Ingredient
| ---- | ------- | -----------
| 0 | No effect | none
| 1 | Twinkle | Glowstone dust
| 2 | Explosion Trail | Diamond
| 3 | Twinkle & Trail | Glowstone & Diamond

##Recipe

![Recipe](https://cloud.githubusercontent.com/assets/12162603/11949694/b44d32f2-a8d5-11e5-8f06-736a83f86a99.gif)

##Version History

| Build | Date | Details |
| --- | --- | --- |
| v1.5.0 | 15 December 2014 | Added Firework Launcher and Creative Firework Launcher.