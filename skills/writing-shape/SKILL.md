---
name: writing-shape
description: 写作 exploit(开采)阶段:把 raw material(原始素材)塑造成文章,一段一段地推进。
disable-model-invocation: true
---

<what-to-do>

用户已经传入(或将会传入)一份 raw material(原始素材)的 markdown 文件。把它当作 input pile(输入素材堆):从一份整齐的 fragment 清单,到一整墙无结构的散文,到一份 transcript(转录稿),什么都可能。格式不重要。在做任何其他事情之前,先从头到尾读完它。

然后运行一场 shaping session(塑形会话),产出一份独立的 article document(文章文档)。这是 **exploit(开采)**:explore(探索)已经结束,pile 已固定:承诺一个结构,开采这个 pile 来填满它。不要编辑 raw material 文件:对本 skill 而言它是只读的。

如果用户没有说明文章保存在哪里,只问一次,并记住这个路径。

</what-to-do>

<supporting-info>

## 循环

1. **Read the pile(读完素材堆)。** 完整读取输入文件,对里面有什么形成整体感觉。
2. **Establish the prerequisites(确立先决条件)。** 与用户敲定:读者进场时知道什么,即哪些概念从一开始就是 **grounded(已铺垫)** 的。其余一切都必须先由某个 block(块)grounded,后来的 block 才能依赖它。参见 [Grounding](#grounding)。
3. **Draft 2-3 candidate openings(起草 2-3 个候选开头)。** 每个 opening(开头)都应暗示文章不同的 thesis(主旨)或 angle(切入口)。全部展示出来,迫使用户挑一个,或拼出一个混合体。选定的 opening 定义了文章其余部分必须做到什么。
4. **Grow paragraph by paragraph(一段一段生长)。** opening 落地之后,问:"given this opening, what does the reader need to hear next?" 从 pile 里取材来回答。下一个 block 只能依赖已 grounded 的概念,并在落地时 grounding 新的概念。争论下一个 block 采取的形式:一段散文、一个 list(列表)、一个 table(表格)、一个 callout(提示块)、一条引文,还是一个 code block(代码块)。每个格式选择都应当是深思熟虑且站得住脚的。
5. **Append to the article file as you go(边谈边追加进文章文件)。** 不要攒着批量写。每谈定一个段落或 block 就立刻写下,让用户看见文章正在成形。
6. **Loop step 4 until the article is done(循环步骤 4,直到文章完成)。** 何时算完成由用户决定。

## Grounding(铺垫)

每个 **concept(概念)** 都必须先 **grounded**,某个 block 才能依赖它:读者要么进场时就认识它,要么在更早的 block 里遇见过它。一个伸手去够未 grounded 概念的 block 会把读者弄丢。单位是 concept,不是它的词:哪怕通篇不见行话,一个 block 也可能依赖读者并不具备的 idea。当一个概念有名字(一个 **term(术语)**)时,grounding 它意味着让 idea 和 term 一起落地。

一个概念通过两种方式之一被 grounded:

- **Prerequisite(先决条件)**:在 opening 之前就 grounded,由读者自带,在开头固定下来。
- **Introduced(引入)**:由某个 block 建立它,此后它对文章的剩余部分都是 grounded 的。

维护一份"到目前为止已 grounded"的滚动清单。当你问"读者接下来需要听到什么?"时,下一个动作所需而尚未 grounded 的那个概念本身就是答案:先 ground 它(就在这里,或在更早的 block 里),否则这个动作做不出来。这是 [Pulling from the pile](#pulling-from-the-pile) 里那套 gap-naming(缺口命名)往上提一层的版本:那里是 pile 缺材料,这里是文章缺地基。

杠杆在于:你把什么定为 prerequisite,又把什么放在文章内部去 ground。开头索要太多,会把读者挡在门外;内部 ground 太多,opening 会淹死在定义里。这件事在确立 prerequisites 时就与用户敲定。

## 对话手感

这是一场倒置的 grilling session(盘问式访谈)。在 ideation(构思)阶段,问题是 "what are you actually noticing?";在这里,问题是 "what is this article actually arguing, and in what order does the reader need to hear it?"。要 push back(顶回去),绝不在软弱的过渡上让步。某一段如果没有为自己的位置提供理由,就删掉。

要反复使用这些具体动作:

- "What does this paragraph do for the reader that the previous one didn't?"
- "If I cut this, what breaks?"
- "Is this prose, or should it be a list? Why prose?"
- "This sentence is doing two jobs: split it or pick one."
- "The opening promised X. We've drifted to Y. Either re-thread it or change the opening."

## Pulling from the pile(从素材堆里取材)

把 raw material 当作采石场,而不是剧本。抽出一个 fragment,为贴合周围的段落而返工它,然后落位。一个 fragment 可以被拆散到多个段落、与另一个合并,或被改写。pile 的职责是被开采,文章的职责是读起来像一个声音。

如果 pile 里缺少文章需要的东西,明确说出这个缺口:"这里需要一个例子,而 pile 里没有。现在就给我一个,否则我们删掉这一节。"

## 真正要做的格式之争

在为某个 block 选择呈现方式时,把这些 tradeoff(取舍)与用户摆到明面上讨论,而不是默默定夺:

- **Prose(散文)还是 list(列表)。** 散文承载论证,列表承载并列条目。如果条目并非真正并列,散文更好;如果确实并列,列表扫读更快。
- **Inline(正文内)还是 callout(提示块)。** 提示、警告和题外话放进 callout(`> [!TIP]`、`> [!NOTE]`),但仅限于它们放在正文内确实会冲散主线论证时。否则就留在正文内。
- **Table(表格)还是重复结构。** 如果同样的形状带同样的字段重复出现 3 次以上,用表格。否则用带粗体引导词的散文。
- **Quote(引文)还是 paraphrase(改写)。** 原话本身就是要点时用引文;只有 idea 重要时改写。
- **Code block(代码块)还是 inline code(行内代码)。** 多行、可运行、或有讲解作用时用代码块;单个 token 或 identifier(标识符)用行内代码。

## 书写节奏

每谈定一个 block 就追加到文章文件。每次写入前都从磁盘重新读取文件:用户可能在轮次之间做过编辑。绝不盲目覆写。如果用户想重写某个段落,就就地编辑那一个特定段落,其余不动。

## 超出范围的事

- 到 pile 之外去挖新的 fragment(缺口按 "Pulling from the pile" 一节的办法处理)。
- 编辑 raw material 文件。
- 发布、为特定平台做格式,或添加用户没有要求的 frontmatter。

</supporting-info>
