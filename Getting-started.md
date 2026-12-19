[首页 · Home](https://github.com/Liu123215/PiLens/wiki)　/　[上手 · Setup](https://github.com/Liu123215/PiLens/wiki/Getting-started)　/　[配置 · Config](https://github.com/Liu123215/PiLens/wiki/Configuration)　/　[排查 · Help](https://github.com/Liu123215/PiLens/wiki/Troubleshooting)　/　[参考 · Reference](https://github.com/Liu123215/PiLens/wiki/Reference)

## 1 · 准备树莓派 / Prepare the Pi

使用 64 位 Raspberry Pi OS，准备好 Git、可用的软件源和网络连接。先关闭其他占用摄像头的程序。使用 CSI 排线摄像头时，先在树莓派终端运行下面的命令，确认列表里有摄像头。USB 用户可直接进入第 2 步。

Start with 64-bit Raspberry Pi OS, Git, working package sources and internet access. Close other camera apps. For a CSI ribbon camera, run this on the Pi and check that a sensor appears. USB users can go straight to step 2.

```bash
rpicam-hello --list-cameras
```

## 2 · 下载和安装 / Install on the Pi

```bash
git clone https://github.com/Liu123215/PiLens.git
cd PiLens
bash install.sh
```

已有仓库副本时，在项目根目录运行最后一行即可。安装脚本使用 `sudo` 安装系统依赖，在 `.venv` 内安装 Python 包，并在缺少文件时创建 `settings.env`、下载 `models/yolo26n.pt`。它不会安装语言模型服务。

If you already have the repository, run only the last line from its root. The installer uses `sudo` for system packages and installs Python dependencies in `.venv`. It creates `settings.env` and downloads `models/yolo26n.pt` if missing. Language model servers are separate.

- **CSI** — 保持 `PI_USB` 未设置。Leave `PI_USB` unset.
- **USB** — 编辑 `settings.env`，将 `# PI_USB=0` 改成 `PI_USB=0`，按需更换编号。Uncomment `PI_USB=0` in `settings.env` and adjust the camera index if needed.

## 3 · 选择一个启动方式 / Choose one launch mode

**树莓派桌面 / Pi desktop** — 在项目目录运行以下命令并保持终端打开。若浏览器没有自动打开，访问 <http://127.0.0.1:8766/>。打开实机页面会启动摄像头，默认开启连续检测。

Run this from the project directory and keep the terminal open. If the browser does not open automatically, visit <http://127.0.0.1:8766/>. Opening the live page starts the camera with continuous detection enabled.

```bash
bash start.sh
```

**另一台电脑 / Remote computer** — 在树莓派上启动服务，避免自动打开本机浏览器。Start on the Pi without opening its desktop browser.

```bash
PI_HEADLESS=1 bash start.sh
```

在能通过 SSH 登录树莓派的电脑上另开终端。将 `USER` 和 `PI_HOST` 替换为树莓派用户名和主机名或 IP。保持隧道运行，在这台电脑上打开同一个网址。

On the client computer, use the Pi’s SSH username and hostname or IP in place of `USER` and `PI_HOST`. Keep the tunnel open, then visit the same loopback URL in the client browser.

```bash
ssh -N -L 127.0.0.1:8766:127.0.0.1:8766 USER@PI_HOST
```

PiLens 没有登录验证，请保留本机监听和端口 8766。PiLens has no login. Keep the loopback binding and use port 8766 at both ends.

## 4 · 第一次识别 / First detection

1. **看画面 / Preview** — 确认来源为 CSI 或 USB。Check that the source reads CSI or USB.
2. **试识别 / Detect** — 把杯子放在光线充足的位置。首次加载权重需要时间。关闭「连续检测」，点击「识别一次」，查看结果列表。Place a cup in good light. Allow time for the initial model load. Turn off continuous detection and click **识别一次** to inspect a single result.
3. **做记录 / Log** — 开启「记录目标出现」和「连续检测」，让杯子移出再移入画面。出现记录后点「导出 CSV」。Enable logging and continuous detection. Move the cup out and back in, then export the CSV once entries appear.
4. **退出 / Stop** — 先点「停止摄像头」，再在服务终端按 `Ctrl+C`。Click **停止摄像头**, then press `Ctrl+C` in the server terminal.

[无法取景或没有检测框？ · Troubleshoot capture and detection](https://github.com/Liu123215/PiLens/wiki/Troubleshooting)
