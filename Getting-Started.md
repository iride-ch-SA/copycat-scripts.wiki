# Getting Started

## Requirements

* Windows 10 or Windows 11, with `winget` available (App Installer from the Microsoft Store).
* An **elevated** command prompt. Almost every `cats` command changes machine-wide state — registry,
  local users, `C:\Admin`, the system PATH — and will fail or half-succeed without administrator rights.
* Network access to `github.com`, to `winget` sources and to the vendor sites the recipes download from.

## Installation

From an elevated `cmd`:

```bat
winget install --id Git.Git -e --source winget
```

Close and reopen `cmd`, so that `git` is on the PATH.

```bat
git clone https://github.com/iride-ch-SA/copycat-scripts.git C:\Admin\Scripts
```

```bat
C:\Admin\Scripts\cats prepare Cats.Scripts
```

Close and reopen `cmd` again. `cats` is now on the **system** PATH and can be called from any folder.

The clone works without credentials because the repository is public. The path is not a choice:
`C:\Admin\Scripts` is written into every script.

## First run

On its first run for each user, `cats` calls `cats-winget-accept.bat`, which accepts the winget source
agreements once and records a flag in `%LOCALAPPDATA%\Cats\winget-accepted.flag`. Without it, the first
command that queries winget would stop on an interactive question and block an unattended run. If
`winget` is not available for that user the script warns and continues.

## A typical deployment sequence

The order below is the one used on a fresh Wild Cat. Each step is a link to its page.

```bat
cats prepare AdminFolders          :: create C:\Admin and its subfolders
cats prepare Scripts               :: update the scripts, put them on the system PATH
cats prepare win-updates           :: NuGet + PSWindowsUpdate, needed by "cats update Windows"
cats prepare Utils                 :: cleanmgr profile, widgets off, power saving off  (interactive)
cats install Cats.Base             :: Chrome, Firefox, VLC, Acrobat Reader
cats install Cats.Utils            :: BgInfo, Autologon
cats install TeamViewerQS          :: remote assistance for every user
cats create Admin itadmin          :: local administrative account, password typed in
cats deploy Userlogin              :: the sign-in task, run once per machine
cats prepare Userlogin             :: the empty C:\Admin\Others\userlogin.bat that task ends up calling
cats update Windows                :: winget upgrades + Windows updates
```

Machine-specific steps — `cats install Microsoft.Office`, `cats install HPSA9`,
`cats deploy Tenant365`, `cats prepare Machine` — are added as the case requires.
`cats prepare Machine` writes the name and asks for a restart rather than ordering one, so it no longer
has to be last on the line — and [`cats clean Wildcat`](Recipe-Cats.Wildcat) carries it as a step of its
own, followed by `cats create Machine`.

For sealing a template rather than finishing a machine, see [Deployment scripts](Scripts-Deployment):
[`cats clean tmp`](cats-clean) and `rm-winget-source.bat` **then** `sysprep.bat`, with no reboot in
between.

## Keeping a machine up to date

```bat
cats update Scripts                :: git pull on C:\Admin\Scripts
cats update Windows                :: winget upgrade --all + Windows updates
```

`do-updates.bat` does both plus Office in one go; see [Maintenance scripts](Scripts-Maintenance).

## Utilities

* `cmda` — opens a `cmd` prompt as Administrator, from an unelevated one.
