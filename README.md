# Osborn PA 团队版 Skill

让 Claude Code、Codex、Kimi Code、ZCode、WorkBuddy 等 AI 工具用 `ospa` 命令查看和安排 Osborn PA 团队版 里的日程、目标、任务、项目和 OKR。

[English](#english)

## 使用前提

- 你的公司已经部署 Osborn PA 团队版，你有自己的账号。这个仓库只有 Skill，不含服务器，也不提供公共账号。
- 电脑上有 Node.js 22 以上，AI 工具可以执行本机命令。

## 安装

**同事请用这个方法：** 打开团队版网页「设置 → 命令行和 AI 工具」，照着运行一条命令。它会同时装好 `ospa` 和这个 Skill。

只装 Skill：

| 工具 | 方法 |
| --- | --- |
| 多数工具 | `npx skills add osborn-studio/osborn-pa-team-skill` |
| Claude Code | `claude plugin marketplace add osborn-studio/osborn-pa-team-skill`，再运行 `claude plugin install osborn-pa-team@osborn-studio` |
| Codex | `codex plugin marketplace add osborn-studio/osborn-pa-team-skill`，再运行 `codex plugin add osborn-pa-team@osborn-studio` |
| Kimi Code | 在 Kimi Code 里输入 `/plugins install https://github.com/osborn-studio/osborn-pa-team-skill` |
| 其他 | 把 `skills/osborn-pa-team` 文件夹放进该工具的 Skill 目录 |

Codex 默认不让命令联网，运行 `ospa` 时需要允许它访问网络。

## 可以这样说

- 在 Osborn PA 团队版里看看我今天有什么安排
- 周宁明天下午什么时候有空？
- 给王一加一个任务：整理报价单，下周三前完成

## 它会先问你的事

删除、一次修改多条、修改别人负责的记录、放宽可见范围，以及覆盖别人刚改过的内容。AI 会先列出编号和标题，你同意后才执行。

## 数据去向

- `ospa` 使用你本人的身份和权限，只连接你公司的服务器。
- AI 工具读到的内容会发给该工具的模型厂商。请按公司规定选择可以使用的工具。
- 这个 Skill 只是一份文字说明，不收集数据，也不含任何密钥。详见[数据说明](PRIVACY.md)。

## English

This Skill teaches AI coding agents to use `ospa`, the command line of Osborn PA Team, a planning app that companies host themselves. It covers schedules, goals, tasks, projects and OKRs. You need an account on your company's own server and Node.js 22 or later. This repository contains only the Skill: no server and no public accounts. Agents ask before they delete, change several records, edit a colleague's record or widen who can see something. The Skill text itself is written in Chinese.

Install with `npx skills add osborn-studio/osborn-pa-team-skill`.

## License

[MIT](LICENSE). It covers this repository only, not the Osborn PA Team server.
