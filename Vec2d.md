# Description
This class represents a 2-dimensional Vector.
# API
## `double x_val() const`
Returns the x value.
## `double y_val() const`
Returns the y value.
## `static_cast<T>(Vec2d)`
Valid when `T` is a `std::pair` or `std::array<double, 2>`.
## `double sqr_magnitude() const`
Returns the magnitude squared of the vector.
## `double dot(const Vec2d& rhs) const`
Takes the dot product of the two vectors.
## `double sqr_distance(const Vec2d& rhs)`
Returns the distance between two vectors squared.
## `std::to_string`
Returns a `Vec2d` as `(x, y)`.
## Operators
`[]` takes an `unsigned short` and returns the x value if the parameter was 0, the y value if the parameter was 1, and an error otherwise.

`+` and `-` only take another `Vec2d` and return a `Vec2d`.

`*` and `/` only take `double` and return a `Vec2d`.

`+=`, `-=`, `*=`, and `/=` all return void.