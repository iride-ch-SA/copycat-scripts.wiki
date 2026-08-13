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

`git --git-dir=C:\Admin\Scripts\.git --work-tree=C:\Admin\Scripts pull`. The explicit `--git-dir` and
`--work-tree` mean the command works from any current directory.

```bat
cats update Scripts reset
```

**Destructive.** `rmdir /s /q C:\Admin\Scripts` and then a fresh
`git clone https://github.com/iride-ch-SA/copycat-scripts.git C:\Admin\Scripts`. Everything local under
that folder is lost, including any local modification. Machine-specific material belongs in
`C:\Admin\Others`, which this does not touch.

`do-updates.bat git-reset` is the harder variant: `fetch --all` plus `reset --hard origin/main`, which
discards local changes without deleting the folder. See [Maintenance scripts](Scripts-Maintenance).

## Note

`git` must be installed and on the PATH. Since the repository is the distribution channel, a machine
whose `git` is broken stops receiving every change: verify with `git --version` before diagnosing
anything else.
