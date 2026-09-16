# Recipe: Machine

```
cats prepare Machine
cats create Machine [salt]
```

Acts on the machine itself: `prepare` gives it a name, `create` computes its hardware identifier. Until
September 2026 the recipe was called `HID` and implemented `create` alone; the rename came with the
`rename-pc.bat` script of the root folder, which is now the `prepare` verb of this recipe and no longer
exists as a script.

## cats prepare Machine

Builds a random name — `PC-` followed by 9 characters drawn from `A-Z0-9` — and applies it with
`Rename-Computer -Restart`.

**The machine reboots immediately, with no confirmation.** `cats-prepare.bat` iterates over every
parameter it is given, so anything typed after `Machine` on the same line never runs: give this recipe
a line of its own. Use it on a freshly deployed Wild Cat, before joining it to a domain or a tenant.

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

An optional second parameter is passed to `ps\hid-generator.ps1` as an extra component, which yields a
different identifier for the same machine — use it when a per-purpose id is wanted rather than a single
machine-wide one.

The value is stable across reinstallations of Windows and changes when hardware changes: replacing a
disk or a memory module changes the identifier.

Implementation: `ps\hid-generator.ps1`, called twice by the recipe — once to display the value and once
to capture it into the file. **The salt reaches the first call only**, so `cats create Machine <salt>`
displays the salted identifier and writes the unsalted one to the file. Read the value off the console
when a salt is given.
