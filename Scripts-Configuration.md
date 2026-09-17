# Configuration scripts

## set-background.bat

```
set-background.bat [get [name]] | [remove]
```

Applies the BgInfo wallpaper. Called by [`userlogin.bat`](Scripts-Deployment) at every sign-in.

* `get` — downloads `background.jpg` from the CopyCats bucket into `C:\Admin\Others` if it is not
  already there; `get <name>` downloads the named image instead of the default. **Image names are
  case-sensitive**: `Trust.jpg` exists, `trust.jpg` does not.
* `remove` — deletes `C:\Admin\Others\background.jpg`.

**A machine is never left without a wallpaper.** If no `.bgi` profile and no `background.jpg` exist, the
script downloads the `Trust` image and applies it; the solid colour remains the fallback only if that
download fails. This step is skipped after `remove`, whose purpose is to leave the machine without an
image.

**BgInfo installs itself if missing**: if `C:\Admin\Apps\Bginfo.exe` is absent the script calls the
[BgInfo recipe](Recipe-BgInfo) before doing anything else.

Then it picks the first profile that exists, in this order:

1. `C:\Admin\Scripts\config\<username>.bgi` — per user, shipped in the repository;
2. `C:\Admin\Others\<username>.bgi` — per user, per machine;
3. `C:\Admin\Others\background.bgi` — per machine;
4. `C:\Admin\Others\background.jpg` — applied through `config\background.bgi`;
5. `C:\Admin\Scripts\config\solid-color.bgi` — solid colour.

BgInfo is always run `/timer:0 /silent /accepteula`.

## set-registry.bat

```
set-registry.bat <scope> <verb> [argument]
```

| Scope | Verbs | Effect |
|---|---|---|
| `news-and-interests` | `enable`, `disable` | `HKLM\SOFTWARE\Policies\Microsoft\Dsh\AllowNewsAndInterests` — the widgets / news area on the taskbar, for all users |
| `aad-users` | `show`, `hide` | `EnumerateLocalUsers` under `HKLM\Software\Policies\Microsoft\Windows\System`; always clears `DontEnumerateConnectedUsers` and sets `dontdisplaylastusername` to 0 |
| `local-user` | `show`, `hide` + **username** | Adds or removes the user under `Winlogon\SpecialAccounts\UserList` |
| `wireguard-nonadmin-users` | `enable`, `disable` | `HKLM\SOFTWARE\WireGuard\LimitedOperatorUI` — half of what a non-administrator needs, the other half is the group membership: use [`cats prepare WireGuard`](Recipe-WireGuard) |

`hide` for a user means "not listed on the sign-in screen": the account stays usable by typing its name.
The same effect is reachable through [`cats prepare User <name> hide`](Recipe-User), **which is the
form to prefer**: it resolves the name the account really signs in under, and refuses one that is not
on the machine. `set-registry.bat local-user` writes the name it is handed, and `reg add` returns `0`
under any name.

Until September 2026 the `local-user` scope never got the name at all: it was read inside the block
that used it, and a block is parsed as one command, so `reg` was handed the value the variable had
before the call — nothing, on the first run in a prompt. `hide` hid nobody and `show` removed nothing,
and it appeared to work on a second run in the same window.

## set-permissions.bat

```
set-permissions.bat <scope>
```

Grants `Users:(RX)` on a file installed machine-wide, if it is there:

| Scope | File |
|---|---|
| `bginfo` | `C:\Admin\Apps\bginfo.exe` |
| `teamviewerqs` | `C:\Admin\Apps\TeamViewerQS.exe` |

This is the convention for "installed for all users" when the program is a portable executable rather
than an installation: one copy in a machine-wide folder plus the ACL. A new recipe of that kind adds
its own scope here.

## set-path.bat

Adds `C:\Admin\Scripts` to the system PATH with `setx PATH "%PATH%;C:\Admin\Scripts" /M`.

**Legacy, superseded by [`cats prepare Scripts`](Recipe-Cats.Scripts).** `setx /M` writes the expanded
current PATH — which in a normal shell is the machine PATH *plus* the user PATH — back into the machine
PATH, so user entries leak into it and the value is truncated at 1024 characters. Use the recipe, which
goes through `ps\add-system-path.ps1`.

## reset-power-settings.bat

Sets the AC timeouts for monitor, standby and hibernate to 0 and turns hibernation off — an always-on
machine. Called by [`cats prepare Utils`](Recipe-Cats.Utils). Battery settings are untouched.
