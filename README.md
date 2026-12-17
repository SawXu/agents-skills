# Agents Skills

SawXu 的 AI 编码助手技能集


## 安装

```bash
npx skills add SawXu/agents-skills
```

[`skills`](https://www.npmjs.com/package/skills) CLI 会自动检测已安装的 AI 代理并提供交互式选择。使用 `-g` 全局安装，或 `-y` 安装所有技能。

支持 Claude Code、Cursor、Codex、OpenCode、GitHub Copilot、Antigravity、Roo Code 等。

### Claude Code Marketplace

Claude Code 用户也可通过 Marketplace 安装：

```bash
# 添加 marketplace
/plugin marketplace add SawXu/agents-skills

# 安装单个技能
/plugin install <skill-name>@agents-skills
```

### 手动安装

克隆仓库并将技能文件夹复制到对应代理的目录：

| 代理        | 项目级路径         | 全局路径                    |
| ----------- | ------------------ | --------------------------- |
| Claude Code | `.claude/skills/`  | `~/.claude/skills/`         |
| Cursor      | `.cursor/skills/`  | `~/.cursor/skills/`         |
| Codex       | `.codex/skills/`   | `~/.codex/skills/`          |
| OpenCode    | `.opencode/skill/` | `~/.config/opencode/skill/` |
| Copilot     | `.github/skills/`  | —                           |

## 技能列表

| 技能 | 说明 |
| ---- | ---- |
| `multica-tasks` | 读取 lsagents.listenai.com 上的任务时使用，包括该站任务链接或该站上下文中的任务编号。 |
| `pr-watch` | 用户要求持续跟进时，启动和推送后立即限时等 CI、复核 AI Review，Orca 每 10 分钟复用 Pi 会话兜底，逐条核实意见，按授权修复、验证、推送并处理讨论，不合并。需 Git 和已登录的 `gh` 或 `glab`。 |
| `pr-commits-tidy` | 支持模型调用或手动调用。整理 PR/MR 的 commits：合并重复提交与同一目的的修补，rebase 目标分支后用 `--force-with-lease` 推送 |
| `pr-ci-review-fix` | 手动调用。用 `glab` / `gh` 检查 CI 中的 AI review 意见，修复有效问题，对无须修改的意见回复原因；修复后用 `pr-commits-tidy` 整理提交并更新 PR/MR，再回复和 Resolve。Marketplace 插件包含提交整理技能；合并由用户执行 |
| `weekly-report-assistant` | 自动化周报/月报与绩效填写：通过私有 SeaTable API 读取并按月汇总周报，结合 GitLab 或本地 git 活动生成摘要；支持使用 OpenCLI 写入 SeaTable Slate 和薪人薪事 KPI，逐项校验权重与内容并默认仅保存草稿 |
| `pubg-self-knock-elim-trimmer` | 处理 PUBG/NVIDIA Highlights 中“自己被击倒或被淘汰”的 `.淘汰.DVR.mp4`，排除 `淘汰画面/击倒画面` 等对手回放，可用 PaddleOCR 识别下方 `击倒了你/淘汰了你` 文字或用血条启发式定位，保留事件前后片段并按时间顺序合成 |

## 技能工作原理

技能遵循 [Agent Skills](https://agentskills.io) 开放格式，有两种激活方式：

1. **自动发现** — 代理读取每个技能的 `description`，在与当前任务相关时自动加载
2. **手动调用** — 输入 `/skill-name`（如 `/my-skill`）显式加载技能

## 仓库结构

遵循 [agentskills](https://github.com/agentskills/agentskills) 标准格式。

```
agents-skills/
├── skills/                 # 技能目录（agentskills 格式）
│   └── <skill-name>/
│       ├── SKILL.md        # 入口文件（含 frontmatter）
│       └── references/     # 按需加载的参考文档
└── .claude-plugin/
    └── marketplace.json    # Claude Code Marketplace 清单
```

### SKILL.md 格式

每个技能入口使用 YAML frontmatter：

```yaml
---
name: skill-name
description: 何时使用此技能 — 触发条件和使用场景
license: MIT
---

# 技能标题

简要概述及指向 references 子文件的快速参考表。
```

### 渐进式加载

技能采用渐进式加载 — 主 `SKILL.md` 保持精简（约 300 tokens），通过 `references/` 子文件按需加载详细内容，最大限度减少上下文占用。

## 参考资料

- [Agent Skills 规范](https://agentskills.io) - AI 代理能力扩展的开放格式
- [Claude Code Skills](https://code.claude.com/docs/en/skills) - Claude Code 中的技能
- [VS Code Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills) - GitHub Copilot 技能
- [GitHub Agent Skills 文档](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) - 关于代理技能

## 许可证

MIT — Copyright (c) 2026 SawXu
