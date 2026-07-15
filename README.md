# Ivan Skills 管理中心

这个仓库用于统一管理我的全局 AI Agent skills，当前以 `skills/` 目录为唯一事实来源。

## 全局管理模型

- Skill 正本：`~/.agents/skills/<skill>`，由本仓库统一版本管理。
- Codex：直接读取 `~/.agents/skills`，无需在 `~/.codex/skills` 创建重复链接。
- Claude Code：通过 `~/.claude/skills/<skill>` 软链接到同一份正本，不保留重复的实体副本。
- 外部来源：统一记录在 `.skill-lock.json`，避免复制多份后产生版本漂移。

## 安装与同步

交互式安装（可选 skill 和 agent）：

```bash
npx skills add https://github.com/Rabbit-Ivan/Ivan-skills/tree/main/skills
```

全量安装（推荐）：

```bash
npx -y skills add https://github.com/Rabbit-Ivan/Ivan-skills/tree/main/skills --all --global
```

查看可安装 skills：

```bash
npx -y skills add https://github.com/Rabbit-Ivan/Ivan-skills/tree/main/skills --list
```

安装单个 skill（以 pdf 为例）：

```bash
npx -y skills add https://github.com/Rabbit-Ivan/Ivan-skills/tree/main/skills/pdf --global
```

## 仓库结构

```text
Ivan-skills/
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md
│       ├── references/      # 可选
│       ├── scripts/         # 可选
│       ├── assets/          # 可选
│       └── ...
├── AGENTS.md
├── README.md
└── SKILL.md
```

说明：
- 当前正式管理 76 个 skill 目录、675 个 skill 文件。
- 每个 skill 至少包含 `SKILL.md`。
- `skills_backup_20260214/` 仅作本地备份，不进入版本管理。

## hai-stack 上游

当前正式纳管 `hylarucoder/hai-stack` 的 20 个最新版 skill。上游内容保存在 `skills/` 中，Codex 直接读取，Claude Code 使用软链接；来源、路径和内容哈希由 `.skill-lock.json` 追踪。

本次同步基线：`f9af2306f5bced6a199dc6ba155ea3cd318ee570`（2026-07-10）。

## 能力路由

- `prd-intake` 负责把会议纪要、表格、图片和口述记录整理成需求输入简报；需要正式 PRD 时继续交给 `hai-prd`。
- Codex 内置 `skill-creator` 负责基础 skill 创建；仓库中的 `skill-creator-evals` 专注评测、基准测试与触发边界优化。
- Claude Code 使用仓库中的 `remotion-best-practices`；Codex 优先使用插件提供的 `remotion:remotion-best-practices`。
- BenZenith 前端规范统一由 `benzenith-frontend-design` 提供，按任务类型按需加载官网或通用品牌页面参考资料。

## 维护流程

1. 新建分支：`git checkout -b feature/<topic>`。
2. 在 `skills/` 中新增或更新 skill。
3. 如有必要，同步更新 `README.md` / `AGENTS.md`。
4. 本地自检后提交并推送分支。
5. 通过 PR 合并到 `main`。

## 命名规范

- skill 目录名使用 kebab-case，例如：`wechat-article-writer`。
- 入口文件名统一为 `SKILL.md`。
- 附加资料按用途放到 `references/`、`scripts/`、`assets/` 等子目录。
