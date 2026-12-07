# Nghiên cứu thiết kế My USA nails

Ngày khảo sát 05/12/2026. Thiết kế phục vụ khách tìm giá, đặt hẹn và đi đến salon ở Rommerskirchen. Tiếng Đức, tông tím nhạt, trắng và đen theo brief của salon.

## Khảo sát trực tiếp

Mở 13 trang bằng Chromium và Playwright ở 1440 × 920 và 390 × 844. Kiểm tra hero, hệ chữ, khoảng trống và tỉ lệ ảnh. Cuộn qua màn hình đầu, thử hover liên kết và mở menu mobile khi tìm được điều khiển tương ứng. Với các nguồn chính, chụp màn hình desktop/mobile và lần theo trang dịch vụ hoặc đặt lịch. Phần hiệu suất dưới đây ghi quan sát trong phiên trình duyệt, chưa có phép đo Core Web Vitals đồng nhất giữa các thương hiệu.

| Website và thị trường | Thẩm mỹ, desktop và mobile | Hành vi, giá và đặt lịch | Liên hệ với dự án |
| --- | --- | --- | --- |
| **[Townhouse UK](https://townhouse.co.uk/)** · Anh | Ảnh cận móng toàn chiều ngang, chữ IvyPresto, nền sáng và nút hẹn tách thành hàng riêng trên mobile. | Menu mobile mở danh mục và liên kết lookbook. [Dịch vụ](https://townhouse.co.uk/pages/services) dẫn sang nền tảng đặt lịch theo địa điểm. Header có chuyển trạng thái ngắn. | **Nguồn chính.** Đặt nút hẹn ở đầu trang, đặt giá cách một thao tác và giữ hình ảnh làm điểm nhấn. |
| [Townhouse US](https://townhousebeauty.com/) · Mỹ | Cùng hệ chữ và bố cục của bản Anh. Lối vào màu sắc, vị trí và dịch vụ được phân rõ. | Kiểm tra menu mobile, nút booking trực tiếp sang danh sách địa điểm. Catalog thương mại chiếm nhiều cấp điều hướng. | Thông tin đặt hẹn ở ngay đầu trang. Một cấp điều hướng cho salon một địa điểm. |
| **[Paintbox](https://paint-box.com/)** · Mỹ | Chữ Freight Display, khung campaign desktop quan sát khoảng 1440 × 750 và mobile khoảng 390 × 488. Ảnh là trọng tâm sau khi banner tải. | Header cố định và menu mobile mở các nhóm. [Trang dịch vụ](https://paint-box.com/pages/services) cho thấy giá theo nhóm, địa điểm và nút hẹn. Phiên chụp sớm ghi được khung ảnh đang tải. | **Nguồn chính.** Tỉ lệ ảnh editorial và đoạn chuyển hero ngắn. Ảnh WebP tải ưu tiên để tránh khung trống. |
| **[Shoreditch Nails](https://www.shoreditchnails.com/)** · Anh | Hero gần trọn viewport, tấm ảnh campaign nổi bật và kiểu chữ có tính đồ họa. Ảnh bố trí lại trên màn hình hẹp. | Menu mở các nhóm salon; [Nail Art Menu](https://www.shoreditchnails.com/nail-art-menu) nối cảm hứng với bảng giá; [đặt hẹn](https://www.shoreditchnails.com/book-a-treatment) chia theo studio. Banner cookie chiếm diện tích đáng kể trên mobile quan sát được. | **Nguồn chính.** Đặt bảng giá và gallery ở nhau trong luồng cuộn, tách menu mobile thành các liên kết chạm rõ. |
| [Chillhouse](https://chillhouse.com/) · Mỹ | Serif Suisse Works, campaign màu đậm và chuỗi hình sản phẩm dày. | Drawer mobile có lối “Visit” và “Our Soho Spa”; cửa hàng chiếm trọng tâm trên homepage. Thông điệp dày ngay đầu trang. | Thay đổi nhịp giữa các section bằng màu nền. Dùng một mục hẹn dành riêng cho salon. |
| [Dear sundays](https://dearsundays.com/) · Mỹ | Mảng ảnh toàn chiều ngang trên desktop, tỉ lệ ảnh dọc trên mobile. Khoảng trắng và Lato tạo nhịp chậm. | “Book a Service” và nhóm “Visit” nằm cùng navigation desktop. Ở viewport mobile, banner marketing có độ nổi cao. | Tạo crop riêng cho hero mobile và đặt thông tin liên hệ sau khu vực giá, gallery. |
| [Tenoverten](https://tenoverten.com/) · Mỹ | Typography Panama, ảnh campaign lớn, lưới sản phẩm có chi tiết chụp cận. | Luồng chính là shop và editorial stories; homepage không ưu tiên booking salon. | Khoảng trống quanh ảnh gallery và chữ serif cho tiêu đề ảnh. |
| **[DryBy](https://dryby.co.uk/)** · Anh | Bố cục chia đôi tối giản, ảnh dọc, navigation ít tầng. Mobile xếp ảnh trước và thông tin vị trí ngay sau. | Hai nút booking phân theo tên cơ sở, điện thoại bấm gọi và Google Maps. [FAQ](https://dryby.co.uk/faq/) đưa quy trình chăm sóc sang lớp thông tin riêng. | **Nguồn chính.** Địa chỉ, giờ và cách đặt lịch trên cùng cụm. Dùng accordion cho mô tả quy trình để giữ bảng giá ngắn gọn. |
| [uka](https://uka.co.jp/) · Nhật | Hệ chữ Instrument Sans, banner campaign có tỉ lệ khác giữa desktop và mobile; nhóm “Lineup” bắt đầu ngay sau banner. | Header cố định; đường vào salon nằm trong nhánh dịch vụ, trang chủ ưu tiên nhiều loại sản phẩm. | Nhịp từ ảnh sang danh sách dịch vụ, với thông tin định vị xuất hiện ngay sau hero. |
| [Manucurist](https://www.manucurist.com/) · Pháp | Ảnh campaign rộng, màu theo từng chủ đề, Euclid Circular B. Mobile ưu tiên nội dung mua ngay. | Menu e-commerce nhiều tầng, product tiles dài. Trong lần hover quan sát, màu link chuyển trong khoảng 250 ms. | Chuyển trạng thái hover ngắn; giữ cấu trúc một trang vì luồng chính là chọn dịch vụ và gọi hẹn. |
| **[Iris Avenue](https://www.irisavenue.com/)** · Anh | Serif Cormorant Garamond, ảnh portrait lớn và khoảng trắng thoáng. Header sticky. Một phần hero tải chậm trong ảnh chụp sớm. | [Nail treatments](https://www.irisavenue.com/services) có tên, giá và mô tả ngay bên dưới; CTA “Book” riêng. | **Nguồn chính.** Ghép serif với hàng giá dễ quét, dùng mô tả có thể mở ngay dưới từng nhóm. |
| [Trinity Nail / The Trinity Spa](https://www.trinityspa.co.kr/en/about/trinity-nail.html) · Hàn Quốc | Hero ảnh 16:9 và phần địa chỉ riêng, mobile thu về ảnh ngang 390 × 219 trong lần khảo sát. | Đặt hẹn qua kênh KakaoTalk và mục liên hệ trên trang; desktop có nhiều mục spa. | Gắn hành động đặt hẹn với kênh thực tế của salon, tách thao tác tìm đường. |
| [Fashion Nails Düsseldorf](https://www.fashion-nails.org/) · Đức | Banner ngang và lưới dịch vụ; chữ Oswald trong tiêu đề. | Homepage có menu “Preise” và bảng giá dùng euro theo nhóm. Số điện thoại gắn theo từng cơ sở. | Tham khảo cách gọi nhóm và trình bày giá theo thói quen đọc tiếng Đức. Giá vẫn lấy từ ảnh của dự án. |

Nguồn cảm hứng bổ sung đã kiểm tra gồm [Awwwards](https://www.awwwards.com/), [Siteinspire](https://www.siteinspire.com/), [CSS Design Awards](https://www.cssdesignawards.com/) và [Lapa Ninja](https://www.lapa.ninja/). Awwwards không trả nội dung qua công cụ truy cập web trong phiên này.

### Độ phổ biến

| Miền | Kỳ | Tổng lượt truy cập ước tính | Lưu lượng tìm kiếm tự nhiên ước tính | Nguồn |
| --- | --- | ---: | ---: | --- |
| manucurist.com | 10/2026 | 1,85 triệu | 741,95 nghìn | [Semrush Domain Overview](https://www.semrush.com/website/manucurist.com/overview/) |
| 12 website còn lại | Phiên nghiên cứu | Chưa xác minh | Chưa xác minh | Kiểm tra các báo cáo công khai Similarweb và Semrush cho các mẫu Townhouse, Paintbox và Chillhouse nhưng trang miền không trả số liệu đối chiếu được. |

Giá trị tổng lượt truy cập và chỉ số organic đến từ các mô hình ước tính khác nhau của Semrush. Dữ liệu trên giúp hiểu quy mô của một thương hiệu bán lẻ. Việc chọn năm nguồn thiết kế chính dựa vào luồng đặt hẹn, cách đọc giá, tỉ lệ ảnh và bố cục mobile.

## Hướng thiết kế đã triển khai

- Tông lilac giấy #e9dff1, trắng ấm #faf7f3 và đen mận #211828 lấy từ brief và phối cùng sắc satin của ảnh. Wordmark dùng nguyên tên **My USA nails** với dấu hình học và favicon mới.
- Instrument Serif tạo độ tương phản và nét nghiêng cho hero; Manrope dùng cho nút, bảng giá và văn bản. Cả hai font được lưu cục bộ cùng giấy phép OFL.
- Desktop đi từ hero chia hai mảng, qua dải giờ mở cửa và studio, đến menu nền đậm hai cột và gallery so le. Bản mobile ưu tiên tiêu đề, nút hẹn chạm được, ảnh hero riêng và menu giá một cột. Tất cả dòng giá hiện trực tiếp.
- Điều hướng từ nhóm dịch vụ đến bảng giá tương ứng, rồi từ CTA đến hai số bấm gọi. Không gian cuộn tự nhiên, menu native, hình trong lightbox có nút trước/sau và điều khiển bằng bàn phím.
- Chuyển động gồm mask hero ngắn, chữ lên từng dòng, reveal nhẹ theo cuộn, underline, zoom gallery và mở disclosure. Chụp tham chiếu sớm ở Paintbox và Iris Avenue cho thấy rủi ro ảnh chờ tải, nên ảnh chính tải ưu tiên và nội dung sẵn có với JavaScript tắt. Phần tử quan trọng vẫn hoạt động với reduced motion.
- Dùng ImageGen tích hợp cho bốn ảnh minh họa. Brief ảnh gồm hai bàn tay với móng lilac trên satin, móng milky nude trên giấy màu ngà, móng aubergine trên bề mặt tím lì và French mảnh trên giấy lilac. Tất cả được gắn nhãn ảnh minh họa trên web. Asset được nén WebP theo hai kích cỡ, ảnh chia sẻ là JPEG 1200 × 630.

## Đối chiếu tài liệu khách hàng

Thư mục cung cấp một file Word và một ảnh JPG. Không có mã web cũ, logo hoặc ảnh salon. Không tìm thấy media trong file Word, liên kết đặt lịch, tài khoản mạng xã hội, email, thông tin chủ thể pháp lý, ngày kết thúc ưu đãi hay thời lượng từng dịch vụ.

| Nội dung | Nguồn và quyết định |
| --- | --- |
| Tên, địa chỉ, giờ, ngôn ngữ, màu | Dùng brief Word `Tài liệu không có tiêu đề.docx`: My USA nails; Venloer Str. 4, 41569 Rommerskirchen (Im Cap); Mo.–Fr. 09:30–19:00, Sa. 09:30–17:00; tiếng Đức; tím nhạt, trắng, đen. Chủ nhật chưa được nêu. |
| Liên hệ | Word ghi rõ số di động đã sửa thành 01777512551 và giữ máy bàn 02183 287 2900. Các danh bạ công khai mang tên Aqua Nails có thông tin di động khác, nên số trong brief được ưu tiên. [Danh bạ công khai đối chiếu tên cũ](https://web2.cylex.de/firma-home/aqua-nails-nagelstudio-pulheim-13329945.html) |
| Tên cũ trên ảnh | JPG mang tên Aqua Nails. Dùng ảnh làm nguồn danh mục và giá do khách cung cấp cùng brief, giữ tên hiển thị theo Word. |
| Giá sửa tay | Naturnagelverstärkung mới 35 €. Zehenmodellage French/màu toàn bộ mới 45 €, dặm 40 €; Natur mới 40 €, dặm 35 €. Maniküre với sơn 20 €; chỉ Shellac 25 €. Pediküre với sơn 35 €. Nagelreparatur từ 5 €; Extra Länge từ 3 €. |
| Đánh dấu “bỏ” | Dòng “Mit Natur Tips” được gạch cả tên lẫn giá và ghi “bỏ”. Hai khối Wimpernverlängerungen và Auffüllen cho mi được khoanh và ghi “bỏ” riêng. Các dòng này được loại khỏi 21 dòng giá đang dùng. Quy trình kéo dài bằng tips thuộc mô tả tổng quát của Neumodellage trong ảnh. |
| Ưu đãi in sẵn | Ảnh tên cũ ghi giảm 5 € cho học sinh hoặc sinh viên khi làm bộ mới hoặc dặm, với thẻ học sinh/sinh viên hợp lệ. Tài liệu không ghi ngày hiệu lực và Word không xác nhận còn áp dụng, nên chưa quảng bá trên trang. |
| Mô tả / giả định | Chuẩn hóa lỗi đánh máy tiếng Đức, như “Nail srt Design” thành “Nail Art Design”. Giữ dịch vụ, giá và đơn vị euro. Phần diễn giải quy trình căn cứ nội dung in cuối ảnh. |
| Ảnh và các kênh liên hệ | Đặt lịch qua hai số điện thoại được xác nhận. Google Maps dẫn đường đến địa chỉ trong Word. Gallery là cảm hứng, chờ ảnh do salon cung cấp để có thể trở thành portfolio thực tế. |

## Kiểm thử bản bàn giao

Hai vòng rà soát ảnh chụp toàn trang desktop và mobile trên Chrome. Vòng đầu ghi nhận nhãn giờ mở cửa tràn cột ở khung rộng. Bản cuối nới cột nhãn, tăng cỡ chữ bảng giá mobile và chuyển nhãn ảnh hero khỏi vùng móng trên mobile. Menu mobile tự đóng khi focus rời menu.

- Playwright kiểm tra 320, 375, 390, 430, 768, 1024, 1440 và 1920 px. Không có cuộn ngang, chữ tràn ở các khối được kiểm tra, lỗi console hoặc tài nguyên HTTP lỗi.
- Kiểm thử menu bằng chạm và bàn phím, liên kết neo, accordion, hiệu ứng cuộn, lightbox và focus trả về ảnh. Kiểm thử menu và bảng giá khi tắt JavaScript cũng như khi bật reduced motion.
- Đối chiếu tự động 21 dòng giá với danh sách đã chép từ ảnh. Xác nhận hai URI điện thoại và phản hồi HTTP 200 cho đích Google Maps; không thực hiện cuộc gọi thật.

| Lighthouse 13.4.1 trên localhost | Performance | Accessibility | Best Practices | SEO |
| --- | ---: | ---: | ---: | ---: |
| Mobile | 91 | 100 | 100 | 100 |
| Desktop | 100 | 100 | 100 | 100 |

Điểm là kết quả đo Lighthouse trong môi trường kiểm thử cục bộ. Lần đo cuối ghi nhận LCP khoảng 1,82 giây mobile và 0,48 giây desktop.

## Cập nhật ảnh theo menu in

Bốn ảnh minh họa của bản đầu đã được thay bằng bộ tám ảnh nail khách hàng gửi. Ảnh viền vàng nằm ở hero và trong gallery. Nền vân đá lấy cảm hứng từ lớp vân trắng, lilac và tím amethyst của menu in, được tạo riêng bằng ImageGen dưới dạng texture trừu tượng. Gallery có hai cột trên mobile, bốn cột trên desktop và ảnh xem lớn giữ nguyên tỉ lệ.
