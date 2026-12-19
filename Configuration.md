[首页 · Home](https://github.com/Liu123215/PiLens/wiki)　/　[上手 · Setup](https://github.com/Liu123215/PiLens/wiki/Getting-started)　/　[配置 · Config](https://github.com/Liu123215/PiLens/wiki/Configuration)　/　[排查 · Help](https://github.com/Liu123215/PiLens/wiki/Troubleshooting)　/　[参考 · Reference](https://github.com/Liu123215/PiLens/wiki/Reference)

## 设置从哪里读？ · Which settings apply?

在项目根目录编辑 `settings.env`，保存后用 `Ctrl+C` 停止服务，再运行 `bash start.sh`。安装时只在配置文件不存在时复制[示例](https://github.com/Liu123215/PiLens/blob/main/settings.env.example)。启动脚本会用 Bash 执行该文件，请只使用可信配置。

Edit `settings.env` in the project root, stop the server with `Ctrl+C` and rerun `bash start.sh`. The installer copies the [example](https://github.com/Liu123215/PiLens/blob/main/settings.env.example) only if the file is missing. The launcher sources it as Bash, so use only trusted settings.

| 参数 / Variable | 示例配置 / Installed example | 用途 / Effect |
| --- | --- | --- |
| `PI_USB` | 未设置 / unset | 默认用 Picamera2 读取 CSI。Set an integer such as `0` to use OpenCV USB capture. |
| `PI_YOLO` | `models/yolo26n.pt` | 目标检测权重。Path to a trusted local detection model. |
| `PI_SIZE` | `320` | YOLO 推理输入尺寸。Inference size, independent of the CSI capture size. |
| `PI_BACKEND` | `llamacpp` | 助手后端。Choose `llamacpp` or `ollama`. |
| `PI_LLM` | `pi-chat` | 模型别名或已安装的模型名。Server alias or installed model name. |
| `PI_HEADLESS` | 未设置 / unset | 设为 `1` 禁止自动打开网页。Set to `1` to suppress browser launch. |

> 切回 CSI 时，删除或注释 `PI_USB`，并清除终端里已导出的同名变量。留空也会触发 USB 分支。
>
> To return to CSI, remove or comment out `PI_USB` and run `unset PI_USB` if your shell exports it. An empty value still selects USB.

## 调整检测 · Tune detection

先固定场景，在默认 45% 下观察结果。漏检时试着降低阈值，误检较多时提高阈值。再单独调整 `PI_SIZE`，对比同一场景的检测结果和页面 FPS。CSI 采集设置为 640 × 480，改变推理尺寸不会更改采集分辨率。

Start at 45% in a fixed scene. Lower the threshold to include weaker detections or raise it to filter them out. Then change only `PI_SIZE` and compare the results and displayed FPS in the same scene. CSI capture stays at 640 × 480.

**自定义类别 / Custom classes** — 将兼容的 YOLO 检测权重放入 `models/`，在 `settings.env` 设置实际路径，例如 `PI_YOLO=models/best.pt`。网页有一些硬件名称的翻译，能识别哪些物品取决于模型训练时的类别。

Place compatible YOLO detection weights in `models/` and point `PI_YOLO` to the actual file, for example `PI_YOLO=models/best.pt`. The UI translates some hardware labels. Detecting those objects requires weights trained on those classes.

## 可选助手 · Optional assistant

只需摄像头、识别、保存画面和状态按钮时，可以跳过本节。下面两种服务任选一种，在树莓派上独立运行。修改现有变量，保留其他设置。

Skip this section if you only need direct controls. Run one of the following servers separately on the Pi. Replace the corresponding settings and keep the other lines.

### llama.cpp

```dotenv
PI_BACKEND=llamacpp
PI_LLM=pi-chat
```

服务需在 `127.0.0.1:8080/v1/chat/completions` 接受 `json_schema`，并识别别名 `pi-chat`。项目曾使用 Qwen3.5-2B 测试。界面显示的模型名不能证明服务已就绪。

The server must accept `json_schema` at `127.0.0.1:8080/v1/chat/completions` and recognize the alias `pi-chat`. Qwen3.5-2B was used in prior testing. The displayed model label does not verify connectivity.

### Ollama

```dotenv
PI_BACKEND=ollama
PI_LLM=qwen3.5:2b
```

将示例名称替换成已安装模型的完整名称。PiLens 向 `127.0.0.1:11434/api/chat` 发送文本和工具选择格式。

Replace the example with the exact installed model name. PiLens sends text and a structured output schema to `127.0.0.1:11434/api/chat`.

### 验证工具选择 · Check tool selection

先点击「设备状态」，再发送 **识别画面里的物品，再查温度**。预期依次看到 `detect` 和 `status`。单独发送“你好”会触发内置问候，无法验证模型连接。

Click **设备状态**, then submit **识别画面里的物品，再查温度** (“Identify objects, then check the temperature”). Look for `detect` followed by `status`. A greeting such as “hello” is handled locally and skips the model.

助手只接收文本。服务端最多接受三个操作，按顺序去重，并检查拍照请求。The model receives text only. PiLens validates up to three actions, removes duplicates in order and filters photo actions against the request.
