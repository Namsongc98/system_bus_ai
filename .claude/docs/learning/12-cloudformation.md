# 12 — CloudFormation (Infrastructure as Code)

Bước 12 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **Template** (YAML/JSON): `Parameters` (đầu vào), `Resources` (tài nguyên, bắt buộc), `Outputs` (giá trị trả ra),
  hàm nội tại `!Ref`, `!GetAtt`, `!Sub`.
- **Stack**: một lần triển khai template; CloudFormation tự sắp thứ tự theo phụ thuộc giữa tài nguyên.
  Lỗi giữa chừng → **rollback** về trạng thái trước.
- **Change set**: xem trước thêm/sửa/**thay thế** tài nguyên nào trước khi áp — một số thay đổi thuộc tính
  buộc xoá-tạo lại (mất dữ liệu nếu là DB/bucket).
- `DeletionPolicy: Retain` / `Snapshot` để giữ dữ liệu khi xoá stack.
- So sánh: Terraform (đa cloud, state file riêng), CDK (viết bằng code → sinh CloudFormation).

## Liên hệ dự án

- Bước 1–11 chạy tay từng lệnh CLI ↔ template gom lại, chạy lại được, review được qua PR.
- Dự án hiện tại cũng là "hạ tầng dạng code": `Infrastructure/*/docker-compose*.yml`, `kong.yml`,
  `ci-cd.yml` — CloudFormation là cùng ý tưởng cho tài nguyên cloud.

## floci khác AWS thật

- API `cloudformation` trả lời; mức hỗ trợ từng loại resource có thể khác — tài nguyên không hỗ trợ sẽ báo lỗi
  khi `create-stack`, ghi lại loại nào.

## Lỗi hay gặp

- Đặt tên cứng (`BucketName`) → không tạo được 2 stack song song; đổi tên → thay thế (xoá bucket cũ).
- Quên `DeletionPolicy` cho dữ liệu → `delete-stack` xoá luôn.
- Sửa tay tài nguyên ngoài stack → **drift**, lần update sau lỗi khó hiểu.

## Gợi ý theo thang (bài tập: template S3 + IAM của bước 1–2)

1. Khái niệm: CloudFormation User Guide, "Template anatomy"; resource reference `AWS::S3::Bucket`, `AWS::IAM::ManagedPolicy`.
2. Hướng: 2 resource; policy tham chiếu ARN bucket bằng hàm nội tại thay vì gõ tay.
3. Chỗ sai hay gặp: ARN object cần `!Sub '${Bucket.Arn}/*'`, không phải `!Ref` (Ref của bucket trả về tên).
4. Ví dụ khác: `avatar-policy.json` bạn viết ở bước 2 là phần `PolicyDocument`.

## Câu hỏi kiểm tra

1. Vì sao IaC tốt hơn chạy tay khi có VM1 + môi trường thử?
2. Change set giúp tránh lỗi gì?
3. Tài nguyên nào không nên để CloudFormation xoá? Bạn bảo vệ bằng gì?

## Tiêu chí chấm riêng

- Làm: `create-stack` → `CREATE_COMPLETE`; `delete-stack` dọn sạch; có Outputs ARN bucket.
- Hiểu: giải thích `!Ref` vs `!GetAtt` bằng ví dụ trong template của bạn.

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
