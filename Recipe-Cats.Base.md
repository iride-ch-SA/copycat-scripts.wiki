# Recipe: Cats.Base

```
cats install Cats.Base
```

The base application set of every Wild Cat, installed one after the other:

1. `Google.Chrome` (winget)
2. `Mozilla.Firefox` (winget)
3. `VideoLAN.VLC` (winget)
4. [Adobe.Acrobat.Reader](Recipe-Adobe.Acrobat.Reader) — the recipe, so the right architecture is chosen

Everything goes through `cats-install-winget.bat`, so a package already present is **upgraded** rather
than reinstalled and the recipe can be run again safely.
