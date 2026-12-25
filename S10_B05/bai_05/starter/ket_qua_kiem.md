# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Trắng. Bộ chọn `.footer-col h2` có 2 lớp (.footer-col và h2 là thẻ): (0,1,1), còn `h1, h2, h3` có (0,0,1), nên bộ chọn `.footer-col h2` có độ ưu tiên cao hơn dù đứng trước |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa `#1f5f8b`. Cả `h2` ở đầu tệp và `h1, h2, h3` ở đầu tệp đều có (0,0,1); trong trường hợp hai bộ chọn đồng ưu tiên, quy tắc đứng sau trong CSS thắng |
