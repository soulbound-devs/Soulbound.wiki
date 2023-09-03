# Basic Terms

### Extension
+ An Extension is any class implementing `ISoulboundExtension`. Extensions interface with the API in a safe and compatible way.

### Soulbound API
+ The main `SoulboundAPI` class. Almost all method in here are for internal use only and should never be called. This comes with the notable exception of `addRegistrationContext`
### Registration Context
+ Classes that implement `IRegistrationContext`. Instances of these are passed into an extension's register methods. Custom contexts can be added via `SoulboundApi#addRegistrationContext` and required using `getSealContextTypes`, `getModelContextTypes`, or `getDungeonContextTypes`. Entries in these methods can be seperated with ", " to allow for multiple contexts to be used
>+ `DungeonRegistrationContext` is the context used to register dungeon things. It is used to register:
>>+ `DungeonLevel`s in `registerDungeonLevels`
>>+ Dungeon file locations in `registerDungeonFileLocations`
>>+ `DungeonType`s in `registerDungeonTypes`