# Recipe: Cats.AdminFolders

```
cats prepare AdminFolders
```

Creates the `C:\Admin` structure if missing and reports each folder as `OK` or `NOT PRESENT`:

| Folder | Purpose |
|---|---|
| `C:\Admin` | Root |
| `C:\Admin\Apps` | Executables run in place: BgInfo, TeamViewer QuickSupport, the G360 support tool |
| `C:\Admin\Drivers` | Driver and vendor packages, e.g. `HP\sp<number>.exe` |
| `C:\Admin\Installers` | Installers that are downloaded and then run |
| `C:\Admin\Others` | Per-machine material, outside version control |

`C:\Admin\Scripts` is not created here: it is the git clone, made during
[installation](Getting-Started).

Idempotent — existing folders are left untouched. It is the first command of a deployment, and several
recipes create the single folder they need anyway if it is missing.
