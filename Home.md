## PiLens · 树莓派本地视觉工作台

**先试试置信度滑块。** 下载仓库后，直接用浏览器打开本地的 `index.html`。默认 45% 时，模拟桌面上有键盘、杯子和手机。调到 65%，手机的框会消失，因为它的模拟得分是 62%。这个实验无需摄像头，也不会运行模型。

**Try the confidence slider first.** Open the downloaded `index.html` directly in a browser. At 45% the simulated desk shows a keyboard, a cup and a phone. Raise the threshold to 65% and the phone drops out because its demo score is 62%. This exercise runs without a camera or model.

### 使用指南 · Guides

| 想做什么 | What you’ll find | 双语指南 · Guide |
| --- | --- | --- |
| 第一次连接摄像头 | CSI or USB setup, first detection and SSH access | [快速上手 · Getting started](https://github.com/Liu123215/PiLens/wiki/Getting-started) |
| 换模型或启用助手 | Detector weights, inference size, llama.cpp and Ollama | [参数与模型 · Configuration](https://github.com/Liu123215/PiLens/wiki/Configuration) |
| 找出故障在哪一层 | Isolate camera, model, tunnel and assistant errors | [故障排查 · Troubleshooting](https://github.com/Liu123215/PiLens/wiki/Troubleshooting) |
| 读懂 CSV 或接入程序 | Event counting, local HTTP examples and smoke tests | [开发参考 · Reference](https://github.com/Liu123215/PiLens/wiki/Reference) |

### 哪个按钮做什么？ · Console controls

The interface is in Chinese. These are the labels you’ll see in live mode.

| 界面 | 实机行为 | Live behavior |
| --- | --- | --- |
| 连续检测 | 打开时逐帧检测，关闭后仍可取景 | Toggle detection while keeping the preview running. |
| 识别一次 | 对新的一帧运行 YOLO | Run YOLO on a fresh frame, even with continuous detection off. |
| 保存画面 | 下载当前画布，保留可见检测框 | Download the displayed canvas as a JPEG, including visible boxes. |
| 记录目标出现 / 导出 CSV | 按类别记录数量增加，刷新前导出 | Log increases by class and export before refreshing. |
| 设备状态 | 查看温度、可用内存和磁盘空间 | Read available system metrics without a language model. |
| 画面里有什么？ | 把文字指令交给本地助手 | Ask the local assistant to choose a tool. Requires a configured model server. |
| 停止摄像头 | 停止预览并释放设备 | Stop the preview and release the camera. |

**想保存没有检测框的照片？** 关闭连续检测，等画面更新后再点「保存画面」。若已配置助手，也可以发送“拍一张照片”，让 `photo` 工具重新采集一张无框 JPEG。

**Need a photo without boxes?** Turn off continuous detection, wait for the next frame, then click **保存画面**. With the assistant configured, sending **拍一张照片** requests a fresh JPEG through the `photo` tool.

[中文 README](https://github.com/Liu123215/PiLens/blob/main/README.zh-CN.md) · [English README](https://github.com/Liu123215/PiLens#readme) · [源代码 · Source](https://github.com/Liu123215/PiLens)
