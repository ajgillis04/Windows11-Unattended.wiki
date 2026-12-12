# Install walkthrough

The same for the [USB](Install-from-USB) and [network](Network-Install-PXE) installs, from
the first restart on.

## 1. Computer name
A console asks for the computer name. Type it and press Enter (it applies after a restart).

![Computer name](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/name-prompt.png)

## 2. Local account
Setup asks who's going to use the PC. There are no Microsoft account pages: type a user name,
then a password and the security questions.

Setup may then offer to install updates (about 15 minutes). **Update later** is fine, the build
runs Windows Update at the end anyway. If you let it update, the PC restarts to the sign-in
screen: sign in with the account you just made and the build carries on.

![Local account](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/oobe-account.png)

## 3. App checklist
At first logon the setup scripts start and show the app checklist. Tick what this PC needs
(**Select all** and **Clear** help), then **Install**. **Skip** installs nothing. Everything installs from winget; apps winget doesn't have (some vendor tools) open
their download page at the end.

![App checklist](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/app-checklist.png)

## 4. Hands off
Before the checklist, the first scripts have already run (Wi-Fi, time zone, removing the
preinstalled Store apps):

![First logon](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/firstlogon.png)

After it, the scripts run one after another and show their progress: Wi-Fi, time zone, removing the
preinstalled Store apps and some optional features, Start pins, your apps, default settings,
drivers from the PC maker, then Windows Update.

![Progress](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/progress.png)

## 5. Build results
`BuildResults.txt` opens with each step's error count, the apps installed, and a **Drivers**
section: the make, model and motherboard, and any device still without a working driver, with the
hardware ID to search for (e.g. `PCI\VEN_8086&DEV_43E8`). **Closing Notepad restarts the PC**, and
the computer name takes effect.

After the restart, one more Windows Update pass runs by itself in the background (Windows almost
always has a second batch once the first is in). It never restarts the PC on its own, and when
it's done it adds an **After the restart** section to the end of `BuildResults.txt`: what it
installed, whether one more restart is needed, and any device still without a driver.

![Build results](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/buildresults.png)

Logs, if a step shows errors: user steps in `%TEMP%` (e.g. `ApplicationsInstaller.log`),
SetupIdentity and Specialize in `C:\Windows\Temp`. See [Troubleshooting](Troubleshooting).
