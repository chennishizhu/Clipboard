# ClipVault

**English** | [中文](README.md)

A clipboard history manager for Windows 10+, built with C# + WPF + SQLite. Text and links you copy are recorded automatically, so you can bring the history up with a global hotkey, search it, and click an item to paste it again.

> Currently only **text** and **links** are recorded (anything starting with `http://` / `https://` is automatically classified as a link). Images and files are not recorded.

## Features

- **Automatic recording**: Watches the Windows clipboard and saves every copy to a local SQLite database; duplicates are removed automatically, and copies made by the app itself are not recorded again
- **Size limit**: Items over 1 MB and blank content are not recorded
- **Fast retrieval**: Keyword search, with filters by time, type (text / link) and favorites; each card shows a relative time (just now / x minutes ago / yesterday, etc.) and a preview of the first 120 characters
- **Favorites and pinning**: Mark important items as favorites or pin them so they survive routine cleanups
- **One-click reuse**: Click a card's text to copy it and close the window; click `⋯` to expand the full content and action buttons, delete a single item, or clear everything
- **Global hotkey**: `Ctrl+Shift+V` by default to show / hide the main window; can be changed or disabled in Settings
- **System tray**: The app lives in the tray — left-click toggles the main window; the right-click menu can open the window, switch the theme, open Settings, pause recording, or exit
- **Pausable recording**: Pause from the tray menu and nothing you copy is saved
- **Single instance**: Starting the app again does not spawn a second process (Mutex guard)
- **Local only**: All data stays on your machine — nothing is sent over the network

## Requirements

- Windows 10 or later (WPF is Windows-only)
- [.NET 10 SDK](https://dotnet.microsoft.com/download) (the project targets `net10.0-windows`)
- Visual Studio 2022 or JetBrains Rider (for IDE development)

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/chennishizhu/Clipboard.git
cd Clipboard

# 2. Restore NuGet packages
dotnet restore ClipVault/ClipVault.sln

# 3. Build and run
dotnet run --project ClipVault/ClipVault/ClipVault.csproj
```

You can also open `ClipVault/ClipVault.sln` in Visual Studio / Rider and press `F5` to debug.

The icon files `icon.ico` (app icon) and `tray.ico` (tray icon) are already included in `ClipVault/ClipVault/Resources/`, so the project builds out of the box. To use your own icons, just replace those two files — they may be the same file.

## Build & Publish

```bash
# Debug build
dotnet build ClipVault/ClipVault.sln --configuration Debug

# Release build
dotnet build ClipVault/ClipVault.sln --configuration Release

# Publish a self-contained Windows x64 executable
dotnet publish ClipVault/ClipVault/ClipVault.csproj -c Release -r win-x64
```

There is currently no test project in this repository.

## Shortcuts & Actions

| Action | Description |
|--------|-------------|
| `Ctrl+Shift+V` | Show / hide the main window globally (configurable in Settings) |
| `Esc` | Clear the search box / close the main window |
| Click a card's text | Copy the content and close the window |
| Click `⋯` on a card | Expand details and action buttons |
| Left-click the tray icon | Show / hide the main window |
| Right-click the tray icon | Open, theme, Settings, pause recording, exit |

## Settings

The Settings window lets you change:

| Setting | Default | Notes |
|---------|---------|-------|
| Global hotkey | `Ctrl+Shift+V` | Customizable key combination; can be disabled |
| Max records | 500 | The oldest records are cleaned up automatically once the limit is exceeded |
| Start with Windows | Off | Implemented via the registry key `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` |
| Database path | `%AppData%\ClipVault\clipvault.db` | Can be changed to a custom location |
| Theme | System | Light / Dark / System |
| Window position & size | 400 × 600 | Remembered automatically and restored on the next launch |

## Data Locations

Everything is stored locally under `%AppData%\ClipVault\`:

- Database: `%AppData%\ClipVault\clipvault.db` (SQLite, WAL mode)
- Settings: `%AppData%\ClipVault\settings.json`

Deleting the database file permanently clears your entire history.

## Project Structure

```
Clipboard/
├── README.md                  # Chinese documentation
├── README.en.md               # This file (English documentation)
├── CODEBUDDY.md               # Project guide for AI coding assistants
├── LICENSE                    # MIT License
└── ClipVault/
    ├── ClipVault.sln          # Solution
    ├── README.md              # Quick notes for this folder (Chinese)
    └── ClipVault/             # Main project
        ├── ClipVault.csproj
        ├── App.xaml(.cs)      # Entry point: single instance, service init, tray
        ├── Converters.cs
        ├── Models/            # ClipItem, AppSettings
        ├── Services/          # Clipboard listener, database, hotkey, settings
        ├── ViewModels/        # MVVM view models
        ├── Views/             # Main window, settings window, tray icon
        └── Resources/         # icon.ico, tray.ico
```

## Architecture

The app follows MVVM with clean layer separation. Four singleton services are created at startup in `App.xaml.cs`, disposed on exit, and exposed as `App.Database` / `App.Clipboard` / `App.Settings` / `App.Hotkey`:

| Service | Responsibility |
|---------|----------------|
| `ClipboardService` | Registers a Win32 clipboard format listener; classifies content as text or link; ignores the app's own copies; 1 MB size limit; supports pausing |
| `DatabaseService` | SQLite CRUD for clip items; filtering by keyword / time / type; deduplication; WAL mode |
| `HotkeyService` | Registers / unregisters the global Win32 hotkey; parses Ctrl / Alt / Shift / Win modifier strings |
| `SettingsService` | Reads / writes `settings.json`; manages the registry auto-start entry |

Data flow: `Windows Clipboard → ClipboardService → DatabaseService (SQLite) → MainViewModel → MainWindow`; `HotkeyService` and the tray icon toggle the main window's visibility.

## NuGet Dependencies

Versions below are the ones actually referenced in `ClipVault.csproj`:

| Package | Version | Purpose |
|---------|---------|---------|
| Hardcodet.NotifyIcon.Wpf | 2.0.1 | System tray icon |
| Microsoft.Data.Sqlite | 9.0.0 | SQLite database access |
| ModernWpfUI | 0.9.6 | Modern Windows UI theme |

## FAQ

**I copied something but it wasn't recorded. Why?**
Possibly because the content was over 1 MB, blank, recording was paused, or you copied an image / file (only text and links are supported for now).

**How do I clear my entire history?**
Use "Clear all" in the main window, or exit the app and delete `%AppData%\ClipVault\clipvault.db`.

**Does my data sync to another computer?**
No. Data is stored only in a local SQLite file. To migrate, copy `clipvault.db` manually to the same location on the new computer.

## License

[MIT License](LICENSE) © 2026 wenkuy chen
