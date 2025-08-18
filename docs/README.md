### Documentation Index

This repository contains two Spring Boot modules. Use the links below to navigate the generated documentation.

- **DuAnBanHang** (JWT-secured APIs)
  - [HTTP APIs](DuAnBanHang/apis.md)
  - [DTOs](DuAnBanHang/dto.md)
  - [Services](DuAnBanHang/services.md)
  - [Security](DuAnBanHang/security.md)
  - [Errors](DuAnBanHang/errors.md)
  - [Components](DuAnBanHang/components.md)

- **QuanLyBanHang** (basic CRUD sample)
  - [HTTP APIs](QuanLyBanHang/apis.md)
  - [DTOs](QuanLyBanHang/dto.md)
  - [Services](QuanLyBanHang/services.md)
  - [Components](QuanLyBanHang/components.md)

### Quickstart: Obtain a JWT and call secured endpoints (DuAnBanHang)

1) Create a token using the built-in admin seeding (username: `admin`, password: `admin`).

```bash
curl -s -X POST 'http://localhost:8080/authentication/token' \
  -H 'Content-Type: application/json' \
  -d '{"userName":"admin","password":"admin"}'
```

Successful response shape:

```json
{
  "code": 200,
  "message": "OK",
  "result": { "token": "<JWT>", "check": true }
}
```

2) Use the token to access secured endpoints:

```bash
TOKEN="<JWT>"
curl -H "Authorization: Bearer $TOKEN" 'http://localhost:8080/user'
```

Replace host/port as appropriate for your environment.

