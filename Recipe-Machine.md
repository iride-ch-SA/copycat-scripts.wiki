# Recipe: Machine

```
cats prepare Machine
cats create Machine
cats clean Machine
```

Acts on the machine itself: `prepare` gives it a name, `create` computes its hardware identifier,
`clean` runs its maintenance.

## cats prepare Machine

Builds a random name — `PC-` followed by 9 characters drawn from `A-Z0-9` — and writes it with
`Rename-Computer`.

**The name takes effect at the next restart, and the restart is asked for, not ordered.** Inside a
chain, [`cats resume`](cats-resume) orders it when it has written down what is left to do. Typed by
hand, outside a chain, nothing restarts: the name is pending and the console says so.

Use it on a freshly deployed Wild Cat, before joining it to a domain or a tenant. It is a step
[`cats clean Wildcat`](Recipe-Cats.Wildcat) runs by itself.

The name is not chosen: there is no parameter for one. Rename the machine by hand where the name has to
mean something.

An elevated prompt is required, and a name already taken on the domain is refused. Either way the
recipe reports the error and exits `1`.

## cats create Machine

Computes a hardware identifier of the machine and writes it to `C:\Admin\Others\HID.txt`, creating
`C:\Admin\Others` if needed.

The identifier is the SHA-256 of a string built from, in order:

* the BIOS serial number,
* the processor id,
* the MAC addresses of the **physical** network adapters,
* the serial numbers of the memory modules,
* the serial numbers of the disks.

**There is no salt**: `cats create Machine abc` and `cats create Machine` print the same identifier.
A second parameter is named on the console as ignored.

The value is stable across reinstallations of Windows and changes when hardware changes: replacing a
disk or a memory module changes the identifier.

The identifier is computed once and the same value is shown on the console and written to the file.

Implementation: `ps\hid-generator.ps1`. It takes no argument but `-Verbose`, or `-v`, which walks
through each hardware component before the hash and writes to the verbose stream, so a caller capturing
the identifier captures the identifier alone: `powershell -noprofile -executionpolicy bypass -file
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

**`dism-online` runs before `sfc`**, which is the order Microsoft documents for a repair:
`DISM /RestoreHealth` mends the component store that `sfc /scannow` repairs from, so the store is sound
before `sfc` reads it.
