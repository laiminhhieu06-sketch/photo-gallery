# Wander Gallery — Responsive Photo Gallery

Dự án thư viện ảnh responsive được xây dựng bằng HTML5 và CSS3 theo yêu cầu Coursera.

## Tệp trong dự án

- `index.html`: nội dung trang, 9 ảnh có văn bản thay thế (alt text) và chú thích riêng.
- `style.css`: bố cục mobile-first, media query tablet/desktop, dark mode và reduced motion.

## Các yêu cầu responsive

- **Mobile (mặc định):** lưới một cột, khoảng cách 10px.
- **Tablet (772px trở lên):** hai cột, ảnh tròn, ảnh cuối chiếm hai cột.
- **Màn hình lớn (992px trở lên):** mỗi ảnh thứ ba chiếm hai cột; ảnh không bo góc.
- **Dark mode:** tự đổi màu theo thiết lập giao diện của thiết bị.
- **Reduced motion:** tắt cuộn mượt và giảm hiệu ứng chuyển động.

## Đưa lên GitHub Pages

1. Tạo repository GitHub mới, ví dụ `photo-gallery`.
2. Tải `index.html` và `style.css` lên thư mục gốc (root) của repository.
3. Mở **Settings → Pages**.
4. Trong **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, thư mục `/(root)`, rồi nhấn **Save**.
6. Đợi GitHub Pages triển khai và mở URL được hiển thị trong phần Pages.

Lưu ý: Ảnh đang được tải từ Unsplash qua URL công khai, vì vậy trình duyệt cần có kết nối Internet để hiển thị ảnh.
