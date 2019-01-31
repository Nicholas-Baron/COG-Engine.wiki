# Description
This header file is a centralized include for all basic features of the COG engine.
# Usage
Include this file at the top of your `main.cpp` for access to the COG engine.
# Example
```c++
#include <COG.h>

int main() {
    COG::COG_Engine cog;
    //Add setup work here
    cog.run();
}
```
# API
The following functions are in the `COG` namespace, but are not associated with any class.
## std::string version_print()
Returns the version string in the following format: 
```
major_version '. 'minor_version '.' revision '_' release_code " codenamed " release_name
```