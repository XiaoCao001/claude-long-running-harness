# Claude Long-Running Harness

一个为 [Claude Code](https://claude.ai/code) 设计的**长程项目开发 harness**。灵感来源于 [cwc-long-running-agents](https://github.com/anthropics-ai/cwc-long-running-agents)，从 iFlow CLI 的 long-running workflow 迁移并升级而来。

解决的核心问题：**跨多个 Claude Code 会话持续开发大型项目时，如何保持进度可见、状态一致、质量可控。**

## 设计哲学

```
CLAUDE.md  → 宪法（短规则，每轮加载）
Skills     → 操作手册（按需触发，不占上下文）
Hooks      → 法律（硬门禁，确定性执行）
Evaluator  → 审计员（独立验收，不写代码）
State      → 外部记忆（跨会话持久化）
```

Harness 本身是**编排器**，不是构建器。业务实现交给外部 `/feature-dev` 插件。

## 前置条件

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI 或 IDE 扩展
- [feature-dev 插件](https://claude.ai/plugins)（负责实际编码实现）
- `python3` + `git`（用于 hooks 和版本管理）

## 快速开始

### 1. 安装到你的项目

```bash
# 克隆本仓库后，运行安装脚本
./scripts/install-into-project.sh /path/to/your-project

cd /path/to/your-project
chmod +x .claude/hooks/*.py scripts/*.sh
```

如果目标项目已有 `CLAUDE.md` 或 `.claude/settings.json`，脚本会自动跳过它们——你需要手动合并。

### 2. 初始化

在 Claude Code 中打开目标项目：

```text
/long-running-init
```

Claude 会与你对话澄清需求，然后生成：
- `.claude/long-running/features.json`（结构化功能清单）
- `.claude/long-running/progress.md`（人类可读的交接记录）
- `.claude/long-running/decisions.md`（长期设计决策）
- `.claude/long-running/handoff.md`（下一轮最短交接）

### 3. 开始开发

```text
/long-running-coding
```

每次运行会自动：
1. 选择下一个待完成的 feature
2. 设置 active feature lock
3. 委托给 `feature-dev` 插件实现
4. 收集测试和运行证据
5. 调 `evaluator` agent 独立验收
6. 更新状态、记录进度、git commit

### 4. 查看状态

```text
/long-running-status
```

### 5. 修复状态不一致

```text
/long-running-repair
```

## 可用命令

| 命令 | 用途 |
|------|------|
| `/long-running-init` | 需求澄清 → 功能拆解 → 生成状态文件 |
| `/long-running-coding [F00X]` | 选 feature → 委托开发 → 验收 → 收尾 |
| `/long-running-status` | 汇总进度、active feature 和证据健康检查 |
| `/long-running-repair` | 检测并修复 features.json / progress.md / evidence / git 之间的不一致 |

## 架构

```
用户 /long-running-coding
        │
        ▼
long-running-coding skill（编排器）
  ├─ Phase 1: 读 progress / features / git log
  ├─ Phase 2: 选择下一个 feature（优先级 + 依赖检查）
  ├─ Phase 3: 写 active-feature.json 锁文件
  ├─ Phase 4: 生成 handoff → 委托外部 /feature-dev
  ├─ Phase 5: 收集 evidence（logs, diffs, screenshots）
  ├─ Phase 6: 调 evaluator agent 独立验收
  └─ Phase 7: PASS → completed + commit
                NEEDS_WORK → needs_work + findings（3 次自动 escalate 为 blocked）
                BLOCKED → blocked + 等待人工介入
        │
        ▼
Hooks 全生命周期门禁
  PreToolUse → 没 active feature 不准改业务代码
            → 没 evaluator PASS 不准标 completed
  PostToolUse → 自动追踪 dirty 文件
  Stop → dirty 没 evidence/progress/commit 不准退出
```

## 状态机

```
pending → in_progress → ready_for_eval → completed
                       ↓                ↑
                    needs_work ─────────┘
                       ↓
                    blocked
```

| 状态 | 含义 |
|------|------|
| `pending` | 等待开发 |
| `in_progress` | feature-dev 正在实现 |
| `ready_for_eval` | 实现完成，等待独立验收 |
| `needs_work` | 验收不通过，需要修复 |
| `completed` | 验收通过，已提交 |
| `blocked` | 被阻塞（3 次 NEEDS_WORK 或外部依赖） |

## 目录结构

```
your-project/
├── CLAUDE.md                       # 项目宪法（始终加载）
├── .claude/
│   ├── settings.json               # hooks 和权限配置
│   ├── agents/
│   │   └── evaluator.md            # 独立验收 agent（只读）
│   ├── hooks/
│   │   ├── _harness_lib.py         # 共享工具库
│   │   ├── pre_tool_gate.py        # 编辑门禁
│   │   ├── guard_bash.py           # 危险命令拦截
│   │   ├── mark_dirty.py           # 文件修改追踪
│   │   ├── validate_features.py    # Schema 校验
│   │   ├── stop_state_check.py     # 退出检查
│   │   ├── enter_feature_dev.py    # 用户直接调 feature-dev 时同步状态
│   │   └── gate_feature_dev_skill.py # Claude 调 feature-dev 时同步状态
│   ├── skills/
│   │   ├── long-running-init/SKILL.md
│   │   ├── long-running-coding/SKILL.md
│   │   ├── long-running-status/SKILL.md
│   │   └── long-running-repair/SKILL.md
│   └── long-running/
│       ├── features.schema.json    # features.json 的 JSON Schema
│       ├── templates/              # 状态文件模板
│       ├── evidence/               # 测试日志、screenshots、diff
│       ├── findings/               # evaluator 发现的问题
│       └── runtime/                # 临时运行状态
├── scripts/
│   ├── install-into-project.sh     # 安装脚本
│   └── check-harness.sh            # 健康检查
├── LICENSE
└── README.md
```

## Hooks 门禁一览

| Hook | 触发时机 | 拦截内容 |
|------|----------|----------|
| `pre_tool_gate.py` | Edit/Write/MultiEdit 前 | 无 active feature 不准改业务代码；无 evaluator PASS 不准标 completed；3 次重试后禁止继续 |
| `guard_bash.py` | Bash 前 | `rm -rf /`、`sudo`、`git push --force` 等危险命令 |
| `mark_dirty.py` | Edit/Write/MultiEdit 后 | 自动在 active-feature.json 中记录 changedFiles |
| `validate_features.py` | PostToolBatch | features.json schema + 语义校验（重试上限、状态一致性等） |
| `stop_state_check.py` | Stop | dirty 但没有 evidence/progress/commit → 不准退出 |
| `enter_feature_dev.py` | 用户输入含 feature-dev | 自动同步 active-feature.json |
| `gate_feature_dev_skill.py` | Skill(feature-dev) 调用前 | Claude 自动调用 feature-dev 时同步状态 |

## 从 iFlow 迁移

本 harness 从 iFlow CLI 的三个 command（`/long-running-init`、`/long-running-coding`、`/long-running-status`）迁移而来。详见 [MIGRATION.md](MIGRATION.md)。

主要变化：
- `.iflow/` → `.claude/long-running/`
- `IFLOW.md` → 精简为 `CLAUDE.md`
- 软约束（"测试通过才能 completed"）→ hooks 硬门禁 + evaluator
- `save_memory` → `progress.md` + `decisions.md` + `handoff.md`
- `todo_write/todo_read` → `features.json` 作为唯一任务源
- 4 状态 → 6 状态（新增 `ready_for_eval`、`needs_work`）

## 协议

MIT — 详见 [LICENSE](LICENSE)。
