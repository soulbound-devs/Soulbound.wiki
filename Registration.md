# Dungeon Stuff

## Dungeon Levels

`DungeonLevel`s are registered in `registerDungeonLevels`. Use the dungeon registration context taken into this method and register it using `DungeonRegistrationContext#registerDungeonLevel`. This takes in several parameters. First, the `DungeonLevel` you want to register, second, the `size` of your dungeon level (mainly used to generate random spawn point; should be the same as the size of your `DungeonLevel`), and lastly, the `level` of your level.

## Dungeon File Locations

Dungeon File Locations are registered in `registerDungeonFileLocations`. Use the dungeon registration context taken into this method and register it using `DungeonRegistrationContext#registerDungeonFileLocation`. This takes in three arguments, the first being a resourcelocation of your nbt file (so `src/main/resources/data/structures/dungeon_50_0.nbt` would be `new ResourceLocation(modid, "dungeon_50_0")`), secondly the size of your dungeon file location, and finally the level (this, along with the previous argument are used to choose a random file).

## Dungeon Types

Dungeon Types are mainly used for adding custom processor rules to dungeons (change certain blocks to others). They are registered in `registerDungeonTypes`. Use the dungeon registration context taken into this method and register it using `DungeonRegistrationContext#registerDungeonType`. This takes in one argument, the type. The type should be an enum implementing `DungeonType`. Look at the default implementation for how to do this.