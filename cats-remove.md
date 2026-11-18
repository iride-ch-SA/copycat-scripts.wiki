# cats remove

```
cats remove <recipe> [arguments]
```

## Recipes

| Recipe | Effect |
|---|---|
| [User](Recipe-User#remove) | Takes an account off the machine: a local account is deleted, a domain or tenant 365 account loses what the machine holds of it; the profile is deleted or kept |

## Usage

```bat
cats remove User mario                        :: asks whether to delete the profile
cats remove User mario delete-profile         :: deletes it, no question
cats remove User mario@contoso.com keep-profile  :: tenant 365 account, by its UPN
```

Run it from an elevated prompt, signed in as an account other than the one removed.
