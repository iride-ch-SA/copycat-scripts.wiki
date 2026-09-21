# Writing a recipe

The toolset is deliberately plain: Windows batch, no dependency beyond `winget`, `git` and — for
Windows updates — `PSWindowsUpdate`. A rewrite with modern tooling is a separate project; until then
the rule is to maintain what exists, keep compatibility with machines already deployed, and not to
introduce structural rewrites.

## The contract

1. **One file per recipe**, in `cats-recipes\`. The file name is the command name; a `Cats.` prefix
   makes it callable with or without the prefix. Nothing has to be registered anywhere else — the verb
   scripts resolve `cats-recipes\<name>.bat` before their own shortcuts.
2. **The first argument is the verb.** Branch on `"%~1"=="install"` and so on, and `exit /b 2` at the
   end of the file for any verb the recipe does not implement.
3. **Exit codes**: `0` done, `1` nothing to do or a non-blocking warning, `2` error or unsupported verb.
4. **Absolute paths, through the two variables.** A recipe is called from an unknown working
   directory, so nothing is relative — but `C:\Admin\Scripts` is no longer written literally.
   `call "%CATS_HOME%\..."` for another `.bat`, including the `if exist` that guards it;
   `%CATS_ROOT%\ps\...` for a PowerShell helper, `%CATS_ROOT%\config\...` for a configuration file,
   and `%CATS_ROOT%` for anything a scheduled task or `git` has to point at. Add the fallback at the
   top of the file, so the recipe still works when it is called on its own:
   `if not defined CATS_ROOT set "CATS_ROOT=C:\Admin\Scripts"` and, if the recipe calls another
   `.bat`, `if not defined CATS_HOME set "CATS_HOME=%CATS_ROOT%"`. Why there are two:
   [the shadow copy](The-shadow-copy).
5. **Check, do not assume.** Verify the file exists after a download, verify the package is really
   installed after an installer that may lie about its exit code.
6. **Downloads** go to `C:\Admin\Installers` for installers that are run and discarded,
   `C:\Admin\Apps` for executables that stay and are run in place, `C:\Admin\Drivers` for vendor driver
   packages.
7. **Nothing confidential.** The repository is public: no credentials, internal paths, addresses,
   tenant identifiers or activation keys. Whatever is committed stays in the history.
8. **English**, in the scripts, the comments and the commit messages.

## Portable executables

For a program that needs no installation, "installed for all users" means three things, in this order:
the executable in `C:\Admin\Apps`, an ACL scope added to `set-permissions.bat` granting `Users:(RX)`,
and a real `.lnk` in `C:\Users\Public\Desktop` built with `WScript.Shell`. [TeamViewerQS](Recipe-TeamViewerQS)
is the reference implementation.

## winget

Call `cats-install-winget.bat <id> [switches]` rather than `winget` directly: it handles the
already-installed case, the ambiguous-name case and the agreement switches. For a portable package,
`--location <folder>` places the file at `<folder>\<command-alias>.exe` — the alias from the manifest,
**not** the name of the downloaded file.

## Calling a PowerShell helper

A recipe that reads a helper's output through `for /f` gets **standard output only**: PowerShell writes
its own errors to standard error, and `for /f` throws them away. The recipe then sees an empty result
and can only report a generic failure — which is how a parse error in `nvidia-driver-lookup.ps1` was
first read as a network problem. Redirect into a log with `2>&1`, parse the log, and print it when
something fails:

```
powershell -noprofile -executionpolicy bypass -command "...\helper.ps1" > "%LOG%" 2>&1
for /f "usebackq tokens=1,* delims==" %%a in ("%LOG%") do ...
```

Prefer `-command` over `-file`: it is what the other recipes use, and it keeps quoting consistent.

**But `-command` does not hand back the helper's exit code.** PowerShell called that way exits `1` for
any failure, whatever the helper exited with, so a recipe testing `if errorlevel 2` never sees it —
`if errorlevel 1` works, and that is why the recipes written before this note are unaffected. Where the
code itself matters, re-raise it on the same line:

```
powershell -noprofile -executionpolicy bypass -command "& ...\helper.ps1 -all; exit $LASTEXITCODE"
```

Measured on PowerShell 7.5; `-file` propagates the code correctly and `-command` collapses `2` and `3`
to `1`.

An argument that comes from the command line is safer in the environment than in that string: `set
"WG_MEMBER=%~2"` in the batch and `$env:WG_MEMBER` in the PowerShell command means no quote, space or
`$` in a user name can reach the PowerShell parser.

Two PowerShell traps worth naming:

- **`"$var:"` inside a double-quoted string does not mean the variable followed by a colon.** PowerShell
  reads it as a drive-qualified reference and the file does not compile — nothing in it runs, not even
  the lines above. Write `"${var}:"`.
- **A helper should trap its own terminating errors** and report them as an `ERROR=` line, so a failure
  names itself instead of arriving as silence.

## Colours

Progress lines use raw ANSI escapes with a **literal ESC byte** (`0x1B`) before `[36m`. Editors and
tools that rewrite a file often drop that byte, and the diff looks identical: the result is
`[36mRECIPE ...` printed as text. Check a new or edited recipe by counting ESC bytes rather than by
eye, for example with `findstr` on a machine or `grep -c $'\x1b'` elsewhere.

The two ways colour can fail look different on screen, and the difference names the cause: `[36mRECIPE`
means the ESC byte is missing from the file, `←[36mRECIPE` means it is there and the console is not
interpreting it — see the note on attended installers below.

Convention of the label column: `RECIPE`, `WINGET`, `MS ODT`, `WARNING`, `ERROR`, padded to 10
characters before the colon.

**Do not print escapes after an attended installer.** A graphical installer is free to leave the
console's virtual-terminal mode off when it returns, and the NVIDIA one does: escape sequences written
after it reach the screen as text even though the ESC byte is present, until some later child process
turns the mode back on. Colour those lines through PowerShell instead, which paints with the console
API and is right either way:

```
powershell -noprofile -command "Write-Host 'RECIPE    : ...' -ForegroundColor Cyan"
```

Cyan for `RECIPE`, Yellow for `WARNING`, Red for `ERROR`.

## Checking a change

There is no CI and no test suite, and the scripts cannot be executed anywhere but on Windows. A change
is therefore checked by reading, by comparing against constructs already in production in this
repository, and then **on a real machine**.

And remember what publishing means here: **a commit on `main` is a release**, reaching every Wild Cat
at its next `cats update Scripts`.

**Do not record verification status in the wiki or in the README.** These pages say what the scripts
do and why; whether a given path has been run on a machine is not part of that, and such a note goes
stale without anybody noticing.
