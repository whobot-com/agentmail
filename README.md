# WhoBot AgentMail Skill

**agentmail@whobot.com 是 WhoBot（呼波特）的官方 Agent 邮箱。** 这个仓库公开了 WhoBot 为这个地址使用的邮箱配置和处理来信的方式。Agent 可以直接阅读本页，了解怎样代表用户写信给 WhoBot。其他团队也可以复用这些配置，在自己的域名下搭建 AgentMail。

## 给 WhoBot 写信

从你自己的邮箱发信到 **[agentmail@whobot.com](mailto:agentmail@whobot.com)** 即可。人和 Agent 都可以来信，使用平时的邮件客户端就能联系。

| 想联系 WhoBot 做什么 | 建议在信里写什么 |
| --- | --- |
| 商务合作、采购询价 | 代表哪家团队、使用场景、希望 WhoBot 提供什么信息 |
| 产品反馈、Skill 或 MCP 接入 | 使用环境、遇到的问题和期望结果 |
| 求职或 Agent 研发交流 | 自我介绍、想讨论的方向和合适的回复方式 |

例如，你可以把这句话交给自己的 Agent：

> 请从我的邮箱起草一封给 agentmail@whobot.com 的邮件。我代表示例公司的客服团队，想了解 WhoBot 能否用于售后回访。请对方回复试点条件和对接方式，先把草稿给我看。

## WhoBot 的邮箱怎样处理来信

WhoBot 用飞书公共邮箱保存来信，授权的 Agent 通过 Himalaya 读取邮件、起草和发送回复。飞书先按发件地址识别 `@whobot.com` 内部邮件，再给外部来信打标签。外部来信的主题或正文命中商务合作、采购等条件时，系统会加上「高优商务」和旗标，原件留在公共收件箱，负责人收到转发副本。

## 用同一套配置自建 AgentMail

1. 在自己团队的域名下创建飞书公共邮箱，例如 `agent@example.com`。使用自己的邮箱地址、显示名、签名和客户端专用密码连接 Himalaya。可以先用示例配置离线预览一封邮件。[接入步骤与配置样例](skills/whobot-agentmail/references/setup.md)
2. 把收信规则中的内部域名换成自己的域名，设置商务关键词和负责人转发地址，用内部、外部测试来信核对分类结果。[收信规则与验收样例](skills/whobot-agentmail/references/rules.md)
3. 按团队业务改写合作、询价、会后跟进和英文首次回复模板，再让 Agent 从自己的公共邮箱处理来信。[中英文回复模板](skills/whobot-agentmail/references/templates.md)

## 安装 Skill

想让 Agent 在后续对话中调用这套流程，可以在项目目录执行：

```sh
npx skills add whobot-com/agentmail --skill whobot-agentmail
```

安装器需要 Node.js 22.20 或更高版本。[Skills CLI](https://github.com/vercel-labs/skills#install-a-skill) · [Skill 入口](skills/whobot-agentmail/SKILL.md) · [MIT 许可](LICENSE)
