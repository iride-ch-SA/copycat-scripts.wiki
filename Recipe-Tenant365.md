# Recipe: Tenant365

```bat
cats deploy Tenant365
```

Gets the machine ready for a **Microsoft 365 / Entra ID tenant**: the sign-in screen lists the accounts
that will sign in on it, the local administrative account is taken off that list, and Settings is then
opened on the page the tenant join is done from.

**The recipe does not join the tenant — it opens the procedure that does.** The steps on screen, the
tenant account, its password and its second factor are the operator's: nothing about the join is
automated or typed by the script, and the account it needs is not one the recipe could hold. The two
sign-in-screen settings are written **before** the page is opened, so the tenant account can be picked
on the first sign-in.

Until September 2026 the same two settings were the `deploy-azure` shortcut of
[`cats prepare`](cats-prepare), which no longer exists. Inline in a verb script it could not report
anything: nothing read the outcome of the two calls, so a machine that refused both settings ended on
the same `DONE` line as one that took them.

## What it does

1. **`set-registry.bat aad-users show`** — sets `EnumerateLocalUsers` to `1`, clears
   `DontEnumerateConnectedUsers` and sets `dontdisplaylastusername` to `0`, all under `HKLM`. The
   sign-in screen then lists the accounts of the machine instead of asking for a name every time. This
   step is asked **first on purpose**: it is the one whose exit code says whether this prompt can write
   under `HKLM` at all, and if it fails nothing else is tried.
2. **`cats prepare User itadmin hide`** — writes `itadmin` under
   `Winlogon\SpecialAccounts\UserList`, which keeps it off the sign-in screen. **Hidden is not
   disabled**: the account signs in as before, by typing its name.
3. **Settings, on Access work or school** — `ms-settings:workplace`, the page a machine is normally
   joined from. It is asked **last**, because the sign-in screen is meant to be ready before the join,
   and it is **skipped** on a machine `dsregcmd /status` already reports as `AzureAdJoined : YES`:
   opening the wizard there would only invite a second join.

The second step goes through the [`User`](Recipe-User) recipe rather than through
`set-registry.bat local-user`, because that recipe resolves the name the account really signs in under
and refuses a name that is not on this machine — instead of writing a value under whatever name it is
handed, which returns `0` whether or not it hid anybody.

The account it hides is `itadmin`, the local administrative account created by
[`cats create Admin itadmin`](cats-create). There is no parameter for another one: a name typed after
the recipe is ignored with a warning.

`set-registry.bat` starts by deleting a policy value most machines never had, so `reg` prints
`unable to find the specified registry key or value` on the way through. **That line is expected** and
is not the outcome — what is judged is the code of the last command, and the recipe reports it.

## Opening the join

Two ways in, tried in that order, both of them the plain URI of the page — no switch, no argument, no
automation of the wizard itself:

```bat
explorer.exe "ms-settings:workplace"
start "" "ms-settings:workplace"
```

`explorer.exe` hands the URI to the shell **already running in this session**, which brings Settings up
as the signed-in user. That is the way that survives an elevated prompt, where a packaged app is not
always allowed to be activated by an elevated process — and this recipe is run elevated, because its
first two steps write under `HKLM`. `start` is the second try, for a session whose shell is not up.

Neither hands back a usable exit code: `explorer.exe` exits as soon as the shell has taken the URI. What
the recipe judges instead is whether **`SystemSettings.exe` is in the process list** afterwards, read
five times with two seconds in between. Two limits of that check, both known:

- it says the app is **up**, not that it is on the right page. An operator who already had Settings open
  passes it on the first read;
- a machine slow enough to need more than ten seconds fails it while the page is on its way. The two
  registry settings are written either way, and the recipe says so in the warning — the only cost is
  exit code `3` on a machine that was in fact fine.

The built-in `Administrator` account is the case where neither way in is expected to work: packaged apps
are not activated for it. Sign in as an ordinary administrative account for this recipe.

## Exit codes

| Code | Meaning |
|:--:|---|
| `0` | Both settings applied and the join page is up — or the machine is joined to a tenant already, in which case the page was not opened |
| `1` | The sign-in screen is ready, but `itadmin` is not an account of this machine, so nothing was hidden **and the join page was not opened** — the message asks for a second run, and that run opens it |
| `2` | A step failed — an unelevated prompt is the usual reason |
| `3` | Both settings are written, but Settings did not come up. Open it by hand: Settings, Accounts, Access work or school, Connect |

## When to run it

On a machine that is about to be joined to a tenant, **after** the local administrative account exists
and **before** the join:

```bat
cats create Admin itadmin          :: the account this recipe hides
cats deploy Tenant365              :: the sign-in screen, then the join page
```

From an **elevated** prompt: both settings live under `HKLM`.

Running it twice changes nothing and is not an error: both settings are written as they are meant to
be, not toggled, and once the machine is joined the page is no longer opened.

## Showing itadmin again

```bat
cats prepare User itadmin show
```

That removes the value this recipe wrote. The listing itself is turned off with
`set-registry.bat aad-users hide`, which deletes `EnumerateLocalUsers` and leaves the other two values
where they are — see [Configuration scripts](Scripts-Configuration).

## Why `deploy` and not `prepare`

The verb names what the machine is being deployed **into**. [`cats deploy`](cats-deploy) had held
machine-wide hooks alone until this recipe; what the two have in common is that they are run once per
machine, at the end of its preparation, and that they change how the machine behaves afterwards rather
than what is installed on it.
