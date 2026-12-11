---
name: ship
description: 用户输入 /ship 时使用：对 Orca 子工作树做本地快检，交给与子 agent 异族的审核 bot 审核（最多 3 轮返修），通过后合并到 main、清理子工作树与分支、推送远端并自动关闭关联 GitHub/Gitea Issue，用户点名目标时再部署。
---

# /ship

用法：

```text
/ship          # 审核 → 修复 → 合并 → 清理 → 推送与关单
/ship 234      # 同上，最后部署到 234
```

参数解析：参数能匹配到某个 Orca 工作树名或分支时，它指定**工作树**；其余参数（如 `234`、`生产`、“部署到 234”）都是**部署目标**。没有部署目标就不部署。

没指定工作树时自动选：当前项目下有提交领先 `main` 的子工作树（`ORCA worktree list --json` 中挂在主仓库下的 Git 工作树）。恰好一个就用它；多个时列出各自分支、领先提交数和最后提交信息让用户选；没有就报告“没有可交付的子工作树”并结束。

执行 `/ship` 即为用户对本次三件事的明确授权：推送 `main`、删除子分支（含远端同名分支）、部署到点名目标（仅当点名了目标）。授权只覆盖这一个工作树和这一个目标。

所有 Orca 命令先按 `orchestration` skill 解析 CLI 并读取版本匹配指南（`ORCA skills get orchestration`）。多行内容写入文件后用 `--body-file` / `--spec-file` 传递。发出消息后结束本轮，等 Orca 唤醒；不要轮询。

## 1. 定位与送审前检查

1. **定位工作树与元数据**：按参数解析确定工作树，用 `ORCA worktree list --json` 记下绝对路径、分支、`linkedIssue` 与 `comment`（供需求核对和第 5 步关单用）。
2. **探测子 agent、模型与联系地址（四级回退链，按序命中即止）**：
   1. 查 `ORCA orchestration worker-list --environment local`（确认返回 `scope.source=all`；若当前会话绑定了 Run 导致未命中，须跨 Run 检索），按工作树路径匹配最新 `dispatchId` 并读取实时 `agent=<agent>/<model>`。
   2. 若命中 dispatch 但无实时 `agent=`（已退出/已释放的 worker 不再输出该字段），查 `ORCA orchestration worker-show --dispatch <id> --json --full` 读取 `worker.startOptions.launch.effective`（含 `agent`、`model`、`effort`）；若为返修 follow-up 且 `model` 为 `null`，沿 `dispatch.followUpOf` 追溯到最初的 dispatch。
   3. 若该工作树无 orchestration dispatch（手动开启的对话），查 `ORCA worktree ps --json` 中该工作树的 `agents[].agentType` 与 `address`（`orca_session_id:<id>`）。
   4. 兜底解析 worktree `comment` 中的 `[<agent>/<model>/<effort>]` 标记。四级均无法判断时停止并问用户。
3. **主仓库同步核对**：确认主仓库当前在 `main`、工作区干净，`git fetch` 后执行 `git rev-list --left-right --count origin/main...main`：
   - 落后于 `origin/main`：`git pull --ff-only`。
   - 与 `origin/main` 分叉：停止并向用户报告。
   - 领先于 `origin/main`：列出将被一并推送的本地未推提交并请用户确认后再继续，避免误推未打算发布的本地改动。
4. **子工作树干净与本地快检**：
   - 用 `git -C <路径> status --porcelain` 确认工作区完全干净（含未跟踪残留文件），且相对 `main` 有新提交；有未提交改动或残留文件时先交由子 agent 清理并提交，不替它提交。
   - 按目标仓库 `AGENTS.md` / 验证文档，先在子工作树执行一次快速门禁（如 `scripts/check.sh --fast` 或对应单测/lint）；未通过则直接打回子 agent 修复，通过后再唤醒审核 bot。
