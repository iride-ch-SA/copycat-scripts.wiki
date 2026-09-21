# cats deploy

```
cats deploy <recipe> [arguments]
```

Finishes a machine off: what has to keep running on it once it has been deployed, and what makes it
ready for the tenant it is about to be joined to. These are run once per machine, at the end of its
preparation, and they change how the machine behaves afterwards rather than what is installed on it.

## Recipes

| Recipe | Effect |
|---|---|
| [Tenant365](Recipe-Tenant365) | Prepares the sign-in screen for a Microsoft 365 / Entra ID tenant, hides `itadmin` from it, and opens Settings on the page the join is done from. It does **not** join the tenant itself — the steps on screen are the operator's |
| [Userlogin](Recipe-Userlogin) | Registers `userlogin.bat` as a scheduled task that runs at every user's sign-in, and writes the hook in `C:\Admin\Others` that the task calls |

## Usage

```bat
cats deploy Userlogin               :: registers the sign-in task, once per machine
cats deploy Tenant365               :: the sign-in screen, then the page the operator joins from
```

The verb resolves its parameter the same way the others do — `cats-recipes\<name>.bat`, then
`cats-recipes\Cats.<name>.bat` — and calls it with `deploy` as the first argument. A parameter that is
not a recipe prints a warning and nothing happens: there are no inline shortcuts on this verb. The
warning is only printed until a recipe has matched, because what follows a recipe name is passed to the
recipe and judged by it — [`Userlogin`](Recipe-Userlogin) takes no parameter and says so.

**A hook registered here does not write content.** What a deployed hook goes on to call is written by
[`cats prepare`](cats-prepare), which is a different verb on purpose. And a recipe deployed this way
writes nothing under `C:\Admin\Scripts`: that folder is the clone of the repository, and a file laid
there stops `cats update Scripts` from pulling.

Run it from an **elevated** prompt. Registering a task whose principal is a group is a machine-wide
change, and so is writing under `HKLM`: without administrator rights both fail.
