# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp: HN-KS24-CNTT4
Repository: https://github.com/binlinh06/HN-KS24-CNTT4_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 |  |  |  |  |
| 2 |  |  |  |  |

### Pipeline phát hành (release.yml): lỗi đã sửa

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Kiểm tra lại phần 4.1 (Git, `run_nginx.sh`, `run_db.sh`) theo tiêu chí đề bài | Đối chiếu 9 tiêu chí DO-I1 đến DO-I9 trên repo GitHub, xác nhận đạt toàn bộ | Giữ nguyên bài làm 4.1 đã push vì đã thỏa mãn đầy đủ tiêu chí |
| 2 | Viết `app/Dockerfile` multi-stage (4.2.1) | Dùng `gradle:8.10.2-jdk17-alpine` để build `shoplite.jar`, runtime dùng `eclipse-temurin:17-jre-alpine`, tạo user thường `shop`, hỗ trợ `ARG APP_VERSION=dev` | Giữ và chỉnh thêm `-Dorg.gradle.jvmargs="-Xmx512m -XX:MaxMetaspaceSize=256m"` để tránh quá tải RAM khi build trong Docker |
| 3 | Viết `docker-compose.yml` và `.env.example` (4.2.2) | Khai báo 2 dịch vụ `db` (`postgres:16-alpine`) và `app` (`build: ./app`), ánh xạ 4 biến `.env` (`DB_NAME`, `DB_USER`, `DB_PASSWORD`, `WEB_PORT`), volume `pgdata`, network `shoplite-net`, `restart: unless-stopped`, healthcheck `db` | Giữ nguyên vì đáp ứng đúng yêu cầu không ghi cứng mật khẩu, lưu dữ liệu bền vững và tự khởi động lại khi lỗi |
| 4 | Viết `.github/workflows/ci.yml` (4.2.3) | Trigger `push`/`pull_request` vào `main`, cài JDK 17 (`actions/setup-java@v4`), cache Gradle (`gradle/actions/setup-gradle@v4`), chạy `./gradlew test`, `./gradlew bootJar` và upload artifact `shoplite-jar` | Giữ nguyên vì khớp chính xác cấu trúc `app/` và yêu cầu tiêu chí DO-F8 đến DO-F10 |
