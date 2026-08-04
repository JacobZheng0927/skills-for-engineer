---
name: deliver-ticket
description: 交付一个由已合入 ADR/plan 产生的可执行 ticket，从 planning/frontier 门禁到 TDD、验证、review-change-loop、MR 与 tracker 回写。一次只交付一个 ticket。
disable-model-invocation: true
---

# Deliver Ticket

交付一个已经由 `/to-tickets` 产出并获批的 ticket。一次只处理一个 ticket；规划已经完成 review 并合入，不重新 grill、不重写 spec、不重新拆 tickets。

## 输入与边界

用户应提供 ticket URL、编号或本地文件路径。必要时从当前上下文推断 repo；无法可靠定位时再询问。

开始前读取：

- ticket 正文、评论、状态和 blocker；
- 关联 spec issue、已合入的 planning MR、plan 和相关 ADR；
- 仓库 `AGENTS.md`、`CONTEXT.md` / `CONTEXT-MAP.md`；
- `docs/agents/issue-tracker.md`，如存在；
- 当前 Git 状态、远端 base、相关 branch/MR 的实时状态。

以 ticket 的 goal、acceptance criteria 和已确认 testing seam 为范围边界。不要修改父 spec 或父 issue，不要顺手实现其他 ticket。

## 1. 校验可执行性

先确认 planning gate，再确认 ticket 已批准且足以实现。

### Planning gate

从 ticket 和父 spec issue 解析 planning MR、plan、ADR、最终目标分支和 merge SHA。fetch 最新远端状态并确认：

- planning MR 已合入最终目标分支；
- planning MR 的必需 approval/check 已通过，且没有会改变方案的 unresolved discussion；
- merge commit 是最新远端最终 base 的祖先；
- plan 和 ADR 在最终 base 上存在；
- ticket 的 acceptance criteria、testing seam 和 out-of-scope 能追溯到已合入 plan；
- plan 有 Product Contract 时，ticket 明确拥有的 contract IDs 与当前 plan 一致；
- planning MR review 后的最终内容仍支持该 ticket。

任何证据缺失都输出 `action=stop`。不要用 tracker 标签、旧评论、conversation approval 或 planning MR 的“已创建”状态代替实时 merge 证据。

如果实现需要新增 plan 未批准的架构决策、public contract、持久化状态、服务、配置面或运维依赖，停止并回到 `/to-spec` 提交新的 planning MR。不要把方案扩张藏在实现 diff 里。

### Ticket gate

确认 ticket 已批准且足以实现：

- acceptance criteria 可观察、可验证；
- testing seam 已在 spec/ticket 中确认；
- blocker、branch base 和 MR target 能从实时状态确定；
- 所需权限和环境可用。

若 testing seam 缺失，先查现有测试找到最高且可行的 seam。只有选择会实质改变验证成本或 public contract 时才请用户确认；不要重复需求访谈。

如果 ticket、既有测试或当前实现与其拥有的 Product Contract ID 冲突，停止并回到 `/to-spec`；不要把冲突固化成新的验收事实。

### Blocker 与 frontier

- 无 blocker：ticket 位于 frontier，可以开始。
- blocker 已合入最终 base：从最新最终 base 开始。
- blocker 尚未合入，但 ticket/计划明确允许 stacked delivery：从前置 branch 开始，MR 指向前置 branch。
- blocker 未完成且没有明确 stacked 约定：停止，不要猜测依赖关系。

若目标行为声称已经存在于最终 base，不要直接相信 ticket 或旧结论。先 fetch 最新最终 base、记录实际 commit，并在本轮运行能证明该行为的最小验证；通过后才能输出 `action=skip`。无法现场验证时输出 `action=stop` 和缺失证据，不制造空改动或空 MR。

在第一次写操作前，按 tracker 约定 claim/assign ticket 或把状态改为进行中。若 tracker 不支持 claim，明确记录这一点。

## 2. 输出 Branch/MR 门禁

开始编码前输出一行：

`ticket=<id> planning_mr=<id> planning_base=<branch>@<sha> blocked_by=<none|ticket/branch/MR> branch_base=<branch> mr_target=<branch> action=<implement|skip|stop> reason=<一句话>`

