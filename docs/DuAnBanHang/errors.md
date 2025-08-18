### DuAnBanHang Errors

Errors are standardized by `ResourceException` into `ApiResponse` objects with `code` and `message`.

#### Validation errors

- `MethodArgumentNotValidException` maps to an `ErrException` using the DTO field's `message` as an enum key when possible; otherwise defaults to `INVALID_KEY`.

#### Application errors (`AppException`)

`AppException` wraps an `ErrException` enum. The following codes/messages are available:

```text
USER_EXISTED (101): User exitsed
PASSWORD_EXISTED (101): PASSWORD exitsed
USER_NO_EXISTED (102): User NOT EXISTED
USER_ALREADY_EXISTED (103): User already existed
INVALID_USERNAME (103): Invalid username
INVALID_PASSWORD (103): PASSWORD MUST BE AT 4 CHARACTER
INVALID_KEY (105): Invalid key
ERR_EXCEPTION (99): ERR EXCEPTION
```

#### Error response shape

```json
{
  "code": <int>,
  "message": "<text>",
  "result": null
}
```

