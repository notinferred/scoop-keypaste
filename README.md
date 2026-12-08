# keypaste for Scoop

[keypaste](https://keypaste.com/) keeps your passwords, API keys and project values in a KeePass file on your computer, and gives an AI agent a secret only when you allow it. This bucket has the desktop app and the `keypaste` command alone, for Windows x64.

## Install

```powershell
scoop bucket add keypaste https://github.com/notinferred/scoop-keypaste
scoop install keypaste/keypaste-app   # the app, with the keypaste command
scoop install keypaste/keypaste       # the command alone
```

Install one: both put `keypaste` on your `PATH`.

Scoop's copy of the app is the installer's files without the installer, so it leaves out what the installer from [keypaste.com](https://keypaste.com/download/) adds to Windows: Open with for `.kdbx` files, opening `keypaste:` links from keypaste.com's share and sign-in pages, and the Start menu entry Windows needs to show keypaste's notifications.

## Update

```powershell
scoop update keypaste-app
scoop update keypaste
```

## Remove

```powershell
scoop uninstall keypaste-app
scoop uninstall keypaste
```

Removing either runs `keypaste uninstall`, which removes keypaste from each AI tool, browser fill and Open at login. Quit the app first. Your vaults, their backups and `~/.keypaste` stay.

## How this bucket is made

Each keypaste release writes these files from the files it publishes at `https://dl.keypaste.com` and their SHA-256 checksums, so a change made here by hand is replaced at the next release. Report a problem at [notinferred/keypaste](https://github.com/notinferred/keypaste/issues).
