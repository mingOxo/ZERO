# ZERO 0.1 测试版（无语音输入 · Windows 文本版）

**ZERO 0.1 Beta / Text Edition**

ZERO 是一个运行在 Windows 电脑上的桌面 AI 助手：可以对话、调用云端大模型，并直接操作你的电脑（打开软件/文件/网站、点击界面、输入文字、创建 Word 文档等）。

> ⚠️ **0.1 测试版说明**：这是早期测试版本，功能、界面和配置项都可能在后续版本中调整，可能存在不稳定或未覆盖到的问题，欢迎反馈。
>
> **这个发布版本不包含语音输入**（没有麦克风录音、唤醒词、听写功能，也不含语音识别引擎）。所有指令通过控制中心里的文字输入框下达；ZERO 仍然可以语音播报回答，并支持中文 / English 双语切换。
>
> **This is ZERO 0.1 Beta.** This release does NOT include voice input (no microphone capture, wake word, dictation, or speech recognition engine). Type commands in the Control Center text box. Spoken replies are supported in Chinese and English.

## 下载 / Download

前往 **[Releases](https://github.com/mingOxo/ZERO/releases/latest)** 下载 `ZERO-0.1-Beta-win-x64.zip`（约 69.5 MB）。

Download the latest `ZERO-0.1-Beta-win-x64.zip` from the **[Releases](https://github.com/mingOxo/ZERO/releases/latest)** page.

## 快速开始 / Quick Start

1. 把压缩包解压到任意文件夹（例如 `D:\Zero`）。程序是绿色版，无需安装 .NET 运行时。
2. 双击 **`安装.bat`**：在桌面创建 ZERO 快捷方式（也可以直接双击 `Zero.exe`）。
3. 双击 `Zero.exe` 启动，程序常驻系统托盘（右下角 Z 图标）。
4. 按 **`Ctrl+Alt+Z`**、双击托盘图标，或右键托盘图标 →「输入指令 / 控制中心」，打开控制中心。
5. 在控制中心顶部「对 ZERO 说（文字输入）」输入框里输入指令，按回车发送。回答会显示在屏幕左上角的文字面板上，并由系统语音朗读出来。

## 接入 AI 大模型 / Connect an AI Model

不上传、不内置任何 API Key。首次使用请在「控制中心 → AI 大脑 / API 接入」里配置你自己的 Key：

- 默认是 **离线模式**：只使用本机固定指令和简单对话，不消耗额度。
- 选择 **API 模式**，在上面选服务商（DeepSeek、豆包/火山方舟、通义千问、Kimi、智谱 GLM、硅基流动等），下面选具体模型版本，填入对应平台的 API Key，点「保存并应用 API 设置」即可，立即生效。
- 复杂对话、写作文/文档、多步骤电脑操作都依赖 API 模式。

## 中英文切换 / Chinese–English Switch

控制中心右上角点击 **English / 中文** 即可一键切换：

- 面板界面切换为英文 / 中文；
- AI 改用英文 / 中文回答；
- 语音播报同步切换：中文模式用系统中文音色，英文模式用系统英文音色（Windows 自带的 SAPI 语音，离线可用）。

## 能做什么 / Features

- 对话问答、大模型深度思考（取决于所选模型）
- 打开软件、文件、文件夹、网站，Steam 游戏启动
- 查看窗口控件、点击按钮、输入文字、页面搜索
- 创建 Word 文档并写入完整文章，支持字数、字号、字符间距（字距加宽）、行距、首行缩进
- 音量调节、一键静音、语速调节、麦克风无关的扬声器切换
- 系统托盘常驻

## 系统要求 / Requirements

- Windows 10 / 11 x64
- 如需英文语音，Windows 需装有英文语音包（大多数系统自带 Microsoft David / Zira；中文语音同理）
- 使用 API 模式需要能访问对应大模型平台的网络

## 文件说明 / Files

| 文件 | 说明 |
|---|---|
| `Zero.exe` | 主程序（0.1 测试版，自包含运行时，无需另装 .NET） |
| `config.json` | 配置文件（API Key、语言、音量、模型等，均保存在本机） |
| `安装.bat` | 创建桌面和开始菜单快捷方式 |
| `卸载.bat` | 删除快捷方式（不删除程序与本机配置） |
| `使用教程.md` | **详细图文步骤式使用教程（新手先看这个）** |
| `README.md` | 本说明 |
| `THIRD-PARTY-NOTICES.txt` | 第三方组件版权与许可说明 |
| `licenses/` | 第三方组件完整许可证文本 |

## 版权与使用说明 / Copyright

**ZERO 0.1 测试版为免费体验的测试软件，未附带开源许可证，默认保留所有权利（All rights reserved）。** 当前仅提供编译好的安装包下载，暂未公开源代码。你可以下载并体验本安装包；未经作者书面许可，请勿将本安装包修改、打包后重新发布，也请勿用于商业销售。如果后续版本附带了 `LICENSE` 文件，则以该许可证为准。

**No open-source license is attached to this beta release; all rights are reserved by default.** You may download and try this package. Redistribution of modified copies or commercial resale requires permission from the author.

### 第三方组件声明 / Third-party notices

本程序使用了 .NET 运行时（MIT License，Copyright © .NET Foundation and Contributors）、NAudio（MIT License，Copyright © Mark Heath）等开源组件；这些组件的版权归各自作者所有，并遵循各自的许可证。本程序的“保留所有权利”声明不改变上述第三方组件的原有许可。完整的许可证文本与声明见发布包内的 `THIRD-PARTY-NOTICES.txt` 和 `licenses/` 文件夹。

ZERO 是独立开发的第三方桌面助手，与任何其他软件厂商无关联，也未获得其赞助或认可。

本发布包不包含任何从其他桌面助手项目复制的源代码、模型或可执行文件；所有功能为独立实现。

**独立实现声明 / Independent implementation：** ZERO 0.1 测试版由本仓库独立开发，发布包内不包含任何其他桌面助手或语音识别项目的源代码、模型文件或可执行文件；与任何第三方软件厂商均无关联，也未获得其赞助、授权或认可。

## 隐私 / Privacy

- 本版本不上传任何麦克风或语音数据（因为根本没有语音输入功能）。
- API Key 只保存在本机 `config.json`，不会发往除你选择的大模型接口以外的任何地方。
- 本发布包不包含任何个人音色样本、识别模型或开发者本机的 API Key。
