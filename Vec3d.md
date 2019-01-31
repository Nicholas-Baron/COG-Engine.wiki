# Description
A 3 dimensional vector
# API
## Constructors
### `Vec3d()`
Creates a `Vec3d` where x, y, and z all equal 0
### `Vec3d(double val)`
Creates a `Vec3d` where x, y, and z all equal val
### `Vec3d(double i, double j, double k)`
Creates a `Vec3d` where x is equal to i and y is equal to j
### `Vec3d(const std::array<double, 3>& arr)`
Creates a `Vec3d` where x is equal to `arr[0]`, y is equal to `arr[1]`, and z is equal to `arr[2]`
### `Vec3d(const std::tuple<double, double, double>& arr)`
Creates a `Vec3d` where x is equal to `std::get<0>(arr)`, y is equal to `std::get<1>(arr)`, and z is equal to `std::get<2>(arr)`
## `double x_val() const`, `double y_val() const`, `double z_val() const`
Return the x, y, z values, respectively
## `Vec2d xy() const`, `Vec2d xz() const`, `Vec2d yz() const`
Return the x and y, x and z, y and z components as a `Vec2d`, respectively
## `static_cast<std::array<double, 3>>(Vec3d)`
Return the `Vec3d` as a `std::array<double, 3>`
## `double sqr_magnitude() const`
Return the magnitude squared
## `double dot(const Vec3d& rhs) const`
Return the dot product of this and `rhs`
## `Vec3d cross(const Vec3d& rhs) const`
Return the cross product of this and `rhs`
## `double sqr_distance(const Vec3d& rhs) const`
Return the distance between the two `Vec3d` squared
## `std::to_string`
Returns a `Vec3d` as `(x, y, z)`
## Operators
`[]` takes an unsigned short and returns the x value if the parameter was 0, the y value if the parameter was 1, the z value if the parameter was 2, and an error otherwise.

`+` and `-` only take another Vec2d and return a Vec2d.

`*` and `/` only take double and return a Vec2d.

`+=`, `-=`, `*=`, and `/=` all return void.