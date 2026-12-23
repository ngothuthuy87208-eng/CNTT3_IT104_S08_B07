# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: NGÔ THU THÚY
Lớp: CNTT3

Mỗi dòng là một đoạn mã bạn đã soát (ghi tệp và dòng). Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được: tên mục của script, thông báo của trình kiểm W3C, quy tắc bị gạch ngang trong ngăn Styles, giá trị trong ngăn Computed (`position`, `top`, `height`...), số đo của hình hộp trong ngăn Computed, vị trí phần tử sau khi cuộn ở chế độ thiết bị 390 px.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, dòng 2 đến 6) | Giữ | Quy tắc khởi tạo đúng yêu cầu; thẻ rộng 20rem tính cả đệm và viền | Ngăn Computed của thẻ: `box-sizing: border-box`, hình hộp ghi bề rộng 320 |
| `body { font-family: Manrope, Arial, sans-serif; font-size: 1rem; line-height: 1.6; color: #1f2a30; background-color: #f4f8f9; }` (`css/style.css`, dòng 8 đến 14) | Giữ | Khớp bảng màu, phông chữ, cỡ 1rem và dòng cao 1.6 của bản thiết kế | Computed: `font-size: 16px`, `line-height: 25.6px`, `color: rgb(31, 42, 48)` |
| `.site-header` thiếu `top: 0;` (`css/style.css`, dòng 16 đến 22) | Sửa | Bổ sung `top: 0;` để `position: sticky` bám đúng mép trên khi cuộn | Computed trước sửa: `position: sticky`, `top: auto`; sau cuộn ở 390 px header không giữ ở `y = 0` |
| `.product-list { position: relative; }` và `.product-card` thiếu `position: relative;` (`css/style.css`, dòng 56 đến 69) | Sửa | Chuyển `position: relative` từ `.product-list` sang `.product-card` để nhãn `SALE 30%` neo đúng từng thẻ | DevTools đo vị trí `.badge` trước sửa lệch khỏi góc trên phải của thẻ; sau sửa `top: 12px`, `right: 12px` so với thẻ |
| `height: 22rem;` trên `.product-card` (`css/style.css`, dòng 61 đến 69) | Loại bỏ | Bỏ chiều cao cố định để thẻ tự giãn theo nội dung, tránh tràn chữ ở thẻ cốc | Computed thẻ thứ 3 trước sửa: `height: 352px`, nội dung vượt đáy hình hộp; sau sửa tự co theo nội dung |
| `<p class="badge">SALE 30%</p>` trong thẻ cốc (`index.html`, dòng 47 đến 53) | Loại bỏ | Cốc giữ nhiệt không giảm giá theo yêu cầu thiết kế | Đối chiếu `yeu_cau_gui_ai.md` và kiểm tra trực quan ở 390 px, 1280 px |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| `.site-header` thiếu `top: 0;` (`css/style.css`, dòng 16–22) | không | không | thấy | thấy |
| `.badge` neo sai `.product-list` (`css/style.css`, dòng 56–58) | không | không | thấy | thấy |
| `.product-card` có `height: 22rem;` gây tràn chữ (`css/style.css`, dòng 61–69) | không | không | thấy | thấy |
| Nhãn `SALE 30%` thừa trên thẻ cốc (`index.html`, dòng 47–53) | không | không | thấy | thấy |



