# BENCHUP 安装入口

当前版本为 **Windows 4.0.4 · Agent Skill 4.0.4**。默认国内安装入口（Gitee），也可选择 GitHub。公开仓库仅提供小型编译安装器、校验清单、许可和说明，不发布科研源码、密钥、业务数据或完整大包。

| 产品 | 使用方式 | 账号与授权 |
| --- | --- | --- |
| Windows 客户端 | 独立桌面研究工作台，本机计算与保存 | 官网账号、Windows 设备授权，科研 AI 消耗账号贝壳 |
| Agent Skill | 宿主 Agent 对话＋本机网页工作台 | 官网账号与贝壳，无需 Windows 设备授权；宿主聊天费用由宿主决定 |

## 下载

- [官网下拉选择下载源](https://benchup.cn/download/) · [Agent 安装说明](https://benchup.cn/skill/)
- [Windows 国内小安装器（Gitee）](https://gitee.com/castalzhang/bench-up/raw/main/downloads/BENCHUP-Installer-Gitee-4.0.4.exe)
- [Skill 国内小安装器（Gitee）](https://gitee.com/castalzhang/benchup-skill/raw/main/downloads/4.0.4/BENCHUP-SkillInstall.exe)
- [Windows GitHub 发行](https://github.com/frakzhang0/benchup-releases/releases/tag/v4.0.4) · [Skill GitHub 发行](https://github.com/frakzhang0/benchup-releases/releases/tag/v4.0.4)
- [两套 Agent 提示词与 PowerShell 命令](INSTALL_PROMPTS.md) · [安装指南](docs/INSTALL.md) · [Skill 用法](SKILL.md)

国内和 GitHub 入口安装相同应用版本。Windows 国内安装器采用紧凑封装（约9.4 MB），其文件名和 SHA 与 GitHub 封装不同，必须按所选来源核验。每个安装入口的实际地址、大小和 SHA 以官网清单的 `installer.download_sources.gitee` / `github` 为准：

- Windows：<https://benchup.cn/api/public/installation/windows/latest>
- Skill：<https://benchup.cn/api/public/installation/skill/latest>

Gitee 选择的是小安装器来源；编译应用和研究组件仍从 GitHub Releases 获取，Python、Node 与依赖从锁定的官方来源、PyPI 按需准备。不是全量国内镜像，也不下载旧1GB完整基础包。安装器大小不代表首次总下载量；LaTeX 首次排版时另行准备。官网仅提供说明、清单和跳转。

## 已安装用户获取修复

Windows 与 Agent Skill 4.0.4 改进了研究证据追溯、图表复核和任务恢复。Agent Skill 还修复了使用官网账号启动和续写论文时的模型配置问题。

等任务结束并退出程序后，下载 4.0.4 安装器，安装到原程序目录。保留 Windows 的 %LOCALAPPDATA%\BenchUp\data 和 Skill 的 %LOCALAPPDATA%\BenchUpSkill\data。旧安装器内置旧版清单，升级时请使用本版安装器。

公开文件每项均不超过40 MiB，不拆分完整巨型包；完整离线包仅留本地。密码、验证码只在官网输入，不要把密钥写入仓库或提示词。

下载命令见 [INSTALL_PROMPTS.md](../INSTALL_PROMPTS.md)。
