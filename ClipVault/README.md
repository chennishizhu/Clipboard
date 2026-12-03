# ClipVault

Windows 10+ 剪贴板历史管理工具，C# + WPF + SQLite。

完整的项目介绍、功能说明和常见问题见仓库根目录的 [README.md](../README.md)，这里只保留本目录（解决方案目录）的编译速查。

## 编译要求

- Windows 10 或更高版本
- .NET 10 SDK（项目目标框架为 `net10.0-windows`）
- Visual Studio 2022 或 JetBrains Rider

## 快速开始

1. 用 Visual Studio / Rider 打开本目录的 `ClipVault.sln`，或在仓库根目录执行 `dotnet run --project ClipVault/ClipVault/ClipVault.csproj`
2. NuGet 包会自动还原
3. 按 `F5` 运行

## 图标文件

`icon.ico`（应用图标）和 `tray.ico`（托盘图标）已经放在 `ClipVault/Resources/` 里，无需手动准备；想更换时直接替换这两个文件即可，两者可以相同。

## 功能快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+Shift+V` | 全局唤出 / 隐藏主窗口（可在设置中修改） |
| `Esc` | 清空搜索框 / 关闭主窗口 |
| 单击卡片文字 | 复制内容并关闭窗口 |
| 单击 `⋯` | 展开详情和操作按钮 |

## 数据文件位置

- 数据库：`%AppData%\ClipVault\clipvault.db`
- 设置：`%AppData%\ClipVault\settings.json`

## NuGet 依赖

以下版本以 `ClipVault/ClipVault.csproj` 实际引用为准：

| 包 | 版本 |
|----|------|
| Hardcodet.NotifyIcon.Wpf | 2.0.1 |
| Microsoft.Data.Sqlite | 9.0.0 |
| ModernWpfUI | 0.9.6 |
