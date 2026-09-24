# Configuration files

The contents of `C:\Admin\Scripts\config\`. These are the repository defaults; the per-machine
override, where one is supported, lives in `C:\Admin\Others` and takes precedence.

| File | Used by | Purpose |
|---|---|---|
| `autounattend.xml` | [`sysprep.bat`](Scripts-Deployment) and the unattended installation | Answer file: locale, disk layout, the local administrative account, OOBE answers |
| `office.xml` | [Microsoft.Office](Recipe-Microsoft.Office) | Office Deployment Tool configuration: Microsoft 365 Apps, 64-bit, Current channel, Italian, `Display Level="None"` |
| `background.bgi` | [`set-background.bat`](Scripts-Configuration) | BgInfo profile that draws the machine data over `C:\Admin\Others\background.jpg` |
| `solid-color.bgi` | `set-background.bat` | The same over a solid colour — the last fallback |
| `itadmin.bgi` | `set-background.bat` | Per-user profile, applied when the signed-in user is `itadmin` |

## Overrides

* **Office**: put a modified `office.xml` in `C:\Admin\Others` — different SKU, channel or language —
  and the recipe uses it instead of the repository copy.
* **Wallpaper**: `C:\Admin\Others\<username>.bgi`, `C:\Admin\Others\background.bgi` or
  `C:\Admin\Others\background.jpg`. The full order is on the
  [configuration scripts](Scripts-Configuration) page.
* **Sign-in**: `C:\Admin\Others\<username>.bat` and `C:\Admin\Others\userlogin.bat` are called by
  [`userlogin.bat`](Scripts-Deployment) if present.
* **PaperCut Hive**: `C:\Admin\Others\papercut-hive.json`, the keys of the customer, written empty by
  [`cats prepare PaperCut.Hive`](Recipe-PaperCut.Hive) and filled in by hand.

A per-user `.bgi` may also be added to `config\` itself — `itadmin.bgi` is the example — but that is a
change to the repository and therefore reaches every machine.

## The account in autounattend.xml

`autounattend.xml` defines the local administrative account with a `PlainText` password. Since the
repository is public that value is readable by anyone: it is a **placeholder**, deliberately built as a
mangled English phrase, and it is changed at deployment time —
`cats clean itadmin` does exactly that. Do not treat it as a credential, and do not put a real one
there.
