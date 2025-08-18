### QuanLyBanHang Services

#### IUserSevice

- `UserDto createUser(UserDto userDto)`
- `List<UserDto> getAllUsers()`
- `UserDto getUserById(int id)`
- `UserDto updateUser(int id, UserDto userDto)`
- `void deleteUser(int id)`

#### UserSevice (implementation)

Implemented: `createUser` maps `UserDto` to `User`, sets audit fields, persists, and returns a mapped `UserDto`.

Other methods are stubs and return default values.