5. **提取需求来源与关联 Issue**：按优先级提取关联 Issue 号：`linkedIssue` → worktree `comment`（如 `GitHub #N` / `Gitea #N`）→ 分支名或提交信息里的 `#N`。若存在关联 Issue，提前读取标题、链接、正文与关键评论（GitHub 用 `gh issue view <N>`，Gitea 用 `tea api repos/<slug>/issues/<N>` 及 `/comments`）；无 Issue 时以仓库规格文件或派发说明为准。

完成标准：工作树路径、分支、`merge-base`、子 agent 联系地址（`dispatch:<id>` 或 `orca_session_id:<id>`）与 `agent/model/effort`、本地快检通过、需求来源、审核 bot 七项全部确认；任一项缺失且无法推断时问用户。

### 选审核 bot

审核 bot 与写代码的子 agent 必须分属**不同模型家族**（优先按上一步探测到的 `model` 判定，无 `model` 时按 `agent` 判定；`pi` 等多模型 agent 必须看其实际 `model`，bot 具体模型以 Orca 的 bot 设置为准）：

| 子 agent 所属家族 | 判定依据（`model` / `agent`） | 审核 bot | bot 应运行在 |
| --- | --- | --- | --- |
| GPT 家族 | `agent=codex`，或 `model` 含 `gpt-*`、`codex`、`o1`/`o3`/`o4` 等 OpenAI GPT/推理模型 | `bot:代码审核` | `antigravity` 或 `claude`（非 GPT 模型） |
| 非 GPT 家族 | `agent=antigravity`/`claude`，或 `model` 为 `claude-*`、`gemini-*`、`glm-*`、`deepseek-*`、`kimi-*`、`minimax-*`、`qwen-*` 等明确的非 GPT 模型 | `bot:代码审核-GPT` | `codex`（GPT 家族模型） |

用 `ORCA bot list --json` 核对：选中的 bot 存在，且其 `agent` 字段与子 agent 异族（`codex` 属 GPT；`antigravity`、`claude` 属非 GPT）。`pi` 等多模型 agent 未探测到具体 `model`、子 agent 家族无法判断、bot 不存在、或 bot 与子 agent 同家族时：停止，告知用户需确认模型或调整哪个 bot。

## 2. 审核循环（上限 3 轮）

每轮：

1. **发送审核请求**：写审核请求文件，发给选定的审核 bot：
   `ORCA orchestration send --to bot:<审核 bot> --type question --subject "审核 <分支> 第 N 轮" --body-file <文件>`
   请求内容包含：
   - 工作树绝对路径、`merge-base`、`git -C <路径> diff --merge-base main` 与 `git -C <路径> log --stat main..HEAD` 命令；
   - 需求来源：有关联 Issue 时直接附上 Issue 编号、标题、链接、核心验收标准及精确查看命令（`gh issue view` / `tea api`），否则附规格文件路径或任务说明；
   - 仓库编码规范文件（`CODING_STANDARDS.md`、`AGENTS.md` 及其指向的文档）；
   - 第 2、3 轮额外附上：上一轮问题清单，以及本轮增量改动命令 `git -C <路径> diff <上轮SHA>..HEAD`。
   要求 bot 按两条轴（规范、需求）只读审核，回复第一行固定为 `结论: 通过` 或 `结论: 需修改`，问题逐条标注 `阻塞` 或 `建议`，并引用文件与行号。
2. **等待唤醒**：结束本轮，等 bot 回复唤醒。
3. **判定与返修**：没有 `阻塞` 项即为**通过**，进入第 3 步。有 `阻塞` 项时，记下当前子分支 `HEAD` SHA（供下轮增量 diff），将阻塞项（附上建议项并标明可选）作为 handoff 退回子 agent，要求它修复、按仓库验证入口自测、本地提交（不 push、不合并）后回报：
   - 有 `dispatch:<id>`：`ORCA orchestration send --to dispatch:<id> --type handoff --subject "审核修复第 N 轮" --body-file <文件>`（已结束的 dispatch 也可直接用 `send` 作为 follow-up 唤醒）；
   - 无 dispatch（手动对话）：发给 `orca_session_id:<id>`；
   - 原目标无法接收时：在同一工作树执行 `ORCA orchestration worker-start --environment local --worktree path:<路径> --agent <原 agent> [--model <原模型>] [--effort <原 effort>] --spec-file <文件>`（仅传入已探测到的非空参数）。
