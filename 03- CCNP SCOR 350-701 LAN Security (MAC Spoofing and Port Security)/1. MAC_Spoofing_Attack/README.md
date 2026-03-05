# MAC Spoofing Attacks & Port Security

A comprehensive demonstration and guide on MAC spoofing attacks and how to defend against them using Cisco port security features.

## 📋 Table of Contents

- [Overview](#overview)
- [Network Topology](#network-topology)
- [MAC Address Table](#mac-address-table)
- [Attack Demonstrations](#attack-demonstrations)
  - [MAC Flooding Attack](#mac-flooding-attack)
- [Port Security Configuration](#port-security-configuration)
  - [Protect Mode](#protect-mode)
  - [Restrict Mode](#restrict-mode)
  - [Shutdown Mode](#shutdown-mode)
- [Implementation Steps](#implementation-steps)
- [Security Best Practices](#security-best-practices)
- [Prerequisites](#prerequisites)
- [References](#references)

## 🔍 Overview

MAC spoofing is a network security threat where an attacker manipulates or forges the MAC (Media Access Control) address of their network interface to:
- Bypass MAC-based access control lists
- Impersonate legitimate devices
- Launch man-in-the-middle attacks
- Overwhelm switch CAM tables (MAC flooding)

This repository demonstrates various MAC spoofing attack vectors and implements defensive measures using **Cisco Port Security** features.

## 🌐 Network Topology

![Network Topology](Topolgy.png)

The lab environment consists of:
- **Cisco Switch** - Core Layer 2 device with port security capabilities
- **Attacker Machine** - Used to demonstrate MAC spoofing and flooding attacks
- **Legitimate Devices** - End hosts that should be protected
- **Gateway/Router** - Network egress point

## 📊 MAC Address Table

![MAC Address Table](MAC_Address_Table.png)

The MAC address table (also known as CAM table) shows how switches learn and store the mapping between MAC addresses and physical ports. Understanding this table is crucial for:
- Normal switch operation
- Identifying attack patterns
- Monitoring port security violations

**Key Points:**
- Switches maintain dynamic MAC address entries
- Default aging time is typically 300 seconds
- CAM tables have finite memory (can be exploited)

## ⚠️ Attack Demonstrations

### MAC Flooding Attack

![MAC Flooding Attack](macof_attack.png)

**Attack Tool:** `macof` (part of dsniff toolkit)

**Attack Description:**

MAC flooding overwhelms a switch's CAM table by sending thousands of frames with random source MAC addresses. When the CAM table is full, the switch may fail open and start broadcasting traffic like a hub, allowing attackers to sniff traffic destined for other devices.

**Attack Command:**
```bash
sudo macof -i eth0 -n 1000
```

**Attack Impact:**
- CAM table exhaustion
- Switch enters fail-open mode
- All traffic broadcast to all ports
- Network performance degradation
- Enables passive traffic sniffing

**Detection Signs:**
- High CPU utilization on switch
- Excessive unknown unicast flooding
- Network performance issues
- CAM table constantly full

## 🛡️ Port Security Configuration

Port security is the primary defense mechanism against MAC-based attacks. It restricts the MAC addresses allowed to send traffic through a specific switch port.

### Protect Mode

![Protect Mode](protect.png)

**Configuration:**
```cisco
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 1
Switch(config-if)# switchport port-security violation protect
Switch(config-if)# switchport port-security mac-address sticky
```

**Behavior:**
- ✅ Drops packets from unauthorized MAC addresses
- ✅ Port remains operational
- ❌ **No logging** of security violations
- ❌ **No SNMP traps** sent
- **Use Case:** When you want silent protection without alerts

**Advantages:**
- Least disruptive option
- No administrative intervention needed
- Suitable for high-traffic environments

**Disadvantages:**
- Security violations go unnoticed
- No audit trail for compliance
- Difficult to troubleshoot

### Restrict Mode

![Restrict Mode](restrict.png)

**Configuration:**
```cisco
Switch(config)# interface fastethernet 0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 1
Switch(config-if)# switchport port-security violation restrict
Switch(config-if)# switchport port-security mac-address sticky
```

**Behavior:**
- ✅ Drops packets from unauthorized MAC addresses
- ✅ Port remains operational
- ✅ **Logs violations** to syslog
- ✅ **Sends SNMP traps**
- ✅ Increments violation counter
- **Use Case:** When you need visibility into attacks without disrupting legitimate traffic

**Verification:**
```cisco
Switch# show port-security interface fastethernet 0/2
```

**Advantages:**
- Provides security event logging
- Enables monitoring and alerting
- Non-disruptive to authorized users
- Good for compliance requirements

**Disadvantages:**
- Port remains active during attack
- Attacker can continue attempting violations
- May generate excessive logs during sustained attacks

### Shutdown Mode

![Shutdown Mode](shutdown.png)

**Configuration:**
```cisco
Switch(config)# interface fastethernet 0/3
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 1
Switch(config-if)# switchport port-security violation shutdown
Switch(config-if)# switchport port-security mac-address sticky
```

**Behavior:**
- ✅ **Disables the port immediately** (err-disabled state)
- ✅ Logs violation to syslog
- ✅ Sends SNMP traps
- ✅ Increments violation counter
- ⚠️ **Requires manual intervention** to re-enable
- **Use Case:** Maximum security for critical infrastructure (default mode)

**Port Recovery:**

**Manual Recovery:**
```cisco
Switch(config)# interface fastethernet 0/3
Switch(config-if)# shutdown
Switch(config-if)# no shutdown
```

**Automatic Recovery (ErrDisable Recovery):**
```cisco
Switch(config)# errdisable recovery cause psecure-violation
Switch(config)# errdisable recovery interval 300
```

**Advantages:**
- Most secure option (default)
- Immediately stops attack
- Creates obvious alert condition
- Best for high-security environments

**Disadvantages:**
- Requires administrative intervention
- Can cause legitimate service disruption
- May be exploited for DoS if attacker spoofs legitimate MAC

## 🔧 Implementation Steps

### Step 1: Basic Port Security Configuration

```cisco
! Enter interface configuration mode
Switch(config)# interface range fastethernet 0/1 - 24

! Set port to access mode
Switch(config-if-range)# switchport mode access

! Enable port security
Switch(config-if-range)# switchport port-security

! Limit to 1 MAC address per port
Switch(config-if-range)# switchport port-security maximum 1

! Set violation action (choose one)
Switch(config-if-range)# switchport port-security violation {protect | restrict | shutdown}

! Enable sticky MAC learning
Switch(config-if-range)# switchport port-security mac-address sticky
```

### Step 2: Verify Configuration

```cisco
! Show port security status for all interfaces
Switch# show port-security

! Show detailed port security for specific interface
Switch# show port-security interface fastethernet 0/1

! Show port security addresses
Switch# show port-security address

! Show MAC address table
Switch# show mac address-table
```

### Step 3: Monitor Violations

```cisco
! View violation statistics
Switch# show port-security interface fa0/1 | include Security Violation

! Check for err-disabled ports
Switch# show interfaces status | include err-disabled

! View syslog messages
Switch# show logging | include PSECURE
```

### Step 4: Advanced Configuration

**Aging Configuration:**
```cisco
Switch(config-if)# switchport port-security aging time 10
Switch(config-if)# switchport port-security aging type inactivity
```

**Static MAC Assignment:**
```cisco
Switch(config-if)# switchport port-security mac-address 0011.2233.4455
```

**Multiple MAC Addresses:**
```cisco
Switch(config-if)# switchport port-security maximum 3
```

## 🔐 Security Best Practices

### 1. **Deploy Port Security on All Access Ports**
- Enable on all end-user facing ports
- Leave uplink/trunk ports without port security
- Use appropriate maximum MAC address limits

### 2. **Choose the Right Violation Mode**

| Environment | Recommended Mode | Rationale |
|-------------|-----------------|-----------|
| Corporate Office | Restrict | Balance between security and operations |
| Data Center | Shutdown | Maximum security for critical systems |
| Guest Network | Protect | Minimal disruption for temporary users |
| Industrial/IoT | Shutdown | Protect critical infrastructure |

### 3. **Implement Sticky MAC Addresses**
```cisco
switchport port-security mac-address sticky
```
- Reduces administrative overhead
- Automatically learns and saves authorized MACs
- Survives switch reloads

### 4. **Enable ErrDisable Recovery** (for shutdown mode)
```cisco
errdisable recovery cause psecure-violation
errdisable recovery interval 300
```
- Automatically recovers from violations
- Reduces administrative burden
- Set appropriate recovery interval

### 5. **Implement Additional Layer 2 Security**

**DHCP Snooping:**
```cisco
Switch(config)# ip dhcp snooping
Switch(config)# ip dhcp snooping vlan 10,20,30
Switch(config)# interface fa0/1
Switch(config-if)# ip dhcp snooping limit rate 10
```

**Dynamic ARP Inspection:**
```cisco
Switch(config)# ip arp inspection vlan 10,20,30
Switch(config)# interface fa0/1
Switch(config-if)# ip arp inspection trust
```

**802.1X Network Access Control:**
```cisco
Switch(config)# aaa new-model
Switch(config)# dot1x system-auth-control
Switch(config-if)# dot1x pae authenticator
```

### 6. **Regular Monitoring and Auditing**
- Set up SNMP monitoring for port-security traps
- Configure syslog server for centralized logging
- Periodically review port-security violations
- Audit MAC address assignments quarterly

### 7. **Documentation**
- Maintain inventory of authorized MAC addresses
- Document port security policies
- Create incident response procedures
- Train staff on violation handling

## 📚 Prerequisites

### Hardware Requirements
- Cisco Catalyst switch (2960, 3560, 3750, or higher)
- Network cables
- End devices (PCs, VMs, etc.)

### Software Requirements
- Cisco IOS supporting port security features
- Terminal emulation software (PuTTY, SecureCRT, etc.)
- Packet capture tool (Wireshark)
- Attack tools (for demonstration only):
  - `macof` - MAC flooding tool
  - `macchanger` - MAC address manipulation

### Knowledge Requirements
- Basic Cisco IOS command line
- Understanding of OSI Layer 2 operations
- Network switch fundamentals
- Basic security concepts

## 🧪 Lab Setup

### Installation of Attack Tools (Kali Linux)

```bash
# Update package list
sudo apt update

# Install dsniff (includes macof)
sudo apt install dsniff

# Install macchanger
sudo apt install macchanger

# Verify installation
macof --help
macchanger --help
```

### Basic Attack Commands

**MAC Address Spoofing:**
```bash
# View current MAC address
macchanger -s eth0

# Change to random MAC
sudo macchanger -r eth0

# Change to specific MAC
sudo macchanger -m 00:11:22:33:44:55 eth0

# Restore original MAC
sudo macchanger -p eth0
```

**MAC Flooding:**
```bash
# Flood with 1000 packets
sudo macof -i eth0 -n 1000

# Continuous flooding
sudo macof -i eth0

# Flood specific switch
sudo macof -i eth0 -d 192.168.1.1
```

## 📖 References

### Official Documentation
- [Cisco Port Security Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swtrafc.html)
- [Configuring Port Security](https://www.cisco.com/c/en/us/support/docs/lan-switching/port-security/10862-portsecurityfaq.html)

### Security Standards
- IEEE 802.1X - Port-Based Network Access Control
- NIST SP 800-53 - Security Controls for Network Devices

### Additional Reading
- "CCNA Security Official Cert Guide" - Omar Santos
- "Network Security Assessment" - Chris McNab
- "Layer 2 Attacks and Mitigation Techniques" - Cisco White Paper

## ⚖️ Legal Disclaimer

**IMPORTANT:** The tools and techniques demonstrated in this repository are for **educational purposes only** and should only be used in:
- Authorized lab environments
- Networks you own or have explicit written permission to test
- Educational settings with proper supervision

**Unauthorized access to computer networks is illegal** and may result in criminal prosecution under laws such as:
- Computer Fraud and Abuse Act (CFAA) - United States
- Computer Misuse Act - United Kingdom
- Similar legislation in other jurisdictions

Always obtain proper authorization before performing any security testing.

## 📄 License

This educational material is provided for learning purposes. Please use responsibly and ethically.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues or pull requests for:
- Additional attack scenarios
- Configuration improvements
- Documentation enhancements
- Lab exercise additions

## 📧 Contact

For questions or suggestions about this repository, please open an issue or contact the repository maintainer.

---

**Remember:** With great power comes great responsibility. Use these skills to protect networks, not to harm them.
