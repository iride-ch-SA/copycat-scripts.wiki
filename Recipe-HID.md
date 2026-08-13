# Recipe: HID

```
cats create HID [salt]
```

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
to capture it into the file.
