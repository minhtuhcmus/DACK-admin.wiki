# Admin API
## Description

- API cho trang admin.
- <b>Token sau khi có được sẽ gửi kèm trong header của request theo dạng `Authentication: Bearer <token>`</b>

## Host: <b> http://167.179.80.90:3002/ </b>

### BASE RESPONSE (cho tất cả API)

| Field Name    | Type   | Description  |
| ------------- |--------| -----|
| returnCode    | Integer| Kết quả gọi API |
| returnMessage | String | Kết quả gọi API (dạng message)|
| data          | Object | Nếu gọi API thành công, dữ liệu trả về sẽ nằm trong <b>data</b>|

## <b> ** Luôn luôn check returnCode, API chỉ call thành công khi `returnCode = 1` !!!</b>


## 1. Api LOGIN
<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/login</code></li>
      <li>Method: POST</li>
      <li>Content-type: application/json</li>
</ul>

### Request Body
| Field Name |Type    | Description|
| -----------|--------|------------|
| email   | String | email|
| password   | String | password|

### Data Object Response

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| token    | String   | token sau khi login thành công |
| user   | UserEntity | Thông tin về user|

### <b>`UserEntity`</b>

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| email   | String | email của user|
| fullName   | String | Họ tên của user|
| phoneNumber| String | SĐT của user|
| role| Integer | Quyền Hạn của user `(0 - SUPERADMIN/ 1 - ADMIN)`|
| status| Integer | Trạng Thái Tài Khoản `(0 - Bị Khóa/ 1 - Bình thường)`|


### <b>Example</b>
```json
{
    "returnCode": 1,
    "returnMessage": "SUCCESS",
    "data": {
        "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dHlwZTJAZ21haWwuY29tIiwicm9sZSI6MiwiZXhwIjoxNTcxNDczMTk4LCJpYXQiOjE1NzEzODY3OTh9.b_zWoRoyqiJggdqAKjYeFPFzmKfBClE27qrYPyDho4wAvue6_L_vfUxGdE-YeraGE-XcZSIpNmThV28dFoci0w",
        "user": {
            "fullName": "TEST N",
            "email": "admin@gmail.com",
            "phoneNumber": "0123456789",
            "role": 0,
            "status": 1
        }
    }
}
```

## 2. API quản lý User

<ul>
      <li>Protocol: HTTP</li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/api/users`| |Get all users| List`<UserEntity>`|
| GET |`/api/users/{email}`|| Get 1 user with {email}|UserEntity|
| POST| `/api/users`| UserEntity| Create new User||
| PUT| `/api/users/{email}` | UserEntity| Update user with {username}| |
| PUT | `/api/users/changepassword/{email}`|{email, password}| Change password for user with {email}||


### <b>UserEntity khi (CREATE)</b>
    - Không có role và status

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| email   | String | email của user|
| password    | String   | password |
| fullName   | String | Họ tên của user|
| phoneNumber| String | SĐT của user|

### <b>UserEntity khi (UPDATE)</b>
    - Không có password và role

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| email   | String | email của user|
| fullName   | String | Họ tên của user|
| phoneNumber| String | SĐT của user|
| status| Integer | Trạng Thái Tài Khoản `(0 - Bị Khóa/ 1 - Bình thường)`|

### <b>Khi changepassword</b>

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| email   | String | email của user|
| oldPassword    | String   | mật khẩu cũ |
| newPassword    | String   | mật khẩu mới |

### Example

```json
{
    "returnCode": 1,
    "returnMessage": "Thành Công",
    "data": [
        {
            "fullName": "TEST N",
            "email": "admin@gmail.com",
            "phoneNumber": "0123456789",
            "role": 0,
            "status": 1
        },
        {
            "fullName": "TEST 2",
            "email": "test@gmail.com",
            "phoneNumber": "0948202709",
            "role": 1,
            "status": 1
        }
    ]
}
```

## 3. API quản lý Skill

<ul>
      <li>Protocol: HTTP</li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/api/skills`| |Get all skills| List`<SkillEntity>`|
| GET |`/api/skills/{skillID}`|| Get 1 skill with {skillID}|SkillEntity|
| POST| `/api/skills`| SkillEntity| Create new skill||
| PUT| `/api/skills/{skillID}` | SkillEntity| Update skill with {skillID}| |
| DELETE| `/api/skills/{skillID}` | | Delete skill with {skillID}| |

### SkillEntity
| Field Name |Type    | Description|
| -----------|--------|------------|
| skillID      | Integer | ID cuả skill|
| skillName   | String | tên của skill|