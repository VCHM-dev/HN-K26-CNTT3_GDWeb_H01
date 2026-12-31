# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:** Nguyễn Thái Hoàng
- **Lớp:** CNTT3
- **Link repository:** https://github.com/VCHM-dev/HN-K26-CNTT3_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/aunRYQzVErYA, https://share.gemini.google/0PoQ2vL8oE65, https://share.gemini.google/LN60TsB6i8M6

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | img {width: 100%; height: 300px;}| Việc ép cố định height: 300px kết hợp với width: 100% làm ảnh bị kéo giãn hoặc bóp méo, mất tỉ lệ gốc khi thay đổi kích thước màn hình (vi phạm yêu cầu "Ảnh co giãn giữ tỉ lệ"). | Đổi width: 100% thành max-width: 100% (hoặc giữ width: 100% nếu muốn ảnh luôn rộng tối đa khung) và đổi height: 300px thành height: auto;. |
| 2 | Khối @media (min-width: 1024px) lại được viết trước khối @media (min-width: 768px). | Theo nguyên tắc tầng (cascade) của CSS, khi màn hình rộng từ 1024px trở lên, cả hai truy vấn min-width: 1024px và min-width: 768px đều thỏa mãn. Vì khối 768px nằm sau nên thuộc tính flex-basis: 48% của nó sẽ ghi đè lên flex-basis: 31% của khối 1024px. Kết quả là trên màn hình desktop (1024px, 1280px) vẫn chỉ hiển thị 2 thẻ/hàng thay vì 3 thẻ/hàng (vi phạm cả yêu cầu "truy vấn nhỏ đặt trước" và "3 thẻ ở 1024px, 1280px"). | Đảo thứ tự, đưa khối @media (min-width: 768px) lên trước và @media (min-width: 1024px) xuống sau. |
| 3 | @media (min-width: 768) { | Trong CSS, giá trị độ dài khác 0 bắt buộc phải có đơn vị. Do thiếu px, trình duyệt coi cú pháp này không hợp lệ và bỏ qua toàn bộ khối @media này. Kết quả là từ 768px trở lên, .header-inner không chuyển sang hàng ngang (vẫn xếp dọc) và .card không chia thành 2 cột (vẫn 1 cột rộng 100%). | Bổ sung đơn vị px vào điều kiện: @media (min-width: 768px) { |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351px | Không |
| 768px | 2 | 333.6px | Không |
| 1280px | 3 | 368px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
