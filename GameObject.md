Anything happening in NosGa is stored in GameObjects (beside of the current calculated state).
If a GameObject is created, the engine is managing it by it self.
This means you do not care about the rendering, updating or physically calulations of it.  
A GameObject can contain various functions automaticly called by the engine (see: [GameObject template](https://github.com/NosPo-Studio/NosGa-Engine/wiki/GameObject-template) and [EventHandler](https://github.com/NosPo-Studio/NosGa-Engine/wiki/EventHandler)).  

**IMPORTANT:** You should not define variables having "nge" at the beginning of its name.
The GameObject main class contains some variables flagged with "nge" that are important for the engine.
Overwriting them will probably cause is fatal errors.
So you only should overwrite/use them if you exactly know what there are doing.

For more informations about adding new GameObject classes see: [Folder structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure#dataGameObjects).  
For more informations about the GameObject structure see: [GameObject class template](https://github.com/NosPo-Studio/NosGa-Engine/wiki/GameObject-template).  
For more informations about automatic called functions see: [EventHandler](https://github.com/NosPo-Studio/NosGa-Engine/wiki/EventHandler).

# Components
A GameObject can contain various components like sprites or trigger.
The components a GameObject have are defined at the creation of it.
That can happen directly in the class or via argument on creation.

**\* Function only usefull with specific component attached to the GameObject.** 

For more informations see: [GameObject components](https://github.com/NosPo-Studio/NosGa-Engine/wiki/GameObject-components).

# Functions

### RenderArea:addGO(GameObject: string, args: table)GameObject: table
This is the function you should use to create a new GameObject.
It return the created GameObject.

| Parameter | Type | Description |
| - | - | - |
| GameObject | string | The name of the GameObject you wanna add. |
| args | table | The arguments for the GameObject you wanna add. |

The following args are accepted.
If a arg defined in the source of the GameObject already it will be ignored.  
Multiple accepted arg names are seperated by `/`.  
*Optional arg.

| Argument | Type | Description |
| - | - | - |
| x / posX | int | The x position in the scene. |
| y / posY | int | The y position in the scene. |
| sx / sizeX | int | The x size of the GameObject in pixels. This is necessary for the engine to know if the GameObject needs to be rendered. It also creates a ClearArea based on the size. |
| sy / sizeY | int | The y size of the GameObject in pixels. This is necessary for the engine to know if the GameObject needs to be rendered. It also creates a ClearArea based on the size. |
| * noSizeArea | bool | Prevents the GameObject from creating a ClearArea based on the size. |
| * layer | int | The layer of the GameObject in the scene. Higher layer will rendered infront of lower layers. If nil it will set the highest possible layer. |
| * name | string| The name of the GameObject. Used in some engine debugging messages. |
| * components | table | In this table you define the components of the GameObject. |

### GameObject:move(x: float, y: float)
Moves the GameObject the amout of pixels.

| Parameter | Type | Description |
| - | - | - |
| x | int | The amout of pixels to move on the x axis. |
| y | int | The amout of pixels to move on the y axis. |

### GameObject:moveTo(x: float, y: float)
Moves the GameObject to the position.

| Parameter | Type | Description |
| - | - | - |
| x | int | The position in pixels to move to on the x axis. |
| y | int | The position in pixels to move to on the y axis. |

### GameObject:getName(): name: string
Returns the name given as argument on creation.

### GameObject:getPos(): posX: int, posY: int
Returns the current position in the scene.

### GameObject:getScreenPos(): posX: int, posY: int
Returns the current position on the screen.

### GameObject:getLastPos(): posX: int, posY: int
Returns the position it has in the last frame in the scene.

### GameObject:getRealLastPos(): posX: int, posY: int
Returns the last position. This values can change multiple times in one frame.

### GameObject:getRA(): RenderArea: table
Returns the parent RenderArea the GameObject is attached to.

### GameObject:destroy()
Removes the GameObject.

### *GameObject:addForce(x: float, y: float, maxSpeed: float)
Add force to the GameObject.
This affecs the current speed of the GameObject.

*Only usefull if a RigidBody is attached to the GameObject.

| Parameter | Type | Description |
| - | - | - |
| x | float | The force added to the GameObject on the x axis. |
| y | float | The force added to the GameObject on the y axis. |
| maxSpeed | float | If the speed of the GameObject on a axis would be >= maxSpeed after adding the force the speed on that axis will be set to maxSpeed. |

### *GameObject:addForce(x: float, y: float, maxSpeed: float)
Adds force to the GameObject.
This affecs the current speed of the GameObject.

*Only usefull if a RigidBody is attached to the GameObject.

| Parameter | Type | Description |
| - | - | - |
| x | float | The force added to the GameObject on the x axis. |
| y | float | The force added to the GameObject on the y axis. |
| maxSpeed | float | If the speed of the GameObject on a axis would be >= maxSpeed after adding the force the speed on that axis will be set to maxSpeed. |

### \* \** \*** GameObject:addSpeed(x: float, y: float, maxSpeed: float)
Adds speed to the GameObject.

\*Only usefull if a RigidBody is attached to the GameObject.  
\*\*This fucntion is currently acting exactly like `GameObject:addForce`, but will be relevant after future physic engine updates.  
\*\*\*Untested.

| Parameter | Type | Description |
| - | - | - |
| x | float | The speed added to the GameObject on the x axis. |
| y | float | The speed added to the GameObject on the y axis. |
| maxSpeed | float | If the speed of the GameObject on a axis would be >= maxSpeed after adding the speed on that axis will be set to maxSpeed. |

### *GameObject:setSpeed(x: float, y: float)
Sets the current speed of the GameObject.

*Only usefull if a RigidBody is attached to the GameObject.

| Parameter | Type | Description |
| - | - | - |
| x | float | The speed on the x axis. |
| y | float | The speed on the y axis. |
