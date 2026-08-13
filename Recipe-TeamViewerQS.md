# Recipe: TeamViewerQS

```
cats install TeamViewerQS
```

Makes TeamViewer QuickSupport available to **every** user of the machine. Field-tested on a deployed
machine on 2026-08-12.

## What it does

1. Creates `C:\Admin\Apps` if missing.
2. Downloads the current QuickSupport module from
   `https://download.teamviewer.com/download/TeamViewerQS.exe` to `C:\Admin\Apps\TeamViewerQS.exe`.
3. **Fallback**: if that produced no file, `winget install TeamViewer.TeamViewer.QuickSupport
   --location C:\Admin\Apps`. If there is still no executable the recipe stops with exit `2` and
   installs nothing.
4. `set-permissions.bat teamviewerqs` — `icacls ... /grant Users:(RX)`.
5. Creates `C:\Users\Public\Desktop\TeamViewer QuickSupport.lnk`, a real `.lnk` built with
   `WScript.Shell`, with the icon taken from the executable. If the shortcut cannot be created the
   recipe exits `1`: the executable is still there.

## Why it is built this way

**QuickSupport is not installed.** It is a portable executable that needs no administrator rights to
run. "Installed for all users" here means: one executable in a machine-wide folder, an ACL that lets
every user run it, and an icon on the public desktop.

**The download comes from the vendor, not from the CopyCats bucket** — the only downloading recipe that
does. A QuickSupport module has to match the version of the supporter's TeamViewer, so a frozen copy
would age badly.

**winget is the fallback, not the primary path.** The winget manifest carries the very same vendor URL
plus a pinned SHA256, and the vendor always serves the latest build at that URL: between a TeamViewer
release and the manifest catching up, the winget install fails on a hash mismatch. Its one real gain is
that it would follow the URL if the vendor ever changed it. The package is `portable` with command alias
`TeamViewerQS`, so `--location C:\Admin\Apps` lands the file at exactly the path the rest of the recipe
expects — including on x64, where the installer URL is `TeamViewerQS_x64.exe`.

## Updating and removing

Running the recipe again overwrites both the executable and the shortcut, so **this is also the way to
update it**. Removal is manual: delete the shortcut and the executable.
