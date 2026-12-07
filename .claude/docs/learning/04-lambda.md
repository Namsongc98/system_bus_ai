# 04 — Lambda + S3 event

Bước 4 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **Lambda**: chạy hàm theo sự kiện, không quản server; tính tiền theo số lần gọi × thời gian × RAM.
- **Handler** `file.function(event, context)`; `event` là JSON từ nguồn kích hoạt, `context` có tên hàm,
  thời gian còn lại.
- **Cold start**: lần gọi đầu (hoặc sau khi rảnh) phải khởi tạo môi trường; **warm**: dùng lại môi trường cũ.
  Java cold start chậm hơn Python/Node (JVM + jar lớn); SnapStart giảm phần này.
- **Hai lớp quyền**: *execution role* (Lambda được gọi S3, ghi log…) và *resource-based policy*
  (`add-permission`: ai được gọi Lambda, vd `s3.amazonaws.com` từ bucket nào).
- **S3 event notification**: `s3:ObjectCreated:*` + filter prefix/suffix → `Records[].s3.bucket.name`,
  `Records[].s3.object.key` (key được URL-encode).
- Log `print`/stdout → CloudWatch Logs group `/aws/lambda/<tên>`.

## Liên hệ dự án

- Ứng viên dùng Lambda: resize avatar khi upload vào `user-avatars`; gửi email xác nhận vé từ queue; báo cáo
  doanh thu theo lịch; huỷ vé `PENDING` quá hạn.

## floci đã kiểm (2026-12-07)

- Python 3.12 chạy thật trong container `public.ecr.aws/lambda/python:3.12`; lần đầu ~14s, lần sau ~0s.
- S3 → Lambda trigger chạy: event `ObjectCreated:Put probe-bucket avatars/7.png`; log có trong CloudWatch.
- Role giả vẫn được nhận (xem [02-iam.md](02-iam.md)).

## Lỗi hay gặp

- Lambda ghi output vào **cùng prefix** nó lắng nghe → vòng lặp gọi vô hạn (tốn tiền trên AWS thật).
- Thiếu `add-permission` → S3 không gọi được Lambda (AWS thật báo lỗi khi đặt notification).
- Đọc key không `unquote` → key có dấu cách/Unicode bị sai.
- Handler sai tên (`handler.main` vs `handler.handler`) → `Runtime.HandlerNotFound`.

## Gợi ý theo thang (bài tập: S3 trigger Lambda)

1. Khái niệm: Lambda Developer Guide, "Using an Amazon S3 trigger to invoke a Lambda function".
2. Hướng: 3 việc theo thứ tự — tạo hàm, cho S3 quyền gọi hàm, gắn notification vào bucket.
3. Chỗ sai hay gặp: `--source-arn` của `add-permission` là ARN **bucket**, không phải ARN hàm.
4. Ví dụ khác: `aws s3api put-bucket-notification-configuration help` có mẫu `LambdaFunctionConfigurations`.

## Câu hỏi kiểm tra

1. Lambda ghi thumbnail vào cùng prefix nó lắng nghe → chuyện gì xảy ra, chặn thế nào?
2. Execution role và `add-permission` khác nhau thế nào?
3. Vì sao Lambda Java cold start chậm hơn Python? Khi nào đáng dùng Java cho dự án này?

## Tiêu chí chấm riêng

- Làm: log có đúng key ảnh bạn upload; đã dọn hàm + log group.
- Debug: nếu trigger không chạy, đưa giả thuyết (2b) trước khi hỏi.

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
