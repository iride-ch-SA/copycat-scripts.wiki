# Recipe: Cats.Utils

```
cats install Cats.Utils
cats prepare Cats.Utils
```

## install

Calls two recipes in turn, each only if its file is present:

* [BgInfo](Recipe-BgInfo) — the wallpaper tool used by [`set-background.bat`](Scripts-Configuration);
* [Acronis.Agent](Recipe-Acronis.Agent) — the Snap Deploy agent.

## prepare

Three machine settings, in this order:

1. **`cleanmgr /sageset:1`** — opens the Disk Cleanup selection window so the operator can choose what
   the `sagerun:1` profile will include, then **waits for a key press**. This is what makes
   [`cats clean disks`](cats-clean) meaningful, and what makes this command interactive: it is not
   suitable for an unattended run.
2. **Widgets off** — `set-registry.bat news-and-interests disable`, i.e.
   `HKLM\SOFTWARE\Policies\Microsoft\Dsh\AllowNewsAndInterests = 0`, for all users.
3. **Power saving off** — `reset-power-settings.bat`: monitor, standby and hibernate timeouts on AC set
   to 0 and hibernation disabled. Suitable for a machine that must stay reachable.

Note that `install` and `prepare` do different things here, and a full setup calls both.
