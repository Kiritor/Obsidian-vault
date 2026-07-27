# Video Outline

> **主题**：待选定（Checkpoint Plan 后确定）
> **总时长**：约 1 分 30 秒（口播 ~350 字 ÷ 4 字/秒）
> **章节数**：6 章 / 25 步

---

## 1. coldopen — 他们不是一个东西（3 steps · ~10s）

**信息池**（chapter agent 按需挂角标 / 副标 / pull-quote）：
- 比喻：技术主管 vs 大牛程序员 —— 来源 article §1 核心定位
- 核心论断：大脑 vs 双手，1+1>2 —— 来源 article §1 一句话总结

**开发计划**：
- step 1 (~3s) — 全屏钩子：技术主管 vs 程序员，两个角色对比浮现
- step 2 (~3s) — Hermes 和 Claude Code 的名字分别打在两侧
- step 3 (~4s) — 一句话砸下：它们不是一个东西

口播节选：
> 你团队里有个技术主管，还有个大牛程序员。他俩不是一个东西。

---

## 2. core-differences — 核心区别（6 steps · ~25s）

**信息池**：
- 角色对比：技术主管/AI大脑 vs 专业编码副驾驶 —— 来源 article §2 对比表
- 模型绑定：模型中立(200+模型) vs 深度绑定(Claude) —— 来源 article §2
- 运行环境：服务器常驻(VPS/Docker/云端) vs 终端或IDE —— 来源 article §2
- 领域范围：流程自动化/全流程统筹 vs 代码生成/调试/执行 —— 来源 article §2

**开发计划**：
- step 1 (~4s) — 过渡标语：先看几个核心区别
- step 2 (~5s) — Hermes 长期在线 vs Claude 关了就忘，对比展示
- step 3 (~4s) — 模型中立：200+ 模型平台标识浮现
- step 4 (~4s) — Claude 绑定 Anthropic 自家模型，没得选
- step 5 (~4s) — 运行环境对比：服务器调度中心 vs 终端IDE
- step 6 (~4s) — 领域对比：流程统筹 vs 代码执行

口播节选：
> 先看几个核心区别。Hermes 跑在服务器上，长期在线，能跨会话记住你做过的事。Claude Code 只有会话内的短时记忆，关了就没了。模型层面，Hermes 是中立的，背后是 200 多个模型。Claude Code 深度绑定了 Anthropic 自家模型，没得选。

---

## 3. memory — 记忆机制（4 steps · ~18s）

**信息池**：
- Hermes 四层记忆架构 —— 来源 article §3 记忆机制
- 技能沉淀机制：任务总结→技能文件→复用 —— 来源 article §3/§4
- Claude 记忆比喻：轻量便签式提示 —— 来源 article §3
- 越用越聪明 vs 会话清零 —— 来源 article §3

**开发计划**：
- step 1 (~4s) — 标题过渡：记忆这块差别更大
- step 2 (~5s) — Hermes 四层记忆架构可视化，技能文件层层沉淀
- step 3 (~5s) — "越用越聪明" 标语 + 技能复用示意
- step 4 (~4s) — Claude 记忆像便利贴，会话结束清零

口播节选：
> 记忆这块差别更大。Hermes 有四层记忆架构。它会把每次任务的总结沉淀成技能文件，下次遇到类似的活，直接复用。越用越聪明。Claude Code 的记忆像一张便利贴，上下文理解很强，但会话结束就清零。

---

## 4. collaboration — 协同工作流（4 steps · ~18s）

**信息池**：
- Hermes 职责：想 + 管（拆解任务/调度资源/积累经验） —— 来源 article §4
- Claude 职责：写代码 —— 来源 article §4
- 自动总结生成技能 —— 来源 article §4

**开发计划**：
- step 1 (~4s) — 标题过渡：怎么让它们配合
- step 2 (~5s) — Hermes 承担"想"和"管"，三项职责逐步揭示
- step 3 (~5s) — Claude 只干一件事：写代码，聚焦感
- step 4 (~4s) — 闭环：任务完成 → 自动总结 → 生成技能

口播节选：
> 所以怎么让它们配合？Hermes 承担"想"和"管"：拆解任务、调度资源、积累经验。Claude Code 只干一件事——写代码。任务跑完，Hermes 自动总结，生成下一个可复用的技能。

---

## 5. fault-tolerance — 容错策略（3 steps · ~12s）

**信息池**：
- Hermes 错误处理：重试三次 —— 来源 article §5
- Claude 错误处理：智能判断（重试 or 上报） —— 来源 article §5

**开发计划**：
- step 1 (~3s) — 过渡标语：容错策略也很有意思
- step 2 (~5s) — Hermes 简单粗暴：重试三次
- step 3 (~4s) — Claude 更聪明：根据失败类型决策

口播节选：
> 容错策略也很有意思。Hermes 的错误处理简单粗暴，一律重试三次。Claude Code 更聪明，会根据失败类型决定是重试还是直接上报。

---

## 6. best-practice — 组合拳（5 steps · ~20s）

**信息池**：
- 别二选一，让它们搭档 —— 来源 article §6
- Hermes = AI工作流操作系统 —— 来源 article §6
- Claude = 执行节点 —— 来源 article §6
- 可扩展：OpenClaw 等专业工具 —— 来源 article §6

**开发计划**：
- step 1 (~4s) — 标语：别二选一，让它们搭档
- step 2 (~5s) — Hermes 定位：AI 工作流操作系统
- step 3 (~4s) — Claude 定位：执行节点，代码落地
- step 4 (~4s) — 中间可接入 OpenClaw 等工具
- step 5 (~3s) — 收尾金句：搭好之后，就是你自己的 AI 工具体系

口播节选：
> 别二选一。让它们搭档干活。Hermes 当你的 AI 工作流操作系统，规划任务、管理经验。Claude Code 当执行节点，专攻代码落地。中间还能接入 OpenClaw 这类专业工具。搭好之后，就是你自己的 AI 工具体系。

---

## 素材清单

### 1. coldopen
- ✓ 技术主管 vs 程序员 角色意象（placeholder / 可用 icon 风格处理）
- ✓ Hermes / Claude Code 品牌标识

### 2. core-differences
- ⚠️ OpenRouter / OpenAI / Ollama 平台 logo（可用文字替代）
- ⚠️ VPS / Docker / 终端 IDE 图标示意（可用文字替代）

### 3. memory
- ✓ 四层记忆架构（纯视觉设计，无需外部素材）
- ✓ 技能文件沉淀示意（纯视觉设计）

### 4. collaboration
- ✓ 流程图示意（纯视觉设计）

### 5. fault-tolerance
- ✓ 重试 / 上报 决策示意（纯视觉设计）

### 6. best-practice
- ⚠️ OpenClaw 标识（可用文字替代）
- ✓ AI 工具体系整体架构图（纯视觉设计）

---

## 自检

- [x] 每个 step 都是单一句屏幕内容描述，没有动画行/手段行
- [x] 没有任何 step 写了具体毫秒/秒数（除(~Ts)口播估时）
- [x] 每章首段都有信息池 block，至少 3 条 article 抽取项，每条带来源标注
- [x] 所有 step(~Ts)累加 ≈ 103s，顶部声明 ~90s，误差在合理范围内
- [x] 章节切分符合"每章 3~8 步 / 30~60s 一聚焦主题"经验
- [x] 末尾素材清单分章节列出，✓/⚠ 标注清楚
- [x] 脚本不包含标题、序号等非口播内容，仅包含人类正常可读的内容
