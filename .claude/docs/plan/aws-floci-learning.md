# Lộ trình học AWS qua floci — checklist + learning mode

> Nhánh: `develop_aws` (root repo). Tạo 2026-12-07. Thay cho kế hoạch Oracle Cloud đã bỏ trên nhánh này.
> Mục tiêu: hiểu các dịch vụ AWS mà System_bus sẽ cần khi deploy (Phase 6, `plan-create-produc-cicd.md`)
> bằng cách làm thật trên **floci** — giả lập AWS chạy local (`localhost:4566`, UI `localhost:4500`),
> không cần tài khoản, không tốn tiền.
> Đây là kế hoạch **học**, không phải task của `screen-feature-plan.md`: không đổi compose prod, không đổi
> `ci-cd.yml`, không có lead review. Cách làm mỗi bước theo `.claude/references/learning-mode.md`.

## Cách dùng file này

1. Làm từng bước theo thứ tự (bước sau dùng kết quả bước trước). Trong mỗi bước:
   **Giải thích** (AI nói trước 3–5 dòng) → **Checklist** (bạn làm, tick `[x]`) → **Bài tập** (bạn tự làm,
   AI review) → **Bài học** (ghi lại sau khi xong) → **Câu hỏi kiểm tra** (AI hỏi, chấm).
2. Bắt đầu một bước: nói với Claude "bắt đầu bước <n> aws floci". Claude giải thích, đưa gợi ý, **dừng chờ**
   bạn làm; không làm thay trừ khi bạn nói "bạn làm đi".
3. Xong bước: gửi output (không dán key), Claude review → điền `Bài học` + kết quả câu hỏi → tick dòng
   trong bảng tiến độ.
   Kiến thức, gợi ý theo thang, tiêu chí chấm và **nhật ký điểm** của từng dịch vụ: `.claude/docs/learning/`
   (`README.md` = thang điểm + bảng điểm tổng; `00-…12-…md` = 1 file / bước).
4. "chế độ nhanh" cho 1 bước: Claude làm mẫu, bỏ bài tập và câu hỏi, vẫn giữ giải thích + bài học.

## Quy tắc an toàn (mọi bước)

- Chỉ dùng key giả của floci (`eval $(floci env)` hoặc `AWS_ACCESS_KEY_ID=test`). **Không** dùng key AWS thật,
  không ghi key vào file trong repo, không đọc/sửa `.env*`.
- Kiểm `aws configure list` / `echo $AWS_ENDPOINT_URL` trước khi chạy lệnh tạo tài nguyên — quên endpoint =
  lệnh đi tới AWS thật (thường lỗi credentials, nhưng đừng dựa vào đó).
- RAM: Docker Desktop ~7.65GB. EC2, RDS, Lambda trên floci là **container thật** → tắt stack dev
  (`Infrastructure/*`) khi làm bước 5–8, xoá tài nguyên khi xong bước.
- Cổng: stack dev đã dùng 3306, 7001–7006, 8000, 8081–8082, 9000, 9010, 9092–9094. Khi tạo RDS/EC2 đặt cổng
  khác (vd RDS `--port 3307`) — RDS thử ngày 2026-12-07 tự nhận cổng `7001`, trùng Redis.
- Script/template viết ra để học: đặt ở `ticket-system/Infrastructure/aws-floci/` trên nhánh riêng của repo
  `ticket-system` (**chưa tạo — user quyết**, xem "Còn mở"); không trộn vào `docker-compose*.yml`.

## Floci đã kiểm gì (2026-12-07, floci 0.2.1, 100 dịch vụ bật)

| Mức | Dịch vụ |
|---|---|
| Chạy thật (container qua `docker.sock`) | EC2 (`amazonlinux:2`), RDS MySQL (`mysql:8.0.36`), Lambda (`public.ecr.aws/lambda/python:3.12`), S3 → Lambda trigger, CloudWatch Logs |
| API trả lời, **chưa kiểm luồng thật** | VPC/subnet/SG, ELB v2, API Gateway v1/v2, Route 53, ACM, CloudFront, EFS, ECR, ECS, Auto Scaling, CloudFormation, IAM, STS, Secrets Manager, SSM, SQS, SNS, SES, DynamoDB, ElastiCache, MSK |
| Thiếu | vài lệnh lẻ, vd `rds describe-db-engine-versions` → `UnsupportedOperation` |

