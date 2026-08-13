# Recipe: Adobe.Acrobat.Reader

```
cats install Adobe.Acrobat.Reader
cats install Acrobat
```

Picks the winget package matching the machine architecture, reading `%PROCESSOR_ARCHITECTURE%`:

| Architecture | Package |
|---|---|
| `AMD64` | `Adobe.Acrobat.Reader.64-bit` |
| anything else | `Adobe.Acrobat.Reader.32-bit` |

That is the whole reason the recipe exists: the winget id differs per architecture, so a single
shortcut could not cover both. Note that on ARM64 the `else` branch selects the 32-bit package.

Goes through `cats-install-winget.bat`, so an already installed Reader is upgraded instead of
reinstalled. Part of [Cats.Base](Recipe-Cats.Base).
