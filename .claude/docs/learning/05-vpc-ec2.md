# 05 — VPC + Security Group + EC2 (thay VM1)

Bước 5 trong `.claude/docs/plan/aws-floci-learning.md`. Thang điểm: [README.md](README.md).

## Kiến thức cốt lõi

- **VPC**: mạng riêng (CIDR, vd `10.0.0.0/16`). **Subnet** nằm trong 1 AZ. Subnet **public** = route table có
  `0.0.0.0/0 → Internet Gateway`; **private** = không có (ra ngoài qua NAT Gateway nếu cần).
- **Security Group**: firewall gắn vào ENI/instance, **stateful** (cho vào thì response tự được ra), chỉ có
  rule *allow*; nguồn có thể là CIDR hoặc **SG khác**. **NACL**: gắn vào subnet, stateless, có allow + deny.
- **EC2**: AMI (image OS), instance type (CPU/RAM, `t4g`/`m7g`/`r7g` = Graviton ARM64), key pair (SSH),
  **user data** (script chạy lần đầu boot), EBS (ổ đĩa), instance profile (role).
- Public IP vs Elastic IP (IP tĩnh). Mất instance không có Elastic IP → đổi IP → đổi DNS.

## Liên hệ dự án

- `DEPLOYMENT.md` mục 0: VM1, Security Group chỉ mở 22/80/443.
- `*/docker-compose.prod.yml`: mọi cổng nội bộ bind `127.0.0.1` (3306, 9092–9094, 7001–7006, 8000) — lớp
  bảo vệ thứ hai, vì Docker publish port **bỏ qua** firewall host (iptables `INPUT`).
- Compose prod cần ~9.1GB `mem_limit` → instance ≥ 16GB (câu hỏi mở ở `screen-feature-plan.md` mục 3).

## floci khác AWS thật

- EC2 chạy thật thành container `amazonlinux:2` (`floci-ec2-i-…`), IP `172.17.x` của Docker bridge.
- VPC/subnet/SG là **bản ghi**: container không nằm trong `10.0.x` → SG có thể **không chặn thật**. Bài tập có
  mục "Kiểm floci" để xác nhận.

## Lỗi hay gặp

- Mở 22 từ `0.0.0.0/0` → bị dò SSH liên tục. Giới hạn theo IP của bạn.
- Đặt DB ở subnet public "cho dễ kết nối".
- Dùng CIDR thay vì tham chiếu SG → đổi IP là hỏng rule.
- Quên rằng SG không chặn được cổng Docker publish trên chính host đó — chỉ chặn từ ngoài vào.

## Gợi ý theo thang (bài tập: `sg-app` nhận 8081–8082 chỉ từ `sg-web`)

1. Khái niệm: VPC User Guide, "Security group rules" — mục nguồn là security group khác.
2. Hướng: dùng `authorize-security-group-ingress` với `--ip-permissions` thay vì `--cidr`.
3. Chỗ sai hay gặp: khoá JSON là `UserIdGroupPairs` (danh sách có `GroupId`), không phải `IpRanges`.
4. Ví dụ khác: `aws ec2 authorize-security-group-ingress help` có ví dụ "from another security group".

## Câu hỏi kiểm tra

1. Vì sao để MySQL/Redis/Kafka ở subnet private? Cổng nào của dự án được phép ra Internet?
2. SG "stateful" nghĩa là gì — có cần rule outbound cho response không?
3. floci không chặn cổng theo SG: bài học nào vẫn đúng trên AWS thật, cái nào chưa kiểm được?

## Tiêu chí chấm riêng

- Làm: `describe-security-groups` có `UserIdGroupPairs` trỏ `sg-web`; EC2 `running`; có kết quả "Kiểm floci".
- Hiểu: vẽ được (bằng chữ) đường request Internet → IGW → subnet public → SG → instance.

## Bạn tự tóm tắt (3 câu, chỉ bạn viết)

-

## Nhật ký đánh giá

| Ngày | Việc | Mức gợi ý | Kết quả + bằng chứng | Điểm | Nhận xét (làm tốt · còn hổng · làm tiếp) |
|---|---|---|---|---|---|
