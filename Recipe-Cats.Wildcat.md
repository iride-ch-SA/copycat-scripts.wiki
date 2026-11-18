# Recipe: Cats.Wildcat

```
cats clean Wildcat
cats clean Wildcat vm
cats clean Wildcat virtio
cats clean Wildcat gpu
cats clean Wildcat restart
cats clean Wildcat rechain
cats clean Wildcat background
cats clean Wildcat autologon on|off
```

Turns a machine just imaged from a Copy Cat template — built on a Proxmox VM — into a Wild Cat on real
hardware. Replaces the `wildcat-deploy` shortcut of [`cats clean`](cats-clean), which only removed the
VirtIO guest drivers.

The steps are not run one after the other inside the recipe: they are handed to
[`cats resume`](cats-resume) as a chain, so the machine can restart where it has to and carry on by itself.
**The chain reaches its end unattended**: it signs itself back in at every restart it orders, and nobody
has to be in front of the machine between the first step and the last.

| # | Step | Why there |
|:--:|---|---|
| 1 | `cats clean Wildcat autologon on` | So the restarts below happen without a sign-in at each one. First, because the very next step can already ask for a restart |
| 2 | `cats install Drivers` | What the image already carries, installed before anything needs a network: **the network card is itself one of these drivers**, and until it is in there is no catalogue to ask and no git to pull |
| 3 | `cats update Scripts` | The newest recipes, now that there is a network |
| 4 | `cats clean Wildcat restart` | So that what follows runs on the recipes step 3 pulled — see below |
| 5 | `cats clean Wildcat rechain` | The rest of the chain is written again from the recipe step 3 pulled — see below |
| 6 | `cats clean Wildcat virtio` | Two removals, because they are two things: `winget uninstall RedHat.VirtIO` for the guest software, and the VirtIO **driver packages** out of the machine driver store, which uninstalling a program never touches |
| 7 | `cats prepare Drivers infpack yes` | The vendor catalogue: one download, the family INF pack rather than a dozen single packages, installed without waiting for an answer nobody is there to give |
| 8 | `cats clean Wildcat gpu` | An Intel CPU or chipset gets `cats install inteldasa`, an NVIDIA card gets `cats install Nvidia`; neither is installed on a machine that has neither. **After** the catalogue, not before: the pack carries the Intel graphics driver, and Intel DSA has less to find when it is already in |
| 9 | `cats clean Wildcat restart` | The drivers just installed take charge, and what hangs off them is enumerated |
| 10 | `cats install Drivers` | What that enumeration brought up |
| 11 | `cats update Windows` | Everything else, run again after each restart until nothing is left |
| 12 | `cats install Drivers` | Once more: Windows Update installs drivers of its own and brings devices up with them, and a pass with nothing to do says so and costs one enumeration |
| 13 | [`cats clean Microsoft.Windows`](Recipe-Microsoft.Windows) | The consumer apps off and the workplace settings on. **After** Windows Update, so nothing an update brings back is left behind; **before** the restart of the rename, at which the settings of the signed-in user and fast startup take effect. On anything but Windows 11 it refuses with an error and the chain carries on |
| 14 | `cats prepare Machine` | The random name, which takes effect at the restart it asks for |
| 15 | `cats create Machine` | The hardware identifier, taken after that last restart, on the machine as it will be delivered |
| 16 | `cats clean Wildcat background` | The wallpaper, drawn on a machine that by now carries its final name |
| 17 | `cats clean Wildcat autologon off` | The last act, always: the machine stops signing itself in |

**The order matters.** Removing the VirtIO drivers before the real ones are installed leaves a machine
without a network or a disk driver, and every step from 3 on needs the network that step 2 is there to
give.

**Steps 4 and 5 are what make step 3 count**, and they answer two different problems.

**The restart is about the recipes.** A run of cats reads its `.bat` files from a copy under `%TEMP%`
— see [the shadow copy](The-shadow-copy) — and that copy is made once, by the process that opens the
chain, so every step reads the recipes as they were when the chain started. A restart ends that
process: the scheduled task starts `cats-resume.bat` afresh and it copies the installation again, so
the steps after the restart run on what step 3 pulled.

