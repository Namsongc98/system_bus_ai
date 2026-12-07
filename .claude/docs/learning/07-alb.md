# 07 — ALB / ELB v2 (thay nginx `tls/` + healthcheck)

Bước 7 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **ELB v2** gồm ALB (tầng 7, HTTP/HTTPS, định tuyến theo path/host) và NLB (tầng 4, TCP/UDP, IP tĩnh).
- **Listener** (cổng + giao thức) → **rule** (path/host) → **target group** (instance, IP hoặc Lambda).
- **Health check** của target group: path, interval, ngưỡng healthy/unhealthy; target unhealthy không nhận request.
- **ACM**: cấp và tự gia hạn chứng chỉ TLS miễn phí, gắn vào listener 443 (thay certbot + cron renew).
- ALB cần ≥ 2 subnet ở 2 AZ khác nhau.

## Liên hệ dự án

- `Infrastructure/tls/nginx.conf` + certbot: TLS + proxy `api.<domain>` → Kong.
- Healthcheck app: `curl /actuator/health/readiness` (`app/docker-compose.prod.yml`, `start_period 90s`).
- Kong tự healthcheck upstream (`kong.yml`, `booking-upstream`, `revenue-upstream`) — ALB có thể làm phần này.

## floci khác AWS thật

- API `elbv2` trả lời (đã kiểm 2026-12-07), **chưa kiểm** ALB có chuyển request thật tới target không → mục "Kiểm floci".
- Không có DNS public cho ALB; ACM không cấp được cert thật cho domain của bạn.

## Lỗi hay gặp

- Health check trỏ `/` hoặc `liveness` → target "healthy" khi app chưa sẵn sàng nhận request.
- `Interval` × `UnhealthyThreshold` ngắn hơn thời gian khởi động app (Spring ~60–90s) → target bị loại mãi.
- Quên SG của target cho phép nguồn là SG của ALB.

## Gợi ý theo thang (bài tập: `create-target-group` với health check readiness)

1. Khái niệm: ELB User Guide, "Health checks for your target groups".
2. Hướng: các tham số health check có tiền tố `--health-check-…` (path, port, interval).
3. Chỗ sai hay gặp: path phải khớp **path thật của app**, kiểm lại trong `app/docker-compose.prod.yml`.
4. Ví dụ khác: healthcheck `curl` trong compose prod — cùng ý nghĩa, khác cú pháp.

## Câu hỏi kiểm tra

1. Vì sao health check nên dùng `readiness` thay `liveness`?
2. ALB + ACM thay được những phần nào trong `tls/`? Còn cần Kong không, vì sao?
3. Health check sai path → deploy mới sẽ thế nào?

## Tiêu chí chấm riêng

- Làm: `describe-target-groups` thấy `HealthCheckPath` đúng; có kết quả "Kiểm floci" (chuyển request thật hay không).
- Hiểu: so sánh được 3 dòng ALB+ACM vs nginx+certbot.

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
