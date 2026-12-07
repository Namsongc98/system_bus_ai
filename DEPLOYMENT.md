# Deployment Instructions — System_bus

Runbook thực thi cho việc deploy `ticket-system` (backend) + `booking_ticket_vue` (frontend).
File này thay thế các giả định chung chung đã đưa ra trước khi đọc được cấu trúc repo thật —
xem mục "Điều đã sửa lại" bên dưới.

## Điều đã sửa lại so với bản nháp ban đầu

| Giả định cũ | Thực tế trong repo | Sửa lại |
|---|---|---|
| DB Postgres (Neon/Supabase) | MySQL 8.0 (`Infrastructure/mysql`), db `quan-ly-ban-hang` | Giữ MySQL, chạy container ngay trên VM production như local dev — không tách ra managed DB ngoài, vì Kafka + Redis đã là state nằm trên VM rồi, tách riêng DB không giảm rủi ro đáng kể mà thêm 1 tài khoản ngoài phải quản |
| Thêm NGINX làm reverse proxy chính | Đã có **Kong 3.9** (`Infrastructure/kong`) làm API Gateway: route `/api/booking` → booking, `/api` → revenue, đã có rate-limiting, health check, correlation-id | Giữ Kong làm lớp routing chính. NGINX chỉ còn vai trò TLS termination mỏng, forward nguyên vào Kong — không route/rate-limit trùng |
| Kafka `apache/kafka:latest` generic | `confluentinc/cp-kafka:7.5.0`, KRaft combined mode, đã có `CLUSTER_ID` cố định, đã có `kafka-ui` | Giữ nguyên compose hiện có, chỉ thêm giới hạn heap cho production |
| Chưa biết Redis | Redis cluster 6 node thật (`Infrastructure/redis-cluster`), network riêng `redis-cluster-net` tách khỏi `ticket-system-network` | App service phải join **cả 3** network (`ticket-system-network`, `redis-cluster-net`, `kafka_kafka-net`) |
| — | `MINIO_*` được đọc trong code (theo `CLAUDE.md`) nhưng **không có compose file nào cho MinIO** trong `Infrastructure/` | **Đã có** `Infrastructure/minio/` (task 6.1 / 4.1a): image `pgsty/minio`, chỉ nội bộ, user app quyền hẹp — xem `Infrastructure/minio/README.md` |

## 0. Chuẩn bị

| Cần | Ghi chú |
|---|---|
| VM trên AWS EC2 (nhánh `develop_aws`) | VM1 = production (toàn bộ `Infrastructure/`; compose prod cần ~9.1GB `mem_limit` → instance ≥ 16GB, loại chưa chốt), VM2 = k3s sandbox học K8s (tuỳ chọn). Security Group chỉ mở 22/80/443. Thử trước trên floci local (`localhost:4566`) |
| Docker Compose ≥ 2.24 | `Infrastructure/docker-compose.prod.yml` dùng `include:` với `path` list và tag `!override` / `!reset` |
| Domain | Cho TLS ở `Infrastructure/tls` (chốt `.id.vn`, task 6.4). Chưa có → chỉ thử qua SSH tunnel `ssh -L 8000:127.0.0.1:8000 vm1` rồi gọi `http://localhost:8000/api/...` trên máy mình. **Không** publish Kong 8000 ra Internet (HTTP không mã hoá: lộ mật khẩu, JWT) |
| GHCR | Bật sẵn theo GitHub repo, không cần setup thêm |
| SSH deploy key riêng | `ssh-keygen -t ed25519 -f deploy_key -N ""`, public key add vào VM1 `~/.ssh/authorized_keys` |
| `ticket-system/.env`, `.env.minio` trên VM | Tạo tay, `chmod 600`. `.env`: biến BE (cả key app MinIO) + `GITHUB_REPOSITORY_OWNER` (chữ thường), tuỳ chọn `IMAGE_TAG`, `MINIO_IMAGE` / `MINIO_MC_IMAGE` (pin digest). `.env.minio`: root key MinIO (chỉ `minio/` đọc qua `--env-file`, không vào container app). `booking-service` ghi đè key app MinIO thành rỗng (`app/docker-compose.yml`, B38 c); cả 2 app ghi đè `MINIO_ROOT_*` thành rỗng phòng khi `.env` lỡ chứa root key. **Không** để file `.env` trong thư mục nhóm (`Infrastructure/minio/.env`…): `include:` tự nạp `.env` của từng thư mục để thay `${...}`, có thể lấp biến thiếu ở `.env.minio` và vượt kiểm tra `:?`. Tên biến: `.claude/references/backend/environment-variable-names.md` |

## 1. Thứ tự triển khai trên VM1

Một file gốc `Infrastructure/docker-compose.prod.yml` (`include:` từng nhóm + `*/docker-compose.prod.yml`
của nhóm đó). Trong mỗi lệnh `up`, `depends_on: service_healthy` tự xếp thứ tự (app chờ hạ tầng, booking chờ
manage-revenue vì chỉ manage-revenue chạy Flyway, nginx chờ kong). Riêng lần đầu trên VM mới phải chạy theo các
bước dưới, vì healthcheck Redis (`ping`) không biết cluster đã tạo chưa, còn nginx cần cert.

```mermaid
flowchart TD
    A[Tao 3 mang 1 lan] --> B[up -d --wait ha tang: mysql, kafka, redis, minio, kong]
    B --> C[Tao Redis cluster 1 lan]
    C --> D[minio-init 1 lan: bucket + user app]
    D --> E[up -d --wait 2 app]
    E --> F[Xin cert --standalone khi nginx chua chay, cong 80 trong]
    F --> G[up -d --wait: bat ca nginx]
    G --> H[Xac minh: upstream HEALTHY, /api/auth/me 401]
```

