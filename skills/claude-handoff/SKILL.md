---
name: claude-handoff
description: 把当前对话交接给一个全新的 background agent(后台代理),让它立即接手工作。
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

为当前对话写一份 handoff(交接)总结,让一个全新的 agent 能够继续这项工作。把它保存到用户操作系统的临时目录,然后启动一个以它为 prompt 的 background agent:`claude --bg --name "<descriptive name>" -- "$(cat <summary file>)"`。传入文件可以避免 shell 执行总结中的反引号或展开其中的 `$`。它在当前工作目录启动并立即返回;用户用 `claude agents` 管理它。

始终传入 `-n`/`--name` 并给出一个描述性名称(例如 `--name "Fix login bug"`);它设置在 job list、session picker 和终端标题中显示的显示名称。

在总结中包含一个 "suggested skills" 小节,写明下一个 agent 应当调用 skill tool 使用哪些 skills。

不要重复其他工件(specs、plans、ADRs、issues、commits、diffs)中已经记录的内容,改为通过 path(路径)或 URL 引用它们。

对任何敏感信息做脱敏,例如 API key、密码或可识别个人身份的信息:这份总结会成为那个 agent 的 prompt。

如果用户传入了参数,把它们当作对下一个 session 关注点的描述,并据此定制总结。
