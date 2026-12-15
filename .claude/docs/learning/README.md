# Learning — sổ học AWS qua floci

Mỗi dịch vụ một file: kiến thức cốt lõi, liên hệ dự án, gợi ý theo thang, câu hỏi kiểm tra, tiêu chí chấm và
**nhật ký đánh giá** (Claude ghi sau mỗi lần bạn làm bài / trả lời câu hỏi).
Lộ trình và checklist: `.claude/docs/plan/aws-floci-learning.md`. Quy tắc dạy: `.claude/references/learning-mode.md`
(2a thang gợi ý, 2b giả thuyết trước khi debug).

## Thang điểm (0–10 mỗi dịch vụ)

| Tiêu chí | Trọng số | Đo bằng |
|---|---|---|
| **Hiểu** | 30% | Câu hỏi kiểm tra: đúng = 1, gần đúng = 0.5, chưa đúng / bỏ qua = 0 |
| **Làm** | 30% | Checklist + bài tập đạt đúng tiêu chí "Đạt khi" (có output chứng minh) |
| **Tự lực** | 20% | Mức gợi ý cao nhất đã cần: 0–1 → 10 · 2 → 8 · 3 → 6 · 4 → 4 · 5 (lời giải) → 0 |
| **Debug & giải thích lại** | 20% | Giả thuyết lỗi đưa ra trước (2b) đúng không; tự viết lại 3 câu tóm tắt; làm lại không AI |

| Điểm | Nghĩa là |
|---|---|
| 9–10 | Làm lại **không AI** trong ngày khác, giải thích được cho người khác, tự debug được lỗi chính |
| 7–8 | Làm được với gợi ý ≤ mức 2, hiểu "vì sao", còn hổng 1 điểm nhỏ |
| 5–6 | Làm được nhưng cần gợi ý mức 3–4, trả lời đúng khoảng một nửa câu hỏi |
| 3–4 | Chạy được lệnh nhưng không giải thích được; phần lớn dựa vào gợi ý |
| 0–2 | Chưa làm, hoặc chép lời giải |

## Quy tắc chấm (không nịnh)

- Chấm theo **bằng chứng**: output lệnh, diff, câu trả lời bằng chữ của bạn. Không có bằng chứng = chưa đạt.
- **Không cộng điểm cho cố gắng hay thời gian bỏ ra.** Ghi nhận cố gắng ở phần nhận xét, không ở điểm.
- Chưa làm lại không AI → tối đa **7**. Dùng lời giải (mức 5) cho bài tập → Tự lực bài đó = 0.
- Trả lời đúng nhưng chép lại lời giải thích của AI (không phải lời của bạn) → "gần đúng".
- Mỗi nhận xét nêu **1 điểm làm tốt cụ thể + điểm còn hổng cụ thể + việc làm tiếp**. Không dùng câu khen chung
  ("rất tốt", "xuất sắc") khi không chỉ ra được bằng chứng.
- Sai thì nói sai, kèm lý do và chỗ (file/lệnh/tài liệu) chứng minh. Điểm thấp là thông tin, không phải phán xét.
- Điểm có thể **giảm** khi kiểm lại sau (quên cách làm) — ghi lại để biết cần ôn.

## Bảng điểm tổng

| # | Dịch vụ | File | Hiểu | Làm | Tự lực | Debug | Tổng | Làm lại không AI |
|---|---|---|---|---|---|---|---|---|
| 0 | floci + AWS CLI | [00-floci-cli.md](00-floci-cli.md) | 8.3 | 9 | 8 | 6 | **7** (trần) | chưa |
| 1 | S3 | [01-s3.md](01-s3.md) | – | – | – | – | – | – |
| 2 | IAM | [02-iam.md](02-iam.md) | – | – | – | – | – | – |
| 3 | App → S3 floci | [03-app-s3.md](03-app-s3.md) | – | – | – | – | – | – |
| 4 | Lambda | [04-lambda.md](04-lambda.md) | – | – | – | – | – | – |
| 5 | VPC + SG + EC2 | [05-vpc-ec2.md](05-vpc-ec2.md) | – | – | – | – | – | – |
| 6 | RDS | [06-rds.md](06-rds.md) | – | – | – | – | – | – |
| 7 | ALB (ELB v2) | [07-alb.md](07-alb.md) | – | – | – | – | – | – |
| 8 | API Gateway | [08-api-gateway.md](08-api-gateway.md) | – | – | – | – | – | – |
| 9 | Secrets Manager + SSM | [09-secrets-ssm.md](09-secrets-ssm.md) | – | – | – | – | – | – |
| 10 | SQS / SNS / SES | [10-sqs-sns-ses.md](10-sqs-sns-ses.md) | – | – | – | – | – | – |
| 11 | ECR + ECS + CloudWatch | [11-ecr-ecs-cloudwatch.md](11-ecr-ecs-cloudwatch.md) | – | – | – | – | – | – |
| 12 | CloudFormation | [12-cloudformation.md](12-cloudformation.md) | – | – | – | – | – | – |

## Cách ghi nhật ký (Claude làm sau mỗi lần review)

Trong file dịch vụ, mục **Nhật ký đánh giá**, thêm 1 dòng:
`| <YYYY-MM-DD> | <việc: bài tập / câu hỏi / làm lại> | <mức gợi ý cao nhất> | <đạt / chưa đạt + bằng chứng> | <điểm tiêu chí> | <làm tốt · còn hổng · làm tiếp> |`
rồi cập nhật dòng của dịch vụ đó trong **Bảng điểm tổng** (điểm mới nhất, không lấy trung bình).
Mục **Bạn tự tóm tắt** chỉ bạn viết — Claude không viết thay.
