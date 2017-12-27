## Description
blocks.js is the simplest of all the pseudo-modules (not real modularity). It simply contains the instructions to build an emulator block or rom block from small pieces of information like the name of the emulator and where you want it to be built or (in the case of roms) the index of that rom.
## Structure & Hierarchy
**Blocks {}** - Global const object to contain all the blocks functions
### Functions
**Blocks.newEmulatorBlock** - creates a new emulator block, takes _(top (percentage 'top' css value), name of emulator dir)_, used when scrolling emulator blocks main and top value is slightly above or below top or bottom of the screen and animated into focus  
**Blocks.newRomBlock** - similar to newEmulatorBlock but takes _(top, name of emulator dir, index of rom in that emulator)_
