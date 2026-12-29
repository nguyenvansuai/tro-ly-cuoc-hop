# Hướng dẫn người dùng kết nối ElevenLabs

Đưa đúng phần hợp với nơi người dùng đang chạy Claude. Nếu không rõ, đưa phần "Ứng dụng Claude".

## Ứng dụng Claude (web, desktop)

1. Mở **Customize** > **Connectors** (có bản hiển thị ở **Settings** > **Connectors**).
2. Tìm ElevenLabs trong danh sách connector. Nếu plugin đã thêm sẵn, bấm **Connect**.
3. Nếu không thấy, chọn **Add custom connector**, đặt tên `ElevenLabs`, dán URL:
   `https://api.elevenlabs.io/v1/mcp-creative`
4. Đăng nhập tài khoản ElevenLabs, chọn workspace và bấm **Authorize**.
5. Quay lại chat và nhắn "xong". Nếu Claude vẫn chưa thấy, mở chat mới.

## Claude Code

1. Gõ `/mcp`.
2. Chọn server `elevenlabs` của plugin rồi chọn đăng nhập.
3. Đăng nhập trên trình duyệt, cấp quyền, rồi quay lại và nhắn "xong".

## Lưu ý

- Đăng nhập bằng OAuth, không cần API key.
- Chưa có tài khoản thì người dùng tự đăng ký tại https://elevenlabs.io. Không đăng ký thay họ.
