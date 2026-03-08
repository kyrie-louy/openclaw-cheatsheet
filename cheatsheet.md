# OpenClaw 速查表

> 按"我想做什么"组织 · 突出免 onboard 的精准操作命令

---

## A. 快速上手

| 操作 | 命令 |
|------|------|
| 安装/更新 | `npm install -g openclaw@latest` |
| 首次设置 | `openclaw onboard --install-daemon` |
| 快速模式 | `openclaw onboard --flow quickstart` |
| 跳过频道 | `openclaw onboard --skip-channels` |
| 启动 Gateway | `openclaw gateway --port 18789` |
| TUI 终端界面 | `openclaw tui` |
| 仪表盘 | `openclaw dashboard` |

---

## B. 频道管理（免 onboard 的精准操作）

### 查看与诊断

| 命令 | 说明 |
|------|------|
| `openclaw channels list` | 查看已配置频道 |
| `openclaw channels status --probe` | 检查频道健康状态 |
| `openclaw channels logs --channel <name>` | 查看某频道日志 |

### 添加频道

| 命令 | 说明 |
|------|------|
| `openclaw channels add` | 交互式向导 |
| `openclaw channels add --channel telegram --token $TOKEN` | 非交互添加 Telegram |
| `openclaw channels add --channel discord --token $TOKEN` | 非交互添加 Discord |
| `openclaw channels add --channel slack` | 添加 Slack |
| `openclaw channels add --channel signal` | 添加 Signal |
| `openclaw channels add --channel googlechat` | 添加 Google Chat |
| `openclaw channels add --channel msteams` | 添加 MS Teams |
| `openclaw channels add --channel telegram --account alerts --name "Alerts Bot" --token $TOKEN` | 多账号 |

> 支持：whatsapp, telegram, discord, googlechat, slack, mattermost, signal, imessage, msteams

### 删除 / 登录登出

| 命令 | 说明 |
|------|------|
| `openclaw channels remove --channel discord` | 移除频道 |
| `openclaw channels remove --channel discord --delete` | 移除并删除数据 |
| `openclaw channels login` | WhatsApp QR 登录 |
| `openclaw channels logout` | 退出登录 |

---

## C. 模型管理

| 命令 | 说明 |
|------|------|
| `openclaw models list --all` | 列出所有可用模型 |
| `openclaw models status --probe` | 检查模型状态 |
| `openclaw models set <model>` | 设置默认模型 |
| `openclaw models set-image <model>` | 设置图像模型 |
| `openclaw models scan` | 扫描可用模型 |
| `openclaw models fallbacks add/remove/list/clear` | 文本模型回退链 |
| `openclaw models image-fallbacks add/remove/list/clear` | 图像模型回退链 |
| `openclaw models aliases add <alias> <model>` | 设置模型别名 |
| `openclaw models auth setup-token` | Anthropic 认证 |
| `openclaw models auth add --provider <name>` | 其他提供商认证 |
| `/model <model>` | 会话内临时切换（不改全局） |

---

## D. 会话内 Slash 命令

| 命令 | 作用 | 什么时候用 |
|------|------|-----------|
| `/status` | 会话健康 + 上下文使用 | 想看当前状态 |
| `/model <model>` | 切换模型 | 换更强/更快的模型 |
| `/model list` | 列出可用模型 | 不确定模型名时 |
| `/new [model]` | 开启新会话 | 换任务时 |
| `/reset` | 重置（同 /new） | 换任务时 |
| `/compact [指令]` | 压缩上下文 | 对话太长、快满时 |
| `/context list\|detail\|json` | 上下文详情 | 查看上下文占用 |
| `/stop` | 中断运行 | 想停止当前操作 |
| `/config` | 持久化配置变更 | 修改持久设置 |
| `/debug` | 运行时配置覆盖 | 需 `commands.debug: true` |
| `/think` | 推理模式 | 需要深度思考时 |
| `/verbose` | 详细模式 | 查看更多推理细节 |
| `/send on\|off\|inherit` | 发送开关 | 控制消息发送 |
| `/tts on\|off` | 语音开关 | 开关文字转语音 |
| `/subagents list\|stop\|log\|info\|send` | 子代理管理 | 管理运行中的子代理 |

---

## E. 配置管理（免 onboard 的精准操作）

