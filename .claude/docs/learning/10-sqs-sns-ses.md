# 10 — SQS / SNS / SES (so với Kafka, `spring.mail`)

Bước 10 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **SQS** (queue): consumer nhận message → message **ẩn** trong *visibility timeout* → xử lý xong phải
  **delete**; không delete → hiện lại. Giao **ít nhất một lần** (standard) → consumer phải idempotent.
  FIFO queue: đúng thứ tự + chống trùng trong 5 phút.
- **DLQ**: sau `maxReceiveCount` lần nhận không xoá, message chuyển sang DLQ để xem lỗi thay vì retry mãi.
- **SNS** (pub/sub): 1 topic → nhiều subscriber (SQS, Lambda, email, HTTP); fan-out.
- **Kafka** (log): message được **giữ lại** theo thời gian; nhiều consumer group đọc độc lập; đọc lại (replay)
  từ offset cũ; thứ tự theo partition.
- **SES**: gửi email qua API/SMTP; phải xác minh danh tính người gửi; sandbox chỉ gửi tới địa chỉ đã xác minh.

## Liên hệ dự án

- Kafka topic `order-events`: booking publish `BookingEvent`, manage-revenue consume; consumer idempotent
  (unique key + bắt `DataIntegrityViolationException`); publish sau commit (`plan-task` §3).
- 3 broker, `KAFKA_DEFAULT_REPLICATION_FACTOR=3`, `MIN_INSYNC_REPLICAS=2` (`kafka/docker-compose.prod.yml`).
- Email: `spring.mail.*` trong `application.properties` của cả 2 service (SMTP).

## floci khác AWS thật

- API `sqs`, `sns`, `email` (SES), `kafka` (MSK) trả lời; email SES không gửi ra ngoài — xem floci lưu ở đâu.

## Lỗi hay gặp

- Quên `delete-message` → message xử lý lặp lại.
- Visibility timeout ngắn hơn thời gian xử lý → 2 consumer xử lý cùng message.
- Nghĩ SQS giữ message để đọc lại như Kafka (SQS xoá sau khi delete; giữ tối đa 14 ngày nếu không ai xoá).

## Gợi ý theo thang (bài tập: SQS + DLQ, message vào DLQ sau 3 lần)

1. Khái niệm: SQS Developer Guide, "Using dead-letter queues" và "Visibility timeout".
2. Hướng: tạo DLQ trước, lấy ARN, rồi tạo queue chính với thuộc tính `RedrivePolicy`.
3. Chỗ sai hay gặp: `RedrivePolicy` là **chuỗi JSON** nằm trong JSON thuộc tính (phải escape).
4. Ví dụ khác: `aws sqs set-queue-attributes help` có mẫu `RedrivePolicy`.

## Câu hỏi kiểm tra

1. Vì sao dự án chọn Kafka cho `order-events` — SQS thiếu gì?
2. Consumer idempotent vẫn cần với SQS không? Vì sao?
3. DLQ giải quyết vấn đề gì mà retry vô hạn không giải quyết?

## Tiêu chí chấm riêng

- Làm: `get-queue-attributes` của DLQ có `ApproximateNumberOfMessages=1` sau đúng 3 lần nhận không xoá.
- Hiểu: so sánh queue / pub-sub / log bằng 1 ví dụ của dự án.

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
