# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

## 飞书 API 重要限制

- **多选字段（type=4）不能动态追加选项**：飞书 update API 不支持给已有多选字段加新选项。正确做法：先删字段，再重建并一次性传入所有选项（含新选项）。发现时间：2026-03-23。

## 钉钉 MCP 接入（dingtalk-bitable，2026-03-24）

**MCP Server URL（派爸提供，已含 API key）：**
```
https://mcp-gw.dingtalk.com/server/c1960f4b9da826cc52cbd949eda65dcbd7cc580bd43c59e21a4cc9dd83fe4772?key=be5c8cc46c4659f1fbdfd2022bddbe64
```

**接入方式：** `mcporter config add dingtalk-bitable --url <URL> --scope home` → system config

**工具（20个）：**
create_table, update_table, delete_table, create_base, delete_base, update_base,
list_bases, search_bases, get_base, get_tables, get_fields, create_fields,
update_field, delete_field, query_records, create_records, update_records,
delete_records, search_templates, prepare_attachment_upload

**注册位置：** `~/.mcporter/mcporter.json`（mcporter system config，⚠️ 不是 `~/.openclaw/workspace/config/mcporter.json`！）

**openclaw.json soki-0 tools.allow 已写入，工具名格式：** `dingtalk-bitable:<tool_name>`

**飞书多维表登记：** `OpenClaw 多维外脑 / Agent 权限能力`（tblWO2qNyd3kKatm）

## 钉钉架构层次

- **Channel 层**（`dingtalk-connector`）：消息收发，OpenClaw 内部路由
- **MCP 层**（`dingtalk-contacts` / `dingtalk-calendar` 等）：通过 mcporter 调用钉钉业务能力（通讯录、日历等）
- 两者是完全不同的层次，配置和调试时要区分清楚，不能混淆

## Local Notes

### NexusTerm

- Main dev workspace: `/Users/pi-robo/workspace`
- NexusTerm repo: `/Users/pi-robo/workspace/NexusTerm`
- Skill sync script: `/Users/pi-robo/.openclaw/workspace/scripts/install-nexusterm-skills-openclaw.sh`
- Collaboration playbook: `/Users/pi-robo/.openclaw/workspace/docs/nexusterm/collab-playbook.md`
- Writing principles reference: `/Users/pi-robo/.openclaw/workspace/docs/writing/skill-and-md-principles.md`
- External reference: `/Users/pi-robo/workspace/NexusTerm/docs/skill-design-zh`
- NexusTerm session names are typically Docker-style `adjective-noun` combinations from `apps/server/src/pty/names.ts` (e.g. `good-ghost`, `cool-fox`, `hot-bee`, `calm-owl`). Treat these as likely NexusTerm session identifiers in dev conversations.
- NexusTerm self-development/debug usually runs on a separate instance at port `7861`; port `7860` is typically the live work instance and should be treated as do-not-kill unless explicitly instructed.

### Materials Collection Agent

- Dedicated materials assistant: `mm`
- Identity: `美眉` 🌷
- Default model: `minimax-m27` → `minimax-global/MiniMax-M2.7`
- Intended scope: 各类资料的收集、筛选、整理、链接深挖、摘要归纳
- **工作流（2026-03-28 修正，Obsidian Only）：**
  - **日常资料任务：** 直接写入 Obsidian
  - **深挖文档：** 直接写入 Obsidian
  - **核心原则：** Obsidian / 本地文档是唯一默认归档入口。禁止再出现飞书文档、多维表索引层、双写等旧要求
- If driving from CLI, the basic invocation pattern is: `openclaw agent --agent mm --message "..."`
- Delivery rule agreed with 派爸:
  - 轻量收集/登记型任务：默认交给 `mm` 端到端做完，主 agent 不额外复核，只通知完成。
  - 深度挖掘/研究调研型任务：交给 `mm` 端到端做完，主 agent 交付前复核。
  - 资料类任务里，主 agent 亲自直接做是例外，不是默认；如果发生，必须显式告诉派爸。
  - 每次交付都要显式汇报 4 个状态：`执行者`、`是否已交接`、`是否已复核`、`任务类型`。
  - 默认不要把内部 handoff 成本转嫁给用户。
