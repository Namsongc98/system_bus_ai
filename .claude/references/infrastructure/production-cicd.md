# Production & CI/CD

Index: [README.md](README.md) · Nguồn: `DEPLOYMENT.md` (root), `Infrastructure/docker-compose.prod.yml` +
`Infrastructure/*/docker-compose.prod.yml`, `ticket-system/.github/workflows/ci-cd.yml`,
`booking_ticket_vue/.github/workflows/ci.yml`

## Mô hình triển khai

| Thành phần | Nơi chạy |
|---|---|
| Backend + toàn bộ hạ tầng | VM1 = AWS EC2 (nhánh `develop_aws`; instance chưa chốt — `screen-feature-plan.md` mục 3; học trước trên floci `localhost:4566`), tất cả bằng Docker, chế độ container + `tls/` |
| K8s sandbox | VM2 k3s riêng (tuỳ chọn, chưa chốt) — xem [k8s-sandbox.md](k8s-sandbox.md) |
| Frontend | Cloudflare Pages Git integration (đổi từ Vercel 2026-10-28) — runbook ở mục "CD frontend" bên dưới |
| Image | GHCR `ghcr.io/<owner>/ticket-system-<module>:${IMAGE_TAG:-latest}` (CI hiện chỉ push `:latest`, tag SHA ở 6.3) |
| MySQL | container trên VM1 (không managed DB), volume có tên `system-bus_mysql-data` |
| MinIO | container trên VM1 (`Infrastructure/minio/`, chỉ nội bộ) — xem `Infrastructure/minio/README.md` |

## Compose production (task 6.1)

`Infrastructure/docker-compose.prod.yml` (project `system-bus`) `include:` 7 nhóm, mỗi nhóm
`path: [<nhóm>/docker-compose.yml, <nhóm>/docker-compose.prod.yml]`. Compose ≥ 2.24 (`path` list, `!override`,
`!reset`). Mỗi include giữ thư mục của nhóm → `./kong.yml`, `./data/node-N`, `./nginx.conf` resolve đúng (sửa H1).

| Điều cần nhớ | Vì sao |
|---|---|
| Tạo trước 3 mạng (`ticket-system-network`, `kafka_kafka-net`, `redis-cluster-net` subnet `172.30.0.0/16`) | `app/` khai báo cả 3 là `external`; khi include chung, `external` thắng khai báo tạo mạng của `kafka/`, `redis-cluster/` (thử cả 2 thứ tự include) |
| `--env-file ../.env --env-file ../.env.minio` trên CLI | Thay `${...}` cho mọi file include (đã thử: biến từ CLI tới được file include). Container app nhận `.env` qua `env_file`; `booking-service` ghi đè `MINIO_ACCESS_KEY`/`MINIO_SECRET_KEY` thành rỗng (B38 c). Root key chỉ ở `.env.minio` |
| `build: !reset null` đặt thẳng ở từng service, không trong YAML anchor | Tag `!reset` trong anchor + `<<:` không có tác dụng (đã thử: `build` vẫn còn) |
| Giới hạn RAM của dev nằm trong file gốc | Prod phải ghi đè (`mem_limit`, `KAFKA_HEAP_OPTS`, `command: !override` của mysql), không thì VM dùng số dev |
| nginx cần cert ở `tls/certbot/conf` | Khối 443 cần file cert → nginx không lên khi chưa có cert. Lần đầu: hạ tầng → cluster → `minio-init` → app → cert bằng `certbot --standalone -p 80:80` khi nginx **chưa** chạy → nginx (`DEPLOYMENT.md` mục 1). Gia hạn: webroot khi nginx đang chạy + `nginx -s reload` |
| `certbot` ở profile `tools`, prod `entrypoint: ["certbot"]` | Container 1 lần: không profile thì `up -d --wait` cả stack lỗi `container certbot exited (0)` (đã thử). File gốc `entrypoint: "true"` và `run` giữ entrypoint → không đặt lại thì `run --rm certbot certonly …` chỉ chạy `true`, không xin cert (đã thử, review 6.1 lead L1) |
| Healthcheck Redis chỉ `ping` | Không biết cluster đã tạo chưa → app (readiness gồm `redis`) chỉ healthy sau `--cluster create` |
| booking `depends_on` manage-revenue healthy | booking không chạy Flyway (`ddl-auto=validate`); schema do manage-revenue Flyway tạo |
| Admin API Kong chỉ trong container | Prod `KONG_ADMIN_LISTEN=127.0.0.1:8001`, không publish (file gốc nghe 0.0.0.0 → mọi container cùng mạng thay được cấu hình). Xem: `docker run --rm --network container:kong-gateway curlimages/curl:8.11.1 -s http://127.0.0.1:8001/upstreams/<name>/health` |
| Healthcheck không chứa secret | mysql `mysqladmin ping -h 127.0.0.1` (OK cả khi sai mật khẩu), kafka `KAFKA_HEAP_OPTS=-Xmx64m kafka-broker-api-versions` (CLI là JVM, không ép heap thì dùng 512m của broker), redis `redis-cli ping`, app `curl /actuator/health/readiness` |
| Topic tự tạo RF=3, `min.insync.replicas=2` | `order-events` không có `NewTopic` → broker tự tạo; chỉ áp cho topic tạo sau khi đặt; partition giữ 1 |
| Volume prod `system-bus_*` khác volume dev | Không chạy prod và dev cùng 1 máy (trùng `container_name`) |

