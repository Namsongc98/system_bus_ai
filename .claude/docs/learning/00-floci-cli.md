# 00 — floci + AWS CLI

Bước 0 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **floci** giả lập API AWS ở `http://localhost:4566` (UI: `http://localhost:4500`). Cài bằng Homebrew
  (`floci 0.2.1`), chạy bằng `floci start` — CLI tự `docker run` container `floci/floci`. Có `docker.sock`
  nên một số dịch vụ (EC2, RDS, Lambda) tạo **container thật**.
- **AWS CLI** gửi request HTTP có ký (SigV4) tới endpoint. Đổi endpoint là đổi "AWS" nào nhận lệnh:
  biến `AWS_ENDPOINT_URL`, tham số `--endpoint-url`, hoặc `endpoint_url` trong profile `~/.aws/config`.
- **Credentials**: floci nhận key bất kỳ (thường `test`/`test`). Account luôn là `000000000000`.
- **Thứ tự ưu tiên cấu hình CLI**: tham số dòng lệnh → biến môi trường → profile trong file. Biết thứ tự này để
  hiểu vì sao một lệnh đi nhầm chỗ.
- **Region**: CLI cần một region (`us-east-1`); floci không quan tâm nhiều, AWS thật thì tài nguyên gắn region.

## Liên hệ dự án

- `eval $(floci env)` đặt `AWS_ENDPOINT_URL` + key giả cho **một** cửa sổ terminal — không lưu vào `~/.zshrc`.
- Biến `FLOCI_*` từng `export` tay (`FLOCI_PERSISTENCE`, `FLOCI_STORAGE_MODE=hybrid`, …) chỉ có tác dụng nếu
  đặt trước `floci start` trong cùng terminal.

## floci khác AWS thật

- Không cần tài khoản, không tính tiền, không có giới hạn quota thật.
- Lệnh quên endpoint sẽ đi ra AWS thật — đây là rủi ro chính của bước này.

## Lỗi hay gặp

- Mở terminal mới, quên `eval $(floci env)` → `Unable to locate credentials` hoặc gọi AWS thật.
- zsh không tách `$E="--endpoint-url http://…"` thành 2 tham số → `Found invalid choice` (gặp 2026-12-07).
  Dùng `AWS_ENDPOINT_URL` hoặc profile thay vì nhét tham số vào biến.

## Gợi ý theo thang (bài tập: profile `floci`)

1. Khái niệm: đọc AWS CLI User Guide, mục "Configuration and credential file settings" và "endpoint_url".
2. Hướng: 2 file khác nhau — `config` (region, endpoint) và `credentials` (key); tên section khác nhau giữa 2 file.
3. Chỗ sai hay gặp: trong `config` section là `[profile floci]`, trong `credentials` là `[floci]`.
4. Ví dụ khác: profile `default` mà `aws configure` tạo ra có đúng cấu trúc 2 file đó.

## Câu hỏi kiểm tra

1. Vì sao `aws s3 ls` không có endpoint lại có thể đi ra AWS thật?
2. Có cả profile `floci` và biến `AWS_ENDPOINT_URL` trỏ chỗ khác — cái nào thắng?
3. `floci stop` rồi `start` lại, bucket đã tạo còn không? Dựa vào cấu hình nào?

## Tiêu chí chấm riêng

- Làm: `aws --profile floci sts get-caller-identity` ở terminal mới, không `eval` → `000000000000`.
- Debug: tự giải thích được 1 lần lệnh đi nhầm endpoint (nếu gặp).

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
