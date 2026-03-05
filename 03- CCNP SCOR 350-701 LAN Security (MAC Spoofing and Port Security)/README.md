
### Core Concepts and Key Insights

- **MAC Address Table and Switch Behavior**:
  - Switches maintain a MAC address table mapping MAC addresses to switch ports.
  - Normally, a MAC address appears in the table associated with a single port.
  - If a MAC address appears on multiple ports, it causes confusion and potential security issues.
  - Attackers (referred to as "hackers" in the video) can send fake MAC addresses to overflow the MAC address table, a tactic known as a **MAC Address Table Overflow Attack**.

- **MAC Address Table Overflow Attack**:
  - An attacker floods the switch with thousands of fake MAC addresses per second (e.g., 2000-23000 MACs/sec).
  - Once the MAC address table is full, the switch behaves like a hub, broadcasting all traffic to all ports.
  - This allows the attacker to "sniff" or capture network traffic, compromising confidentiality.

- **Effective Protection Mechanism: Port Security**:
  - Port Security limits the number of MAC addresses learned on a port.
  - It can be configured to only allow specific MAC addresses or restrict the maximum number of MAC addresses.
  - Various **Port Security violation modes** include:
    - **Protect**: Drops unauthorized traffic without notifying.
    - **Restrict**: Drops unauthorized traffic, generates a security log, and increments violation counters.
    - **Shutdown**: Puts the port into an **error-disable** state, effectively blocking any traffic; admin intervention required to recover.
  - Administrators can configure automatic recovery timers to recover ports from error-disable state after a set interval.

- **Configuration Best Practices**:
  - Disable the port (`shutdown`) before applying Port Security configuration to avoid unintended learning of unauthorized MAC addresses.
  - Set the port mode explicitly to **access** (not trunk or dynamic) to ensure Port Security works correctly.
  - Use **sticky MAC addresses** to dynamically learn and save MAC addresses to the configuration, avoiding manual input.
  - For large environments, manually configuring MAC addresses is impractical; sticky learning is recommended.
  - The maximum number of MAC addresses per port should be set according to network needs (often one for user ports).

- **Behavior of Port Security with IP Phones**:
  - IP phones use two MAC addresses: one for the phone and one for the connected PC.
  - Port Security supports multiple MACs per port in such cases.

- **Limitations of Port Security**:
  - Port Security protects the **data plane** but may not protect the **control plane** against certain types of attacks.
  - Control plane traffic (e.g., CDP, spanning tree BPDUs) may bypass Port Security restrictions.
  
- **Additional Features and Commands Discussed**:
  - Viewing MAC address table (`show mac address-table`).
  - Viewing Port Security status and counters (`show port-security`).
  - Error-disable recovery timer configuration (`errdisable recovery interval <seconds>`).
  - Managing error-disable state manually (`shutdown`/`no shutdown` interface commands).
  - Spanning Tree Protocol considerations: enable **portfast** on access ports to reduce STP convergence delays.
  - Setting duplex mode manually on router-facing ports to avoid duplex mismatch issues.

---

### Timeline of Events / Configuration Steps

| Step | Description                                                                                  |
|-------|----------------------------------------------------------------------------------------------|
| 1     | Attacker floods switch with fake MAC addresses causing MAC address table overflow          |
| 2     | Switch fails open, behaves like a hub, broadcasting all traffic                             |
| 3     | Admin enables Port Security feature on switch ports                                        |
| 4     | Port Security configured with violation mode (Protect, Restrict, Shutdown)                 |
| 5     | Port Security limits MAC addresses learned per port and restricts unauthorized MACs        |
| 6     | Port placed into error-disable state upon violation (if shutdown mode used)                |
| 7     | Admin recovers port manually or configures automatic recovery timer                        |
| 8     | Sticky MAC address learning applied for easier MAC management                              |
| 9     | Port mode set to access, portfast enabled for faster STP convergence                       |
| 10    | Monitoring commands used to verify MAC addresses and Port Security status                  |

---

### Port Security Configuration Example Overview

| Command/Feature                   | Purpose                                                                                      |
|---------------------------------|----------------------------------------------------------------------------------------------|
| `switchport mode access`         | Set port to access mode (required for Port Security)                                         |
| `switchport port-security`       | Enable Port Security on the interface                                                       |
| `switchport port-security maximum <number>` | Limit maximum MAC addresses allowed on port                                          |
| `switchport port-security mac-address sticky` | Enable sticky MAC addresses learning dynamically and save to config                |
| `switchport port-security violation {protect|restrict|shutdown}` | Define violation mode behavior                        |
| `errdisable recovery cause psecure-violation` | Enable automatic recovery from error-disable state after a timeout                 |
| `errdisable recovery interval <seconds>`       | Set recovery interval time                                                              |
| `shutdown` / `no shutdown`       | Disable / enable interface (used for configuration and recovery)                            |
| `spanning-tree portfast`         | Enable portfast to speed up port forwarding state transition                                |
| `show mac address-table`         | Display learned MAC addresses on the switch                                                |
| `show port-security`             | Display Port Security status and violation counters                                        |

---

### Practical Scenario Summary

- The video demonstrates a lab setup with:
  - Multiple PCs connected to a switch.
  - An attacker machine running Kali Linux with MAC flooding tools (e.g., macof).
  - The attacker floods the switch with fake MAC addresses, causing a MAC table overflow.
  - This allows capturing traffic not intended for the attacker.
  - Port Security is applied to mitigate this, configured with different violation modes.
  - The video shows how Port Security restricts access and reacts to MAC violations.
  - Troubleshooting commands confirm MAC addresses learned and violations.
  - The importance of port shutdown before configuration and proper port mode is emphasized.
  - Automatic recovery from shutdown state is configured for convenience.
  - The scenario also covers handling IP phones with multiple MAC addresses on a port.
  - Finally, the video discusses configuring limits on the number of MAC addresses allowed from another switch, preventing excessive MAC flooding through inter-switch links.

---

### Conclusions and Recommendations

- **MAC address table overflow attacks pose a serious threat to network confidentiality** by turning switches into hubs.
- **Port Security is an essential feature to protect against MAC flooding attacks**, limiting MAC addresses and restricting unauthorized devices.
- Use **sticky MAC addresses** for easier management in large networks.
- Always configure ports explicitly as **access ports** and disable them during configuration to avoid unintended MAC learning.
- Select appropriate violation modes based on the network’s tolerance for risk and administrative overhead.
- Enable **error-disable recovery timers** to automate port recovery after violations.
- Be aware of Port Security limitations regarding control plane traffic.
- Apply Port Security best practices consistently on all user-facing ports to ensure network integrity.
- For multi-device ports (e.g., IP phones), configure maximum MAC addresses accordingly.
- Use monitoring commands regularly to audit Port Security status and MAC address tables.

