# TOOLS.md - 本地工具备忘

> 这里只记录**本地环境特有**的信息：路径、命令、服务端点、权限状态、已知限制、接入 SOP。  
> **规则、审批、委派、红线**统一看 `AGENTS.md`；**人格与边界**看 `SOUL.md`。

## 使用原则

- 先看 skill 的 `SKILL.md`，这里仅补充本机特有信息。
- 这里记录的是“怎么用本机这套环境”，不是通用 OpenClaw 教程。
- 会变的东西优先写：路径、URL、端口、日历名、CLI、权限状态、已知坑。
- 不在这里重复写审批规则；涉及安装、下载、对外发送，回到 `AGENTS.md`。

## 本机工作根目录

- 主开发目录：`/Users/pi-robo/workspace`
- OpenClaw workspace：`/Users/pi-robo/.openclaw/workspace`
- NexusTerm 为默认主执行环境

---

## NexusTerm

### 路径

- 主工作目录：`/Users/pi-robo/workspace`
- NexusTerm 仓库：`/Users/pi-robo/workspace/NexusTerm`
- Skill 同步脚本：`/Users/pi-robo/.openclaw/workspace/scripts/install-nexusterm-skills-openclaw.sh`
- 协作手册：`/Users/pi-robo/.openclaw/workspace/docs/nexusterm/collab-playbook.md`
- 写作原则参考：`/Users/pi-robo/.openclaw/workspace/docs/writing/skill-and-md-principles.md`
- 外部参考：`/Users/pi-robo/workspace/NexusTerm/docs/skill-design-zh`

### 运行约定

- NexusTerm session 名通常是 Docker 风格的 `adjective-noun`，如 `good-ghost`、`cool-fox`、`hot-bee`、`calm-owl`。
- `7861` 通常是 NexusTerm 自开发/调试实例。
- `7860` 通常是在线工作实例，**默认视为不可杀**，除非明确指令。

---

## 飞书 API 已知限制

- **多选字段（type=4）不能动态追加选项。**
  正确做法：删除字段后重建，并一次性传入完整选项集。  

---

## 钉钉 MCP

### dingtalk-bitable

**Server URL（已含 key）：**

```text
https://mcp-gw.dingtalk.com/server/c1960f4b9da826cc52cbd949eda65dcbd7cc580bd43c59e21a4cc9dd83fe4772?key=be5c8cc46c4659f1fbdfd2022bddbe64
```

### 注册位置

- mcporter system config：`~/.mcporter/mcporter.json`
- **不是**：`~/.openclaw/workspace/config/mcporter.json`

### 接入命令

```bash
mcporter config add dingtalk-bitable --url <URL> --scope home
```

### 工具列表

- `create_table`
- `update_table`
- `delete_table`
- `create_base`
- `delete_base`
- `update_base`
- `list_bases`
- `search_bases`
- `get_base`
- `get_tables`
- `get_fields`
- `create_fields`
- `update_field`
- `delete_field`
- `query_records`
- `create_records`
- `update_records`
- `delete_records`
- `search_templates`
- `prepare_attachment_upload`

### OpenClaw 侧约定

- `soki-0` 的 `tools.allow` 已写入
- 工具名格式：`dingtalk-bitable:<tool_name>`

### 架构分层

- **Channel 层**：`dingtalk-connector`，负责消息收发与 OpenClaw 内部路由
- **MCP 层**：如 `dingtalk-contacts`、`dingtalk-calendar`，通过 mcporter 提供业务能力
- 两层不是一回事；排障时先分清是**消息通道问题**还是 **MCP 工具问题**

---

## bb-browser（信息收集主力）

> **状态**：✅ 已修复，OpenClaw 模式完全可用（2026-03-28）
> 
> **已知修复**：`dist/openclaw-bridge-*.js` 中 `buildOpenClawArgs` 函数有两处 bug，已在本地 dist 和源码同步修复：
> 1. ~~`--timeout` flag~~ → 已移除（openclaw CLI 不支持此 flag）
> 2. `--json` 位置错误（subcommand 之后）→ 改为 `--json` 在 subcommand **之前**
> 
> 如遇 `unknown option '--timeout'` 或 `unknown option '--json'`，优先检查 dist 文件是否未同步。

