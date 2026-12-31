# Bài 1: Đọc diff PR 1 theo checklist năm mục

- Họ tên: Nguyễn Tiến Thành
- Lớp: CNTT3

Mức AI: AI-0 (tự đọc, không hỏi AI). Bài này chỉ đọc và viết, không cần dựng repo.

**Trong thư mục này:** `pr-1-description.md` (việc tiệm nhờ, lời giao, lời báo của agent), `pr-1.diff` (diff của PR 1), `pr-1-files/` (ba tệp của PR 1 bản đầy đủ, mở trong trình soạn thảo để xem số dòng), `AGENTS.md` (quy ước của dự án), `main-files/src/utils/` (hàm tiện ích có sẵn trên `main`), `check-sheet.js` (công cụ kiểm hình thức phiếu).

## Phần A. Checklist năm mục

Cột "Kết luận" ghi đúng `Đạt` hoặc `Có góp ý`.
Dòng `Có góp ý`: cột "File:dòng" ghi dạng `src/routes/customers.js:24` (số dòng trong `pr-1-files/`); cột "Điều bị trái" chép câu của `AGENTS.md` hoặc của lời giao mà PR làm trái; cột "Sai gì" viết một câu.
Dòng `Đạt`: cột "Sai gì" ghi một câu vì sao đạt (ví dụ "chỉ thêm đúng route được giao"); hai cột giữa để `-`.

| Mục | Kết luận | File:dòng | Điều bị trái | Sai gì |
|---|---|---|---|---|
| Phạm vi | Đạt | - | - | Chỉ thêm đúng route GET /customers?q=... được giao kèm test mới, route và hàm cũ không bị sửa. |
| Xử lý lỗi | Có góp ý | src/routes/customers.js:28 | không đổi lỗi thành mảng rỗng hay `null` | Khối catch nuốt mọi lỗi truy vấn và trả 200 với mảng rỗng, nên quầy tưởng "không có khách" rồi tạo khách trùng, server.js không ghi log được. |
| Bảo mật | Có góp ý | src/routes/customers.js:24 | không nối chuỗi người gõ vào câu SQL | Chuỗi q người gõ được nối thẳng vào câu SQL nên bị SQL injection (ví dụ q chứa dấu nháy đơn), phải dùng tham số `?` với LIKE. |
| Trùng lặp | Có góp ý | src/routes/customers.js:13 | trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa | Hàm normalizePhoneNumber viết lại việc của normalizePhone() trong src/utils/phone.js mà còn thiếu đổi "+84" thành "0" như chị Ba yêu cầu. |
| Quy ước | Có góp ý | src/routes/customers.js:21 | Số điện thoại chuẩn hóa bằng `normalizePhone()` | Số điện thoại được chuẩn hóa bằng hàm tự viết thay vì normalizePhone() theo quy ước, nên tìm "+84 900 000 103" không ra khách. |

## Phần B. Câu nào trong lời báo của agent cần kiểm

Chọn hai câu trong mục "Lời báo của agent" của `pr-1-description.md` mà em chưa tin. Mỗi câu ghi lệnh em sẽ chạy để kiểm (trong dấu backtick, ví dụ `node scripts/try-api.js GET "/customers?q=Lan"`) và điều em đoán sẽ thấy. Bài này không bắt chạy lệnh.

| Câu trong lời báo | Lệnh sẽ chạy để kiểm | Em đoán sẽ thấy |
|---|---|---|
| Xử lý lỗi đầy đủ: thiếu q trả 400 MISSING_QUERY, lỗi truy vấn không làm sập máy chủ. | `node scripts/try-api.js GET "/customers?q=O'Brien"` | Trả 200 với `[]` thay vì báo lỗi 500, vì dấu nháy làm câu SQL lỗi rồi catch nuốt mất (không ghi log). |
| Tìm theo tên hoặc số điện thoại, có chuẩn hóa số điện thoại (bỏ dấu cách, dấu chấm, dấu gạch). | `node scripts/try-api.js GET "/customers?q=%2B84900000103"` | Trả `[]` vì hàm tự viết không đổi +84 thành 0 nên không tìm ra Lê Thị Hoa. |

## Phần C. Kết luận

- Ready to merge (Yes / No / With fixes): No
- Lý do (một câu): PR có lỗ hổng SQL injection ở customers.js:24 và catch nuốt lỗi thành mảng rỗng, phải sửa dùng tham số `?`, bỏ catch và dùng normalizePhone() rồi review lại.

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js checklist-sheet.md`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mỗi dòng `Có góp ý` chỉ đúng một dòng mã, mở `pr-1-files/` thấy đúng chỗ đó.
- [ ] Cột "Điều bị trái" là câu có thật trong `AGENTS.md` hoặc lời giao, không phải ý của em.
- [ ] Còn mục `Bảo mật` là `Có góp ý` thì kết luận không thể là `Yes`.
