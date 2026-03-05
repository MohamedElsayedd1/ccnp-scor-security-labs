# CCNP SCOR 350-701 - Advanced Switch Security

[![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-blue)](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)
[![License](https://img.shields.io/badge/License-Educational-green.svg)](LICENSE)
[![Lab Status](https://img.shields.io/badge/Lab-Verified-success.svg)](README.md)
[![Security](https://img.shields.io/badge/Topic-Infrastructure%20Security-red.svg)](README.md)

> **Complete guide to Storm Control, Port Blocking, Control Plane Policing, and Resilient Configuration for CCNP Security SCOR 350-701 certification**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Topology](#lab-topology)
- [Storm Control](#storm-control)
  - [Understanding Broadcast Storms](#understanding-broadcast-storms)
  - [Storm Control Configuration](#storm-control-configuration)
  - [Storm Control Verification](#storm-control-verification)
- [Port Blocking](#port-blocking)
  - [Understanding Port Blocking](#understanding-port-blocking)
  - [Port Blocking Configuration](#port-blocking-configuration)
  - [Port Blocking Use Cases](#port-blocking-use-cases)
- [Control Plane Policing (CoPP)](#control-plane-policing-copp)
  - [Understanding Control Plane](#understanding-control-plane)
  - [CoPP Configuration](#copp-configuration)
  - [CoPP Rate Limiting](#copp-rate-limiting)
- [Resilient Configuration](#resilient-configuration)
  - [Understanding Configuration Resilience](#understanding-configuration-resilience)
  - [Resilient Configuration Setup](#resilient-configuration-setup)
  - [Configuration Archive](#configuration-archive)
- [Complete Configuration Examples](#complete-configuration-examples)
- [Attack Scenarios and Mitigation](#attack-scenarios-and-mitigation)
- [CCNP SCOR Exam Topics](#ccnp-scor-exam-topics)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [Additional Resources](#additional-resources)

---

## 🔍 Overview

This repository provides comprehensive coverage of advanced Cisco switch and router security features essential for the **CCNP Security SCOR 350-701** certification exam.

### What You'll Learn

✅ **Storm Control** - Prevent broadcast/multicast/unicast storms  
✅ **Port Blocking** - Block unknown unicast/multicast flooding  
✅ **Control Plane Policing (CoPP)** - Protect device CPU and control plane  
✅ **Resilient Configuration** - Protect configuration from tampering  
✅ **Rate Limiting Techniques** - Prevent resource exhaustion attacks  
✅ **Infrastructure Protection** - Secure network infrastructure devices  
✅ **Configuration Management** - Secure and manage device configurations  

### Security Features Overview

| Feature | Layer | Purpose | Attack Prevented |
|---------|-------|---------|------------------|
| **Storm Control** | Layer 2 | Limit broadcast/multicast/unicast floods | Broadcast storms, network meltdown |
| **Port Blocking** | Layer 2 | Block unknown flooding on trunk ports | MAC flooding, unknown unicast floods |
| **Control Plane Policing** | Layer 3 | Rate limit traffic to control plane | CPU exhaustion, DoS attacks |
| **Resilient Configuration** | Management | Protect configuration files | Configuration tampering, unauthorized changes |

---

## 🌐 Lab Topology

### Basic Network Topology

```
                    ┌─────────────────────┐
                    │   Management        │
                    │   Station           │
                    │   (SSH/HTTPS)       │
                    └──────────┬──────────┘
                               │
                    ┌──────────┴──────────┐
                    │   Core Switch       │
                    │   (Layer 3)         │
                    │   - CoPP Enabled    │
                    │   - Resilient Cfg   │
                    └──────────┬──────────┘
                               │ Trunk
           ┌───────────────────┼───────────────────┐
           │                   │                   │
    ┌──────┴──────┐    ┌───────┴────────┐   ┌─────┴──────┐
    │  Access SW1 │    │  Access SW2    │   │ Access SW3 │
    │ Storm Ctrl  │    │ Storm Control  │   │ Port Block │
    │ Port Block  │    │ Port Blocking  │   │ Enabled    │
    └──────┬──────┘    └────────┬───────┘   └─────┬──────┘
           │                    │                  │
    ┌──────┴──────┐      ┌──────┴──────┐    ┌─────┴──────┐
    │   End       │      │   End       │    │   End      │
    │   Devices   │      │   Devices   │    │   Devices  │
    └─────────────┘      └─────────────┘    └────────────┘
```

### Device Roles

| Device | Role | Security Features Enabled |
|--------|------|---------------------------|
| **Core Switch** | Layer 3 Distribution | CoPP, Resilient Config, Storm Control |
| **Access Switch 1-3** | Layer 2 Access | Storm Control, Port Blocking |
| **End Devices** | Clients | Protected by upstream features |
| **Management Station** | Administration | Secure access to devices |

---

## ⚡ Storm Control

### Understanding Broadcast Storms

**Broadcast storms** occur when broadcast, multicast, or unknown unicast traffic floods a network, consuming all available bandwidth and causing network congestion or complete failure.

#### Causes of Broadcast Storms

```
┌────────────────────────────────────────────────────────────────┐
│              Common Causes of Broadcast Storms                 │
└────────────────────────────────────────────────────────────────┘

1. Layer 2 Loops (No STP)
   ┌─────┐         ┌─────┐
   │ SW1 ├─────────┤ SW2 │
   └──┬──┘         └──┬──┘
      │               │
      └───────────────┘
   Broadcast circulates infinitely → Storm!

2. Faulty Network Interface Cards (NICs)
   - Malfunctioning NIC sends continuous broadcasts
   - Hardware defect causes packet flooding

3. Network Attacks
   - Intentional broadcast flooding
   - MAC flooding attacks
   - Malicious traffic generation

4. Misconfigured Devices
   - Incorrect VLAN configuration
   - Duplicate IP addresses
   - Routing loops

5. Spanning Tree Failures
   - STP disabled or misconfigured
   - Root bridge failure
   - BPDU Guard violations
```

#### How Broadcast Storms Impact Networks

```
┌────────────────────────────────────────────────────────────────┐
│                  Broadcast Storm Impact                        │
└────────────────────────────────────────────────────────────────┘

Normal Traffic:
┌──────────────────────────────────────┐
│ Broadcast: 5%  ████                 │
│ Multicast: 10% ████████             │
│ Unicast:   85% ████████████████████ │
└──────────────────────────────────────┘

During Storm:
┌──────────────────────────────────────┐
│ Broadcast: 95%  ██████████████████  │
│ Multicast: 3%   █                   │
│ Unicast:   2%   █                   │
└──────────────────────────────────────┘

Results:
├─► 100% CPU utilization on switches
├─► Network bandwidth exhaustion
├─► Legitimate traffic dropped
├─► Switch/router crashes
├─► Complete network outage
└─► Services become unavailable
```

---

### Storm Control Configuration

Storm control can be configured for three traffic types:
- **Broadcast** - Frames destined to FF:FF:FF:FF:FF:FF
- **Multicast** - Frames destined to multicast MAC addresses
- **Unicast** - Unknown unicast frames (destination MAC not in CAM table)

#### Configuration Methods

Storm control thresholds can be specified in three ways:

| Method | Unit | Example | Use Case |
|--------|------|---------|----------|
| **Percentage** | % of bandwidth | `storm-control broadcast level 10` | Most common, easy to understand |
| **BPS** | Bits per second | `storm-control broadcast level bps 1000000` | Precise bandwidth control |
| **PPS** | Packets per second | `storm-control broadcast level pps 5000` | Packet-rate based limiting |

---

#### Basic Storm Control Configuration

```cisco
! ========== BROADCAST STORM CONTROL ==========
!
! Enter interface configuration
Switch(config)# interface gigabitethernet 0/1
Switch(config-if)# description "Access Port with Storm Control"

! Enable broadcast storm control at 10% of bandwidth
Switch(config-if)# storm-control broadcast level 10.00

! Optional: Set rising and falling thresholds
Switch(config-if)# storm-control broadcast level 10.00 5.00
!                                               ↑      ↑
!                                         Rising   Falling
!                                       Threshold Threshold
```

**How Thresholds Work:**

```
Traffic Level (%)
100 ┤
    │
 15 ┤
    │                    ╔════════════╗
 10 ┤ Rising Threshold   ║  BLOCKING  ║
    │ ───────────────────╬────────────╬──────
    │                    ║            ║
  5 ┤ Falling Threshold  ║            ║
    │ ───────────────────╬────────────╬──────
    │                    ╚════════════╝
  0 ┤────────────────────────────────────────
    └────────────────────────────────────────► Time

When traffic exceeds 10%: Port starts blocking
When traffic falls below 5%: Port stops blocking
```

---

#### Complete Storm Control Configuration

```cisco
! ========== COMPREHENSIVE STORM CONTROL ==========
!
interface gigabitethernet 0/1
 description "Access Port - Full Storm Control"
 
 ! Broadcast storm control (10% threshold)
 storm-control broadcast level 10.00 5.00
 
 ! Multicast storm control (20% threshold)
 storm-control multicast level 20.00 10.00
 
 ! Unknown unicast storm control (15% threshold)
 storm-control unicast level 15.00 7.50
 
 ! Action when threshold exceeded
 storm-control action shutdown
 ! Options: shutdown, trap (SNMP alert only)
 
exit
```

**Storm Control Actions:**

| Action | Behavior | Use Case |
|--------|----------|----------|
| **shutdown** | Err-disables the port | Maximum protection, requires manual recovery |
| **trap** | Sends SNMP trap only | Monitoring/alerting, traffic still flows |
| **No action** | Drops excess traffic | Default, silently drops storm packets |

---

#### Storm Control with BPS/PPS

```cisco
! Using Bits Per Second (BPS)
interface gigabitethernet 0/2
 description "100 Mbps Link - BPS Storm Control"
 
 ! Limit broadcast to 10 Mbps
 storm-control broadcast level bps 10000000 5000000
 
 ! Limit multicast to 20 Mbps
 storm-control multicast level bps 20000000 10000000
exit

! Using Packets Per Second (PPS)
interface gigabitethernet 0/3
 description "PPS-based Storm Control"
 
 ! Limit broadcast to 5000 packets/sec
 storm-control broadcast level pps 5000 2500
 
 ! Limit multicast to 10000 packets/sec
 storm-control multicast level pps 10000 5000
exit
```

---

#### Storm Control on Range of Interfaces

```cisco
! Apply to multiple interfaces at once
interface range gigabitethernet 0/1 - 24
 storm-control broadcast level 10.00
 storm-control multicast level 20.00
 storm-control unicast level 15.00
 storm-control action trap
exit
```

---

### Storm Control Verification

#### **1. Show Storm Control Status**

```cisco
Switch# show storm-control

Interface  Filter State   Upper       Lower      Current
---------  -------------  ----------  ---------  ---------
Gi0/1      Forwarding     10.00%      5.00%      0.05%
Gi0/2      Forwarding     10.00%      5.00%      0.12%
Gi0/3      Blocking       10.00%      5.00%      15.34%  ← Storm detected!
Gi0/4      Forwarding     10.00%      5.00%      0.08%
```

**Key Fields:**
- **Filter State:** `Forwarding` (normal) or `Blocking` (storm detected)
- **Upper:** Rising threshold
- **Lower:** Falling threshold  
- **Current:** Current traffic level

---

#### **2. Show Storm Control for Specific Interface**

```cisco
Switch# show storm-control gigabitethernet 0/3

Interface  Filter State   Upper       Lower      Current
---------  -------------  ----------  ---------  ---------
Gi0/3      Blocking       10.00%      5.00%      15.34%

Trap Status: enabled
Action: shutdown
```

---

#### **3. Show Storm Control Broadcast**

```cisco
Switch# show storm-control broadcast

Interface  Filter State   Upper       Lower      Current
---------  -------------  ----------  ---------  ---------
Gi0/1      Forwarding     10.00%      5.00%      0.05%
Gi0/2      Forwarding     10.00%      5.00%      0.12%
Gi0/3      Blocking       10.00%      5.00%      15.34%
```

---

#### **4. Monitor Storm Control in Real-Time**

```cisco
! Enable logging
Switch(config)# logging buffered informational

! View logs
Switch# show logging | include STORM

%STORM_CONTROL-3-SHUTDOWN: A packet storm was detected on Gi0/3. Port shutdown.
%STORM_CONTROL-3-FILTERED: A packet storm was detected on Gi0/3. Traffic filtered.
```

---

#### **5. Check for Err-Disabled Ports**

```cisco
Switch# show interfaces status err-disabled

Port      Name               Status       Reason               Err-disabled Vlans
Gi0/3     Storm Port         err-disabled storm-control

! Recover from err-disabled
Switch(config)# interface gigabitethernet 0/3
Switch(config-if)# shutdown
Switch(config-if)# no shutdown

! Or enable automatic recovery
Switch(config)# errdisable recovery cause storm-control
Switch(config)# errdisable recovery interval 300
```

---

#### **6. Test Storm Control**

```bash
# Generate broadcast storm from Linux
sudo mausezahn eth0 -c 0 -t bcast

# Or using hping3
sudo hping3 --flood -1 --broadcast-eth eth0

# Monitor on switch
Switch# show storm-control gigabitethernet 0/1
! Should show "Blocking" state when threshold exceeded
```

---

## 🚫 Port Blocking

### Understanding Port Blocking

**Port Blocking** (also called **Unknown Flooding Control**) prevents unknown unicast and multicast flooding on trunk ports. It's particularly useful in preventing MAC flooding attacks and reducing unnecessary traffic on inter-switch links.

#### Traffic Types

```
┌────────────────────────────────────────────────────────────────┐
│              Port Blocking Traffic Categories                  │
└────────────────────────────────────────────────────────────────┘

1. Unknown Unicast
   ├─► Destination MAC not in CAM table
   ├─► Switch floods to all ports in VLAN (default behavior)
   └─► Port blocking prevents flooding on blocked ports

2. Unknown Multicast
   ├─► Multicast address not in multicast table
   ├─► Switch floods to all ports (default behavior)
   └─► Port blocking prevents flooding on blocked ports

3. Known Traffic (Always Allowed)
   ├─► Destination MAC in CAM table → forwarded normally
   ├─► Multicast in multicast table → forwarded to registered ports
   └─► Broadcast → always flooded (use storm control)
```

#### Port Blocking Operation

```
┌────────────────────────────────────────────────────────────────┐
│         How Port Blocking Works on Trunk Ports                 │
└────────────────────────────────────────────────────────────────┘

WITHOUT Port Blocking:
──────────────────────
Unknown Unicast Frame Arrives
    │
    └──► Flooded to ALL trunk ports
         (wastes bandwidth, security risk)


WITH Port Blocking (Unknown Unicast):
────────────────────────────────────
Unknown Unicast Frame Arrives
    │
    ├──► Check: Is destination MAC known?
    │       │
    │       ├─► YES → Forward normally to specific port
    │       │
    │       └─► NO → Do NOT flood on trunk ports
    │                (Only flood on access ports if needed)
    │
    └──► Result: Trunk bandwidth conserved, security improved
```

---

### Port Blocking Configuration

#### **Basic Port Blocking Configuration**

```cisco
! Configure on trunk ports
interface gigabitethernet 0/24
 description "Trunk to Distribution - Port Blocking Enabled"
 
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 
 ! Block unknown unicast flooding
 switchport block unicast
 
 ! Block unknown multicast flooding
 switchport block multicast
 
exit
```

---

#### **Port Blocking on Multiple Trunks**

```cisco
! Apply to range of trunk ports
interface range gigabitethernet 0/23 - 24
 description "Uplink Trunks - Blocking Enabled"
 
 switchport mode trunk
 switchport block unicast
 switchport block multicast
 
exit
```

---

#### **Port Blocking Use Cases**

```cisco
! ========== USE CASE 1: Inter-Switch Links ==========
! Scenario: Prevent unknown traffic flooding between switches
!
interface gigabitethernet 0/24
 description "ISL to Core Switch"
 switchport mode trunk
 switchport trunk allowed vlan 10-50
 
 ! Block unknown flooding (known traffic still forwarded)
 switchport block unicast
 switchport block multicast
exit

! ========== USE CASE 2: Security-Sensitive VLANs ==========
! Scenario: Prevent MAC flooding attacks on critical VLANs
!
interface gigabitethernet 0/1
 description "Security Camera VLAN"
 switchport mode access
 switchport access vlan 100
 
 ! Block unknown traffic (limit exposure)
 switchport block unicast
 switchport block multicast
exit

! ========== USE CASE 3: Bandwidth Conservation ==========
! Scenario: Reduce unnecessary traffic on WAN links
!
interface gigabitethernet 0/20
 description "WAN Link - Conserve Bandwidth"
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 
 switchport block unicast
 switchport block multicast
exit
```

---

### Port Blocking Verification

#### **1. Show Port Blocking Status**

```cisco
Switch# show interfaces gigabitethernet 0/24 switchport

Name: Gi0/24
Switchport: Enabled
Administrative Mode: trunk
Operational Mode: trunk
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: dot1q
Negotiation of Trunking: Off
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
...
Blocked Traffic Types:
  Unknown unicast: blocked      ← Port blocking enabled
  Unknown multicast: blocked    ← Port blocking enabled
```

---

#### **2. Verify Port Blocking on Multiple Interfaces**

```cisco
Switch# show interfaces switchport | include Interface|unicast|multicast

Interface: Gi0/1
  Unknown unicast: forwarded
  Unknown multicast: forwarded

Interface: Gi0/24
  Unknown unicast: blocked       ← Blocking enabled
  Unknown multicast: blocked     ← Blocking enabled
```

---

#### **3. Show Running Configuration**

```cisco
Switch# show running-config interface gigabitethernet 0/24

interface GigabitEthernet0/24
 description Trunk to Distribution - Port Blocking Enabled
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport block unicast
 switchport block multicast
end
```

---

#### **4. Test Port Blocking**

```bash
# From downstream device, send traffic to unknown MAC
# On Linux:
sudo arping -c 5 -I eth0 192.168.1.100

# Monitor on switch
Switch# show mac address-table | include Gi0/24
# Unknown destination should NOT appear on Gi0/24

# Check interface counters
Switch# show interface gigabitethernet 0/24 | include packets
  Input queue: 0/75/0/0 (size/max/drops/flushes)
  Output queue: 0/40/0 (size/max/drops)
```

---

## 🛡️ Control Plane Policing (CoPP)

### Understanding Control Plane

The **control plane** is the brain of the network device, responsible for:
- Routing protocol operations (OSPF, EIGRP, BGP)
- Network management (SNMP, SSH, Telnet)
- Layer 2 protocols (STP, CDP, LLDP)
- Device management (CPU, memory, processes)

#### Control Plane vs Data Plane

```
┌────────────────────────────────────────────────────────────────┐
│              Control Plane vs Data Plane                       │
└────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│         CONTROL PLANE                   │
│  (Router/Switch CPU & Management)       │
├─────────────────────────────────────────┤
│  • Routing protocols (OSPF, BGP)        │
│  • Management traffic (SSH, SNMP)       │
│  • Layer 2 protocols (STP, CDP)         │
│  • ARP, ICMP to device IP               │
│  • Control traffic TO the device        │
└─────────────────────────────────────────┘
                 ↕
┌─────────────────────────────────────────┐
│         DATA PLANE                      │
│  (Forwarding/Switching via ASIC)        │
├─────────────────────────────────────────┤
│  • Packet forwarding (hardware)         │
│  • Switching (hardware)                 │
│  • Traffic THROUGH the device           │
│  • High performance, low latency        │
└─────────────────────────────────────────┘
```

#### Why Protect the Control Plane?

```
┌────────────────────────────────────────────────────────────────┐
│           Control Plane Attack Impact                          │
└────────────────────────────────────────────────────────────────┘

Attack: Flood router with packets destined to its IP
    │
    ├─► All packets sent to CPU for processing
    ├─► CPU utilization reaches 100%
    ├─► Routing protocols fail to converge
    ├─► Management access becomes unavailable
    ├─► Device may crash or reboot
    └─► Network outage

Example Attacks:
├─► ICMP flood to router IP
├─► SSH brute force attempts
├─► SNMP query floods
├─► ARP request storms
├─► Routing protocol attacks
└─► Excessive logging/debugging
```

---

### CoPP Configuration

Control Plane Policing uses **class maps** and **policy maps** to classify and rate-limit traffic destined to the control plane.

#### CoPP Configuration Steps

```
Step 1: Create Access Lists (traffic classification)
    ↓
Step 2: Create Class Maps (group traffic types)
    ↓
Step 3: Create Policy Map (define actions)
    ↓
Step 4: Apply Policy to Control Plane
    ↓
Step 5: Verify and Monitor
```

---

#### **Complete CoPP Configuration Example**

```cisco
!
! ========== CONTROL PLANE POLICING CONFIGURATION ==========
!

! ========== STEP 1: Create Access Lists ==========
!
! Critical traffic (routing protocols)
ip access-list extended ACL-CRITICAL
 remark OSPF traffic
 permit ospf any any
 remark BGP traffic
 permit tcp any any eq bgp
 permit tcp any eq bgp any
 remark EIGRP traffic
 permit eigrp any any

! Important traffic (management)
ip access-list extended ACL-IMPORTANT
 remark SSH access
 permit tcp any any eq 22
 remark SNMP
 permit udp any any eq snmp
 remark NTP
 permit udp any any eq ntp

! Normal traffic (monitoring)
ip access-list extended ACL-NORMAL
 remark ICMP (ping, traceroute)
 permit icmp any any
 remark DNS
 permit udp any any eq domain

! Undesirable traffic (to be dropped or heavily limited)
ip access-list extended ACL-UNDESIRABLE
 remark Everything else
 permit ip any any

!
! ========== STEP 2: Create Class Maps ==========
!
class-map match-all CLASS-CRITICAL
 description "Critical routing protocols"
 match access-group name ACL-CRITICAL

class-map match-all CLASS-IMPORTANT
 description "Important management traffic"
 match access-group name ACL-IMPORTANT

class-map match-all CLASS-NORMAL
 description "Normal operational traffic"
 match access-group name ACL-NORMAL

class-map match-all CLASS-UNDESIRABLE
 description "All other traffic"
 match access-group name ACL-UNDESIRABLE

!
! ========== STEP 3: Create Policy Map ==========
!
policy-map POLICY-COPP
 description "Control Plane Protection Policy"
 
 ! Critical traffic - highest priority, least restrictive
 class CLASS-CRITICAL
  police 8000000 1500000 conform-action transmit exceed-action transmit
  ! 8 Mbps CIR, 1.5 Mbps burst, always transmit
 
 ! Important traffic - medium priority
 class CLASS-IMPORTANT
  police 2000000 500000 conform-action transmit exceed-action drop
  ! 2 Mbps CIR, 500 Kbps burst, drop excess
 
 ! Normal traffic - lower priority
 class CLASS-NORMAL
  police 500000 100000 conform-action transmit exceed-action drop
  ! 500 Kbps CIR, 100 Kbps burst, drop excess
 
 ! Undesirable traffic - very restrictive
 class CLASS-UNDESIRABLE
  police 100000 50000 conform-action transmit exceed-action drop
  ! 100 Kbps CIR, 50 Kbps burst
 
 ! Default class (implicit)
 class class-default
  police 100000 50000 conform-action transmit exceed-action drop

!
! ========== STEP 4: Apply Policy to Control Plane ==========
!
control-plane
 service-policy input POLICY-COPP

!
end
```

---

#### **CoPP for Specific Protocols**

```cisco
! ========== GRANULAR CoPP FOR SSH PROTECTION ==========
!
! Limit SSH attempts (anti brute-force)
ip access-list extended ACL-SSH
 permit tcp any any eq 22

class-map match-all CLASS-SSH
 match access-group name ACL-SSH

policy-map POLICY-SSH-PROTECTION
 class CLASS-SSH
  police 500000 100000 conform-action transmit exceed-action drop
  ! Limit SSH to 500 Kbps (prevents brute force)

control-plane
 service-policy input POLICY-SSH-PROTECTION
```

---

#### **CoPP Rate Limiting Recommendations**

| Traffic Type | Recommended Rate | Burst | Action on Exceed |
|--------------|------------------|-------|------------------|
| **Routing Protocols** | 5-10 Mbps | 1-2 Mbps | Transmit (never drop) |
| **Management (SSH/SNMP)** | 1-2 Mbps | 500 Kbps | Drop |
| **ICMP** | 500 Kbps | 100 Kbps | Drop |
| **ARP** | 500 Kbps | 100 Kbps | Drop |
| **All Other Traffic** | 100-200 Kbps | 50 Kbps | Drop |

---

### CoPP Verification

#### **1. Show Control Plane Policy**

```cisco
Router# show policy-map control-plane

Control Plane

  Service-policy input: POLICY-COPP

    Class-map: CLASS-CRITICAL (match-all)
      0 packets, 0 bytes
      5 minute offered rate 0000 bps, drop rate 0000 bps
      Match: access-group name ACL-CRITICAL
      police:
          rate 8000000 bps, burst 1500000 bytes
        conformed 0 packets, 0 bytes; actions:
          transmit
        exceeded 0 packets, 0 bytes; actions:
          transmit

    Class-map: CLASS-IMPORTANT (match-all)
      15234 packets, 2345678 bytes
      5 minute offered rate 150000 bps, drop rate 5000 bps
      Match: access-group name ACL-IMPORTANT
      police:
          rate 2000000 bps, burst 500000 bytes
        conformed 14500 packets, 2200000 bytes; actions:
          transmit
        exceeded 734 packets, 145678 bytes; actions:
          drop

    Class-map: CLASS-NORMAL (match-all)
      45678 packets, 5678900 bytes
      5 minute offered rate 75000 bps, drop rate 12000 bps
      Match: access-group name ACL-NORMAL
      police:
          rate 500000 bps, burst 100000 bytes
        conformed 40123 packets, 5000000 bytes; actions:
          transmit
        exceeded 5555 packets, 678900 bytes; actions:
          drop
```

**Key Metrics:**
- **Offered rate:** Traffic rate offered to class
- **Drop rate:** Traffic dropped due to policing
- **Conformed packets:** Packets within rate limit
- **Exceeded packets:** Packets over rate limit (dropped)

---

#### **2. Show Control Plane Statistics**

```cisco
Router# show control-plane host open-ports

Active internet connections (servers and established)
Prot        Local Address      Foreign Address                  Service    State
 tcp                 *:22                  *:0                      SSH-Server LISTEN
 tcp                 *:23                  *:0                           Telnet LISTEN
 tcp                 *:80                  *:0                       HTTP CORE LISTEN
 udp                *:123                  *:0                              NTP LISTEN
 udp                *:161                  *:0                             SNMP LISTEN
```

---

#### **3. Show Drops and Policing**

```cisco
Router# show policy-map control-plane | include drop

      5 minute offered rate 150000 bps, drop rate 5000 bps
        exceeded 734 packets, 145678 bytes; actions:
          drop
      5 minute offered rate 75000 bps, drop rate 12000 bps
        exceeded 5555 packets, 678900 bytes; actions:
          drop
```

---

#### **4. Monitor CPU Utilization**

```cisco
Router# show processes cpu sorted

CPU utilization for five seconds: 15%/5%; one minute: 12%; five minutes: 10%
 PID Runtime(ms)     Invoked      uSecs   5Sec   1Min   5Min TTY Process
 142    1234567      456789       2703  2.00%  1.50%  1.20%   0 IP Input
  89     987654      123456       7999  1.50%  1.20%  1.00%   0 Check heaps
  91     567890       98765       5749  0.80%  0.60%  0.50%   0 ARP Input
```

**Before CoPP:** CPU may spike to 90-100% during attacks  
**After CoPP:** CPU stays below 20% even during attacks

---

#### **5. Test CoPP**

```bash
# From external host, flood router IP with ICMP
ping -f -c 100000 192.168.1.1

# Monitor on router
Router# show policy-map control-plane | include CLASS-NORMAL
    Class-map: CLASS-NORMAL (match-all)
      45678 packets, 5678900 bytes
      5 minute offered rate 500000 bps, drop rate 120000 bps
                                          ↑
                                    Drops increasing
```

---

## 💾 Resilient Configuration

### Understanding Configuration Resilience

**Resilient Configuration** protects the startup configuration and boot image from accidental or malicious deletion. Once enabled, these files cannot be deleted even from privileged EXEC mode without first disabling the feature.

#### Why Configuration Resilience Matters

```
┌────────────────────────────────────────────────────────────────┐
│         Threats to Configuration Integrity                     │
└────────────────────────────────────────────────────────────────┘

Threat 1: Malicious Insider
├─► Disgruntled employee deletes startup-config
├─► Device reboots to factory defaults
└─► Network outage, loss of security settings

Threat 2: Accidental Deletion
├─► Administrator accidentally deletes config
├─► No backup available
└─► Hours of reconfiguration required

Threat 3: Ransomware/Malware
├─► Malware deletes critical files
├─► Network infrastructure compromised
└─► Business continuity impacted

Solution: Resilient Configuration
├─► Prevents deletion of startup-config
├─► Prevents deletion of boot image
├─► Files marked as "secure" in filesystem
└─► Can only be disabled with physical access
```

---

### Resilient Configuration Setup

#### **Enable Resilient Configuration**

```cisco
! Enter global configuration mode
Router# configure terminal

! Enable secure bootset (resilient configuration)
Router(config)# secure boot-image
! This command secures the IOS image

Router(config)# secure boot-config
! This command secures the startup-config

! Exit configuration mode
Router(config)# exit

! Verify
Router# show secure bootset
```

**Expected Output:**
```
IOS resilience router id FTX1234ABCD

Secure archive flash:c2960-lanbasek9-mz.150-2.SE11.bin type is image (elf) []
file size is 13832192 bytes, run size is 13998376 bytes
  Runnable image, entry point 0x3000, run from ram

IOS resilience ID A1B2C3D4
Secure archive flash:startup-config type is config
```

---

#### **Verify Resilient Configuration**

```cisco
! Method 1: Show secure bootset
Router# show secure bootset

IOS resilience router id FTX1234ABCD
  Secure archive flash:c2960-lanbasek9-mz.150-2.SE11.bin
  Secure archive flash:startup-config

! Method 2: Try to delete startup-config (should fail)
Router# delete flash:startup-config
Delete filename [startup-config]?
%Error: File is secured, removal not allowed

! Method 3: Check file attributes
Router# dir flash: | include startup-config
    5  -rws    4096  Jan 15 2025 10:23:45 +00:00  startup-config
         ↑
      's' = secured file
```

---

#### **Disable Resilient Configuration**

```cisco
! To disable (requires physical access in production)
Router# configure terminal
Router(config)# no secure boot-image
Router(config)# no secure boot-config
Router(config)# exit

! Now files can be deleted
Router# delete flash:startup-config
Delete filename [startup-config]? y
Delete flash:startup-config? [confirm] y
```

**Note:** In production, disabling requires console access (cannot be done via SSH/Telnet for security).

---

### Configuration Archive

**Configuration Archive** automatically saves configuration snapshots for version control and rollback capabilities.

#### **Configure Configuration Archive**

```cisco
!
! ========== CONFIGURATION ARCHIVE SETUP ==========
!
archive
 ! Define archive location
 path flash:config-archive/$h-$t
 ! $h = hostname, $t = timestamp
 
 ! Maximum number of archives to keep
 maximum 14
 
 ! Save archive when running-config changes
 write-memory
 
 ! Optional: Time-based archiving
 time-period 1440
 ! Archive every 1440 minutes (24 hours)
exit
```

---

#### **Manual Configuration Archive**

```cisco
! Save current configuration to archive
Router# archive config

! View archived configurations
Router# show archive

The maximum archive configurations allowed is 14.
The next archive file will be named flash:config-archive/Router-Jan-15-2025-10-30-00-1
 Archive #  Name
   1        flash:config-archive/Router-Jan-14-2025-08-00-00-1
   2        flash:config-archive/Router-Jan-14-2025-20-00-00-2
   3        flash:config-archive/Router-Jan-15-2025-08-00-00-3
   4        flash:config-archive/Router-Jan-15-2025-10-30-00-4 <- Most Recent
```

---

#### **Configuration Rollback**

```cisco
! View configuration differences
Router# show archive config differences flash:config-archive/Router-Jan-15-2025-08-00-00-3 flash:config-archive/Router-Jan-15-2025-10-30-00-4

! Rollback to previous configuration
Router# configure replace flash:config-archive/Router-Jan-15-2025-08-00-00-3

! Rollback with confirmation (safer)
Router# configure replace flash:config-archive/Router-Jan-15-2025-08-00-00-3 force
This will apply all necessary additions and deletions
to replace the current running configuration with the
contents of the specified configuration file, which is
assumed to be a complete configuration, not a partial
configuration. Enter Y if you are sure you want to proceed. ? [no]: yes
```

---

#### **Automated Configuration Backup to TFTP**

```cisco
!
! ========== AUTOMATED TFTP BACKUP ==========
!
archive
 path tftp://192.168.1.100/configs/$h-$t
 maximum 30
 time-period 1440
 write-memory
exit

! Kron (Cisco's cron-like scheduler) for regular backups
kron occurrence DAILY-BACKUP at 2:00 recurring
 policy-list BACKUP-CONFIG

kron policy-list BACKUP-CONFIG
 cli archive config
```

---

## 📋 Complete Configuration Examples

### Example 1: Access Switch (Full Security)

```cisco
!
! ========== ACCESS SWITCH COMPLETE CONFIGURATION ==========
!
hostname AccessSwitch01
!
! ========== STORM CONTROL ==========
!
! Default configuration for all access ports
define interface-range ACCESS_PORTS GigabitEthernet0/1-20

interface range macro ACCESS_PORTS
 description "Access Ports - Full Storm Control"
 switchport mode access
 
 ! Storm control
 storm-control broadcast level 10.00 5.00
 storm-control multicast level 20.00 10.00
 storm-control unicast level 15.00 7.50
 storm-control action trap
 
 ! Port security
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 
 ! Additional security
 spanning-tree portfast
 spanning-tree bpduguard enable
exit

!
! ========== UPLINK TRUNK - PORT BLOCKING ==========
!
interface GigabitEthernet0/24
 description "Uplink to Core - Port Blocking"
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,99
 
 ! Port blocking
 switchport block unicast
 switchport block multicast
 
 ! Storm control on trunk
 storm-control broadcast level 20.00 10.00
exit

!
! ========== RESILIENT CONFIGURATION ==========
!
secure boot-image
secure boot-config

!
! ========== CONFIGURATION ARCHIVE ==========
!
archive
 path flash:configs/$h-$t
 maximum 14
 write-memory
 time-period 1440
exit

!
end
```

---

### Example 2: Core Router (CoPP + Resilient Config)

```cisco
!
! ========== CORE ROUTER COMPLETE CONFIGURATION ==========
!
hostname CoreRouter01
!
! ========== ACCESS LISTS FOR CoPP ==========
!
ip access-list extended ACL-ROUTING-PROTOCOLS
 permit ospf any any
 permit eigrp any any
 permit tcp any any eq bgp
 permit tcp any eq bgp any
 permit pim any any

ip access-list extended ACL-MANAGEMENT
 permit tcp 192.168.100.0 0.0.0.255 any eq 22
 permit udp 192.168.100.0 0.0.0.255 any eq snmp
 permit udp any any eq ntp

ip access-list extended ACL-MONITORING
 permit icmp any any echo
 permit icmp any any echo-reply
 permit icmp any any time-exceeded
 permit icmp any any unreachable

!
! ========== CLASS MAPS ==========
!
class-map match-all ROUTING-PROTOCOLS
 match access-group name ACL-ROUTING-PROTOCOLS

class-map match-all MANAGEMENT
 match access-group name ACL-MANAGEMENT

class-map match-all MONITORING
 match access-group name ACL-MONITORING

!
! ========== POLICY MAP ==========
!
policy-map COPP-POLICY
 class ROUTING-PROTOCOLS
  police 10000000 2000000 conform-action transmit exceed-action transmit
 
 class MANAGEMENT
  police 2000000 500000 conform-action transmit exceed-action drop
 
 class MONITORING
  police 500000 100000 conform-action transmit exceed-action drop
 
 class class-default
  police 200000 50000 conform-action transmit exceed-action drop

!
! ========== APPLY CoPP ==========
!
control-plane
 service-policy input COPP-POLICY

!
! ========== RESILIENT CONFIGURATION ==========
!
secure boot-image
secure boot-config

!
! ========== CONFIGURATION ARCHIVE ==========
!
archive
 path tftp://192.168.100.10/router-configs/$h-$t
 maximum 30
 write-memory
 time-period 1440
exit

!
! ========== KRON FOR AUTOMATED BACKUPS ==========
!
kron occurrence DAILY-BACKUP at 2:00 recurring
 policy-list BACKUP-POLICY

kron policy-list BACKUP-POLICY
 cli archive config
 cli show running-config | redirect tftp://192.168.100.10/running-configs/$h-$t.txt

!
end
```

---

## ⚔️ Attack Scenarios and Mitigation

### Scenario 1: Broadcast Storm Attack

**Attack:**
```bash
# Attacker generates broadcast storm
sudo mausezahn eth0 -c 0 -t bcast
```

**Without Storm Control:**
```
Network Impact:
├─► 100% bandwidth utilization
├─► All switches affected
├─► Network becomes unusable
├─► Devices crash or freeze
└─► Complete outage
```

**With Storm Control:**
```cisco
Switch# show storm-control gigabitethernet 0/1

Interface  Filter State   Upper       Lower      Current
---------  -------------  ----------  ---------  ---------
Gi0/1      Blocking       10.00%      5.00%      95.23%

! Port automatically blocking excess traffic
! Network remains functional
! Other ports unaffected
```

---

### Scenario 2: Control Plane DoS Attack

**Attack:**
```bash
# Flood router with ICMP to its IP
hping3 --flood -1 192.168.1.1

# SSH brute force
hydra -L users.txt -P passwords.txt ssh://192.168.1.1
```

**Without CoPP:**
```
Router# show processes cpu sorted
CPU utilization for five seconds: 95%/90%; one minute: 92%; five minutes: 88%

Result:
├─► CPU exhausted
├─► Routing protocols fail
├─► Management inaccessible
└─► Network degradation
```

**With CoPP:**
```
Router# show processes cpu sorted
CPU utilization for five seconds: 15%/5%; one minute: 12%; five minutes: 10%

Router# show policy-map control-plane | include ICMP
      exceeded 50000 packets, 5000000 bytes; actions:
          drop

Result:
✅ CPU protected
✅ Excess traffic dropped
✅ Routing protocols stable
✅ Management accessible
```

---

### Scenario 3: Configuration Tampering

**Attack:**
```
Malicious admin tries to:
├─► Delete startup-config
├─► Delete IOS image
├─► Erase critical configurations
└─► Cause network outage
```

**Without Resilient Configuration:**
```cisco
Router# delete flash:startup-config
Delete filename [startup-config]?
Delete flash:startup-config? [confirm]
[OK]

! Device reboots
! Boots to factory defaults
! Network DOWN
```

**With Resilient Configuration:**
```cisco
Router# delete flash:startup-config
Delete filename [startup-config]?
%Error: File is secured, removal not allowed

Router# show secure bootset
IOS resilience router id FTX1234ABCD
  Secure archive flash:c2960-lanbasek9-mz.150-2.SE11.bin
  Secure archive flash:startup-config

Result:
✅ Configuration protected
✅ IOS image protected
✅ Network remains secure
✅ Requires physical access to disable
```

---

## 📚 CCNP SCOR Exam Topics

This lab covers the following **CCNP SCOR 350-701** exam objectives:

### 3.0 Network Security (20%)

#### 3.2 Configure and verify network infrastructure security methods

**Specifically:**
- ✅ **3.2.b Device hardening of network infrastructure security devices**
  - Control plane policing (CoPP) ⭐ **HIGH PRIORITY**
  - Storm control ⭐ **HIGH PRIORITY**
  - Port blocking
  - Resilient configuration

---

### Exam Topic Breakdown

| Topic | Exam Weight | Lab Coverage | Importance |
|-------|-------------|--------------|------------|
| **Storm Control** | HIGH | ✅ Complete | CRITICAL |
| **Port Blocking** | MEDIUM | ✅ Complete | IMPORTANT |
| **Control Plane Policing** | HIGH | ✅ Complete | CRITICAL |
| **Resilient Configuration** | MEDIUM | ✅ Complete | IMPORTANT |
| **Configuration Archive** | LOW | ✅ Complete | HELPFUL |
| **Infrastructure Protection** | HIGH | ✅ Complete | CRITICAL |

---

### Exam Preparation Checklist

**Configuration Skills:**
- [ ] Configure storm control (broadcast, multicast, unicast)
- [ ] Set storm control thresholds (%, BPS, PPS)
- [ ] Configure storm control actions (shutdown, trap)
- [ ] Enable port blocking on trunk ports
- [ ] Create CoPP access lists and class maps
- [ ] Configure CoPP policy maps with rate limiting
- [ ] Apply CoPP to control plane
- [ ] Enable resilient configuration
- [ ] Configure configuration archive

**Verification Skills:**
- [ ] `show storm-control`
- [ ] `show interfaces switchport | include blocked`
- [ ] `show policy-map control-plane`
- [ ] `show secure bootset`
- [ ] `show archive`
- [ ] `show processes cpu sorted`

**Troubleshooting Skills:**
- [ ] Diagnose broadcast storms
- [ ] Recover from err-disabled ports
- [ ] Verify CoPP is protecting control plane
- [ ] Test configuration resilience
- [ ] Perform configuration rollback

---

## 🔍 Troubleshooting

### Issue 1: Storm Control Not Activating

**Symptoms:**
- Storm continues despite storm control configured
- Show storm-control shows "Forwarding" state
- No blocking occurring

**Diagnosis:**
```cisco
Switch# show storm-control gigabitethernet 0/1

Interface  Filter State   Upper       Lower      Current
---------  -------------  ----------  ---------  ---------
Gi0/1      Forwarding     10.00%      5.00%      3.25%
```

**Cause:** Threshold too high for actual storm level

**Solution:**
```cisco
! Lower the threshold
Switch(config)# interface gigabitethernet 0/1
Switch(config-if)# storm-control broadcast level 2.00 1.00
```

---

### Issue 2: Legitimate Traffic Blocked by Storm Control

**Symptoms:**
- Normal traffic blocked
- Intermittent connectivity
- Port frequently in "Blocking" state

**Diagnosis:**
```cisco
Switch# show storm-control

Interface  Filter State   Upper       Lower      Current
---------  -------------  ----------  ---------  ---------
Gi0/1      Blocking       5.00%       2.50%      4.75%
```

**Cause:** Threshold too low for legitimate traffic

**Solution:**
```cisco
! Increase threshold or use action trap instead of shutdown
Switch(config)# interface gigabitethernet 0/1
Switch(config-if)# storm-control broadcast level 15.00 7.50
Switch(config-if)# storm-control action trap
```

---

### Issue 3: CoPP Dropping Legitimate Traffic

**Symptoms:**
- Routing protocols flapping
- Management intermittently unavailable
- Excessive drops in CoPP statistics

**Diagnosis:**
```cisco
Router# show policy-map control-plane | include ROUTING

    Class-map: ROUTING-PROTOCOLS (match-all)
      5 minute offered rate 12000000 bps, drop rate 4000000 bps
        exceeded 125000 packets, 12500000 bytes; actions:
          drop
```

**Cause:** Rate limit too restrictive

**Solution:**
```cisco
! Increase rate limit for routing protocols
Router(config)# policy-map COPP-POLICY
Router(config-pmap)# class ROUTING-PROTOCOLS
Router(config-pmap-c)# police 20000000 5000000 conform-action transmit exceed-action transmit
```

---

### Issue 4: Cannot Delete Files Despite Disabling Resilient Config

**Symptoms:**
- `no secure boot-config` command entered
- Files still cannot be deleted
- Error: "File is secured"

**Diagnosis:**
```cisco
Router# show secure bootset
IOS resilience router id FTX1234ABCD
  Secure archive flash:startup-config
```

**Cause:** Resilient config still partially enabled

**Solution:**
```cisco
! Disable both components
Router(config)# no secure boot-image
Router(config)# no secure boot-config
Router(config)# exit

! Verify
Router# show secure bootset
IOS resilience router id FTX1234ABCD
%No IOS resilience router id is currently configured

! Now files can be deleted
Router# delete flash:startup-config
Delete filename [startup-config]? y
Delete flash:startup-config? [confirm] y
```

---

### Issue 5: Configuration Archive Not Working

**Symptoms:**
- No archives being created
- `show archive` shows no configurations
- Archive path not accessible

**Diagnosis:**
```cisco
Router# show archive
The maximum archive configurations allowed is 14.
The next archive file will be named flash:configs/Router-$t
%Error: No archive configurations found
```

**Cause:** Insufficient flash space or incorrect path

**Solution:**
```cisco
! Check flash space
Router# dir flash:

! Verify archive configuration
Router# show running-config | section archive
archive
 path flash:configs/$h-$t

! Manually trigger archive
Router# archive config

! Verify archive was created
Router# show archive
```

---

## ✅ Best Practices

### Storm Control Best Practices

1. ✅ **Set conservative thresholds initially** - Start with 10-20% and adjust
2. ✅ **Use action trap for monitoring** - Before using shutdown action
3. ✅ **Apply to all access ports** - Consistent protection across network
4. ✅ **Monitor regularly** - Check storm-control statistics weekly
5. ✅ **Document baselines** - Know normal traffic patterns
6. ✅ **Test before deployment** - Verify thresholds in lab
7. ✅ **Enable err-disable recovery** - Automatic port recovery
8. ✅ **Combine with STP** - Defense in depth against loops

---

### Port Blocking Best Practices

1. ✅ **Apply to trunk ports only** - Access ports typically don't need it
2. ✅ **Block both unicast and multicast** - Comprehensive protection
3. ✅ **Document blocked ports** - Maintain inventory of protected ports
4. ✅ **Combine with storm control** - Layered security approach
5. ✅ **Monitor MAC address table** - Verify expected behavior
6. ✅ **Test thoroughly** - Ensure legitimate traffic flows

---

### CoPP Best Practices

1. ✅ **Start with permissive policies** - Avoid disrupting production
2. ✅ **Never drop routing protocols** - Use transmit for critical traffic
3. ✅ **Monitor CPU utilization** - Baseline before and after CoPP
4. ✅ **Log and alert on drops** - Proactive monitoring
5. ✅ **Test during maintenance window** - Avoid production impact
6. ✅ **Document rate limits** - Rationale for each class
7. ✅ **Review and adjust quarterly** - Tune based on actual traffic
8. ✅ **Combine with infrastructure ACLs** - Defense in depth

---

### Resilient Configuration Best Practices

1. ✅ **Enable on all critical devices** - Routers, core switches
2. ✅ **Combine with configuration archive** - Regular backups
3. ✅ **Use TFTP/FTP for archives** - Offsite backup storage
4. ✅ **Document disable procedure** - For emergency situations
5. ✅ **Test restore procedures** - Verify rollback works
6. ✅ **Restrict physical access** - Console port security
7. ✅ **Monitor file integrity** - Alert on configuration changes
8. ✅ **Maintain offline backups** - Multiple copies in secure locations

---

## 📖 Additional Resources

### Official Cisco Documentation

- [Storm Control Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swtrafc.html#wp1038133)
- [Control Plane Policing Configuration Guide](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/98542-copp.html)
- [Resilient Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_resilience/configuration/15-mt/sec-data-resilience-15-mt-book/sec-resilient-config.html)
- [CCNP Security SCOR 350-701 Official Cert Guide](https://www.ciscopress.com/store/ccnp-security-securing-networks-with-cisco-firepower-9780136595380)

### Training Resources

- [INE CCNP Security Training](https://ine.com/collections/ccnp-security-training)
- [CBT Nuggets CCNP Security](https://www.cbtnuggets.com/certification-playlist/cisco-ccnp-security)
- [Cisco Learning Network - SCOR](https://learningnetwork.cisco.com/s/scor-exam-topics)

### Community Resources

- [Reddit r/ccnp](https://www.reddit.com/r/ccnp/)
- [Cisco Community Forums](https://community.cisco.com/)
- [NetworkLessons Tutorials](https://networklessons.com/)

---

## ⚠️ Legal Disclaimer

The configurations and techniques in this repository are for **EDUCATIONAL PURPOSES ONLY**.

Use in authorized environments only:
✅ Personal lab equipment  
✅ Authorized corporate networks  
✅ Educational institutions  
✅ CCNP exam preparation labs  

**Unauthorized use may result in legal consequences.**

---

## 🤝 Contributing

Contributions welcome! Please submit issues or pull requests to improve this resource.

---

## 📄 License

Educational Use License  
© 2025 CCNP Security Lab Series  
Free for educational and non-commercial use

---

## 📧 Contact

**GitHub Issues:** [Report an issue](https://github.com/yourusername/ccnp-scor-infrastructure-security/issues)  
**Email:** scor-labs@example.com

---

## 🎓 Acknowledgments

- Cisco Systems - Documentation and certification programs
- CCNP Community - Shared knowledge and support
- Network security professionals - Best practices and guidance

---

## 📊 Summary

| Feature | Command | Purpose |
|---------|---------|---------|
| **Storm Control** | `storm-control broadcast level 10` | Prevent broadcast storms |
| **Port Blocking** | `switchport block unicast` | Block unknown flooding on trunks |
| **CoPP** | `service-policy input POLICY-COPP` | Protect control plane from DoS |
| **Resilient Config** | `secure boot-config` | Protect configuration from deletion |
| **Config Archive** | `archive config` | Version control and rollback |

---

**🔒 Secure your infrastructure. Protect your network. Pass your SCOR exam! 🚀**
