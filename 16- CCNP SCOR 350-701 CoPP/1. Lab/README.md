# CCNP SCOR 350-701 - Control Plane Policing (CoPP)

[![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-blue)](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)
[![License](https://img.shields.io/badge/License-Educational-green.svg)](LICENSE)
[![Lab Status](https://img.shields.io/badge/Lab-Verified-success.svg)](README.md)
[![Security](https://img.shields.io/badge/Topic-Control%20Plane%20Security-red.svg)](README.md)

> **Complete guide to Control Plane Policing (CoPP) for protecting router/switch control plane against DoS attacks for CCNP Security SCOR 350-701 certification**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Understanding the Control Plane](#understanding-the-control-plane)
- [Why Control Plane Protection Matters](#why-control-plane-protection-matters)
- [Control Plane Policing (CoPP) Overview](#control-plane-policing-copp-overview)
- [CoPP Components](#copp-components)
  - [Access Control Lists (ACLs)](#access-control-lists-acls)
  - [Class Maps](#class-maps)
  - [Policy Maps](#policy-maps)
  - [Service Policy](#service-policy)
- [Complete Configuration Guide](#complete-configuration-guide)
- [Configuration Examples](#configuration-examples)
- [Verification Commands](#verification-commands)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [CCNP SCOR Exam Topics](#ccnp-scor-exam-topics)
- [Additional Resources](#additional-resources)

---

## 🔍 Overview

This repository provides comprehensive hands-on labs for implementing **Control Plane Policing (CoPP)** to protect network infrastructure from control plane attacks. CoPP is critical for the **Cisco CCNP Security SCOR 350-701** certification exam.

### What You'll Learn

✅ **Control plane architecture** and vulnerabilities  
✅ **Control Plane Policing (CoPP)** implementation  
✅ **ACL classification** for control plane traffic  
✅ **Class-map configuration** for traffic matching  
✅ **Policy-map creation** with rate limiting  
✅ **Service-policy application** to control plane  
✅ **Best practices** for CoPP deployment  
✅ **Troubleshooting** CoPP issues  

### Key Concepts

| Component | Purpose | Example |
|-----------|---------|---------|
| **ACL** | Identify/classify traffic | `permit eigrp 10.0.0.0 0.0.0.255 any` |
| **Class-Map** | Group traffic types | `match access-group name COPP_EIGRP` |
| **Policy-Map** | Define actions (rate limit, drop) | `police rate 150 pps` |
| **Service-Policy** | Apply policy to control plane | `service-policy input COPP_POLICY` |

---

## 🎯 Understanding the Control Plane

### Network Device Planes

Cisco routers and switches operate on **three functional planes**:

```
┌────────────────────────────────────────────────────────────────┐
│              Network Device Functional Planes                  │
└────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  MANAGEMENT PLANE                                           │
│  • SSH, Telnet, SNMP, HTTPS                                 │
│  • Network management protocols                             │
│  • Configuration and monitoring                             │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  CONTROL PLANE (Most Critical!)                             │
│  • Routing protocols (OSPF, EIGRP, BGP)                     │
│  • Spanning Tree (STP)                                      │
│  • ARP, ICMP (for router)                                   │
│  • HSRP, VRRP, GLBP                                         │
│  • Processes packets DESTINED TO THE ROUTER                 │
│  • CPU-intensive operations                                 │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  DATA PLANE (Forwarding Plane)                              │
│  • Packet forwarding/switching                              │
│  • Transit traffic (through the router)                     │
│  • Hardware-accelerated (ASIC/TCAM)                         │
│  • High performance, low CPU impact                         │
└─────────────────────────────────────────────────────────────┘
```

### Control Plane Traffic Types

| Traffic Type | Protocol/Service | Destination | CPU Impact |
|--------------|------------------|-------------|------------|
| **Routing Protocols** | OSPF, EIGRP, BGP, RIP | Router itself | HIGH |
| **Network Services** | HSRP, VRRP, GLBP, STP | Router itself | MEDIUM |
| **Layer 2/3 Discovery** | CDP, LLDP, ARP | Router itself | LOW |
| **Management** | SSH, SNMP, Telnet | Router itself | LOW-MEDIUM |
| **ICMP (to router)** | Ping, Traceroute | Router itself | LOW-MEDIUM |

---

## ⚠️ Why Control Plane Protection Matters

### Control Plane Attacks

Without protection, attackers can overwhelm the control plane:

```
┌────────────────────────────────────────────────────────────────┐
│           Control Plane Attack Scenarios                       │
└────────────────────────────────────────────────────────────────┘

Attack 1: Routing Protocol Flood
    │
    ├─► Attacker floods router with EIGRP/OSPF packets
    │   • Thousands of packets per second
    │   • Router CPU hits 100%
    │
    └─► Impact: Routing instability, network outage

Attack 2: ICMP Flood (Ping of Death)
    │
    ├─► Massive ping flood to router IP
    │   • Router processes each ICMP packet
    │   • CPU exhausted responding
    │
    └─► Impact: Router unresponsive, routing fails

Attack 3: ARP Flood
    │
    ├─► Flood of ARP requests/replies
    │   • CPU processes each ARP
    │   • ARP table overflow
    │
    └─► Impact: Network communication fails

Attack 4: Session Establishment Flood
    │
    ├─► Flood of SSH/Telnet connection attempts
    │   • Each attempt consumes CPU/memory
    │   • Legitimate management blocked
    │
    └─► Impact: Unable to manage device

Attack 5: BGP Route Injection
    │
    ├─► Attacker sends massive BGP updates
    │   • Router processes each update
    │   • Routing table computations spike
    │
    └─► Impact: Internet routing instability
```

### Real-World Impact

| Attack Scenario | CPU Without CoPP | CPU With CoPP | Result Without CoPP | Result With CoPP |
|-----------------|------------------|---------------|---------------------|------------------|
| **EIGRP Flood** | 100% | 15% | Router crash | Normal operation |
| **ICMP Flood** | 95% | 10% | Routing fails | Traffic continues |
| **ARP Storm** | 100% | 20% | Network down | Minor impact |
| **SSH Brute Force** | 80% | 5% | Management blocked | Controlled access |

---

## 🛡️ Control Plane Policing (CoPP) Overview

### What is CoPP?

**Control Plane Policing (CoPP)** is a Cisco IOS feature that protects the control plane by:
- **Classifying** control plane traffic using ACLs and class-maps
- **Rate-limiting** different traffic types with policers
- **Dropping** excessive traffic that exceeds thresholds
- **Prioritizing** critical traffic (routing protocols > ICMP)

### CoPP Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                CoPP Processing Flow                            │
└────────────────────────────────────────────────────────────────┘

Packet arrives at router interface
    │
    ├─► Is packet destined to router?
    │        │
    │        ├─► NO → Data plane (hardware forwarding)
    │        │
    │        └─► YES → Control plane (CPU processing)
    │                   ↓
    │            ┌──────────────────────┐
    │            │  CoPP Service Policy │
    │            └──────────┬───────────┘
    │                       │
    │            ┌──────────┴───────────┐
    │            │  1. ACL Matching     │
    │            │  Identify traffic    │
    │            └──────────┬───────────┘
    │                       │
    │            ┌──────────┴───────────┐
    │            │  2. Class-Map        │
    │            │  Classify traffic    │
    │            └──────────┬───────────┘
    │                       │
    │            ┌──────────┴───────────┐
    │            │  3. Policy-Map       │
    │            │  Apply policer       │
    │            └──────────┬───────────┘
    │                       │
    │            ┌──────────┴───────────┐
    │            │  4. Rate Check       │
    │            │  Within limit?       │
    │            └──────────┬───────────┘
    │                       │
    │            ┌──────────┴───────────┐
    │            ├─► Conform → Transmit │
    │            │                      │
    │            └─► Exceed → Drop      │
    │                       │
    │                       ↓
    │            ┌──────────────────────┐
    │            │  Deliver to CPU      │
    │            └──────────────────────┘
```

### CoPP Benefits

✅ **Prevents control plane exhaustion** from floods  
✅ **Maintains routing stability** during attacks  
✅ **Allows management access** during DoS  
✅ **Protects critical protocols** (routing > ICMP)  
✅ **Customizable** per network requirements  
✅ **Minimal performance impact** when properly configured  

---

## 🔧 CoPP Components

### Component Hierarchy

```
Service-Policy (Applied to Control Plane)
    │
    └─► Policy-Map (Defines Actions)
            │
            ├─► Class-Map 1 (EIGRP Traffic)
            │       └─► ACL (Match EIGRP)
            │       └─► Police rate 150 pps
            │
            ├─► Class-Map 2 (OSPF Traffic)
            │       └─► ACL (Match OSPF)
            │       └─► Police rate 200 pps
            │
            ├─► Class-Map 3 (BGP Traffic)
            │       └─► ACL (Match BGP)
            │       └─► Police rate 100 pps
            │
            └─► Class-Default (All Other Traffic)
                    └─► Police rate 20 pps
```

---

## 📝 Access Control Lists (ACLs)

ACLs identify specific control plane traffic types.

### Example ACL Configuration

```cisco
! ──────────────────────────────────────────────────────────
! ACCESS CONTROL LISTS FOR COPP
! ──────────────────────────────────────────────────────────

! EIGRP Traffic (Protocol 88)
Router(config)# ip access-list extended COPP_EIGRP
Router(config-ext-nacl)# remark ** Permit EIGRP from trusted networks **
Router(config-ext-nacl)# permit eigrp 10.0.0.0 0.0.0.255 any
Router(config-ext-nacl)# exit

! OSPF Traffic (Protocol 89)
Router(config)# ip access-list extended COPP_OSPF
Router(config-ext-nacl)# remark ** Permit OSPF from trusted networks **
Router(config-ext-nacl)# permit ospf 10.0.0.0 0.0.0.255 any
Router(config-ext-nacl)# permit ospf 192.168.0.0 0.0.255.255 any
Router(config-ext-nacl)# exit

! BGP Traffic (TCP port 179)
Router(config)# ip access-list extended COPP_BGP
Router(config-ext-nacl)# remark ** Permit BGP from known peers **
Router(config-ext-nacl)# permit tcp host 10.1.1.2 eq bgp any
Router(config-ext-nacl)# permit tcp host 10.1.1.2 any eq bgp
Router(config-ext-nacl)# permit tcp host 10.2.2.2 eq bgp any
Router(config-ext-nacl)# permit tcp host 10.2.2.2 any eq bgp
Router(config-ext-nacl)# exit

! ICMP Traffic (Ping, Traceroute)
Router(config)# ip access-list extended COPP_ICMP
Router(config-ext-nacl)# remark ** Permit ICMP from management networks **
Router(config-ext-nacl)# permit icmp 192.168.100.0 0.0.0.255 any
Router(config-ext-nacl)# permit icmp 10.0.0.0 0.255.255.255 any echo
Router(config-ext-nacl)# permit icmp 10.0.0.0 0.255.255.255 any echo-reply
Router(config-ext-nacl)# exit

! Management Traffic (SSH, SNMP)
Router(config)# ip access-list extended COPP_MANAGEMENT
Router(config-ext-nacl)# remark ** Permit SSH from management subnet **
Router(config-ext-nacl)# permit tcp 192.168.100.0 0.0.0.255 any eq 22
Router(config-ext-nacl)# remark ** Permit SNMP from NMS **
Router(config-ext-nacl)# permit udp host 192.168.100.10 any eq snmp
Router(config-ext-nacl)# exit

! ARP Traffic
Router(config)# ip access-list extended COPP_ARP
Router(config-ext-nacl)# remark ** Permit ARP from local subnets **
Router(config-ext-nacl)# permit arp any any
Router(config-ext-nacl)# exit
```

---

## 🗂️ Class Maps

Class-maps group traffic identified by ACLs.

### Example Class-Map Configuration

```cisco
! ──────────────────────────────────────────────────────────
! CLASS-MAPS FOR COPP
! ──────────────────────────────────────────────────────────

! EIGRP Class
Router(config)# class-map match-all COPP_EIGRP_CLASS
Router(config-cmap)# description ** EIGRP Routing Protocol **
Router(config-cmap)# match access-group name COPP_EIGRP
Router(config-cmap)# exit

! OSPF Class
Router(config)# class-map match-all COPP_OSPF_CLASS
Router(config-cmap)# description ** OSPF Routing Protocol **
Router(config-cmap)# match access-group name COPP_OSPF
Router(config-cmap)# exit

! BGP Class
Router(config)# class-map match-all COPP_BGP_CLASS
Router(config-cmap)# description ** BGP Routing Protocol **
Router(config-cmap)# match access-group name COPP_BGP
Router(config-cmap)# exit

! ICMP Class
Router(config)# class-map match-all COPP_ICMP_CLASS
Router(config-cmap)# description ** ICMP Echo/Reply **
Router(config-cmap)# match access-group name COPP_ICMP
Router(config-cmap)# exit

! Management Class
Router(config)# class-map match-all COPP_MANAGEMENT_CLASS
Router(config-cmap)# description ** SSH and SNMP Management **
Router(config-cmap)# match access-group name COPP_MANAGEMENT
Router(config-cmap)# exit

! ARP Class
Router(config)# class-map match-all COPP_ARP_CLASS
Router(config-cmap)# description ** ARP Traffic **
Router(config-cmap)# match access-group name COPP_ARP
Router(config-cmap)# exit
```

### Class-Map Match Types

| Match Type | Behavior | Use Case |
|------------|----------|----------|
| **match-all** | ALL conditions must match | Single ACL matching |
| **match-any** | ANY condition matches | Multiple criteria (OR logic) |

---

## 📊 Policy Maps

Policy-maps define actions (rate limiting) for each class.

### Example Policy-Map Configuration

```cisco
! ──────────────────────────────────────────────────────────
! POLICY-MAP FOR COPP
! ──────────────────────────────────────────────────────────

Router(config)# policy-map COPP_POLICY
Router(config-pmap)# description ** Control Plane Protection Policy **

! EIGRP - High priority routing protocol
Router(config-pmap)# class COPP_EIGRP_CLASS
Router(config-pmap-c)# police rate 150 pps
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
Router(config-pmap-c-police)# exit
Router(config-pmap-c)# exit

! OSPF - High priority routing protocol
Router(config-pmap)# class COPP_OSPF_CLASS
Router(config-pmap-c)# police rate 200 pps
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
Router(config-pmap-c-police)# exit
Router(config-pmap-c)# exit

! BGP - Critical but lower rate
Router(config-pmap)# class COPP_BGP_CLASS
Router(config-pmap-c)# police rate 100 pps
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
Router(config-pmap-c-police)# exit
Router(config-pmap-c)# exit

! ICMP - Lower priority
Router(config-pmap)# class COPP_ICMP_CLASS
Router(config-pmap-c)# police rate 50 pps
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
Router(config-pmap-c-police)# exit
Router(config-pmap-c)# exit

! Management - Moderate rate
Router(config-pmap)# class COPP_MANAGEMENT_CLASS
Router(config-pmap-c)# police rate 100 pps
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
Router(config-pmap-c-police)# exit
Router(config-pmap-c)# exit

! ARP - Moderate rate
Router(config-pmap)# class COPP_ARP_CLASS
Router(config-pmap-c)# police rate 100 pps
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
Router(config-pmap-c-police)# exit
Router(config-pmap-c)# exit

! Class-Default - Catch all other traffic (lowest priority)
Router(config-pmap)# class class-default
Router(config-pmap-c)# police rate 20 pps
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
Router(config-pmap-c-police)# exit
Router(config-pmap-c)# exit

Router(config-pmap)# exit
```

### Recommended Rate Limits

| Traffic Type | Recommended Rate (pps) | Justification |
|--------------|------------------------|---------------|
| **EIGRP** | 100-200 | High update frequency |
| **OSPF** | 150-300 | Varies by network size |
| **BGP** | 50-150 | Stable, fewer updates |
| **ICMP** | 50-100 | Network monitoring needs |
| **Management (SSH/SNMP)** | 50-100 | Administrative access |
| **ARP** | 50-150 | Local subnet discovery |
| **Class-Default** | 10-50 | Unknown/unexpected traffic |

**Note:** Rates depend on network size, topology, and convergence requirements.

---

## 🔌 Service Policy

Apply the policy-map to the control-plane.

### Service-Policy Configuration

```cisco
! ──────────────────────────────────────────────────────────
! APPLY SERVICE-POLICY TO CONTROL-PLANE
! ──────────────────────────────────────────────────────────

Router(config)# control-plane
Router(config-cp)# description ** Control Plane Protection **
Router(config-cp)# service-policy input COPP_POLICY
Router(config-cp)# exit
```

**Important Notes:**
- Service-policy is applied **input** direction only
- Only **ONE** service-policy can be applied to control-plane
- Cannot use **output** direction on control-plane

---

## 📚 Complete Configuration Guide

### Step-by-Step CoPP Implementation

#### **Step 1: Identify Control Plane Traffic**

Before configuring CoPP, identify all traffic types:

```bash
# Monitor control plane traffic
Router# show processes cpu sorted

# Identify high CPU processes
# - EIGRP Hello
# - OSPF Hello
# - BGP Scanner
# - IP Input (ICMP, etc.)
```

#### **Step 2: Create ACLs**

```cisco
! Create ACLs for each traffic type
Router(config)# ip access-list extended COPP_EIGRP
Router(config-ext-nacl)# permit eigrp 10.0.0.0 0.0.0.255 any
Router(config-ext-nacl)# exit

Router(config)# ip access-list extended COPP_OSPF
Router(config-ext-nacl)# permit ospf any any
Router(config-ext-nacl)# exit

Router(config)# ip access-list extended COPP_ICMP
Router(config-ext-nacl)# permit icmp any any
Router(config-ext-nacl)# exit
```

#### **Step 3: Create Class-Maps**

```cisco
! Create class-maps referencing ACLs
Router(config)# class-map match-all COPP_EIGRP_CLASS
Router(config-cmap)# match access-group name COPP_EIGRP
Router(config-cmap)# exit

Router(config)# class-map match-all COPP_OSPF_CLASS
Router(config-cmap)# match access-group name COPP_OSPF
Router(config-cmap)# exit

Router(config)# class-map match-all COPP_ICMP_CLASS
Router(config-cmap)# match access-group name COPP_ICMP
Router(config-cmap)# exit
```

#### **Step 4: Create Policy-Map**

```cisco
! Create policy-map with rate limits
Router(config)# policy-map COPP_POLICY
Router(config-pmap)# class COPP_EIGRP_CLASS
Router(config-pmap-c)# police rate 150 pps
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
Router(config-pmap-c-police)# exit
Router(config-pmap-c)# exit

Router(config-pmap)# class COPP_OSPF_CLASS
Router(config-pmap-c)# police rate 200 pps
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
Router(config-pmap-c-police)# exit
Router(config-pmap-c)# exit

Router(config-pmap)# class COPP_ICMP_CLASS
Router(config-pmap-c)# police rate 50 pps
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
Router(config-pmap-c-police)# exit
Router(config-pmap-c)# exit

Router(config-pmap)# class class-default
Router(config-pmap-c)# police rate 20 pps
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
Router(config-pmap-c-police)# exit
Router(config-pmap-c)# exit

Router(config-pmap)# exit
```

#### **Step 5: Apply to Control-Plane**

```cisco
! Apply service-policy to control-plane
Router(config)# control-plane
Router(config-cp)# service-policy input COPP_POLICY
Router(config-cp)# exit
```

#### **Step 6: Verify Configuration**

```cisco
! Verify ACLs
Router# show access-lists

! Verify class-maps
Router# show class-map

! Verify policy-map
Router# show policy-map

! Verify control-plane policy
Router# show policy-map control-plane
```

#### **Step 7: Monitor and Tune**

```cisco
! Monitor drops and conforms
Router# show policy-map control-plane

! Check for excessive drops
Router# show policy-map control-plane | include drop

! Adjust rates if needed
Router(config)# policy-map COPP_POLICY
Router(config-pmap)# class COPP_EIGRP_CLASS
Router(config-pmap-c)# police rate 200 pps  ! Increased from 150
```

---

## 📝 Configuration Examples

### Example 1: Basic CoPP for EIGRP Protection

```cisco
! ──────────────────────────────────────────────────────────
! BASIC COPP FOR EIGRP PROTECTION
! ──────────────────────────────────────────────────────────

hostname Router-R1

! Step 1: Create ACL
ip access-list extended COPP_EIGRP
 remark ** Permit EIGRP from trusted networks **
 permit eigrp 10.0.0.0 0.0.0.255 any

! Step 2: Create Class-Map
class-map match-all COPP_EIGRP_CLASS
 description ** EIGRP Routing Protocol **
 match access-group name COPP_EIGRP

! Step 3: Create Policy-Map
policy-map COPP_POLICY
 class COPP_EIGRP_CLASS
  police rate 150 pps
   conform-action transmit
   exceed-action drop
 class class-default
  police rate 20 pps
   conform-action transmit
   exceed-action drop

! Step 4: Apply to Control-Plane
control-plane
 service-policy input COPP_POLICY
```

---

### Example 2: Comprehensive CoPP (Multiple Protocols)

```cisco
! ──────────────────────────────────────────────────────────
! COMPREHENSIVE COPP CONFIGURATION
! ──────────────────────────────────────────────────────────

hostname Router-Core

! ============================================================
! STEP 1: ACCESS CONTROL LISTS
! ============================================================

! EIGRP
ip access-list extended COPP_EIGRP
 permit eigrp 10.0.0.0 0.255.255.255 any
 permit eigrp 192.168.0.0 0.0.255.255 any

! OSPF
ip access-list extended COPP_OSPF
 permit ospf 10.0.0.0 0.255.255.255 any
 permit ospf 192.168.0.0 0.0.255.255 any

! BGP
ip access-list extended COPP_BGP
 permit tcp host 10.1.1.2 eq bgp any
 permit tcp host 10.1.1.2 any eq bgp
 permit tcp host 10.2.2.2 eq bgp any
 permit tcp host 10.2.2.2 any eq bgp

! ICMP
ip access-list extended COPP_ICMP
 permit icmp 10.0.0.0 0.255.255.255 any echo
 permit icmp 10.0.0.0 0.255.255.255 any echo-reply
 permit icmp 192.168.100.0 0.0.0.255 any

! Management
ip access-list extended COPP_MANAGEMENT
 permit tcp 192.168.100.0 0.0.0.255 any eq 22
 permit udp host 192.168.100.10 any eq snmp

! ARP
ip access-list extended COPP_ARP
 permit arp any any

! ============================================================
! STEP 2: CLASS-MAPS
! ============================================================

class-map match-all COPP_EIGRP_CLASS
 match access-group name COPP_EIGRP

class-map match-all COPP_OSPF_CLASS
 match access-group name COPP_OSPF

class-map match-all COPP_BGP_CLASS
 match access-group name COPP_BGP

class-map match-all COPP_ICMP_CLASS
 match access-group name COPP_ICMP

class-map match-all COPP_MANAGEMENT_CLASS
 match access-group name COPP_MANAGEMENT

class-map match-all COPP_ARP_CLASS
 match access-group name COPP_ARP

! ============================================================
! STEP 3: POLICY-MAP
! ============================================================

policy-map COPP_POLICY
 description ** Comprehensive Control Plane Protection **
 
 class COPP_EIGRP_CLASS
  police rate 150 pps burst 10 packets
   conform-action transmit
   exceed-action drop
   violate-action drop
 
 class COPP_OSPF_CLASS
  police rate 200 pps burst 15 packets
   conform-action transmit
   exceed-action drop
   violate-action drop
 
 class COPP_BGP_CLASS
  police rate 100 pps burst 10 packets
   conform-action transmit
   exceed-action drop
   violate-action drop
 
 class COPP_ICMP_CLASS
  police rate 50 pps burst 5 packets
   conform-action transmit
   exceed-action drop
   violate-action drop
 
 class COPP_MANAGEMENT_CLASS
  police rate 100 pps burst 10 packets
   conform-action transmit
   exceed-action drop
   violate-action drop
 
 class COPP_ARP_CLASS
  police rate 100 pps burst 10 packets
   conform-action transmit
   exceed-action drop
   violate-action drop
 
 class class-default
  police rate 20 pps burst 5 packets
   conform-action transmit
   exceed-action drop
   violate-action drop

! ============================================================
! STEP 4: APPLY TO CONTROL-PLANE
! ============================================================

control-plane
 description ** Control Plane Protection Enabled **
 service-policy input COPP_POLICY

end

! Save configuration
copy running-config startup-config
```

---

## ✅ Verification Commands

### Comprehensive Verification

```cisco
! ──────────────────────────────────────────────────────────
! VERIFICATION COMMANDS
! ──────────────────────────────────────────────────────────

! 1. Verify ACLs are created
Router# show access-lists

Extended IP access list COPP_EIGRP
    10 permit eigrp 10.0.0.0 0.0.0.255 any

! 2. Verify Class-Maps
Router# show class-map

 Class Map match-all COPP_EIGRP_CLASS (id 1)
   Match access-group name COPP_EIGRP

 Class Map match-any class-default (id 0)
   Match any

! 3. Verify Policy-Map
Router# show policy-map

  Policy Map COPP_POLICY
    Class COPP_EIGRP_CLASS
     police rate 150 pps
       conform-action transmit
       exceed-action drop
    Class class-default
     police rate 20 pps
       conform-action transmit
       exceed-action drop

! 4. Verify Policy Applied to Control-Plane
Router# show policy-map control-plane

Control Plane

  Service-policy input: COPP_POLICY

    Class-map: COPP_EIGRP_CLASS (match-all)
      150 packets, 9000 bytes
      5 minute offered rate 0000 bps, drop rate 0000 bps
      Match: access-group name COPP_EIGRP
      police:
          rate 150 pps, burst 10 packets
        conformed 145 packets, 8700 bytes; actions:
          transmit
        exceeded 5 packets, 300 bytes; actions:
          drop
        violated 0 packets, 0 bytes; actions:
          drop
        conformed 0000 bps, exceeded 0000 bps, violated 0000 bps

    Class-map: class-default (match-any)
      50 packets, 3000 bytes
      5 minute offered rate 0000 bps, drop rate 0000 bps
      Match: any
      police:
          rate 20 pps, burst 5 packets
        conformed 45 packets, 2700 bytes; actions:
          transmit
        exceeded 5 packets, 300 bytes; actions:
          drop

! 5. Monitor CPU Usage (Before and After CoPP)
Router# show processes cpu sorted

CPU utilization for five seconds: 15%/10%; one minute: 12%; five minutes: 10%
 PID Runtime(ms)     Invoked      uSecs   5Sec   1Min   5Min TTY Process
  80      123456      789012        156  5.00%  4.50%  4.20%   0 IP Input
  65       45678      123456        370  2.00%  1.80%  1.60%   0 EIGRP Hello

! 6. Check for Drops
Router# show policy-map control-plane | include drop

      5 minute offered rate 0000 bps, drop rate 0000 bps
          drop
        exceeded 5 packets, 300 bytes; actions:
          drop

! 7. Detailed Statistics per Class
Router# show policy-map control-plane input class COPP_EIGRP_CLASS

 Control Plane

  Service-policy input: COPP_POLICY

    Class-map: COPP_EIGRP_CLASS (match-all)
      150 packets, 9000 bytes
      5 minute offered rate 0000 bps, drop rate 0000 bps
      Match: access-group name COPP_EIGRP
      police:
          rate 150 pps, burst 10 packets
        conformed 145 packets, 8700 bytes; actions:
          transmit
        exceeded 5 packets, 300 bytes; actions:
          drop
```

---

## 📋 Best Practices

### ✅ Design Best Practices

1. **Start Conservative, Then Tune**
   ```cisco
   ! Start with higher rates
   police rate 500 pps
   
   ! Monitor for drops
   show policy-map control-plane | include exceeded
   
   ! Lower rates if no drops after testing
   police rate 200 pps
   ```

2. **Prioritize Critical Protocols**
   ```
   Priority Order (High to Low):
   1. Routing protocols (EIGRP, OSPF, BGP) - 100-300 pps
   2. Management (SSH, SNMP) - 50-100 pps
   3. Network services (ARP, ICMP) - 50-100 pps
   4. Class-default (Unknown) - 10-50 pps
   ```

3. **Use Specific ACLs**
   ```cisco
   ! GOOD: Specific networks
   permit eigrp 10.0.0.0 0.0.0.255 any
   permit eigrp 192.168.1.0 0.0.0.255 any
   
   ! AVOID: Too broad
   permit eigrp any any
   ```

4. **Always Include class-default**
   ```cisco
   ! Catch-all for unexpected traffic
   class class-default
    police rate 20 pps
     conform-action transmit
     exceed-action drop
   ```

5. **Test in Lab First**
   - Never deploy CoPP directly to production
   - Test with higher rates initially
   - Simulate attacks to verify protection
   - Ensure routing protocols remain stable

---

### ✅ Operational Best Practices

1. **Monitor Regularly**
   ```cisco
   ! Daily checks
   show policy-map control-plane | include exceeded
   
   ! Weekly analysis
   show policy-map control-plane
   
   ! Alert on excessive drops
   ```

2. **Document Configuration**
   ```cisco
   ! Use descriptions
   policy-map COPP_POLICY
    description ** Deployed 2025-01-15, Tuned for EIGRP **
   
   class-map match-all COPP_EIGRP_CLASS
    description ** Rate: 150 pps, Last tuned: 2025-01-20 **
   ```

3. **Baseline Normal Traffic**
   ```bash
   # Before CoPP deployment, capture baselines:
   # - Peak EIGRP packet rate
   # - OSPF hello frequency
   # - ICMP monitoring traffic
   # - BGP update patterns
   ```

4. **Plan for Maintenance Windows**
   - Route convergence events (network changes)
   - OSPF link flaps
   - BGP route table updates
   - May temporarily exceed normal rates

5. **Have Rollback Plan**
   ```cisco
   ! Save pre-CoPP config
   copy running-config flash:before-copp.cfg
   
   ! Quick rollback if issues
   control-plane
    no service-policy input COPP_POLICY
   ```

---

### ✅ Security Best Practices

1. **Combine with Other Security**
   - CoPP (control plane protection)
   - CPPr (Control Plane Protection - finer granularity)
   - Routing protocol authentication
   - Infrastructure ACLs (iACLs)
   - uRPF (Unicast Reverse Path Forwarding)

2. **Protect Management Access**
   ```cisco
   ! Limit SSH to management network
   ip access-list extended COPP_MANAGEMENT
    permit tcp 192.168.100.0 0.0.0.255 any eq 22
    deny tcp any any eq 22
   ```

3. **Log Violations**
   ```cisco
   ! Enable logging
   ip access-list extended COPP_EIGRP
    permit eigrp 10.0.0.0 0.0.0.255 any log
   ```

4. **Review Logs Regularly**
   - Check for unusual traffic patterns
   - Identify potential attack attempts
   - Tune ACLs based on legitimate traffic

---

## 🔍 Troubleshooting

### Common Issues

#### **Issue 1: Routing Protocol Adjacencies Dropping**

**Symptoms:**
- EIGRP/OSPF neighbors flapping
- Routes disappearing
- Routing instability

**Diagnosis:**
```cisco
! Check for drops in routing protocol class
Router# show policy-map control-plane input class COPP_EIGRP_CLASS

Class-map: COPP_EIGRP_CLASS (match-all)
  police:
    exceeded 1500 packets, 90000 bytes; actions:
      drop
    ↑ High drop count! Rate limit too low
```

**Solution:**
```cisco
! Increase rate limit
Router(config)# policy-map COPP_POLICY
Router(config-pmap)# class COPP_EIGRP_CLASS
Router(config-pmap-c)# police rate 300 pps  ! Increased from 150
Router(config-pmap-c-police)#   conform-action transmit
Router(config-pmap-c-police)#   exceed-action drop
```

---

#### **Issue 2: Management Access Blocked**

**Symptoms:**
- Cannot SSH to router
- SNMP polling fails
- Management applications timeout

**Diagnosis:**
```cisco
! Check management class drops
Router# show policy-map control-plane input class COPP_MANAGEMENT_CLASS

Class-map: COPP_MANAGEMENT_CLASS (match-all)
  police:
    exceeded 500 packets, 30000 bytes; actions:
      drop
```

**Solution:**
```cisco
! Increase management rate limit
Router(config)# policy-map COPP_POLICY
Router(config-pmap)# class COPP_MANAGEMENT_CLASS
Router(config-pmap-c)# police rate 200 pps  ! Increased from 100

! Or verify ACL permits management source
Router# show access-lists COPP_MANAGEMENT
```

---

#### **Issue 3: Excessive CPU Despite CoPP**

**Symptoms:**
- High CPU utilization
- CoPP configured but not helping
- Router performance degraded

**Diagnosis:**
```cisco
! Verify CoPP is applied
Router# show policy-map control-plane

! If no output, CoPP is NOT applied!

! Check CPU processes
Router# show processes cpu sorted
```

**Solution:**
```cisco
! Apply service-policy if missing
Router(config)# control-plane
Router(config-cp)# service-policy input COPP_POLICY

! Verify
Router# show policy-map control-plane
```

---

#### **Issue 4: Class-Default Dropping Too Much**

**Symptoms:**
- Unexpected service failures
- Legitimate traffic being dropped
- Services not classified

**Diagnosis:**
```cisco
! Check class-default drops
Router# show policy-map control-plane input class class-default

Class-map: class-default (match-any)
  police:
    exceeded 5000 packets, 300000 bytes; actions:
      drop
    ↑ Many packets not classified!
```

**Solution:**
```cisco
! Identify unclassified traffic
Router# debug policy-map control-plane

! Add ACLs/classes for legitimate traffic
Router(config)# ip access-list extended COPP_NTP
Router(config-ext-nacl)# permit udp host 192.168.100.5 any eq ntp
Router(config-ext-nacl)# exit

Router(config)# class-map match-all COPP_NTP_CLASS
Router(config-cmap)# match access-group name COPP_NTP
Router(config-cmap)# exit

Router(config)# policy-map COPP_POLICY
Router(config-pmap)# class COPP_NTP_CLASS
Router(config-pmap-c)# police rate 50 pps
```

---

#### **Issue 5: No Drops But Still Under Attack**

**Symptoms:**
- Policy shows conforms, no drops
- But CPU still high
- Attack traffic getting through

**Diagnosis:**
```cisco
! Check if rate limits are too high
Router# show policy-map control-plane

Class-map: COPP_ICMP_CLASS (match-all)
  police:
    rate 1000 pps  ← Too high!
    conformed 950 packets; actions: transmit
```

**Solution:**
```cisco
! Lower rate limits appropriately
Router(config)# policy-map COPP_POLICY
Router(config-pmap)# class COPP_ICMP_CLASS
Router(config-pmap-c)# police rate 50 pps  ! Reduced from 1000
```

---

### Debug Commands

```cisco
! ──────────────────────────────────────────────────────────
! DEBUG COMMANDS (Use with Caution!)
! ──────────────────────────────────────────────────────────

! Debug CoPP policy processing
Router# debug policy-map control-plane

! Debug ACL hits
Router# debug ip packet detail

! Monitor CPU
Router# show processes cpu history

! Disable debugging
Router# undebug all
```

---

## 📚 CCNP SCOR Exam Topics

This lab covers the following **CCNP SCOR 350-701** exam objectives:

### 3.0 Network Security (20%)

#### 3.3 Configure and verify network infrastructure security methods

**Specifically:**
- ✅ **3.3.c Control Plane Policing (CoPP)** ⭐ **CRITICAL**

---

### Exam Topic Breakdown

| Topic | Exam Weight | Lab Coverage | Importance |
|-------|-------------|--------------|------------|
| **CoPP Concept** | HIGH | ✅ Complete | CRITICAL |
| **ACL Classification** | HIGH | ✅ Complete | CRITICAL |
| **Class-Map Config** | HIGH | ✅ Complete | CRITICAL |
| **Policy-Map Config** | HIGH | ✅ Complete | CRITICAL |
| **Service-Policy Application** | HIGH | ✅ Complete | CRITICAL |
| **Verification** | HIGH | ✅ Complete | CRITICAL |
| **Troubleshooting** | MEDIUM | ✅ Complete | IMPORTANT |

---

### Exam Preparation Checklist

**Configuration Skills:**
- [ ] Create ACLs for control plane traffic classification
- [ ] Configure class-maps matching ACLs
- [ ] Create policy-maps with rate limiters (policers)
- [ ] Apply service-policy to control-plane
- [ ] Configure appropriate rate limits for different traffic types

**Verification Skills:**
- [ ] `show access-lists`
- [ ] `show class-map`
- [ ] `show policy-map`
- [ ] `show policy-map control-plane`
- [ ] `show policy-map control-plane input class <class-name>`

**Conceptual Understanding:**
- [ ] Difference between data plane and control plane
- [ ] Why CoPP is needed (control plane attack scenarios)
- [ ] How CoPP works (ACL → Class-Map → Policy-Map → Service-Policy)
- [ ] Policer actions (conform, exceed, violate)
- [ ] Appropriate rate limits for different protocols

---

### Sample Exam Questions

**Question 1:**
*What is the correct order of CoPP component configuration?*

A. Policy-Map → Class-Map → ACL → Service-Policy  
B. ACL → Class-Map → Policy-Map → Service-Policy  
C. Service-Policy → Policy-Map → Class-Map → ACL  
D. Class-Map → ACL → Service-Policy → Policy-Map  

**Answer:** B

---

**Question 2:**
*Which command applies a CoPP policy to the control plane?*

A. `service-policy output COPP_POLICY`  
B. `ip policy route-map COPP_POLICY`  
C. `control-plane service-policy input COPP_POLICY`  
D. `service-policy input COPP_POLICY` (in control-plane config)  

**Answer:** D

---

**Question 3:**
*What action does a policer take when traffic exceeds the configured rate?*

A. Transmit  
B. Drop (if configured)  
C. Mark  
D. Log  

**Answer:** B

---

## 📖 Additional Resources

### Official Cisco Documentation

- [Control Plane Policing Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/qos_plcshp/configuration/xe-16/qos-plcshp-xe-16-book/qos-plcshp-ctrl-pln-plc.html)
- [CCNP Security SCOR 350-701 Official Cert Guide](https://www.ciscopress.com/store/ccnp-security-securing-networks-with-cisco-firepower-9780136595380)

### Training Resources

- [INE CCNP Security](https://ine.com/collections/ccnp-security-training)
- [CBT Nuggets CCNP Security](https://www.cbtnuggets.com/certification-playlist/cisco-ccnp-security)
- [Cisco Learning Network](https://learningnetwork.cisco.com/)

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
| **Difficulty** | Intermediate-Advanced |
| **Time Required** | 4-6 hours |
| **SCOR Exam Relevance** | ⭐⭐⭐⭐⭐ (CRITICAL) |
| **Components** | 4 (ACL, Class-Map, Policy-Map, Service-Policy) |

---

## ✅ Completion Checklist

### Setup
- [ ] Lab environment ready
- [ ] Baseline CPU usage measured
- [ ] Control plane traffic identified

### Configuration
- [ ] ACLs created for all traffic types
- [ ] Class-maps configured
- [ ] Policy-map created with rate limits
- [ ] Service-policy applied to control-plane
- [ ] Configuration saved

### Verification
- [ ] All components verified (`show` commands)
- [ ] Policy applied to control-plane confirmed
- [ ] Rate limits appropriate for network
- [ ] No excessive drops on legitimate traffic
- [ ] CPU usage reduced during simulated attack

### Testing
- [ ] Simulated ICMP flood (before/after CoPP)
- [ ] Routing protocols remain stable
- [ ] Management access functional
- [ ] Drops occur when limits exceeded
- [ ] Documentation completed

---

## 🎯 Key Takeaways

1. ✅ **CoPP protects the control plane** from DoS attacks
2. ✅ **Four components:** ACL → Class-Map → Policy-Map → Service-Policy
3. ✅ **Rate limits must be tuned** to network requirements
4. ✅ **Prioritize critical traffic** (routing > management > ICMP)
5. ✅ **Always include class-default** for unknown traffic
6. ✅ **Monitor and tune regularly** - adjust rates based on drops
7. ✅ **Test before production** - wrong rates can break routing
8. ✅ **CoPP is exam critical** - understand all components thoroughly

---

**Good luck with your CCNP SCOR 350-701 exam! 🚀**
