## Phần 1 - Phân tích logic

Lỗi `Invalid JWT` xảy ra do **nguyên lý bất biến của mã hóa đối xứng (HMAC)** trong quy trình tạo và xác minh chữ ký điện tử.

### 1. Quy trình tạo (Sign)
Khi hệ thống cấp "vé điện tử", thư viện sử dụng thuật toán mã hóa (ở đây là `HS256`) kết hợp cùng một khóa bí mật (`key`) ban đầu để băm nội dung (Payload/Claims) thành một chuỗi chữ ký duy nhất đính kèm vào cuối Token. Chữ ký này đóng vai trò niêm phong, đảm bảo dữ liệu không bị thay đổi.

### 2. Quy trình xác minh (Verify)
Khi người dùng gửi Token trở lại để thực hiện các hành động như đặt vé hay chọn ghế, hệ thống bắt buộc phải sử dụng **chính xác** khóa bí mật ban đầu đó để tính toán lại chữ ký và đối chiếu. 

### 3. Nguyên nhân gây lỗi trong mã nguồn
* Trong đoạn code cũ, một khóa hoàn toàn mới (`differentKey`) đã được tạo ra ngẫu nhiên thông qua hàm `Keys.secretKeyFor(...)`.
* Khi đưa khóa mới này vào hàm `.setSigningKey(differentKey)` để giải mã, chữ ký tính toán từ khóa mới không khớp với chữ ký gốc của Token.
* Thư viện JJWT ngay lập tức phát hiện sự sai lệch này, coi Token là bất hợp pháp (hoặc đã bị giả mạo) và kích hoạt ngoại lệ (Exception), dẫn đến thông báo lỗi `Invalid JWT`.