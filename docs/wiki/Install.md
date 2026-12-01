# Install

## Download

Take `CubenorixLauncher-Setup-2.0.0.exe` from [Releases](https://github.com/mc7cubesru-ship-it/CubenorixLauncher/releases/latest).

## Which build

| Your Windows | Build in the installer |
|---|---|
| 64-bit Windows 10/11 | x64 |
| 32-bit Windows 10/11 | ia32 (x86) |

One installer contains both. It picks the right one automatically; on a 64-bit system you can force the 32-bit build with `/force32` if a driver or overlay requires it.

## Setup

1. Run the installer. SmartScreen may warn вЂ” the build is not code-signed. Use **More info в†’ Run anyway** if you trust the source.
2. Choose the interface language on the first page. English is the default; 52 locales are offered and the choice is written for the launcher.
3. Choose the install folder, then install.

The launcher starts in the language chosen in the installer. It can be changed later in the header dropdown (65 Minecraft locales) or in **Settings в†’ Interface**.

## Portable use

The installed folder is self-contained. Copy it anywhere and run `Cubenorix Launcher.exe`; instances live in `%APPDATA%\cubenorix\instances` unless you change the game folder in Settings.

## Where data is stored

| Path | Contents |
|---|---|
| `%APPDATA%\cubenorix\profile.enc` | account profile, encrypted with Windows DPAPI |
| `%APPDATA%\cubenorix\instances` | builds: mods, worlds, resource packs |
| `%APPDATA%\cubenorix\installer-lang.json` | language chosen during setup |
| `%APPDATA%\cubenorix\renderer-debug.log` | launcher log |

## Uninstall

Use **Apps & features** or the uninstaller in the install folder. Instances and profiles in `%APPDATA%\cubenorix` are kept вЂ” delete the folder to remove them.
