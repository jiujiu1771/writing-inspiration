# 写作灵感画布

一个给 Obsidian 用的写作素材整理 skill。

它按 Agent Skills 开放标准写，Claude Code、Codex、Cursor、Gemini CLI 都能加载，不绑定某一个客户端。

你给它一段文字，或者一个话题。它翻你的笔记库，把相关的原文摘录按论证角色分成六堆，生成一张 Canvas 画布。写文章时，哪一段缺素材，一眼就能看见。

## 为什么做这个

写东西卡住，多半是因为找不到自己以前记过的那句话。

笔记软件擅长收藏，不擅长在你要用的时候把东西递到面前。搜索能找到一个词，找不到一段论证。这个 skill 换了个找法：先问这篇文章要回答什么，再按回答的角色去库里翻材料。

## 画布长什么样

根节点是文章主题，六条分支是论证角色：

| 分支 | 回答的问题 | 放什么 |
|------|------------|--------|
| why | 为什么会这样，为什么重要 | 原因、机制、动机、代价 |
| what | 这是什么 | 定义、现状、背景、问题边界 |
| how | 具体怎么做 | 方法、步骤、操作 |
| 例证 | 让抽象的话落地 | 具体的人、事、场景 |
| how good | 这对读者意味着什么 | 意义、结论、判断、金句 |
| 反方 | 有没有别的看法 | 直接反对文章主线的论述 |

每张卡片是一段原文摘录，加一个指向源笔记的 wikilink。卡片颜色表示材料类型：

| 颜色 | 材料 |
|------|------|
| 青色 | 事实 / 数据 |
| 紫色 | 观点 / 论断 |
| 绿色 | 案例 / 故事 |
| 蓝色 | 方法 / 框架 |
| 橙色 | 金句 / 引用 |
| 红色 | 反方（整支红色，让反对意见显眼） |

空着的分支会挂一张「缺素材」卡。缺口比凑满有用，它告诉你文章哪里还没证据。

## 安装

放全局目录最省事。`.agents/skills/` 是 Agent Skills 的公共位置，Codex、Cursor、Gemini CLI 都读；Claude Code 再加一个软链接：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/jiujiu1771/writing-inspiration.git ~/.agents/skills/writing-inspiration
mkdir -p ~/.claude/skills
ln -sfn ~/.agents/skills/writing-inspiration ~/.claude/skills/writing-inspiration
```

各客户端的目录：

| 客户端 | 全局目录 | 项目目录 |
|--------|----------|----------|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` 或 `~/.codex/skills/` | `.agents/skills/` |
| Cursor | `~/.agents/skills/` 或 `~/.cursor/skills/` | `.agents/skills/` 或 `.cursor/skills/` |
| Gemini CLI | `~/.agents/skills/` 或 `~/.gemini/skills/` | `.agents/skills/` 或 `.gemini/skills/` |

Cursor 也直接读 `.claude/skills/` 和 `~/.claude/skills/`，Claude Code 装好的不用再搬。Gemini CLI 不读 Claude 的目录，要用 `.agents/skills/` 或 `.gemini/skills/`。Windows 上不想建软链接，复制一份到对应目录也行。

只想在某个项目里用，把仓库克隆到项目的 `.agents/skills/writing-inspiration/`，需要时再给 `.claude/skills/` 建软链接。

其他支持 Agent Skills 的客户端，按它的文档把整个文件夹放进 skills 目录。客户端没有 skills 机制，就把 `SKILL.md` 的内容作为自定义指令或 `AGENTS.md` 的一部分加载。

## 依赖

- Obsidian 桌面版，命令行工具 `obsidian` 可用（需要 `obsidian search` 和 `obsidian read`）
- 支持 Agent Skills 的客户端：Claude Code、Codex、Cursor、Gemini CLI 等
- 可选的 `obsidian-canvas-creator` skill，用来把画布规格写成 `.canvas` 文件；没有也能直接写 JSON

没有 canvas-creator 也能跑：skill 里写了降级办法，按同一份规格直接写 `.canvas` JSON。

## 配置

安装后先打开 `SKILL.md` 开头的「使用前配置」，填两个路径：

- 你的笔记存储路径：skill 从这里搜索素材
- 你的文件存储路径：生成的 `.canvas` 放在这里

skill 不预设目录结构，填哪里就从哪里搜、往哪里写。

## 用法

各客户端的触发方式：

| 客户端 | 怎么触发 |
|--------|----------|
| Claude Code | 自动触发，或输入 `/writing-inspiration` |
| Codex | 自动触发，或输入 `$writing-inspiration`；`/skills` 里也能看到 |
| Cursor | 自动触发，或输入 `/writing-inspiration` |
| Gemini CLI | 模型判断匹配后触发，激活前会先问你同不同意 |

也可以直接用自然语言：

```
帮我找找库里关于「AI 写作与独立思考」的素材
```

指定分支：

```
分析一下特斯拉的成功原因，分支用：内部因素/外部因素/偶然因素
```

跑完会得到一张 `.canvas` 文件，在 Obsidian 里打开就能看。

这个 skill 只用了 Agent Skills 标准的 `name`、`description` 字段，外加 `license` 和 `compatibility`。没有用 hooks、subagent、`allowed-tools` 这些 Claude 专属扩展，换客户端不会丢功能。

## 它不做什么

- 不替你写文章。画布只摆素材，压缩成句子是你的事。
- 不总结笔记。卡片上放的是原文，总结会丢掉精确的表达、数字和语气。
- 不硬凑分支。某支没有相关笔记就空着，空着本身就是信息。

## 几条设计原则

只摘原文，不做概括。按论证角色分堆，不按材料类型分堆。缺口比满更值钱。宁缺毋滥，只有三篇真相关就放三篇。

## 许可

MIT
