# cats clean

```
cats clean <recipe|shortcut> [arguments]
```

Maintenance and reclamation. Two of these shortcuts are disruptive; they are marked below.

## Recipes

| Recipe | Effect |
|---|---|
| [Cats.Wildcat](Recipe-Cats.Wildcat) | `cats clean Wildcat` — the whole post-deploy chain of a machine imaged from a Copy Cat template, restarts included |
| [Drivers](Recipe-Drivers) | `cats clean Drivers` — empties `C:\Admin\Drivers`, the folder stays and the installed drivers are not touched; `cats clean Drivers list` names what it would remove |
| [Machine](Recipe-Machine) | `cats clean Machine` — the whole maintenance series of the machine itself: `disks`, `tmp`, `win-updates`, `dism-online`, `sfc`, the restart in the middle included |
| [Microsoft.Teams](Recipe-Microsoft.Teams) | `cats clean Microsoft.Teams` — removes every Teams on the machine, for every user |
| [Microsoft.Windows](Recipe-Microsoft.Windows) | `cats clean Microsoft.Windows` — Windows 11 workstations only: the consumer apps off for every user, the workplace settings in every profile and on the machine; `list` names what it would change |
| [User](Recipe-User) | `cats clean User <name> [ask\|random]` — new password, account enabled, no expiry |

## Shortcuts

