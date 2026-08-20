# Recipe: Nvidia

```
cats install nvidia
cats install nvidia "NVIDIA RTX PRO 2000 Blackwell"
```

Downloads the current **full package** NVIDIA display driver for the GPU physically present in this
machine, starts the installer, and then installs **NVIDIA App**, which that package does not carry.

**The driver is attended**: the wizard is driven by the operator, the same arrangement as
[HPSA9](Recipe-HPSA9), and nothing is passed to the installer so it opens NVIDIA's own interface.
**The App is silent**, because its setup has nothing to choose.

**Field-tested and working, 2026-08-20**, on a laptop with an NVIDIA RTX PRO 2000 Blackwell
Generation Laptop GPU: detection, lookup, download and hand-over to the NVIDIA wizard all pass on
Windows, and the operator reported the full output of the working run. What is proven is the recipe
end to end, not any single step in isolation.

**The NVIDIA App branch is not proven.** On that machine the App was already installed, so the recipe
reported it and stopped there — which is the branch that ran, not the one that installs. Its lookup
does answer correctly (`11.0.8.299`, checked against the live product page on 2026-08-20); the
download and the silent install have never run on a machine that needed them.

It took three fixes to get there, and a fourth correction to what the recipe *promises*. All four are
worth knowing because they can recur elsewhere:

