# maboyong-history-novel-generator

一个供 WorkBuddy 使用的通用历史小说创作 skill：从五部马伯庸作品中提炼可复用的方法论，用于选题、人物设计、章纲、悬念反转、开篇与收尾，支持短篇、中篇与长篇。

核心公式：

> 历史缝隙 × 小人物 × 不可能任务 × 多方博弈 × 考据质感 × 亏损式收尾

## 安装

克隆到 WorkBuddy 的用户级 skill 目录：

```bash
git clone git@github.com:Huauauaa/maboyong-history-novel-generator.git \
  ~/.workbuddy/skills/maboyong-history-novel-generator
```

若只希望在当前项目中使用，改为克隆到项目级目录：

```bash
git clone git@github.com:Huauauaa/maboyong-history-novel-generator.git \
  <项目根目录>/.workbuddy/skills/maboyong-history-novel-generator
```

安装后重启 WorkBuddy 会话即可加载。

## 使用

直接在对话中提出需求，skill 会被自动触发。例如：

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

字数、标题长度与文件路径等交付格式由目标平台决定，本 skill 不做硬性规定。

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
│   ├── ch09-形态谱系与骨架参照.md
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
