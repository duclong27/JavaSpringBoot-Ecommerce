### DuAnBanHang Services

#### IUserSevice

- `UserResponse createUserApi(UserCreateRequest request)`
- `List<UserResponse> getAllUsersApi()`
- `UserResponse getUserByIdApi(int id)`
- `UserResponse updateUserApi(int id, UserUpdateRequest request)`
- `void deleteUser(int id)`

Usage notes:
- `getAllUsersApi` requires role `Admin` via `@PreAuthorize("hasRole('Admin')")`.
- `getUserByIdApi` uses `@PostAuthorize` so that only the requesting user or an admin can access.

Example usage in controller:
```java
return ApiResponse.<UserResponse>builder()
    .result(userSevice.createUserApi(request))
    .code(200)
    .build();
```

#### AuthenticationSevice

- `AuthenticationResponse authenticationResponse(AuthenticationRequest request)`
  - Verifies credentials and returns a JWT token if valid.
- `String buildScopetoRole(User user)`

Implementation details:
- JWT created with HS256, issuer `manhdz.com`, expires in 1 hour, `scope` claim contains roles joined by space.

#### Mappers

- `IUserMapper` (MapStruct):
  - `User toUser(UserCreateRequest request)`
  - `UserResponse toUserResponse(User user)`
  - `void updateUser(@MappingTarget User user, UserUpdateRequest request)`
- `ModelMapper` bean available for ad-hoc mappings.

