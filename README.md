# Automation Engine Node

Bộ cài đặt chính thức cho **Automation Engine Node** (macOS, Linux, Windows).

## Cài đặt nhanh

### macOS / Linux

```bash
curl -fsSL https://raw.githubusercontent.com/kansoft-cloud/automation-engine/main/install.sh | bash
```

- Thư mục cài đặt mặc định: `./automation-engine` (ngay tại thư mục đang đứng chạy lệnh)
- Chạy node:

```bash
./automation-engine/ae-node
# hoặc nếu đã symlink vào /usr/local/bin:
ae-node
```

### Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/kansoft-cloud/automation-engine/main/install.ps1 | iex
```

### Windows (CMD)

```bat
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/kansoft-cloud/automation-engine/main/install.ps1 | iex"
```

- Thư mục cài đặt mặc định: `.\automation-engine` (ngay tại thư mục đang đứng mở PowerShell)
- Chạy node:

```powershell
.\automation-engine\ae-node.exe
# hoặc mở cửa sổ PowerShell/Terminal mới và chạy:
ae-node.exe
```

## Truy cập & Cấu hình

- Sau khi khởi chạy, mở trình duyệt tại: **http://ae.local:8080** (hoặc `http://<IP-máy>:8080`).
- File cấu hình `.env` và dữ liệu `data/` nằm ngay trong thư mục `automation-engine/` vừa cài.
- Bộ cài giữ nguyên file mẫu `env.example` (và tự tạo `.env` nếu chưa có). Nếu muốn tự tạo lại `.env` từ file mẫu:
  - macOS / Linux: `cp ./automation-engine/env.example ./automation-engine/.env`
  - Windows (PowerShell): `Copy-Item .\automation-engine\env.example .\automation-engine\.env`
  - Windows (CMD): `copy .\automation-engine\env.example .\automation-engine\.env`
- Để đổi port (vd `PORT=80`), tên node, hoặc kết nối Cloud, sửa file `.env` rồi khởi động lại node.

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
