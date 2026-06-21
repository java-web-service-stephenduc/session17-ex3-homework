# Phân tích lỗi logic trong JwtAuthenticationFilter

## Nguyên nhân

Lỗi xảy ra do sự **không nhất quán trong cách gọi phương thức `validateToken`** giữa `JwtAuthenticationFilter` và `JwtTokenProvider`.

- `JwtAuthenticationFilter` tại dòng 34 gọi: `tokenProvider.validateToken(jwt, null)` — tham số thứ hai là `null`.
- Theo thiết kế chuẩn của `JwtTokenProvider`, phương thức `validateToken(String token, UserDetails userDetails)` yêu cầu một đối tượng `UserDetails` hợp lệ để thực hiện kiểm tra **`username.equals(userDetails.getUsername())`** nhằm xác minh token thuộc về đúng người dùng.

## Hậu quả

Việc truyền `null` vào `validateToken` dẫn đến một trong hai tình huống:

1. **NullPointerException** — nếu phương thức cố gắng gọi `userDetails.getUsername()` trên tham số `null`.
2. **Trả về `false`** — nếu phương thức có kiểm tra `userDetails == null` và trả về `false` ngay lập tức.

Cả hai trường hợp đều khiến khối lệnh bên trong `if` (bao gồm tạo `UsernamePasswordAuthenticationToken` và gọi `SecurityContextHolder.getContext().setAuthentication(...)`) **không bao giờ được thực thi**. Kết quả là `SecurityContextHolder` không chứa thông tin xác thực, dẫn đến HTTP 403 Forbidden.

## Cách khắc phục

Thứ tự đúng:

1. Trích xuất JWT từ request.
2. Giải mã JWT để lấy `username`.
3. Tải `UserDetails` từ database thông qua `UserDetailsService`.
4. Gọi `validateToken(jwt, userDetails)` với `UserDetails` đã tải.
5. Nếu hợp lệ, tạo `UsernamePasswordAuthenticationToken` và gắn vào `SecurityContextHolder`.

---

# Phân tích @Secured vs @PreAuthorize cho quy tắc "chỉ người tạo task mới được xóa task"

## So sánh

| Tiêu chí | `@Secured` | `@PreAuthorize` |
|---|---|---|
| SpEL | ❌ Không hỗ trợ | ✅ Hỗ trợ |
| Kiểm tra tham số method (`#taskId`) | ❌ | ✅ |
| Gọi bean trong expression (`@taskService.*`) | ❌ | ✅ |
| Kết hợp nhiều điều kiện (role + ownership) | ❌ | ✅ |

## Lựa chọn: `@PreAuthorize`

Vì quy tắc "chỉ người tạo task mới xóa được" cần:

- Kiểm tra tham số `#taskId` từ method.
- Gọi service bean `@taskService.getTaskCreator(#taskId)` để lấy username người tạo task.
- So sánh với `authentication.name` (người đang đăng nhập).

`@Secured` chỉ hỗ trợ kiểm tra role đơn thuần, không thể thực hiện các biểu thức phức tạp trên tham số hoặc gọi bean, do đó không đáp ứng được yêu cầu.
