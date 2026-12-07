# OpenSpy Master Server Architecture & Socket Routing

This document outlines the network redirection architecture used by **BitPatch** to restore native in-game server browsing and master server broadcasting for *I.G.I.-2: Covert Strike* following the shutdown of the legacy GameSpy and UDPSoft backend infrastructure.

---

## 1. The Legacy Master Server Problem

When *I.G.I.-2: Covert Strike* was released by Innerloop Studios in 2003, multiplayer matchmaking relied on hardcoded DNS endpoints embedded directly inside the compiled `igi2.exe` and `igi2-dedicated.exe` binaries:
* **Primary Master Server:** `master.gamespy.com`
* **Fallback Query Trackers:** `master.udpsoft.com` and `master2.udpsoft.com`

Following the permanent decommissioning of GameSpy's backend servers in 2014, both client server-list queries and dedicated server heartbeat broadcasts failed to resolve. Additionally, discrepancies in string buffer lengths inside the dedicated server executable caused unhandled memory access violations when attempting to broadcast to defunct endpoints.

---

## 2. Two-Stage DLL Proxy & Chain-Loader Architecture

Rather than modifying GOG executables on disk—which breaks file signatures and causes version fragmentation—BitPatch implements a transparent, in-memory **Two-Stage Chain-Loader** utilizing Windows dynamic link library proxying:

1. **Stage 1 (`wsock32.dll` — Network Interceptor & Cryptographic Loader):**
   Loaded automatically by the Windows PE loader at process initialization. Before initializing the network stack, Stage 1 performs a cryptographic SHA-256 integrity audit of the core engine module (`BitPatch.dll`). If the binary signature is missing or altered, the process terminates immediately prior to engine entry.
2. **Stage 2 (`BitPatch.dll` — Context-Aware Engine Patcher):**
   Once verified and chain-loaded, Stage 2 inspects the host executable's PE headers and process image name (`igi2.exe` vs. dedicated server context) to selectively deploy client-side or server-side memory hooks in real time.

---

## 3. Runtime Endpoint Patching

During initialization, BitPatch temporarily elevates page permissions (`PAGE_EXECUTE_READWRITE`) across the `.rdata` and `.data` segments to reroute legacy matchmaking calls to the **OpenSpy** network (`master.openspy.net`):

| Routing Vector | Legacy Endpoint | BitPatch Target | Function |
| :--- | :--- | :--- | :--- |
| **Client Browser Query** | `master.gamespy.com` | `master.openspy.net` | Populates the in-game `Multiplayer > Internet` table. |
| **Server Heartbeat** | `master.gamespy.com` | `master.openspy.net` | Broadcasts live dedicated server status, map, and player slots. |
| **Tracker Fallbacks** | `master*.udpsoft.com` | `master.openspy.net` | Redirects secondary query fallbacks to OpenSpy resolvers. |
| **Direct IP Failover** | Hardcoded Legacy IP | OpenSpy Core Node | Provides direct IPv4 routing if local DNS resolution lags. |

> [!NOTE]
> By performing exact byte-aligned replacements at the RVA level prior to the engine's WinSock initialization, the native in-game UI operates identically to 2003 without requiring external launchers, VPN tunnels, or manual IP injectors.

---

## 4. WinSock UDP Interception Layer

To support modern NAT traversal, anti-cheat handshakes, and packet sanitization without altering the core game loop, BitPatch hooks the standard Windows Socket API (`ws2_32.dll` / `recvfrom`):

* **Transparent Packet Inspection:** Inbound UDP datagrams are inspected at the socket layer before being passed to the Innerloop engine buffer.
* **Out-of-Band Security Traffic:** Custom control and authentication datagrams are processed asynchronously by the interceptor and masked from the legacy game engine using standard non-blocking socket return codes (`WSAEWOULDBLOCK`), preventing the 2003 parser from choking on modern telemetry headers.
* **Connection Debouncing:** Protects the server state machine against redundant join-packet bursts (`LPRC` floods) common during high-latency client handshakes.

---

## Related Technical Documentation
- **Memory Patching & Anti-Cheat:** [Anti-Cheat & Memory Patching](Memory-Patching)
- **Dedicated Server Setup:** [Dedicated Server Setup](Dedicated-Server-Setup)
- **Port Forwarding & NAT:** [Port Forwarding & Networking](Port-Forwarding-&-Networking)
- **Live Server Monitor:** [OpenSpy Server List](https://www.openspy.net/server-list/projectigi2r)