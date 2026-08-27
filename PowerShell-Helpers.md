# PowerShell helpers

The eight scripts in `C:\Admin\Scripts\ps\`. They are always called by a recipe with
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

## set-rdpuser.ps1

```
set-rdpuser.ps1 <username>
```

Adds the user to the local **Remote Desktop Users** group. Used by [`cats create User`](Recipe-User)
when neither `no-rdp` nor `Administrators` was given — administrators already have remote access.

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

`-all` skips administrators, disabled accounts, accounts already in the group, and the builtin accounts
below RID 1000. Membership is read with `Get-LocalGroupMember` and, when that refuses the whole group
because one member is an orphaned SID, through the `WinNT` ADSI provider, which always answers.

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
