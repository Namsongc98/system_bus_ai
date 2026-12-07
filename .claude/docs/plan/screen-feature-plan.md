# Kế hoạch xây dựng tính năng theo màn hình (FE ↔ BE)

> Mỗi task: `/spec-review <ID>` → đọc `.claude/docs/review/<ID>-<slug>.md` → tick `spec`
> trong ledger → `/plan-task <ID>` (`.claude/skills/plan-task/SKILL.md`, bị chặn nếu chưa tick `spec`).
> Tiến độ theo dõi ở `.claude/ledger/screen-feature-plan.md`.

Nguồn bằng chứng: `booking_ticket_vue/src/{pages,services,stores,constants}`,
controller/service/entity trong `ticket-system/`, và 17 design doc ở
`.claude/docs/design/`. Mỗi khi ghi "BE có" nghĩa là đã thấy controller mapping
trong code, **chưa** có nghĩa là contract response khớp với FE.

Giả định: giữ path số ít (`/api/bus`, `/api/route`, `/api/trip`, `/api/ticket`,
`/api/user`) như BE hiện tại và như 17 design doc đã viết — FE đổi constants theo
BE, không đổi ngược.

---

## 0. Blocker xuyên suốt — phải xử lý trước mọi màn hình

| # | Vấn đề | Bằng chứng | Ảnh hưởng | Cách xử lý |
|---|---|---|---|---|
| B1 | **FE gọi sai base URL** | `api_endpoint.js`: fallback `8002` (system), `8001` (booking). BE chạy `8081`/`8082`. Kong proxy ở `8000`, còn `8001` là **Kong Admin API** | Không màn hình nào gọi được BE nếu `.env` không override; fallback booking đang trỏ vào Admin API của Kong | Cả 2 client trỏ `http://localhost:8000/api` (đi qua Kong). Kiểm tra `.env` của FE (chưa đọc vì bị chặn đọc `.env`) |
| B2 | **Path lệch số nhiều / số ít** | FE `/buses`, `/routes`, `/trips`, `/tickets`, `/users`, `/loyalty-points`, `/base-salary`. BE `/api/bus`, `/api/route`, `/api/trip`, `/api/ticket`, `/api/loyalty_point`, `/api/base_salary` | Mọi service admin + user trả 404 | Sửa `API_ENDPOINTS` theo BE, **chỉ cho endpoint BE đã có**. Endpoint BE chưa có giữ nguyên, đánh dấu `// BE: missing` |
| B3 | **Booking không tạo vé** | `BookingController` → `BookingProducer` → Kafka `order-events` → `RevenueConsumer.consumeBooking` chỉ `System.out.println` | Luồng đặt vé end-to-end không có kết quả | Xem mục 2.2 (thiết kế booking) |
| B4 | **Check sức chứa sai** | `countTicketsByBusId` đếm vé theo **bus trên mọi chuyến**, so sánh `==` thay vì `>=`, không trừ vé `CANCELLED`; không có unique `(trip_id, seat_number)` | Sau vài chuyến, xe báo hết chỗ vĩnh viễn; 2 người đặt trùng ghế | Đếm theo `trip_id`, `>=`, loại `CANCELLED`; unique `(trip_id, ghế của vé chưa huỷ)` — vé `CANCELLED` trả lại ghế (0.8, spec review D1) |
| B5 | **Khách chỉ đặt được 1 vé cả đời** | `TicketService.createTicket`: `if customer.userStatus == BOOKED → throw` | Khách thứ 2 lần mua bị chặn | `(TODO/needs confirmation)` — đây là rule nghiệp vụ hay bug? Đề xuất bỏ check |
| B6 | **`UserController` rỗng** — **đã xử lý ở 1.2** (2026-09-29) | `UserController.java` là class trống; `UserService`/`ProfileService` có field repository không được inject | User management, profile, chọn tài xế khi tạo chuyến đều bị chặn | Mục 1.2: `GET/POST /api/user`, `GET /api/user/counts`, `GET/PUT /api/user/{id}`, `PUT /api/user/{id}/status`; profile của chính mình (`/api/user/me`) vẫn ở 4.1 |
| B7 | **Code chết + Feign trỏ path không tồn tại** | `booking_ticket/.../TicketService` không được ai gọi; `RevenueClient` gọi `/users/{id}`, `/loyalty/...`, `/trips/{id}` trên 8082 — không controller nào map các path đó | Gây hiểu nhầm khi đọc code | Xoá `TicketService` + `RevenueClient` của `booking_ticket` khi làm B3 |
| B8 | **Endpoint public nguy hiểm** | `SecurityConfig` permitAll `/api/ticket/summary/excel` (xuất doanh thu) và `/api/ticket/confirm` (nhận `price`, `customerId`, `seatNumber` qua query param). **Lưu ý có 2 lớp xác thực độc lập:** (1) Spring Security — `SecurityConfig` (`permitAll`) + `JwtAuthFilter` (danh sách bypass theo path); (2) `AuthInterceptor` (đăng ký `/**` ở `WebConfig`) đọc `@PublicApi`/`@RoleRequired` ở method trước, rồi tới class. **Quy tắc mặc định (interceptor bản mới, có từ 0.4/0.5):** endpoint không có `@PublicApi` lẫn `@RoleRequired` → **mọi JWT hợp lệ** đều qua (bản cũ ở commit `99bab9c` trả 403 cho tất cả). Vì vậy endpoint quản trị phải gắn `@RoleRequired` tường minh. Endpoint "public" thật chỉ khi được mở ở **cả 2 lớp**. Excel: lớp (1) mở nhưng lớp (2) vẫn đòi JWT → thực tế không ẩn danh được, nhưng **mọi role đã đăng nhập** (kể cả CUSTOMER) tải được. Confirm/email: có `@PublicApi` nên mở ở cả 2 lớp | Mọi user đã đăng nhập tải được báo cáo doanh thu; ai cũng gọi được confirm vé với giá tự chọn | Excel → `@RoleRequired(ADMIN)` và bỏ khỏi `permitAll` + bypass của `JwtAuthFilter` (0.4, đã làm). Confirm → token ký (mục 2.3) |
| B11 | **Tự đăng ký làm ADMIN được** | `AuthService.java:33`: `role = user.getRole() == null ? CUSTOMER : user.getRole()` — lấy role từ body của `/api/auth/register` (public) | Bất kỳ ai cũng tạo được tài khoản ADMIN | Register public luôn gán `CUSTOMER`, bỏ qua `role` trong request (0.5, đã làm — `AuthControllerTest` kiểm cả JWT trả về) |
| B12 | **Không phân quyền theo role ở controller quản trị** | `@RoleRequired` = 0 lần trong `BusController`, `RouteController`, `TripController`, `TicketController`, `RevenueController` (chỉ `AdminDashboardController` có). Cùng lỗi ở `SalaryController`, `BaseSalaryController`, `BaseLoyaltyPointsController`, `LoyaltyRewardController`, `RedisTestController`, `LoyaltyPointsController` | CUSTOMER đã đăng nhập tạo/sửa được xe, tuyến, chuyến, xem doanh thu, tạo lương | Gắn `@RoleRequired(ADMIN)` cho mọi mutation + báo cáo. **0.5, đã làm:** Bus, Route, Trip, Revenue (class + method), 3 method `TicketController`; thêm Salary, BaseSalary, BaseLoyaltyPoints, LoyaltyReward, RedisTest (lead review L12). Còn mở: `LoyaltyPointsController`, `TicketController.createTicketByLoyalty` → B20. Test hiện là reflection (`RoleRequiredCoverageTest`) + runtime cho Bus/Salary; test qua chuỗi security thật cho từng controller admin làm khi tới 1.1 / 3.2 (0.5 L5) |
| B9 | **Response trả entity / Map** | `Page<Buses>`, `Ticket` (field `trip`, `customer` `@JsonIgnore`), `ResponseEntity<?>` ở Revenue | FE phải đoán shape; đổi entity là vỡ FE | Tạo response DTO dần theo từng màn hình, không làm big-bang |
| B10 | **Không có migration** | `manage-revenue`: `ddl-auto=${JPA_DDL_AUTO:update}`; `booking_ticket`: `validate`; không có Flyway | Thêm unique constraint (B4) chỉ bằng `update` là không đáng tin — Hibernate không thêm constraint lên bảng đã có dữ liệu trùng | Thêm Flyway ở `manage-revenue-ticket` (V1 = baseline schema hiện tại) trước khi đổi schema |
| B14 | **Schema DB lệch entity, V1 chép theo DB** (phát hiện ở 0.3) | `tickets.status_ticket` trên DB local có `DEFAULT 'NOT_BOOKED'` nhưng `Ticket.java` không khai báo default. 3 FK không đặt tên (`base_salaries.user_id`, `loyalty_points.customer_id`, `audit_logs.user_id`) và unique `profiles.user_id`: DB Hibernate tạo có tên băm, V1 đặt `fk_base_salaries_user`, `fk_loyalty_points_customer`, `fk_audit_logs_user`, `uk_profiles_user_id`. Thứ tự giá trị ENUM trên DB là chữ cái, khác thứ tự khai báo Java | DB đã baseline (prod) và DB tạo mới từ V1 có tên constraint khác nhau. Migration sau mà `DROP FOREIGN KEY <tên>` sẽ đúng ở chỗ này, sai ở chỗ kia | Migration sau tra tên từ `information_schema`, không hardcode 4 constraint này. Đặt tên FK/unique tường minh trong entity ở một task sau. `(TODO/needs confirmation)` chạy query `information_schema.columns` trên prod để chắc prod khớp V1 trước khi bật baseline |
| B15 | **Tài liệu trạng thái vé lệch code** (phát hiện ở 0.3) | `CLAUDE.md` ghi Ticket `NOT_BOOKED → BOOKED → PAID \| CANCELLED`. Code (`TicketStatus`) là `NOT_BOOKED, PENDING, CANCELLED, SUCCESS` | Thiết kế 2.2/2.4 dựa trên tên trạng thái sai | Gộp vào 1.1 cùng lệch Bus status (`ACTIVE/INACTIVE/PENDING` so với `AVAILABLE/IN_USE/MAINTENANCE`) |
| B16 | **`PasswordEncoder` khởi tạo ad hoc, không phải bean** (phát hiện ở 0.5) | `AuthService.java:19`: `private final BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();` — không inject bean. Quy tắc `.claude/references/backend/rules/security.md` yêu cầu "hashed with a configured `PasswordEncoder` bean" và "Do not instantiate password encoders ad hoc in services" | Không đổi được strength/thuật toán tập trung; mỗi service tự tạo encoder riêng thì dễ lệch cấu hình. Chưa gây lỗi vì hiện chỉ có 1 nơi dùng | Khai báo `@Bean PasswordEncoder` (BCrypt, strength cấu hình được) trong `common-library` `SecurityConfig`, inject vào `AuthService`. Không gộp vào 0.5 vì phải thêm bean định nghĩa mới — nằm ngoài fix scope đã duyệt |
| B17 | **CORS cho mọi origin kèm credentials** (phát hiện ở 0.4, lead-review L4) | `SecurityConfig.java:41` `setAllowedOriginPatterns(List.of("*"))` + `:44` `setAllowCredentials(true)`; `TicketController.java` `@CrossOrigin(origins = "*")` ở mức class | Origin bất kỳ được phản chiếu lại kèm credentials. Chưa khai thác được với Bearer token hiện tại (token không tự gửi cross-origin), nhưng sẽ thành lỗ hổng ngay khi có auth bằng cookie | Liệt kê origin cho phép qua biến môi trường (FE `:5173`, Kong `:8000`, domain prod); bỏ `@CrossOrigin(origins = "*")` ở controller để CORS chỉ cấu hình 1 chỗ |
| B18 | **Lỗi trả về lộ thông tin nội bộ, không log, 3 kiểu body 401** — **một phần đã xử lý ở 1.3** (2026-10-06, S27: 500 trả message chung + `log.error`; message người dùng chuyển sang 404/409; còn mở: gom body 401/403) (phát hiện ở 0.4, review độc lập) | `GlobalExceptionHandler.java:37-53` trả nguyên `ex.getMessage()` cho mọi exception chưa bắt và không log server-side — kể cả trên `/api/ticket/confirm`, `/api/ticket/email` public. 401 có 3 dạng body: `CustomAuthEntryPoint` (`{status,message}`), `JwtAuthFilter` và `AuthInterceptor` (`BaseResponseDto.error`) | Người gọi ẩn danh đọc được message lỗi nội bộ; lỗi 500 không để lại dấu vết cho on-call; FE không parse được lỗi xác thực theo 1 kiểu | `handleAllExceptions`/`handleRuntimeException`: log `error` kèm stack, trả message chung. Gom 401/403 về 1 dạng body (`BaseResponseDto.error`) |
| B19 | **Vệ sinh JWT/auth** (phát hiện ở 0.4, review độc lập) | `JwtAuthFilter.java:54` còn bypass `/api/redis-test` nhưng controller thật map `/api/test-redis` (`RedisTestController.java:14`) → rule chết. `JwtUtil.java:30-51`: access và refresh token cùng hạn 24h, cùng claim (comment ghi access 15 phút) | Rule bypass mồ côi sẽ tự mở lỗ nếu sau này ai thêm endpoint trùng path; token access bị lộ dùng được cả ngày, refresh không khác access | Xoá bypass `/api/redis-test`; bỏ `RedisTestController` khỏi prod (đã khoá ADMIN ở 0.5, nhưng response vẫn trả message lỗi + gợi ý IP nội bộ). `AuthInterceptor` cho qua handler không phải controller (vd. static `file:uploads/`) mà không kiểm tra (0.5 L8). Tách hạn access (ngắn) / refresh (dài), thêm claim `type` và chặn refresh token ở API thường |
| B20 | **Loyalty: chưa phân quyền + không kiểm tra chủ sở hữu** — **phân quyền đã xử lý ở 1.3** (2026-10-06, S28/D9: ADMIN-only cho `/api/loyalty_point` và `loyalty_reward`, coverage test liệt kê động; còn ở 4.3: luồng khách tự đổi điểm lấy `customerId` từ JWT) (phát hiện ở 0.5, lead-review L13) | `LoyaltyPointsController` POST/PUT `/api/loyalty_point` và `TicketController.createTicketByLoyalty` (`POST /api/ticket/loyalty_reward/{idReward}`) không có `@RoleRequired` → mọi JWT hợp lệ gọi được (quy tắc mặc định ở B8); id/customer trong body không được đối chiếu với JWT. Cố tình để mở ở 0.5 vì chưa chốt rule loyalty | CUSTOMER sửa được điểm của người khác, đổi thưởng thay người khác khi logic loyalty chạy thật | Làm cùng 4.3: chốt ai được gọi (ADMIN hay chính khách), lấy `customerId` từ JWT, thêm test sở hữu. Test loại trừ trong `RoleRequiredCoverageTest` (hiện hard-code tên method) nên đổi sang liệt kê động |
| B21 | **Thiếu test cho phiên đăng nhập ở tầng repository/router** (phát hiện ở 0.6, lead-review L5, L6) | `ProfileRepository.findByUserId` chỉ được mock trong `AuthServiceTest`/`AuthControllerTest`, chưa có `@DataJpaTest` (context thật chỉ kiểm được query parse lúc khởi động). `router/guards.js:12-16` (redirect LOGIN khi `ensureSession` trả `null`) chưa có test | Lỗi mapping profile ↔ user hoặc lỗi guard chỉ lộ ra khi chạy thật | `@DataJpaTest ProfileRepositoryTest` khi làm 4.1 (ProfileView dùng profile); `guards.spec.js` khi làm 2.2 / 4.1 |
| B22 | **Vệ sinh phiên FE** (phát hiện ở 0.6, lead-review L8–L11, L14, L20–L22, L24, L26, L27) | Vòng import `services/axios.js` ↔ `stores/auth.js` (và qua `router/guards.js`), chỉ an toàn vì dùng lúc runtime. `clearClientData` (`utils/storage.js`) xoá cookie với `path=/` → cookie khác path/domain còn lại. Nhiều 401 song song có thể `router.push(LOGIN)` trùng/huỷ điều hướng của guard; 401 từ `/auth/me` trong lúc guard chạy làm interceptor push LOGIN trước guard nên mất query `redirect` (L11). `utils/storage.js` còn `clearStorage()` (chỉ localStorage, không còn caller) cạnh `clearClientData()` → dễ gọi nhầm (L14). Plugin `stores/plugins/resetStore.js`: `$reset` dùng `Object.assign` nên không xoá key thêm sau khi tạo store (L20); snapshot bằng JSON và `resetAllStores` không tự loại trừ `auth` (L21). `admin.js` `pendingRequests` không nằm trong state nên không được reset (L22). Request bị huỷ khi xoá phiên để lại lỗi "phiên đã kết thúc" trong `error` của store (L24). `config.signal ??=` để caller tự truyền `signal` vượt qua huỷ theo phiên (L26). `sessionAbort.js` nên chuyển sang `utils/`; `clearSession()` chạy 2 lần khi logout gặp 401; token đọc từ 2 nguồn (L27) | Dễ vỡ khi sửa import; cookie sót nếu sau này app dùng cookie; cảnh báo điều hướng bị huỷ (vô hại) | Tách xử lý hết phiên ra module riêng (event/bus) nếu thêm refresh token (Phase 4); xoá cookie theo path/domain khi app bắt đầu dùng cookie; khử trùng redirect bằng cờ `redirecting`; xoá hoặc đổi tên `clearStorage()`; `$reset` thay toàn bộ state và luôn loại trừ `auth`; đưa `pendingRequests` vào state; bỏ qua `CanceledError` trong catch của store; gộp signal caller với signal phiên (`AbortSignal.any`) |
| B23 | **CORS phản chiếu mọi Origin kèm credentials** (phát hiện ở 0.6, lead-review L16) | `common-library/.../security/SecurityConfig.java:39-45`: `allowedOriginPatterns(List.of("*"))` + `allowCredentials(true)` | Mọi site đều gọi được API có credential của trình duyệt. Hiện auth dùng header Bearer (không cookie) nên rủi ro thấp, nhưng sẽ thành lỗ nếu chuyển refresh token sang cookie (B19) | Giới hạn origin theo cấu hình môi trường (FE/Kong), làm cùng B19 trước khi dùng cookie |
| B25 | **FE → Kong → BE không chạy được khi dev** (phát hiện sau 0.1: trình duyệt báo CORS, thực chất Kong trả 503 "failure to get a peer from the ring-balancer") — **đã sửa 2026-09-28, nhánh BE `task/infra-kong-docker`** | (1) Không có container BE. (2) Dockerfile `COPY target/…jar` sai context (`ticket-system/`); CI cũng vậy và job `build-push` không build jar. (3) Compose BE không join `kafka_kafka-net`. (4) `RedisConfig` đổi mọi IP `172.*` → `127.0.0.1` (mẹo chạy trên host) + compose đặt nhầm `SPRING_DATA_REDIS_CLUSTER_NODES` → health `DOWN`. (5) `/actuator/health` không `permitAll` → probe 401. (6) Probe `/actuator/health` ~2s > timeout mặc định 1s → UNHEALTHY dù BE `UP`. (7) `unhealthy.tcp_failures`/`timeouts` = 0. (8) CORS thiếu `PATCH`. (9) Recreate BE (`docker compose up --build`) làm 2 container đổi IP cho nhau; Kong giữ IP cũ trong cache DNS → probe sai container → UNHEALTHY/503 dù readiness `UP` | Mọi request FE qua Kong lỗi | Dockerfile multi-stage (build jar trong image, chạy user `app` không phải root) + `.dockerignore`; compose thêm `kafka_kafka-net`, `SPRING_REDIS_CLUSTER_NODES`, `APP_REDIS_MAP_DOCKER_IPS_TO_LOCALHOST=false`; `RedisConfig` cờ `app.redis.map-docker-ips-to-localhost` (mặc định `true`); `permitAll` `/actuator/health/**` (chỉ health) + `management.endpoint.health.roles=ADMIN`; Kong probe `/actuator/health/readiness` (= `readinessState,db,redis`, DB/Redis sập thì Kong ngừng định tuyến), `timeout: 5`, `tcp_failures: 2`, `timeouts: 3`; Kong Admin API chỉ bind `127.0.0.1:8001`; `KONG_DNS_VALID_TTL=10` (Kong phân giải lại tên container sau khi BE recreate); CORS thêm `PATCH`. Test `GatewaySecurityChainTest`, `ActuatorExposureTest`, `RedisConfigTest`. Kiểm live: 2 upstream HEALTHY, preflight `/api/auth/login` 200 + `Access-Control-Allow-Origin`, đăng nhập được. Chế độ dev (BE trong IntelliJ): `kong.dev.yml` + `docker-compose.dev.yml` — xem mục 3. Việc để sau → B27 |
| B27 | **Việc hạ tầng để sau** (từ `/parallel-review` B25, 2026-09-28) | (a) `booking_ticket` không có thư mục test — security/Dockerfile/Redis của booking chỉ kiểm tay. (b) CI (`ticket-system/.github/workflows/ci-cd.yml`) không kiểm `kong.yml`/compose và chỉ chạy khi push `main` → Dockerfile/compose sai trên nhánh chỉ lộ sau merge. (c) CI thiếu `docker/setup-buildx-action` + `cache-from/to: type=gha` → cache `.m2` trong Dockerfile vô tác dụng ở CI. (d) `app/docker-compose.yml` không có `depends_on`. (e) `spring.data.redis.*` trong `manage-revenue-ticket/application.properties:39-42` là cấu hình chết (`RedisConfig` tự dựng Lettuce, không đọc `RedisProperties`). (f) B17 (CORS `*` + credentials, giờ gồm cả `PATCH`) | Lỗi hạ tầng không có test tự động bắt; CI chậm; dễ chỉnh nhầm key Redis | (a) test security-chain tối thiểu cho `booking_ticket`. (b) job `validate-infra`: `kong config parse` + `docker compose config --quiet` (`.env` giả trong CI) và trigger `pull_request`; smoke test chạy image rồi gọi `/actuator/health`. (c) thêm buildx + cache gha. (d) `depends_on` (hoặc ghi rõ thứ tự chạy trong deploy). (e) xoá hoặc chuyển sang key `RedisConfig` thật đọc. (f) làm B17 |
| B28 | **`booking_ticket` trỏ Redis sai dải mạng** (phát hiện 2026-09-28 khi làm B25) — **đã sửa 2026-09-28** cùng chế độ Kong dev (booking chạy trong IntelliJ cần Redis cho readiness) | `booking_ticket/src/main/resources/application.properties:29` `spring.redis.cluster.nodes=173.20.0.x`, trong khi `redis-cluster-net` là `172.30.0.0/16` (cluster announce `172.30.0.11–16`) | Chạy booking bằng `mvn spring-boot:run` trên host không tới Redis (`173.*` không được đổi sang `127.0.0.1`). Trong Docker không ảnh hưởng — compose ghi đè bằng `SPRING_REDIS_CLUSTER_NODES` | Đổi sang `172.30.0.11:7001,…,172.30.0.16:7006` như `manage-revenue-ticket`; cập nhật `CLAUDE.md` (lệnh `redis-cli --cluster create` còn ghi `173.20.0.x`) |
| B29 | **Hạ tầng Docker: tồn đọng phát hiện khi chú thích `Infrastructure/`** (2026-09-28, chỉ ghi, chưa sửa) | (a) `mysql/docker-compose.yml` hardcode `MYSQL_ROOT_PASSWORD` trong file đã commit; không có volume có tên → `down` rồi `up` ra DB trống. (b) `redis-cluster/Dockerfile` là Dockerfile Spring cũ (Java 17, 8082), không ai dùng. (c) `redis-cluster/setup-cluster.sh` xoá `./redis-data` (không tồn tại; dữ liệu ở `./data/node-*`); `redis-cluster.tmpl` rỗng. (d) `redis-cluster-net` do compose redis tạo (không external) nhưng `CLAUDE.md` hướng dẫn `docker network create` trước → có thể lỗi nhãn mạng. (e) `k8s-sandbox` readinessProbe `/actuator/health` (gồm mail) thay vì `/readiness`. (f) `tls/nginx.conf` gửi `X-Forwarded-For` nhưng Kong chưa có `KONG_TRUSTED_IPS`/`KONG_REAL_IP_HEADER` → prod rate-limit theo IP nginx (mọi user chung hạn mức) | Lộ mật khẩu dev; mất dữ liệu DB khi `down`; file gây nhầm; rate-limit prod sai | (a) `MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}` + volume `mysql-data`. (b)(c) xoá hoặc viết lại script `redis-cli --cluster create`. (d) chọn 1: compose tạo mạng, bỏ bước tay trong `CLAUDE.md` (hoặc `external: true`). (e) đổi probe sang `/actuator/health/readiness`. (f) thêm `KONG_TRUSTED_IPS` (subnet ticket-system-network) + `KONG_REAL_IP_HEADER: X-Forwarded-For` ở Kong prod |
| B26 | **Đăng nhập sai trả 500 và lộ email có tồn tại hay không** — **đã xử lý ở 1.3** (2026-10-06, S27/D11: cùng 401 "Email hoặc mật khẩu không đúng") (phát hiện 2026-09-28 khi kiểm B25) | `POST /api/auth/login` với email không tồn tại → `500 {"message":"User not found"}` (RuntimeException → `GlobalExceptionHandler` 500) | FE hiện lỗi hệ thống thay vì "sai thông tin đăng nhập"; kẻ tấn công dò được email nào đã đăng ký | Sai email hoặc sai mật khẩu → cùng 401 với 1 message chung ("Email hoặc mật khẩu không đúng"). Làm cùng B18 |
| B24 | **`composables/useAuth.js` là code chết, không build được nếu được import** (phát hiện ở 0.6, lead-review L23) | 3 lần `export function useAuth()` trùng tên trong cùng file, import `@/store/auth` và `@/stores/auth.store` không tồn tại; không file nào import | Ai import sẽ lỗi build; gây nhầm lẫn với `stores/auth.js` | Xoá file hoặc viết lại một `useAuth()` bọc `useAuthStore` khi có màn cần |
| B30 | **Xe kẹt ở `IN_USE` + `TripService` ghi không trong transaction** — **đã xử lý ở 1.3** (2026-10-05: D1 = A tính lại `IN_USE`/`driverStatus`, `@Transactional` READ_COMMITTED + khoá row, query `GET /api/trip` thay `findTripBusRouteInfo`, D8 = A) (phát hiện ở `/parallel-review` 1.1, 2026-09-29) | `TripService.createTrip`/`updateTrip` đặt xe `IN_USE` (`TripService.java:131`, `:159`) nhưng không chỗ nào trả về `AVAILABLE` khi chuyến `COMPLETED`/`CANCELLED`; `updateTrip` đổi xe không trả xe cũ; không `@Transactional` (trip, bus, driver lưu rời). `findTripBusRouteInfo` (`TripRepository.java`) lọc `t.status='SCHEDULED' AND b.status='AVAILABLE'` — xe của chuyến SCHEDULED luôn `IN_USE` nên luôn rỗng; native `Page` không có `countQuery`. Admin còn đặt được `MAINTENANCE` cho xe có chuyến SCHEDULED (và tuyến `INACTIVE` khi có chuyến) | Xe không bao giờ rảnh lại; dữ liệu lệch khi lỗi giữa chừng; màn "chuyến đang lên lịch" rỗng | Làm ở 1.3 (state machine chuyến): trả xe `AVAILABLE` khi chuyến kết thúc/huỷ/đổi xe, `@Transactional` cho create/update, sửa predicate + `countQuery`, chốt quy tắc MAINTENANCE/INACTIVE khi còn chuyến. Tạm thời 1.1 cho phép đổi xe `IN_USE` sang trạng thái khác khi không còn chuyến chưa kết thúc (`BusService.update`) |
| B31 | **`ModalCreateTrip` chỉ đọc trang đầu danh sách xe/tuyến** — **đã xử lý ở 1.3** (`size: 100`; quá 100 vẫn bị cắt) (phát hiện ở `/parallel-review` 1.1) | `ModalCreateTrip.vue:199-212` gọi `busService.getAll()` không tham số (BE mặc định `size=12`, tối đa 100) rồi lọc `AVAILABLE` ở client; `ModalCreateTrip.spec.js:130` còn mock dạng cũ | Đội xe > 1 trang: xe rảnh/tuyến ACTIVE bị thiếu trong dropdown | Làm ở 1.3: `getAll({ status: 'AVAILABLE', size: 100 })` / `{ status: 'ACTIVE', size: 100 }` (hoặc tìm kiếm), cập nhật spec sang `PageResponse` |
| B33 | **Khoá tài khoản / đổi role chưa có hiệu lực ở `booking_ticket`** — **đã xử lý ở 1.3** (2026-10-06, S29/D10: `BookingAccountGuard` đọc DB mỗi lần, chỉ CUSTOMER đang hoạt động, `customerId`/email từ JWT + DB; giá từ body vẫn để 2.2) (phát hiện ở `/parallel-review` 1.2, security #1) | 1.2 kiểm `users.is_active` + role từ DB trong `AuthInterceptor` của `manage-revenue-ticket` (D3). `booking_ticket` chỉ có `JwtAuthFilter` (kiểm chữ ký/hạn), không `AuthInterceptor`, không `@RoleRequired`; `BookingController` nhận `customerId`/`sellerId`/`price` từ body | User bị khoá hoặc bị hạ role vẫn gọi `POST /api/booking` bằng token cũ tới 24h; ai đăng nhập cũng đặt vé thay người khác | Làm ở 2.2: kiểm trạng thái/role qua DB (hoặc gọi manage-revenue) trong booking service, lấy `customerId` từ JWT; test user bị khoá → 403 ở `/api/booking` |
| B34 | **Việc để sau từ `/parallel-review` 1.2** (low, chỉ ghi) | (a) `UserService.update`: 2 PUT đồng thời trên user chưa có profile → vi phạm `uk_profiles_user_id` → 500. (b) `keyword` không giới hạn độ dài, `LIKE '%kw%'` quét bảng. (c) `@Size(max=72)` đếm ký tự, BCrypt giới hạn 72 **byte**. (d) Khoá user không xoá key Redis `session:{id}` (chưa ai đọc key này). (e) Driver bị khoá trong lúc `TripService` gán chuyến (race; `TripService` không kiểm `isActive`). (f) FE: tabs/radiogroup thiếu roving tabindex + phím mũi tên; nút khoá chính mình chỉ có `title`; ô mật khẩu ban đầu không có `autocomplete="new-password"` (cần B32); store user giữ dữ liệu sau khi rời trang. (g) Body 403 bị khoá có 2 dạng (`BaseResponseDto.error` ở interceptor, `errorBody` ở handler) — FE nhận diện bằng `message` | Hiếm, không mất dữ liệu | (a) bắt `DataIntegrityViolationException` profile → 409 hoặc khoá row user. (b) `@Size(max=100)` + `@Validated`. (c) kiểm byte UTF-8 ở service. (d) xoá key khi khoá. (e) 1.3: `TripService` kiểm `isActive`. (f) làm cùng B32 / đợt a11y. (g) gom cùng B18 (1 dạng body lỗi + mã lỗi) |
| B35 | **Việc để sau từ `/parallel-review` 1.3** (low, chỉ ghi) — **một phần đã xử lý ở 1.3** (2026-10-06, S30: (b) index V4, (d) đã làm ở L14, (e) `ticketCount` ẩn Xoá + option wizard qua store, (f) test controller 404/409/400; còn mở: (a) → 3.2, (c), phần còn lại của (e), e2e ở (f), (g) → 5.1) | (a) `trips.revenue` không còn đọc/ghi (doanh thu tính từ vé, D6) — cột gây hiểu nhầm. (b) Chưa có index cho `GET /api/trip` (`trips(status, departure_time)`, `(bus_id, departure_time)`). (c) API nhận `LocalDateTime` không múi giờ; `from`/`to` có offset (`…Z`) bị bỏ offset → lệch giờ; JVM zone quyết định "quá khứ" (D5). (d) `UserService` khoá / đổi role tài xế không khoá row user → đua với tạo chuyến (đã ghi B34 e). (e) FE: List View xếp `departureTime` tăng dần từ chuyến cũ nhất; `ModalCreateTrip` gọi `busService`/`routeService`/`userService` trực tiếp (không qua store); nút Xoá hiện khi chuyến chỉ có vé đã huỷ (BE trả 409 + toast); dropdown > 100 xe/tuyến/tài xế vẫn bị cắt. (f) Test còn thiếu: 404/409 cho PUT/PATCH/DELETE ở controller, `size>100` qua controller, xoá chuyến có vé trên FK thật, luồng xác nhận xoá ở trang, nhấn đúp nút trạng thái, e2e Playwright admin trips (`e2e/vue.spec.js` vẫn là scaffold). (g) Reference doc `references/{frontend,backend}/api/admin-*trip*/endpoints.md` cũ | Hiếm / chỉ UX | (a) migration bỏ cột hoặc ghi chú. (b) migration index khi dữ liệu lớn. (c) chốt múi giờ API (Asia/Ho_Chi_Minh) + từ chối offset. (d) cùng B34 e. (e) mặc định lọc `from = hôm nay` cho List View nếu cần; chuyển option load vào store; trả `ticketCount` để ẩn Xoá. (f) đợt test sau. (g) cập nhật cùng report 1.3 |
| B36 | **Việc để sau từ lead review 1.3** — **đã xử lý ở 1.3** (2026-10-06, fix round 2: S23–S26) | (a) `TicketService.cancelTicket` không `@Transactional`, không khoá chuyến, ghi cả row → đua với `updateTicket` có thể hồi sinh vé đã huỷ; reset khách `NOT_BOOKED` dù còn vé khác — hiện **không có caller** (lead review 1.3 L16, L20). (b) `BusService.update` giảm sức chứa xe xuống dưới số vé / số ghế cao nhất đã bán của chuyến chưa kết thúc (L15). (c) Handler lỗi khoá không log; `spring.jpa.open-in-view` mặc định true; `innodb_lock_wait_timeout` 50s (L16). (d) `updateTicket` không kiểm lại chuyến của vé sau khoá; 409 (sửa vé đã huỷ) vs 400 (`cancelTicket` vé đã huỷ) không đồng nhất (L22) | Chưa khai thác được (`cancelTicket` không ai gọi); giảm sức chứa sai làm vé vượt chỗ | (a) làm ở 2.4: cùng thứ tự khoá trip → vé (READ_COMMITTED), reset khách như `TripService.cancelTickets`, test race với `updateTicket`. (b) chặn giảm sức chứa < ghế cao nhất của chuyến chưa kết thúc (1 query). (c) `log.warn` trong handler; `open-in-view=false`; timeout ngắn hơn. (d) assert chuyến không đổi; thống nhất mã lỗi |
| B32 | **`BaseInput` không gắn tên truy cập cho ô nhập** (phát hiện ở `/parallel-review` 1.1) | `components/elements/BaseInput.vue` `inheritAttrs:false` đưa `$attrs` (`id`, `aria-label`) lên div bọc ngoài; `<label>` không có `for` → ô nhập không có accessible name (ví dụ ô gõ xác nhận xoá, `ModalCreateRoute` `for="route-name"`) | Trình đọc màn hình không đọc được nhãn ô nhập ở mọi form dùng `BaseInput` | Sửa `BaseInput`: `useId()`, `for` trên label, bind `id`/`aria-label`/`aria-invalid`/`aria-describedby` vào `UInput`, lỗi dùng `role="alert"`; chạy lại toàn bộ spec form |
| B37 | **Việc để sau từ lead review 1.3 round 3** (low; review độc lập trên S23–S31, 2026-10-06) — **(a), (d), phần login của (b) đã xử lý ở 1.3 (S32)**; còn lại: (b) register → 4.5, `JwtAuthFilter` → 5.1; (c) → 5.1 (consumer log → 2.3); (e) → 5.1; (f) → 4.4; (g) → 2.4; (h, lead review 1.3 L36–L38: `@Valid` login, rate-limit login, `canceled` FE khi lỗi lẫn, khoá chuyến ở mọi lần sửa xe) → 5.1 | (a) `BusService.update`: chuyến **tạo mới** trên xe ngay sau khi quét khoá chuyến (`TripService.create` chỉ khoá xe) + bán ghế > sức chứa mới trong vài ms → giảm sức chứa vẫn qua; Javadoc `lockByBusIdAndStatusIn` ghi "id asc" nhưng InnoDB khoá theo thứ tự quét index (L27). (b) Dò email còn lại: login email lạ bỏ qua BCrypt (thời gian), `register` trả "Email already exists"; `JwtAuthFilter` trả nguyên `ex.getMessage()` ở 401 (L29). (c) `connection-init-sql` (lock wait 5s) áp cho cả pool (Flyway, consumer, job lương); CORS `*` + credentials; `EmailConfirmTicketConsumer` in email bằng `System.out` (L30). (d) FE `ModalCreateTrip.loadOptions` không `try/finally`; request bị huỷ khi đăng xuất tính như lỗi; `ticketCount` thiếu → 0 → hiện Xoá (L31). (e) Test thiếu: khẳng định `open-in-view=false`, 403 thật qua interceptor cho `loyalty_reward`, retry/cache option wizard (L32). (f) `BaseSalaryController` trả entity có `user` lazy → 500 khi OSIV tắt (L26, làm ở 4.4). (g) `cancelTicket` chưa kiểm trạng thái chuyến; reset khách đua khi huỷ đồng thời 2 vé cuối (L28, làm ở 2.4) | Hiếm / cửa sổ ms / chỉ khi endpoint mở | (a) khoá lại tập chuyến sau khi khoá xe hoặc kiểm lại ghế cao nhất ngay trước khi lưu; sửa Javadoc. (b) BCrypt giả khi email lạ; register trả thông báo trung tính + rate-limit; `JwtAuthFilter` chỉ bắt lỗi JWT, message cố định. (c) timeout theo transaction (hint) thay vì cả pool; khoá CORS theo origin SPA; SLF4J không log email. (d) `try/finally`; bỏ qua lỗi huỷ; `ticketCount` thiếu → không hiện Xoá. (e) đợt test sau. (f) 4.4: DTO. (g) 2.4 |
| B38 | **Việc để sau từ lead review 4.1a round 1** (low, 2026-11-04) | (a) `AvatarService.download` đọc cả object vào heap không kiểm kích thước (`AvatarService.java:71-75`); (b) GET `/api/profile/avatar` không ETag/Last-Modified (`ProfileAvatarController.java:41`); (c) `booking-service` nhận key app MinIO qua `env_file` (`Infrastructure/app/docker-compose.yml:18-19`); (d) `JwtAuthFilter` catch-all quanh `filterChain.doFilter` → lỗi downstream thành 401 kèm `ex.getMessage()` (`JwtAuthFilter.java:72-78`, có từ trước); (e) test nhỏ: user scoped của `init.sh` trên MinIO thật, log.error/503/499 của handler, wiring handler trong context booking, 2 id / GET khoá / token hết hạn, PUT và `/avatars` không `/`; (f) cột "Hiện tại" dòng 4.1a cập nhật sau commit | Object ghi ngoài app có thể làm đầy heap; tải lại ảnh mỗi lần; quyền thừa ở booking; lỗi server báo 401; vài nhánh chưa có test | (a), (d), (e) → 5.1; (b) → 4.1; (c) → 6.1 (**đã làm ở 6.1**, 2026-11-30: vẫn 1 file `ticket-system/.env`; `booking-service` ghi đè `MINIO_ACCESS_KEY`/`MINIO_SECRET_KEY` thành rỗng trong `app/docker-compose.yml` — user chốt lại, bỏ `.env.minio-app`); (f) → sau `/git-commit 4.1a` |
| B39 | **Việc để sau từ review 6.1 round 1** (2026-11-30, `.claude/docs/review/_workspace/6.1/round-1/03_main_summary.md`) | (a) R7 (medium, có từ trước): `appleboy/ssh-action@v1` theo tag đổi được, nhận `VM1_SSH_KEY` (`ticket-system/.github/workflows/ci-cd.yml:49`). (b) R8 (medium, có từ trước): `deploy-vm1` không đặt `fingerprint:` → không kiểm host key VM1 (`ci-cd.yml:50-53`). (c) R5 phần còn lại: `order-events` vẫn 1 partition (6.1 chỉ đặt RF=3 / `min.insync.replicas=2` cho topic tự tạo) — đổi số partition ảnh hưởng thứ tự event, cần chốt key/thứ tự. (d) R21: `tls/nginx.conf` thiếu `server_tokens off`, HSTS, `default_server` từ chối Host lạ; `X-Forwarded-For` giữ giá trị client gửi (gắn B29). (e) R23: `MaxRAMPercentage=70` của `mem_limit 1g` có thể thiếu off-heap — đo trên VM. (f) Residual: `DB_PASSWORD` = mật khẩu root MySQL nằm trong cả 2 container BE (B29: user DB riêng cho app); key SSH deploy không giới hạn lệnh (`authorized_keys` `restrict`/`command=`) | Lộ key deploy nếu action bị chiếm; MITM khi deploy; mất 1 broker vẫn chạy nhưng consumer song song không dùng được; header lộ phiên bản / spoof IP; OOM-kill app khi tải cao; app bị chiếm = MySQL root | (a), (b) → 6.2b (cùng file workflow; cần host key VM từ 6.4); (c) → 2.2 (luồng đặt vé) hoặc câu hỏi mục 3; (d), (e) → 6.4; (f) → 5.1 / 6.4 |
| B40 | **Việc để sau từ lead review 6.1 round 1** (2026-11-30, `.claude/docs/review/6.1-production-compose.md` mục 7, L12–L14, L16–L18) | (a) L12 (medium, có từ trước): `tls/nginx.conf:20` `proxy_pass http://kong:8000` không có `resolver` → nginx giữ IP Kong lúc khởi động; tạo lại Kong (đổi `kong.yml`) có thể làm IP đổi → 502 tới khi restart nginx (`depends_on` của nginx không có `restart: true`). (b) L13 (medium, có từ trước): `ticket-system/.github/workflows/ci-cd.yml:43` tag `ghcr.io/${{ github.repository_owner }}` không viết thường, owner `Namsongc98` có chữ hoa → push GHCR lỗi, `deploy-vm1` không chạy được. (c) L14: lệnh xem Admin API chạy `curlimages/curl:8.11.1` theo tag đổi được trong netns của Kong. (d) L16: `deploy-vm1` `--wait-timeout 180` có thể ngắn khi VM lạnh. (e) L17: Redis `mem_limit 256m` không `--maxmemory` / `--maxmemory-policy` → cgroup OOM thay vì evict; chọn policy ảnh hưởng session / giữ ghế. (f) L18: `.claude/settings.json` gốc deny `Read`/`Write` `.env*` nhưng không `Edit` (repo con có) | Lỗi 502 ra Internet sau mỗi lần đổi cấu hình Kong; CI không push được image; image bên thứ ba có quyền Admin API; deploy báo đỏ sai; mất session khi node Redis bị kill; deny set không đồng nhất | (a) → 6.4 (`resolver 127.0.0.11 valid=10s` + biến trong `proxy_pass`, hoặc `restart: true`); (b) → 6.3 (viết thường owner khi đổi tag sang SHA); (c) → 6.4 (pin digest); (d) → 6.5; (e) → 6.4 đo RAM, policy → 5.1; (f) → harness (ngoài plan) |

---

## 1. Thứ tự xây dựng (theo phụ thuộc dữ liệu)

```mermaid
graph LR
    Foundation[Phase0 Foundation B1-B10] --> BusRoute[Phase1 BusesRoutes]
    Foundation --> Users[Phase1 UserManagement]
    BusRoute --> Trips[Phase1 TripsManagement]
    Users --> Trips
    Trips --> Search[Phase2 TripView]
    Search --> Seat[Phase2 SeatView]
    Seat --> Payment[Phase2 QRConfirmPopup]
    Payment --> MyTickets[Phase2 MyTickets]
    MyTickets --> Reports[Phase3 Dashboard + Revenue]
    Reports --> Secondary[Phase4 Profile + TicketsAdmin + Loyalty]
    MyTickets --> Hardening[Phase5 Hardening]
    Foundation --> Prod[Phase6 Production + CI/CD]
```

Phase 6 không phụ thuộc màn hình nào: chạy song song với Phase 2–5 (deploy
liên tục từng phần đã xong).

Lý do admin trước khách: khách không tìm được chuyến nếu chưa có xe, tuyến,
tài xế, chuyến trong DB. Làm admin trước = có công cụ tạo dữ liệu test thật
thay vì seed SQL tay.

---

## Phase 0 — Foundation

| ID | Task | Tầng | Size | DoD |
|---|---|---|---|---|
| 0.1 | Dùng 1 base URL duy nhất `API_BASE_URL_SYSTEM` (`VITE_KONG_API_URL`) → Kong `:8000/api`; bỏ `bookingClient`/`API_BASE_URL_BOOKING` | FE | S | `npm run dev` gọi `/api/auth/login` qua Kong thành công |
| 0.2 | Đồng bộ `API_ENDPOINTS` với path BE đã có (B2) | FE | S | Mỗi entry có comment trỏ `Controller.java:line` hoặc `// BE: missing` |
| 0.3 | Thêm Flyway + baseline V1 | BE | M | `mvn -f manage-revenue-ticket/pom.xml spring-boot:run` với `ddl-auto=validate` khởi động được |
| 0.4 | Khoá endpoint public (B8) | BE | S | `/api/ticket/summary/excel`: không token → 401 **do Spring Security trả** (không phải interceptor); token CUSTOMER/DRIVER/COLLECTOR → **403**; token ADMIN → 200. Kiểm bằng `TicketExcelSecurityChainTest` (chạy qua reactor: `mvn -f ticket-system/pom.xml -pl manage-revenue-ticket -am test`) |
| 0.5 | Chặn tự đăng ký ADMIN (B11) + gắn `@RoleRequired` (B12) | BE | S | Register với `role=ADMIN` → 201, tài khoản lưu **và** JWT (access + refresh) đều CUSTOMER; CUSTOMER gọi `POST /api/bus` → **403**, ADMIN → 200; mọi handler của Bus/Route/Trip/Revenue + Salary/BaseSalary/BaseLoyaltyPoints/LoyaltyReward/RedisTest resolve `@RoleRequired(ADMIN)`; `PUT /api/auth/update-password` chỉ đổi mật khẩu của chính người gọi (tài khoản lấy từ JWT). Kiểm bằng `AuthControllerTest`, `BusControllerAuthTest`, `SalaryControllerAuthTest`, `RoleRequiredCoverageTest` (reactor: `mvn -f ticket-system/pom.xml -pl manage-revenue-ticket -am test`) |
| 0.6 | `GET /api/auth/me` | BE + FE | S | Trả `id, email, role, fullName, phone` của người gọi: `id` từ JWT, `email`/`role` từ `users`, `fullName`/`phone` từ `profiles` (null nếu chưa có); `authStore.fetchMe` được gọi thật sau login/register và khi chưa có user; lỗi JWT (401/404) → xoá toàn bộ localStorage/sessionStorage/cookie và về login. Kiểm bằng `AuthControllerTest`, `AuthServiceTest`, `authStore.spec.js`, `axiosAuth.spec.js` |
| 0.7 | Quy ước response list: `PageResponse<T>{content, page, size, totalElements, totalPages}` trong `common-library` | BE | S | Record `PageResponse<T>` (`page` 0-based) + `from(Page)` / `from(Page, mapper)`, JSON đúng 5 key; `PageRequests.of(page, size)` chặn `page < 0`, `size < 1` hoặc `size > 100` → 400. Dùng cho mọi list mới ở Phase 1–4. **Không** chuyển endpoint cũ: `GET /api/bus` → 1.1, `GET /api/trip/scheduled` → 1.3, `GET /api/salary` → 4.4. Kiểm bằng `PageResponseTest`, `PageRequestsTest` (`mvn -f ticket-system/pom.xml -pl common-library test`) |
| 0.8 | Sửa check sức chứa (B4): đếm theo `trip_id`, `>=`, loại `CANCELLED` + migration V2 unique `(trip_id, active_seat_number)` (cột generated, vé huỷ = `NULL`) + stub báo ADMIN khi ghế đã huỷ được đặt lại (N1) | BE | M | `createTicket`/`updateTicket`/`createTicketByLoyalty` dùng `countActiveTicketsByTripId` + `>=` và check ghế; hết chỗ / trùng ghế → 409 (`ConflictException`); ghế ngoài `1..capacity` → 400; chuyến 2 của cùng xe vẫn đặt được; insert trùng ghế → `DataIntegrityViolationException` (`uk_tickets_trip_active_seat`); đặt lại ghế đã huỷ → phát `SeatRebookedEvent`, `StaffNotificationService` chỉ log (Firebase → 4.6). Dữ liệu trùng có sẵn xử lý tay trước khi chạy V2 (D4). Kiểm bằng `TicketSeatConstraintTest`, `TicketServiceTest`, `FlywaySchemaValidationTest` (`mvn -f ticket-system/pom.xml -pl manage-revenue-ticket -am test`). Mô phỏng: `.claude/docs/proplem-business/0.8-seat-cancel-rebook.md` |

`/api/auth/logout` và `/refresh`: FE đã gọi nhưng BE chưa có. JWT stateless nên
logout có thể chỉ xoá token phía FE; refresh để Phase 4. Ghi rõ trong
`authService.js`, đừng để FE gọi 404 im lặng.

---

## Phase 1 — Admin: dữ liệu gốc

### 1.1 BusesRoutes (`pages/admin/BusesRoutes.vue`)
Design: `admin-buses-routes.md`, `admin-create-bus-modal.md`, `admin-create-route-modal.md`, `admin-delete-confirmation.md`

| Tính năng | FE hiện tại | BE hiện tại | Cần làm BE | Cần làm FE |
|---|---|---|---|---|
| List xe (phân trang) | Gọi `busService.getAll()`, fallback `BUSES_ROUTES_FALLBACK_BUSES` | `GET /api/bus?page&size` → `Page<Buses>` (entity) | Response DTO `BusResponse`; filter `status` | Đổi path, bỏ fallback khi API trả OK, map `PageResponse` |
| Tạo / sửa xe | Service có | `POST`, `PUT /api/bus/{id}` — trả `null` data, code 201 ở cả PUT | Validate `@Valid` (`plateNumber` unique, `capacity > 0`); trả object vừa tạo | Wire modal submit → store action → toast |
| Xoá xe | Service có | **Chưa có** | `DELETE /api/bus/{id}` — chặn nếu xe có trip `SCHEDULED/ONGOING`; soft-delete qua `status` | Dialog xác nhận dùng pattern chung |
| List tuyến | Gọi `routeService.getAll()`, fallback | **Chưa có GET** | `GET /api/route?page&size&status` + `GET /api/route/{id}` | Như list xe |
| Tạo / sửa / xoá tuyến | Service có | `POST`, `PUT` có; DELETE chưa | `DELETE /api/route/{id}` — chặn nếu còn trip tương lai; bỏ `System.out.println` | Wire modal |

Chưa có store cho bus/route — page gọi service trực tiếp. Theo quy ước repo
(page → store → service), thêm `stores/busRoute.js`.

### 1.2 UserManagement (`pages/admin/UserManagement.vue`)
Design: `admin-user-management.md`

| Tính năng | FE hiện tại | BE hiện tại | Cần làm BE | Cần làm FE |
|---|---|---|---|---|
| List user theo role, phân trang | `userStore.fetchAll`, fallback `USER_MANAGEMENT_FALLBACK_USERS` | **Không có** (`UserController` rỗng) | `GET /api/user?role&page&size&keyword` | Đổi path `/users` → `/user` |
| Chi tiết / sửa | Service có | Không có | `GET`, `PUT /api/user/{id}` (sửa `role`, profile) | Modal sửa |
| Khoá / mở khoá | Chưa có | Không có | `PUT /api/user/{id}/status` (`isActive`) | Toggle trên row |
| Xoá | `userStore.deleteUser` | Không có | **Soft-delete** (`isActive=false`) — user có FK từ `tickets` và `trips.driver_id` | Dùng dialog xác nhận |
| Tạo user | Service có | `POST /api/auth/register` | Tách `POST /api/user` (ADMIN tạo được DRIVER/COLLECTOR; register public chỉ cho CUSTOMER) | Form tạo |
| Bulk action | UI có | Không có | `(TODO/needs confirmation)` — hoãn | Ẩn nút tới khi chốt |

Toàn bộ endpoint `@RoleRequired(ADMIN)`. Sửa B11 trước, nếu không thì việc
phân quyền ở màn hình này là vô nghĩa.

### 1.3 TripsManagement (`pages/admin/TripsManagement.vue`)
Design: `admin-trips-management.md`, `admin-create-trip-modal.md`, `admin-schedule-trip-review.md`

| Tính năng | FE hiện tại | BE hiện tại | Cần làm BE | Cần làm FE |
|---|---|---|---|---|
| List chuyến + filter status/ngày/tuyến | `tripService.getAll()` (gọi thẳng service), fallback `TRIPS_MANAGEMENT_FALLBACK_TRIPS` | `GET /api/trip/scheduled?page&size` — chỉ SCHEDULED, trả `Map` | Đổi thành `GET /api/trip?status&routeId&from&to&page&size`, trả `TripResponse` | Dùng `tripStore.fetchAll`, filter bar |
| Wizard tạo chuyến 4 bước | Modal UI | `POST /api/trip` | Dropdown cần: `GET /api/route` (1.1), `GET /api/user?role=DRIVER` (1.2), `GET /api/bus?status=AVAILABLE` | Bước 1–3 load option, bước 4 submit |
| Check trùng lịch | — | Không có | Khi tạo/sửa: xe và tài xế không được có trip chồng thời gian (`departure < other.arrival AND arrival > other.departure`) | Hiện lỗi 409 ở bước Review |
| Sửa / huỷ chuyến | Service có | `PUT /api/trip/{id}` | `PATCH /api/trip/{id}/status` với state machine `SCHEDULED→ONGOING→COMPLETED`, `SCHEDULED→CANCELLED`; huỷ chuyến → huỷ vé liên quan | Nút action theo status |
| Xoá chuyến | Service có | Không có | Chỉ cho xoá khi chưa có vé; còn lại bắt buộc dùng CANCELLED | — |
| Doanh thu 1 chuyến | — | `GET /api/trip/{id}/revenue` | Không cần | Hiện trong drawer chi tiết |

---

## Phase 2 — Khách hàng: luồng đặt vé

### 2.1 TripView (`pages/user/TripView.vue`)
Design: `trip-search-results.md`

| Tính năng | FE hiện tại | BE hiện tại | Cần làm BE | Cần làm FE |
|---|---|---|---|---|
| Autocomplete điểm đi/đến | Static | Không có | `GET /api/route/locations` (distinct `startPoint`/`endPoint` của route ACTIVE), cache Redis TTL 1h | Combobox |
| Tìm chuyến | 7 TODO, card static `TRIP_VIEW_FALLBACK_TRIPS` | Không có | `GET /api/trip/search?from&to&date&page&size` → chỉ `SCHEDULED`, `departureTime > now`; trả `availableSeats` | `tripStore.search` → render list |
| Sort (giờ, giá) | UI có, chưa wire | — | Param `sort=departureTime,asc` (Spring `Pageable`) | Đổi sort → re-fetch |

`availableSeats` = `bus.capacity − count(tickets where trip_id=? and status != CANCELLED)`.
Tính trong 1 query `GROUP BY trip_id`, không N+1.

### 2.2 SeatView (`pages/user/SeatView.vue`) — màn hình phức tạp nhất
Design: `seat-selection-checkout.md`

| Tính năng | FE hiện tại | BE hiện tại | Cần làm BE | Cần làm FE |
|---|---|---|---|---|
| Sơ đồ ghế | Static `SEAT_VIEW_BOOKED_SEAT_NUMBERS = [1,4,7,...]` | Không có | `GET /api/trip/{id}/seats` → `{capacity, booked:[], held:[]}` | `seatStore.fetchByTrip`; state trống / đang chọn / đã bán / đang giữ |
| Giữ ghế khi chọn | — | Không có | `POST /api/trip/{id}/seats/{no}/hold` — Redis `SET seat:hold:{tripId}:{no} {userId} NX EX 600` | Gọi khi click ghế, hiện countdown 10 phút |
| Nhập thông tin hành khách | Form UI | — | — | Validate theo design doc |
| Đặt vé | `bookingStore.bookTicket` → `ticketService.book` → `POST /tickets` (sai path) | `POST /api/booking` → Kafka → consumer không làm gì | Xem thiết kế bên dưới | Nhận `bookingId`, chuyển sang màn thanh toán |

**Thiết kế booking (thay cho B3):**

```mermaid
sequenceDiagram
    participant FE as VueSPA
    participant BK as BookingService
    participant RD as RedisCluster
    participant KF as KafkaOrderEvents
    participant MR as ManageRevenueService
    participant DB as MySQL
    FE->>BK: POST /api/booking (tripId, seatNo, idempotencyKey)
    BK->>RD: GET seat:hold:tripId:seatNo == userId ?
    BK->>KF: BookingRequested(bookingId, key=tripId)
    BK-->>FE: 202 Accepted {bookingId}
    KF->>MR: consume
    MR->>DB: INSERT ticket PENDING (unique trip_id+seat_number, unique booking_id)
    MR->>RD: DEL seat:hold
    FE->>MR: GET /api/ticket/booking/{bookingId} (poll)
    MR-->>FE: PENDING | FAILED(reason)
```

- `customerId` lấy từ JWT, **không** nhận từ body — `TicketRequestDto` hiện cho
  client gửi `customerId`, `sellerId`, `price`, `status`, `issuedAt`. Giá lấy từ
  trip/route phía server.
- Partition key = `tripId` → mọi booking cùng chuyến đi vào 1 partition, xử lý
  tuần tự; unique constraint vẫn là lớp chặn cuối.
- Consumer idempotent qua unique `booking_id`: nhận trùng message → bắt
  `DataIntegrityViolationException` → bỏ qua.
- Consumer lỗi → retry 3 lần rồi DLT `order-events.DLT`; FE poll thấy `FAILED`.

**Mang sang từ 1.3** (lead review 1.3, 2026-10-06): giá vé `POST /api/booking` vẫn lấy từ body — phải do server
tính; `booking_ticket` chưa giữ ghế / kiểm ghế trước khi publish (S29 của 1.3 chỉ sửa danh tính + khoá tài khoản, D10:
chỉ CUSTOMER đặt cho chính mình).

### 2.3 QRConfirmPopup (`pages/user/QRConfirmPopup.vue`)
Design: `payment-booking-confirmation.md`

| Tính năng | FE hiện tại | BE hiện tại | Cần làm BE | Cần làm FE |
|---|---|---|---|---|
| Hiện tóm tắt vé | — | Không có `GET /api/ticket/{id}` | `GET /api/ticket/{id}` (chỉ chủ vé hoặc ADMIN) | Summary card |
| QR thanh toán | `paymentService.getQRCode` → `/payments/...` | Không có module payment | `(TODO/needs confirmation)`: cổng thanh toán nào? Tạm thời: QR tĩnh + admin xác nhận tay | Hiện QR |
| Xác nhận qua email | — | `EmailConfirmTicketConsumer` gửi link; `/api/ticket/email`, `/api/ticket/confirm` là stub `println` | Link email mang **token ký** (HMAC `ticketId+exp`), endpoint đọc token → `PENDING→SUCCESS`, idempotent | Trang kết quả |
| Hết hạn giữ vé | — | Không có | Job định kỳ: vé `PENDING` quá 15 phút → `CANCELLED` | Hiện trạng thái hết hạn |

**Mang sang từ 1.3** (B37 c): `EmailConfirmTicketConsumer` in cả vé + email bằng `System.out` → SLF4J, không log
email; link xác nhận phải mang token ký (đã ghi ở dòng "Xác nhận qua email").

### 2.4 MyTickets (`pages/user/MyTickets.vue`)
Design: `my-tickets.md`

| Tính năng | FE hiện tại | BE hiện tại | Cần làm BE | Cần làm FE |
|---|---|---|---|---|
| List vé của tôi theo tab (sắp đi / đã đi / đã huỷ) | `fetchMyTickets`, **fallback `MOCK_TICKETS` kể cả khi API lỗi** | Không có | `GET /api/ticket/me?tab&page&size` — `customerId` từ JWT | Bỏ fallback mock khi lỗi, hiện error state |
| Huỷ vé | `ticketService.cancel` → `PATCH /tickets/{id}/cancel` | Không có | `PATCH /api/ticket/{id}/cancel` — chỉ khi trip `SCHEDULED` và còn > N giờ trước giờ đi | Nút huỷ + dialog |
| Lý do hoàn tiền | UI có | Không có field | `(TODO/needs confirmation)` — hoãn | — |

**Mang sang từ 1.3** (B37 g, L28): `TicketService.cancelTicket` đã khoá chuyến trước khi đọc vé (S23) nhưng chưa kiểm
trạng thái chuyến (huỷ được vé `SUCCESS` của chuyến `COMPLETED`), và 2 lần huỷ đồng thời 2 vé cuối của cùng khách có
thể để khách kẹt `BOOKED` (cũng có ở `TripService.cancelTickets`) — khoá row khách khi reset trạng thái.

---

## Phase 3 — Báo cáo

### 3.1 DashboardView — gần sẵn sàng
BE `GET /api/admin/dashboard`, `GET /api/admin/revenue?period` đã có với DTO rõ
ràng, có `@RoleRequired(ADMIN)`. FE đã gọi qua `adminStore`. Việc còn lại: sửa
base URL (B1), thay KPI tĩnh `DASHBOARD_KPIS` bằng dữ liệu API, test với dữ liệu
thật sinh từ Phase 1–2.

### 3.2 RevenueReports
BE có 4 endpoint `/api/revenue/{report,by-route,by-date,top-customers}` — path FE
**đã khớp**. Việc còn lại:
- `ResponseEntity<?>` / `Map` → DTO riêng (`RevenueSummaryResponse`, …).
- `top-customers` trả key `staff` — tên sai nghĩa, đổi hoặc đổi tên endpoint.
- Nút xuất Excel → `GET /api/ticket/summary/excel` (sau khi khoá B8), dùng skill
  `frontend-integrate-download-api`.
- **Mang sang từ 1.3** (B35 a): cột `trips.revenue` không còn ai đọc / ghi (doanh thu chuyến = tổng vé `SUCCESS`, 1.3
  D6) — quyết định bỏ cột (migration) hay giữ cho báo cáo.

---

## Phase 4 — Phụ

| ID | Màn hình | Hiện trạng | Việc |
|---|---|---|---|
| 4.1 | ProfileView | Stub 12 dòng, không có design doc | Chạy `/clear-spec` trước; BE `GET/PUT /api/user/me` (dùng entity `Profile` đã có). Avatar: BE `PUT`/`GET /api/profile/avatar` đã có từ 4.1a — hợp đồng + ghi chú FE ở `.claude/references/backend/api/profile-avatar/endpoints.md`; **B38 b**: thêm ETag/Last-Modified cho GET khi FE hiển thị avatar |
| 4.1a | Avatar hồ sơ (MinIO) — **chỉ BE** (user tạo 2026-11-03; FE dựng sau cùng 4.1) | BE đã code nhưng chưa commit: `ProfileAvatarController` (`PUT`/`GET /api/profile/avatar`), `AvatarService`, `S3StorageConfig`, `MinioProperties`, `AvatarResponse`, AWS SDK S3 trong `manage-revenue-ticket/pom.xml`, 3 lớp test; cấu hình `minio.*` + multipart 2MB/3MB đã vào commit 0.3. Test tay 2026-11-02: lỗi 400/413/415 trả ProblemDetail của Spring, không có field `message` như các lỗi khác | Spec-review rồi hoàn thiện + commit phần BE: hợp đồng API, xử lý lỗi thống nhất, test; FE (upload/hiển thị ở ProfileView) làm ở 4.1 |
| 4.2 | TicketsAdmin | Stub 14 dòng, không có design doc | `/clear-spec`; BE `GET /api/ticket?tripId&status&page` + admin đổi status |
| 4.3 | Loyalty | FE service có, path lệch (`/loyalty-points` vs `/api/loyalty_point`); BE chỉ có POST/PUT, không có GET | Chốt rule tích điểm (hiện bị comment out trong `TicketService.createTicket`) trước khi làm; xử lý B20 (role + chủ sở hữu cho `/api/loyalty_point`, `createTicketByLoyalty`) |
| 4.4 | Salary | BE có `/api/salary`, `/api/base_salary`; FE chưa có page | Không có màn hình → để sau. API đã khoá ADMIN ở 0.5 (L12). **Từ 1.3** (B37 f): `BaseSalaryController` trả entity `BaseSalary` có `user` lazy → 500 khi `open-in-view=false`; trả DTO dựng trong transaction |
| 4.5 | RegisterPage | Chạy được; thiếu `fullName`, `phone` theo design | Thêm field vào `UserRequestDto` + lưu `Profile`. **Từ 1.3** (B37 b): `register` trả "Email already exists" → dò được email; thông báo trung tính + rate-limit |
| 4.6 | Thông báo ADMIN: ghế đã huỷ được đặt lại (N1) | 0.8 phát `SeatRebookedEvent`, `StaffNotificationService` rỗng (chỉ log); chưa có design doc, chưa có Firebase | Chạy `/clear-spec` trước; xem mục 4.6 bên dưới |


### 4.6 Thông báo ADMIN khi ghế đã huỷ được đặt lại (Firebase)

Nghiệp vụ (N1, chốt 2026-09-24): đặt hoặc đổi sang một ghế mà trên cùng chuyến ghế đó đã từng có
vé `CANCELLED` (mọi kiểu huỷ) → push Firebase cho **ADMIN** để admin **gọi cho người vừa đặt**.
Mô phỏng: `.claude/docs/proplem-business/0.8-seat-cancel-rebook.md`. Phụ thuộc 0.8 (event + stub),
2.2 (luồng đặt vé thật); huỷ vé từ UI cần 2.4 / 4.2.

| Tính năng | FE hiện tại | BE hiện tại | Cần làm BE | Cần làm FE |
|---|---|---|---|---|
| Nhận sự kiện | — | `SeatRebookedEvent` + `StaffNotificationService` (stub, 0.8) | Thay thân stub: lưu `staff_notifications` (migration mới: `id, type=SEAT_REBOOKED, trip_id, seat_number, ticket_id, customer_id, status NEW/CALLED, created_at`) rồi gửi FCM | — |
| Đăng ký thiết bị ADMIN | — | Không có | `POST /api/notification/device-token` (`@RoleRequired(ADMIN)`, bảng `device_tokens`: user_id, token unique, updated_at) | Sau khi ADMIN login: `firebase/messaging` xin quyền, lấy token, gọi API |
| Gửi push | — | Không có | Firebase Admin SDK; credentials qua biến môi trường `FIREBASE_CREDENTIALS_PATH` (chỉ tên); payload chỉ có id (không SĐT/tên); token hỏng → xoá | Service worker nhận push, hiện toast/notification |
| Danh sách thông báo | — | Không có | `GET /api/notification?status&page&size` → `PageResponse<StaffNotificationResponse>` (chuyến, ghế, tên + SĐT người vừa đặt từ `profiles`) | Chuông ở admin header (badge số `NEW`) + drawer danh sách |
| Đánh dấu đã gọi | — | Không có | `PATCH /api/notification/{id}/called` (`NEW → CALLED`, idempotent) | Nút "Đã gọi" trên từng dòng |

Endpoint trong `src/constants/`, service → store `notification` → component. Toàn bộ API
`@RoleRequired(ADMIN)`. Open: xem mục 3.


## Phase 5 — Hardening (sau Phase 2)

| ID | Task | Tầng | Size | DoD |
|---|---|---|---|---|
| 5.1 | Gom việc kỹ thuật còn lại từ 1.x–2.x (đề xuất ở lead review 1.3, user đồng ý 2026-10-06) | BE + FE | M | (a) B18 phần còn lại: 401/403 một dạng body; `JwtAuthFilter` chỉ bắt lỗi JWT, message cố định; handler 400/403/404 không echo message framework. (b) B37 c: lock timeout theo truy vấn khoá thay vì cả pool; CORS chỉ origin SPA; kiểm chạy prod với profile `prod`. (c) B35 c: múi giờ API theo câu hỏi mở mục 3. (d) B35 e: List View mặc định `from = hôm nay`, dropdown có tìm kiếm khi > 100. (e) B35 f/g + B37 e: e2e Playwright màn admin trips, reference doc `admin-*trip*`, test `open-in-view=false`, 403 thật qua interceptor cho `loyalty_reward`. (f) **B38 a, d, e** (từ 4.1a): giới hạn kích thước khi đọc avatar, `JwtAuthFilter` catch-all → 401 kèm `ex.getMessage()`, các test nhỏ của avatar/handler. Mỗi mục có test chứng minh; `mvn -f ticket-system/pom.xml test` + `npm run test:unit` xanh |

---

## Phase 6 — Production + CI/CD (song song Phase 2–5)

> **Mở lại từ 2026-11-16 (user)**, sau khi tạm dừng từ 2026-11-08 để làm `.claude/docs/plan/harness-dashboard-roadmap.md`. Làm tiếp từ 6.1 (spec review đã có: `.claude/docs/review/6.1-production-compose.md`, còn D1–D4 chờ chốt). 6.2 đã xong, giữ nguyên. Các quyết định đã chốt trước khi tạm dừng vẫn còn hiệu lực.

Thiết kế chi tiết, hiện trạng lỗi H1–H9, trade-off, debug production:
`.claude/docs/plan/plan-create-produc-cicd.md` (phase 1–7 trong file đó ↔ task
6.1–6.6 dưới đây). Mô hình (nhánh `develop_aws`, sửa 2026-12-07 — bỏ kế hoạch Oracle Cloud): VM1 = AWS EC2
(instance chưa chốt, câu hỏi mục 3; học trước trên floci local `localhost:4566`) chạy BE + hạ tầng bằng Docker Compose, FE trên Cloudflare Pages (đổi từ Vercel 2026-10-28), image trên GHCR.

Quy ước riêng cho Phase 6:
- `plan-task` được sửa `ticket-system/Infrastructure/`, `ticket-system/.github/workflows/`,
  `booking_ticket_vue/.github/workflows/` cho các task này.
- Việc trên VM, GitHub settings (Environment, branch protection, secrets), Cloudflare Pages,
  domain do **user** làm theo runbook Claude viết. Claude không đọc/ghi `.env`, không
  đưa secret vào repo hay log workflow.

| ID | Task | Tầng | Size | DoD |
|---|---|---|---|---|
| 6.1 | Compose production chạy đúng trên 1 máy (H1, H6, H7) | Infra | M | `Infrastructure/docker-compose.prod.yml` gốc dùng `include:` (mysql, kafka, redis-cluster, kong, minio, app, tls) thay `docker-compose.prod.override.yml` (xoá file cũ sau khi file mới chạy, giữ `mem_limit`/heap). App: `image: ghcr.io/<owner>/ticket-system-<module>:${IMAGE_TAG:-latest}`, healthcheck `/actuator/health/readiness`, `stop_grace_period: 40s` + `server.shutdown=graceful`, `depends_on: condition: service_healthy`. Mọi service: log `json-file` 10m×3, `restart: unless-stopped`; port nội bộ (3306, 9092–9094, 7001–7006, 8001, MinIO) bind `127.0.0.1`, chỉ NGINX publish 80/443; tổng `mem_limit` ≤ RAM VM (câu hỏi mục 3). Object storage (`Infrastructure/minio/`): **đã làm 2026-10-07; compose local (`minio/`, `MINIO_URL` trong `app/docker-compose.yml`) commit ở 4.1a (2026-11-03), 6.1 chỉ còn phần prod bên dưới** — (1) script init tách ra `minio/init.sh` (`set -eu`, kiểm đầu vào trước: key app ≠ root, secret ≥ 8 ký tự; bước lỗi → exit ≠ 0; trước: `… \|\| true` nuốt mọi lỗi); (2) user app chỉ có policy `app-<bucket>` (List/Get/Put/Delete trên đúng bucket), gỡ `readwrite` cũ; (3) `minio.url` mặc định `localhost:9010` (9000 là kafka-ui); (4) image: `minio/minio` + `minio/mc` đã bị gỡ khỏi Docker Hub và quay.io → **user chọn `pgsty/minio:RELEASE.2026-08-04T00-00-00Z` + `pgsty/mc:RELEASE.2026-09-16T00-00-00Z`** (bản build lại của bên thứ ba, Pigsty; có `linux/arm64`, kiểm 2026-10-13). Đã chạy local 2026-10-07: `minio` healthy, `minio-init` exit 0, tạo bucket + policy `app-user-avatars` + gắn cho user app. **Root key MinIO (từ 4.1a):** `MINIO_ROOT_USER`/`MINIO_ROOT_PASSWORD` chỉ nằm trong `ticket-system/.env.minio` (không trong `.env` mà `app/` nạp cả file) → khi `include:` minio, truyền **2 `--env-file`** (`.env` + `.env.minio`) để chỉ thay `${...}`; không dùng `env_file:` cho minio (sẽ nạp cả `.env` vào container MinIO) và không gộp root key về `.env`. **B38 c**: `booking-service` không cần key app MinIO → tách env theo service. **Còn phải làm trong 6.1:** pin digest trong `.env` prod (`MINIO_IMAGE=pgsty/minio@sha256:b6bfe723…2372`, `MINIO_MC_IMAGE=pgsty/mc@sha256:cfc83108…34dd` — lấy đủ bằng `docker buildx imagetools inspect`); kiểm init chạy lần 2 vẫn exit 0, sai root password → exit ≠ 0; user app ghi/đọc/xoá được trong bucket nhưng không tạo được bucket khác và không gọi được admin API. Kiểm: `docker compose -f docker-compose.prod.yml config` sạch; local `up -d --wait` → mọi container `healthy`; gọi 1 API qua Kong `:8000` OK |
| 6.2 | CI/CD frontend (H9) — **chỉ FE** (user chốt 2026-11-03; BE dời sang 6.2b) | CI | S | FE `booking_ticket_vue/.github/workflows/ci.yml`: `pull_request` + push `main`/`develop`, Node 22 + cache npm, `npm ci` → `npm run test:unit -- --run` → `npm run build` (không có script `lint`). CD bằng Cloudflare Pages Git integration (user nối repo trong dashboard: production branch `main`, preview mỗi PR/branch, build `npm run build`, output `dist`, `NODE_VERSION=22`; `VITE_KONG_API_URL=https://api.example.com/api` giữ chỗ, giá trị thật đặt ở 6.4; không cần file cấu hình SPA — Pages tự fallback `index.html`). User bật branch protection `develop` và `main` bắt buộc check `build-test`. Kiểm: PR FE cố ý fail test → bị chặn merge; PR xanh → merge được và có preview deploy trên Pages |
| 6.2b | CI backend (H4) — **làm sau khi có VM** (user chốt 2026-11-03: workflow BE gắn liền `build-push`/`deploy-vm1`, chờ VM để làm và kiểm một lần) | CI | S | BE `ci-cd.yml`: trigger `pull_request` (không lọc `paths`, tránh required check chờ mãi) + push `main`/`develop` với `paths` thêm `Infrastructure/**`, `.github/workflows/**`; `setup-java` `cache: maven`; `mvn -B -ntp verify` (Testcontainers — đã kiểm 2026-11-03 chạy được không cần hạ tầng local); upload `surefire-reports` khi fail; `build-push`/`deploy-vm1` chỉ chạy khi push `main`, `packages: write` chỉ ở job `build-push`. Chi tiết: `.claude/docs/review/6.2-ci-cd-frontend.md` mục 4. Kiểm: PR BE cố ý fail test → bị chặn merge |
| 6.3 | Build & push image ARM64, tag theo SHA (H2, H3) | CI | S | Job build-push chạy trên runner `ubuntu-24.04-arm` (hoặc buildx + QEMU), `platforms: linux/arm64`, tag `${{ github.sha }}` + `latest`, cache `type=gha`; chỉ chạy khi push `main`, PR không push image. Kiểm: `docker manifest inspect ghcr.io/<owner>/ticket-system-booking_ticket:<sha>` có `arm64` |
| 6.4 | Chuẩn bị VM1 + domain + TLS + backup (H8) | Infra (tay trên VM) | M | Claude viết runbook + script; user chạy trên VM: user `deploy` SSH key-only (tắt password/root); Docker + Compose ≥ 2.20; Security Group EC2 chỉ mở 22/80/443; swap 2GB; `.env` quyền 600 tạo tay; `docker login ghcr.io` (PAT `read:packages`); certbot + cron renew; `tls/nginx.conf` đổi `your-domain.com` → `api.<domain>`; Kong plugin `cors` cho origin SPA (khớp 5.1 b); Cloudflare Pages (project + `NODE_VERSION` đã có từ 6.2): đổi `VITE_KONG_API_URL` từ giá trị giữ chỗ sang `https://api.<domain>/api` rồi Retry deployment, gắn custom domain `<domain>`; Preview không dùng URL API thật kèm CORS wildcard `*.pages.dev`; Redis cluster init; cron `mysqldump --single-transaction` hằng ngày → S3, giữ 7–14 bản. Kiểm: `https://api.<domain>/api/booking/actuator/health` 200 với cert hợp lệ; từ ngoài VM các port 3306/9092/7001/8001 đóng; restore 1 bản backup vào MySQL tạm thành công |
| 6.5 | CD: deploy có kiểm chứng + rollback (H5) | CI + Infra | M | `Infrastructure/deploy.sh <sha>`: lưu `.previous_sha` → `IMAGE_TAG=<sha> docker compose pull` → `up -d --wait --wait-timeout 180` (app services) → smoke test qua Kong (health + 1 GET public) → fail thì quay về SHA cũ + exit 1, xong thì ghi `.current_sha` + `docker image prune --filter until=168h`. Workflow chỉ SSH gọi script; `concurrency: deploy-prod` (không cancel), `environment: production` + required reviewer, `workflow_dispatch` input `sha` để rollback. Migration Flyway từ đây theo expand/contract (rollback image không rollback schema). Kiểm: deploy SHA tốt → job xanh; SHA cố ý hỏng health → job đỏ và VM vẫn chạy SHA cũ; rollback qua `workflow_dispatch` OK |
| 6.6 | Observability tối thiểu | BE + Infra | S | `/actuator/prometheus` chỉ nội bộ (không route qua Kong public); uptime check ngoài VM gọi health mỗi 1–5 phút → báo khi down; cron cảnh báo đĩa > 80%; `X-Request-ID` từ Kong có trong log pattern cả 2 service (nếu 2.2 chưa làm). Kiểm: tắt 1 app → nhận cảnh báo ≤ 5 phút; log 1 request có requestId khớp header; `/actuator/prometheus` qua domain public → 404/403 |

Thứ tự: 6.1, 6.2 (FE) làm ngay được; 6.4 cần chốt domain; 6.2b (CI BE) sau 6.4
(user chốt 2026-11-03); 6.3 sau 6.2b vì cùng file workflow BE; 6.5 cần 6.1 + 6.3 +
6.4; 6.6 sau 6.5.

---

## 2. Trade-off

**(a) Tại sao async (Kafka + Redis hold) cho booking thay vì `POST /api/ticket` đồng bộ.**
Đồng bộ đơn giản hơn nhiều: 1 transaction, unique constraint, trả kết quả ngay —
và `POST /api/ticket` đã tồn tại. Chọn async chỉ vì kiến trúc repo đã tách
`booking_ticket` + Kafka với mục tiêu học event-driven; Redis hold bù lại nhược
điểm lớn nhất của async (user không biết ghế còn hay không cho tới khi consumer
chạy). Nếu mục tiêu chuyển sang "chạy được sớm nhất", làm đồng bộ trước rồi tách
sau — unique constraint và seat map API vẫn dùng lại được y nguyên.

**(b) Edge case chính.**
- Redis node chết giữa lúc giữ ghế → hold mất, 2 user cùng gửi booking →
  unique `(trip_id, seat_number)` chặn người thứ 2, poll thấy `FAILED`.
- Kafka chậm / consumer lag → FE poll timeout: FE poll tối đa 30s rồi hiện
  "đang xử lý, kiểm tra ở Vé của tôi", không hiện lỗi giả.
- Hold hết hạn trong lúc user nhập form → `POST /api/booking` trả 409, FE quay
  lại sơ đồ ghế.
- Admin huỷ chuyến khi có vé `PENDING` trong Kafka → consumer phải check trip
  status trước khi insert.

**(c) Debug / trace.**
- Kong đã gắn `X-Request-ID` (plugin `correlation-id`) → đưa vào MDC ở cả 2
  service và vào Kafka header, log `bookingId` + `requestId` ở mọi bước.
- Metric: consumer lag `order-events` theo group `booking-group`; số booking
  `FAILED` theo lý do (`SEAT_TAKEN`, `HOLD_EXPIRED`, `TRIP_NOT_SCHEDULED`); số
  message vào DLT.
- Thay toàn bộ `System.out.println` trong `RevenueConsumer`, `TicketController`,
  `RouteController` bằng SLF4J.

---

## 3. Mở — cần chốt trước khi code phần liên quan

| Câu hỏi | Chặn |
|---|---|
| Rule "khách đã BOOKED không được đặt tiếp" là nghiệp vụ hay bug? (B5) | 2.2 |
| Thanh toán thật (VNPay/MoMo) hay xác nhận tay / qua email? | 2.3 |
| Huỷ vé trước giờ đi bao lâu? Có hoàn tiền không? | 2.4 |
| Bulk action ở UserManagement gồm những gì? | 1.2 |
| Múi giờ của API: `LocalDateTime` không offset hiện được hiểu theo giờ JVM; chốt `Asia/Ho_Chi_Minh` và từ chối giờ có offset? (B35 c) | 5.1 |
| Loyalty: bao nhiêu vé = 1 điểm, dùng điểm đổi gì? | Phase 4 |
| Firebase project + service account; có lưu lịch sử thông báo không; ADMIN offline thì xử lý thế nào; có ghi kết quả cuộc gọi không? | 4.6 |
| **Đã chốt 2026-11-04 (user):** domain `.id.vn` (tên chưa chốt). DNS thử đưa về Cloudflare; không được thì giữ DNS ở nhà đăng ký và FE dùng `www.<domain>`. Các bước đăng ký domain viết lại ở 6.4 (sub-plan cũ gắn Oracle đã xoá trên nhánh `develop_aws`) | — |
| **Mở (nhánh `develop_aws`, 2026-12-07):** EC2 instance cho VM1 — loại, RAM, ARM64 (Graviton) hay amd64, region. Compose prod của 6.1 đặt tổng `mem_limit` ~9.1GB (từng tính cho VM 18GB) → cần instance ≥ 16GB, hoặc giảm `mem_limit`/bỏ bớt Redis node, Kafka broker. Có cần VM2 (k3s sandbox) không. Quyết định Oracle cũ (A1 3 OCPU / 18GB + 1 OCPU / 6GB, không PAYG) đã bỏ | 6.4 |
| **Đã chốt 2026-10-07 (user):** dùng `pgsty/minio` + `pgsty/mc` (bản build lại của bên thứ ba, có ARM64), pin digest ở prod. Rủi ro chấp nhận: phụ thuộc bên thứ ba tiếp tục build và vá; BE viết theo API S3 chuẩn để vẫn đổi được sang Garage/SeaweedFS/RustFS | — |
| Trả file cho browser: stream qua BE (đề xuất, storage không public) hay presigned URL? | tính năng upload |
| **Đã chốt 2026-09-28 (user): cả hai.** Code/debug: BE chạy trong IntelliJ, Kong dùng `Infrastructure/kong/kong.dev.yml` (target `host.docker.internal:8081/8082`): `docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --force-recreate`. Kiểm tích hợp/triển khai: BE chạy bằng `Infrastructure/app/docker-compose.yml`, Kong dùng `kong.yml`: `docker compose up -d --force-recreate`. Không chạy đồng thời 2 kiểu. Actuator (readiness `readinessState,db,redis`) chuyển lên `application.properties` gốc để profile mặc định của IntelliJ cũng có `/actuator/health/readiness` | — |
