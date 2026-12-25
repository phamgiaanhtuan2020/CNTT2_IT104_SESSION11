# Phiếu kết quả kiểm

Họ tên: Phạm Gia Anh Tuân
Lớp: CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...
| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | [Điền kết quả sau khi chạy script] |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | [X] lỗi, [Y] cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | [X] lỗi |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | [Ví dụ: ... thẻ/dòng; ... cột/dòng; Có / Không] |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | [Ví dụ: ... px] |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu trắng (`#ffffff`). Vì `.footer-col h2` có 1 lớp + 1 thẻ `(0, 1, 1)`, độ ưu tiên cao hơn `h1, h2, h3` có 0 lớp + 1 thẻ `(0, 0, 1)`. |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu xanh mưa (`#1f5f8b`). Vì `h2` có 0 lớp + 1 thẻ `(0, 0, 1)`, ngang hàng với `h1, h2, h3` `(0, 0, 1)` nên quy tắc đứng sau ở phần bộ nhận diện thắng. |
```[cite: 1]

