# Recipe: Brother.LabelPrinter

```
cats install Brother.LabelPrinter
```

Puts the driver of the **Brother QL-8xx** label printers on the machine: QL-800, QL-810W and QL-820NWB
share one driver package, shipped by Brother as a single self-extracting installer. The installation is
**attended**: the recipe prepares and starts the installer, the operator answers Brother's wizard on
screen.

## What it does

1. Creates `C:\Admin\Drivers\Brother` if missing. Exit `2` if the folder cannot be created.
2. Downloads the installer from the CopyCats storage bucket to
   `C:\Admin\Drivers\Brother\bsq16aw1101cus.exe` if it is not already there, keeping the file name it has
   in the bucket. The download is written to a `.part` file and renamed only once complete, so a broken
   download never leaves a file that the next run would take as good. Exit `2` if no installer is there
   at the end.
3. Checks whether the prompt is elevated (`net session`).
   - **Not elevated**: stops here with a warning and exit `0`. The installer is on disk, and the console
     says how to go on — run the recipe again from an elevated prompt, or start the file as an
     administrator.
   - **Elevated**: starts the installer, with no switch, and waits for it to return.
4. Verifies that the driver is really there, without trusting the installer's exit code: a printer driver
   named `Brother QL-8…` known to the spooler (`Get-PrinterDriver`), or the `bsq16av.inf` package in the
   driver store (`Get-WindowsDriver -Online`). If neither is found, it prints the installer's exit code
   and exits `2`.

## Why the installer needs an elevated prompt

The installer is marked `requireAdministrator` and unpacks itself under `%ProgramFiles%\Brother\DriverTemp`
before starting Brother's setup. From a prompt that is not elevated `cmd` cannot start it at all, which is
why the recipe downloads without elevation but installs only with it.

## The wizard

Brother's setup shows its licence agreement and asks for the printer model; the language is preset to
English. The answers belong to the operator, and nothing is passed to the installer. The driver store
check in step 4 covers a setup that stages the package without registering a printer driver with the
spooler, as it may do when no printer is connected yet.

## Keeping the version current

The installer is pinned by file name. A newer Brother release means a new file in the bucket and a new
name at the top of the recipe (`BR_URL` and `BR_EXE`); the old file is left on disk and is not removed by
the recipe.

`C:\Admin\Drivers` is also the folder that [Drivers](Recipe-Drivers) reads: it names this installer on
the console as a vendor `.exe` to be run by the operator, and does not run it.
