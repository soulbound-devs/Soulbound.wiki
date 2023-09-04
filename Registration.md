# Dungeon Stuff

## Dungeon Levels

`DungeonLevel`s are registered in `registerDungeonLevels`. Use the dungeon registration context taken into this method and register it using `DungeonRegistrationContext#registerDungeonLevel`. This takes in several parameters. First, the `DungeonLevel` you want to register, second, the `size` of your dungeon level (mainly used to generate random spawn point; should be the same as the size of your `DungeonLevel`), and lastly, the `level` of your level.

## Dungeon File Locations

Dungeon File Locations are registered in `registerDungeonFileLocations`. Use the dungeon registration context taken into this method and register it using `DungeonRegistrationContext#registerDungeonFileLocation`. This takes in three arguments, the first being a resourcelocation of your nbt file (so `src/main/resources/data/structures/dungeon_50_0.nbt` would be `new ResourceLocation(modid, "dungeon_50_0")`), secondly the size of your dungeon file location, and finally the level (this, along with the previous argument are used to choose a random file).

## Dungeon Types

Dungeon Types are mainly used for adding custom processor rules to dungeons (change certain blocks to others). They are registered in `registerDungeonTypes`. Use the dungeon registration context taken into this method and register it using `DungeonRegistrationContext#registerDungeonType`. This takes in one argument, the type. The type should be an enum implementing `DungeonType`. Look at the default implementation for how to do this.

# Seal Stuff

All seals are registered in `registerSeals`. This method gives you a `SealRegistrationContext`, which is used to register seals

## Seals With Generated Item

Seals with a generated item can be registered using `registerSeal`. This method takes in your mod id, the seal, item properties, a function for calculating how many can be on a wand at once, and a tooltip. All of these, except the seal are used for registering the item. The tooltip can be constructed using `TooltipBuilder` to build the tooltip and `TooltipComponentBuilder` to build the individual components.

## Seals With Custom Item

Seals with a custom item can be registered using `registerSealWithCustomItem`. This method takes in two arguments, the seal you want to register and a `RegistryObject<Item>` of the custom item for your seal.

## Tiered Seals With Generated Item

Tiered seals with a generated item are registered the same as normal seals with a generated item, except they are registered in `registerTieredSeal` and the seal argument needs to implement tiered AND be a seal. The method will automatically get all seals from the tier and register them

## Tiered Seals With Custom Item

Tiered seals with a custom item are registered the same as normal seals with a custom item, except they are registered in `registerTieredSealWithCustomItem` and the seal argument needs to implement tiered AND be a seal. The method will automatically get all seals from the tier and register them

# Models

Models are registered in `registerModels`. This method is passed in a `ModelRegistrationContext`, which is used to register models. Wand and spell models are registered the same, except they use two different methods, `registerWandModel` and `registerSpellModel`. These each take in the name of the model (if it is a spell model, it must match the name of the seal EXACTLY and have another file with the same name but with "_outline" appended to the end)