# PowerShell helpers

The ten scripts in `C:\Admin\Scripts\ps\`. They are always called by a recipe with
`-noprofile -executionpolicy bypass`, never directly by an operator, but knowing what they do explains
the behaviour of the recipes above them.

## add-system-path.ps1

```
add-system-path.ps1 <path>
```

Adds a folder to the **machine** PATH, read and written through the registry value rather than through
`setx`. It reads the machine PATH alone, so the user PATH is not merged into it; it compares entries
after trimming, so it does not create a duplicate; and it does not truncate at 1024 characters. Used by
[`cats prepare Scripts`](Recipe-Cats.Scripts) and the reason `set-path.bat` is legacy.

## hid-generator.ps1

Prints the machine hardware identifier: the SHA-256 of the BIOS serial number, the processor id, the
MAC addresses of the physical adapters and the serial numbers of memory modules and disks. An optional
argument is mixed in as an extra component, giving a different id for the same machine. Used by
[`cats create HID`](Recipe-HID).

## set-localgroup-member.ps1

```
set-localgroup-member.ps1 -username <name> -sid <S-1-5-32-x> [-quiet]
```

Adds one account to a builtin local group and **proves the membership by reading the group back**. Used
by [`cats create User`](Recipe-User) for the three memberships it hands out: `Users` `S-1-5-32-545`,
`Administrators` `S-1-5-32-544`, `Remote Desktop Users` `S-1-5-32-555`. It exits `0` when the account is
a member — added now, or already was — and `2` on error: the caller asks for a membership, not for a
change, so an account already in the group is a success.

**The group is named by SID, never by name.** On a localised Windows the builtin groups are translated —
`Operatori di configurazione di rete` was measured on an Italian machine, and `Utenti`,
`Amministratori`, `Utenti desktop remoto` are the same case — so the hardcoded
`net localgroup administrators <name> /add` the recipe used before is a defect waiting for a
non-English machine. The account is resolved with `NTAccount.Translate`, the call behind
`LookupAccountName`, so a local name, a `DOMAIN\user` and an Entra account as `AzureAD\user@tenant`
are all accepted.

**Two ways in** are tried: `Add-LocalGroupMember` with group and member both by SID, then
`net localgroup`. The group is then read back with `Get-LocalGroupMember`, falling back to the `WinNT`
ADSI provider when a single orphaned SID makes the cmdlet refuse the whole group.

It replaces `set-rdpuser.ps1`, which added the user to Remote Desktop Users but exited `0` even when the
addition had failed, and never read the group back.

## register-logon-task.ps1

```
register-logon-task.ps1 -taskname <name> -command <path> [-sid <S-1-5-32-x>] [-quiet]
```

Registers a scheduled task that runs a command at every sign-in of every member of a local group, and
**reads the registered task back** to prove its principal is the group that was asked for. Used by
[`cats deploy Userlogin`](Recipe-Userlogin). Exits `0` when the task is registered and verified, `2` on
any error — including a `-command` that does not exist, because a task pointing at a missing file fails
silently at every sign-in.

**The principal is a group, not a user.** A logon task registered the plain way — `schtasks /create
/sc onlogon` — belongs to the account that created it and starts for nobody else. On a Wild Cat that is
the operator's account, so the sign-in script would work during the deployment and never again.

**Two ways, and no manual step in either.** The first is `Register-ScheduledTask` with a group
principal. If the `ScheduledTasks` module is missing or the call is refused, the second way creates the
task with `schtasks /create /sc onlogon`, reads its definition back with `schtasks /query /xml ONE`,
and imports it again with three things changed:

* the `<Principal>` becomes `<GroupId>` with the SID, at `LeastPrivilege`;
* the `<UserId>` inside `<LogonTrigger>` is removed — a logon trigger carries the account it was made
  for, and a task that belongs to the group but triggers for one user still starts for one user;
* the two battery settings and the execution limit are brought to the values of the first way.

Whichever way was taken, the task is read back and its principal compared with the SID that was asked
for. Nothing is ever left for the operator to finish in `taskschd.msc`.

**The group is named by SID**, `S-1-5-32-545` by default, for the same reason as
`set-localgroup-member.ps1` above: on a localised Windows `Users` is `Utenti`. The SID is translated to
the local name with `SecurityIdentifier.Translate` before `New-ScheduledTaskPrincipal -GroupId` is given
it, and the principal read back is translated the other way before being compared.

Two settings are deliberately not the defaults of `New-ScheduledTaskSettingsSet`: the task **may start
on battery** and is not stopped when the machine goes onto battery. A sign-in script a laptop skips
when unplugged is a sign-in script that runs at the desk and nowhere else. It runs unelevated
(`-RunLevel Limited`), with the rights of whoever signs in.

## set-user-password.ps1

```
set-user-password.ps1 <username> ask|random [-create] [-force]
```

The password path of the [User recipe](Recipe-User), and the reason a password never has to appear on a
command line.

* `ask` — reads the password twice with a masked prompt and compares the two;
* `random` — generates 16 characters over lowercase, uppercase, digits and specials, **shows it once**
  and clears the console immediately afterwards. It is stored nowhere: copy it into the password manager
  before pressing Enter;
* `-create` — creates the account instead of only setting the password;
* `-force` — proceeds even when PowerShell transcription is enabled.

**`random` refuses to run under an active transcription policy**, machine or user, because everything
shown on screen would be written to the transcript file; it reports the policy key and the transcript
folder. A transcript started by hand with `Start-Transcript` cannot be detected.

In every case the account is left enabled and without an expiry date.

## nvidia-driver-lookup.ps1

```
nvidia-driver-lookup.ps1 [-Name "<GPU model>"] [-Psid <series id>]
```

Detects the NVIDIA GPU physically present, maps it to its NVIDIA product series, asks NVIDIA's driver
lookup service for the current full package and prints the answer as `KEY=VALUE` lines: `GPU`, `FORM`,
`SERIES`, `PSID`, `PFID`, `OSID`, `VERSION`, `RELEASED`, `SIZE`, `FILE`, `URL` — or a single `ERROR`
line and exit `1`. Used by [`cats install nvidia`](Recipe-Nvidia), which is where the reasoning behind
the series table is written down.

Detection reads `Win32_VideoController` first and falls back to the `PCI\VEN_10DE` device in
`Win32_PnPEntity`, because Windows names an adapter only when a driver already claims it — and this
script runs on machines that have none. `-Name` overrides the detected name, `-Psid` forces the series.

## nvidia-app-lookup.ps1

```
nvidia-app-lookup.ps1
```

Resolves the current **NVIDIA App** installer and prints `APPVERSION`, `APPFILE` and `APPURL` as
`KEY=VALUE` lines — or a single `ERROR` line and exit `1`. No parameters. Used by
[`cats install nvidia`](Recipe-Nvidia), because the display driver full package does not carry the App.

There is no service to ask here, unlike the driver: the version is read out of the markup of
<https://www.nvidia.com/en-us/software/nvidia-app/>, which carries the URL of the current build, and the
highest version found on the page wins. **Nothing is hardcoded and nothing is assembled** — if the page
stops matching, the script fails with a message naming the page instead of falling back to a frozen
version that would install a stale App silently.

## libreoffice-lookup.ps1

```
libreoffice-lookup.ps1 [-Branch latest|previous] [-Arch x86_64|aarch64] [-Lang <code>]
```

Resolves the current **LibreOffice** release, its Windows MSI and the UI language this machine should
be installed in, and prints them as `KEY=VALUE` lines — `VERSION`, `FILE`, `URL`, `RELPATH`, `LANG`,
`UILANGS`, `HELPFILE`, `OSUICULTURE` — or a single `ERROR` line. Used by
[`cats install LibreOffice`](Recipe-LibreOffice), where the language mapping and the reason it has to
be computed at all are explained.

`RELPATH` is the release path on its own — `stable/26.8.0/win/x86_64` — because the download does not
go to the URL: it goes through `tdf-fetch.ps1` below. `URL` is still emitted, and still required to
appear in TDF's download page, because that is what proves the version and the architecture are
published, and it is the address to give a human when a download fails.

## wireguard-operators.ps1

```
wireguard-operators.ps1 -username <name>
wireguard-operators.ps1 -all
```

Adds local accounts to the builtin **Network Configuration Operators** group, which is the group
WireGuard's `LimitedOperatorUI` grants the start/stop rights to. Called by
[Recipe-WireGuard](Recipe-WireGuard); exits `0` when something changed, `1` when there was nothing to
do, `2` on error.

**The group is resolved by SID, `S-1-5-32-556`, never by name.** On a localised Windows the builtin
groups are translated — `Operatori di configurazione di rete` on an Italian machine — and
`Add-LocalGroupMember -Group 'Network Configuration Operators'` throws. It is the defect that made the
script this helper replaces do nothing on the machines it was written for.

**The account is resolved by SID too**, with `NTAccount.Translate`. That is the call behind
`LookupAccountName`, which is what `net localgroup` and the `WinNT` provider also use, and on an Entra
joined machine it is the only thing that answers for the `AzureAD` domain: the `LocalAccounts` module
reads the SAM database, where a cloud account does not exist. Three forms are tried, in order — the name
as typed, then `AzureAD\` in front of a bare UPN, then the UPN alone when `AzureAD\` was typed and the
account is really an on-premises one. When none of them resolves, the helper reads `dsregcmd /status`
and says whether the machine is Entra joined, Entra *registered*, domain joined or in a workgroup,
because those four states need four different answers.

**Adding has three ways in**, tried until one answers: `Add-LocalGroupMember -Member <SID>`, then
`IADsGroup::Add` through the `WinNT` provider, then `net localgroup <group> <name> /add`. Whichever
answered, **the group is read back** and the SID looked for: a way that reports success while adding
nobody is exactly the failure this helper exists to remove.

`-all` skips administrators, disabled accounts, accounts already in the group, and the builtin accounts
below RID 1000. It reads the SAM database, so it never sees cloud accounts: on an Entra joined machine
it says so and the per-name form is the one to use. Membership is read with `Get-LocalGroupMember` and,
when that refuses the whole group — one orphaned SID, or one cloud SID it cannot map back to a name —
through the `WinNT` ADSI provider, which always answers.

## tdf-fetch.ps1

```
tdf-fetch.ps1 -Path <release path> -File <file name> -Out <full destination> [-Optional]
```

Downloads one file published by The Document Foundation from whichever mirror answers, verifies its
Authenticode signature, and prints `SOURCE`, `FETCHED` and `SIGNER` — or `MISSING=1` under `-Optional`
when the file simply does not exist, or `ERROR` and exit `2`. Every source that refused leaves a `NOTE`
line, so a failure names what each one answered.

It exists because `download.documentfoundation.org`, the official mirror redirector, is the one TDF
host that fails on this fleet: it closes the connection on a send, or accepts one and never answers,
while four direct mirrors serve the same tree normally. The redirector is still tried first, then
init7, kumi.systems, RWTH Aachen and dotsrc. See
[Recipe-LibreOffice](Recipe-LibreOffice) for the signature check, the one-byte probe and the `.part`
file, which are the three things that make walking a mirror list safe rather than merely hopeful.

**Not LibreOffice-specific.** Any recipe that needs a file from the TDF tree can call it with the
release path and a file name.
