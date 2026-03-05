# CCNP SCOR 350-701 - LAN Security: Protected Ports & Private VLANs

[![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-blue)](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)
[![License](https://img.shields.io/badge/License-Educational-green.svg)](LICENSE)
[![Lab Status](https://img.shields.io/badge/Lab-Verified-success.svg)](README.md)
[![Security](https://img.shields.io/badge/Topic-Layer%202%20Isolation-red.svg)](README.md)

> **Complete guide to Protected Ports and Private VLANs for CCNP Security SCOR 350-701 certification - Implementing Layer 2 traffic isolation and security**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Topology](#lab-topology)
- [Protected Ports](#protected-ports)
  - [What are Protected Ports?](#what-are-protected-ports)
  - [Protected Ports Configuration](#protected-ports-configuration)
  - [Protected Ports Use Cases](#protected-ports-use-cases)
- [Private VLANs (PVLANs)](#private-vlans-pvlans)
  - [What are Private VLANs?](#what-are-private-vlans)
  - [PVLAN Port Types](#pvlan-port-types)
  - [PVLAN VLAN Types](#pvlan-vlan-types)
  - [How PVLANs Work](#how-pvlans-work)
- [Complete Command Reference](#complete-command-reference)
- [Configuration Examples](#configuration-examples)
- [Verification and Testing](#verification-and-testing)
- [CCNP SCOR Exam Topics](#ccnp-scor-exam-topics)
- [Troubleshooting](#troubleshooting)
- [Real-World Scenarios](#real-world-scenarios)
- [Best Practices](#best-practices)

---

## 🔍 Overview

This repository provides comprehensive coverage of two critical Layer 2 security features:

1. **Protected Ports** - Simple port isolation within a single switch
2. **Private VLANs (PVLANs)** - Advanced VLAN segmentation and isolation

Both features are essential for the **Cisco CCNP Security SCOR 350-701** certification exam.

### What You'll Learn

✅ **Protected Ports** - Simple Layer 2 isolation between ports  
✅ **Private VLANs** - Advanced VLAN segmentation techniques  
✅ **PVLAN Port Types** - Promiscuous, Isolated, and Community  
✅ **PVLAN VLAN Types** - Primary, Isolated, and Community VLANs  
✅ **Complete Configuration** - Step-by-step implementation  
✅ **Verification Techniques** - Testing and validation  
✅ **Real-world Use Cases** - Practical applications  
✅ **Troubleshooting** - Common issues and solutions  

### Feature Comparison

| Feature | Protected Ports | Private VLANs |
|---------|----------------|---------------|
| **Complexity** | Simple | Advanced |
| **Scope** | Single switch only | Multi-switch capable |
| **Granularity** | Port-level | VLAN + Port-level |
| **Flexibility** | Limited | High |
| **Use Case** | Small networks, simple isolation | Enterprise, data centers, service providers |
| **Configuration** | One command per port | Multiple VLANs + port associations |
| **Layer 3 Routing** | Not supported | Supported via promiscuous ports |

---

## 🌐 Lab Topology

![Network Topology](topology.png)

### Topology Overview

```
                    ┌─────────────────────────────┐
                    │       Core Router           │
                    │      192.168.1.1/24         │
                    │    (Default Gateway)        │
                    └──────────┬──────────────────┘
                               │ Gi0/24
                               │ PROMISCUOUS PORT
                               │ (PVLAN)
                    ┌──────────┴──────────────────┐
                    │   Distribution Switch       │
                    │   Primary VLAN: 100         │
                    │   Isolated VLAN: 101        │
                    │   Community VLAN: 102-103   │
                    └──────────┬──────────────────┘
                               │
           ┌───────────────────┼───────────────────┬───────────────────┐
           │                   │                   │                   │
    ISOLATED PORT      ISOLATED PORT       COMMUNITY PORT      COMMUNITY PORT
    (Cannot talk       (Cannot talk        (Can talk to        (Can talk to
     to each other)     to each other)      same community)     same community)
           │                   │                   │                   │
    ┌──────┴──────┐    ┌──────┴──────┐    ┌──────┴──────┐    ┌──────┴──────┐
    │  Guest PC1  │    │  Guest PC2  │    │   Server1   │    │   Server2   │
    │192.168.1.10 │    │192.168.1.11 │    │192.168.1.20 │    │192.168.1.21 │
    │   (VLAN 101)│    │   (VLAN 101)│    │   (VLAN 102)│    │   (VLAN 102)│
    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘

    PROTECTED PORTS SCENARIO (Alternative):
    ┌──────────────────────────────────────────────────────────────────┐
    │                    Access Switch                                 │
    │                    (Protected Ports)                             │
    └──────────────────────────────────────────────────────────────────┘
           │                   │                   │                   │
    PROTECTED PORT      PROTECTED PORT       PROTECTED PORT       NORMAL PORT
    (Cannot talk        (Cannot talk        (Cannot talk          (Can talk to
     to protected)       to protected)       to protected)         anyone)
           │                   │                   │                   │
    ┌──────┴──────┐    ┌──────┴──────┐    ┌──────┴──────┐    ┌──────┴──────┐
    │  Hotel      │    │  Hotel      │    │  Hotel      │    │   Hotel     │
    │  Room 101   │    │  Room 102   │    │  Room 103   │    │   Staff     │
    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

### Topology Components

#### Private VLAN Topology

| Device | PVLAN Role | VLAN | IP Address | Port Type |
|--------|-----------|------|------------|-----------|
| **Router** | Gateway | 100 (Primary) | 192.168.1.1/24 | Promiscuous |
| **Guest PC1** | Isolated Host | 101 (Isolated) | 192.168.1.10/24 | Isolated |
| **Guest PC2** | Isolated Host | 101 (Isolated) | 192.168.1.11/24 | Isolated |
| **Server1** | Community Member | 102 (Community) | 192.168.1.20/24 | Community |
| **Server2** | Community Member | 102 (Community) | 192.168.1.21/24 | Community |

#### Protected Ports Topology

| Device | Role | IP Address | Port Status |
|--------|------|------------|-------------|
| **Hotel Room 101** | Guest Device | DHCP | PROTECTED |
| **Hotel Room 102** | Guest Device | DHCP | PROTECTED |
| **Hotel Room 103** | Guest Device | DHCP | PROTECTED |
| **Hotel Staff** | Management | DHCP | NORMAL |
| **Hotel Server** | Shared Resource | 192.168.1.100 | NORMAL |

---

## 🔒 Protected Ports

### What are Protected Ports?

**Protected Ports** (also called **Private Ports**) is a simple Cisco feature that prevents communication between ports on the same switch. It provides basic Layer 2 isolation without the complexity of VLANs.

### Key Characteristics

✅ **Unidirectional Isolation** - Protected ports cannot talk to each other  
✅ **Can reach non-protected ports** - Normal ports can communicate with protected ports  
✅ **Single Switch Only** - Isolation works only on local switch  
✅ **Simple Configuration** - One command per port  
✅ **Same VLAN** - All ports remain in the same VLAN  
✅ **No routing impact** - Layer 3 routing unaffected  

### Communication Matrix - Protected Ports

```
┌────────────────────────────────────────────────────────────────┐
│              Protected Ports Communication Matrix              │
└────────────────────────────────────────────────────────────────┘

                  Protected    Protected    Normal      Router/
                  Port 1       Port 2       Port        Gateway
                  ──────────────────────────────────────────────
Protected Port 1  │    -      │    ✗       │    ✓      │   ✓
Protected Port 2  │    ✗      │    -       │    ✓      │   ✓
Normal Port       │    ✓      │    ✓       │    ✓      │   ✓
Router/Gateway    │    ✓      │    ✓       │    ✓      │   -

Legend:
  ✓ = Communication ALLOWED
  ✗ = Communication BLOCKED
  - = Self (not applicable)
```

### How Protected Ports Work

```
┌────────────────────────────────────────────────────────────────┐
│           Protected Ports Forwarding Behavior                  │
└────────────────────────────────────────────────────────────────┘

Scenario 1: Protected Port → Protected Port
────────────────────────────────────────────
PC1 (Fa0/1 - PROTECTED) → PC2 (Fa0/2 - PROTECTED)
    │
    ├──► Switch checks destination port
    │    Destination: Fa0/2
    │    Status: PROTECTED
    │
    └──► RESULT: ✗ BLOCKED (both ports protected)

Scenario 2: Protected Port → Normal Port
────────────────────────────────────────────
PC1 (Fa0/1 - PROTECTED) → Server (Fa0/10 - NORMAL)
    │
    ├──► Switch checks destination port
    │    Destination: Fa0/10
    │    Status: NORMAL
    │
    └──► RESULT: ✓ ALLOWED (destination is normal)

Scenario 3: Normal Port → Protected Port
────────────────────────────────────────────
Server (Fa0/10 - NORMAL) → PC1 (Fa0/1 - PROTECTED)
    │
    ├──► Switch checks source port
    │    Source: Fa0/10
    │    Status: NORMAL
    │
    └──► RESULT: ✓ ALLOWED (source is normal)
```

---

## ⚙️ Protected Ports Configuration

### Step-by-Step Configuration

#### **Step 1: Identify Ports to Protect**

```cisco
! View all interfaces
Switch# show ip interface brief

! Check current VLAN assignments
Switch# show vlan brief
```

---

#### **Step 2: Configure Protected Ports**

```cisco
! Enter global configuration mode
Switch# configure terminal

! Configure single protected port
Switch(config)# interface fastethernet 0/1
Switch(config-if)# description "Hotel Room 101 - Protected"
Switch(config-if)# switchport protected
Switch(config-if)# exit

! Configure multiple protected ports at once
Switch(config)# interface range fastethernet 0/1 - 20
Switch(config-if-range)# switchport protected
Switch(config-if-range)# exit

! Save configuration
Switch(config)# exit
Switch# copy running-config startup-config
```

**Command Explanation:**

| Command | Purpose |
|---------|---------|
| `switchport protected` | Enables protected port feature on interface |
| `no switchport protected` | Removes protected port feature |

---

#### **Step 3: Verify Protected Ports**

```cisco
! Method 1: Check specific interface
Switch# show interfaces fastethernet 0/1 switchport | include Protected

! Expected output:
Protected: true

! Method 2: Show all protected ports (IOS 15.0+)
Switch# show interfaces switchport | include Name|Protected

! Example output:
Name: Fa0/1
Protected: true
Name: Fa0/2
Protected: true
Name: Fa0/3
Protected: true
Name: Fa0/10
Protected: false
```

---

#### **Step 4: Test Protected Ports**

```bash
# From PC1 (on protected port Fa0/1)

# Test 1: Ping PC2 (on protected port Fa0/2) - Should FAIL
PC1> ping 192.168.1.11

# Expected result:
Request timed out. (100% packet loss)

# Test 2: Ping Server (on normal port Fa0/10) - Should SUCCEED
PC1> ping 192.168.1.100

# Expected result:
Reply from 192.168.1.100: bytes=32 time<1ms TTL=64

# Test 3: Ping Gateway - Should SUCCEED
PC1> ping 192.168.1.1

# Expected result:
Reply from 192.168.1.1: bytes=32 time<1ms TTL=64
```

---

#### **Step 5: Remove Protected Port (if needed)**

```cisco
Switch# configure terminal
Switch(config)# interface fastethernet 0/1
Switch(config-if)# no switchport protected
Switch(config-if)# exit
```

---

### Complete Protected Ports Configuration Example

```cisco
!
! ========== PROTECTED PORTS CONFIGURATION ==========
!
hostname Hotel-Access-Switch
!
! VLAN configuration (all ports in VLAN 10)
vlan 10
 name GUEST-NETWORK
!
! ========== INTERFACE CONFIGURATION ==========
!
! Protected ports (Hotel guest rooms - cannot talk to each other)
interface range FastEthernet0/1-20
 description "Hotel Guest Rooms - Protected"
 switchport mode access
 switchport access vlan 10
 switchport protected
 spanning-tree portfast
!
! Normal ports (Servers and infrastructure - can reach anyone)
interface range FastEthernet0/21-24
 description "Shared Resources - Normal"
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
!
! Uplink to gateway
interface GigabitEthernet0/1
 description "Uplink to Router"
 switchport mode trunk
 switchport trunk allowed vlan 10
!
end
!
copy running-config startup-config
!
```

---

### Protected Ports Use Cases

| Scenario | Use Case | Benefit |
|----------|----------|---------|
| **Hotels** | Isolate guest room networks | Guests can't access each other's devices |
| **Internet Cafes** | Isolate customer computers | Prevents inter-customer attacks |
| **Libraries** | Isolate public workstations | Protects patron privacy |
| **Airports** | Isolate public WiFi clients | Prevents peer-to-peer attacks |
| **Hospitals** | Isolate patient room networks | HIPAA compliance, privacy |
| **Student Housing** | Isolate dorm room networks | Privacy and security |
| **Coworking Spaces** | Isolate tenant devices | Protects business data |

---

## 🔐 Private VLANs (PVLANs)

### What are Private VLANs?

**Private VLANs (PVLANs)** provide Layer 2 isolation between ports within the same VLAN. Unlike protected ports, PVLANs offer advanced segmentation with multiple isolation levels and work across multiple switches.

### Key Characteristics

✅ **Multi-level Isolation** - Isolated, Community, and Promiscuous ports  
✅ **Multiple Switches** - Works across switch fabric via VTP  
✅ **Subnet Conservation** - Multiple isolated groups in one IP subnet  
✅ **Layer 3 Routing** - Supported via promiscuous ports  
✅ **Flexible Segmentation** - Granular control over traffic flow  
✅ **Enterprise-Grade** - Designed for data centers and service providers  

### Why Use Private VLANs?

**Problem:** Traditional VLANs require separate IP subnets. In environments with many isolated segments (like web hosting), this wastes IP addresses.

**Solution:** PVLANs allow multiple isolated segments to share one IP subnet while maintaining isolation.

**Example:**
```
Traditional Approach (Wasteful):
- Customer 1: 192.168.1.0/28 (16 IPs, only uses 2)
- Customer 2: 192.168.2.0/28 (16 IPs, only uses 2)
- Customer 3: 192.168.3.0/28 (16 IPs, only uses 2)
Total: 48 IPs allocated, 6 IPs used (87.5% waste!)

PVLAN Approach (Efficient):
- All Customers: 192.168.1.0/24 (254 IPs available)
- Customer 1: 192.168.1.10 (Isolated)
- Customer 2: 192.168.1.11 (Isolated)
- Customer 3: 192.168.1.12 (Isolated)
Total: 254 IPs available, 3 IPs used (efficient!)
```

---

## 📊 PVLAN Port Types

Private VLANs use three types of ports to control traffic flow:

### 1. Promiscuous Port

**Definition:** Can communicate with ALL other ports (isolated, community, and other promiscuous ports).

**Typical Use:** Routers, gateways, DHCP servers, shared services

**Communication:**
- ✓ Can send/receive from Isolated ports
- ✓ Can send/receive from Community ports
- ✓ Can send/receive from other Promiscuous ports

```
┌────────────────────────────────────────────────┐
│          Promiscuous Port (Gateway)            │
│                                                │
│  ┌──────────────────────────────────────────┐ │
│  │   Can communicate with:                  │ │
│  │   ✓ All Isolated Ports                   │ │
│  │   ✓ All Community Ports                  │ │
│  │   ✓ All Promiscuous Ports                │ │
│  └──────────────────────────────────────────┘ │
└────────────────────────────────────────────────┘
```

---

### 2. Isolated Port

**Definition:** Can ONLY communicate with promiscuous ports. Cannot communicate with other isolated ports or community ports.

**Typical Use:** Untrusted hosts, guest networks, web hosting customers

**Communication:**
- ✓ Can send/receive from Promiscuous ports ONLY
- ✗ CANNOT communicate with other Isolated ports
- ✗ CANNOT communicate with Community ports

```
┌────────────────────────────────────────────────┐
│         Isolated Port (Guest Device)           │
│                                                │
│  ┌──────────────────────────────────────────┐ │
│  │   Can communicate with:                  │ │
│  │   ✓ Promiscuous Ports ONLY               │ │
│  │   ✗ Other Isolated Ports                 │ │
│  │   ✗ Community Ports                      │ │
│  └──────────────────────────────────────────┘ │
└────────────────────────────────────────────────┘
```

---

### 3. Community Port

**Definition:** Can communicate with promiscuous ports and other ports in the SAME community. Cannot communicate with isolated ports or ports in DIFFERENT communities.

**Typical Use:** Server clusters, grouped resources, department networks

**Communication:**
- ✓ Can send/receive from Promiscuous ports
- ✓ Can send/receive from SAME Community ports
- ✗ CANNOT communicate with Isolated ports
- ✗ CANNOT communicate with DIFFERENT Community ports

```
┌────────────────────────────────────────────────┐
│       Community Port (Server Cluster)          │
│                                                │
│  ┌──────────────────────────────────────────┐ │
│  │   Can communicate with:                  │ │
│  │   ✓ Promiscuous Ports                    │ │
│  │   ✓ Same Community Ports                 │ │
│  │   ✗ Isolated Ports                       │ │
│  │   ✗ Different Community Ports            │ │
│  └──────────────────────────────────────────┘ │
└────────────────────────────────────────────────┘
```

---

## 📁 PVLAN VLAN Types

Private VLANs consist of three VLAN types that work together:

### 1. Primary VLAN

**Definition:** The main VLAN that contains all secondary VLANs.

**Characteristics:**
- Acts as container for secondary VLANs
- Promiscuous ports are assigned to primary VLAN
- Only ONE primary VLAN per PVLAN domain
- Visible to the entire network

**VLAN Number:** Any valid VLAN (e.g., 100)

---

### 2. Isolated VLAN

**Definition:** Secondary VLAN for isolated ports. All isolated ports belong to this VLAN.

**Characteristics:**
- All isolated ports are in the same isolated VLAN
- Only ONE isolated VLAN per primary VLAN
- Provides complete port-to-port isolation
- Associated with primary VLAN

**VLAN Number:** Different from primary (e.g., 101)

---

### 3. Community VLAN

**Definition:** Secondary VLAN for community ports. Multiple community VLANs can exist.

**Characteristics:**
- Each community VLAN groups related ports
- MULTIPLE community VLANs allowed per primary VLAN
- Ports in same community can communicate
- Associated with primary VLAN

**VLAN Numbers:** Multiple allowed (e.g., 102, 103, 104)

---

### PVLAN Hierarchy

```
┌────────────────────────────────────────────────────────────────┐
│                 PVLAN Structure Hierarchy                      │
└────────────────────────────────────────────────────────────────┘

Primary VLAN 100 (Main Container)
    │
    ├─── Secondary VLAN 101 (Isolated VLAN)
    │         │
    │         ├─── Isolated Port 1 (Fa0/1)
    │         ├─── Isolated Port 2 (Fa0/2)
    │         └─── Isolated Port 3 (Fa0/3)
    │
    ├─── Secondary VLAN 102 (Community VLAN - Web Servers)
    │         │
    │         ├─── Community Port 1 (Fa0/10)
    │         └─── Community Port 2 (Fa0/11)
    │
    ├─── Secondary VLAN 103 (Community VLAN - DB Servers)
    │         │
    │         ├─── Community Port 1 (Fa0/20)
    │         └─── Community Port 2 (Fa0/21)
    │
    └─── Promiscuous Port (Gi0/1) - Gateway
             │
             └─── Can reach ALL ports in all VLANs
```

---

## 🔄 How PVLANs Work

### Communication Flow Matrix

```
┌────────────────────────────────────────────────────────────────┐
│         Private VLAN Communication Matrix                      │
└────────────────────────────────────────────────────────────────┘

                  Promiscuous  Isolated  Community  Community
                  Port         Port      VLAN A     VLAN B
                  ────────────────────────────────────────────
Promiscuous Port  │    ✓      │    ✓    │    ✓     │    ✓
Isolated Port     │    ✓      │    ✗    │    ✗     │    ✗
Community VLAN A  │    ✓      │    ✗    │    ✓     │    ✗
Community VLAN B  │    ✓      │    ✗    │    ✗     │    ✓

Legend:
  ✓ = Communication ALLOWED
  ✗ = Communication BLOCKED
```

### Traffic Flow Examples

#### Example 1: Isolated Port Communication

```
Scenario: Guest PC1 (Isolated) → Guest PC2 (Isolated)
──────────────────────────────────────────────────────

Guest PC1 (Fa0/1 - Isolated VLAN 101)
    │
    ├──► Sends packet to Guest PC2
    │
    ├──► Switch checks PVLAN rules
    │    Source: Isolated Port
    │    Destination: Isolated Port
    │
    └──► RESULT: ✗ BLOCKED
         (Isolated ports cannot communicate with each other)
```

#### Example 2: Isolated Port to Gateway

```
Scenario: Guest PC1 (Isolated) → Gateway (Promiscuous)
───────────────────────────────────────────────────────

Guest PC1 (Fa0/1 - Isolated VLAN 101)
    │
    ├──► Sends packet to Gateway (192.168.1.1)
    │
    ├──► Switch checks PVLAN rules
    │    Source: Isolated Port
    │    Destination: Promiscuous Port
    │
    └──► RESULT: ✓ ALLOWED
         (Isolated ports CAN communicate with promiscuous)
```

#### Example 3: Community Port Communication

```
Scenario: Server1 (Community A) → Server2 (Community A)
────────────────────────────────────────────────────────

Server1 (Fa0/10 - Community VLAN 102)
    │
    ├──► Sends packet to Server2
    │
    ├──► Switch checks PVLAN rules
    │    Source: Community Port (VLAN 102)
    │    Destination: Community Port (VLAN 102)
    │    Same Community: YES
    │
    └──► RESULT: ✓ ALLOWED
         (Same community ports can communicate)
```

#### Example 4: Different Community Communication

```
Scenario: Server1 (Community A) → DB1 (Community B)
────────────────────────────────────────────────────

Server1 (Fa0/10 - Community VLAN 102)
    │
    ├──► Sends packet to DB1
    │
    ├──► Switch checks PVLAN rules
    │    Source: Community Port (VLAN 102)
    │    Destination: Community Port (VLAN 103)
    │    Same Community: NO
    │
    └──► RESULT: ✗ BLOCKED
         (Different community ports cannot communicate)
```

---

## 📝 Complete Command Reference

### Protected Ports Commands

| Command | Purpose | Mode |
|---------|---------|------|
| `switchport protected` | Enable protected port | Interface Config |
| `no switchport protected` | Disable protected port | Interface Config |
| `show interfaces switchport` | Verify protected port status | Privileged EXEC |
| `show interfaces <int> switchport \| include Protected` | Check specific interface | Privileged EXEC |

---

### Private VLAN Commands - Complete Reference

#### VLAN Creation and Association

```cisco
! Create VLANs in global config mode
Switch(config)# vlan <vlan-id>
Switch(config-vlan)# private-vlan {primary | isolated | community}
Switch(config-vlan)# exit

! Associate secondary VLANs with primary VLAN
Switch(config)# vlan <primary-vlan-id>
Switch(config-vlan)# private-vlan association {isolated-vlan-id | community-vlan-id-list}
Switch(config-vlan)# exit
```

**Example:**
```cisco
! Create primary VLAN 100
Switch(config)# vlan 100
Switch(config-vlan)# private-vlan primary
Switch(config-vlan)# private-vlan association 101,102,103
Switch(config-vlan)# exit

! Create isolated VLAN 101
Switch(config)# vlan 101
Switch(config-vlan)# private-vlan isolated
Switch(config-vlan)# exit

! Create community VLAN 102
Switch(config)# vlan 102
Switch(config-vlan)# private-vlan community
Switch(config-vlan)# exit

! Create community VLAN 103
Switch(config)# vlan 103
Switch(config-vlan)# private-vlan community
Switch(config-vlan)# exit
```

---

#### Port Configuration

```cisco
! Configure PROMISCUOUS port
Switch(config)# interface <interface-id>
Switch(config-if)# switchport mode private-vlan promiscuous
Switch(config-if)# switchport private-vlan mapping <primary-vlan-id> {secondary-vlan-list | add secondary-vlan-list | remove secondary-vlan-list}
Switch(config-if)# exit

! Configure ISOLATED port
Switch(config)# interface <interface-id>
Switch(config-if)# switchport mode private-vlan host
Switch(config-if)# switchport private-vlan host-association <primary-vlan-id> <isolated-vlan-id>
Switch(config-if)# exit

! Configure COMMUNITY port
Switch(config)# interface <interface-id>
Switch(config-if)# switchport mode private-vlan host
Switch(config-if)# switchport private-vlan host-association <primary-vlan-id> <community-vlan-id>
Switch(config-if)# exit
```

---

#### Verification Commands

```cisco
! Show PVLAN configuration
Switch# show vlan private-vlan

! Show PVLAN type for specific VLAN
Switch# show vlan private-vlan type

! Show specific interface PVLAN config
Switch# show interfaces <interface-id> switchport

! Show PVLAN associations
Switch# show vlan id <primary-vlan-id> private-vlan

! Show running configuration
Switch# show running-config | section vlan
Switch# show running-config interface <interface-id>
```

---

#### Removal Commands

```cisco
! Remove PVLAN association from primary
Switch(config)# vlan <primary-vlan-id>
Switch(config-vlan)# no private-vlan association {isolated-vlan-id | community-vlan-id-list}
Switch(config-vlan)# exit

! Remove private VLAN type
Switch(config)# vlan <vlan-id>
Switch(config-vlan)# no private-vlan {primary | isolated | community}
Switch(config-vlan)# exit

! Remove PVLAN from interface
Switch(config)# interface <interface-id>
Switch(config-if)# no switchport mode private-vlan
Switch(config-if)# exit
```

---

### Quick Command Summary Table

| Task | Command |
|------|---------|
| **Create primary VLAN** | `vlan 100` → `private-vlan primary` |
| **Create isolated VLAN** | `vlan 101` → `private-vlan isolated` |
| **Create community VLAN** | `vlan 102` → `private-vlan community` |
| **Associate secondary to primary** | `vlan 100` → `private-vlan association 101,102` |
| **Configure promiscuous port** | `switchport mode private-vlan promiscuous` → `switchport private-vlan mapping 100 101,102` |
| **Configure isolated port** | `switchport mode private-vlan host` → `switchport private-vlan host-association 100 101` |
| **Configure community port** | `switchport mode private-vlan host` → `switchport private-vlan host-association 100 102` |
| **Verify PVLANs** | `show vlan private-vlan` |
| **Verify port config** | `show interfaces <int> switchport` |

---

## 🔧 Configuration Examples

### Example 1: Basic PVLAN Configuration

**Scenario:** Web hosting provider with isolated customers and shared gateway

```cisco
!
! ========== PRIVATE VLAN BASIC CONFIGURATION ==========
!
hostname WebHosting-Switch
!
! Enable VTP mode transparent (required for PVLANs)
vtp mode transparent
!
! Step 1: Create Primary VLAN
vlan 100
 name PRIMARY-VLAN
 private-vlan primary
 private-vlan association 101,102
!
! Step 2: Create Isolated VLAN (for customers)
vlan 101
 name ISOLATED-CUSTOMERS
 private-vlan isolated
!
! Step 3: Create Community VLAN (for shared resources)
vlan 102
 name COMMUNITY-SHARED
 private-vlan community
!
! ========== PORT CONFIGURATION ==========
!
! Step 4: Configure Promiscuous Port (Gateway/Router)
interface GigabitEthernet0/1
 description "Gateway Router - Promiscuous"
 switchport mode private-vlan promiscuous
 switchport private-vlan mapping 100 101,102
 spanning-tree portfast disable
!
! Step 5: Configure Isolated Ports (Customer hosts)
interface range FastEthernet0/1-10
 description "Customer Hosts - Isolated"
 switchport mode private-vlan host
 switchport private-vlan host-association 100 101
 spanning-tree portfast
!
! Step 6: Configure Community Ports (Shared servers)
interface range FastEthernet0/11-15
 description "Shared Servers - Community"
 switchport mode private-vlan host
 switchport private-vlan host-association 100 102
 spanning-tree portfast
!
end
!
copy running-config startup-config
!
```

---

### Example 2: Advanced PVLAN with Multiple Communities

**Scenario:** Data center with isolated guests, web servers, and database servers

```cisco
!
! ========== ADVANCED PVLAN CONFIGURATION ==========
!
hostname DataCenter-Switch
!
vtp mode transparent
!
! Primary VLAN
vlan 200
 name DC-PRIMARY
 private-vlan primary
 private-vlan association 201,202,203
!
! Isolated VLAN (Guest VMs)
vlan 201
 name ISOLATED-GUESTS
 private-vlan isolated
!
! Community VLAN 1 (Web Tier)
vlan 202
 name COMMUNITY-WEB
 private-vlan community
!
! Community VLAN 2 (Database Tier)
vlan 203
 name COMMUNITY-DB
 private-vlan community
!
! ========== INTERFACE CONFIGURATION ==========
!
! Promiscuous Port (Core Router)
interface GigabitEthernet1/1
 description "Core Router - Promiscuous"
 switchport mode private-vlan promiscuous
 switchport private-vlan mapping 200 201,202,203
!
! Promiscuous Port (Management Server)
interface GigabitEthernet1/2
 description "Management Server - Promiscuous"
 switchport mode private-vlan promiscuous
 switchport private-vlan mapping 200 201,202,203
!
! Isolated Ports (Guest VMs)
interface range FastEthernet0/1-20
 description "Guest VMs - Isolated"
 switchport mode private-vlan host
 switchport private-vlan host-association 200 201
 spanning-tree portfast
!
! Community Ports - Web Tier
interface range FastEthernet0/21-30
 description "Web Servers - Community"
 switchport mode private-vlan host
 switchport private-vlan host-association 200 202
 spanning-tree portfast
!
! Community Ports - Database Tier
interface range FastEthernet0/31-40
 description "Database Servers - Community"
 switchport mode private-vlan host
 switchport private-vlan host-association 200 203
 spanning-tree portfast
!
end
!
```

---

### Example 3: Hotel Network with Protected Ports

```cisco
!
! ========== HOTEL NETWORK - PROTECTED PORTS ==========
!
hostname Hotel-Access-Switch
!
! VLAN for guest network
vlan 50
 name GUEST-NETWORK
!
! ========== INTERFACE CONFIGURATION ==========
!
! Guest room ports (Protected - Cannot talk to each other)
interface range FastEthernet0/1-48
 description "Guest Rooms - Protected"
 switchport mode access
 switchport access vlan 50
 switchport protected
 spanning-tree portfast
!
! Shared services (Normal - Can reach everyone)
interface range GigabitEthernet0/1-2
 description "Shared Services - Not Protected"
 switchport mode access
 switchport access vlan 50
!
! Uplink to gateway
interface GigabitEthernet0/3
 description "Uplink to Gateway"
 switchport mode trunk
 switchport trunk allowed vlan 50
!
end
!
```

---

## ✅ Verification and Testing

### Verifying Protected Ports

#### Check Individual Port

```cisco
Switch# show interfaces fastethernet 0/1 switchport | include Protected

Protected: true
```

#### Check All Ports

```cisco
Switch# show interfaces switchport | include Name|Protected

Name: Fa0/1
Protected: true
Name: Fa0/2
Protected: true
Name: Fa0/3
Protected: true
Name: Fa0/10
Protected: false
```

#### Test Protected Port Isolation

```bash
# From PC1 on Fa0/1 (protected)
PC1> ping 192.168.1.11   # PC2 on Fa0/2 (protected)
Request timed out.       # ✗ BLOCKED

PC1> ping 192.168.1.100  # Server on Fa0/10 (not protected)
Reply from 192.168.1.100 # ✓ ALLOWED
```

---

### Verifying Private VLANs

#### Step 1: Verify PVLAN VLANs

```cisco
Switch# show vlan private-vlan

Primary Secondary Type              Ports
------- --------- ----------------- ------------------------------------------
100     101       isolated          Fa0/1, Fa0/2, Fa0/3
100     102       community         Fa0/10, Fa0/11
100     103       community         Fa0/20, Fa0/21
```

**What to check:**
- ✓ Primary VLAN exists
- ✓ Secondary VLANs (isolated and community) exist
- ✓ Associations are correct
- ✓ Ports are listed correctly

---

#### Step 2: Verify PVLAN Types

```cisco
Switch# show vlan private-vlan type

Vlan Type
---- -----------------
100  primary
101  isolated
102  community
103  community
```

---

#### Step 3: Verify Specific VLAN

```cisco
Switch# show vlan id 100

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
100  PRIMARY-VLAN                     active    

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
100  enet  100100     1500  -      -      -        -    -        0      0

Primary Private VLAN: 100
Secondary Private VLAN: 101 (Isolated)
Secondary Private VLAN: 102 (Community)
Secondary Private VLAN: 103 (Community)
```

---

#### Step 4: Verify Port Configuration

```cisco
Switch# show interfaces gigabitethernet 0/1 switchport

Name: Gi0/1
Switchport: Enabled
Administrative Mode: private-vlan promiscuous
Operational Mode: private-vlan promiscuous
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
Administrative private-vlan host-association: none
Administrative private-vlan mapping: 100 (PRIMARY-VLAN) 101 (ISOLATED-CUSTOMERS) 102 (COMMUNITY-SHARED)
Administrative private-vlan trunk native VLAN: none
Administrative private-vlan trunk Native VLAN tagging: enabled
Administrative private-vlan trunk encapsulation: dot1q
Administrative private-vlan trunk normal VLANs: none
Administrative private-vlan trunk associations: none
Administrative private-vlan trunk mappings: none
Operational private-vlan: 100 (PRIMARY-VLAN) 101 (ISOLATED-CUSTOMERS) 102 (COMMUNITY-SHARED)
```

**Key fields to check:**
- ✓ `Administrative Mode: private-vlan promiscuous` (for promiscuous ports)
- ✓ `Administrative private-vlan mapping:` shows correct VLANs

```cisco
Switch# show interfaces fastethernet 0/1 switchport

Name: Fa0/1
Switchport: Enabled
Administrative Mode: private-vlan host
Operational Mode: private-vlan host
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
Administrative private-vlan host-association: 100 (PRIMARY-VLAN) 101 (ISOLATED-CUSTOMERS)
Administrative private-vlan mapping: none
Operational private-vlan: 100 (PRIMARY-VLAN) 101 (ISOLATED-CUSTOMERS)
```

**Key fields to check:**
- ✓ `Administrative Mode: private-vlan host` (for isolated/community ports)
- ✓ `Administrative private-vlan host-association:` shows correct VLANs

---

#### Step 5: Test PVLAN Isolation

##### Test 1: Isolated Port to Isolated Port (Should FAIL)

```bash
# From Guest PC1 (Fa0/1 - Isolated VLAN 101)
PC1> ping 192.168.1.11  # Guest PC2 (Fa0/2 - Isolated VLAN 101)

# Expected result:
Request timed out. (✗ BLOCKED)

# Verification on switch
Switch# debug pvlan packet
PVLAN: Fa0/1 packet to Fa0/2 dropped (isolated to isolated)
```

##### Test 2: Isolated Port to Promiscuous Port (Should SUCCEED)

```bash
# From Guest PC1 (Fa0/1 - Isolated VLAN 101)
PC1> ping 192.168.1.1  # Gateway (Gi0/1 - Promiscuous)

# Expected result:
Reply from 192.168.1.1: bytes=32 time<1ms TTL=64 (✓ ALLOWED)
```

##### Test 3: Community Port to Same Community (Should SUCCEED)

```bash
# From Web Server1 (Fa0/10 - Community VLAN 102)
Server1> ping 192.168.1.21  # Web Server2 (Fa0/11 - Community VLAN 102)

# Expected result:
Reply from 192.168.1.21: bytes=32 time<1ms TTL=64 (✓ ALLOWED)
```

##### Test 4: Community Port to Different Community (Should FAIL)

```bash
# From Web Server1 (Fa0/10 - Community VLAN 102)
Server1> ping 192.168.1.30  # DB Server1 (Fa0/20 - Community VLAN 103)

# Expected result:
Request timed out. (✗ BLOCKED)
```

---

#### Step 6: Monitor PVLAN Traffic

```cisco
! Enable debugging (use carefully!)
Switch# debug pvlan packet
Switch# debug pvlan events

! Disable debugging
Switch# no debug all
```

---

### Comprehensive Testing Matrix

```
┌────────────────────────────────────────────────────────────────┐
│              PVLAN Testing Checklist                           │
└────────────────────────────────────────────────────────────────┘

Source              Destination         Expected Result  Status
──────────────────  ──────────────────  ───────────────  ──────
Isolated → Isolated                     ✗ BLOCKED        [ ]
Isolated → Community                    ✗ BLOCKED        [ ]
Isolated → Promiscuous                  ✓ ALLOWED        [ ]
Community A → Community A               ✓ ALLOWED        [ ]
Community A → Community B               ✗ BLOCKED        [ ]
Community → Isolated                    ✗ BLOCKED        [ ]
Community → Promiscuous                 ✓ ALLOWED        [ ]
Promiscuous → Isolated                  ✓ ALLOWED        [ ]
Promiscuous → Community                 ✓ ALLOWED        [ ]
Promiscuous → Promiscuous               ✓ ALLOWED        [ ]
```

---

## 📚 CCNP SCOR Exam Topics

This lab covers the following **CCNP SCOR 350-701** exam objectives:

### 3.0 Network Security (20%)

#### 3.2 Configure and verify network infrastructure security methods

**Specifically:**
- ✅ **3.2.a Layer 2 methods**
  - Private VLANs ⭐ **HIGH PRIORITY**
  - Protected Ports (switchport protected)

---

### Exam Topic Breakdown

| Topic | Exam Weight | Lab Coverage | Importance |
|-------|-------------|--------------|------------|
| **PVLAN Concepts** | HIGH | ✅ Complete | CRITICAL |
| **PVLAN Configuration** | HIGH | ✅ Complete | CRITICAL |
| **PVLAN Verification** | HIGH | ✅ Complete | CRITICAL |
| **PVLAN Port Types** | HIGH | ✅ Complete | CRITICAL |
| **PVLAN VLAN Types** | MEDIUM | ✅ Complete | IMPORTANT |
| **Protected Ports** | MEDIUM | ✅ Complete | IMPORTANT |
| **Use Cases** | MEDIUM | ✅ Complete | IMPORTANT |
| **Troubleshooting** | MEDIUM | ✅ Complete | IMPORTANT |

---

### Exam Preparation Checklist

**Conceptual Understanding:**
- [ ] Understand difference between Protected Ports and PVLANs
- [ ] Know three PVLAN port types (Promiscuous, Isolated, Community)
- [ ] Know three PVLAN VLAN types (Primary, Isolated, Community)
- [ ] Understand PVLAN communication matrix
- [ ] Know when to use each feature

**Configuration Skills:**
- [ ] Configure Protected Ports
- [ ] Create PVLAN VLANs (primary, isolated, community)
- [ ] Associate secondary VLANs with primary
- [ ] Configure promiscuous ports
- [ ] Configure isolated ports
- [ ] Configure community ports
- [ ] Configure multiple communities

**Verification Skills:**
- [ ] `show vlan private-vlan`
- [ ] `show vlan private-vlan type`
- [ ] `show interfaces <int> switchport`
- [ ] `show interfaces switchport | include Protected`
- [ ] Test isolation with ping

**Troubleshooting Skills:**
- [ ] Diagnose PVLAN misconfiguration
- [ ] Fix port type errors
- [ ] Resolve association problems
- [ ] Debug communication issues

---

### Study Tips for SCOR 350-701

1. **Understand the "why"** - Know why PVLANs exist (IP conservation, isolation)
2. **Master the terminology** - Primary, Secondary, Isolated, Community, Promiscuous
3. **Memorize the matrix** - Which ports can talk to which
4. **Practice configuration** - Configure PVLANs multiple times
5. **Know the syntax** - Commands are specific and must be exact
6. **Understand VTP requirement** - PVLANs require VTP transparent mode
7. **Protected Ports are simpler** - Know when they're sufficient vs needing PVLANs

---

## 🔍 Troubleshooting

### Issue 1: PVLAN Configuration Rejected

**Symptoms:**
```cisco
Switch(config)# vlan 100
Switch(config-vlan)# private-vlan primary
% Failed to create private VLANs. Please ensure that VTP is in transparent mode.
```

**Cause:** VTP mode is not transparent

**Solution:**
```cisco
! Set VTP mode to transparent
Switch(config)# vtp mode transparent
Setting device to VTP TRANSPARENT mode.

! Now configure PVLAN
Switch(config)# vlan 100
Switch(config-vlan)# private-vlan primary
Switch(config-vlan)# exit
```

---

### Issue 2: Secondary VLAN Association Failed

**Symptoms:**
```cisco
Switch(config)# vlan 100
Switch(config-vlan)# private-vlan association 101
% Association not allowed: secondary vlan not configured as isolated/community
```

**Cause:** Secondary VLAN not configured with private-vlan type

**Solution:**
```cisco
! First configure the secondary VLAN
Switch(config)# vlan 101
Switch(config-vlan)# private-vlan isolated
Switch(config-vlan)# exit

! Then associate it
Switch(config)# vlan 100
Switch(config-vlan)# private-vlan association 101
Switch(config-vlan)# exit
```

---

### Issue 3: Port Configuration Error

**Symptoms:**
```cisco
Switch(config-if)# switchport mode private-vlan promiscuous
Command rejected: port is in a different PVLAN configuration
```

**Cause:** Port has conflicting configuration

**Solution:**
```cisco
! Remove existing PVLAN config
Switch(config)# interface gigabitethernet 0/1
Switch(config-if)# no switchport mode private-vlan
Switch(config-if)# no switchport private-vlan mapping
Switch(config-if)# no switchport private-vlan host-association

! Reconfigure correctly
Switch(config-if)# switchport mode private-vlan promiscuous
Switch(config-if)# switchport private-vlan mapping 100 101,102
Switch(config-if)# exit
```

---

### Issue 4: Isolated Ports Can Communicate

**Symptoms:**
- Isolated ports can ping each other
- PVLAN isolation not working

**Diagnosis:**
```cisco
Switch# show vlan private-vlan

! Check if isolation VLAN exists and is associated

Switch# show interfaces fastethernet 0/1 switchport

! Verify port is in isolated mode
```

**Possible Causes:**
1. Port not configured as private-vlan host
2. Wrong VLAN association
3. Port in different VLAN

**Solution:**
```cisco
! Reconfigure port properly
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport mode private-vlan host
Switch(config-if)# switchport private-vlan host-association 100 101
Switch(config-if)# exit

! Verify
Switch# show interfaces fastethernet 0/1 switchport | include private-vlan
```

---

### Issue 5: Protected Ports Not Isolating

**Symptoms:**
- Protected ports can communicate with each other
- `show interfaces switchport` shows Protected: true

**Diagnosis:**
```cisco
Switch# show interfaces switchport | include Name|Protected

Name: Fa0/1
Protected: true
Name: Fa0/2
Protected: true
```

**Possible Causes:**
1. Ports on different switches (protected ports only work locally)
2. Traffic going through router/gateway
3. Different VLANs

**Solution:**
```cisco
! Verify ports are on same switch
Switch# show cdp neighbors

! Verify ports are in same VLAN
Switch# show vlan brief | include Fa0/1|Fa0/2

! If ports are on different switches, use PVLANs instead
! Protected ports do NOT work across switches
```

---

### Issue 6: Cannot Delete PVLAN

**Symptoms:**
```cisco
Switch(config)# no vlan 100
% Private VLAN cannot be deleted. Please remove all associations first.
```

**Cause:** PVLAN has active associations or ports

**Solution:**
```cisco
! Step 1: Remove all port associations
Switch(config)# interface range fastethernet 0/1-10
Switch(config-if-range)# no switchport mode private-vlan
Switch(config-if-range)# exit

! Step 2: Remove secondary VLAN associations from primary
Switch(config)# vlan 100
Switch(config-vlan)# no private-vlan association 101,102
Switch(config-vlan)# exit

! Step 3: Remove private-vlan type from secondary VLANs
Switch(config)# vlan 101
Switch(config-vlan)# no private-vlan isolated
Switch(config-vlan)# exit

Switch(config)# vlan 102
Switch(config-vlan)# no private-vlan community
Switch(config-vlan)# exit

! Step 4: Remove private-vlan type from primary
Switch(config)# vlan 100
Switch(config-vlan)# no private-vlan primary
Switch(config-vlan)# exit

! Step 5: Now delete VLANs
Switch(config)# no vlan 100
Switch(config)# no vlan 101
Switch(config)# no vlan 102
```

---

## 🌍 Real-World Scenarios

### Scenario 1: Web Hosting Provider

**Challenge:** 100 customers, each needs isolated server, but all share same gateway and DHCP server

**Solution:** Private VLANs

```cisco
! Primary VLAN for all customers
vlan 100
 private-vlan primary
 private-vlan association 101

! Isolated VLAN for customer servers
vlan 101
 private-vlan isolated

! Promiscuous port for gateway
interface GigabitEthernet0/1
 switchport mode private-vlan promiscuous
 switchport private-vlan mapping 100 101

! Isolated ports for 100 customers
interface range FastEthernet0/1-48, FastEthernet1/1-48, FastEthernet2/1-4
 switchport mode private-vlan host
 switchport private-vlan host-association 100 101
```

**Result:**
- ✓ All 100 customers in same subnet (e.g., 10.0.0.0/24)
- ✓ Customers cannot access each other
- ✓ All customers can reach gateway and DHCP
- ✓ IP address conservation (1 subnet vs 100 subnets)

---

### Scenario 2: Hotel Guest Network

**Challenge:** 200 hotel rooms, guests should not see each other, but all need internet and hotel services

**Solution:** Protected Ports (simpler than PVLANs for single switch)

```cisco
! Guest room ports - all protected
interface range FastEthernet0/1-48, FastEthernet1/1-48, FastEthernet2/1-48, FastEthernet3/1-48
 description "Hotel Guest Rooms"
 switchport mode access
 switchport access vlan 50
 switchport protected
 spanning-tree portfast

! Hotel services - not protected
interface range GigabitEthernet0/1-2
 description "Hotel Services (DHCP, DNS, Internet)"
 switchport mode access
 switchport access vlan 50
```

**Result:**
- ✓ Simple configuration
- ✓ Guests isolated from each other
- ✓ All guests can access hotel services
- ✓ No VLAN waste

---

### Scenario 3: Multi-Tier Application

**Challenge:** Web servers need to communicate, DB servers need to communicate, but web and DB should be separated

**Solution:** Multiple Community VLANs

```cisco
! Primary VLAN
vlan 200
 private-vlan primary
 private-vlan association 202,203

! Community VLAN for web tier
vlan 202
 private-vlan community

! Community VLAN for database tier
vlan 203
 private-vlan community

! Promiscuous port for load balancer
interface GigabitEthernet0/1
 switchport mode private-vlan promiscuous
 switchport private-vlan mapping 200 202,203

! Web servers (can talk to each other)
interface range FastEthernet0/1-10
 switchport mode private-vlan host
 switchport private-vlan host-association 200 202

! Database servers (can talk to each other)
interface range FastEthernet0/11-20
 switchport mode private-vlan host
 switchport private-vlan host-association 200 203
```

**Result:**
- ✓ Web servers can communicate (same community)
- ✓ DB servers can communicate (same community)
- ✗ Web servers cannot directly access DB (different communities)
- ✓ Load balancer can reach both tiers (promiscuous port)

---

## ✅ Best Practices

### Protected Ports Best Practices

1. ✅ **Use for simple isolation** - Single switch, same VLAN scenarios
2. ✅ **Document protected ports** - Clearly label in descriptions
3. ✅ **Leave uplinks unprotected** - Gateway and server ports should be normal
4. ✅ **Consider port security** - Combine with MAC address limiting
5. ✅ **Monitor connectivity** - Test isolation after configuration
6. ❌ **Don't use across switches** - Won't work; use PVLANs instead
7. ❌ **Don't rely on for security** - Use additional security layers

---

### Private VLAN Best Practices

1. ✅ **Set VTP to transparent** - Always required for PVLANs
2. ✅ **Plan VLAN numbers** - Document primary, isolated, and community VLANs
3. ✅ **Use descriptive names** - Name VLANs clearly (PRIMARY, ISOLATED, COMMUNITY-WEB)
4. ✅ **Document associations** - Keep record of which VLANs are associated
5. ✅ **Configure in order** - VLANs first, then port assignments
6. ✅ **Verify at each step** - Check configuration after each change
7. ✅ **Test thoroughly** - Use comprehensive testing matrix
8. ✅ **Combine with ACLs** - Add Layer 3 filtering for defense in depth
9. ✅ **Monitor promiscuous ports** - Gateway and management servers
10. ❌ **Don't mix with regular VLANs** - Keep PVLAN separate from normal VLANs

---

### Design Recommendations

| Environment | Recommended Feature | Justification |
|-------------|---------------------|---------------|
| **Small Office (<50 devices)** | Protected Ports | Simple, sufficient isolation |
| **Hotel/Guest Network** | Protected Ports | Easy management, adequate security |
| **Data Center** | Private VLANs | Scalability, multiple isolation levels |
| **Service Provider** | Private VLANs | Customer isolation, IP conservation |
| **Multi-Tier Apps** | Private VLANs (Communities) | Granular tier separation |
| **Web Hosting** | Private VLANs (Isolated) | Complete customer isolation |
| **Campus Network** | Regular VLANs | Full segmentation needed |

---

## 📖 Additional Resources

### Official Cisco Documentation

- [Private VLANs Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750x_3560x/software/release/12-2_55_se/configuration/guide/3750xscg/swpvlan.html)
- [Protected Port Configuration](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swtrafc.html#wp1038819)
- [CCNP Security SCOR 350-701 Official Cert Guide](https://www.ciscopress.com/store/ccnp-security-securing-networks-with-cisco-firepower-9780136595380)

### Training Resources

- [INE CCNP Security](https://ine.com/collections/ccnp-security-training)
- [CBT Nuggets CCNP Security](https://www.cbtnuggets.com/certification-playlist/cisco-ccnp-security)
- [NetworkLessons - Private VLANs](https://networklessons.com/cisco/ccnp-switch/cisco-private-vlan-configuration)

### Community Resources

- [Reddit r/ccnp](https://www.reddit.com/r/ccnp/)
- [Cisco Learning Network](https://learningnetwork.cisco.com/)
- [PacketLife.net](https://packetlife.net/)

---

## ⚠️ Legal Disclaimer

This educational material is for **CCNP SCOR 350-701 certification preparation** and **authorized network administration** only.

✅ Use in authorized lab environments  
✅ Use in production networks you manage  
✅ Use for certification study  
❌ Do not use on unauthorized networks  
❌ Do not use to disrupt services  

---

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Create Pull Request

---

## 📄 License

Educational Use License  
© 2025 CCNP Security Lab Series

---

## 📧 Contact

**GitHub Issues:** [Report an issue]  
**Email:** scor-labs@example.com

---

## 🎓 Acknowledgments

- **Cisco Systems** - Documentation and certification
- **CCNP Community** - Shared knowledge and support
- **Network Engineers** - Real-world use case contributions

---

## 📊 Quick Reference Card

### Protected Ports

```
CONFIGURATION:
switchport protected

VERIFICATION:
show interfaces <int> switchport | include Protected

BEHAVIOR:
Protected ↔ Protected = BLOCKED
Protected ↔ Normal = ALLOWED
```

### Private VLANs

```
VLAN CREATION:
vlan <primary>
  private-vlan primary
  private-vlan association <secondary-list>

vlan <isolated>
  private-vlan isolated

vlan <community>
  private-vlan community

PORT CONFIGURATION:
! Promiscuous
switchport mode private-vlan promiscuous
switchport private-vlan mapping <primary> <secondary-list>

! Host (Isolated/Community)
switchport mode private-vlan host
switchport private-vlan host-association <primary> <secondary>

VERIFICATION:
show vlan private-vlan
show interfaces <int> switchport
```

---

**Good luck with your CCNP SCOR 350-701 exam! 🚀**
