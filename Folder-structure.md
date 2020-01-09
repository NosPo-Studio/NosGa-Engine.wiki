All files in the following folders will be automaticly loaded by NosGa and stored in global with his name as index.
It will load sub folders too but storing the content of it independelty from the sub dir path in the most cases.
### ./data/states/
Stored in: `global.state[...]`

Here you should store the states (your main program code).

### ./data/parents/
Stored in: `global.parent[...]`

Here are stored the parent classes your gameObjects can inheritance from.

### ./data/gameObjects/
Stored in: `global.gameObject[...]`

Here you should store the gameObject classes used for nearly anything in NosGa.

### ./data/global/
Stored in: `global[...]`

Here you should store global functions/tables/variables loaded direcly into the global table.

### ./data/structuredGlobal/
Stored in: `global[...]`

Structured global is acting a little different to the other folders cause here the values are stored dependent from the sub dir path.

e.g.: `./data/structuredGlobal/example/example.lua` will be stored in `global.example.example`.

### ./texturePacks/[`global.conf.texturePack`]/
Stored in: `global.texture[...]`

Here you should store the textures use i your program.

### ./mods/
The mod folder structure is nearly the same as for the main program and loaded into the same global tables.