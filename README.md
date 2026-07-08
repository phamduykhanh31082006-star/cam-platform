# CAM V0.1

Nền tảng khởi đầu cho hệ thống camera phát hiện ngã, được tổ chức theo mô hình monorepo.

## Phạm vi V0.1

- Web admin có giao diện nền tảng và trang xem camera trực tiếp.
- Hỗ trợ webcam máy tính và camera trước/sau của điện thoại qua trình duyệt.
- Edge Agent có kiến trúc nguồn video thống nhất.
- Vision Core độc lập với loại camera.
- Có kiểm thử Python cơ bản và quy tắc kiến trúc rõ ràng.

> V0.1 chưa chứa mô hình phát hiện ngã thực tế. Lõi Vision hiện là pipeline khung để tích hợp YOLO/Pose ở phiên bản tiếp theo.

## Cấu trúc chính

```text
apps/web                 Website quản trị và giao diện camera
services/edge-agent      Tiến trình đọc camera và điều phối AI tại thiết bị
packages/vision-core     Lõi Computer Vision độc lập nguồn video
packages/ui              Design tokens dùng chung
infra                    Cấu hình hạ tầng
scripts                  Script chạy nhanh
```

## Yêu cầu

- Node.js 20 trở lên
- Python 3.11 trở lên
- `uv` để quản lý Python
- Trình duyệt hiện đại có hỗ trợ camera

## Chạy website

```bash
npm install
npm run dev:web
```

Mở `http://localhost:3000`.

## Chạy kiểm thử Python

```bash
uv sync --all-packages --extra dev
uv run pytest
```

## Chạy Edge Agent với webcam

Cài thêm OpenCV:

```bash
uv sync --package cam-edge-agent --extra camera
uv run --package cam-edge-agent cam-edge
```

Mặc định sử dụng webcam thiết bị số `0`. Có thể đổi trong `.env` hoặc biến môi trường.

## Camera điện thoại

1. Chạy website qua HTTPS hoặc localhost.
2. Mở trang `/live` trên điện thoại.
3. Cho phép truy cập camera.
4. Chọn camera trước hoặc camera sau.

Trong V0.1, luồng điện thoại được hiển thị trực tiếp trên trình duyệt. WebRTC truyền luồng tới Edge Agent sẽ được bổ sung ở phiên bản kế tiếp.

## Nguyên tắc kiến trúc

- Web không chứa OpenCV hoặc model AI.
- Vision Core không biết RTSP, webcam hay WebRTC.
- Edge Agent chịu trách nhiệm nguồn camera và dữ liệu thời gian thực.
- Dữ liệu video, model và log không được commit vào Git.
- Mọi chức năng mới phải có test phù hợp trước khi hợp nhất.
