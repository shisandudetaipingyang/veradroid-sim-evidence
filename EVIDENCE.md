# VeraDroid QEMU pw4 sim evidence

QEMU 模拟器 pw4（i.MX6SLL Cortex-A9 单核 / 512 MB / Android 7.1 纯 32-bit）
上的 fb0 截图，用于 xyc0677/veradroid#49。

- `fb-0224.png` — 点击前：VeraHome 首页 + 系统「知道了」对话框
- `fb-1-dismiss.png` — 点击前：对话框已消失
- `fb-2-t10.png` — 点击后 10 s：微信读书自绘启动页
- `fb-3-t30.png` — 点击后 30 s：仍是启动页
- `fb-4-t62.png` — 点击后 62 s：仍是启动页

截图取自宿主 `/dev/fb0`（8bpp，1072×1448，已按 rotate=3 解成 PNG）。
设备时钟为 UTC；2026-12-03。
