#AI #Claude
# Claude Code 核心能力速览

![[Pasted image 20260514162321.png|369]]
---
## 三种模式

> [!note] Claude Code三种模式
> - 模式一：?for shortcuts: 修改文件前一定询问用户
> - 模式二：accept edits on 自动修改文件
> - 模式三：plan mode on 只讨论，不修改文件


## 1. 和你的代码库对话 · Talk to your codebase

| | |
|---|---|
| **关键词** | `@files`、行号引用 |
| **说明** | 通过 `@文件名` 或 `@文件:行号` 直接引用代码库中的文件和具体行，让 Claude 理解上下文并对话 |

---

## 2. 用模式掌控方向 · Steer with modes

| | |
|---|---|
| **关键词** | `shift+tab`、`plan`、`auto` |
| **说明** | 通过切换模式（规划模式、自动模式等）控制 Claude 的工作方式，灵活调整交互节奏 |

---

## 3. 撤销任何操作 · Undo anything

| | |
|---|---|
| **关键词** | `/rewind`、`Esc-Esc` |
| **说明** | 随时回退到之前的状态，撤销文件修改、命令执行等任何操作 |

---

## 4. 后台运行任务 · Run in the background

| | |
|---|---|
| **关键词** | `tasks`、`/tasks` |
| **说明** | 将长时间运行的任务放到后台执行，不阻塞当前会话 |

---

## 5. 给 Claude 自定义规则 · Teach Claude your rules

| | |
|---|---|
| **关键词** | `CLAUDE.md`、`/memory` |
| **说明** | 通过 `CLAUDE.md` 文件定义项目级规则，通过 `/memory` 建立长期记忆，让 Claude 记住你的偏好和工作方式 |

---

## 6. 用工具扩展能力 · Extend with tools

| | |
|---|---|
| **关键词** | `MCP`、`/mcp` |
| **说明** | 通过 MCP（Model Context Protocol）协议接入外部工具和数据源，扩展 Claude 的能力边界 |

---

## 7. 自动化工作流 · Automate your workflow

| | |
|---|---|
| **关键词** | `skills`、`hooks` |
| **说明** | 通过 Skills 封装可复用的工作流模板，通过 Hooks 在特定事件触发自动行为 |

---

## 8. 分身协作（子代理） · Multiply yourself

| | |
|---|---|
| **关键词** | `subagents`、`/agents` |
| **说明** | 启动子代理并行处理独立任务，实现多线程协作 |

---

## 9. 随时随地编码 · Code from anywhere

| | |
|---|---|
| **关键词** | `/remote-control`、`/teleport` |
| **说明** | 通过远程控制能力在不同设备/环境间切换，保持编码连续性 |

---

## 10. 调整模型参数 · Dial the model

| | |
|---|---|
| **关键词** | `/model`、`/effort` |
| **说明** | 动态切换底层模型（Sonnet / Opus / Haiku），调节思考深度以平衡速度与质量 |

---

## 速查表

| 能力 | 快捷方式 / 命令 |
|------|----------------|
| 引用文件 | `@文件名` |
| 切换模式 | `shift+tab` |
| 撤销操作 | `/rewind`、`Esc-Esc` |
| 后台任务 | `tasks`、`/tasks` |
| 自定义规则 | `CLAUDE.md`、`/memory` |
| 扩展工具 | `MCP`、`/mcp` |
| 自动化 | `skills`、`hooks` |
| 子代理 | `subagents`、`/agents` |
| 远程编码 | `/remote-control`、`/teleport` |
| 模型切换 | `/model`、`/effort` |
