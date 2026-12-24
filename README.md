# Parallel

[下载 Windows x64 安装包](https://github.com/sasa233333a/Parallel-Releases/releases/latest/download/Parallel-Setup-x64.exe) · [版本记录与校验文件](https://github.com/sasa233333a/Parallel-Releases/releases/latest)

下载 `Parallel-Setup-x64.exe`，按提示安装。无需 GitHub 账号或管理员权限。首次打开日历需要联网。系统需有 .NET Framework 4.8 和 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。

正在使用便携版时，请先退出旧程序。安装后从开始菜单打开 **Parallel**。同一 Windows 用户可继续使用原有登录状态和本地日程。

## 托盘计时

2.4 起，关闭窗口默认保留后台运行。单击系统托盘图标打开计时小窗，双击打开日历。小窗中可以开始、暂停、继续，点「结束并记录」后在日历里选择计划或填写事项。右键图标可以关闭后台运行、检查更新或选择「退出 Parallel」。

## 更新

- 安装时默认勾选自动更新。程序会在使用期间定期检查 GitHub，下载并校验新版。在托盘菜单选择「退出 Parallel」后完成安装，下次打开即可使用。
- 按 **Alt + 空格**，选择「检查更新」或切换「自动更新」。断网时可继续使用原版本。
- 自动更新会验证发布签名和文件摘要。安装包尚未使用 Windows 代码签名证书，首次运行可能显示未知发布者。可运行 `Get-FileHash .\Parallel-Setup-x64.exe -Algorithm SHA256`，与同一版本的 `SHA256SUMS.txt` 比对。

## 卸载

在 Windows 设置的「应用 → 已安装的应用」中卸载 Parallel。卸载会保留本机登录状态、离线缓存和日程。共用电脑上请先完成同步并退出账户。

此仓库仅用于分发 Windows 安装包和更新校验文件。

