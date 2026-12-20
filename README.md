# ⚡ FIRESTORM ⚡

Windows dedicated-server downloads and setup instructions for Firestorm in
**Alien Swarm: Reactive Drop**.

Firestorm changes Marine movement, weapons, equipment recharge, squad recovery,
enemy encounters and mission pacing. Gameplay systems run on the server.

## Find a matching release

**Players** can [subscribe on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3806545472)
and join a compatible server using the standard Reactive Drop client.
The creator-hosted server runs intermittently.

**Hosts** can [browse Windows server downloads](https://github.com/panectrl/firestorm-server/releases).
Choose the Windows x86 ZIP and its checksum under Assets. Use the release notes to
match the dedicated server build and the Workshop addon. The automatic GitHub
source archives contain this documentation only.

> Steam updates the same Workshop item in place. The public V171 host requires
> the older V171 addon. If no release matches the file your players have,
> wait for a matching server package before updating.

## Check before installing

Locate `steamapps\workshop\content\563560\3806545472\addon.vpk` in the Steam
library containing your subscription. Compare the following result with the
**addon** SHA-256 in the release notes. The checksum alongside the ZIP verifies
the **server download** separately.

```powershell
$vpk = 'D:\SteamLibrary\steamapps\workshop\content\563560\3806545472\addon.vpk'
(Get-FileHash -Algorithm SHA256 -LiteralPath $vpk).Hash.ToLowerInvariant()
```

## For hosts

Use PowerShell 7.4 or later and a separate stock Windows x86 Reactive Drop
dedicated server. The required Steam build and Workshop VPK checksum are listed
in the release notes. The ZIP includes `server.dll`, the setup and rollback
launcher, example settings, a changelog, and the optional Service Record relay.

Reactive Drop's [official dedicated-server instructions](https://developer.reactivedrop.com/faq.html#i-would-like-to-run-a-dedicated-server-for-alien-swarm-reactive-drop-and-dont-know-where-to-start)
explain how to install the base server through SteamCMD.

Stop the dedicated server. From the extracted Command Deck host folder, use
**Setup** for a fresh stock server or **Update** for an existing managed server.
Set `$vpk` to the verified path above and change `$root` to your server folder.

```powershell
$root = 'D:\ReactiveDropServer'
.\Firestorm-Host.ps1 Setup -ServerRoot $root -WorkshopVpk $vpk
.\Firestorm-Host.ps1 Check -ServerRoot $root -Json
```

Confirm that the intended release is installed. Then run
`.\Firestorm-Host.ps1 Start -ServerRoot $root`.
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

