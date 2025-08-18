### DuAnBanHang HTTP APIs

Base path: `http://localhost:8080/`

Unless noted as public, endpoints require a valid Bearer JWT in the `Authorization` header. See Security docs.

#### Authentication

- POST `/authentication/token` (public)
  - Body: `AuthenticationRequest`
  - Response: `ApiResponse<AuthenticationResponse>`
  - Example:
    ```bash
    curl -s -X POST 'http://localhost:8080/authentication/token' \
      -H 'Content-Type: application/json' \
      -d '{"userName":"admin","password":"admin"}'
    ```

#### Users

Controller: `com.example.DuAnBanHang.controller.UserController` (base path: `/user`)

- GET `/user` or `/user/` (secured)
  - Returns all users.
  - Response: `ApiResponse<List<UserResponse>>`
  - Notes: Method-level security requires role `Admin` (`@PreAuthorize("hasRole('Admin')")` in service layer).
  - Example:
    ```bash
    curl -H "Authorization: Bearer $TOKEN" 'http://localhost:8080/user'
    ```

- POST `/user/addUser` or `/user` (public)
  - Creates a user.
  - Body: `UserCreateRequest` (validated)
  - Response: `ApiResponse<UserResponse>`
  - Errors: `USER_EXISTED` if `userName` already exists.
  - Example:
    ```bash
    curl -s -X POST 'http://localhost:8080/user' \
      -H 'Content-Type: application/json' \
      -d '{"userName":"alice","password":"pass","fullName":"Alice"}'
    ```

- GET `/user/{id}` (secured)
  - Get a single user by id.
  - Response: `ApiResponse<UserResponse>`
  - Security: `@PostAuthorize("returnObject.userName == authentication.name or hasRole('ROLE_Admin')")` on service. Users can see themselves; admins can see anyone.
  - Errors: `USER_NO_EXISTED` when not found.

- GET `/user/model/{id}` (secured)
  - Same data as above via `ModelMapper` mapping to `UserResponse`.
  - Response: `ApiResponse<UserResponse>`

- GET `/user/model2/{id}` (secured)
  - Returns `UserDto` directly via `ResponseEntity`.

- PUT `/user/{id}` (secured)
  - Update user fields.
  - Body: `UserUpdateRequest`
  - Response: `ApiResponse<UserResponse>`
  - Errors: `User is not exist with given id: {id}` (runtime exception → mapped to error response).

- DELETE `/user/{id}` (secured)
  - Deletes a user by id.
  - Response: `ApiResponse<String>` with result `"delete oke"`.

- GET `/user/users?fullName={fullName}` (secured)
  - Search users by exact `fullName` using native/JPQL queries.
  - Response: `ApiResponse<List<UserResponse>>`

#### Web routes

- GET `/` and `/contact` serve view names via `HomeController`. These are MVC endpoints and not JSON APIs.

