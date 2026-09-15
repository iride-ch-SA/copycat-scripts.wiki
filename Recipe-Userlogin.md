# Recipe: Userlogin

```bat
cats deploy Userlogin
cats prepare Userlogin
cats prepare Userlogin <account>
```

**The two verbs do two different things, and neither does the other's job.** `deploy` registers the
scheduled task that runs `C:\Admin\Scripts\userlogin.bat` at every logon — the hook, once per machine.
`prepare` writes the files in `C:\Admin\Others` that this hook goes looking for — the content, as often
as needed. `deploy` takes no account name: it writes no file at all.

## cats deploy Userlogin

Registers `C:\Admin\Scripts\userlogin.bat` as the scheduled task **`Run userlogin script`**, triggered
at logon, **for every member of the Users group**. Run it once per machine, from an elevated prompt.
**This is all it does**: it registers the task and writes no file anywhere.

`C:\Admin\Scripts\userlogin.bat` ships with the repository and is not to be edited. It applies the
wallpaper through `set-background.bat`, then calls `C:\Admin\Others\<username>.bat` and
`C:\Admin\Others\userlogin.bat` if they are there — see [Deployment scripts](Scripts-Deployment).
Those two files are written by [`cats prepare Userlogin`](#cats-prepare-userlogin), never by `deploy`.

A user name given to this verb is **ignored with a warning**, and the recipe says which verb writes
files. Registering the task for the Users group already covers every user of the machine: there is
nothing per-user to deploy.

## What it does

1. Refuses to go on if `C:\Admin\Scripts\userlogin.bat` is missing. That file ships with the
   repository and `C:\Admin\Scripts` **is** the clone, so a missing one means an incomplete clone:
   restore it with `cats update Scripts reset`. Without it the task would point at nothing.
2. Calls [`ps\register-logon-task.ps1`](PowerShell-Helpers) with the SID of the Users group,
   `S-1-5-32-545`. The helper **reads the task back before writing anything**: if `Run userlogin script`
   is already registered for that group and already runs that file, nothing is changed and the recipe
   says so — see [Deploying a machine twice](#deploying-a-machine-twice-changes-nothing). It then reads
   the registered task back to prove its principal is really that group.
3. If the module the helper prefers is missing or refuses, the helper takes its second way — the task
   is created with `schtasks`, its definition is read back, the principal is rewritten into the group
   and the definition is imported over the task. **Nothing is left to be done by hand**: either the
   task ends up registered for the Users group, or the recipe fails and says why.

## Nothing is ever written under C:\Admin\Scripts

`C:\Admin\Scripts` is the clone of the repository, and that is the whole update channel: a file laid
there by a script is a local change to a tracked file, and the next `cats update Scripts` refuses to
pull as soon as a commit touches it. Until September 2026 this recipe created an inert
`C:\Admin\Scripts\userlogin.bat` when it found none — a file that registered a task calling nothing,
and blocked updates on the way. Everything a machine has of its own lives in `C:\Admin\Others`, which
is outside version control for exactly this reason, and is written by `prepare`.

## Deploying a machine twice changes nothing

`cats deploy Userlogin` on a machine that is already deployed is **not an error and not work**:

```
WARNING   : "Run userlogin script" was already registered for every user of this machine, and was left as it is
USAGE     : there is nothing to deploy twice. Delete it with schtasks /delete /tn "Run userlogin script" /f to register it from scratch
```

The recipe exits `0`. Registering the task again would produce the same task and report a deployment
that did not happen — and the console line is the only thing that tells the operator whether this
machine had already been through it.

A task of that name that exists but **does not match** is another matter, and it is rewritten after
being named:

```
WARNING   : 'Run userlogin script' is already on this machine, runs C:\Admin\Scripts\userlogin.bat for MBN-01\operatore, and does not match what was asked: it is registered again
```

That is what a machine deployed with an older version of this recipe looks like, and what the `schtasks`
fallback leaves behind when it fails between creating the task and handing it to the group: a logon task
that starts for the operator alone. Running the recipe again fixes it.

## Why the principal is a group

A logon task created the plain way belongs to the account that created it and starts for nobody else.
On a Wild Cat that account is the operator's, so the wallpaper and the sign-in hooks would work during
the deployment and never again. Registering the task for a group is what makes it a machine-wide
sign-in script.

The group is named **by SID and never by name**, for the reason written down in
[PowerShell helpers](PowerShell-Helpers): on a localised Windows `Users` is `Utenti`, and a hardcoded
English name does not resolve.

The task runs **unelevated**, with the rights of whoever signs in, and it is allowed to start on
battery — a sign-in script a laptop skips when unplugged is a sign-in script that runs at the desk and
nowhere else.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | the task is registered for the Users group and was read back — or was already registered that way and left alone, which the console line above says |
| `2` | `C:\Admin\Scripts\userlogin.bat` is missing, or the task is not registered for the Users group — the lines above say which |

The helper distinguishes the two `0` cases with its own code `3`, which reaches the recipe because
`powershell` is called with `; exit $LASTEXITCODE`: without that tail every non-zero code arrives as
`1`, and *already registered* would read as *not registered*. See
[PowerShell helpers](PowerShell-Helpers).

## Undo

```bat
schtasks /delete /tn "Run userlogin script" /f
```

## Checking it

```bat
schtasks /query /tn "Run userlogin script" /v /fo list
```

The `Run As User` line names the principal: it must be the Users group, not an account.

## cats prepare Userlogin

```bat
cats prepare Userlogin                      REM C:\Admin\Others\userlogin.bat, for every user
cats prepare Userlogin mario                REM C:\Admin\Others\mario.bat, for that user alone
cats prepare Userlogin gianni@tenant.ch     REM an Entra account
cats prepare Userlogin CONTOSO\gianni       REM a domain account
```

Writes the hooks [`userlogin.bat`](Scripts-Deployment) calls at every sign-in, and writes them **empty**:
one comment line saying what the file is for, and nothing else. What goes inside is the job of whoever
configures the machine.

| Form | File | First line |
|---|---|---|
| no account | `C:\Admin\Others\userlogin.bat` | `REM Configure here commands runned for each user at logon` |
| an account | `C:\Admin\Others\<name>.bat` | `REM Configure here commands runned for <name>` |

`C:\Admin\Others` is created if it is missing, and the file is read back after being written. **An
existing file is never overwritten**: it holds commands somebody put there, so the recipe says it left
it alone and exits `0`.

### The file name is the name the user signs in with, not the name that was typed

`userlogin.bat` looks for `C:\Admin\Others\%username%.bat`, so the file has to be called after the
`USERNAME` of that user — and that string is not always what gets typed on the command line. A domain
account signs in as its `sAMAccountName`, which needs not be the prefix of its UPN; an Entra account
signs in under a name the Cloud AP plugin makes up from the UPN, so `gianni@tenant.ch` is `gianni` on
the machine. Getting it wrong costs nothing visible: the file is simply never called.

[`ps\resolve-logon-name.ps1`](PowerShell-Helpers) does the conversion and **says on which source it read
the answer** — the environment of a session that is open right now, `LookupAccountSid`, the profile
folder of that SID, or, as a last resort, what was typed. The last case prints a `WARNING`, because it
is derived and not measured:

```
WARNING   : 'gianni' is derived from what was typed and not measured on this machine:
            check it against what echo %USERNAME% prints in a session of that user
```

### Exit codes

| Code | Meaning |
|---|---|
| `0` | the file is there — written now, or already existed and was left alone |
| `2` | no sign-in name could be worked out, or the file could not be written |

