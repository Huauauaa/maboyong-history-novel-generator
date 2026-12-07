# maboyong-history-novel-generator

一个平台中立的历史小说创作 Agent Skill：从五部马伯庸作品中提炼可复用的方法论，用于选题、人物设计、章纲、悬念反转、开篇与收尾，支持短篇、中篇与长篇。

核心公式：

> 历史缝隙 × 小人物 × 不可能任务 × 多方博弈 × 考据质感 × 亏损式收尾

## 跨 Agent 兼容

本 skill 遵循开放的 Agent Skills 约定：入口为带 YAML frontmatter（`name` / `description`）的 `SKILL.md`，正文与引用均为相对路径，不调用任何平台专有工具、API 或运行时。因此只要目标 agent 支持加载 `SKILL.md`，将本目录放入其 skill 目录即可使用，无需修改任何文件。

已验证/适配的常见加载位置：

| Agent | 用户级 skill 目录 | 项目级 skill 目录 |
|---|---|---|
| WorkBuddy | `~/.workbuddy/skills/` | `<项目根目录>/.workbuddy/skills/` |
| Claude Code | `~/.claude/skills/` | `<项目根目录>/.claude/skills/` |
| Cursor | `~/.cursor/skills/` | `<项目根目录>/.cursor/skills/` |
| Codex | `~/.codex/skills/` | `<项目根目录>/.codex/skills/` |
| 其他 agent | 按该 agent 文档规定的 skill 目录放置 | 同左 |

说明：

- `SKILL.md` 首部的 `<!-- argument-hint: ... -->` 是部分平台的可选增强注释，不是加载必需字段；不支持的平台会忽略它。
- 各平台通过 `description` 中的触发词自动决定是否加载 skill；也可直接在对话中引用章节号（如 `ch05`）或技法名称。

## 安装

本仓库是唯一来源。先克隆到一个稳定位置：

```bash
git clone git@github.com:Huauauaa/maboyong-history-novel-generator.git \
  ~/maboyong-history-novel-generator
```

再按需挂载到各 agent 的 skill 目录。以 macOS / Linux 为例（Windows 请把 `ln -s` 换成 `mklink /D` 或直接复制目录）：

```bash
# WorkBuddy（用户级）
ln -s ~/maboyong-history-novel-generator ~/.workbuddy/skills/maboyong-history-novel-generator

# Claude Code（用户级）
ln -s ~/maboyong-history-novel-generator ~/.claude/skills/maboyong-history-novel-generator

# Cursor（用户级）
ln -s ~/maboyong-history-novel-generator ~/.cursor/skills/maboyong-history-novel-generator

# Codex（用户级）
ln -s ~/maboyong-history-novel-generator ~/.codex/skills/maboyong-history-novel-generator

# 任意项目：在项目根目录下建立项目级 skill
ln -s ~/maboyong-history-novel-generator <项目根目录>/.workbuddy/skills/maboyong-history-novel-generator
```

若不想使用软链接，也可将整个目录复制到上述任一位置。链接/复制完成后，重启对应 agent 会话即可加载；无需额外配置。

## 使用

直接在对话中提出需求，skill 会通过 `description` 中的触发词被自动识别。例如：

- `用马伯庸套路写一篇关于唐代漕运的短篇`
- `帮我做一个明代档案造假题材的长篇章纲`
- `ch05` — 单独加载章法与标题装置模块
- `怎么写开篇钩子` — 按主题索引定位并读取对应技法

指定篇幅时，会按 `chapters/ch11-篇幅形态与交付适配.md` 的参数表缩放结构：

| 参数 | 短篇 | 中篇 | 长篇 |
|---|---|---|---|
| 章数 | 3–6 | 6–12 | 20–40 |
| 主线 | 1 | 1 主 + 1 辅 | 2–3 条并行 |
| 博弈方 | 2–3 | 3–5 | 5–8 |
| 反转 | 1 次 | 1–2 次 | 2–4 次分层揭示 |
| 伏笔 | 2–3 | 3–5 | 8–15，跨卷回收 |

字数、标题长度与文件路径等交付格式由目标平台/对话场景决定，本 skill 不做硬性规定。

## 目录结构

```
.
├── SKILL.md                        # 入口：核心公式、八条套路、10 步工作流、十项自检
├── chapters/
│   ├── ch01-历史缝隙选题法.md
│   ├── ch02-小人物主角.md
│   ├── ch03-极限任务与倒计时.md
│   ├── ch04-开篇钩子.md
│   ├── ch05-章法与标题装置.md
│   ├── ch06-博弈与反转.md
│   ├── ch07-考据质感与现代性.md
│   ├── ch08-收尾与后记.md
│   ├── ch09-五书案例索引.md
│   ├── ch10-生成工作流与自检.md
│   └── ch11-篇幅形态与交付适配.md
├── glossary.md                     # 术语表
├── patterns.md                     # 可复用模式
└── cheatsheet.md                   # 一页纸决策表
```

## 边界与说明

- 本 skill 只包含提炼后的抽象创作规则，不含原书文字、引文或场景复述；书名仅作来源标注。
- 套路偏向「历史缝隙 + 小人物 + 任务驱动」这一子类型，不覆盖全部历史小说写法。
- 生成内容涉及的史实需自行核对；作品形式为方法研究，与原作者无隶属关系。
