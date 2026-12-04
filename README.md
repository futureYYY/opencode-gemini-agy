# opencode-gemini-agy

把 **Google Antigravity（agy）** 的 OAuth 登录接进 [magpie](https://github.com/yetone/magpie)（以及任何兼容 OpenCode provider-plugin 的宿主），在 magpie 里直接使用 **Gemini 4 Neon / Flash Lite** 系列模型，并实时显示账号的 **5 小时额度**与**每周额度**。

Fork 自 [jenslys/opencode-gemini-auth](https://github.com/jenslys/opencode-gemini-auth)，改为跑 Antigravity 的 `cloudcode-pa` 通道，并增加了独立出口代理、仅美区出口校验、额度面板与 Qoder 兼容处理。

**[English README →](README.en.md)**

## 特性

- **Antigravity OAuth 登录**：复用 `~/.gemini/antigravity-cli/antigravity-oauth-token` 一键导入，token 过期自动刷新
- **5 个模型**（`gemini-agy/<model>`）：

  | 模型 ID | 显示名 | 上下文 | 最大输出 |
  |---|---|---|---|
  | `gemini-4-neon-xhigh` | Gemini 4 Neon (XHigh) | 1M | 256K |
  | `gemini-4-neon-high` | Gemini 4 Neon (High) | 1M | 256K |
  | `gemini-4-neon-medium` | Gemini 4 Neon (Medium) | 1M | 256K |
  | `gemini-3.1-flash-lite` | Gemini 3.1 Flash Lite | 1M | 64K |
  | `gemini-3.5-flash-lite` | Gemini 3.5 Flash Lite | 1M | 64K |

- **额度实时显示**：通过 magpie 的 `auth.usage` 钩子调用 `retrieveUserQuotaSummary`，在账号卡片里显示 Gemini 5 小时额度、每周额度（以及 Claude & GPT 桶），含**北京时间**的刷新倒计时，例如：
  `剩余 23.55% · 3天19小时后刷新（北京 12/8 16:45）`
- **独立出口代理**：每个请求可走插件专属代理（Bun `fetch({ proxy })`），不依赖系统/全局梯子；支持任意 HTTP/SOCKS 代理或链式代理出口
- **仅美区出口校验**：发往 Google 的请求前先探测真实出口 IP，不是美国出口（含探测失败）一律拒绝，避免账号在异常地区触发风控
- **429 误报处理**：自动剥离宿主系统提示里会被 Google 内容过滤误判的段落（默认开启，可用 `AGY_KEEP_SECURITY_POLICY=1` 关闭）
- **`gquota` 命令**：在对话里随时查询 Code Assist 额度

## 安装

需要先安装 [magpie](https://github.com/yetone/magpie)：

```bash
# 从 GitHub 安装
magpie plugin add github:futureYYY/opencode-gemini-agy

# 或从本地目录安装
magpie plugin add /path/to/opencode-gemini-agy
```

## 登录

```bash
magpie plugin login gemini-agy
```

三种方式任选：

1. **Import Antigravity sign-in on this computer**（推荐）：读取本机 Antigravity CLI 的登录（`~/.gemini/antigravity-cli/antigravity-oauth-token`），要求账号为付费订阅（Google AI Pro）
2. **OAuth with Google**：浏览器完成 Google OAuth
3. **API Key**：手动填 Key

登录后可设为默认模型：

```bash
magpie qoder gemini-agy/gemini-4-neon-xhigh    # 以 Qoder 为例
```

## 配置

### 出口代理（推荐）

不依赖全局梯子跑 Gemini，需要给插件一个美国出口。新建：

```text
~/.config/magpie/gemini-agy-proxy.txt
```

内容是一行代理地址（HTTP / HTTPS / SOCKS5 均可）：

```text
http://127.0.0.1:7890
```

或使用环境变量 `OPENCODE_GEMINI_AUTH_PROXY`（优先级更高）。

> 没有免费午餐：Google 对地区敏感，插件会校验真实出口 IP。出口不是美国（`loc=US`）时请求会被拒绝并提示：
> `Gemini blocked: egress IP is XX, not US`。

### 环境变量

| 变量 | 说明 |
|---|---|
| `OPENCODE_GEMINI_AUTH_PROXY` | 出口代理地址，覆盖代理文件 |
| `AGY_TOKEN_FILE` | Antigravity token 文件路径，默认 `~/.gemini/antigravity-cli/antigravity-oauth-token` |
| `AGY_CLIENT_ID` / `AGY_CLIENT_SECRET` | Antigravity OAuth client（默认从本机 Antigravity 安装目录自动提取，见"工作原理"） |
| `ANTIGRAVITY_APP_DIR` | Antigravity 安装目录（自动提取失败时手动指定） |
| `AGY_DEBUG_LOG` | 设为文件路径后，把调试信息追加写入该文件（默认不写盘） |
| `AGY_KEEP_SECURITY_POLICY` | 设为 `1` 时不剥离系统提示段落（默认剥离，见下文"429 误报"） |
| `OPENCODE_GEMINI_PROJECT_ID` | 指定 Google Cloud 项目 ID（一般不需要） |

## 额度面板

magpie 的账号卡片会显示实时额度；命令行同样可查：

```bash
magpie quota refresh gemini-agy
```

输出示例：

```text
gemini-agy · Google AI Pro · you@gmail.com
  Gemini 每周额度    76% (剩余 23.55% · 3天19小时后刷新（北京 12/8 16:45）)
  Gemini 5 小时额度  100% (已耗尽 · 2小时35分后刷新（北京 12/5 00:10）)
  Claude & GPT 每周额度 100% (已耗尽 · 1天12小时后刷新（北京 12/6 10:28）)
```

说明：

- Gemini 模型共享 **每周额度 + 5 小时额度**两个窗口，按 token 成本比例消耗
- 5 小时额度每个窗口独立滚动回满（如 00:10、05:10 …），周额度按周重置
- Claude & GPT 是账号的第三方模型桶，与本插件暴露的 Gemini 模型分开计算

## 工作原理

- **OAuth client 不随仓库分发**：运行时从本机 Antigravity 安装目录（如 `.../Antigravity/resources/app/out/main.js`）自动提取 `client_id` / `client_secret`，也可用 `AGY_CLIENT_ID` / `AGY_CLIENT_SECRET` 直接指定
- 所有请求发往 `https://daily-cloudcode-pa.googleapis.com` 的 `v1internal:*` 接口：
  - `loadCodeAssist` / `fetchAvailableModels`：账号与模型信息
  - `retrieveUserQuotaSummary`：额度面板（5h / weekly）
  - `streamGenerateContent?alt=sse`：对话
- 请求体带上 `userAgent` / `requestType` / `requestId` 等字段，`User-Agent` 使用 `antigravity/cli/*` 形式
- 额度由 magpie 的 `auth.usage(getAuth, provider)` 钩子上报（`windows[]`，含 `resetsAt`、`resetSecs`、`span`、`pool`）
- 出口校验使用 Cloudflare trace / ipinfo 探测，结果缓存（US 5 分钟，非 US 30 秒）

## 常见问题

**429 `Individual quota reached`**
额度用完（最常见是 5 小时窗口）。看额度面板的倒计时，到点自动恢复；周额度见 weekly 行。这不是封号。

**429 `Resource has been exhausted`（不带 quota 字样）**
多半是 Google 内容过滤对系统提示的**误报**（典型：宿主自带的安全策略段落触发了过滤）。本插件默认在发送前剥离该段落；如果不想要这个行为，设 `AGY_KEEP_SECURITY_POLICY=1`。

**`Gemini blocked: egress IP is XX, not US`**
代理没启动或出口不是美国。检查代理文件/环境变量，确认代理走的是美国节点（链式代理也可以）。

**401 / 登录失效**
插件会自动刷新 token；`invalid_grant` 说明 refresh token 被吊销，重新 `magpie plugin login gemini-agy`。

**和 magpie 内置 google / gemini 供应商冲突？**
不会。本插件的 provider id 是 `gemini-agy`，模型都以 `gemini-agy/` 为前缀，与内置 provider 相互独立。

## 免责声明

- 本项目与 Google 无关联，非官方工具
- OAuth client 提取自 Antigravity 桌面应用，仅用于个人账号的自动化访问
- 使用本插件可能违反相关服务的服务条款，账号风险（限流、风控乃至封禁）由使用者自行承担
- 请遵守 Google 的使用条款与所在地区的法律法规

## 许可与致谢

- [MIT License](LICENSE)
- 上游：[jenslys/opencode-gemini-auth](https://github.com/jenslys/opencode-gemini-auth)（Gemini CLI OAuth provider plugin 骨架）
- [yetone/magpie](https://github.com/yetone/magpie)（插件宿主与 `auth.usage` 钩子规范）