- **Obsidian CLI 常用命令（`source ~/.zprofile && obsidian vault=exobrain ...`）：**
  - `files` — 列出所有文件
  - `create name="标题" content="..."` — 创建笔记（path 参数支持子目录，如 `path="研究线索/AI-Agent与工具链.md"`）
  - `read file=文件名` — 读取笔记
  - `append file=文件名 content="追加内容"` — 追加内容
  - `delete file=文件名` — 删除到回收站
  - `search query="关键词"` — 全 vault 搜索

### Obsidian Live State Notes

- **2026-03-28 起，资料归档默认只走 Obsidian / 本地文档。**
- 飞书文档、飞书知识空间、多维表不再作为默认归档、双写或索引目标。
- 旧飞书资产仅作历史遗留参考；除非派爸在当前任务明确要求，否则执行和回复里都不要主动带入。
### Skill Vetting / Quarantine

**🚨 安装硬性规则（2026-03-24 确立）：没有派爸明确授权，禁止执行任何安装或下载操作。**

- **skill-vetter** 必须使用：任何 `clawhub install` 之前必须先调用 vetter 审查源码和权限
- **ClawHub warning 绝对不能 `--force` 绕过**
- **高风险 / 不熟悉 → `skills-quarantine/`；低风险+高置信 → `skills/` + 立即复核**
- 所有 sub-agents 收到安装请求必须先报 main，main 必须先报派爸
- **违规后果：派爸将命令 CC 完全重写 main。此为最后机会。**

- Quarantine directory: `/Users/pi-robo/.openclaw/workspace/skills-quarantine`
- Vetting workflow doc: `/Users/pi-robo/.openclaw/workspace/docs/skills/vetting-and-quarantine.md`
- Quarantine install helper: `/Users/pi-robo/.openclaw/workspace/scripts/skill-quarantine-install.sh`

---

Add whatever helps you do your job. This is your cheat sheet.

## Apple 原生服务（macOS，2026-03-27 接入）

三个 ClawHub skill 已安装，均通过 exec 调用 CLI 工具操作 macOS 原生应用。

### macOS Calendar（macos-calendar skill）
```bash
# 列出所有日历
"$SKILL_DIR/scripts/calendar.sh" list-calendars

# 创建事件（JSON 走 stdin）
echo '{"summary":"会议","calendar":"日历名","iso_date":"2026-03-28","hour":14,"duration_minutes":60,"alarm_minutes":15}' | "$SKILL_DIR/scripts/calendar.sh" create-event
```
- 支持：创建事件、全天事件、重复事件（RRULE）、提前提醒
- **先 list-calendars 找到正确日历名**，read-only 日历不能写
- ⚠️ 需要 Terminal 有 Calendar 隐私权限（系统设置 → 隐私与安全性 → 日历）

### Apple Reminders（apple-reminders skill，CLI: `remindctl`）
```bash
remindctl list                    # 列出所有列表
remindctl today                   # 今日提醒
remindctl add --title "买牛奶" --list 个人 --due tomorrow
remindctl complete 1 2 3          # 完成
```
- ⚠️ 首次使用需 `remindctl authorize` 授权

### Apple Notes（apple-notes skill，CLI: `memo`）
```bash
memo notes                        # 列出所有笔记
memo notes -s "关键词"            # 搜索
memo notes -a "标题"              # 创建
```
- ⚠️ 需要 Automation 权限（首次使用时弹框授权）

### 权限状态
| 服务 | CLI | 安装 | 权限 |
|------|-----|------|------|
| Calendar | osascript (calendar.sh) | ✅ | ⚠️ 待授权 |
| Reminders | remindctl | ✅ | ⚠️ 待 `remindctl authorize` |
| Notes | memo | ✅ | ✅ 已可用 |

