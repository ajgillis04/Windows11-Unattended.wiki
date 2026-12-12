# Building the ISO

In an **elevated** PowerShell (mounting the ISO needs admin), from the repo folder:
```powershell
powershell -ExecutionPolicy Bypass -File tools\Build-Win11Iso.ps1
```
It takes 5 to 15 minutes (most of it copying 9 GB). What it does:

1. Copies the stock ISO into `build\Windows 11` (fresh every time, so nothing old lingers).
2. Lays `media\` over it: `autounattend.xml`, `ReadmeWin11.txt` and `sources\$OEM$\$$\Setup\Scripts`.
   Setup copies `$OEM$\$$` to `C:\Windows`, which is how the scripts get onto the new PC.
   It also downloads the current Office Deployment Tool from Microsoft into the media (signature
   checked), so the offline copy is never stale. `OfficeSetupExe` is used only if that fails.
3. Fills in the `{{PLACEHOLDERS}}` from `settings.local.psd1` (keys, time zone, Wi-Fi) in the
   build copy only. It stops if any placeholder is left.
4. Runs `oscdimg` to make a bootable ISO (BIOS and UEFI) at `OutputIso`.

`build\Windows 11` is also what the [USB stick](Install-from-USB) and the
[network install](Network-Install-PXE) are made from. After testing,
[Publish-Build.ps1](Publishing) copies it to all of them.

The work folder and ISO can live anywhere (full paths are fine in the settings). Put them on an
SSD: a build takes about 1.5 minutes on NVMe and much longer on a hard drive.

## Changing a script
Edit the file under `media\`, rebuild, [test in Hyper-V](Testing-in-Hyper-V), commit.
Never edit the copy in `build\`: the next build replaces it.

## oscdimg by hand
```powershell
$w = "build\Windows 11"
tools\oscdimg.exe -m -o -u2 "-bootdata:2#p0,e,b$w\boot\etfsboot.com#pEF,e,b$w\efi\microsoft\boot\efisys.bin" $w build\custom.iso
```
Exit code 1 usually means a Hyper-V VM still has the old ISO attached:
`Set-VMDvdDrive -VMName <name> -Path $null`.
