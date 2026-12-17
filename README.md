# Codex 登录切换器

Windows 桌面工具，支持切换多个 ChatGPT 账号与本地 API、同步模型列表、选择推理强度、备份及恢复配置。

**[下载 v1.1.0 多账号版 · Windows 预发布版](https://github.com/KXworldingithub/codexswitcher/releases/download/v1.1.0/CodexSwitcher.exe)**　｜　[下载签名正式版](https://github.com/KXworldingithub/codexswitcher/releases/latest/download/CodexSwitcher.exe)　｜　[更新记录](https://github.com/KXworldingithub/codexswitcher/releases)

v1.1.0 多账号版需要手动下载。切换器内的「检查更新」只接收带有更新签名的正式版。

![v1.1.0 多账号界面，图中均为示例账号](accounts.png)

## 添加和切换账号

1. 打开「ChatGPT 账号」，点击「登录 ChatGPT」或「添加账号」，在浏览器完成官方授权。添加另一个账号时，如果浏览器自动选中了先前的账号，可点击「用隐私窗口打开」。
2. 点击目标账号右侧的「切换」。如果 Codex 正在运行，保持切换器打开并完全退出 Codex。看到切换成功提示后再打开 Codex。
3. 点击账号旁的「…」设置备注。移除当前账号前，请先切换到其他账号或本地 API。

账号列表使用当前 Windows 用户的密钥在本机加密保存。

## 使用本地 API

![本地 API 配置，图中均为示例数据](switcher.png)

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
