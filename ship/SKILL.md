---
name: ship
description: 用户输入 /ship 时使用：把 Orca 子工作树的改动交给与子 agent 不同模型家族的审核 bot 审核，有问题让原子 agent 修复（最多 3 轮），通过后合并到 main、清理子分支与子工作树、推送远端，用户点名目标时再部署。
---

# /ship

用法：

```text
/ship          # 审核 → 修复 → 合并 → 清理 → 推送
/ship 234      # 同上，最后部署到 234
```

参数解析：参数能匹配到某个 Orca 工作树名或分支时，它指定**工作树**；其余参数（如 `234`、`生产`、“部署到 234”）都是**部署目标**。没有部署目标就不部署。

没指定工作树时自动选：当前项目下有提交领先 main 的子工作树（`ORCA worktree list --json` 中挂在主仓库下的 Git 工作树）。恰好一个就用它；多个时列出各自分支、领先提交数和最后提交信息让用户选；没有就报告“没有可交付的子工作树”并结束。

执行 `/ship` 即为用户对本次三件事的明确授权：推送 main、删除子分支（含远端同名分支）、部署到点名目标（仅当点名了目标）。授权只覆盖这一个工作树和这一个目标。

所有 Orca 命令先按 `orchestration` skill 解析 CLI 并读取版本匹配指南（`ORCA skills get orchestration`）。多行内容写入文件后用 `--body-file` / `--spec-file` 传递。发出消息后结束本轮，等 Orca 唤醒；不要轮询。

## 1. 定位

1. 按上面的参数解析确定工作树，用 `ORCA worktree list --json` 拿到路径与分支；`ORCA orchestration worker-list --environment local` 找到在该工作树里干活的 dispatch（记下 dispatch id 和 agent/model）。
2. 在主仓库确认：当前在 main、工作区干净、`git fetch` 后与 `origin/main` 一致或可快进（`git pull --ff-only`）。
3. 在子工作树确认：工作区干净、相对 main 有提交。有未提交改动时先让子 agent 提交，不替它提交。
4. 找需求来源：提交信息里的 Issue 号、仓库规格文件、或派发时的任务说明。

完成标准：工作树路径、分支、merge-base、子 agent dispatch、需求来源、审核 bot 六项都已确定；任一项缺失且无法推断时问用户。

### 选审核 bot

审核 bot 与写代码的子 agent 必须是**不同模型家族**。按子 agent 的 agent/model（`worker-list` 的 `agent=` 字段，或派发时记录的模型）选：

| 子 agent 的模型 | 审核 bot | bot 应运行在 |
| --- | --- | --- |
| GPT 家族（`codex`、`gpt-*`） | `bot:代码审核` | agy（`antigravity`）或 `claude`，模型 Claude Opus 5.5 (High) |
| Claude 或 Gemini 家族（`claude-*`、`gemini-*`、`antigravity`） | `bot:代码审核-GPT` | `codex`，模型 GPT-6.2-Astra (high) |

用 `ORCA bot list --json` 核对：选中的 bot 存在，且它的 `agent` 字段与子 agent 不属同一家族（`codex` 算 GPT；`antigravity`、`claude` 算非 GPT）。子 agent 模型无法判断、bot 不存在、或 bot 的 agent 与子 agent 同家族时：停止，告诉用户哪个 bot 需要在 Orca 的 bot 设置里建立或改成什么 agent 与模型。

## 2. 审核循环（上限 3 轮）

每轮：

1. 写审核请求文件，发给上一步选定的审核 bot：
   `ORCA orchestration send --to bot:<审核 bot> --type question --subject "审核 <分支> 第 N 轮" --body-file <文件>`
   请求内容：工作树绝对路径；`git -C <路径> diff --merge-base main` 与提交列表命令；需求来源；仓库的编码规范文件（CODING_STANDARDS.md、AGENTS.md 及其指向的文档）；上一轮问题清单（第 2、3 轮）。要求 bot 按两条轴（规范、需求）审核，回复第一行固定为 `结论: 通过` 或 `结论: 需修改`，问题逐条标注 `阻塞` 或 `建议`，并引用文件与行号。
2. 结束本轮，等 bot 回复唤醒。
3. 判定：没有 `阻塞` 项即为**通过**，进入第 3 步。有 `阻塞` 项：把阻塞项（附上建议项，标明可选）作为 handoff 发给原子 agent：
   `ORCA orchestration send --to dispatch:<id> --type handoff --subject "审核修复第 N 轮" --body-file <文件>`
   要求它修复、按仓库验证入口自测、本地提交（不 push、不合并），然后 worker_done。原 dispatch 无法接收时，用 `worker-start --worktree path:<路径> --agent <原 agent> --model <原模型>` 在同一工作树开新子 agent。
4. 子 agent 报告后，亲自核对它的修复 diff 确实覆盖了阻塞项，再进入下一轮审核。

第 3 轮仍有阻塞项：停止，向用户报告剩余问题和三轮记录，等待指示。

## 3. 合并

1. 主仓库再次 `git fetch`，main 可快进则先快进。
2. `git merge --no-ff <分支> -m "Merge branch '<分支>'"`。有冲突：`git merge --abort`，把冲突交给子 agent 在子工作树里合入 main 并解决，回到第 2 步（计入轮数）。
3. 按仓库 AGENTS.md / 验证文档运行合并后检查（例如 `scripts/check.sh --fast`；涉及迁移按文档跑完整门禁）。失败：`git reset --keep ORIG_HEAD` 撤回这个未推送的合并，把失败交给子 agent 修复，回到第 2 步。

完成标准：main 上有合并提交，合并后检查通过，工作区干净。

## 4. 清理

1. 释放该工作树上所有已结束的子 agent：`ORCA orchestration worker-release --dispatch <id>`。
2. `ORCA worktree rm --worktree path:<路径> --delete-branch`。
3. 远端存在同名分支时 `git push origin --delete <分支>`。
4. 核对：`git worktree list` 不再含该路径，`git branch --list <分支>` 为空。

## 5. 推送

`git push origin main`。被拒绝时停止并报告，保持本地合并结果，不强推。

## 6. 部署（仅当点名了部署目标）

1. 在仓库文档里找到该目标的发布流程：AGENTS.md、`docs/agents/verification.md`、`deploy/README.md`，以及该目标最近一次部署记录（如 `designs/verification/production-<目标>-release-*.md` 和同目录 `runs/` 下的脚本）。目标在文档里找不到或对应多台机器时，停下问用户。
2. 按文档流程执行：从已推送的干净提交构建发布包，备份，迁移，切换，部署后核验。以上一次的部署脚本为模板，只改提交号、迁移版本与本次特有的断言。
3. 按仓库惯例写部署记录与日志，提交并推送。
4. 仓库收尾流程要求关票时（如 workstation 的 `scripts/close-issue.py`），按 `docs/agents/closeout-tools.md` 准备证据并关票；证据准备可交给子 agent，关票命令由你在 main 上执行。

任何一步失败：停在当前阶段，按记录里的回退方案说明现状，向用户报告，不自行重试破坏性步骤。

## 7. 报告

一段话列出：所用审核 bot、审核轮数与每轮结论、合并提交号、清理结果、推送结果、部署目标与核验结果（或“未部署”）、Issue 状态、遗留问题。