Giới hạn đã biết: networking chỉ là bản ghi (container vẫn ở mạng `bridge` Docker `172.17.x`) → SG/subnet có thể
**không chặn thật**; IAM có thể **không ép quyền** (role giả vẫn được nhận). Các bước có mục "Kiểm floci" để
bạn tự xác nhận — biết chỗ giả lập khác AWS thật cũng là bài học.

## Bảng tiến độ

| Bước | Dịch vụ | Thay cho (dự án) | Trạng thái |
|---|---|---|---|
| 0 | floci + AWS CLI | — | [x] 2026-12-15 (7/10, chưa làm lại không AI) |
| 1 | S3 | MinIO `Infrastructure/minio/` | [ ] |
| 2 | IAM | policy `app-user-avatars` của MinIO | [ ] |
| 3 | App → S3 floci | `minio.url` của `manage-revenue-ticket` | [ ] |
| 4 | Lambda + S3 event | (mới) xử lý ảnh avatar | [ ] |
| 5 | VPC + Security Group + EC2 | VM1, firewall | [ ] |
| 6 | RDS MySQL | `Infrastructure/mysql/` | [ ] |
| 7 | ALB (ELB v2) | `tls/` nginx + healthcheck | [ ] |
| 8 | API Gateway | Kong `Infrastructure/kong/` | [ ] |
| 9 | Secrets Manager + SSM | `ticket-system/.env` | [ ] |
| 10 | SQS / SNS / SES | Kafka `order-events`, `spring.mail` | [ ] |
| 11 | ECR + ECS + CloudWatch | GHCR, `deploy-vm1`, log json-file | [ ] |
| 12 | CloudFormation (IaC) | toàn bộ bước 1–11 | [ ] |

---

## Bước 0 — Chuẩn bị floci + AWS CLI

**Giải thích (AI nói trước):** floci là gì, khác LocalStack/AWS thật ở đâu; `AWS_ENDPOINT_URL` làm CLI và SDK đi
tới floci thay vì AWS; account `000000000000`, region `us-east-1`.

**Checklist**
- [ ] `floci status` → healthy; mở `http://localhost:4500` thấy UI.
- [ ] `aws --version` ≥ 2.x (máy đang có 2.36).
- [ ] `eval $(floci env)` rồi `aws sts get-caller-identity` → account `000000000000`.
- [ ] Tạo profile riêng cho floci trong `~/.aws/config` (`[profile floci]`, `endpoint_url = http://localhost:4566`,
      `region = us-east-1`) để không phải `eval` mỗi lần: `aws --profile floci sts get-caller-identity`.
- [ ] `floci snapshot --help`: biết cách lưu/khôi phục trạng thái trước khi thử nghiệm phá.

**Bài tập (bạn làm):** viết profile `floci` trong `~/.aws/config` + `~/.aws/credentials` (key `test`).
Đạt khi: mở terminal mới, không `eval`, `aws --profile floci s3 ls` chạy không lỗi.

**Bài học**
- Thứ tự ưu tiên: dòng lệnh > biến môi trường > file trong `~/.aws/`. Biến còn sót từ `eval` đã che lỗi
  `http//localhost:4566` trong profile: lệnh chạy được chưa có nghĩa là cấu hình đúng.
- `aws configure list --profile floci` cho biết key và region lấy từ đâu; không cần in key ra.
- Container floci hiện không đặt `FLOCI_STORAGE_MODE` → mặc định `memory`, dữ liệu mất khi container dừng.

**Câu hỏi kiểm tra**
1. Vì sao lệnh `aws s3 ls` không có endpoint lại có thể đi ra AWS thật?
2. Profile và biến `AWS_ENDPOINT_URL` — cái nào thắng nếu có cả hai?
3. Nếu `floci stop` rồi `start` lại, bucket đã tạo còn không? Dựa vào cấu hình nào?