Lệnh (chạy tại `ticket-system/Infrastructure/`):

```bash
# 1 lần: 3 mạng (Compose không tự tạo kafka_kafka-net / redis-cluster-net khi include chung)
docker network create ticket-system-network
docker network create kafka_kafka-net
docker network create --subnet 172.30.0.0/16 redis-cluster-net

P="docker compose -f docker-compose.prod.yml --env-file ../.env --env-file ../.env.minio"
$P up -d --wait mysql broker1 broker2 broker3 redis-node-1 redis-node-2 redis-node-3 redis-node-4 redis-node-5 redis-node-6 minio kong
# → tạo Redis cluster (lệnh dưới)
$P --profile init run --rm minio-init     # 1 lần: bucket + user app
$P up -d --wait booking-service manage-revenue-ticket
# cert lần đầu: nginx CHƯA chạy (khối 443 cần file cert mới lên được) → certbot --standalone tự nghe cổng 80
# (trước đó đổi your-domain.com ở cả 4 chỗ trong tls/nginx.conf — 2 server_name, ssl_certificate,
#  ssl_certificate_key — thành đúng tên dùng ở -d bên dưới, vd. api.<domain>; task 6.4)
$P run --rm -p 80:80 certbot certonly --standalone -d api.<domain> -m <email> --agree-tos --non-interactive
$P up -d --wait                           # bật cả nginx; từ đây các lần sau chỉ cần lệnh này
```

`certbot` thuộc profile `tools` (chạy 1 lần rồi thoát): không có profile thì `up -d --wait` cả stack báo lỗi
`container certbot exited (0)`. File gốc `tls/docker-compose.yml` đặt `entrypoint: "true"` và `run` giữ entrypoint
đó, nên `tls/docker-compose.prod.yml` đặt lại `entrypoint: ["certbot"]` (không có dòng này thì
`run --rm certbot certonly …` chỉ chạy `true` và không xin được cert).

Gia hạn khi nginx đang chạy (đặt cron ở task 6.4):

```bash
$P run --rm certbot renew --webroot -w /var/www/certbot && docker exec tls-proxy nginx -s reload
```

Redis cluster cần khởi tạo 1 lần duy nhất (theo đúng lệnh đã có trong `CLAUDE.md`):

```bash
docker exec -it redis-1 redis-cli --cluster create \
  172.30.0.11:7001 172.30.0.12:7002 172.30.0.13:7003 \
  172.30.0.14:7004 172.30.0.15:7005 172.30.0.16:7006 \
  --cluster-replicas 1
```

## 2. Ngân sách RAM VM1 (tính cho 18GB — xem lại khi chốt EC2 instance)

`mem_limit` nằm trong từng `Infrastructure/*/docker-compose.prod.yml` (ghi đè giới hạn nhỏ của dev):
broker ×3 1g (heap 512m) · mysql 1536m (buffer pool 768M) · redis ×6 256m · kong 512m · 2 app 1g
(`MaxRAMPercentage=70`) · minio 512m · nginx 128m → **~9.1GB** trần (+512m khi bật kafka-ui), còn ~8GB cho
OS, page cache và đệm. Chỉnh lại sau khi đo `docker stats` trên VM thật.

Đã tắt `kafka-ui` mặc định trên production (dùng `--profile debug` khi cần debug thủ công) để tiết kiệm RAM.

## 3. CI/CD

Workflow: `ticket-system/.github/workflows/ci-cd.yml` — build/test Maven → build & push 2 image (`ticket-system-booking_ticket`, `ticket-system-manage-revenue-ticket`) lên GHCR → SSH vào VM1 pull + up lại app layer.

Secrets cần tạo trong GitHub repo `ticket-system`: `VM1_HOST`, `VM1_USER`, `VM1_SSH_KEY`.

Frontend (`booking_ticket_vue`): CD bằng Cloudflare Pages Git integration (đổi từ Vercel 2026-10-28); CI riêng ở `booking_ticket_vue/.github/workflows/ci.yml` (test + build mỗi PR, required check `build-test`). Runbook nối Pages, biến `NODE_VERSION=22` + `VITE_KONG_API_URL` (giữ chỗ tới khi có domain API, task 6.4) và branch protection: `.claude/references/infrastructure/production-cicd.md`. FE chỉ có một client, Kong tự định tuyến `/api/booking` tới Booking Service và `/api/*` tới Manage Revenue Service.

## 4. VM2 — K8s sandbox

```bash
curl -sfL https://get.k3s.io | sh -
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.0/deploy/static/provider/baremetal/deploy.yaml
kubectl apply -f ticket-system/Infrastructure/k8s-sandbox/booking-deployment.yaml
```

Chỉ deploy `booking-replica` độc lập, không nối Kafka/MySQL/Redis production — tránh tạo consumer group đọc trùng dữ liệu thật.

## 5. Xác minh sau triển khai

| Kiểm tra | Lệnh |
|---|---|
| 2 upstream khoẻ (Admin API Kong chỉ trong container) | `docker run --rm --network container:kong-gateway curlimages/curl:8.11.1 -s http://127.0.0.1:8001/upstreams/booking-upstream/health` (và `revenue-upstream`) → `HEALTHY` |
| Đi qua NGINX + Kong tới BE | `curl -i https://api.<domain>/api/auth/me` → `401` (Kong giữ nguyên path nên `/api/.../actuator/health` không phải endpoint health) |
| Kafka đủ 3 broker | `docker exec -e KAFKA_HEAP_OPTS=-Xmx64m broker1 kafka-broker-api-versions --bootstrap-server broker1:29092` |
| Redis cluster khoẻ | `docker exec redis-1 redis-cli -p 7001 cluster info` |
| k3s sandbox | `kubectl get pods -A` trên VM2 |
