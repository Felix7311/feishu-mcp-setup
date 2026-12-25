# 飞书 MCP 安装、升级与自动续期

**[下载 v1.2 单文件手册，直接交给 Agent](https://github.com/Felix7311/feishu-mcp-setup/releases/download/v1.2/feishu-mcp-setup-v1.2.md)** · [Windows ZIP](https://github.com/Felix7311/feishu-mcp-setup/releases/download/v1.2/feishu-mcp-setup-v1.2-windows.zip) · [在线阅读](./飞书MCP安装与自动续期.md) · [SHA-256 校验清单](https://github.com/Felix7311/feishu-mcp-setup/releases/download/v1.2/SHA256SUMS.txt)

在本人 Windows 10/11 本地电脑使用。支持企业版、个人版或双账号，身份授权、加密凭证和续期任务相互独立。只需选择一种下载方式。手册内嵌 26 个可校验的程序文件，ZIP 另附现成的 `unpack.py` 和权限清单。请保留完整原件。

## 已经装过 v1.0 或 v1.1

**不用卸载。** 将下载的原件发给能使用本机终端和 stdio MCP 的 Agent，并附上这句话。

> 请按手册第 1、2 节检查我的 Windows 本机及已有企业飞书 MCP。先运行 --plan。确认是原版 v1.0 或 v1.1 后原位升级，保留安装路径、原应用、加密凭证、个人版、其他 MCP 和续期任务。检查新增权限，等企业应用审批发布后由我补授权，重连并只读验收。已有 v1.2 时不重装。

升级器在更改前核对旧程序摘要并备份，更新后用离线 MCP 握手复核。遇到自定义文件时停止覆盖。手册第 2.1 节也说明了如何用 `--rollback` 还原程序。程序回退不会回滚云端内容或授权。

## 第一次安装

> 请先核对手册和 Windows 本机环境，让我选择仅企业、仅个人或两者。按选择安装、配置独立续期并逐项只读验收。本人在本机输入凭证、核对组织并授权。不要修改未选账号、其他 MCP 或飞书业务内容。

每个身份需要一个独立的飞书自建应用。请在本机输入凭证，不要把密钥或登录链接发到聊天。Windows 计划任务每 3 天在北京时间 03:00 检查一次，同一用户登录且网络可用时补查。

## 企业应用管理员

[新增 14 项用户权限](https://github.com/Felix7311/feishu-mcp-setup/releases/download/v1.2/scopes-enterprise-delta.json) · [完整 36 项用户权限](https://github.com/Felix7311/feishu-mcp-setup/releases/download/v1.2/scopes-enterprise.json)

在应用的**用户身份权限**中核对，保留已有权限。审批并发布后，各使用者在原安装目录执行 `python -E -s -X utf8 manage.py login enterprise` 并亲自确认。重连后调用 `migration_v1_capabilities` 检查缺项，再确认目标文档、知识空间与附件的具体访问权限。更新程序不会代替管理员审批或本人授权。

## v1.2 支持的移植操作

| 任务 | 企业版能力 |
|---|---|
| 首页索引 | 创建或复用原生内嵌多维表格，配置字段、记录、视图及附件 |
| 正文与旧版 | 创建并逐格复核原生表格，保存加密快照，按版本和块标识安全清理 |
| 原件与画板 | 挂载 HTML、PDF、Office 文件和视频，自动分片上传，回读并比对 SHA-256，获取画板缩略图 |
| 目录与协作 | 检查评论和协作权限，备份、改名、移动到获准的知识库归档位置 |

企业版从 34 个工具扩展到 60 个，个人版保持 19 个工具和 6 项用户权限。手册第 6 节列出工具、权限及移植步骤。移动接口限知识空间。画板缩略图和接口回读不能证明整页在各终端的实际显示，也不能代替另一位同事的阅读验证。

## 提交修改

如需贡献改进，请 Fork 本仓库，向 `main` 提交 Pull Request，由仓库所有者审阅。请勿在提交、Issue 或 PR 中附带应用密钥、令牌、授权链接、个人配置或真实业务数据。

[查看 v1.1 历史版本](https://github.com/Felix7311/feishu-mcp-setup/releases/tag/v1.1)
