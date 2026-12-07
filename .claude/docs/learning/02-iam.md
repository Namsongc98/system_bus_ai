# 02 — IAM (thay policy MinIO)

Bước 2 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **User** (người/ứng dụng có access key lâu dài) · **Group** (gom user) · **Role** (danh tính tạm, ai đó
  *assume* để nhận key ngắn hạn) · **Policy** (JSON quyền).
- Policy statement: `Effect` (`Allow`/`Deny`), `Action` (`s3:GetObject`), `Resource` (ARN), tuỳ chọn `Condition`.
  Mặc định **từ chối**; `Deny` tường minh thắng mọi `Allow`.
- **Trust policy** của role: ai được assume role (vd `lambda.amazonaws.com`, `ec2.amazonaws.com`).
  Khác **permission policy**: role được làm gì.
- **ARN** S3: bucket `arn:aws:s3:::user-avatars`; object `arn:aws:s3:::user-avatars/*`. `ListBucket` áp lên
  bucket, `Get/Put/DeleteObject` áp lên object.
- **Quyền tối thiểu**: chỉ cấp đúng action + đúng resource cần dùng.

## Liên hệ dự án

- `Infrastructure/minio/init.sh`: user app chỉ có policy `app-<bucket>` (List/Get/Put/Delete trên đúng bucket),
  đã gỡ `readwrite` cũ — cùng ý tưởng quyền tối thiểu.
- Root key MinIO tách khỏi key app (`.env.minio` vs `.env`, B38 c) ↔ AWS: root account không dùng cho app.
- Trên EC2 thật: app nên dùng **instance role**, không cần `MINIO_ACCESS_KEY`/`MINIO_SECRET_KEY`.

## floci khác AWS thật

- Thử 2026-12-07: Lambda nhận role giả `arn:aws:iam::000000000000:role/lambda-role` dù role chưa tồn tại →
  floci **có thể không ép IAM**. Bạn cần tự kiểm: dùng key user bị giới hạn thử việc bị cấm.

## Lỗi hay gặp

- Chỉ ghi `arn:aws:s3:::user-avatars/*` → `ListBucket` bị từ chối (sai loại resource).
- Nhầm trust policy với permission policy khi tạo role.
- `Resource: "*"` cho nhanh rồi quên thu hẹp.

## Gợi ý theo thang (bài tập: `avatar-policy.json`)

1. Khái niệm: IAM User Guide, "IAM JSON policy elements reference" và ví dụ "Allow read/write access to objects in an S3 bucket".
2. Hướng: 2 statement — một cho bucket, một cho object trong bucket.
3. Chỗ sai hay gặp: ARN của statement `ListBucket` không có `/*`.
4. Ví dụ khác: đọc `Infrastructure/minio/init.sh` — policy MinIO dùng đúng cú pháp IAM.

## Câu hỏi kiểm tra

1. User + access key khác role thế nào? App trên EC2 nên dùng cái nào, vì sao?
2. Policy để `Resource: "*"` gây rủi ro gì cho dự án?
3. floci có ép quyền IAM không — bạn kiểm bằng lệnh nào, kết quả ra sao?

## Tiêu chí chấm riêng

- Làm: `get-policy-version` có đúng 2 statement; có kết quả kiểm floci (chặn hay không chặn) kèm lệnh.
- Hiểu: giải thích ARN bucket vs ARN object không nhìn tài liệu.

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
