# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 13
- **Họ tên:** Nguyễn Duy Khánh
- **Lớp:** CNTT1
- **Link repository:** https://github.com/khanhnguyenps24-spec/HN-K26-CNTT1_GDWeb_H01/blob/main/bai_lam_pha2.md
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/4VwB2iYtlsT0,https://gemini.google.com/app/d7974cd16f4713e1,https://gemini.google.com/app/1e02462b70eb4da6

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file xuyenviet/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |`height: 300px;` (trong `img`) |Ở mọi bề rộng (đặc biệt trên điện thoại/banner/thẻ nhỏ), ảnh bị ép chiều cao cố định 300px nên méo/cắt tỉ lệ, không giữ tỉ lệ tự nhiên |Đổi thành `max-width: 100%; height: auto;` (và bỏ `width: 100%;` nếu không cần ép tràn khung)|
| 2 | `.header-inner { flex-direction: row; align-items: stretch; }` và `@media (min-width: 768px) { .header-inner { flex-direction: column; align-items: center; } }`| Đảo ngược yêu cầu header: dưới 768px bị xếp ngang thay vì dọc, còn từ 768px trở lên lại xếp dọc thay vì một hàng|Đưa `flex-direction: column; align-items: stretch;` ra gốc và đổi trong `@media (min-width: 768px)` thành `flex-direction: row; align-items: center;` |
| 3 |`.card { flex-basis: 50%; }` (trong `@media (min-width: 768px)`)|Từ 768px trở lên, thẻ đặt `flex-basis: 50%` thay vì `48%` nên dễ bị rớt hàng/dồn cột lệch nếu có `gap` hoặc `padding`/`border` |Đổi thành `flex-basis: 48%;` (kết hợp `flex-wrap: wrap;` trên `.card-list` và `box-sizing: border-box;`) |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1 | 358.8| không|
| 768px |2 |345,28 |không |
| 1280px | 2| 580,8| không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
