# Recipe: Microsoft.Office

```
cats install Microsoft.Office
cats update Microsoft.Office
```

## install

1. Checks with `winget list --id Microsoft.Office` whether "Microsoft 365 Apps for enterprise" is
   already there. **If it is, the recipe switches to `update` and exits `1`.**
2. Installs `Microsoft.OfficeDeploymentTool` through winget with `--silent`, waits 5 seconds, and
   expects `C:\Program Files\OfficeDeploymentTool\setup.exe`.
3. Runs `setup.exe /configure` with the first configuration it finds:
   * `C:\Admin\Others\office.xml` — the per-machine override;
   * otherwise `C:\Admin\Scripts\config\office.xml` — the one shipped in the repository.
   With neither, it stops with exit `2`.

To deploy a different SKU, channel or language, drop a modified `office.xml` in `C:\Admin\Others`
rather than editing the repository copy. See [Configuration files](Configuration-Files).

## update

Requires a Click-to-Run installation. If
`C:\Program Files\Common Files\Microsoft Shared\ClickToRun\OfficeC2RClient.exe` is missing the recipe
exits `2`. Otherwise it runs:

```
OfficeC2RClient.exe /update user displaylevel=false forceappshutdown=true
```

`forceappshutdown=true` **closes running Office applications**. Warn the user first on a machine in use.

## The installation looks like a hang

The shipped `office.xml` sets `Display Level="None"`: no interface, no progress bar. The prompt stays
silent for 10–30 minutes while Office downloads and installs. That is normal — do not interrupt it.
