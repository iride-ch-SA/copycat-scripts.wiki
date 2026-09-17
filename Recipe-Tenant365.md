# Recipe: Tenant365

```bat
cats deploy Tenant365
```

Gets the machine ready for a **Microsoft 365 / Entra ID tenant**: the sign-in screen lists the accounts
that will sign in on it, and the local administrative account is taken off that list.

**It does not join the tenant.** The join is done from Settings, or by a provisioning package. This
recipe runs before it, so that the tenant account can be picked on the first sign-in.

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

## Exit codes

| Code | Meaning |
|:--:|---|
| `0` | Both settings applied |
| `1` | The sign-in screen is ready, but `itadmin` is not an account of this machine, so nothing was hidden |
| `2` | A step failed — an unelevated prompt is the usual reason |

## When to run it

On a machine that is about to be joined to a tenant, **after** the local administrative account exists
and **before** the join:

```bat
cats create Admin itadmin          :: the account this recipe hides
cats deploy Tenant365              :: the sign-in screen, before the join
```

From an **elevated** prompt: both settings live under `HKLM`.

Running it twice changes nothing and is not an error: both settings are written as they are meant to
be, not toggled.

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
