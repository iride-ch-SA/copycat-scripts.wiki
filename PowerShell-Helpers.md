# PowerShell helpers

The four scripts in `C:\Admin\Scripts\ps\`. They are always called by a recipe with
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
