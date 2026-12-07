# IGI-2 Server Setup & Configuration Guide

Complete technical guide for configuring and hosting Dedicated and Non-Dedicated servers for *I.G.I.-2: Covert Strike* on the **OpenSpy** master network using **BitPatch**.

> [!IMPORTANT]
> **Port Forwarding Required:** Before starting any server, you must open UDP ports `26001` through `26015` on your network so external players can connect. Follow the [Port Forwarding & Networking](Port-Forwarding-&-Networking) guide for step-by-step router instructions.

---

## 1. Hosting a Dedicated Server (Recommended)

Dedicated servers provide a standalone, persistent host environment that runs independently of player clients and broadcasts natively to OpenSpy.

1. **Verify Inbound Ports:** Ensure UDP port `26001` is forwarded in your router settings. Refer to the [Port Forwarding & Networking](Port-Forwarding-&-Networking) guide if needed.
2. **Install BitPatch:** Ensure [BitPatch](https://github.com/Zaidi-45/BitPatch/releases/latest) is installed in your game directory to protect against memory overflow crashes, Luigi Auriemma exploit packets, and desync bugs.
3. **Download Dedicated Server Files:** Download the official Innerloop server distribution preserved on Nexus Mods:
  - [Download IGI-2 Dedicated Server via Nexus Mods](https://www.nexusmods.com/igi2covertstrike/mods/2?tab=files&file_id=20)
4. **Extract Files:** Extract the archive and copy the batch files directly into the same root folder containing `igi2.exe`.
5. **Run the Server:** Double-click the dedicated server batch file. A black command prompt console will launch, confirming that the server process is running.
6. **Verify Server Uplink:** Confirm your server is visible on the [OpenSpy Server List](https://www.openspy.net/server-list/projectigi2r). Players can connect in-game via `Multiplayer > Internet` or Direct IP.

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