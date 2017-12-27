# App.js
## Description
In the early stages of the project app.js was the only JS file and therefore there is still a fair amount of dependence on that and it's the least optimised module. It's main purposes are **controlling animation** and **managing the currently selected rom and emulator(s)**.
## Structure & Heirachy
**Animation {}** - Contains Animation.core functionalities, Animation constants and variables and end-user Animation functions like scrolling.  
**emulatorWheel var** - Global variable used for determining current positions of emulator blocks and what's going to be scrolled into.  
**currentRom var** - Global, window-scoped integer simply containing the index for the currently selected rom within the currently focused emulator.  
### Functions
**Animation.core.animateElement** - Utilises jQuery animation, takes _(an element, {} set of properties to animate to, callback function, duration in millis (optional, def. 200), use jQuery queue? (optional, def. false))_  
**Animation.getEmulatorBlocks** - returns 3 currently active emulator blocks in an object with properties top, middle and bottom respective to the position of the blocks  
**Animation.scrollEmulator** - takes "up" or "down" as an argument and scrolls the emulator blocks that way  
**Animation.scrollRoms** - Exactly the same as scrollEmulator but for roms, only works when rom menu is open 
**Animation.openRomsMenu** - Opens the rom menu if not already open for a given emulator, takes _(emulator string to be looked up in emulatorWheel global var)_ , also resets **currentRom** to 0  
**Animation.closeRomsMenu** - Closes the rom menu if currently open  

 



