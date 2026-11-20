# Recipe: Brother.PTouch

```
cats install Brother.PTouch
```

Puts **Brother P-touch Editor 6** on the machine, the software that designs and prints labels on the
Brother label printers. Brother ships it as a single InstallShield self-extracting installer. The
installation is **attended**: the recipe prepares and starts the installer, the operator answers Brother's
setup on screen. The printer driver is a separate recipe, [Brother.LabelPrinter](Recipe-Brother.LabelPrinter).

## What it does

1. Creates `C:\Admin\Installers` if missing. Exit `2` if the folder cannot be created.
2. Downloads the installer from the CopyCats storage bucket to `C:\Admin\Installers\pew6_13_0.exe` if it
   is not already there, keeping the file name it has in the bucket. The download is written to a `.part`
   file and renamed only once complete, so a broken download never leaves a file that the next run would
   take as good. Exit `2` if no installer is there at the end.
3. Checks whether the prompt is elevated (`net session`).
   - **Not elevated**: stops here with a warning and exit `0`. The installer is on disk, and the console
     says how to go on — run the recipe again from an elevated prompt, or start the file as an
     administrator.
   - **Elevated**: starts the installer, with no switch, and waits for it to return.
4. Verifies that P-touch Editor is really installed, without trusting the installer's exit code: a program
   whose name contains `P-touch Editor` among the installed programs, read from both the 64-bit and the
   32-bit uninstall keys, since Brother's MSI is 32-bit. If none is found, it prints the installer's exit
   code and exits `2`.

## What the installer carries

The self-extracting file holds Brother's setup (`setup.exe`), the P-touch Editor MSI and the Microsoft
Access Database Engine redistributable, which P-touch Editor uses for its label databases. Brother's
setup is marked `requireAdministrator`, which is why the recipe downloads without elevation but installs
only with it. Nothing is passed to the installer: the answers on screen belong to the operator.

## Keeping the version current

The installer is pinned by file name. A newer Brother release means a new file in the bucket and a new
name at the top of the recipe (`PT_URL` and `PT_EXE`); the old file is left on disk and is not removed by
the recipe.
