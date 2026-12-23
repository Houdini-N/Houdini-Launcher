# Installing Houdini & Twitch

## Installer
1. Download `HoudiniTwitch-<version>-alpha-x64-setup.exe` from Releases.
2. Check it (see below), then run it. It asks for administrator rights, because it installs for everyone on the PC.
3. If Windows shows "Windows protected your PC": **More info**, then **Run anyway**. The Alpha is not signed.

## Portable
Right-click the portable ZIP, choose **Extract All…** and start `Houdini & Twitch.exe` in the new folder. It keeps its data in a `data` folder beside it. Do not start it from inside the ZIP.

## Checking a download
Compare the result with the line for the same file in `SHA256SUMS.txt`:
```powershell
Get-FileHash .\HoudiniTwitch-0.4.0-alpha-x64-setup.exe -Algorithm SHA256
```

## Benchmarks and frame rate
Windows lets only administrators and members of the group Performance Log Users read frame times. The launcher offers to restart with those rights when you need them.

## Community
Sign in with Google in your browser, then type your invitation code and choose a username. Community is for people over 18. There are at most 100 places during the Alpha.

## Updates
Press **Settings > Updates > Check for updates**. The launcher never installs anything by itself. An update must be signed with the project's key for the version it claims to be. Your library, settings and history are first copied to `before-update` in the data folder. A portable copy is updated by unpacking the new ZIP and moving your `data` folder to it.

## If a new version does not work
Run the installer of the earlier version again. Your data stays. If the earlier version cannot read newer data, close the launcher and copy the files from `before-update` back to the data folder.

## Uninstalling
Windows **Settings > Apps > Installed apps > Houdini & Twitch**. Your data stays in `%APPDATA%\dev.houdinitwitch.launcher` until you delete it. To delete your Community account, do that first in the launcher: Community, your picture, Account.
