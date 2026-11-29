# BENCHUP 3.0.98 安装指南

| 方式 | 界面与用途 | 官网账号、授权与费用 |
| --- | --- | --- |
| Windows 客户端 | 直接打开独立桌面研究工作台 | 官网账号；沿用 Windows 设备授权；科研AI消耗账号贝壳 |
| Agent Skill | 宿主Agent对话＋本地内置网页工作台 | 官网账号＋贝壳；无需 Windows 设备授权；宿主聊天费用由宿主决定 |
| 网页版 | 浏览器中的云端工作区 | 按网页版现行账号与服务规则；不是本机安装包 |

## 下载与真实性核对

- [官网安装页](https://benchup.cn/download/) · [Skill页](https://benchup.cn/skill/)
- [Windows最新清单](https://benchup.cn/api/public/installation/windows/latest)
- [Skill最新清单](https://benchup.cn/api/public/installation/skill/latest)
- [GitHub 3.0.98二进制资产](https://github.com/frakzhang0/benchup-releases/releases/tag/v3.0.98)
- [Gitee Windows入口](https://gitee.com/castalzhang/bench-up) · [Gitee Skill入口](https://gitee.com/castalzhang/benchup-skill)

先确认清单的 schema 为 `benchup-component-install.v1`、产品与所选方式一致、版本为 `3.0.98`。用 `installer.download_url`、`installer.file_size` 和 `installer.sha256` 下载并核对安装器。Gitee 的 `downloads/` 仅镜像对应产品的小安装器及 `SHA256SUMS.txt`；其字节须与同一正式清单一致。当前 `checksums.json` 应列出本版资产，不使用旧更新包条目。

Gitee 文件要求登录或不可用时，可使用官网清单中的 GitHub 地址。Gitee入口不代表所有依赖都由Gitee提供，安装环境仍须访问GitHub及相关官方依赖来源。清单未更新或校验失败时，说明情况，不回退旧安装器。

## 首次安装的功能组件和体积

安装器核验三个独立功能组件：编译应用、共用发布的CLI、Windows或Skill专用研究Agent。Windows和Skill保留各自界面、服务、授权和连接身份。两产品的CLI发布文件相同，各安装目录仍相互独立。所有公开自研安装器和组件**每项不超过40 MiB**；这是单项上限，不是总下载量，也不是安装后的磁盘占用。它们不是旧完整包的分片。

首次还需下载固定的官方Python、Node和锁定Python wheel依赖，wheel来源为PyPI。首次导入RAR时按需获取官方7-Zip到应用私有目录；首次论文排版时再准备LaTeX。已有公共下载缓存可复用，但不能保证每次更新只下载变动文件。

**总下载量等于小安装器＋三个功能组件＋本机缺少的公共运行环境和依赖＋按需工具。** 不应把小exe或单项组件的大小当作首次总量。原生组件解压、Python环境、依赖和缓存仍可能占用GB级磁盘；报告和研究数据另计。准备充足空间并按实际进度等待，不并发安装。新流程不再需要旧完整基础包，也不使用基础包＋差异更新机制。官网只提供版本清单和下载跳转，不托管或代理大型完整运行包。

## Windows 客户端

运行 `BENCHUP-Installer.exe`，选择独立空程序目录，完成官方运行组件准备后启动客户端。根据界面登录或注册官网账号，并按现行规则完成设备授权。科研AI使用官网服务与账号贝壳。本次是联网组件安装，不能仅凭小exe在全离网环境完成首次安装。

## Agent Skill

读取本仓库 `SKILL.md`，或把 `INSTALL_PROMPTS.md` 中的 Skill 提示词交给支持本地命令的宿主Agent。下载核对 `BENCHUP-SkillInstall.exe`，执行 `start --session "<本对话ID>"`。在宿主内置网页打开返回的 `url`，按指引到官网登录、确认连接后返回。科研服务使用账号贝壳，无需Windows设备授权；宿主聊天模型与科研模型独立。

## 更新、项目与隐私

当前任务结束并关闭程序后再更新。先从最新清单重新下载并核对小安装器。原程序目录若混有研究数据，使用新的独立空程序目录并保留原数据目录；不要把旧目录当作可随意清空的缓存。

Skill自定义 `--state`、`--port` 或 `--program` 时，状态、登录、停止和更新命令必须沿用同组参数；任务客户端使用对应 `--api` 地址和本对话 `--session`。不要以默认环境的空状态判断另一个环境没有任务。

计算与成果保存在本机；调用所配置的模型服务时，会发送完成任务所需的内容，不等同于所有请求完全离线。密码、验证码和充值只由用户在官网输入。提交成功不代表科研完成，发表评价不代表已录用。
