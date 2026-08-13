# Recipe: User

Local user accounts. The only recipe that implements three verbs.

```
cats create User <username> [password|ask|random] [Administrators [hide]] | [no-rdp]
cats create Admin <username> [password|ask|random] [hide]
cats prepare User <username> show|hide
cats clean User <username> [ask|random]
cats clean itadmin [ask|random]
```

## create

The account is created enabled and with no expiry date. Group membership then follows the options:

| Options | Result |
|---|---|
| *(none)* | The user is added to **Remote Desktop Users** (`ps\set-rdpuser.ps1`) |
| `no-rdp` | No group at all |
| `Administrators` | The user is added to the local **Administrators** group |
| `Administrators hide` | The same, and hidden from the sign-in screen |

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

| Keyword | Behaviour |
|---|---|
| `ask` | The password is typed twice, never shown, and compared. Nothing is written anywhere |
| `random` | A 16-character password is generated — lowercase, uppercase, digits, specials — **shown once** and kept nowhere. Copy it into the password manager before pressing Enter: the console is cleared straight afterwards |
| *(a literal password)* | Still accepted for compatibility, with a warning. Do not use |

**`random` refuses to run when PowerShell transcription is enabled**, by machine or by user policy:
every line shown on screen would be written to the transcript file. The script reports the policy key
and the transcript folder and suggests changing the password with another tool. `-force` overrides,
when the transcript is acceptable and treated as secret material. A transcript started by hand with
`Start-Transcript` cannot be detected.

## clean

```bat
cats clean User <username> [ask|random]
cats clean itadmin [ask|random]
```

Sets a new password on an existing account and leaves it enabled and without expiry. **`random` is the
default** when no keyword is given. A third argument that is neither `ask` nor `random` is an error.

## prepare

```bat
cats prepare User <username> show|hide
```

Adds or removes the user under
`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList`. Hidden means not
listed on the sign-in screen; the account remains fully usable by typing its name. The same effect is
available machine-wide through [`set-registry.bat local-user`](Scripts-Configuration).

## Implementation

`ps\set-user-password.ps1` does the work for `ask` and `random`, with `-create` when the account has to
be created; `ps\set-rdpuser.ps1` handles the Remote Desktop Users membership. Group membership and the
literal-password path use `net user` and `net localgroup` directly.
