[首页 · Home](https://github.com/Liu123215/PiLens/wiki)　/　[上手 · Setup](https://github.com/Liu123215/PiLens/wiki/Getting-started)　/　[配置 · Config](https://github.com/Liu123215/PiLens/wiki/Configuration)　/　[排查 · Help](https://github.com/Liu123215/PiLens/wiki/Troubleshooting)　/　[参考 · Reference](https://github.com/Liu123215/PiLens/wiki/Reference)

## CSV 怎么计数？ · How event counts work

浏览器按类别比较相邻两次检测。某类数量增加时写一行，`count` 填该类在当前帧中的总数。以下示例假设已开启记录，画面中只有杯子。

The browser compares consecutive detection results by class. Each increase produces one row with the **current class count**. Here’s a session with logging enabled and cups as the only class.

| 检测帧 / Frame | 杯子数 / Cups | 新记录 / New row | 原因 / Reason |
| --- | ---: | --- | --- |
| 1 | 1 | `cup,1` | 首次出现 / First appearance |
| 2 | 1 | — | 不变 / Unchanged |
| 3 | 3 | `cup,3` | 数量上升 / Count increases |
| 4 | 0 | — | 消失 / Count drops |
| 5 | 1 | `cup,1` | 再次出现 / Reappearance |

实际文件的首列为 UTC 时间。示例中的三行记录不能用来推算出现过多少只不同的杯子。关闭再开启记录会重置比较基准，已记录的行保留到刷新为止，最多保留最近 500 行。

The full file includes a UTC timestamp. These three rows cannot tell you how many distinct cups appeared. Toggling logging resets the comparison baseline. The browser retains the latest 500 rows until refresh.

```csv
time_utc,label,count
2026-01-01T10:00:00.000Z,"cup",1
2026-01-01T10:00:02.000Z,"cup",3
2026-01-01T10:00:04.000Z,"cup",1
```

## 本机接口 · Local HTTP

服务运行时，可在树莓派另一个终端执行以下命令。两条命令都不会启动摄像头。Run these in another terminal on the Pi while the server is running. Neither request starts the camera.

```bash
curl -sS http://127.0.0.1:8766/info
curl -sS http://127.0.0.1:8766/status \
  -H 'Content-Type: application/json' \
  -H 'X-Pi: 1' \
  -d '{}'
```

POST 请求需使用 `X-Pi: 1` 和 JSON 对象，正文最多 4096 字节。`threshold` 范围为 0.10–0.95，默认 0.45。若发送 `Origin`，须与本机页面来源一致。

For POST, send `X-Pi: 1` and a JSON object of at most 4096 bytes. The optional `threshold` ranges from 0.10 to 0.95 and defaults to 0.45. If supplied, `Origin` must match the local HTTP origin.

| 路径 / Method and path | 请求示例 / Body | 返回内容 / Result |
| --- | --- | --- |
| `GET /info` | — | 模型配置 / `model`, `backend`, `weights` |
| `POST /status` | `{}` | 设备状态 / `text` with system metrics |
| `POST /frame` | `{"detect":true,"threshold":0.45}` | 单帧 / `image`, `boxes`, `source`, `detected` |
| `POST /detect` | `{}` | 检测摘要与画面 / `text` and `frame` |
| `POST /photo` | `{}` | 无框照片 / Fresh `frame` and `save: true` for the client |
| `POST /agent` | `{"query":"识别物品，再查温度"}` | 按执行顺序返回 / Ordered `results` with tool names |
| `POST /stop` | `{}` | 释放摄像头 / Releases the camera and returns `{}` |

`image` 是 Base64 编码的 JPEG。每个检测框包含 `name`、`score` 和像素坐标 `xy = [x1, y1, x2, y2]`。调用取景接口会按需启动摄像头，用完后请求 `/stop`。浏览器仍在连续取景时，下一帧请求会重新打开设备。

`image` is a Base64-encoded JPEG. Each box contains `name`, `score` and pixel coordinates `xy = [x1, y1, x2, y2]`. Capture requests open the camera on demand. Call `/stop` when finished. An active preview will reopen the device on its next request.

## 硬件测试 · Hardware smoke tests

关闭预览和其他摄像头客户端，保持服务运行。从项目根目录运行第一行。仅在助手配置完成后运行第二行，它会重跑测试并加入工具选择检查。

Close preview tabs and other camera clients. Leave PiLens running and run the first line from the repository root. The second line reruns the suite with the optional model routing test.

```bash
.venv/bin/python tests/smoke.py
TEST_AGENT=1 .venv/bin/python tests/smoke.py
```

测试会临时启停真实摄像头，检查 JPEG、重开设备、并发请求、参数校验和跨源请求拒绝，不保存照片。它不评估识别准确率，也不验证全新系统安装。

The suite opens and releases real hardware, checks JPEG responses, reopening, concurrent requests, input validation and cross-origin rejection, and keeps images in memory. It does not measure accuracy or validate a clean OS install.

[后端 · Server](https://github.com/Liu123215/PiLens/blob/main/app.py) · [前端 · Browser](https://github.com/Liu123215/PiLens/blob/main/index.html) · [测试 · Tests](https://github.com/Liu123215/PiLens/blob/main/tests/smoke.py)
