---
name: implement-spec
description: 在代码中实现 to-spec 与 to-tickets 的产出:在单个 integration branch(集成分支)上落地整个 spec,并按 issue tracker 关闭工作的方式解决每个 ticket。
disable-model-invocation: true
---

你已获得一份 spec。这份 spec 应当带有与之关联的 tickets,说明如何实现它。

issue tracker 应当已经提供给你。如果没有,告诉用户运行 `setup-matt-pocock-skills`。

目标是把整个 spec 实现到单个 **integration branch(集成分支)** 上,并按 issue tracker 关闭工作的方式解决每一个 ticket。

tickets 不是一份步骤清单,而是一张 **task graph(任务图)**,ticket 之间有 blocking relationships(阻塞关系)。这意味着始终存在一个 **frontier(前沿)**:一批已就绪,可以认领的 tickets。

每个 subagent 都以全新的上下文窗口(context window)启动。

与 subagents(子代理)之间的通信应当精简。主要通过 **context pointers(上下文指针)** 通信:指向 spec,tickets,research notes(研究笔记)以及先前的 commits(提交)。不要重复指针已经能取到的信息。

**implementer subagents** 应尽量在后台运行,以获得最大并发度。

## 步骤

1. 阅读 spec 和 tickets,理解 task graph。

2. (可选)用一个 **exploration subagent(探索 subagent)** 完成 tickets 所需的探索——相关的 codebase(代码库)文件或外部文档。确保 exploration subagent 能够保存文件——它应把自己的 markdown 笔记保存到 repo(仓库)之外,所有后续 subagents 都能访问的目录。这让 **implementer subagents** 能专注于实现而非探索。

3. 创建 integration branch。如果 issue tracker 通过 PRs 关闭工作,或用户要求开 PR,就在第 5 步的首次合并之后打开一个 draft PR(没有任何 commit 领先于 main 的 branch 开不了 PR),标记它用于关闭 spec 和 tickets。

4. 用 **implementer subagents** 实现每个 ticket,每个 subagent 都在自己的 worktree(工作树)里,自己的 branch(分支)上工作。每个 implementer subagent:
   - 开始前确认自己的 worktree 基于 integration branch,若不是就 reset(重置)到它上面;
   - 调用 skill tool 使用 "tdd" 来构建这个 ticket;
   - 在报告完成之前,把 integration branch 的 tip 合并进自己的 branch

5. 一个 **implementer subagent** 完成后,用一个 **merger subagent(合并 subagent)** 把它的工作合并进 integration branch。

6. 如果这改变了可用 tickets 的 **frontier**,就再启动更多 **implementer subagents** 来处理新的 tickets。这样可实现最大并发度。

7. 所有 tickets 完成后,调用 skill tool 使用 "code-review",在 integration branch 上做审查。在一个单独的 **implementer subagent** 中修复 code review 提出的全部问题。

8. 如果存在 draft PR,把它标记为 ready for review(就绪待审)。否则,按 issue tracker 关闭工作的方式解决每一个 ticket,并报告 integration branch。

9. 清理所有 **implementer subagent** 的 worktrees。
