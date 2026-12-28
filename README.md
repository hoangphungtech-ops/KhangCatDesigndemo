# KhangCatDesign — Deployment Demo

Website giới thiệu dịch vụ thiết kế, dự án và tiếp nhận yêu cầu tư vấn. Frontend HTML/CSS/JavaScript kết hợp backend Node.js/Express để xử lý yêu cầu liên hệ và gửi email.

## Đóng góp cá nhân
- Phát triển chính giao diện và các chức năng website, phối hợp nhóm tích hợp và kiểm thử.
- Tích hợp email qua Resend ([commit](https://github.com/hoangphungtech-ops/KhangCatDesign/commit/cda25b5b48f7e9586f2bcd0bf77c4eb46b94b4a5)).
- Repository này là bản triển khai của cùng dự án, không phải một dự án độc lập.

## Công nghệ
HTML, CSS, JavaScript, Node.js, Express, Resend hoặc SMTP; có tùy chọn PostgreSQL và Redis theo cấu hình server.

## Chạy local
Yêu cầu Node.js (Dockerfile sử dụng Node 24) và npm.

```sh
cd server
npm ci
npm run check
npm start
```

Trước khi chạy lệnh trên, sao chép `server/.env.example` thành `server/.env` và đặt biến môi trường phù hợp. Mặc định server lắng nghe cổng 3000. Để thử email qua Resend: đặt `EMAIL_PROVIDER=resend`, `RESEND_API_KEY` và `EMAIL_FROM` hợp lệ. Không đưa API key hoặc dữ liệu khách hàng lên GitHub. Khi chỉ xem giao diện và kiểm tra luồng xử lý, có thể dùng `EMAIL_PROVIDER=console`.

## Demo
- [Mã nguồn chính](https://github.com/hoangphungtech-ops/KhangCatDesign)
- [Repository triển khai](https://github.com/hoangphungtech-ops/KhangCatDesigndemo)
- [Website demo](https://khangcatdesigndemo.onrender.com/) — máy chủ hosting có thể khởi động chậm; trạng thái phục vụ chưa được xác minh trong lần bảo trì tài liệu này.

## Kiểm thử
`npm run check` kiểm tra cú pháp JavaScript. Kiểm tra thực tế gửi email chỉ với địa chỉ thử nghiệm được phép và cấu hình riêng. Không tuyên bố kết quả gửi email khi chưa chạy.
