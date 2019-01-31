# Description
This class represents a 2-dimensional Vector.
# API
## Constructors
### `Vec2d()`
Creates a `Vec2d` where x and y are both 0.
### `Vec2d(double val)`
Creates a `Vec2d` where x and y are both equal to val.
### `Vec2d(double i, double j)`
Creates a `Vec2d` where x is equal to i and y is equal to j
### `Vec2d(const std::array<double, 2>& arr)`
Creates a `Vec2d` where x is equal to `arr[0]` and y is equal to `arr[1]`
### `Vec2d(const std::pair<double, double>& data)`
Creates a `Vec2d` where x is equal to `data.first` and y is equal to `data.second`
## `double x_val() const`
Returns the x value
## `double y_val() const`
Returns the y value
## `static_cast<T>(Vec2d)`
Valid when `T` is a `std::pair` or `std::array<double, 2>`
## `double sqr_magnitude() const`
Returns the magnitude squared of the vector
## `double dot(const Vec2d& rhs) const`
Takes the dot product of the two vectors
## `double sqr_distance(const Vec2d& rhs)`
Returns the distance between two vectors squared
## `std::to_string`
Returns a `Vec2d` as `(x, y)`
## Operators
`[]` takes an `unsigned short` and returns the x value if the parameter was 0, the y value if the parameter was 1, and an error otherwise.

`+` and `-` only take another `Vec2d` and return a `Vec2d`.

`*` and `/` only take `double` and return a `Vec2d`.

`+=`, `-=`, `*=`, and `/=` all return void.