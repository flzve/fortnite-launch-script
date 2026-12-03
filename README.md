# fortnite-launch-script

Fork of [cyroz1/fortnite-launch-script](https://github.com/cyroz1/fortnite-launch-script). All credit for the original script goes to cyroz1.

## changes from the original

- also force-closes `CrashReportClient.exe`, 10 seconds after Fortnite starts (it usually launches a few seconds after the game, so it gets a short head start).

## setup:

1. download [launch.cmd](https://github.com/flzve/fortnite-launch-script/releases/download/v2/launch.cmd) (pinned to the `v2` tag, not the moving main branch).
2. verify the download in PowerShell: run `(Get-FileHash .\launch.cmd -Algorithm SHA256).Hash` and confirm it prints `91E91FC1C7D36D875E97B5A0C795EEF628B465FE0720B1049A385010E0DCA271`.
3. create a shortcut to launch.cmd on your desktop.
4. rename the shortcut, set the shortcut properties to run minimized, and set the icon to the Fortnite executable.
