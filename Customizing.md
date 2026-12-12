# Customizing

All scripts are in `media\sources\$OEM$\$$\Setup\Scripts\`. After any change:
[rebuild](Building-the-ISO), [test](Testing-in-Hyper-V), commit.

## Which script does what
| Script | When | What |
|---|---|---|
| `SetupIdentity.ps1` | specialize pass | asks for the computer name |
| `Specialize.ps1` | specialize pass | privacy policies (widgets, telemetry, advertising ID, location, Delivery Optimization), OneDrive setup and Teams/Outlook auto-installs off, upgrades on unsupported hardware allowed, automatic BitLocker drive encryption off (`PreventDeviceEncryption`) |
| `CustomScripts.ps1` | first logon | Wi-Fi profile, then runs the scripts below in order and opens BuildResults |
| `SetTimeZone.ps1` | first logon | time zone from your settings |
| `RemovePackages.ps1` | first logon | removes preinstalled Store apps (`$PackagesToRemove`) |
| `RemoveFeatures.ps1` | first logon | removes optional features (`$FeaturesToRemove`) |
| `SetStartPins.ps1` | first logon | Start menu pins (Terminal, Notepad, Calculator) |
| `ApplicationsInstaller.ps1` | first logon | the app checklist |
| `InstallOffice.ps1` | when Office is picked | Office 2024 via the Office Deployment Tool and `Office\office.xml` |
| `DefaultSettings.ps1` | first logon | applies the computer name, UAC, power plan (no hibernate), firewall, IPv6 off, OneDrive/Teams/Outlook suppression, services, Terminal as admin, deletes Windows.old, and turns BitLocker off if the drive got encrypted anyway |
| `MakerDrivers.ps1` | first logon | Dell, Lenovo or HP: installs the maker's driver tool (Dell Command Update, Lenovo System Update, HP Image Assistant), installs drivers only (never BIOS or firmware), then removes the tool. Other makers are skipped. Set `$RemoveToolAfter = $false` to keep the tool; run it with `-WhatIf` to see what it would do |
| `WindowsUpdate.ps1` | first logon | installs updates, including drivers |
| `CheckForErrors.ps1` | last | writes BuildResults.txt from every log, schedules `PostRestartUpdate.ps1`, then restarts when Notepad closes |
| `PostRestartUpdate.ps1` | once, after the restart | a one-time startup task (SYSTEM): up to 3 more rounds of Windows Update (drivers too), never restarts the PC itself, adds an "After the restart" section to BuildResults, then deletes its task |

## Want BitLocker on?
Remove the `PreventDeviceEncryption` line from `Specialize.ps1` and the decrypt block from
`DefaultSettings.ps1`, then turn it on after the build and save the recovery key somewhere
safe (a Microsoft account, a printout, a password manager).

## Add an app
Add a line to `$ApplicationList` in `ApplicationsInstaller.ps1`:
```powershell
@{ Name = "VLC"; ID = "VideoLAN.VLC"; Description = "Media player that plays nearly every format" }
```
- `ID`: the winget package ID. Find it with `winget search vlc --source winget`, and check it with
  `winget show --id VideoLAN.VLC --exact --source winget`. Only the winget source is used, never
  the Microsoft Store.
- No winget package? Use `Url = "https://vendor.example/download"` instead of `ID`: the page opens
  at the end so you can install it by hand.
- Something special? `Command = { ... }` runs a script block (it must throw on failure), and
  `Fallback = { ... }` runs when winget fails (Chrome uses this).

Re-run the installer on any finished PC without the checklist:
```powershell
powershell -ExecutionPolicy Bypass -File C:\Windows\Setup\Scripts\ApplicationsInstaller.ps1 -AppIds VideoLAN.VLC,"Plex Client"
```

## Remove more preinstalled apps
Add the package name to `$PackagesToRemove` in `RemovePackages.ps1`. List what's on a PC with
`Get-AppxProvisionedPackage -Online | Select DisplayName`.

## Office
Edit `Office\office.xml` (edition, languages, excluded apps). The product key comes from
`OfficeKey` in your settings; the [Office customization tool](https://config.office.com/deploymentsettings)
helps build the XML. `InstallOffice.ps1` always starts Office setup elevated, because setup fails
with "couldn't find the specified configuration file" (0-2048) if it has to elevate itself.

## Wi-Fi, time zone, keys
They're placeholders filled in at build time from `settings.local.psd1`; see
[Getting started](Getting-Started). Don't type real values into the files under `media\`.
