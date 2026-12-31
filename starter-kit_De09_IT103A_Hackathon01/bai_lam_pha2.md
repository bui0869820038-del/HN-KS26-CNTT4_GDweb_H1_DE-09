# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Bùi Nhật Minh
- **Lớp:** CNTT04
- **Link repository:** https://github.com/bui0869820038-del/HN-KS26-CNTT4_GDweb_H1_DE-09
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
  - https://chatgpt.com/s/cx_6b360986eaac819180f3a07a3864aab5

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file `khoanhkhac/css/style.css`.

- [x] Ảnh co giãn với `max-width: 100%` và `height: auto`.
- [x] Thẻ nổi bật chiếm trọn hàng. Các thẻ còn lại xếp 1 thẻ/hàng dưới 768px, 2 thẻ/hàng từ 768px và 3 thẻ/hàng từ 1024px.
- [x] Header xếp dọc và căn đầu trục dưới 768px, xếp ngang và căn giữa từ 768px.
- [x] CSS dùng quy tắc gốc cho điện thoại, sau đó là `min-width: 768px` và `min-width: 1024px` theo thứ tự.

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1. Chiều cao ảnh cố định | Dòng 4: `height: 300px;` | Ở 390px, ảnh thẻ thường bị ép cao 300px dù chiều rộng thu theo thẻ, làm sai tỉ lệ ảnh. | Dùng `max-width: 100%; height: auto;` để ảnh co theo khung và giữ tỉ lệ tự nhiên. |
| 2. Hướng và căn chỉnh header sai | Dòng 8–9: `flex-direction: row; align-items: stretch;`; dòng 14–15: `flex-direction: column; align-items: center;` | Nếu áp dụng CSS gợi ý sau CSS hiện có, ở 390px header vẫn nằm ngang và dùng `stretch`. Sau khi sửa đơn vị breakpoint, ở 768px header lại xếp dọc. | Đặt `flex-direction: column; align-items: flex-start;` ở quy tắc gốc, rồi đặt `flex-direction: row; align-items: center;` trong media query từ 768px. |
| 3. Breakpoint thiếu đơn vị | Dòng 12: `@media (min-width: 768)` | Ở 768px, trình duyệt bỏ qua truy vấn không hợp lệ. Các thẻ thường vẫn xếp một thẻ/hàng vì quy tắc `48%` không được áp dụng. | Viết `@media (min-width: 768px)` để kích hoạt bố cục hai thẻ/hàng. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (chế độ thiết bị)

Đo trong Edge dùng Chromium qua DevTools Protocol, với viewport theo từng bề rộng và thanh cuộn ẩn như chế độ thiết bị. Số thẻ và chiều rộng tính cho thẻ thường, bỏ qua thẻ nổi bật. Chiều rộng là kích thước border-box, gồm padding và viền.

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---:|---:|---|
| 390px | 1 | 351 | Không |
| 768px | 2 | 331.77 | Không |
| 1280px | 3 | 357.11 | Không |

Số đo khớp yêu cầu Mục 4.7. Đã kiểm tra thêm ở 320px, 767px, 1023px, 1024px và 1400px, không phát hiện cuộn ngang tại các mốc này.
