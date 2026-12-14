# Can 'Em All Co-op

Play **Can 'Em All** with **two to four players** using this unofficial mod for the Windows Steam version. One player hosts the factory, and up to three friends join from the main menu.

## [Download the Windows installer](https://github.com/Epithetical/CanEmAllCoop/releases/latest/download/CanEmAllCoop-Setup.exe)

1. Install the game through Steam and launch it once. Close the game.
2. Run **CanEmAllCoop-Setup.exe**. It finds your Steam library and checks the game version. If necessary, choose the game executable using **Choose folder**.
3. Click the yellow button to install or update. Leave the desktop shortcut selected if you want a quick way to check for patches before playing.

Everyone needs their own copy of the game and the same co-op version. You only need the setup EXE. The `.ceaupdate` file is for the updater.

### Start a shift

Choose **Multiplayer** next to **Settings** in the main menu or pause menu. **F8** opens the same panel. Click the search field or press **Ctrl+F** to filter by part of a Steam name or SteamID. Scroll with the wheel, drag the scrollbar or use Page Up and Page Down. **Clear** shows the full list again.

- **Open to friends** — Start or continue a game, then select **Multiplayer → Open to Steam friends**. Up to three Steam friends can join without a reservation or invitation. The shift stays open across days. A place becomes available again when someone leaves. Choose **Switch to invite only** to stop open joins while keeping the current players connected.
- **Join a friend** — From the main menu, select **Multiplayer → Steam friends → Join shift** beside your host. Available shifts refresh automatically. You can also choose **Join Game** from Steam when available, then confirm in the game.
- **Private shift** — Choose **Host privately** next to the first guest. Use **+ Add friend → Reserve slot** for additional guests. Click **Invite** next to a name to send a Steam invitation.
- **Private code** — If the friend list is empty, the host can choose **Copy** next to a reserved name. Each Steam code works for just that player. The guest copies their own code and presses **F8 → P → J** from the main menu. Keep codes private.

For a trusted local network, choose **Manual / LAN**, select the host’s private network address and **Host on LAN**. All three guests can use the same LAN code.

Only the host uses the elevator or advances the day. Everyone can buy upgrades with shared funds. Each guest gets a separate vacuum inventory and can carry items independently. **F9** brings a guest back to the host. Press **G** to wave.

### Updates and rollback

Launch **Can 'Em All Co-op** from the desktop. It checks the latest public GitHub release, verifies the mod’s signature and offers an update when available. If everything is current, the shortcut launches Steam. Opening the game directly through Steam skips this check.

Open **Can 'Em All Co-op Setup** in the Start menu to repair missing files, restore a previous mod version or remove the co-op DLL. Removal keeps MelonLoader, other mods, the launcher and backups. Use **Manage → Play installed version** to play after rolling back.

### What gets installed

- The supported game is Steam build **26762380**, Windows x64. This is an experimental release. Live Steam play may still have connection or sync issues.
- Setup downloads the [official MelonLoader 0.7.3 Windows x64 archive](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.3) if needed and verifies its SHA-256. The first launch can take a few minutes while the loader prepares the game. Setup stops if it detects a conflicting loader.
- The mod lives in `Mods\CanEmAllCoop.dll`. Save backups and previous mod versions stay under `UserData\CanEmAllCoop` in the game folder. The launcher and its cache live in `%LOCALAPPDATA%\CanEmAllCoop\Setup`.
- The Windows installer has no Authenticode certificate. Check the EXE’s SHA-256 against the [release notes](https://github.com/Epithetical/CanEmAllCoop/releases/latest) if you want to verify the download. Mod updates use a separate digital signature checked by the launcher.
- Keep a separate backup of any important save. If you hit a problem, save all players’ `MelonLoader\Latest.log` files before restarting and remove personal details before sharing excerpts.

This is a community mod. No game files or Steam libraries are distributed here.
