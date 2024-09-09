# Instance Structures
    * Dungeons
    * Caves
    * Civilisations 
        * Villages
        * Towns
        * Castles
        * Ports (naval transport)

# Caves (Instance Type)
* Raised rock sections on world map
* Need to generate using new perlin noise
* Allow trees on top, no structures unless access is guaranteed somehow 
* Generate entrances to caves

# Village/Towns
* Buy plot 
* Place crafting stations (upgradable)
* Build house from crafted items
* Build farm fields and pens
* Purchase seeds and animals to raise
* Contains NPCs of different professions
    * NPCs have schedule of working, eating, socialising, sleeping etc
* Farms have animals and/or crops
* Include potential to buy existing establishments?
    * They make editable in build mode, players can keep or destroy
    * NPC will leave town? services from that NPC no longer available.

# TODO: Village/Town Building Generation
* Convert input of generation to build off datamaps (int[,])
    * Use several datamaps if building is multi-storey.
* Use Combinations of rectangles put together to form unique building shapes
* To populate/decorate house:
    * Use BSP to divide each section (part of the above combo) of the building up and populate it with a decoration.
    * Decorations might be:
        * Rug, fireplace, table, chest, etc
* Generate door, needs several frames of animation
* Adjust player to be drawn appropriately by the current scene, not the Game1 class. (This will need to be applied to the world map also maybe).
* A roof/higher levels of building should disappear when a player enters the building. (Only show current level of building).