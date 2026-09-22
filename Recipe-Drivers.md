# Recipe: Drivers

```
cats install Drivers
cats install Drivers check

cats prepare Drivers
cats prepare Drivers check
cats prepare Drivers all
cats prepare Drivers force
cats prepare Drivers noinstall
cats prepare Drivers yes
cats prepare Drivers model <sku>
cats prepare Drivers max <mb>
cats prepare Drivers infpack
cats prepare Drivers noinfpack
```

`cats install Drivers` installs the drivers this machine is actually missing, out of the packages kept
in `C:\Admin\Drivers`. It asks two questions before it installs anything — does any device still need a
driver, and is there something in the local library that fits *that* device — and installs only what
answers both. A package that fits no device of this machine is left where it is.

`yes` installs what was fetched without asking: the prompt between the two has a default and a
thirty-second timeout, so a chain nobody is watching goes on by itself anyway — but thirty seconds of a
deployment spent on a question nobody will answer is thirty seconds wasted, and the console reads as if
it were waiting for somebody. In a chain the answer was decided when the chain was written.

`cats prepare Drivers` fills that library first, on an ASUS NUC: it reads the board model out of
SMBIOS, asks the ASUS catalogue what it has for that model, takes what this machine is missing, unpacks
it under `C:\Admin\Drivers\ASUS` and then offers to run the install above — because on a machine in
posa that is always what comes next. The offer defaults to yes after thirty seconds, so a chain nobody
is watching is not left waiting for a key.

`check` does the questions and stops: on `install` nothing is installed, on `prepare` nothing is
downloaded, and the report is the same.

## How install decides

**What needs a driver comes from Windows, not from a hardware list.** Every device that is present and
whose status is not `OK` is read, and its problem code decides: code `28`, the device with no driver
installed, is the plain case and the one behind every yellow mark in Device Manager. Codes that a
driver package cannot answer — the device is disabled, unplugged, or waiting for a restart — are
counted and named, not treated as work.

**What fits comes from the `.inf` files.** Every `.inf` under `C:\Admin\Drivers`, subfolders included,
is read and the hardware ids written in it are pulled out. An inf is relevant when one of its ids
matches an id of a device that needs one, the way Windows itself ranks them: the same id, or one of the
two cut short at a field boundary, so a package written for `PCI\VEN_8086&DEV_A0F0` serves a device
enumerating as `PCI\VEN_8086&DEV_A0F0&SUBSYS_89C61028&REV_11`.

**The ids that name only a vendor are not part of that question.** A device does not enumerate with the
id of its part alone: the bus driver hangs a ladder of compatible ids under it, and the last rung of the
PCI one is the vendor by itself. `PCI\VEN_8086` sits on every Intel device of the board, and every inf
that names any Intel part begins with those same twelve characters — so an id that stops at the vendor
matches everything and says nothing. Measured 2026-09-21 on a NUC15CRBC5: with those ids in the match,
442 of the 477 infs in the library were reported as fitting the same four devices, and `pnputil` was
handed every one of them.

**An extension package claims a device without being able to serve it.** An `.inf` with
`Class=Extension` — its own `ClassGuid`, an `ExtensionId` — adds settings on top of the package that
installs the driver, and has no driver of its own to give. It is installed when it matches, and it
never counts as covering anything. Measured 2026-09-22 on a NUC15CRBC5: `HdBusExt.inf` of the Intel
graphics package claims `PCI\VEN_8086&DEV_51CA`, which is that board's multimedia audio controller,
and was the only thing in the library claiming it; `pnputil` staged it, reported *driver package
updated on device, 0 added*, and the device stayed at problem 28 while `cats prepare Drivers` went
home saying every device was claimed. The base driver of that part, `IntcAudioBus.inf`, was inside the
family INF pack nobody had fetched — because the device counted as claimed.

**A package for another architecture is left alone.** `[Manufacturer]` is where an inf says what it can
be installed on, and one that decorates its model sections with `NTx86` alone has nothing to do here.
Without that test the x86 copy of the Intel chipset pack was staged on an x64 board.

The ids are read out of the whole file rather than by walking `[Manufacturer]` into its model sections.
The question asked is «does this package know about this device», not «which install section would
Windows pick» — that second one is pnputil's job, and pnputil is what installs.

Installation is `pnputil /add-driver <inf> /install`, one call per relevant package. The device state is
read back afterwards, so the console says how many of the devices are working now — not how many
packages were handed over.

