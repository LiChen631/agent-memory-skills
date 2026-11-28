# Agent 长期记忆管理技能包

跨会话持久记忆：长期原则 + 短期工作台双轨结构，支持合并去重、冲突消解、归档回滚。

## 内容

共 **2** 个技能：

| 技能 | 说明 |
|---|---|
| `memory-consolidate` | Use when the user asks to consolidate, merge, deduplicate, or reorganize accumulated dsh-memory-evolve memories (global long-term memory, user profile, project  |
| `context-memory-keeper` | Manages persistent memory. Invoke to read active context or archive old tasks. Structure: Long-term Principles (Rules) + Short-term Workbench (Tasks). |

## 安装

技能是纯 Markdown + 脚本的目录（`SKILL.md` + 可选 `scripts/`），任何支持 Agent Skills 的客户端都能用。

### Codex

```bash
# 用户级（所有项目可用）
git clone https://github.com/<your-org>/agent-memory-skills.git /tmp/agent-memory-skills
cp -r /tmp/agent-memory-skills/skills/* ~/.agents/skills/

# Windows PowerShell
git clone https://github.com/<your-org>/agent-memory-skills.git $env:TEMP\agent-memory-skills
Copy-Item $env:TEMP\agent-memory-skills\skills\* $env:USERPROFILE\.agents\skills\ -Recurse
```

### Claude Code

把 `skills/<name>/` 复制到 `~/.claude/skills/`（或项目的 `.claude/skills/`）。

## 技能之间如何协作

技能通过 `SKILL.md` 里的 description 自动匹配触发；也可以显式点名（如 `$paper-workflow-orchestrator`）。
编排型技能（`*-orchestrator`）会调用其它技能，建议整包安装，不要只装单个。

## 许可

MIT，见 `LICENSE`。
