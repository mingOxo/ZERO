# ZERO 0.1 测试版（Windows 语音版）

**ZERO 0.1 Beta / Windows Voice Edition**

ZERO 是一个运行在 Windows 电脑上的桌面 AI 助手：可以语音或文字对话、调用云端大模型，并直接操作你的电脑（打开软件/文件/网站、点击界面、输入文字、创建 Word 文档等）。

> ⚠️ **0.1 测试版说明**：这是早期测试版本，功能、界面和配置项都可能在后续版本中调整，可能存在不稳定或未覆盖到的问题，欢迎反馈。
>
> **支持语音唤醒、语音对话和语音指令**，使用内置的本地语音识别引擎离线识别。中文播报使用 Windows 系统语音。
>
> **This is ZERO 0.1 Beta.** Voice wake-up, voice chat and spoken commands are supported, using the bundled offline speech recognition engine. Spoken replies use the built-in Windows SAPI voices in Chinese and English.

> ⚠️ **免责声明 / Disclaimer**
>
> 本软件为免费测试软件，按“现状”提供，不作任何保证。使用本软件即表示你理解并自行承担全部风险：因使用或无法使用本软件造成的任何直接或间接损失，包括但不限于电脑死机或崩溃、系统或软件损坏、文件或数据丢失、账号异常、误操作后果，以及 API 调用产生的 Token、额度或费用消耗等，均由使用者自行承担，作者不承担任何责任。请在使用前备份重要数据，并自行留意 API 平台的用量和费用。
>
> This software is provided “as is”, without warranty of any kind. You use it entirely at your own risk. The author is not liable for any direct or indirect loss or damage arising from the use of or inability to use this software, including but not limited to system crashes, OS/software damage, data or file loss, account issues, unintended actions, or API token/credit/usage charges. Please back up important data and monitor your API usage and costs.

## 下载 / Download

