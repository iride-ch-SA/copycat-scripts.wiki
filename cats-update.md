# cats update

```
cats update <recipe|shortcut> [argument]
```

## Recipes

| Recipe | Effect |
|---|---|
| [Cats.Scripts](Recipe-Cats.Scripts) | `git pull` on `C:\Admin\Scripts`; with `reset`, delete and clone again |
| [Microsoft.Office](Recipe-Microsoft.Office) | Starts the update of the installed Microsoft 365 suite |
| [Microsoft.Windows](Recipe-Microsoft.Windows) | `winget upgrade --all` and one pass of Windows Update, the restart asked for through [`cats resume`](cats-resume) |

## Shortcut: Windows

```bat
cats update Windows
```

The same as `cats update Microsoft.Windows`: winget upgrades, then one pass of Windows Update, and a
restart asked for when something is left. Described in [Microsoft.Windows](Recipe-Microsoft.Windows).

## Usage

```bat
cats update Scripts             :: git pull
cats update Scripts reset       :: delete C:\Admin\Scripts and clone it again
cats update Microsoft.Office    :: update Microsoft 365 Apps in the background
cats update Windows             :: winget upgrades and Windows updates, same as Microsoft.Windows
```

`cats update Scripts` is the way a published change reaches a Wild Cat. There is no other channel: the
repository is the distribution mechanism.

The pull does not rewrite the files the run is reading: a run of `cats` reads its `.bat` files from
`%TEMP%` and `git` writes into `C:\Admin\Scripts` with nobody looking. The change takes effect from
the **next** command on, not inside the run that pulled it. See [the shadow copy](The-shadow-copy).
