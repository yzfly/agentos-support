# 怎样确认下载的是 AgentOS 发布的文件

首版仍在验收。目前没有正式签名的公开安装包。任何随测试包一起提供的公钥都不能独自证明来源。请等维护者通过独立渠道公布正式公钥指纹，再核对签名、版本和清单中的所有文件。

发布后，使用带 OpenSSH 的 Linux 主机，准备好下载目录中的 SHA256SUMS、SHA256SUMS.sig、对应的 ISO、Start 启动包、清单列出的其他文件，以及从可信渠道获得的公钥与验签工具。请在安装前检查以下项目。

1. 确认发布者和完整版本号，核对最新安全公告。
2. 使用 `ssh-keygen -lf agentos-release.pub -E sha256` 显示公钥指纹。逐字符比对独立渠道公布的 SHA256 指纹，不要使用同一下载目录中的文本充当独立证明。
3. 对清单验证签名，命名空间为 `agentos-release`，发布身份为 `agentos-release@agentos.ren`。这个身份只用于验签，不接收邮件。再对照清单核对文件。只使用已经列入清单且版本匹配的文件。
4. 若指纹、签名、版本或文件校验不符，请停止安装并通过[私密报告入口](https://github.com/yzfly/agentos-support/security/advisories/new)反馈。

[OpenSSH 验签参数与信任文件说明](https://man.openbsd.org/ssh-keygen.1)

## 使用验签工具

[公开工具源码](https://github.com/yzfly/AgentOS/blob/main/tools/agentos-release.py)支持在离线 Linux 主机上运行。准备 Python 3.10 或更高版本、OpenSSH 和从可信渠道核对过的工具副本。正式发行后，先按上面的步骤独立核对公钥。把以下命令中的两个占位符替换为已核验的完整指纹和版本号。

```sh
python3 -IB agentos-release.py verify agentos-release.pub 'SHA256:独立核对的指纹' '完整版本号' SHA256SUMS
```

同一目录下要有 SHA256SUMS.sig 和清单列出的所有文件。工具会核对指定版本的 ISO、Start 启动包以及清单中的其他条目。当前没有正式公钥或可供安装的签名版本。
