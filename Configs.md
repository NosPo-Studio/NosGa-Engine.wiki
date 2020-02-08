NosGa have 3 config files per default. The `controls.ini` where you define the controls of your program (see [Controls](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Controls)) and the `nosGaConf.lua` as well as `conf.lua`.

The `nosGaConf.lua` file is the main conf file loaded into `global.conf`. It **must** contain various variables important for the engine (see [NosGaConf-template](https://github.com/NosPo-Studio/NosGa-Engine/wiki/NosGaConf-template)). `conf.lua` is loaded later and can contain any variables you want. It is loaded in `gobal.conf` as well. Same named variables with `nosGaConf.lua` are overwritten.

# General settings

### defaultState: string
Defines the default State calculated after startup.

### targetFramerate: int
Defines the frames per second the engine tries to hold.  
If it is set to `-1` the engine is running on unlimited framerate.

### maxTickTime: float
Defines the maximum time a frame is allowed to be calculated.
If a frame needs more time the delta time for that frame will set to the maxTickTime what causes into a slowdown of the game instead of jerky sprites and imprecisely physic calculations.
It also sends a warm message into the console. 

### fpsCheckInterval: int
Defines the amout of frames the engine uses to calculate the avg. framerate.

### showConsole: bool
Defines if the console is showed after startup.

### showDebug: bool
Defines if the debug informations are showed after startup.

### consoleSizeY: int
Defines the size of the console on the y axix.

### directConsoleDraw: bool
If true the console is drawed on any change instead of once a frame.
This can negatively affect the performance of course.

It has only an affect if the engine is `inDev` mode and `doubleBuffering` is used.

### preferModTextures: bool
If true mod textures overwrites default textures.

### renderLayerAmout: int
Defines the amout of layers the render engine is using per default.
This can be changed for any RenderArea individually.

For more informations see: [RenderArea](https://github.com/NosPo-Studio/NosGa-Engine/wiki/RenderArea).

### useDoubleBuffering: bool
Defines if the engines uses the DoubleBuffering method by IgorTimofeev to render the frames.
This causes in way better graphic performance on cost of the memory and CPU usage.

For more informations see: [DoubleBuffering](https://github.com/IgorTimofeev/DoubleBuffering).

### useSmartCameraMove: bool
If true NosGa is using OCs gpu.copy/paste function to move the camera of RenderAreas.
This takes out the need to rerender the whole area in some cases and can cause in big performance improvements on camera movement.

It is only recommended to deactivate this for engine debugging purpose.

### useSmartMove: bool
If true NosGa is using OCs gpu.copy/paste function to move Sprites.
This takes out the need to rerender the whole Sprite in some cases and can cause in big performance improvements on Sprite movement.

Only available with DoubleBuffering enabled.  
It is only recommended to deactivate this for engine debugging purpose.

### forceSmartMove: bool
Forces SmartMove even with DoubleBuffering disabled.

For engine debugging purpose only.

### narrowUpdateExpansion: table
Defines the default narrowUpdateExpansion of all RenderAreas.

For more informations see: [RenderArea](https://github.com/NosPo-Studio/NosGa-Engine/wiki/RenderArea).

# Debug settings

*Has only an affect if isDev is true.

### isDev: bool
Defines if the engine is running in dev mode.
If true it activates some debugging features/console outputs.

It is strongly recommended to use the dev mode if you develop anything in NosGa.

### *dlDebug: bool
Defines if data loading debugging messages are printed to the console.  
If true it is printing the variable name/error msg of any dynamicly loaded file onto the console.

It is recommended to let this always true.  

### *reDebug: bool
Defines if render engine debugging messages are printed to the console.  
If true the render engine is printing any drawed/cleared sprites of a frame as well as overlapping sprites onto the console.

### *raDebug: bool
Defines if RenderArea debugging messages are printed to the console.  
If true it is printing added/removed GameObjects e.g..

### *uhDebug: bool
Defines if update handler debugging messages are printed to the console.  
Currently not used.

### *goDebug: bool
Defines if GameObject debugging messages are printed to the console.  
Currently not used.

### *ehDebug: bool
Defines if event handler debugging messages are printed to the console.  

### drawCollider: bool
If true the engine is dynamically drawing all colliders.

### drawTrigger: bool
If true the engine is dynamically drawing all triggers.

## onReload: table
Here you define the asset groups reloaded on reload key press.
It is recommended to only have groups on true you are actually changing to save time.

*For engine debugging purpose only.

For more informations see: [Folder structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure).

### conf: bool
If true it reloads the conf.

Should be always true, otherwise you can not reload the conf without a restart.

### global: bool
If true it reloads the global dir.

### structuredGlobal: bool
If true it reloads the structuredGlobal dir.

### states: bool
If true it reloads the states.

### gameObjects: bool
If true it reloads the GameObjects.

### textures: bool
If true it reloads the textures.

### parents: bool
If true it reloads the parents.

### mods: bool
If true it reloads the mods.  
But only the activated data groups.
So if you have only `onReload.textures` on true it only reloads the textures from the mods.

### *re: bool
If true it reloads the render engine.

### *uh: bool
If true it reloads the updateHandler.

### *eh: bool
If true it reloads the eventHandler.

### *GameObject: bool
If true it reloads the GameObject class.

### *RenderArea: bool
If true it reloads the RenderArea class.

## debugKeys: table
Here you can define the engine intern keys.
You need to define the keys with the OC signals key code.

Will probably outsourced to the `controls.ini` at some point.

### showConsole: int
Toggles the consoles visibility.

### writeInConsole: int
Activates the consoles text input field.  
Can be activated by clicking on it too.  
To deactivate just click somewhere else.

### showDebug: int
Toggles the debugging info visibility.

### reloadState: int
Stops and reloads the current state as well as all activated `onReload` data groups.

### rerenderScreen: int
Clears and rerenders the entire screen.
