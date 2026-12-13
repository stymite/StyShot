# StyShot

Free AI screenshot tool for Windows, macOS and Linux. Press one key, select an area, then copy, save, extract text, translate, enhance, remove the background, pick a color or search with Google Lens.

Website: https://www.styshot.pics

## Install

**Windows 10/11.** Download [StyShot.exe](https://github.com/stymite/StyShot/releases/latest/download/StyShot.exe), or paste this into PowerShell:

```powershell
curl.exe -L -o "$env:TEMP\StyShot.exe" https://github.com/stymite/StyShot/releases/latest/download/StyShot.exe ; Start-Process "$env:TEMP\StyShot.exe"
```

**macOS (Apple Silicon and Intel).** Paste this into Terminal:

```sh
curl -fsSL https://github.com/stymite/StyShot/releases/latest/download/install.sh | sh
```

Or download the zip for [Apple Silicon](https://github.com/stymite/StyShot/releases/latest/download/StyShot-arm64.zip) or [Intel](https://github.com/stymite/StyShot/releases/latest/download/StyShot-x64.zip).

**Linux (any distro).** Paste this into a terminal. It installs the .deb, the .rpm or an AppImage, whichever fits your system:

```sh
(wget -qO- https://github.com/stymite/StyShot/releases/latest/download/install.sh 2>/dev/null || curl -fsSL https://github.com/stymite/StyShot/releases/latest/download/install.sh) | sh
```

## Take a screenshot

| System | Default key |
| --- | --- |
| Windows | Print Screen |
| Linux | Print Screen |
| macOS | Cmd+Shift+2 |

StyShot shows the key the first time it starts. You can change it in Settings (gear icon).

- **Windows 11:** if Print Screen opens Snipping Tool, StyShot shows the switch to turn off.
- **Linux:** StyShot sets up Print Screen by itself on GNOME, Ubuntu, Cinnamon, XFCE and MATE. On KDE Plasma, add a custom shortcut for `styshot --capture`.
- **macOS:** allow StyShot under Privacy & Security > Screen Recording the first time.

## Features

| Action | Shortcut (Cmd on Mac) |
| --- | --- |
| Copy | Ctrl+C |
| Save | Ctrl+S |
| Extract text (OCR) | Ctrl+T |
| Translate | Ctrl+E |
| Remove background | Ctrl+B |
| Search with Google Lens | Ctrl+L |

Also: drawing tools (pen, highlighter, shapes, text), color picker (HEX, RGB, HSL), Sharp Zoom enhance, PNG/JPG/WebP/AVIF/SVG saving, light and dark themes.

## Privacy

No account, no cloud and no tracking. Screenshots stay on your computer. Extract Text, Translate and Google Lens send only the area you select to Google. Enhance and background removal run offline. See the [Privacy Policy](https://www.styshot.pics/privacy).

## License

MIT
