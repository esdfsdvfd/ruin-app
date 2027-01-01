<div align="center">

# 𝙍 • RUIN

### PracticeDeck: a sleek WPF control panel with snowfall, smooth motion and two themes

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![WPF](https://img.shields.io/badge/UI-WPF-0078D4?style=for-the-badge)
![Windows](https://img.shields.io/badge/Windows-only-0E100C?style=for-the-badge&logo=windows&logoColor=white)
![Version](https://img.shields.io/badge/version-1.0.0-EAECE3?style=for-the-badge)

</div>

---

> [!NOTE]
> RUIN is an **interface project**. It saves keybinds and shows an armed or idle status, but it **does not send any keyboard or mouse input** to any program. It is not affiliated with Epic Games.

## ✨ Features

| | |
|---|---|
| ❄️ **Live snowfall** | 220 animated flakes drifting behind the interface |
| 🎬 **Smooth motion** | Loading cutscene, staggered entrances and blur-to-sharp headings |
| ⌨️ **Click-to-bind keys** | Click a box, press a key. `Esc` clears it |
| 🗂️ **Four profiles** | Drag Macro, Double Edit, Shotgun Pullout and Instant Build |
| 👻 **Ghost Mode** | `F10` fades the focused window to 15% opacity |
| 🎨 **Green theme** | One toggle recolors the whole app |
| 📐 **Custom startup size** | From 860 × 560 up to your full screen |
| 🎯 **Process detection** | **Start** unlocks only while `TestGame.exe` is running |
| 🔔 **Update checker** | Shows a popup when a newer version is published |

## 🚀 Quick start

You need Windows and the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```bash
git clone https://github.com/esdfsdvfd/ruin-app.git
cd ruin-app
dotnet run --project PracticeDeck.csproj
```

Building the app also builds **TestGame**, a tiny console stand-in. Launch it in a second terminal to enable **Start**:

```bash
dotnet run --project TestGame/TestGame.csproj
```

## 🕹️ Usage

1. Pick a profile from the sidebar.
2. Click a keybind box and press the key you want.
3. Hit **Save settings**.
4. Open `TestGame.exe`, then press **Start**.

Animations follow the Windows **Animation effects** setting.

## 💾 Where your settings live

Everything is stored in `%APPDATA%\PracticeDeck\`:

| File | Contents |
|---|---|
| `ruin_keys_v2.json` | Keybinds and delays |
| `theme.txt` | Selected theme |
| `window.txt` | Startup window size |

## 🔄 Publishing an update

The app reads `version.txt` from the `main` branch. Line 1 is the newest version and line 2 is the download page:

```text
1.1.0
https://github.com/esdfsdvfd/ruin-app/releases/latest
```

## 🧩 Project layout

```text
├── MainWindow.xaml       # Layout and styles
├── MainWindow.xaml.cs    # Profiles, keybinds, saving
├── Animations.cs         # Entrance animations
├── Splash.cs             # Loading cutscene
├── Theme.cs              # Green and default themes
├── WindowSize.cs         # Startup size and scaling
├── TargetWatcher.cs      # Process detection
├── UpdateChecker.cs      # Update popup
├── Restart.cs            # Restart button
├── Program.cs            # Entry point
└── TestGame/             # Stand-in target app
```
