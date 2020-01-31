The engine have some general functions stored in `global`.  
For more informations about adding new functions/variables see: [Folder structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure#dataglobal).

# Console output
All these output methods are outputing into the console as well as into the logfile `"./logs/nosGa.log"`.
### global.log(...)
Is printing the arguments into the console with `[INFO] ` in front of it.
It should be used to output basic infos.

### global.warn(...)
Is acting like `global.log()` but sets `[WARN] ` in front of it.
It should be used to output warnings.

### global.error(...)
Is acting like `global.log()` but sets `[ERROR] ` in front of it.
It should be used to output errors.

### global.slog(t)
Is printig `t` serialized into the console.

### global.fatal(...)
Is closing the engine after printing the arguments into the console with `[FATAL] ` in front of it.

### global.debug(...)
Is only printing the outputs if `global.isDev == true`.
It sets `[DEBUG] ` in front of the message.

### cprint(...)
Is a global function to print into the console.
Can be usefull to debug independent libraries

### global.print(...)
Is acting like `global.log()` but sets nothing in front of it.
This function should only be use for "low level" console outputs like the LUA console.

# General functions
### nge_getGlobal()
Is a global function returning global.

### global.load(assetGroups: table)
Loads all given data groups.
`assetGroups` are given by useing a table like:

```lua
assetGroups = {
	states = true,
	reload = true,
}
```

The group `reload` is used to reload groups.
If the group `reload` false/nil all already loaded `assetGroups` will be ignored.

For more informations see: [Folder-structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure).

| Parameter  | Type | Description |
| - | - | - |
| assetGroups | table | A table containing the assetGroups to load. |

### global.addRA(args: table): table
Creates a new RenderArea.  
For more infos see: [RenderArea](https://github.com/NosPo-Studio/NosGa-Engine/wiki/RenderArea).  

### global.changeState(state: string)
Chages the current calculated state.

| Parameter  | Type | Description |
| - | - | - |
| state | string | The name of the state.|

### global.getState(): table
Return the current calculated state.