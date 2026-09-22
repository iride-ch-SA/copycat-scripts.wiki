# Recipe: Cats.Wildcat

```
cats clean Wildcat
cats clean Wildcat virtio
cats clean Wildcat gpu
cats clean Wildcat restart
cats clean Wildcat autologon on|off
```

Turns a machine just imaged from a Copy Cat template — built on a Proxmox VM — into a Wild Cat on real
hardware. Replaces the `wildcat-deploy` shortcut of [`cats clean`](cats-clean), which only removed the
VirtIO guest drivers.

The steps are not run one after the other inside the recipe: they are handed to
[`cats resume`](cats-resume) as a chain, so the machine can restart where it has to and carry on when an
administrator signs in again.

| # | Step | Why there |
|:--:|---|---|
| 1 | `cats clean Wildcat autologon on` | So the restarts below happen without a sign-in at each one. First, because the very next step can already ask for a restart |
| 2 | `cats install Drivers` | What the image already carries, installed before anything needs a network: **the network card is itself one of these drivers**, and until it is in there is no catalogue to ask and no git to pull |
| 3 | `cats update Scripts` | The newest recipes, now that there is a network |
| 4 | `cats clean Wildcat restart` | So that what follows runs on the recipes step 3 pulled — see below |
| 5 | `cats clean Wildcat virtio` | Two removals, because they are two things: `winget uninstall RedHat.VirtIO` for the guest software, and the VirtIO **driver packages** out of the machine driver store, which uninstalling a program never touches |
| 6 | `cats prepare Drivers infpack yes` | The vendor catalogue: one download, the family INF pack rather than a dozen single packages, installed without waiting for an answer nobody is there to give |
| 7 | `cats clean Wildcat gpu` | An Intel CPU or chipset gets `cats install inteldasa`, an NVIDIA card gets `cats install Nvidia`; neither is installed on a machine that has neither. **After** the catalogue, not before: the pack carries the Intel graphics driver, and Intel DSA has less to find when it is already in |
| 8 | `cats clean Wildcat restart` | The drivers just installed take charge, and what hangs off them is enumerated |
| 9 | `cats install Drivers` | What that enumeration brought up |
| 10 | `cats update Windows` | Everything else, run again after each restart until nothing is left |
| 11 | `cats install Drivers` | Once more: Windows Update installs drivers of its own and brings devices up with them, and a pass with nothing to do says so and costs one enumeration |
| 12 | `cats clean Wildcat autologon off` | From here on the machine asks for a sign-in again |
| 13 | `cats prepare Machine` | The random name, which takes effect at the restart it asks for |
| 14 | `cats create Machine` | The hardware identifier, written on the machine as it will be delivered |

**The order is the point.** Removing the VirtIO drivers before the real ones are installed leaves a
machine without a network or a disk driver, and every step from 3 on needs the network that step 2 is
there to give.

**Step 4 is not a formality.** A run of cats reads its `.bat` files from a copy under `%TEMP%` — see
[the shadow copy](The-shadow-copy) — and that copy is made **once**, by the process that opens the
chain. Every step of the chain therefore reads the recipes as they were *before* step 3 pulled. Only a
restart ends that process: the scheduled task then starts `cats-resume.bat` afresh, and it copies the
installation again. Without step 4, step 3 updates the disk and changes nothing about the run that
asked for it.

**Step 6 wants a network**, which is why it is not first, and it is the one-download form: the family
INF pack instead of the single packages. On a board that is not an ASUS NUC the step says so and the
chain carries on — a step that fails does not stop the ones after it.

**Steps 8 and 9 are the answer to a device that is born from another driver.** A bus enumerates its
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

## The automatic logon

A chain of twelve steps restarts the machine several times — two of its own plus whatever the drivers
and Windows Update ask for — and each restart used to wait for an administrator to sign in. Step 1
switches the Windows automatic logon on with
[`set-autologon.ps1`](PowerShell-Helpers), step 12 switches it off, and
[`cats resume`](cats-resume) switches it off as well **whenever a chain ends**, however it ends:
finished, cancelled, or stopped at the restart ceiling. A machine that leaves for a client signing
itself in as an administrator is the one outcome of this that would really matter, so the switch-off
does not live in a single place.

**The account is `itadmin` and its password is not a secret here.** It is the one in
`config\autounattend.xml`, in the repository on purpose: it is the default every machine starts from
after a deploy. The helper **reads it from that file** rather than carrying a copy, because a
credential written in two places is a credential that will disagree with itself.

**The password change is the last step of the procedure, it is manual, and it must stay manual.** A
generated password set by a chain nobody is watching is a password nobody can read back, and the
machine is then lost for good. Nothing in this chain changes any password: the operator runs
`cats clean User itadmin random` at the end, reads the new password and files it.

**Best effort by construction.** Autologon does not verify the credentials it is given, and Exchange
ActiveSync password policies make Windows ignore the configuration altogether. If the logon does not
happen, nothing is lost: the chain waits for an administrator to sign in, exactly as it did before this
step existed. The helper always reads the registry back after enabling, so the console says which of
the two happened.

## Why the name and the identifier are last, and in that order

**The rename wants a restart, and it comes after the automatic logon is off.** Not for tidiness: the
stored automatic logon carries the machine name as it was when it was configured, and a machine that
auto-signs-in right after its name changed underneath it is a machine that may sit at the logon screen
instead. With the automatic logon already off, the question does not arise. The operator signs in once
after that restart — the same visit in which they change the `itadmin` password by hand — and the last
step runs then.

**The identifier is computed last because that is when the machine is finished**, not because it
depends on the name: `hid-generator.ps1` hashes the BIOS serial, the processor id, the MAC addresses of
the physical adapters and the serial numbers of the memory modules and the disks, and **the machine
name is not among them**. `cats create Machine` before or after `cats prepare Machine` would produce
the same identifier. What is of substance is that it comes after the last restart, on the hardware as
it will be delivered.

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

`virtio`, `gpu`, `restart` and `autologon` are steps of the chain that are not a `cats` verb of their
own, so they are sub commands of this recipe: a chain is made of things that can be typed after `cats` and picked up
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
cats clean Wildcat autologon on   :: switch the automatic logon on, for itadmin
cats clean Wildcat autologon off  :: and off again
```

Run it from an **elevated** prompt, and sign in as an administrator after each restart: the task that
resumes the chain runs for the `Administrators` group.
