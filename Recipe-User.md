# Recipe: User

Local user accounts, and the removal of any account from the machine. The only recipe that implements four verbs.

```
cats create User <username> [password|ask|random] [Administrators|no-rdp] [hide]
cats create Admin <username> [password|ask|random] [hide]
cats prepare User <username> show|hide|rdp|no-rdp
cats clean User <username> [ask|random]
cats clean itadmin [ask|random] [keep-downloads|clear-downloads]
cats remove User <username> [delete-profile|keep-profile]
```

## create

**`cats create User` creates a local account and nothing else.** It does not create an account in a
domain, it does not create one in a tenant, and a name that does not suit a local account is **refused**
before any of the three creation paths runs — [`ps\test-local-name.ps1`](PowerShell-Helpers#test-local-nameps1)
is asked first, and [`ps\set-user-password.ps1`](PowerShell-Helpers#set-user-passwordps1) asks the same
question again where the account is actually made. A name with `@` or `\` in it, longer than 20
characters, carrying a character the SAM database forbids, or beginning or ending with a space, gets an
error naming the reason. The name is read exactly as it was typed: `cats create User "pippo "` is
refused here rather than created with the trailing space.

Why the guard is needed: `New-LocalUser` accepts `gianni@tenant.ch` — `@` is **not** among the
characters a local account name may not have — so without it a **local homonym of the cloud account**
is created and duly added to Users and Remote Desktop Users, without a single error. For an account
that lives in a domain or in a tenant the verbs that apply are
[`cats prepare Userlogin`](Recipe-Userlogin), [`cats prepare WireGuard`](Recipe-WireGuard) and
[`cats prepare User <account> rdp`](#remote-desktop-rdp-and-no-rdp), which work on the account as it is.

The account is created enabled and with no expiry date, and it is **always** made a member of
**Users**. Everything else follows the options:

| Options | Result |
|---|---|
| *(none)* | **Users**, and **Remote Desktop Users** |
| `no-rdp` | **Users** only |
| `Administrators` | **Users**, and the local **Administrators** group |
| `hide` | Any of the above, and hidden from the sign-in screen |

**`hide` is an option of its own and follows any form** — `cats create User mario hide`,
`cats create User mario no-rdp hide`, `cats create User mario ask hide` and
`cats create User mario Administrators hide` all hide the account. When hiding fails the recipe exits
`2` with a warning: the account exists either way, so the operator has to know it is still listed on
the sign-in screen.

**Users is not optional, and `no-rdp` no longer means "no group at all".** The sign-in screen and
`netplwiz` enumerate the members of Users and Administrators: an account outside both exists, can be
used over RDP and by typing its name, but is listed nowhere. `New-LocalUser` — the cmdlet behind `ask`
and `random` — puts a new account in no group at all, where `net user /add` would have added it to
Users, so until this was fixed every account created with `ask` or `random` and without
`Administrators` was a Remote Desktop Users member and nothing else.

An account created before the fix is repaired without being recreated:

```bat
powershell -noprofile -executionpolicy bypass -command "& C:\Admin\Scripts\ps\set-localgroup-member.ps1 -username mario -sid S-1-5-32-545"
```

Administrators are not added to Remote Desktop Users: remote access is already theirs.

`cats create Admin <name>` is the shortcut for the `Administrators` form.

## Passwords

**The password must never be typed on the command line.** As an argument to `net.exe` it is visible in
the Command line column of Task Manager, readable with `wmic process get commandline` and by any
installed security agent, and it lands in the Security log (event 4688) wherever command line auditing
is enabled.

The password argument is therefore **optional**, and the recipe normalises what it is given: with no
password it re-invokes itself with `ask`, and it does the same when the third argument is an option
keyword (`Administrators`, `no-rdp`, `hide`) that would otherwise slide into the password slot. So
`cats create User mario`, `cats create Admin mario hide` and `cats create User mario ask` all ask.
`hide`, wherever it was typed, is moved to the slot the recipe reads it from, so it survives the
normalisation instead of being dropped with the argument that carried it.

| Keyword | Behaviour |
|---|---|
| `ask` | The password is typed twice, never shown, and compared. Nothing is written anywhere |
| `random` | A 16-character password is generated — lowercase, uppercase, digits, specials — **shown once** and kept nowhere, under the host name of the machine — the name it will have after the next restart, with a note when a rename is still pending. Copy both into the password manager before pressing Enter: the console is cleared straight afterwards |
| *(a literal password)* | Still accepted for compatibility, with a warning. Do not use |

**`random` refuses to run when PowerShell transcription is enabled**, by machine or by user policy:
every line shown on screen would be written to the transcript file. The script reports the policy key
and the transcript folder and suggests changing the password with another tool. `-force` overrides,
when the transcript is acceptable and treated as secret material. A transcript started by hand with
`Start-Transcript` cannot be detected.

## clean

```bat
cats clean User <username> [ask|random]
cats clean itadmin [ask|random] [keep-downloads|clear-downloads]
```

Sets a new password on an existing account and leaves it enabled and without expiry. **`random` is the
default** when no keyword is given. A third argument that is neither `ask` nor `random` is an error.

### The Downloads folder of itadmin

**For `itadmin`, once the password is set, the recipe also empties its Downloads folder.** What was
downloaded while the machine was being prepared — installers, drivers, tools — would otherwise leave
with it. `cats clean itadmin` and `cats clean User itadmin` are the same command and both do it; no
other account has its Downloads folder touched.

| Option | Behaviour |
|---|---|
| *(none)* | The folder is named, with the number of items and their size, and emptied after a `y`. Anything else, Enter included, leaves it as it is |
| `keep-downloads` | The folder is left as it is, without asking |
| `clear-downloads` | The folder is emptied, without asking |

**Only when the command is run by `itadmin`.** The folder is the one of the account running the
prompt, read from `HKCU`, so when another administrator runs `cats clean itadmin` the Downloads folder
is not touched and nothing is asked, whichever option was typed — one line says so.

The option can take the place of the password keyword or follow it: `cats clean itadmin keep-downloads`
generates the password as `cats clean itadmin random keep-downloads` does, and
`cats clean itadmin clear-downloads ask` is read as `cats clean itadmin ask clear-downloads`. Two
download options together, or a fourth argument that is not one of them, is an error. Given for an
account other than `itadmin`, the option is ignored with a warning.

The folder is read where Windows keeps it — the Downloads known folder under
`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders` — because it can have been
moved, with `%USERPROFILE%\Downloads` as the fallback. Items are **deleted**, not moved to the recycle
bin. `desktop.ini` stays: it is what gives the folder its localised name in Explorer. A folder pointed
at the profile itself, at the root of a drive, at the Windows folder or at the public profile is
refused, and nothing in it is removed.

A file still open in a program cannot be removed: the rest goes, and the recipe exits `2` with a
warning — the password is set either way. Running `cats clean itadmin` again would change the password
again; to empty what is left, close the program and call the helper on its own, from the prompt of
`itadmin`:

```bat
powershell -noprofile -executionpolicy bypass -command "& C:\Admin\Scripts\ps\clear-downloads.ps1"
```

## remove

```
cats remove User <username> [delete-profile|keep-profile]
```

Takes an account off the machine. The name is given as it is typed elsewhere — `mario`,
`DOMAIN\mario`, `mario@tenant` — or as the SID itself. The account is told apart by its SID, because
what can be removed depends on where it lives:

| Kind | SID | What happens |
|---|---|---|
| local | `S-1-5-21-<this machine>-<RID>` | the account is deleted, with its value under `Winlogon\SpecialAccounts\UserList` |
| domain | `S-1-5-21-<the domain>-<RID>` | the account stays in the domain; what this machine holds of it is taken |
| tenant 365 (Entra) | `S-1-12-1-…` | the account stays in the tenant; what this machine holds of it is taken |

What the machine holds of a domain or tenant account: its membership of every local group
(`Administrators`, `Users`, `Remote Desktop Users`, `Network Configuration Operators`), and its place on
the sign-in screen — the identity Windows cached at its first sign-in under
`HKLM\SOFTWARE\Microsoft\IdentityStore` (`Cache\<SID>`, and the `Sid2Name` and `Name2Sid` entries of
`LogonCache`), and the last-signed-in tile under `Authentication\LogonUI` when it is this account. A
local account leaves its groups by itself when it is deleted.

**The profile.** Without an option the recipe asks `y/N` before anything changes; anything but `y` keeps
it. `delete-profile` deletes it and `keep-profile` keeps it, neither of them asking. Deleted, the profile
goes the way User Profiles in System Properties deletes it — `Win32_UserProfile`: the folder, the
`ProfileList` and the `ProfileGuid` entries. Kept, the folder stays on disk with every file in it and the
`ProfileList` entry goes, so that Windows stops treating it as the profile of an account; that entry is
exported first to `C:\Admin\Others\Profiles\<SID>.reg`. A domain or tenant account keeps its SID, so
importing that file gives it its profile back if it returns.

**A tenant account is given by its UPN**, `mario@contoso.com`: the recipe puts `AzureAD\` in front of
it by itself, so typing `AzureAD\mario@contoso.com` works as well but is not needed. The short name
alone, `mario`, is not a tenant account: it is taken as a local account, and if the machine has a local
account by that name that is the one removed.

A tenant or domain account the machine can no longer translate — the device offline, the account gone
from the directory — is looked for among the names Windows cached at its first sign-in. Failing that the
recipe lists the profiles of the accounts it cannot name, with their SIDs, and `cats remove User <SID>`
takes the one meant. The folder name of a profile is never taken as the account: it is a guess, and
the step after it deletes.

**Refused, with nothing touched:** an account the machine does not know; the account running the prompt;
the built-in accounts (RID below 1000); the last enabled local administrator; an account signed in,
whose profile is in use — sign it out or restart; a prompt that is not elevated.

**What this does not do.** A domain account keeps the rights its domain gives it: `Domain Users` is a
member of `Users`, so it can sign in again and gets a new profile. A tenant account the same, wherever
the tenant lets its users sign in to joined devices. The account is removed from the machine as it
stands, not barred from it. The cached domain logons Windows keeps for offline sign-in are not per
account and are not touched.

Exit codes: `0` removed, `1` refused or wrong arguments, `2` removed in part — the lines above say what
stayed.

```bat
cats remove User mario                          :: local account, asks about the profile
cats remove User mario@contoso.com keep-profile    :: tenant 365 account, keeps the profile
cats remove User S-1-12-1-1111-2222-3333-4444 delete-profile
```

## prepare

```bat
cats prepare User <username> show|hide
cats prepare User <account> rdp|no-rdp
```

### Sign-in screen: show and hide

Adds or removes the user under
`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList`. Hidden means not
listed on the sign-in screen; the account remains fully usable by typing its name. The same effect is
available machine-wide through [`set-registry.bat local-user`](Scripts-Configuration).

**The value is named after the name the account signs in under, not after what gets typed**, and it is
measured on the machine with
[`ps\resolve-logon-name.ps1 -local`](PowerShell-Helpers#resolve-logon-nameps1). That key lists **local**
accounts: a domain or an Entra account is refused with an error, because for those the key does nothing.
Until this was fixed the typed text was written as the name of the value — `reg add` accepts any name
and returns `0` — so the recipe reported success while the account stayed on the sign-in screen and
nothing said so.

### Remote Desktop: rdp and no-rdp

`rdp` puts an account that **already exists** into Remote Desktop Users, `S-1-5-32-555`; `no-rdp` takes
it out. It is the membership `cats create User` hands out to the local accounts it creates, given here to
any account the machine can translate: a local name, `DOMAIN\user`, or a tenant 365 account by its UPN,
`mario@contoso.com` — the recipe puts `AzureAD\` in front of it, as `cats prepare WireGuard` and
`cats remove User` do. The short name alone, `mario`, is taken as a local account.

```bat
cats prepare User mario@contoso.com rdp       :: tenant 365 account
cats prepare User CONTOSO\gianni rdp          :: domain account
cats prepare User mario no-rdp                :: local account, taken out
```

The group is named by SID — it is `Utenti desktop remoto` on an Italian Windows — and read back after the
change. An account that is already a member, for `rdp`, or is not one, for `no-rdp`, is a success. The
membership counts from the account's next sign-in.

**This is the membership and nothing else.** Remote Desktop itself is turned on in Settings, System,
Remote Desktop, or by group policy, and no recipe turns it on. After `rdp` the recipe reads the switch —
the group policy value when there is one, which wins over Settings — and if Remote Desktop is off it says
so: the account is a member, and nobody connects until the switch is on.

`no-rdp` does not bar an administrator: members of Administrators connect without being in Remote Desktop
Users.

**Connecting with a tenant 365 account** (Microsoft,
[Connect to remote Microsoft Entra joined device](https://learn.microsoft.com/en-us/windows/client-management/client-tools/connect-to-remote-aadj-pc)):
the user name is typed as `mario@contoso.com` or `AzureAD\mario@contoso.com`. From a device joined or
registered to the same tenant that is enough; from any other device, Remote Desktop Connection needs
*Use a web account to sign in to the remote computer* in the Advanced tab, and the remote machine is
then named by its host name, not by IP address. An Entra **group** put in Remote Desktop Users is not
honoured at a Remote Desktop sign-in unless Network Level Authentication is turned off: the recipe takes
single accounts.

Exit codes: `0` done, `1` wrong arguments, `2` the membership could not be changed, or `rdp` succeeded on
a machine with Remote Desktop off — the lines above say which.

## Implementation

`ps\set-user-password.ps1` does the work for `ask` and `random`, with `-create` when the account has to
be created, and [`ps\clear-downloads.ps1`](PowerShell-Helpers#clear-downloadsps1) empties the Downloads
folder of `itadmin` after `clean`; the literal-password path still calls `net user /add` directly. Every group membership goes
through [`ps\set-localgroup-member.ps1`](PowerShell-Helpers#set-localgroup-memberps1) — with
`-remove` for `no-rdp` —, which names the group by SID and reads it back afterwards — a builtin group is translated on a localised Windows, so the
hardcoded `net localgroup administrators` this recipe used before fails wherever the group is not called
that.

The username travels to the helper in the `CATS_MEMBER` environment variable, quoted by nobody, and the
helper is called as `-command "& ...; exit $LASTEXITCODE"` because a script invoked with `-command`
otherwise hands back `1` for any non-zero code it exited with.