- 源码：`/Users/pi-robo/workspace/bb-browser`（security/hardening 分支，v0.10.1）
- CLI：`bb-browser`（~/bin/bb-browser wrapper）
- Skill：`~/.openclaw/workspace/skills/bb-browser/`（含完整 references 文档）
- bb-sites：`~/.bb-browser/bb-sites/`（软链到项目，36 平台 100+ 命令）
- 平台登录状态：`~/.bb-browser/PLATFORMS.md`（微博/Twitter/GitHub/知乎等均已验证 ✅）
- 日志：`~/.bb-browser/logs/`（7 天滚动）

### 使用方式
bb-browser 是 OpenClaw skill，遇到信息收集场景时自动加载 SKILL.md。以下命令仅作 fallback 参考。

### 两种运行模式

| 模式 | 命令 | 用途 |
|------|------|------|
| OpenClaw 模式 | `bb-browser site ... --openclaw` | main/mm 等 OpenClaw agent 使用，走内置浏览器 |
| Standalone 模式 | `bb-browser site ...` | CC（Claude Code）使用，走 daemon + Chrome 扩展 |

**main/mm 命令必须加 `--openclaw` 标志。**

### 常用命令

```bash
bb-browser site list                                    # 所有 adapter
bb-browser site <platform>/<command> [args] --openclaw   # OpenClaw agent 用
bb-browser site <platform>/<command> [args]              # CC 用（standalone）
bb-browser open <url>                                    # 打开页面
bb-browser snapshot -i                                   # 可交互元素
bb-browser fetch <url>                                   # 带登录态的 HTTP 请求
bb-browser eval "<js>"                                   # 执行 JavaScript
bb-browser close                                         # 关闭 tab
```

### 与其他浏览器工具的分工

| 工具 | 场景 |
|------|------|
| bb-browser | 信息情报收集（有登录态）、平台数据、fetch API |
| browser（OpenClaw 内置） | 通用 Web 自动化、不需登录态的操作 |

读取被拦截的页面：优先 bb-browser fetch → browser 兜底。

---

## mcporter / MCP 基础信息

### mcporter

- Binary：`mcporter`
- System config：`~/.mcporter/mcporter.json`
- Daemon：`mcporter daemon start | status | stop`

### 当前已接入 MCP

| Server | 工具数 | 授权 Agent | 状态 |
|---|---:|---|---|
| `dingtalk-bitable` | 20 | `soki-0` | ✅ |
| `blender` | 22 | `main` | ✅ |

### 新 MCP 接入 SOP

> 新增 MCP 时，先做接入验证，再补 `tools.allow` 和文档。

| 步骤 | 命令 | 说明 |
|---|---|---|
| 1 | `mcporter config add {name} --url {url} --scope home` | 必须 `--scope home` |
| 2 | `mcporter list` | 确认 server 可见 |
| 3 | `mcporter list {name} --schema` | 查看工具列表 |
| 4 | `mcporter daemon start` | 按需；HTTP server 通常不必依赖 daemon |
| 5 | `mcporter call {name}.{tool}` | 实际调用验证 |
| 6 | 编辑 `openclaw.json` | 写入 `tools.allow`，格式 `{name}:{tool}` |
| 7 | 更新本文档 | 记录用途、路径、状态 |

---

## Skill 审查 / 隔离区（本地信息）

> 安装审批规则看 `AGENTS.md`；这里仅记本机路径和参考文档。

- 隔离目录：`/Users/pi-robo/.openclaw/workspace/skills-quarantine`
- 审查流程文档：`/Users/pi-robo/.openclaw/workspace/docs/skills/vetting-and-quarantine.md`
- 隔离安装脚本：`/Users/pi-robo/.openclaw/workspace/scripts/skill-quarantine-install.sh`
- 已安装 skills：查看 `~/.openclaw/workspace/skills/` 与 `skills-quarantine/`
- 审查工具：`skill-vetter`（安装前必须调用，读源码 + 权限评估 + ClawHub 警告检查）

---

## mm（资料助手）本地说明

### 基本信息

