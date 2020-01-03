# Global
Global is a local table given to any file dynamicly loaded by NosGa as fist argument and stores nearly any data NosGa is using.

# States
The main code of your program are stored as [states]([State template](https://github.com/NosPo-Studio/NosGa-Engine/wiki/State-template)) in `"./data/states/"` and is available in `global.state[...]`.

It is reconnement to store the most of your variables in the state table to have them avaiable using `global.state[STATE]`.