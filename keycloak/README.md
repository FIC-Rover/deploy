1. Tại `deploy/keycloak`, import cấu hình:

   ```bash
   docker compose stop keycloak
   docker compose run --rm keycloak import --file /opt/keycloak/data/import/fic-realm.json --override true
   docker compose up -d
   ```

   **Override thay thế realm cũ; backup trước nếu đã có tài khoản/dữ liệu cần giữ.** Restart thông thường không cập nhật realm đã tồn tại.

2. Mở http://localhost:8081, đăng nhập quản trị và chọn realm **fic**:
   - **Users → Add user**: nhập username, email, first name, last name rồi lưu.
   - **Credentials → Set password**: đặt mật khẩu; bật Temporary nếu muốn yêu cầu đổi ở lần đăng nhập đầu.
   - **Role mapping → Assign role → Filter by realm roles**: chọn `admin` hoặc `viewer` rồi Assign. `viewer` chỉ xem; `admin` được quản lý dữ liệu và OmniRoute.
