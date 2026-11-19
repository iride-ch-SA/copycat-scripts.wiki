# cats prepare

```
cats prepare <recipe|shortcut> [arguments]
```

Prepares the machine: folders, PATH, sign-in screen, prerequisites. Nothing here installs application
software — that is [`cats install`](cats-install).

## Recipes

| Recipe | Effect |
|---|---|
| [Cats.AdminFolders](Recipe-Cats.AdminFolders) | Creates `C:\Admin` and `Apps`, `Drivers`, `Installers`, `Others` |
| [Cats.Scripts](Recipe-Cats.Scripts) | Updates the scripts, then adds `C:\Admin\Scripts` to the **system** PATH |
| [Cats.Utils](Recipe-Cats.Utils) | Disk Cleanup profile, widgets disabled, power saving reset. **Interactive** |
| [PaperCut.Hive](Recipe-PaperCut.Hive) | `cats prepare PaperCut.Hive` — the empty key file of the customer and the sign-in line that installs and links the print client |
| [Userlogin](Recipe-Userlogin) | `cats prepare Userlogin [<account>]` — writes the empty sign-in hook of the machine, or of one user |
| [User](Recipe-User) | `cats prepare User <name> show\|hide` — shows or hides a local user on the sign-in screen; `cats prepare User <account> rdp\|no-rdp` — puts an existing account, local, domain or tenant 365, into Remote Desktop Users or takes it out |
| [Microsoft.Windows](Recipe-Microsoft.Windows) | `cats prepare Microsoft.Windows` — NuGet and `PSWindowsUpdate`, what `cats update Windows` needs, once per machine |
| [Machine](Recipe-Machine) | `cats prepare Machine` — gives the machine a random name `PC-XXXXXXXXX` and **reboots it at once** |
| [WireGuard](Recipe-WireGuard) | `cats prepare WireGuard <name>\|users` — lets non-administrators start and stop the tunnels |

## Shortcuts

### Windows, win-updates

```bat
cats prepare Windows
cats prepare win-updates
```

Both are the same as `cats prepare Microsoft.Windows`: they install what `cats update Windows` needs.
`win-updates` is the older name and stays. Described in [Microsoft.Windows](Recipe-Microsoft.Windows).

### deploy-azure — gone

The sign-in screen of a machine about to be joined to a Microsoft 365 / Entra ID tenant is prepared by
[`cats deploy Tenant365`](Recipe-Tenant365) since September 2026. The shortcut did the same two things
and reported nothing about either.

## Usage

```bat
cats prepare AdminFolders
cats prepare Scripts
cats prepare Utils
cats prepare User mario hide
cats prepare User mario@contoso.com rdp
cats prepare Userlogin
cats prepare Userlogin gianni@tenant.ch
cats prepare WireGuard mario
cats prepare WireGuard users
cats prepare Windows          :: or cats prepare win-updates, the older name
cats prepare Machine
```

**`cats prepare Machine` reboots the machine immediately**, with no confirmation: the verb iterates
over every parameter it is given, so whatever follows `Machine` on the same line never runs. Give it a
line of its own, and run it last.

**`cats prepare Utils` is interactive**: it opens the Disk Cleanup window so the operator can choose
what belongs to the `sageset:1` profile, and then waits for a key press. It is not suitable for an
unattended run.
