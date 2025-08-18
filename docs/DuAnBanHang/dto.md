### DuAnBanHang DTOs

#### ApiResponse<T>
```java
int code
String message = "OK"
T result
```

#### AuthenticationRequest
```java
String userName
String password
```

#### AuthenticationResponse
```java
String token
boolean check
```

#### UserCreateRequest
```java
@Size(min = 3, max = 20, message = "UserName must be at 3 character")
String userName
@Size(min = 3, max = 20, message = "Password must be at 3 character")
String password
String fullName
LocalDate dateOfBirth
String avatar
String email
LocalTime createTime
LocalTime updateTime
String phoneNumber
boolean isActive
```

#### UserUpdateRequest
```java
@Size(min = 3, max = 20, message = "Password must be at 3 character")
String password
String fullName
LocalDate dateOfBirth
String avatar
String email
String phoneNumber
boolean isActive
```

#### UserResponse
```java
int id
String userName
String password
String fullName
LocalDate dateOfBirth
String avatar
String email
LocalTime createTime
LocalTime updateTime
String phoneNumber
boolean isActive
```

