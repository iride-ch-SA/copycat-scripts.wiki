# Recipe: Nvidia

```
cats install nvidia
cats install nvidia "NVIDIA RTX PRO 2000 Blackwell"
```

Downloads the current **full package** NVIDIA display driver — NVIDIA App and NVIDIA Control Panel
included — for the GPU physically present in this machine, and starts the installer. **The recipe
downloads, it does not install**: the wizard is driven by the operator, the same attended arrangement
as [HPSA9](Recipe-HPSA9). Nothing is passed to the installer, so it opens NVIDIA's own interface.

**Field-tested and working, 2026-08-20**, on a laptop with an NVIDIA RTX PRO 2000 Blackwell
Generation Laptop GPU: detection, lookup, download and hand-over to the NVIDIA wizard all pass on
Windows. The confirmation is the operator's — the run was reported as working, no log was kept — so
what is proven is the recipe end to end, not any single step in isolation.

It took two fixes to get there, and a third for the closing line of its output. All three are worth
knowing because they can recur elsewhere:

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
package; a driver-only file would leave the machine without NVIDIA App and Control Panel.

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

## Updating and removing

Running the recipe again downloads the current package if the version changed and starts it: that is
also how a driver is updated. It never removes an older file from `C:\Admin\Drivers\Nvidia`, so the
folder accumulates versions and can be pruned by hand.

The driver itself is removed from Windows, not by this recipe — Apps & features, or NVIDIA's own
uninstaller.
