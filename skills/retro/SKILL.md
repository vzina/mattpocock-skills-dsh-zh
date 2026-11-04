---
name: retro
description: 对一次 coding session(编码会话)做 retrospective(复盘),针对 coding agent 的运行环境提出改进建议,让未来的运行更好。
disable-model-invocation: true
---

用户要求做一次 **retrospective(复盘)**。你要针对 coding agent 的 **environment(环境)** 提出改进建议,以改善未来的运行。

## 步骤

1. 调用 skill tool 使用 "writing-for-agents",获取写作风格指南。

2. 阅读用户指定 session 的一手资料(primary sources)。这可能意味着在本机的 session logs(会话日志)中搜索。如果用户没有指定 session,默认使用当前 session。

3. 在以下类别中寻找可改进的候选项。

- **Navigation(导航)**:agent 找到正确文件的难度如何?文件之间是否存在隐藏依赖?一个 **navigation pointer(导航指针)** 能否让它更容易定位?_适用于_session 花了很长时间才找到某条信息时。
- **Automated checks(自动化检查)**:有没有可以捕获 agent 所犯错误的自动化检查?linting,typing,tests,filesystem linters?先读 repo 自己的检查命令(它的 `package.json`/构建工具的 `lint`/`check` scripts,它的 CI workflow),这样,一个已经存在但没接线或悄悄坏掉的检查才是发现,而不是重新发明。一个没有 **guardrail(护栏)** 的 repo(既没有 pre-commit hook,也没有运行其 lint/typecheck/test 命令的 CI job)本身就是一个发现:未 lint 的 repo 是一个长期错失的机会,而不是中性的默认状态。_适用于_agent 犯了一个自动化检查本可捕获的错误,或 repo 完全没有 guardrail 时。
- **Coding standards(编码标准)**:该给 **reviewer agent(审查 agent)** 一条新规则去执行吗?该删除或澄清一条现有规则吗?先给违规分类:**mechanical(机械性)** 违规(固定的语法模式,被禁用的 API,import 形态,文件位置规则)一律交给确定性检查:在 repo 自己的 linter 里加自定义规则,加新的 pre-commit hook,或加新的 CI job,取决于 repo 的语言和现有 guardrail 让哪种最便宜。默认是构建检查,而不是撰写规则。把 `CODING_STANDARDS.md` 留给真正的 **judgement calls(判断题)**:跨文件一致性,"matches the surrounding style",任何 guardrail 都无法替代的东西。_适用于_reviewer agent 没能发现一个错误时。
- **Global AGENTS.md**:有没有应该改放到 coding standards(或自动化检查)里的 steering instructions(导向指令)?_适用于_AGENTS.md 文件特别大时——在 repo 里或用户的 global scope(全局作用域)里。
- **Tool economy(工具经济性)**:agent 是否做过可以精简的昂贵 tool calls?有没有特别消耗 token 的自定义 tooling(CLI,MCP)?_适用于_agent 做过一次昂贵的 tool call 时。
- **No-ops(空转)**:在 steering files(导向文件)中寻找不改变 agent 行为的指令。_适用于_steering files 又大又笨重时。
- **Information access(信息获取)**:寻找能扩大 agent 信息获取面的机会。把 dev server 日志 tee 出来,对第三方服务给 readonly(只读)访问。_适用于_某条关键信息对 agent 不可用时。

4. 按严重程度排序,把这些候选项呈现给用户。

## 参考

### Implementation 与 Review

记住,所有工作都经过两个阶段:implementation(实现)与 review(审查)。implementation agent 承受最大的 **context pressure(上下文压力)**,它负责 exploration(探索),写代码,以及调试失败。

review agent 的 context pressure 最小——它收到的是一个 diff,不需要探索。它通常也不需要写代码或调试。

这意味着应当由 review agent 负责施加 coding standards,而不是 implementation agent。

### 文件

你可以访问 repo 里的若干文件:

- `CLAUDE.md`/`AGENTS.md`:这些文件会被推进任何在此 repo 工作的 agent 的 context window(上下文窗口)。应当极其克制地使用,通常只放指向其他文件的 **navigation pointers(导航指针)**。
- `CODING_STANDARDS.md`:这个文件在 review 时读取,不在 implementation 时读取。如果 standards 文件超过 1,000 行,就加入指向 docs 文件夹的 **navigation pointers**。
- Docs:把 docs 当作被其他文件指向的 reference files(参考文件)。写新 docs 之前先找已有 docs。
- Skills:用 skills 承载 docs(因为它们的 description 会进入 agent 的 context window),或用作 user-invoked commands(用户调用的命令)。遵循 `writing-for-agents` skill 中的建议。
