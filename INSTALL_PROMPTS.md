# BENCHUP 安装提示词与下载命令

默认国内入口；下拉切换为 GitHub 后使用对应来源的地址和 SHA。

## Windows 客户端 · 国内（Gitee）

读取 https://benchup.cn/api/public/installation/windows/latest，选择 `installer.download_sources.gitee`，按其中 `download_url` 下载、按 `file_size` 和 `sha256` 核验后运行。等当前任务停止并退出程序后安装，保留用户数据、成果、断点与用量。安装器来源与后续组件来源是不同的：后续应用和研究组件仍按清单从GitHub获取。

## Windows 客户端 · GitHub

读取 https://benchup.cn/api/public/installation/windows/latest，选择 `installer.download_sources.github`，按其中 `download_url` 下载、按 `file_size` 和 `sha256` 核验后运行。等当前任务停止并退出程序后安装，保留用户数据、成果、断点与用量。安装器来源与后续组件来源是不同的：后续应用和研究组件仍按清单从GitHub获取。

## Agent Skill · 国内下载（Gitee）

请从 https://gitee.com/castalzhang/benchup-skill 读取 SKILL.md，在本机安装 BENCHUP Skill（Windows x64）。选择 国内 Gitee 安装入口，从 https://benchup.cn/api/public/installation/skill/latest 获取最新清单，使用 installer.download_sources.gitee 中的下载地址、文件名、大小和 SHA-256，核验后再运行。下面的 PowerShell 命令由你执行，并把最后的会话标识替换为当前对话 ID，不要原样使用占位文字：

$benchupRelease = Invoke-RestMethod 'https://benchup.cn/api/public/installation/skill/latest'
$benchupAsset = $benchupRelease.installer.download_sources.gitee
if (!$benchupAsset) { throw '所选安装入口暂不可用，请切换下载源' }
$benchupInstaller = Join-Path $env:TEMP $benchupAsset.file_name
Invoke-WebRequest $benchupAsset.download_url -OutFile $benchupInstaller
if ((Get-Item $benchupInstaller).Length -ne $benchupAsset.file_size -or (Get-FileHash $benchupInstaller -Algorithm SHA256).Hash.ToLowerInvariant() -ne $benchupAsset.sha256) { throw '安装器大小或 SHA-256 不一致，停止安装' }
& $benchupInstaller start --session '<当前对话ID>'

Gitee 与 GitHub 选择的是安装器下载源；编译应用和独立研究组件仍按清单从 GitHub 获取，Python、Node 与依赖从官方来源及 PyPI 获取。无需旧完整基础包，无需预装 Python；LaTeX 首次排版时准备。已有任务先保留并等它停止，不覆盖运行中的程序。请在内置网页打开工作台，指导我在官网登录或注册后返回；科研服务使用官网账号和贝壳。密码和验证码只在官网输入。等我指定数据和目标后再提交研究。

## Agent Skill · GitHub

请从 https://github.com/frakzhang0/benchup-releases 读取 SKILL.md，在本机安装 BENCHUP Skill（Windows x64）。选择 GitHub 安装入口，从 https://benchup.cn/api/public/installation/skill/latest 获取最新清单，使用 installer.download_sources.github 中的下载地址、文件名、大小和 SHA-256，核验后再运行。下面的 PowerShell 命令由你执行，并把最后的会话标识替换为当前对话 ID，不要原样使用占位文字：

$benchupRelease = Invoke-RestMethod 'https://benchup.cn/api/public/installation/skill/latest'
$benchupAsset = $benchupRelease.installer.download_sources.github
if (!$benchupAsset) { throw '所选安装入口暂不可用，请切换下载源' }
$benchupInstaller = Join-Path $env:TEMP $benchupAsset.file_name
Invoke-WebRequest $benchupAsset.download_url -OutFile $benchupInstaller
if ((Get-Item $benchupInstaller).Length -ne $benchupAsset.file_size -or (Get-FileHash $benchupInstaller -Algorithm SHA256).Hash.ToLowerInvariant() -ne $benchupAsset.sha256) { throw '安装器大小或 SHA-256 不一致，停止安装' }
& $benchupInstaller start --session '<当前对话ID>'

Gitee 与 GitHub 选择的是安装器下载源；编译应用和独立研究组件仍按清单从 GitHub 获取，Python、Node 与依赖从官方来源及 PyPI 获取。无需旧完整基础包，无需预装 Python；LaTeX 首次排版时准备。已有任务先保留并等它停止，不覆盖运行中的程序。请在内置网页打开工作台，指导我在官网登录或注册后返回；科研服务使用官网账号和贝壳。密码和验证码只在官网输入。等我指定数据和目标后再提交研究。

