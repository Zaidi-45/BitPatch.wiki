# IGI-2 Server Setup & Configuration Guide

Complete technical guide for configuring and hosting Dedicated and Non-Dedicated servers for *I.G.I.-2: Covert Strike* on the **OpenSpy** master network using **BitPatch**[cite: 23].

> [!IMPORTANT]
> **Port Forwarding Required:** Before starting any server, you must open UDP ports `26001` through `26015` on your network so external players can connect[cite: 21]. Follow the [Server Port Forwarding Guide](https://reviveigi2.com/server-help) for step-by-step router instructions.

---

## 1. Hosting a Dedicated Server (Recommended)

Dedicated servers provide a standalone, persistent host environment that runs independently of player clients and broadcasts natively to OpenSpy[cite: 23].

1. **Verify Inbound Ports:** Ensure UDP port `26001` is forwarded in your router settings. Refer to the [Server Port Forwarding Guide](https://reviveigi2.com/server-help) if needed.
2. **Install BitPatch:** Ensure [BitPatch](https://github.com/Zaidi-45/BitPatch/releases/latest) is installed in your game directory to protect against memory overflow crashes, Luigi Auriemma exploit packets, and desync bugs[cite: 23].
3. **Download Dedicated Server Files:** Download the official Innerloop server distribution preserved on Nexus Mods:
   * [Download IGI-2 Dedicated Server via Nexus Mods](https://www.nexusmods.com/igi2covertstrike/mods/2?tab=files&file_id=20)
4. **Extract Files:** Extract the archive and copy the batch files directly into the same root folder containing `igi2.exe`.
5. **Run the Server:** Double-click the dedicated server batch file. A black command prompt console will launch, confirming that the server process is running.
6. **Verify Server Uplink:** Confirm your server is visible on the [Bitmasters Live Monitor](https://reviveigi2.com/) or verify your listing on [OpenSpy Server List](https://www.openspy.net/server-list/projectigi2r)[cite: 15, 23]. Players can connect in-game via `Multiplayer > Internet` or Direct IP[cite: 23].

---

## 2. Hosting a Non-Dedicated (In-Game) Server

If you want to host a temporary session directly from your active game client:

1. **Open Ports:** Make sure required UDP ports are forwarded.
2. **Launch Game:** Run `igi2.exe` to reach the main menu.
3. **Start Server:** In the multiplayer menu, select **Start Server**.
4. **Configure Settings:** Choose your map, adjust maximum player slots, customize match rules, and start the match.
5. **Invite Operatives:** Share your public IP with players so they can connect through the in-game browser, LAN section, or Direct IP.

---

## 3. Alternative Shortcut Method (Archival)

> [!WARNING]
> **BitPatch Compatibility Notice:** The legacy shortcut argument method is **not supported by BitPatch**. Use the official Innerloop Nexus Mods batch files above for OpenSpy compatibility and anti-crash stability.

<details>
<summary>View Legacy Shortcut Method Details</summary>

1. Locate `IGI2.exe`, right-click on it, and click **Create Shortcut**.
2. Right-click the newly created shortcut and select **Properties**.
3. In the **Target** field, add a space after the closing quote and append:
   ```text
   "window quiet serverdedicated port 26001 level03"
   ```
4. Click **Apply**, then **OK**, and launch the shortcut.

</details>

---

## 4. Configuring `networkconfig.cfg`

The `networkconfig.cfg` file allows you to customize server naming, remote administration (RCON), ports, gameplay rules, economy values, and tickrate smoothness.

### Configuration Instructions
1. Navigate to your primary IGI 2 game folder and locate `networkconfig.cfg`.
2. Open the file using Notepad or any standard text editor.
3. Adjust your variables using the reference template below.
4. Save the file (`Ctrl + S`) and restart your dedicated server batch file for changes to take effect.

> [!TIP]
> **Backup Reminder:** Always create a backup copy of `networkconfig.cfg` prior to editing. If syntax errors cause your server to crash on boot, delete the broken configuration file and the engine will automatically generate a fresh, default file on the next launch.

### Complete Parameter Reference

```c
// IGI2 NETWORK CONFIG FILE
// Comments start with "//" and are ignored by the game.

lo svname("DON CLAN Server");       // The name of your server.
lo svpassword("");                  // Server password. Leave empty ("") for public access.
lo rconpass("NOPASS");              // Remote control password. Change this for security!
lo svport 26001;                    // The port used by your server.
lo clport 26015;                    // The port used by the client.
lo maxplayers 16;                   // Maximum number of players allowed (Max 32).
lo specmode 1;                      // Enable spectators (1 = enabled, 0 = disabled).
lo teamdamage 0;                    // Allow team damage (1 = enabled, 0 = disabled).
lo autobalance 0;                   // Automatically balance teams (1 = enabled, 0 = disabled).
lo warmup 0;                        // Warm-up period before match starts (in seconds).
lo public 1;                        // Make server public on OpenSpy (1 = public, 0 = private).
lo activatemap 1;                   // The default map ID to load on boot.

// Economy Settings:
lo moneystart 1000;                 // Initial money for players upon joining.
lo moneycap 15000;                  // Maximum money a player can hold.
lo moneykill 800;                   // Money earned for an enemy kill.
lo moneyteamkill -4000;             // Financial penalty for a team kill.
lo moneyplayerobjwin 1000;          // Money for the player who completes the objective.
lo moneyteamobjwin 2250;            // Money given to the winning team.
lo moneyteamobjlost 1250;           // Consolation money for the losing team.

// Map & Game Rules:
lo maprounds 0;                     // Number of rounds before map change (0 = infinite).
lo maptime 0;                       // Time limit per map in minutes (0 = infinite).
lo mapteamscore 3;                  // Team score required to win map (0 = infinite).
lo objtime 15;                      // Total time to complete objectives (minutes).
lo bombtime 90;                     // C4 Bomb detonation timer (seconds).
lo allowsniperrifles 1;             // Allow sniper rifles (1 = enabled, 0 = disabled).

// Spawn Settings:
lo spawncost 1000;                  // Cost for manual respawning.
lo spawntimer 20;                   // Time before automatic respawn.
lo spawnsafetimer 10;               // God-mode safety timer after spawning.

// Network & Optimization:
lo smooth 50;                       // Smoothness of player movement.
lo bandwidth 1000;                  // Server bandwidth allocation.
lo choke 4000;                      // Choke allow per connection.
lo pingmax 400;                     // Maximum ping before auto-kick.
lo plossmax 150;                    // Maximum packet loss before auto-kick.
lo idlemax 3000;                    // Maximum AFK time before kick (seconds).
```

---

## Community Resources & Tools
* **Web Guide:** [IGI2 Server Setup Guide](https://reviveigi2.com/server-setup)
* **Router Configuration:** [UDP Port Forwarding Tutorial](https://reviveigi2.com/server-help)[cite: 21]
* **Server Administration Tools:** [Download Server Commander & Mautorun](https://reviveigi2.com/server-tools)[cite: 32]
* **Custom Maps:** [Download Community Maps](https://reviveigi2.com/igi2-maps)[cite: 22]