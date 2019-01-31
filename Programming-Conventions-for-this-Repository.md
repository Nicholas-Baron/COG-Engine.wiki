# For End-Users
The following standards are useful for end-users:
* Classes, structs, and namespaces are `UpperCase`
* Functions and member variables are `lower_case`

# For Developers
The following order is to be used for function declarations, written as a regex
```regex
(COG_API)? (constexpr)? (inline)? (static|virtual)? (const)? return_type(&)? [a-z_]{3,}\([a-zA-Z_:\*&]*\) (const)? (override)? (final)? (noexcept)?
```
Classes are declared as follows
```regex
class (COG_API)? [A-Z][a-zA-Z0-9]+
```
## Explanation
`COG_API`: this macro is found in `Core.h` and allows an end-user to access the function from the dll

`inline`: this keyword should be used for functions that are one of the following:
* the function is defined in a header
* it is a function declared and defined in a `.cpp`
* it takes 5 or fewer lines of code to write

## Include order
Headers should use as few `#include` directives as possible.

A `source.cpp` file should have the following order:
* `#include "precomp/precomp.h"`
* `#include "source.h"`
* Other `#include ""`s 