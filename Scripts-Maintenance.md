# Maintenance scripts

## do-updates.bat

```
do-updates.bat [git-only|git-reset]
```

The full update pass, in order:

1. `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force`;
2. with `git-reset`: `git fetch --all` and `git reset --hard origin/main` on `C:\Admin\Scripts`,
   discarding local changes;
3. `git pull` on `C:\Admin\Scripts`;
4. **stops here** if the argument was `git-only` or `git-reset`;
5. `winget upgrade --all`;
6. Office: `OfficeC2RClient.exe /update user displaylevel=false forceappshutdown=true` —
   **closes running Office applications**;
7. Windows updates: `Get-WindowsUpdate -Install -AcceptAll -AutoReboot` — **may reboot the machine**.

Steps 6 and 7 are unconditional: on a machine without Click-to-Run Office, step 6 simply errors and the
run continues. `PSWindowsUpdate` must be installed ([`cats prepare win-updates`](cats-prepare)).

`do-updates.bat` and `cats update Windows` overlap; the difference is that this one also pulls the
scripts and updates Office.

It is an entry point like `cats.bat`, so it hands over to a copy of the installation under `%TEMP%`
before pulling anything: its `git pull` used to rewrite the file it was itself being read from. See
[the shadow copy](The-shadow-copy).

## do-update-gitonly.bat

One line: `do-updates.bat git-only`. Convenient as a scheduled task or a shortcut when only the scripts
should be refreshed.

## hasher.bat

```
hasher.bat "C:\path\to\file"
```

Computes the SHA-256 of the file with `certutil` and writes it to `<name>.hash` next to it. If that
`.hash` already exists it **verifies** instead, and reports match or mismatch. Ends with `pause`, so it
is meant to be run interactively.

## do-acronis-hash.bat

Finds the first `.tib` file in `A:\` and runs `hasher.bat` on it — the integrity check of an Acronis
image on removable media. Exits silently if there is no `.tib`.

## cmda.bat

`cmda` opens a new `cmd` window as Administrator (`Start-Process cmd -Verb RunAs`). The one script that
is meant to be run from an **unelevated** prompt.
