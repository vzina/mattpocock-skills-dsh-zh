---
name: pr
description: 用于撰写 PR 正文。当用户要求起草,改写或改进 PR 正文,或希望 PR 更便于审阅时使用。
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

使用这个模板撰写 PR 正文:

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## 各部分

跳过一切开场白,保持行文简短。使用 `GLOSSARY.md` 里用户的领域语言。

### Summary

挑选能把关键点讲清楚的最小视图。

- 用 pseudocode(伪代码)展示逻辑或算法:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- 用 call tree(调用树)展示运行时 control flow(控制流):

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- 用 component tree(组件树)展示 UI 结构,包含重要的 state(状态)与 module boundaries(模块边界):

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- 用浅层 file tree(文件树)展示文件职责或大范围重构:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- 用 Mermaid 展示组件交互,control flow 或 data flow(数据流):

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- 当要点在于改变了什么,而周边形状已经存在时,用 `diff`。让 diff 的形状匹配主题。

对于组件变更:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

对于文件布局变更:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

对于 call tree 或调用栈变更:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

对于 state 或 control-flow 变更:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- 当块的大部分都是新的,省略上下文会掩盖归属或顺序,或用户需要一个可复制的目标形状时,展示完整块:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### 指引

把每个可视化图放在它所支撑的简短文字旁边。只保留回答用户当前问题,或解决当前讨论点所需的 calls,files,props,states 与 boundaries。

你可以用其中一种,也可以用多种,但几乎不会全部用上。凭判断取舍,不要压垮用户。

### Evidence

给出能证明变更有效的具体证据。展示 before 和 after。

截图是 S-tier:当环境已配置好支持它,且变更是视觉性的时候。

基于执行的证据是 A-tier:test results,console output。用 pseudocode 展示现在会失败和会 pass 的那个确切 test。

### Merge Danger

说明这是 one-way door(单向门)还是 two-way door(双向门)。two-way door 可以原路走回,one-way door 不行。回滚代价低的 PR 风险更低。涉及破坏性动作或难以逆转的决策的变更是 one-way door。

**blast radius(爆炸半径)** 是这个 PR 引入的变更可能造成的影响或波及范围。考虑所有可能性。例子包括 layout shift(布局偏移),对 consumers 的破坏,mobile responsiveness(移动端适配)等。
