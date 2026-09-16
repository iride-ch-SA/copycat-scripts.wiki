# cats create

```
cats create <recipe|shortcut> [arguments]
```

## Recipes

| Recipe | Effect |
|---|---|
| [User](Recipe-User) | Creates a local user |
| [Machine](Recipe-Machine) | Computes the hardware identifier of the machine and writes it to `C:\Admin\Others\HID.txt` |

## Shortcut: Admin

```bat
cats create Admin <username> [password|ask|random] [hide]
```

Shorthand for `cats create User <username> <password> Administrators <option>`: the account is created
and added to the local Administrators group.

## Usage

```bat
cats create User mario              :: creates the user, asks for the password twice
cats create User mario random       :: generated password, shown once
cats create User mario ask no-rdp   :: Users only, no remote desktop access
cats create User mario hide         :: hidden from the sign-in screen, any form takes hide
cats create Admin itadmin           :: administrative account, password typed in
cats create Admin itadmin ask hide  :: the same, hidden from the sign-in screen
cats create Machine                 :: hardware id to C:\Admin\Others\HID.txt
```

**Never type a password on the command line.** It becomes an argument of `net.exe`, visible in the
Command line column of Task Manager, readable through `wmic process get commandline` and by any
security agent, and it is written to the Security log (event 4688) where command line auditing is on.
The password argument is optional and `ask` is the default — see [Recipe: User](Recipe-User) for the
full rules.
