# Recipe: Microsoft.Teams

```
cats clean Microsoft.Teams
```

Takes Microsoft Teams off the machine — all of it, for every user, in every shape Teams has shipped in.
The recipe implements `clean` and nothing else; it never installs Teams.

It exists because removing the app the obvious way does not stick. `Get-AppxPackage MSTeams -AllUsers |
Remove-AppxPackage -AllUsers` takes the app away from the users who have it, and then the next user to
sign in gets a fresh copy from the provisioned package, or the machine-wide installer of classic Teams
puts its own copy back at logon. The three removals belong together, which is why they are one command.

## What it removes

| Shape | What it is | How it goes |
|---|---|---|
| `MSTeams` | The current Teams, an MSIX package installed per user | `Remove-AppxPackage -AllUsers` |
| `MSTeams` provisioned | The copy Windows hands to every new user at first sign-in | `Remove-AppxProvisionedPackage -Online` |
| `MicrosoftTeams` | The consumer package, the Chat app Windows 11 ships with | same two steps as above |
| Teams Machine-Wide Installer | The MSI of classic Teams | `msiexec /x <product code> /qn /norestart` |
| Per-user classic Teams | The Squirrel copy the MSI drops in `%LOCALAPPDATA%\Microsoft\Teams` | the profile's own `Update.exe --uninstall -s`, then the folders |
| `TeamsMachineInstaller` | The `Run` value that reinstalls classic Teams at every logon | the value is deleted |

Every profile listed under `ProfileList` is visited, not only the one running the command, so a machine
that several people have signed in to is cleared in one pass.

Also removed, after the per-user uninstall: `AppData\Local\Microsoft\Teams` and
`AppData\Roaming\Microsoft\Teams` in each profile, the `Microsoft Teams*.lnk` shortcuts in each
profile's start menu, and the stale `Uninstall\Teams` registry entry of any user whose hive is loaded
— that last one only when the install location it names is gone.

**`AppData\Roaming\Microsoft\Teams` holds the user's classic Teams settings and cache.** They are meant
to go: that is what a clean is. Nothing under `%LOCALAPPDATA%\Packages\MSTeams_8wekyb3d8bbwe` is
touched, so this is not the way to reset the current Teams for one user.

## What it does not do

**It leaves `Teams Installer` in Program Files alone** and says so on the console. The folder belongs to
the machine-wide MSI and normally goes with it; when it is still there afterwards, the state is not one
the recipe can read, so an operator looks at it.

It does not remove Teams from a domain or tenant policy, nor from whatever deployed it: a machine under
Intune or under a GPO that installs Teams gets it back at the next cycle. Remove the assignment first,
then run this.

It does not touch Outlook, the Teams add-in for Outlook, or any other Office component.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | At least one Teams installation was removed |
| `1` | There was no Teams of any kind on the machine |
| `2` | A removal failed; the console names it |

An elevated prompt is required. Without one the recipe stops at once with `2`, rather than half-failing:
removal for all users, the provisioned package and `msiexec` all need administrative rights.

## Implementation

`ps\remove-teams.ps1` — see [PowerShell helpers](PowerShell-Helpers). The recipe is a thin wrapper: the
registry, the profile list and `msiexec` are read and called from PowerShell, where quoting them costs
nothing.
