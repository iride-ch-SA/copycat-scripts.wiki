# Deployment scripts

Called directly from `C:\Admin\Scripts`, not through `cats`. All require an elevated prompt.

## rm-winget-source.bat

Removes the `Microsoft.Winget.Source` package, both per user (`Remove-AppxPackage -AllUsers`) and from
provisioning (`Remove-AppxProvisionedPackage -Online`).

**Required before sysprep**, which otherwise fails on that package. **Do not reboot between this script
and sysprep**: the package comes back. The script refuses to run without administrator rights.

## sysprep.bat

```
%WINDIR%\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown /unattend:C:\Admin\Scripts\config\autounattend.xml
```

Generalises the installation and **shuts the machine down**. One line, no checks: everything that has
to happen before — `rm-winget-source.bat`, cleanup, the last updates — is the operator's
responsibility. The answer file is [`config\autounattend.xml`](Configuration-Files).

Sealing order: updates → [`cats clean tmp`](cats-clean), which takes the logs and the temporary files
of the template off so the image does not carry them into every machine deployed from it →
`cats clean` anything else the case asks for → `rm-winget-source.bat` → `sysprep.bat`, no reboot in
between.

## rename-pc.bat — removed

Renaming a machine is [`cats prepare Machine`](Recipe-Machine) since September 2026. The script of the
same name no longer exists in `C:\Admin\Scripts`: the recipe does what it did, random name and
immediate reboot included, and reports the failures it used to swallow.

## userlogin.bat

The script the scheduled task runs at every sign-in:

1. calls [`set-background.bat`](Scripts-Configuration);
2. calls `C:\Admin\Others\%username%.bat` if it exists — per-user customisation;
3. calls `C:\Admin\Others\userlogin.bat` if it exists — per-machine customisation.

Both hooks live in `C:\Admin\Others`, outside version control: that is where machine-specific logic
belongs, so that `cats update Scripts` never overwrites it. They are created empty by
[`cats prepare Userlogin`](Recipe-Userlogin), which is also what works out the name the per-user one
must have — it is the `USERNAME` of that user, not the name typed on the command line.
[`cats deploy Userlogin`](Recipe-Userlogin) registers the task and writes no file: `prepare` writes
what the task ends up calling. Neither verb writes anything into `C:\Admin\Scripts`, which is the
clone of the repository and the update channel with it.

It is registered as a scheduled task by [`cats deploy Userlogin`](Recipe-Userlogin), which replaces the
`deploy-userlogin.bat` script this page used to describe. `userlogin.bat` itself is not called by hand.
