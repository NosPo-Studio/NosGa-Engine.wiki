# Global
Global is a local table given to any file dynamicly loaded by NosGa as fist argument.
It stores nearly any data NosGa is using.
You also can use the global function `nge_getGlobal()` to get global.  
For more informations see:   
&#8195; [Folder structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure#dataglobal).

# States
The main code of your program are stored as state in `"./data/states/"` and is available in `global.state[...]`.

It is reconnement to store the most of your variables in the state table to have them avaiable in `global.state[STATE]`.

The state calculated per default can be defined in the `nosGaConf.lua` file.
To change the current calculated state use `global.changeState(state: string)`.

For more informations see:  
&#8195; [State template](https://github.com/NosPo-Studio/NosGa-Engine/wiki/State-template)  
&#8195;	[Configs](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Configs)  
&#8195; [Engine functions](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Engine-functions)  
&#8195;	[Folder structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure)  

# Asset loading 
At first after setting up the state you have to load all asset groups needed for the project.
These should happen with `global.load(assetGroups: table)`.

For more informations see:  
&#8195; [Engine functions](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Engine-functions)  
&#8195; [Folder structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure)  

# Windows
All graphics is NosGa are rendered to RenderAreas (windows), these are also managinging the GameObjects so to write a program we need to create one or multiple RenderAreas first using `global.addRA(args: table)`.

For more informations see:  
&#8195; [RenderArea](https://github.com/NosPo-Studio/NosGa-Engine/wiki/RenderArea)  

# GameObjects
In GameObjects you store the classes of your program.
After creating a RenderArea you can attach GameObjects to the RenderAreas using `RenderArea.addGO(GameObject: string)`.

For more informations see:  
&#8195; [GameObject template](https://github.com/NosPo-Studio/NosGa-Engine/wiki/GameObject-template)  
&#8195; [RenderArea](https://github.com/NosPo-Studio/NosGa-Engine/wiki/RenderArea)  
&#8195;	[Folder structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure)  

# Execution
To start the program just execute `nosGa.lua`

# Debugging
Of course the NosGa engine provides various debugging features.

### Console
The console is showing various engine debugging informations as well as your prints.
Wich engine debugging outputs are printet can be defined in the `nosGaConf.lua` file.

The console also gives the possibility to direckly run LUA code at runtime.
The text input can be activated by clicking on it or by pressing f2 (per default).
Auto completion in possible by pressing the "tab" key.
The console visibility can be toggled by pressing `f1` (per default).

For more informations see:  
&#8195;	[Configs](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Configs)  

### Asset reloading
By pressing the key `f5` (per default) you can reload defined asset groups at runtime.
So in the normal case you do not need to restart the program to have changed/new code into your program.
The asset groups to reload can be defined in the `nosGaConf.lua` file.

For more informations see:  
&#8195;	[Configs](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Configs#onreload-table)  

### Rerender
By pressing the key `f6` (per default) you can clear and totally rerender the screen.

### Runtime infos
By pressing the key `f3` (per default) you can toggle the runtime info display showing some generel debugging informations like:  
&#8195; the current framerate,  
&#8195; the current frame,  
&#8195; the enginen version etc.  

# Known problems
### Memory leak
The engine has an memory leak on restart. 
This can cause in memory oveflow as well as strange behaviour sometimes.
To work around that problem you should use the asset reloading feature all the time.
If that is not possible for some reason and you need to restart the engine you should restart the whole PC.

