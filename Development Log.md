============================================================
  OpenVS v1.107.0 — 开发日志
  最后更新：2026-08-11（会话 1）
============================================================

[会话 1 — 2026-08-08/11]
  基于 VS Code 1.107 源码构建定制编辑器 OpenVS：
  环境搭建、依赖修复、移除 AI、Logo 定制、重命名、
  组件阉割、Vim 模式集成

  1) 环境准备：
     - VS 2022 Build Tools 安装到 A:\BuildTools（含 Spectre 缓解库
       Microsoft.VisualStudio.Component.VC.14.44.17.14.x86.x64.Spectre）。
     - 本地 Node 22.20.0 解压到 A:\node22（源码要求 Node >= 22.20）。
     - 辅助脚本：A:\start-watch.ps1（后台编译）、
       A:\launch-vscode.ps1（等待编译产物后启动，防止重复 watch 互相清理）。

  2) 依赖安装（网络踩坑修复）：
     - npm 走 npmmirror 镜像 + ELECTRON_MIRROR + FlClash 代理；
     - @parcel/watcher（git 依赖）手动用 Node 22 编译；
     - @vscode/ripgrep（GitHub API 403）改为直接下载 release 资产并放入缓存；
     - @vscode/sqlite3 的 sqlite-autoconf tarball 损坏，从 sqlite.org 重新下载；
     - 多个镜像源缺失类型声明的包（@microsoft/1ds-core-js、
       @microsoft/applicationinsights-core-js、@xterm/headless、
       @azure/storage-blob）从官方 registry 重新拉取；
     - 原生模块统一按 Node 22 + Electron 39 目标重建。

  3) 移除 AI/Copilot 部分：
     - chatEntitlementService.ts 强制 chatSetupHidden = true，
       隐藏活动栏 Chat 图标、编辑器水印、欢迎页 AI 卡片、SCM AI 按钮；
     - extensions/mermaid-chat-features 源码移出仓库
       （备份至 A:\removed-mermaid-chat-features），并清理构建配置引用。

  4) Logo 定制（Impulse Command Block）：
     - 源文件实为 GIF（40 帧动画），用 Pillow 取第一帧生成多尺寸真 ICO；
     - 替换 resources/win32/code.ico（exe 图标，重新生成 .build\electron，
       像素比对 diff=0）；
     - 替换 code_150x150.png / code_70x70.png（窗口图标）；
     - 标题栏左上角图标 code-icon.svg：86KB 内嵌 SVG 导致渲染器崩溃、
       外部引用 PNG 被 Chromium 禁止（空白），最终用 12KB 自包含 SVG
       （内嵌 64x64 PNG data URI）；
     - 图标显示大小定为 24px（titlebarpart.css background-size）。

  5) 重命名为 OpenVS：
     - product.json 的 nameShort / nameLong = "OpenVS"，
       applicationName / dataFolderName / win32AppUserModelId / urlProtocol
       等同步更新；
     - 重新生成 .build\electron，可执行文件变为 OpenVS.exe；
     - 用户数据目录切换为 ~/.openvs-dev（全新配置）。

  6) 非必要组件阉割（移除 18 个内置扩展，移至 A:\removed-extensions\）：
     - 测试/自托管：vscode-api-tests、vscode-colorize-tests、
       vscode-colorize-perf-tests、vscode-test-resolver；
     - 构建工具任务：grunt、gulp、jake；
     - 调试辅助：debug-auto-launch、debug-server-ready；
     - 小众功能：tunnel-forwarding、simple-browser、markdown-math、
       terminal-suggest、ipynb、notebook-renderers；
     - 账号/GitHub（约 350MB）：microsoft-authentication、
       github-authentication、github；
     - 同步清理 dirs.js / gulpfile.extensions.mjs / lib/extensions.ts /
       filters.ts / eslint.config.js，并修复扩展目录失效 junction。

  7) Vim 模式集成：
     - 安装 VSCodeVim v1.32.4（CLI 安装，登记到 extensions.json）；
     - 默认启动正常模式：settings.json 设置 "vim.disableExtension": true；
     - 点击窗口左上角 logo 切换 Vim 模式：titlebarPart.ts 为 appIcon
       增加 click -> executeCommand('toggleVim')，并根据 vim.active
       上下文弹出“已开启/已关闭”通知；
     - titlebarpart.css 增加 cursor: pointer。

  修改的文件（主要）：
     product.json
     src/vs/workbench/browser/parts/titlebar/titlebarPart.ts
     src/vs/workbench/browser/parts/titlebar/media/titlebarpart.css
     src/vs/workbench/browser/media/code-icon.svg
     src/vs/workbench/services/chat/common/chatEntitlementService.ts
     resources/win32/code.ico / code_150x150.png / code_70x70.png
     build/npm/dirs.js / build/gulpfile.extensions.mjs
     build/lib/extensions.ts / build/filters.ts / eslint.config.js
     ~/.openvs-dev/User/settings.json

  新增文件：
     Development Log.md

  验证结果：
     [OK]   客户端与扩展编译 0 错误。
     [OK]   应用稳定启动，窗口标题 "Welcome - OpenVS Dev"。
     [OK]   左上角 logo 显示正确（像素验证），exe/窗口图标一致。
     [OK]   Vim 模式真实点击测试：默认按 "j" 插入字符（关闭）；
            点击 logo 后按 "j" 不插入（开启），并有模式通知。
     [OK]   内置扩展由 95 个精简至 77 个，AI 界面不再显示。
