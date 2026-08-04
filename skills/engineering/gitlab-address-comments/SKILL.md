---
name: gitlab-address-comments
description: 实时读取并处理 GitLab MR 最新或未解决的 review discussions，逐条核实，在 MR source branch 对应 worktree 中做最小修复，经过 review-change-loop 后回复并 resolve。Use when the user asks to handle latest, new, or unresolved GitLab MR comments, continue reviewer feedback, or close review threads; valid fixes, already-addressed findings, unreasonable requests, and clarification-needed comments all belong here.
---

# Address GitLab Comments

处理 GitLab MR 评论时，以 live discussion state 为准。先核实评论是否成立，再决定修复、说明、拒绝或追问。不要为了让 thread 消失而机械改代码。

## 完成标准

只有同时满足以下条件才算完成：

- 使用 MR 当前 source SHA 枚举过全部非系统 notes/discussions（含 `resolvable=false`），并处理用户范围内的全部 actionable comments。
- 所有代码修改都发生在 MR source branch 对应 worktree 中。
- 有效问题已做最小修复并完成针对性验证。
- 若有代码修改，对本轮修复执行过 `/review-change-loop`，当前范围没有未解决的有效 P0、P1 或 P2。
- 每个已处理 thread 都有基于证据的回复；结论明确的 thread 已 resolve。
- 回复和 resolve 后再次读取 MR，确认 thread 状态、source SHA、未解决评论和 mergeability。

## 1. 读取 live MR 状态

从 MR URL、IID 或当前分支确定唯一目标；不要默默扩大到其他 MR。读取：

- project、MR IID、source branch、target branch、当前 source SHA、作者和 merge status；
- 当前 commits、全部非系统 notes 和 discussions，包括 `resolvable=false` 的普通评论；
- 所有 `resolvable=true && resolved=false` 的 discussions，以及每个 discussion 最新 note 和原始 diff position。

对于 `gitlab.mayidata.com`，优先使用 `glab api --hostname gitlab.mayidata.com`。该环境不要依赖 `glab api --jq`，需要过滤时把 JSON 交给本地 `jq`。project path 必须 URL encode，并处理 API 分页。

示意端点：

```text
GET /projects/:project/merge_requests/:iid
GET /projects/:project/merge_requests/:iid/commits
GET /projects/:project/merge_requests/:iid/discussions?per_page=100
```

按最新评论时间从新到旧核实。默认处理当前 unresolved discussions 和其他尚未回应的 actionable comments；已解决或纯历史评论只需枚举，不要重复处理。评论处理期间可能出现新 note；在开始写代码前、准备回复前和结束前都重新读取 live state。

## 2. 选择 MR 同分支 worktree

先运行 `git worktree list --porcelain`，优先复用**已经 checkout 到 MR source branch 的现有 worktree**。必须同时核对：

- worktree 路径仍存在；
- branch 与 MR source branch 完全一致；
- HEAD 与远端 source SHA 的关系已知；
- staged、unstaged 和 untracked 状态已检查，用户现有改动不会被覆盖。

如果同分支 worktree 有与本次修复重叠且归属不明的改动，停止并向用户说明；不要 reset、stash 或覆盖。若没有同分支 worktree，fetch 后从 `origin/<source-branch>` 创建干净的 sibling worktree。

后续代码读取、修改、测试、review、commit 和 push 全部在选定 worktree 中完成。不要在无关的 dirty checkout 中切换 MR 分支。

## 3. 逐条核实，而不是默认接受

对每个 discussion 读取当前 head 上的代码、MR diff、调用链、相关测试、仓库规范，以及能约束行为的 issue/spec。若后续 commit 已改变评论所指代码，也要以当前 head 重新判断。

将评论归为以下一种：

| 结论 | 判定 | 动作 |
| --- | --- | --- |
| `valid-fix` | 当前 head 上存在可验证的正确性、用户影响或范围内维护性问题 | 最小修复并验证 |
| `already-addressed` | 后续 commit 或现有实现已经解决，且可由代码/测试证明 | 不重复修改；回复证据 |
| `reject` | 纯偏好、吹毛求疵、过度 review、与仓库规范冲突、低概率低后果猜测，或要求超出 MR 范围的抽象 | 不改代码；有证据地解释 |
| `needs-clarification` | 评论含义或产品行为不明确，选择不同会改变实现 | 回复问题，保持 unresolved |

不要把工具已强制的格式偏好、一次性抽象、没有现实调用路径的假设，或纯审美意见包装成缺陷。拒绝评论时必须引用具体代码、测试、规范、调用路径或当前 commit；不能只说“我不同意”。

对于 `already-addressed` 或 `reject`，若证据足以形成明确结论，回复后可以 resolve；若仍需要 reviewer 确认事实或选择，则只回复，保持 unresolved。

## 4. 修复有效问题

代码修复不在本 skill 维护一套平行工程纪律。只要结论是 `valid-fix` 且需要改代码，写代码前先读取 `/review-change-loop`，并应用其步骤 1「量词域与契约」和步骤 4「不变量上移与等价类级修复」；不要等代码写完后才把它当作末端扫雷。以下只补 GitLab comment 场景的约束：

对 `valid-fix`：