判定规则：

- 无未合入依赖：`branch_base` 使用最新远端跟踪引用（通常是 `origin/main`），`mr_target` 使用服务器上的分支名（通常是 `main`）。
- 前置依赖已交付但未合入，且允许 stacked delivery：`branch_base` 使用前置远端跟踪引用（如 `origin/feature/ticket-53`），`mr_target` 使用不带 `origin/` 的前置 source branch（如 `feature/ticket-53`）。
- planning MR 的 merge commit 必须同时是 `branch_base` 的祖先；stacked delivery 不能绕过 planning gate。
- `branch_base` 是代码从哪里开始，`mr_target` 是 MR 比较和合入到哪里；始终分别验证，不把它们混成一个模糊的 target。
- `mr_target` 绝不能使用 `origin/` 前缀；创建 MR 前将门禁值原样传给 tracker/CLI 的 target-branch 参数。

若门禁与 ticket 依赖图冲突，停止并请求用户决策。

## 3. 准备隔离工作区

- 优先使用从 `branch_base` 创建的干净 sibling worktree。
- 若已有专用于该 ticket 的干净 worktree，可继续使用。
- 保留用户现有 dirty 改动；不要把无关 staged、unstaged 或 untracked 文件混入 ticket。
- 创建 branch 前先 fetch 并确认 base 的实时 head。
- branch 命名和命令遵循仓库约定；不要臆造 task ID。

## 4. 实现

重述 ticket goal、acceptance criteria、testing seam 和明确的 out-of-scope，然后执行 `/tdd`：

1. 在已确认 seam 写一个能捕获当前行为缺口的失败测试。
2. 运行它并确认 RED 来自预期缺口，而不是环境或测试错误。
3. 写通过该测试所需的最小实现。
4. 运行并确认 GREEN。
5. 一次完成一个 observable behavior，直到覆盖 acceptance criteria。

保持 surgical：复用已合入 plan 指定的模块、seam、helper、design system 和测试模式；不引入 ticket 或 plan 未要求的配置化、抽象或相邻重构。

acceptance criteria 声明了数据形状或协议字段时，先为每个字段写下「字段 → 权威来源」映射再实现；测试断言与 fixture 锚定契约和上游真实生成器的输出形态，不得复制实现自身的当前输出作为预期（自证测试）。

如果 ticket 是无法以 vertical slice 保持绿色的 wide refactor，必须遵守 `/to-tickets` 已批准的 expand–migrate–contract 顺序，只交付当前阶段。

## 5. 验证

验证由主 agent 负责，不委派给 reviewer：

- 先运行最窄的相关测试，再运行仓库要求的 typecheck、lint、build 或更广测试；
- 遵守仓库的 bounded-output 和专项测试规则；
- UI 或用户可见行为执行 browser/Chrome DevTools smoke；存在产品参考时，先验证任何点击前的默认态，再验证契约要求的交互态；
- 自动 smoke 不可用但又是必要证据时，给出精确手动步骤并等待结果，不能直接宣布通过；
- 清理临时 debug instrumentation 和不应提交的 artifact。

记录实际命令、退出结果和能证明 acceptance criteria 的证据。

## 6. Review-change loop

在 commit 前对当前 ticket 的 staged/unstaged diff 执行 `/review-change-loop`：

- reviewer subagents 只做静态审查，不运行测试、构建、lint 或类型检查；
- 主 agent 评估反馈，只修成立且与 ticket 相关的问题；
- 每轮修复后由主 agent 运行最小必要验证；
- 对已修问题做针对性复审，直到没有未解决 P0/P1；
- 影响 ticket 正确性或验证完整性的 P2 也必须在交付前处理；其余 P2/P3 作为 residual risk 记录，不扩大 scope。

## 7. Commit 与 MR

只有实现、验证和 review gate 都完成后才能交付：