**A package signed with an expired certificate is stepped over.** `pnputil` answers `0x800B0101` and
Windows will not stage it, whatever this recipe does: the only way in would be to turn the signature
enforcement of the machine off, which is not something a posa does. It is named on the console and the
run goes on. The three that met it on 2026-09-21 were an Intel DTT user interface marked
*DO NOT DISTRIBUTE* and two copies of a Wi-Fi special config that disables 802.11be — not a driver for
any device on the board.

## How prepare decides

**The model is the board, as SMBIOS spells it.** `Win32_BaseBoard.Product` is the key the catalogue
answers to — verified 2026-09-21: a NUC15CRBC5 answers to exactly that string, not shortened and not
translated into the kit name, because the kit is a *different* catalogue. `model <sku>` overrides it for
a board the catalogue lists under another name.

**What to fetch is narrowed by what is broken, and widened when the machine cannot say.** A device
Windows reports as `ERROR` or `UNKNOWN` is a candidate and its PnP class picks the catalogue groups
worth fetching; a device with no class at all — which is what an unknown device usually is — widens the
fetch to every driver group instead of narrowing it. The test is deliberately wider than the one
`install` uses: a false positive here costs a download, a false positive there would install a driver at
a device that did not ask for one.

**Then the library is read back, and that is what decides whether anything is still missing.** The same
matcher the install uses answers a second question: is every device served by something now? A device
that nothing can serve is the sign that the single packages of this catalogue do not hold its driver —
and an extension package claiming it does not make it served, see above.

**The size ceiling is applied to what the server says, not to what the catalogue publishes**, and only
to what is about to be fetched. The two
are not always the same: `Intel Graphics V101.5972` is published as 1.99 MB and the server answers a
`Content-Length` of 1 011 MB — a zip holding one nested zip with graphics 101.6452 inside, the same
driver the 948 MB Arc package carries. A deployment fetched both, some two gigabytes announced as one,
and the ceiling that exists to stop exactly that never saw them. Each package is now asked for its real
size with a `HEAD` before it is taken, and a figure that disagrees with the catalogue is printed as
both.

### The family INF pack

Next to the single packages, the catalogue of a model holds one archive of over a gigabyte with the
drivers of a whole NUC family in it. It is not fetched with the rest — a posa does not wait for that by
accident — but it is not optional either when it is the only thing that holds the driver of a device on
this board. So when the check above finds a device nothing claims, the pack is fetched, and the size
ceiling does not apply to it: at that point the gigabyte is not an accident, it is the answer.

`infpack` takes the pack **instead of** the single packages, not on top of them: on this catalogue that
is 1.11 GB against some 3.3 GB, and seven of the eleven single packages are the very version the pack
already carries. It is the form for one download and no more. It is *not* the form for the most recent
driver of every part, because neither side is a superset of the other — measured 2026-09-22 on a
NUC15CRBC5:

| Single package | In the pack | |
|---|---|---|
| SerialIO 30.100.2417.30, ITE 2.8.2, HIDEventFilter 2.2.2.10, DTT 9.0.11703, GNA 03.05.00.1578, Chipset 10.1.19913.8607, Bluetooth 23.160.0.9G | same version | 7 of 11 are redundant |
| ASUS System Control Interface **3.1.43.0** | 3.1.36.0 | the single one is newer |
| Intel Arc Graphics **32.0.101.6452** | 32.0.101.5972 | the single one is newer |
| «Intel Graphics V101.5972», which holds **101.6452** | 101.5972 | the single one is newer |
| Wi-Fi SBHWFW01258 **23.70.0.6G** | SBHWFW02365 **23.160.0.4G** | the **pack** is newer |

and SST audio, the I226 adapter, RST and CSME are in the pack and nowhere else in that catalogue.

`noinfpack` refuses the pack whatever is missing, for a posa on a line that cannot afford it. Asked
together, the refusal wins and the console says so.

This is not a nicety. Measured 2026-09-21 on a NUC15CRBC5: that model's catalogue has **no Audio group
at all**, and the driver of its multimedia audio controller — Intel Smart Sound Technology — exists
there only inside `NUC15CR_RPL-R_Driver_INF_Pack_ww45-2025`, together with Intel RST, the I226 network
adapter and CSME. Without the fallback the machine ends its posa without audio, and the console says
every package was installed.

