# Recipe: User

Local user accounts. The only recipe that implements three verbs.

```
cats create User <username> [password|ask|random] [Administrators|no-rdp] [hide]
cats create Admin <username> [password|ask|random] [hide]
cats prepare User <username> show|hide
cats clean User <username> [ask|random]
cats clean itadmin [ask|random] [keep-downloads|clear-downloads]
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
[`cats prepare Userlogin`](Recipe-Userlogin) and [`cats prepare WireGuard`](Recipe-WireGuard), which
work on the account as it is.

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

## prepare

```bat
cats prepare User <username> show|hide
```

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

## Implementation

`ps\set-user-password.ps1` does the work for `ask` and `random`, with `-create` when the account has to
be created, and [`ps\clear-downloads.ps1`](PowerShell-Helpers#clear-downloadsps1) empties the Downloads
folder of `itadmin` after `clean`; the literal-password path still calls `net user /add` directly. Every group membership goes
through [`ps\set-localgroup-member.ps1`](PowerShell-Helpers#set-localgroup-memberps1), which names the
group by SID and reads it back afterwards — a builtin group is translated on a localised Windows, so the
hardcoded `net localgroup administrators` this recipe used before fails wherever the group is not called
that.

The username travels to the helper in the `CATS_MEMBER` environment variable, quoted by nobody, and the
helper is called as `-command "& ...; exit $LASTEXITCODE"` because a script invoked with `-command`
otherwise hands back `1` for any non-zero code it exited with.
