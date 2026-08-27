# Troubleshooting

| Symptom | Cause and remedy |
|---|---|
| `'cats' is not recognized` | `C:\Admin\Scripts` is not on the PATH, or the shell was opened before it was added. Run `cats prepare Scripts` from `C:\Admin\Scripts` and reopen `cmd` |
| A command changes nothing and no error is shown | The prompt is not elevated. Use `cmda`, then run it again |
| The console shows `[36mRECIPE` instead of colours | The file lost its literal ESC bytes — a file editing accident, see [Writing a recipe](Writing-a-recipe). Cosmetic, but it means the file was rewritten by a tool that dropped `0x1B` |
| The console shows `←[36mRECIPE`, arrow included, on a line printed after an installer | The ESC byte is there, the console is not interpreting it: a graphical installer left the virtual-terminal mode off when it returned. Cosmetic, and it rights itself at the next child process. Recipes should colour post-installer lines with `Write-Host`, see [Writing a recipe](Writing-a-recipe#colours) |
| winget stops on a question about the source terms | `cats-winget-accept.bat` did not run for this user, or `winget` is unavailable for it. Run any `cats` command from that user's session, or `winget list --accept-source-agreements` by hand |
| `Winget has more than one package for X` | The search matched several packages. The error is followed by the `winget search X` table: call `cats install <id>` again with one exact id from the **Id** column |
| `Package X cannot be found in winget` | No package name matches `X` exactly. The error is followed by the `winget search X` table, so a near miss is visible on the spot; an empty table means the name is wrong or the source is unreachable |
| `cats update Windows` fails on `Import-Module PSWindowsUpdate` | The module is missing. `cats prepare win-updates`, once per machine |
| Office installation seems to hang for half an hour | It does not: `Display Level="None"` suppresses every interface. Let it finish |
| `cats update Microsoft.Office` exits 2 | `OfficeC2RClient.exe` is missing: the installation is not Click-to-Run and cannot be updated this way |
| HPSA setup says "incompatible with the operating system in use" | The SoftPaq was extracted and `Setup.exe` run separately. The recipe must run the SoftPaq in one step, under its original name — [HPSA9](Recipe-HPSA9) |
| HPSA exits `-5` | The HP Fusion services are missing or stopped. HPSA 9 requires them and does not install them; a machine imaged from a template does not have them |
| HP Support Assistant does not appear after a successful install | It is a packaged app: it shows up at the **next user logon** |
| sysprep fails | `Microsoft.Winget.Source` is still provisioned. Run `rm-winget-source.bat`, **do not reboot**, then `sysprep.bat` |
| No wallpaper on a Wild Cat | Older scripts left the machine bare when no profile existed. Run `cats update Scripts`, then `set-background.bat`; it now downloads the `Trust` image as a last resort and installs BgInfo if missing |
| The desktop shortcut `Supporto IT` opens the "How do you want to open this file?" dialog | It is a symbolic link without an extension — a known weakness of [G360.Support](Recipe-G360.Support) |
| `cats update Scripts` does nothing | `git` missing or not on the PATH; check `git --version`. The repository is the only distribution channel |
| A local change to `C:\Admin\Scripts` was lost | Expected: `cats update Scripts reset` deletes and re-clones the folder. Machine-specific material belongs in `C:\Admin\Others` |
| LibreOffice is installed but its interface is in the wrong language | The recipe prints the culture Windows reported and the `UI_LANGS` it composed. If that culture is not the language the user reads, install with `C:\Admin\Scripts\cats-recipes\LibreOffice.bat install lang <code>`. Reinstalling does not change the language of a copy already there: that is in Tools - Options - Languages and Locales — [LibreOffice](Recipe-LibreOffice) |
| `cats install nvidia` says the driver lookup returned no package | Read `C:\Admin\Drivers\Nvidia\lookup.log`, which the recipe also prints: it carries the detected GPU, the queried URL and any PowerShell error with its line number. A `ParserError` there means the helper script itself is broken — `cats update Scripts` and try again — [Nvidia](Recipe-Nvidia) |
| WireGuard still shows a standard user nothing, right after `cats prepare WireGuard <name>` | Group membership is read into the access token at sign-in. The account has to **sign out and back in**; nothing else is missing — [WireGuard](Recipe-WireGuard) |
| `cats prepare WireGuard` stops on `LimitedOperatorUI is not set` | The prompt is not elevated, so the registry write failed. The recipe reads the value back instead of trusting it, which is why this is an error and not a silent success. Use `cmda` |
| `cats prepare WireGuard AzureAD\user@tenant.ch` says the name cannot be resolved | The recipe then prints what `dsregcmd /status` says about the machine. **Entra registered is not Entra joined**: there a cloud account is not a local principal at all and cannot be a group member. On an Entra joined machine the form is right, so it is the UPN that is wrong or the tenant that is unreachable — [WireGuard](Recipe-WireGuard) |
| `cats prepare WireGuard users` exits `1` and adds nobody | Every enabled non-administrative local account is already an operator, or the machine has none. Cloud accounts are never part of the scan: they are not in the SAM database, and on an Entra joined machine the recipe says so and they are named one by one |
