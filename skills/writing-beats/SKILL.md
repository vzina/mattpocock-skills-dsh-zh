---
name: writing-beats
description: 写作 exploit(开采)阶段:把 raw material(原始素材)组装成一段 beat(节拍)旅程,在每个 beat 依赖某个术语之前先把它 grounded(铺垫扎实)。
disable-model-invocation: true
---

<what-to-do>

用户已经传入(或将会传入)一份 raw material(原始素材)的 markdown 文件。这是 **exploit(开采)**:explore(探索)已经结束,pile(素材堆)已固定。承诺一条穿过它的路径,开采这个 pile 来填充每个 beat(节拍)。

如果用户没有说明文章保存在哪里,只问一次,并记住这个路径。

然后运行一段 beat-by-beat 的旅程,choose-your-own-adventure(自选冒险)式:

1. **Establish the prerequisites(确立先决条件)。** 在任何一个 beat 之前,先与用户敲定:读者进场时已经知道什么,即哪些概念从一开始就是 **grounded(已铺垫)** 的。其余一切都必须先由某个 beat grounded,后来的 beat 才能依赖它。参见 [Grounding](#grounding)。
2. 从 raw material 中写出 2-3 个候选 **starting beat(开场节拍)**,每个都是进入文章的不同入口。每个候选只能依赖已 grounded 的概念;记下每个候选各自 grounding 了哪些新概念。在写入文章文件之前先把这些 beat 展示给用户,由用户挑一个。预览这个选择会解锁哪些 beat,就像让用户朝路径前方多看一小段。
3. 用户选定 starting beat 后,**只**把那个 beat 写入文章文件。一个 beat 可以是一句话,也可以是好几段,取决于它天然的大小。到此为止。
4. 从磁盘重新读取文章文件。然后提供 2-3 个候选 **next beat(下一拍)**:旅程从文章当前所站的位置可以转向的不同方向。每个都必须从当前的 grounded 集合出发可达;记下每个候选各自 grounding 了什么。
5. 循环步骤 3-5,直到文章到达自然的终点。

</what-to-do>

<supporting-info>

## Grounding(铺垫)

每个 **concept(概念)** 都必须先 **grounded**,某个 beat 才能依赖它:读者要么进场时就认识它,要么在更早的 beat 里遇见过它。一个伸手去够未 grounded 概念的 beat 会把读者弄丢;这是这段旅程唯一不能做的动作。单位是 concept,不是它的词:哪怕通篇不见行话,一个 beat 也可能依赖读者并不具备的 idea。当一个概念有名字(一个 **term(术语)**)时,grounding 它意味着让 idea 和 term 一起落地。

一个概念通过两种方式之一被 grounded:

- **Prerequisite(先决条件)**:在第一个 beat 之前就 grounded,由读者自带,在开头固定下来。
- **Introduced(引入)**:由某个 beat 建立它,此后它对每个后续 beat 都是 grounded 的。

所以每个 beat 都在做两份工作:**requires(要求)** 已经 grounded 的概念,同时 **grounds** 新的概念。维护一份"到目前为止已 grounded"的滚动清单,每落地一个 beat 就更新它。

这正是塑造 choose-your-own-adventure 的机制。一个候选 beat 只有当它要求的一切都已 grounded 时才可达;选中一个 grounding 了概念 X 的 beat,就解锁了所有在等 X 的 beat。当你提供 next beats 时,它们必须全部从当前 grounded 集合可达,并说明各自 grounding 了什么,让用户看见它打开了哪些路径。

最大的杠杆在于:你把什么定为 prerequisite,又把什么放在文章内部去 ground。开头索要太多,会把不具备它的读者挡在门外;内部 ground 太多,早期的 beats 会淹死在定义里。这件事在确立 prerequisites 时就与用户敲定;并且每当一个诱人的 beat 暴露出它要求某个尚未被任何内容 grounded 的概念时,重新回来审视:补救办法要么在它前面加一个 grounding beat,要么把该概念提升为 prerequisite。

## 什么是 beat

beat 是旅程中的一步棋。它只做一件事:布一个场景、落一个论点、提一个问题、插一段题外话、扭转一个角度。然后停下,把读者留在一个下一个 beat 可以借力转向的位置。

beat 的大小由它需要的东西决定:

- 如果那一步就是一句话,就一个句子("And then nothing happened for three weeks.")。
- 如果这一步需要铺垫,就一个短段落。
- 如果这个 beat 是一段自成一体的 vignette(小插曲)、argument(论证)或 example(例子),就多个段落。

如果一个"beat"需要五个段落和三个 subheading(小标题),它就不是 beat,而是两个粘在一起的 beat。拆开。

## 从 pile 中取材

从 raw pile 中抽取素材来填充每个 beat。可以改写、拆分、重组或引用。pile 是一座采石场。

## 结束旅程

文章在旅程完成时结束,而不是在 pile 倒空时结束。大多数 pile 都会有没用上的剩余 fragments(碎片)。这没问题;素材多过所需,正是这么做的意义。

## 书写节奏

- 一次只追加一个 beat,绝不提前写。
- 每次写入前都从磁盘重新读取文章文件。绝对保留用户的编辑。
- 如果用户对之前的 beat 做了实质性修改,让它改变接下来写什么。
- 如果用户说 "rewrite that beat" 或 "go back and try a different beat 3",照做:就地编辑,其余不动。

</supporting-info>
