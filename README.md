# Bông Tí Tách — trang tải ứng dụng

Trang GitHub Pages giới thiệu ứng dụng và đường tải APK chính thức.

- Website: https://itsqkhanh06.github.io/bong-ti-tach/
- APK mới nhất: https://github.com/itsqkhanh06/bong-ti-tach/releases/latest/download/Bong-Ti-Tach.apk
- Siêu dữ liệu kiểm tra phiên bản: https://itsqkhanh06.github.io/bong-ti-tach/latest.json

## Phát hành phiên bản mới

1. Tăng `versionCode` và cập nhật `versionName` trong `WaterBuddy/app/build.gradle` cùng `build-apk.cmd`.
2. Build APK và ký bằng đúng keystore đã dùng cho bản phát hành đầu tiên. Giữ keystore an toàn; không tải keystore lên GitHub.
3. Tạo GitHub Release mới trong repo này, đính kèm APK với tên `Bong-Ti-Tach.apk`.
4. Sửa `latest.json` với mã phiên bản, tên phiên bản và ghi chú mới rồi push lên nhánh `main`.

Ứng dụng đọc `latest.json` khi người dùng mở app và có mạng. Nếu có mã phiên bản cao hơn, app hiện lời nhắc tải APK. Đây là kiểm tra cập nhật trong app; thông báo đẩy tức thời khi app đang đóng cần cấu hình dịch vụ push riêng.
