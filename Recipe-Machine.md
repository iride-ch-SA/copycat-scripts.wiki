# Recipe: Machine

```
cats prepare Machine
cats create Machine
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

**There is no salt, and there never was.** A second parameter typed after `Machine` is accepted by the
recipe and thrown away: `ps\hid-generator.ps1` declares one parameter only, the `-Verbose` switch, so a
positional argument lands in `$args` and is never read. No error is raised, because a script without
`[CmdletBinding()]` takes extra arguments in silence. `cats create Machine abc` and `cats create Machine`
print the same identifier. Measured on pwsh 7.5.0, 2026-09-16; an earlier revision of this page claimed
the salt reached the console but not the file, and that claim was wrong.

The value is stable across reinstallations of Windows and changes when hardware changes: replacing a
disk or a memory module changes the identifier.

Implementation: `ps\hid-generator.ps1`, called twice by the recipe — once to display the value and once
to capture it into the file. Both calls compute the same value, so the console and the file agree.

The helper does take a `-Verbose` switch, which prints each hardware component before the hash, but the
recipe cannot reach it either: the parameter is quoted twice on its way through — `SET PARAM="%~2"` and
then `"!PARAM!"` — so even `cats create Machine -v` arrives as a string. Run the helper directly for a
verbose run: `powershell -noprofile -executionpolicy bypass -file C:\Admin\Scripts\ps\hid-generator.ps1 -v`.
