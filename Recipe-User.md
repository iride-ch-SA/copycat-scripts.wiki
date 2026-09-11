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

The account is created enabled and with no expiry date, and it is **always** made a member of
**Users**. Everything else follows the options:

| Options | Result |
|---|---|
| *(none)* | **Users**, and **Remote Desktop Users** |
| `no-rdp` | **Users** only |
| `Administrators` | **Users**, and the local **Administrators** group |
| `Administrators hide` | The same, and hidden from the sign-in screen |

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
be created; the literal-password path still calls `net user /add` directly. Every group membership goes
through [`ps\set-localgroup-member.ps1`](PowerShell-Helpers#set-localgroup-memberps1), which names the
group by SID and reads it back afterwards — a builtin group is translated on a localised Windows, so the
hardcoded `net localgroup administrators` this recipe used before fails wherever the group is not called
that.

The username travels to the helper in the `CATS_MEMBER` environment variable, quoted by nobody, and the
helper is called as `-command "& ...; exit $LASTEXITCODE"` because a script invoked with `-command`
otherwise hands back `1` for any non-zero code it exited with.
