# ⚡ FIRESTORM ⚡

Windows dedicated-server downloads and setup instructions for Firestorm in
**Alien Swarm: Reactive Drop**.

Firestorm changes Marine movement, weapons, equipment recharge, squad recovery,
enemy encounters and mission pacing. Gameplay systems run on the server.

## Downloads

[Download Command Deck V87 (experimental)](https://github.com/panectrl/firestorm-server/releases/tag/command-deck-v87). This matches the current Workshop upload and includes the Windows server package, server DLL, exact native source, and V87 VPK. Use the matching addon on the server and each client.

[Download Windows Hosting Preview 5](https://github.com/panectrl/firestorm-server/releases/tag/v0.1.0-preview.5).
The Windows x86 ZIP and its SHA-256 checksum are on the release page.
Preview 5 matches the December 1 Workshop update. If you host
[Preview 4](https://github.com/panectrl/firestorm-server/releases/tag/v0.1.0-preview.4),
stop your server and run `Firestorm-Host.ps1 Update` from the Preview 5 folder
with the updated Workshop VPK.

## For players

Subscribe to [⚡ FIRESTORM ⚡ on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3806545472)
and join a Firestorm-enabled server using the standard Reactive Drop client.

The creator-hosted server is not online 24/7. Community hosts can run their own
sessions using the Windows hosting preview.

## For hosts

Use PowerShell 7.4 or later and a separate stock Windows x86 Reactive Drop
dedicated server. The required Steam build and Workshop VPK checksum are listed
in the release notes. The ZIP includes `server.dll`, the setup and rollback
launcher, example settings, a changelog, and the optional Service Record relay.

Reactive Drop's [official dedicated-server instructions](https://developer.reactivedrop.com/faq.html#i-would-like-to-run-a-dedicated-server-for-alien-swarm-reactive-drop-and-dont-know-where-to-start)
explain how to install the base server through SteamCMD.

Stop the dedicated server and run these commands from the extracted ZIP. Replace
the example paths with your server folder and the matching Workshop VPK.

```powershell
.\Firestorm-Host.ps1 Setup -ServerRoot D:\ReactiveDropServer -WorkshopVpk D:\Workshop\addon.vpk
.\Firestorm-Host.ps1 Check -ServerRoot D:\ReactiveDropServer
.\Firestorm-Host.ps1 Start -ServerRoot D:\ReactiveDropServer
```

Wait for **Game ready** before joining. The default settings are for LAN play.
The README inside the ZIP covers public and password-protected servers, getting
the stock server through SteamCMD, enabling Service Record, and rolling back.

Linux hosts can try the Windows package through Wine. A rented panel needs to
allow a custom DLL, writable server files, and the package’s startup command.
Live testing on Wine and rented panels is pending.

---
## Updates and support

Release notes will identify the package version, supported content and validation
performed. Steam updates can replace a modified server DLL. Stop the server and
follow the release's reapplication instructions after updating the base server.

For a hosting problem, open an issue with the package version, stock game build
and a description of the failure. Keep passwords and personal server settings out
of public reports.

Firestorm is a free, non-commercial community mod. Alien Swarm and Source are
Valve projects. Alien Swarm: Reactive Drop is developed by Reactive Drop Team.
Applicable upstream notices and asset credits accompany the hosting package.
