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
layout the recipe fails loudly instead of downloading from a path nobody published. That URL is
still what the recipe *checks*, and what it names when a download fails, but it is no longer where
the bytes come from — see the next section.

## Where the bytes come from

Not from `download.documentfoundation.org` alone. The first field run of this recipe, 2026-08-27,
failed at the download: the official mirror redirector closed the connection on a send. The same
host had refused the workstation that wrote the recipe earlier the same day, reset on both curl and
.NET, while `www.libreoffice.org`, `wiki.documentfoundation.org` and four direct TDF mirrors
answered normally in the same minute. Two machines, two operating systems, two TLS stacks, one
host: the redirector is what fails.

`ps\tdf-fetch.ps1` therefore walks a list. The redirector stays first — it is the official path and
it resolves to a mirror near the machine, which on a client network is the right thing — followed by
init7 (CH), kumi.systems (AT), RWTH Aachen (DE) and dotsrc (DK). Three things it does on the way:

- **verifies the Authenticode signature** of whatever arrives, and that is what makes a third-party
  mirror acceptable: the packages are signed by *The Document Foundation* (Certum Code Signing 2021,
  countersigned for time). A `HashMismatch` or an unsigned file is discarded; a chain that will not
  build — a stale root store, no route to the CRL — is reported and accepted, because a machine
  merely behind on updates should not be stopped by it. TDF publishes no `.sha256` beside the
  packages, only a `.asc`, and a Wild Cat has no GnuPG;
- **probes one byte with a twenty-second cap** before committing to 375 MB. The redirector does not
  only reset, it can also accept the connection and never answer — measured at 123 s on the first
  source. `--connect-timeout` does not cover a stall after the connection is up, and `--max-time`
  cannot be put on the real transfer without capping a legitimate slow download;
- **writes to a `.part` file and moves it into place only once it verifies**, so the file the recipe
  tests for is never a partial one, and a part file left by an interrupted run is what the next one
  resumes. A copy already on disk is verified rather than trusted: handing `msiexec` a truncated MSI
  produces an error that blames the installer.

`curl.exe` does the transfer when Windows has it, which is every build from 10 1803; older ones fall
back to `WebClient` with TLS 1.2 forced on, without resume.

## What it does

1. Runs the lookup, writing `C:\Admin\Installers\LibreOffice\lookup.log` with standard error folded
   in, and parses that file — never the pipe, which would throw standard error away.
2. Reads the installed version from the uninstall registry keys. **If it already matches, the recipe
   stops there**: the package is around 375 MB and `cats install LibreOffice` is also the upgrade
   command, so it has to be cheap to run on a machine that is current. The published version has
   three components and the installed one four — 26.8.0 ships as 26.8.0.3 — hence a prefix match.
3. Downloads the MSI to `C:\Admin\Installers\LibreOffice` through `ps\tdf-fetch.ps1`, writing
   `fetch.log` beside it. Whether a usable copy is already there is decided by the fetch script,
   which verifies it rather than trusting its name.
4. Installs it with `start /wait msiexec /i … /qn /norestart`, an MSI log in the same folder, and
   `UI_LANGS`, `ALLUSERS=1`, `ISCHECKFORPRODUCTUPDATES=0`, `REGISTER_NO_MSO_TYPES=1`,
   `RebootYesNo=No`.
5. **Decides on the state of the machine, not on the exit code** ([HPSA9](Recipe-HPSA9) precedent):
   it re-reads the registry and fails if LibreOffice is not there, whatever msiexec returned. `3010`
   is a success that asks for a restart, and is reported as a warning.
6. Installs the offline help pack for that language if one exists. Optional and never fatal:
   LibreOffice falls back to the online help, and not every language has a help pack. Nothing
   probes for it beforehand — the lookup used to, with a `HEAD` on the redirector, which answered
   «absent» for every language on a fleet that host will not talk to. `tdf-fetch.ps1 -Optional`
   settles it instead, and «no such help pack» means at least two mirrors that answered said 404.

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
| `ERROR : the LibreOffice package could not be downloaded` | **all five sources failed**, which is a real network problem rather than one bad mirror — the recipe prints the whole of `fetch.log`, one line per source; or the disk is full, 375 MB |
| `WARNING : the … help pack could not be downloaded` | the help pack exists but no mirror served it; `fetch-helppack.log` says what each answered. LibreOffice uses the online help, so the install is fine |
| `ERROR : LibreOffice is not installed, msiexec returned …` | read `C:\Admin\Installers\LibreOffice\install.log`, the full MSI log |
| The interface is in the wrong language | the recipe prints the culture Windows reported; if it is not the one you expect, install with `lang <code>` |

`lookup.log`, `installed.log`, `fetch.log`, `fetch-helppack.log` and `install.log` all stay on disk
on purpose: they are the evidence for whoever looks at a failure. So does any `.part` file — it is
both the measurement of how far a download got and the starting point of the next attempt.

## Not tested by execution

Like every recipe in this repository, the batch has not been run by its author — the workstation
that wrote it is a Mac, and there is no `cmd.exe`.

What **was** run, on PowerShell 7.5 against the live sources: `ps\libreoffice-lookup.ps1` end to
end against the download page, for both branches and both architectures, plus the two PowerShell
one-liners the batch embeds; and `ps\tdf-fetch.ps1` on all of its paths — a file no mirror
publishes (404 on every source, and `-Optional` turning that into `MISSING`), a real download
(3 743 744 bytes exactly, served by init7 after the redirector failed), the already-on-disk case,
and resume from a part file truncated to 1 MB.

What is **not** verified: `Get-AuthenticodeSignature`, which exists only on Windows — and it is
precisely the check that would discard a file resumed from a corrupt part file. The language
detection, by contrast, **is** proven in the field: the first field run read `it-IT` and composed
`UI_LANGS=it,en_US` correctly before failing at the download.
