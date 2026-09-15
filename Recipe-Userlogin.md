# Recipe: Userlogin

```bat
cats deploy Userlogin
```

Registers `C:\Admin\Scripts\userlogin.bat` as the scheduled task **`Run userlogin script`**, triggered
at logon, **for every member of the Users group**. Run it once per machine, from an elevated prompt.

What the task runs is described in [Deployment scripts](Scripts-Deployment): the wallpaper, then the
per-user and per-machine hooks in `C:\Admin\Others`.

## What it does

1. Creates `C:\Admin\Scripts\userlogin.bat` if it is missing. It comes with the repository, so this is
   a safety net for a hand-edited installation, not the normal path.
2. Calls [`ps\register-logon-task.ps1`](PowerShell-Helpers) with the SID of the Users group,
   `S-1-5-32-545`, and reads the registered task back to prove its principal is really that group.
3. If the module the helper prefers is missing or refuses, the helper takes its second way — the task
   is created with `schtasks`, its definition is read back, the principal is rewritten into the group
   and the definition is imported over the task. **Nothing is left to be done by hand**: either the
   task ends up registered for the Users group, or the recipe fails and says why.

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
| `0` | the task is registered for the Users group and was read back |
| `2` | the task is not registered for the Users group — the lines above say which way failed |

## Undo

```bat
schtasks /delete /tn "Run userlogin script" /f
```

## Checking it

```bat
schtasks /query /tn "Run userlogin script" /v /fo list
```

The `Run As User` line names the principal: it must be the Users group, not an account.
