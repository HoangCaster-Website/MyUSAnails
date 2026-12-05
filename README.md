# MyUSAnails

Landing page tiếng Đức cho **My USA nails** tại Rommerskirchen. HTML5, CSS và JavaScript thuần nằm trong `index.html` ở thư mục gốc. Ảnh và font được lưu cùng dự án. Nút đặt hẹn dẫn đến khu vực bấm gọi, bản đồ mở bằng Google Maps.

### Chạy cục bộ

Tại thư mục dự án, chạy `python3 -m http.server 8000 --bind 127.0.0.1` và truy cập `http://127.0.0.1:8000/`.

### GitHub Pages

1. Mở repo **HoangCaster-Website/MyUSAnails** và vào **Settings → Pages**.
2. Chọn **Deploy from a branch**, nhánh **main**, thư mục **/ (root)** rồi lưu. GitHub Pages đọc trực tiếp `index.html` và `assets/`.
3. Khi đã có địa chỉ HTTPS công khai, thêm canonical và `og:url` bằng URL của trang, rồi đổi `og:image` sang URL tuyệt đối của `assets/images/social-preview.jpg` trên cùng website.

[Hướng dẫn cấu hình nguồn xuất bản của GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

### Cập nhật nội dung

- Sửa bảng giá trong mục `#preise` của `index.html`. Giá ghi “ab” là giá từ. Cập nhật địa chỉ hoặc giờ mở cửa đồng thời ở phần đầu trang, liên hệ và JSON-LD.
- Các ảnh hiện tại là ảnh minh họa. Có thể thay ảnh hero và gallery bằng ảnh được salon cấp quyền sử dụng. Cập nhật các biến thể `srcset`, ảnh chia sẻ, văn bản thay thế và nhãn ảnh khi thay.
- Bàn giao đối chiếu giá và nghiên cứu trong [DESIGN_RESEARCH.md](DESIGN_RESEARCH.md). Ảnh kiểm thử trang đầy đủ nằm tại [desktop 1440 px](screenshots/desktop.jpg) và [mobile 390 px](screenshots/mobile.jpg).

### Trước khi mở trang công khai

Bổ sung thông tin chủ thể và email chính thức để điền Impressum, cùng nội dung quyền riêng tư được chủ salon duyệt. Tài liệu bàn giao hiện có tên giao dịch, địa chỉ kinh doanh, giờ mở cửa và số điện thoại. [§ 5 Digitale-Dienste-Gesetz](https://www.gesetze-im-internet.de/ddg/__5.html)
