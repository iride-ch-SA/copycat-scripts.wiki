# Recipe: Cats.Utils

```
cats install Cats.Utils
cats prepare Cats.Utils
```

## install

Puts the tools every machine carries into `C:\Admin\Apps`:

* [BgInfo](Recipe-BgInfo) — the wallpaper tool used by [`set-background.bat`](Scripts-Configuration);
* **Autologon** — `Microsoft.Sysinternals.Autologon`, the Sysinternals tool
  [`cats clean Wildcat`](Recipe-Cats.Wildcat) uses to get through its own restarts without a sign-in
  at each one.

**Autologon is here, in the image, and not in the deployment that uses it**, for a reason worth
keeping: the first restart a Wildcat chain asks for can happen *before that machine has a network* —
the first step installs the drivers, the network card among them — so a tool to be downloaded at that
moment is a tool that is not there. It also gets no `set-permissions`, unlike BgInfo: BgInfo runs at
the logon of every user, Autologon is for an administrator.

The Snap Deploy agent is not part of this list: install it where it is wanted with
`cats install Acronis.Agent`, see [Acronis.Agent](Recipe-Acronis.Agent).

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
