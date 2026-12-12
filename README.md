# Deploy Rules:

- **Sửa cấu hình** trong `<service>/compose.yaml`. Giữ Compose gọn gàng ngắn gọn mà vẫn đẩy đủ các thành phần cần thiết. Người dùng tự push và deploy.
- **Deploy** bằng cách push lên GitHub, vào **Actions → Deploy <service> → Run workflow**. Workflow chạy Docker Compose trên runner self-hosted.
- **Biến môi trường** đặt trong file riêng trên runner. Với Keycloak và Nango, đặt đường dẫn tuyệt đối trong GitHub Actions variable `KEYCLOAK_ENV_FILE` hoặc `NANGO_ENV_FILE`.
- **Cài runner** nếu cần, chạy `sudo ./svc.sh install` và `sudo ./svc.sh start` trong thư mục runner.
