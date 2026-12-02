# 🛡️ Niên Du Document Gatekeeper & Anti-Theft Bot

Hệ thống Bot Discord tự động **quản lý, ghi log chi tiết lượt tải và đóng dấu Watermark định danh (Tên + Discord ID)** lên tài liệu PDF nhằm ngăn chặn triệt để hành vi đánh cắp, xóa credit hoặc đem bán thương mại.

---

## 🌟 Tính năng nổi bật

1. **Ghi Log Kiểm toán 100% (Download Audit Logging):**
   - Discord mặc định không ghi log ai tải file đính kèm. Bot đóng vai trò Gatekeeper: Mọi lượt tải đều thông qua nút bấm tương tác.
   - Ghi nhận chi tiết: **Tên người dùng, Discord ID, Tuổi tài khoản, Ngày gia nhập server, Thời gian chính xác, Tên tài liệu** và gửi về kênh riêng của Admin (`#download-logs`).
   - Lưu trữ tự động vào file `storage/download_logs.jsonl`.

2. **Dập Watermark Động (Dynamic Personal Watermark):**
   - Không dùng watermark chung dễ bị tẩy xóa.
   - Khi người dùng bấm tải, Bot tự động dập mờ chữ ký số chéo qua **từng trang tài liệu**:
     `BẢN CẤP RIÊNG CHO: <Tên người dùng> (ID: <Discord ID>)`
     `NGÀY TẢI: <Ngày/Tháng/Năm> | MÃ BẢN IN: #<PrintCode>`
     `NGHIÊM CẤM PHÁT TÁN, XÓA CREDIT HOẶC THƯƠNG MẠI HÓA`
   - Đóng dấu chân trang (Footer) và gắn **Metadata bản quyền** ẩn bên trong cấu trúc file PDF.

3. **Chống Clone & Phân quyền bảo mật (Anti-Clone / Role-Gate):**
   - Chặn tài khoản mới tạo (ví dụ < 7 ngày) để tránh kẻ gian tạo nick phụ vào tải trộm.
   - Chặn tài khoản mới vào server (ví dụ < 1 ngày).
   - Tùy chọn chỉ định Role bắt buộc (ví dụ chỉ role "Nội Viện" hoặc "Thành viên chính thức" mới được tải).

4. **Gửi file riêng tư (Ephemeral Delivery):**
   - File đã đóng dấu chỉ gửi hiển thị trên màn hình của người bấm nút (`ephemeral`), các thành viên khác không thấy và không tải ké được.

---

## Chạy Suzii trên Windows

1. Cài Node.js 24 LTS kèm npm. Mở PowerShell mới trong thư mục dự án và chạy:

   ```powershell
   cd D:\MyProjects\Discord_Notify_Bot
   npm.cmd ci
   if (!(Test-Path .env)) { Copy-Item .env.example .env }
   notepad .env
   ```

2. Điền thông tin của ứng dụng Suzii hiện có rồi lưu file:

   - `DISCORD_TOKEN` là token của bot. Dùng token đang có hoặc tạo lại trong **Discord Developer Portal → Suzii → Bot** nếu đã mất.
   - `CLIENT_ID` là **Application ID** ở **General Information** của Suzii.
   - `GUILD_ID` là ID server. Bật **Developer Mode** trong cài đặt Discord, bấm chuột phải vào server và chọn **Copy Server ID**.
   - `LOG_CHANNEL_ID` là ID kênh nhận nhật ký tải. Để trống nếu chưa dùng.

3. Chạy `npm.cmd start`. Khi cửa sổ báo **BOT ĐÃ ONLINE THÀNH CÔNG**, chờ đồng bộ lệnh rồi dùng tài khoản quản trị gõ `/list-docs` trong Discord.
4. Giữ PowerShell mở, máy có mạng và đang thức khi cần dùng bot. Bấm **Ctrl+C** để dừng. Lần sau mở PowerShell trong thư mục dự án và chạy lại `npm.cmd start`.

Đặt PDF vào `storage/raw_docs/` hoặc tải lên qua `/publish-doc`. Nhật ký tải được lưu ở `storage/download_logs.jsonl`. Giữ token trong file `.env` trên máy.

## 📖 Hướng dẫn sử dụng các lệnh trên Discord

### 1. Xem danh sách tài liệu đang có
Gõ lệnh:
```text
/list-docs
```
Bot sẽ trả về danh sách toàn bộ các file PDF có trong thư mục `storage/raw_docs/`.

### 2. Xuất bản tài liệu ra kênh chung
Gõ lệnh:
```text
/publish-doc
```
- `file_name`: Tên file PDF trong thư mục `storage/raw_docs/` (Discord sẽ tự động gợi ý danh sách file để bạn chọn).
- `title`: Tiêu đề hiển thị của tài liệu.
- `description`: Mô tả nội dung tài liệu (tùy chọn).
- `log_channel`: Chọn kênh riêng nhận log tải tài liệu này (tùy chọn, mặc định lấy trong `.env`).
- `required_role`: Chỉ định vai trò bắt buộc mới được phép tải (tùy chọn).

### 3. Điều khiển Bot gửi tin nhắn văn bản (/say)
Gõ lệnh:
```text
/say message: "Nội dung cần gửi" channel: #kênh-nhận
```
Bot sẽ gửi tin nhắn thuần túy thay mặt bạn (dùng avatar và tên của Bot).

### 4. Điều khiển Bot gửi thông báo trang trọng (/announce)
Gõ lệnh:
```text
/announce title: "Tiêu đề" message: "Nội dung" channel: #kênh-nhận color: "Xanh dương/Đỏ/Xanh lá..." mention: "everyone/here/none"
```
Bot sẽ gửi khung thông báo Embed viền màu sang trọng vào kênh chỉ định.
