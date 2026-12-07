# 08 — API Gateway (so với Kong)

Bước 8 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **REST API (v1)**: nhiều tính năng (API key, usage plan, request validation, transform). **HTTP API (v2)**: rẻ,
  nhanh, đơn giản, có JWT authorizer, CORS sẵn.
- **Route** (`ANY /api/booking/{proxy+}`) → **integration** (HTTP proxy tới backend, hoặc Lambda) → **stage**
  (`$default`, `prod`) → URL gọi.
- `{proxy+}` bắt phần còn lại của path và chuyển tiếp; route cụ thể hơn được ưu tiên.
- Throttling (giới hạn request/giây), authorizer (JWT/Lambda), CORS.

## Liên hệ dự án

- `Infrastructure/kong/kong.yml` (prod) / `kong.dev.yml` (dev): 1 cổng `8000`; `/api/booking` → booking 8081,
  `/api/*` → manage-revenue 8082; plugin `cors`, `correlation-id`; upstream có healthcheck.
- JWT hiện được kiểm trong app (`common-library`, Spring Security), Kong không kiểm JWT.

## floci khác AWS thật

- API `apigateway` và `apigatewayv2` trả lời; **chưa kiểm** gọi URL stage có tới app thật không.
- Backend chạy trên máy bạn → từ container floci phải gọi `host.docker.internal`, không phải `localhost`.

## Lỗi hay gặp

- Dùng `localhost` trong integration URL → floci (trong container) gọi chính nó.
- Route `/api/{proxy+}` nuốt cả `/api/booking/...` nếu nghĩ thứ tự khai báo quyết định (thật ra độ cụ thể quyết định — tự kiểm).
- Bật CORS ở cả gateway và app → header trùng.

## Gợi ý theo thang (bài tập: route `/api/booking/{proxy+}` + integration)

1. Khái niệm: API Gateway Developer Guide, "Working with HTTP APIs" → "Routes" và "HTTP integrations".
2. Hướng: tạo API → tạo integration (kiểu HTTP proxy, URL có `{proxy}`) → tạo route trỏ integration → stage.
3. Chỗ sai hay gặp: route phải trỏ `target` = `integrations/<id>`; URL integration dùng `host.docker.internal`.
4. Ví dụ khác: so với `kong.yml` — `routes.paths` + `service.url` là cùng ý tưởng.

## Câu hỏi kiểm tra

1. Kong làm được gì mà API Gateway khó làm (và ngược lại) với dự án này?
2. `{proxy+}` khác `strip_path` của Kong thế nào?
3. Dùng API Gateway thì JWT nên kiểm ở gateway hay vẫn ở `common-library`? Hệ quả mỗi cách?

## Tiêu chí chấm riêng

- Làm: `curl <endpoint>/api/booking/actuator/health` trả từ app, **hoặc** ghi rõ floci không hỗ trợ kèm bằng chứng.
- Hiểu: đối chiếu được 1 route Kong với 1 route API Gateway.

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
