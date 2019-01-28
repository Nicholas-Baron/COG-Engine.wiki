# For End-Users
The following standards are useful for end-users:
* Classes, structs, and namespaces are `UpperCase`
* Functions and member variables are `lower_case`

# For Developers
The following order is to be used for function declarations, written as a regex
```regex
(COG_API)? (inline)? (constepxr|static|virtual)? return_type(&)? name([a-zA-Z_:\*&]*) (const)? (noexcept)?
```
## Explanation:
`COG_API`: this macro is found in `Core.h` and allows an end-user to access the function from the dll
`inline`: this keyword should be used for functions that are one of the following:
* the function is defined in a .h
* it takes 5 or fewer lines of code to write
