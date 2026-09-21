# cats clean

```
cats clean <recipe|shortcut> [arguments]
```

Maintenance and reclamation. Two of these shortcuts are disruptive; they are marked below.

## Recipes

| Recipe | Effect |
|---|---|
| [Cats.Wildcat](Recipe-Cats.Wildcat) | `cats clean Wildcat` — the whole post-deploy chain of a machine imaged from a Copy Cat template, restarts included |
| [Microsoft.Teams](Recipe-Microsoft.Teams) | `cats clean Microsoft.Teams` — removes every Teams on the machine, for every user |
| [User](Recipe-User) | `cats clean User <name> [ask\|random]` — new password, account enabled, no expiry |

## Shortcuts

| Shortcut | Effect |
|---|---|
| `disks` | `cleanmgr /sagerun:1` — the Disk Cleanup profile built by [`cats prepare Utils`](cats-prepare) |
| `sfc` | `sfc /scannow` |
| `dism-online` | `DISM /Online` component store: `/AnalyzeComponentStore`, then `/StartComponentCleanup /ResetBase`, then `/RestoreHealth` |
| `network` | `ipconfig /release` + `/renew`, `/flushdns`, then every connection profile set to **Private** |
| `win-updates` | Stops `wuauserv` and `bits`, empties `%windir%\SoftwareDistribution`, restarts them — **then reboots** |
| `itadmin` | New password for the `itadmin` account, via the `User` recipe |

**`cats clean win-updates` reboots the machine.** It pauses for a key press first, so it is not
unattended, but the reboot is unconditional afterwards.

**`cats clean dism-online` runs `/ResetBase`**, which discards superseded component versions: installed
updates can no longer be uninstalled after it. That is intended on a template, not always on a
customer machine.

**`cats clean network` sets every network profile to Private.** On a machine that is on a public
network this weakens the firewall profile. It exists because a freshly deployed machine often lands in
Public and then cannot be reached for support.

## Usage

```bat
cats clean itadmin              :: new random password for itadmin, shown once
cats clean itadmin ask          :: typed in instead of generated
cats clean User mario random
cats clean Microsoft.Teams   :: every Teams off the machine, for every user
cats clean disks
cats clean sfc
cats clean network
cats clean Wildcat            :: the post-deploy chain, restarts included
```

`cats clean itadmin` is a guarded shortcut: it is skipped when the first parameter of the command was
the `User` recipe itself, so `cats clean User itadmin ...` is not executed twice.
