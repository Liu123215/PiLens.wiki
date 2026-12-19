[首页 · Home](https://github.com/Liu123215/PiLens/wiki)　/　[上手 · Setup](https://github.com/Liu123215/PiLens/wiki/Getting-started)　/　[配置 · Config](https://github.com/Liu123215/PiLens/wiki/Configuration)　/　[排查 · Help](https://github.com/Liu123215/PiLens/wiki/Troubleshooting)　/　[参考 · Reference](https://github.com/Liu123215/PiLens/wiki/Reference)

## 先定位故障 · Isolate the failure

先在树莓派上检查服务，再测试摄像头、检测器和助手。按顺序做，在哪一步失败就先处理哪一层。

Start on the Pi. Check the server, camera, detector and assistant in order. Stop at the first failing step.

```bash
curl -sS http://127.0.0.1:8766/info
```

返回的 JSON 应包含 `model`、`backend`、`weights`。这只表明服务可访问并已读取配置，摄像头、权重和助手可能尚未加载。

Expect JSON containing `model`, `backend` and `weights`. This confirms the server is reachable and shows its configuration. The camera, weights and model server may still be unavailable.

### 1 · 页面或网络 / Page or connection

| 现象 / Symptom | 处理方法 / What to check |
| --- | --- |
| 只有模拟桌面 / Demo desk only | 地址栏若为 `file:`，请改用实机地址。Open <http://127.0.0.1:8766/> with PiLens running. |
| 树莓派上连接失败 / Connection refused on the Pi | 在项目目录运行 `bash start.sh`，检查终端报错。Run the launcher from the repository and read the first error. |
| 树莓派可用，电脑打不开 / Only the Pi connects | 检查 SSH 隧道是否仍在运行，客户端端口是否被占用。Check the [SSH tunnel](https://github.com/Liu123215/PiLens/wiki/Getting-started) and whether local port 8766 is free. |
| 连接中断 / Preview disconnected | 预览最多自动重试 15 次。恢复连接后点「启动摄像头」。After 15 failed retries, restore the connection and click **启动摄像头**. |

### 2 · 没有画面 / No camera preview

关闭「连续检测」并点击「启动摄像头」。若此时能取景，跳到第 3 步。否则退出其他相机程序，关闭多余的 PiLens 标签页，再检查摄像头类型。

Turn off **连续检测** and click **启动摄像头**. If the preview works, continue to step 3. Otherwise close competing camera programs and extra PiLens tabs, then check the source.

- **CSI** — 运行 `rpicam-hello --list-cameras`。若列表为空，先解决系统识别问题。确保 `PI_USB` 未设置。If no camera is listed, check OS camera recognition first. Make sure `PI_USB` is unset.
- **USB** — 用 `ls /dev/video*` 查看设备，再核对 `PI_USB` 的整数编号。Check the device index. A listed video node may not be a usable capture source.

### 3 · 有画面但识别失败 / Preview works, detection fails

```bash
ls -lh models/yolo26n.pt
.venv/bin/python -c 'from ultralytics import YOLO; print("Import OK")'
```

如果使用自定义权重，先把第一行换成实际路径。默认权重缺失时，检查网络后重新运行 `bash install.sh`。首次加载可能较慢。若能完成推理但没有框，请确认模型包含该类别，再试着改善光照或降低阈值。

Substitute your actual path for custom weights. If the default file is missing, check network access and rerun `bash install.sh`. Allow time for the first load. If inference succeeds with no boxes, check the model’s classes, improve lighting or lower the threshold.

### 4 · 只有助手失败 / Only the assistant fails

先点「识别一次」和「设备状态」。如果都成功，检查本地模型服务是否正在运行、端口是否正确、`PI_LLM` 是否匹配别名或模型名，以及服务能否返回符合约定的 JSON。修改配置后重启 PiLens。

Try **识别一次** and **设备状态** directly. If both work, check the model server, port, model name or alias and structured JSON support. Restart PiLens after changing [settings](https://github.com/Liu123215/PiLens/wiki/Configuration).

### 5 · CSV 为空或计数重复 / Missing or repeated events

打开「记录目标出现」后还要执行检测。只有取景时不会生成记录。物品移出画面或置信度短暂低于阈值，随后再次被检测到，都可能产生新记录。

Enable **记录目标出现** and run detection. Preview alone creates no events. An object can be logged again after leaving the frame or briefly falling below the threshold. See the [worked example](https://github.com/Liu123215/PiLens/wiki/Reference).

---

**反馈问题 / Reporting a problem** — 请附上树莓派型号、系统版本、摄像头类型、失败步骤和脱敏后的首条错误。Include the Pi model, OS version, camera type, failing step and first redacted error. Omit credentials, private camera images and personal network details.
