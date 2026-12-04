# Lịch Việt – Hoàng (PWA)

Bản cài lên màn hình chính iPhone bằng Safari, không cần App Store, Apple Developer Program, Mac hoặc phí ký ứng dụng.

## Cách đưa lên mạng miễn phí
1. Tạo repository GitHub tên `lich-viet-hoang-pwa` (Public để dùng GitHub Pages miễn phí).
2. Upload toàn bộ nội dung thư mục này lên nhánh `main` (giữ nguyên cấu trúc).
3. GitHub → Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/(root)` → Save.
4. Đợi GitHub Pages xuất bản; URL thường có dạng `https://TEN-TAI-KHOAN.github.io/lich-viet-hoang-pwa/`.
5. Mở URL bằng Safari trên iPhone → nút Chia sẻ → Thêm vào MH chính → Thêm.
6. Mở biểu tượng Lịch Việt trên màn hình chính. Sau lần tải đầu, service worker lưu các tệp để dùng offline.

## Chức năng trong bản PWA V1
- Lịch tháng dương, hiển thị ngày âm và chọn ngày.
- Âm lịch theo thuật toán Hồ Ngọc Đức, múi giờ UTC+7.
- Can Chi ngày/năm, con giáp, tiết khí ước tính, giờ Hoàng đạo dân gian, ngày kỷ niệm.
- Chuyển đổi dương → âm và âm → dương.
- Thêm/xóa/tìm sự kiện cá nhân, danh mục, lặp hằng năm dương lịch.
- Xuất/nhập sao lưu JSON; dữ liệu sự kiện lưu local trên trình duyệt.
- Cache offline sau lần truy cập đầu tiên.

## Giới hạn cần biết
- Đây là PWA, không phải IPA/TestFlight.
- Thông báo đẩy iOS và Widget native chưa được tích hợp.
- Sự kiện lưu trong Safari trên thiết bị; xuất bản sao lưu thường xuyên. Dữ liệu không tự đồng bộ giữa các thiết bị.
- Tiết khí là nhãn ước tính theo ngày; giờ Hoàng đạo theo quy ước dân gian.
- Trước khi dùng làm lịch phát hành rộng rãi, cần đối chiếu độc lập dữ liệu âm lịch các năm nhuận và các mốc chuyển tháng với lịch Việt Nam có thẩm quyền.

## Cập nhật
Thay các tệp trên GitHub và đẩy commit lên `main`; GitHub Pages tự triển khai lại.
