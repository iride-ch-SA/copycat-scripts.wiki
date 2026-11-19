# PowerShell helpers

The twenty-five scripts in `C:\Admin\Scripts\ps\`, plus the two libraries they share (`lib-account.ps1` and `lib-driver-ids.ps1`, below). They are always called by a recipe with
`-noprofile -executionpolicy bypass` — or, for `papercut-hive.ps1`, by the sign-in script a recipe prepares —, never directly by an operator, but knowing what they do explains
the behaviour of the recipes above them.

Every one of them declares `[CmdletBinding()]` and carries a `trap`: an argument a script does not
declare is refused rather than dropped into `$args` unread, and an unhandled error names itself and the
line it came from rather than leaving the caller a bare exit code.

## add-system-path.ps1

```
add-system-path.ps1 <path>
```

Adds a folder to the **machine** PATH, read and written through the registry value rather than through
`setx`. It reads the machine PATH alone, so the user PATH is not merged into it; it compares entries
after trimming, so it does not create a duplicate; and it does not truncate at 1024 characters. Used by
[`cats prepare Scripts`](Recipe-Cats.Scripts) and the reason `set-path.bat` is legacy.

## hid-generator.ps1

```
hid-generator.ps1 [-Verbose]
```

Prints the machine hardware identifier: the SHA-256 of the BIOS serial number, the processor id, the
MAC addresses of the physical adapters and the serial numbers of memory modules and disks. One line on
standard output and nothing else, because the caller captures it with `for /f`. Used by
[`cats create Machine`](Recipe-Machine).

**It takes no argument but `-Verbose`**: there is no salt. An argument it does not declare is refused
with a message, and `-Verbose` writes its walk through the components to the **verbose stream** rather
than to standard output, so a verbose run does not pollute a capture.

## set-localgroup-member.ps1

```
set-localgroup-member.ps1 -username <name> -sid <S-1-5-32-x> [-remove] [-quiet]
```

Adds one account to a builtin local group and **proves the membership by reading the group back**. Used
by [`cats create User`](Recipe-User) for the three memberships it hands out: `Users` `S-1-5-32-545`,
`Administrators` `S-1-5-32-544`, `Remote Desktop Users` `S-1-5-32-555`. It exits `0` when the account is
a member — added now, or already was — and `2` on error: the caller asks for a membership, not for a
change, so an account already in the group is a success.

With **`-remove`** it takes the account out instead, for
[`cats prepare User <account> no-rdp`](Recipe-User#remote-desktop-rdp-and-no-rdp), and the same holds the other way
round: `0` when the account is not a member — taken out now, or never in. Three ways out, in this order:
`Remove-LocalGroupMember` by SID, the `WinNT` ADSI provider, which takes a member by its SID too, and
`net localgroup … /delete`; then the group is read back.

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



## register-logon-task.ps1

```
register-logon-task.ps1 -taskname <name> -command <path> [-sid <S-1-5-32-x>] [-elevated] [-timelimit <PTnH>] [-force] [-quiet]
```

Registers a scheduled task that runs a command at every sign-in of every member of a local group, and
**reads the registered task back** to prove its principal is the group that was asked for. Used by
[`cats deploy Userlogin`](Recipe-Userlogin) and by [`cats resume`](cats-resume).

`-elevated` makes the task run with the highest rights the account has, which is what a task resuming an
installation needs and what a sign-in script does not; `-timelimit` is how long the scheduler lets it run,
ISO 8601, `PT1H` by default. **The run level is part of what is compared** when a task of that name is
already there, so an unelevated task is rewritten instead of being taken for the one that was asked for.

| Code | Meaning |
|---|---|
| `0` | the task is registered and was read back for the group that was asked for |
| `3` | the task was **already** registered for that group, running that command: nothing was changed |
| `2` | any error — including a `-command` that does not exist, because a task pointing at a missing file fails silently at every sign-in |

**A task that is already there is not written over in silence.** Before anything is registered the task
is read back: if it runs the same command for the same group it is reported and left alone, and the
helper exits `3`. Rewriting it would change nothing on the machine and would report a deployment that
did not happen. `-force` registers it again anyway. A task that exists and **does not** match — another
command, or the single-user task a fallback that failed halfway leaves behind — is named on the console,
with what it runs and who for, and then rewritten.

**A code above `1` only reaches a `.bat` caller if `powershell` is invoked with the tail**:

```bat
powershell -noprofile -executionpolicy bypass -command "& C:\Admin\Scripts\ps\register-logon-task.ps1 -taskname '...' -command '...' -sid S-1-5-32-545; exit $LASTEXITCODE"
```

Without `; exit $LASTEXITCODE`, `powershell -command` hands back `1` for **any** non-zero code, so `3`
and `2` arrive as the same number and *already registered* reads as *not registered*. Measured, not
assumed.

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

## lib-account.ps1

Not a script to run: a **library**, dot-sourced by the scripts that have to make sense of an account
name.

```powershell
. (Join-Path $PSScriptRoot 'lib-account.ps1')
```

| Function | Question it answers |
|---|---|
| `Resolve-Principal <name>` | A typed name → the **SID** of a principal this machine knows, local, domain or Entra. Returns `@{ Name; Sid }`, where `Sid` is a `SecurityIdentifier` object and `Sid.Value` its text, or `$null` when no form of the name resolves |
| `Test-LocalAccountName <name>` | Can a **local** account carry this name? `$null` if it can, the reason why not if it cannot. A guard, not a translation: a domain or an Entra account has no local counterpart |

`Sid` is a `SecurityIdentifier` object and `Sid.Value` its text. Compare SIDs with SIDs: comparing one
with its own text never matches, and in these scripts that reads as *not a member* said of a member.

## test-local-name.ps1

```
test-local-name.ps1 -username <name>
```

Says whether a name is one a **local** account can be created under, and nothing else. Exits `0` if it
is, `2` if it is not with the reason on standard error; nothing goes to standard output either way.
It is the guard [`cats create User`](Recipe-User) runs before any of its three creation paths.

Refused: a name carrying `@` (a UPN, so an Entra account), a name carrying `\` (a domain prefix), a
name longer than 20 characters, one containing `" / \ [ ] : ; | = , + * ? < >`, one made of dots and
spaces, one ending with a dot, and one that **begins or ends with a space or a tab**.