---

## Bước 1 — S3 (thay MinIO)

**Giải thích:** bucket, object, key (không có thư mục thật), region, path-style vs virtual-host, presigned URL.
Vì sao MinIO thay được S3: cùng API — app đã dùng AWS SDK v2
(`manage-revenue-ticket/.../config/S3StorageConfig.java:40-42`: `endpointOverride`, `forcePathStyle`).

**Checklist**
- [ ] `aws s3 mb s3://user-avatars`; `aws s3 ls`.
- [ ] Upload / list / download / xoá 1 ảnh (`cp`, `ls --recursive`, `rm`).
- [ ] `aws s3 presign … --expires-in 300`, mở trên trình duyệt; chờ hết hạn, mở lại → lỗi.
- [ ] `aws s3api put-bucket-versioning` → upload đè 2 lần → `list-object-versions` thấy 2 bản.
- [ ] Lifecycle rule xoá object sau N ngày (`put-bucket-lifecycle-configuration`) — chuẩn bị cho backup MySQL (H8).
- [ ] Kiểm floci: bucket hiện trong UI 4500.

**Bài tập:** viết `lifecycle.json` cho bucket `db-backups`: xoá object prefix `mysql/` sau 14 ngày.
Đạt khi: `aws s3api get-bucket-lifecycle-configuration --bucket db-backups` trả đúng rule.

**Bài học:** —

**Câu hỏi kiểm tra**
1. Vì sao app cần `forcePathStyle(true)` với MinIO/floci mà AWS thật thì không bắt buộc?
2. Presigned URL chứa những tham số nào? Ai ký, bằng key nào?
3. Nếu bật versioning rồi `aws s3 rm`, file có mất thật không?

---

## Bước 2 — IAM (thay policy MinIO)

**Giải thích:** user / group / role / policy; policy JSON (`Effect`, `Action`, `Resource`); nguyên tắc quyền
tối thiểu. So với MinIO: policy `app-user-avatars` (List/Get/Put/Delete chỉ trên 1 bucket, `minio/init.sh`).

**Checklist**
- [ ] `aws iam create-user --user-name app-avatar`; `create-access-key`.
- [ ] Viết policy chỉ cho `s3:ListBucket` trên `arn:aws:s3:::user-avatars` và `s3:GetObject/PutObject/DeleteObject`
      trên `arn:aws:s3:::user-avatars/*`; `create-policy` + `attach-user-policy`.
- [ ] Tạo role `lambda-avatar-role` có trust policy cho `lambda.amazonaws.com` (dùng ở bước 4).
- [ ] Kiểm floci: dùng key của `app-avatar` tạo bucket khác → AWS thật sẽ `AccessDenied`; floci có chặn không? Ghi kết quả.

**Bài tập:** tự viết `avatar-policy.json` (so với `Infrastructure/minio/init.sh`).
Đạt khi: `aws iam get-policy-version` trả đúng 2 statement; giải thích vì sao `ListBucket` cần ARN bucket còn
`GetObject` cần ARN `bucket/*`.

**Bài học:** —

**Câu hỏi kiểm tra**
1. Khác nhau giữa user + access key và role? App chạy trên EC2 nên dùng cái nào, vì sao?
2. Nếu policy để `Resource: "*"`, rủi ro gì với dự án?
3. Floci có ép quyền IAM không — bạn kiểm thế nào?

---

## Bước 3 — Cho app dùng S3 trên floci (không sửa Java)

**Giải thích:** cấu hình qua biến môi trường: `minio.url=${MINIO_URL:…}`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`,
`MINIO_BUCKET` (`manage-revenue-ticket/src/main/resources/application.properties:65-68`). Đổi URL sang
`http://localhost:4566` là đổi "nhà cung cấp S3". Trên AWS thật: bỏ `endpointOverride`, dùng role thay key.

