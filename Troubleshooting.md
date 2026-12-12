# Troubleshooting

## Where the logs are
| Log | Where |
|---|---|
| BuildResults (summary) | opens at the end; `%TEMP%\BuildResults.txt` |
| Each first-logon step | `%TEMP%\<ScriptName>.log`, e.g. `ApplicationsInstaller.log` |
| SetupIdentity, Specialize | `C:\Windows\Temp\` |
| Windows Setup | `C:\Windows\Panther\setupact.log`, `setuperr.log` (`X:\Windows\Panther` while in Setup) |

## Known messages
| You see | Means |
|---|---|
| `winget exit code -1978335215 (0x8A150011)` for Chrome | the installer's hash doesn't match winget's catalogue yet (Google updates the file in place). The Chrome fallback installs it anyway |
| oscdimg exit code 1 | a VM still has the old ISO attached: `Set-VMDvdDrive -VMName <name> -Path $null` |
| Office `0-2048` "couldn't find the specified configuration file" | Office setup elevated itself; `InstallOffice.ps1` avoids this by starting it elevated |
| "Windows could not parse or process unattend answer file ... A component or setting specified in the answer file does not exist" (network install) | Setup run from a share is strict; rebuild the network files with `Build-PxeFiles.ps1` |
| Network install: "Could not reach \\server\share" | no driver for the network card in Windows PE, or the share/password is wrong |
| Every app skipped, winget "not found" | someone copied winget.exe into System32. Remove it; the scripts use the winget that ships with Windows |

## Command prompt during Setup
Press **Shift+F10** on any Setup screen.
