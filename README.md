# Thiệp cưới online — Văn Anh & Lưu Linh

Thiệp cưới một trang, dựng lại theo bố cục mẫu "Minimalism Dark Red" của chungdoi.com, viết bằng **HTML + CSS thuần** (thêm một file JavaScript nhỏ cho phần tương tác). Không cần cài đặt hay build gì.

Các hình trang trí (bó hoa, phong bì, sáp niêm phong, lâu đài, hộp quà) được vẽ lại bằng SVG, không dùng hình của chungdoi.com. Font lấy từ Google Fonts.

## Xem thử

- Cách nhanh nhất: mở file `index.html` bằng trình duyệt (double-click).
- Hoặc chạy server local: `python3 -m http.server 8000` rồi mở http://localhost:8000

## Cấu trúc thư mục

```
index.html                 Toàn bộ nội dung thiệp
assets/css/style.css       Giao diện
assets/js/main.js          Màn hình loading, mở thiệp, tên khách, tự cuộn, nhạc, album, lịch, âm lịch, hiệu ứng cuộn, popup
assets/anh-cuoi-2/         Ảnh cưới gốc (small/ là bản thu nhỏ dùng cho album và phong bì)
assets/images/             Mã QR, hình trang trí
assets/music/              Nhạc nền (bạn tự thêm)
```

## Những chỗ cần sửa

| Nội dung | Sửa ở đâu |
|---|---|
| Tên cô dâu, chú rể | `index.html`: tìm và thay "Văn Anh", "Lưu Linh" (có trong `<title>`, thẻ meta, màn hình loading, bìa thiệp, phần Save the date, khung "Thông tin lễ cưới", lời cảm ơn cuối trang) |
| Tên khách trên bìa thiệp | không sửa code: thêm `?to=<tên>` vào link gửi từng người, ví dụ `https://linhanh-wedding.vercel.app/?to=Anh%20Tu%E1%BA%A5n` → bìa hiện "Thân mời / Anh Tuấn" (`?khach=` cũng được). Không có tham số thì bìa chỉ ghi "Thân mời" |
| Tên bố mẹ hai nhà | `index.html`, khối `families` trong khung "Thông tin lễ cưới" (mỗi người một dòng `family__parent`) |
| Ngày giờ lễ thành hôn | thuộc tính `data-datetime` của `id="ceremony"` trong khung "Thông tin lễ cưới" (giờ ở mục Lễ thành hôn của lịch trình tự lấy theo), dạng `YYYY-MM-DDTHH:mm` (hiện là `2026-12-13T13:00`) |
| Ngày giờ tiệc cưới | thuộc tính `data-datetime` của `id="party"` trong khối `timeline` (hiện là `2026-12-13T09:00`). Lịch tháng, bìa và màn hình loading đều lấy theo ngày giờ này; hai sự kiện được coi là cùng một ngày |
| Tên/địa điểm từng sự kiện | `timeline__title` và `timeline__place` trong khối `timeline`; icon là `assets/images/cook.webp` và `cake.webp` |
| Địa điểm tiệc | chữ trong `id="venue-address"`, link bản đồ trong `<iframe class="venue__map">`, link "Chỉ đường" |
| Ảnh trong phong bì | `src` của ảnh trong `envelope__frame` (hiện là `assets/anh-cuoi-2/small/1.jpeg`; độ phóng to chỉnh ở `.envelope__frame img` trong `style.css`) |
| Ảnh lớn "Just Married" và "Thank you" | `src` + `srcset` của `banner__img` (ảnh 11) và `thanks__img` (ảnh 12); `srcset` liệt kê bản nhỏ và bản gốc để điện thoại màn hình nét tự chọn bản gốc |
| Album ảnh | mỗi dòng `<button class="coverflow__item">` có `src` (bản nhỏ trong `assets/anh-cuoi-2/small/`) và `data-full` (ảnh gốc, mở khi bấm xem). Giữ `loading="lazy"` trên ảnh: ảnh album (và QR) chỉ bắt đầu tải khi khách cuộn còn cách khoảng 1500px, nên màn hình chờ không phải đợi chúng. Thêm ảnh mới thì tạo bản nhỏ: `sips -Z 1000 assets/anh-cuoi-2/14.jpeg --out assets/anh-cuoi-2/small/14.jpeg` |
| Mã QR mừng cưới | **Đang tạm ẩn:** khối `GIFT BOX` và `GIFT DIALOG` trong `index.html` đang được comment, bỏ comment cả hai để hiện lại. File `assets/images/qr-chu-re.jpg` (chỉ có QR chú rể). Khi chưa có file, khung QR hiện icon và dòng "Mã QR sẽ sớm được cập nhật" |
| Nhạc nền | đặt file vào `assets/music/music.mp3` (phát khi bấm "Mở thiệp"; nút nhạc góc phải dưới tự ẩn nếu không có file) |
| Tốc độ tự cuộn, thời gian loading | `CONFIG` ở đầu `assets/js/main.js` (`autoScrollPxPerSecond`, `loaderMinMs`, `loaderMaxMs`) |
| Tự mở thiệp | `CONFIG.autoOpenCover` ở đầu `assets/js/main.js`: `true` thì thiệp tự mở nếu khách không bấm "Mở thiệp" sau `autoOpenCoverDelayMs` (hiện là 2000 = 2 giây, tính từ lúc bìa hiện xong); `false` để tắt. Trình duyệt chặn nhạc khi chưa có thao tác, nên lúc tự mở nhạc sẽ phát ở lần chạm đầu tiên của khách |
| Lời cảm ơn cuối trang | đoạn `thanks__text` trong `<footer class="thanks">` |

