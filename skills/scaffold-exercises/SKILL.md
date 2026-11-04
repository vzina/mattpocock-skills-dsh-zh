---
name: scaffold-exercises
description: 创建能通过 linting 的 exercise 目录结构,包含 sections(章节), problems, solutions 和 explainers。当用户想 scaffold exercises,创建 exercise stubs,或搭建新的课程 section 时使用。
---

# 搭建 Exercises

创建能通过 `pnpm ai-hero-cli internal lint` 的 exercise 目录结构,然后用 `git commit` 提交。

## 目录命名

- **Sections(章节)**:`exercises/` 下的 `XX-section-name/`(例如 `01-retrieval-skill-building`)
- **Exercises**:section 下的 `XX.YY-exercise-name/`(例如 `01.03-retrieval-with-bm25`)
- section 编号 = `XX`,exercise 编号 = `XX.YY`
- 名称使用 dash-case(小写,连字符)

## Exercise variants

每个 exercise 至少需要以下 subfolders(子目录)之一:

- `problem/` - 学员工作区,包含 TODOs
- `solution/` - 参考实现
- `explainer/` - 概念讲解材料,不含 TODOs

创建 stubs 时,除非 plan 另有指定,默认使用 `explainer/`。

## 必需文件

每个 subfolder(`problem/`, `solution/`, `explainer/`)都需要一个 `readme.md`,要求:

- **非空**(必须有真实内容,哪怕只有一行 title 也可以)
- 没有 broken links

创建 stub 时,写一个只含 title 和描述的最小 readme:

```md
# Exercise Title

Description here
```

如果 subfolder 里有代码,还需要一个 `main.ts`(多于 1 行)。但对 stubs 来说,readme-only 的 exercise 就够了。

## 工作流

1. **解析 plan** - 提取 section names, exercise names 和 variant 类型
2. **创建目录** - 对每个路径执行 `mkdir -p`
3. **创建 stub readmes** - 每个 variant 文件夹一个带 title 的 `readme.md`
4. **运行 lint** - 执行 `pnpm ai-hero-cli internal lint` 验证
5. **修复错误** - 迭代直到 lint 通过

## Lint 规则摘要

linter(`pnpm ai-hero-cli internal lint`)会检查:

- 每个 exercise 都有 subfolders(`problem/`, `solution/`, `explainer/`)
- `problem/`, `explainer/` 或 `explainer.1/` 至少存在其一
- primary subfolder 里存在非空的 `readme.md`
- 没有 `.gitkeep` 文件
- 没有 `speaker-notes.md` 文件
- readmes 里没有 broken links
- readmes 里没有 `pnpm run exercise` 命令
- 除非是 readme-only,否则每个 subfolder 都需要 `main.ts`

## 移动/重命名 exercises

重新编号或移动 exercises 时:

1. 用 `git mv`(而不是 `mv`)重命名目录 - 保留 git history
2. 更新数字前缀以维持顺序
3. 移动后重新运行 lint

示例:

```bash
git mv exercises/01-retrieval/01.03-embeddings exercises/01-retrieval/01.04-embeddings
```

## 示例: 从 plan 生成 stubs

给定这样的 plan:

```
Section 05: Memory Skill Building
- 05.01 Introduction to Memory
- 05.02 Short-term Memory (explainer + problem + solution)
- 05.03 Long-term Memory
```

创建:

```bash
mkdir -p exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer
mkdir -p exercises/05-memory-skill-building/05.02-short-term-memory/{explainer,problem,solution}
mkdir -p exercises/05-memory-skill-building/05.03-long-term-memory/explainer
```

然后创建 readme stubs:

```
exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer/readme.md -> "# Introduction to Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/explainer/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/problem/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/solution/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.03-long-term-memory/explainer/readme.md -> "# Long-term Memory"
```