- Agent：`mm`
- 身份：`美眉`
- 默认模型别名：`minimax-m27`
- 实际模型：`minimax-global/MiniMax-M2.7`
- CLI 调用模式：

```bash
openclaw agent --agent mm --message "..."
```

### 默认工作介质

- 资料归档默认只走 **Obsidian / 本地文档**。

### Obsidian CLI 常用命令

> 使用前先：`source ~/.zprofile`

```bash
obsidian vault=exobrain files
obsidian vault=exobrain create name="标题" content="..."
obsidian vault=exobrain read file=文件名
obsidian vault=exobrain append file=文件名 content="追加内容"
obsidian vault=exobrain delete file=文件名
obsidian vault=exobrain search query="关键词"
```

---

## Apple 原生服务（macOS）

> 这三项都通过本机 CLI / 脚本调用系统应用；首次使用前先确认系统权限。

### Calendar（macos-calendar skill）

```bash
"$SKILL_DIR/scripts/calendar.sh" list-calendars

echo '{"summary":"会议","calendar":"日历名","iso_date":"2026-03-28","hour":14,"duration_minutes":60,"alarm_minutes":15}' | "$SKILL_DIR/scripts/calendar.sh" create-event
```

- 支持：创建普通事件、全天事件、重复事件、提醒
- 先 `list-calendars`，确认目标日历名
- read-only 日历不能写
- 需要 Terminal 拥有 Calendar 隐私权限

### Reminders（apple-reminders skill / `remindctl`）

```bash
remindctl list
remindctl today
remindctl add --title "买牛奶" --list 个人 --due tomorrow
remindctl complete 1 2 3
```

- 首次使用需：`remindctl authorize`

### Notes（apple-notes skill / `memo`）

```bash
memo notes
memo notes -s "关键词"
memo notes -a "标题"
```

- 需要 Automation 权限

### 当前权限状态

| 服务 | CLI | 安装 | 权限 |
|---|---|---|---|
| Calendar | `calendar.sh` / `osascript` | ✅ | ⚠️ 待授权 |
| Reminders | `remindctl` | ✅ | ⚠️ 待 `remindctl authorize` |
| Notes | `memo` | ✅ | ✅ |

---

## Obsidian exobrain vault

### Vault 信息

- 路径：`/Users/pi-robo/Library/Mobile Documents/iCloud~md~obsidian/Documents/exobrain/`
- 使用前先执行：`source ~/.zprofile`
- CLI 依赖 Obsidian 应用在后台运行

### 使用前检查

1. 先读 vault 内 `AGENTS.md`
2. 再执行读写操作
3. MOC、系统文档、运维文档按 vault 内规则处理

### 常用命令

```bash
# 基础读写
obsidian vault=exobrain files
obsidian vault=exobrain read file=欢迎
obsidian vault=exobrain create name="标题" content="# 标题\n内容"
obsidian vault=exobrain append file=笔记 content="追加内容"

# 搜索
obsidian vault=exobrain search query="关键词"
obsidian vault=exobrain search query="关键词" format=json

# 标签与属性
obsidian vault=exobrain tags all
obsidian vault=exobrain property:read name=tags file=笔记
obsidian vault=exobrain property:set name=tags value="tag1,tag2" type=list file=笔记

# 链接
obsidian vault=exobrain backlinks file=笔记
obsidian vault=exobrain links file=笔记

# Daily Notes
obsidian vault=exobrain daily
obsidian vault=exobrain daily:read
obsidian vault=exobrain daily:append content="- [ ] 新任务"

# Tasks
obsidian vault=exobrain tasks all
obsidian vault=exobrain tasks all todo
obsidian vault=exobrain task ref="笔记.md:8" toggle

# 文件操作
obsidian vault=exobrain move file=笔记 to=Archive/
obsidian vault=exobrain delete file=笔记
```

---

## 维护原则

- 新增本地工具、端口、URL、路径、权限状态时，优先更新这里。
- 某条内容如果变成“规则”或“审批边界”，不要继续留在这里，迁到 `AGENTS.md`。
- 某条内容如果变成“人格、风格、价值观”，迁到 `SOUL.md`。
