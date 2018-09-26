# Intro
Trikyta is designed to be easy to use and efficient in the same time, one of the easiest languages that a person can use is LUA even if your a beginner, personally it was my first programming language that introduced me to the large programming world and helped me later understanding basics of programming that will make it even quicker to learn more complicated programming languages..<br/>

If you are not Lua programmer or you have never be, its enough to know some basics (variables, functions, loops, conditions, tables, etc..)<br/>

# More about config.lua
the _config.lua_ defines the Window height, width, game name etc..<br/>
As described in the page just before this, all this variables loading happen before engine loading,<br/> 
so you can even define some Lua functions in the config file that will happen before engine init in case you need to so <br/> The varriables declared in the config file are global and you can use them in your scripts later even<br/> after engine loading..<br/>
PS: Please note that if you change the _config.lua_ file name you gonna run into problems since the engine won't recognize it anymore<br/>

# Overview of the engine
## Pre-defined functions
Trikyta provide some predefined functions that can be used to interact with the engine<br/>
The engine is divided to small parts lets call them systems
### Engine Systems:
Trikyta currently provide full functionality to each of the systems stated below<br/>
1. Sprites
1. Animations
1. UI Texts
1. Physics
1. Events
1. Timers

Each on these systems gonna be explained in the few next pages!<br>
And also there is the in-game console that you can output to directly<br/>
Other few features that are being worked on and/or are partially done:<br/>
* Tiled maps
* UI (buttons, textinput boxes, etc..)

The future features gonna include:<br/>
* Multiplayer support
* 3D support

### Overview of predefined functions:
Trikyta predefined function are really easy to manipulate.<br/>
For example to create a sprite you just have to write this:<br/>
`Image = createSprite("assets/test.png", 200, 200, 20, 30)`
If you don't understand what's going on it gonna be explained in depth in the next pages.<br/>

### Overview of Trikyta events:
If you don't know what events, you don't have to worry.<br>
I'm gonna briefly explain what events are.<br/>
Image your creating a game and you wanna detect a mouse input or keyboard input. <br/>
In this case you have to use events that call the function that you need when that input happen<br/>
There is different events provided by the engine at the moment gonna be explained in detailed in the events wiki page<br/>

### Overview of timers:
Timer are a way to do an action after some amount of time for more see the timers page.

***
Now that you have an overview of how things work you should be ready to know in depth about each function on each system, Its going to be explained in the next pages...

