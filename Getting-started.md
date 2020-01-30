# Global
Global is a local table given to any file dynamicly loaded by NosGa as fist argument.
It stores nearly any data NosGa is using.  
For more informations see:   
&#8195; [Folder structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure#dataglobal).

# States
The main code of your program are stored as state in `"./data/states/"` and is available in `global.state[...]`.

It is reconnement to store the most of your variables in the state table to have them avaiable in `global.state[STATE]`.

The state calculated per default can be defined in the `nosGaConf.lua` file.
To change the current calculated state use `global.changeState(state: string)`.

For more informations see:  
&#8195; [State template](https://github.com/NosPo-Studio/NosGa-Engine/wiki/State-template)  
&#8195;	[Configs](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Configs)  
&#8195; [Engine functions](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Engine-functions)  
&#8195;	[Folder structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure)  

# Data loading 
At first after setting up the state you have to load all data groups needed for the project.
These should happen with `global.load`.

For more informations see:
&#8195; [Engine functions](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Engine-functions)  
&#8195; [Folder structure](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Folder-structure)  

# Windows
All graphics is NosGa are rendered to RenderAreas (windows), these are also managinging the GameObjects so to write a program we need to create one or multiple RenderAreas first.

For more informations see:  
&#8195; [RenderArea](https://github.com/NosPo-Studio/NosGa-Engine/wiki/RenderArea)  

# GameObjects
In GameObjects you store the classes of your program.
After creating a RenderArea you can attach GameObjects to the RenderAreas using `RenderArea.addGO(GameObject: string)`.

For more informations see:  
&#8195; [GameObject template](https://github.com/NosPo-Studio/NosGa-Engine/wiki/GameObject-template)  
&#8195; [RenderArea](https://github.com/NosPo-Studio/NosGa-Engine/wiki/RenderArea)  