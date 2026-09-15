# Copy Cat Scripts

Copy Cat Scripts is the toolset that applies and maintains [Copy Cat](https://www.iride.ch/products/cats)
Windows templates on deployed machines. A Copy Cat is a prepared Windows base image; the machines it is
deployed onto are called **Wild Cats**.

The toolset is plain Windows batch. Its only dependencies are `winget`, `git` and — for Windows updates
only — the `PSWindowsUpdate` PowerShell module. It is installed at a fixed path, `C:\Admin\Scripts`,
which is hardcoded throughout: the scripts call each other by absolute path and will not work from
anywhere else.

## Start here

| If you want to | Read |
|---|---|
| Install the toolset on a machine | [Getting Started](Getting-Started) |
| Understand how `cats` resolves what you type | [The cats command](The-cats-command) |
| Install software | [cats install](cats-install) |
| Update scripts, Office, Windows | [cats update](cats-update) |
| Set up folders, PATH, sign-in screen | [cats prepare](cats-prepare) |
| Create users or the hardware id | [cats create](cats-create) |
| Register the sign-in task of the machine | [cats deploy](cats-deploy) |
| Clean up disks, network, updates, passwords | [cats clean](cats-clean) |
| Look up one recipe | [Recipe index](Recipes) |
| Run something the `cats` command does not cover | [Deployment](Scripts-Deployment), [Configuration](Scripts-Configuration), [Maintenance](Scripts-Maintenance) |
| Fix a failure | [Troubleshooting](Troubleshooting) |
| Add a recipe of your own | [Writing a recipe](Writing-a-recipe) |

## Two facts to keep in mind

**Every commit on `main` is a release.** `cats update Scripts` is a `git pull` on `C:\Admin\Scripts`, so
any change pushed to the repository reaches every Wild Cat at its next update. There is no staging
stage between the repository and production machines.

**The repository is public.** Nothing confidential goes into it: real credentials, internal paths,
addresses, activation keys, tenant identifiers. Whatever is committed stays in the history even if it is
removed by a later commit.

## Layout on a machine

| Path | Content |
|---|---|
| `C:\Admin\Scripts` | The repository, cloned. `cats.bat`, the verb scripts, `cats-recipes\`, `config\`, `ps\` |
| `C:\Admin\Apps` | Executables that stay in place and are run from there: BgInfo, TeamViewer QuickSupport, the G360 support tool |
| `C:\Admin\Installers` | Installers downloaded by recipes and then run |
| `C:\Admin\Drivers` | Driver and vendor packages, e.g. `HP\sp<number>.exe` |
| `C:\Admin\Others` | Per-machine material that is *not* under version control: `background.jpg`, `.bgi` profiles, `office.xml`, `HID.txt`, local `userlogin.bat` |

`C:\Admin\Others` is the override folder by convention: several scripts look there first and fall back
to `C:\Admin\Scripts\config` only if nothing is found. That is how a single machine is customised
without touching the repository. Create the structure with [`cats prepare AdminFolders`](Recipe-Cats.AdminFolders).
