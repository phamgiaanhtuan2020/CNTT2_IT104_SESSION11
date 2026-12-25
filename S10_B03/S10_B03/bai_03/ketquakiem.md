# Kết quả tự kiểm — S10_B03 / bai_03 (Ô Mưa Phùn)

- **Ngày kiểm:** YYYY-MM-DD
- **Môi trường:** OS (`Windows` / `macOS` / `Linux`), trình duyệt & phiên bản DevTools
- **Lệnh chạy script:** `python kiem_tra.py 2` (hoặc `py kiem_tra.py 2` / `python3 kiem_tra.py 2`)

## 1. Script tự kiểm (`kiem_tra.py 2`)

- [ ] Tất cả các mục báo đạt (chưa có mục lỗi).
- **Ghi chú / đầu ra tóm tắt:**
  - *(Dán tóm tắt kết quả chạy script tại đây)*

## 2. Kiểm tra biểu mẫu tìm kiếm (`index.html`)

- [ ] Có chú thích HTML ngay trên `<form>` giải thích vì sao dùng `GET` thay vì `POST`.
- [ ] `<form class="search-form" action="/tim-kiem" method="get">`.
- [ ] `<label for="tu-khoa">Tìm</label>` khớp với `<input id="tu-khoa" name="tu_khoa" placeholder="Ô gấp, áo mưa" required>`.
- [ ] Để trống ô tìm kiếm rồi bấm **Tìm**: trình duyệt chặn gửi và hiển thị nhắc bắt buộc nhập.
- [ ] Gõ `ô` rồi bấm **Tìm**: thanh địa chỉ chứa `?tu_khoa=` (trang kết quả chưa có nên báo không tìm thấy tệp là bình thường).

## 3. Kiểm tra bố cục & Flexbox (`css/style.css`)

- [ ] Không dùng `position` hoặc `float` cho các khối trong `.site-header`.
- [ ] **Khung nhìn 1280 px:**
  - `header.site-header` ở ngăn Computed có: `display: flex`, `justify-content: space-between`, `align-items: center`.
  - Logo sát trái, nhóm tìm kiếm + giỏ hàng sát phải, menu ở giữa, 3 khối thẳng hàng giữa theo chiều dọc.
  - Rê chuột kiểm tra khung từng khối (`.logo`, `.main-nav`, `.shop-tools`) không chồng chéo.
- [ ] **Khung nhìn 390 px:**
  - Các khối xuống dòng gọn gàng (logo 1 dòng, menu 1 dòng, nhóm tìm kiếm và giỏ hàng chia 2 dòng hợp lý).
  - Không có thanh cuộn ngang (`scrollWidth <= clientWidth`).

## 4. Trình kiểm chuẩn W3C

- [ ] `https://validator.w3.org/nu/` (tải tệp `index.html`): **0 lỗi**.
- [ ] `https://jigsaw.w3.org/css-validator/` (tải tệp `css/style.css`): **0 lỗi**.

## 5. Tồn tại / Ghi chú thêm

- *(Ghi lại nếu có cảnh báo nhỏ hoặc điểm cần chỉnh trước khi nộp)*
