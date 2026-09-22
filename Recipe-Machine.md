# Recipe: Machine

```
cats prepare Machine
cats create Machine
cats clean Machine
```

Acts on the machine itself: `prepare` gives it a name, `create` computes its hardware identifier,
`clean` runs its maintenance. Until September 2026 the recipe was called `HID` and implemented
`create` alone; the rename came with the
`rename-pc.bat` script of the root folder, which is now the `prepare` verb of this recipe and no longer
exists as a script.

## cats prepare Machine

Builds a random name — `PC-` followed by 9 characters drawn from `A-Z0-9` — and writes it with
`Rename-Computer`. **The name takes effect at the next restart, and the restart is asked for, not
ordered.**

Until 2026-09-22 this used `Rename-Computer -Restart` and rebooted on the spot, which took away two
things: whatever was typed after `Machine` on the same line, since `cats-prepare.bat` iterates over
every parameter it is given, and any chain this step belonged to — [`cats resume`](cats-resume)
registers the task that picks a chain up **only when it is the one ordering the restart**, so a step
that reboots by itself leaves the chain on disk with nothing coming back for it. It now asks the way
every other step of this repository asks, and it is therefore a step
[`cats clean Wildcat`](Recipe-Cats.Wildcat) can carry. Typed by hand, outside a chain, nothing
restarts: the name is pending and the console says so.

Use it on a freshly deployed Wild Cat, before joining it to a domain or a tenant.

The name is not chosen: there is no parameter for one. Rename the machine by hand where the name has to
mean something.

An elevated prompt is required, and a name already taken on the domain is refused. Either way the
recipe now reports the error and exits `1` — the script it replaces failed silently and printed
nothing.

## cats create Machine

Computes a hardware identifier of the machine and writes it to `C:\Admin\Others\HID.txt`, creating
`C:\Admin\Others` if needed.

The identifier is the SHA-256 of a string built from, in order:

* the BIOS serial number,
* the processor id,
* the MAC addresses of the **physical** network adapters,
* the serial numbers of the memory modules,
* the serial numbers of the disks.

**There is no salt, and there never was.** `ps\hid-generator.ps1` takes no argument but `-Verbose`, so
`cats create Machine abc` and `cats create Machine` print the same identifier. Until 2026-09-22 the
recipe carried a branch that pretended to pass that word to the helper, where it landed in `$args` and
was dropped in silence — a script without `[CmdletBinding()]` takes extra arguments without a word. The
branch is gone: a second parameter is now **named on the console as ignored**, and the helper has
`[CmdletBinding()]`, so anything handed to it directly is refused instead of swallowed. Adding a salt
would be a change to the helper, not to the recipe.

The value is stable across reinstallations of Windows and changes when hardware changes: replacing a
disk or a memory module changes the identifier.

Implementation: `ps\hid-generator.ps1`, called **once**. Until 2026-09-22 the recipe ran it twice —
once to display the value and once to capture it into the file — and although both runs compute the
same value, console and file were two answers to the same question with nothing holding them together.
The identifier is now computed once, shown, and written; the write puts the redirection first,
`> "file" echo !HID!`, because the usual order writes the space before the `>` into the file as well.

`-Verbose`, or `-v`, walks through each hardware component before the hash. Since 2026-09-22 it writes
to the **verbose stream** rather than to standard output, so a caller capturing the identifier captures
the identifier alone even in a verbose run: `powershell -noprofile -executionpolicy bypass -file
C:\Admin\Scripts\ps\hid-generator.ps1 -v`.

## cats clean Machine

Runs the whole maintenance series of the machine, in this order:

1. [`cats clean disks`](cats-clean) — `cleanmgr /sagerun:1`, the Disk Cleanup profile that
   [`cats prepare Utils`](cats-prepare) writes, and then a `ReTrim` of every volume that takes one,
   which is what gives the space back on a virtual machine
2. [`cats clean tmp`](cats-clean) — every log and every temporary file
3. [`cats clean win-updates`](cats-clean) — the Windows Update folder, **a restart follows**
4. [`cats clean dism-online`](cats-clean) — the component store
5. [`cats clean sfc`](cats-clean) — `sfc /scannow`

Each of the five is a shortcut of [`cats clean`](cats-clean) and can still be typed on its own: what
this verb adds is the series. It is not run step after step inside the recipe — it is handed to
[`cats resume`](cats-resume) as a chain, because emptying the Windows Update folder needs a restart
before the store is built again. **The machine restarts on its own after step 3.** Sign in as an
administrator afterwards and the chain carries on with `dism-online` and `sfc` without anything being
typed. `cats resume status` says what is left, `cats resume cancel` drops it.

A step that fails does not stop the ones after it: the exit code of each is on the console. The recipe
itself exits `0` when the chain was opened and `2` when it was not — another chain was already pending
and was kept, or the marker could not be written.

**It is a long run, and two of its steps are not harmless.** `dism-online` runs `/ResetBase`, after
which the updates installed on the machine can no longer be uninstalled; `tmp` takes the event logs
with it, so it is not for a machine whose logs are still wanted for a diagnosis. Both are described on
the [`cats clean`](cats-clean) page.

**It is not what a template gets before `sysprep`.** The sealing order wants no restart between the
cleaning and `sysprep.bat`, and this chain restarts: use [`cats clean tmp`](cats-clean) on its own
there, as [Getting started](Getting-Started) prescribes.

**On the order of `dism-online` and `sfc`**: this is the order Microsoft documents for a repair.
`DISM /RestoreHealth` mends the component store that `sfc /scannow` repairs from, so the store is
sound before `sfc` reads it. The series was first written the other way round on 2026-09-22 and
reversed the same day.
