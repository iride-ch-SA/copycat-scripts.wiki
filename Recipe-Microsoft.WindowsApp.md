# Recipe: Microsoft.WindowsApp

```bat
cats install WindowsApp
cats install Microsoft.WindowsApp
```

Windows App, the client of Remote Desktop and Windows 365, **for every user of the machine**: the
users who exist now, those created later, and a pin on the taskbar of the new ones. `WindowsApp` is the
shortcut of [`cats install`](cats-install) that calls this recipe. **It needs an elevated prompt** and
refuses to start without one.

## Before you start

- **The sign-in task** must be registered with [`cats deploy Userlogin`](Recipe-Userlogin): the line
  this recipe adds lives in `C:\Admin\Others\userlogin.bat`, which only that task calls.

## What it does

1. **The two dependencies, each on its own and without `--scope`**: `Microsoft.VCLibs.Desktop.14` and
   `Microsoft.WindowsAppRuntime.2`. The runtime is an `exe` whose manifest names no scope: asked for
   machine scope, winget finds no installer it can use for it and stops everything, Windows App
   included — *No applicable installer found for the manifest Microsoft.WindowsAppRuntime.2*. The exit
   code of these two is not read: a dependency already there is not a failure.
2. **Windows App with `--scope machine --skip-dependencies`**. It is an MSIX, so in machine scope winget
   provisions it and every profile gets it. winget is called directly and not through
   `cats-install-winget.bat`, which goes on to an upgrade without the switches when the app is there.
3. **[`windowsapp.ps1 -Machine`](PowerShell-Helpers#windowsappps1)**, which checks that the package is
   provisioned — winget's exit code is not trusted — and provisions it itself if winget did not, then
   pins the app to the taskbar of the profiles created from now on.
4. **The sign-in line**, appended once to `C:\Admin\Others\userlogin.bat` (written first by
   `cats prepare Userlogin` if it is missing):

   ```bat
   powershell -noprofile -executionpolicy bypass -file "C:\Admin\Scripts\ps\windowsapp.ps1"
   ```

   At every sign-in it registers the app for a user who does not have it yet, from the package on the
   machine: it is what reaches the profiles that existed before the provisioning.

Exits `0` when the app is provisioned, pinned or not, and `2` otherwise. A pin that could not be written
is a warning, not a failure.

## The taskbar pin

Only **new profiles** get it, at their first sign-in, and the user can unpin it. It is written in
`C:\Users\Default\AppData\Local\Microsoft\Windows\Shell\LayoutModification.xml`, not as a policy:
the *Start Layout* policy would reach existing profiles too, but it writes under `Policies` and, with a
taskbar layout alone, imposes the default Start layout. The default pins of Windows stay.

## Checking it

```powershell
Get-AppxProvisionedPackage -Online | ? DisplayName -eq 'MicrosoftCorporationII.Windows365'
Get-StartApps | ? Name -like '*Windows App*'
```

## Undoing it

```powershell
Remove-AppxProvisionedPackage -Online -PackageName <PackageName of the line above>
```

then delete `LayoutModification.xml` from the Default profile (or put back `LayoutModification.xml.cats-bak`
if there is one) and the `windowsapp.ps1` line from `C:\Admin\Others\userlogin.bat`.