| 命令 | 说明 |
|------|------|
| `openclaw config get <path>` | 获取某个配置项 |
| `openclaw config set <path> <value>` | 设置某个配置项 |
| `openclaw config unset <path>` | 取消某个配置项 |
| `openclaw config file` | 查看配置文件路径 |
| `openclaw config validate` | 验证配置合法性 |
| `openclaw configure` | 交互式配置向导 |

> 配置文件：`~/.openclaw/openclaw.json`

---

## F. Gateway 管理

| 命令 | 说明 |
|------|------|
| `openclaw gateway start\|stop\|restart` | 服务管理 |
| `openclaw gateway status` | 状态检查 |
| `openclaw gateway install\|uninstall` | 安装/卸载服务 |
| `openclaw gateway health\|probe\|discover` | 健康检查 / 探测 / 发现 |
| `openclaw logs --follow` | 实时跟踪日志 |
| `openclaw logs --json` | JSON 格式日志 |
| `openclaw logs --limit <n>` | 限制日志行数 |

---

## G. 日常运维

| 命令 | 说明 |
|------|------|
| `openclaw doctor --deep --yes` | 万能修复（自动确认） |
| `openclaw status --all --deep` | 全面诊断 |
| `openclaw health --json` | 健康检查（JSON 格式） |
| `openclaw update` | 更新版本 |
| `openclaw sessions [--active <min>] [--json]` | 会话管理 |
| `openclaw --profile <name>` | 隔离配置（多环境） |

---

## H. 高级功能

| 功能 | 子命令 |
|------|--------|
| **Agents** | `agents list\|add\|delete`, `agents bind\|unbind\|bindings` |
| **Skills** | `skills list\|info\|check`, `clawhub install\|update\|sync` |
| **Plugins** | `plugins list\|info\|install\|enable\|disable\|doctor` |
| **Hooks** | `hooks list\|enable\|disable\|info\|check\|install\|update` |
| **Memory** | `memory status\|index\|search` |
| **Cron** | `cron list\|add\|edit\|rm\|enable\|disable\|runs\|run` |
| **Browser** | `browser start\|stop\|tabs\|open\|screenshot\|snapshot\|navigate\|click\|type\|press\|pdf` |
| **Sandbox** | `sandbox list\|recreate\|explain` (mode: off/non-main/all) |
| **Security** | `security audit [--deep] [--fix]` |
| **Secrets** | `secrets reload\|audit\|configure\|apply` |
| **Pairing** | `pairing list\|approve` |
| **Devices** | `devices list\|approve\|reject\|remove\|rotate\|revoke` |
| **Message** | `message send\|poll\|react\|edit\|delete\|pin\|search` |

---

## I. 工作区文件

| 文件 | 用途 |
|------|------|
| `AGENTS.md` | 代理操作指令 |
| `SOUL.md` | 人设、语气、边界 |
| `USER.md` | 用户信息偏好 |
| `IDENTITY.md` | 名字、emoji、主题 |
| `MEMORY.md` | 长期记忆（仅 DM） |
| `memory/YYYY-MM-DD.md` | 每日记忆日志 |
| `TOOLS.md` | 本地工具笔记 |
| `HEARTBEAT.md` | 心跳检查清单 |
| `BOOT.md` | 启动检查清单 |

---

## J. 排障速查

| 问题 | 解决命令 |
|------|---------|
| 没收到 DM | `openclaw pairing list` → approve |
| 群里不回复 | 检查 `mentionPatterns` 配置 |
| 认证过期 | `openclaw models auth setup-token --provider anthropic` |
| Gateway 挂了 | `openclaw doctor --deep` |
| 记忆没索引 | `openclaw memory index` |
| 上下文满了 | `/compact` 或 `/new` |
| 频道断连 | `openclaw channels status --probe` |
| 万能修复 | `openclaw doctor --deep --yes` |

---

## K. 关键路径

| 路径 | 用途 |
|------|------|
| `~/.openclaw/openclaw.json` | 主配置文件 |
| `~/.openclaw/workspace/` | 默认工作区 |
| `~/.openclaw/agents/<id>/` | 代理状态 |
| `~/.openclaw/credentials/` | OAuth / API 密钥 |
| `/tmp/openclaw/openclaw-YYYY-MM-DD.log` | Gateway 日志 |
