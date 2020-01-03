# Global
Global is a local table given to any file dynamicly loaded by NosGa as fist argument and stores nearly any data NosGa is using.

# Folder structure
All files in the following folders and sub folders will be automaticly loaded by NosGa and stored in global with his name as index.
### ./data/parents
Stored in: `global.parent[...]`

Here are stored the parent classes your gameObjects can inheritance from.

### ./data/gameObjects
Stored in: `global.gameObject[...]`

Here you should store the gameObject classes used for nearly anything in NosGa.

### ./data/global
Stored in: `global[...]`

Here you should store global functions/tables/variables loaded direcly into the global table.

### ./data/structuredGlobal
Stored in: `global[...]`

Structured global is acting a little different to the other folders cause here the values are stored dependent from the sub dir.

e.g.: `./data/structuredGlobal/example/example.lua` will be stored in `global.example.example`.