## Ngân sách RAM (`*/docker-compose.prod.yml`, tính cho VM 18GB — xem lại khi chốt EC2 instance)

| Service (tên service compose) | `mem_limit` | Heap / tham số |
|---|---|---|
| `broker1..3` | 1g ×3 | `KAFKA_HEAP_OPTS=-Xms512m -Xmx512m` |
| `mysql` | 1536m | `--innodb-buffer-pool-size=768M`, `--performance-schema=OFF`, `--max-connections=150` |
| `kong` | 512m | — |
| `redis-node-1..6` | 256m ×6 | — |
| `booking-service`, `manage-revenue-ticket` | 1g ×2 | `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=70` |
| `minio` | 512m | — |
| `nginx` | 128m | — |
| `kafka-ui` | 512m, tắt (`profiles: ["debug"]`) | — |
| **Tổng trần** | ~9.1GB (+512m khi bật kafka-ui) | còn ~8GB cho OS, page cache, đệm — chỉnh sau khi đo `docker stats` |

Override gộp theo **tên service** (không phải `container_name`). Vượt `mem_limit` → container bị OOM-kill;
heap đặt thấp hơn để chừa metaspace/thread stack/page cache. Dev (file gốc) có giới hạn nhỏ hơn
(broker 640m, mysql 384m, kong 512m — user đặt 2026-11-05).

## CI/CD (`ticket-system/.github/workflows/ci-cd.yml`)

Trigger: push `main` khi đổi `booking_ticket/**`, `manage-revenue-ticket/**`, `common-library/**`, `pom.xml`.

```mermaid
graph LR
    BuildTest[build-test: mvn clean test, JDK 21] --> BuildPush[build-push matrix 2 module: docker build-push, context ticket-system]
    BuildPush --> DeployVm1[deploy-vm1: SSH appleboy, docker-compose.prod.yml pull + up -d --wait 2 app]
```

Secret GitHub: `VM1_HOST`, `VM1_USER`, `VM1_SSH_KEY` (+ `GITHUB_TOKEN` cho GHCR).
Không trigger `pull_request`, không kiểm compose/Kong, không buildx cache (B27b, B27c). Đổi `Infrastructure/**`
không kích hoạt CI. Sửa ở task **6.2b** (sau khi có VM) — scope đã kiểm trong
`.claude/docs/review/6.2-ci-cd-frontend.md` mục 4. Trong lúc chờ: merge `develop` → `main` vẫn chạy `build-push` +
`deploy-vm1`, job deploy đỏ (thiếu secret `VM1_*` — chưa có VM). Từ 6.1, `deploy-vm1` dùng
`docker-compose.prod.yml` (`pull` + `up -d --wait --wait-timeout 180` cho 2 app); tag SHA, smoke test, rollback ở 6.3 / 6.5.

## CI frontend (`booking_ticket_vue/.github/workflows/ci.yml`, task 6.2)

- Trigger: mọi `pull_request` + push `main`, `develop`. `concurrency` theo ref, huỷ lần chạy cũ.
- Job `build-test` (`timeout-minutes: 15`): Node 22 + cache npm → `npm ci` → `npm run test:unit -- --run` →
  `npm run build` với `VITE_KONG_API_URL=https://api.example.com/api` (chỉ để bundle hợp lệ; URL thật nằm ở Pages).
- Không có bước lint (repo không có script `lint`). Workflow không deploy và không cần secret.
- `build-test` là required status check cho `develop` và `main` (branch protection, bước 6 runbook dưới).
- Kiểm tĩnh: `docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:1.7.12 -no-color .github/workflows/ci.yml`.

## CD frontend: Cloudflare Pages — runbook (user làm trên dashboard)

Claude không làm được các bước này (cần tài khoản Cloudflare/GitHub của user) và không đặt secret nào.

1. dash.cloudflare.com → **Workers & Pages** → **Create** → tab **Pages** → **Connect to Git** → chọn GitHub,
   cấp quyền cho riêng repo `booking_ticket_vue` (không cấp all repositories). Nếu app đã cài từ trước, dashboard
   dùng lại mà không hỏi → kiểm GitHub → Settings → Applications → **Cloudflare Workers and Pages** → Configure →
   *Only select repositories* = `booking_ticket_vue`.
