# CCNP SCOR 350-701 - SPAN vs RSPAN Configuration Guide

[![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-blue)](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)
[![License](https://img.shields.io/badge/License-Educational-green.svg)](LICENSE)
[![Lab Status](https://img.shields.io/badge/Lab-Verified-success.svg)](README.md)
[![Topic](https://img.shields.io/badge/Topic-Traffic%20Monitoring-orange.svg)](README.md)

> **Complete guide to Switched Port Analyzer (SPAN) and Remote SPAN (RSPAN) configuration for network traffic monitoring and security analysis - CCNP Security SCOR 350-701 certification**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Topology](#lab-topology)
- [SPAN vs RSPAN Comparison](#span-vs-rspan-comparison)
- [Understanding SPAN](#understanding-span)
- [Understanding RSPAN](#understanding-rspan)
- [Lab Objectives](#lab-objectives)
- [Local SPAN Configuration](#local-span-configuration)
- [RSPAN Configuration](#rspan-configuration)
- [Traffic Verification](#traffic-verification)
- [Complete Configuration Examples](#complete-configuration-examples)
- [Verification Commands](#verification-commands)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [CCNP SCOR Exam Topics](#ccnp-scor-exam-topics)
- [Additional Resources](#additional-resources)

---

## 🔍 Overview

This repository provides comprehensive hands-on labs for implementing **SPAN (Switched Port Analyzer)** and **RSPAN (Remote SPAN)** for network traffic monitoring and security analysis. These are critical features for the **Cisco CCNP Security SCOR 350-701** certification exam.

### What You'll Learn

✅ **SPAN fundamentals** - Local port mirroring  
✅ **RSPAN fundamentals** - Remote port mirroring across switches  
✅ **Source and destination** port configuration  
✅ **RSPAN VLAN** creation and management  
✅ **Traffic capture** with protocol analyzers  
✅ **Security monitoring** use cases  
✅ **Troubleshooting** SPAN/RSPAN issues  
✅ **Best practices** for production deployment  

### Use Cases

| Use Case | SPAN | RSPAN | Description |
|----------|------|-------|-------------|
| **Security Monitoring** | ✅ | ✅ | IDS/IPS traffic analysis |
| **Troubleshooting** | ✅ | ✅ | Network problem diagnosis |
| **Performance Analysis** | ✅ | ✅ | Application monitoring |
| **Forensics** | ✅ | ✅ | Traffic capture for investigation |
| **Remote Monitoring** | ❌ | ✅ | Analyzer on different switch |
| **Centralized Analysis** | ❌ | ✅ | Single analyzer for multiple switches |

---

## 🌐 Lab Topology

![Network Topology](topology.png)

### Topology Overview

```
┌────────────────────────────────────────────────────────────────┐
│                    Lab Network Topology                        │
└────────────────────────────────────────────────────────────────┘

                    ┌─────────────────┐
                    │    Analyzer     │
                    │  192.168.1.100  │
                    │   (Wireshark)   │
                    └────────┬────────┘
                             │ e0/3 (SPAN Destination)
                             │
                    ┌────────┴────────┐
                    │      IOU1       │
                    │  (Source SW)    │
                    └─┬────┬────┬─────┘
                      │    │    │
                e0/1  │    │    │  e0/0 (Trunk)
              R1 ◄────┘    │    └────► IOU2
           .1         e0/2 │              │
                      R2 ◄─┘              │ e0/1 (Trunk)
                    .2                    │
                                    ┌─────┴─────┐
                                    │   IOU3    │
                                    │ (Remote)  │
                                    └─┬───────┬─┘
                                e0/3  │       │ e0/2
                                R3 ◄──┘       └──► R4
                              .3                  .4

Network: 192.168.1.0/24
RSPAN VLAN: 200
```

### Device Details

| Device | Role | Interface | IP Address | Connected To |
|--------|------|-----------|------------|--------------|
| **Analyzer** | Traffic Capture | VMnet1 | 192.168.1.100 | IOU1 e0/3 |
| **IOU1** | Source Switch (SPAN/RSPAN) | e0/1 | - | R1 |
| **IOU1** | Source Switch | e0/2 | - | R2 |
| **IOU1** | Destination (SPAN) | e0/3 | - | Analyzer |
| **IOU1** | Trunk | e0/0 | - | IOU2 |
| **IOU2** | Core Switch | e0/0 | - | IOU1 (Trunk) |
| **IOU2** | Core Switch | e0/1 | - | IOU3 (Trunk) |
| **IOU3** | Remote Switch (RSPAN) | e0/2 | - | R4 |
| **IOU3** | Remote Switch | e0/3 | - | R3 |
| **R1** | Source Host | f0/0 | 192.168.1.1 | IOU1 |
| **R2** | Target Host | f0/0 | 192.168.1.2 | IOU1 |
| **R3** | Remote Source | f0/0 | 192.168.1.3 | IOU3 |
| **R4** | Remote Target | f0/0 | 192.168.1.4 | IOU3 |

### VLAN Configuration

| VLAN | Name | Purpose | Allowed On |
|------|------|---------|------------|
| **1** | Default | User traffic | All switches |
| **200** | RSPAN-VLAN | RSPAN traffic transport | Trunk links only |

---

## 📊 SPAN vs RSPAN Comparison

![SPAN vs RSPAN](SPANvsRSPAN.jpg)

### Feature Comparison

| Feature | SPAN (Local) | RSPAN (Remote) |
|---------|--------------|----------------|
| **Scope** | Single switch | Multiple switches |
| **Source** | Local ports/VLANs | Local ports/VLANs |
| **Destination** | Local port only | Remote port via RSPAN VLAN |
| **VLAN Required** | ❌ No | ✅ Yes (RSPAN VLAN) |
| **Trunk Links** | Not required | Required |
| **Complexity** | Low | Medium |
| **Use Case** | Local monitoring | Centralized monitoring |
| **Performance Impact** | Minimal | Slight (trunk bandwidth) |
| **Scalability** | Limited to one switch | Multiple switches |

### SPAN Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                  SPAN (Local Mirroring)                        │
└────────────────────────────────────────────────────────────────┘

                    Switch IOU1
                    ┌─────────────────────────────────┐
                    │                                 │
R1 ───► e0/1 (Src)  │   SPAN                         │
                    │   Session 1  ──────┐           │
R2 ───► e0/2 (Src)  │                    │           │
                    │                    ▼           │
                    │               e0/3 (Dest) ─────┼───► Analyzer
                    │                                 │
                    └─────────────────────────────────┘

Traffic Flow:
1. R1 → R2 traffic enters e0/1
2. Switch copies frames to SPAN session
3. Copied frames sent to e0/3 (destination)
4. Analyzer receives mirrored traffic
```

### RSPAN Architecture

```
┌────────────────────────────────────────────────────────────────┐
│              RSPAN (Remote Mirroring)                          │
└────────────────────────────────────────────────────────────────┘

Source Switch (IOU3)              Core (IOU2)         Dest Switch (IOU1)
┌──────────────────┐          ┌──────────────┐      ┌──────────────────┐
│                  │          │              │      │                  │
│ R3 → e0/3 (Src) │          │              │      │                  │
│                  │  RSPAN   │              │      │   RSPAN          │
│ R4 → e0/2 (Src) │  VLAN    │              │RSPAN │   Session        │
│                  │  200     │              │VLAN  │   ───────┐       │
│       ▼          │          │              │200   │          ▼       │
│  RSPAN VLAN 200──┼──Trunk───┼──────────────┼──────┼──► e0/3 (Dest)──┼─► Analyzer
│                  │          │              │      │                  │
└──────────────────┘          └──────────────┘      └──────────────────┘

Traffic Flow:
1. R3 → R4 traffic enters IOU3 e0/3
2. IOU3 copies frames to RSPAN VLAN 200
3. RSPAN VLAN 200 carries traffic over trunk to IOU1
4. IOU1 receives RSPAN traffic and sends to e0/3
5. Analyzer receives mirrored traffic
```

---

## 🔍 Understanding SPAN

### What is SPAN?

**SPAN (Switched Port Analyzer)** is a Cisco feature that mirrors traffic from one or more **source ports/VLANs** to a **destination port** on the **same switch** for analysis.

### SPAN Components

| Component | Description | Example |
|-----------|-------------|---------|
| **Source Port** | Port(s) being monitored | e0/1, e0/2 |
| **Source VLAN** | VLAN(s) being monitored | VLAN 10, 20 |
| **Destination Port** | Port receiving mirrored traffic | e0/3 (to Analyzer) |
| **Direction** | Traffic direction to monitor | rx, tx, both |

### SPAN Traffic Flow

```
┌────────────────────────────────────────────────────────────────┐
│                    SPAN Operation                              │
└────────────────────────────────────────────────────────────────┘

Normal Traffic Flow:
R1 (e0/1) ──────► Switch ──────► R2 (e0/2)

With SPAN Enabled:
R1 (e0/1) ──────► Switch ──────► R2 (e0/2)
                    │
                    │ (Copy)
                    ↓
                 e0/3 ──────► Analyzer

Key Points:
- Original traffic is NOT affected
- Copy sent to destination port
- Destination port becomes dedicated monitoring port
- Cannot send/receive normal traffic
```

### SPAN Limitations

❌ **Cannot span across switches** (use RSPAN)  
❌ **Destination port becomes dedicated** (no normal traffic)  
❌ **Maximum 2 SPAN sessions** per switch (platform dependent)  
❌ **Can impact switch performance** if too many sources  
⚠️ **Some packets may be dropped** under heavy load  

---

## 🌐 Understanding RSPAN

### What is RSPAN?

**RSPAN (Remote SPAN)** extends SPAN across **multiple switches** by using a special **RSPAN VLAN** to transport mirrored traffic over trunk links.

### RSPAN Components

| Component | Description | Example |
|-----------|-------------|---------|
| **Source Session** | SPAN session on source switch | IOU3 monitor session 1 |
| **RSPAN VLAN** | Special VLAN for mirrored traffic | VLAN 200 |
| **Trunk Links** | Carry RSPAN VLAN traffic | e0/0, e0/1 |
| **Destination Session** | SPAN session on destination switch | IOU1 monitor session 2 |

### RSPAN VLAN Characteristics

✅ **Dedicated VLAN** for RSPAN traffic only  
✅ **No user traffic** allowed  
✅ **Must be allowed on all trunk links** in path  
✅ **Must exist on all intermediate switches**  
✅ **MAC address learning disabled**  
✅ **Cannot be VLAN 1** (reserved)  

### RSPAN Operation

```
┌────────────────────────────────────────────────────────────────┐
│                  RSPAN Three-Step Process                      │
└────────────────────────────────────────────────────────────────┘

Step 1: Source Switch (IOU3)
┌──────────────────────────────────────────┐
│ Source RSPAN Session:                    │
│   monitor session 1 source interface...  │
│   monitor session 1 destination          │
│     remote vlan 200                      │
└──────────────────┬───────────────────────┘
                   │
                   ▼ Encapsulates in RSPAN VLAN 200
                   
Step 2: Transport (Trunk Links)
┌──────────────────────────────────────────┐
│ IOU3 ──Trunk(VLAN 200)──► IOU2          │
│ IOU2 ──Trunk(VLAN 200)──► IOU1          │
└──────────────────┬───────────────────────┘
                   │
                   ▼ RSPAN VLAN 200 traffic
                   
Step 3: Destination Switch (IOU1)
┌──────────────────────────────────────────┐
│ Destination RSPAN Session:               │
│   monitor session 2 source remote        │
│     vlan 200                             │
│   monitor session 2 destination          │
│     interface e0/3                       │
└──────────────────┬───────────────────────┘
                   │
                   ▼ Sends to Analyzer
```

---

## 🎯 Lab Objectives

### Objective 1: Local SPAN Configuration

**Goal:** Configure SPAN on IOU1 to monitor traffic between R1 and R2

**Tasks:**
1. Configure SPAN session on IOU1
2. Set source ports: e0/1 and e0/2
3. Set destination port: e0/3 (Analyzer)
4. Verify configuration

---

### Objective 2: Traffic Verification (Local SPAN)

**Goal:** Verify SPAN is capturing traffic

**Tasks:**
1. Start Wireshark on Analyzer
2. Generate Telnet traffic from R1 to R2
3. Confirm traffic appears in Analyzer
4. Analyze captured packets

---

### Objective 3: Cleanup

**Goal:** Remove SPAN configuration

**Tasks:**
1. Delete active monitor session
2. Verify removal
3. Confirm port e0/3 returns to normal

---

### Objective 4: RSPAN Configuration

**Goal:** Configure RSPAN to monitor traffic from R3 and R4 on remote switch IOU3

**Tasks:**
1. Create RSPAN VLAN 200 on all switches
2. Configure source RSPAN session on IOU3
3. Configure destination RSPAN session on IOU1
4. Verify RSPAN VLAN on trunk links

---

### Objective 5: Traffic Verification (RSPAN)

**Goal:** Verify RSPAN is capturing remote traffic

**Tasks:**
1. Start Wireshark on Analyzer
2. Generate Telnet traffic from R3 to R4
3. Confirm traffic appears in Analyzer
4. Verify RSPAN VLAN operation

---

## ⚙️ Local SPAN Configuration

![SPAN Monitor Session](SPAN_monitor_session.png)

### Step-by-Step SPAN Configuration

#### **Step 1: Configure SPAN Session on IOU1**

```cisco
! ──────────────────────────────────────────────────────────
! SPAN CONFIGURATION - IOU1
! ──────────────────────────────────────────────────────────

IOU1# configure terminal

! Create SPAN session 1
IOU1(config)# monitor session 1 source interface e0/1
IOU1(config)# monitor session 1 source interface e0/2

! Set destination port
IOU1(config)# monitor session 1 destination interface e0/3

! Optional: Specify direction (both is default)
IOU1(config)# monitor session 1 source interface e0/1 both
IOU1(config)# monitor session 1 source interface e0/2 both

IOU1(config)# end
IOU1# copy running-config startup-config
```

**Alternative: Single Command for Multiple Sources**

```cisco
! Configure multiple sources in one command
IOU1(config)# monitor session 1 source interface e0/1 - 2

! Or separate commands
IOU1(config)# monitor session 1 source interface e0/1 , e0/2
```

---

#### **Step 2: Verify SPAN Configuration**

```cisco
! ──────────────────────────────────────────────────────────
! VERIFY SPAN CONFIGURATION
! ──────────────────────────────────────────────────────────

IOU1# show monitor session 1

Session 1
---------
Type                   : Local Session
Source Ports           :
    Both               : Et0/1,Et0/2
Destination Ports      : Et0/3
    Encapsulation      : Native
          Ingress      : Disabled

! Verify destination port status
IOU1# show interfaces e0/3 status

Port      Name               Status       Vlan       Duplex  Speed Type
Et0/3     Analyzer           monitoring   1          auto    auto  unknown
                             ↑
                    Port is in monitoring mode
```

---

#### **Step 3: Monitor Interface Details**

```cisco
! Check interface configuration
IOU1# show running-config interface e0/3

interface Ethernet0/3
 description ** Analyzer - SPAN Destination **
 ! No IP address - dedicated to monitoring
!

! Verify SPAN statistics
IOU1# show monitor session 1 detail

Session 1
---------
Type                   : Local Session
Source Ports           :
    RX Only            : None
    TX Only            : None
    Both               : Et0/1,Et0/2
Destination Ports      : Et0/3
    Encapsulation      : Native
          Ingress      : Disabled

    Filter VLANs       : None
```

---

#### **Step 4: SPAN Direction Options**

```cisco
! ──────────────────────────────────────────────────────────
! SPAN DIRECTION CONFIGURATION
! ──────────────────────────────────────────────────────────

! Monitor RX (ingress) traffic only
IOU1(config)# monitor session 1 source interface e0/1 rx

! Monitor TX (egress) traffic only
IOU1(config)# monitor session 1 source interface e0/1 tx

! Monitor both directions (default)
IOU1(config)# monitor session 1 source interface e0/1 both
```

**Direction Explanation:**

| Direction | Traffic Monitored | Use Case |
|-----------|-------------------|----------|
| **rx** | Incoming traffic only | Monitor what's arriving at port |
| **tx** | Outgoing traffic only | Monitor what's leaving port |
| **both** | Bidirectional (default) | Complete visibility |

---

#### **Step 5: VLAN-Based SPAN (Optional)**

```cisco
! ──────────────────────────────────────────────────────────
! VLAN SPAN (Monitor all traffic in a VLAN)
! ──────────────────────────────────────────────────────────

! Monitor entire VLAN 10
IOU1(config)# monitor session 2 source vlan 10

! Monitor multiple VLANs
IOU1(config)# monitor session 2 source vlan 10 , 20 , 30

! Set destination
IOU1(config)# monitor session 2 destination interface e0/3

! Verify
IOU1# show monitor session 2

Session 2
---------
Type                   : Local Session
Source VLANs           :
    Both               : 10,20,30
Destination Ports      : Et0/3
```

---

## 🌐 RSPAN Configuration

### RSPAN Configuration Overview

RSPAN requires **three configuration steps**:

1. **Create RSPAN VLAN** on all switches
2. **Configure source session** on remote switch (IOU3)
3. **Configure destination session** on local switch (IOU1)

---

### Step-by-Step RSPAN Configuration

#### **Step 1: Create RSPAN VLAN on All Switches**

```cisco
! ──────────────────────────────────────────────────────────
! CREATE RSPAN VLAN - ALL SWITCHES
! ──────────────────────────────────────────────────────────

! On IOU1 (Destination Switch)
IOU1(config)# vlan 200
IOU1(config-vlan)# name RSPAN-VLAN
IOU1(config-vlan)# remote-span
IOU1(config-vlan)# exit

! On IOU2 (Intermediate Switch)
IOU2(config)# vlan 200
IOU2(config-vlan)# name RSPAN-VLAN
IOU2(config-vlan)# remote-span
IOU2(config-vlan)# exit

! On IOU3 (Source Switch)
IOU3(config)# vlan 200
IOU3(config-vlan)# name RSPAN-VLAN
IOU3(config-vlan)# remote-span
IOU3(config-vlan)# exit
```

**Important:** The `remote-span` keyword is **critical** - it designates VLAN 200 as an RSPAN VLAN.

---

#### **Step 2: Configure Trunk Links to Allow RSPAN VLAN**

```cisco
! ──────────────────────────────────────────────────────────
! CONFIGURE TRUNKS - IOU1
! ──────────────────────────────────────────────────────────

IOU1(config)# interface e0/0
IOU1(config-if)# description ** Trunk to IOU2 **
IOU1(config-if)# switchport trunk encapsulation dot1q
IOU1(config-if)# switchport mode trunk
IOU1(config-if)# switchport trunk allowed vlan add 200
IOU1(config-if)# exit

! ──────────────────────────────────────────────────────────
! CONFIGURE TRUNKS - IOU2
! ──────────────────────────────────────────────────────────

IOU2(config)# interface e0/0
IOU2(config-if)# description ** Trunk to IOU1 **
IOU2(config-if)# switchport trunk encapsulation dot1q
IOU2(config-if)# switchport mode trunk
IOU2(config-if)# switchport trunk allowed vlan add 200
IOU2(config-if)# exit

IOU2(config)# interface e0/1
IOU2(config-if)# description ** Trunk to IOU3 **
IOU2(config-if)# switchport trunk encapsulation dot1q
IOU2(config-if)# switchport mode trunk
IOU2(config-if)# switchport trunk allowed vlan add 200
IOU2(config-if)# exit

! ──────────────────────────────────────────────────────────
! CONFIGURE TRUNKS - IOU3
! ──────────────────────────────────────────────────────────

IOU3(config)# interface e0/1
IOU3(config-if)# description ** Trunk to IOU2 **
IOU3(config-if)# switchport trunk encapsulation dot1q
IOU3(config-if)# switchport mode trunk
IOU3(config-if)# switchport trunk allowed vlan add 200
IOU3(config-if)# exit
```

---

#### **Step 3: Configure Source RSPAN Session (IOU3)**

```cisco
! ──────────────────────────────────────────────────────────
! RSPAN SOURCE CONFIGURATION - IOU3
! ──────────────────────────────────────────────────────────

IOU3(config)# monitor session 1 source interface e0/2
IOU3(config)# monitor session 1 source interface e0/3

! Set RSPAN VLAN as destination (key difference from local SPAN)
IOU3(config)# monitor session 1 destination remote vlan 200

IOU3(config)# end
IOU3# copy running-config startup-config
```

**Key Point:** Destination is `remote vlan 200` instead of a physical interface.

---

#### **Step 4: Configure Destination RSPAN Session (IOU1)**

```cisco
! ──────────────────────────────────────────────────────────
! RSPAN DESTINATION CONFIGURATION - IOU1
! ──────────────────────────────────────────────────────────

! Source is RSPAN VLAN 200
IOU1(config)# monitor session 2 source remote vlan 200

! Destination is analyzer port
IOU1(config)# monitor session 2 destination interface e0/3

IOU1(config)# end
IOU1# copy running-config startup-config
```

**Key Point:** Source is `remote vlan 200` instead of a physical interface.

---

#### **Step 5: Verify RSPAN Configuration**

```cisco
! ──────────────────────────────────────────────────────────
! VERIFY RSPAN - IOU3 (Source)
! ──────────────────────────────────────────────────────────

IOU3# show monitor session 1

Session 1
---------
Type                   : Remote Source Session
Source Ports           :
    Both               : Et0/2,Et0/3
Destination RSPAN VLAN : 200

! ──────────────────────────────────────────────────────────
! VERIFY RSPAN - IOU1 (Destination)
! ──────────────────────────────────────────────────────────

IOU1# show monitor session 2

Session 2
---------
Type                   : Remote Destination Session
Source RSPAN VLAN      : 200
Destination Ports      : Et0/3
    Encapsulation      : Native
          Ingress      : Disabled

! ──────────────────────────────────────────────────────────
! VERIFY RSPAN VLAN
! ──────────────────────────────────────────────────────────

! On all switches
IOU1# show vlan id 200

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
200  RSPAN-VLAN                       active
     RSPAN                            ← Indicates RSPAN VLAN

! Verify RSPAN VLAN on trunks
IOU1# show interfaces trunk

Port        Mode             Encapsulation  Status        Native vlan
Et0/0       on               802.1q         trunking      1

Port        Vlans allowed on trunk
Et0/0       1,200                          ← VLAN 200 allowed

Port        Vlans allowed and active in management domain
Et0/0       1,200                          ← VLAN 200 active
```

---

## ✅ Traffic Verification

### Local SPAN Traffic Verification

#### **Step 1: Start Wireshark on Analyzer**

```bash
# On Analyzer machine (192.168.1.100)

# Start Wireshark
sudo wireshark &

# Or use tcpdump
sudo tcpdump -i eth0 -w span_capture.pcap
```

---

#### **Step 2: Generate Telnet Traffic (R1 to R2)**

```cisco
! ──────────────────────────────────────────────────────────
! GENERATE TEST TRAFFIC - R1
! ──────────────────────────────────────────────────────────

R1# telnet 192.168.1.2

Trying 192.168.1.2 ... Open

User Access Verification

Username: admin
Password: ******

R2> show ip interface brief
R2> exit

! Generate ICMP traffic
R1# ping 192.168.1.2 repeat 100

! Generate continuous traffic
R1# ping 192.168.1.2 repeat 10000
```

---

#### **Step 3: Verify Traffic on Analyzer**

On Wireshark:
- **Filter:** `ip.addr == 192.168.1.1 || ip.addr == 192.168.1.2`
- **Expected:** Telnet (TCP port 23), ICMP packets
- **Verify:** Both directions (R1→R2 and R2→R1)

Expected Wireshark Output:
```
No.   Time     Source          Destination     Protocol  Info
1     0.000    192.168.1.1     192.168.1.2     TCP       54321 → 23 [SYN]
2     0.001    192.168.1.2     192.168.1.1     TCP       23 → 54321 [SYN, ACK]
3     0.002    192.168.1.1     192.168.1.2     TCP       54321 → 23 [ACK]
4     0.010    192.168.1.1     192.168.1.2     TELNET    Data
5     0.011    192.168.1.2     192.168.1.1     TELNET    Data
```

---

### RSPAN Traffic Verification

#### **Step 1: Start Wireshark on Analyzer**

```bash
# Same as local SPAN
sudo wireshark &
```

---

#### **Step 2: Generate Telnet Traffic (R3 to R4)**

```cisco
! ──────────────────────────────────────────────────────────
! GENERATE TEST TRAFFIC - R3
! ──────────────────────────────────────────────────────────

R3# telnet 192.168.1.4

Trying 192.168.1.4 ... Open

User Access Verification

Username: admin
Password: ******

R4> show version
R4> exit

! Generate ICMP traffic
R3# ping 192.168.1.4 repeat 100
```

---

#### **Step 3: Verify Traffic on Analyzer**

On Wireshark:
- **Filter:** `ip.addr == 192.168.1.3 || ip.addr == 192.168.1.4`
- **Expected:** Telnet (TCP port 23), ICMP packets
- **Verify:** Traffic from **remote switch IOU3** appears

Expected Wireshark Output:
```
No.   Time     Source          Destination     Protocol  Info
1     0.000    192.168.1.3     192.168.1.4     TCP       54321 → 23 [SYN]
2     0.001    192.168.1.4     192.168.1.3     TCP       23 → 54321 [SYN, ACK]
3     0.002    192.168.1.3     192.168.1.4     TCP       54321 → 23 [ACK]
4     0.010    192.168.1.3     192.168.1.4     TELNET    Data
5     0.011    192.168.1.4     192.168.1.3     TELNET    Data
```

**Success Indicator:** Traffic from R3/R4 (remote switch) appears on Analyzer connected to IOU1.

---

## 📝 Complete Configuration Examples

### Example 1: Complete Local SPAN Configuration

```cisco
! ──────────────────────────────────────────────────────────
! COMPLETE LOCAL SPAN CONFIGURATION - IOU1
! ──────────────────────────────────────────────────────────

hostname IOU1

! Configure interfaces
interface Ethernet0/1
 description ** R1 - Source **
 switchport mode access
 no shutdown

interface Ethernet0/2
 description ** R2 - Source **
 switchport mode access
 no shutdown

interface Ethernet0/3
 description ** Analyzer - SPAN Destination **
 ! No switchport config needed - becomes monitoring port
 no shutdown

! Configure SPAN session
monitor session 1 source interface e0/1 , e0/2
monitor session 1 destination interface e0/3

end
copy running-config startup-config
```

---

### Example 2: Complete RSPAN Configuration (All Switches)

```cisco
! ──────────────────────────────────────────────────────────
! COMPLETE RSPAN CONFIGURATION
! ──────────────────────────────────────────────────────────

! ============================================================
! IOU3 - SOURCE SWITCH
! ============================================================

hostname IOU3

! Create RSPAN VLAN
vlan 200
 name RSPAN-VLAN
 remote-span

! Configure source interfaces
interface Ethernet0/2
 description ** R4 - RSPAN Source **
 switchport mode access
 no shutdown

interface Ethernet0/3
 description ** R3 - RSPAN Source **
 switchport mode access
 no shutdown

! Configure trunk
interface Ethernet0/1
 description ** Trunk to IOU2 **
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan add 200
 no shutdown

! Configure RSPAN source session
monitor session 1 source interface e0/2 , e0/3
monitor session 1 destination remote vlan 200

end
copy running-config startup-config

! ============================================================
! IOU2 - INTERMEDIATE SWITCH
! ============================================================

hostname IOU2

! Create RSPAN VLAN
vlan 200
 name RSPAN-VLAN
 remote-span

! Configure trunks
interface Ethernet0/0
 description ** Trunk to IOU1 **
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan add 200
 no shutdown

interface Ethernet0/1
 description ** Trunk to IOU3 **
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan add 200
 no shutdown

end
copy running-config startup-config

! ============================================================
! IOU1 - DESTINATION SWITCH
! ============================================================

hostname IOU1

! Create RSPAN VLAN
vlan 200
 name RSPAN-VLAN
 remote-span

! Configure analyzer port
interface Ethernet0/3
 description ** Analyzer - RSPAN Destination **
 no shutdown

! Configure trunk
interface Ethernet0/0
 description ** Trunk to IOU2 **
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan add 200
 no shutdown

! Configure RSPAN destination session
monitor session 2 source remote vlan 200
monitor session 2 destination interface e0/3

end
copy running-config startup-config
```

---

## ✅ Verification Commands

### SPAN Verification Commands

```cisco
! ──────────────────────────────────────────────────────────
! COMPREHENSIVE SPAN VERIFICATION
! ──────────────────────────────────────────────────────────

! Show all monitor sessions
IOU1# show monitor

Session 1
---------
Type                   : Local Session
Source Ports           :
    Both               : Et0/1,Et0/2
Destination Ports      : Et0/3

! Show specific session
IOU1# show monitor session 1

! Show detailed session info
IOU1# show monitor session 1 detail

! Show destination port status
IOU1# show interfaces e0/3 status

Port      Name               Status       Vlan       Duplex  Speed Type
Et0/3     Analyzer           monitoring   1          auto    auto  unknown

! Verify configuration
IOU1# show running-config | include monitor

monitor session 1 source interface Et0/1
monitor session 1 source interface Et0/2
monitor session 1 destination interface Et0/3
```

---

### RSPAN Verification Commands

```cisco
! ──────────────────────────────────────────────────────────
! COMPREHENSIVE RSPAN VERIFICATION
! ──────────────────────────────────────────────────────────

! Verify RSPAN VLAN (on all switches)
IOU1# show vlan id 200

VLAN Name                             Status    Ports
---- -------------------------------- --------- -----------
200  RSPAN-VLAN                       active
     RSPAN                            ← Must show RSPAN

! Verify source session (IOU3)
IOU3# show monitor session 1

Session 1
---------
Type                   : Remote Source Session
Source Ports           :
    Both               : Et0/2,Et0/3
Destination RSPAN VLAN : 200          ← Key indicator

! Verify destination session (IOU1)
IOU1# show monitor session 2

Session 2
---------
Type                   : Remote Destination Session
Source RSPAN VLAN      : 200          ← Key indicator
Destination Ports      : Et0/3

! Verify RSPAN VLAN on trunks
IOU1# show interfaces trunk | include 200
Et0/0       1,200
Et0/0       1,200

! Verify all monitor sessions
IOU1# show monitor

! Check RSPAN VLAN configuration
IOU1# show running-config vlan 200

vlan 200
 name RSPAN-VLAN
 remote-span              ← Must be present
```

---

### Cleanup Commands

```cisco
! ──────────────────────────────────────────────────────────
! REMOVE SPAN/RSPAN CONFIGURATION
! ──────────────────────────────────────────────────────────

! Remove specific SPAN session
IOU1(config)# no monitor session 1

! Remove all monitor sessions
IOU1(config)# no monitor session all

! Remove RSPAN VLAN (after removing sessions)
IOU1(config)# no vlan 200

! Verify removal
IOU1# show monitor
! Should show no sessions

! Verify port returned to normal
IOU1# show interfaces e0/3 status
! Should NOT show "monitoring"
```

---

## 🔍 Troubleshooting

### Common Issues and Solutions

#### **Issue 1: No Traffic Captured on Analyzer**

**Symptoms:**
- Wireshark shows no packets
- SPAN/RSPAN configured correctly

**Diagnosis:**
```cisco
! Check session status
IOU1# show monitor session 1

! Verify destination port is up
IOU1# show interfaces e0/3 status

! Check source ports have traffic
IOU1# show interfaces e0/1 counters
```

**Solutions:**
```cisco
! 1. Verify session is active
IOU1# show monitor session 1 detail

! 2. Check Analyzer network configuration
# On Analyzer:
sudo ifconfig eth0 up
sudo tcpdump -i eth0

! 3. Generate test traffic
R1# ping 192.168.1.2

! 4. Verify direction (rx, tx, both)
IOU1(config)# monitor session 1 source interface e0/1 both
```

---

#### **Issue 2: RSPAN Traffic Not Crossing Switches**

**Symptoms:**
- Local SPAN works
- RSPAN doesn't capture remote traffic

**Diagnosis:**
```cisco
! Check RSPAN VLAN exists on all switches
IOU1# show vlan id 200
IOU2# show vlan id 200
IOU3# show vlan id 200

! Verify remote-span keyword
IOU1# show running-config vlan 200
! Must show: remote-span

! Check trunk allows VLAN 200
IOU1# show interfaces trunk | include 200
```

**Solutions:**
```cisco
! 1. Add remote-span keyword
IOU1(config)# vlan 200
IOU1(config-vlan)# remote-span

! 2. Allow VLAN 200 on trunks
IOU1(config)# interface e0/0
IOU1(config-if)# switchport trunk allowed vlan add 200

! 3. Verify VLAN active on all switches
IOU1# show vlan brief | include 200

! 4. Check intermediate switches have RSPAN VLAN
IOU2# show vlan id 200
```

---

#### **Issue 3: Destination Port Not in Monitoring Mode**

**Symptoms:**
- Port configured but not showing "monitoring"

**Diagnosis:**
```cisco
! Check port status
IOU1# show interfaces e0/3 status

Port      Name               Status       Vlan       Duplex  Speed Type
Et0/3     Analyzer           connected    1          auto    auto  unknown
                             ↑
                       Should say "monitoring"
```

**Solution:**
```cisco
! Re-configure session
IOU1(config)# no monitor session 1
IOU1(config)# monitor session 1 source interface e0/1 , e0/2
IOU1(config)# monitor session 1 destination interface e0/3

! Verify
IOU1# show interfaces e0/3 status
```

---

#### **Issue 4: SPAN Session Limit Reached**

**Symptoms:**
- Cannot create new SPAN session
- Error: "Maximum sessions reached"

**Diagnosis:**
```cisco
! Check existing sessions
IOU1# show monitor

! Platform limits (varies):
! - 2 local SPAN sessions
! - 2 RSPAN source sessions
! - 2 RSPAN destination sessions
```

**Solution:**
```cisco
! Remove unused sessions
IOU1(config)# no monitor session 1

! Or remove all
IOU1(config)# no monitor session all
```

---

## 📋 Best Practices

### ✅ Configuration Best Practices

1. **Use descriptive names**
   ```cisco
   interface e0/3
     description ** Analyzer - SPAN Destination **
   ```

2. **Document SPAN sessions**
   ```
   ! Session 1: R1/R2 monitoring (Local SPAN)
   ! Session 2: R3/R4 monitoring (RSPAN)
   ```

3. **Use dedicated RSPAN VLAN**
   - Don't use VLAN 1
   - Use high VLAN ID (e.g., 200-300)
   - No user traffic

4. **Monitor specific interfaces**
   - Don't monitor entire switch
   - Select critical interfaces only
   - Reduces performance impact

5. **Set appropriate direction**
   ```cisco
   ! Monitor both directions for full visibility
   monitor session 1 source interface e0/1 both
   ```

---

### ✅ Security Best Practices

1. **Restrict analyzer access**
   - Place analyzer on isolated network
   - Use VLANs for segmentation
   - Control physical access

2. **Encrypt captured traffic**
   - Use SSH for remote analysis
   - Encrypt storage of captures
   - Protect sensitive data

3. **Audit SPAN usage**
   - Document who has access
   - Log configuration changes
   - Review regularly

4. **Disable when not needed**
   ```cisco
   ! Remove SPAN when done
   IOU1(config)# no monitor session 1
   ```

---

### ✅ Operational Best Practices

1. **Test before production**
   - Verify in lab first
   - Check performance impact
   - Validate captures

2. **Monitor switch CPU**
   ```cisco
   ! Check CPU usage
   IOU1# show processes cpu
   ```

3. **Rotate log files**
   - Don't fill analyzer disk
   - Implement log rotation
   - Archive important captures

4. **Document configuration**
   - Which ports are monitored
   - Session numbers
   - RSPAN VLAN ID
   - Analyzer IP

---

## 📚 CCNP SCOR Exam Topics

This lab covers the following **CCNP SCOR 350-701** exam objectives:

### 4.0 Visibility and Enforcement (20%)

#### 4.4 Configure and verify network telemetry

**Specifically:**
- ✅ **4.4.b SPAN/RSPAN** ⭐ **HIGH PRIORITY**

---

### Exam Topic Breakdown

| Topic | Exam Weight | Lab Coverage | Importance |
|-------|-------------|--------------|------------|
| **SPAN Concept** | HIGH | ✅ Complete | CRITICAL |
| **RSPAN Concept** | HIGH | ✅ Complete | CRITICAL |
| **SPAN Configuration** | HIGH | ✅ Complete | CRITICAL |
| **RSPAN Configuration** | HIGH | ✅ Complete | CRITICAL |
| **Verification** | HIGH | ✅ Complete | CRITICAL |
| **Troubleshooting** | MEDIUM | ✅ Complete | IMPORTANT |

---

### Exam Preparation Checklist

**Configuration Skills:**
- [ ] Configure local SPAN session
- [ ] Configure RSPAN VLAN
- [ ] Configure RSPAN source session
- [ ] Configure RSPAN destination session
- [ ] Configure trunk links for RSPAN

**Verification Skills:**
- [ ] `show monitor`
- [ ] `show monitor session <number>`
- [ ] `show vlan id <vlan>`
- [ ] `show interfaces trunk`

**Conceptual Understanding:**
- [ ] Difference between SPAN and RSPAN
- [ ] RSPAN VLAN requirements
- [ ] SPAN session limits
- [ ] When to use SPAN vs RSPAN
- [ ] Traffic direction (rx, tx, both)

---

## 📖 Additional Resources

### Official Cisco Documentation

- [SPAN and RSPAN Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swspan.html)
- [CCNP Security SCOR 350-701 Official Cert Guide](https://www.ciscopress.com/store/ccnp-security-securing-networks-with-cisco-firepower-9780136595380)

### Traffic Analysis Tools

- **Wireshark** - https://www.wireshark.org/
- **tcpdump** - https://www.tcpdump.org/
- **SolarWinds** - https://www.solarwinds.com/

---

## ⚠️ Legal Disclaimer

Educational use only for CCNP SCOR 350-701 exam preparation.

**License:** Educational Use  
**Copyright:** © 2025 CCNP Security Lab Series

---

## 🎯 Key Takeaways

1. ✅ **SPAN = Local** port mirroring on same switch
2. ✅ **RSPAN = Remote** port mirroring across switches
3. ✅ **RSPAN requires special VLAN** with `remote-span` keyword
4. ✅ **Destination port becomes dedicated** monitoring port
5. ✅ **Three directions:** rx, tx, both
6. ✅ **Use for security monitoring** - IDS/IPS, Wireshark
7. ✅ **Maximum 2 sessions** per switch (platform dependent)
8. ✅ **RSPAN VLAN must be on all switches** in path

---

**Good luck with your CCNP SCOR 350-701 exam! 🚀**
