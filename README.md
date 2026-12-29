# Research Model Router

[English](#english) · 中文

一个独立的 Codex 科研调度技能。它先判断是否值得分工，再按任务难度、证据要求和验证成本选择可用的子代理模型与推理强度。适用于文献综述、数值计算、理论推导和论文审阅。无需 Nature 技能、Python 或额外 API 密钥。联网检索、读取论文和委派仍需要宿主提供相应能力。

## 安装

解压 ZIP，找到直接包含 `SKILL.md` 的目录，将其命名为 `research-model-router`。按使用范围选择一个位置，复制整个目录。已有同名版本时先备份。

| 范围 | 安装后应存在的文件 |
| --- | --- |
| Windows 用户 | `%USERPROFILE%\.agents\skills\research-model-router\SKILL.md` |
| macOS / Linux 用户 | `~/.agents/skills/research-model-router/SKILL.md` |
| 单个项目 | `<项目根目录>/.agents/skills/research-model-router/SKILL.md` |

新开 Codex 会话，输入下面的预演指令。若未识别，请检查是否多嵌套了一层目录，并重启客户端。

```text
$research-model-router 只做路由预演，不启动子代理。我有 500 条 DOI 待去重，
还需要独立复核一个核心公式的符号约定。分别说明如何分工和验收。
```

预期先区分可机械校验的批量工作和需要独立推理的复核工作。预演不应启动任何代理。

## 使用

```text
$research-model-router 对照我上传的两篇论文，检查实验上限是否使用相同的置信水平和归一化。列出原文位置和未解决的差异。
```

支持隐式匹配。如希望项目明确启用科研分工，可以把下面的段落合并到项目已有的 `AGENTS.md`，保留原有说明。安装包不会自动修改配置。

```text
科研调研、科学计算或论文审查时，若已安装，请使用 $research-model-router。
在用户与宿主允许时，对能节省总工作量或独立验证关键结论的子任务调用原生子代理。
简单任务直接完成。子代理不得继续委派。优先遵守用户明确指定的限制。
```

主模型保持不变。模型名是候选项，实际可用性取决于客户端。缺少子代理时由主代理直接处理。技能不设置硬性额度，也不保证节省比例。卸载时移除技能目录和自己添加的规则即可。

## English

Research Model Router is a standalone Codex skill for literature synthesis, scientific computing, derivations and manuscript review. It weighs delegation overhead against the value of independent verification. Nature integrations are optional.

1. Extract the ZIP. Copy the folder containing `SKILL.md` to `~/.agents/skills/research-model-router/` or to `.agents/skills/research-model-router/` in one project. On Windows, use `%USERPROFILE%\.agents\skills\research-model-router\`. Back up an existing installation first.
2. Start a new Codex session. Try `$research-model-router Dry run only. Plan DOI deduplication and an independent check of a central derivation. Do not launch workers.`
3. For automatic use, optionally append the following to your project's `AGENTS.md`.

```text
For substantive scientific work, use $research-model-router when installed.
Delegate independent tasks only when permitted and useful for cost or verification.
Handle simple work directly. Workers must not delegate. Respect explicit user limits.
```

The parent model stays unchanged. Worker names are preferences subject to runtime availability. The skill works without workers or Nature. It does not enforce spending caps or promise savings. Research tools and access to sources depend on your host.

## Files

- [Routing instructions](SKILL.md)
- [Scientific checks](references/checks.md)
- [Optional integrations](references/optional.md)
- [Codex interface metadata](agents/openai.yaml)

## Design references

[Codex Advisor](https://github.com/jmrichardson/codex-advisor) · [Task Model Router](https://github.com/Rattlhead/codex-agent-skills) · [Codex Model Routing Skill](https://github.com/erfanbahmani/codex-model-routing-skill) · [Codex Agent Deployment](https://github.com/Concrete333/Codex-Agent-Deployment) · [Codex Model Routing](https://github.com/peterjohannmedina/codex-model-routing) · [Nature Skills](https://github.com/Yuan1z0825/nature-skills)

These repositories are not bundled.
