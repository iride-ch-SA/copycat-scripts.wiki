# Recipe: Drivers

```
cats install Drivers
cats install Drivers check
```

Installs the drivers this machine is actually missing, out of the packages kept in
`C:\Admin\Drivers`. It asks two questions before it installs anything — does any device still need a
driver, and is there something in the local library that fits *that* device — and installs only what
answers both. A package that fits no device of this machine is left where it is.

`check` does the two questions and stops: nothing is installed, and the report is the same.

A driver that asks for a restart before it is fully in charge does not restart the machine here:
[`cats resume`](cats-resume) is told that a restart is needed, and the chain this recipe is part of
orders it once it has written down what is left. Run by hand, outside a chain, nothing restarts.

## How it decides

**What needs a driver comes from Windows, not from a hardware list.** Every device that is present and
whose status is not `OK` is read, and its problem code decides: code `28`, the device with no driver
installed, is the plain case and the one behind every yellow mark in Device Manager. Codes that a
driver package cannot answer — the device is disabled, unplugged, or waiting for a restart — are
counted and named, not treated as work.

**What fits comes from the `.inf` files.** Every `.inf` under `C:\Admin\Drivers`, subfolders included,
is read and the hardware ids written in it are pulled out. An inf is relevant when one of its ids
matches an id of a device that needs one, the way Windows itself ranks them: the same id, or one of
the two cut short at a field boundary, so a package written for `PCI\VEN_8086&DEV_A0F0` serves a
device enumerating as `PCI\VEN_8086&DEV_A0F0&SUBSYS_89C61028&REV_11`.

The ids are read out of the whole file rather than by walking `[Manufacturer]` into its model
sections. The question asked is «does this package know about this device», not «which install
section would Windows pick» — that second one is pnputil's job, and pnputil is what installs.

Installation is `pnputil /add-driver <inf> /install`, one call per relevant package. The device state
is read back afterwards, so the console says how many of the devices are working now.

## The folder

`C:\Admin\Drivers` is the same folder the other driver recipes already write into:
[HPSA9](Recipe-HPSA9) leaves its SoftPaq in `C:\Admin\Drivers\HP`, [Nvidia](Recipe-Nvidia) its package
in `C:\Admin\Drivers\Nvidia`, and an operator adds whatever the machine needs — a vendor driver pack
unzipped there is enough, no layout is imposed.

**Only `.inf` packages can be installed unattended.** A vendor `.exe`, `.msi` or still-zipped archive
is named on the console when nothing else fits, because that is a package somebody has to run by
hand; the recipe never launches it.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | At least one driver was installed — with `check`, at least one relevant package is available |
| `1` | Every device already has a working driver; nothing to do |
| `2` | An installation failed, or the prompt was not elevated; the console names it |
| `3` | A device needs a driver and the library has nothing that fits it — fetch the package |

`3` is the one that asks for an operator: the machine is incomplete and the answer is not on it.

An elevated prompt is required to install: `pnputil` writes to the machine driver store. `check` reads
only, and a restart may be needed before a freshly installed driver is fully in charge — the recipe
says so when `pnputil` reports it.

## Implementation

`ps\driver-scan.ps1` — see [PowerShell helpers](PowerShell-Helpers). The recipe is a thin wrapper: the
device enumeration, the inf reading and `pnputil` live in PowerShell, where none of it has to be
quoted twice. Windows 10 1607 or later, for `pnputil /install`.
