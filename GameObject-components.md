The behaviour of a GameObject is mainly appointed by the components attached to it.
The components a GameObject should have are given as table at the creation of it.
That can happen directly in the class or via argument at creation.

Component table syntax:
```lua
components = {
	{"COMPONENT", arg1, arg2 ...},
	{"ANOTHER_COMPONENT", arg1, arg2 ...},
	...
}
```
The order of the args does not matter in any way.

# ListedFunctions 
In some situations the enigen calls a listedFunction defined at component creation.

**Important:** if you wanna use object intern variables in the listedFunction you need to manually add the component later in the class as usual.  
For an example see: [GameObject template](https://github.com/NosPo-Studio/NosGa-Engine/wiki/GameObject-template).  

# Components

### ClearArea
The ClearArea is the most important component if the GameObject using graphics in any way.
It defines the area in that the GameObject is rendering graphics to.
This information is necessary for the engine to cleanup all graphics if the GameObject is moving or removed and to copy the graphics if SmartMove is enabled.
So rendering something outside of ClearAreas will probably cause in graphical issues.

The following args are accepted.
Multiple accepted arg names are seperated by `/`.  
*Optional arg.

| Argument | Type | Description |
| - | - | - |
| x / posX | int | The relative position to the GameObject on the x axis. |
| y / posY | int | The relative position to the GameObject on the y axis. |
| sx / sizeX | int | The size on the x axis. |
| sy / sizeY | int | The size on the y axis. |
| * solid | bool | That should be true if the graphics in that area have no hole / empty spaces in it. Default value is: false.|

### Sprite
A Sprite is rendering the given texture.  

Currently supported texture/animation formats:  
&#8195; OCGLT (v0.1-v0.2)  
&#8195; OCGLA (v0.1)  
&#8195; .pic by IgorTimofeev (only available if DoubleBuffering used, otherwise the texture will replaced with a pink box with the size of the picture).    
&#8195; pan (picture animation) (v0.1) based on the .pic format by IgorTimofeev (only available if DoubleBuffering used, otherwise the texture will replaced with a pink box with the size of the picture).    

The following args are accepted.
Multiple accepted arg names are seperated by `/`.  
*Optional arg.

| Argument | Type | Description |
| - | - | - |
| x / posX | int | The relative position of the Sprite on the x axis. |
| y / posY | int | The relative position of the Sprite on the y axis. |
| texture | table | The texture. |


### RigidBody
A RigidBody is the component calculating the physics of a GameObject.
A GameObject should only have 1 RigidBody attached to it.

The following args are accepted.
Multiple accepted arg names are seperated by `/`.  
\*Optional arg.  
\*\*Currently not used but relevant after future physic engine updates.

| Argument | Type | Description |
| - | - | - |
| * hp / halfPixel / calculateHalfPixel | bool | If true the y axis will calculated at half speed. So if the speedY == 1 if will move just a half pixel instead of a full one. |
| * g / gravitation / gravitationFactor | float | The gravitation acting on the RigidBody. |
| * stiffness | float | The amount of speed/force the RigidBody is loosing per second. |
| * speedRetain | float | The relative speed the GameObject have to the attached GameObject. Can be any number. 1 == 100%, 0 == 0%. |
| * stickyness | float | How strong the GameObject is sticking to an attached GameObject. This affects influences like stiffness or gravity. Than higher then lower the influences. 1 == totally stiff, .5 == half of the influences affects are acting relative to the attached GameObject. |
| \* \*\* mass | float | The mass of the RigidBody. |
| \* \*\* hardness | float | The amount of energy keeped on a collision. If set to 1 the kinetic energy will transferred 1:1. If set to 2 the kinetic energy will be doubled on collision. |

### BoxCollider
The BoxCollider are the areas the GameObjects have collision on.

The following args are accepted.
Multiple accepted arg names are seperated by `/`.  
\*Optional arg.  

| Argument | Type | Description |
| - | - | - |
| x / posX | int | The relative position to the GameObject on the x axis. |
| y / posY | int | The relative position to the GameObject on the y axis. |
| sx / sizeX | int | The size on the x axis. |
| sy / sizeY | int | The size on the y axis. |
| * lf / listedFunction | function | This function will be called if the BoxCollider collides with something. |
| * ping / pingTriger | bool | If true the collider is calling the listedFunction of colliders and triggers it is colliding with. Default value is: false. |
| * callFunction / callOwnFunction | bool | If true the collider is calling its own listedFunction on collision. Default value is: true. |

### BoxTrigger
A BoxTrigger is calling its listedFunction if it overlaps with an other trigger or an Collider.

The following args are accepted.
Multiple accepted arg names are seperated by `/`.  
\*Optional arg.  

| Argument | Type | Description |
| - | - | - |
| x / posX | int | The relative position to the GameObject on the x axis. |
| y / posY | int | The relative position to the GameObject on the y axis. |
| sx / sizeX | int | The size on the x axis. |
| sy / sizeY | int | The size on the y axis. |
| * lf / listedFunction | function | This function will be called if the BoxTrigger overlaps with something. |
| * ping / pingTriger | bool | If true the trigger is calling the listedFunction of colliders and triggers it is overlapping with. Default value is: false. |
| * callFunction / callOwnFunction | bool | If true the trigger is calling its own listedFunction on overlapping. Default value is: true. |

