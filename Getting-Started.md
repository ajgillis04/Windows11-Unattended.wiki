# Getting started

You need a Windows PC with PowerShell (5.1 is fine) and about 20 GB free.

## 1. Get the repo
```powershell
git clone https://github.com/ajgillis04/Windows11-Unattended.git
cd Windows11-Unattended
```

## 2. Download what Microsoft won't let us redistribute
| What | Where | Put it in |
|---|---|---|
| Windows 11 ISO | <https://www.microsoft.com/software-download/windows11> ("Download Windows 11 Disk Image (ISO)") | `iso\` |
| `oscdimg.exe` | [Windows ADK](https://learn.microsoft.com/windows-hardware/get-started/adk-install), install only "Deployment Tools", then copy `C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\amd64\Oscdimg\oscdimg.exe` | `tools\` |
| Office Deployment Tool (optional) | <https://www.microsoft.com/download/details.aspx?id=49117> | anywhere, then set `OfficeSetupExe` (only used when the build can't download the current one) |

Check the ISO against the SHA256 that Microsoft shows on the download page:
```powershell
Get-FileHash .\iso\Win11_26H2_English_x64.iso
```
The Office tool is optional: the build downloads the current one into the media, and
`InstallOffice.ps1` downloads it again during the install, so it never goes stale.

## 3. Your settings
```powershell
copy settings.example.psd1 settings.local.psd1
notepad settings.local.psd1
```
`settings.local.psd1` is git-ignored, so your keys and passwords never end up in the repo.

| Setting | What |
|---|---|
| `StockIso`, `OutputIso`, `WorkFolder`, `Oscdimg` | file locations (relative to the repo or full paths) |
| `ProductKey` | your Windows key. The example is Microsoft's generic Pro **install** key: it picks the Pro edition so Setup doesn't ask, but does not activate |
| `OfficeKey` | Office 2024 volume key (leave empty for none) |
| `TimeZone` | e.g. `Eastern Standard Time`; list them with `tzutil /l` |
| `WifiSsid`, `WifiPassword` | a Wi-Fi network to join at first logon, so laptops can download apps. Empty = skip |
| `Pxe*` | only for the [network install](Network-Install-PXE) |

Next: [Building the ISO](Building-the-ISO).
