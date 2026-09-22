# The cats command

```
cats <verb> <parameter> [more parameters]
```

`cats.bat` is a dispatcher and nothing else. It validates that a verb and at least one parameter were
given, accepts the winget source agreements on the first run of each user, and then calls
`%CATS_HOME%\cats-<verb>.bat` with the remaining arguments.

Before any of that it hands over to a copy of the installation under `%TEMP%`, so that a `git pull`
cannot rewrite the files this run is reading: `%CATS_HOME%` is that copy and `%CATS_ROOT%` is
`C:\Admin\Scripts`. See [the shadow copy](The-shadow-copy).

## Verbs

| Verb | State | Page |
|---|---|---|
| `install` | implemented | [cats install](cats-install) |
| `update` | implemented | [cats update](cats-update) |
| `prepare` | implemented | [cats prepare](cats-prepare) |
| `create` | implemented | [cats create](cats-create) |
| `deploy` | implemented | [cats deploy](cats-deploy) |
| `clean` | implemented | [cats clean](cats-clean) |
| `resume` | implemented | [cats resume](cats-resume) |
| `uninstall` | **not implemented** — prints the call and does nothing | — |
| `set` | **not implemented** — prints the call and does nothing | — |
| `backup` | **not implemented** — calls `cats-backup.bat`, which does not exist in the repository | — |

## How a parameter is resolved

Each verb script loops over the parameters it is given and, for every one of them, resolves in this
order:

1. `%CATS_HOME%\cats-recipes\<name>.bat` — if it exists, it is called as
   `<name>.bat <verb> <remaining parameters>`;
2. `%CATS_HOME%\cats-recipes\Cats.<name>.bat` — the `Cats.` prefix is implicit, which is why
   `cats update Scripts` and `cats update Cats.Scripts` are the same command;
3. a **shortcut** hardcoded in that verb script — for `install` a winget package id, for the other verbs
   a block of inline commands; `deploy` has none;
4. for `install` only: a word that is neither a recipe nor a shortcut is passed straight to winget as
   a package id — **unless a recipe was already recognised on the same line**, in which case the word
   is that recipe's argument and is left to it. `cats install Drivers check` asks for a check of the
   Drivers recipe and no longer also asks winget for a package called `check`; `cats install Chrome
   Firefox VLC`, where no recipe is recognised, is unchanged.

The file name of a recipe **is** its command name. Adding `cats-recipes\Foo.bat` makes `cats install Foo`
work with no other change anywhere.

## Shorthand

* **Case is irrelevant.** The pages of this wiki use mixed case for readability only. True of the
  recipe name, of the shortcuts, and — since 2026-09-22 — of the **verb** as well: until then only
  `resume` was compared case-insensitively, so `cats Install Drivers` matched nothing, printed
  `DONE` and exited `0`. Sixty-eight comparisons across the repository were given `/I`.
* **`Cats.` is optional.** `cats prepare AdminFolders` = `cats prepare Cats.AdminFolders`.
* **Several parameters at once.** The verb scripts loop over every argument, so
  `cats install Chrome Firefox VLC` is valid.

## Extra arguments

Recipes that take a further argument — `cats update Scripts reset`, `cats create User mario ask`,
`cats prepare User mario hide` — receive it as the parameter after the recipe name. Note that the verb
scripts forward `%2 %3 %4 ...` positionally, so **combining a multi-parameter recipe call with other
parameters in the same command line is not supported**: run one recipe per command when it takes
arguments of its own.

## Exit codes

The convention across the toolset:

| Code | Meaning |
|---|---|
| `0` | done |
| `1` | nothing to do, or a non-blocking warning — already installed, already up to date, optional step skipped |
| `2` | error, or a verb the recipe does not implement |
| `3` | `cats-install-winget.bat` only: the winget search returned nothing usable |

`cats.bat` itself always exits `0` after dispatching, and exits `2` when the verb or the parameter is
missing. Do not build automation on the dispatcher's exit code — read the recipe's own output.

## Console output

Every script writes progress with ANSI colours and a fixed label column:

```
EXECUTING : CopyCat Scripts
STARTING  : CopyCat Install
RECIPE    : Downloading TeamViewer QuickSupport
WINGET    : Installing Google.Chrome
WARNING   : ...
ERROR     : ...
DONE      : CopyCat Install
```

If you see raw `[36m` sequences instead of colours, the file lost its literal ESC bytes — see
[Writing a recipe](Writing-a-recipe).
