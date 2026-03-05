# CCNP SCOR 350-701 - Cisco ASA Firewall Configuration Lab

![Cisco ASA](https://img.shields.io/badge/Cisco-ASA-blue?style=for-the-badge&logo=cisco)
![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-red?style=for-the-badge)
![License](https://img.shields.io/badge/License-Educational-green?style=for-the-badge)

A comprehensive hands-on lab for configuring Cisco ASA (Adaptive Security Appliance) firewalls as part of CCNP Security Core (SCOR 350-701) certification preparation.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Topology](#lab-topology)
- [Lab Objectives](#lab-objectives)
- [Prerequisites](#prerequisites)
- [Network Diagram](#network-diagram)
- [Configuration Sections](#configuration-sections)
- [Verification Commands](#verification-commands)
- [Screenshots](#screenshots)
- [Access Information](#access-information)
- [Troubleshooting](#troubleshooting)
- [Additional Resources](#additional-resources)

---

## 🎯 Overview

This lab demonstrates the complete configuration of a Cisco ASA firewall including:

- Interface configuration (INSIDE, OUTSIDE, DMZ, MGMT)
- Security levels and zones
- NAT/PAT configurations
- Access Control Lists (ACLs)
- ASDM (Adaptive Security Device Manager) setup
- Remote access (SSH, Telnet)
- NTP synchronization
- Routing configuration

**Target Exam:** CCNP Security Core (SCOR 350-701)

---

## 🌐 Lab Topology

![Network Topology](topology.png)

### **Network Design:**

| Zone | Interface | IP Address | Security Level | Description |
|------|-----------|------------|----------------|-------------|
| **INSIDE** | GigabitEthernet0/0 | 192.168.2.1/24 | 100 | Internal trusted network |
| **DMZ** | GigabitEthernet0/1 | 192.168.3.1/24 | 50 | Demilitarized zone for servers |
| **OUTSIDE** | GigabitEthernet0/2 | 192.168.x.10/24 | 0 | External/Internet facing |
| **MGMT** | Management0/0 | 192.168.1.100/24 | 100 | Management network |

---

## 📝 Lab Objectives

### **Part 1: Initial Setup**
- ✅ Determine ASA version, interfaces, and license
- ✅ Determine file system and flash memory contents
- ✅ Restore ASA to factory default settings (optional)
- ✅ Configure hostname and domain name
- ✅ Configure MOTD banner
- ✅ Configure enable mode password
- ✅ Set date and time

### **Part 2: Interface Configuration**
- ✅ Configure INSIDE interface (Gi0/0)
- ✅ Configure OUTSIDE interface (Gi0/2)
- ✅ Configure DMZ interface (Gi0/1)
- ✅ Configure MGMT interface (MGMT0/0)
- ✅ Assign security levels

### **Part 3: Management & Security**
- ✅ Configure ASDM for web-based management
- ✅ Configure Telnet access from management network
- ✅ Configure SSH remote access from outside network
- ✅ Create administrative users

### **Part 4: Routing & NAT**
- ✅ Configure default static route
- ✅ Configure NAT for INSIDE to OUTSIDE traffic
- ✅ Configure NAT for DMZ to OUTSIDE traffic

### **Part 5: Security Policies**
- ✅ Allow INSIDE to OUTSIDE traffic
- ✅ Allow DMZ server to OUTSIDE only
- ✅ Block DMZ to INSIDE traffic
- ✅ Configure access control lists

### **Part 6: Additional Services**
- ✅ Synchronize time with NTP server
- ✅ Configure timezone and daylight saving time

---

## ⚙️ Prerequisites

**Hardware/Software Requirements:**
- Cisco ASA 5500-X series or ASAv (virtual appliance)
- GNS3, EVE-NG, or Cisco Modeling Labs (CML)
- ASDM software version 7.x
- Terminal emulator (PuTTY, SecureCRT, or built-in terminal)

**Knowledge Requirements:**
- Basic understanding of network fundamentals
- Familiarity with Cisco IOS CLI
- Understanding of firewalls and security concepts
- Knowledge of NAT/PAT
- Basic ACL concepts

---

## 🖼️ Network Diagram

```
                    [Internet/ISP]
                           |
                    192.168.x.2
                           |
                    [OUTSIDE: Gi0/2]
                    192.168.x.10/24
                           |
                      +---------+
                      | ASA-1   |
                      +---------+
                       /    |    \
                      /     |     \
        [INSIDE: Gi0/0]  [DMZ: Gi0/1]  [MGMT: MGMT0/0]
         192.168.2.1/24   192.168.3.1/24  192.168.1.100/24
                |              |                |
           [PC1/LAN]      [DMZ Server]    [Admin PC]
         192.168.2.100    192.168.3.100   192.168.1.x
```

---

## 🔧 Configuration Sections

### **1. Initial Setup & Verification**

```bash
# Check ASA information
ciscoasa> enable
ciscoasa# show version
ciscoasa# show interface ip brief
ciscoasa# show activation-key
ciscoasa# show file system
ciscoasa# show flash
```

### **2. Hostname & Basic Security**

```bash
ciscoasa(config)# hostname ASA-1
ASA-1(config)# domain-name ccnasecurity.com
ASA-1(config)# enable password cisco12345

# MOTD Banner
ASA-1(config)# banner motd #
******************************************
* UNAUTHORIZED ACCESS IS PROHIBITED     *
* This system is for authorized use only *
******************************************
#
```

### **3. Time Configuration**

```bash
ASA-1(config)# clock timezone EET 2
ASA-1(config)# clock summer-time EEST recurring
ASA-1(config)# exit
ASA-1# clock set 15:30:00 Feb 14 2026
```

### **4. Interface Configuration**

**INSIDE Interface:**
```bash
ASA-1(config)# interface gigabitethernet 0/0
ASA-1(config-if)# nameif INSIDE
ASA-1(config-if)# security-level 100
ASA-1(config-if)# ip address 192.168.2.1 255.255.255.0
ASA-1(config-if)# no shutdown
```

**DMZ Interface:**
```bash
ASA-1(config)# interface gigabitethernet 0/1
ASA-1(config-if)# nameif DMZ
ASA-1(config-if)# security-level 50
ASA-1(config-if)# ip address 192.168.3.1 255.255.255.0
ASA-1(config-if)# no shutdown
```

**OUTSIDE Interface:**
```bash
ASA-1(config)# interface gigabitethernet 0/2
ASA-1(config-if)# nameif OUTSIDE
ASA-1(config-if)# security-level 0
ASA-1(config-if)# ip address 192.168.x.10 255.255.255.0
ASA-1(config-if)# no shutdown
```

**MGMT Interface:**
```bash
ASA-1(config)# interface management 0/0
ASA-1(config-if)# nameif MGMT
ASA-1(config-if)# security-level 100
ASA-1(config-if)# ip address 192.168.1.100 255.255.255.0
ASA-1(config-if)# no shutdown
```

### **5. ASDM Configuration**

```bash
ASA-1(config)# http server enable
ASA-1(config)# http 192.168.1.0 255.255.255.0 MGMT
ASA-1(config)# http 192.168.2.0 255.255.255.0 INSIDE
ASA-1(config)# asdm image disk0:/asdm-7xx.bin

# Create admin user
ASA-1(config)# username admin password Cisco@123 privilege 15
ASA-1(config)# aaa authentication http console LOCAL
```

### **6. Routing Configuration**

```bash
# Default route to ISP gateway
ASA-1(config)# route OUTSIDE 0.0.0.0 0.0.0.0 192.168.x.2
```

### **7. NAT Configuration**

**INSIDE to OUTSIDE NAT:**
```bash
ASA-1(config)# object network INSIDE-NET
ASA-1(config-network-object)# subnet 192.168.2.0 255.255.255.0
ASA-1(config-network-object)# nat (INSIDE,OUTSIDE) dynamic interface
```

**DMZ to OUTSIDE NAT:**
```bash
ASA-1(config)# object network DMZ-NET
ASA-1(config-network-object)# subnet 192.168.3.0 255.255.255.0
ASA-1(config-network-object)# nat (DMZ,OUTSIDE) dynamic interface
```

### **8. Access Control Lists**

**Allow INSIDE to OUTSIDE:**
```bash
ASA-1(config)# access-list INSIDE-ACL extended permit ip any any
ASA-1(config)# access-group INSIDE-ACL in interface INSIDE
```

**Allow DMZ Server to OUTSIDE only:**
```bash
ASA-1(config)# object network DMZ-SERVER
ASA-1(config-network-object)# host 192.168.3.100
ASA-1(config-network-object)# exit

ASA-1(config)# access-list DMZ-ACL extended permit ip host 192.168.3.100 any
ASA-1(config)# access-list DMZ-ACL extended deny ip any any
ASA-1(config)# access-group DMZ-ACL in interface DMZ
```

### **9. NTP Configuration**

```bash
ASA-1(config)# ntp server 129.6.15.28 source OUTSIDE
ASA-1(config)# ntp server 132.163.96.1 source OUTSIDE prefer
```

### **10. Remote Access**

**Telnet Access:**
```bash
ASA-1(config)# telnet 192.168.1.0 255.255.255.0 MGMT
ASA-1(config)# telnet timeout 10
ASA-1(config)# passwd cisco
```

**SSH Access:**
```bash
ASA-1(config)# crypto key generate rsa modulus 2048
ASA-1(config)# ssh 192.168.x.0 255.255.255.0 OUTSIDE
ASA-1(config)# ssh 192.168.1.0 255.255.255.0 MGMT
ASA-1(config)# ssh timeout 10
ASA-1(config)# ssh version 2
ASA-1(config)# username sshuser password Ssh@123 privilege 15
ASA-1(config)# aaa authentication ssh console LOCAL
```

### **11. Save Configuration**

```bash
ASA-1(config)# exit
ASA-1# write memory
ASA-1# copy running-config startup-config
```

---

## ✅ Verification Commands

| Command | Purpose |
|---------|---------|
| `show running-config` | Display current configuration |
| `show interface ip brief` | Show interface status and IPs |
| `show route` | Display routing table |
| `show nat` | Display NAT translations |
| `show access-list` | Show all ACLs |
| `show ntp associations` | Verify NTP synchronization |
| `show ssh sessions` | Display active SSH sessions |
| `show telnet` | Show Telnet sessions |
| `show nameif` | Display interface names and security levels |
| `show version` | ASA version and system info |
| `show activation-key` | License information |
| `show conn` | Display active connections |
| `show xlate` | Show NAT translations |

---

## 📸 Screenshots

### ASA Version Information
![ASA Version](version.png)
*Shows ASA software version, licensing, and hardware details*

### Security Levels Configuration
![Security Levels](security_level.png)
*Interface security level assignments (0-100)*

### File System & Flash Contents
![File System](filesystem.png)
*Flash memory contents including ASDM image files*

### ASDM Dashboard
![ASDM Dashboard](ASDM_dashboard.png)
*Web-based ASDM management interface*

---

## 🔐 Access Information

### **ASDM Web Interface**
- **URL:** `https://192.168.1.100`
- **Username:** `admin`
- **Password:** `Cisco@123`

### **CLI Access**
- **Enable Password:** `cisco12345`
- **Console/Telnet Password:** `cisco`

### **SSH Access**
- **Username:** `sshuser`
- **Password:** `Ssh@123`
- **Command:** `ssh sshuser@192.168.x.10`

---

## 🧪 Testing Connectivity

### **From PC1 (192.168.2.100):**
```bash
ping 192.168.2.1       # INSIDE interface - Should work
ping 8.8.8.8           # Internet - Should work
ping 192.168.3.100     # DMZ Server - Check ACL rules
```

### **From DMZ Server (192.168.3.100):**
```bash
ping 192.168.3.1       # DMZ interface - Should work
ping 8.8.8.8           # Internet - Should work
ping 192.168.2.100     # INSIDE network - Should FAIL (security policy)
```

### **From Outside:**
```bash
ssh sshuser@192.168.x.10   # SSH access - Should work
```

---

## 🐛 Troubleshooting

### **Common Issues:**

| Issue | Solution |
|-------|----------|
| Cannot access ASDM | Check `http server enable` and allowed networks |
| NAT not working | Verify object network configuration and NAT statements |
| SSH connection refused | Generate RSA keys and check SSH version |
| DMZ can access INSIDE | Review ACL on DMZ interface |
| No internet from INSIDE | Check default route and NAT configuration |
| Time not syncing | Verify NTP server reachability and source interface |

### **Debug Commands:**
```bash
debug crypto isakmp
debug crypto ipsec
debug ssh
debug http
clear xlate
clear conn
```

---

## 📚 Additional Resources

### **Official Documentation:**
- [Cisco ASA Series Documentation](https://www.cisco.com/c/en/us/support/security/asa-5500-series-next-generation-firewalls/series.html)
- [CCNP Security SCOR 350-701 Exam Topics](https://learningnetwork.cisco.com/s/scor-exam-topics)
- [ASA Configuration Guides](https://www.cisco.com/c/en/us/support/security/asa-5500-series-next-generation-firewalls/products-installation-and-configuration-guides-list.html)

### **Study Materials:**
- Cisco Press CCNP Security Core SCOR 350-701 Official Cert Guide
- Cisco Learning Network
- INE/CBT Nuggets Video Training

### **Related Topics for SCOR 350-701:**
- Network Security Concepts
- Secure Network Access
- Cisco Security Solutions
- VPN Technologies
- Content Security
- Endpoint Protection and Detection
- Secure Network Access, Visibility, and Enforcement

---

## 📋 Security Considerations

⚠️ **Important Security Notes:**

1. **Change Default Passwords:** Always use strong, unique passwords in production
2. **Limit Management Access:** Restrict HTTP/SSH/Telnet to specific management IPs
3. **Use SSH over Telnet:** Telnet transmits credentials in clear text
4. **Regular Updates:** Keep ASA software and ASDM updated
5. **Logging & Monitoring:** Configure syslog for centralized logging
6. **Backup Configuration:** Regularly backup your configuration
7. **Review ACLs:** Periodically audit access control lists

---

## 📄 License

This lab is for **educational purposes only** as part of CCNP Security certification preparation.

---

## 👨‍💻 Author

**CCNP Security Lab Documentation**  
*SCOR 350-701 Study Material*

---

## 🤝 Contributing

If you find issues or have improvements for this lab:

1. Document the issue or enhancement
2. Test your changes thoroughly
3. Update documentation accordingly
4. Share your findings with the community

---

## ⭐ Acknowledgments

- Cisco Systems for comprehensive documentation
- CCNP Security community for best practices
- Network engineering community for continuous learning

---

**Last Updated:** February 2026  
**Lab Version:** 1.0  
**Tested On:** Cisco ASAv 9.x, ASDM 7.x

---

## 🔗 Quick Links

- [Cisco ASA Command Reference](https://www.cisco.com/c/en/us/td/docs/security/asa/asa-command-reference/asa-command-reference.html)
- [ASDM User Guide](https://www.cisco.com/c/en/us/support/security/adaptive-security-device-manager/products-user-guide-list.html)
- [CCNP Security Study Group](https://learningnetwork.cisco.com/)

---

*Happy Learning! 🎓🔐*
