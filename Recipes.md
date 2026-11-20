# Recipe index

A recipe is a single `.bat` file in `C:\Admin\Scripts\cats-recipes\`. Its **file name is its command
name**, the `Cats.` prefix is optional when typing it, and its first argument is the verb. A recipe
that does not implement the verb it is given exits `2` and does nothing.

| Recipe | install | update | prepare | create | deploy | clean |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| [Adobe.Acrobat.Reader](Recipe-Adobe.Acrobat.Reader) | yes | – | – | – | – | – |
| [BgInfo](Recipe-BgInfo) | yes | – | – | – | – | – |
| [Brother.LabelPrinter](Recipe-Brother.LabelPrinter) | yes | – | – | – | – | – |
| [Brother.PTouch](Recipe-Brother.PTouch) | yes | – | – | – | – | – |
| [Cats.AdminFolders](Recipe-Cats.AdminFolders) | – | – | yes | – | – | – |
| [Cats.Base](Recipe-Cats.Base) | yes | – | – | – | – | – |
| [Cats.Scripts](Recipe-Cats.Scripts) | – | yes | yes | – | – | – |
| [Cats.Utils](Recipe-Cats.Utils) | yes | – | yes | – | – | – |
| [Cats.Wildcat](Recipe-Cats.Wildcat) | – | – | – | – | – | yes |
| [Drivers](Recipe-Drivers) | yes | – | – | – | – | – |
| [G360.Support](Recipe-G360.Support) | yes | – | – | – | – | – |
| [Google.GWSMO](Recipe-Google.GWSMO) | yes | – | – | – | – | – |
| [HPSA9](Recipe-HPSA9) | yes | – | – | – | – | – |
| [LibreOffice](Recipe-LibreOffice) | yes | – | – | – | – | – |
| [Machine](Recipe-Machine) | – | – | yes | yes | – | yes |
| [Microsoft.Office](Recipe-Microsoft.Office) | yes | yes | – | – | – | – |
| [Microsoft.Teams](Recipe-Microsoft.Teams) | – | – | – | – | – | yes |
| [Microsoft.Windows](Recipe-Microsoft.Windows) | – | yes | yes | – | – | yes |
| [Microsoft.WindowsApp](Recipe-Microsoft.WindowsApp) | yes | – | – | – | – | – |
| [Nvidia](Recipe-Nvidia) | yes | – | – | – | – | – |
| [OnlyOffice](Recipe-OnlyOffice) | yes | – | – | – | – | – |
| [PaperCut.Hive](Recipe-PaperCut.Hive) | yes | – | yes | – | – | – |
| [TeamViewerQS](Recipe-TeamViewerQS) | yes | – | – | – | – | – |
| [Tenant365](Recipe-Tenant365) | – | – | – | – | yes | – |
| [User](Recipe-User) | – | – | yes | yes | – | yes |
| [Userlogin](Recipe-Userlogin) | – | – | yes | – | yes | – |
| [WireGuard](Recipe-WireGuard) | yes | – | yes | – | – | – |

Where a package comes from:

| Source | Recipes |
|---|---|
| winget | Adobe.Acrobat.Reader, BgInfo, Cats.Base, Microsoft.Office (deployment tool only), Microsoft.WindowsApp, WireGuard |
| Vendor download | Google.GWSMO, HPSA9, LibreOffice, Nvidia, OnlyOffice, TeamViewerQS (winget as fallback) |
| CopyCats storage bucket | Brother.LabelPrinter, Brother.PTouch, G360.Support, PaperCut.Hive |
| Already on disk | Drivers, from whatever is under `C:\Admin\Drivers` |
| No download | Cats.AdminFolders, Cats.Scripts, Cats.Utils, Cats.Wildcat, Machine, Microsoft.Teams, Microsoft.Windows, Tenant365, User, Userlogin |

To add one of your own, see [Writing a recipe](Writing-a-recipe).