| Shortcut | Effect |
|---|---|
| `disks` | `cleanmgr /sagerun:1` — the Disk Cleanup profile built by [`cats prepare Utils`](cats-prepare) — and then `Optimize-Volume -ReTrim` on **every** volume that can take it, not on `C:` alone. `cats clean disks list` says which volumes the retrim would take, runs no `cleanmgr` and removes nothing |
| `tmp` | Every log and every temporary file on the machine: `Windows\Temp` and the `Temp` of every profile, `Prefetch`, the Windows Update download cache, `Windows\Logs`, `System32\LogFiles`, `Panther` and `Sysprep\Panther`, the minidumps and `MEMORY.DMP`, the Windows Error Reporting queues, the crash dumps and `INetCache` of every profile, **the event logs that hold records**, and the recycle bin. `cats clean tmp list` says what it would free and removes nothing |
| `sfc` | `sfc /scannow` |
| `dism-online` | `DISM /Online` component store: `/AnalyzeComponentStore`, then `/StartComponentCleanup /ResetBase`, then `/RestoreHealth` |
| `network` | `ipconfig /release` + `/renew`, `/flushdns`, then every connection profile set to **Private** |
| `win-updates` | Stops `wuauserv` and `bits`, empties `%windir%\SoftwareDistribution`, restarts them — **a restart is needed afterwards**, and it is asked for, not ordered |
| `Windows` | The same as `cats clean Microsoft.Windows`, arguments included: `cats clean Windows list` |
| `itadmin` | New password for the `itadmin` account, via the `User` recipe, then its Downloads folder emptied after a `y` — `keep-downloads` leaves it, `clear-downloads` empties it without asking, and run by another account it is not touched. See [User](Recipe-User#the-downloads-folder-of-itadmin) |

**`cats clean win-updates` needs a restart, and asks for one rather than ordering it.** The Windows
Update store is built again at the next start, so the machine has to be restarted before it is used.
Inside a chain — `cats clean Machine` is one — the restart is ordered by [`cats resume`](cats-resume)
once it has written down what is left to do, and the series carries on by itself afterwards. Typed by
hand, outside a chain, nothing restarts: restart it yourself.

**`cats clean disks` ends with a retrim, and that is what gives space back on a virtual machine.**
`cleanmgr` deletes files: inside the guest the free space grows, on the host nothing moves — the blocks
stay allocated in the `vmdk`, the `vhdx` or the LUN until the guest says they are free. `Optimize-Volume
-ReTrim` is that message, and on a physical SSD it is the same operation, handing back to the drive the
blocks a delete only marked as free. The order matters: the files go first, the retrim second.

Which volumes it takes: every **fixed** NTFS or ReFS volume with a drive letter and a file system that
is not asking to be repaired. Removable drives, network drives, CD-ROMs, RAW, FAT32 and exFAT cannot
take the operation. Volumes with no drive letter — EFI, recovery, Microsoft reserved — are left out on
purpose: they are small, written once, and hold what the machine boots from. A volume whose storage
stack does not carry TRIM through — an old virtual controller, a RAID set, a device with no UNMAP —
refuses the retrim: it is reported, the others are done, and no setting of the machine changes it. On a
large volume the retrim takes its time.

**`cats clean dism-online` runs `/ResetBase`**, which discards superseded component versions: installed
updates can no longer be uninstalled after it. That is intended on a template, not always on a
customer machine.

**`cats clean network` sets every network profile to Private.** On a machine that is on a public
network this weakens the firewall profile. It exists because a freshly deployed machine often lands in
Public and then cannot be reached for support.

**Only the event logs that hold records are cleared.** The record count of every channel is read
first, so the number on the console is the number of logs that had something in them — some fifty on a
machine just installed, out of the twelve hundred channels Windows registers — and a second run in a
row answers *no event log holds any record*.

**The copy of cats the run is standing on is left where it is, and the console names it.** The shadow
copy under `%TEMP%` — see [the shadow copy](The-shadow-copy) — is made when the command starts, and the
sweep cannot remove the code it is executing. Everything else under that folder goes, the shadow copies
of earlier runs included.

**`cats clean tmp` is what a template gets before `sysprep`.** An image carries whatever is left in
the temporary folders, in the event logs and in the crash dumps into every machine deployed from it,
and none of it describes the machine that receives the image. It is safe on a customer machine too —
what it clears is regenerated — but the event logs go with it, so it is not to be run on a machine
whose logs are still wanted for a diagnosis.

It leaves alone what is somebody else's work: `C:\Admin`, `Windows.old`, `$WinREAgent` and the
component store, the last three being the work of `cats clean disks` and `cats clean dism-online`.
The copy of `cats` this very run reads its `.bat` files from lives under the temporary folder —
see [the shadow copy](The-shadow-copy) — and is passed to the helper as `-KeepPath` so that the sweep
does not delete the code that is running. Files in use by a running program stay where they are and
are counted in the report: a run after a restart takes them.

## Usage

```bat
cats clean itadmin              :: new random password for itadmin, shown once, then Downloads emptied after a y
cats clean itadmin ask          :: typed in instead of generated
cats clean itadmin keep-downloads   :: the password, and the Downloads folder left as it is
cats clean itadmin clear-downloads  :: the password, and the Downloads folder emptied without asking
cats clean User mario random
cats clean Microsoft.Teams   :: every Teams off the machine, for every user
cats clean Microsoft.Windows :: consumer apps off, workplace settings on, Windows 11 only
cats clean Microsoft.Windows list :: what it would change, nothing changed
cats clean Windows           :: the same, by its shortcut
cats clean disks             :: cleanmgr, then a retrim of every volume that takes one
cats clean disks list        :: which volumes the retrim would take, nothing removed
cats clean tmp                :: logs and temporaries out, before a sysprep
cats clean tmp list           :: what it would free, nothing removed
cats clean sfc
cats clean network
cats clean Drivers            :: the driver library emptied, installed drivers untouched
cats clean Drivers list       :: what it would remove, nothing removed
cats clean Wildcat            :: the post-deploy chain, restarts included
cats clean Wildcat vm         :: the same, for a Wild Cat that stays a Proxmox virtual machine
cats clean Machine            :: disks, tmp, win-updates, dism-online, sfc, restart included
```

`cats clean itadmin` is a guarded shortcut: it is skipped when the first parameter of the command was
the `User` recipe itself, so `cats clean User itadmin ...` is not executed twice.
