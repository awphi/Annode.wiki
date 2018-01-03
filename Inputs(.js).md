## Description
Inputs.js contains all the necessary management for all input types. At the time of writing this _(03/01/18)_ that means keyboard and XB1/DS4 controller and in the future button/joystick input from the machine will be custom handled in Input.js or remapped using an external piece of software to use the same inputs as the keyboard bindings. In the future I want the user to be able to define keys they would like to use for specific actions.  
## Structure & Heirachy
**Inputs {}** - Contains Inputs.core functionalities and Inputs.gamepad functions and necessary vars such as the gamepad polling interval  
**Inputs.gamepad.poll** - The set interval at which the inputs of the gamepad are polled. This reference is stored to stop polling if the controller is disconnected.
**Inputs.gamepad.canPress** - An array which stores boolean values at certain indices to mark whether or not a button is ready to be pressed again after it has been released. This is managed by pollInputs.
### Functions
**Inputs.core.handleInputs** - Core function that takes _(keycode)_ and performs the necessary action based on it, this uses the default keyboard bindings so all other inputs must be normalised to this first  
#### Gamepad Functions
**Inputs.gamepad.buttonPressed** - Returns a boolean value as to whether or not a gamepad button is currently pressed  
**Inputs.gamepad.pollInputs** - Polls the currently pressed gamepad buttons using the buttonPressed function as passes them to the core handleInputs function. This function is ran on an interval and also contains code to stop double presses if the button is still held after a poll.
