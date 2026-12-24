# mattpocock-skills-dsh-zh

[![npm version](https://img.shields.io/npm/v/mattpocock-skills-dsh-zh)](https://www.npmjs.com/package/mattpocock-skills-dsh-zh)
[![GitHub release](https://img.shields.io/github/v/release/vzina/mattpocock-skills-dsh-zh)](https://github.com/vzina/mattpocock-skills-dsh-zh/releases)
[![CI](https://github.com/vzina/mattpocock-skills-dsh-zh/actions/workflows/ci.yml/badge.svg)](https://github.com/vzina/mattpocock-skills-dsh-zh/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> **English:** Matt Pocock's skills in Chinese for DeepSeek Harness — all 28
> SKILL.md files translated to natural Chinese (technical leading words kept
> in English with first-mention glosses). Install:
> `dsh plugin --profile web add mattpocock-skills-dsh-zh`.

[mattpocock-skills-dsh](https://github.com/vzina/mattpocock-skills-dsh) 的
**中文技能版**:Matt Pocock 完整发布技能集(25 个 promoted SKILL.md)+ 3 个补充
技能,共 28 个 SKILL.md,正文全部译为中文,适配 **DeepSeek Harness (DSH)**
的 Cordis 插件架构。

> 适合偏好中文提示词的国内用户;关键术语(design tree、frontier、seam、
> tracer-bullet、blocking edges 等)保留英文以保证模型表现,首次出现处附中文注释。
> 英文原版见 [mattpocock-skills-dsh](https://github.com/vzina/mattpocock-skills-dsh);
> 两个包可共存(技能名一致,二者 rank 相同、按 provider 注册顺序先注册者胜——先加入 profile 的包会覆盖后加入者,建议二选一)。

## 安装

```sh
dsh plugin --profile web add github:vzina/mattpocock-skills-dsh-zh
```

装完重启 profile(`dsh web`),38 个技能即可用 `skill` 工具加载(`ask-matt`
是路由器入口)。

## 技能列表

与英文版一致(共 38 个):上游 promoted 31——engineering 20(ask-matt、
code-review、codebase-design、diagnosing-bugs、domain-modeling、grill-with-docs、
implement、implement-spec、improve-codebase-architecture、pr、prototype、research、
retro、setup-matt-pocock-skills、tdd、to-spec、to-tickets、triage、wayfinder、wizard)、
productivity 7(grill-me、grilling、handoff、teach、to-questionnaire、wait-what、
writing-for-agents)、misc 4(git-guardrails-claude-code、migrate-to-shoehorn、
scaffold-exercises、setup-pre-commit)——加 in-progress 7(chief-of-staff、
claude-handoff、loop-me、setup-ts-deep-modules、writing-beats、writing-fragments、
writing-shape)。本仓库采用扁平布局 `skills/<name>/`,不分类别目录。

本地补充(非上游技能):`setup-matt-pocock-skills` 增补了 D 部分——初始化仓库时
自动把编码纪律(测试性能红线、A/B/C 风险分层门禁、flake 处理、Git 提交与推送
纪律、提交前自检)种子写入 `docs/agents/coding-discipline.md`(已存在则不覆盖);
Rust 项目(探测到 `Cargo.toml`)额外写入 Rust 附加纪律种子
`docs/agents/coding-discipline-rust.md`(工具链三件套、unsafe、磁盘与缓存、
供应链、错误处理、测试、性能基准、feature 与编译),非 Rust 项目不创建。

> 上游已移除 `resolving-merge-conflicts`(模型原生能力已覆盖),本仓库同步移除。

## 移植与翻译说明

- **正文全译**:38 个 SKILL.md 的正文翻译为自然中文;frontmatter 的 `name`
  保持原样,`description` 译为中文(便于中文触发)。
- **术语策略**:technical leading words 保留英文 + 首次中文注释,避免翻译
  损伤模型对概念的调用。例外(采纳 [vinvcn/mattpocock-skills-zh-CN#53](https://github.com/vinvcn/mattpocock-skills-zh-CN/issues/53)
  的决定):`context window` 译作「上下文窗口」,首次出现附英文;英文引用块
  (代码块、英文表格)保持原样。
- **DSH 适配**:与英文版相同——`Skill tool` → `skill tool`;技能名斜杠前缀
  去除;`/clear`、`/compact` 保留。
- **上游同步**:对齐上游 `59db609`——`CONTEXT.md` 更名为 `GLOSSARY.md`
  (含 `GLOSSARY-MAP.md` 与旧文件迁移提示),engineering 技能全面改用
  `调用 skill tool 使用 "X"` 的路由写法。
- **辅助文件**:各技能引用的辅助 `.md` 文件(如 `ADR-FORMAT.md`、`DESIGN-IT-TWICE.md`)
  大多也已译为中文,文件名不变(由 `resourceBase` 解析);代码示例、命令模板、
  YAML frontmatter 保持英文原样。未翻译:`pr/CREDITS.md`、各 `agents/openai.yaml`、
  脚本类文件(`template.sh`、`block-dangerous-git.sh`、`dependency-cruiser.config.cjs` 等)。

## 工作原理 / 添加技能 / 许可证

同 [mattpocock-skills-dsh](https://github.com/vzina/mattpocock-skills-dsh)
(host 层 `ctx.skills.registerProvider`,`lib/index.js` 零运行时依赖,原生解析
折叠 YAML frontmatter)。MIT;技能内容 © Matt Pocock,中文翻译与 DSH 移植
© mattpocock-skills-dsh-zh contributors。见 [LICENSE](LICENSE)。
