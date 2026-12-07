# Anti-Cheat Architecture & x86 Memory Patching

This document details the reverse-engineering methodology, dynamic code caves, server-side crash mitigations, and cryptographic anti-cheat verification systems engineered into **BitPatch** for *I.G.I.-2: Covert Strike*.

> [!IMPORTANT]
> **Security Disclosure Policy:** To maintain the integrity of public multiplayer servers, specific Relative Virtual Addresses (RVAs), opcode signatures, cryptographic salts, and hardware fingerprinting algorithms are intentionally abstracted in this public documentation.

---

## 1. Client-Side Anti-Cheat & Memory Integrity

Early 2000s game engines trust the client implicitly, storing critical state variables—such as weapon recoil, thermal vision flags, ammunition counters, and geometry clipping—in predictable, unencrypted memory regions. BitPatch enforces a multi-layered **Defense-in-Depth** architecture to secure public matches:

### A. The Sentinel Watchdog & Dynamic Code Caves
At startup, BitPatch allocates isolated executable memory blocks (`VirtualAlloc`) and injects custom x86 assembly trampolines (`0xE9` relative jumps) into the core rendering and physics loops.
* **26+ Monitored Engine Vectors:** The Sentinel continuously audits instruction bytes governing smoke grenade culling, thermal goggles, weapon spread, movement velocity, and known trainer injection offsets (including legacy *DEViANCE* and *Cheat Engine* memory signatures).
* **Self-Healing & Tripwire Threads:** A secondary asynchronous integrity thread continuously hashes the Sentinel's own allocated memory cave against a golden reference snapshot. If an attacker attempts to NOP or unhook the watchdog in RAM, the tripwire triggers an immediate fatal exception.

### B. Anti-Debug & Process Enumeration Shield
A background client thread actively monitors the local operating environment:
* Detects user-mode and kernel-mode debuggers via Windows API telemetry (`IsDebuggerPresent`, `CheckRemoteDebuggerPresent`).
* Scans active window handles using dynamic, XOR-obfuscated string matching to detect memory scanners and hex editors. All decrypted inspection strings are immediately zeroed out in RAM (`SecureZeroMemory` using `volatile` pointers) after each micro-scan to defeat memory dumping.

### C. Cryptographic Challenge-Response Handshakes
Server verification does not rely on client-side assertions alone. Dedicated servers running BitPatch enforce continuous **Cryptographic Challenge-Response** audits:
1. **Fast-Fail Gate:** Upon detecting a client connection packet (`LPRC`), the server issues a hardware-generated random cryptographic nonce (`CryptGenRandom`) with a high-packet-loss compensator. Clients that fail to authenticate within the initial handshake window are silently dropped before spawning.
2. **Rolling Mid-Game Audits:** Throughout an active match, the server dispatches randomized nonce challenges. The client must compute a salted **SHA-256** digest incorporating live byte readings straight from its own executable memory segments and return the hash within strict latency bounds.
3. **Version & HWID Enforcement:** Outdated clients receive an in-game broadcast notification instructing them to update before disconnection, while banned hardware profiles are rejected via multi-metric hardware fingerprinting.

---

## 2. Dedicated Server Stability & Crash Mitigations

For over two decades, public *I.G.I.-2* dedicated servers suffered from chronic instability caused by unvalidated pointers, floating-point unit (FPU) exceptions, and remote exploit scripts. BitPatch deploys **over 20 dynamic assembly code caves** into the dedicated server process to sanitize execution at runtime:

| Patch Category | Vulnerability / Engine Bug | BitPatch Mitigation |
| :--- | :--- | :--- |
| **`gshboom` & Buffer Overflows** | Malformed UDP packets exceeding fixed buffer allocations instantly terminate the host process (Luigi Auriemma exploit vectors). | Patches conditional jump bounds (`0x77` unsigned comparison) and enforces strict packet length truncation. |
| **Uninitialized Heap Pointers** | Engine attempts to dereference unallocated MSVC debug heap memory (`0xCDCDCDCD`) when despawning entities or mines. | Intercepts register dereferences inside a dynamic code cave, validating pointers against `0xCDCDCDCD` and `NULL` prior to execution. |
| **FPU Stack Cascades** | Invalid player coordinate states (Y/Z axis NaN values) corrupt the x87 floating-point stack (`fld` / `fmul` crashes). | Validates entity pointers before FPU load instructions; safely pushes `+0.0` (`fldz` / `0xD9 0xEE`) onto the FPU stack if null. |
| **Animation & Object Desyncs** | Null pointer exceptions triggered during simultaneous death animations, door interactions, proximity mine triggers, and objective completions. | Deploys register-safe assembly trampolines across death sync, door state, and objective handlers to safely bypass null entities. |
| **Fake Player & Ghost Slots** | Malicious scripts spoofing connection handshakes to lock server slots with phantom entities. | Implements double-exit branching caves (`CreateFlagSafeCave`) to validate entity state flags and purge ghost structures. |

---

## 3. Virtual Memory Scanning & QoL Fixes

To maintain compatibility across both original retail CD binaries and modern GOG releases without hardcoding fragile offsets for minor assets, BitPatch utilizes a safe **Virtual Memory Region Scanner** (`VirtualQuery`):
* Iterates strictly across committed, readable memory pages (`MEM_COMMIT`), automatically skipping guard pages (`PAGE_GUARD`) to prevent access violations.
* Dynamically patches legacy asset references in RAM (such as restoring broken quick-radio voice command categories `radio/TAUNT` and `radio/REPLY` and fixing exit splash screen hangs on Windows 10/11).

---

## Related Technical Documentation
- **OpenSpy Routing Architecture:** [OpenSpy Integration](OpenSpy-Architecture)
- **Dedicated Server Setup:** [Dedicated Server Setup](Dedicated-Server-Setup)
- **Server Console & RCON Reference:** [Server Commands & RCON](Server-Commands-&-RCON)
- **Latest Release & Downloads:** [GitHub Releases](https://github.com/Zaidi-45/BitPatch/releases/latest)