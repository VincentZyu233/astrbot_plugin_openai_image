# astrbot_plugin_openai_image

> 通过 OpenAI 兼容协议（`/v1/images/generations` & `/v1/images/edits`）为 AstrBot 提供文生图 / 图生图能力的插件，支持指令调用，也可作为 LLM Tool 让 Agent 自主使用。

[![AstrBot](https://img.shields.io/badge/AstrBot-%E2%89%A54.10.4-blue)](https://github.com/Soulter/AstrBot)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.2.0-orange.svg)](metadata.yaml)

---

## 特性

- **双触发通道**
  - `/draw <prompt>` 指令：用户手动触发
  - `generate_image` LLM Tool：Agent 自主调用（自然语言对话即可）
- **文生图 / 图生图**
  - 无参考图 → 调用 `/v1/images/generations`
  - 当前消息附带图片或引用消息中包含图片 → 自动切换 `/v1/images/edits` 进行图生图
- **任意兼容端点**
  - 可填官方 OpenAI、Azure OpenAI 风格代理、第三方逆向中转等任何 OpenAI 兼容 base_url
  - 模型名可任填（`gpt-image-1` / `gpt-image-2` / `dall-e-3` / 自定义...）
- **绕过 60s 工具硬超时**
  - LLM Tool 模式下，长耗时（数十秒到几分钟）生图任务在后台执行
  - LLM 立即收到"任务已交付"回执，图片完成后通过独立消息送达用户
  - 同时把生成结果以 multimodal `image_url` 形式回写会话历史，**视觉 LLM 下一轮可看到该图**
- **模型能力提示注入**
  - 启动时根据配置的模型，向 LLM Tool 描述追加该模型的能力说明
  - `gpt-image-2`：告诉 LLM 直接传中文/自然语言、无需翻译
  - `gpt-image-1`：支持中文、文字渲染好
  - `dall-e-3`：建议英文、不支持图生图
- **参考图来源全覆盖**
  - 当前消息直接附带的图片
  - 引用消息（Reply）链中的图片
  - 自动处理 `http(s)://` URL、本地路径、`file://` URI（含 Windows 盘符）
- **大小/数量保护**：可配置最大参考图数量、单张大小上限

---

## 安装

### 方式一：插件市场（推荐）

在 AstrBot Dashboard 的"插件市场"中搜索 `openai_image` 安装。

### 方式二：手动克隆

```bash
cd /path/to/AstrBot/data/plugins
git clone https://github.com/zlinwzx147258/astrbot_plugin_openai_image.git
```

然后在 Dashboard 重载插件即可。

---

## 配置

在 AstrBot Dashboard → 插件管理 → 本插件 → 配置中填写：

| 字段 | 说明 | 默认 |
|---|---|---|
| `base_url` | API 端点。带或不带 `/v1` 都行，插件自动适配 | `https://api.openai.com/v1` |
| `api_key` | Bearer Token（**必填**） | — |
| `model` | 模型名称 | `gpt-image-1` |
| `size` | 图片尺寸（`auto` 由模型决定） | `1024x1024` |
| `quality` | 图片质量 | `auto` |
| `timeout` | 单次 HTTP 请求超时（秒） | `60` |
| `enable_llm_tool` | 是否允许 Agent 自动调用工具 | `true` |
| `max_reference_images` | 图生图时最多取的参考图数量 | `4` |
| `max_reference_size_mb` | 单张参考图大小上限（MB） | `10` |

### 关于 `quality` / `size` 的兼容性

| 模型 | size 可选 | quality 可选 |
|---|---|---|
| `gpt-image-1` / `gpt-image-2` | `auto` / `1024x1024` / `1024x1536` / `1536x1024` | `auto` / `low` / `medium` / `high` |
| `dall-e-3` | `1024x1024` / `1024x1792` / `1792x1024` | `standard` / `hd` |
| 第三方端点 | 以上游文档为准 | 以上游文档为准 |

如果不确定，全部留 `auto` 即可。

### 关于 `timeout`

- **指令通道 `/draw`**：完全使用此值（可设到 300s 处理慢模型）
- **LLM Tool 通道 `generate_image`**：AstrBot 内部对工具执行有 60s 硬超时，所以本插件采用"立即返回 + 后台异步推送"模式，`timeout` 控制的是后台 HTTP 请求最长等待时间

---

## 使用

### 1. 指令模式

**纯文生图：**
```
/draw 一只穿着宇航服的橘猫，悬浮在彩色星云中，电影海报构图
```

**图生图（当前消息附带图片）：**
```
[发图] /draw 把这只猫换成赛博朋克风格，加霓虹灯
```

**图生图（引用历史消息中的图片）：**
```
[引用一条带图消息] /draw 加上墨镜
```

回复样式：
```
🎨 正在图生图（参考图 1 张）：把这只猫换成赛博朋克风格...
（数秒~数分钟后）
已根据『把这只猫换成赛博朋克风格』生成
[图片]
```

### 2. LLM Tool 模式（Agent 自主调用）

直接和 Bot 对话即可，无需任何前缀：

```
帮我画一只在月光下散步的黑猫
```

Bot 会调用 `generate_image` 工具，立即回复一句"图片生成中，请稍候~"，几十秒后单独发送图片。如果你的对话使用的是视觉 LLM（gpt-4o / claude-3.5+ / gemini-pro-vision 等），后续提问"刚才那张图..."Bot 也能"看到"图片做出回应。

**带参考图的 Agent 调用：**
```
[发图] 帮我把这张图换成水墨画风格
```

LLM 收到这张图 + 描述，调用 `generate_image`，工具会自动检测当前消息中的参考图并走图生图分支。

---

## 工作原理

### 双通道处理流程

```
┌─────────────────────────────────────────────────────────────────┐
│  指令 /draw <prompt>                                            │
│  └─> 同步阻塞调用 OpenAI API → 收到结果 → 直接 yield 回用户     │
│      （不受 60s 限制，timeout 配置完整生效）                    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  自然语言对话 → LLM Function Call                               │
│  └─> generate_image(prompt) 工具被调用                          │
│      ├─ 在主协程内同步收集参考图（依赖 event 上下文）           │
│      ├─ asyncio.create_task(后台生图协程)                       │
│      ├─ 立即 yield 字符串给 LLM："任务已提交..."                │
│      │   └─> LLM 在 60s 内回复用户"图片生成中"                  │
│      └─ 后台协程继续跑：                                        │
│          1. 调 OpenAI API 等几分钟                              │
│          2. 通过 context.send_message 推送图片到原会话          │
│          3. 把图片以 image_url 写回会话历史                     │
└─────────────────────────────────────────────────────────────────┘
```

### 参考图收集

```
event.message_obj.message  →  遍历所有组件
  ├─ Image 组件        → 直接取 url/file/本地路径
  └─ Reply 组件        → 遍历 reply.chain 里的 Image
                       → 同样取 url/file/本地路径

URL 类型分支：
  ├─ http(s)://...     → aiohttp 下载
  ├─ file://...        → 解析 URI（含 Windows 盘符修正）→ open() 读取
  └─ 其他              → 视为本地路径直接 open()
```

---

## 故障排查

### Q: LLM 工具调用 60s 后报 `tool generate_image execution timeout`
A: 如果你看到这个错误，说明你的代码不是最新版。本插件 v0.2.0+ 已通过"后台异步推送"完全规避此问题。请确认 `data/plugins/astrbot_plugin_openai_image/main.py` 已更新到最新，并**完全重启 AstrBot 进程**（不是 Dashboard 的"重载插件"）以清空 `__pycache__`。

### Q: LLM 调用工具后会话直接终止，没有"图片生成中"提示
A: 同上，需重启 AstrBot 进程清缓存。重启后日志应能看到：
```
[OpenAIImage] 后台任务启动: refs=N prompt=...
[OpenAIImage] POST(multipart) ...
[OpenAIImage] 生图成功，保存到 ... 准备推送
[OpenAIImage] 已推送图片消息
```

### Q: 报错 `model gpt-image-X is only supported on /v1/images/generations`
A: 上游 5xx 包装的误导性错误。本插件请求的就是 `/v1/images/generations`，建议重试或检查上游服务是否真的支持该模型。

### Q: 报错 `400 - response_format is not supported by gpt-image-1`
A: 本插件已自动判断：模型名以 `gpt-image` 开头时不传 `response_format`，其他模型显式要 `b64_json`。如果你的上游有特殊要求，可以在 issue 中反馈。

### Q: 报错 `500 - Invalid image format`（图生图时）
A: 你的参考图可能不是 PNG/JPEG/WebP。本插件会以 `image/png` 上传，但上游会做格式校验。推荐使用常见的 PNG/JPEG 图片。

### Q: LLM 看不到生成的图片
A: 需要使用视觉模型（`gpt-4o`、`claude-3.5-sonnet`+、`gemini-pro-vision` 等）。纯文本模型只能看到 "generate_image 已生成图片" 的文字提示。

### Q: 第三方端点不支持图生图
A: 不是所有 OpenAI 兼容端点都实现了 `/v1/images/edits`，请查上游文档。

### Q: timeout 设了 300s 但 60s 就断
A: 这是 AstrBot 对 LLM 工具的 60s 硬超时（不是本插件的 timeout），但本插件后台异步模式已规避此问题。如果你的指令通道 `/draw` 也在 60s 断，请检查上游是否有自己的网关超时。

---

## 兼容性

- **AstrBot**: ≥ 4.10.4
- **Python**: ≥ 3.10
- **依赖**: `aiohttp`（AstrBot 内置）

---

## 版本历史

### v0.2.0 (2026-04-26)
- 新增图生图（`/v1/images/edits`）支持
- LLM Tool 改为后台异步推送模式，绕过 60s 工具硬超时
- 生成的图片自动回写会话历史，视觉 LLM 下轮可见
- 根据模型名动态注入能力提示给 LLM
- 修复 `file://` URI 在 Windows 下的解析

### v0.1.0
- 初始版本：文生图、`/draw` 指令、`generate_image` LLM Tool

---

## 致谢

- [AstrBot](https://github.com/Soulter/AstrBot) — 优秀的多平台 LLM 聊天机器人框架
- [OpenAI Images API](https://platform.openai.com/docs/api-reference/images) — 图像生成接口规范

---

## License

[MIT](LICENSE) © 2026 zlinwzx147258
