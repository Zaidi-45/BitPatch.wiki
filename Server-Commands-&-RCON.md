# IGI-2 Server Console Commands & RCON Reference

This document is the complete technical reference for server administration commands, in-game console syntax, and remote CLI management (`console.exe`) for *I.G.I.-2: Covert Strike* dedicated and listen servers.

---

## 1. Remote Administration via `console.exe`

In addition to in-game console administration, the standalone utility **`console.exe`** (located in the main IGI 2 game directory) allows administrators to remotely manage a running server from any local or remote terminal without launching the game client.

### Connection Procedure
1. Open Command Prompt (`cmd`) and navigate to your IGI 2 directory:
   ```cmd
   cd "C:\Program Files (x86)\IGI 2 Covert Strike"
   ```
2. Launch the utility targeted at your server IP and query port (`svport + 1`, typically `26002` if `svport` is `26001`):
   ```cmd
   console <ip> <port>
   ```
   *Example:* `console 127.0.0.1 26002`
3. When prompted by `IGI2>`, enter your remote administrator password (`rconpass`) and press **Enter**.
4. Test access by entering a query command:
   ```text
   lo timeout
   ```
   If the server responds with its current timeout value, authentication is successful.
5. To disconnect, enter `exit` or press `Ctrl + C`.

> [!NOTE]
> The server will automatically disconnect idle console sessions after a period of inactivity. If timed out, re-enter your password to re-authenticate.

---

## 2. Command Syntax & Formatting Rules

The IGI 2 command parser is strict. Formatting errors will result in rejected commands or execution failures:

* **Command Prefixes:**
  * `sv` — **Server Runtime Commands:** Actions affecting the running match (e.g., kicking, banning, map changes).
  * `lo` — **Local & Engine Configuration Variables:** Server settings, rules, network buffers, and economy variables.
* **Parentheses & Spacing:** Do **NOT** put a space between a command and its parentheses:
  * ❌ *Incorrect:* `lo announce ("Server Restarting");`
  * ✔️ *Correct:* `lo announce("Server Restarting");`
* **Quotes & Semicolons:** String parameters must be wrapped in double quotes `""`, and configuration commands must terminate with a semicolon `;`:
  * ✔️ *Correct:* `sv rcon("my_secret_pass");`
  * ✔️ *Correct:* `lo svname("Bitmasters Dedicated");`
* **Numeric Parameters:** Numbers do not require quotes or parentheses:
  * ✔️ *Correct:* `sv kick 3`
  * ✔️ *Correct:* `lo moneystart 3000`

---

## 3. Remote Control & Player Administration

| Command Syntax | Admin Only | Description |
| :--- | :---: | :--- |
| `sv rcon("<password>");` | No | Authenticate as an RCON administrator from an in-game client session. |
| `sv rconpass("<password>");` | Yes | Change the active RCON password dynamically. |
| `sv rconpass` | Yes | Query and display the currently active RCON password. |
| `sv finger` | No | Lists all connected players, slot IDs, IP addresses, uptime, and RCON status (`*`). |
| `sv kick <playerID>` | Yes | Immediately disconnects the target player ID from the server. |
| `sv ban <playerID>` | Yes | Blacklists the player's IP address from rejoining. |
| `sv listban` | No | Prints all currently banned IP addresses with their list index numbers. |
| `sv unban <index>` | Yes | Removes an IP ban using the index number obtained from `sv listban`. |
| `sv votekick <playerID>` | No | Calls a public vote among players to kick a target player. |
| `sv suicide` | No | Forces immediate local player suicide and enters the respawn queue. |

---

## 4. Map Cycle & Rotation Management

| Command Syntax | Admin Only | Description |
| :--- | :---: | :--- |
| `sv listmaps` | No | Lists all maps with their numerical `mapID`. Maps currently active in the rotation are tagged `[ACTIVE]`. |
| `lo activatemap <mapID>` | Yes* | Adds the specified map into the active automatic map cycle. (*Executed on server/console). |
| `lo deactivatemap <mapID>` | Yes* | Removes the specified map from the active rotation cycle. (*Executed on server/console). |
| `sv gotomap <mapID>` | Yes | Immediately forces a map change to the selected `mapID`. |
| `sv gotonext` | Yes | Forces the server to load the next map in the active cycle. |
| `sv restartmap` | Yes | Reloads and resets the currently played map and scores. |
| `sv votemap <mapID>` | No | Initiates a player vote to switch to a specific map. |
| `sv votenext` | No | Initiates a player vote to cycle to the next map in rotation. |
| `sv showvotes` | No | Displays the current tally for active kick or map votes. |

---

## 5. Server Communication & Economy Controls