**`rechain` is about the chain itself**, which a restart does not fix. The list of steps is written
into the marker **whole** when the chain is opened: a machine whose `C:\Admin\Scripts` was old at that
moment walks the old list to its end, so a step added to this recipe since never runs and nothing says
so. Step 5 hands [`cats resume rechain`](cats-resume) the tail of the chain as the recipe has it
*after* the restart, and that is written over what is left in the marker. When nothing changed it
writes the same list back, which costs one line of console.

That is why the chain is declared in two halves inside the recipe: `WC_HEAD` is what has to run with
the code the machine started with — the network card, the pull, the restart — and `WC_TAIL` is what
`rechain` replaces itself with. The two are one chain.

**And opening the chain pulls first.** `cats clean Wildcat` updates the installation and starts itself
again once, so the list written into the marker comes from the current recipe whenever the machine has
a network. With no network the pull fails, the chain opens on the code that is there, and step 5
catches up after the restart.

**Step 6 wants a network**, which is why it is not first. On a board that is not an ASUS NUC the step
says so and the chain carries on: a step that fails does not stop the ones after it.

**Steps 8 and 9 catch the devices born from another driver.** A bus enumerates its children only once
its own driver runs; `cats install Drivers` looks several times within one run, and a device that
appears only after a restart is caught by the pass that follows it.

**The hardware is detected here, not in the recipes it calls.** `inteldasa` is a winget shortcut with no
hardware check of its own — it would install on an AMD machine — and `Nvidia` stops by itself without a
card, but with an error that would be noise in the middle of a chain. `Win32_Processor.Manufacturer` and
`Win32_VideoController.Name` are read with `Get-CimInstance` and the two installs are asked for only when
they apply.

**Why the dispatchers and not the recipes directly**: `inteldasa` and `Windows` are not recipes, they are
shortcuts that live inside `cats-install.bat` and `cats-update.bat`. Going through the dispatcher keeps
one source of truth for them.

## The automatic logon

The chain restarts the machine several times — two restarts of its own plus whatever the drivers and
Windows Update ask for — and without an automatic logon each one waits for an administrator to sign in.
Step 1 switches it on with [`set-autologon.ps1`](PowerShell-Helpers) and step 17, the last of the
chain, switches it off. In between, [`cats resume`](cats-resume) **asserts it again before every
restart it orders**, so a dozen restarts are a dozen assertions rather than one that has to survive
them all. Only a chain that carries its own `autologon off` gets this: a chain that never asked for an
automatic logon — `cats clean Machine` — does not find itself signing the machine in.
[`cats resume`](cats-resume) switches it off as well **whenever a chain ends**, however it ends:
finished, cancelled, or stopped at the restart ceiling. A machine must not leave for a client signing
itself in as an administrator, so the switch-off is in both places.

**The account is `itadmin`,** and the password is the one in `config\autounattend.xml`: the default
every machine starts from after a deploy. The helper reads it from that file rather than carrying a
copy of it.

