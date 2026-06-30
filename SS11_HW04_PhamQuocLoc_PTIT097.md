# BÀI 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## 1. Mega-Prompt sử dụng

```text
Đóng vai trò là Senior QA Engineer và Java Developer.

Nhiệm vụ của bạn là hỗ trợ tạo dữ liệu kiểm thử và sinh mã nguồn Unit Test cho phương thức:

login(String username, String password)

Lưu ý: Tôi không cung cấp source code của hàm login. Hãy tự giả định một logic đăng nhập hợp lý dựa trên tên phương thức và các kịch bản kiểm thử.

Yêu cầu thực hiện:

1. Sinh bộ dữ liệu Mock Data ở định dạng JSON gồm 5 người dùng đại diện cho các trường hợp sau:
- Đăng nhập thành công (đúng tài khoản và mật khẩu).
- Sai mật khẩu.
- Tài khoản bị khóa.
- Username chứa chuỗi SQL Injection.
- Mật khẩu rỗng.

2. Mỗi bản ghi gồm các trường:
- username
- password
- accountStatus
- expectedResult

3. Sinh mã nguồn Java sử dụng JUnit 5 để:
- Đọc dữ liệu từ JSON.
- Kiểm thử phương thức login().
- Sử dụng Assertions để kiểm tra kết quả.
- Có chú thích ngắn bằng tiếng Việt.

4. Chỉ trả về theo đúng thứ tự:
- Bộ Mock Data (JSON).
- Mã nguồn JUnit 5 hoàn chỉnh.
```

---

# 2. Bộ Mock Data (JSON)

```json
[
  {
    "username": "admin",
    "password": "Admin@123",
    "accountStatus": "ACTIVE",
    "expectedResult": true
  },
  {
    "username": "admin",
    "password": "WrongPass",
    "accountStatus": "ACTIVE",
    "expectedResult": false
  },
  {
    "username": "lockedUser",
    "password": "Locked@123",
    "accountStatus": "LOCKED",
    "expectedResult": false
  },
  {
    "username": "' OR '1'='1",
    "password": "123456",
    "accountStatus": "ACTIVE",
    "expectedResult": false
  },
  {
    "username": "user01",
    "password": "",
    "accountStatus": "ACTIVE",
    "expectedResult": false
  }
]
```

---

# 3. Mã nguồn JUnit 5

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;

import java.util.List;

class UserAuthenticationTest {

    private final ObjectMapper objectMapper = new ObjectMapper();

    @Test
    void testLogin() throws Exception {

        String json = """
        [
          {
            "username":"admin",
            "password":"Admin@123",
            "accountStatus":"ACTIVE",
            "expectedResult":true
          },
          {
            "username":"admin",
            "password":"WrongPass",
            "accountStatus":"ACTIVE",
            "expectedResult":false
          },
          {
            "username":"lockedUser",
            "password":"Locked@123",
            "accountStatus":"LOCKED",
            "expectedResult":false
          },
          {
            "username":"' OR '1'='1",
            "password":"123456",
            "accountStatus":"ACTIVE",
            "expectedResult":false
          },
          {
            "username":"user01",
            "password":"",
            "accountStatus":"ACTIVE",
            "expectedResult":false
          }
        ]
        """;

        List<TestUser> users = objectMapper.readValue(
                json,
                new TypeReference<List<TestUser>>() {}
        );

        UserAuthentication authentication = new UserAuthentication();

        for (TestUser user : users) {
            boolean actual =
                    authentication.login(user.username(), user.password());

            assertEquals(user.expectedResult(), actual);
        }
    }

    record TestUser(
            String username,
            String password,
            String accountStatus,
            boolean expectedResult
    ) {
    }
}
```

## Nhận xét

Sử dụng một Mega-Prompt giúp AI thực hiện liên tục nhiều tác vụ trong cùng một lần hỏi, bao gồm sinh dữ liệu giả lập và tạo luôn mã nguồn JUnit 5. Điều này giúp tiết kiệm thời gian, đồng thời đảm bảo dữ liệu kiểm thử và test case được xây dựng thống nhất theo cùng một ngữ cảnh.
