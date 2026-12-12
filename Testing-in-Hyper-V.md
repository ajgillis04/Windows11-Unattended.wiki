# Testing in Hyper-V

Test every change in a VM before you put it on a stick.

## Make the VM
Elevated PowerShell (Hyper-V turned on):
```powershell
$n = 'Win11-Unattend-Test'; $dir = 'C:\VMs'      # put the disk on an SSD
New-VM -Name $n -Generation 2 -MemoryStartupBytes 8GB -NewVHDPath "$dir\$n.vhdx" -NewVHDSizeBytes 80GB -SwitchName 'Default Switch' -Path $dir
Set-VM $n -ProcessorCount 4 -StaticMemory -CheckpointType Disabled
Set-VMKeyProtector -VMName $n -NewLocalKeyProtector; Enable-VMTPM -VMName $n
Add-VMDvdDrive -VMName $n -Path (Resolve-Path build\*.iso)
Set-VMFirmware -VMName $n -EnableSecureBoot On -SecureBootTemplate MicrosoftWindows -FirstBootDevice (Get-VMDvdDrive -VMName $n)
Start-VM $n; vmconnect localhost $n
```
Press a key at "Press any key to boot from CD or DVD". On a hard drive instead of an SSD,
Setup takes far longer.

## Remote-control helpers
For testing over SSH or from a script:
```powershell
tools\VmCtl.ps1 -VMName Win11-Unattend-Test -Shot              # screenshot to C:\temp\vmtest\screen.png
tools\VmCtl.ps1 -VMName Win11-Unattend-Test -Text "PC-TEST" -Key 13   # type and press Enter
tools\VmCtl.ps1 -VMName Win11-Unattend-Test -Click 819,631        # left-click (e.g. Skip on the app checklist)
tools\vmkeys.ps1 -VMName Win11-Unattend-Test -ShiftF10         # command prompt during Setup
```
At the disk page, Alt+N is Next. `TypeKey` can't send a combination; use the keyboard's
`PressKey` (18 = Alt), `TypeKey` (78 = N), `ReleaseKey` (18). Pressing Space to boot from the
DVD for too long lands on the Support link at the disk page; Enter closes it.
The app checklist doesn't get keyboard input this way (the console has the focus), so click
its buttons with `-Click` (Skip is at about 819,631 on a 1024x768 screen).

## A good run
1. Stops at the disk page.
2. Asks for the computer name.
3. Local account only, no Microsoft account pages.
4. App checklist, apps (and Office) install.
5. BuildResults shows **0 errors** and an Applications section.
6. After the restart the computer has the name you typed (`nbtstat -A <ip>`, or `hostname` in the VM).
7. A few minutes after the restart, BuildResults gets an **After the restart** section, and
   `manage-bde -status C:` shows the drive Fully Decrypted.

## Testing the network install
The VM needs to reach your PXE server, which the Default Switch (NAT) can't. Use an
**External** switch on a second network port with `-AllowManagementOS $false`, so the host
doesn't get a second address on the LAN, and make the network adapter the first boot device:
```powershell
New-VMSwitch -Name PXE-LAN -NetAdapterName 'Ethernet 2' -AllowManagementOS $false
```