**No password is changed by the chain.** Changing the `itadmin` password is the last step of the
**deployment procedure**, which goes on after this chain has finished and includes whatever is
particular to the client. It is done by hand: the operator runs `cats clean User itadmin random`, reads
the new password and files it, and is then asked whether to empty the Downloads folder of `itadmin`
([User](Recipe-User#the-downloads-folder-of-itadmin)). A generated password set by a chain nobody is watching cannot be read
back.

**Best effort by construction.** Autologon does not verify the credentials it is given, and Exchange
ActiveSync password policies make Windows ignore the configuration altogether. If the logon does not
happen, nothing is lost: the chain waits for an administrator to sign in, exactly as it did before this
step existed. The helper always reads the registry back after enabling, so the console says which of
the two happened.

## The name and the identifier

The rename takes effect at the restart it asks for, and a stored automatic logon carries a machine name
with it. `set-autologon.ps1` therefore writes the name the machine will have **after** the next restart,
read from `HKLM\SYSTEM\CurrentControlSet\Control\ComputerName\ComputerName`; with no rename pending
that is the name it already has. So the machine signs itself in under its new name and the last three
steps run unwatched.

The identifier is taken after that last restart, on the machine as it will be delivered. It does not
depend on the name: `hid-generator.ps1` hashes the BIOS serial, the processor id, the MAC addresses of
the physical adapters and the serial numbers of the memory modules and the disks. What matters is that
it is taken at the end, not that it follows the rename.

## Taking VirtIO out means two things

`winget uninstall RedHat.VirtIO` removes the guest software; the driver packages staged in the machine
driver store — `netkvm`, `viostor`, `vioscsi`, `balloon`, `vioserial` and the rest — are pnputil's, and
uninstalling a program does not remove them. [`remove-virtio.ps1`](PowerShell-Helpers) takes those out
of the store.

It removes only packages whose provider is Red Hat, only third-party ones — an inbox driver is never a
candidate — and **never one a present device is running on**: the inf each device runs on is read from
the device, and a package on that list is named and left alone, which keeps a machine still running on
the Proxmox image standing. No `/force`, so a package pnputil refuses to remove stays.

## A Wild Cat that stays a virtual machine

On a Proxmox virtual machine the VirtIO drivers are the disk, the network and the guest agent the
machine runs on. `cats clean Wildcat vm` is the chain for it: the same chain without what is for real
hardware only.

| Left out | Why |
|---|---|
| `clean Wildcat virtio` | It would take out the drivers the machine stands on |
| `prepare Drivers infpack yes` | It reads the vendor catalogue of a board a virtual machine does not have |
| Intel DSA, in `clean Wildcat gpu` | The processor is the host's and the chipset is emulated: there is nothing for it to look after |

NVIDIA stays: a GPU passed through to the guest is a real card and wants its driver. Step 5 is
`clean Wildcat rechain vm`, so the tail written again after the restart is the one of this form.

Typing the plain form on a virtual machine is the easy mistake, so the recipe looks for itself. A QEMU or
KVM machine is recognised by the SMBIOS Proxmox hands the guest — manufacturer `QEMU`, model
`Standard PC` — and there `virtio` refuses and removes nothing, whoever typed it, `gpu` skips Intel DSA,
and opening the plain chain prints a warning naming `vm`. Opening `vm` on a machine that does not look
virtual warns the other way. The chain is never switched for the operator: which one runs is what was
typed. A virtual machine with SMBIOS values written by hand is not recognised, and is taken for real
hardware, as before. Both forms open with the same origin, so opening one over what is left of the other
replaces it without a question.

## The sub commands

`virtio`, `gpu`, `restart`, `rechain`, `background` and `autologon` are steps of the chain that are not
a `cats` verb of their own, so they are sub commands of this recipe: a chain is made of things that can be typed after `cats` and picked up
again after a restart. Any of them can be run alone.

`restart` is a step whose whole work is to end the run: it calls `cats-resume request`, which writes the
flag and returns. The restart is `cats-resume`'s to order, so outside a chain nothing happens at all.

## Usage

```bat
cats clean Wildcat            :: the whole chain, restarts included
cats clean Cats.Wildcat       :: the same thing
cats clean Wildcat vm         :: the chain for a Wild Cat that stays a Proxmox virtual machine
cats clean Wildcat virtio     :: the VirtIO removal alone
cats clean Wildcat gpu        :: the Intel and NVIDIA detection alone
cats clean Wildcat restart    :: ask for a restart and nothing else
cats clean Wildcat rechain    :: rewrite the rest of the chain from this recipe
cats clean Wildcat background :: apply the wallpaper and nothing else
cats clean Wildcat autologon on   :: switch the automatic logon on, for itadmin
cats clean Wildcat autologon off  :: and off again
```

Run it from an **elevated** prompt. Nothing else is asked of the operator: the machine signs itself in
after each restart and the task that resumes the chain runs for the `Administrators` group.
