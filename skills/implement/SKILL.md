---
name: implement
description: "根据 spec 或一组 tickets 实现一项工作。"
disable-model-invocation: true
---

实现用户在 spec 或 tickets 中描述的工作。

如果用户传入了 ticket 引用,先从 issue tracker 获取它,并在开始前说出它的标题。如果引用有歧义,就问。

尽可能在预先约定的 seams(接缝)处调用 skill tool 使用 "tdd"。

定期运行类型检查,定期运行单个测试文件,最后完整运行一次全套测试套件。

完成后,调用 skill tool 使用 "code-review" 来审查这项工作。

将你的工作提交到当前分支。