前往 **[Releases](https://github.com/mingOxo/ZERO/releases/tag/v0.1-beta)** 下载 `ZERO-0.1-Beta-win-x64.zip`（约 1.52 GB，请同时解压 `engine` 文件夹）。

Download the latest `ZERO-0.1-Beta-win-x64.zip` (about 1.52 GB) from the **[Releases](https://github.com/mingOxo/ZERO/releases/tag/v0.1-beta)** page.

## 快速开始 / Quick Start

1. 把压缩包解压到任意文件夹（例如 `D:\ZERO`）。程序是绿色版，无需安装 .NET 运行时；请确保同时解压 `engine` 文件夹。
2. 双击 **`安装.bat`**：在桌面创建 ZERO 快捷方式（也可以直接双击 `Zero.exe`）。
3. 双击 `Zero.exe` 启动，首次启动加载本地语音识别模型约需 20 秒，请稍等片刻；程序常驻系统托盘（右下角 Z 图标）。
4. 唤醒方式：对着麦克风说 **“zero”**，或按 **`Ctrl+Alt+Z`**、双击托盘图标。
5. 唤醒后直接说出指令，例如“打开 Steam”“打开京东搜索机械键盘”。回答会显示在屏幕左上角，并由系统语音朗读出来。
6. 也可以右键托盘图标 →「控制中心 / 设置」，在顶部文字输入框里输入指令，按回车发送。

## 接入 AI 大模型 / Connect an AI Model

不上传、不内置任何 API Key。首次使用请在「控制中心 → AI 大脑 / API 接入」里配置你自己的 Key：

- 默认是 **离线模式**：只使用本机固定指令和简单对话，不消耗额度。
- 选择 **API 模式**，在上面选服务商（DeepSeek、豆包/火山方舟、通义千问、Kimi、智谱 GLM、硅基流动等），下面选具体模型版本，填入对应平台的 API Key，点「保存并应用 API 设置」即可，立即生效。
- 复杂对话、写作文/文档、多步骤电脑操作都依赖 API 模式。

## 中英文切换 / Chinese–English Switch

控制中心右上角点击 **English / 中文** 即可一键切换：

- 面板界面切换为英文 / 中文；
- AI 改用英文 / 中文回答；
- 语音播报同步切换：中文模式用系统中文音色，英文模式用系统英文音色（Windows 自带的 SAPI 语音，离线可用）；
- 语音识别语言同步切换：中文模式识别中文，英文模式识别英文。

## 能做什么 / Features

- 语音唤醒与语音对话（本地离线识别，无需额外安装语音软件）
- 对话问答、大模型深度思考（取决于所选模型）
- 打开软件、文件、文件夹、网站，Steam 游戏启动
- 查看窗口控件、点击按钮、输入文字、页面搜索
- 创建 Word 文档并写入完整文章，支持字数、字号、字符间距（字距加宽）、行距、首行缩进
- 音量调节、一键静音、语速调节、麦克风与扬声器切换
- 系统托盘常驻

## 系统要求 / Requirements

- Windows 10 / 11 x64
- 解压后约 1.9 GB，建议预留 2.2 GB 磁盘空间
- 语音唤醒和语音指令需要可用的麦克风；播报需要扬声器/耳机
- 如需英文语音，Windows 需装有英文语音包（大多数系统自带 Microsoft David / Zira；中文语音同理）
- 使用 API 模式需要能访问对应大模型平台的网络

## 文件说明 / Files

| 文件 | 说明 |
|---|---|
| `Zero.exe` | 主程序（0.1 测试版，自包含运行时，无需另装 .NET） |
| `config.json` | 配置文件（API Key、语言、音量、模型等，均保存在本机） |
| `engine\` | 本地离线语音识别引擎与模型（约 1.7 GB，请勿删除） |
| `安装.bat` | 创建桌面和开始菜单快捷方式 |
| `卸载.bat` | 删除快捷方式（不删除程序与本机配置） |
| `使用教程.md` | **详细步骤式使用教程（新手先看这个）** |
| `README.md` | 本说明 |
| `THIRD-PARTY-NOTICES.txt` | 第三方组件版权与许可说明 |
| `licenses/` | 第三方组件完整许可证文本 |

## 版权与使用说明 / Copyright

**ZERO 0.1 测试版为免费体验的测试软件，未附带开源许可证，默认保留所有权利（All rights reserved）。** 当前仅提供编译好的安装包下载，暂未公开主程序源代码。你可以下载并体验本安装包；未经作者书面许可，请勿将本安装包修改、打包后重新发布，也请勿用于商业销售。如果后续版本附带了 `LICENSE` 文件，则以该许可证为准。

**No open-source license is attached to this beta release; all rights are reserved by default.** You may download and try this package. Redistribution of modified copies or commercial resale requires permission from the author.

### 第三方组件声明 / Third-party notices

本发布包使用了以下第三方组件，其版权归各自作者所有，并遵循各自的许可证；本程序的“保留所有权利”声明不改变这些第三方组件的原有许可：

- .NET 8 运行时 / WindowsDesktop Runtime / System.Speech 8.0（MIT License，Copyright © .NET Foundation and Contributors）
- NAudio 2.2.1（MIT License，Copyright © Mark Heath）
- 本地语音识别引擎及其中附带的第三方 Python 组件与模型（引擎许可：MIT License，Copyright © 2026 Haujet Zhao；其余组件许可见 `THIRD-PARTY-NOTICES.txt` 与 `licenses/`）

完整的许可证文本与声明见发布包内的 `THIRD-PARTY-NOTICES.txt` 和 `licenses/` 文件夹。ZERO 主程序的界面、控制逻辑与功能代码为独立开发；ZERO 与上述第三方组件的作者无隶属、赞助或背书关系。

## 隐私 / Privacy

- 语音唤醒与语音识别在本机由内置的离线引擎完成，录音不会上传到任何语音服务；使用 API 模式时，识别出的文字会发送给你在设置中配置的大模型服务。
- API Key 只保存在本机 `config.json`，不会发往除你选择的大模型接口以外的任何地方。
- 本发布包不包含任何个人音色样本或开发者本机的 API Key。
