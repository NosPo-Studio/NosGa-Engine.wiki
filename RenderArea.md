RenderAreas are the windows in NosGa.
Multiple RenderAreas can display the same sceene as well as seperate sceenes independently from each other.
Anything you wanna display in the engine is going over the RenderAreas.  

A render area is calling the `GameObject:update()`function for any visible GameObject per default.  
To update GameObjects outside of the visible area you can use the `narrowUpdateExpansion` setting to set a global value (see [NosGa config](https://github.com/NosPo-Studio/NosGa-Engine/wiki/NosGa-config)) or give it as argument to a specific RenderArea on creaton.   

### narrowUpdateExpansion:table/bool
If the `narrowUpdateExpansion == false` the RenderArea is updating all containing GameObject independently from its position.  
Otherwise the narrowUpdateExpansion should be numeretic table containing the amout of pixels a GameObject can be away from the RenderArea but still will be updated.  
`narrowUpdateExpansion = {left, right, top, bottom}`.

### global.addRA(args: table): table
This is the function you should use to create a new RenderArea.
It return the created RenderArea.

| Parameter | Type | Description |
| - | - | - |
| args | table | In this table you refer the attributes for the RenderArea |

The following args are accepted.
Multiple accepted arg names are seperated by `/`.  
*Optional arg.

| Argument | Type | Description |
| - | - | - |
| x / posX | int | The x position on the screen. |
| y / posY | int | The y position on the screen. |
| sx / sizeX | int | The x size of the visible area in pixels. |
| sy / sizeY | int | The y size of the visible area in pixels. |
| * parent | table | With this args you can give the RenderArea a other RenderArea as parent.  If you do this both RenderAreas will display the same sceen/GameObjects. So you can see the same scene from different camera positions or/and with diferent blacklisted layers. Usefull for debugging purpose or to make a mirror e.g.. |
| * layer | int | Amout of layers the render area can display. If nil it takes `global.conf.renderLayerAmount` as value. |
| * silend | bool | If true the render area does not affect the sceen beside of calling the `GameObject:draw()` function. |
| * name | string | The name of the RenderArea. Used in some engine debugging messages. |
| * id | int | Same as name but with a int. |
| * cx / cameraPosX | int | Sets the x camera pos. Default value is 0. |
| * cy / cameraPosY | int | Sets the y camera pos. Default value is 0. |
| * lbl / layerBlacklist | table | In this table you can define layers the RenderArea should not render. So if you dont wanna the layers 1 and 3 to be rendered you need to set a table like this: <br> { <br> &nbsp; [1] = true, <br> &nbsp; [3] = true, <br>} |
| * drawBorders | bool | If true the RenderArea is drawing a simple border around it self. |
| * borderColor | hex |  Defined the color of the debugging border. |
| * nue / narrowUpdateExpansion | table / bool | For more informations see above. |

### RenderArea:addGO(GameObject: string, args: table): GameObject: table
Creates an object from the GameObject class and assign it to the RenderAreas scene.
It returns the created GameObject.

For more informations see: [GameObject](https://github.com/NosPo-Studio/NosGa-Engine/wiki/GameObject).

| Parameter | Type | Description |
| - | - | - |
| GameObject | string | The name of the GameObject you wanna add. |
| args | table | The arguments for the GameObject you wanna add. <br> For more infos see: <https://github.com/NosPo-Studio/NosGa-Engine/wiki/GameObject> |

### RenderArea:remGO(GameObject: table)
Removes the GameObject from the scene.

| Parameter | Type | Description |
| - | - | - |
| GameObject | table | The object of the GameObject you wanna remove. |

### RenderArea:moveCamera(x: int, y: int)
Moves the camera.

| Parameter | Type | Description |
| - | - | - |
| x | int | The amout of pixels the camera moves on the x axis. |
| y | int | The amout of pixels the camera moves on the y axis. |

### RenderArea:moveCameraTo(x: int, y: int)
Moves the camera to a strict position.

| Parameter | Type | Description |
| - | - | - |
| x | int | The pixel the camera moves to on the x axis. |
| y | int | The pixel the camera moves to on the y axis. |

### RenderArea:getPOV(): fromX: int, toX: int, fromY: int, toX: int
Returns the current visible relative field of view dependent from the camera position.

### RenderArea:getLastPOV(): fromX: int, toX: int, fromY: int, toX: int
Returns the visible relative field of view of the last frame dependent from the camera position.

### RenderArea:getRealPOV(): fromX: int, toX: int, fromY: int, toX: int
Returns the area on the screen the RenderArea is using in pixels.

### RenderArea:getPixelPos(x: int, y: int): relativePosX: int, relativePosY: int
Returns the relative position of the pixel in the scene dependent from the camera position.

| Parameter | Type | Description |
| - | - | - |
| x | int | The x pixel on the screen. |
| y | int | The y pixel on the screen. |

### RenderArea:getGOPos(GameObject: table): relativePosX: int, relativePosY: int
Returns the position of the GameObject on the screen independent from the camera position.

| Parameter | Type | Description |
| - | - | - |
| GameObject | table | The object of a GameObject. |

### RenderArea:resetCMI()
Resets the camera move instructions.
So if you call the resetCMI function, all moveCamera/moveCameraTo calls from the same frame will not be executed.

### RenderArea:rerenderAll()
Completly rerender all visible GameObjects (For debugging purpose).
