# Description
The main engine class

# Usage
Initialize this as your first object in your main function. 
***
**Warning**: This class is intended as a singleton. Initializing two `COG_Engine`s will cause warnings and may result in undefined behavior.

# API
## Constructor(WindowDetails)
Calling the constructor does the following:
* Assert that there is only one instance of the engine
* Initialize the [Log](https://github.com/Nicholas-Baron/COG-Engine/wiki/Log)
* Create a platform appropriate window
* Connect the event system with the currently running window
### Parameter
A `WindowDetails` item consists of the following member variables with these defaults:
* `std::string name = "Test Window Please Ignore"`
* `unsigned width = 800`
* `unsigned height = 600`

The constructor is written in the same order.
## `unsigned frame_count() const`
Returns the amount of frames rendered in the last full second as counted from the start of the application.
## `double time() const`
Returns the time in milliseconds since the constructor call for this `COG_Engine` finished.
## `void run()`
This function, once called, runs the game until the window is close. 