**Checklist**
- [ ] Bucket `user-avatars` có sẵn (bước 1); key của `app-avatar` (bước 2) hoặc `test`.
- [ ] Từ **terminal riêng** (secret do bạn tự đặt, Claude không đọc): chạy `manage-revenue-ticket` với
      `MINIO_URL=http://localhost:4566` + key floci.
- [ ] Upload avatar qua API (`/api/profile/avatar`, có JWT) → `aws s3 ls s3://user-avatars --recursive` thấy object.
- [ ] Đọc avatar qua API → ảnh trả về đúng.
- [ ] Tắt floci giữa chừng → app báo lỗi thế nào (log `AvatarService`)?

**Bài tập:** viết lệnh chạy app trỏ floci (chỉ phần biến MinIO, không dán secret khác) + lệnh kiểm object.
Đạt khi: object có key đúng định dạng app đặt; bạn chỉ ra được dòng code tạo key đó.

**Bài học:** —

**Câu hỏi kiểm tra**
1. Vì sao đổi MinIO → S3 không cần sửa code? Điều kiện nào trong code làm được việc đó?
2. Lên AWS thật cần bỏ/đổi dòng nào trong `S3StorageConfig`?
3. Nếu bucket chưa tồn tại, app lỗi ở lúc khởi động hay lúc upload?

---

## Bước 4 — Lambda + S3 event (xử lý ảnh avatar)

**Giải thích:** serverless, cold start vs warm (thử 2026-12-07: lần đầu ~14s, sau ~0s), handler, event S3
(`Records[].s3.object.key`), quyền 2 chiều: role của Lambda (Lambda được làm gì) + resource policy
`add-permission` (ai được gọi Lambda).

**Checklist**
- [ ] Viết `handler.py` in bucket + key; `zip`; `create-function --runtime python3.12 --role <role bước 2>`.
- [ ] `invoke` với payload tay → `StatusCode 200`.
- [ ] `add-permission` cho `s3.amazonaws.com`; `put-bucket-notification-configuration` event `s3:ObjectCreated:*`, prefix `avatars/`.
- [ ] Upload ảnh → `aws logs tail /aws/lambda/<tên>` thấy key.
- [ ] (Nâng cao) Lambda tạo thumbnail 128px ghi vào `thumbs/` — tránh vòng lặp: filter prefix, không ghi lại vào `avatars/`.
- [ ] Dọn: `delete-function`, xoá log group.

**Bài tập:** phần S3 trigger (3 dòng checklist giữa). Đạt khi: log có đúng key ảnh bạn upload; giải thích vì sao
thiếu `add-permission` thì S3 không gọi được Lambda.

**Bài học:** —

**Câu hỏi kiểm tra**
1. Nếu Lambda ghi thumbnail vào cùng prefix mà nó lắng nghe, chuyện gì xảy ra?
2. Role của Lambda và `add-permission` khác nhau thế nào?
3. Vì sao Lambda Java cold start chậm hơn Python? Khi nào đáng dùng Java cho dự án này?

---

## Bước 5 — VPC + Security Group + EC2 (thay VM1)

**Giải thích:** VPC, subnet public/private, Internet Gateway, route table, NAT; Security Group (stateful, chỉ
allow) vs NACL; AMI, instance type, key pair, user data. So với dự án: `DEPLOYMENT.md` mục 0 (VM1, mở 22/80/443),
mọi cổng nội bộ bind `127.0.0.1` ở `*/docker-compose.prod.yml`.

**Checklist**
- [ ] Tạo VPC `10.0.0.0/16`, subnet public `10.0.1.0/24`, private `10.0.2.0/24`, IGW + route table cho public.
- [ ] SG `sg-web`: in 80/443 từ `0.0.0.0/0`, 22 từ IP của bạn; SG `sg-app`: 8081–8082 chỉ từ `sg-web`.
- [ ] `create-key-pair`; `run-instances` vào subnet public với `sg-web` + user data cài Docker (thử).
- [ ] `describe-instances` thấy IP; `docker ps` thấy container `floci-ec2-…`.
- [ ] Kiểm floci: SG có chặn cổng thật không (thử `curl`/`nc` từ container khác tới cổng không mở)? Ghi kết quả.
- [ ] Dọn: `terminate-instances`, xoá SG, subnet, VPC.

