# cats resume

```
cats resume
cats resume status
cats resume cancel
```

Carries a chain of `cats` steps across the restarts it needs. A step that is done but needs a restart
before the next one can run says so instead of restarting the machine itself; what is left of the chain
is written down, a scheduled task is registered, and the machine restarts. The next administrator to
sign in picks the chain up without typing anything.

Three pieces and nothing else:

| Piece | What it is |
|---|---|
| `C:\Admin\Others\resume.state` | The marker. Plain `key=value`: `ORIGIN` the invocation that opened the chain, `CHAIN` the steps still to run, `CYCLE` how many restarts so far, `STARTED` when it began |
| `Resume cats chain` | A scheduled task that runs `C:\Admin\Scripts\cats-resume.bat` at every sign-in of the **Administrators** group (`S-1-5-32-544`), **elevated**. Registered only when a restart is about to happen, removed as soon as the chain is over |
| `cats-resume.bat` | The runner. Takes one step off the marker, writes the marker back, runs the step, and looks at whether it asked for a restart |

## The steps

A step is written the way it is typed after `cats`, and the steps are separated by a **plus sign**:

```
install Drivers+update Scripts+clean Wildcat virtio+clean Wildcat gpu+update Windows
```

A pipe would be an operator of `cmd` on every line that echoes or sets the chain; a plus is nothing to
anybody. Nothing else is special about it, and an operator can read the marker in notepad.

**The marker is written before the step runs, not after.** A machine that restarts on its own in the
middle of a step, or loses power there, must not bring the whole chain back from the beginning.

`update Scripts` as a step of a chain is safe: the runner and everything it calls are read from a
copy under `%TEMP%`, and `git` writes into `C:\Admin\Scripts` with nobody reading it. Before that
copy existed, that step pulled over the 340 lines of `cats-resume.bat` while `cmd` was in the middle
of them, `shutdown /r` included. See [the shadow copy](The-shadow-copy). The new code is picked up
after the restart, because the scheduled task starts `C:\Admin\Scripts\cats-resume.bat` and not the
copy.

## Asking for a restart

```bat
call C:\Admin\Scripts\cats-resume.bat request
call C:\Admin\Scripts\cats-resume.bat request again
```

That one line is how a recipe says *I am done, but nothing after me can run until this machine
restarts*. It is **not** guessed from an exit code, and that is deliberate: the convention that a step
which fails does not stop the ones after it stays intact, and only the distinct "a restart is needed"
signal is acted upon.

With `again` the step goes back at the head of the chain and runs once more after the restart. That is
how [`cats update Windows`](cats-update) keeps going until a pass finds nothing left, and how
[`cats install Drivers`](Recipe-Drivers) counts the devices still missing a driver only once the ones
just installed are in charge.

Without `again` the step is done and only the restart is owed: that is
[`cats clean win-updates`](cats-clean), which empties the folder the Windows Update store is built
again from at the next start.

`request` writes `C:\Admin\Others\resume.reboot` and returns. The restart is ordered by the runner, not
by the step: a recipe run by hand, outside a chain, leaves the flag behind and nothing restarts.

## The automatic logon

**A chain that ends switches the automatic logon off**, whatever ended it — finished, cancelled, or
stopped at the ceiling below. `cats clean Wildcat` switches it on for its own restarts and off as its
last step, but a chain can also stop somewhere in the middle, and a machine that leaves for a client
signing itself in as an administrator is the one outcome that would really matter. The runner is
therefore the second place that switches it off, and it is quiet when there was nothing to switch off.

## The ceiling

Twelve restarts, raised from eight on 2026-09-22 when `cats clean Wildcat` grew two restarts of its own
— one so that the recipes it just pulled are the ones it goes on with, one so that the devices the new
drivers brought up are enumerated — and a fresh image can want four or five for Windows Update alone.
Past the ceiling the chain stops, the marker is left where it is, the task is removed and the
console says what is still to do — a loop of restarts that does not converge is a real outcome with
Windows Update, and restarting blindly is worse than stopping.

## Opening a chain

```bat
call C:\Admin\Scripts\cats-resume.bat open "clean Wildcat" "install Drivers+update Windows"
```

Called by a recipe, never typed. A marker of **another** origin is somebody else's chain half done — a
`cats install Drivers` typed by hand while a [`Wildcat`](Recipe-Cats.Wildcat) is in the middle of its
own — and it is shown and confirmed before it is written over.

## Usage

```bat
cats resume            :: run what the marker still holds, without waiting for a sign-in
cats resume status     :: what chain is pending, and what is left of it
cats resume cancel     :: drop the chain, the marker and the task
```

Run it from an **elevated** prompt: it registers a task whose principal is a group, and the steps it
resumes install drivers and updates.