## MCP 接入 SOP（新 MCP 必读，2026-03-24 因配置路径错误确立）

⚠️ mcporter 的 system config 是 `~/.mcporter/mcporter.json`，不是 `~/.openclaw/workspace/config/mcporter.json`！

| 步骤 | 命令 | 说明 |
|------|------|------|
| 1. 注册 | `mcporter config add {name} --url {url} --scope home` | 必须 --scope home |
| 2. 验证注册 | `mcporter list` | 确认新 server 可见 |
| 3. 查看 schema | `mcporter list {name} --schema` | 确认工具列表 |
| 4. 启动 daemon | `mcporter daemon start` | 按需（HTTP 不需要） |
| 5. 测试连通 | `mcporter call {name}.{tool}` | 实际调用验证 |
| 6. 白名单 | 编辑 openclaw.json tools.allow | 格式: `{name}:{tool}` |
| 7. 文档 | 更新 agent TOOLS.md | 记录工具用途 |


## Obsidian exobrain vault（2026-03-24 初始化，2026-03-25 重塑）

**Vault 路径：** `/Users/pi-robo/Library/Mobile Documents/iCloud~md~obsidian/Documents/exobrain/`
**使用前需：** `source ~/.zprofile` 加载配置

### ⚠️ 操作 exobrain 前必读

1. **先读 vault 内 `AGENTS.md`** — 这是所有 agent 操作 vault 的唯一权威约定
2. **创建/审核 MOC 是 main 的职责** — MOC 文件在 `导航/` 目录，mm 撰写后 main 审核
3. **系统文档直接写** — `系统配置/` 和 `运维与排障/` 由 main 直接写入
4. **认知沉淀直接写** — 从实战提炼的决策原则和框架直接写入 `附脑构建/`
5. **情报归档由 vega cron 自动完成** — 凌晨 4 点将 daily/ 纪要搬运到 `情报收集/邮件纪要/`

### Obsidian CLI 命令参考（常用）

**每次使用前：** `source ~/.zprofile`
**vault 指定：** `obsidian vault=exobrain <command>`

```bash
# 基础读写
obsidian vault=exobrain files                          # 列出所有笔记
obsidian vault=exobrain read file=欢迎                # 读笔记
obsidian vault=exobrain create name="标题" content="# 标题\n内容"  # 创建笔记
obsidian vault=exobrain append file=笔记 content="追加内容"  # 追加内容

# 搜索
obsidian vault=exobrain search query="关键词"          # 全 vault 搜索
obsidian vault=exobrain search query="关键词" format=json  # JSON 格式输出

# 标签与属性
obsidian vault=exobrain tags all                      # 列出所有标签
obsidian vault=exobrain property:read name=tags file=笔记
obsidian vault=exobrain property:set name=tags value="tag1,tag2" type=list file=笔记

# 链接
obsidian vault=exobrain backlinks file=笔记            # 反向链接
obsidian vault=exobrain links file=笔记               # 出站链接

# Daily Notes
obsidian vault=exobrain daily                         # 打开今日日记
obsidian vault=exobrain daily:read                    # 打印今日日记内容
obsidian vault=exobrain daily:append content="- [ ] 新任务"

# 任务
obsidian vault=exobrain tasks all                     # 所有笔记中的任务
obsidian vault=exobrain tasks all todo                # 未完成任务
obsidian vault=exobrain task ref="笔记.md:8" toggle    # 切换任务状态

# 文件操作
obsidian vault=exobrain move file=笔记 to=Archive/    # 移动到 Archive
obsidian vault=exobrain delete file=笔记               # 删除到回收站
```

**⚠️ 注意：** Obsidian CLI 需要 Obsidian 应用在后台运行才能工作（CLI 连接正在跑的 Obsidian 进程）。
