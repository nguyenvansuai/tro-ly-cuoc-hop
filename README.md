# Trợ lý cuộc họp

Plugin cho Claude: chuyển file ghi âm cuộc họp thành văn bản **có phân biệt người nói** bằng ElevenLabs, rồi tóm tắt lại cho bạn.

Bản tóm tắt gồm:

- Các vấn đề chính, kèm ý kiến của từng người
- Quyết định đã chốt (tách riêng với ý kiến mới đề xuất)
- Việc cần làm: ai làm, hạn khi nào
- Điểm còn bỏ ngỏ và đoạn cần nghe lại, kèm mốc thời gian

## Cài đặt

### Ứng dụng Claude (web, desktop)

1. Mở **Customize** > **Plugins**.
2. Chọn **Add** > **Add marketplace**, nhập `nguyenvansuai/tro-ly-cuoc-hop`.
3. Chọn plugin **tro-ly-cuoc-hop** và cài đặt.

### Claude Code

```
/plugin marketplace add nguyenvansuai/tro-ly-cuoc-hop
/plugin install tro-ly-cuoc-hop@tro-ly-cuoc-hop
```

## Kết nối ElevenLabs (bắt buộc)

Bạn cần một tài khoản [ElevenLabs](https://elevenlabs.io). Đăng nhập bằng OAuth, không cần API key.

- **Ứng dụng Claude:** vào **Customize** > **Connectors**, tìm ElevenLabs và bấm **Connect**. Nếu không thấy, chọn **Add custom connector** và dán `https://api.elevenlabs.io/v1/mcp-creative`.
- **Claude Code:** gõ `/mcp`, chọn server `elevenlabs` của plugin rồi đăng nhập.

Nếu chưa kết nối, skill sẽ dừng lại và hướng dẫn bạn làm bước này.

## Cách dùng

Nhắn cho Claude, ví dụ:

> Tóm tắt cuộc họp này giúp tôi

Claude sẽ:

1. Mở khung chọn file ghi âm (hoặc nhận link trực tiếp tới file).
2. Báo số credit ElevenLabs cần dùng và chờ bạn đồng ý.
3. Gỡ băng có phân biệt người nói.
4. Trả về bản tóm tắt.

Cho biết trước tên người tham gia và chủ đề cuộc họp thì kết quả chính xác hơn.

## Chi phí và quyền riêng tư

- Gỡ băng trừ credit trong tài khoản ElevenLabs **của bạn**.
- File ghi âm được tải lên ElevenLabs. Hãy xin phép người tham gia trước khi ghi âm và tải lên, và cân nhắc với cuộc họp có nội dung mật.
- Plugin không có máy chủ riêng và không thu thập dữ liệu.

## Giới hạn

- ElevenLabs chỉ tách giọng (Người nói 1, Người nói 2...), không biết tên thật. Claude chỉ gán tên khi trong cuộc họp có căn cứ hoặc bạn cung cấp.
- Ghi âm ồn, nhiều người nói chồng nhau sẽ dễ sai. Nên nghe lại các đoạn trong mục "Cần kiểm tra lại".

## Tác giả

Sự AI: [suai.vn](https://suai.vn)
