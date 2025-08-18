### DuAnBanHang Components

#### Controllers

```1:91:/workspace/DuAnBanHang/src/main/java/com/example/DuAnBanHang/controller/UserController.java
package com.example.DuAnBanHang.controller;

import com.example.DuAnBanHang.dto.UserDto;
import com.example.DuAnBanHang.dto.request.UserCreateRequest;
import com.example.DuAnBanHang.dto.request.UserUpdateRequest;
import com.example.DuAnBanHang.dto.response.ApiResponse;
import com.example.DuAnBanHang.dto.response.UserResponse;
import com.example.DuAnBanHang.service.UserSevice;
import jakarta.validation.Valid;
import lombok.AccessLevel;
import lombok.RequiredArgsConstructor;
import lombok.experimental.FieldDefaults;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;
//@CrossOrigin("*")
@RestController
@RequestMapping("user")
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
public class UserController {

    UserSevice userSevice;

    @GetMapping({"", "/"})
    public ApiResponse<List<UserResponse>> getAll() {
//        System.out.printf("hello");
        return ApiResponse.<List<UserResponse>>builder()
                .code(200)
                .result(userSevice.getAllUsersApi())
                .build();
    }

    @PostMapping({"addUser", ""})
    public ApiResponse<UserResponse> createUser(@RequestBody @Valid UserCreateRequest request) {
//        UserDto newUser = userSevice.createUser(userDto);
        return ApiResponse.<UserResponse>builder()
                .result(userSevice.createUserApi(request))
                .code(200)
                .build();
    }

    @GetMapping("{id}")
    public ApiResponse<UserResponse> getUserByid(@PathVariable int id) {
        return ApiResponse.<UserResponse>builder()
                .result(userSevice.getUserByIdApi(id))
                .code(200)
                .build();
    }

    @GetMapping("model/{id}")
    public ApiResponse<UserResponse> getUserByidModel(@PathVariable int id) {
        return ApiResponse.<UserResponse>builder()
                .result(userSevice.getUserByIdApiModel(id))
                .code(200)
                .build();
    }

    @GetMapping("model2/{id}")
    public ResponseEntity<UserDto> getUserByidModel2(@PathVariable int id) {
        UserDto userDto = userSevice.getUserByIdModel(id);
        return ResponseEntity.ok(userDto);
    }

    @PutMapping("{id}")
    public ApiResponse<UserResponse> updateUser(@PathVariable int id, @RequestBody UserUpdateRequest request) {
//        UserDto updatedUser = userSevice.updateUser(id, userDto);
        return ApiResponse.<UserResponse>builder()
                .result(userSevice.updateUserApi(id, request))
                .code(200)
                .build();
    }

    @DeleteMapping("{id}")
    public ApiResponse<String> deleteUser(@PathVariable int id) {
        userSevice.deleteUser(id);
        return ApiResponse.<String>builder()
                .result("delete oke")
                .code(200)
                .build();
    }

    @GetMapping("/users")
    public ApiResponse<List<UserResponse>> getUsersByFullName(@RequestParam String fullName) {
        return ApiResponse.<List<UserResponse>>builder()
                .result(userSevice.getUsersByFullName(fullName))
                .build();
    }
}
```

```1:30:/workspace/DuAnBanHang/src/main/java/com/example/DuAnBanHang/controller/AuthenticationController.java
package com.example.DuAnBanHang.controller;


import com.example.DuAnBanHang.dto.request.AuthenticationRequest;
import com.example.DuAnBanHang.dto.response.ApiResponse;
import com.example.DuAnBanHang.dto.response.AuthenticationResponse;
import com.example.DuAnBanHang.service.AuthenticationSevice;
import lombok.*;
import lombok.experimental.FieldDefaults;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/authentication")
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
public class AuthenticationController {
    AuthenticationSevice authenticationSevice;

    @PostMapping({"token"})
    public ApiResponse<AuthenticationResponse> createToken(@RequestBody AuthenticationRequest authenticationRequest) {
        return ApiResponse.<AuthenticationResponse>builder()
                .result(authenticationSevice.authenticationResponse(authenticationRequest))
                .code(200)
                .build();
    }
}
```

#### Entities

```1:42:/workspace/DuAnBanHang/src/main/java/com/example/DuAnBanHang/entity/User.java
package com.example.DuAnBanHang.entity;

import jakarta.persistence.*;
import lombok.*;

import java.time.LocalDate;
import java.time.LocalTime;
import java.util.List;
import java.util.Set;

@Entity
@NoArgsConstructor
@AllArgsConstructor
@Getter
@Setter
@Builder
@Table(name = "user")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    private String userName;
    private String password;
    private String fullName;
    private LocalDate dateOfBirth;
    private String avatar;


    private String email;
    private LocalTime createTime;
    private LocalTime updateTime;
    private String phoneNumber;
    private boolean isActive;

    @OneToMany(fetch = FetchType.LAZY, mappedBy = "user")
    private List<Permissons> permissonsList;

    @ElementCollection
    Set<String> roles;
}
```

