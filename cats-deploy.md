# cats deploy

```
cats deploy <recipe> [arguments]
```

Registers what has to keep running on a machine **after** it has been deployed: things that are not an
installation and not a one-off setting, but a hook the machine keeps executing on its own.

## Recipes

| Recipe | Effect |
|---|---|
| [Userlogin](Recipe-Userlogin) | Registers `userlogin.bat` as a scheduled task that runs at every user's sign-in |

## Usage

```bat
cats deploy Userlogin               :: sign-in task for every user of the machine
```

The verb resolves its parameter the same way the others do — `cats-recipes\<name>.bat`, then
`cats-recipes\Cats.<name>.bat` — and calls it with `deploy` as the first argument. A parameter that is
not a recipe prints a warning and nothing happens: there are no inline shortcuts on this verb.

Run it from an **elevated** prompt. Registering a task whose principal is a group is a machine-wide
change, and without administrator rights it fails.
