# Installation

## Windows app (recommended)

1. Download **[Musicplus.exe](https://github.com/Muukzdotpy/musicplus/releases/latest/download/Musicplus.exe)**. It is one file, there is no installer.
2. Put it wherever you like (Desktop, Documents…) and double-click it.
3. Musicplus opens YouTube Music in its own window, with Musicplus built in. Sign in to YouTube Music as usual.

**Or with one command:** paste this into PowerShell. It saves Musicplus to your desktop and starts it.

```powershell
iwr https://github.com/Muukzdotpy/musicplus/releases/latest/download/Musicplus.exe -OutFile "$env:USERPROFILE\Desktop\Musicplus.exe"; & "$env:USERPROFILE\Desktop\Musicplus.exe"
```

**"Windows protected your PC"?** The app is not code-signed yet, so Windows SmartScreen may warn the first time.
Click **More info → Run anyway**. Only do this with the file from this page.

### What it needs
- Windows 10 or 11
- One of these browsers installed: **Brave** (preferred), **Microsoft Edge** (on every Windows PC), Chrome or Vivaldi.
  Musicplus uses its own separate profile, so your normal browser stays untouched.

### Updates
Musicplus checks for a new version every time it starts and updates itself. You never have to download it again.
To get a newer `Musicplus.exe` itself (for example a new taskbar icon), download it again from this page.

### Pin it to the taskbar
Start Musicplus, right-click its taskbar button and choose **Pin to taskbar**.
If the icon ever looks old, unpin it and pin it again.

### Uninstall
1. Close Musicplus.
2. Delete `Musicplus.exe`.
3. Optional: delete the folder `%LOCALAPPDATA%\PocketDJ` (settings, browser profile and sign-in).

## Browser extension only

The Chrome Web Store version is on its way. Until then you can load the extension yourself:

1. Download [`musicplus-extension.zip`](https://github.com/Muukzdotpy/musicplus/releases/latest/download/musicplus-extension.zip) from the [latest release](https://github.com/Muukzdotpy/musicplus/releases/latest) and unzip it.
2. Open `chrome://extensions` (or `edge://extensions`, `brave://extensions`), turn on **Developer mode**.
3. Click **Load unpacked** and pick the unzipped folder.
4. Open [music.youtube.com](https://music.youtube.com).

The music bar, Miranda on the desktop and the OBS overlay need the Windows app.
