In the `controls.ini` file you define the controlls your program have.
It contains several control groups needed for some key/key combinations.  
NosGa is automaticly calling functions in your code depending on the `controls.ini`.  
Multiple keys are seperated with a comma (`,`).

For more informations about called functions see: [EventHandler](https://github.com/NosPo-Studio/NosGa-Engine/wiki/EventHandler#control-functions)

# Controls.ini
The `controls.ini` file is usualy looking like this:

```ini
#The mouse key.
[mouse]

#Just the chars for control.
[string]

#Char code from key signal, usefull to set e.g.: ctrl+w (23).
[code]

#Key code from key signal, usefull to set e.g.: left ctrl (29) or right ctrl (157).
[key]
```

### mouse
Here you define the mouse controls.  
`0 == left click`  
`1 == right click`

### string
Here you define keyboard controls by strings.
So if you want to have the `ctrl_jump()` fucntion called if the player presses `w` or `t` e.g. you need to add the entry:  
`jump=w,t`

### code
Here you define keyboard controls by the char code.
So if you want to have the `ctrl_jump()` fucntion called if the player is pressing `ctrl+w` e.g. you need to add the entry:  
`jump=23`

### key
Here you define keyboard controls by the key code.
So if you want to have the `ctrl_jump()` fucntion called if the player is pressing the arrow up key e.g. you need to add the entry:  
`jump=200`