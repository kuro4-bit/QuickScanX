# Bảng Gọn

Bảng Gọn chuyển ảnh và PDF thành bảng dữ liệu có thể chỉnh sửa, rồi xuất ra Excel hoặc CSV để nhập vào phần mềm quản lý. Trang dùng JavaScript thuần, gọi Gemini trực tiếp bằng `fetch` và kiểm tra kết quả theo JSON Schema. Tệp Excel được tạo bằng SheetJS.

## Cách sử dụng

1. Mở [index.html](./index.html) bằng trình duyệt. Bạn có thể thử sửa và xuất bảng mẫu ngay.
2. Tạo khóa API trong [Google AI Studio](https://aistudio.google.com/api-keys). Bấm **Cấu hình API**, dán khóa và chọn **Lưu cấu hình**.
3. Kéo thả hoặc bấm **Chọn tệp** để tải một tệp PDF, JPG, PNG hoặc WEBP tối đa **14 MB**. Bấm **Bóc tách dữ liệu** để gửi tệp đến Gemini.
4. Bấm biểu tượng con mắt để xem tài liệu gốc. Nhấp vào ô hoặc tên cột để sửa trực tiếp. Dùng **Thêm dòng** hoặc biểu tượng thùng rác khi cần.
5. Bấm **Xuất Excel** để tải `.xlsx` hoặc **Xuất CSV** để tải `.csv` mã hóa UTF-8. Nhập tệp đã tải vào phần mềm quản lý.

Mô hình mặc định là Gemini 3.5 Flash-Lite. Mỗi lượt bóc tách chờ tối đa 45 giây và có thể dừng sớm bằng nút **Dừng chờ**. Nếu Gemini quá tải hoặc hết thời gian chờ, dùng nút **Thử với** để gửi lại tệp bằng mô hình khác.

Nếu trình duyệt không đọc được phản hồi, vào **Cấu hình API → Kiểm tra API** để kiểm tra quyền truy cập mô hình mà không gửi tài liệu hoặc chạy bóc tách.

Khóa API và bảng đang chỉnh sửa chỉ được giữ trong phiên mở trang. Hãy xuất tệp trước khi tải lại hoặc đóng trang.
