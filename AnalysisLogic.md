# Vận dụng cơ bản 1: Phân quyền quản lý đơn hàng - Cấu hình SecurityFilterChain cơ bản

## Phần 1 - Phân tích logic

Tài khoản `user` vẫn có thể truy cập `/admin/orders` sau khi đăng nhập vì cấu hình hiện tại chỉ kiểm tra người dùng đã xác thực hay chưa.

Cấu hình:

```java
.anyRequest().authenticated()
```

có nghĩa là mọi request chưa khớp với các quy tắc trước đó chỉ cần đăng nhập thành công là được phép truy cập.

Hiện tại hệ thống chưa có quy tắc nào kiểm tra vai trò `ADMIN` cho đường dẫn `/admin/**`.

Do đó:

- User có role `USER` đăng nhập thành công.
- Request tới `/admin/orders`.
- Request không bị chặn bởi bất kỳ rule phân quyền nào.
- `anyRequest().authenticated()` cho phép truy cập.

Nguyên nhân gốc rễ là thiếu cấu hình:

```java
.requestMatchers("/admin/**").hasRole("ADMIN")
```

để giới hạn quyền truy cập cho nhóm quản trị viên.