4. **核对返修**：子 agent 报告后，亲自核对增量 diff 确实覆盖全部阻塞项且 `git -C <路径> status --porcelain` 干净，再进入下一轮审核。

第 3 轮仍有阻塞项：停止，保留子工作树，向用户报告剩余问题和三轮记录，等待指示。

## 3. 合并

1. 主仓库再次 `git fetch`；`main` 落后于 `origin/main` 则先 `git pull --ff-only`，分叉则停止并报告。
2. `git merge --no-ff <分支> -m "Merge branch '<分支>'"`。有冲突：`git merge --abort`，把冲突交给子 agent 在子工作树里合入 `main` 并解决，回到第 2 步（计入轮数）。
3. 按仓库 `AGENTS.md` / 验证文档运行合并后检查（例如 `scripts/check.sh --fast`；涉及迁移按文档跑完整门禁）。失败：`git reset --keep ORIG_HEAD` 撤回这个未推送的合并，把失败交给子 agent 修复，回到第 2 步。

完成标准：`main` 上有合并提交，合并后检查通过，工作区干净。

## 4. 清理

1. 仅对该工作树上 `terminalState` 非 `released`（如 `active`、`reclaimable`、`retained`）的 dispatch 执行释放：`ORCA orchestration worker-release --dispatch <id>`。
2. `ORCA worktree rm --worktree path:<路径> --delete-branch`。
3. 远端存在同名分支时 `git push origin --delete <分支>`。
4. 核对：`git worktree list` 不再含该路径，`git branch --list <分支>` 为空。

## 5. 推送与关单

1. `git push origin main`。被拒绝时停止并报告，保持本地合并结果，不强推。
2. 推送成功后，若定位阶段记下了关联 Issue，且本次不会走第 6 步仓库专属的部署后关票工具（`docs/agents/closeout-tools.md`），在主仓库根据 `git remote get-url origin` 识别平台，自动评论合并提交号、清理进度标签并关闭 Issue（以便解锁下游依赖单）：
   - **GitHub**（remote 指向 `github.com`）：
     `gh issue comment <N> --body "已通过 /ship 审核并合入 main（<合并提交号>）。"`
     `gh issue edit <N> --remove-label in-progress --remove-label in-review`（标签不存在时忽略）
     `gh issue close <N>`
   - **Gitea**（非 GitHub 且匹配已登录 `tea` 实例）：
     `tea comment <N> "已通过 /ship 审核并合入 main（<合并提交号>）。"`
     `tea issues edit <N> --remove-labels in-progress`
     `tea issues edit <N> --remove-labels in-review`
     `tea issues close <N>`
3. 若关单或改标签失败，不回滚已完成的推送，记下报错并在第 7 步报告中醒目标出。

## 6. 部署（仅当点名了部署目标）

1. 在仓库文档里找到该目标的发布流程：`AGENTS.md`、`docs/agents/verification.md`、`deploy/README.md`，以及该目标最近一次部署记录（如 `designs/verification/production-<目标>-release-*.md` 和同目录 `runs/` 下的脚本）。目标在文档里找不到或对应多台机器时，停下问用户。
2. 按文档流程执行：从已推送的干净提交构建发布包，备份，迁移，切换，部署后核验。以上一次的部署脚本为模板，只改提交号、迁移版本与本次特有的断言。
3. 按仓库惯例写部署记录与日志，提交并推送。
4. 仓库收尾流程要求关票时（如 workstation 的 `scripts/close-issue.py`），按 `docs/agents/closeout-tools.md` 准备证据并关票；证据准备可交给子 agent，关票命令由你在 `main` 上执行。

任何一步失败：停在当前阶段，按记录里的回退方案说明现状，向用户报告，不自行重试破坏性步骤。

## 7. 报告

一段话列出：所用审核 bot、审核轮数与每轮结论、合并提交号、清理结果、推送结果、部署目标与核验结果（或“未部署”）、Issue 状态（含关单失败告警）、遗留问题。
