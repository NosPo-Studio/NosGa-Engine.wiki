RenderAreas are the windows in NosGa.
Multiple RenderAreas can display the same sceene as well as seperate sceenes independently from each other.
Anything you wanna display in the engine is going over the RenderAreas.  

A render area is calling the `GameObject:update()`function for any visible GameObject per default.  
To update GameObjects outside of the visible area you can use the `narrowUpdateExpansion` setting to set a global value or giving it as argument to a specific RenderArea on creaton.   
For more infos see [NosGa config](https://github.com/NosPo-Studio/NosGa-Engine/wiki/NosGa-config).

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
  * parent = table --[[With this args you can give the RenderArea a other RenderArea as parent.
      If you do this both RenderAreas will display the same sceen/GameObjects.
      So you can see the same scene from different camera positions or/and with diferent blacklisted layers.
      Usefull for debugging purpose or to make a mirror e.g..
    ]]
  * layer = int --Amout of layers the render area can display. If nil it takes `global.conf.renderLayerAmount` as value.
  * silend = bool --If true the render area does not affect the sceen beside of calling the `GameObject:draw()` function.
  * name = string --Sets the name of the RenderArea. Used in some default debugging messages.
  * id = int --Same as name but with a int.
  * cx / cameraPosX = int --Sets the x camera pos. Default value is 0.
  * cy / cameraPosY = int --Sets the y camera pos. Default value is 0.
  * lbl / layerBlacklist = table --[[In this table you can define layer the RenderArea should not render.
    If you dont wanna the layers 1 and 3 rendered you need to set a table like this:
      {
        [1] = true,
        [3] = true,
      } 
    ]]
  * drawBorders = bool --If true the RenderArea is drawing a simple border around it self.
  * borderColor = hex -- Defined the color of the debugging border.
  * nue / narrowUpdateExpansion = table / bool --For more infos see <https://github.com/NosPo-Studio/NosGa-Engine/wiki/NosGa-config>
}
```

### RenderArea:addGO(GameObject: table, args: table)

| Type | Parameter | Description |
| - | - | - |
| *int* | width rrrrrrrrrrrrr| Screen buffer width |
| *int* | height | Screen buffer height |
