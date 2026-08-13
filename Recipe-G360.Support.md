# Recipe: G360.Support

```
cats install G360.Support
```

Installs the G360 support tool for all users:

1. Downloads `supportoit.exe` from the CopyCats storage bucket to `C:\Admin\Apps\supportoit.exe`;
2. Creates, if it does not exist, a link named **`Supporto IT`** in `C:\Users\Public\Desktop`.

## Known weakness of the shortcut

The link is a **symbolic link without an extension**, created with
`New-Item -ItemType SymbolicLink`, not a `.lnk`. A double click on a name with no extension is likely
to open the "How do you want to open this file?" dialog instead of the program. Creating a symbolic
link also requires administrator rights or developer mode.

[TeamViewerQS](Recipe-TeamViewerQS) deliberately diverges from this and builds a real `.lnk` with
`WScript.Shell`, with an icon and a description. **Suspected but not verified on a deployed machine**;
verify before proposing the change.

The link is created only if absent, so re-running the recipe refreshes the executable but never repairs
an existing shortcut.
