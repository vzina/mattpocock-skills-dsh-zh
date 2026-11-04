---
name: git-guardrails-claude-code
description: 设置 Claude Code hooks,在危险 git commands(push, reset --hard, clean, branch -D 等)执行前阻止它们。当用户想防止破坏性 git 操作,添加 git safety hooks,或在 Claude Code 中阻止 git push/reset 时使用。
---

# 设置 Git Guardrails

设置一个 PreToolUse hook(钩子),在 Claude 执行危险 git commands 之前拦截并阻止它们。

## 会被阻止的命令

- `git push`(所有 variants,包括 `--force`)
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

被阻止时,Claude 会看到一条消息,告知它没有权限访问这些 commands。

## 步骤

### 1. 询问安装范围

询问用户:只为**当前项目**安装(`.claude/settings.json`),还是为**所有项目**安装(`~/.claude/settings.json`)?

### 2. 复制 hook 脚本

随附的脚本位于:[scripts/block-dangerous-git.sh](scripts/block-dangerous-git.sh)

按范围复制到目标位置:

- **Project(项目级)**:`.claude/hooks/block-dangerous-git.sh`
- **Global(全局)**:`~/.claude/hooks/block-dangerous-git.sh`

用 `chmod +x` 使其可执行。

### 3. 把 hook 加入 settings

添加到对应的 settings 文件:

**Project**(`.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

**Global**(`~/.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

如果 settings 文件已存在,把 hook merge(合并)进现有的 `hooks.PreToolUse` array,不要覆盖其他 settings。

### 4. 询问是否定制

询问用户是否想在 blocked list 中添加或移除 patterns,并相应地编辑复制过去的脚本。

### 5. 验证

运行一个快速测试:

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | <path-to-script>
```

应以 code 2 退出,并向 stderr 打印 BLOCKED 消息。
