# Publishing a new build

After a [build](Building-the-ISO) and a [test](Testing-in-Hyper-V), one command copies it to
everywhere you keep it: the USB stick, a NAS folder and the network-install server.

```powershell
powershell -ExecutionPolicy Bypass -File tools\Publish-Build.ps1                 # every target
powershell -ExecutionPolicy Bypass -File tools\Publish-Build.ps1 -Target Usb,Nas # some of them
powershell -ExecutionPolicy Bypass -File tools\Publish-Build.ps1 -WhatIf         # show, change nothing
```
Run it **elevated** (the USB split and the network boot files use DISM).

Only files that changed are copied. Both ends are compared by MD5, new and changed files are
sent, files that are gone from the build are deleted, and the target is checked again after the
copy. A typical script-only update sends a handful of files.

## Targets
Set the ones you use in `settings.local.psd1`; any you leave out are skipped.

```powershell
PublishUsbLabel = 'WIN11'                     # volume label of the stick's FAT32 partition
PublishNas = @{
    Ssh       = 'admin@nas.example'
    Key       = '~\.ssh\id_ed25519'
    IsoFolder = '/share/Software/Windows 11'             # the ISO goes here
    Extracted = '/share/Software/Windows 11/Extracted'   # the unpacked build goes here
}
PublishPxe = @{
    Ssh   = 'pi@192.168.1.10'
    Key   = '~\.ssh\id_ed25519'
    Tftp  = '/srv/pxe/tftp'                   # the PXE container's tftp folder
    Share = '/srv/pxe/win11'                  # the folder behind the SMB share
}
```

| Target | What happens |
|---|---|
| **Usb** | finds the partition by its label, mirrors the build onto it, and splits `install.wim` into `install*.swm` (FAT32 can't hold a file over 4 GB). The split takes about 10 minutes, so it's skipped when `install.wim` hasn't changed (a checksum is kept in `sources\install.wim.md5` on the stick). A second partition on the same stick is never touched. |
| **Nas** | syncs the unpacked build into `Extracted`, and sends the ISO as `.new`, checks its checksum on the NAS, then swaps it in. A failed copy leaves the old ISO in place. The NAS's own folders (`@Recycle`, `.@__thumb`) are left alone. |
| **Pxe** | runs `Build-PxeFiles.ps1`, syncs the boot files into `Tftp` and the build plus its two answer files into `Share`, then sets permissions: the boot files readable by everyone (the container reads them), the share by its group only. |

## SSH keys
The SSH targets need a key with no passphrase that the target account accepts, and that account
needs write access to the folders. A key just for publishing, limited to the build machine, is
safest. On the target, in `~/.ssh/authorized_keys`:
```
from="192.168.1.50" ssh-ed25519 AAAA... publish
```
For the network share, set the setgid bit on its folders once
(`find /srv/pxe/win11 -type d -exec chmod g+s {} +`) so new files get the share's group.

## Running it over SSH
It works from a remote session too. It runs `ssh` and `sftp` with their output going to a file,
because capturing `ssh.exe`'s output in Windows PowerShell hangs when the script itself runs
over SSH.
