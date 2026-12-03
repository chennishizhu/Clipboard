# ClipVault

[English](README.en.md) | **中文**

Windows 10+ 剪贴板历史管理工具，用 C# + WPF + SQLite 开发。复制过的文本和链接会被自动记录下来，随时用全局快捷键唤出、搜索、点一下就能重新粘贴使用。

> 目前只记录**文本**和**链接**（以 `http://` / `https://` 开头的内容会被自动识别为链接），不记录图片和文件。

## 功能

- **自动记录**：监听 Windows 剪贴板变化，复制即存入本地 SQLite 数据库；重复内容自动去重，程序自己复制的内容不会被重复记录
- **大小限制**：单条内容超过 1 MB 不记录，空白内容不记录
- **快速找回**：关键词搜索，按时间、类型（文本 / 链接）、收藏筛选；列表卡片显示相对时间（刚刚 / x 分钟前 / 昨天等）和前 120 字预览
- **收藏与置顶**：重要的内容可以收藏、置顶，不会被普通清理带走
- **一键复用**：单击卡片文字即复制内容并关闭窗口；点 `⋯` 展开全文和操作按钮，可删除单条，也可全部清除
- **全局快捷键**：默认 `Ctrl+Shift+V` 唤出 / 隐藏主窗口，可在设置中修改，也可关闭
- **系统托盘**：程序常驻托盘，左键单击切换主窗口，右键菜单可打开主窗口、切换主题、打开设置、暂停记录或退出
- **可暂停记录**：托盘菜单里暂停后，复制的内容不再入库
- **单实例运行**：重复启动不会开出多个进程（Mutex 互斥）
- **本地存储**：所有数据只存在本机，不联网、不上传

## 环境要求

- Windows 10 或更高版本（WPF 仅支持 Windows）
- [.NET 10 SDK](https://dotnet.microsoft.com/download)（项目目标框架为 `net10.0-windows`）
- Visual Studio 2022 或 JetBrains Rider（用 IDE 开发时）

## 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/chennishizhu/Clipboard.git
cd Clipboard

# 2. 还原 NuGet 包
dotnet restore ClipVault/ClipVault.sln

# 3. 编译并运行
dotnet run --project ClipVault/ClipVault/ClipVault.csproj
```

也可以直接用 Visual Studio / Rider 打开 `ClipVault/ClipVault.sln`，按 `F5` 调试运行。

图标文件 `icon.ico`（应用图标）和 `tray.ico`（托盘图标）已经放在 `ClipVault/ClipVault/Resources/` 里，开箱即可编译；想换图标时直接替换这两个文件即可，两者可以相同。

## 编译与发布

```bash
# Debug 编译
dotnet build ClipVault/ClipVault.sln --configuration Debug

# Release 编译
dotnet build ClipVault/ClipVault.sln --configuration Release

# 发布为自包含的 Windows x64 程序
dotnet publish ClipVault/ClipVault/ClipVault.csproj -c Release -r win-x64
```

本仓库目前没有测试项目。

## 快捷键与操作

| 操作 | 说明 |
|------|------|
| `Ctrl+Shift+V` | 全局唤出 / 隐藏主窗口（可在设置中修改） |
| `Esc` | 清空搜索框 / 关闭主窗口 |
| 单击卡片文字 | 复制内容并关闭窗口 |
| 单击卡片上的 `⋯` | 展开详情和操作按钮 |
| 托盘图标左键 | 显示 / 隐藏主窗口 |
| 托盘图标右键 | 打开、主题、设置、暂停记录、退出 |

## 设置项

在设置窗口中可以修改：

| 设置 | 默认值 | 说明 |
|------|--------|------|
| 全局快捷键 | `Ctrl+Shift+V` | 可自定义组合键，也可关闭 |
| 最大记录数 | 500 | 超出后自动清理最旧的记录 |
| 开机自启 | 关 | 通过注册表 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 实现 |
| 数据库路径 | `%AppData%\ClipVault\clipvault.db` | 可改为自定义位置 |
| 主题 | 跟随系统（System） | 可选 Light / Dark / System |
| 窗口位置与大小 | 400 × 600 | 自动记忆，下次启动恢复 |

## 数据文件位置

所有数据都在本机 `%AppData%\ClipVault\` 目录下：

- 数据库：`%AppData%\ClipVault\clipvault.db`（SQLite，WAL 模式）
- 设置：`%AppData%\ClipVault\settings.json`

删除数据库文件即可彻底清空全部历史记录。

## 项目结构

```
Clipboard/
├── README.md                  # 本文件（中文说明）
├── README.en.md               # English documentation
├── CODEBUDDY.md               # 给 AI 编程助手的项目指南
├── LICENSE                    # MIT 许可证
└── ClipVault/
    ├── ClipVault.sln          # 解决方案
    ├── README.md              # 子目录简要说明
    └── ClipVault/             # 主项目
        ├── ClipVault.csproj
        ├── App.xaml(.cs)      # 入口：单实例、服务初始化、托盘
        ├── Converters.cs
        ├── Models/            # ClipItem、AppSettings
        ├── Services/          # 剪贴板监听、数据库、快捷键、设置
        ├── ViewModels/        # MVVM 视图模型
        ├── Views/             # 主窗口、设置窗口、托盘图标
        └── Resources/         # icon.ico、tray.ico
```

## 架构简述

项目采用 MVVM 分层，四个单例服务在 `App.xaml.cs` 启动时创建、退出时释放，通过 `App.Database` / `App.Clipboard` / `App.Settings` / `App.Hotkey` 访问：

| 服务 | 职责 |
|------|------|
| `ClipboardService` | 注册 Win32 剪贴板格式监听器；区分文本 / 链接；忽略程序自身的复制；1 MB 上限；支持暂停 |
| `DatabaseService` | SQLite 增删改查；按关键词 / 时间 / 类型筛选；去重；WAL 模式 |
| `HotkeyService` | 注册 / 注销 Win32 全局热键；解析 Ctrl / Alt / Shift / Win 组合 |
| `SettingsService` | 读写 `settings.json`；管理注册表开机自启 |

数据流：`Windows 剪贴板 → ClipboardService → DatabaseService (SQLite) → MainViewModel → MainWindow`；`HotkeyService` 和托盘图标负责切换主窗口可见性。

## NuGet 依赖

以下版本以 `ClipVault.csproj` 实际引用为准：

| 包 | 版本 | 用途 |
|----|------|------|
| Hardcodet.NotifyIcon.Wpf | 2.0.1 | 系统托盘图标 |
| Microsoft.Data.Sqlite | 9.0.0 | SQLite 数据库访问 |
| ModernWpfUI | 0.9.6 | 现代 Windows UI 主题 |

## 常见问题

**复制了内容却没有被记录？**
可能是：内容超过 1 MB、是空白文本、记录正处于暂停状态，或者复制的是图片 / 文件（目前只支持文本和链接）。

**怎么彻底清空历史？**
在主窗口使用「全部清除」，或退出程序后删除 `%AppData%\ClipVault\clipvault.db`。

**换电脑后数据能同步吗？**
不能。数据只存本地 SQLite 文件；需要迁移时，手动拷贝 `clipvault.db` 到新电脑相同位置即可。

## 许可证

[MIT License](LICENSE) © 2026 wenkuy chen
