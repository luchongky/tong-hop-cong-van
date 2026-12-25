# Kết nối Kho câu hỏi

Bridge.gs đã được thêm vào dự án Kho câu hỏi - samlequynh, bản triển khai 3 ngày 22/11/2026.

Hàm doGet(e) cần giữ nhánh sau trước khi trả giao diện Index:

```js
if (e && e.parameter && e.parameter.bridge === '1') return khoBridge_(e.parameter.nonce);
```

Giữ chế độ thực thi theo người truy cập và quyền truy cập bằng tài khoản Google. Hàm xuLyTaiLen tiếp tục kiểm tra quản trị ở máy chủ. Không lưu API key hoặc dữ liệu kho trong repository. Bridge chỉ trả dữ liệu cho https://hoidapngoaitinh.pages.dev và kiểm tra mã phiên.

Phần kết nối này thuộc bản giao diện cũ, nay nằm trong thư mục ban-cu-22-11. Giao diện đang chạy (index.html ở thư mục gốc) đọc Kho câu hỏi cùng dữ liệu với Công văn, không dùng Bridge.

Kiểm tra đã chạy: cú pháp JavaScript; mô phỏng nạp dữ liệu, phân trang, tìm kiếm không dấu, lọc nguồn, mở/đóng chi tiết, hiển thị dữ liệu dưới dạng văn bản, từ chối sai nguồn/sai mã phiên. Chưa kiểm thử thao tác tải tài liệu thật để tránh thêm dữ liệu thử vào kho.
