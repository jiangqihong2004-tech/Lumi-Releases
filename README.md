# 屿光 LUMI

在一台电脑上整理文件、知识库、影音和备忘录。屿光默认离线工作，不需要注册账号，也不要求云盘同步。

**Windows x64 · 5.0.1 Beta**　[查看预发布版本](https://github.com/jiangqihong2004-tech/Lumi-Releases/releases)　·　[问题反馈](https://github.com/jiangqihong2004-tech/Lumi-Releases/issues/new/choose)　·　[隐私说明](PRIVACY.md)

![浅色海岸主题下的个人首页，展示虚构样本](screenshots/home.png)

## 从一份资料开始

1. 在「我的文件」中导入副本，或仅为原件建立外部引用。文件属性会显示实际存储位置。移除外部引用不会删除原件。
2. 给文件加上标签，按 Ctrl K 搜索。想查正文时在文件属性中建立索引，也可将支持的文档导入知识库。
3. 在「搜索助手」里输入“找会议纪要”，接着问“只看收藏”。本地资料助手按获准的名称、类别和标签等信息查找资料。选择「问说明书」可查看离线操作帮助。
4. 在「影音库」整理本地视频、音乐和手动收藏的网址。只有点击网址时才会交给系统浏览器。
5. 用普通备忘录记录重要日期。敏感条目请存入独立保险箱，普通文件和普通备忘录不在保险箱的加密范围内。

![深色主题下的本地资料查询，使用虚构文档](screenshots/assistant.png)

## 下载安装

面向 Windows 10 或 11 的 x64 设备，需要系统提供 .NET Framework 和 Microsoft Edge WebView2 运行时。安装包包含应用所需的 Python 和网页资源，使用者无需安装开发工具、Node.js 或数据库。

1. 打开上方预发布版本页面，查找 `v5.0.1-beta.1`，选择 `Lumi-5.0.1-Beta-Windows-x64-Setup.exe` 及对应校验文件。若尚未列出安装包，请等待正式开放试用。GitHub 自动生成的 Source code 压缩包只含本公开仓库资料，无法安装软件。
2. 在下载目录打开 PowerShell，运行以下命令，将结果与发布页中的 SHA-256 逐位比对。

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath .\Lumi-5.0.1-Beta-Windows-x64-Setup.exe
   ```

3. 本次 Beta 未使用代码签名证书。哈希可核对文件内容，不能代替发布者签名。若来源不明、校验不符或系统报告风险，请暂停安装并反馈，保持安全防护开启。
4. 启动安装程序，确认后从开始菜单或桌面打开「屿光 LUMI」，首次选择昵称、外观、存储位置和配额。请先用非敏感副本测试导入、查找和恢复。

程序位于 `%LOCALAPPDATA%\Programs\Lumi\app`，初始个人空间位于 `%LOCALAPPDATA%\LumiBeta\屿光`。如未检测到 WebView2，请先从[微软官方渠道](https://developer.microsoft.com/microsoft-edge/webview2/)准备 x64 Evergreen 运行时。安装程序不会自动下载组件。

## 保留资料与升级

- 程序安装在 `%LOCALAPPDATA%\Programs\Lumi`，Beta 配置保存在 `%LOCALAPPDATA%\LumiBeta`。用「个人设置 → 数据与备份」查看资料实际位置并制作手动加密备份，建议放在另一块磁盘。外部引用的原件需要单独备份。
- 换机、重装或升级前，请在独立目录试一次恢复并妥善保管密码。自动备份依赖当前 Windows 用户，跨设备请用手动备份。保险箱主密码、应用锁密码和手动备份密码分别管理。
- 等待写入完成并退出屿光，再从 Windows「设置 → 应用」卸载。默认保留个人资料。重新安装后请核对资料目录，找不到原盘时先接回设备。切勿用空目录覆盖原资料。
- 屿光不会自动联网检查更新。请自行访问本仓库查看新版。

## 获取帮助

- [Bug 问题反馈与功能建议](https://github.com/jiangqihong2004-tech/Lumi-Releases/issues/new/choose)为公开内容，可能需要登录 GitHub。请仅提交可公开的描述和已脱敏截图。
- QQ 邮箱为 [3280884346@qq.com](mailto:3280884346@qq.com)。请勿发送密码、密钥、真实数据库、备份或私人文件。
- 查看[版本记录及已知问题](CHANGELOG.md)、[试用条件](TERMS.md)与[第三方组件说明](THIRD_PARTY.md)。

本仓库用于产品说明、版本分发与反馈。屿光项目源码未在此公开。
