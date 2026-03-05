# CCNP SCOR 350-701 - STP Convergence Optimization: PortFast

[![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-blue)](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)
[![License](https://img.shields.io/badge/License-Educational-green.svg)](LICENSE)
[![Lab Status](https://img.shields.io/badge/Lab-Verified-success.svg)](README.md)
[![Protocol](https://img.shields.io/badge/Protocol-STP-orange.svg)](README.md)

> **Complete guide to Spanning Tree Protocol (STP) convergence optimization using PortFast, BPDU Guard, and BPDU Filter for CCNP Security SCOR 350-701 certification**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Topology](#lab-topology)
- [Understanding Spanning Tree Protocol](#understanding-spanning-tree-protocol)
- [STP Convergence Problem](#stp-convergence-problem)
- [PortFast Feature](#portfast-feature)
  - [How PortFast Works](#how-portfast-works)
  - [PortFast Configuration](#portfast-configuration)
  - [PortFast Verification](#portfast-verification)
- [BPDU Guard](#bpdu-guard)
- [BPDU Filter](#bpdu-filter)
- [Complete Command Reference](#complete-command-reference)
- [Configuration Examples](#configuration-examples)
- [Verification and Testing](#verification-and-testing)
- [Best Practices](#best-practices)
- [CCNP SCOR Exam Topics](#ccnp-scor-exam-topics)
- [Troubleshooting](#troubleshooting)
- [Lab Requirements](#lab-requirements)
- [Additional Resources](#additional-resources)

---

## 🔍 Overview

This repository provides a comprehensive hands-on lab for understanding **Spanning Tree Protocol (STP)** convergence optimization using **PortFast** and related security features. These topics are essential for the **Cisco CCNP Security SCOR 350-701** certification exam.

### What You'll Learn

✅ **Spanning Tree Protocol (STP)** fundamentals and operation  
✅ **STP convergence** process and timing  
✅ **PortFast** feature for instant port transition  
✅ **BPDU Guard** for security enforcement  
✅ **BPDU Filter** for special use cases  
✅ **Best practices** for access layer design  
✅ **Troubleshooting** STP convergence issues  
✅ **Security implications** of STP optimization  

### Feature Summary

| Feature | Purpose | Impact | Security |
|---------|---------|--------|----------|
| **PortFast** | Skip STP states on access ports | Instant connectivity | Use with BPDU Guard |
| **BPDU Guard** | Disable port if BPDU received | Prevent topology changes | Essential for PortFast |
| **BPDU Filter** | Suppress BPDU transmission | Special scenarios only | Use with extreme caution |
| **Root Guard** | Prevent unauthorized root | Topology protection | Defense in depth |

### Key Benefits

| Benefit | Without PortFast | With PortFast | Improvement |
|---------|------------------|---------------|-------------|
| **Boot Time** | 30-50 seconds | <1 second | 30-50x faster |
| **User Experience** | Noticeable delay | Instant | Transparent |
| **DHCP Success** | May timeout | Immediate | 100% success |
| **VoIP Quality** | Registration delay | No delay | Professional |

---

## 🌐 Lab Topology

![Network Topology](topology.png)

### Topology Overview

```
                    ┌─────────────────────┐
                    │   Core Switch 1     │
                    │   (Root Bridge)     │
                    │   Priority: 4096    │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
         Gi0/1 (Trunk)    Gi0/2 (Trunk)    Gi0/3 (Trunk)
              │                │                │
    ┌─────────┴─────────┬──────┴──────┬─────────┴─────────┐
    │                   │             │                   │
┌───┴───────────┐  ┌───┴───────┐  ┌──┴───────────┐  ┌───┴──────────┐
│ Access SW1    │  │Access SW2 │  │ Access SW3   │  │ Access SW4   │
│ Priority:32768│  │Priority:  │  │ Priority:    │  │ Priority:    │
│               │  │  32768    │  │   32768      │  │   32768      │
└───┬───────────┘  └───┬───────┘  └──┬───────────┘  └───┬──────────┘
    │                  │             │                   │
Fa0/1-24           Fa0/1-24      Fa0/1-24           Fa0/1-24
(PortFast)         (PortFast)    (PortFast)         (PortFast)
BPDU Guard         BPDU Guard    BPDU Guard         BPDU Guard
    │                  │             │                   │
┌───┴────┐         ┌───┴────┐    ┌──┴─────┐         ┌───┴─────┐
│   PC   │         │ Laptop │    │  VoIP  │         │ Printer │
│        │         │        │    │  Phone │         │         │
└────────┘         └────────┘    └────────┘         └─────────┘
```

### Network Details

| Device | Role | STP Priority | Root Bridge | Management IP |
|--------|------|--------------|-------------|---------------|
| **Core-SW1** | Distribution/Core | 4096 | YES (Root) | 192.168.1.1/24 |
| **Access-SW1** | Access Layer | 32768 (Default) | NO | 192.168.1.11/24 |
| **Access-SW2** | Access Layer | 32768 (Default) | NO | 192.168.1.12/24 |
| **Access-SW3** | Access Layer | 32768 (Default) | NO | 192.168.1.13/24 |
| **Access-SW4** | Access Layer | 32768 (Default) | NO | 192.168.1.14/24 |

### Port Configuration

| Port Type | STP Configuration | Use Case |
|-----------|-------------------|----------|
| **Trunk Ports (Gi0/1-3)** | Normal STP | Switch interconnection |
| **Access Ports (Fa0/1-24)** | PortFast + BPDU Guard | End devices (PCs, phones, printers) |
| **Server Ports (Gi0/10-15)** | PortFast + BPDU Guard | Servers (single NIC) |
| **Uplink Ports** | Root Guard (optional) | Prevent unauthorized root |

---

## 🔄 Understanding Spanning Tree Protocol

### What is STP?

**Spanning Tree Protocol (STP)** is a Layer 2 protocol that prevents loops in Ethernet networks by:
- **Blocking redundant paths** to prevent broadcast storms
- **Creating a loop-free topology** using a tree structure
- **Providing redundancy** by activating blocked ports when active paths fail
- **Electing a root bridge** as the central reference point

### STP Port States

```
┌────────────────────────────────────────────────────────────────┐
│              Spanning Tree Port States                         │
└────────────────────────────────────────────────────────────────┘

1. DISABLED
   └─► Port administratively shut down
       Duration: N/A (manual intervention required)

2. BLOCKING
   └─► Receives BPDUs, blocks all other traffic
       Duration: 20 seconds (Max Age timer)
       Purpose: Prevents loops, listens for topology changes

3. LISTENING
   └─► Processes BPDUs, determines role
       Duration: 15 seconds (Forward Delay)
       Purpose: Elects root bridge, calculates paths

4. LEARNING
   └─► Learns MAC addresses, still blocks data
       Duration: 15 seconds (Forward Delay)
       Purpose: Populates MAC address table

5. FORWARDING
   └─► Fully operational, forwards all traffic
       Duration: Indefinite (until topology change)
       Purpose: Normal operation

Total Convergence Time: 30-50 seconds (Blocking→Forwarding)
```

### STP Convergence Timeline

```
┌────────────────────────────────────────────────────────────────┐
│         Normal STP Convergence (Without PortFast)              │
└────────────────────────────────────────────────────────────────┘

Time (sec)    State         Activity
─────────────────────────────────────────────────────────────────
0             Link Up       Cable connected
              │
0-20          BLOCKING      Receiving BPDUs only
              │             Learning topology
20            │             Max Age expires
              ↓
20-35         LISTENING     Processing BPDUs
              │             Determining port role
35            │             Forward Delay expires
              ↓
35-50         LEARNING      Building MAC table
              │             Still blocking data frames
50            │             Forward Delay expires
              ↓
50+           FORWARDING    Port operational
              │             End device can communicate
              ↓

Total Time: 30-50 seconds before connectivity!
```

---

## ⚠️ STP Convergence Problem

### The User Experience Problem

**Scenario:** User plugs laptop into access port

```
┌────────────────────────────────────────────────────────────────┐
│              WITHOUT PortFast (Bad User Experience)            │
└────────────────────────────────────────────────────────────────┘

[User plugs in Ethernet cable]
    │
    ├─► 0-20 sec: BLOCKING
    │   - Link LED on, but no traffic
    │   - User thinks: "Why isn't it working?"
    │
    ├─► 20-35 sec: LISTENING
    │   - Still no connectivity
    │   - User thinks: "Is the cable broken?"
    │
    ├─► 35-50 sec: LEARNING
    │   - Still waiting...
    │   - User thinks: "Should I reboot?"
    │
    └─► 50+ sec: FORWARDING
        - Finally works!
        - User thinks: "This network is slow!"

Problems:
❌ DHCP request timeout (30 sec typical)
❌ VoIP phone registration fails
❌ User frustration and helpdesk calls
❌ Perceived network performance issues
❌ PXE boot failures
```

### Impact on Different Services

| Service | Timeout | Without PortFast | With PortFast | Result |
|---------|---------|------------------|---------------|--------|
| **DHCP** | 30 seconds | FAILS | SUCCESS | User gets IP immediately |
| **VoIP Phone** | 10-30 seconds | FAILS | SUCCESS | Phone registers instantly |
| **PXE Boot** | 20 seconds | FAILS | SUCCESS | System images successfully |
| **802.1X Auth** | 30 seconds | FAILS | SUCCESS | Authentication completes |
| **Web Browsing** | Variable | DELAYED | INSTANT | User sees "network working" |

### Why Does This Happen?

STP treats **every port** the same, assuming it might connect to:
- ❌ Another switch (could create loop)
- ❌ A hub with multiple switches behind it (potential loop)
- ✅ An end device like PC/laptop (NO loop possible)

**The Problem:** STP can't distinguish between these scenarios without help!

**The Solution:** PortFast tells STP: "This port connects to an end device, skip convergence!"

---

## 🚀 PortFast Feature

### What is PortFast?

**PortFast** is an STP optimization feature that allows access ports to bypass the BLOCKING and LISTENING states and transition directly to the FORWARDING state.

```
┌────────────────────────────────────────────────────────────────┐
│         PortFast Convergence (Optimized)                       │
└────────────────────────────────────────────────────────────────┘

Time (sec)    State         Activity
─────────────────────────────────────────────────────────────────
0             Link Up       Cable connected
              │
              ↓
<1            FORWARDING    Port immediately operational!
              │             End device can communicate
              ↓

Total Time: Less than 1 second!

Speed Improvement: 30-50x faster than normal STP
```

### How PortFast Works

```
┌────────────────────────────────────────────────────────────────┐
│              PortFast Operation Logic                          │
└────────────────────────────────────────────────────────────────┘

Port with PortFast enabled comes up:
    │
    ├──► Is this an access port to end device?
    │         │
    │         ├─► YES → Skip to FORWARDING immediately
    │         │         └─► User has instant connectivity
    │         │
    │         └─► NO → Follow normal STP process
    │                   (if BPDU received)
    │
    └──► BPDU Guard enabled?
              │
              ├─► YES → If BPDU received, shut down port (err-disabled)
              │         └─► Prevents accidental loops
              │
              └─► NO → If BPDU received, disable PortFast
                        └─► Port follows normal STP
```

### PortFast Key Characteristics

| Characteristic | Description |
|----------------|-------------|
| **Immediate Forwarding** | Port transitions directly to FORWARDING state |
| **BPDU Awareness** | Still sends/receives BPDUs (unless filtered) |
| **Automatic Disable** | PortFast disables if BPDU received (without BPDU Guard) |
| **TCN Suppression** | Does not generate TCN (Topology Change Notification) |
| **Safety Requirement** | Should ALWAYS be used with BPDU Guard |

### When to Use PortFast

✅ **DO use PortFast on:**
- Desktop/laptop access ports
- Single-attached servers
- VoIP phones
- Printers and network devices
- IP cameras
- Access points (if single-homed)
- Any port connecting to END DEVICES ONLY

❌ **DO NOT use PortFast on:**
- Trunk ports between switches
- Ports connecting to other switches
- Ports connecting to hubs
- Uplink ports
- Any port that could create a loop

---

## 🔧 PortFast Configuration

### Method 1: Per-Interface Configuration

**Recommended for selective deployment:**

```cisco
! Enter interface configuration mode
Switch(config)# interface fastethernet 0/1

! Enable PortFast on this interface
Switch(config-if)# spanning-tree portfast

! Warning message will appear:
%Warning: portfast should only be enabled on ports connected to a single
 host. Connecting hubs, concentrators, switches, bridges, etc... to this
 interface when portfast is enabled, can cause temporary bridging loops.
 Use with CAUTION

! Confirm by typing 'yes' or just press Enter to cancel
Switch(config-if)# spanning-tree portfast
%SPANTREE-2-PORTFAST: FastEthernet0/1 has been configured for PortFast.

! Exit interface configuration
Switch(config-if)# exit
```

**Configure on multiple interfaces:**

```cisco
! Configure PortFast on a range of interfaces
Switch(config)# interface range fastethernet 0/1 - 24
Switch(config-if-range)# spanning-tree portfast
%SPANTREE-2-PORTFAST: FastEthernet0/1-24 have been configured for PortFast.
Switch(config-if-range)# exit
```

---

### Method 2: Global Default Configuration

**Automatically enable on all access ports:**

```cisco
! Enable PortFast by default on all access ports
Switch(config)# spanning-tree portfast default

! This command affects:
! - All ports in access mode (not trunk)
! - Automatically applies to new access ports
! - Does NOT affect existing trunk ports
```

**Important Notes:**
- Only affects ports in **access mode** (not dynamic or trunk)
- Safer than manual configuration (no risk on trunk ports)
- Recommended for campus deployments

---

### Method 3: Per-VLAN Configuration (Rare)

```cisco
! Enable PortFast for all ports in a specific VLAN
Switch(config)# spanning-tree vlan 10 portfast
```

---

### Verify PortFast is NOT on Trunk Ports

```cisco
! Check trunk ports to ensure PortFast is disabled
Switch# show spanning-tree interface gigabitethernet 0/1 portfast

VLAN0001            enabled but inactive (trunk port)

! "enabled but inactive" = PortFast disabled on trunk (GOOD!)
```

---

## 🛡️ BPDU Guard

### What is BPDU Guard?

**BPDU Guard** is a security feature that **immediately disables** a PortFast-enabled port if it receives a BPDU (Bridge Protocol Data Unit). This prevents accidental connection of switches to access ports, which could cause bridging loops.

### Why BPDU Guard is Critical

```
┌────────────────────────────────────────────────────────────────┐
│       Without BPDU Guard (Potential Loop Scenario)             │
└────────────────────────────────────────────────────────────────┘

User connects unauthorized switch to access port:
    │
    ├─► PortFast enabled: Port immediately forwarding
    │   └─► Switch starts sending BPDUs
    │
    ├─► Access switch receives BPDU:
    │   └─► Disables PortFast (reverts to normal STP)
    │   └─► Temporary loop possible during transition!
    │
    └─► Potential Issues:
        ❌ Broadcast storm
        ❌ Network outage
        ❌ Topology instability
        ❌ CPU overload on switches


┌────────────────────────────────────────────────────────────────┐
│         With BPDU Guard (Safe Operation)                       │
└────────────────────────────────────────────────────────────────┘

User connects unauthorized switch to access port:
    │
    ├─► PortFast enabled: Port immediately forwarding
    │   └─► Switch starts sending BPDUs
    │
    ├─► Access switch receives BPDU:
    │   └─► BPDU Guard activated!
    │   └─► Port immediately SHUT DOWN (err-disabled)
    │
    └─► Result:
        ✅ Loop prevented
        ✅ Network protected
        ✅ Administrator alerted
        ✅ Port must be manually recovered
```

### BPDU Guard Configuration

#### **Method 1: Per-Interface (Recommended)**

```cisco
! Configure on specific interface
Switch(config)# interface fastethernet 0/1
Switch(config-if)# spanning-tree portfast
Switch(config-if)# spanning-tree bpduguard enable
Switch(config-if)# exit
```

#### **Method 2: Global Default**

```cisco
! Enable BPDU Guard on all PortFast-enabled ports
Switch(config)# spanning-tree portfast bpduguard default

! This applies to:
! - All ports with PortFast enabled
! - Automatically applies to new PortFast ports
! - Recommended for campus deployments
```

---

### BPDU Guard Verification

```cisco
! Check BPDU Guard status globally
Switch# show spanning-tree summary

Switch is in pvst mode
Root bridge for: none
Extended system ID           is enabled
Portfast Default             is enabled
PortFast BPDU Guard Default  is enabled  ← Enabled globally
Portfast BPDU Filter Default is disabled
```

```cisco
! Check BPDU Guard on specific interface
Switch# show spanning-tree interface fastethernet 0/1 detail

Port 1 (FastEthernet0/1) of VLAN0001 is forwarding
   Port path cost 19, Port priority 128, Port Identifier 128.1
   Designated root has priority 32769, address 0012.3456.7890
   Designated bridge has priority 32769, address 0012.3456.7890
   Designated port id is 128.1, designated path cost 0
   Timers: message age 0, forward delay 0, hold 0
   Number of transitions to forwarding state: 1
   Link type is point-to-point by default
   Bpdu guard is enabled                    ← BPDU Guard active
   BPDU: sent 15, received 0
```

---

### BPDU Guard Err-Disabled Recovery

When BPDU Guard shuts down a port:

```cisco
! Check err-disabled ports
Switch# show interfaces status err-disabled

Port      Name               Status       Reason               Err-disabled Vlans
Fa0/5     PC Port            err-disabled bpduguard

! View detailed error
Switch# show errdisable detect

ErrDisable Reason            Timer Status
-----------------            --------------
bpduguard                    Enabled

Timer interval: 300 seconds
```

**Manual Recovery:**

```cisco
! Option 1: Shutdown and no shutdown
Switch# configure terminal
Switch(config)# interface fastethernet 0/5
Switch(config-if)# shutdown
Switch(config-if)# no shutdown
Switch(config-if)# exit
```

**Automatic Recovery (Recommended):**

```cisco
! Enable automatic recovery for BPDU Guard violations
Switch(config)# errdisable recovery cause bpduguard

! Set recovery interval (default 300 seconds)
Switch(config)# errdisable recovery interval 300

! Verify
Switch# show errdisable recovery

ErrDisable Reason            Timer Status
-----------------            --------------
bpduguard                    Enabled

Timer interval: 300 seconds

Interfaces that will be enabled at the next timeout:
Interface    Errdisable reason    Time left(sec)
---------    -----------------    --------------
Fa0/5        bpduguard                   245
```

---

## 🔇 BPDU Filter

### What is BPDU Filter?

**BPDU Filter** prevents a port from sending or receiving BPDUs. This effectively makes the port **invisible to STP**.

⚠️ **WARNING:** BPDU Filter is **dangerous** and should be used with extreme caution!

### BPDU Filter vs BPDU Guard

| Feature | BPDU Guard | BPDU Filter |
|---------|------------|-------------|
| **Action on BPDU** | Err-disable port | Ignore BPDU |
| **Port State** | Shutdown (safe) | Stays up (dangerous!) |
| **Use Case** | Access ports (security) | Special scenarios only |
| **Safety** | Safe (prevents loops) | Unsafe (can cause loops) |
| **Recommendation** | ALWAYS use with PortFast | Avoid unless absolutely needed |

### BPDU Filter Configuration

#### **Method 1: Per-Interface (Dangerous!)**

```cisco
! Enable BPDU Filter on interface
Switch(config)# interface fastethernet 0/1
Switch(config-if)# spanning-tree bpdufilter enable
Switch(config-if)# exit

! WARNING: This port will:
! - NOT send BPDUs
! - NOT receive BPDUs (ignores them)
! - Create a loop if connected to another switch!
```

#### **Method 2: Global Default (Safer)**

```cisco
! Enable BPDU Filter globally on PortFast ports
Switch(config)# spanning-tree portfast bpdufilter default

! Behavior:
! - PortFast port sends 10 BPDUs on startup
! - If no BPDUs received, stops sending (filter active)
! - If BPDU received, disables BPDU filter AND PortFast
! - Port reverts to normal STP operation
```

### When to Use BPDU Filter (Rare Cases)

✅ **Acceptable use cases:**
- Connecting to provider networks where BPDUs must not be sent
- Testing scenarios in isolated lab environments
- Specific vendor equipment requiring no BPDUs

❌ **DO NOT use for:**
- Normal access ports (use BPDU Guard instead)
- Ports that could connect to switches
- Any production deployment without careful planning

---

## 📚 Complete Command Reference

### Basic PortFast Commands

```cisco
! ──────────────────────────────────────────────────────────
! PORTFAST CONFIGURATION
! ──────────────────────────────────────────────────────────

! Enable PortFast on single interface
Switch(config)# interface fastethernet 0/1
Switch(config-if)# spanning-tree portfast

! Enable PortFast on range of interfaces
Switch(config)# interface range fastethernet 0/1 - 24
Switch(config-if-range)# spanning-tree portfast

! Enable PortFast by default on all access ports (recommended)
Switch(config)# spanning-tree portfast default

! Disable PortFast on interface
Switch(config)# interface fastethernet 0/1
Switch(config-if)# no spanning-tree portfast

! Disable PortFast globally
Switch(config)# no spanning-tree portfast default
```

---

### BPDU Guard Commands

```cisco
! ──────────────────────────────────────────────────────────
! BPDU GUARD CONFIGURATION
! ──────────────────────────────────────────────────────────

! Enable BPDU Guard on single interface
Switch(config)# interface fastethernet 0/1
Switch(config-if)# spanning-tree bpduguard enable

! Enable BPDU Guard globally on all PortFast ports (recommended)
Switch(config)# spanning-tree portfast bpduguard default

! Disable BPDU Guard on interface
Switch(config)# interface fastethernet 0/1
Switch(config-if)# no spanning-tree bpduguard enable

! Disable BPDU Guard globally
Switch(config)# no spanning-tree portfast bpduguard default

! Enable automatic err-disable recovery
Switch(config)# errdisable recovery cause bpduguard
Switch(config)# errdisable recovery interval 300
```

---

### BPDU Filter Commands

```cisco
! ──────────────────────────────────────────────────────────
! BPDU FILTER CONFIGURATION (Use with Caution!)
! ──────────────────────────────────────────────────────────

! Enable BPDU Filter on single interface
Switch(config)# interface fastethernet 0/1
Switch(config-if)# spanning-tree bpdufilter enable

! Enable BPDU Filter globally on PortFast ports
Switch(config)# spanning-tree portfast bpdufilter default

! Disable BPDU Filter on interface
Switch(config)# interface fastethernet 0/1
Switch(config-if)# no spanning-tree bpdufilter enable

! Disable BPDU Filter globally
Switch(config)# no spanning-tree portfast bpdufilter default
```

---

### STP Verification Commands

```cisco
! ──────────────────────────────────────────────────────────
! VERIFICATION COMMANDS
! ──────────────────────────────────────────────────────────

! View STP summary (shows PortFast/BPDU Guard status)
Switch# show spanning-tree summary

! View STP configuration for all interfaces
Switch# show spanning-tree

! View STP for specific VLAN
Switch# show spanning-tree vlan 1

! Check PortFast status on interface
Switch# show spanning-tree interface fastethernet 0/1 portfast

! View detailed STP info for interface
Switch# show spanning-tree interface fastethernet 0/1 detail

! Check err-disabled ports
Switch# show interfaces status err-disabled

! View err-disable recovery configuration
Switch# show errdisable recovery

! View interface status
Switch# show interfaces status

! View running configuration for interface
Switch# show running-config interface fastethernet 0/1
```

---

### STP Troubleshooting Commands

```cisco
! ──────────────────────────────────────────────────────────
! TROUBLESHOOTING COMMANDS
! ──────────────────────────────────────────────────────────

! Debug STP events (use carefully!)
Switch# debug spanning-tree events

! Debug BPDU transmission/reception
Switch# debug spanning-tree bpdu

! Clear spanning-tree counters
Switch# clear spanning-tree detected-protocols

! View STP inconsistencies
Switch# show spanning-tree inconsistentports

! View root bridge information
Switch# show spanning-tree root

! View bridge ID
Switch# show spanning-tree bridge
```

---

### Additional Security Commands

```cisco
! ──────────────────────────────────────────────────────────
! ADDITIONAL STP SECURITY FEATURES
! ──────────────────────────────────────────────────────────

! Enable Root Guard (prevents unauthorized root bridge)
Switch(config)# interface gigabitethernet 0/1
Switch(config-if)# spanning-tree guard root

! Enable Loop Guard (detects unidirectional links)
Switch(config)# interface gigabitethernet 0/1
Switch(config-if)# spanning-tree guard loop

! Set STP priority (make this switch root)
Switch(config)# spanning-tree vlan 1 priority 4096

! Set port priority
Switch(config)# interface fastethernet 0/1
Switch(config-if)# spanning-tree vlan 1 port-priority 64

! Set port cost
Switch(config)# interface fastethernet 0/1
Switch(config-if)# spanning-tree vlan 1 cost 19
```

---

## 📝 Configuration Examples

### Example 1: Single Access Port Configuration

```cisco
!
! ──────────────────────────────────────────────────────────
! BASIC ACCESS PORT WITH PORTFAST + BPDU GUARD
! ──────────────────────────────────────────────────────────
!
! Configure interface for end device
Switch# configure terminal
Switch(config)# interface fastethernet 0/5
!
! Description for documentation
Switch(config-if)# description ** USER PC - PORTFAST ENABLED **
!
! Set to access mode (not trunk)
Switch(config-if)# switchport mode access
!
! Assign to VLAN 10
Switch(config-if)# switchport access vlan 10
!
! Enable PortFast for instant connectivity
Switch(config-if)# spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single host.
Switch(config-if)# 
%SPANTREE-2-PORTFAST: FastEthernet0/5 has been configured for PortFast.
!
! Enable BPDU Guard for security
Switch(config-if)# spanning-tree bpduguard enable
!
! Exit interface configuration
Switch(config-if)# exit
!
! Save configuration
Switch(config)# exit
Switch# copy running-config startup-config
```

---

### Example 2: Multiple Access Ports Configuration

```cisco
!
! ──────────────────────────────────────────────────────────
! CONFIGURE PORTFAST ON MULTIPLE PORTS
! ──────────────────────────────────────────────────────────
!
Switch# configure terminal
!
! Configure range of access ports (FastEthernet 0/1 through 0/24)
Switch(config)# interface range fastethernet 0/1 - 24
!
! Description
Switch(config-if-range)# description ** USER ACCESS PORTS **
!
! Set to access mode
Switch(config-if-range)# switchport mode access
!
! Assign to VLAN 10
Switch(config-if-range)# switchport access vlan 10
!
! Enable PortFast on all interfaces in range
Switch(config-if-range)# spanning-tree portfast
%SPANTREE-2-PORTFAST: FastEthernet0/1-24 have been configured for PortFast.
!
! Enable BPDU Guard on all interfaces
Switch(config-if-range)# spanning-tree bpduguard enable
!
! Exit range configuration
Switch(config-if-range)# exit
Switch(config)# exit
Switch# write memory
```

---

### Example 3: Global PortFast Default (Recommended)

```cisco
!
! ──────────────────────────────────────────────────────────
! GLOBAL PORTFAST AND BPDU GUARD CONFIGURATION
! Best practice for campus deployments
! ──────────────────────────────────────────────────────────
!
Switch# configure terminal
!
! Enable PortFast by default on all access ports
Switch(config)# spanning-tree portfast default
%Warning: this command enables portfast by default on all interfaces.
You should now disable portfast explicitly on switched ports leading
to hubs, switches and bridges as they may create temporary bridging loops.
!
! Enable BPDU Guard by default on all PortFast ports
Switch(config)# spanning-tree portfast bpduguard default
!
! Enable automatic recovery from BPDU Guard violations
Switch(config)# errdisable recovery cause bpduguard
!
! Set recovery interval to 5 minutes
Switch(config)# errdisable recovery interval 300
!
! Exit and save
Switch(config)# exit
Switch# copy running-config startup-config
```

---

### Example 4: Complete Access Switch Configuration

```cisco
!
! ──────────────────────────────────────────────────────────
! COMPLETE ACCESS SWITCH CONFIGURATION
! Includes PortFast, BPDU Guard, and additional security
! ──────────────────────────────────────────────────────────
!
hostname Access-SW1
!
! Enable VTP (optional)
vtp mode transparent
!
! Create VLANs
vlan 10
 name DATA
vlan 20
 name VOICE
vlan 99
 name MANAGEMENT
!
! Global STP configuration
spanning-tree mode rapid-pvst
spanning-tree portfast default
spanning-tree portfast bpduguard default
!
! Err-disable recovery
errdisable recovery cause bpduguard
errdisable recovery interval 300
!
! ──────────────────────────────────────────────────────────
! UPLINK CONFIGURATION (Trunk to Core)
! ──────────────────────────────────────────────────────────
!
interface GigabitEthernet0/1
 description ** UPLINK TO CORE-SW1 **
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
 switchport trunk native vlan 99
 spanning-tree portfast disable
 no spanning-tree bpduguard enable
 spanning-tree guard root
!
! ──────────────────────────────────────────────────────────
! ACCESS PORT CONFIGURATION (User PCs)
! ──────────────────────────────────────────────────────────
!
interface range FastEthernet0/1 - 20
 description ** USER DATA PORTS **
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
!
! ──────────────────────────────────────────────────────────
! VOICE PORTS (VoIP Phones with PC)
! ──────────────────────────────────────────────────────────
!
interface range FastEthernet0/21 - 24
 description ** VOICE/DATA PORTS **
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
 mls qos trust cos
!
! ──────────────────────────────────────────────────────────
! MANAGEMENT INTERFACE
! ──────────────────────────────────────────────────────────
!
interface Vlan99
 description ** MANAGEMENT **
 ip address 192.168.99.11 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.99.1
!
! ──────────────────────────────────────────────────────────
! SECURITY AND MANAGEMENT
! ──────────────────────────────────────────────────────────
!
! Enable SSH
ip domain-name company.local
crypto key generate rsa modulus 2048
ip ssh version 2
!
! Console line
line con 0
 logging synchronous
 exec-timeout 5 0
!
! VTY lines (Telnet/SSH)
line vty 0 15
 transport input ssh
 exec-timeout 10 0
 logging synchronous
!
! Save configuration
end
copy running-config startup-config
```

---

## ✅ Verification and Testing

### Test 1: Verify PortFast Configuration

```cisco
! ──────────────────────────────────────────────────────────
! CHECK GLOBAL PORTFAST STATUS
! ──────────────────────────────────────────────────────────

Switch# show spanning-tree summary

Switch is in rapid-pvst mode
Root bridge for: none
Extended system ID           is enabled
Portfast Default             is enabled      ← PortFast globally enabled
PortFast BPDU Guard Default  is enabled      ← BPDU Guard globally enabled
Portfast BPDU Filter Default is disabled
Loopguard Default            is disabled
EtherChannel misconfig guard is enabled
UplinkFast                   is disabled
BackboneFast                 is disabled
Configured Pathcost method used is short

Name                   Blocking Listening Learning Forwarding STP Active
---------------------- -------- --------- -------- ---------- ----------
VLAN0001                     0         0        0         25         25
VLAN0010                     0         0        0         24         24
---------------------- -------- --------- -------- ---------- ----------
2 vlans                      0         0        0         49         49
```

---

### Test 2: Check Specific Interface PortFast Status

```cisco
! ──────────────────────────────────────────────────────────
! VERIFY PORTFAST ON SPECIFIC INTERFACE
! ──────────────────────────────────────────────────────────

Switch# show spanning-tree interface fastethernet 0/1 portfast

VLAN0010                enabled      ← PortFast is enabled

! Alternative: Detailed view
Switch# show spanning-tree interface fastethernet 0/1 detail

 Port 1 (FastEthernet0/1) of VLAN0010 is forwarding
   Port path cost 19, Port priority 128, Port Identifier 128.1.
   Designated root has priority 4096, address 0011.2233.4455
   Designated bridge has priority 32768, address 0011.2233.4466
   Designated port id is 128.1, designated path cost 4
   Timers: message age 1, forward delay 0, hold 0
   Number of transitions to forwarding state: 1
   The port is in the portfast mode           ← Confirmed
   Link type is point-to-point by default
   Bpdu guard is enabled                      ← BPDU Guard confirmed
   BPDU: sent 245, received 0
```

---

### Test 3: Measure Port Convergence Time

**Without PortFast:**

```cisco
! Disable PortFast temporarily
Switch(config)# interface fastethernet 0/1
Switch(config-if)# no spanning-tree portfast

! Shutdown port
Switch(config-if)# shutdown

! Bring up port and measure time
Switch(config-if)# no shutdown
! Start timer...

! Watch port state changes
Switch# show spanning-tree interface fastethernet 0/1

Port 1 (FastEthernet0/1) of VLAN0010 is blocking    ← 0-20 seconds
Port 1 (FastEthernet0/1) of VLAN0010 is listening   ← 20-35 seconds
Port 1 (FastEthernet0/1) of VLAN0010 is learning    ← 35-50 seconds
Port 1 (FastEthernet0/1) of VLAN0010 is forwarding  ← 50+ seconds

! Total time: ~30-50 seconds
```

**With PortFast:**

```cisco
! Enable PortFast
Switch(config)# interface fastethernet 0/1
Switch(config-if)# spanning-tree portfast

! Shutdown port
Switch(config-if)# shutdown

! Bring up port
Switch(config-if)# no shutdown

! Check immediately
Switch# show spanning-tree interface fastethernet 0/1

Port 1 (FastEthernet0/1) of VLAN0010 is forwarding  ← Instant!

! Total time: <1 second
```

---

### Test 4: Test BPDU Guard

**Scenario: Connect a switch to access port**

```cisco
! Before test - port is up and forwarding
Switch# show interfaces fastethernet 0/5 status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/5     User PC Port       connected    10         a-full  a-100 10/100BaseTX

! Connect a switch to Fa0/5 (will send BPDUs)
! Port should immediately go err-disabled

Switch# show interfaces fastethernet 0/5 status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/5     User PC Port       err-disabled 10         a-full  a-100 10/100BaseTX

! Check reason
Switch# show interfaces status err-disabled

Port      Name               Status       Reason               Err-disabled Vlans
Fa0/5     User PC Port       err-disabled bpduguard           

! View logs
Switch# show logging | include BPDU

%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Fa0/5 with BPDU Guard enabled. Disabling port.
%PM-4-ERR_DISABLE: bpduguard error detected on Fa0/5, putting Fa0/5 in err-disable state
```

**Recovery:**

```cisco
! Manual recovery
Switch(config)# interface fastethernet 0/5
Switch(config-if)# shutdown
Switch(config-if)# no shutdown

! Or wait for automatic recovery (if configured)
Switch# show errdisable recovery

ErrDisable Reason            Timer Status
-----------------            --------------
bpduguard                    Enabled

Timer interval: 300 seconds

Interfaces that will be enabled at the next timeout:
Interface    Errdisable reason    Time left(sec)
---------    -----------------    --------------
Fa0/5        bpduguard                   156
```

---

### Test 5: Verify Interface Status Summary

```cisco
Switch# show interfaces status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     PC-1               connected    10         a-full  a-100 10/100BaseTX
Fa0/2     PC-2               connected    10         a-full  a-100 10/100BaseTX
Fa0/3     PC-3               notconnect   10           auto   auto 10/100BaseTX
Fa0/4     Printer            connected    10         a-full  a-100 10/100BaseTX
Fa0/5     Unauthorized SW    err-disabled 10         a-full  a-100 10/100BaseTX
Gi0/1     UPLINK TO CORE     connected    trunk      a-full a-1000 1000BaseSX
```

---

### Test 6: Monitor STP Topology Changes

```cisco
! View STP topology change notifications
Switch# show spanning-tree vlan 10

VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    4096
             Address     0011.2233.4455
             Cost        4
             Port        25 (GigabitEthernet0/1)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32768  (priority 32768 sys-id-ext 10)
             Address     0011.2233.4466
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  300 sec

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi0/1               Root FWD 4         128.25   P2p 
Fa0/1               Desg FWD 19        128.1    P2p Edge   ← PortFast (Edge)
Fa0/2               Desg FWD 19        128.2    P2p Edge   ← PortFast (Edge)
Fa0/3               Desg FWD 19        128.3    P2p Edge   ← PortFast (Edge)

! "Edge" indicates PortFast is active
```

---

## 📋 Best Practices

### ✅ DO These Things

1. **Always use PortFast with BPDU Guard**
   ```cisco
   Switch(config)# spanning-tree portfast default
   Switch(config)# spanning-tree portfast bpduguard default
   ```

2. **Use global configuration for consistency**
   - Easier to manage
   - Automatically applies to new ports
   - Reduces configuration errors

3. **Enable err-disable recovery**
   ```cisco
   Switch(config)# errdisable recovery cause bpduguard
   Switch(config)# errdisable recovery interval 300
   ```

4. **Document PortFast ports**
   ```cisco
   Switch(config-if)# description ** USER PC - PORTFAST ENABLED **
   ```

5. **Use Root Guard on uplinks**
   ```cisco
   Switch(config-if)# spanning-tree guard root
   ```

6. **Regularly verify configuration**
   ```cisco
   Switch# show spanning-tree summary
   Switch# show interfaces status err-disabled
   ```

7. **Enable Rapid-PVST+ or MST**
   ```cisco
   Switch(config)# spanning-tree mode rapid-pvst
   ```

8. **Combine with port security**
   ```cisco
   Switch(config-if)# switchport port-security
   Switch(config-if)# switchport port-security maximum 2
   ```

---

### ❌ DON'T Do These Things

1. **Never enable PortFast on trunk ports**
   - Can cause bridging loops
   - Defeats purpose of STP
   - Network outage risk

2. **Don't use PortFast without BPDU Guard**
   - Security vulnerability
   - Allows unauthorized switches
   - Potential loops

3. **Avoid BPDU Filter in production**
   - Dangerous feature
   - Can create hidden loops
   - Use BPDU Guard instead

4. **Don't ignore err-disabled ports**
   - Investigate the cause
   - Don't just enable without fixing root issue
   - Could indicate security breach

5. **Don't mix PortFast with aggressive timers**
   - PortFast makes timers irrelevant on access ports
   - Focus tuning on uplink/trunk ports only

6. **Don't disable STP entirely**
   - Always keep STP enabled
   - Even with no redundancy
   - Future-proofs network

---

### Configuration Checklist

```
Access Switch Configuration Checklist:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Global Configuration:
☑ spanning-tree mode rapid-pvst
☑ spanning-tree portfast default
☑ spanning-tree portfast bpduguard default
☑ errdisable recovery cause bpduguard
☑ errdisable recovery interval 300

Uplink/Trunk Ports:
☑ switchport mode trunk
☑ spanning-tree portfast disable
☑ no spanning-tree bpduguard
☑ spanning-tree guard root (optional)

Access Ports:
☑ switchport mode access
☑ switchport access vlan X
☑ spanning-tree portfast (or rely on default)
☑ spanning-tree bpduguard enable (or rely on default)
☑ switchport port-security (optional)
☑ description (documentation)

Verification:
☑ show spanning-tree summary
☑ show spanning-tree interface X detail
☑ show interfaces status
☑ show interfaces status err-disabled
☑ Test connectivity with end device
☑ Test BPDU Guard with switch connection
☑ Document configuration
```

---

## 📚 CCNP SCOR Exam Topics

This lab covers the following **CCNP SCOR 350-701** exam objectives:

### 3.0 Network Security (20%)

#### 3.2 Configure and verify network infrastructure security methods

**Specifically:**
- ✅ **3.2.a Layer 2 methods**
  - Spanning Tree Protocol features
  - PortFast ⭐ **IMPORTANT**
  - BPDU Guard ⭐ **IMPORTANT**
  - Root Guard
  - Loop Guard

---

### Exam Topic Breakdown

| Topic | Exam Weight | Lab Coverage | Importance |
|-------|-------------|--------------|------------|
| **PortFast Configuration** | MEDIUM | ✅ Complete | IMPORTANT |
| **BPDU Guard** | MEDIUM | ✅ Complete | IMPORTANT |
| **STP Security** | MEDIUM | ✅ Complete | IMPORTANT |
| **STP Convergence** | LOW | ✅ Complete | GOOD TO KNOW |
| **Root Guard** | LOW | ✅ Mentioned | GOOD TO KNOW |
| **STP Troubleshooting** | MEDIUM | ✅ Complete | IMPORTANT |

---

### Exam Preparation Checklist

**Configuration Skills:**
- [ ] Enable PortFast globally and per-interface
- [ ] Configure BPDU Guard
- [ ] Set up err-disable recovery
- [ ] Identify appropriate ports for PortFast
- [ ] Distinguish trunk vs access port STP configuration
- [ ] Configure Root Guard on uplinks

**Verification Skills:**
- [ ] `show spanning-tree summary`
- [ ] `show spanning-tree interface X portfast`
- [ ] `show spanning-tree interface X detail`
- [ ] `show interfaces status err-disabled`
- [ ] `show errdisable recovery`

**Conceptual Understanding:**
- [ ] STP port states and timers
- [ ] PortFast operation and benefits
- [ ] BPDU Guard vs BPDU Filter
- [ ] When to use/not use PortFast
- [ ] Security implications of STP features
- [ ] Convergence time with and without PortFast

---

### Common Exam Questions

**Question 1:**
*An administrator wants to reduce the time it takes for workstation ports to become active. Which command should be used?*

A. `spanning-tree mode rapid-pvst`  
B. `spanning-tree portfast`  
C. `spanning-tree uplinkfast`  
D. `spanning-tree backbonefast`  

**Answer:** B

---

**Question 2:**
*Which security feature should always be enabled with PortFast to prevent bridging loops?*

A. Port Security  
B. BPDU Filter  
C. BPDU Guard  
D. Root Guard  

**Answer:** C

---

**Question 3:**
*A port configured with PortFast receives a BPDU. What happens if BPDU Guard is NOT enabled?*

A. Port is err-disabled  
B. PortFast is disabled, port follows normal STP  
C. BPDU is ignored  
D. Port remains in forwarding with PortFast active  

**Answer:** B

---

## 🔍 Troubleshooting

### Issue 1: Port Not Coming Up Instantly

**Symptoms:**
- PortFast configured but port still takes 30+ seconds
- End device connectivity delayed
- DHCP timeouts

**Diagnosis:**
```cisco
Switch# show spanning-tree interface fastethernet 0/1 portfast

VLAN0010                disabled      ← PortFast NOT enabled!
```

**Possible Causes:**

1. **PortFast not actually enabled**
2. **Port is in trunk mode** (PortFast doesn't work on trunks)
3. **BPDU received** (PortFast auto-disables)

**Solutions:**

```cisco
! Verify port mode
Switch# show interfaces fastethernet 0/1 switchport

Name: Fa0/1
Switchport: Enabled
Administrative Mode: trunk        ← Problem: Port is trunk!
Operational Mode: trunk

! Fix: Change to access mode
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# spanning-tree portfast

! Or verify PortFast is enabled
Switch# show spanning-tree interface fastethernet 0/1 detail
! Look for: "The port is in the portfast mode"
```

---

### Issue 2: BPDU Guard Not Working

**Symptoms:**
- Connected switch to access port
- Port did NOT go err-disabled
- No BPDU Guard violation logged

**Diagnosis:**
```cisco
Switch# show spanning-tree interface fastethernet 0/5 detail

Port 5 (FastEthernet0/5) of VLAN0010 is forwarding
   ...
   The port is in the portfast mode
   Bpdu guard is disabled              ← Problem!
```

**Solution:**

```cisco
! Enable BPDU Guard
Switch(config)# interface fastethernet 0/5
Switch(config-if)# spanning-tree bpduguard enable

! Or enable globally
Switch(config)# spanning-tree portfast bpduguard default
```

---

### Issue 3: All Ports Err-Disabled After Configuration

**Symptoms:**
- Enabled PortFast globally
- Multiple ports went err-disabled
- Network-wide outage

**Diagnosis:**
```cisco
Switch# show interfaces status err-disabled

Port      Name               Status       Reason               Err-disabled Vlans
Fa0/1     Access Point       err-disabled bpduguard
Fa0/5     User Switch        err-disabled bpduguard
Fa0/10    Hub                err-disabled bpduguard
```

**Cause:** Devices sending BPDUs (switches, APs with STP, hubs with connected switches)

**Solution:**

```cisco
! Disable PortFast on ports that connect to network devices
Switch(config)# interface fastethernet 0/1
Switch(config-if)# no spanning-tree portfast
Switch(config-if)# no spanning-tree bpduguard enable

! Recover err-disabled ports
Switch(config-if)# shutdown
Switch(config-if)# no shutdown
```

---

### Issue 4: Err-Disabled Ports Not Recovering

**Symptoms:**
- BPDU Guard triggered
- Automatic recovery configured
- Port still err-disabled after timeout

**Diagnosis:**
```cisco
Switch# show errdisable recovery

ErrDisable Reason            Timer Status
-----------------            --------------
bpduguard                    Disabled      ← Recovery not enabled!

Timer interval: 300 seconds
```

**Solution:**

```cisco
! Enable automatic recovery
Switch(config)# errdisable recovery cause bpduguard
Switch(config)# errdisable recovery interval 300

! Verify
Switch# show errdisable recovery

ErrDisable Reason            Timer Status
-----------------            --------------
bpduguard                    Enabled       ← Fixed!

Timer interval: 300 seconds
```

---

### Issue 5: PortFast Working but Connectivity Still Slow

**Symptoms:**
- PortFast enabled and verified
- Port goes to forwarding instantly
- But DHCP still times out

**Possible Causes:**

1. **Duplex mismatch** (causes packet loss)
2. **Speed mismatch**
3. **DHCP server issue** (not switch related)
4. **Port security learning** (blocking initial packets)

**Diagnosis:**

```cisco
! Check for duplex/speed issues
Switch# show interfaces fastethernet 0/1

FastEthernet0/1 is up, line protocol is up (connected)
  Full-duplex, 100Mb/s, media type is 10/100BaseTX
  
! Look for input/output errors
Switch# show interfaces fastethernet 0/1 | include errors

  0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
  0 output errors, 0 collisions, 0 interface resets

! If errors present, check duplex
Switch(config)# interface fastethernet 0/1
Switch(config-if)# duplex auto
Switch(config-if)# speed auto
```

---

## 💻 Lab Requirements

### Hardware Requirements

**Minimum:**
- 2x Cisco switches (1 core, 1 access)
- 1x PC or laptop
- Ethernet cables

**Recommended:**
- 1x Cisco Catalyst 3560/3750 (core/distribution)
- 3x Cisco Catalyst 2960 (access switches)
- 3x PCs or VMs (end devices)
- 1x VoIP phone (for voice VLAN testing)
- Ethernet cables

---

### Software Requirements

**Cisco IOS:**
- Minimum: IOS 12.2(55)SE
- Recommended: IOS 15.0 or higher
- Features required: PortFast, BPDU Guard, Rapid-PVST+

**Verify IOS:**
```cisco
Switch# show version
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE11
```

---

### Virtualization Platforms

**Supported:**
- GNS3 (with IOU/IOSv images)
- EVE-NG
- Cisco Packet Tracer (limited STP features)
- VIRL/CML

---

## 📖 Additional Resources

### Official Cisco Documentation

- [PortFast Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swstp.html#wp1054608)
- [BPDU Guard and BPDU Filter](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/10586-65.html)
- [CCNP Security SCOR 350-701 Official Cert Guide](https://www.ciscopress.com/store/ccnp-security-securing-networks-with-cisco-firepower-9780136595380)

### Training Resources

- [INE CCNP Security](https://ine.com/collections/ccnp-security-training)
- [CBT Nuggets CCNP Security](https://www.cbtnuggets.com/certification-playlist/cisco-ccnp-security)
- [NetworkLessons - STP PortFast](https://networklessons.com/cisco/ccnp-switch/spanning-tree-portfast)

### Community Resources

- [Cisco Learning Network](https://learningnetwork.cisco.com/)
- [Reddit r/ccnp](https://www.reddit.com/r/ccnp/)

---

## ⚠️ Legal Disclaimer

This educational material is for **CCNP SCOR 350-701 exam preparation** and authorized lab environments only.

**License:** Educational Use  
**Copyright:** © 2025 CCNP Security Lab Series  

---

## 🤝 Contributing

Contributions welcome!

1. Fork repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Create Pull Request

---

## 📊 Lab Statistics

| Metric | Value |
|--------|-------|
| **Difficulty** | Beginner-Intermediate |
| **Time Required** | 2-3 hours |
| **SCOR Exam Relevance** | ⭐⭐⭐⭐ (IMPORTANT) |
| **Hands-On** | 70% |
| **Theory** | 30% |

---

## ✅ Completion Checklist

### Setup
- [ ] Topology built
- [ ] IP addressing configured
- [ ] Basic connectivity verified

### Configuration
- [ ] PortFast enabled globally
- [ ] BPDU Guard configured
- [ ] Err-disable recovery set up
- [ ] Configuration saved

### Testing
- [ ] Convergence time measured
- [ ] BPDU Guard tested
- [ ] Recovery verified
- [ ] Documentation completed

---

## 🎯 Key Takeaways

1. ✅ **PortFast = Instant Connectivity** for end devices
2. ✅ **Always use BPDU Guard** with PortFast
3. ✅ **30-50 seconds → <1 second** convergence improvement
4. ✅ **Never on trunk ports** - access ports only
5. ✅ **Global configuration** is best practice
6. ✅ **BPDU Filter is dangerous** - avoid in production
7. ✅ **Err-disable recovery** should be enabled
8. ✅ **Security + Performance** working together

---

**Good luck with your CCNP SCOR 350-701 exam! 🚀**
