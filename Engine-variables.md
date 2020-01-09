The engine have some general variables stored in `global`.  
For more informations about adding new variables/functions see: [Folder structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure#dataglobal).

***Should NOT changed by the user to prevent engine issures!**

### global.isRunning: bool
Defines if the engine is running.

### global.isDev: bool 
Defines if the engine is running in development mode.
This option activates some debugging features/outputs.

### global.conf: table
Here are stored all settings made in nosGaConf/conf.lua.

### global.controls: table
Here are stored all settings made in controls.ini.
See more informations in [EventHandler](https://github.com/NosPo-Studio/NosGa-Engine/wiki/EventHandler)

### global.state: table
Here are stored all loaded states.
You can access them by using `global.state.STATE` or `global.state[STATE]` to get access to your state variables from any point of the code.

### global.parent: table
Here are stored all loaded parent classes.
You can access them by using `global.parent.PARENT` or `global.parent[PARENT]` to get access the loaded parents.
It is not reconnement to change variables here.

### global.texture: table
Same as `global.parent` but for textures tables.

### global.gameObject: table
Same as `global.parent` but for the gameObject clases.

### global.gameObjects: table
Here are stored the acctual calculated gameObject objects.

### global.backgroundColor: hex
The background color of empty spaces.

### * global.currentState: string
The current state name.

### * global.dt: float
The delta time (time the engine has needed to calculate the last frame).
Used for dynamic framerate support.

### * global.fps: int
The current FPS.

### * global.currentFrame: int
The current calculated frame.

### * global.resX: int
The the current x resolution.

### * global.resY: int
The the current y resolution.

### * global.orgPrint: function
The default OpenOS print function.
