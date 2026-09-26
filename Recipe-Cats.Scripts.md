# Recipe: Cats.Scripts

The toolset maintaining itself.

```
cats prepare Scripts
cats update Scripts [reset]
```

## prepare

Runs the `update` branch first, then adds `C:\Admin\Scripts` to the **system** PATH through
`ps\add-system-path.ps1`. The PowerShell helper is used instead of `setx` on purpose: it edits the
machine PATH only, does not merge the user PATH into it, and does not add a duplicate entry if the path
is already there.

Reopen `cmd` afterwards: a running shell keeps the PATH it started with.

Does nothing if `C:\Admin\Scripts` does not exist.

## update

```bat
cats update Scripts
```

`git --git-dir=%CATS_ROOT%\.git --work-tree=%CATS_ROOT% pull`, with `CATS_ROOT` being
`C:\Admin\Scripts`. The explicit `--git-dir` and `--work-tree` mean the command works from any
current directory.

The pull lands on files that nobody is reading: the run itself is being read from a copy under
`%TEMP%`. Before that copy existed this command corrupted its own execution, and the two things to
know about it are on [the shadow copy](The-shadow-copy) — in particular that the update applies from
the next command on, and that the one pull that cannot be safe is the one bringing this mechanism to
a machine without it, which is done with `git -C C:\Admin\Scripts pull`.

When the pull brought new commits — `HEAD` before and after differ — or after a `reset`, the recipe
sets `CATS_SCRIPTS_PULLED`, and at the end of the run `cats.bat` warns that the window still runs the
copy taken before the update and asks `Close this window now? [Y/n]`, Enter meaning yes. Who is asked
and who is not is on [the shadow copy](The-shadow-copy).

```bat
cats update Scripts reset
```

**Destructive**, and since [the shadow copy](The-shadow-copy) it really empties the folder: while the
run was read from `C:\Admin\Scripts` itself, `rmdir` could not delete the files being executed and the
tree survived half standing.

That is why the clone comes **first**, into `C:\Admin\Scripts.new`. Only once that folder exists and
holds a `cats.bat` is the old tree removed and the new one renamed over it. A clone that failed after
the `rmdir` — no network, no `git`, no credentials — would otherwise leave the machine with no `cats`
at all: nothing on the system PATH and no command for the [resume](cats-resume) task. On failure the
recipe says so, removes the partial clone and leaves `C:\Admin\Scripts` untouched, exit code 2.

Everything local under that folder is lost, including any local modification. Machine-specific
material belongs in `C:\Admin\Others`, which this does not touch.

`do-updates.bat git-reset` is the harder variant: `fetch --all` plus `reset --hard origin/main`, which
discards local changes without deleting the folder. See [Maintenance scripts](Scripts-Maintenance).

## Note

`git` must be installed and on the PATH. Since the repository is the distribution channel, a machine
whose `git` is broken stops receiving every change: verify with `git --version` before diagnosing
anything else.
