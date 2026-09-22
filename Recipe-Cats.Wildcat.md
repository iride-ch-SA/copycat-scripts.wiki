# Recipe: Cats.Wildcat

```
cats clean Wildcat
cats clean Wildcat virtio
cats clean Wildcat gpu
cats clean Wildcat restart
```

Turns a machine just imaged from a Copy Cat template — built on a Proxmox VM — into a Wild Cat on real
hardware. Replaces the `wildcat-deploy` shortcut of [`cats clean`](cats-clean), which only removed the
VirtIO guest drivers.

The steps are not run one after the other inside the recipe: they are handed to
[`cats resume`](cats-resume) as a chain, so the machine can restart where it has to and carry on when an
administrator signs in again.

| # | Step | Why there |
|:--:|---|---|
| 1 | `cats install Drivers` | What the image already carries, installed before anything needs a network: **the network card is itself one of these drivers**, and until it is in there is no catalogue to ask and no git to pull |
| 2 | `cats update Scripts` | The newest recipes, now that there is a network |
| 3 | `cats clean Wildcat restart` | So that what follows runs on the recipes step 2 pulled — see below |
| 4 | `cats clean Wildcat virtio` | Two removals, because they are two things: `winget uninstall RedHat.VirtIO` for the guest software, and the VirtIO **driver packages** out of the machine driver store, which uninstalling a program never touches |
| 5 | `cats prepare Drivers infpack yes` | The vendor catalogue: one download, the family INF pack rather than a dozen single packages, installed without waiting for an answer nobody is there to give |
| 6 | `cats clean Wildcat gpu` | An Intel CPU or chipset gets `cats install inteldasa`, an NVIDIA card gets `cats install Nvidia`; neither is installed on a machine that has neither. **After** the catalogue, not before: the pack carries the Intel graphics driver, and Intel DSA has less to find when it is already in |
| 7 | `cats clean Wildcat restart` | The drivers just installed take charge, and what hangs off them is enumerated |
| 8 | `cats install Drivers` | What that enumeration brought up |
| 9 | `cats update Windows` | Everything else, run again after each restart until nothing is left |
| 10 | `cats install Drivers` | Once more: Windows Update installs drivers of its own and brings devices up with them, and a pass with nothing to do says so and costs one enumeration |

**The order is the point.** Removing the VirtIO drivers before the real ones are installed leaves a
machine without a network or a disk driver, and every step from 2 on needs the network that step 1 is
there to give.

**Step 3 is not a formality.** A run of cats reads its `.bat` files from a copy under `%TEMP%` — see
[the shadow copy](The-shadow-copy) — and that copy is made **once**, by the process that opens the
chain. Every step of the chain therefore reads the recipes as they were *before* step 2 pulled. Only a
restart ends that process: the scheduled task then starts `cats-resume.bat` afresh, and it copies the
installation again. Without step 3, step 2 updates the disk and changes nothing about the run that
asked for it.

**Step 5 wants a network**, which is why it is not first, and it is the one-download form: the family
INF pack instead of the single packages. On a board that is not an ASUS NUC the step says so and the
chain carries on — a step that fails does not stop the ones after it.

**Steps 7 and 8 are the answer to a device that is born from another driver.** A bus enumerates its
children only once its own driver runs. `cats install Drivers` already looks several times within one
run, but a device that only appears after a restart is not in that run at all: measured 2026-09-22 on a
NUC15CRBC5, a Bluetooth device turned up whose driver was in the library and had never been staged,
because nothing claimed it at the moment the machine was looked at.

**The hardware is detected here, not in the recipes it calls.** `inteldasa` is a winget shortcut with no
hardware check of its own — it would install on an AMD machine — and `Nvidia` stops by itself without a
card, but with an error that would be noise in the middle of a chain. `Win32_Processor.Manufacturer` and
`Win32_VideoController.Name` are read with `Get-CimInstance` and the two installs are asked for only when
they apply.

**Why the dispatchers and not the recipes directly**: `inteldasa` and `Windows` are not recipes, they are
shortcuts that live inside `cats-install.bat` and `cats-update.bat`. Going through the dispatcher keeps
one source of truth for them.

## Taking VirtIO out means two things

`winget uninstall RedHat.VirtIO` removes the guest software. The driver packages it left staged in the
machine driver store — `netkvm`, `viostor`, `vioscsi`, `balloon`, `vioserial` and the rest — are
pnputil's, and uninstalling a program has never removed them. On real hardware nothing binds them and
they are inert, but *the guest drivers are out* is either true or it is not, so
[`remove-virtio.ps1`](PowerShell-Helpers) takes them out of the store as well.

It removes only packages whose provider is Red Hat, only third-party ones — an inbox driver is never a
candidate — and **never one a present device is running on**: the inf each device runs on is read from
the device, and a package on that list is named and left alone, which is what keeps a machine that has
not yet moved off the Proxmox image standing. No `/force`: pnputil refusing to remove a package in use
is the last guard, not an obstacle to work around.

## The three sub commands

`virtio`, `gpu` and `restart` are steps of the chain that are not a `cats` verb of their own, so they are
sub commands of this recipe: a chain is made of things that can be typed after `cats` and picked up
again after a restart. Any of them can be run alone.

`restart` is a step whose whole work is to end the run: it calls `cats-resume request`, which writes the
flag and returns. The restart is `cats-resume`'s to order, so outside a chain nothing happens at all.

## Usage

```bat
cats clean Wildcat            :: the whole chain, restarts included
cats clean Cats.Wildcat       :: the same thing
cats clean Wildcat virtio     :: the VirtIO removal alone
cats clean Wildcat gpu        :: the Intel and NVIDIA detection alone
cats clean Wildcat restart    :: ask for a restart and nothing else
```

Run it from an **elevated** prompt, and sign in as an administrator after each restart: the task that
resumes the chain runs for the `Administrators` group.
