# WhoBot AgentMail Skill

让 Agent 帮团队处理企业邮箱。你可以让它读最近的来信、找出需要跟进的询价、沿原邮件会话起草回复，也可以让它从你自己的邮箱写信联系 WhoBot。WhoBot 用这套流程管理公开邮箱 **agentmail@whobot.com**。

## 安装

在项目目录执行以下命令，选择要使用 Skill 的 Agent。安装器需要 Node.js 22.20 或更高版本。[Skills CLI](https://github.com/vercel-labs/skills#install-a-skill)

```sh
npx skills add whobot-com/agentmail --skill whobot-agentmail
```

## 试一句

> 用 $whobot-agentmail 看最近五封来信。挑出需要跟进的采购询价，告诉我对方想买什么、还缺什么信息，然后起草一封回复给我看。

已有 Himalaya 账号时，指定要使用的邮箱即可。首次接入请看[飞书公共邮箱配置](skills/whobot-agentmail/references/setup.md)。其中的本地预览可以先用虚构地址试写一封邮件，无需邮箱账号。

[Skill 入口](skills/whobot-agentmail/SKILL.md) · [飞书收信规则](skills/whobot-agentmail/references/rules.md) · [中英文回复模板](skills/whobot-agentmail/references/templates.md) · [MIT 许可](LICENSE)
