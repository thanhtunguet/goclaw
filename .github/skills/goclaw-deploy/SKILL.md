---
name: goclaw-deploy
description: 'Triển khai GoClaw lên server Linux qua SSH: kiểm tra service native, nginx frontend source, backup, deploy binary+migrations+web, migrate an toàn và verify. Dùng khi cần release nhanh, rollback-friendly, và không đọc trực tiếp .env của user chạy service.'
argument-hint: 'server, frontend artifact dir (optional), binary dir (optional), binary name/path (optional)'
---

# GoClaw Deploy To Server

## Mục tiêu
Chuẩn hóa quy trình deploy GoClaw lên server (native daemon + nginx), đảm bảo:
- Có backup trước khi ghi đè
- Chạy migration an toàn bằng user service (`goclaw`) hoặc root
- Không đọc trực tiếp file `.env` trong home của `goclaw`
- Chốt verify sau deploy rõ ràng
- Luôn báo đường dẫn backup ở cuối; chỉ xóa backup khi người dùng yêu cầu

## Khi nào dùng
Dùng skill này khi user yêu cầu:
- Deploy bản mới của GoClaw lên VPS/server qua SSH
- Cập nhật binary, migrations, frontend static files
- Chạy migrate và restart systemd service
- Xác định frontend đang serve bởi nginx từ docker hay thư mục native

Trigger keywords:
- deploy goclaw, release goclaw, ssh deploy, migrate up, update binary, update frontend

## Input và mặc định
- `server` (bắt buộc): ví dụ `root@your-server-ip`
- `frontendArtifactDir` (tùy chọn): mặc định `ui/web/dist`
- `binaryDir` (tùy chọn): mặc định `goclaw-linux-amd64`
- `binaryFile` (tùy chọn): mặc định `${binaryDir}/goclaw`
- `migrationSourceDir` (mặc định cố định): `migrations` (source code repo)

## Quy trình

### 1) Preflight local artifacts
1. Xác nhận local có đủ artifact:
   - Binary: `${binaryFile}`
   - Migrations source: `migrations/`
   - Frontend dist: `${frontendArtifactDir}/`
2. In kích thước artifact (`du -sh`) để user kiểm tra nhanh.
3. Nếu thiếu artifact, dừng và báo rõ file/path thiếu.

### 2) Khảo sát remote runtime (read-only)
1. SSH vào server, kiểm tra service:
   - `systemctl status goclaw --no-pager -l`
   - `systemctl cat goclaw`
   - `systemctl show goclaw -p ExecStart -p User -p EnvironmentFile -p WorkingDirectory -p FragmentPath`
2. Xác định binary thực tế đang chạy và user chạy service.
3. Kiểm tra nginx serve frontend từ đâu:
   - `nginx -t`
   - `nginx -T` và tìm `root`, `alias`, `proxy_pass`
4. Kiểm tra docker có container frontend/nginx không:
   - `docker ps`
5. Kết luận rõ:
   - Service native hay container
   - Frontend từ docker hay thư mục native

### 3) Quyết định đường dẫn deploy
Dựa vào bước 2:
- Binary target thường là `/home/goclaw/bin/goclaw`
- Migrations target thường là `/home/goclaw/migrations`
- Frontend target thường là nginx root (ví dụ `/var/www/goclaw`)

Nếu đường dẫn khác, luôn ưu tiên theo config runtime thực tế trên server.

### 4) Dừng service + backup bắt buộc
1. Dừng service: `systemctl stop goclaw`
2. Tạo timestamp: `TS=$(date +%Y%m%d-%H%M%S)`
3. Backup trước khi ghi đè, ví dụ:
   - `/home/goclaw/backup/$TS/bin/goclaw`
   - `/home/goclaw/backup/$TS/migrations/`
   - `/home/goclaw/backup/$TS/web/`
4. Báo rõ backup path cho user ngay khi backup xong.

### 5) Deploy binary + migrations + frontend
1. Upload binary mới (atomic):
   - Copy lên file tạm `.../goclaw.new`
   - `install -m 755 -o goclaw -g goclaw .../goclaw.new .../goclaw`
2. Sync migrations từ `migrations/` source code local lên migrations target remote (không lấy từ build artifact trừ khi user yêu cầu override).
3. Sync frontend từ `${frontendArtifactDir}/` lên frontend target.
4. Set ownership/permission phù hợp theo từng path.

### 6) Run migration an toàn (không đọc trực tiếp .env)
Ưu tiên chạy bằng user service với `systemd-run`:
```bash
systemd-run --wait --collect --pipe \
  -p User=goclaw \
  -p WorkingDirectory=/home/goclaw \
  -p EnvironmentFile=/home/goclaw/.env \
  /home/goclaw/bin/goclaw migrate up
```

Lưu ý:
- Không `cat /home/goclaw/.env` hoặc đọc trực tiếp nội dung secret.
- Nếu user yêu cầu, có thể migrate bằng root, nhưng vẫn không đọc trực tiếp `.env`.

### 7) Start service + verify
1. `systemctl start goclaw`
2. Verify trạng thái:
   - `systemctl is-active goclaw`
   - `systemctl status goclaw --no-pager -l`
3. Verify binary đúng artifact (khuyến nghị SHA256 local/remote).
4. Verify frontend đã cập nhật (timestamp/file list hoặc HTTP check nếu có endpoint).

### 8) Báo cáo kết quả
Bắt buộc report:
- Service path, user, ExecStart
- Frontend serve mode (docker/native) + path
- Migration result (version/dirty nếu có)
- Backup path đầy đủ
- Checklist pass/fail sau deploy

### 9) Cleanup backup (chỉ khi user yêu cầu)
- Mặc định: giữ backup để rollback.
- Chỉ xóa backup khi user nói rõ (ví dụ: "xóa backup").
- Khi xóa, báo dung lượng trước/sau và backup còn lại.

## Decision points / nhánh xử lý
- Nếu service không phải `goclaw`, tìm đúng unit rồi xác nhận lại với user trước khi deploy.
- Nếu nginx serve từ docker container, deploy frontend vào volume/container path tương ứng thay vì `/var/www/...`.
- Nếu thiếu `rsync` remote, cài `rsync` hoặc fallback `scp + tar`.
- Nếu migration fail:
  - Không xóa backup
  - Giữ service ở trạng thái an toàn
  - Báo lỗi và đề xuất rollback từ backup path

## Tiêu chí hoàn thành
- Binary mới được đặt đúng target và chạy được
- Migration chạy thành công
- Service active sau restart
- Frontend được cập nhật đúng target serve path
- Backup path đã được báo rõ
- Không đọc trực tiếp `.env` của user `goclaw`

## Prompt mẫu
- `/goclaw-deploy server=root@your-server-ip`
- `/goclaw-deploy server=root@your-server-ip frontendArtifactDir=ui/web/dist`
- `/goclaw-deploy server=root@your-server-ip binaryDir=release/linux-amd64`
- `/goclaw-deploy server=root@your-server-ip frontendArtifactDir=ui/web/dist binaryDir=goclaw-linux-amd64`
