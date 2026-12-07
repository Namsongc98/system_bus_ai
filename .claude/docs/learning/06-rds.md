# 06 — RDS MySQL (thay `Infrastructure/mysql/`)

Bước 6 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **Managed DB**: AWS lo cài đặt, vá, backup tự động (point-in-time restore), Multi-AZ failover; bạn mất quyền
  SSH vào máy DB và chỉ chỉnh qua **parameter group**.
- **DB subnet group**: các subnet (private) RDS được đặt vào; **endpoint** là DNS, không phải IP cố định.
- **Snapshot** (toàn bộ instance, khôi phục ra instance **mới**) vs `mysqldump` (logic, khôi phục từng bảng).
- Instance class (`db.t3.micro`…), storage (gp3), `--port`, `--master-username/password`
  (thật: nên để Secrets Manager quản lý).

## Liên hệ dự án

- `Infrastructure/mysql/docker-compose.prod.yml`: container MySQL, volume có tên `system-bus_mysql-data`,
  `innodb-buffer-pool-size=768M`, `max-connections=150`, `MYSQL_ROOT_PASSWORD` = `DB_PASSWORD`.
- **Flyway chỉ chạy ở `manage-revenue-ticket`**; booking dùng `ddl-auto=validate` và chờ manage-revenue healthy
  (`app/docker-compose.prod.yml`) — vì thế DB mới phải để manage-revenue lên trước.
- Backup 6.4: `mysqldump --single-transaction` hằng ngày.

## floci đã kiểm (2026-12-07)

- `create-db-instance --engine mysql` tạo container `mysql:8.0.36`, `available` sau ~10s.
- Endpoint báo cổng `7001` (trùng `redis-node-1` của stack dev) → luôn đặt `--port 3307`.
- `describe-db-engine-versions` → `UnsupportedOperation`.

## Lỗi hay gặp

- Dùng mật khẩu thật trong lệnh thử (lưu vào shell history).
- Chạy booking trước manage-revenue trên DB trống → validate thất bại vì chưa có bảng.
- Nghĩ khôi phục snapshot là "ghi đè" DB đang chạy — thực ra tạo instance mới, phải đổi endpoint.

## Gợi ý theo thang (bài tập: `create-db-instance` + lấy endpoint bằng `--query`)

1. Khái niệm: RDS User Guide, "Creating an Amazon RDS DB instance"; JMESPath trong AWS CLI ("Filtering output").
2. Hướng: các tham số bắt buộc là định danh, engine, class, user/mật khẩu, dung lượng; endpoint nằm trong `DBInstances[0].Endpoint`.
3. Chỗ sai hay gặp: thiếu `--allocated-storage` hoặc quên `--port 3307`.
4. Ví dụ khác: lệnh `describe-instances --query 'Reservations[0].Instances[0].PrivateIpAddress'` ở bước 5.

## Câu hỏi kiểm tra

1. RDS so với MySQL container: bạn được gì, mất gì (chi phí, quyền, cấu hình `my.cnf`)?
2. Vì sao booking không được tự tạo schema khi chạy lên RDS mới?
3. Snapshot RDS khác `mysqldump` thế nào khi chỉ cần khôi phục 1 bảng?

## Tiêu chí chấm riêng

- Làm: Flyway log "Successfully applied N migrations" trên DB floci; đã xoá instance.
- Debug: nếu không kết nối được, tự kiểm cổng/endpoint trước khi hỏi.

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
