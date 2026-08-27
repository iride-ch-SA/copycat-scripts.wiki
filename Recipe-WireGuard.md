# Recipe: WireGuard

WireGuard, and the two things a **non-administrator** needs before the tunnels are usable.

```
cats install WireGuard
cats prepare WireGuard <username>
cats prepare WireGuard users
```

## Why a preparation is needed at all

The WireGuard manager is an administrative program: to a standard user it shows nothing it can act on.
Two changes together, and only together, open it up — one machine-wide, one per account.

| Change | Where | Done by |
|---|---|---|
| `LimitedOperatorUI` = `1` (`REG_DWORD`) | `HKLM\SOFTWARE\WireGuard` | [`set-registry.bat wireguard-nonadmin-users enable`](Scripts-Configuration) |
| Membership of the **Network Configuration Operators** builtin group, SID `S-1-5-32-556` | Local groups | `ps\wireguard-operators.ps1` |

`LimitedOperatorUI` is documented by the WireGuard project itself. It is a *limited* interface, which
is the point: the operator can **start and stop** tunnels, and nothing else. Configurations are shown
with every public, private and pre-shared key stripped out; adding, editing, importing, exporting and
removing a tunnel are forbidden; the manager cannot be quit and does not offer updates.

The recipe is independent of the installation order: the value and the group membership can be set on a
machine where WireGuard is not installed yet.

## install

Installs `WireGuard.WireGuard` through [`cats-install-winget.bat`](cats-install). It changes nothing
about permissions — that is `cats prepare`.

## prepare

```bat
cats prepare WireGuard mario
cats prepare WireGuard users
```

The registry value is set first, then read back, and the recipe stops with `2` if it is not there: a
non-elevated prompt fails the write, and `reg` says so in a line that is easy to scroll past.

Then, according to the second argument:

| Argument | Effect |
|---|---|
| a user name | That account is added to the group. A local name, `DOMAIN\mario`, or an Entra account as `AzureAD\mario@tenant.ch` — see below |
| `users` | Every **enabled**, **non-administrative** local account of the machine is added |

**The scan is deliberately narrow.** It skips the accounts that are already operators, the
administrators, the disabled accounts, and the builtin accounts — `Administrator`, `Guest`,
`DefaultAccount`, `WDAGUtilityAccount`, which are the ones below RID 1000. It is also **local only**:
domain and Entra accounts are not local users and no scan can enumerate the ones that will sign in
tomorrow, so on a joined machine the per-name form is the one to use. On an Entra joined machine the
recipe says so at the end of the scan.

## Entra and domain accounts

```bat
cats prepare WireGuard AzureAD\mario.rossi@tenant.ch
cats prepare WireGuard mario.rossi@tenant.ch
cats prepare WireGuard DOMAIN\mario
```

On an **Entra joined** machine a cloud account is a local principal named `AzureAD\<UPN>`, with a SID
of the `S-1-12-1-…` family. It is not in the SAM database, so the `LocalAccounts` cmdlets cannot look it
up by name; the recipe resolves the name to its SID first — through `LookupAccountName`, which is the
call that does know the `AzureAD` domain — and works with the SID from there. The bare UPN is accepted
and gets the prefix; the prefixed form is accepted on a hybrid machine too, where the same UPN turns out
to belong to the on-premises domain.

A name that does not resolve stops the recipe with `2`, and the message names the reason:

| State of the machine | What it means here |
|---|---|
| Entra joined | The form is right, the UPN is not — or the tenant is unreachable |
| Entra **registered** | Cloud accounts are not local principals on this machine and cannot be group members. Registered is not joined |
| Domain joined, not Entra | The form is `DOMAIN\user` |
| Workgroup | Only local accounts can be named |

The membership is read back from the group after it is written, whichever way wrote it, so a silent
failure is reported as a failure.

Administrators are skipped because the limited interface does not apply to them: they already see the
full manager.

**The user must sign out and back in.** Group membership is read into the access token at sign-in, so
an account added while it is signed in keeps the old token and still sees nothing.

## Undoing it

```bat
set-registry.bat wireguard-nonadmin-users disable
```

removes the machine-wide value. Group membership is removed per account, and it is worth removing:
the group grants a few network configuration rights beyond WireGuard.

```powershell
Remove-LocalGroupMember -SID S-1-5-32-556 -Member mario
```

**The group is named by SID here too**, for the same reason the recipe does it: on a localised Windows
`-Group 'Network Configuration Operators'` does not resolve. For a cloud account the member has to be a
SID as well — the `LocalAccounts` module cannot look an `AzureAD\` name up — so take it from what the
recipe printed when it added the account, or use `net localgroup "<translated group name>" AzureAD\user@tenant /delete`.

Removing the membership takes effect at the next sign-in, like granting it.

## History

This recipe replaces `permit-wireguard-to-user.bat`, removed in the same commit. That script named the
group in English, which does not resolve on a localised Windows — on an Italian machine the group is
`Operatori di configurazione di rete` — so it set the registry value, failed to add anybody, and
reported success either way.

Entra accounts came next: the first version of the recipe handed a name carrying a `\` or an `@`
straight to `Add-LocalGroupMember`, which reads the SAM database and does not find a cloud account
there.
