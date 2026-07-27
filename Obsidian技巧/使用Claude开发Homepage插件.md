#obsidian #Claude 
# 使用 Claude 开发 Obsidian Homepage 插件

## 背景

想在 Obsidian 中有一个类似 GitHub 个人主页的仪表盘，展示写作统计、热力图、最近笔记等信息。通过 Claude Code 协作完成了整个插件的开发。

## 技术选型

| 技术 | 说明 |
|------|------|
| Svelte 4 | UI 框架，用纯 JS 编写（避免 esbuild-svelte 的 TypeScript 兼容问题） |
| esbuild | 打包工具，CJS 格式，external obsidian |
| Canvas 2D | 热力图渲染（后改为 SVG viewBox 自适应） |
| localStorage | 数据缓存，key 为 `homepage-stats` |
| TypeScript | 引擎层代码（StatsEngine、HeatmapEngine 等） |

## 项目结构

```
obsidian-homepage-plugin/
├── src/
│   ├── engine/          # 数据引擎
│   │   ├── StatsEngine.ts    # 统计数据
│   │   ├── HeatmapEngine.ts  # 热力图数据
│   │   ├── TagsEngine.ts     # 标签数据
│   │   └── MeetingEngine.ts  # 会议数据（读取 Kanban）
│   ├── ui/              # Svelte 组件
│   │   ├── App.svelte        # 主组件，模块渲染+拖拽
│   │   ├── StatsCard.svelte  # 统计卡片
│   │   ├── HeatmapCard.svelte# 热力图
│   │   ├── RecentCard.svelte # 最近笔记
│   │   ├── TagsCard.svelte   # 标签云
│   │   └── MeetingCard.svelte# 会议策划
│   ├── store/           # 数据存储
│   ├── view/            # Obsidian 视图集成
│   ├── main.ts          # 插件入口
│   ├── types.ts         # 类型定义
│   └── constants.ts     # 默认配置
├── styles.css           # 全局样式
└── main.js              # 构建产物
```

## 功能模块

### 1. 写作统计 (StatsCard)
- 笔记总数、总字数
- 连续写作天数
- 今日新增笔记数

### 2. 贡献热力图 (HeatmapCard)
- 类似 GitHub 的年度热力图
- SVG viewBox 实现响应式缩放
- 支持多种配色方案
- 鼠标悬停显示日期和数量

### 3. 最近创作 (RecentCard)
- 显示 12 篇最近编辑的笔记
- 点击直接跳转打开
- Vault 事件监听，实时更新

### 4. 标签概览 (TagsCard)
- 标签云展示
- 点击标签触发全局搜索

### 5. 会议策划 (MeetingCard)
- 读取 Obsidian Kanban 插件的看板数据
- 识别包含"会议"关键词的卡片
- 支持快速新建和删除会议

## 布局设计

采用 CSS Grid 两栏布局：
- **左侧 30%**：统计、会议策划、标签概览（各占一行）
- **右侧 70%**：热力图（上半）、最近创作（下半）
- 模块支持拖拽重排
- 间距 4px，卡片圆角 4px，极简纸质感

## 开发过程中的关键问题

### 1. 热力图响应式
最初用固定宽度 SVG，在窄屏需要横向滚动。改用 `viewBox` + `width="100%"` 实现自适应。

### 2. 实时数据更新
添加 Vault 事件监听器（create/delete/rename/modify），笔记变化时自动刷新。

### 3. 设置即时生效
SettingsTab 通过 `$set` 通知 HomepageView 更新，无需重启 Obsidian。

### 4. Kanban 集成
- 检测 `kanban-plugin` 关键词判断是否为看板文件
- 使用 `vault.read()` 而非 `cachedRead()` 避免缓存延迟
- 异步处理所有文件读取操作

### 5. Minimal 主题兼容
Minimal 主题使用 `body .kanban-plugin__item-title p` 高特异性选择器，CSS snippet 需要匹配相同特异性才能覆盖。

## 安装使用

1. 将构建产物复制到 Obsidian 插件目录：
   ```
   ~/.obsidian/plugins/obsidian-homepage/
   ├── main.js
   ├── manifest.json
   └── styles.css
   ```

2. 在 Obsidian 设置中启用插件

3. 使用命令面板打开：`Ctrl/Cmd + P` → 输入"Homepage"

## 配置项

| 配置 | 说明 | 默认值 |
|------|------|--------|
| showStats | 显示统计模块 | true |
| showMeeting | 显示会议模块 | true |
| showHeatmap | 显示热力图 | true |
| showRecent | 显示最近笔记 | true |
| showTags | 显示标签 | true |
| heatmapColors | 热力图配色 | green |
| excludeFolders | 排除文件夹 | 空 |
| excludeTags | 推除标签 | 空 |
| moduleOrder | 模块顺序 | 可拖拽调整 |

## 项目地址

- 源码：`/Users/ziliang/application/code/obsidian-homepage-plugin/`
- 安装位置：`~/.obsidian/plugins/obsidian-homepage/`
- 版本：v1.0.0


## 周报看板
1、周报看板根据看板任务标题的时间按周进行分组；
2、Undo 、Doing、Completed 标签放在任务项右边，并添加矢量图标进行区分；

## 参考

[[银弹]]