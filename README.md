# Gezgin Desktop

A fast, native desktop shell for Windows, written in Rust: taskbar, Start
menu, desktop and notification area. The same installer also brings the
**Gezgin Explorer** file manager. Replacing the Windows shell is optional;
if you don't want to, Windows Explorer stays in place and you can still use
Gezgin Explorer.

> **Version 2026.11.29.328.** Found a problem? Please
> [open an issue](../../issues), or use **Settings ▸ About ▸ Send
> feedback…** in the app.

## Download

Get the latest version from the **[Releases](https://github.com/volkanuzuntepe/gezgin-desktop/releases/latest)** page:

**`GezginDesktop-2026.11.29.328-Setup.exe`** — the **offline installer**: Gezgin Desktop and Gezgin
Explorer with every program file inside, so setup needs no internet
connection. Per user, no administrator rights needed.

Requirements: Windows 10 or 11, 64-bit.

The installer is not code-signed yet, so Windows SmartScreen may say
"Windows protected your PC" the first time. Choose **More info → Run
anyway**. To check the file first, run this in PowerShell in your download
folder and compare the result with the SHA-256 shown on the release page:

```powershell
Get-FileHash .\GezginDesktop-*-Setup.exe -Algorithm SHA256
```

## Gezgin Desktop

- **Taskbar** in place of the Windows one: your open windows and apps at
  the edge of the screen, one click away.
- **Start menu** of its own for opening your apps.
- **Desktop** with your files and shortcuts, drawn by Gezgin Desktop.
- **Notification area** for the tray icons of programs running in the
  background.
- **Settings app** of its own; update checks and feedback are under
  Settings ▸ About.

## Gezgin Explorer

A fast file manager — you can use it even if you keep the Windows shell.

- **Tabs and a folder tree** to keep several folders open and move between
  them quickly.
- **Preview pane** to look at the selected file without opening it.
- **Fast copy and move** in their own window; pause a long transfer and
  resume it later.
- **Phones and ZIP files** browse like ordinary folders: a phone connected
  over USB (MTP) and the inside of ZIP archives. Items there are deleted
  only when you explicitly choose Delete; cutting or dragging them out
  makes a copy.
- **Its own Open / Save dialog** can take the place of programs' file
  dialogs.
- **Right-click menu** for files and folders, including the commands your
  programs add.

## Replacing the shell is your call

In setup, **Make Gezgin Desktop the desktop shell** is off by default.

- Leave it off and Windows Explorer stays as the shell; you use Gezgin
  Explorer and, if you like, the taskbar.
- Turn it on and Gezgin Desktop becomes the shell at your next sign-in.
- **Hold Shift while signing in** and Windows Explorer opens for that
  session.
- If the shell crashes repeatedly, the switch is **rolled back
  automatically** and Windows Explorer returns.
- **Uninstalling** brings Windows Explorer back and removes the registry
  entries Gezgin Desktop wrote.

## Privacy and updates

- **No telemetry:** no usage data is collected and nothing is tracked.
- **Updates come from this repository.** The app checks a signed
  `manifest.json` in the `guncelleme` branch in the background; the check
  sends no personal data.
- **Signed:** the manifest is signed with ed25519, and an update whose
  signature doesn't check out isn't applied. Every downloaded file is
  verified against its SHA-256 hash.
- **Only what changed** is downloaded. Don't want to wait? Check right away
  under Settings ▸ About.

## Uninstalling

**Settings → Apps → Gezgin Desktop → Uninstall.** If Gezgin Desktop was
your shell, Windows Explorer is started again. You are asked whether to
remove your settings (`%APPDATA%\Gezgin Desktop`) and cache
(`%LOCALAPPDATA%\Gezgin Desktop`) too.

## License

Gezgin Desktop is **freeware**: free for personal and commercial use. The
source code is not published. You may share the unmodified installer free of
charge. See the [End User License Agreement](LICENSE.txt) for the full terms.
The open-source components it contains, with their licences, are listed in
`THIRD_PARTY_NOTICES.md` in the installation folder.

Contact: gezgin@tinkermine.com

© 2026 Volkan Uzuntepe. All rights reserved.
