# Sổ tập

App web (PWA) cá nhân để ghi lại buổi tập gym: giáo án, từng set (kg × lần), đồng hồ nghỉ, kỷ lục, nhật ký, biểu đồ 1RM ước tính và cân nặng.

- Dữ liệu chỉ lưu trên thiết bị (localStorage). Dùng nút "Lưu file sao lưu" trong tab Tiến độ để sao lưu định kỳ.
- Chạy offline nhờ service worker (`sw.js`). Khi cập nhật app, đổi `VERSION` trong `sw.js`.
- Cài lên điện thoại: mở link bằng Safari (iPhone) hoặc Chrome (Android) → Thêm vào màn hình chính.