## Several passes, not one

**A driver in charge changes what the machine is.** A bus — SerialIO, SMBus, the audio controller,
the CNVi radio — enumerates its children only once its own driver runs, so devices appear *during* the
run that were not there when it started, and a scan that looks once never sees them. Measured
2026-09-22 on a NUC15CRBC5: a run ended with *1 of 1 device(s) are working now*, and a Bluetooth device
turned up afterwards whose driver was already in the library and had never been staged, because nothing
had claimed it at the one moment the machine was looked at.

So the recipe repeats: enumerate, match, install what has not been tried yet, and look again. It stops
by itself as soon as a pass finds nothing new to install — normally the second one — and a device that
turned up halfway through is named *appeared during this run*. The ceiling is four passes, and it only
bounds a machine that would never settle; a package already handed to `pnputil` in the same run is
never handed to it twice.

The `.inf` files are read once and kept for the whole run, so the extra passes cost one device
enumeration each, not another thousand file reads.

## The restart

A driver that asks for a restart before it is fully in charge does not restart the machine here:
[`cats resume`](cats-resume) is told that a restart is needed **and that this step has to run once
more**, and the chain this recipe is part of orders the restart once it has written down what is left.
Run by hand, outside a chain, nothing restarts and the machine is left for the operator.

The restart is a different matter from the passes above, and keeps its own path: what is waiting for a
restart cannot be enumerated in this run at all, so the passes end there and the machine is handed to
[`cats resume`](cats-resume), which restarts it and runs the recipe again. `pnputil` asks for the
restart on the chipset packages; the extension infs — `DmaSecExtension`, `dtt_ext`, `PieExtension` —
sit on top of a base driver and take effect at the re-enumeration. What the machine is missing after
the restart is not necessarily a shorter list than before it.

**The restart is asked for even when a package failed to install**, because a restart pending is not a
verdict on the run, it says the run is not over. Until 2026-09-21 the failure was read first, and three
packages signed with an expired certificate were enough to swallow the restart request and end the chain
with five devices of six working.

## The folder

`C:\Admin\Drivers` is the same folder the other driver recipes already write into:
[HPSA9](Recipe-HPSA9) leaves its SoftPaq in `C:\Admin\Drivers\HP`, [Nvidia](Recipe-Nvidia) its package
in `C:\Admin\Drivers\Nvidia`, `cats prepare Drivers` its packages in `C:\Admin\Drivers\ASUS`, and an
operator adds whatever the machine needs — a vendor driver pack unzipped there is enough, no layout is
imposed.

**Only `.inf` packages can be installed unattended.** A vendor `.exe`, `.msi` or still-zipped archive is
named on the console when nothing else fits, because that is a package somebody has to run by hand; the
recipe never launches it.

## Exit codes

`cats install Drivers`:

| Code | Meaning |
|---|---|
| `0` | A driver was installed and every device that needed one works now |
| `1` | Every device already has a working driver; nothing to do |
| `2` | An installation failed, or the prompt was not elevated; the console names it |
| `3` | A device is still without a driver and the library has nothing that fits it — fetch the package |

`3` is the one that asks for an operator: the machine is incomplete and the answer is not on it. With
`check` it is also the answer when a device has nothing here that claims it.

`cats prepare Drivers`:

| Code | Meaning |
|---|---|
| `0` | At least one package was added to the library |
| `1` | There was nothing to add: no device needs a driver, or the library already has it |
| `2` | A download, a hash or an unpacking failed; the console names it |
| `3` | This is not an ASUS board, or the catalogue has no entry for the model |

A device left unclaimed after the whole of `prepare` is named on the console but does not change the
code: what was asked for there was to fill the library, and `cats install Drivers` is the step that
reports a device without a driver.

An elevated prompt is required to install: `pnputil` writes to the machine driver store. `check` reads
only.

## Implementation

`ps\driver-scan.ps1`, `ps\asus-driver-fetch.ps1` and the library they share, `ps\lib-driver-ids.ps1` —
see [PowerShell helpers](PowerShell-Helpers). The recipe is a thin wrapper: the device enumeration, the
inf reading, the catalogue and `pnputil` live in PowerShell, where none of it has to be quoted twice.
Windows 10 1607 or later, for `pnputil /install`; unpacking uses `tar.exe`, in Windows since 10 1803,
because it is the only one of the three ways that survives a path longer than 260 characters.
