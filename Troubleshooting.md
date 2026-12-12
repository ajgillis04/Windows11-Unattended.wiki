# Troubleshooting

## Where the logs are
| Log | Where |
|---|---|
| BuildResults (summary) | opens at the end; `%TEMP%\BuildResults.txt` |
| Each first-logon step | `%TEMP%\<ScriptName>.log`, e.g. `ApplicationsInstaller.log` |
| SetupIdentity, Specialize | `C:\Windows\Temp\` |
| Update pass after the restart | `C:\Windows\Temp\PostRestartUpdate.log` (task `Win11Build-PostRestartUpdate` until it finishes) |
| Windows Setup | `C:\Windows\Panther\setupact.log`, `setuperr.log` (`X:\Windows\Panther` while in Setup) |

## Known messages
| You see | Means |
|---|---|
| `winget exit code -1978335215 (0x8A150011)` for Chrome | the installer's hash doesn't match winget's catalogue yet (Google updates the file in place). The Chrome fallback installs it anyway |
| oscdimg exit code 1 | a VM still has the old ISO attached: `Set-VMDvdDrive -VMName <name> -Path $null` |
| Office `0-2048` "couldn't find the specified configuration file" | Office setup elevated itself; `InstallOffice.ps1` avoids this by starting it elevated |
| "Windows could not parse or process unattend answer file ... A component or setting specified in the answer file does not exist" (network install) | Setup run from a share is strict; rebuild the network files with `Build-PxeFiles.ps1` |
| Network install: "Could not reach \\server\share" | no driver for the network card in Windows PE, or the share/password is wrong |
| BuildResults lists devices under **Drivers** | Windows Update and the maker's tool had no driver for them. Search the hardware ID shown, or the motherboard model on a home-built PC, on the maker's support site. Devices that only "finish installing after the restart" are fine |
| Dell Command Update exit 5 in `MakerDrivers.log` | it wanted a restart first. After the build, run `C:\Windows\Setup\Scripts\MakerDrivers.ps1` again as administrator |
| HP Image Assistant "does not support this model" | HPIA covers HP business models (EliteBook, ProBook, Z); consumer HPs get their drivers from Windows Update |
| BuildResults never got an "After the restart" section | the task waits for internet (up to 10 minutes) and can take an hour with big updates. Check `PostRestartUpdate.log` and Task Scheduler for `Win11Build-PostRestartUpdate` |
| `manage-bde -status` shows the drive "Decryption in Progress" | Windows had already encrypted it; the build turned BitLocker off and it is decrypting in the background. Leave it running |
| Hyper-V: "not enough memory" starting the test VM | something else holds the RAM. With WSL, `vmmemWSL` keeps memory it has used until WSL restarts: add `autoMemoryReclaim=gradual` under `[experimental]` in `%USERPROFILE%\.wslconfig`, then `wsl --shutdown` |
| Publish-Build: hangs at "comparing" | an old copy without the fix for running over SSH; update the repo |
| Every app skipped, winget "not found" | someone copied winget.exe into System32. Remove it; the scripts use the winget that ships with Windows |

## Command prompt during Setup
Press **Shift+F10** on any Setup screen.