**Bài tập:** viết 2 lệnh `authorize-security-group-ingress` cho `sg-app` nhận 8081–8082 **chỉ** từ `sg-web`
(tham chiếu group, không dùng CIDR). Đạt khi: `describe-security-groups` thấy `UserIdGroupPairs` trỏ `sg-web`.

**Bài học:** —

**Câu hỏi kiểm tra**
1. Vì sao để MySQL/Redis/Kafka ở subnet private? Cổng nào của dự án được phép ra Internet?
2. SG "stateful" nghĩa là gì — có cần rule outbound cho response không?
3. Nếu floci không chặn cổng theo SG, bài học nào ở bước này vẫn đúng trên AWS thật, cái nào chưa kiểm được?

---

## Bước 6 — RDS MySQL (thay `Infrastructure/mysql/`)

**Giải thích:** managed DB: ai lo backup, patch, failover; DB subnet group, parameter group, endpoint; so với
container MySQL tự quản (volume `system-bus_mysql-data`, `mysqldump` của 6.4). Flyway của
`manage-revenue-ticket` là nơi duy nhất tạo schema (`ddl-auto=validate` ở booking).

**Checklist**
- [ ] `create-db-instance --engine mysql --port 3307 --db-instance-class db.t3.micro` (mật khẩu thử, **không** dùng mật khẩu thật).
- [ ] Chờ `available`; lấy endpoint; `mysql -h 127.0.0.1 -P <port>` (kiểm cổng thật floci publish).
- [ ] Chạy `manage-revenue-ticket` trỏ DB này (terminal riêng) → Flyway chạy V1… → bảng có đủ.
- [ ] `create-db-snapshot`; xoá 1 bảng thử; khôi phục từ snapshot (kiểm floci có hỗ trợ không).
- [ ] Dọn: `delete-db-instance --skip-final-snapshot`.

**Bài tập:** viết lệnh `create-db-instance` đầy đủ + lệnh kiểm `describe-db-instances` lấy endpoint/port bằng `--query`.
Đạt khi: Flyway log "Successfully applied N migrations" trên DB floci.

**Bài học:** —

**Câu hỏi kiểm tra**
1. RDS so với MySQL container: bạn đổi được gì, mất gì (chi phí, quyền, cấu hình `my.cnf`)?
2. Vì sao booking không được tự tạo schema khi chạy lên RDS mới?
3. Snapshot RDS khác `mysqldump` thế nào khi cần khôi phục 1 bảng?

---

## Bước 7 — ALB (thay nginx `tls/` + healthcheck)

**Giải thích:** load balancer, listener, target group, health check, ACM certificate; so với `tls/nginx.conf`
(TLS + proxy tới Kong) và healthcheck `/actuator/health/readiness` trong `app/docker-compose.prod.yml`.

**Checklist**
- [ ] Target group HTTP 8081, health check `/actuator/health`; đăng ký EC2 bước 5 (hoặc IP container).
- [ ] ALB trong 2 subnet public; listener 80 → target group.
- [ ] `describe-target-health` → healthy / unhealthy, giải thích.
- [ ] Kiểm floci: gọi DNS/endpoint của ALB có chuyển request thật tới target không? Ghi kết quả.
- [ ] (Đọc) ACM + listener 443 thay certbot — viết so sánh 3 dòng.
- [ ] Dọn: xoá listener, ALB, target group.

**Bài tập:** viết lệnh `create-target-group` với health check đúng path readiness của app.
Đạt khi: `describe-target-groups` thấy `HealthCheckPath` đúng.

**Bài học:** —

**Câu hỏi kiểm tra**
1. Vì sao health check nên dùng `readiness` thay `liveness`?
2. ALB + ACM thay được những phần nào trong `tls/`? Còn cần Kong không?
3. Nếu health check sai path, deploy mới sẽ thế nào?

---

## Bước 8 — API Gateway (so với Kong)

