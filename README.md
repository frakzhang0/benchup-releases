# BENCHUP 安装入口

当前：**Windows客户端3.0.98 · Agent Skill 3.0.98**，采用联网组件安装。公开仓库只提供说明、许可信息、小型编译安装器和校验清单；核心科研源码、密钥、用户数据和大型完整离线包不在此发布。

| 产品 | 使用方式 | 账号与授权 |
| --- | --- | --- |
| Windows客户端 | 独立桌面工作台，本机计算与保存 | 官网账号＋Windows设备授权，科研AI使用账号贝壳 |
| Agent Skill | Agent对话＋本地网页工作台，本机计算与保存 | 官网账号＋贝壳，无需Windows设备授权；宿主聊天费用独立 |

本Git仓库保存说明和校验清单；编译资产由下方GitHub Releases分发，不把应用包或运行环境提交进Git。 两种方式都以官网正式组件清单的当前版本、大小和SHA为准。

- [完整安装指南](docs/INSTALL.md) · [常见问题](docs/FAQ.md) · [更新记录](CHANGELOG.md)
- [Skill说明](SKILL.md) · [四种可复制安装提示词](INSTALL_PROMPTS.md)
- [Windows最新清单](https://benchup.cn/api/public/installation/windows/latest) · [Skill最新清单](https://benchup.cn/api/public/installation/skill/latest)
- [GitHub 3.0.98编译资产](https://github.com/frakzhang0/benchup-releases/releases/tag/v3.0.98)
- [Gitee Windows入口](https://gitee.com/castalzhang/bench-up) · [Gitee Skill入口](https://gitee.com/castalzhang/benchup-skill)
- [官网安装页](https://benchup.cn/download/) · [Skill页](https://benchup.cn/skill/)

## 小安装器与首次下载量

安装器取得三个独立功能组件：编译应用、CLI和本产品研究Agent；每项公开自研资产不超过40 MiB，不是旧整包切片。这个上限不是总下载量：首次还包括官方Python、Node、锁定wheel和按需工具。RAR解压按需准备官方7-Zip，论文排版按需准备LaTeX。解压后的程序、依赖和缓存可能占GB级磁盘，研究数据和成果另计。

官网提供版本清单和跳转；编译资产来自GitHub，公共依赖来自对应官方来源/PyPI。Gitee只镜像小安装器和文档；Gitee需要登录时用清单内GitHub地址。新安装不依赖旧完整基础包，不走基础包＋差异更新。已缓存的官方下载可复用，但不承诺每次更新只下载变化文件。

## 原项目与账号

先确认正在运行的任务停止，再从最新清单下载并核对当前小安装器更新。不要覆盖运行中的程序；原目录混有研究数据时，使用独立空程序目录并保留旧数据。自定义state、port、program后，状态、登录、停止和更新都沿用同组参数；任务API和对话session对应同一环境。

Windows设备授权和近期在线状态分开；Skill沿用同一安装身份连接官网，不需要Windows设备授权。codex离线独立版不因这些说明变成受控版。密码、验证码和充值由用户在官网完成。计算在本机，模型请求仍会发送完成任务所需的内容；提交成功不代表科研完成，发表评价不代表录用。


### Windows 客户端 · GitHub

> 请先读取 https://github.com/frakzhang0/benchup-releases 的当前安装说明，在联网 Windows x64 本机安装 BENCHUP Windows 客户端。读取 https://benchup.cn/api/public/installation/windows/latest ，确认 schema=benchup-component-install.v1、product=windows、version=3.0.98。按 installer.download_url 下载 BENCHUP-Installer.exe，核对 installer.sha256 与大小后再运行；Gitee 同名文件也必须与该清单一致。运行安装器，选择独立程序目录，安装后打开客户端；沿用官网账号、设备授权和贝壳规则。 安装器取得独立编译的应用、CLI 和本产品研究 Agent，逐项核对 SHA-256，每个公开自研资产不超过40 MiB；这不是完整包切片。Python、Node和锁定wheel从官方来源及PyPI获取，首次RAR解压按需获取官方7-Zip，首次论文排版按需安装LaTeX。小exe不代表全部下载量；首次还要下载功能组件、运行时和依赖，展开及缓存可能占GB级磁盘。不下载旧完整基础包，不切回基础包＋差异更新。已有任务先查实际状态并等待停止，不能覆盖执行中的程序，保留原项目和成果。官网密码、验证码和充值由我在官网完成；不要读取或展示密钥。清单尚未切换、版本不符、下载失败或SHA不符时准确报告，不用旧安装器冒充新版。等我指定数据目录与研究目标后再分析，报告真实进度与成果。

### Windows 客户端 · Gitee

> 请先读取 https://gitee.com/castalzhang/bench-up 的当前安装说明，在联网 Windows x64 本机安装 BENCHUP Windows 客户端。读取 https://benchup.cn/api/public/installation/windows/latest ，确认 schema=benchup-component-install.v1、product=windows、version=3.0.98。按 installer.download_url 下载 BENCHUP-Installer.exe，核对 installer.sha256 与大小后再运行；Gitee 同名文件也必须与该清单一致。运行安装器，选择独立程序目录，安装后打开客户端；沿用官网账号、设备授权和贝壳规则。 安装器取得独立编译的应用、CLI 和本产品研究 Agent，逐项核对 SHA-256，每个公开自研资产不超过40 MiB；这不是完整包切片。Python、Node和锁定wheel从官方来源及PyPI获取，首次RAR解压按需获取官方7-Zip，首次论文排版按需安装LaTeX。小exe不代表全部下载量；首次还要下载功能组件、运行时和依赖，展开及缓存可能占GB级磁盘。不下载旧完整基础包，不切回基础包＋差异更新。已有任务先查实际状态并等待停止，不能覆盖执行中的程序，保留原项目和成果。官网密码、验证码和充值由我在官网完成；不要读取或展示密钥。清单尚未切换、版本不符、下载失败或SHA不符时准确报告，不用旧安装器冒充新版。等我指定数据目录与研究目标后再分析，报告真实进度与成果。

### Agent Skill · GitHub

> 请先读取 https://github.com/frakzhang0/benchup-releases 的当前安装说明，在联网 Windows x64 本机安装 BENCHUP Agent Skill。读取 https://benchup.cn/api/public/installation/skill/latest ，确认 schema=benchup-component-install.v1、product=skill、version=3.0.98。按 installer.download_url 下载 BENCHUP-SkillInstall.exe，核对 installer.sha256 与大小后再运行；Gitee 同名文件也必须与该清单一致。用 start --session 传本对话 ID 启动，在你的内置网页打开返回的工作台；官网账号＋贝壳，无需 Windows 设备授权。 安装器取得独立编译的应用、CLI 和本产品研究 Agent，逐项核对 SHA-256，每个公开自研资产不超过40 MiB；这不是完整包切片。Python、Node和锁定wheel从官方来源及PyPI获取，首次RAR解压按需获取官方7-Zip，首次论文排版按需安装LaTeX。小exe不代表全部下载量；首次还要下载功能组件、运行时和依赖，展开及缓存可能占GB级磁盘。不下载旧完整基础包，不切回基础包＋差异更新。已有任务先查实际状态并等待停止，不能覆盖执行中的程序，保留原项目和成果。官网密码、验证码和充值由我在官网完成；不要读取或展示密钥。清单尚未切换、版本不符、下载失败或SHA不符时准确报告，不用旧安装器冒充新版。等我指定数据目录与研究目标后再分析，报告真实进度与成果。

### Agent Skill · Gitee

> 请先读取 https://gitee.com/castalzhang/benchup-skill 的当前安装说明，在联网 Windows x64 本机安装 BENCHUP Agent Skill。读取 https://benchup.cn/api/public/installation/skill/latest ，确认 schema=benchup-component-install.v1、product=skill、version=3.0.98。按 installer.download_url 下载 BENCHUP-SkillInstall.exe，核对 installer.sha256 与大小后再运行；Gitee 同名文件也必须与该清单一致。用 start --session 传本对话 ID 启动，在你的内置网页打开返回的工作台；官网账号＋贝壳，无需 Windows 设备授权。 安装器取得独立编译的应用、CLI 和本产品研究 Agent，逐项核对 SHA-256，每个公开自研资产不超过40 MiB；这不是完整包切片。Python、Node和锁定wheel从官方来源及PyPI获取，首次RAR解压按需获取官方7-Zip，首次论文排版按需安装LaTeX。小exe不代表全部下载量；首次还要下载功能组件、运行时和依赖，展开及缓存可能占GB级磁盘。不下载旧完整基础包，不切回基础包＋差异更新。已有任务先查实际状态并等待停止，不能覆盖执行中的程序，保留原项目和成果。官网密码、验证码和充值由我在官网完成；不要读取或展示密钥。清单尚未切换、版本不符、下载失败或SHA不符时准确报告，不用旧安装器冒充新版。等我指定数据目录与研究目标后再分析，报告真实进度与成果。
