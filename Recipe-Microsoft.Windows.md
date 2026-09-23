# Recipe: Microsoft.Windows

```
cats clean Microsoft.Windows
cats clean Microsoft.Windows list
```

Takes the consumer apps off a Windows 11 workstation and sets the Start menu the way a workplace wants
it. The recipe implements `clean` and nothing else. With `list` it says what it would change and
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

## The Start menu

The **All** section of the Start menu is set to **List** view: `AllAppsViewMode = 2` under
`HKCU\Software\Microsoft\Windows\CurrentVersion\Start` (`0` Category, `1` Grid). The value belongs to
each user's own hive, so it is written

- in the **default profile**, `C:\Users\Default\NTUSER.DAT`, which every new user is copied from;
- in the hive of every **signed-in** user, under `HKEY_USERS`;
- in the `NTUSER.DAT` of every **other profile** listed under `ProfileList` — local, domain and Entra
  accounts — loaded with `reg load`, written and unloaded.

A hive that cannot be loaded is reported and skipped. `StartMenuExperienceHost` is restarted at the
end so that signed-in users see the change; Windows starts it again on its own.

The view exists only in the redesigned Start menu; on a build that does not have it the value is
written and has no effect. A Group Policy under *User Configuration › Administrative Templates › Start
Menu and Taskbar* may make the Start menu go back to Category view at the next policy refresh.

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
| `1` | Nothing to change: no app of the list is here and the Start menu is already in List view |
| `2` | Not a Windows 11 workstation, no elevated prompt, or a change failed; the console names it |

## Implementation

`ps\clean-windows.ps1` — see [PowerShell helpers](PowerShell-Helpers).
