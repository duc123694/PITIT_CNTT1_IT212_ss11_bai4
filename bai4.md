## Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

### Mega-prompt duy nhất

```text
Đóng vai Senior QA Automation Engineer kiêm Java Developer.

Mục tiêu:
Hãy tạo dữ liệu giả lập và mã nguồn Unit Test cho class UserAuthentication có phương thức:
login(String username, String password).

Ngữ cảnh:
Hệ thống chưa có Database test nên cần tạo Mock Data trực tiếp. Chưa có source code hàm login, vì vậy hãy tự giả định logic hợp lý dựa trên tên hàm và các kịch bản kiểm thử đăng nhập.

Yêu cầu nghiệp vụ giả định:
- Nếu username và password đúng thì login thành công.
- Nếu password sai thì login thất bại.
- Nếu tài khoản bị khóa thì login thất bại.
- Nếu username hoặc password chứa chuỗi nguy hiểm kiểu SQL Injection thì login thất bại.
- Nếu password rỗng thì login thất bại.

Ràng buộc:
- Sinh Mock Data dạng JSON gồm đúng 5 user.
- 5 user phải đại diện cho 5 kịch bản:
  1. Thông tin đúng.
  2. Sai mật khẩu.
  3. Tài khoản bị khóa.
  4. Chứa mã độc SQL Injection.
  5. Mật khẩu rỗng.
- Sinh mã nguồn JUnit 5 bằng Java.
- Test case phải đọc dữ liệu từ Mock Data JSON.
- Sử dụng cấu trúc AAA: Arrange - Act - Assert.
- Không cần kết nối Database thật.
- Không dùng framework phức tạp ngoài JUnit 5 và Jackson.
- Code dễ đọc, có tên test rõ nghĩa.

Định dạng đầu ra:
1. File mock-users.json.
2. File UserAuthenticationTest.java.
3. Ghi chú ngắn về ý nghĩa từng test case.