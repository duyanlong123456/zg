# WorkBuddy Bridge

把 **WorkBuddy 桌面版**（腾讯 CodeBuddy）的模型能力，转成一个本地 **OpenAI 兼容接口**，供 Codex / Cline / Roo / 任意支持 `base_url` 的工具使用。

- 零依赖（只需 Node.js 18+）
- 支持 `POST /v1/chat/completions`（Chat Completions）和 `POST /v1/responses`（Responses，Codex 用）
- 自带流式、工具调用（function calling）、推理内容透传
- 自动刷新 token（扫描 WorkBuddy 进程内存），无需手动填 key

---

## 一、前置条件

1. **安装并登录 WorkBuddy 桌面版**（必须登录，桥接读取的是它的本地登录态）
2. **安装 Node.js 18 或更高**：https://nodejs.org/ （命令行 `node -v` 能出版本号即可）

---

## 二、启动

双击 **`start-bridge.bat`**，看到下面这行就成功了：

```
[OK] 桥接运行中: {"ok":true,"auth":true,"models":32}
接口地址（OpenAI 兼容）：
  http://127.0.0.1:17399/v1
```

- 停止：`stop-bridge.bat`
- 环境自检：`check.bat`

> 桥接只监听 `127.0.0.1:17399`，不对外网开放。

---

## 三、接入 Codex

编辑 `%USERPROFILE%\.codex\config.toml`：

```toml
model_provider = "workbuddy"
model = "deepseek-v4.1-flash"
model_reasoning_effort = "none"
disable_response_storage = true

[model_providers.workbuddy]
name = "workbuddy"
base_url = "http://127.0.0.1:17399/v1"
wire_api = "responses"
requires_openai_auth = false
```

`%USERPROFILE%\.codex\auth.json` 放任意占位 key（桥接不校验）：

```json
{ "OPENAI_API_KEY": "workbuddy" }
```

**关键避坑项**：

| 项 | 必须值 | 否则 |
|---|---|---|
| `requires_openai_auth` | `false` | 强制弹 ChatGPT 登录 |
| `model_reasoning_effort` | `none` / `low` | 设 `high` 可能界面空白不报错 |
| `env_key` | **不要写** | 报 `Missing environment variable` |
| `wire_api` | `responses` | Codex 桌面版只认这个 |

---

## 四、接入其它工具（Chat Completions）

- Base URL：`http://127.0.0.1:17399/v1`
- API Key：随便填（如 `workbuddy`）
- 模型：见下

适用于 Cline、Roo Code、Open WebUI、Cherry Studio、LobeChat、各种 OpenAI SDK。

```python
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:17399/v1", api_key="workbuddy")
resp = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.choices[0].message.content)
```

---

## 五、可用模型（32 个，`/v1/models` 可查）

```
auto, hy4std, hy4flash, hy4flash-free, hy4-preview, hy4-preview-ctrl,
hy4-preview-exp, hy3-x, deepseek-v4-pro, deepseek-v4.1-flash,
deepseek-v4-flash, deepseek-v3-2-volc, glm-5.3, glm-5.3-flash, glm-5.2,
kimi-k3.1-pro, kimi-k3-1, kimi-k2.8-preview, kimi-k2.7, kimi-k2.6,
kimi-k2.5, minimax-m3, minimax-m3.1-flash, minimax-m2.7, step-5-preview,
mimo-v2.6-pro, space-bunny, fast-model, balanced-model, deep-model,
hunyuan-chat, wb-lite
```

不在列表里的模型（如 Codex 内置的 `gpt-*`）会自动回退到 `auto`，可用 `WB_FALLBACK_MODEL` 改。

---

## 六、接口一览

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/health` | 健康检查 → `{ok, auth, models}` |
| GET | `/v1/models` | 模型列表 |
| POST | `/v1/chat/completions` | OpenAI Chat Completions |
| POST | `/v1/responses` | OpenAI Responses API（Codex 用） |

---

## 七、环境变量

| 变量 | 默认 | 说明 |
|---|---|---|
| `WB_BRIDGE_PORT` | `17399` | 监听端口 |
| `WB_AUTH_FILE` | 自动探测 | 登录文件路径（安装位置特殊时用） |
| `WB_FALLBACK_MODEL` | `auto` | 未知模型的回退 |
| `WB_LOG` | 开启 | 设 `0` 关闭请求日志 |
| `WB_LOG_MAX_BYTES` | `8388608` | 日志超过该值自动清空 |

---

## 八、常见问题

**Q: `无法读取 WorkBuddy 登录态` / 503**
WorkBuddy 未安装或未登录。打开 WorkBuddy 桌面版并登录后重试。安装位置特殊时：
```
setx WB_AUTH_FILE "D:\你的路径\CodeBuddyExtension\Data\Public\auth\workbuddy-desktop.info"
```

**Q: 调用返回 401（`401 Authorization Required`）**
登录态已被上游作废（重新登录、token 轮换或风控）。处理：
1. 打开 WorkBuddy 确认已登录
2. 删除 `token-cache.json` 和 `refresh.lock`，重启桥接让它重新扫描
3. 若 WorkBuddy 目录下出现 `workbuddy-desktop.info.logged-out`，说明**被登出了**，必须重新登录

**Q: 报 `Illegal API invocation from an unapproved channel`**
上游服务端风控，判定调用非官方客户端发出。常见诱因是短时间高频调用。可降低并发、切 `model="auto"`、稍后重试。

**Q: 调用后界面一直空白、不报错**
Codex 用户检查 `model_reasoning_effort` 是否为 `none`/`low`，确认没有残留 `env_key`，并开新会话。

**Q: token 过期**
桥接会自动在后台扫描内存刷新（约 1-3 分钟），刷新期间首次请求可能 503，稍后重试。

**Q: 换端口**
```
setx WB_BRIDGE_PORT 17400
```
然后同步改客户端里的 `base_url`。

---

## 九、安全提示

- `token-cache.json`、`requests.log` 含账号令牌和对话内容，**不要外传**（已加入 `.gitignore`）
- 桥接仅监听本机回环地址，但本机其它程序可访问，请勿在公共电脑长期运行
- 请遵守 WorkBuddy 服务条款，仅在自有账号上使用

---

## 十、文件说明

| 文件 | 作用 |
|---|---|
| `server.mjs` | 桥接主程序（Node.js，零依赖） |
| `start-bridge.bat` | 启动（自动查找 node） |
| `stop-bridge.bat` | 停止 |
| `check.bat` | 环境自检 |
| `refresh-token.ps1` | 后台刷新 token |
| `memscan.cs` | 内存扫描 C# 辅助类 |
