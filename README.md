# AgentOS

**Agent 原生，以人为本。**  
Agent-Native. Human-Centered.
[源码与桌面截图](https://github.com/yzfly/AgentOS) · [离线示例](https://github.com/yzfly/AgentOS/blob/main/examples/offline.py) · [首版验收进度](https://github.com/yzfly/AgentOS/blob/main/PREVIEW-1.md)


AgentOS 在探索一个问题。人能否只用一句话开始一项电脑任务，让 Agent 去查资料、编程和执行，同时始终能看见依据、修改判断、带走结果？

我们也在用 Agent 开发和测试这个 Linux 系统。Omarchy 等成熟项目在桌面体验和日常使用上积累了许多值得学习的实践。目前 AgentOS 仍处于早期验证阶段。

## 首轮试用招募

[转发试用邀请](INVITE.md) · [填写报名表](https://github.com/yzfly/agentos-support/issues/new?template=pilot.yml)

当前没有公开安装包。这是支持与试用反馈仓库。首轮验证在 Linux x86_64 主机上运行 QEMU 虚拟机，使用普通账户、新目录、测试资料和一块新虚拟盘。无需模型密钥，不需要改动实体系统盘。

我们想了解第一次接触 AgentOS 的人能否只靠手册完成一项真实任务。从一句话查找两份公开资料，核对原文，修改判断，保存为 Markdown，再断网重启找到它。遇到卡点就记录，没做完同样有价值。

- 你没有参与过 AgentOS 开发，有干净的 Linux x86_64 桌面环境，并可以使用 QEMU 图形界面。
- 建议至少预留 8 GiB 磁盘空间。若要验证备份和恢复，请另留空间。
- [报名参加独立试用](https://github.com/yzfly/agentos-support/issues/new?template=pilot.yml)。报名内容公开，只需提供环境概要和方便参加的时间段。项目维护者会通过 GitHub 跟进。请勿公开联系方式、主机名、IP、序列号或完整日志。

## 反馈和安全

- [报告普通使用问题](https://github.com/yzfly/agentos-support/issues/new?template=bug.yml)。请写明版本、最短复现步骤、预期和实际表现。
- 可能涉及隐私泄露、越权、密钥或其他安全问题时，请通过[私密漏洞报告](https://github.com/yzfly/agentos-support/security/advisories/new)联系维护者。请勿在公开 Issue 中披露详情。
- 在本仓库的 **Watch → Custom → Releases** 订阅公告。安全修复发布后可在 [Security Advisories](https://github.com/yzfly/agentos-support/security/advisories) 查阅说明。

[安全报告说明](SECURITY.md) · [安装包验签说明](VERIFY.md)

已受邀的试用者可以下载[试用记录表](REVIEW.md)。请在本地填写，按邀请时约定的渠道回交脱敏版本。
