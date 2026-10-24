# IGI-2 Port Forwarding & Networking Guide

A technical reference for configuring NAT routing, router port forwarding, and Windows Defender Firewall rules for hosting *I.G.I.-2: Covert Strike* dedicated and listen servers.

---

## 1. Network Architecture Overview

*I.G.I.-2: Covert Strike* uses the **User Datagram Protocol (UDP)** for all real-time multiplayer traffic, server heartbeats, and master server queries. Because UDP is stateless and connectionless, standard router Network Address Translation (NAT) firewalls will drop incoming packets from external players unless explicit virtual server or port forwarding rules route that traffic to your host machine's internal IPv4 address.

---

## 2. Port Allocation Table

Configure your router and local firewall to allow inbound traffic across these UDP ports:

| Port Number | Protocol | Direction | Purpose | Configuration Variable |
| :--- | :---: | :---: | :--- | :--- |
| **26001** | UDP | Inbound | Primary game listen port | `lo svport 26001;` |
| **26015** | UDP | Inbound / Outbound | Client heartbeat & query port | `lo clport 26015;` |
| **26000 – 26015** | UDP | Inbound | Dynamic match query range | Extended NAT rule |

> [!IMPORTANT]
> TCP ports do **not** need to be forwarded. IGI 2 multiplayer relies strictly on UDP sockets.

---

## 3. Identifying Your Network Addresses

Before modifying router settings, identify your device's internal IP and default gateway:

1. Press `Win + R`, type `cmd`, and hit **Enter**.
2. Run the following command:
   ```cmd
   ipconfig
   ```
3. Locate your active network adapter (Ethernet or Wi-Fi) and record:
   * **IPv4 Address:** Your local machine IP (typically `192.168.1.X` or `192.168.0.X`).
   * **Default Gateway:** Your router's web admin address (typically `192.168.1.1` or `192.168.0.1`).

---

## 4. Router Port Forwarding Setup

1. Open your web browser and navigate to your **Default Gateway** address.
2. Sign in using your router administrative credentials.
3. Locate the **Port Forwarding**, **Virtual Server**, or **NAT / Gaming** tab (commonly found under *Advanced Settings*, *WAN*, or *Security*).
4. Add a new port forwarding rule with the following parameters:
   * **Rule / Service Name:** `IGI2_Server`
   * **Protocol:** `UDP`
   * **External / WAN Port Range:** `26001 - 26015`
   * **Internal / LAN Port Range:** `26001 - 26015`
   * **Internal IP Address:** Enter your machine's **IPv4 Address** identified in Step 3.
   * **Status:** Enabled / Active
5. Save and apply the configuration.

---

## 5. Windows Defender Firewall Configuration

Windows Firewall frequently blocks unsolicited inbound UDP traffic even if the router is correctly configured.

### Adding an Inbound Port Rule:
1. Open the Start menu, search for **Windows Defender Firewall with Advanced Security**, and press Enter.
2. In the left sidebar, click **Inbound Rules**.
3. In the right panel, click **New Rule...**
4. Select **Port** and click **Next**.
5. Select **UDP**, choose **Specific local ports**, and enter:
   ```text
   26001-26015
   ```
6. Click **Next**, choose **Allow the connection**, and click **Next**.
7. Keep **Domain**, **Private**, and **Public** checked, then click **Next**.
8. Name the rule `IGI 2 Server Ports (UDP 26001-26015)` and click **Finish**.

---

## 6. Verification & Connectivity Testing

To confirm your ports are open to the public internet:

1. Start your dedicated server `.bat` or launch an in-game server so the game process is actively listening on port `26001`.
2. Visit an online port-checking tool such as [PortCheckTool](https://www.portchecktool.com/) or [CanYouSeeMe](https://canyouseeme.org/).
3. Query port `26001`.

> [!NOTE]
> Online port checkers test via TCP by default, while IGI 2 uses UDP. A port will report as **Closed** or **Stealth** if your IGI 2 server executable is not actively running during the check. The most reliable verification is checking whether your host appears on the [Openspy Server List](https://www.openspy.org/server-list/projectigi2r).

---

## 7. Troubleshooting Common Network Issues

* **Carrier-Grade NAT (CGNAT):** If your WAN IP displayed inside your router status page does not match your public IP on Google, your ISP utilizes CGNAT. Under CGNAT, standard port forwarding will not work without requesting a static public IP from your ISP or using an encrypted tunneling service.
* **IP Address Drift (DHCP):** If your machine's local IPv4 changes after a reboot, your forwarding rule will point to a stale address. Assign a **Static IP** or configure a **DHCP Reservation** for your machine inside your router settings.
* **Third-Party Antivirus Suites:** Security software like Norton, Bitdefender, or Kaspersky override Windows Defender rules. Ensure UDP traffic for `igi2.exe` is explicitly whitelisted in your third-party firewall panel.

---

## Related Documentation & Links
* **Step-by-Step Web Tutorial:** [IGI 2 Port Forwarding Guide on reviveigi2.com](https://reviveigi2.com/server-help)
* **Dedicated Server Guide:** [[Dedicated-Server-Setup|Dedicated Server Setup]]
* **Server Administration Tools:** [Download Server Tools](https://reviveigi2.com/server-tools)
* **Live Community Server Tracker:** [reviveigi2.com](https://reviveigi2.com/)