Chỉ cần sửa `data-datetime`: thứ trong tuần, ngày âm lịch (tính tự động), ngày trên bìa, màn hình loading và lịch tháng có trái tim sẽ tự cập nhật theo.

**Hiệu ứng khi cuộn:** phần tử nào có `data-reveal="up|left|right|zoom|blur"` sẽ hiện ra khi cuộn tới (thêm `style="--reveal-delay:.2s"` để hiện trễ hơn). Ảnh/hình có `data-parallax="0.06"` trôi chậm hơn trang khi cuộn.

**Bản đồ:** mở Google Maps, tìm địa điểm → Chia sẻ → Nhúng bản đồ → copy giá trị `src` trong đoạn `<iframe>` và dán vào `src` của `venue__map`. Link "Chỉ đường" có dạng `https://www.google.com/maps/dir/?api=1&destination=<tên hoặc địa chỉ>`.

**Ảnh xem trước khi gửi link qua Zalo/Facebook:** dùng `assets/images/og-image.jpg` (1200×630, cắt từ `assets/anh-cuoi-2/10.jpeg`). Mỗi lần thay ảnh thì tăng số `?v=` ở cuối URL ảnh trong `og:image`, `og:image:secure_url`, `twitter:image` (hiện là `?v=2`). Các thẻ `og:image`, `og:url`, `canonical` trong `<head>` phải là đường dẫn đầy đủ `https://linhanh-wedding.vercel.app/...`; đổi tên miền thì sửa cả 5 chỗ. Zalo/Facebook lưu preview cũ khá lâu: sau khi deploy, làm mới ở https://developers.facebook.com/tools/debug/ (bấm "Scrape Again"; link `?to=` dùng chung preview với link gốc nhờ `og:url`). Zalo: https://developers.zalo.me/tools/debug-sharing (bấm "Sửa lỗi" → "Thu thập lại"); Zalo lưu preview riêng cho từng link nên link `?to=` nào bị preview cũ thì thêm `&v=2`. Nếu thay ảnh preview, giữ JPG 1200×630 và thêm `?v=2` vào URL `og:image`/`twitter:image`.

**Icon trang (favicon):** `apple-touch-icon.png` (180×180, iMessage/Slack/iPhone dùng) và `favicon-32x32.png` ở thư mục gốc, khai báo trong `<head>` cạnh icon SVG trái tim. Phải để ở thư mục gốc vì iPhone tự tìm `/apple-touch-icon.png`.

## Đưa thiệp lên mạng (miễn phí)

- **Netlify Drop:** kéo thả cả thư mục vào https://app.netlify.com/drop là có link ngay.
- **GitHub Pages:** đẩy thư mục lên một repo GitHub → Settings → Pages → chọn nhánh `main`.
