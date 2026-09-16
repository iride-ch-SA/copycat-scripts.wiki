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
| [Userlogin](Recipe-Userlogin) | `cats prepare Userlogin [<account>]` — writes the empty sign-in hook of the machine, or of one user |
| [User](Recipe-User) | `cats prepare User <name> show\|hide` — shows or hides a local user on the sign-in screen |
| [Machine](Recipe-Machine) | `cats prepare Machine` — gives the machine a random name `PC-XXXXXXXXX` and **reboots it at once** |
| [WireGuard](Recipe-WireGuard) | `cats prepare WireGuard <name>\|users` — lets non-administrators start and stop the tunnels |

## Shortcuts

### win-updates

Installs what `cats update Windows` needs:

```powershell
Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force
Install-Module PSWindowsUpdate -Force
Set-PSRepository -Name 'PSGallery' -InstallationPolicy Trusted
```

Run once per machine, before the first `cats update Windows`.

### deploy-azure

Prepares the sign-in screen for a machine that will be joined to Entra ID / Microsoft 365:

* `set-registry.bat aad-users show` — local and connected users are enumerated on the sign-in screen;
* `set-registry.bat local-user hide itadmin` — the local administrative account is hidden from it.

The account stays fully usable: hidden means not listed, and it is reached by typing the user name.

## Usage

```bat
cats prepare AdminFolders
cats prepare Scripts
cats prepare Utils
cats prepare User mario hide
cats prepare Userlogin
cats prepare Userlogin gianni@tenant.ch
cats prepare WireGuard mario
cats prepare WireGuard users
cats prepare win-updates
cats prepare deploy-azure
cats prepare Machine
```

**`cats prepare Machine` reboots the machine immediately**, with no confirmation: the verb iterates
over every parameter it is given, so whatever follows `Machine` on the same line never runs. Give it a
line of its own, and run it last.

**`cats prepare Utils` is interactive**: it opens the Disk Cleanup window so the operator can choose
what belongs to the `sageset:1` profile, and then waits for a key press. It is not suitable for an
unattended run.
