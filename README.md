# Can 'Em All Co-op

Play **Can 'Em All** with **two to four players** using this unofficial mod for the Windows Steam version. One player hosts the factory, and up to three friends join from the main menu.

## [Download Co-op Booter for Windows](https://github.com/Epithetical/CanEmAllCoop/releases/latest/download/CanEmAllCoop-Booter.exe)

1. Install the game through Steam, launch it once and close it.
2. Run **CanEmAllCoop-Booter.exe**. It finds your Steam library and checks the game, MelonLoader and mod. Use **Choose folder** if your Steam library isn’t detected.
3. Click the yellow button and keep the desktop shortcut selected. Use **Can 'Em All Co-op Booter** for multiplayer. Open the game directly through Steam for normal single player.

**Already using the Booter?** Close the game on each PC, open the Booter and choose **Update to v0.5.4**. Host and guests should all update before joining.

**Updating from 0.4.x** — Run the new Booter once to switch to vanilla Steam launches. Older shortcuts can update the mod without upgrading the launcher. The Setup.exe download is an identical compatibility copy of the Booter. You only need one EXE. The `.ceaupdate` file is for the updater.

### Start a shift

Choose **Multiplayer** next to **Settings** in the main menu or pause menu. **F8** opens the same panel. Click the search field or press **Ctrl+F** to filter by part of a Steam name or SteamID. Scroll with the wheel, drag the scrollbar or use Page Up and Page Down. **Clear** shows the full list again.

- **Open to friends** — Start or continue a game, then select **Multiplayer → Open to Steam friends**. Up to three Steam friends can join without a reservation or invitation. The shift stays open across days. A place becomes available again when someone leaves. Choose **Switch to invite only** to stop open joins while keeping the current players connected.
- **Join a friend** — From the main menu, select **Multiplayer → Steam friends → Join shift** beside your host. Available shifts refresh automatically. You can also choose **Join Game** from Steam when available, then confirm in the game.
- **Private shift** — Choose **Host privately** next to the first guest. Use **+ Add friend → Reserve slot** for additional guests. Click **Invite** next to a name to send a Steam invitation.
- **Return to a running shift** — Press **Escape → Quit** to return to the main menu. Choose **Multiplayer → Steam friends → Join shift** next to the host. The host can keep playing. An open shift must have space. In a private shift the host retains a place for a returning friend until cancelled or co-op ends. Use Refresh if Steam is slow to update.
- **Private code** — If the friend list is empty, the host can choose **Copy** next to a reserved name. Each Steam code works for just that player. The guest copies their own code and presses **F8 → P → J** from the main menu. Keep codes private.

For a trusted local network, choose **Manual / LAN**, select the host’s private network address and **Host on LAN**. All three guests can use the same LAN code.

### During a shift

- Only the host operates the elevator. A three-second countdown starts when the host steps on the elevator pad at closing time. Stepping off cancels it. After upgrades, clicking **Next Day** starts a separate three-second countdown before the next shift.
- Everyone can buy upgrades with shared funds. While waiting at the desk, guests can play **F8 → Sort cans**. It ends automatically when the next shift starts and has no effect on money or upgrades.
- Each worker has a separate vacuum. Co-op loads carry over to the next shift during a connected session. **F9** regroups a guest with the host. Press **G** to wave.
- **Escape** opens the guest’s game menu and settings while the host keeps playing. **F8** opens co-op.

### Updates and rollback

Launch **Can 'Em All Co-op Booter** from the desktop. It checks the latest public GitHub release, verifies the mod’s signature and offers an update when available. If everything is current, the shortcut launches Steam. The Booter stays open in the background until the game closes and restores normal Steam play. If it is force-closed or the computer shuts down unexpectedly, open it again after the game closes and complete setup to restore normal launches.

Open **Can 'Em All Co-op Booter** in the Start menu to repair missing files, restore a previous mod version or remove the co-op DLL. Removal keeps MelonLoader, other mods, the launcher and backups. Use **Manage → Play installed version** to play after rolling back.

### What gets installed

- The supported game is Steam build **26762380**, Windows x64. This is an experimental release. Live Steam play may still have connection or sync issues.
- The Booter downloads the [official MelonLoader 0.7.3 Windows x64 archive](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.3) if needed and verifies its SHA-256. The first launch can take a few minutes while the loader prepares the game. The Booter stops if it detects a conflicting loader.
- The Booter keeps MelonLoader’s verified `version.dll` under `UserData\CanEmAllCoop\Booter` between co-op sessions. This means other MelonLoader mods in that game folder also run only through the Booter.
- The mod lives in `Mods\CanEmAllCoop.dll`. Save backups and previous mod versions stay under `UserData\CanEmAllCoop` in the game folder. The launcher and its cache live in `%LOCALAPPDATA%\CanEmAllCoop\Setup`.
- The Windows installer has no Authenticode certificate. Check the EXE’s SHA-256 against the [release notes](https://github.com/Epithetical/CanEmAllCoop/releases/latest) if you want to verify the download. Mod updates use a separate digital signature checked by the launcher.
- Keep a separate backup of any important save. If you hit a problem, save all players’ `MelonLoader\Latest.log` files before restarting and remove personal details before sharing excerpts.

This is a community mod. No game files or Steam libraries are distributed here.