The name is judged **exactly as it was typed**, never trimmed first. `cats create User "pippo "` used
to pass the guard — which trimmed the name before looking at it — and then reach `New-LocalUser` with
the trailing space still there: the string checked and the string used were two different ones. The
account is created under the name the caller was handed, so that is the name the guard reads.
[`resolve-logon-name.ps1`](#resolve-logon-nameps1) trims before asking, and it is right to: what it
hands back is the name measured on the machine, not the one typed.

## resolve-logon-name.ps1

```
resolve-logon-name.ps1 -username <name> [-local] [-quiet]
```

Prints the name an account has in `%USERNAME%` once it signs in — the name the per-user files of this
repository are called after, `C:\Admin\Others\<name>.bat` in [`userlogin.bat`](Scripts-Deployment) and
`C:\Admin\Others\<name>.bgi` in [`set-background.bat`](Scripts-Configuration). Used by
[`cats prepare Userlogin`](Recipe-Userlogin). Exits `0` with the name on standard output, `2` with
nothing on it.

**The name goes to standard output and nothing else does**, because the caller captures it with a
`for /f`, which takes standard output and drops standard error. Every message the helper writes — what
it resolved, where it read the answer, every `WARNING` — goes to standard error, where the operator
still reads it on the console.

**What gets typed is not what Windows uses.** A domain account signs in as its `sAMAccountName`, which
needs not be the prefix of its UPN; an Entra account signs in under a name the Cloud AP plugin makes up
from the UPN, so `gianni@tenant.ch` is `gianni` on the machine. The name is therefore **measured on the
machine** wherever the machine can answer, and four sources are asked in this order:

1. `HKU\<SID>\Volatile Environment`, which holds the very `USERNAME` of a session that is open right
   now — no derivation at all, but only for a user who is signed in;
2. `LookupAccountSid`, authoritative for a local or a domain account, where the name it hands back is
   the one that signs in. It answers an Entra account with its UPN, which is *not* that name, so that
   answer is left to the next source;
3. the leaf of `ProfileImagePath` under `ProfileList`, the name Windows gave the profile folder of that
   SID. For an Entra account that has signed in at least once this is the only measurable source. It is
   asked after `LookupAccountSid` because a domain profile folder can carry the `.DOMAIN` or `.000`
   suffix of a profile conflict;
4. what was typed, less any `DOMAIN\` prefix and any `@tenant` suffix. **Derived, not measured**: this
   case prints a `WARNING` telling the operator to check it against `echo %USERNAME%` in a session of
   that user.

The account is resolved to a SID first, with the same cascade of forms as
[`set-localgroup-member.ps1`](PowerShell-Helpers#set-localgroup-memberps1) — the name as typed, then
`AzureAD\` in front of a bare UPN, then the UPN alone. A name that resolves to nothing is not an error:
the user may simply not have signed in on this machine yet, and source 4 answers.

A name that cannot be part of a file name — `\ / : * ? " < > |` — is refused rather than written.

**`-local` changes the contract**: the account has to be a **local** one and nothing is derived. The
name is checked with `Test-LocalAccountName`, the SID is looked up with `Get-LocalUser`, and a name
that resolves to nothing — or to an account that is not local — exits `2` instead of falling through to
source 4. It is the form the callers that write something *per local account* need: the value under
`Winlogon\SpecialAccounts\UserList`, which has no effect at all on a domain or an Entra account, so
deriving a plausible name there would mean writing a value down that takes effect on nobody. Used by
[`cats prepare User <name> show|hide`](Recipe-User).

## set-user-password.ps1

```
set-user-password.ps1 <username> ask|random [-create] [-force]
```

The password path of the [User recipe](Recipe-User), and the reason a password never has to appear on a
command line.

* `ask` — reads the password twice with a masked prompt and compares the two;
* `random` — generates 16 characters over lowercase, uppercase, digits and specials, **shows it once**
  under the host name of the machine and clears the console immediately afterwards. The host name is
  the one in `HKLM\SYSTEM\CurrentControlSet\Control\ComputerName\ComputerName`, the name after the next
  restart, as in `set-autologon.ps1`; a rename still pending is pointed out. The password is stored
  nowhere: copy both into the password manager before pressing Enter;
* `-create` — creates the account instead of only setting the password;
* `-force` — proceeds even when PowerShell transcription is enabled.

**`random` refuses to run under an active transcription policy**, machine or user, because everything
shown on screen would be written to the transcript file; it reports the policy key and the transcript
folder. A transcript started by hand with `Start-Transcript` cannot be detected.

In every case the account is left enabled and without an expiry date.

## remove-user.ps1

```
remove-user.ps1 -username <name|SID> [-ProfileMode ask|delete|keep]
```

The helper behind [`cats remove User`](Recipe-User#remove). Finds the SID — the cascade of
`lib-account.ps1`, then the names cached under `IdentityStore` — and tells the account apart by it:
local when the SAM answers for it or the SID belongs to this machine, tenant on `S-1-12-1`, domain on any
other `S-1-5-21`. Then, in this order: the refusals, the profile question, the local group memberships
of a domain or tenant account (read through `Get-LocalGroupMember`, with the `WinNT` provider as the
fallback, and read back after the removal), the profile, the local account, the `IdentityStore` cache
and the `LogonUI` last-signed-in values. Exit codes `0`, `1` refused with nothing touched, `2` removed
in part.

## clear-downloads.ps1

```
clear-downloads.ps1 [-Account itadmin] [-Mode ask|yes] [-Folder <path>]
```

Empties the Downloads folder of the account running it, after the password of `itadmin` is set by the
[User recipe](Recipe-User#the-downloads-folder-of-itadmin). Only when `%USERNAME%` is `-Account`: the
folder is read from `HKCU`, so run by anybody else it touches nothing and asks nothing, and exits `0`.

* `-Mode ask` — names the folder, the number of items and their size, and empties it after `y` or
  `yes`; anything else leaves it;
* `-Mode yes` — empties it without asking;
* `-Folder` — skips the registry and works on the folder given, which is how the script is proved
  away from Windows.

The folder is the Downloads known folder, `{374DE290-123F-4565-9164-39C4925E467B}` under
`User Shell Folders`, expanded, with `%USERPROFILE%\Downloads` as the fallback. `desktop.ini` is kept.
A folder that is the profile, a drive root, `%SystemRoot%` or `%PUBLIC%` is refused. Items are deleted,
not recycled.

Exits `0` when the folder was emptied, was already empty or missing, was left by the answer, or is not
the running account's; `2` when something stayed in it — a file in use — or the folder was refused.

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

## onlyoffice-fetch.ps1

```
onlyoffice-fetch.ps1 -Out <folder> [-Lang <culture>]
```

Lookup, decision and download for [`cats install OnlyOffice`](Recipe-OnlyOffice) in one call. It reads
`appcast.json`, the feed the editors' own updater reads, for the current version and the MSI of this
machine's architecture with its MD5; prints `VERSION`, `OSUICULTURE` and `LOCALE`, then `INSTALLED`
and `CURRENT=1` when that version is already on the machine, in which case nothing is downloaded.
Otherwise it downloads from `download.onlyoffice.com`, then from GitHub, checks the MD5 against the
feed and the Authenticode signer against **Ascensio System SIA**, and prints `FILE`, `SOURCE` and
`FETCHED` — or `ERROR` and exit `2`, with a `NOTE` line for each source that failed.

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

## remove-teams.ps1

Takes every Microsoft Teams off the machine and reports what it took: the `MSTeams` and
`MicrosoftTeams` packages for all users, their provisioned copies, the `Teams Machine-Wide Installer`
MSI, the per-user classic copy in every profile listed under `ProfileList`, and the `Run` value that
reinstalls classic Teams at logon. Used by [`cats clean Microsoft.Teams`](Recipe-Microsoft.Teams),
which is where the whole picture is described.

Exits `0` when something was removed, `1` when there was nothing to remove and `2` when a removal
failed — so the recipe can tell an already clean machine from a failure. It refuses to start without an
elevated prompt, and it prints its progress through `Write-Host` with colours rather than escape
sequences, because `msiexec` and the Squirrel uninstaller are free to leave the console's
virtual-terminal mode off when they return.

## clean-windows.ps1

```
clean-windows.ps1 [-List]
```

Removes a fixed list of consumer apps for all users together with their provisioned copies, writes a
fixed list of per-user settings — the All section of the Start menu in List view, no promoted apps, no
Bing results, no recommendations and tips, no advertising ID, no game recording — in the default
profile and in every user profile, loading with `reg load` the hives of users who are not signed in,
and a few machine settings: fast startup off, diagnostic data at Required, advertising ID and game
recording off by policy. Refuses to run unless `InstallationType` is `Client` and the build is 22000 or
later. With `-List` it reports and changes nothing. Used by
[`cats clean Microsoft.Windows`](Recipe-Microsoft.Windows), where both lists and their reasons are
written down.

Exits `0` when something was changed (or, with `-List`, would be), `1` when there was nothing to change
and `2` when the machine is not a Windows 11 workstation, the prompt is not elevated or a change failed.
The hives are read and written with `reg.exe`, not through the registry provider, whose open handles
would make `reg unload` fail.

## driver-scan.ps1

```
driver-scan.ps1 [-Path <folder>] [-Check] [-Rounds <n>]
```

Finds the devices this machine has no working driver for, finds the driver packages under `-Path`
(`C:\Admin\Drivers` by default) that claim one of *those* devices, and installs them with
`pnputil /add-driver <inf> /install`. With `-Check` it reports and installs nothing. Used by
[`cats install Drivers`](Recipe-Drivers), which is where the reasoning is written down.

What needs a driver is read from Windows — a present device whose status is not `OK`, with a problem
code a driver can answer, `28` first among them — rather than from any hardware list; the codes that
mean disabled, unplugged or awaiting a restart are counted and named instead. What fits is decided by
[`lib-driver-ids.ps1`](#lib-driver-idsps1), shared with `asus-driver-fetch.ps1` so that the fetch and
the install agree on the word *fits*.

**It looks more than once.** A bus driver in charge enumerates children that did not exist when the run
started, so the scan repeats — enumerate, match, install what has not been tried — until a pass finds
nothing new, with `-Rounds` (four) as a ceiling. A device that turns up halfway through is named as
such. The `.inf` files are read once and kept, so a pass costs one enumeration.

**A package for another architecture is left alone.** `[Manufacturer]` says what an inf can be
installed on, and an inf that decorates its model sections with `NTx86` alone has nothing to do on an
x64 machine.

**A package signed with an expired certificate is stepped over, not failed.** `pnputil` answers
`0x800B0101` and Windows will not stage it whatever this script does — the only way in would be to
turn the machine's signature enforcement off. It is named on the console and the run goes on.

Exits `0` when a driver was installed and every device that needed one works now, `1` when every
device is already working, `2` on a failure or an unelevated prompt, `3` when a device is still
without a driver — the one case that needs a person — and `4` when a driver was installed and
`pnputil` asked for a restart before it is fully in charge.

**`4` is answered before `2` and `3`**: a restart pending says the run is not over, and what is still
unclaimed cannot be counted while a package waits for a restart to take charge. A package that failed
to install is named on the console either way.

The device state is read back after installing, so the last line is how many devices work now, not how
many packages were handed over.

## asus-driver-fetch.ps1

```
asus-driver-fetch.ps1 [-Path <folder>] [-Model <sku>] [-OsId <n>] [-MaxSizeMB <n>]
                      [-InfPack] [-NoInfPack] [-All] [-Check] [-Force]
```

Fills the driver library of an ASUS NUC from the ASUS download catalogue, so that `driver-scan.ps1`
has something to match the devices against. Used by [`cats prepare Drivers`](Recipe-Drivers).

The model is `Win32_BaseBoard.Product` as it stands: the board, not the kit name, which is a different
catalogue. The endpoint is
`product.asmx/GetPDDrivers`, undocumented by ASUS, credential-free, and it answers a model it does not
know with a null result rather than an error. Every package is verified against the sha256 the
catalogue publishes, unpacked under `<Path>\ASUS\<package>`, and marked with a `.asus-source.txt`
that holds title, url and hash so the next run does not pull 900 MB down again.

**Unpacking goes through `tar.exe`**, bsdtar, in Windows since 10 1803, with `Expand-Archive` and the
.NET call behind it as fallbacks. Only `tar.exe` survives a path longer than 260 characters, and some
of these packages have them.

**The family INF pack is a fallback, taken by itself.** After the single packages are unpacked the
library is read back with the same matcher `cats install Drivers` uses, and a device that *nothing*
claims sends the fetch after the family pack, size ceiling or not. Some drivers exist in a catalogue
only inside that pack.

`-InfPack` takes the pack **instead of** the single packages: one download of over a gigabyte rather
than a dozen, at the versions the pack carries. `-NoInfPack` refuses the pack whatever is missing.
Asked together, the refusal wins.

**The size ceiling is applied to the size the server reports.** The catalogue figure can be wrong by
three orders of magnitude — `Intel Graphics V101.5972` is published as 1.99 MB and is 1 011 MB on the
wire — so each package under the published ceiling is asked for its real `Content-Length` with a `HEAD`
before it is taken; a figure that disagrees is printed as both, and a package that is really over the
ceiling is left out like any other.

Exits `0` when at least one package was added, `1` when there was nothing to add, `2` on a failure and
`3` when this is not an ASUS board or the catalogue has no entry for the model. A device left
unclaimed after all of it is named on the console but does not change the code: what was asked for
here was to fill the library.

## lib-driver-ids.ps1

Not a script to run: a **library**, dot-sourced by the two driver scripts, holding the one question
both of them have to answer the same way — does this package know about this device?

```powershell
. (Join-Path $PSScriptRoot 'lib-driver-ids.ps1')
```

| Function | Question it answers |
|---|---|
| `Get-DeviceIds <instanceId>` | The ids a device enumerates with, hardware and compatible, with the ones naming only a vendor or only a device class dropped |
| `Get-InfFacts <file>` | The hardware ids an `.inf` claims and the architectures it has `[Manufacturer]` sections for, in one pass over the file |
| `Test-IdMatch <deviceId> <infId>` | Do the two name the same part — the same id, or one of them cut short at a field boundary |
| `Test-InfFitsArchitecture <facts> <arch>` | Has this inf anything to install on this machine's architecture |
| `Test-InfIsExtension <text>` | Is this an extension inf — `Class=Extension`, its own `ClassGuid`, an `ExtensionId` — that is, settings on top of a driver rather than one |
| `Get-DriverMatches -Path -Devices -Architecture` | The above over a whole library: which package fits which device, **which device nothing can serve**, and which is claimed by an extension alone, which comes to the same thing |

**The ids that name only a vendor or only a device class are dropped.** A device does not enumerate
with the id of its part alone: the bus driver hangs a ladder of compatible ids under it, and the last
rung of the PCI one is the vendor by itself. `PCI\VEN_8086` sits on every Intel device of a board and
every inf naming any Intel part starts with those same twelve characters, so an id that stops at the
vendor matches everything and says nothing.

**An extension inf claims a device without covering it.** It supplements the package that installs the
driver and has none of its own; Windows stages it and reports it as updated on the device, which reads
like success while the device stays without a driver. An extension counts in `Relevant`, flagged, and
never in the coverage.

`Uncovered` is what `asus-driver-fetch.ps1` reads: a device nothing can serve is the signal that the
catalogue still owes this machine a package.

## remove-virtio.ps1

```
remove-virtio.ps1 [-Check] [-Provider <regex>]
```

Takes the VirtIO driver packages of a Proxmox image out of the machine driver store. Used by
[`cats clean Wildcat virtio`](Recipe-Cats.Wildcat), which uninstalls the guest software with winget
first: the two are different things, and uninstalling a program does not remove what `pnputil` staged.

Candidates are the packages whose `ProviderName` matches `-Provider`, `red hat` by default. They are
read with `Get-WindowsDriver -Online`, without `-All`, so the third-party store alone — an inbox driver
is never a candidate — and through a **property** rather than console output, which keeps it working on
a localised machine where `pnputil /enum-drivers` prints *Nome fornitore*.

**A package a present device is running on is named and left alone.** The inf of each device is read
from `DEVPKEY_Device_DriverInfPath`, so a machine still standing on VirtIO — imaged and not yet moved
to real hardware — keeps what it is standing on; a package marked boot critical is left alone too. The
removal is `pnputil /delete-driver` with **no** `/force`: pnputil refusing to remove a package in use is
the last guard between a deployment and a machine that does not boot.

Exits `0` when something was removed — with `-Check`, when something would be —, `1` when that provider
has nothing in the store, `2` when the store could not be read, and `3` when every candidate was in use
and none could be removed. Rolling back: the packages come from the virtio-win iso and are re-staged
with `pnputil /add-driver`. Nothing here touches a device, only the store. Needs an elevated prompt.

## set-autologon.ps1

```
set-autologon.ps1 [-Mode on|off|status] [-Username <name>] [-Password <secret>]
                  [-Answer <path>] [-AppPath <folder>]
```

Turns the Windows automatic logon on and off, so a chain that restarts the machine several times gets
through its own restarts without a sign-in at each one. Used by
[`cats clean Wildcat`](Recipe-Cats.Wildcat) — on as its first step, off as its last — and by
[`cats resume`](cats-resume), which asserts it again before every restart it orders and switches it off
whenever a chain ends, however it ends.

Enabling runs `Autologon.exe` from `C:\Admin\Apps` with `/accepteula`, and the Sysinternals eula flag
is written to the registry as well: an unattended chain that stops on a dialog nobody is in front of is
worse than one that does not start. Disabling does **not** go through Autologon at all — the
Sysinternals page offers only the Disable button and the shift key, and no command line — so the script
writes `AutoAdminLogon` to `0` under `Winlogon` and removes `DefaultUserName`, `DefaultDomainName` and
any `DefaultPassword` another tool may have left there in clear.

**Both directions read the registry back**, because Autologon does not verify the credentials it is
given and answers nothing useful: what the console reports is the state of the machine, not the return
of a command.

**The logon is written for the name the machine will have at the next restart**, read from
`HKLM\SYSTEM\CurrentControlSet\Control\ComputerName\ComputerName`, not from `%COMPUTERNAME%`. A
stored automatic logon carries a machine name, and `cats prepare Machine` renames the machine and then
asks for a restart: written with the running name, the logon would not take at the boot that follows.
With no rename pending the two names are the same.

**The account and its password come from the answer file**, `config\autounattend.xml`, where the
account is created: `itadmin`, with the deployment default. `-Username` and `-Password` override them.
The password is never printed, and **no password is ever changed here** — changing the `itadmin`
password is a step the operator runs by hand at the end of the procedure.

Exits `0` when the automatic logon is on after an `on`, or was on and is now off after an `off`, or is
on for `status`; `1` when there was nothing to do; `2` on a failure; `3` when `on` was asked for and
Autologon is not on the machine. Needs an elevated prompt: it writes under `HKLM`.

## windows-update.ps1

```
windows-update.ps1 [-check] [-quiet]
```

One pass of Windows Update through `PSWindowsUpdate`, installed with `-IgnoreReboot`, and an answer the
caller can act on. Used by [`cats update Microsoft.Windows`](Recipe-Microsoft.Windows), which `cats update Windows` calls.

Windows Update does not show everything it has in one go: a cumulative update installs, the machine
restarts, and only then does the next one appear. So a single pass cannot say *this machine is up to
date* — it can only say *this pass installed something and a restart is pending*, and the caller runs it
again after the restart until a pass finds nothing. That loop is [`cats resume`](cats-resume), not this
file.

Exits `0` when nothing is left to install and no restart is pending, `1` when a restart is needed before
the next pass, and `2` when `PSWindowsUpdate` is missing or the update service did not answer. A restart
is read from the three places Windows records one — the servicing stack key, the Windows Update key, and
`PendingFileRenameOperations` — because none of them is the one the others are.

`-check` reports and installs nothing.

## clean-temp.ps1

Clears the logs and the temporary files of the machine, and reports how much it freed. Used by
[`cats clean tmp`](cats-clean), which is where the list of what goes and what stays is described.
Written for what comes before a `sysprep`.

`-List` says what would go and how much it is worth without removing anything. `-KeepPath <folder>`
is the one tree that must survive: the shadow copy the calling run reads its `.bat` files from lives
under the temporary folder, so a plain sweep would delete the code that is running — an ancestor of
that path is protected too. `-WindowsDir`, `-UsersDir` and `-SystemDrive` exist so the sweep can be
run against a tree that is not a real Windows installation, which is the only way this file can be
proved from somewhere that is not Windows; passing `-WindowsDir` also turns off the machine-wide
steps (elevation check, event logs, recycle bin).

Exits `0` when something was cleared, `1` when there was nothing to clear and `2` when it cannot
work — no elevation, or not one of the folders it clears exists. A file in use is not a failure: it
is left in place and counted in a warning. A path longer than `MAX_PATH` stops the .NET call and not
the shell, so a removal that fails that way is retried through `cmd` with the `\\?\` prefix before
the item is given up on.

## retrim-volumes.ps1

Runs `Optimize-Volume -ReTrim` on every volume of the machine that can take it. Used by
[`cats clean disks`](cats-clean), which is where the reason is described: on a virtual machine a
delete frees space inside the guest and nothing at all in the `vmdk` or the `vhdx`, and the retrim is
what tells the layer underneath that those blocks are free.

It takes every fixed NTFS or ReFS volume with a drive letter whose file system is not asking to be
repaired — `Scan Needed`, `Spot Fix Needed` and `Full Repair Needed` are `chkdsk` work, not this.
Removable and network drives, CD-ROMs, RAW, FAT32 and exFAT cannot carry the operation. A volume with
no drive letter answers with the NUL character and not with an empty string, which is the detail that
decides whether the EFI and recovery partitions are recognised as such: they are left out unless
`-All` is given. A volume whose storage stack does not pass TRIM through refuses the retrim; that is
reported and the remaining volumes are done.

`-List` names the volumes a retrim would take and stops there. `-TestVolumes` is a test hook standing
in for `Get-Volume`, so the choice of the volumes — the part that can get this wrong — can be
exercised from a machine that is not Windows.

Exits `0` when at least one volume was retrimmed, `1` when there was no volume to retrim or not one
took it, and `2` when it cannot work — no elevation, or no `Optimize-Volume` on the machine.

## papercut-hive.ps1

```
papercut-hive.ps1 [-Config <json>] [-Installer <exe>] [-InstallerUrl <url>] [-Timeout <seconds>] [-NoRestart]
papercut-hive.ps1 -Fetch [-Installer <exe>] [-InstallerUrl <url>]
papercut-hive.ps1 -EdgeNode [-Config <json>] [-Installer <exe>] [-InstallerUrl <url>] [-EdgeTimeout <seconds>]
```

Installs the PaperCut Hive print client for the user who runs it and links it to that user's UPN, each
step only when it is missing, so it can run at every sign-in. Called from `C:\Admin\Others\userlogin.bat`,
where [`cats prepare PaperCut.Hive`](Recipe-PaperCut.Hive) puts it; the page of the recipe describes
the steps and the key file. It runs as the user, never as SYSTEM: the client is per user and SYSTEM has
no UPN.

- **`-Fetch`** only makes sure the installer is there, downloading it if it is not, in any context and
  without the key file. It is what `cats prepare PaperCut.Hive` calls. Exits `0` or `6`.
- **`-EdgeNode`** installs the edge node instead, from an elevated prompt, with the `Region` and
  `SystemKey` of the key file; it is what [`cats install PaperCut.Hive`](Recipe-PaperCut.Hive) calls.
  Once the edge node is there, an installer still running 30 seconds later is stopped, as PaperCut
  advises; one still running after `-EdgeTimeout` seconds (600) is stopped and is a failure. Exits `0`
  when the edge node is there, installed now or before, `2` the installation failed, `5` and `6` as
  below, `9` the prompt is not elevated.
- **Finding the edge node**: a user may be refused a look at the service, and `Get-Service` then
  answers *access denied* as a terminating error that `-ErrorAction` does not silence. So it is not
  used: the edge node is looked for as `C:\Program Files\PaperCut Hive\pc-edgenode-service.exe`, as the
  key `HKLM\SYSTEM\CurrentControlSet\Services\pc-edgenode-service`, and as a running
  `pc-edgenode-service` process, each probe in a `try` of its own, and one is enough.
- **Waiting for the installer**: `Start-Process -PassThru` and `WaitForExit()`, not `-Wait`, which
  also waits for every process the installer starts — the print client among them, which does not end.
  The installer's exit code is checked, then the client executable is awaited for `-Timeout` seconds
  (120 by default).
- **Downloading it**: to `<installer>.download`, renamed once complete, so a download cut short leaves
  no truncated installer in `C:\Admin\Installers` for the next user.
- **Native commands** (`whoami`, `pc-print-client-service.exe`) run with `ErrorActionPreference`
  `Continue`: under `Stop`, Windows PowerShell 5.1 turns what they write to standard error into a
  terminating error, and an account with no UPN would end on the trap instead of on its own code.
- **After the link** the print client is restarted, as PaperCut prescribes: a running client picks the
  link up only after a restart. `-NoRestart` skips it. A non-zero answer of `link-with-email` with
  `userclient.ident` written all the same is reported as a warning.
- **No key is written to the console.**

Exits `0` installed and linked, whether or not anything had to be done; `1` no edge node on the
machine; `2` the installation failed; `3` no UPN for the user, a local account; `4` the link was not
written; `5` the key file is missing or incomplete; `6` the installer is missing and the download
failed; `7` it runs as SYSTEM; `8` an unexpected error, named on the console with its line.


## windowsapp.ps1

```
windowsapp.ps1 [-Name <package>] [-Family <family name>]
windowsapp.ps1 -Machine [-Name <package>] [-Family <family name>] [-DefaultProfile <folder>]
```

Windows App for every user of the machine, in two halves, like `papercut-hive.ps1`.

- **`-Machine`**, from an elevated prompt, is what [`cats install WindowsApp`](Recipe-Microsoft.WindowsApp)
  calls after winget. It checks with `Get-AppxProvisionedPackage -Online` that the package is
  provisioned, and provisions it itself if it is not — winget, finding the app already registered for
  the administrator, upgrades it instead, and an upgrade with nothing newer provisions nothing. The
  package is on the machine then, so it is provisioned by its family name with
  `PackageManager.ProvisionPackageForAllUsersAsync`, the call winget makes, and nothing is downloaded.
  That is a WinRT call, which Windows PowerShell reaches and PowerShell 7 does not. Then it pins the app
  to the taskbar of new profiles (below). Exits `0` provisioned and pinned, `2` not provisioned, `4`
  provisioned but not pinned, `8` an unexpected error, `9` the prompt is not elevated.
- **Without `-Machine`**, at every sign-in, as the user: if the app is not registered for the user it
  registers it from the package on the machine, `Add-AppxPackage -RegisterByFamilyName -MainPackage`,
  with no administrator and no download. It does not install the app per user with winget. Exits `0`
  registered, now or before, `2` not registered, `7` it runs as SYSTEM, `8` an unexpected error.
- **The taskbar pin**: a `taskbar:UWA` element in `LayoutModification.xml` of the Default profile,
  `AppData\Local\Microsoft\Windows\Shell`, which Windows 11 reads at the first sign-in of a new profile.
  No `PinListPlacement`, so the default pins stay and the app comes after them. The AppUserModelID is
  read from the `AppxManifest.xml` of the package on the machine, not written by hand. A file already
  there is not replaced: the pin is added to each of its pin lists, and the original is kept once as
  `LayoutModification.xml.cats-bak`; a file that is not a `LayoutModificationTemplate` is left alone.