1. 先用当前代码路径、失败测试或最小复现确认问题确实存在。
2. 把 reviewer 评论视为问题报告而不是补丁说明；从当前调用链和 MR 历史提炼根因、等价类与量词域。涉及异步或卸载/重挂载时，必须枚举 `触发 → 生命周期/身份变化 → 完成结果 → 状态与用户可见投影`，不能只验证评论点名的一个症状。
3. 只做关闭该根因等价类所需的最小修改；不顺手重构邻近代码，也不把同一操作所需的状态拆在不一致的生命周期中。
4. 在合适的边界补充或更新有判别力的回归测试；同一契约涉及 pending、完成态、Toast、选择/Popover、清理等多个投影时，要逐项断言或明确排除。
5. 由主 agent 运行针对性测试、lint 或 typecheck，并限制高容量命令输出。

不要因为 reviewer 提议了某种实现就照抄；修复目标是消除已证实的问题。除非用户明确要求，不要顺便 squash、rebase 或重写 MR 历史。

## 5. 强制 review gate

所有有效修复和针对性验证完成后，对**本轮评论修复 diff**调用 `/review-change-loop`。

- 这一步是对已按 `/review-change-loop` 修复纪律产出的 diff 做独立静态门禁，不是第一次引入量词域和等价类思考。
- reviewer subagents 只做静态审查，不运行测试、build、lint、typecheck 或其他验证命令。
- 主 agent 负责判断 finding 是否有效、实施修复并运行验证。
- 本 skill 的门禁比 `/review-change-loop` 默认值更严格：必须清除当前目标范围内全部**有效 P0、P1、P2**。
- reviewer 指令必须带上本 MR 已处理的同根因讨论与修复历史。若新评论是此前已宣称关闭的同一等价类的新成员，按 `/review-change-loop` 的同类泄漏熔断处理；不能因为换了一轮评论或一次 skill invocation 就重新从零计数。
- 对 over-review、nitpick 或超出范围的 finding 给出证据后拒绝，不因门禁扩大实现范围。
- 每次修复 finding 后重新验证；必要时继续复审，直到收敛。

若有效 P0/P1/P2 无法在当前范围内安全收敛，不得 push、回复“已解决”或 resolve thread；向用户报告阻塞。

## 6. Push、回复和 resolve 的顺序

有代码修改时，先通过验证和 review gate，再 commit、push 到 MR source branch，然后回复对应 discussion。不要在尚未推送的本地状态上声称已修复。

回复至少包含：

- 结论：已修复、当前已覆盖、拒绝及理由，或需要澄清；
- 关键证据：代码路径、测试结果、规范或调用链；
- 有修复时给出 commit SHA 和验证项。

API 示意：

```text
POST /projects/:project/merge_requests/:iid/discussions/:discussion_id/notes
PUT  /projects/:project/merge_requests/:iid/discussions/:discussion_id?resolved=true
```

始终先回复，再 resolve。只 resolve 自己已核实且结论明确的 discussion：

- `valid-fix`：push 后回复并 resolve；
- `already-addressed`：回复现有证据并 resolve；
- `reject`：回复反驳证据；结论明确时 resolve；
- `needs-clarification`：回复但保持 unresolved。

不要 resolve 未检查的 thread，也不要修改或删除 reviewer 原评论。

## 7. 结束前重新读取

回复和 resolve 后再次读取 MR 和 discussions，并请求 merge status recheck（若 GitLab 支持，可使用 `with_merge_status_recheck=true`）。确认：

- 远端 source SHA 是已验证的 commit；
- 目标 discussion 的回复可读且 resolved 状态正确；
- 是否在处理期间出现新的 unresolved discussion；
- 当前 mergeability、pipeline 和仍未解决的精确列表。

若出现用户范围内的新评论，继续同一循环，不要用旧快照宣布完成。最终报告使用表格列出 discussion ID、文件/行、reviewer、判断、动作、回复、resolved 状态和证据，并补充 worktree、commit、验证、review gate、当前未解决列表及 mergeability。

## 8. 复盘沉淀

对每条 `valid-fix` 评论做归因复盘：reviewer 能发现而作者提交前没发现，缺口在哪个环节。常见模式：

- **全称声明未验证**：写了「不变 / 所有 / 仅」类红线却没枚举量词域（端 / 投影 × 操作面 × 事件轨迹）；
- **事件轨迹缺失**：只核对某个时点的 pending/disabled/Toast 等状态，没有区分「保持卸载」「同 scope 重挂载」「异 scope 重挂载」后再 success/failure 的不同结果；
- **组合效应盲区**：各自合理的表述组合后才产生缺陷，逐条产出时没做交叉检查；
- **证据密度不对称**：主路径有代码锚点，"顺带提及"的部分没查证；
- **既有测试断言未被利用**：受波及测试的断言就是现成不变量清单，写作时没 grep。

区分一次性失误与系统性盲区：仅系统性盲区值得沉淀。指认应改进的上游环节（写作 / 规划 / review skill、checklist 或模板），给出最小增量的修改建议，经用户确认后落地；不要为单次失误堆砌规则。复盘结论并入最终报告。

## 停止条件

出现以下任一情况时停止外部写入并清楚报告：

- 无权限读取、回复、push 或 resolve；
- 同分支 worktree 有归属不明且重叠的改动；
- 工作期间远端 source branch 前进，尚未安全同步和重验；
- 评论要求改变公共契约或产品选择，超出原 MR 范围；
- 有效 P0/P1/P2 无法收敛；
- 缺少足够证据判断评论成立与否。
