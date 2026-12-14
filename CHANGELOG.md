# 更新说明

## Agent Skill v3.0.102（2026-12-14）

- 修复上下文压缩时工具调用与结果分离、任务图续跑时工具清单不兼容的问题。
- 同步跨轮成果读取、科研审查与写作交接。已验证原会话续跑，完整两轮科研验收尚未完成。

## Windows v3.0.101（2026-12-14）

- 修复两种长会话压缩模式下工具调用与返回结果分离的问题，保留新指令。
- 恢复会话时从原始记录重建失配的压缩缓存。保留原有项目、成果、断点及用量。
- 请关闭程序后重新下载小安装器，在原程序目录更新。Skill 独立保留当前版本。

## Windows v3.0.100（2026-12-05）

- 安装器和编译组件更新中断恢复逻辑：真实进程复查、原作者恢复、已保存结果交接和并发防重。
- 结束任务、退出程序后重新运行新版小安装器；项目、成果、断点和原用量保留。
- 三个独立组件及安装器各小于 40 MiB，GitHub 分发；不发布完整大包。Skill 3.0.98 独立保留。

## v3.0.98（2026-11-29）

- Windows客户端与Agent Skill统一采用独立功能组件安装：编译应用、CLI及各产品研究Agent；不再以旧完整基础包和差异更新为安装路径。
- 安装器逐项核对版本、大小和SHA；官方Python、Node和锁定wheel按需获取，RAR解压与论文排版工具按功能需要准备到私有运行目录。
- Windows设备授权、Skill账号＋贝壳及宿主聊天费用区别保持；两种产品保持各自原有工作台和入口。
- 更新前先结束任务；程序和数据目录分开。小安装器不代表总下载或磁盘用量。
- 当前安装方式见 README、SKILL、docs/INSTALL 与最新官网组件清单。

## 以下是已过期版本的历史记录

只用于查阅演进过程，不是当前安装、升级、授权、端口处理或科研验收规则；历史描述中的运行方式不能覆盖3.0.98安装说明。

## v3.0.16（2026-09-16）

- 研究流水线升级：研究概览卡片新增「深度挖掘」过程线与未达标直接触发；重启后残留的运行中迭代自动标记失败，避免流程卡死。
- 界面文案统一：一键全流程统一为「一键智能分析」、论文模块统一为「写作模块」、LLM 设置统一为「AI 设置」；研究目标改为可空，写论文入口直达。
- 投稿稿（LaTeX 编译）体验优化：
  - 编译失败与投稿稿视图新增「查看编译日志」入口，弹窗展示 main.log / main.blg，便于定位错误；
  - 「重新编译」按钮改为「生成投稿稿」，入口更明确；
  - 修复编译失败被误报为成功、以及无 .bib 参考文献时无法编译的问题；
  - 修复编译日志保留路径错误（容器模式下日志在 latex-compiler 的 {uuid}/output，现从 result.log_path 复制）；
  - 修复原稿为 elsarticle 模板时，切换模板后 title/author 残留 \tnoteref/\corref 脚注命令导致编译失败（花括号不配对），现自动清理。
- 新增项目全量下载/上传（跨 deploy / win-online 兼容）。
- AI 设置页在未配置调用方时给出提示，避免误操作。

## v3.0.15（2026-09-15）

- 根本修复自配 OpenAI 兼容端点（如 Ollama）报 no user query found in messages：回退 v3.0.14 的直连绕过方案，改为 cline-agent 使用 --compaction basic（在接近模型上限约 50% 时压缩前序记录、保留首尾 user 消息，而非 off 硬截断丢 user 消息）+ models.json maxTokens 16384（避免输出截断）。所有走 cline.exe 的流程统一受益。

## v3.0.14（2026-09-15）

- 修复「规划研究/研究方向」本地 Ollama 仍报 no user query found in messages：本地（非 deepseek base_url）改走直连单次调用 Ollama 生成研究方向/详情，绕开 cline.exe 的多轮 read_files agent loop；云端 deepseek 仍走 cline-agent。

## v3.0.13（2026-09-15）

- 修复自配 OpenAI 兼容端点（如 Ollama）时研究方向/创新点等走 cline 的功能报 no user query found in messages：升级 cline.exe 到 3.0.62，并给 cline 写入模型真实上下文窗口（262144）、关闭上下文压缩（--compaction off）。

