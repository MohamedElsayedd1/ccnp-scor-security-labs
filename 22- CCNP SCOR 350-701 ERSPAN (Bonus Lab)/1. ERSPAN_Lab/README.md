# CCNP SCOR 350-701 - ERSPAN (Encapsulated Remote SPAN) Bonus Lab

[![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-blue)](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)
[![License](https://img.shields.io/badge/License-Educational-green.svg)](LICENSE)
[![Lab Status](https://img.shields.io/badge/Lab-Verified-success.svg)](README.md)
[![Topic](https://img.shields.io/badge/Topic-ERSPAN%20Monitoring-purple.svg)](README.md)

> **Advanced guide to Cisco ERSPAN (Encapsulated Remote SPAN) for Layer 3 traffic mirroring across routed networks using GRE encapsulation - CCNP Security SCOR 350-701 certification**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Topology](#lab-topology)
- [Lab Objective](#lab-objective)
- [Understanding ERSPAN](#understanding-erspan)
- [ERSPAN vs SPAN vs RSPAN](#erspan-vs-span-vs-rspan)
- [ERSPAN Configuration](#erspan-configuration)
  - [Source Configuration (CSR-2)](#source-configuration-csr-2)
  - [Destination Configuration (CSR-1)](#destination-configuration-csr-1)
- [Verification Commands](#verification-commands)
- [Traffic Testing](#traffic-testing)
- [Complete Configuration Examples](#complete-configuration-examples)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [CCNP SCOR Exam Topics](#ccnp-scor-exam-topics)
- [Additional Resources](#additional-resources)

---

## 🔍 Overview

This repository provides a comprehensive **bonus lab** for implementing **ERSPAN (Encapsulated Remote SPAN)** for advanced network traffic monitoring. ERSPAN extends SPAN capabilities by allowing traffic mirroring **across Layer 3 networks** using **GRE encapsulation**.

### What You'll Learn

✅ **ERSPAN fundamentals** - Layer 3 traffic mirroring  
✅ **GRE encapsulation** for SPAN traffic  
✅ **ERSPAN source** configuration  
✅ **ERSPAN destination** configuration  
✅ **ERSPAN session IDs** and matching  
✅ **IP addressing** for GRE tunnels  
✅ **Verification** and troubleshooting  
✅ **Advanced monitoring** use cases  

### Why ERSPAN?

| Feature | Benefit |
|---------|---------|
| **Layer 3 Capable** | Works across routed networks |
| **No VLAN Required** | Unlike RSPAN, no special VLAN needed |
| **Flexible Topology** | Source and destination can be anywhere |
| **GRE Encapsulation** | Standard protocol for tunneling |
| **Scalable** | Multiple sessions supported |
| **Security** | Can encrypt with IPsec |

### Use Cases

- 🔍 **Remote security monitoring** - IDS/IPS in different locations
- 🌐 **Multi-site analysis** - Centralized analyzer for distributed network
- 🔒 **DMZ monitoring** - Monitor traffic across security zones
- 📊 **Cloud monitoring** - Monitor traffic to/from cloud resources
- 🏢 **Data center** - Monitor traffic across different racks/pods

---

## 🌐 Lab Topology

![Network Topology](topology.png)

### Topology Overview

```
┌────────────────────────────────────────────────────────────────┐
│                    ERSPAN Lab Topology                         │
└────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────┐
                    │      CSR-1          │
                    │  (Destination)      │
                    │  30.0.0.1/24        │
                    └──────────┬──────────┘
                               │ Gi1
                               │ 30.0.0.1/24
                               │
                    ┌──────────┴──────────┐
                    │                     │
                    │   Routed Network    │
                    │   (Layer 3)         │
                    │   30.0.0.0/24       │
                    │                     │
                    └──────────┬──────────┘
                               │ Gi1
                               │ 30.0.0.2/24
                    ┌──────────┴──────────┐
                    │      CSR-2          │
                    │    (Source)         │
                    │  30.0.0.2/24        │
                    └────┬──────────┬─────┘
                         │          │
                    Gi2  │          │ Gi3 (Analyzer)
                 (Source)│          │
                         │          │
                         │          └──────► Wireshark/IDS
                         │
                         └──────► Monitored Traffic


ERSPAN Flow:
1. Traffic enters/exits CSR-2 Gi2 (Source Interface)
2. CSR-2 copies traffic
3. CSR-2 encapsulates in GRE tunnel (30.0.0.2 → 30.0.0.1)
4. Packet travels over Layer 3 network
5. CSR-1 receives GRE packet
6. CSR-1 decapsulates and sends to Gi3 (Analyzer)
7. Analyzer captures original traffic
```

### Device Details

| Device | Role | Interface | IP Address | Description |
|--------|------|-----------|------------|-------------|
| **CSR-2** | ERSPAN Source | Gi1 | 30.0.0.2/24 | WAN/Uplink interface |
| **CSR-2** | Source | Gi2 | - | Monitored interface |
| **CSR-2** | Optional | Gi3 | - | Local network |
| **CSR-1** | ERSPAN Destination | Gi1 | 30.0.0.1/24 | WAN/Uplink interface |
| **CSR-1** | Destination | Gi3 | - | Analyzer connection |
| **Analyzer** | Traffic Capture | eth0 | - | Wireshark/IDS |

### ERSPAN Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| **ERSPAN Session ID** | 1 | Matches source and destination |
| **Source IP** | 30.0.0.2 | CSR-2 origin IP (GRE source) |
| **Destination IP** | 30.0.0.1 | CSR-1 IP (GRE destination) |
| **Protocol** | GRE | Generic Routing Encapsulation |
| **Monitored Interface** | CSR-2 Gi2 | Source of mirrored traffic |
| **Output Interface** | CSR-1 Gi3 | Sends to analyzer |

---

## 🎯 Lab Objective

![Lab Objective](objective.png)

### Primary Objective

**Configure ERSPAN to mirror traffic from CSR-2 Gi2 to an analyzer connected to CSR-1 Gi3**

### Specific Goals

1. ✅ **Configure CSR-2** as ERSPAN source
   - Monitor interface Gi2 (both directions)
   - Set ERSPAN ID: 1
   - Set destination IP: 30.0.0.1
   - Set origin IP: 30.0.0.2

2. ✅ **Configure CSR-1** as ERSPAN destination
   - Set ERSPAN ID: 1 (match source)
   - Set source IP: 30.0.0.2 (match CSR-2 origin)
   - Output to Gi3 (analyzer)

3. ✅ **Verify ERSPAN** operation
   - Check session status
   - Verify GRE tunnel
   - Capture traffic on analyzer

### Success Criteria

- ✅ ERSPAN sessions active on both routers
- ✅ GRE packets visible between 30.0.0.2 and 30.0.0.1
- ✅ Original traffic visible on CSR-1 Gi3
- ✅ Analyzer captures traffic from CSR-2 Gi2

---

## 🔍 Understanding ERSPAN

### What is ERSPAN?

**ERSPAN (Encapsulated Remote SPAN)** is an advanced SPAN technology that uses **GRE (Generic Routing Encapsulation)** to tunnel mirrored traffic across **Layer 3 routed networks**.

### ERSPAN Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                  ERSPAN Architecture                           │
└────────────────────────────────────────────────────────────────┘

Source Router (CSR-2)
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  Gi2 (Monitored Interface)                              │
│    │                                                     │
│    ├──► Original Traffic Flow ──► Destination           │
│    │                                                     │
│    └──► ERSPAN Engine                                   │
│            │                                             │
│            ├─► Copy Traffic                              │
│            │                                             │
│            ├─► Add ERSPAN Header (Session ID 1)          │
│            │                                             │
│            ├─► Encapsulate in GRE                        │
│            │   Outer IP: 30.0.0.2 → 30.0.0.1            │
│            │   Protocol: 47 (GRE)                        │
│            │                                             │
│            └─► Send over Layer 3 network                 │
│                       │                                  │
└───────────────────────┼──────────────────────────────────┘
                        │
                        ▼ GRE Packet (IP Protocol 47)
                        
                 Layer 3 Network
                 (Routers/Switches)
                 
                        │
                        ▼
                        
Destination Router (CSR-1)
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  Gi1 Receives GRE Packet                                │
│    │                                                     │
│    └──► ERSPAN Engine                                   │
│            │                                             │
│            ├─► Match ERSPAN ID (1)                       │
│            │                                             │
│            ├─► Match Source IP (30.0.0.2)                │
│            │                                             │
│            ├─► Decapsulate GRE                           │
│            │                                             │
│            ├─► Remove ERSPAN Header                      │
│            │                                             │
│            ├─► Extract Original Traffic                  │
│            │                                             │
│            └─► Forward to Gi3 (Analyzer) ───────────────►│
│                                                         │
└─────────────────────────────────────────────────────────┘
                                                           │
                                                           ▼
                                                    ┌──────────────┐
                                                    │   Analyzer   │
                                                    │  Wireshark   │
                                                    └──────────────┘
```

### ERSPAN Packet Format

```
┌────────────────────────────────────────────────────────────────┐
│                  ERSPAN Packet Structure                       │
└────────────────────────────────────────────────────────────────┘

Original Packet (on CSR-2 Gi2):
┌──────────────┬──────────────┬─────────────┐
│ Ethernet Hdr │   IP Header  │  Payload    │
└──────────────┴──────────────┴─────────────┘

ERSPAN Encapsulated Packet (in transit):
┌──────────────┬──────────────┬──────────────┬──────────────┬──────────────┬─────────────┐
│ Ethernet Hdr │ Outer IP Hdr │  GRE Header  │ ERSPAN Header│ Original Pkt │  Payload    │
│              │ 30.0.0.2 →   │ Protocol 47  │ Session ID 1 │ (complete)   │             │
│              │ 30.0.0.1     │              │              │              │             │
└──────────────┴──────────────┴──────────────┴──────────────┴──────────────┴─────────────┘

Received at Analyzer (CSR-1 Gi3):
┌──────────────┬──────────────┬─────────────┐
│ Ethernet Hdr │   IP Header  │  Payload    │
│ (Original Packet Restored)                │
└──────────────┴──────────────┴─────────────┘
```

### ERSPAN Versions

| Version | Description | Features |
|---------|-------------|----------|
| **ERSPAN Type II** | Standard version | Basic ERSPAN, Session ID |
| **ERSPAN Type III** | Enhanced version | Timestamp, sequence number, hardware metadata |

This lab uses **ERSPAN Type II** (standard).

---

## 📊 ERSPAN vs SPAN vs RSPAN

### Comparison Table

| Feature | SPAN | RSPAN | ERSPAN |
|---------|------|-------|--------|
| **Layer** | Layer 2 | Layer 2 | Layer 3 |
| **Scope** | Single switch | Multiple switches (same L2 domain) | Any routable network |
| **Transport** | Direct port copy | VLAN over trunk | GRE tunnel |
| **Special VLAN** | No | Yes (RSPAN VLAN) | No |
| **Routing** | No | No | Yes |
| **Distance** | Limited | Limited (L2 domain) | Unlimited (routable) |
| **Overhead** | Minimal | VLAN tag | GRE + ERSPAN headers |
| **Configuration** | Simple | Medium | Advanced |
| **Use Case** | Local monitoring | Campus monitoring | WAN/Internet monitoring |
| **Security** | None | None | Can use IPsec |

### When to Use ERSPAN

**Use ERSPAN when:**
- ✅ Source and destination are on **different Layer 3 networks**
- ✅ **Routing** is required between source and destination
- ✅ **WAN/Internet** separates source and analyzer
- ✅ Need **flexible topology** (not constrained by L2)
- ✅ Want to **centralize monitoring** across sites
- ✅ Need to **monitor cloud** or remote locations

**Don't use ERSPAN when:**
- ❌ Source and destination on same switch (use SPAN)
- ❌ Same Layer 2 domain (use RSPAN)
- ❌ Simplicity is priority (SPAN/RSPAN easier)

---

## ⚙️ ERSPAN Configuration

### Configuration Overview

ERSPAN configuration requires **two routers**:

1. **Source Router (CSR-2)**: Captures and encapsulates traffic
2. **Destination Router (CSR-1)**: Decapsulates and forwards to analyzer

---

## 🔧 Source Configuration (CSR-2)

### Step-by-Step Source Configuration

```cisco
! ──────────────────────────────────────────────────────────
! ERSPAN SOURCE CONFIGURATION - CSR-2
! ──────────────────────────────────────────────────────────

CSR-2# configure terminal

! Step 1: Create ERSPAN source session
CSR-2(config)# monitor session 1 type erspan-source
CSR-2(config-mon-erspan-src)# 

! Step 2: Define source interface to monitor
CSR-2(config-mon-erspan-src)# source interface GigabitEthernet2 both
!                                                           │    │
!                              Interface to monitor ────────┘    │
!                              Direction (rx/tx/both) ───────────┘

! Step 3: Configure destination parameters
CSR-2(config-mon-erspan-src)# destination
CSR-2(config-mon-erspan-src-dst)# 

! Set ERSPAN session ID (must match on destination)
CSR-2(config-mon-erspan-src-dst)# erspan-id 1

! Set destination IP address (CSR-1)
CSR-2(config-mon-erspan-src-dst)# ip address 30.0.0.1

! Set origin IP address (this router - source of GRE)
CSR-2(config-mon-erspan-src-dst)# origin ip address 30.0.0.2

! Enable the session
CSR-2(config-mon-erspan-src-dst)# no shutdown

! Exit configuration
CSR-2(config-mon-erspan-src-dst)# end

! Save configuration
CSR-2# write memory
```

### Source Configuration Breakdown

| Parameter | Value | Description |
|-----------|-------|-------------|
| **Session Type** | `erspan-source` | Marks this as source session |
| **Source Interface** | `Gi2` | Interface to monitor |
| **Direction** | `both` | Monitor ingress + egress |
| **ERSPAN ID** | `1` | Session identifier (1-1023) |
| **Destination IP** | `30.0.0.1` | CSR-1 IP (where to send GRE) |
| **Origin IP** | `30.0.0.2` | CSR-2 IP (source of GRE tunnel) |
| **State** | `no shutdown` | Enable the session |

### Source Direction Options

```cisco
! Monitor both directions (default - recommended)
source interface GigabitEthernet2 both

! Monitor receive only (ingress)
source interface GigabitEthernet2 rx

! Monitor transmit only (egress)
source interface GigabitEthernet2 tx
```

---

## 🔧 Destination Configuration (CSR-1)

### Step-by-Step Destination Configuration

```cisco
! ──────────────────────────────────────────────────────────
! ERSPAN DESTINATION CONFIGURATION - CSR-1
! ──────────────────────────────────────────────────────────

CSR-1# configure terminal

! Step 1: Create ERSPAN destination session
CSR-1(config)# monitor session 1 type erspan-destination
CSR-1(config-mon-erspan-dst)# 

! Step 2: Define local destination interface (to analyzer)
CSR-1(config-mon-erspan-dst)# destination interface GigabitEthernet3
!                                                   │
!                   Interface to analyzer ─────────┘

! Step 3: Configure source parameters (must match CSR-2)
CSR-1(config-mon-erspan-dst)# source
CSR-1(config-mon-erspan-dst-src)# 

! Set ERSPAN session ID (must match source)
CSR-1(config-mon-erspan-dst-src)# erspan-id 1

! Set source IP address (CSR-2 - who sends GRE)
CSR-1(config-mon-erspan-dst-src)# ip address 30.0.0.2

! Enable the session
CSR-1(config-mon-erspan-dst-src)# no shutdown

! Exit configuration
CSR-1(config-mon-erspan-dst-src)# end

! Save configuration
CSR-1# write memory
```

### Destination Configuration Breakdown

| Parameter | Value | Description |
|-----------|-------|-------------|
| **Session Type** | `erspan-destination` | Marks this as destination session |
| **Destination Interface** | `Gi3` | Interface to analyzer |
| **ERSPAN ID** | `1` | Must match source (CSR-2) |
| **Source IP** | `30.0.0.2` | CSR-2 IP (who sends GRE) |
| **State** | `no shutdown` | Enable the session |

### Critical Matching Parameters

**These MUST match between source and destination:**

| Parameter | CSR-2 (Source) | CSR-1 (Destination) | Must Match? |
|-----------|----------------|---------------------|-------------|
| **ERSPAN ID** | 1 | 1 | ✅ YES |
| **Origin IP** | 30.0.0.2 | - | - |
| **Destination IP** | 30.0.0.1 | - | - |
| **Source IP** | - | 30.0.0.2 | ✅ YES (matches origin) |

**Mismatch = ERSPAN will not work!**

---

## ✅ Verification Commands

![CSR-2 Verification](verify-CSR2.png)

### CSR-2 (Source) Verification

```cisco
! ──────────────────────────────────────────────────────────
! VERIFY ERSPAN SOURCE - CSR-2
! ──────────────────────────────────────────────────────────

! Show monitor session details
CSR-2# show monitor session 1

Session 1
---------
Type                     : ERSPAN Source Session
Status                   : Admin Enabled
Source Ports             :
    Both                 : Gi2
Destination IP Address   : 30.0.0.1
Originating IP Address   : 30.0.0.2
ERSPAN ID                : 1

! Show detailed session information
CSR-2# show monitor session 1 detail

Session 1
---------
Type                     : ERSPAN Source Session
Status                   : Admin Enabled
Source Ports             :
    RX Only              : None
    TX Only              : None
    Both                 : Gi2
Destination IP Address   : 30.0.0.1
MTU                      : 1464
Originating IP Address   : 30.0.0.2
ERSPAN ID                : 1
VRF Name                 : 
Destination ERSPAN ID    : 1
IP Precedence            : 0
TTL                      : 255

! Verify source interface status
CSR-2# show interfaces GigabitEthernet2 | include line protocol
GigabitEthernet2 is up, line protocol is up

! Check IP connectivity to destination
CSR-2# ping 30.0.0.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 30.0.0.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/5 ms
```

---

![CSR-1 Verification](verify-CSR1.png)

### CSR-1 (Destination) Verification

```cisco
! ──────────────────────────────────────────────────────────
! VERIFY ERSPAN DESTINATION - CSR-1
! ──────────────────────────────────────────────────────────

! Show monitor session details
CSR-1# show monitor session 1

Session 1
---------
Type                     : ERSPAN Destination Session
Status                   : Admin Enabled
Source IP Address        : 30.0.0.2
Source ERSPAN ID         : 1
Destination Ports        : Gi3

! Show detailed session information
CSR-1# show monitor session 1 detail

Session 1
---------
Type                     : ERSPAN Destination Session
Status                   : Admin Enabled
Source IP Address        : 30.0.0.2
Source ERSPAN ID         : 1
Destination Ports        : Gi3
Destination Port MTU     : 1500

! Verify destination interface status
CSR-1# show interfaces GigabitEthernet3 | include line protocol
GigabitEthernet3 is up, line protocol is up

! Check for GRE packets
CSR-1# show ip traffic | include GRE
  0 encapsulation failed, 0 no route, 0 GRE encapsulated
  245 GRE, 0 IGMP, 0 UDP, 12 ICMP
          ↑ GRE packets received
```

---

### Verify GRE Tunnel

```cisco
! ──────────────────────────────────────────────────────────
! VERIFY GRE TUNNEL TRAFFIC
! ──────────────────────────────────────────────────────────

! On CSR-2 (Source) - Check outgoing GRE
CSR-2# show ip traffic | include GRE
  0 encapsulation failed, 0 no route, 245 GRE encapsulated
                                      ↑ GRE packets sent

! On CSR-1 (Destination) - Check incoming GRE
CSR-1# show ip traffic | include GRE
  245 GRE, 0 IGMP, 0 UDP, 12 ICMP
  ↑ GRE packets received

! Verify IP Protocol 47 (GRE) traffic
CSR-2# show ip access-lists
! (If ACL configured to track GRE)

! Capture GRE packets on transit link
CSR-1# debug ip packet detail
! Look for packets with Protocol 47 (GRE)
! From 30.0.0.2 to 30.0.0.1
```

---

## 🧪 Traffic Testing

### Generate Test Traffic

```cisco
! ──────────────────────────────────────────────────────────
! GENERATE TEST TRAFFIC ON CSR-2
! ──────────────────────────────────────────────────────────

! On CSR-2, generate traffic through Gi2:

! Method 1: Ping through Gi2
CSR-2# ping 8.8.8.8 source GigabitEthernet2
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 8.8.8.8, timeout is 2 seconds:
Packet sent with a source address of <Gi2-IP>
!!!!!
Success rate is 100 percent (5/5)

! Method 2: Generate continuous traffic
CSR-2# ping 8.8.8.8 source Gi2 repeat 1000

! Method 3: Telnet/SSH through Gi2
CSR-2# telnet <remote-host> /source-interface Gi2

! Method 4: HTTP request
CSR-2# copy http://<server>/file ftp:// source-interface Gi2
```

---

### Verify on Analyzer

**On Analyzer (connected to CSR-1 Gi3):**

```bash
# Start Wireshark
sudo wireshark &

# Or use tcpdump
sudo tcpdump -i eth0 -w erspan_capture.pcap

# Filter for ICMP
sudo tcpdump -i eth0 icmp

# Expected output:
# You should see ICMP packets with source IP from CSR-2 Gi2
# Example:
# 10:30:45.123456 IP 192.168.1.1 > 8.8.8.8: ICMP echo request
# 10:30:45.124567 IP 8.8.8.8 > 192.168.1.1: ICMP echo reply

# Verify packets match traffic on CSR-2 Gi2
```

**Wireshark Filters:**
- `icmp` - Show only ICMP traffic
- `ip.src == <Gi2-IP>` - Filter by source IP
- `tcp.port == 23` - Show Telnet traffic
- `gre` - Show GRE packets (if capturing on WAN link)

---

## 📝 Complete Configuration Examples

### Complete Source Configuration (CSR-2)

```cisco
! ──────────────────────────────────────────────────────────
! COMPLETE ERSPAN SOURCE - CSR-2
! ──────────────────────────────────────────────────────────

hostname CSR-2

! Configure IP addressing
interface GigabitEthernet1
 description ** WAN Link to CSR-1 **
 ip address 30.0.0.2 255.255.255.0
 no shutdown

interface GigabitEthernet2
 description ** Monitored Interface - ERSPAN Source **
 ip address 192.168.1.1 255.255.255.0
 no shutdown

! Ensure IP routing is enabled
ip routing

! Configure ERSPAN source session
monitor session 1 type erspan-source
 description ** ERSPAN to CSR-1 **
 source interface GigabitEthernet2 both
 destination
  erspan-id 1
  ip address 30.0.0.1
  origin ip address 30.0.0.2
  no shutdown
 no shutdown

end

! Verify and save
show monitor session 1
write memory
```

---

### Complete Destination Configuration (CSR-1)

```cisco
! ──────────────────────────────────────────────────────────
! COMPLETE ERSPAN DESTINATION - CSR-1
! ──────────────────────────────────────────────────────────

hostname CSR-1

! Configure IP addressing
interface GigabitEthernet1
 description ** WAN Link to CSR-2 **
 ip address 30.0.0.1 255.255.255.0
 no shutdown

interface GigabitEthernet3
 description ** Analyzer Connection - ERSPAN Destination **
 switchport mode access
 ! Note: May be routed or switched port depending on setup
 no shutdown

! Ensure IP routing is enabled
ip routing

! Configure ERSPAN destination session
monitor session 1 type erspan-destination
 description ** ERSPAN from CSR-2 **
 destination interface GigabitEthernet3
 source
  erspan-id 1
  ip address 30.0.0.2
  no shutdown
 no shutdown

end

! Verify and save
show monitor session 1
write memory
```

---

## 🔍 Troubleshooting

### Common Issues and Solutions

#### **Issue 1: No Traffic on Analyzer**

**Symptoms:**
- ERSPAN configured but no packets on analyzer
- Wireshark shows no traffic

**Diagnosis:**
```cisco
! On CSR-2:
CSR-2# show monitor session 1

! Check status:
Status                   : Admin Enabled  ← Should be enabled

! On CSR-1:
CSR-1# show monitor session 1

! Verify interface status:
CSR-1# show interfaces GigabitEthernet3 | include line protocol
GigabitEthernet3 is up, line protocol is up  ← Must be up
```

**Solutions:**
```cisco
! 1. Ensure sessions are enabled
CSR-2(config-mon-erspan-src-dst)# no shutdown
CSR-1(config-mon-erspan-dst-src)# no shutdown

! 2. Verify IP connectivity
CSR-2# ping 30.0.0.1

! 3. Check routing
CSR-2# show ip route 30.0.0.1

! 4. Verify interface is up
CSR-2# show interfaces Gi2 | include protocol
```

---

#### **Issue 2: ERSPAN ID Mismatch**

**Symptoms:**
- Configuration looks correct
- No traffic reaching analyzer

**Diagnosis:**
```cisco
! On CSR-2:
CSR-2# show monitor session 1 | include ERSPAN ID
ERSPAN ID                : 1

! On CSR-1:
CSR-1# show monitor session 1 | include ERSPAN ID
Source ERSPAN ID         : 2  ← MISMATCH!
```

**Solution:**
```cisco
! Ensure both have same ERSPAN ID
! On CSR-2:
CSR-2(config)# monitor session 1 type erspan-source
CSR-2(config-mon-erspan-src)# destination
CSR-2(config-mon-erspan-src-dst)# erspan-id 1

! On CSR-1:
CSR-1(config)# monitor session 1 type erspan-destination
CSR-1(config-mon-erspan-dst)# source
CSR-1(config-mon-erspan-dst-src)# erspan-id 1
```

---

#### **Issue 3: IP Address Mismatch**

**Symptoms:**
- ERSPAN sessions configured
- GRE packets not received

**Diagnosis:**
```cisco
! On CSR-2:
CSR-2# show monitor session 1
Destination IP Address   : 30.0.0.1
Originating IP Address   : 30.0.0.2

! On CSR-1:
CSR-1# show monitor session 1
Source IP Address        : 30.0.0.3  ← WRONG! Should be 30.0.0.2
```

**Solution:**
```cisco
! Fix CSR-1 source IP to match CSR-2 origin IP
CSR-1(config)# monitor session 1 type erspan-destination
CSR-1(config-mon-erspan-dst)# source
CSR-1(config-mon-erspan-dst-src)# ip address 30.0.0.2
```

---

#### **Issue 4: No GRE Packets**

**Symptoms:**
- ERSPAN configured correctly
- No GRE traffic visible

**Diagnosis:**
```cisco
! Check GRE statistics
CSR-2# show ip traffic | include GRE
  0 GRE encapsulated  ← No GRE packets sent!

CSR-1# show ip traffic | include GRE
  0 GRE  ← No GRE packets received
```

**Solutions:**
```cisco
! 1. Check firewall/ACL blocking protocol 47
CSR-2# show ip access-lists
! Ensure ACL doesn't block GRE (IP protocol 47)

! 2. Verify source interface has traffic
CSR-2# show interfaces Gi2 | include packets
  <packets-in>   <packets-out>
! Should show non-zero counters

! 3. Generate test traffic
CSR-2# ping 8.8.8.8 source Gi2 repeat 100

! 4. Check routing table
CSR-2# show ip route 30.0.0.1
```

---

#### **Issue 5: Session Admin Disabled**

**Symptoms:**
- Session configured but not working
- Status shows "Admin Disabled"

**Diagnosis:**
```cisco
CSR-2# show monitor session 1
Status                   : Admin Disabled  ← Problem!
```

**Solution:**
```cisco
! Enable the session
CSR-2(config)# monitor session 1 type erspan-source
CSR-2(config-mon-erspan-src)# destination
CSR-2(config-mon-erspan-src-dst)# no shutdown

! Verify
CSR-2# show monitor session 1 | include Status
Status                   : Admin Enabled  ← Fixed!
```

---

## 📋 Best Practices

### ✅ Configuration Best Practices

1. **Use descriptive session numbers**
   ```cisco
   ! Use session 1 for primary ERSPAN
   ! Use session 2 for backup/alternate
   monitor session 1 type erspan-source
   ```

2. **Document ERSPAN IDs**
   ```
   ERSPAN ID Mapping:
   - ID 1: Production web servers
   - ID 2: DMZ traffic
   - ID 3: Database servers
   ```

3. **Verify IP connectivity first**
   ```cisco
   ! Before configuring ERSPAN
   CSR-2# ping 30.0.0.1
   ! Should succeed
   ```

4. **Use consistent naming**
   ```cisco
   interface Gi2
     description ** ERSPAN Source - Web Traffic **
   
   interface Gi3
     description ** ERSPAN Destination - To Analyzer **
   ```

5. **Enable sessions last**
   ```cisco
   ! Configure all parameters first
   ! Then enable with "no shutdown"
   ```

---

### ✅ Security Best Practices

1. **Encrypt ERSPAN with IPsec**
   ```cisco
   ! Configure IPsec tunnel for GRE
   crypto map ERSPAN-CRYPTO 10 ipsec-isakmp
    set peer 30.0.0.1
    match address ERSPAN-TRAFFIC
   ```

2. **Limit source interfaces**
   - Only monitor necessary interfaces
   - Avoid monitoring all traffic (performance)

3. **Secure analyzer access**
   - Physically secure analyzer
   - Use VLANs/ACLs
   - Encrypt captured data

4. **Monitor ERSPAN sessions**
   - Alert on session state changes
   - Log configuration changes
   - Audit who can configure ERSPAN

---

### ✅ Operational Best Practices

1. **Test incrementally**
   ```
   Step 1: Configure source
   Step 2: Verify source config
   Step 3: Configure destination
   Step 4: Verify destination config
   Step 5: Test end-to-end
   ```

2. **Monitor bandwidth usage**
   ```cisco
   ! Check interface utilization
   CSR-2# show interfaces Gi1 | include rate
   ! ERSPAN adds overhead - monitor WAN usage
   ```

3. **Document architecture**
   ```
   ERSPAN Flow:
   CSR-2 Gi2 → ERSPAN Session 1 → GRE Tunnel → CSR-1 Gi3 → Analyzer
   ```

4. **Plan for MTU**
   ```
   Original packet + GRE header (24 bytes) + ERSPAN header (8 bytes)
   = MTU should be 1500 + 32 = 1532 (or allow fragmentation)
   ```

---

## 📚 CCNP SCOR Exam Topics

This lab covers the following **CCNP SCOR 350-701** exam objectives:

### 4.0 Visibility and Enforcement (20%)

#### 4.4 Configure and verify network telemetry

**Specifically:**
- ✅ **4.4.b ERSPAN** ⭐ **BONUS/ADVANCED**

---

### Exam Topic Breakdown

| Topic | Exam Weight | Lab Coverage | Importance |
|-------|-------------|--------------|------------|
| **ERSPAN Concept** | MEDIUM | ✅ Complete | IMPORTANT |
| **ERSPAN Source** | MEDIUM | ✅ Complete | IMPORTANT |
| **ERSPAN Destination** | MEDIUM | ✅ Complete | IMPORTANT |
| **GRE Encapsulation** | LOW | ✅ Complete | GOOD TO KNOW |
| **Verification** | MEDIUM | ✅ Complete | IMPORTANT |
| **Troubleshooting** | LOW | ✅ Complete | GOOD TO KNOW |

---

### Exam Preparation Checklist

**Configuration Skills:**
- [ ] Configure ERSPAN source session
- [ ] Configure ERSPAN destination session
- [ ] Set ERSPAN ID correctly
- [ ] Configure origin and destination IPs
- [ ] Enable ERSPAN sessions

**Verification Skills:**
- [ ] `show monitor session`
- [ ] `show monitor session detail`
- [ ] Verify GRE traffic
- [ ] Check session status

**Conceptual Understanding:**
- [ ] ERSPAN vs SPAN vs RSPAN
- [ ] GRE encapsulation
- [ ] ERSPAN ID matching
- [ ] IP address requirements
- [ ] Use cases for ERSPAN

---

## 📖 Additional Resources

### Official Cisco Documentation

- [ERSPAN Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/netflow/configuration/xe-16/nf-xe-16-book/cfg-mon-sess-span-rspan.html)
- [CCNP Security SCOR 350-701 Official Cert Guide](https://www.ciscopress.com/store/ccnp-security-securing-networks-with-cisco-firepower-9780136595380)

### Tools

- **Wireshark** - Packet analyzer for captured traffic
- **tcpdump** - Command-line packet capture

### Training Resources

- [INE CCNP Security](https://ine.com/collections/ccnp-security-training)
- [CBT Nuggets CCNP Security](https://www.cbtnuggets.com/certification-playlist/cisco-ccnp-security)

---

## ⚠️ Legal Disclaimer

Educational use only for CCNP SCOR 350-701 exam preparation.

**License:** Educational Use  
**Copyright:** © 2025 CCNP Security Lab Series

---

## 🤝 Contributing

Contributions welcome! Submit pull requests with improvements.

---

## 📊 Lab Statistics

| Metric | Value |
|--------|-------|
| **Difficulty** | Advanced |
| **Time Required** | 2-4 hours |
| **SCOR Exam Relevance** | ⭐⭐⭐ (BONUS) |
| **Technology** | ERSPAN (Layer 3) |

---

## ✅ Completion Checklist

### Setup
- [ ] CSR-2 and CSR-1 connectivity verified
- [ ] IP addressing configured (30.0.0.0/24)
- [ ] Analyzer connected to CSR-1 Gi3

### CSR-2 Configuration
- [ ] ERSPAN source session created
- [ ] Source interface Gi2 configured
- [ ] ERSPAN ID 1 set
- [ ] Destination IP 30.0.0.1 set
- [ ] Origin IP 30.0.0.2 set
- [ ] Session enabled (no shutdown)
- [ ] Configuration saved

### CSR-1 Configuration
- [ ] ERSPAN destination session created
- [ ] Destination interface Gi3 configured
- [ ] ERSPAN ID 1 set (matching source)
- [ ] Source IP 30.0.0.2 set (matching CSR-2 origin)
- [ ] Session enabled (no shutdown)
- [ ] Configuration saved

### Verification
- [ ] Show monitor session on both routers
- [ ] GRE traffic visible
- [ ] Test traffic generated on CSR-2 Gi2
- [ ] Traffic captured on analyzer
- [ ] All verification commands tested
- [ ] Screenshots captured
- [ ] Documentation completed

---

## 🎯 Key Takeaways

1. ✅ **ERSPAN = Layer 3 SPAN** over routed networks
2. ✅ **GRE encapsulation** tunnels mirrored traffic
3. ✅ **ERSPAN ID must match** between source and destination
4. ✅ **IP addresses must align** (origin → destination)
5. ✅ **More overhead than SPAN/RSPAN** (GRE + ERSPAN headers)
6. ✅ **Flexible topology** - works across WAN/Internet
7. ✅ **Can be encrypted** with IPsec for security
8. ✅ **Advanced feature** - Bonus/optional for CCNP SCOR

---

**Good luck with your CCNP SCOR 350-701 exam! 🚀**
