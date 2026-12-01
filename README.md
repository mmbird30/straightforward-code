# Straightforward Code

A reusable Agent Skill for writing code that is easy to follow. Keep the main flow visible, name domain states, map fields explicitly, and extract a helper when it gives a real operation a useful name.

It works across projects and languages. The examples use Go.

## Install

Clone this repository, then copy the whole `straightforward-code` folder into your agent’s personal skills directory.

- **Claude Code** · `~/.claude/skills/straightforward-code/` · Invoke with `/straightforward-code`
- **Codex** · `~/.agents/skills/straightforward-code/` · Invoke with `$straightforward-code`

For another agent that supports [Agent Skills](https://agentskills.io/), use its skills directory. Keep [SKILL.md](SKILL.md) and [references/examples.md](references/examples.md) together.

## 中文

这个 Skill 用来约束 AI 写代码时的取舍。让主流程顺着读，状态用业务名称，字段映射直接写清楚。只有抽取后更容易理解或复用时，才单独提取函数。

将整个文件夹复制到对应的个人 Skills 目录即可跨项目使用。目录和调用方式见上文。

## License

[MIT](LICENSE)
