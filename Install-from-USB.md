# Start: USB stick

## Make the stick (no Rufus needed)
UEFI PCs boot a **FAT32** stick even with Secure Boot on, but FAT32 can't hold a file over 4 GB,
and `install.wim` is about 8 GB. So the stick gets everything except `install.wim`, plus
`install.wim` split into 3.8 GB pieces (`install.swm`, `install2.swm`, ...). Setup reads
the pieces as if they were one file.

A 64 GB stick works well: 31 GB FAT32 for Windows, the rest exFAT for your own tools.
Elevated PowerShell, from the repo folder:
```powershell
Get-Disk | Format-Table Number, FriendlyName, Size, BusType
$n = 2   # <-- the USB stick. CHECK the name and size: this disk is wiped.

Clear-Disk -Number $n -RemoveData -RemoveOEM -Confirm:$false
Initialize-Disk -Number $n -PartitionStyle GPT
$win = New-Partition -DiskNumber $n -Size 31GB -AssignDriveLetter |
        Format-Volume -FileSystem FAT32 -NewFileSystemLabel WIN11
New-Partition -DiskNumber $n -UseMaximumSize -AssignDriveLetter |
        Format-Volume -FileSystem exFAT -NewFileSystemLabel Software      # optional

$d = "$($win.DriveLetter):"
robocopy "build\Windows 11" $d\ /E /XF install.wim /NFL /NDL
dism /Split-Image /ImageFile:"build\Windows 11\sources\install.wim" /SWMFile:$d\sources\install.swm /FileSize:3800
```

**Updating a stick you already made:** `tools\Publish-Build.ps1 -Target Usb` finds it by its label
(`PublishUsbLabel`), copies only the changed files, and re-splits `install.wim` only when it
changed. See [Publishing](Publishing).

**Or with [Rufus](https://rufus.ie):** device = the stick, boot selection = your built ISO,
partition scheme GPT. If Rufus offers its own Windows tweaks, say no: the answer file does it.

## Boot it
1. Plug in the stick, power on, open the boot menu (F12, F11, F8 or Esc depending on the PC)
   and pick the USB stick (the "UEFI:" entry).
2. Setup skips language, edition and licence, then **stops at the disk page**:

![Disk page](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/setup-disk-page.png)

3. Delete the old partitions **on the right disk**, select the unallocated space, click **Next**.
   This is the only place anything gets wiped, and only because you chose it.
4. Setup copies Windows and restarts a few times. When it restarts, **don't** press a key at
   "Press any key to boot from CD or DVD"; let it boot from the disk.

![Installing](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/setup-installing.png)

Next: the [install walkthrough](Install-Walkthrough) (same for USB and network).