2. **Production branch:** `main`. **Preview:** bật cho mọi branch (mỗi PR có URL `https://<hash>.<project>.pages.dev`).
3. **Build settings:** framework preset `Vue` (hoặc None), build command `npm run build`, output directory `dist`,
   root directory để trống.
4. **Environment variables** (đặt cho cả *Production* và *Preview*):
   - `NODE_VERSION` = `22`
   - `VITE_KONG_API_URL` = `https://api.example.com/api` — **giá trị giữ chỗ** (6.2, D1): trang deploy được nhưng mọi
     lệnh gọi API lỗi tới khi task 6.4 đổi thành `https://api.<domain>/api` và bấm **Retry deployment**.
   Biến `VITE_*` được nhúng vào bundle lúc build → đổi giá trị phải build lại, và không bao giờ đặt secret vào đây.
5. **Save and Deploy.** Không thêm `_redirects` (`/* /index.html 200` bị Pages coi là vòng lặp); SPA history mode
   chạy vì `dist/` không có `404.html` nên Pages tự trả `index.html`.
6. **Branch protection** — GitHub → `booking_ticket_vue` → Settings → **Rules → Rulesets** → New branch ruleset,
   target `develop` và `main`, *Enforcement* = Active:
   - **Bypass list để trống** (kể cả admin/owner — mặc định classic rule cho admin bypass, khi đó check đỏ vẫn
     merge được). Nếu dùng classic Branches → Add rule thì tick *Do not allow bypassing the above settings*.
   - *Restrict deletions* và *Block force pushes*: bật.
   - *Require a pull request before merging*.
   - *Require status checks to pass* → thêm `build-test`, nguồn **GitHub Actions** (check chỉ hiện sau khi
     workflow đã chạy ít nhất 1 lần trên GitHub).
7. Kiểm (DoD 6.2): PR vào `develop` hiện check `build-test` xanh + check preview của Pages; 1 PR nháp cố ý fail
   1 test → check đỏ, nút merge bị chặn **và không có ô "bypass"/"merge without waiting"** → đóng PR, xoá branch
   nháp. Khi có người cộng tác thứ hai: thêm `.github/CODEOWNERS` (`/.github/ @<owner>`) + *Require review from
   Code Owners* để PR không tự sửa `ci.yml` cho qua check.

Để 6.4: custom domain `<domain>` cho project Pages, `VITE_KONG_API_URL` thật, Kong plugin `cors` cho origin
`https://<domain>` (+ `https://*.<project>.pages.dev` nếu preview cần gọi API).

## Lỗi H1 đã sửa ở 6.1 (ghi lại để không lặp)

`docker-compose.prod.override.yml` cũ (đã xoá ở 6.1) ghép bằng nhiều `-f`: ghép theo nhóm lỗi "neither an image
nor a build context" (override khai báo service không có trong file gốc); ghép tất cả thì Compose resolve mọi
đường dẫn theo thư mục của file `-f` đầu tiên (`mysql/`) → Kong mất `kong.yml`, Redis mất `data/`, Kafka volume
mới, project name `mysql`. Thay bằng `include:` (mục "Compose production" ở trên). Kiểm compose trong CI vẫn
chưa có (B27b → 6.2b).

## Kiểm health qua Kong

Kong `strip_path: false` nên BE nhận nguyên `/api/.../actuator/health`, không phải path actuator → không kiểm
health qua domain được. Dùng Admin API trong container (mục trên) và `curl -i https://api.<domain>/api/auth/me` → 401
(`DEPLOYMENT.md` mục 5, đã sửa ở 6.1; `setup-cluster.sh` cũng đã bỏ khỏi `DEPLOYMENT.md`).

## Checklist triển khai

1. Tạo 3 mạng (mục "Compose production")
2. `ticket-system/.env`, `.env.minio` có đủ biến (thêm `GITHUB_REPOSITORY_OWNER`), `chmod 600`
3. `P="docker compose -f docker-compose.prod.yml --env-file ../.env --env-file ../.env.minio"`:
   `$P up -d --wait <hạ tầng>` → `--cluster create` lần đầu → `minio-init` 1 lần → `$P up -d --wait` 2 app →
   `$P run --rm -p 80:80 certbot certonly --standalone …` (nginx chưa chạy; 6.4) → `$P up -d --wait` (cả nginx)
4. Kiểm: upstream HEALTHY (Admin API trong container), `curl -i https://api.<domain>/api/auth/me` → 401, `docker stats` dưới trần RAM
5. Firewall VM: chỉ mở 80/443 (+22). Không mở 3306, 8001, 8002/8445 (Kong Manager — prod tắt), 9000, 9010/9011 (MinIO), 9092-9094, 7001-7006, 17001-17006.
