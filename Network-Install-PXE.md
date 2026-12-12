# Start: network install (PXE)

Plug the PC into the network, turn it on, and it boots the installer from a server on your
LAN. **Secure Boot stays on**: the PC gets Microsoft's own signed boot manager, the same one
that's on the USB stick.

On a PC with **exactly one disk and no partitions on it** (a new or wiped drive), Setup
partitions and installs on its own: no disk page. Anything else (a disk with partitions, two
disks, a USB stick plugged in) stops at the disk page like the USB install.

## What you need
- A small always-on Linux box (a Raspberry Pi 4 is plenty) running the **pxe** container from
  [GillisDockerDepot](https://github.com/ajgillis04/GillisDockerDepot) (`compose/server3/pxe.yaml`),
  see its [wiki page](https://github.com/ajgillis04/GillisDockerDepot/wiki/PXE-Network-Install).
  It's a dnsmasq **proxy-DHCP** + TFTP server: it never hands out addresses, so it runs
  next to your router's DHCP without touching it.
- A read-only SMB share on the same box holding a copy of `build\Windows 11`.
- PCs that boot **UEFI** with network boot turned on.

## Make the network files
After [building the ISO](Building-the-ISO), set the `Pxe*` values in `settings.local.psd1`, then
in an elevated PowerShell:
```powershell
powershell -ExecutionPolicy Bypass -File tools\Build-PxeFiles.ps1
```
It writes `build\pxe`:

| File | What |
|---|---|
| `tftp\bootmgfw.efi`, `tftp\boot\bcd`, `tftp\boot\boot.sdi`, `tftp\efi\...` | Microsoft's signed boot manager, its boot menu (no wait) and boot screen files |
| `tftp\sources\boot.wim` | Setup's Windows PE with a start-up script that maps the share and runs Setup |
| `autounattend-pxe.xml` | the answer file for network installs (disk page) |
| `autounattend-wipe.xml` | the same plus "partition disk 0", used only for one blank disk |

Copy `build\pxe\tftp` to the container's TFTP folder, and `build\Windows 11` plus the two
answer files to the SMB share. Or let [Publish-Build.ps1](Publishing) `-Target Pxe` do both
(it runs `Build-PxeFiles.ps1` first and copies only what changed).

## On each PC (once)
In the firmware setup, turn on **network boot** (called "PXE", "Network Stack" or "UEFI
network boot") and leave Secure Boot alone. A PC with a blank disk then falls through to the
network on its own; a PC that already has Windows needs the boot menu (F12) and the network entry.

## What you'll see
The PC gets an address from your router, and the PXE server points it at the boot manager:

![PXE boot](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/pxe-boot.png)

About a minute later (600 MB over TFTP) Windows PE starts, finds the share and decides
between the disk page and automatic partitioning:

![Network install](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/pxe-banner.png)

With one blank disk it goes straight to installing:

![Installing over the network](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/pxe-installing.png)

After the first restart the PC boots from its disk (Setup puts itself first in the boot order),
and the rest is the [install walkthrough](Install-Walkthrough).

## Good to know
- The share password is inside `boot.wim`, which anyone on the LAN can download over TFTP. Use
  an account that can only read that one share.
- Setup run from a share is stricter than Setup run from a stick: an answer-file setting in the
  wrong place fails the whole file. `Build-PxeFiles.ps1` makes the network copies valid.
- Windows PE has drivers for most wired network cards. If a PC can't reach the share, the
  screen shows `ipconfig` and drops to a command prompt.