- 只 stage 当前 ticket 的文件；新文件仅在属于本 ticket 时加入；
- push ticket branch；
- 创建或更新 MR，并再次核对 target 是 Branch/MR 门禁确定的 `mr_target`；
- stacked MR 在描述中写清前置 ticket/MR，不把依赖噪声塞进标题；
- MR 描述包含 ticket/spec、交付行为、acceptance evidence、验证命令、依赖链和 residual risks。

### 标题门禁

MR 标题在 squash 工作流中通常会成为最终 commit 标题，因此它描述本次交付行为，不承担 ticket 排序或依赖图展示。

- 优先遵循目标仓库 `AGENTS.md`、贡献文档或其他明确命名约定，并用近期已合入 MR/commit 检查实际惯例；不要让旧 plan 中的局部规则覆盖当前仓库级约定。
- 仓库没有明确格式时，使用 `<type>[(<scope>)]: <具体交付结果> [<真实 ticket 引用>]`。`type` 从实际 diff 选择：新增行为用 `feat`，修复错误用 `fix`，外部行为不变的结构调整用 `refactor`，纯文档用 `docs`，其余按 `test`、`ci`、`build`、`perf` 或 `chore` 的通常语义选择。
- `scope` 只使用稳定的产品领域或模块名；跨领域或 scope 没有辨识价值时省略。不要把 `T1`、`T2a`、`T4b` 等 ticket 顺序、实施阶段、branch 名或 stacked 关系当作 type、scope 或标题前缀。
- 标题摘要写本 MR 实际交付的一个具体结果，语言跟随仓库近期惯例；不要直接复制包含排序标签或依赖噪声的 ticket 标题。
- 只使用可核实的真实 ticket 引用，并遵循仓库对其前后位置的约定；没有真实 ID 时不添加占位符或合成前缀。
- `Draft:` / `WIP:` 仅表示平台草稿状态，可以临时包裹语义标题；转为 Ready 时移除。依赖 ticket/MR、stacked target 和 blocker 始终写在 MR 描述与 tracker 回写中。
- 创建或更新 MR 前，将最终标题与 ticket goal、当前 diff 和 MR target 再核对一次；三者不一致时先修正标题或范围，不带着误导性标题交付。

若用户明确要求停在 commit 或 MR 前，停在指定边界并说明尚未完成的交付步骤。

## 8. Tracker 回写与收尾

按 `docs/agents/issue-tracker.md` 回写：

- branch、commit 和 MR 链接；
- acceptance criteria 对应的实现与验证证据；
- blocker/stacked 关系；MR 描述和 tracker 回写都要重复具体 ticket/MR 标识（如 `#53`、`!210`），不要只写“依赖前置”或“stacked 关系”；
- residual risks 或人工 smoke 结果。

不要仅因为 MR 已创建就擅自关闭父 issue 或 ticket；遵循 tracker 对“已交付”和“已合入”的状态约定。写回后读回评论/状态，并重新查询 MR mergeability 和 unresolved discussions，避免以缓存状态收尾。

最后重新计算 frontier，只报告下一个可执行 ticket，不在同一 invocation 中继续实现。

## 完成条件

只有满足所有适用条件才宣布当前 ticket 已交付：

- acceptance criteria 有实现证据；
- planning MR 已合入，且其 merge commit 在本 ticket 的 `branch_base` 上；
- 实现没有越过已合入 plan/ADR 的边界；
- 自动化验证通过，或有具体且可审计的不适用理由；
- 必需的产品 smoke 已通过；
- `/review-change-loop` 没有剩余 P0/P1；
- commit 和 MR 已创建，或用户明确要求停在更早边界；
- tracker 已回写并读回确认；
- 未混入其他 ticket 或用户已有改动。

## 最终输出

用简洁结构报告：

- **Ticket**：引用与交付目标
- **Planning gate**：spec issue、planning MR、plan/ADR、merge/base SHA
- **Branch gate**：blocker、branch base、MR target
- **Implementation**：用户可见行为与主要改动
- **Validation**：主 agent 实际运行的命令、smoke 和结果
- **Review**：静态 reviewer 的范围、已修问题、拒绝项、剩余风险
- **Delivery**：commit、MR、tracker 回写
- **Next frontier**：下一个可执行 ticket，或阻塞原因
