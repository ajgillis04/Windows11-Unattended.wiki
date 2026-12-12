# Updating to a new Windows release

About once a year, when a new feature update (25H2, 26H2, ...) comes out.

1. **Download** the new ISO from <https://www.microsoft.com/software-download/windows11> into
   `iso\`, and check it with `Get-FileHash` against the SHA256 on the page.
2. **Point the settings at it**: `StockIso` and `OutputIso` in `settings.local.psd1`.
3. **Check what changed** in the new release:
   - Store app names in `RemovePackages.ps1` (`Get-AppxProvisionedPackage -Online` on a test VM).
   - winget IDs in the app list: `winget show --id <ID> --exact --source winget` for each.
     A missing one becomes a `Url` entry.
   - That the local account still works with no Microsoft account (the `BypassNRO` and
     `HideOnlineAccountScreens` settings in `autounattend.xml`).
4. **Build**: `powershell -ExecutionPolicy Bypass -File tools\Build-Win11Iso.ps1` (elevated).
5. **Test** a full run in [Hyper-V](Testing-in-Hyper-V).
6. **Publish**:
   - USB stick: [re-make it](Install-from-USB).
   - Network install: `tools\Build-PxeFiles.ps1`, then copy `build\pxe\tftp` and
     `build\Windows 11` (+ the two answer files) to the PXE server. See
     [Network install](Network-Install-PXE).
   - Anywhere else you keep a copy (a file share for re-running scripts, for example).
7. **Commit** any script changes.
