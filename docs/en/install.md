# Installing, updating and removing

[Back to the description](../../README.en.md) &nbsp;&nbsp; [Русский](../install.md)

## What you need

- Windows 10 (21H2 and later) or Windows 11, 64-bit. The island has been tested on Windows 11, but not yet on a real computer with Windows 10.
- About 165 MB to download. Speech recognition is already inside, which is why the file is this big.
- Speech recognition takes about 300 MB of memory. With the shortcut it is freed after three quiet minutes. When you call the assistant by name, the “Save memory” switch in Assistant, Voice does the same: the first request after silence is then heard about two seconds later.
- Your own AI, if you want it: another 1.2 or 2.7 GB on the disk. The exact model needs a graphics card with at least 4 GB of memory.

## Install

1. Open the [latest release](https://github.com/ChernOvOne/KiteIsland/releases/latest) and download the file that ends with `setup.exe`.
2. Open it. Windows may show a blue window, “Windows protected your PC”: the program does not have a paid signature yet. Click “More info”, then “Run anyway”.
3. Click “Install”. Administrator rights are not needed, and it takes less than a minute.
4. Go through the short setup: language, look, town, screenshots, the assistant’s name and your own AI. You can skip it and come back later: General, First setup.

<img src="../../images/en/install.webp" alt="The Kite Dynamic installer">

<img src="../../images/en/setup.webp" alt="First setup: the assistant’s name and the microphone">

“Choose a folder” opens a plain installer where you can pick another place.

## Check the file

The release page shows a SHA-256 checksum next to each file. To compare, open PowerShell in the folder with the file and run:

```powershell
Get-FileHash .\KiteDynamic_0.6.1_x64-setup.exe
```

The `Hash` line must match the one on the release page. Upper and lower case do not matter.

## Update

The island checks for a new version by itself: right after it starts, and then every few hours. If it finds one at startup, it installs it: a window shows the progress and what is new, and a few seconds later the island is back, already updated. It waits while you play, record or talk to the assistant. If the computer has been on for a long time, say “check for updates” or open About in the settings, where you can also turn off updating at startup.

If the island is already installed and you want to update it by hand, the small `update.exe` file from the same release is enough: it does not contain speech recognition, which is already on your computer. On a new computer, use `setup.exe`.

## Remove

Open Windows Settings, Apps, find Kite Dynamic and choose Uninstall.

- Speech recognition and your own AI are removed together with the program.
- If you allowed programs to start without the Windows prompt, those permissions are taken back too. Windows asks about it once.
- Settings, notes and history stay in case you come back. To erase them too, tick “Delete the application data” in the uninstall window.
