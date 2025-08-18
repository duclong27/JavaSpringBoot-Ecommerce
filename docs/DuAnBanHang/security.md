### DuAnBanHang Security

Spring Security configuration enforces JWT-based authentication for most endpoints.

#### Public endpoints

- POST `/user` (create user)
- POST `/authentication/token` (obtain JWT)

#### Secured endpoints

- All other endpoints require `Authorization: Bearer <token>`.

#### Method-level security

- `getAllUsersApi`: requires role `Admin` via `@PreAuthorize("hasRole('Admin')")`.
- `getUserByIdApi`: `@PostAuthorize("returnObject.userName == authentication.name or hasRole('ROLE_Admin')")`.

#### JWT details

- Algorithm: HS256
- Issuer: `manhdz.com`
- Expiration: 1 hour
- Claim `scope`: space-separated roles derived from `User.roles`

#### Roles

Declared in `com.example.DuAnBanHang.entity.Roles`:

- `Admin`
- `Designer`
- `Printer_Operator`
- `User`

An admin user is auto-seeded on startup (`CreateAdminConfig`) with username `admin` and password `admin`.

