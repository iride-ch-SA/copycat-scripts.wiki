# Recipe: Microsoft.Windows

```
cats clean Microsoft.Windows
cats clean Microsoft.Windows list
```

Takes the consumer apps off a Windows 11 workstation and writes the settings a workplace wants: the
Start menu in List view and without recommendations, no promoted apps installed behind the user's
back, no Bing results in search, no tips and nags, no advertising ID, no game recording, diagnostic
data at Required, fast startup off. The recipe implements `clean` and nothing else. With `list` it says what it would change and
changes nothing.

## Where it runs

**Windows 11, and never a server.** The check reads `InstallationType` and `CurrentBuildNumber` under
`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion`: `InstallationType` must be `Client` and the build
22000 or later. `ProductName` is not used, because it still says *Windows 10* on Windows 11. On
anything else the recipe stops with `2` before touching the machine.

## What it removes

Each package is removed for **every user** with `Remove-AppxPackage -AllUsers`, and its provisioned
copy with `Remove-AppxProvisionedPackage -Online`, so the next user to sign in for the first time does
not get it back.

| Package | App |
|---|---|
| `MicrosoftCorporationII.QuickAssist` | Quick Assist — remote support is [TeamViewerQS](Recipe-TeamViewerQS) |
| `Microsoft.BingSearch` | Microsoft Bing |
| `Microsoft.BingNews`, `Microsoft.News` | News |
| `Microsoft.BingWeather` | Weather |
| `Microsoft.MicrosoftSolitaireCollection` | Solitaire & Casual Games |
| `Microsoft.GamingApp`, `Microsoft.XboxApp` | Xbox, Xbox Console Companion |
| `Microsoft.XboxGamingOverlay`, `Microsoft.XboxGameOverlay` | Game Bar |
| `Clipchamp.Clipchamp` | Clipchamp |
| `Microsoft.549981C3F5F10` | Cortana |
| `Microsoft.Getstarted` | Tips |
| `Microsoft.WindowsFeedbackHub` | Feedback Hub |
| `Microsoft.ZuneVideo` | Films & TV |
| `MicrosoftCorporationII.MicrosoftFamily` | Family Safety |
| `Microsoft.MixedReality.Portal`, `Microsoft.Microsoft3DViewer` | Mixed Reality Portal, 3D Viewer |
| `Microsoft.SkypeApp` | Skype |

The list is made of exact names, never of wildcards: a pattern that matches a consumer app today may
match a system component tomorrow. A package Windows marks `NonRemovable` is reported and left alone.
The list lives in `ps\clean-windows.ps1`.

## The settings

All values are `REG_DWORD`, written with `reg.exe`. A value already in place is not written again, so a
second run on the same machine answers `1`.

### Per user

Each of these lives in the user's own hive, so it is written

- in the **default profile**, `C:\Users\Default\NTUSER.DAT`, which every new user is copied from;
- in the hive of every **signed-in** user, under `HKEY_USERS`;
- in the `NTUSER.DAT` of every **other profile** listed under `ProfileList` — local, domain and Entra
  accounts — loaded with `reg load`, written and unloaded. A hive that cannot be loaded is reported and
  skipped.

Paths are relative to `HKCU\Software\Microsoft\Windows\CurrentVersion` unless written in full.

| What | Key | Values |
|---|---|---|
| All section of Start in **List** view | `Start` | `AllAppsViewMode = 2` (`0` Category, `1` Grid) |
| No promoted apps installed on their own | `ContentDeliveryManager` | `SilentInstalledAppsEnabled`, `PreInstalledAppsEnabled`, `PreInstalledAppsEverEnabled`, `OemPreInstalledAppsEnabled`, `SystemPaneSuggestionsEnabled`, `SubscribedContent-338388Enabled` = `0` |
| No Bing web results in Start search | `Search` | `BingSearchEnabled = 0` |
| No recommendations and account notifications in Start | `Explorer\Advanced` | `Start_IrisRecommendations`, `Start_AccountNotifications` = `0` |
| No setup nag, welcome experience or tips | `UserProfileEngagement`, `ContentDeliveryManager` | `ScoobeSystemSettingEnabled`, `SubscribedContent-310093Enabled`, `SubscribedContent-338389Enabled`, `SoftLandingEnabled` = `0` |
| No suggested content in Settings | `ContentDeliveryManager` | `SubscribedContent-338393Enabled`, `SubscribedContent-353694Enabled`, `SubscribedContent-353696Enabled` = `0` |
| No facts and tips over the lock screen picture | `ContentDeliveryManager` | `SubscribedContent-338387Enabled`, `RotatingLockScreenOverlayEnabled` = `0` |
| No advertising ID, no tailored experiences | `AdvertisingInfo`, `Privacy` | `Enabled`, `TailoredExperiencesWithDiagnosticDataEnabled` = `0` |
| No game recording | `HKCU\System\GameConfigStore`, `GameDVR` | `GameDVR_Enabled`, `AppCaptureEnabled` = `0` |

The lock screen picture itself, Spotlight included, is left as it is.

**Nothing is written under `HKCU\Software\Policies`.** A policy there — `DisableSearchBoxSuggestions`,
the usual way of turning Bing off, is one — is what can send the Start menu back to Category view at a
Group Policy refresh. `BingSearchEnabled` is the setting a user can change, not a policy, and a feature
update of Windows may turn web results back on: run the recipe again after one.

### Per machine

| What | Key under `HKLM` | Value |
|---|---|---|
| Fast startup off | `SYSTEM\CurrentControlSet\Control\Session Manager\Power` | `HiberbootEnabled = 0` |
| Diagnostic data at Required | `SOFTWARE\Policies\Microsoft\Windows\DataCollection` | `AllowTelemetry = 1` |
| Advertising ID off | `SOFTWARE\Policies\Microsoft\Windows\AdvertisingInfo` | `DisabledByGroupPolicy = 1` |
| Game recording off | `SOFTWARE\Policies\Microsoft\Windows\GameDVR` | `AllowGameDVR = 0` |

Fast startup is off so that a shutdown is a real one: with it on, a shutdown is a hibernation of the
kernel, and a driver or an update waiting for a restart keeps waiting. `AllowTelemetry = 1` is Required,
the lowest level Windows Pro honours; `0` is honoured by Enterprise and Education only. A domain or
Intune policy that sets the same values wins over these.

### When they take effect

`StartMenuExperienceHost` is restarted at the end, so signed-in users see the List view at once;
Windows starts it again on its own. The other per-user settings take effect at the next sign-in, fast
startup at the next shutdown.

The List view exists only in the redesigned Start menu; on a build that does not have it the value is
written and has no effect.

## What it does not do

It does not touch Microsoft Store, Edge, OneDrive or Teams — Teams has its own recipe,
[Microsoft.Teams](Recipe-Microsoft.Teams). It leaves the frameworks other apps depend on (Xbox Identity
Provider, Xbox TCUI, Xbox Speech To Text, and Get Help, which the troubleshooters open), and the apps a
user may reasonably work with: Photos, Snipping Tool, Calculator, Notepad, Paint, Sticky Notes.

A removed app can come back with a feature update of Windows, or from an Intune or Store assignment:
run the recipe again after one.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Something was removed or set — with `list`, something would be |
| `1` | Nothing to change: no app of the list is here and every setting is already in place |
| `2` | Not a Windows 11 workstation, no elevated prompt, or a change failed; the console names it |

## Implementation

`ps\clean-windows.ps1` — see [PowerShell helpers](PowerShell-Helpers).
