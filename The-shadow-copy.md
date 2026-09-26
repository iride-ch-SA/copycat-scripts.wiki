# The shadow copy

A run of `cats` does not read its own `.bat` files from `C:\Admin\Scripts`. The first entry point of
the run copies the installation into a folder of its own under `%TEMP%` and hands over to the copy;
everything called from there on is read out of the copy. `cats-shadow.bat` makes it, and the entry
points that call it are `cats.bat`, `cats-resume.bat` and `do-updates.bat`.

## Why

`cmd.exe` does not read a batch file into memory. It keeps a **byte offset** into the file and
reopens it after every command to read the next line. `cats update Scripts` runs a `git pull` over
the very files that are being read that way, so as soon as the pull changes their size the old
offset points into the new content — almost always mid-line.

That is not a theory. On 2026-09-21 the first `cats update scripts` on a freshly installed client
produced, from one pull:

* `"rites" is not recognized as an internal or external command` — offset 697 of `cats-update.bat`
  fell inside the word `writes` of a `rem`;
* the whole Windows Update block run **outside** the `if "%%a"=="Windows"` that guards it, so
  updates nobody asked for were installed and a restart was requested;
* `"CALLING" is not recognized...` and then the entire dispatcher a second time — offset 1013 of
  `cats.bat` fell on the first byte of a token in an `echo`.

The defect had always been there; what made it dangerous was that the chain of `cats clean Wildcat`
pulls at step 2 while `cats-resume.bat`, 340 lines containing `shutdown /r`, is being read by an
ancestor `cmd`.

## The two variables

| Variable | Is | Used for |
|---|---|---|
| `CATS_HOME` | the copy this run reads from, `%TEMP%\cats-run-<n>` | every `call` of another `.bat`, and every `if exist` that guards one |
| `CATS_ROOT` | the installation, `C:\Admin\Scripts` | `git`, the system PATH, the `.ps1` helpers, the files under `config\`, and the command of a scheduled task |

A scheduled task is the clearest case: `cats-resume.bat` registers itself to run after a restart, and
a task pointing into `%TEMP%` would find nothing there when it fired.

Both are set by `cats-shadow.bat`, inherited by everything the run calls, and **fall back to
`C:\Admin\Scripts`** in every file that uses them — so a recipe called on its own, outside `cats`,
behaves exactly as it did before.

## What it changes for the operator

* `cats update Scripts` is safe inside a chain, and `cats clean Wildcat` is safe on a client
  machine again.
* The update reaches the run that pulled it only from the **next** command on. Inside a chain of
  `cats resume` that is not a loss: the step after a restart is started by the scheduled task, which
  points at `CATS_ROOT` and therefore runs the new code.
* **The window that pulled keeps the old copy.** `cats.bat` has no `setlocal`, so `CATS_HOME` stays
  set in the `cmd` window once the run is over, and every `cats` typed there afterwards goes on
  reading the copy taken before the pull. When a pull has brought something new, the run ends by
  saying so and asking `Close this window now? [Y/n]`: Enter closes it, `n` keeps it — on the old
  code. Only the outermost `cats` of a window someone types into asks: not a nested run, not a
  chain step started by the resume task, not a `cmd /c`, such as `cats` run from PowerShell, which
  leaves nothing behind. A pull that found nothing new, or failed, asks nothing.
* `cats update Scripts reset` now really deletes the folder: before, `rmdir` could not remove the
  files that were being run from it. That cuts both ways, so the recipe was reordered — it clones into
  `C:\Admin\Scripts.new` first and renames over the old tree only once the clone is on disk, because
  an `rmdir` that now succeeds followed by a clone that fails would leave the machine with no `cats`
  at all. See [Recipe Cats.Scripts](Recipe-Cats.Scripts).
* One pull can never be safe, the one that brings this mechanism to a machine that does not have it
  yet. Install it with `git -C C:\Admin\Scripts pull` from an elevated prompt.

## The copies left behind

A batch file being read cannot be deleted, so a run cannot clean up after itself. `cats-shadow.bat`
removes the copies **older than a day** at the start of the next run, with `forfiles`. The age limit
is what keeps it from gutting a copy that another `cmd` is still reading.

If the copy cannot be made at all — no space, no write access to `%TEMP%` — the run says so, points
`CATS_HOME` at the installation and carries on: that is what `cats` did before this file existed, and
everything works except `cats update Scripts`, which the warning names.
