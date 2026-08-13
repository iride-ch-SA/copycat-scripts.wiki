# cats update

```
cats update <recipe|shortcut> [argument]
```

## Recipes

| Recipe | Effect |
|---|---|
| [Cats.Scripts](Recipe-Cats.Scripts) | `git pull` on `C:\Admin\Scripts`; with `reset`, delete and clone again |
| [Microsoft.Office](Recipe-Microsoft.Office) | Starts the update of the installed Microsoft 365 suite |

## Shortcut: Windows

```bat
cats update Windows
```

Three steps, in order:

1. `winget upgrade --all`, with package and source agreements accepted;
2. `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force`;
3. `Import-Module PSWindowsUpdate; Get-WindowsUpdate -Install -AcceptAll -AutoReboot`.

**`-AutoReboot`: the machine reboots by itself** if an update requires it. Do not run this on a machine
somebody is working on.

`PSWindowsUpdate` must be present, otherwise step 3 fails on the `Import-Module`. Install it once with
[`cats prepare win-updates`](cats-prepare).

## Usage

```bat
cats update Scripts             :: git pull
cats update Scripts reset       :: delete C:\Admin\Scripts and clone it again
cats update Microsoft.Office    :: update Microsoft 365 Apps in the background
cats update Windows             :: winget upgrades and Windows updates
```

`cats update Scripts` is the way a published change reaches a Wild Cat. There is no other channel: the
repository is the distribution mechanism.