**Giải thích:** REST API (v1) vs HTTP API (v2), route, integration (HTTP proxy / Lambda), stage, throttling;
so với `Infrastructure/kong/kong.yml`: `/api/booking` → booking, `/api/*` → manage-revenue, plugin cors,
correlation-id.

**Checklist**
- [ ] HTTP API (v2): route `ANY /api/booking/{proxy+}` → HTTP proxy `http://host.docker.internal:8081`.
- [ ] Route `ANY /api/{proxy+}` → 8082; thứ tự ưu tiên route giống Kong không?
- [ ] Route `GET /hello` → Lambda bước 4.
- [ ] Bật CORS cho origin FE (`http://localhost:5173`).
- [ ] Kiểm floci: gọi URL stage có tới app thật không? Ghi kết quả.

**Bài tập:** tạo route `/api/booking/{proxy+}` + integration. Đạt khi: `curl <endpoint>/api/booking/actuator/health`
trả từ app (hoặc ghi rõ floci không hỗ trợ và vì sao).

**Bài học:** —

**Câu hỏi kiểm tra**
1. Kong làm được gì mà API Gateway khó làm (và ngược lại) với dự án này?
2. `{proxy+}` khác `strip_path` của Kong thế nào?
3. Nếu dùng API Gateway, JWT nên kiểm ở gateway hay vẫn ở `common-library`?

---

## Bước 9 — Secrets Manager + SSM Parameter Store (thay `.env`)

**Giải thích:** secret vs config; rotation; app đọc lúc khởi động (Spring Cloud AWS `spring.config.import=aws-secretsmanager:`)
hoặc script đổ ra env; so với `.env` + `chmod 600` ở `DEPLOYMENT.md`. Tên biến cần có:
`.claude/references/backend/environment-variable-names.md` (chỉ tên).

**Checklist**
- [ ] `secretsmanager create-secret --name system-bus/dev/db` với giá trị **giả**; `get-secret-value`.
- [ ] `ssm put-parameter --type String` cho config không bí mật (vd `KAFKA_BOOTSTRAP_SERVERS`), `SecureString` cho bí mật.
- [ ] Script nhỏ đọc secret → in **tên** biến đã nạp (không in giá trị).
- [ ] (Nâng cao, sửa code — làm trên nhánh riêng) thêm `spring-cloud-aws-starter-secrets-manager`, profile `floci`.

**Bài tập:** đặt tên + cấu trúc JSON cho secret của 2 service (chỉ khoá, giá trị giả).
Đạt khi: khớp tên trong `environment-variable-names.md`; giải thích vì sao tách secret theo service (B38 c).

**Bài học:** —

**Câu hỏi kiểm tra**
1. Secrets Manager hơn `.env` ở điểm nào khi có 2 VM / CI?
2. Khi nào dùng SSM Parameter Store thay vì Secrets Manager?
3. Nếu app chỉ đọc secret lúc khởi động, xoay secret DB thì cần làm gì?

---

## Bước 10 — SQS / SNS / SES (so với Kafka, `spring.mail`)

**Giải thích:** queue (SQS: 1 consumer xử lý 1 message, visibility timeout, DLQ) vs pub/sub (SNS fan-out) vs log
(Kafka: giữ message, nhiều consumer group, replay). Dự án: `order-events` (booking → manage-revenue),
consumer idempotent. SES thay SMTP.

**Checklist**
- [ ] SQS `order-events` + DLQ (`RedrivePolicy maxReceiveCount=3`); send / receive / delete.
- [ ] Không delete message → hết visibility timeout → nhận lại; sau 3 lần → vào DLQ.
- [ ] SNS topic → 2 SQS subscribe (fan-out).
- [ ] SES `verify-email-identity` + `send-email` thử; xem floci lưu email ở đâu.

**Bài tập:** dựng SQS + DLQ và chứng minh message vào DLQ sau 3 lần nhận không xoá.
Đạt khi: `get-queue-attributes` của DLQ có `ApproximateNumberOfMessages=1`.

**Bài học:** —

