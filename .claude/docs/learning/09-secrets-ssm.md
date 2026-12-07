# 09 — Secrets Manager + SSM Parameter Store (thay `.env`)

Bước 9 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **Secrets Manager**: lưu secret (thường JSON), mã hoá bằng KMS, có **rotation** tự động, tính phí theo secret.
- **SSM Parameter Store**: lưu config dạng cây (`/system-bus/prod/kafka/bootstrap`); `String` cho config,
  `SecureString` (KMS) cho bí mật; tier standard miễn phí, không có rotation sẵn.
- Quyền đọc secret cấp qua IAM (role của EC2/ECS) → không còn file secret trên đĩa.
- App đọc: lúc khởi động (Spring Cloud AWS `spring.config.import=aws-secretsmanager:…` / `aws-parameterstore:…`)
  hoặc script đổ ra biến môi trường trước khi chạy.

## Liên hệ dự án

- Hiện tại: `ticket-system/.env` (`chmod 600`, tạo tay trên VM) + `.env.minio` (root key MinIO riêng).
- Tên biến (chỉ tên): `.claude/references/backend/environment-variable-names.md`.
- B38 c: `booking-service` không nhận key MinIO → tách secret theo service là cùng nguyên tắc.
- Quy tắc dự án: Claude **không đọc `.env*`**, không in giá trị secret — bài tập chỉ dùng giá trị giả.

## floci khác AWS thật

- API `secretsmanager`, `ssm`, `kms` trả lời; rotation và KMS có thể chỉ là giả lập — kiểm nếu cần.

## Lỗi hay gặp

- In giá trị secret ra log/terminal khi "kiểm thử" (in tên, không in giá trị).
- Một secret chung cho cả 2 service → service nào cũng đọc được mọi thứ.
- Đọc secret mỗi request (chậm, tốn tiền) thay vì lúc khởi động + cache.

## Gợi ý theo thang (bài tập: đặt tên + cấu trúc JSON secret cho 2 service, giá trị giả)

1. Khái niệm: Secrets Manager User Guide, "Create an AWS Secrets Manager secret"; mục đặt tên theo đường dẫn.
2. Hướng: mỗi service một secret, khoá JSON = tên biến môi trường mà service đó cần.
3. Chỗ sai hay gặp: đưa key MinIO vào secret của booking (ngược B38 c).
4. Ví dụ khác: phần `environment:` của từng service trong `app/docker-compose.yml` cho biết service nào cần biến nào.

## Câu hỏi kiểm tra

1. Secrets Manager hơn `.env` ở điểm nào khi có 2 VM / CI?
2. Khi nào dùng SSM Parameter Store thay vì Secrets Manager?
3. App chỉ đọc secret lúc khởi động — xoay secret DB thì cần làm gì?

## Tiêu chí chấm riêng

- Làm: khoá JSON khớp `environment-variable-names.md`; không có giá trị thật nào trong lệnh/file.
- Hiểu: giải thích vì sao tách theo service bằng ví dụ booking/MinIO.

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
