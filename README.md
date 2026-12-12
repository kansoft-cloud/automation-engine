# Automation Engine Node

Bộ cài đặt chính thức cho **Automation Engine Node** (macOS, Linux, Windows).

## Cài đặt nhanh

### macOS / Linux

```bash
curl -fsSL https://raw.githubusercontent.com/kansoft-cloud/automation-engine/main/install.sh | bash
```

- Thư mục cài đặt mặc định: `./automation-engine` (ngay tại thư mục đang đứng chạy lệnh)
- Bộ cài tự tạo symlink `/usr/local/bin/ae-node` (hoặc thêm vào `PATH`) để gọi trực tiếp `ae-node` từ bất kỳ đâu:

```bash
ae-node          # chạy trực tiếp trên terminal
ae-node start    # chạy ngầm dạng service (tự chạy lại khi mở máy)
ae-node stop     # dừng service
ae-node status   # xem trạng thái service
```

### Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/kansoft-cloud/automation-engine/main/install.ps1 | iex
```

### Windows (CMD)

```bat
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/kansoft-cloud/automation-engine/main/install.ps1 | iex"
```

- Thư mục cài đặt mặc định: `.\automation-engine` (ngay tại thư mục đang đứng mở PowerShell/CMD)
- Bộ cài tự thêm vào User `PATH`. Mở cửa sổ PowerShell/CMD mới và chạy:

```powershell
ae-node          # chạy trực tiếp trên terminal
ae-node start    # chạy ngầm dạng service (tự chạy lại khi mở máy)
ae-node stop     # dừng service
ae-node status   # xem trạng thái service
```

## Truy cập & Cấu hình

- Sau khi khởi chạy, mở trình duyệt tại: **http://ae.local:8080** (hoặc `http://<IP-máy>:8080`).
- File cấu hình `.env` và dữ liệu `data/` nằm ngay trong thư mục `automation-engine/` vừa cài.
- Bộ cài giữ nguyên file mẫu `env.example` (và tự tạo `.env` nếu chưa có). Nếu muốn tự tạo lại `.env` từ file mẫu:
  - macOS / Linux: `cp ./automation-engine/env.example ./automation-engine/.env`
  - Windows (PowerShell): `Copy-Item .\automation-engine\env.example .\automation-engine\.env`
  - Windows (CMD): `copy .\automation-engine\env.example .\automation-engine\.env`
- Để gỡ service, symlink và `PATH`: chạy `ae-node uninstall` (dữ liệu `data/` vẫn được giữ lại).
- Để link/PATH lại sau khi gỡ: chạy `./automation-engine/ae-node install` (hoặc `.\automation-engine\ae-node.exe install` trên Windows).
- Để đổi port (vd `PORT=80`), tên node, hoặc kết nối Cloud, sửa file `.env` rồi khởi động lại node (`ae-node restart`).

## Cập nhật phiên bản mới

Chạy lại đúng lệnh cài đặt ở trên. Bộ cài sẽ cập nhật binary mới, kiểm tra SHA256 và **giữ nguyên file `.env` cùng thư mục `data/`** hiện có.

### Cài phiên bản cụ thể

- macOS / Linux:

```bash
AE_VERSION=v1.0.0 curl -fsSL https://raw.githubusercontent.com/kansoft-cloud/automation-engine/main/install.sh | AE_VERSION=v1.0.0 bash
```

- Windows (PowerShell):

```powershell
$env:AE_VERSION="v1.0.0"; irm https://raw.githubusercontent.com/kansoft-cloud/automation-engine/main/install.ps1 | iex
```
