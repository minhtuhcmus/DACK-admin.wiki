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

## 2. API quản lý ADMIN

<ul>
      <li>Protocol: HTTP</li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/api/admins`| |Get all admins| List`<AdminEntity>`|
| GET |`/api/admins/{email}`|| Get 1 admin with {email}|AdminEntity|
| POST| `/api/admins`| AdminEntity| Create new admin||
| PUT| `/api/admins/{email}` | AdminEntity| Update admin with {email}| |
| PUT | `/api/admins/changepassword/{email}`|{oldPassword, newPassword}| Change password for admin with {email}||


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

### Example
```json
{
    "returnCode": 1,
    "returnMessage": "Success",
    "data": [
        {
            "skillID": 1,
            "skillName": "C#"
        },
        {
            "skillID": 2,
            "skillName": "Java"
        },
        {
            "skillID": 3,
            "skillName": "Math"
        },
        {
            "skillID": 4,
            "skillName": "Physic"
        }
    ]
}
```

## 4. API quản lý USER

<ul>
      <li>Protocol: HTTP</li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/api/users`| |Get all users| List`<UserEntity>`|
| GET |`/api/users/{email}`|| Get 1 user with {email}|UserEntity|
| PUT| `/api/users/{email}` | {status}| Update user with {email}| |
- Chỉ cho phép thay đổi status của user `(0 - BLOCKED/ 1 - ACTIVE)`

### <b>UserEntity</b>

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| email   | String | email của user|
| fullName   | String | Họ tên của user|
| phoneNumber| String | SĐT của user|
| address| String | Địa chỉ của user|
| avatar| String | avatar|
| type| Integer | Loại tài khoản (1 - GIÁO VIÊN/ 2 - HỌC SINH)|
| status| Integer | Trạng thái tài khoản (0 - BLOCKED/ 1 - ACTIVE)|

### Example

```json
{
    "returnCode": 1,
    "returnMessage": "Success",
    "data": [
        {
            "email": "admin2@gmail.com",
            "fullName": "ADMIN",
            "phoneNumber": "0123456789",
            "address": "VNG",
            "avatar": "https://www.speakingtigerbooks.com/wp-content/uploads/2017/05/default-avatar.png",
            "type": 1,
            "status": 1
        },
        {
            "email": "student@gmail.com",
            "fullName": "ADMIN",
            "phoneNumber": "0123456789",
            "address": "VNG",
            "avatar": "https://www.speakingtigerbooks.com/wp-content/uploads/2017/05/default-avatar.png",
            "type": 2,
            "status": 2
        }
    ]
}
```

## 4. API quản lý hợp đồng

<ul>
      <li>Protocol: HTTP</li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/api/contracts`| |Get all contracts| List`<ContractEntity>`|
| GET |`/api/contracts/{contractID}`|| Get 1 contract with {contractID}|ContractEntity|
| PUT| `/api/contracts/{contractID}` | {status}| Update contract with {contractID}| |


### <b>ContractEntity</b>

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| contractID   | Integer | ID của hợp đồng|
| teacherEmail   | String | Email người dạy|
| studentEmail| String | Email người học|
| subject| String | Môn học|
| creationDate| String | Ngày tạo hợp đồng|
| startDate| String | Ngày bắt đầu|
| endDate   | String | Ngày kết thúc|
| signedPrice   | Long | Giá khi ký hợp đồng|
| totalHour| Integer | Tổng số giờ dạy|
| totalPrice| Long | Tổng giá tiền của hợp đồng|
| review| String | Nhận xét của người học về hợp đồng|
| rating| Float | Điểm đánh giá của người học về hợp đồng|
| status| Integer | Trạng thái hợp đồng|

- Các trạng thái có thể có của hợp đồng :
```
0 - HỦY
1 - HOÀN TẤT
2 - ĐANG CHỜ NGƯỜI DẠY ĐỒNG Ý
3 - ĐANG DẠY
```

- Chỉ cho phép thay đổi status của hợp đồng thành các trạng thái sau đây:  
```
0 - HỦY
1 - HOÀN TẤT
```
### Example

```json
{
    "returnCode": 1,
    "returnMessage": "Success",
    "data": [
        {
            "contractID": 1,
            "teacherEmail": "admin@gmail.com",
            "studentEmail": "student2@gmail.com",
            "subject": "C#",
            "creationDate": "2019-12-14",
            "startDate": "2019-12-15",
            "endDate": "2019-12-31",
            "signedPrice": 40000,
            "totalHour": 10,
            "totalPrice": 400000,
            "review": "test",
            "rating": 4.8,
            "status": 1,
            "updDate": "2019-12-15 18:37:07"
        }
    ]
}
```

## 4. API quản lý khiếu nại

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/api/complaints`| |Get all complaints| List`<ComplaintEntity>`|
| GET |`/api/complaints/{complaintsID}`|| Get 1 complaint with {complaintsID}|ComplaintEntity|
| GET |`/api/complaints/chat/{complaintsID}`|| Get chat history of complaint with {complaintsID}|List`<ChatEntity>`|
| PUT| `/api/complaints/{complaintsID}` | {status}| Update complaint with {complaintsID}| |


### <b>ComplaintEntity</b>

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| complaintID   | Integer | ID của Khiếu nại|
| contractID   | Integer | ID của hợp đồng tương ứng|
| content   | String | Nội dung khiếu nại|
| status| Integer | Trạng thái khiếu nại|

- Các trạng thái có thể có của khiếu nại :
```
0 - TỪ CHỐI XỬ LÝ
1 - TIẾP NHẬN
2 - ĐANG CHỜ XỬ LÝ
```

- Chỉ cho phép thay đổi status của hợp đồng thành các trạng thái sau đây:  
```
0 - TỪ CHỐI XỬ LÝ
1 - TIẾP NHẬN
```
### Example

```json
{
    "returnCode": 1,
    "returnMessage": "Success",
    "data": {
        "complaintID": 1,
        "contractID": 1,
        "content": "khiếu nại",
        "status": 2,
        "updDate": "2019-12-15 18:48:03"
    }
}
```

### <b>ChatEntity</b>

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| timestamp   | String | Thời gian gửi tin nhắn|
| sender   | Integer | Người gửi `(1 - GIÁO VIÊN/ 2 -HỌC SINH)`|
| message| String | Nội dung tin nhắn|

### Example

```json
{
    "returnCode": 1,
    "returnMessage": "Success",
    "data": [
        {
            "timestamp": "2019-12-15 15:08:00",
            "sender": 2,
            "message": "hello teacher"
        },
        {
            "timestamp": "2019-12-15 15:08:30",
            "sender": 1,
            "message": "hi student "
        },
        {
            "timestamp": "2019-12-15 15:09:00",
            "sender": 2,
            "message": "test"
        },
        {
            "timestamp": "2019-12-15 15:10:00",
            "sender": 1,
            "message": "test 2"
        }
    ]
}
```