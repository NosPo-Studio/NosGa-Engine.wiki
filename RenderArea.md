RenderAreas are the windows in the engine.
Multiple RenderAreas can display the same sceene as well as seperate sceenes independently from each other.
Anything you wanna display in the engine i s going over the RenderAreas.  
A render area is calling the `GameObject:update()`function for any visible GameObject per default.  
To update GameObjects outside of the visible area you can use the `narrowUpdateExpansion` setting to set a global value or giving it as argument to a specific RenderArea on creaton.   
For mor infos see [NosGa config](https://github.com/NosPo-Studio/NosGa-Engine/wiki/NosGa-config).

### global.addRA(args: table): table
This is the function you should use to create a new RenderArea.  
It return the crated RenderArea.

Multiple accepted arg names are seperated by `/`.  
*Optional arg.

```lua
args = {
  x / posX = int --The x position on the screen.
  y / posY = int --The y position on the screen.
  sx / sizeX = int --The x size of the visible area in pixels.
  sy / sizeY = int --The y size of the visible area in pixels.
  * layer = int --Amout of layers the render area can display. If nil it takes `global.conf.renderLayerAmount` as value.
  * silend = bool --If true the render area does not affect the sceen beside of calling the `GameObject:draw()` function.
  * name = string --Sets the name of the RenderArea. Used in some default debugging messages.
  * cx / cameraPosX = int --Sets the x camera pos. Default value is 0.
  * cy / cameraPosY = int --Sets the y camera pos. Default value is 0.
}
```




