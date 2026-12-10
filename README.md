# LiteVoice 模型库

LiteVoice（Windows 轻量语音输入工具）的云端模型目录与更新清单数据仓库。

本仓库只包含数据文件：模型目录、更新清单与本说明，**不包含应用源码，不发布 Release，不提供任何安装包或可执行文件下载**。应用主体仓库暂保持私有（产品打磨中）。

English summary: this repository hosts LiteVoice's cloud-synced ASR model catalog (`models.json`) and update manifest (`manifest.json`) only — no source code, no releases, no distributable binaries.

## 文件

| 文件 | 用途 |
| --- | --- |
| `models.json` | 模型目录：模型名 → 预期接口/端点/能力（16 条实测条目） |
| `manifest.json` | 更新清单：目录版本、sha256 与应用最新版本占位 |
| `LICENSE` | GPL-3.0-or-later |

## 客户端使用方式（手动"获取更新"）

1. 用户在应用"关于"页点击"获取更新"；应用不做后台自动检查、不做应用内自动更新。
2. 点击后客户端先经 ip-api.com 判断网络归属：**中国大陆优先 Gitee，海外（新加坡/泰国/香港等）优先 GitHub**；首选渠道请求失败时自动回退另一渠道。手动触发天然规避了免费 IP 检测服务的频率限制（45 次/分钟）。
3. 客户端拉取 `manifest.json` 一次性比对两类更新：
   - `app.latest_version` 高于本地版本 → 弹"新版本"窗，列出新版本号；更新日志富文本按 `app.notes_path` 从本仓库实时获取，按钮"更新"跳系统浏览器到当前渠道的仓库页（应用内不自建下载渠道）。
   - `catalog.version` 高于本地目录版本 → 下载 `models.json`，校验 sha256 一致后解析，弹"新模型"窗列出新增/移除模型；用户确认后热替换本地目录并落盘。
4. 两个窗口都不含任何安装包下载；应用内只做提醒与目录热替换。

原始地址（客户端按渠道选用其一）：

- GitHub：`https://raw.githubusercontent.com/TOPLCM/litevoice-models/main/{manifest.json,models.json,notes/*.md}`
- Gitee：`https://gitee.com/TOPLCM/litevoice-models/raw/main/{manifest.json,models.json,notes/*.md}`

## models.json 结构（schema_version 1）

顶层字段：

| 字段 | 说明 |
| --- | --- |
| `schema_version` | 结构版本，当前 `1` |
| `catalog_version` | 目录版本（发布日期字符串），客户端据此判断是否有新目录 |
| `updated_at` | 最后更新日期 |
| `models[]` | 模型条目数组 |

模型条目字段：

| 字段 | 说明 |
| --- | --- |
| `model` | 模型名；客户端按“大小写不敏感精确匹配”，含 `aliases` 别名，不做前缀/子串模糊匹配 |
| `aliases` | 别名列表 |
| `provider` | 服务商标识（`dashscope` / `siliconflow`） |
| `transports[]` | 可用接口列表，见下表 |
| `preferred_transport` | 推荐接口在 `transports` 中的下标 |
| `hotword` | 热词能力：`none`（接口不收）/ `phrase`（实测有效）/ `ineffective`（收但不生效）/ `unknown`（未实测） |
| `notes` | 实测备注（日期、字符数、耗时等） |
| `status` | `unverified` / `verified` / `failed` / `deprecated` |
| `verified_at` | 实测日期（`YYYY-MM-DD`），未实测为 `null` |

`transports[]` 条目字段：

| 字段 | 说明 |
| --- | --- |
| `kind` | 传输协议族：`openai-compat` / `dashscope-chat` / `dashscope-filetrans` / `dashscope-streaming` / `dashscope-multimodal` / `dashscope-realtime` / `dashscope-live` |
| `scheme` | `wss` 或 `https` |
| `base_url` | 配置中应保存的接口地址（已含 scheme） |
| `path` | 客户端在 `base_url` 后追加的固定路径；空串表示 `base_url` 已是完整端点 |
| `requires_workspace` | 是否必须使用业务空间专属域名 |
| `max_audio_sec` | 单次请求音频时长上限（秒），无限制为 `null` |

## 维护约定

- 目录描述的是“模型名 → 预期接口/端点/能力”，`status: verified` 表示 LiteVoice 已在真实服务商上实测通过；`unverified` 不是失败，只是没有真实证据。
- 新模型上架、老模型下架时更新本目录并递增 `catalog_version`；同时更新 `manifest.json` 的 `version` 与 `sha256`。
- 未收录的模型不会被模糊猜测接口；客户端对目录外模型保持手动配置。
- 应用内置目录与仓库文件的零漂移由 LiteVoice 私有仓库中的同步单测锁定。
