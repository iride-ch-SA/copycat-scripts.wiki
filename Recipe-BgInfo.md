# Recipe: BgInfo

```
cats install BgInfo
```

Two steps:

1. `winget install Microsoft.Sysinternals.BGInfo --location C:\Admin\Apps\` — the package is a
   portable, and `--location` places it exactly there, without the `<PackageId>_<Source>` subfolder
   winget would otherwise add;
2. `set-permissions.bat bginfo` — `icacls C:\Admin\Apps\bginfo.exe /grant Users:(RX)`, so every user can
   run it at sign-in.

The fixed path matters: [`set-background.bat`](Scripts-Configuration) looks for
`C:\Admin\Apps\Bginfo.exe` and nowhere else, and installs it through this recipe when it is missing.
It is therefore rarely necessary to call this recipe by hand — [`cats install Cats.Utils`](Recipe-Cats.Utils)
and the wallpaper script both do it.

See [Configuration scripts](Scripts-Configuration) for the `.bgi` profile cascade and
[Configuration files](Configuration-Files) for the profiles shipped in the repository.
