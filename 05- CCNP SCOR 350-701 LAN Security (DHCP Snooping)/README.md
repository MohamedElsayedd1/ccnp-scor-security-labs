
### Core Topics Covered

- **Overview of LAN Security Attacks**
  - Review of common LAN attacks including **CDP poisoning**, **MAC address table overflow**, **VLAN hopping**, and **DHCP spoofing**.
  - Brief mention of mitigation techniques for each type.

- **DHCP Spoofing Attack Explained**
  - The attacker introduces a rogue DHCP server in the LAN, distributing IP addresses conflicting with the legitimate DHCP server.
  - Scenario setup:
    - Two switches connected via a trunk link.
    - A legitimate DHCP server (L-Server) distributing IPs in one range (e.g., 10.x.x.x).
    - A rogue DHCP server (Rogue-Server) distributing IPs in a conflicting range (e.g., 192.168.x.x).
  - Clients tend to accept the first DHCP offer received, often from the rogue server if it is closer or faster, causing IP conflicts and gateway misconfigurations.
  - The rogue server can also manipulate the default gateway, forcing clients to route traffic through it, enabling **Man-in-the-Middle (MITM)** attacks.

- **DHCP Starvation Attack**
  - Before spoofing, the attacker performs a DHCP starvation attack by rapidly sending DHCP requests to exhaust the IP pool of the legitimate DHCP server.
  - This forces clients to rely on the rogue DHCP server for IP addresses.

- **Network Topology and IP Addressing**
  - Legitimate DHCP server configured to assign IPs in 10.x.x.x network.
  - Rogue DHCP server assigns IPs in 192.168.x.x.
  - Router IP usually set as the default gateway (e.g., 10.x.x.1).
  - Rogue DHCP server may assign a fake gateway (e.g., 192.168.x.20).

---

### Mitigation Techniques

- **DHCP Snooping Feature on Switches**
  - Enables the switch to inspect and filter DHCP traffic, preventing rogue DHCP servers from distributing IPs.
  - Must be enabled **per VLAN or per interface**, not globally across all VLANs to avoid high CPU load and switch instability.
  - Configuration involves:
    - Enabling DHCP snooping globally.
    - Defining trusted ports (e.g., uplinks to legitimate DHCP servers).
    - Dropping DHCP packets from untrusted ports.
  - Careful configuration prevents legitimate DHCP traffic blocking while filtering rogue DHCP servers.

- **Rate Limiting DHCP Requests**
  - Configuring `ip dhcp snooping limit rate` to limit the number of DHCP requests per port.
  - Prevents DHCP starvation by blocking excessive DHCP requests from a single port.
  - If the limit is exceeded, the port enters an error-disable state.
  - Automatic recovery can be configured with commands like `errdisable recovery interval 30` to re-enable the port after a set time.

- **Static IP Helper Configuration on Routers**
  - When DHCP clients and servers are on different VLANs or subnets, routers must relay DHCP requests using `ip helper-address` to forward DHCP requests correctly.
  - This ensures DHCP broadcasts are correctly unicast to the DHCP server.

- **Preventing GIADDR Spoofing**
  - DHCP snooping inserts the **Gateway IP Address (GIADDR)** in DHCP packets to identify the relay agent.
  - Rogue DHCP servers may attempt to spoof or misuse GIADDR.
  - Two solutions:
    - Disable DHCP information option on switches to avoid adding GIADDR.
    - Configure routers to trust or reject packets based on GIADDR values, avoiding malicious acceptance.

- **Storing DHCP Snooping Database Securely**
  - DHCP snooping maintains a database of bindings (MAC, IP, VLAN, lease time).
  - Essential to save this database securely (e.g., flash memory or TFTP server).
  - This database supports other security features and forensic analysis.

---

### Demonstration and Tools

- Testing performed using:
  - Cisco switches (enabling DHCP snooping, rate limiting, trusted ports).
  - Kali Linux machine running **Ettercap** for launching DHCP spoofing and starvation attacks.
- Real-time observation of IP assignments and confirmation through switch commands.
- Monitoring of switch CPU load during attacks, emphasizing the importance of cautious DHCP snooping deployment.

---

### Key Commands and Concepts

| Command/Feature                  | Purpose                                              |
|---------------------------------|------------------------------------------------------|
| `ip dhcp snooping`              | Enable DHCP snooping on switch                        |
| `ip dhcp snooping vlan <id>`   | Enable DHCP snooping per VLAN                          |
| `ip dhcp snooping trust`       | Mark port as trusted for DHCP messages                |
| `ip dhcp snooping limit rate`  | Limit DHCP requests per port to prevent starvation    |
| `errdisable recovery interval` | Automatically re-enable ports after error-disable     |
| `ip helper-address <IP>`       | Router command to forward DHCP requests to DHCP server|
| `show ip dhcp snooping binding`| Display DHCP snooping database entries                 |
| `no ip dhcp snooping information option` | Disable GIADDR insertion by switch            |

---

### Important Insights

- **DHCP snooping is a critical layer 2 defense mechanism against DHCP-based attacks such as spoofing and starvation.**
- **Improper or global enabling of DHCP snooping can cause significant network degradation due to high resource consumption.**
- **Rate limiting DHCP requests per port is essential to prevent exhaustion of DHCP pools.**
- **Secure storage of DHCP snooping database is vital for network security operations and mitigation of advanced attacks.**
- **Understanding DHCP relay (IP helper) behavior is crucial in multi-VLAN environments to ensure proper DHCP functionality.**

---
s.