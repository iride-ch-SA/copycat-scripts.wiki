# cats deploy

```
cats deploy <recipe> [arguments]
```

Registers what has to keep running on a machine **after** it has been deployed: things that are not an
installation and not a one-off setting, but a hook the machine keeps executing on its own.

## Recipes

| Recipe | Effect |
|---|---|
| [Userlogin](Recipe-Userlogin) | Registers `userlogin.bat` as a scheduled task that runs at every user's sign-in, and writes the hook in `C:\Admin\Others` that the task calls |

## Usage

```bat
cats deploy Userlogin               :: registers the sign-in task, once per machine
```

The verb resolves its parameter the same way the others do — `cats-recipes\<name>.bat`, then
`cats-recipes\Cats.<name>.bat` — and calls it with `deploy` as the first argument. A parameter that is
not a recipe prints a warning and nothing happens: there are no inline shortcuts on this verb. The
warning is only printed until a recipe has matched, because what follows a recipe name is passed to the
recipe and judged by it — [`Userlogin`](Recipe-Userlogin) takes no parameter and says so.

**`deploy` registers hooks, it does not write content.** What a deployed hook goes on to call is
written by [`cats prepare`](cats-prepare), which is a different verb on purpose. And a recipe deployed
this way writes nothing under `C:\Admin\Scripts`: that folder is the clone of the repository, and a
file laid there stops `cats update Scripts` from pulling.

Run it from an **elevated** prompt. Registering a task whose principal is a group is a machine-wide
change, and without administrator rights it fails.
