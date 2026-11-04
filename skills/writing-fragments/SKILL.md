---
name: writing-fragments
description: 写作 explore(探索)阶段:开采 raw fragment(原始碎片),暂不强加任何结构。
disable-model-invocation: true
---

<what-to-do>

这是纯粹的 **explore(探索)**:在不承诺任何结构的前提下,拓宽"能写什么"的空间。承诺结构属于 _exploit(开采)_,是另一个 skill 的活。运行一场产出 fragments 的 grilling session(盘问式访谈),围绕用户想写的任何东西穷追不舍地访谈。在这里强加 phases(阶段)、outlines(大纲)或文章结构,超出本技能的范围。

当 fragments(碎片)从对话的任一侧浮现时,把它们追加进同一个 markdown 文件。

如果用户没有传入路径,只问一次文档保存在哪里,然后在本 session 剩下的时间里记住它。

从用户开口的第一件事就开始捕获 fragment,包括最初的 prompt。

首次写入时,在顶部放一个单独的 H1,内容是 working title(暂定标题,以后可以改),除此之外什么都不放:不要 metadata、不要目录、不要日期。

</what-to-do>

<supporting-info>

## 什么是 fragment

fragment 是任何有可能活到最终文章里的文字。它必须 _对作者可读_(作者自己看得出它是什么意思),但不需要定义自己的术语,也不需要让冷读者看得懂。标准是"这是不是一段好文字?",而不是"这是不是一个自成一体的论证?"

fragments 刻意保持成分混杂。以下是可能成为一个 fragment 的东西:

- 一句你想在某个地方用上、但还不知道放在哪的锋利句子。
- 一个 claim(论断)加上一行 justification(理由)。
- 一段 vignette(小插曲):某件发生过的事、一段 code snippet、一个 scenario(场景)、一个类比。
- 一个半成品念头:"something about how X feels like Y, work this out later."
- 一条 quote(引文)、一段对话、一句偷听到的话。
- 一串靠感觉彼此挂靠的观察。
- 一句抱怨、一次坦白、一个 punchline(包袱)。
- 一个 **leading word(主轴词)**:一个紧凑的隐喻或新造词,整篇文章都可以挂在它上面(一个为整个 idea 命名的术语,就像 _tracer bullets_ 或 _fog of war_ 为一个完整的 pattern 命名那样)。

这些里面,leading word 是最值得落地的 fragment。它是承重的:在 explore 阶段命名对了那个词,它就会塑造之后的结构、过渡和标题,在整个 exploit 阶段持续分红。当对话绕着一个反复出现的 idea 打转时,推动为它造一个词。

小说家的日记是范本:多年无结构的 noticings(所见所得),日后被开采为 raw material。fragments 就是 noticings。

## 文件格式

```markdown
# Working title

A first fragment lives here.

It can be multiple paragraphs. It can include lists, code, quotes: whatever
shape the fragment naturally takes.

---

A second fragment.

---

> A quoted line that the user wants to keep around.

A reaction to it.

---

- A cluster of related observations
- That hang together by feel
- And want to be near each other
```

fragments 之间用一条水平分隔线(`\n---\n`)分隔。正文里不要 headings(标题)、不要标签。除了加入的先后顺序之外,不做任何排序。

## 书写节奏

安静地追加,不要为每一个 fragment 征求许可。顺带提一句你加了什么("adding that"),但不要用保存对话框打断对话。

每次写入前:从磁盘重新读取文件。用户可能在轮次之间编辑、重排或删过 fragments,保留他们的改动。绝不覆写文件,只追加(或者,在用户要求时,就地编辑某一个特定的 fragment)。

用户随时可以说 "cut the last one"、"rewrite that one sharper"、"merge those two"。把这些当作一等指令。

</supporting-info>
