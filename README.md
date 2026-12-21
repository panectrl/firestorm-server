# ⚡ FIRESTORM ⚡

A co-op mod for **Alien Swarm: Reactive Drop**. Meet on the Command Deck, try your loadout at the range and pick a mission together.

**Joining a friend?** [Subscribe on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3806545472). Let Steam finish the download, restart Reactive Drop and join your friend's server. Players only need the regular game and the addon.

## Host a game · V257 prerelease

**[Download the Windows x86 host ZIP](https://github.com/panectrl/firestorm-server/releases/download/command-deck-v257/Firestorm-Command-Deck-V257-Windows-x86.zip)** · [Checksum](https://github.com/panectrl/firestorm-server/releases/download/command-deck-v257/Firestorm-Command-Deck-V257-Windows-x86.zip.sha256) · [Release notes](https://github.com/panectrl/firestorm-server/releases/tag/command-deck-v257)

The ZIP includes `server.dll`, a launcher, settings and rollback support. Keep those files together. GitHub's automatic source archives contain this documentation.

> [!IMPORTANT]
> Check your Steam addon before installing. V257 requires the exact file below. Steam updates the same Workshop item in place and your copy may be older or newer. If it differs, keep your current installation intact and wait for the matching revision. V171 requires its original addon. [Previous releases](https://github.com/panectrl/firestorm-server/releases)

This preview targets the **Windows x86 dedicated server 7.1.4.6** (Steam build **25157701**) and **PowerShell 7.4 or newer**. Offline setup, upgrade and recovery checks passed. Live co-op and late joins still need testing on this package.

## Check both downloads

From your download folder, adjust the Steam library path and run these checks before extracting the ZIP.

```powershell
$zip = 'Firestorm-Command-Deck-V257-Windows-x86.zip'
$vpk = 'D:\SteamLibrary\steamapps\workshop\content\563560\3806545472\addon.vpk'
$expected = (Get-Content -LiteralPath "$zip.sha256" -Raw).Trim().Split(' ')[0]
if ((Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash -ne $expected) { throw 'Host ZIP mismatch' }
if ((Get-FileHash -LiteralPath $vpk -Algorithm SHA256).Hash -ne '1f2559bdf6efa91ef3a4e1e164325fb4fbcc43ec9ad37b547416e7a8279d6c0b') {
    throw 'Workshop addon does not match V257'
}
```

## Start the server

Extract the ZIP outside the game and server folders. Use a separate, stopped dedicated server. Open PowerShell in the extracted folder containing `Firestorm-Host.ps1`.

Reactive Drop's [official dedicated-server instructions](https://developer.reactivedrop.com/faq.html#i-would-like-to-run-a-dedicated-server-for-alien-swarm-reactive-drop-and-dont-know-where-to-start)
explain how to install the base server through SteamCMD.

Use **Setup** for a fresh stock server or **Update** for an existing managed server.
Set `$vpk` again if you're in a new PowerShell window. Change `$root` to your server folder.

```powershell
$vpk = 'D:\SteamLibrary\steamapps\workshop\content\563560\3806545472\addon.vpk'
$root = 'D:\ReactiveDropServer'
.\Firestorm-Host.ps1 Setup -ServerRoot $root -WorkshopVpk $vpk
.\Firestorm-Host.ps1 Check -ServerRoot $root -Json
```

Confirm `installed` is true and `packageStatus` is `matches`. For friends outside your network, read **Run a session** in the included README and set `access` to `password` or `public` before starting. Then run
`.\Firestorm-Host.ps1 Start -ServerRoot $root`.
Wait for **Game ready** before joining. The default settings are for LAN play.
The README inside the ZIP covers public and password-protected servers, getting
the stock server through SteamCMD, enabling Service Record, and rolling back.

Linux hosts can try the Windows package through Wine. A rented panel needs to
allow a custom DLL, writable server files, and the package’s startup command.
Live testing on Wine and rented panels is pending.

---
## Updates and support

Steam updates can replace a modified server DLL. Stop the server, check the stock build and follow the recovery steps in the included README.

For a hosting problem, open an issue with the package version, stock game build
and a description of the failure. Keep passwords and personal server settings out
of public reports.

Firestorm is a free, non-commercial community mod. Alien Swarm and Source are
Valve projects. Alien Swarm: Reactive Drop is developed by Reactive Drop Team.
Applicable upstream notices and asset credits accompany the hosting package.

