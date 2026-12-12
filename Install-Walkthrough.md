# Install walkthrough

The same for the [USB](Install-from-USB) and [network](Network-Install-PXE) installs, from
the first restart on.

## 1. Computer name
A console asks for the computer name. Type it and press Enter (it applies after a restart).

![Computer name](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/name-prompt.png)

## 2. Local account
Windows asks who's going to use the PC. There are no Microsoft account pages: type a user name,
then a password and the security questions.

![Local account](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/oobe-account.png)

## 3. App checklist
At first logon the setup scripts start and show the app checklist. Tick what this PC needs,
then **OK**. Everything installs from winget; apps winget doesn't have (some vendor tools) open
their download page at the end.

![App checklist](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/app-checklist.png)

## 4. Hands off
The scripts run one after another and show their progress: Wi-Fi, time zone, removing the
preinstalled Store apps and some optional features, Start pins, your apps, default settings,
then Windows Update.

![Progress](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/progress.png)

## 5. Build results
`BuildResults.txt` opens with each step's error count and the apps installed. **Closing Notepad
restarts the PC**, and the computer name takes effect.

![Build results](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/buildresults.png)

Logs, if a step shows errors: user steps in `%TEMP%` (e.g. `ApplicationsInstaller.log`),
SetupIdentity and Specialize in `C:\Windows\Temp`. See [Troubleshooting](Troubleshooting).
