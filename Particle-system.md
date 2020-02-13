The NosGa particle system has 2 components stored as `parent` in `global.parent....`.
To use particles you need to create a `GameObject` inheritance from the `ParticleContainer` and one inheritance from the `Particle` parent.

For more informations see:  
&#8195; [ParticleContainer template](https://github.com/NosPo-Studio/NosGa-Engine/wiki/ParticleContainer-template)  
&#8195; [Particle template](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Particle-template)  


# ParticleContainer
The `ParticleContainer` is managing all the `Particle`s and is the acctual NosGa `GameObject`.

Multiple accepted arg names are seperated by `/`.  
*Optional arg.

| Argument | Type | Description |
| - | - | - |
| x / posX | int | The x position in the scene. |
| y / posY | int | The y position in the scene. |
| type | int | Defines the how the particles are rendered. 1 == half pixel height, 2 == full pixel, 3 == 2 pixels width. |
| *name | string | Used in some debugging messages. |

### ParticleContainer:addParticle(Particle: string/table, x: float, y: float, *args: table)
Adding a `Particle` to the `ParticleContainer`.

*Optional parameter.

| Parameter | Type | Description |
| - | - | - |
| Particle | string/table | The particle you wanna add. It can be the GameObject table as well as the name of the GameObject. |
| x | float | The absolute position the pixel should be on the x axis. |
| y | float | The absolute position the pixel should be on the y axis. |
| *args | table | Arguments given to the Particle. |

# Particle
A `Particle` is **not** a regular NosGa `GameObject`.
It contains only a few variables as well as a OCGL `GameObject`.
So to move it e.g. you need to use `Particle.gameObject:move(...)` instead of `Particle:move(...)`.
It also can contain `GameObject` components like a `RigidBody` but it must be added manually using `Particle.gameObject:addRigidBody(...)`. 
Beside of that the components are the same as regular NosGa components.

Multiple accepted arg names are seperated by `/`.  
*Optional arg.

| Argument | Type | Description |
| - | - | - |
| color | hex | The color the Particle should have. |
| *name | string | Used in some debugging messages. |
