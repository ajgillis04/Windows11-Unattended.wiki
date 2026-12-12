# Windows 11 Unattended

Turn a PC on, answer a couple of questions, walk away. It comes back with Windows 11, a local
account, your apps, drivers, no Store junk and Windows Update done, with one more update pass
by itself after the final restart.

Two ways to start, same ending:

| Start | Use it when |
|---|---|
| [USB stick](Install-from-USB) | one-off installs, PCs away from home, no server needed |
| [Network install (PXE)](Network-Install-PXE) | at home: plug the PC into the network and boot. A PC with one blank disk installs with no disk page |

Both then go through the same [install walkthrough](Install-Walkthrough): computer name, local
account, app checklist, automatic setup and a build report.

![Build results](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/buildresults.png)

## Pages
1. [Getting started](Getting-Started): what to download, your settings file
2. [Building the ISO](Building-the-ISO)
3. Start the install: [USB stick](Install-from-USB) or [network (PXE)](Network-Install-PXE)
4. [Install walkthrough](Install-Walkthrough): what you see and what to answer
5. [Customizing](Customizing): apps, removed packages, Start pins, Office
6. [Testing in Hyper-V](Testing-in-Hyper-V)
7. [Publishing a build](Publishing): USB stick, NAS and network server in one command
8. [Updating to a new Windows release](Updating-to-a-New-Release) (about once a year)
9. [Troubleshooting](Troubleshooting)

## The rules this build follows
- **Never wipes a disk by accident.** Setup stops at the disk page. The only exception is the
  network install on a PC with exactly one disk that has no partitions at all.
- **No Microsoft account**, no online account pages. Local account only.
- **No Microsoft Store apps.** Apps come from the winget source only, fully automated.
- **Keep the computer-name prompt**, so every PC gets a real name.
- **No surprise drive encryption.** Windows 11 turns on BitLocker by itself on most PCs, and with a
  local account the recovery key would be saved nowhere. The build turns that off.
- **Never copy winget.exe into System32** (that broke winget on every PC built that way).