### In-Game Broadcasts
```c
lo announce("<message>");       // Sends a server-wide broadcast text message to all clients
```

### Dynamic Cash Management
```c
sv addmoney <amount>            // Grants cash to all players. Use negative numbers to deduct (e.g. sv addmoney -1000)
sv accounts                     // Lists financial account balances of all connected players
```

### Static Economy Configuration (`networkconfig.cfg` / Console)
```c
lo moneystart <amount>          // Starting money on map initial spawn (e.g. 1000)
lo moneycap <amount>            // Maximum bank balance a player can hold (e.g. 15000)
lo moneykill <amount>           // Cash reward for eliminating an enemy operative (e.g. 800)
lo moneyteamkill <amount>       // Cash penalty for friendly fire teamkill (Use negative: -4000)
lo moneyplayerobjwin <amount>   // Cash awarded to the specific operative who completes an objective (e.g. 1000)
lo moneyteamobjwin <amount>     // Cash reward distributed to the winning team upon objective completion
lo moneyteamobjlost <amount>    // Consolation reward granted to the defending team upon objective loss
lo moneymissionwin <amount>     // Cash awarded to the winning team upon final mission completion
lo moneymissionlost <amount>    // Cash awarded to the losing team upon mission loss
```

---

## 6. Match Rules & Gameplay Configuration

```c
lo maxplayers <number>          // Maximum total player slots (1-32)
lo maxspec <number>             // Maximum spectator slots allowed
lo specmode <0 | 1 | 2>         // Spectator mode permissions: 0 = Disabled, 1 = Teammates only, 2 = All players
lo forcefirstspec <0 | 1>       // 1 = Disables 3rd person spectator view, locking players to 1st person perspective

lo teamdamage <0 | 1>           // 1 = Friendly fire enabled, 0 = Disabled
lo autobalance <0 | 1>          // 1 = Automatically enforces even team counts, 0 = Free team selection
lo warmup <seconds>             // Pre-match warmup duration in seconds (0 = disabled)
lo public <0 | 1>               // 1 = Broadcasts to OpenSpy master list, 0 = Hidden direct IP match
lo healthpacks <0 | 1>          // 1 = Health packs active across map points, 0 = Disabled

lo spawncost <amount>           // Initial spawn cash required immediately after dying (Defenders pay 70% of this value)
lo spawntimer <seconds>         // Time required for spawn cost to scale down to zero (free spawn)
lo autokick <seconds>           // Inactivity timer before dropping AFK players (Minimum valid non-zero value is 30)

lo bombtime <seconds>           // C4 detonation timer once armed (e.g. 90)
lo bombrepostime <seconds>      // Repositions dropped/unattended C4 back to initial spawn if untouched for X seconds (0 = disabled)

lo maprounds <rounds>           // Ends map after X completed rounds (0 = infinite / time-based only)
lo maptime <minutes>            // Ends map after X elapsed minutes (0 = infinite)
lo mapteamscore <score>         // Ends map when either team reaches X round wins (0 = infinite)
```

---

## 7. Network Performance & Latency Variables

Fine-tune internal socket pipelines, packet loss parameters, and client smoothing:

```c
lo bandwidth <number>           // Bandwidth allocation profile: 0 = Uncapped, 1 = Minimal capacity, 1000 = High capacity
lo choke <kBps>                 // Maximum output rate per connection in kB/s. If exceeded, high-priority movement drops
lo fillpercent <percent>        // Safety multiplier for choke (e.g. choke 14 with fillpercent 60 yields 8.4 kB/s). Set to 100 to disable
lo smooth <1-100>               // Movement interpolation: 100 = Maximum smoothing (visual), 1 = Raw positional accuracy (competitive)
lo timeout <seconds>            // Time before dropping a non-responsive client (Default: 20-30s)
lo pingmax <ms>                 // Maximum allowable latency before auto-kick
lo plossmax <promille>          // Maximum packet loss before disconnect in parts-per-thousand (e.g. 54 = 5.4%)
lo idlemax <ms>                 // Maximum duration between packet streams before declaring connection dead
lo netstats <0 | 1>             // Enables real-time network telemetry graphs and extended ping statistics
```

---

## Related Documentation & Administration Utilities
* **Dedicated Server Guide:** [[Dedicated-Server-Setup|Dedicated Server Setup]]
* **Port Forwarding Setup:** [[Port-Forwarding-&-Networking|Port Forwarding & Networking]]
* **GUI Server Commander:** [Download Server Commander Dashboard](https://reviveigi2.com/server-tools)
* **Live Community Server Tracker:** [reviveigi2.com](https://reviveigi2.com/)