# Codex 登录切换器

Windows 桌面工具，用于在 ChatGPT 账号和本地 API 之间切换 Codex 登录方式，支持同步服务器模型列表、选择推理强度、备份及恢复配置。

**[下载 Windows 最新版 · CodexSwitcher.exe](https://github.com/KXworldingithub/codexswitcher/releases/latest/download/CodexSwitcher.exe)**　｜　[更新记录](https://github.com/KXworldingithub/codexswitcher/releases)

![Codex 登录切换器主界面，使用示例 API 地址和模型数据](switcher.png)

## 开始使用

1. 将 `CodexSwitcher.exe` 保存到桌面或其他可写文件夹，双击运行。请在 Windows 上安装 Microsoft Edge 或 Google Chrome。
2. 切换登录方式前，请先完全退出 Codex。在切换器中选择 ChatGPT 账号或本地 API。
3. 使用本地 API 时，填写服务地址和密钥。可以从「服务器模型」选择对话模型，在「推理强度与模式」中查看可选项。点击「验证并应用到 Codex」会发送一次简短的模型请求，可能产生费用。
4. 重新打开 Codex，让新的登录配置生效。

深青色卡片标出正在使用的登录方式。「当前状态」显示已生效的配置。窗口较窄时，当前状态、配置备份、操作记录和生图入口会移到表单下方。

## 软件更新

从 v1.0.8 起，登录切换器在启动时及运行期间每 6 小时检查 GitHub 正式版。发现新版本会弹窗显示版本号、更新内容和文件大小。点击「立即更新」即可下载并重启切换器。也可以选择「稍后提醒」或「跳过此版本」。

点击右上角「检查更新」可随时手动检查，包括之前跳过的版本。已是最新版时，点击「预览更新弹窗」即可查看示例。

使用 v1.0.7 及更早版本的用户，请先手动下载一次最新版。普通用户只需下载 `CodexSwitcher.exe`。发行版中的 `.sig` 文件由切换器自动读取，用于验证更新程序的版本及签名。

## 本地数据

程序设置和配置备份保存在 Windows 当前用户的 `%LOCALAPPDATA%\CodexSwitcher` 目录。更新检查通过 HTTPS 访问本仓库的公开发行版，使用时无需登录 GitHub。遇到下载失败，可以稍后重试或通过页面顶部的链接手动下载。
