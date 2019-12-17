| ReturnCode    | ReturnMessage   | Description  |
| ------------- |--------| -----|
| 1 | Success| Thành công |
| 0 | Exception | Lỗi không xác định phía server|
|-1 | JWT Not Valid | JWT Không hợp lệ|
|-2 | Wrong Password | Sai Mật Khẩu|
|-3 | Can not get... | Không thể lấy thông tin...(dùng chung cho các method GET)|
|-4 | Username Is Already Existed. Please Choose Another Username. | Tên đăng nhập đã tồn tại (khi tạo user)|
|-5 | Account Has Been Blocked | Tài khoản đã bị khóa|
|-6 | Status Not Valid | Trạng thái mới không hợp lệ|