# Recipe: OnlyOffice

```
cats install OnlyOffice
```

Downloads the current **ONLYOFFICE Desktop Editors** and installs them **silently, for all users, in
the language this machine is used in**. Nothing is asked of the operator. Run again, it is the
upgrade: a machine that already has the current version is left alone and the recipe exits `1`.

One option exists for the operator who needs it. It is not meant for the `cats` command line — the
dispatcher iterates over every argument and would try to install `lang` as a package too — so the
recipe is called directly:

```
C:\Admin\Scripts\cats-recipes\OnlyOffice.bat install lang de-DE
```

## Why not winget

The winget package installs the same MSI without its `LOCALE` property, so the editors start in
English whatever language the machine is used in, and every file type the installer knows is
registered to them, Microsoft Office formats included. The recipe decides both.

## Where the package comes from

[`ps\onlyoffice-fetch.ps1`](PowerShell-Helpers#onlyoffice-fetchps1) reads
`https://download.onlyoffice.com/install/desktop/editors/windows/onlyoffice/appcast.json`, the feed
the editors' own updater reads. It gives the current version — four components, `10.0.0.169` — and,
for each architecture (`win_64`, `win_32`, `win_arm64`), the MSI on `download.onlyoffice.com` and on
GitHub with its **MD5**. Version, addresses and checksum come from one document, so they cannot
disagree. The architecture is the operating system's, read through `PROCESSOR_ARCHITEW6432` first,
so a 32-bit PowerShell on a 64-bit Windows still gets the x64 package.

The installed version is compared first, by prefix of `DisplayVersion`, before anything is
downloaded: the package is around 400 MB.

The download goes to `C:\Admin\Installers\OnlyOffice`, from `download.onlyoffice.com` and then from
GitHub. GitHub is a fallback and not an equal: a release there does not always carry the MSI. What
arrives is accepted only if its MD5 is the feed's and it is **signed by Ascensio System SIA**, the
company behind ONLYOFFICE. The MD5 catches a truncated or corrupt file; the signature is what catches
a substituted one. A signature this machine cannot chain to a trusted root — an old root store, no
way to the revocation list — is reported and accepted, as in [LibreOffice](Recipe-LibreOffice).

## The language

The helper reads `CurrentUICulture`, the display language of the account running the recipe, and
maps it to one of the UI languages the installer knows, which are written in the `xx-YY` form the
MSI's `LOCALE` property takes: `it-IT`, `de-DE`, `fr-FR`, `pt-BR` and so on. A culture that is not
in the list falls back to the entry of the same language — `it-CH` → `it-IT`, `de-AT` → `de-DE`,
`fr-CH` → `fr-FR` —, Chinese by script (`zh-Hant-*`, `zh-TW`, `zh-HK` → `zh-TW`, the rest → `zh-CN`),
Norwegian `nb` and `nn` to `no-NO`, and anything else to `en-US`. The list is the one in the
ONLYOFFICE installer sources (`desktop-apps`, `package/inno/_messages.iss`).

The MSI writes the value to the registry, as `locale` under the ONLYOFFICE key, for the machine and
for the account that installs. Each user can still change it in the editors' settings, and that is
also where the language of a copy already installed is changed: the recipe does not touch a machine
that has the current version.

## What the recipe decides

| Property | Value | Why |
|---|---|---|
| `LOCALE` | from the culture | The reason the recipe exists |
| `REGISTER_DOC`, `_DOCX`, `_XLS`, `_XLSX`, `_PPT`, `_PPTX` and the other Office formats | `0` | A Wild Cat may also carry Microsoft Office; which application opens `.docx` is not decided behind anyone's back. The open formats, PDF and the rest stay registered |
| `NOASSOCHECK` | `1` | The editors stop asking at start up to become the default application |
| `UPDATE_SERVICE` | `0` | No update service and no update check. It is the MSI default, set explicitly so that it stays so: `cats install OnlyOffice` is the upgrade |
| `RUNAPPLICATION` | `0` | Nobody is at a silent install to use the editors it would open |
| `ALLUSERS` | `1` | For every account of the machine |

The installation runs with `start /wait` and is judged by the machine's state, not by `msiexec`'s
exit code: the recipe looks for an uninstall entry named `ONLYOFFICE…` whose `DisplayVersion` starts
with the version it installed. ONLYOFFICE registers under its own key, `ONLYOFFICE <version>`, with a
display name like `ONLYOFFICE 10.0.0.169 (x64)`; the MSI's own entry is hidden. `3010` is a success
that asks for a restart.

## Files

| Path | Content |
|---|---|
| `C:\Admin\Installers\OnlyOffice\fetch.log` | Everything the helper said: version, culture, locale, sources tried |
| `C:\Admin\Installers\OnlyOffice\DesktopEditors_<arch>.msi` | The package, reused by the next run only if it still matches the feed |
| `C:\Admin\Installers\OnlyOffice\install.log` | The verbose MSI log |

## Limits

- **A copy installed with the `.exe` installer** is a different kind of install, and the MSI refuses
  to run over it ("installed using a different type of installer"). Uninstall it from Settings -
  Apps, then run the recipe.
- **The version check is by prefix.** A version the feed announces before the MSI behind the fixed
  URL is replaced would be downloaded, fail the MD5, and stop the recipe with an `ERROR`; running it
  again later is the remedy.
