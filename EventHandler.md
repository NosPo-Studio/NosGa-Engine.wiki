The event handler is managing all the incoming signals and calls the equivalent functions in your code.  
It automaticly sorts out superfluous key signals to be sure that the key functions are only be called if the key is pressed.  
It is also calling functions depending on the `controls.ini`.


# Event functions
All following described functions can be stored in the states as well as in GameObjecs.
The state functions will only be called if the state is currently calculated.
The GameObjec functions will be called under the same conditions as the update function.

For more informations see:  
[GameObject](https://github.com/NosPo-Studio/NosGa-Engine/wiki/GameObject)  
[Getting started](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Getting-started)  

# Signal functions
To have a function called on a incoming signal you just need to have a function named like the signal in your code.
So if you want to have a function called on a incomming modem message you just need to create a function named `modem_message(signal)`.

**Important:** some signals have different names in NosGa.  
For more informations see: [NosGa signals](https://github.com/NosPo-Studio/NosGa-Engine/wiki/NosGa-signals).

### signalFunction(signal: table)

| Parameter  | Type | Description |
| - | - | - |
| signal | table | A numeric table stores the signal parameters in the original order. |

# Control functions
NosGa is calling functions dependent of the `controls.ini`.  
So if you have a control entry named "jump" the function `ctrl_jump()` is called for every event matching the entry.
So if you just have a `ctrl_...` function, it can be called multiple times in a single frame.
One time for the `key_down` signal and one time for the `key_pressed` signal.  
To prevent such a behaviour you can use more specific functions like `ctrl_jump_key_down()`.
This function will only called on a `key_down` event matching the entry.

For more informations see:  
[Controls](https://github.com/NosPo-Studio/NosGa-Engine/wiki/Controls)  
[NosGa signals](https://github.com/NosPo-Studio/NosGa-Engine/wiki/NosGa-signals)  

### ctrl_...(signal: table, signalName: string)

| Parameter  | Type | Description |
| - | - | - |
| signal | table | A numeric table stores the signal parameters in the original order. |
| signalName | string | The NosGa intern signal name. It can be different to original signal name. |