## v3.0.12（2026-09-15）

- 修复自配 OpenAI 兼容端点（非 DeepSeek）且 base_url 未带 /v1 时，走 cline-agent 的功能（研究方向/创新点分析/发表评价等）请求 /chat/completions 404 的问题：base_url 统一走 normalize_base_url 自动补 /v1（对 DeepSeek 地址幂等无害）。

## v3.0.11（2026-09-15）

- 删除日志打印中的 emoji（✅/❌/⚠️/⏭️），改用 [OK]/[FAIL]/[WARN]/[SKIP] 等 ASCII 标记，从源头根治中文 Windows 下 GBK 编码崩溃（与打包层 runtime hook 双保险）。

## v3.0.10（2026-09-15）

- 修复剖析任务仍报 UnicodeEncodeError（'gbk' codec can't encode '\u274c'）：根因是 PyInstaller console=True 的 exe 忽略 PYTHONIOENCODING/PYTHONUTF8，中文 Windows 下 stdout 回落 GBK。改为打包层注入 runtime hook 强制 stdout/stderr 转 UTF-8，覆盖 backend/worker/sandbox/latex_compiler 四个控制台服务。
- 调大启动器字体与窗口尺寸：字体统一 +2pt，窗口基数 620/450/720 → 700/520/820（按 DPI 缩放）。

## v3.0.9（2026-09-15）

- 修复「LLM 设置 → 一键配置」失效：一键配置后 LLM 不生效，而高级配置逐项填写正常。根因是一键配置把 API Key 存到共享端点（llm_endpoints）并通过 endpoint_id 关联，而校验函数只认调用方自身的 api_key。现改为同时识别共享端点，一键配置后立即生效。
- 修复安装后启动器弹窗无法最大化、高分屏下图标/文字小且模糊：启动器启用 DPI 感知（每显示器 v2），并按系统缩放系数放大窗口与 Logo 尺寸，同时放开窗口尺寸调整，支持最大化。
- 修复 worker 在 Windows 控制台打印 ✅/❌ 等 emoji 时报 UnicodeEncodeError（gbk 无法编码）：启动时把 stdout/stderr 统一重配为 UTF-8（errors=replace），剖析日志输出不再崩溃。

## v3.0.2（2026-09-10）

- 修复退出登录后后端仍持续向云端 /api/login 重登、反复触发邮箱验证码轰炸的问题：
  - 退出登录时新增 /api/logout，停止后台授权心跳线程并清空登录态/授权 token 缓存；
  - 两步登录重登拿不到 token 时自动停止心跳，避免每个周期反复 POST /api/login 重发验证码。

## v3.0.1（2026-09-10）

- 修复两步登录（邮箱验证码）第二步报「401 LoginVerifyRequest has no attribute password」：验证码校验通过后补传密码，正常完成登录并启动授权心跳。
- 修复重新安装/重启后残留进程占用端口、导致「发表评价 cline session 丢失（404）」：
  - 启动器启动前自动检测并结束占用 18080–18084 端口的残留进程；
  - 安装包安装前自动结束旧版全部进程（无需再手动关闭）。
- 论文生成 planning 阶段评分未达标时改为放行（best-effort），不再直接报「质量阈值未通过」失败。

## v3.0.0（2026-09-09）

- 启动器全新改版：从命令行黑框升级为图形化桌面启动中心（BENCHUP Desktop），双击弹出窗口并驻留系统托盘：
  - 消除控制台黑框：启动器及各后台服务不再弹出 CMD 窗口，日志统一落盘 %LOCALAPPDATA%\DataForge\logs\。
  - 状态可视化：实时展示「正在启动 / 运行正常 / 部分异常 / 已停止」，启动过程按 6 阶段进度条呈现，异常时可一键「尝试修复」。
  - 系统托盘：关闭窗口即最小化到托盘（不退出），双击托盘图标打开 BENCHUP，右键菜单支持打开 / 显示启动器 / 退出。
  - 云端状态：右上角实时显示授权服务器在线 / 离线。
  - 运行日志：可展开日志面板，按服务（启动器 / 后端 / 任务 / AI / 文档 / 沙箱）切换查看最近 200 行。
  - 快捷入口：重启服务、检查更新、购买套餐、联系客服；单实例防重复启动。
- 应用图标统一为 BENCHUP 品牌 logo（窗口标题栏 + 系统托盘）。