- **The first run failed with a generic message**, because the recipe read PowerShell's standard
  output and nothing else — the error PowerShell wrote to standard error reached nobody, so the recipe
  could only say that the lookup returned no package, never why. Fixed by folding standard error into
  `lookup.log` and printing it on failure (see [When it fails](#when-it-fails)).
- **The real cause, once visible, was a parse error**, not the network and not the lookup service:
  `"$Psid:"` inside an expandable string is a drive-qualified variable reference, not the variable
  followed by a colon, so `ps\nvidia-driver-lookup.ps1` never compiled and not one of its lines ran.
  Fixed with `${Psid}`. Any `$var:` inside a double-quoted PowerShell string has the same defect.
- **The closing line came out as raw escapes** on the working run — `←[36mRECIPE    : Driver version
  now reported by Windows: ←[0m` — although the ESC byte was there and every other line was coloured.
  The line is the first thing printed after the NVIDIA wizard, and a graphical installer is free to
  leave the console's virtual-terminal mode off when it returns. The next `powershell` call turns it
  back on, which is why the `DONE` lines after it were fine again. Fixed by colouring the two
  post-installer lines with `Write-Host -ForegroundColor`, which paints through the console API and
  does not depend on that mode (see [Colours](Writing-a-recipe#colours)).
- **What it promised was wrong.** The recipe told the operator to keep *NVIDIA App and NVIDIA Control
  Panel* selected in the wizard. The wizard does not offer the App: the package carries the display
  driver and the Control Panel, and the machine came out of the working run without the App. The line
  now names the Control Panel only, and the App is installed by the recipe as a step of its own.

## What it does

1. Creates `C:\Admin\Drivers\Nvidia` if missing.
2. Runs `ps\nvidia-driver-lookup.ps1`, which detects the GPU, works out its NVIDIA product series and
   asks NVIDIA for the current package. It prints `KEY=VALUE` lines the recipe reads back.
3. Stops with exit `2` and downloads nothing if the GPU cannot be detected, its series is unknown, or
   the lookup service returns no package. The message names the GPU it saw, and the whole lookup output
   is printed and kept in `C:\Admin\Drivers\Nvidia\lookup.log`.
4. Downloads the package to `C:\Admin\Drivers\Nvidia\<version>-<variant>.exe` — the file name NVIDIA
   serves, not a fixed one — unless that file is already there.
5. Runs it with no switch, so the NVIDIA wizard drives the installation.
6. Prints the driver version Windows reports afterwards, through PowerShell rather than escape
   sequences. That is information for whoever is at the screen, not a verdict: a driver change may
   need a restart before Windows reports it.
7. Checks whether NVIDIA App is already installed — an uninstall entry named `NVIDIA App*` in either
   registry view, or `%ProgramFiles%\NVIDIA Corporation\NVIDIA app\CEF\NVIDIA app.exe` on disk — and
   stops there if it is, **printing which of the two it found** and, for the registry entry, its
   version. A bare “already installed” is not evidence, and on 2026-08-20 it was not enough to tell
   whether the App had really been installed between two runs.
8. Runs `ps\nvidia-app-lookup.ps1` otherwise, downloads the installer it names into the same
   `C:\Admin\Drivers\Nvidia` folder and runs it with `-s -noreboot`, so it needs nobody at the screen.
9. Runs the presence check again and reports on *that*, not on the exit code — HPSA9 precedent. If the
   App is not there the recipe says so, names what the setup returned, and points at the file on disk
   for a manual run.

The optional second argument is the GPU model, and it exists for the machine whose adapter Windows
cannot name yet — which is exactly the machine that has no driver. It is accepted only when it looks
like an NVIDIA model name, because `cats install` passes the *next package on the command line* as this
argument: `cats install nvidia chrome` must not be read as a GPU named "chrome".

## Why it is built this way

**The version is not hardcoded, because it cannot be.** NVIDIA publishes no evergreen URL: every driver
lives under its own version-numbered path. Pinning one would go stale the way the HPSA9 SoftPaq number
does, and that number has to be bumped by hand precisely because HP offers nothing to ask.

**NVIDIA does offer something to ask.** The driver lookup service behind the nvidia.com download page
answers with the download URL itself, so the recipe never assembles a URL — it reads one:

```
https://gfwsl.geforce.com/services_toolkit/services/com/nvidia/services/AjaxDriverService.php
    ?func=DriverManualLookup&psid=<series>&pfid=<model>&osID=<os>&dch=1&isWHQL=1&dltype=-1...
```

**One package serves a whole family.** Every current professional board, desktop and notebook alike, is
served by a single `quadro-rtx-desktop-notebook` file; the GeForce line by one `desktop` file and one
`notebook` file. So the recipe does not have to identify the exact board to pick the right download —
it has to identify the *family*, and whether the machine is a notebook.

**`pfid` may be left empty**, and then the service answers for the series. The script still resolves it
when it can, from NVIDIA's own product list, so that an older GPU gets the branch that still supports
it rather than the newest one the series has.

**Driver-only and network-installer variants are rejected.** The recipe exists to bring the full
package; a driver-only file would leave the machine without the NVIDIA Control Panel.

**NVIDIA App is a second installation, and it has to be.** The full package does not carry it — the
working run of 2026-08-20 left the machine with the driver and the Control Panel and no App — so the
recipe fetches it separately. The Microsoft Store does list it, product `XP8CLZL93F5Z4P`, but that
listing is **not an MSIX**: it has no package family name and its installer type is `WPM`, a pointer to
the very same Win32 setup NVIDIA publishes. There is therefore nothing to provision the way
[HPSA9](Recipe-HPSA9) is provisioned.

**“For all users” comes for free.** The App setup is NVI2, the same installer framework as the driver,
and NVI2 installs per machine — `Program Files`, `HKLM`, services. There is no per-user variant to
avoid.

**The App version is read, not pinned**, same principle as the driver: every build lives under
`https://us.download.nvidia.com/nvapp/client/<version>/NVIDIA_app_v<version>.exe` and the official
product page carries the URL of the current one. If NVIDIA reshapes that page the recipe fails loudly
rather than falling back to a version frozen in the file, which would install a stale App for as long
as nobody noticed.

**The App step is silent while the driver step is attended.** The driver wizard is attended because the
operator chooses what the driver installs; the App wizard has nothing to choose. Dropping `-s
-noreboot` from `Nvidia.bat` makes it attended too.

## Verified

Run end to end on Windows on 2026-08-20 (see above). Checked against the live service the same day:

| Series | psid | Answer |
|---|---|---|
| NVIDIA RTX PRO, notebook | 134 | `596.86-quadro-rtx-desktop-notebook-win10-win11-64bit-international-dch-whql.exe` |
| NVIDIA RTX PRO, desktop | 132 | the same file |
| NVIDIA RTX, Quadro RTX (122, 124, 109, 116) | | the same file |
| GeForce, desktop (131, 127, 120, 107, 112) | | `610.88-desktop-win10-win11-64bit-international-dch-whql.exe` |
| GeForce, notebook (133, 129, 123, 111, 115) | | `610.88-notebook-win10-win11-64bit-international-dch-whql.exe` |

The model lookup was checked to match Windows' adapter name against NVIDIA's product name across the
wording difference: `NVIDIA RTX PRO 2000 Blackwell Generation Laptop GPU` as Windows names it resolves
to `NVIDIA RTX PRO 2000 Blackwell Laptop GPU`, `pfid` 1087.

## When it fails

The lookup runs into `C:\Admin\Drivers\Nvidia\lookup.log`, standard error folded in, and the recipe
parses the file rather than the pipe. Three consequences worth knowing:

- **The log is the evidence.** A failure prints it on screen and leaves it on disk. It carries the
  detected GPU, the chassis form, the series and model ids, the exact lookup URL queried and, when
  something went wrong, the PowerShell error with its line number.
- **A failure always names itself.** The script traps any unforeseen terminating error and reports it as
  an `ERROR=` line, so it cannot die silently the way it did on the first field run.
- **The App lookup keeps its own log**, `C:\Admin\Drivers\Nvidia\nvapp-lookup.log`, read back the same
  way. A failure there is reported as a failure of the App only: by then the driver is installed, and
  the message says so.
- **The lookup can be run on its own** to see what it resolves, without downloading anything:

```
powershell -noprofile -executionpolicy bypass -command C:\Admin\Scripts\ps\nvidia-driver-lookup.ps1
```

## Known limits

- **`Quadro` boards older than Quadro RTX** (series 73 and 74) get no answer from the service without a
  model id, and the model list for those series is long and inconsistently named. If the lookup fails
  on such a machine, pass the model as the second argument or force the series by calling
  `ps\nvidia-driver-lookup.ps1 -Psid <id>` directly to read what it resolves.
- **A GPU whose series is not in the table stops the recipe** rather than downloading something
  plausible. Adding a series means one line in `ps\nvidia-driver-lookup.ps1`.
- **The lookup needs the network.** There is no offline path and no cached answer: the recipe reports
  the failure and installs nothing.
- **The packages are large** — 750 MB for the professional driver, 980 MB for GeForce — so the
  download is minutes, not seconds, on a normal line.
- **NVI2 refuses to install while a restart is pending**, and the driver above may well have left one.
  The App step then fails on its own presence check; the message says to restart and run the recipe
  again, which skips the driver download because the file is already on disk.
- **The App lookup depends on the shape of a web page**, not on a service with a contract. It is the
  weakest link in the recipe and it will break the day NVIDIA rewrites that page; it fails with a
  message that names the page.

## Updating and removing

Running the recipe again downloads the current package if the version changed and starts it: that is
also how a driver is updated. It never removes an older file from `C:\Admin\Drivers\Nvidia`, so the
folder accumulates versions and can be pruned by hand.

**NVIDIA App is skipped once it is present**, whatever its version: the recipe never updates it,
because the App updates itself. To force a reinstall, uninstall it first.

The driver itself is removed from Windows, not by this recipe — Apps & features, or NVIDIA's own
uninstaller. The same goes for the App.
