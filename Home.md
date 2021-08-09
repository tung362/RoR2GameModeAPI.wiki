Welcome to the RoR2GameModeAPI wiki!  
RoR2GameModeAPI is a fully networked API for the game Risk of Rain 2 that provides a simplified way to add custom game modes, custom voteable rulebooks, custom vote polls, as well as useful utilities and callbacks.


For example projects you can check out the one included with the API [here](https://github.com/tung362/RoR2GameModeAPI/tree/main/Example) or look at my [RoR2PVP](https://github.com/tung362/RoR2PVP) mod  

### Getting started:  
1. First ensure that `RoR2GameModeAPI.dll` is included in the `BepInEx\plugins` folder.  
   - This is optional but if you want to be able to also see the documentation for the API you also have to ensure that `RoR2GameModeAPI.xml` is included    in the same folder as the `RoR2GameModeAPI.dll`.  
2. You then want to add `RoR2GameModeAPI.dll` as a reference to your project, this allows access to the API  
3. Add dependency for the API to your project's entry attribute `[BepInDependency("GameModeAPI")]`, this ensures that the API loads before your mod does to prevent errors

Namespaces to include  
```cs
using RoR2GameModeAPI;
using RoR2GameModeAPI.Utils;
```

Useful API hooks to include  
These are general use case hooks and can be used outside of game mode instances
```cs
GameModeAPI.OnPreGameStart += OnPreGameStart;
GameModeAPI.OnPostGameStart += OnPostGameStart;
GameModeAPI.OnGameEnd += OnGameEnd;
GameModeAPI.OnPlayerConnect += OnPlayerConnect;
GameModeAPI.OnPlayerDisconnect += OnPlayerDisconnect;
```

### Modules:  
Under the namespace `RoR2GameModeAPI`  

**GameModeAPI**  
[GameModeAPI](https://github.com/tung362/RoR2GameModeAPI/wiki/GameModeAPI) implements a game mode selection system to multiplayer and single player lobbies  

**VoteAPI**  
[VoteAPI](https://github.com/tung362/RoR2GameModeAPI/wiki/VoteAPI) implements a voting system to multiplayer and single player lobbies  

### Utilities:  
Under the namespace `RoR2GameModeAPI.Utils`  

**EmbeddedUtils**  
[EmbeddedUtils](https://github.com/tung362/RoR2GameModeAPI/wiki/EmbeddedUtils) useful utilities methods for handling the loading of embedded files within a assembly  

**GameModeUtils**  
[GameModeUtils](https://github.com/tung362/RoR2GameModeAPI/wiki/GameModeUtils) useful utilities methods for handling game mode functionalities  