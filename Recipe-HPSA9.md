# Recipe: HPSA9

```
cats install HPSA9
```

Installs **HP Support Assistant 9** on HP hardware. The installation is **attended**: the recipe
prepares and starts the SoftPaq, the operator answers HP's wizard on screen.

## What it does

1. Creates `C:\Admin\Drivers\HP` if missing.
2. Downloads the SoftPaq to `C:\Admin\Drivers\HP\sp<number>.exe` if it is not already there — **the
   same file name it has on `ftp.hp.com`**. Exit `2` if the download produced nothing.
3. Warns if the HP Fusion service `HPSysInfoCap` is absent (`sc query`), **without stopping**: the
   judgement belongs to the operator in front of the screen.
4. Runs the SoftPaq **as HP ships it** — no switch, no extraction step — and waits for it to return.
5. Verifies with PowerShell that `AD2F1837.HPSupportAssistant` is really provisioned
   (`Get-AppxProvisionedPackage -Online` plus `Get-AppxPackage -AllUsers`). If not, it prints the exit
   code, translates it, points at the log and exits `2`.

HPSA 9 is a **packaged app**, not a classic installation: it appears at the **next user logon**, not
immediately.

## Do not reintroduce: rename, or a two-step run

Until 2026-08-13 the recipe extracted the SoftPaq with `/s /e /f` and ran the extracted `Setup.exe`.
On a deployed machine that setup refused the machine with *"this version of HP Support Assistant seems
to be incompatible with the operating system in use"* — reproduced in the field. The SoftPaq does not
tolerate being split into extraction plus execution, and the file must keep its original name. One
step, original name; this is also what HP documents ("double-click and follow the on-screen
instructions").

## Keeping the version current

The URL is pinned to a SoftPaq number, not to a stable vendor path, because HP retires and supersedes
SoftPaq numbers. The number lives in **one place** at the top of the recipe:

```bat
set HPSA_SP=173774
```

The ftp directory block (`sp173501-174000`), the URL and the file name are all computed from it, so a
machine that already downloaded an older SoftPaq does pick up the new one. `sp173774` is HPSA 9.54.3.0,
effective 2026-07-07.

**"Always the latest version" is not automatable, as things stand**: `ftp.hp.com` exposes no directory
listing, the HP Image Assistant reference files do not carry HPSA, and no evergreen URL answers. The
SoftPaq page states which number it supersedes, never its successor — the chain only runs backwards.
Bumping `HPSA_SP` is therefore a human act: read the current version from
<https://support.hp.com/us-en/help/hp-support-assistant>.

There is **no per-Windows-version download**: one SoftPaq covers Windows 10 32/64-bit and Windows 11
23H2, 24H2 and 25H2, and the architecture is selected inside the `.appxbundle` by DISM. There is also
**no winget fallback**: HP Support Assistant has no manifest in `microsoft/winget-pkgs`.

## What is inside the SoftPaq, and why the exit code is not trusted

`InstallHPSA.exe` is a .NET launcher that calls `DISM /Online /Add-ProvisionedAppxPackage` on the
`.appxbundle`. `Setup.exe` is a thin wrapper next to it: it verifies the signature of the launcher,
checks .NET 4.5, looks for `-s` or `/s` on its own command line — without which it runs **attended** —
and then starts the launcher. The recipe calls neither directly: the SoftPaq unpacks itself and chains
them as HP intends.

The launcher checks its preconditions **before** showing anything and refuses with a negative code:

| Code | Meaning |
|---|---|
| `-5` | The HP Fusion services `HPSysInfoCap` / `HPAppHelperCap` are missing or not running |
| `-6` | An HPSA older than 8.8 is installed and cannot be upgraded |
| `-8`, `-9` | Unsupported Windows build or architecture |

**HPSA 9 does not install the Fusion services, it requires them.** HP factory images carry them; a
machine imaged from a Copy Cat template does not. That is why the recipe warns on `HPSysInfoCap` and
why it verifies the provisioned package instead of trusting an exit code — the code it sees is the
SoftPaq wrapper's, and shows a negative launcher code only if the wrapper forwards it.

Log to read either way: `system.sav\logs\HPSASetUpCpp.txt` on the system drive, written by `Setup.exe`.

## Requirements

An elevated console — `InstallHPSA.exe` is `requireAdministrator` — and 186 MB of download for the
current SoftPaq. Changing `HPSA_SP` makes every machine download the new file; the old one is left on
disk and is not removed by the recipe.
