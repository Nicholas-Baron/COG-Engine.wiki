# Description
This class manages the `spdlog::logger`s that are the client and internal logging systems. See [spdlog](https://github.com/gabime/spdlog) for more detailed information on the logging system.

# API
**Warning**: Calling any function contained in this class before constructing a `COG_Engine` will lead to undefined behavior.
## `static std::shared_ptr<spdlog::logger> client_logger()`
Gives access and ownership to the client side logging system.
## `void COG_ASSERT(bool x, std::string msg = "")`
Ensures that `bool x` is true. 

If `x` happens to be false, an error (`"Assert failed: " + msg`) will be logged and a "debug break" will occur. 

Note: This function is enabled by putting `#define COG_ENABLE_ASSERTS` above `#include <COG.h>` 
## Log Level Macros
The following are macros which will print their only parameter at their specified print level:
* `debug`
* `info`
* `warn`
* `error`