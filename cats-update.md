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
3. `ps\windows-update.ps1`: one pass of Windows Update, with `-IgnoreReboot`.

**One pass never means "up to date".** Windows Update only shows what is left after a restart, so the
helper answers `0` for nothing left to install, `1` for come back after a restart, and `2` when the
module or the update service could not be used. On `1` the recipe calls
[`cats resume`](cats-resume) `request again`: what is left of the chain is written down, the machine
restarts, and this step runs once more when an administrator signs in — until a pass finds nothing.

**The machine is not rebooted from under the caller.** `-AutoReboot` is not passed any more: a restart
ordered by Windows Update itself loses whatever step came after this one.

`PSWindowsUpdate` must be present, otherwise step 3 says so and stops. Install it once with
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

The pull no longer rewrites the files the run is reading: since the shadow copy a run of `cats` reads
its `.bat` files from `%TEMP%` and `git` writes into `C:\Admin\Scripts` with nobody looking. The
change therefore takes effect from the **next** command on, not inside the run that pulled it. See
[the shadow copy](The-shadow-copy).
