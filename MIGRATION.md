# iFlow -> Claude Code 迁移说明

## 迁移表

| iFlow 旧设计 | Claude Code 新设计 | 本包落地文件 |
|---|---|---|
| `IFLOW.md` 项目总说明 | 精简为始终加载的 `CLAUDE.md`，只放长期规则 | `CLAUDE.md` |
| `/long-running-init` command | 项目级 skill，支持需求澄清/brainstorm 后再落盘 | `.claude/skills/long-running-init/SKILL.md` |
| `/long-running-coding` command | orchestrator skill，只编排，不亲自承担 builder 角色 | `.claude/skills/long-running-coding/SKILL.md` |
| `/long-running-status` command | status skill，读取新版状态机并汇总 | `.claude/skills/long-running-status/SKILL.md` |
| `.iflow/progress.md` | `.claude/long-running/progress.md` | 由 `/long-running-init` 生成；模板在 `templates/progress.template.md` |
| `.iflow/features.json` | `.claude/long-running/features.json`，新增 schema/evidence/attempts/evaluator 字段 | 由 `/long-running-init` 生成；模板在 `templates/features.template.json` |
| `todo_write` / `todo_read` | 不再依赖 iFlow todo；以 `features.json` 为任务源 | `features.schema.json` + skills |
| `save_memory` | 改为写 `progress.md`、`decisions.md`、`handoff.md` | 由 skills 维护 |
| “每次只做一个功能”软规则 | `active-feature.json` 锁文件 + hooks | `.claude/hooks/pre_tool_gate.py`, `stop_state_check.py` |
| “测试通过才能 completed”软规则 | evidence + evaluator PASS + completion gate | `.claude/agents/evaluator.md`, `.claude/hooks/pre_tool_gate.py` |
| 会话结束前更新状态 | Stop hook 检查 dirty/evidence/progress/features | `.claude/hooks/stop_state_check.py` |
| `init.sh` 单脚本 | 建议拆为 `scripts/bootstrap.sh`、`scripts/check.sh`、`scripts/test.sh`；由 init skill 根据项目生成 | `.claude/skills/long-running-init/SKILL.md` |
| 自己实现 `/feature-dev` | 不实现；外部插件已安装，本 harness 只生成 handoff 并约束结果 | `.claude/skills/long-running-coding/SKILL.md` |

## 新状态机

旧状态：

```text
pending / in_progress / completed / blocked
```

新状态：

```text
pending / in_progress / ready_for_eval / needs_work / completed / blocked
```

新增状态的原因：

- `ready_for_eval`：feature-dev 完成实现，但尚未由独立 evaluator 验收。
- `needs_work`：evaluator 明确发现未满足验收标准，需要下一轮 feature-dev 修复。

## 新 features.json 关键字段

```json
{
  "id": "F001",
  "title": "Feature title",
  "description": "What to build",
  "priority": "high",
  "status": "pending",
  "dependsOn": [],
  "acceptanceCriteria": [
    { "id": "AC001", "text": "Concrete criterion", "status": "unknown", "evidence": [] }
  ],
  "testPlan": [],
  "evidence": {
    "directory": ".claude/long-running/evidence/F001",
    "testCommand": null,
    "testOutputFile": null,
    "evaluatorReport": null
  },
  "attempts": [],
  "completedAt": null
}
```

## feature-dev 外部插件适配原则

- `feature-dev` 是 builder，不是状态机 owner。
- `/long-running-coding` 负责选择 feature、写 `active-feature.json`、生成 handoff。
- `/feature-dev` 负责实现一个 feature 并留下证据。
- `evaluator` 负责按 acceptanceCriteria 验收。
- `/long-running-coding` 在 evaluator PASS 后才把 feature 标记为 `completed`。

## 从已有 `.iflow/` 项目迁移数据

可以让 Claude Code 执行：

```text
请读取 .iflow/progress.md 和 .iflow/features.json，按 MIGRATION.md 的新 schema 迁移到 .claude/long-running/，保留原始 id、description、steps、acceptanceCriteria、status 和 completedAt；新增缺省的 title、dependsOn、testPlan、evidence、attempts 字段。
```

迁移后运行：

```bash
python3 .claude/hooks/validate_features.py
```

通过后再开始使用：

```text
/long-running-status
/long-running-coding
```
