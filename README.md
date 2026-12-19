# Thời khóa biểu trường học

Mã nguồn tách tkb tổng hợp thành tkb riêng cho 1 lớp cụ thể — có thể tải về và nhờ AI chỉnh sửa lại cho đúng định dạng TKB trường bạn.

- Lấy mã nguồn (index.html) về và gửi kèm file TKB mẫu (TKB SỐ 13.xls) cùng file TKB của trường bạn cho AI.
- Dựa vào cách xử lý dữ liệu từ `index.html`, AI sẽ tạo lại phiên bản tương tự cho file mới.
- Mở trực tiếp tên file cần thay trong prompt bên dưới trước khi gửi.

## Cấu trúc

| File | Việc nó làm |
| --- | --- |
| `index.html` | **Mã nguồn chính:** xử lý và hiển thị dữ liệu theo mẫu TKB gốc |
| `TKB SỐ 13.xls` | File TKB mẫu mà `index.html` đang hỗ trợ |
| `file-tkb-cua-ban.xls` | File TKB trường bạn (cần chuẩn bị để gửi kèm cho AI) |

## Cách dùng AI chỉnh lại theo TKB trường bạn

1. Tải sẵn 3 file gồm `index.html`, `TKB SỐ 13.xls` và file TKB của trường bạn lên công cụ AI.
2. Sao chép và dán nguyên đoạn prompt sau:

```text
Dựa trên cách hoạt động của mã nguồn ở file index.html (mã nguồn đó hoạt động với file giống như file TKB SỐ 13.xls), hãy làm tương tự với file ..... (nhập tên file TKB của trường bạn vào đây).
```
