# Recipe: Cats.Wildcat

```
cats clean Wildcat
cats clean Wildcat virtio
cats clean Wildcat gpu
```

Turns a machine just imaged from a Copy Cat template — built on a Proxmox VM — into a Wild Cat on real
hardware. Replaces the `wildcat-deploy` shortcut of [`cats clean`](cats-clean), which only removed the
VirtIO guest drivers.

The steps are not run one after the other inside the recipe: they are handed to
[`cats resume`](cats-resume) as a chain, so the machine can restart where it has to and carry on when an
administrator signs in again.

| # | Step | Why there |
|:--:|---|---|
| 1 | `cats install Drivers` | The drivers of the real hardware go in **first**, so the machine keeps a working network and disk driver once the VirtIO ones are gone |
| 2 | `cats update Scripts` | The latest recipes before the rest of the chain runs |
| 3 | `cats clean Wildcat virtio` | `winget uninstall RedHat.VirtIO`: the guest drivers the Proxmox image carries |
| 4 | `cats clean Wildcat gpu` | An Intel CPU or chipset gets `cats install inteldasa`, an NVIDIA card gets `cats install Nvidia`; neither is installed on a machine that has neither |
| 5 | `cats update Windows` | Everything else, run again after each restart until nothing is left |

**The order is the point.** Removing the VirtIO drivers before the real ones are installed leaves a
machine without a network or a disk driver.

**The hardware is detected here, not in the recipes it calls.** `inteldasa` is a winget shortcut with no
hardware check of its own — it would install on an AMD machine — and `Nvidia` stops by itself without a
card, but with an error that would be noise in the middle of a chain. `Win32_Processor.Manufacturer` and
`Win32_VideoController.Name` are read with `Get-CimInstance` and the two installs are asked for only when
they apply.

**Why the dispatchers and not the recipes directly**: `inteldasa` and `Windows` are not recipes, they are
shortcuts that live inside `cats-install.bat` and `cats-update.bat`. Going through the dispatcher keeps
one source of truth for them.

## The two sub commands

`virtio` and `gpu` are steps of the chain that are not a `cats` verb of their own, so they are sub
commands of this recipe: a chain is made of things that can be typed after `cats` and picked up again
after a restart. Either can be run alone.

## Usage

```bat
cats clean Wildcat            :: the whole chain, restarts included
cats clean Cats.Wildcat       :: the same thing
cats clean Wildcat virtio     :: the VirtIO removal alone
cats clean Wildcat gpu        :: the Intel and NVIDIA detection alone
```

Run it from an **elevated** prompt, and sign in as an administrator after each restart: the task that
resumes the chain runs for the `Administrators` group.
