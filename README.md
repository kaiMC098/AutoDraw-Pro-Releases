# AutoDraw Pro — Kênh phát hành APK

Kho này **chỉ** chứa bản phát hành chính thức của AutoDraw Pro:

- `MyAutoDraw-Pro-v<build>.apk` — APK đã ký bằng keystore cố định
- `.apk.sha256` — mã kiểm tra SHA-256
- `update.json` — metadata cho tính năng tự cập nhật trong app

Mã nguồn nằm ở kho riêng tư và không được đăng ở đây.

## Cài đặt

1. Tải APK ở mục **Releases** (bản mới nhất).
2. Cho phép cài từ nguồn này khi Android hỏi.
3. Mở app, cấp các quyền cần thiết (cửa sổ nổi, trợ năng, cài APK cập nhật).
4. Dán Key đã mua/nhận vào ô **Nhập Key** rồi bấm **Kích hoạt**.

## Cập nhật

App tự kiểm tra `update.json` của bản release mới nhất. Trước khi cài, app xác thực
SHA-256 và **chữ ký APK** (phải trùng chứng chỉ app đang chạy).

> Không tải APK từ nguồn khác: bản khác chữ ký sẽ không cài đè được và có thể là mã độc.
