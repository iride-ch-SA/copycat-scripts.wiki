# Recipe: Google.GWSMO

```
cats install Google.GWSMO
cats install GWSMO
```

Installs **Google Workspace Sync for Microsoft Outlook**, which lets Outlook use a Google Workspace
mailbox.

1. Downloads `enterprise_gsync.msi` (x64) from `dl.google.com` to `C:\Admin\Installers`.
2. Runs it if the download succeeded, otherwise exits `2`.

**The installation is attended**: the MSI is started without `/quiet`, so the Google installer appears
and the operator answers it. Each user then completes the profile setup at first launch, signing in
with their own account.

The download URL is the vendor's evergreen path, so the recipe always fetches the current version; the
downloaded MSI in `C:\Admin\Installers` is however reused as-is by nothing — the recipe downloads over
it every time.
