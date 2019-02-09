# The Files
[Click this link](https://www.dropbox.com/s/46xpsp23u7e717u/COG%20Engine%20QuickStart%20Project%20Version%202.zip?dl=0 "Quickstart zip file") and extract the zip file into an empty folder (henceforth referred to as "the zip").
# The Easy Way
Open the sln file with Visual Studios and run to be sure that the project is set up correctly.

**Warning**: If an error occurs, ensure that the Windows SDK version is correct _for your computer_.
# The Hard Way
The following Visual Studio project options need to be set:
* Under "C/C++" -> "General", the `include` folder from the zip must be used as an "Additional Include Directory".
* Under "C/C++" -> "Preprocessor", `COG_PLATFORM_WINDOWS` must be defined. **Note**:`COG_ENABLE_ASSERTS` is optional and is not defined in "The Easy Way".
* Under "C/C++" -> "Language", the "C++ Language Standard" must be set to at least `C++17`.
* Under "Linker" -> "General" -> "Additional Library Directories", the `Engine` folder from the zip must be included.
* Under "Linker" -> "Input", the `COG.lib` must be used as an "Additional Dependency".
* The `COG.dll` needs to be both in the output directory and in the `Engine` directory.
## The Basic `main.cpp`
```c++
#include <COG.h>								

int main(){
    COG::COG_Engine cog;
    cog.run();
}
```