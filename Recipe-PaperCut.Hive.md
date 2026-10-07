# Recipe: PaperCut.Hive

```bat
cats install PaperCut.Hive
cats install PaperCut.Hive noprepare
cats prepare PaperCut.Hive
```

PaperCut Hive has two halves. The **edge node** is per machine: it receives and releases the print
jobs, and `install` puts it on the machine. The **print client** is per user: it is installed and
linked **at sign-in** by [`ps\papercut-hive.ps1`](PowerShell-Helpers#papercut-hiveps1), and `prepare`
readies the machine for it — the file that holds the keys of the customer, the line that runs the
script at every sign-in, and the installer.

## Before you start

- **The sign-in task** must be registered with [`cats deploy Userlogin`](Recipe-Userlogin): the line
  this recipe adds lives in `C:\Admin\Others\userlogin.bat`, which only that task calls.

## cats install PaperCut.Hive

Installs the edge node. **It needs an elevated prompt** and refuses to start without one.

1. Runs [`prepare`](#cats-prepare-papercuthive) first, unless `noprepare` is given.
2. Calls `papercut-hive.ps1 -EdgeNode`, which:
   - does nothing if the edge node is already there;
   - reads `Region` and `SystemKey` from `C:\Admin\Others\papercut-hive.json` — `OrgId` and `UserKey`
     are not needed here — and stops if either is empty;
   - downloads the installer into `C:\Admin\Installers` if it is missing;
   - runs `papercut-hive.exe /VERYSILENT /region=… /systemkey="…"`, the form of the edge node command in the admin console. The key goes from the file to the
     installer without crossing a `cmd` command line, and is never written on the console.

**On a new machine the first run stops halfway, on purpose**: `prepare` has only just written the JSON
and it is empty. Fill in the keys and run `cats install PaperCut.Hive` again; the second `prepare`
leaves the JSON, the sign-in line and the installer as they are.

**The installer may not end.** PaperCut warns, in its MECM guide, that `papercut-hive.exe` can stay
running after the edge node is installed, and says to stop it. So the script does not wait for the
process alone: once the edge node is there, an installer still running 30 seconds later is stopped
with a warning, and that is not a failure. An installer that runs for more than 10 minutes is stopped
and reported as a failure.

## cats prepare PaperCut.Hive

1. Refuses to go on if `C:\Admin\Scripts\ps\papercut-hive.ps1` is missing — an incomplete clone,
   restored with `cats update Scripts reset`.
2. Writes `C:\Admin\Others\papercut-hive.json` with the four keys **empty**:

   ```json
   {
     "Region": "",
     "OrgId": "",
     "UserKey": "",
     "SystemKey": ""
   }
   ```

   An existing file is never overwritten: it holds the keys.
3. If `C:\Admin\Others\userlogin.bat` is missing, writes it through `cats prepare Userlogin`.
4. Appends to it, once, the line

   ```bat
   powershell -noprofile -executionpolicy bypass -file "C:\Admin\Scripts\ps\papercut-hive.ps1"
   ```

   preceded by an empty line, so that it is not glued to a last line saved without a line break. A
   file that already names `papercut-hive.ps1` is left alone, so running the recipe twice adds nothing.
5. Makes sure `C:\Admin\Installers\papercut-hive.exe` is there, downloading it from the CopyCats bucket
   if it is not, so that the first sign-in does not wait for it. The download is done by the script
   itself, `papercut-hive.ps1 -Fetch`: the address and the way it is fetched live in one place, and the
   script fetches it again at sign-in if it has gone missing since. A failed download is reported and
   exits `2`; the JSON and the sign-in line are in place all the same.

## Filling in the keys

Open `C:\Admin\Others\papercut-hive.json` with Notepad and fill in the values of the customer, from
the PaperCut Hive admin console:

| Key | Where it comes from |
|---|---|
| `Region` | the `/region` of the installation commands, `eu` for instance |
| `OrgId` | the `/orgId` of the print client command, the one with `/CURRENTUSER` |
| `UserKey` | the `/userkey` of the same command |
| `SystemKey` | the `/systemkey` of the edge node command (Edge Mesh, Add edge nodes, Manually deploy edge nodes) |

The same `SystemKey` serves both halves: the edge node is installed with it, and the print client is
linked with it.

The keys belong to the customer and **never enter this repository**, which is public. The file is
read by the user signing in, so every user of the machine can read the system key: that is the price of
linking from the user's own context.

Until the four values are there, the script says which ones are missing at every sign-in and exits `5`.

## What happens at sign-in

`papercut-hive.ps1` runs as the user signing in, not elevated, and does only what is missing:

1. **Installs the print client** into `%LOCALAPPDATA%\Programs\PaperCut Hive` with
   `/VERYSILENT /CURRENTUSER /region /userkey /orgId`. The installer is
   `C:\Admin\Installers\papercut-hive.exe`, a folder every user can write in; if it is missing it is
   downloaded there from the CopyCats bucket and left for the next user of the machine. PaperCut
   publishes no public download of its own: the file comes from the admin console.
2. **Links the client** to the UPN of the user, read with `whoami /upn`, through
   `pc-print-client-service.exe command link-with-email <systemkey> <upn> <region>`. A linked client is
   recognised by `data\config\userclient.ident`.
3. **Restarts the client** once the link is written, the way PaperCut documents it: stop
   `pc-print-client`, start `pc-print-client.exe`. A running client picks the link up only after a
   restart; without it the tray may show the user as connected while the first print still opens the
   sign-in page of the client on `127.0.0.1`, as for an unlinked client. `-NoRestart` leaves it alone.

A local account has no UPN, so it is installed and not linked (exit `3`). The exit codes are listed on
[PowerShell helpers](PowerShell-Helpers#papercut-hiveps1).

## Removing it

The edge node is uninstalled from an elevated prompt with
`"C:\Program Files\PaperCut Hive\unins000.exe" /VERYSILENT`. Remove the line from `C:\Admin\Others\userlogin.bat` and, if wanted, the JSON. The client of each user
is uninstalled with `"%LOCALAPPDATA%\Programs\PaperCut Hive\unins000.exe" /VERYSILENT`, run as that
user.
