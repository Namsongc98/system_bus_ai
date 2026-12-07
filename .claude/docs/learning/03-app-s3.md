# 03 — Cho app dùng S3 trên floci (không sửa Java)

Bước 3 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **Cấu hình bên ngoài code** (12-factor): Spring đọc `${MINIO_URL:http://localhost:9010}` — có biến môi trường
  thì dùng biến, không thì dùng mặc định sau dấu `:`.
- **Đổi nhà cung cấp bằng endpoint**: SDK S3 chỉ biết "gửi request S3 tới URL này". MinIO, floci, S3 thật đều
  nói cùng API → đổi URL là đổi nơi lưu.
- **Credentials provider** của SDK: key tĩnh (`StaticCredentialsProvider`), ẩn danh, hoặc chuỗi mặc định
  (biến môi trường → profile → instance role). Trên AWS thật dùng chuỗi mặc định + instance role.

## Liên hệ dự án

- `manage-revenue-ticket/src/main/resources/application.properties:65-68`: `minio.url`, `minio.access-key`
  (`${MINIO_ACCESS_KEY…}`), `minio.secret-key` (`${MINIO_SECRET_KEY…}`), `minio.bucket`.
- `config/S3StorageConfig.java:56-63`: key trống → ẩn danh, có key → key tĩnh.
- `service/AvatarService.java`: upload/đọc avatar; kiểm content-type là ảnh.
- Chỉ `manage-revenue-ticket` có key MinIO; `booking-service` bị ghi đè rỗng (`app/docker-compose.yml`, B38 c).

## floci khác AWS thật

- floci nhận key bất kỳ → app chạy được với key sai; AWS thật sẽ `403 SignatureDoesNotMatch`/`InvalidAccessKeyId`.

## Lỗi hay gặp

- Quên tạo bucket trước → lỗi `NoSuchBucket` lúc upload (không phải lúc khởi động — tự kiểm).
- Chạy app từ IDE không nạp biến môi trường của terminal → vẫn trỏ MinIO 9010.
- Dán secret thật vào chat để hỏi lỗi — **không làm**; chỉ gửi tên biến và log lỗi.

## Gợi ý theo thang (bài tập: lệnh chạy app trỏ floci + kiểm object)

1. Khái niệm: Spring Boot "Externalized Configuration" (thứ tự ưu tiên biến môi trường vs `application.properties`).
2. Hướng: đặt 3–4 biến MinIO trước lệnh `mvn … spring-boot:run` trong terminal riêng; secret khác bạn tự nạp như mọi khi.
3. Chỗ sai hay gặp: tên biến phải đúng như trong `${…}` của `application.properties`, không phải tên property.
4. Ví dụ khác: `app/docker-compose.yml` truyền chính các biến này cho container.

## Câu hỏi kiểm tra

1. Vì sao đổi MinIO → S3 không cần sửa code? Dòng nào trong code làm được việc đó?
2. Lên AWS thật cần bỏ/đổi dòng nào trong `S3StorageConfig`, và vì sao không cần key nữa?
3. Bucket chưa tồn tại: app lỗi lúc khởi động hay lúc upload? Bạn kiểm bằng cách nào?

## Tiêu chí chấm riêng

- Làm: upload qua API → `aws s3 ls s3://user-avatars --recursive` thấy key; đọc lại được ảnh.
- Debug: chỉ ra dòng code đặt key object; tắt floci giữa chừng và đọc đúng log lỗi.

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
