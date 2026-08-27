# Recipe: LibreOffice

```
cats install LibreOffice
```

Downloads the current **LibreOffice** release and installs it **silently, in the language this
machine is used in**. Nothing is asked of the operator.

Two options exist for the operator who needs them. They are not meant for the `cats` command line —
the dispatcher iterates over every argument and would try to install `still` or `lang` as packages
too — so the recipe is called directly:

```
C:\Admin\Scripts\cats-recipes\LibreOffice.bat install still
C:\Admin\Scripts\cats-recipes\LibreOffice.bat install lang de
C:\Admin\Scripts\cats-recipes\LibreOffice.bat install still lang de
```

`still` takes the older, more conservative branch The Document Foundation publishes alongside the
newest one; `lang <code>` forces a LibreOffice language code instead of the detected one.

## Why not winget

The winget manifest installs the same MSI, but passes none of its language properties: the machine
ends up with whatever the installer's automatic selection makes of it, which on a Windows imaged in
one language and used in another is not the language the user reads. This recipe sets the language
explicitly. Everything else it does, winget would also do.

## How the language gets in

On Windows the LibreOffice MSI is **multilingual**. The mirror carries help packs but **no language
packs**, because every one of the 126 user-interface languages is inside the one installer and is
chosen at install time through the **`UI_LANGS`** property, documented by TDF since 3.5.5. The
language is therefore an install parameter here and not a second download — unlike Linux and macOS,
where a langpack is a separate file.

`ps\libreoffice-lookup.ps1` computes the value:

1. It reads two cultures and prints both. `CurrentUICulture` is the display language in force for
   the account running the recipe; `InstalledUICulture` is the language Windows itself was installed
   in. A machine imaged in English and switched to Italian by the user answers `en-US` to the second
   and `it-IT` to the first. **The display language wins**, because it is the one the user reads.
2. It maps that culture to a LibreOffice code: `it-CH` → `it`, `de-CH` → `de`, `pt-BR` → `pt-BR`,
   `zh-Hans-CN` → `zh-CN`. There is no bare `en` and no bare `zh` in LibreOffice, so `en-CA` becomes
   `en-GB` rather than an invalid code — an invalid code makes the installer fall back to `en_US`
   silently, which is the failure being avoided.
3. `UI_LANGS` gets the underscore form and always ends with `en_US`: an explicit `UI_LANGS`, unlike
   the automatic selection, does **not** install English, and English is what the installer falls
   back to if anything about the primary language is wrong.

## How the version is found

TDF publishes no evergreen URL: every release sits under its own version-numbered path, so a
hardcoded URL goes stale the way the [HPSA9](Recipe-HPSA9) SoftPaq number does. The lookup reads
the `<select id="version">` of `libreoffice.org/download/download-libreoffice/`, where
`value="latest"` is the newest release and `value="previous"` the still branch — the other two
options are release candidates and live under `/testing/`, which the recipe never touches.

The MSI URL is then composed **and required to appear in that same page**. If TDF changes the
layout the recipe fails loudly instead of downloading from a path nobody published.

## What it does

1. Runs the lookup, writing `C:\Admin\Installers\LibreOffice\lookup.log` with standard error folded
   in, and parses that file — never the pipe, which would throw standard error away.
2. Reads the installed version from the uninstall registry keys. **If it already matches, the recipe
   stops there**: the package is around 375 MB and `cats install LibreOffice` is also the upgrade
   command, so it has to be cheap to run on a machine that is current. The published version has
   three components and the installed one four — 26.8.0 ships as 26.8.0.3 — hence a prefix match.
3. Downloads the MSI to `C:\Admin\Installers\LibreOffice` if it is not already there.
4. Installs it with `start /wait msiexec /i … /qn /norestart`, an MSI log in the same folder, and
   `UI_LANGS`, `ALLUSERS=1`, `ISCHECKFORPRODUCTUPDATES=0`, `REGISTER_NO_MSO_TYPES=1`,
   `RebootYesNo=No`.
5. **Decides on the state of the machine, not on the exit code** ([HPSA9](Recipe-HPSA9) precedent):
   it re-reads the registry and fails if LibreOffice is not there, whatever msiexec returned. `3010`
   is a success that asks for a restart, and is reported as a warning.
6. Installs the offline help pack for that language if one exists. Optional and never fatal:
   LibreOffice falls back to the online help, and not every language has a help pack.

Two of the properties are decisions worth naming:

- **`REGISTER_NO_MSO_TYPES=1`** keeps LibreOffice from taking over `.doc`, `.xls` and `.ppt`, because
  a Wild Cat may also carry [Microsoft Office](Recipe-Microsoft.Office). Drop the property to let it
  register them.
- **`ISCHECKFORPRODUCTUPDATES=0`** turns off the update nag, which on a managed machine points at an
  upgrade the user cannot perform anyway. `cats install LibreOffice` is the upgrade.

## When it fails

| Symptom | Cause |
|---|---|
| `ERROR : the download page no longer carries a 'latest' version option` | TDF changed the download page; `ps\libreoffice-lookup.ps1` has to be updated |
| `ERROR : the download page does not publish …` | the page names a version it has no Windows package for; check `lookup.log` |
| `ERROR : the LibreOffice package could not be downloaded` | the mirror redirector was unreachable, or the disk is full — 375 MB |
| `ERROR : LibreOffice is not installed, msiexec returned …` | read `C:\Admin\Installers\LibreOffice\install.log`, the full MSI log |
| The interface is in the wrong language | the recipe prints the culture Windows reported; if it is not the one you expect, install with `lang <code>` |

`lookup.log`, `installed.log` and `install.log` all stay on disk on purpose: they are the evidence
for whoever looks at a failure.

## Not tested by execution

Like every recipe in this repository, it has not been run by its author — the workstation that
wrote it is a Mac, and there is no `cmd.exe`. What **was** run: `ps\libreoffice-lookup.ps1`
end to end against the live download page, on PowerShell 7.5, for both branches and both
architectures, and the two PowerShell one-liners the batch embeds. The batch itself is
unverified until it runs on a Wild Cat.
