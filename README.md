# GLPU-2606 频序算力芯片（纯编译版）

本发行版只包含**编译产物**：已签名的 Java 运行库（JAR 字节码，无调试信息）、第三方运行依赖、
纯字节码 Python SDK（.pyc）、启动脚本与配置模板。发行包内不包含任何 `.java` / `.py` 源代码、
测试代码、构建脚本或开发文档。

## 运行

```bash
export GLPU_HOME=$HOME/.glpu          # 运行时数据根目录
export GLPU_API_TOKEN=change-me       # API 访问令牌（建议设置）
./bin/glpu selftest                   # 设备自检（11 项）
./bin/glpu serve                      # 默认监听 127.0.0.1:8190 + $GLPU_HOME/glpu.sock
```

配置模板见 `config/glpu.env.example`。环境变量：`GLPU_HOME`、`GLPU_HOST`、`GLPU_PORT`、
`GLPU_SOCKET`、`GLPU_SOCKET_ENABLED`、`GLPU_API_TOKEN`、`GLPU_MAX_UPLOAD_MB`。

## Python SDK（纯编译字节码版）

```bash
pip install sdk/wheels/glpu_chip-1.0.0-py3-none-any.whl
glpu --url http://127.0.0.1:8190 --token change-me selftest
```

```python
import glpu
dev = glpu.Device(url="http://127.0.0.1:8190", token="change-me")
units = dev.execute("units.encode", {"modality": "text", "text": "示例文本", "maxUnits": 8})
enc = dev.transformer_encode({"unitsResult": units["output"], "prompt": "分析"})
dec = dev.transformer_decode({"embeddings": [[0.1, 0.2, 0.3, 0.4]]})
```

## 接口

- 芯片设备 / 上下文 / 缓冲 / 流：`/open/glpu/v1/device`、`/device/selftest`、`/device/opcode`、
  `/contexts`、`/contexts/{id}/buffers`、`/contexts/{id}/launch`
- 通用处理器：`/open/glpu/v1/spec`、`/functions`、`/execute`、`/transformer/encode`、`/transformer/decode`
- 实时频序世界观察面板（Viewer）：
  - **访问地址**：`http://127.0.0.1:8190/open/glpu/v1/viewer`（直接打开，无需 URL 参数/手动填 Token）。
    页面打开时运行时自动下发 `HttpOnly + SameSite=Strict` 会话 Cookie（`glpu_viewer_session`），页面及同源面板接口自动鉴权；
    仍兼容后台调用 `dev.viewer_url()` 附带的 `?token=...`。
  - 页面功能：顶部 `⚡ 频序物理 AI 芯片 · 芯片业务流` 标题 + HAL 设备面板（设备/能力/时钟统计/11 项全功能自检/动态寄存器表/opcode 预设与提交）；
    右上角 `中文 / EN` 整页即时切换（选择保存在浏览器 localStorage）；256 通道世界地图、floor9 + segments5、signal512 波形与声音输出、
    tokensTime 热图、五域链、来源卡、物理属性、调用记录、多模态输入与实时调用状态。
  - 数据接口：`GET /open/glpu/v1/viewer/latest`、`GET /open/glpu/v1/viewer/history`、`GET /open/glpu/v1/viewer/stream`（SSE）。
  - 每一次芯片调用都会在同一请求内同步刷新快照并实时推送；每次 `/execute`、`/transformer/*` 响应顶层
    亦带 `viewer` 字段（schema `glpu-viewer-snapshot-1.0`：world.freq256/phase256/floor9/segments5/signal512/tokensTime/regions、
    physics、chain、sources、verification、call、ubm），可供模型推理端直接输出。
- 设备自检：`POST /open/glpu/v1/device/selftest` 共 11 项（含 `viewer.snapshot`）。
- 鉴权：`Authorization: Bearer <token>` 或 `X-API-Key: <token>`；`/open/glpu/v1/healthz` 匿名；查看器页面免 API Token（会话 Cookie 鉴权）。
- Unix Socket 行协议：`{"method":"POST","path":"...","body":{...},"headers":{...}}\n`
  → `{"status":200,"body":{...}}\n`
