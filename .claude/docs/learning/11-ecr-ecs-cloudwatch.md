# 11 — ECR + ECS + CloudWatch (thay GHCR, `deploy-vm1`, log json-file)

Bước 11 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **ECR**: registry image riêng; đăng nhập bằng `aws ecr get-login-password | docker login …`; lifecycle policy
  xoá image cũ; scan lỗ hổng.
- **ECS**: *task definition* (image, CPU/RAM, cổng, biến, secret, health check, log) → *task* (1 lần chạy) →
  *service* (giữ N task chạy, rolling update, gắn ALB) → *cluster*. Chạy trên **EC2** (bạn quản máy) hoặc
  **Fargate** (AWS quản máy, trả theo task).
- **CloudWatch Logs**: log driver `awslogs` đẩy stdout vào log group; giữ theo retention. **Metrics + Alarms**:
  CPU, RAM, số request → gửi SNS khi vượt ngưỡng.

## Liên hệ dự án

- `ticket-system/.github/workflows/ci-cd.yml`: build → push GHCR (`ghcr.io/<owner>/ticket-system-<module>`) →
  job `deploy-vm1` SSH vào VM: `pull` + `up -d --wait` 2 app.
- `app/docker-compose.prod.yml`: `mem_limit 1g`, `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=70`, healthcheck
  readiness, `stop_grace_period 50s`, `logging: json-file 10m × 3`.
- Task 6.5 (deploy + rollback tự viết) ↔ ECS service làm sẵn rolling update + rollback.

## floci khác AWS thật

- API `ecr`, `ecs`, `logs` trả lời; **chưa kiểm** ECS task có chạy container thật không, push image vào ECR
  floci có hoạt động không → mục "Kiểm floci".

## Lỗi hay gặp

- Image build trên Mac ARM64 chạy trên Fargate x86 (hoặc ngược lại) → `exec format error` (giống H3).
- Task definition không đặt `memory` → bị giết khi vượt; đặt nhỏ hơn heap JVM → OOM.
- Health check container dùng `curl` nhưng image không có `curl`.

## Gợi ý theo thang (bài tập: task definition JSON cho booking)

1. Khái niệm: ECS Developer Guide, "Task definition parameters" (containerDefinitions, healthCheck, logConfiguration).
2. Hướng: chuyển từng dòng của service booking trong `app/docker-compose.prod.yml` sang trường tương ứng.
3. Chỗ sai hay gặp: `portMappings` dùng `containerPort`; `healthCheck.command` là mảng bắt đầu bằng `CMD-SHELL`.
4. Ví dụ khác: `aws ecs register-task-definition --generate-cli-skeleton` in khung JSON đầy đủ.

## Câu hỏi kiểm tra

1. ECS service làm sẵn việc gì mà `docker compose up -d --wait` + script rollback (6.5) phải tự làm?
2. Fargate vs ECS trên EC2: chi phí và quyền kiểm soát khác nhau thế nào?
3. Log `awslogs` so với `json-file`: mất VM thì log còn không?

## Tiêu chí chấm riêng

- Làm: `register-task-definition` OK; có kết quả "Kiểm floci" cho push ECR và chạy task.
- Hiểu: nêu 2 khác biệt cụ thể giữa task definition và service booking trong compose prod.

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
