### QuanLyBanHang HTTP APIs

Base path: `http://localhost:8080/`

#### Users

Controller: `com.example.QuanLyBanHang.controller.UserController` (base path: `/user`)

- POST `/user` or `/user/`
  - Body: `entity.dto.UserDto`
  - Response: `UserDto` (201 Created)
  - Example:
    ```bash
    curl -s -X POST 'http://localhost:8080/user' \
      -H 'Content-Type: application/json' \
      -d '{"userName":"alice","password":"pass","fullName":"Alice"}'
    ```

Other CRUD endpoints are defined in services but not exposed by controllers in this module as currently implemented.