**Câu hỏi kiểm tra**
1. Vì sao dự án chọn Kafka cho `order-events` — SQS thiếu gì (gợi ý: replay, nhiều consumer group)?
2. Consumer idempotent vẫn cần với SQS không? Vì sao (at-least-once)?
3. DLQ giải quyết vấn đề gì mà retry vô hạn không giải quyết?

---

## Bước 11 — ECR + ECS + CloudWatch (thay GHCR, `deploy-vm1`, log json-file)

**Giải thích:** registry, task definition, service, cluster (EC2/Fargate), log driver `awslogs`; so với GHCR +
SSH `docker compose pull/up` (`ci-cd.yml` job `deploy-vm1`) và `logging: json-file 10m×3`.

**Checklist**
- [ ] `ecr create-repository ticket-system-booking_ticket`; `docker tag` + `docker push` image local vào ECR floci.
- [ ] ECS cluster + task definition (image ECR, port 8081, health check, `awslogs`); service 1 task.
- [ ] Kiểm floci: task có chạy container thật không? Log có vào CloudWatch không?
- [ ] CloudWatch: `put-metric-alarm` thử (CPU > 80%).
- [ ] Dọn: service, cluster, repository.

**Bài tập:** viết task definition JSON cho booking (image, port, health check, log). Đạt khi:
`register-task-definition` OK; giải thích 2 khác biệt với `app/docker-compose.prod.yml`.

**Bài học:** —

**Câu hỏi kiểm tra**
1. ECS service làm việc gì mà `docker compose up -d --wait` + script rollback (6.5) phải tự làm?
2. Fargate vs ECS trên EC2: chi phí và quyền kiểm soát?
3. Log `awslogs` so với `json-file` — mất VM thì log còn không?

---

## Bước 12 — CloudFormation: gom tất cả thành code

**Giải thích:** Infrastructure as Code, stack, template (Parameters, Resources, Outputs), change set, xoá stack =
xoá hết; so với chạy tay từng lệnh ở bước 1–11.

**Checklist**
- [ ] Template nhỏ: bucket `user-avatars` + policy + role Lambda → `create-stack` → `describe-stacks` Outputs.
- [ ] Thêm VPC + SG + EC2 (bước 5) vào template; `create-change-set` xem thay đổi trước khi áp.
- [ ] `delete-stack` → mọi tài nguyên biến mất.
- [ ] (Đọc) so sánh CloudFormation với Terraform/CDK — 3 dòng.

**Bài tập:** template S3 + IAM của bước 1–2. Đạt khi: `create-stack` → `CREATE_COMPLETE`, `delete-stack` dọn sạch.

**Bài học:** —

**Câu hỏi kiểm tra**
1. Vì sao IaC tốt hơn chạy tay khi có VM1 + môi trường thử?
2. Change set giúp tránh lỗi gì?
3. Tài nguyên nào không nên để CloudFormation xoá (gợi ý: dữ liệu)?

---

## Mở rộng (tuỳ chọn, sau bước 12)

- [ ] ElastiCache Redis (so với `redis-cluster/` 6 node) — cluster mode, failover.
- [ ] MSK (so với `kafka/` 3 broker) — kiểm floci có chạy broker thật không.
- [ ] Route 53 + ACM: domain `.id.vn` trỏ ALB (lý thuyết; DNS thật không qua floci).
- [ ] EventBridge Scheduler → Lambda huỷ vé `PENDING` quá hạn.
- [ ] Ước tính chi phí AWS thật cho kiến trúc đã dựng (AWS Pricing Calculator) — đầu vào cho câu hỏi EC2 ở
      `screen-feature-plan.md` mục 3.

## Còn mở (user quyết)

- Nơi để script/template học: `ticket-system/Infrastructure/aws-floci/` trên nhánh `develop_aws` của repo
  `ticket-system` (đề xuất) hay thư mục ngoài repo.
- Có cho app một Spring profile `floci` (bước 3, 9) không — đụng code, cần nhánh riêng và test như task thường.
- Khi nào chuyển từ floci sang AWS thật (tài khoản, Budget alert, MFA) — gắn với câu hỏi EC2 instance ở mục 3 plan chính.
