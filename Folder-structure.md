All files in the following folders will be automatically loaded by NosGa and stored in global with its name as index.
It will load sub folders too but storing the content of it independently from the sub dir path in the most cases.
Any folder listed here is associated to a dataGroups. 
These dataGroups used to define the folders/assets to load on reload key press (defined in `nosGaConf.lua`) or by calling `global.load(dataGroups: table)`.

For more informations see:  
&#8195;	[Configs](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Configs)  
&#8195; [Engine functions](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Engine-functions)  

### ./data/states/
Here you should store the states (your main program code).

Stored in: `global.state[...]`  
dataGroup: states


### ./data/parents/
Here the parent classes are stored your gameObjects can inherit from.

Stored in: `global.parent[...]`  
dataGroup: parents

### ./data/gameObjects/
Here you should store the gameObject classes used for nearly anything in NosGa.

Stored in: `global.gameObject[...]`  
dataGroup: gameObjects

### ./data/global/
Here you should store global functions/tables/variables loaded direcly into the global table.

Stored in: `global[...]`  
dataGroup: global

### ./data/structuredGlobal/
Structured global is acting a little different to the other folders cause here the values are stored dependent from the sub dir path.

e.g.: `./data/structuredGlobal/example/example.lua` will be stored in `global.example.example`.

Stored in: `global[...]`  
dataGroup: structuredGlobal

### ./texturePacks/[`global.conf.texturePack`]/
Here you should store the textures used in your program.

Stored in: `global.texture[...]`  
dataGroup: textures

### ./mods/
The mod folder structure is nearly the same as for the main program and loaded into the same global tables.

dataGroup: mods