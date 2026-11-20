# cats install

```
cats install <recipe|shortcut|winget-id> [more names]
```

Installs software. Each parameter is resolved as described in [The cats command](The-cats-command):
recipe, `Cats.`-prefixed recipe, shortcut, and finally winget.

## Recipes

| Recipe | Installs |
|---|---|
| [Adobe.Acrobat.Reader](Recipe-Adobe.Acrobat.Reader) | Acrobat Reader, 32 or 64 bit as the machine requires |
| [BgInfo](Recipe-BgInfo) | Sysinternals BgInfo into `C:\Admin\Apps`, runnable by all users |
| [Brother.LabelPrinter](Recipe-Brother.LabelPrinter) | The driver of the Brother QL-8xx label printers, attended, started only from an elevated prompt |
| [Brother.PTouch](Recipe-Brother.PTouch) | Brother P-touch Editor 6, the label design software, attended, started only from an elevated prompt |
| [Cats.Base](Recipe-Cats.Base) | Chrome, Firefox, VLC, Acrobat Reader |
| [Cats.Utils](Recipe-Cats.Utils) | BgInfo and Autologon |
| [Drivers](Recipe-Drivers) | The drivers this machine is missing, out of the packages under `C:\Admin\Drivers` |
| [G360.Support](Recipe-G360.Support) | The G360 support tool plus its desktop shortcut |
| [Google.GWSMO](Recipe-Google.GWSMO) | Google Workspace Sync for Microsoft Outlook |
| [HPSA9](Recipe-HPSA9) | HP Support Assistant 9, attended |
| [LibreOffice](Recipe-LibreOffice) | The current LibreOffice release, in the language the machine is used in |
| [Microsoft.Office](Recipe-Microsoft.Office) | Microsoft 365 Apps through the Office Deployment Tool |
| [Nvidia](Recipe-Nvidia) | The current NVIDIA display driver for the GPU present, and NVIDIA App |
| [OnlyOffice](Recipe-OnlyOffice) | The current ONLYOFFICE Desktop Editors, in the language the machine is used in |
| [PaperCut.Hive](Recipe-PaperCut.Hive) | The PaperCut Hive edge node, from an elevated prompt, after `cats prepare PaperCut.Hive` unless `noprepare` is given |
| [TeamViewerQS](Recipe-TeamViewerQS) | TeamViewer QuickSupport for every user of the machine |
| [WireGuard](Recipe-WireGuard) | WireGuard from winget. `cats prepare WireGuard` is what opens it to non-administrators |

## Shortcuts

Plain winget aliases:

| Shortcut | Package |
|---|---|
| `Chrome` | `Google.Chrome` |
| `Firefox` | `Mozilla.Firefox` |
| `VLC` | `VideoLAN.VLC` |
| `intelDASA` | `Intel.IntelDriverAndSupportAssistant` |
| `gDrive` | `Google.GoogleDrive` |
| `qGIS` | `OSGeo.QGIS_LTR` |

Aliases of recipes: `GWSMO` → `Google.GWSMO`, `Acrobat` → `Adobe.Acrobat.Reader`, `WindowsApp` →
[`Microsoft.WindowsApp`](Recipe-Microsoft.WindowsApp).

## Anything else goes to winget

A name that is neither a recipe nor a shortcut is passed to winget with a warning:

```bat
cats install 7zip.7zip
```

## How winget is called

Recipes and shortcuts both go through `cats-install-winget.bat <id> [switch] [switch]`, which:

1. runs `winget search <id>` and counts exact matches;
   * **more than one match** → error, exit `2`. The helper then runs `winget search <id>` again and
     prints the table, so the ambiguity is resolved from the same console: call `cats install` again
     with one exact id from the **Id** column;
   * **no match** → error, exit `2`, and the same table is printed. An empty one means the name is
     wrong or the source is unreachable; a table with rows in it means the name matched only as part
     of a longer one;
2. runs `winget list --id <id>` to see whether the package is already on the machine;
   * **absent** → `winget install`, exit `0`;
   * **present** → `winget upgrade`, exit `1`.

`--accept-package-agreements` and `--accept-source-agreements` are always passed, so an install never
stops on a licence prompt. Extra switches given to the helper — `--silent`, `--location <path>` — are
forwarded to winget.

Because the search is a text match on the package name, a short id can be ambiguous: prefer the full id
(`Google.Chrome`, not `Chrome`) when calling winget directly. When it is ambiguous anyway, the helper
shows the candidates rather than only refusing:

```
C:\Windows\System32>cats install zoom
WARNING   : Package zoom not found as copycat recipe, trying to pass directly to winget
ERROR     : Winget has more than one package for zoom.
WINGET    : This is what winget knows about zoom
Name              Id                   Version   Source
(the winget search table, as winget prints it)
WINGET    : Call cats install again with one exact Id from the Id column
```

## Recipes that do not use winget

`Brother.LabelPrinter`, `Brother.PTouch`, `Google.GWSMO`, `G360.Support`, `HPSA9`, `LibreOffice`, `Nvidia` and `OnlyOffice` download their own
installer from the vendor or from the CopyCats storage bucket. `LibreOffice` and `Nvidia` resolve the
current version and its address first, through a [PowerShell helper](PowerShell-Helpers), because
neither vendor publishes an evergreen URL; `OnlyOffice` reads the version from the feed of the editors'
own updater, so that it can tell whether the machine already has it. `TeamViewerQS` downloads from the vendor and falls back to winget
only if that download produced no executable. `HPSA9` has **no** winget fallback: no manifest for HP
Support Assistant exists in `microsoft/winget-pkgs`, only unfulfilled package requests.
