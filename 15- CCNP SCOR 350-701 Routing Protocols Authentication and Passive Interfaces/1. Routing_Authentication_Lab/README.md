# CCNP SCOR 350-701 - Routing Protocols Authentication & Passive Interfaces

[![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-blue)](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)
[![License](https://img.shields.io/badge/License-Educational-green.svg)](LICENSE)
[![Lab Status](https://img.shields.io/badge/Lab-Verified-success.svg)](README.md)
[![Protocols](https://img.shields.io/badge/Protocols-RIP%20%7C%20OSPF%20%7C%20EIGRP-orange.svg)](README.md)

> **Complete guide to securing routing protocols using authentication (RIP, OSPF Type 0-3, EIGRP Classic/Named) and implementing passive interfaces for CCNP Security SCOR 350-701 certification**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Topology](#lab-topology)
- [Why Routing Protocol Security Matters](#why-routing-protocol-security-matters)
- [Passive Interfaces](#passive-interfaces)
- [RIP Authentication](#rip-authentication)
- [OSPF Authentication](#ospf-authentication)
  - [Type 0: Null Authentication](#type-0-null-authentication)
  - [Type 1: Plain Text Authentication](#type-1-plain-text-authentication)
  - [Type 2: MD5 Authentication](#type-2-md5-authentication)
  - [Type 3: SHA Authentication (KeyChain)](#type-3-sha-authentication-keychain)
- [EIGRP Authentication](#eigrp-authentication)
  - [EIGRP Classic Mode Authentication](#eigrp-classic-mode-authentication)
  - [EIGRP Named Mode Authentication](#eigrp-named-mode-authentication)
- [Complete Command Reference](#complete-command-reference)
- [Configuration Examples](#configuration-examples)
- [Verification and Troubleshooting](#verification-and-troubleshooting)
- [Best Practices](#best-practices)
- [CCNP SCOR Exam Topics](#ccnp-scor-exam-topics)
- [Security Comparison Matrix](#security-comparison-matrix)
- [Lab Requirements](#lab-requirements)
- [Additional Resources](#additional-resources)

---

## 🔍 Overview

This repository provides comprehensive hands-on labs for securing **routing protocols** using **authentication** and **passive interfaces**. These are critical security features for the **Cisco CCNP Security SCOR 350-701** certification exam.

### What You'll Learn

✅ **Routing protocol security** fundamentals and attack vectors  
✅ **Passive interface** configuration for all routing protocols  
✅ **RIP authentication** (MD5)  
✅ **OSPF authentication** (Type 0, Type 1, Type 2, Type 3/SHA)  
✅ **EIGRP Classic mode** authentication (MD5)  
✅ **EIGRP Named mode** authentication (HMAC-SHA-256)  
✅ **KeyChain** configuration and management  
✅ **Best practices** for routing protocol security  
✅ **Troubleshooting** authentication failures  

### Protocols Covered

| Protocol | Authentication Types | Passive Interface | Lab Coverage |
|----------|---------------------|-------------------|--------------|
| **RIP** | MD5 | ✅ Yes | ✅ Complete |
| **OSPF** | Type 0 (Null), Type 1 (Plain), Type 2 (MD5), Type 3 (SHA) | ✅ Yes | ✅ Complete |
| **EIGRP Classic** | MD5 | ✅ Yes | ✅ Complete |
| **EIGRP Named** | MD5, HMAC-SHA-256 | ✅ Yes | ✅ Complete |

### Security Features Summary

| Feature | Purpose | Security Level | Complexity |
|---------|---------|----------------|------------|
| **Passive Interface** | Prevent routing updates on specified interfaces | Medium | Low |
| **RIP MD5** | Authenticate RIP updates | Medium | Low |
| **OSPF Type 1** | Plain text password (not recommended) | Low | Low |
| **OSPF Type 2** | MD5 authentication | Medium | Medium |
| **OSPF Type 3** | SHA-256 with KeyChain | High | Medium |
| **EIGRP Classic MD5** | MD5 authentication | Medium | Medium |
| **EIGRP Named SHA** | HMAC-SHA-256 | High | Medium |

---

## 🌐 Lab Topology

### Network Diagram

```
                    ┌─────────────────────┐
                    │    Internet/ISP     │
                    │   (Not in Lab)      │
                    └──────────┬──────────┘
                               │
                    ┌──────────┴──────────┐
                    │      Router R1      │
                    │    (Border Router)  │
                    │  .1.0.0.0/30 .2     │
                    │  Passive: Gi0/0     │
                    └──────────┬──────────┘
                               │ .2
                               │ 10.1.1.0/30
                               │ .1
                    ┌──────────┴──────────┐
                    │      Router R2      │
                    │   (Core Router)     │
                    │  RIP/OSPF/EIGRP     │
                    └──────┬──────┬───────┘
                           │      │
                 .1        │      │        .2
        10.2.2.0/30        │      │        10.3.3.0/30
                 .2        │      │        .1
         ┌─────────────────┘      └─────────────────┐
         │                                           │
    ┌────┴──────┐                              ┌────┴──────┐
    │ Router R3 │                              │ Router R4 │
    │  (Branch) │                              │  (Branch) │
    │ RIP Auth  │                              │ OSPF Auth │
    │           │                              │ EIGRP Auth│
    └─────┬─────┘                              └─────┬─────┘
          │                                          │
          │ .1                                       │ .1
          │ 192.168.3.0/24                           │ 192.168.4.0/24
          │ Passive                                  │ Passive
          │                                          │
    ┌─────┴─────┐                              ┌─────┴─────┐
    │   LAN 3   │                              │   LAN 4   │
    │  Clients  │                              │  Clients  │
    └───────────┘                              └───────────┘
```

### IP Addressing Scheme

| Link | Network | R1 | R2 | R3 | R4 | Purpose |
|------|---------|----|----|----|----|---------|
| **R1-R2** | 10.1.1.0/30 | .2 | .1 | - | - | Border-Core |
| **R2-R3** | 10.2.2.0/30 | - | .1 | .2 | - | Core-Branch |
| **R2-R4** | 10.3.3.0/30 | - | .1 | - | .2 | Core-Branch |
| **R3-LAN** | 192.168.3.0/24 | - | - | .1 | - | User Network |
| **R4-LAN** | 192.168.4.0/24 | - | - | - | .1 | User Network |
| **R1-ISP** | 1.0.0.0/30 | .2 | - | - | - | Internet (Passive) |

### Router Roles

| Router | Role | Routing Protocol | Authentication Type |
|--------|------|------------------|---------------------|
| **R1** | Border/Edge | Static (to ISP) | N/A |
| **R2** | Core | RIP, OSPF, EIGRP | All types demonstrated |
| **R3** | Branch | RIP | MD5 |
| **R4** | Branch | OSPF, EIGRP | MD5, SHA, HMAC-SHA-256 |

---

## ⚠️ Why Routing Protocol Security Matters

### Routing Protocol Vulnerabilities

Without authentication, routing protocols are vulnerable to:

```
┌────────────────────────────────────────────────────────────────┐
│         Routing Protocol Attack Scenarios                      │
└────────────────────────────────────────────────────────────────┘

Attack 1: Route Injection
    │
    ├─► Attacker sends fake routing updates
    │   "10.0.0.0/8 is reachable via 192.168.1.100"
    │
    └─► Impact: Traffic redirected to attacker (MITM)

Attack 2: Route Deletion
    │
    ├─► Attacker advertises routes with infinite metric
    │   "All routes unreachable"
    │
    └─► Impact: Denial of Service (DoS)

Attack 3: Black Hole Attack
    │
    ├─► Attacker advertises itself as best path
    │   Then drops all forwarded traffic
    │
    └─► Impact: Traffic loss, network outage

Attack 4: Route Table Overflow
    │
    ├─► Attacker floods router with thousands of routes
    │
    └─► Impact: Memory exhaustion, CPU overload

Attack 5: Network Reconnaissance
    │
    ├─► Attacker listens to routing updates
    │   Learns complete network topology
    │
    └─► Impact: Information disclosure
```

### Real-World Attack Examples

| Attack | Protocol | Impact | Mitigation |
|--------|----------|--------|------------|
| **Pakistan Hijack (2008)** | BGP | YouTube globally unreachable | Route filtering + Authentication |
| **RIP Spoofing** | RIP | Traffic redirection | MD5 Authentication |
| **OSPF Injection** | OSPF | Routing loops | Type 2/3 Authentication |
| **EIGRP Manipulation** | EIGRP | Suboptimal routing | HMAC-SHA-256 |

### Security Benefits

| Security Feature | Prevents | Difficulty to Implement | Performance Impact |
|------------------|----------|-------------------------|-------------------|
| **Authentication** | Fake routing updates | Low-Medium | Minimal |
| **Passive Interface** | Unnecessary advertisements | Very Low | None (improves) |
| **Route Filtering** | Invalid routes | Medium | Minimal |
| **TTL Security (GTSM)** | Remote attacks | Low | None |

---

## 🔇 Passive Interfaces

### What are Passive Interfaces?

**Passive interfaces** prevent a router from sending routing protocol updates out of a specified interface while still allowing the network to be advertised by the routing protocol.

### Benefits of Passive Interfaces

✅ **Security**: Prevents routing updates to untrusted networks (e.g., Internet, DMZ)  
✅ **Performance**: Reduces unnecessary routing traffic  
✅ **Resource Conservation**: Saves CPU and bandwidth  
✅ **Attack Prevention**: Blocks routing protocol reconnaissance  
✅ **Best Practice**: Should be enabled on ALL non-routing interfaces  

### How Passive Interfaces Work

```
┌────────────────────────────────────────────────────────────────┐
│              Passive Interface Behavior                        │
└────────────────────────────────────────────────────────────────┘

Normal Interface (Active):
    ├─► Sends routing updates
    ├─► Receives routing updates
    ├─► Forms neighbor adjacencies
    └─► Network is advertised

Passive Interface:
    ├─► Does NOT send routing updates
    ├─► Does NOT receive routing updates
    ├─► Does NOT form neighbor adjacencies
    └─► Network IS STILL advertised
```

### Passive Interface Configuration

#### **RIP Passive Interface**

```cisco
! ──────────────────────────────────────────────────────────
! RIP PASSIVE INTERFACE
! ──────────────────────────────────────────────────────────

Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# network 192.168.3.0

! Make GigabitEthernet0/0 passive
Router(config-router)# passive-interface gigabitethernet 0/0

! Or make all interfaces passive by default
Router(config-router)# passive-interface default

! Then enable specific interfaces
Router(config-router)# no passive-interface gigabitethernet 0/1
```

---

#### **OSPF Passive Interface**

```cisco
! ──────────────────────────────────────────────────────────
! OSPF PASSIVE INTERFACE
! ──────────────────────────────────────────────────────────

Router(config)# router ospf 1
Router(config-router)# network 192.168.4.0 0.0.0.255 area 0

! Make GigabitEthernet0/0 passive
Router(config-router)# passive-interface gigabitethernet 0/0

! Or make all interfaces passive by default
Router(config-router)# passive-interface default
Router(config-router)# no passive-interface gigabitethernet 0/1
```

---

#### **EIGRP Classic Passive Interface**

```cisco
! ──────────────────────────────────────────────────────────
! EIGRP CLASSIC PASSIVE INTERFACE
! ──────────────────────────────────────────────────────────

Router(config)# router eigrp 100
Router(config-router)# network 192.168.5.0

! Make GigabitEthernet0/0 passive
Router(config-router)# passive-interface gigabitethernet 0/0

! Or use default method
Router(config-router)# passive-interface default
Router(config-router)# no passive-interface gigabitethernet 0/1
```

---

#### **EIGRP Named Mode Passive Interface**

```cisco
! ──────────────────────────────────────────────────────────
! EIGRP NAMED MODE PASSIVE INTERFACE
! ──────────────────────────────────────────────────────────

Router(config)# router eigrp NAMED-EIGRP
Router(config-router)# address-family ipv4 unicast autonomous-system 100
Router(config-router-af)# network 192.168.5.0

! Configure passive interface in af-interface mode
Router(config-router-af)# af-interface gigabitethernet 0/0
Router(config-router-af-interface)# passive-interface
Router(config-router-af-interface)# exit

! Or use default
Router(config-router-af)# af-interface default
Router(config-router-af-interface)# passive-interface
Router(config-router-af-interface)# exit
Router(config-router-af)# af-interface gigabitethernet 0/1
Router(config-router-af-interface)# no passive-interface
```

---

### Verification

```cisco
! ──────────────────────────────────────────────────────────
! VERIFY PASSIVE INTERFACES
! ──────────────────────────────────────────────────────────

! RIP
Router# show ip protocols | include Passive
  Passive Interface(s):
    GigabitEthernet0/0

! OSPF
Router# show ip ospf interface brief
Interface    PID   Area    IP Address/Mask    Cost  State Nbrs F/C
Gi0/1        1     0       10.1.1.1/30        1     DR    1/1
Gi0/0        1     0       192.168.1.1/24     1     WAIT  0/0  ← Passive (WAIT state)

! EIGRP Classic
Router# show ip protocols | section Passive
  Passive Interface(s):
    GigabitEthernet0/0

! EIGRP Named
Router# show eigrp address-family ipv4 interfaces
                        Xmit Queue   Mean   Pacing Time   Multicast    Pending
Interface        Peers  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi0/1              1        0/0        5       0/0           50           0
Gi0/0              0        0/0        0       0/0            0           0  ← Passive (0 peers)
```

---

## 📡 RIP Authentication

![RIP Authentication](RIP_Authentication.png)

### RIP Authentication Overview

RIP version 2 supports **MD5 authentication** to secure routing updates.

**Security Level**: Medium  
**Algorithm**: MD5 (Message Digest 5)  
**Key Management**: Simple password or KeyChain  

### RIP Authentication Configuration

#### **Method 1: Simple Key String (Not Recommended)**

```cisco
! ──────────────────────────────────────────────────────────
! RIP AUTHENTICATION - SIMPLE KEY STRING
! ──────────────────────────────────────────────────────────

! Router R2 Configuration
Router(config)# interface gigabitethernet 0/1
Router(config-if)# description ** Link to R3 - RIP Authenticated **

! Enable RIP authentication
Router(config-if)# ip rip authentication mode md5

! Set authentication key (key-id 1, password "RIP_SecureKey123")
Router(config-if)# ip rip authentication key-chain RIP-KEY
Router(config-if)# exit

! Create key chain
Router(config)# key chain RIP-KEY
Router(config-keychain)# key 1
Router(config-keychain-key)# key-string RIP_SecureKey123
Router(config-keychain-key)# exit
Router(config-keychain)# exit

! Enable RIP
Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# network 10.0.0.0
Router(config-router)# no auto-summary
```

---

#### **Method 2: KeyChain with Rotation (Recommended)**

```cisco
! ──────────────────────────────────────────────────────────
! RIP AUTHENTICATION - KEYCHAIN WITH ROTATION
! ──────────────────────────────────────────────────────────

! Configure key chain with multiple keys
Router(config)# key chain RIP-KEYCHAIN
Router(config-keychain)# key 1
Router(config-keychain-key)# key-string OldKey2024
Router(config-keychain-key)# accept-lifetime 00:00:00 Jan 1 2024 23:59:59 Dec 31 2024
Router(config-keychain-key)# send-lifetime 00:00:00 Jan 1 2024 23:59:59 Jun 30 2024
Router(config-keychain-key)# exit

Router(config-keychain)# key 2
Router(config-keychain-key)# key-string NewKey2025
Router(config-keychain-key)# accept-lifetime 00:00:00 Jun 1 2024 infinite
Router(config-keychain-key)# send-lifetime 00:00:00 Jul 1 2024 infinite
Router(config-keychain-key)# exit
Router(config-keychain)# exit

! Apply to interface
Router(config)# interface gigabitethernet 0/1
Router(config-if)# ip rip authentication mode md5
Router(config-if)# ip rip authentication key-chain RIP-KEYCHAIN
```

---

### RIP Authentication Verification

```cisco
! ──────────────────────────────────────────────────────────
! RIP AUTHENTICATION VERIFICATION
! ──────────────────────────────────────────────────────────

! Show RIP database
Router# show ip rip database
10.0.0.0/8    auto-summary
10.2.2.0/30    directly connected, GigabitEthernet0/1
192.168.3.0/24
    [1] via 10.2.2.2, 00:00:15, GigabitEthernet0/1

! Verify key chain
Router# show key chain
Key-chain RIP-KEYCHAIN:
    key 1 -- text "OldKey2024"
        accept lifetime (00:00:00 UTC Jan 1 2024) - (23:59:59 UTC Dec 31 2024) [valid now]
        send lifetime (00:00:00 UTC Jan 1 2024) - (23:59:59 UTC Jun 30 2024) [expired]
    key 2 -- text "NewKey2025"
        accept lifetime (00:00:00 UTC Jun 1 2024) - (infinite) [valid now]
        send lifetime (00:00:00 UTC Jul 1 2024) - (infinite) [valid now]

! Debug RIP authentication
Router# debug ip rip
RIP: received v2 update from 10.2.2.2 on GigabitEthernet0/1
      192.168.3.0/24 via 0.0.0.0 in 1 hops
RIP: authentication successful for 10.2.2.2
```

---

## 🔐 OSPF Authentication

![OSPF Authentication](OSPF_Authentication.png)

OSPF supports **four types** of authentication:

| Type | Name | Security | Use Case |
|------|------|----------|----------|
| **Type 0** | Null (No Auth) | None | Testing only |
| **Type 1** | Plain Text | Very Low | Legacy (not recommended) |
| **Type 2** | MD5 | Medium | Standard deployment |
| **Type 3** | SHA (KeyChain) | High | Modern/secure deployments |

---

## 🔓 Type 0: Null Authentication

### Configuration

```cisco
! ──────────────────────────────────────────────────────────
! OSPF TYPE 0 - NULL AUTHENTICATION (Default)
! ──────────────────────────────────────────────────────────

! No authentication (default behavior)
Router(config)# router ospf 1
Router(config-router)# network 10.0.0.0 0.255.255.255 area 0

! Explicitly disable authentication (if previously configured)
Router(config)# interface gigabitethernet 0/1
Router(config-if)# no ip ospf authentication
Router(config-if)# exit

! Or disable area-wide
Router(config)# router ospf 1
Router(config-router)# no area 0 authentication
```

**Security**: ❌ None - DO NOT use in production!

---

## 🔒 Type 1: Plain Text Authentication

### Configuration

```cisco
! ──────────────────────────────────────────────────────────
! OSPF TYPE 1 - PLAIN TEXT AUTHENTICATION
! ──────────────────────────────────────────────────────────

! Method 1: Interface-level configuration
Router(config)# interface gigabitethernet 0/1
Router(config-if)# description ** OSPF Type 1 Auth **

! Enable Type 1 authentication
Router(config-if)# ip ospf authentication

! Set password (max 8 characters)
Router(config-if)# ip ospf authentication-key MyPass123
Router(config-if)# exit

! Configure OSPF
Router(config)# router ospf 1
Router(config-router)# network 10.3.3.0 0.0.0.3 area 0
Router(config-router)# exit
```

```cisco
! Method 2: Area-level configuration
Router(config)# router ospf 1
Router(config-router)# area 0 authentication

! Set password on interface
Router(config)# interface gigabitethernet 0/1
Router(config-if)# ip ospf authentication-key MyPass123
```

**Security**: ⚠️ Very Low - Password sent in **clear text**! Easily sniffed with Wireshark.

**Limitations**:
- Maximum 8 characters
- No encryption
- Vulnerable to packet capture
- **Not recommended for production**

---

## 🔐 Type 2: MD5 Authentication

### Configuration

```cisco
! ──────────────────────────────────────────────────────────
! OSPF TYPE 2 - MD5 AUTHENTICATION
! ──────────────────────────────────────────────────────────

! Method 1: Interface-level configuration
Router(config)# interface gigabitethernet 0/1
Router(config-if)# description ** OSPF Type 2 MD5 Auth **

! Enable MD5 authentication
Router(config-if)# ip ospf authentication message-digest

! Set MD5 key (key-id 1, password)
Router(config-if)# ip ospf message-digest-key 1 md5 OSPF_SecureKey456
Router(config-if)# exit

! Configure OSPF
Router(config)# router ospf 1
Router(config-router)# network 10.3.3.0 0.0.0.3 area 0
```

```cisco
! Method 2: Area-level configuration (all interfaces in area)
Router(config)# router ospf 1
Router(config-router)# area 0 authentication message-digest

! Set MD5 key on each interface
Router(config)# interface gigabitethernet 0/1
Router(config-if)# ip ospf message-digest-key 1 md5 OSPF_SecureKey456
Router(config-if)# exit

Router(config)# interface gigabitethernet 0/2
Router(config-if)# ip ospf message-digest-key 1 md5 OSPF_SecureKey456
```

---

### MD5 Key Rollover (Recommended)

```cisco
! ──────────────────────────────────────────────────────────
! OSPF MD5 KEY ROLLOVER (For Key Rotation)
! ──────────────────────────────────────────────────────────

! Step 1: Add new key (key-id 2) alongside old key (key-id 1)
Router(config)# interface gigabitethernet 0/1
Router(config-if)# ip ospf message-digest-key 1 md5 OldKey2024
Router(config-if)# ip ospf message-digest-key 2 md5 NewKey2025

! Both routers now accept both keys
! OSPF continues to work during transition

! Step 2: After all routers have both keys, remove old key
Router(config-if)# no ip ospf message-digest-key 1 md5 OldKey2024

! Now only key 2 is active
```

**Security**: ✅ Medium - MD5 hash protects password

**Best Practice**: Use key rotation for security

---

## 🔐 Type 3: SHA Authentication (KeyChain)

![OSPF KeyChain Authentication](OSPF_KeyChain_Authentication.png)

OSPF Type 3 authentication uses **SHA algorithms** with **KeyChain** for enhanced security.

**Supported Algorithms**:
- HMAC-SHA-1
- HMAC-SHA-256
- HMAC-SHA-384
- HMAC-SHA-512

### Configuration

```cisco
! ──────────────────────────────────────────────────────────
! OSPF TYPE 3 - SHA AUTHENTICATION WITH KEYCHAIN
! ──────────────────────────────────────────────────────────

! Step 1: Create KeyChain
Router(config)# key chain OSPF-SHA-KEYCHAIN
Router(config-keychain)# key 1
Router(config-keychain-key)# key-string SHA_SecureKey_2025
Router(config-keychain-key)# cryptographic-algorithm hmac-sha-256
Router(config-keychain-key)# exit
Router(config-keychain)# exit

! Step 2: Enable on interface
Router(config)# interface gigabitethernet 0/1
Router(config-if)# description ** OSPF Type 3 SHA-256 Auth **

! Apply KeyChain
Router(config-if)# ip ospf authentication key-chain OSPF-SHA-KEYCHAIN
Router(config-if)# exit

! Step 3: Configure OSPF
Router(config)# router ospf 1
Router(config-router)# network 10.3.3.0 0.0.0.3 area 0
Router(config-router)# exit
```

---

### SHA KeyChain with Time-Based Key Rotation

```cisco
! ──────────────────────────────────────────────────────────
! OSPF SHA WITH KEY ROTATION
! ──────────────────────────────────────────────────────────

Router(config)# key chain OSPF-SHA-ROTATION
Router(config-keychain)# key 1
Router(config-keychain-key)# key-string OldSHAKey2024
Router(config-keychain-key)# cryptographic-algorithm hmac-sha-256
Router(config-keychain-key)# send-lifetime 00:00:00 Jan 1 2024 23:59:59 Jun 30 2025
Router(config-keychain-key)# accept-lifetime 00:00:00 Jan 1 2024 23:59:59 Dec 31 2025
Router(config-keychain-key)# exit

Router(config-keychain)# key 2
Router(config-keychain-key)# key-string NewSHAKey2025
Router(config-keychain-key)# cryptographic-algorithm hmac-sha-256
Router(config-keychain-key)# send-lifetime 00:00:00 Jul 1 2025 infinite
Router(config-keychain-key)# accept-lifetime 00:00:00 Jun 1 2025 infinite
Router(config-keychain-key)# exit
Router(config-keychain)# exit

! Apply to interface
Router(config)# interface gigabitethernet 0/1
Router(config-if)# ip ospf authentication key-chain OSPF-SHA-ROTATION
```

**Security**: ✅✅ High - SHA-256 is cryptographically strong

**Advantages**:
- Stronger than MD5
- Supports key rotation with lifetimes
- Modern cryptographic standard
- Recommended for new deployments

---

### OSPF Authentication Verification

```cisco
! ──────────────────────────────────────────────────────────
! OSPF AUTHENTICATION VERIFICATION
! ──────────────────────────────────────────────────────────

! Show OSPF interface authentication status
Router# show ip ospf interface gigabitethernet 0/1

GigabitEthernet0/1 is up, line protocol is up
  Internet Address 10.3.3.1/30, Area 0, Attached via Network Statement
  Process ID 1, Router ID 10.3.3.1, Network Type POINT_TO_POINT, Cost: 1
  Topology-MTID    Cost    Disabled    Shutdown      Topology Name
        0           1         no          no            Base
  Transmit Delay is 1 sec, State POINT_TO_POINT
  Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5
    oob-resync timeout 40
  Message digest authentication enabled          ← MD5 Auth
    Youngest key id is 1
  OR
  Cryptographic authentication enabled           ← SHA Auth
    Algorithm HMAC-SHA-256, Keychain OSPF-SHA-KEYCHAIN

! Show OSPF neighbors
Router# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.3.3.2          0   FULL/  -        00:00:35    10.3.3.2        GigabitEthernet0/1

! Debug OSPF authentication
Router# debug ip ospf adj
OSPF-1 ADJ   Gi0/1: Send with youngest Key 1
OSPF-1 ADJ   Gi0/1: Rcv pkt from 10.3.3.2 : authentication successful
```

---

## 🔐 EIGRP Authentication

EIGRP supports authentication in **two modes**:
1. **Classic Mode** (legacy)
2. **Named Mode** (modern)

---

## 🔒 EIGRP Classic Mode Authentication

![EIGRP Classic Authentication](EIGRP_Classic_Authentication.png)

EIGRP Classic mode uses **MD5 authentication** similar to RIPv2.

### Configuration

```cisco
! ──────────────────────────────────────────────────────────
! EIGRP CLASSIC MODE - MD5 AUTHENTICATION
! ──────────────────────────────────────────────────────────

! Step 1: Create Key Chain
Router(config)# key chain EIGRP-CLASSIC-KEY
Router(config-keychain)# key 1
Router(config-keychain-key)# key-string EIGRP_ClassicKey789
Router(config-keychain-key)# exit
Router(config-keychain)# exit

! Step 2: Enable authentication on interface
Router(config)# interface gigabitethernet 0/1
Router(config-if)# description ** EIGRP Classic MD5 Auth **

! Enable MD5 authentication
Router(config-if)# ip authentication mode eigrp 100 md5

! Apply key chain
Router(config-if)# ip authentication key-chain eigrp 100 EIGRP-CLASSIC-KEY
Router(config-if)# exit

! Step 3: Configure EIGRP
Router(config)# router eigrp 100
Router(config-router)# network 10.0.0.0
Router(config-router)# network 192.168.4.0
Router(config-router)# no auto-summary
Router(config-router)# exit
```

---

### EIGRP Classic Key Rotation

```cisco
! ──────────────────────────────────────────────────────────
! EIGRP CLASSIC KEY ROTATION
! ──────────────────────────────────────────────────────────

Router(config)# key chain EIGRP-ROTATION
Router(config-keychain)# key 1
Router(config-keychain-key)# key-string OldEIGRPKey2024
Router(config-keychain-key)# accept-lifetime 00:00:00 Jan 1 2024 23:59:59 Dec 31 2025
Router(config-keychain-key)# send-lifetime 00:00:00 Jan 1 2024 23:59:59 Jun 30 2025
Router(config-keychain-key)# exit

Router(config-keychain)# key 2
Router(config-keychain-key)# key-string NewEIGRPKey2025
Router(config-keychain-key)# accept-lifetime 00:00:00 Jun 1 2025 infinite
Router(config-keychain-key)# send-lifetime 00:00:00 Jul 1 2025 infinite
Router(config-keychain-key)# exit
Router(config-keychain)# exit

! Apply to interface
Router(config)# interface gigabitethernet 0/1
Router(config-if)# ip authentication key-chain eigrp 100 EIGRP-ROTATION
```

---

### EIGRP Classic Verification

```cisco
! ──────────────────────────────────────────────────────────
! EIGRP CLASSIC AUTHENTICATION VERIFICATION
! ──────────────────────────────────────────────────────────

! Show EIGRP neighbors
Router# show ip eigrp neighbors
EIGRP-IPv4 Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.3.3.2                Gi0/1                    13 00:15:23    5   100  0  15

! Show EIGRP interfaces
Router# show ip eigrp interfaces detail gigabitethernet 0/1

EIGRP-IPv4 Interfaces for AS(100)
                        Xmit Queue   Mean   Pacing Time   Multicast    Pending
Interface        Peers  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi0/1              1        0/0         5       0/0           50           0
  Hello-interval is 5, Hold-time is 15
  Authentication mode is md5,  key-chain is "EIGRP-CLASSIC-KEY"  ← MD5 Auth

! Debug EIGRP authentication
Router# debug eigrp packets
EIGRP Packets debugging is on
    (UPDATE, REQUEST, QUERY, REPLY, HELLO, IPXSAP, PROBE, ACK, STUB, SIAQUERY, SIAREPLY)

*Jan 15 10:15:23.456: EIGRP: pkt key id = 1, authentication succeeded
```

---

## 🔐 EIGRP Named Mode Authentication

![EIGRP Named Authentication](EIGRP_Named_Authentication.png)

EIGRP Named mode supports **stronger authentication**:
- **MD5** (legacy compatibility)
- **HMAC-SHA-256** (recommended)

### HMAC-SHA-256 Configuration (Recommended)

```cisco
! ──────────────────────────────────────────────────────────
! EIGRP NAMED MODE - HMAC-SHA-256 AUTHENTICATION
! ──────────────────────────────────────────────────────────

! Step 1: Create Key Chain with SHA-256
Router(config)# key chain EIGRP-SHA-KEYCHAIN
Router(config-keychain)# key 1
Router(config-keychain-key)# key-string EIGRP_SHA256_SecureKey2025
Router(config-keychain-key)# cryptographic-algorithm hmac-sha-256
Router(config-keychain-key)# exit
Router(config-keychain)# exit

! Step 2: Configure EIGRP Named Mode
Router(config)# router eigrp SECURE-EIGRP
Router(config-router)# address-family ipv4 unicast autonomous-system 100

! Advertise networks
Router(config-router-af)# network 10.0.0.0
Router(config-router-af)# network 192.168.4.0

! Step 3: Apply authentication to interface
Router(config-router-af)# af-interface gigabitethernet 0/1
Router(config-router-af-interface)# description ** EIGRP Named SHA-256 Auth **

! Enable authentication with key chain
Router(config-router-af-interface)# authentication mode hmac-sha-256 EIGRP-SHA-KEYCHAIN
Router(config-router-af-interface)# exit

! Exit configuration
Router(config-router-af)# exit
Router(config-router)# exit
```

---

### EIGRP Named Mode MD5 (Legacy Compatibility)

```cisco
! ──────────────────────────────────────────────────────────
! EIGRP NAMED MODE - MD5 AUTHENTICATION
! ──────────────────────────────────────────────────────────

! Create key chain (no cryptographic-algorithm)
Router(config)# key chain EIGRP-MD5-KEYCHAIN
Router(config-keychain)# key 1
Router(config-keychain-key)# key-string EIGRP_MD5_Key
Router(config-keychain-key)# exit
Router(config-keychain)# exit

! Configure EIGRP Named Mode with MD5
Router(config)# router eigrp LEGACY-EIGRP
Router(config-router)# address-family ipv4 unicast autonomous-system 100
Router(config-router-af)# network 10.0.0.0
Router(config-router-af)# af-interface gigabitethernet 0/1

! Enable MD5 authentication
Router(config-router-af-interface)# authentication mode md5
Router(config-router-af-interface)# authentication key-chain EIGRP-MD5-KEYCHAIN
Router(config-router-af-interface)# exit
Router(config-router-af)# exit
Router(config-router)# exit
```

---

### EIGRP Named Mode with Key Rotation

```cisco
! ──────────────────────────────────────────────────────────
! EIGRP NAMED SHA-256 WITH KEY ROTATION
! ──────────────────────────────────────────────────────────

Router(config)# key chain EIGRP-SHA-ROTATION
Router(config-keychain)# key 1
Router(config-keychain-key)# key-string OldSHAKey2024
Router(config-keychain-key)# cryptographic-algorithm hmac-sha-256
Router(config-keychain-key)# send-lifetime 00:00:00 Jan 1 2024 23:59:59 Jun 30 2025
Router(config-keychain-key)# accept-lifetime 00:00:00 Jan 1 2024 23:59:59 Dec 31 2025
Router(config-keychain-key)# exit

Router(config-keychain)# key 2
Router(config-keychain-key)# key-string NewSHAKey2025
Router(config-keychain-key)# cryptographic-algorithm hmac-sha-256
Router(config-keychain-key)# send-lifetime 00:00:00 Jul 1 2025 infinite
Router(config-keychain-key)# accept-lifetime 00:00:00 Jun 1 2025 infinite
Router(config-keychain-key)# exit
Router(config-keychain)# exit

! Apply to EIGRP Named Mode
Router(config)# router eigrp SECURE-EIGRP
Router(config-router)# address-family ipv4 unicast autonomous-system 100
Router(config-router-af)# af-interface gigabitethernet 0/1
Router(config-router-af-interface)# authentication mode hmac-sha-256 EIGRP-SHA-ROTATION
```

---

### EIGRP Named Mode Verification

```cisco
! ──────────────────────────────────────────────────────────
! EIGRP NAMED MODE VERIFICATION
! ──────────────────────────────────────────────────────────

! Show EIGRP neighbors
Router# show eigrp address-family ipv4 neighbors
EIGRP-IPv4 VR(SECURE-EIGRP) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.3.3.2                Gi0/1                    12 00:25:45    4   100  0  25

! Show EIGRP interfaces with authentication details
Router# show eigrp address-family ipv4 interfaces detail gigabitethernet 0/1

EIGRP-IPv4 VR(SECURE-EIGRP) Address-Family Interfaces for AS(100)
                        Xmit Queue   Mean   Pacing Time   Multicast    Pending
Interface        Peers  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi0/1              1        0/0         4       0/0           50           0
  Hello-interval is 5, Hold-time is 15
  Authentication mode is hmac-sha-256, key-chain is "EIGRP-SHA-KEYCHAIN"  ← SHA-256

! Show key chain
Router# show key chain
Key-chain EIGRP-SHA-KEYCHAIN:
    key 1 -- text "EIGRP_SHA256_SecureKey2025"
        accept lifetime (always valid) - (always valid) [valid now]
        send lifetime (always valid) - (always valid) [valid now]
        cryptographic-algorithm HMAC-SHA-256

! Debug EIGRP packets
Router# debug eigrp packets
EIGRP Packets debugging is on

*Jan 15 10:30:12.789: EIGRP: pkt authentication succeeded (HMAC-SHA-256)
```

---

## 📚 Complete Command Reference

### RIP Commands

```cisco
! ──────────────────────────────────────────────────────────
! RIP AUTHENTICATION COMMANDS
! ──────────────────────────────────────────────────────────

! Enable RIP
router rip
  version 2
  network <network>
  no auto-summary
  passive-interface <interface>
  passive-interface default

! Interface authentication
interface <interface>
  ip rip authentication mode md5
  ip rip authentication key-chain <keychain-name>

! Key chain
key chain <keychain-name>
  key <key-id>
    key-string <password>
    accept-lifetime <start> <end>
    send-lifetime <start> <end>

! Verification
show ip protocols
show ip rip database
show key chain
debug ip rip
```

---

### OSPF Commands

```cisco
! ──────────────────────────────────────────────────────────
! OSPF AUTHENTICATION COMMANDS
! ──────────────────────────────────────────────────────────

! OSPF configuration
router ospf <process-id>
  network <network> <wildcard> area <area-id>
  area <area-id> authentication              ! Type 1 area-wide
  area <area-id> authentication message-digest ! Type 2 area-wide
  passive-interface <interface>
  passive-interface default

! Type 1: Plain Text (interface-level)
interface <interface>
  ip ospf authentication
  ip ospf authentication-key <password>

! Type 2: MD5 (interface-level)
interface <interface>
  ip ospf authentication message-digest
  ip ospf message-digest-key <key-id> md5 <password>

! Type 3: SHA with KeyChain
key chain <keychain-name>
  key <key-id>
    key-string <password>
    cryptographic-algorithm hmac-sha-256
    accept-lifetime <start> <end>
    send-lifetime <start> <end>

interface <interface>
  ip ospf authentication key-chain <keychain-name>

! Verification
show ip ospf
show ip ospf interface <interface>
show ip ospf neighbor
show key chain
debug ip ospf adj
debug ip ospf packet
```

---

### EIGRP Classic Commands

```cisco
! ──────────────────────────────────────────────────────────
! EIGRP CLASSIC AUTHENTICATION COMMANDS
! ──────────────────────────────────────────────────────────

! EIGRP Classic configuration
router eigrp <as-number>
  network <network>
  no auto-summary
  passive-interface <interface>
  passive-interface default

! Key chain
key chain <keychain-name>
  key <key-id>
    key-string <password>
    accept-lifetime <start> <end>
    send-lifetime <start> <end>

! Interface authentication
interface <interface>
  ip authentication mode eigrp <as-number> md5
  ip authentication key-chain eigrp <as-number> <keychain-name>

! Verification
show ip eigrp neighbors
show ip eigrp interfaces
show ip eigrp interfaces detail <interface>
show key chain
debug eigrp packets
```

---

### EIGRP Named Mode Commands

```cisco
! ──────────────────────────────────────────────────────────
! EIGRP NAMED MODE AUTHENTICATION COMMANDS
! ──────────────────────────────────────────────────────────

! Key chain with SHA-256
key chain <keychain-name>
  key <key-id>
    key-string <password>
    cryptographic-algorithm hmac-sha-256
    accept-lifetime <start> <end>
    send-lifetime <start> <end>

! EIGRP Named Mode configuration
router eigrp <name>
  address-family ipv4 unicast autonomous-system <as-number>
    network <network>
    
    ! Passive interface
    af-interface default
      passive-interface
    af-interface <interface>
      no passive-interface
    
    ! Authentication
    af-interface <interface>
      authentication mode hmac-sha-256 <keychain-name>
      ! OR
      authentication mode md5
      authentication key-chain <keychain-name>

! Verification
show eigrp address-family ipv4 neighbors
show eigrp address-family ipv4 interfaces
show eigrp address-family ipv4 interfaces detail <interface>
show key chain
debug eigrp packets
```

---

## 📝 Configuration Examples

### Example 1: Complete RIP Authentication

```cisco
! ──────────────────────────────────────────────────────────
! ROUTER R2 - RIP AUTHENTICATION CONFIGURATION
! ──────────────────────────────────────────────────────────

hostname R2

! Create key chain
key chain RIP-SECURE
  key 1
    key-string RIPv2_SecurePass123
    accept-lifetime 00:00:00 Jan 1 2025 infinite
    send-lifetime 00:00:00 Jan 1 2025 infinite

! Configure interface to R3
interface GigabitEthernet0/1
  description ** Link to R3 - RIP Authenticated **
  ip address 10.2.2.1 255.255.255.252
  ip rip authentication mode md5
  ip rip authentication key-chain RIP-SECURE
  no shutdown

! Configure RIP
router rip
  version 2
  network 10.0.0.0
  network 192.168.2.0
  passive-interface GigabitEthernet0/0
  no auto-summary
```

```cisco
! ──────────────────────────────────────────────────────────
! ROUTER R3 - RIP AUTHENTICATION CONFIGURATION
! ──────────────────────────────────────────────────────────

hostname R3

! Create MATCHING key chain
key chain RIP-SECURE
  key 1
    key-string RIPv2_SecurePass123
    accept-lifetime 00:00:00 Jan 1 2025 infinite
    send-lifetime 00:00:00 Jan 1 2025 infinite

! Configure interface to R2
interface GigabitEthernet0/1
  description ** Link to R2 - RIP Authenticated **
  ip address 10.2.2.2 255.255.255.252
  ip rip authentication mode md5
  ip rip authentication key-chain RIP-SECURE
  no shutdown

! Configure LAN interface (passive)
interface GigabitEthernet0/0
  description ** LAN - Passive Interface **
  ip address 192.168.3.1 255.255.255.0
  no shutdown

! Configure RIP
router rip
  version 2
  network 10.0.0.0
  network 192.168.3.0
  passive-interface GigabitEthernet0/0
  no auto-summary
```

---

### Example 2: Complete OSPF SHA Authentication

```cisco
! ──────────────────────────────────────────────────────────
! ROUTER R2 - OSPF SHA-256 AUTHENTICATION
! ──────────────────────────────────────────────────────────

hostname R2

! Create SHA-256 key chain
key chain OSPF-SHA256
  key 1
    key-string OSPF_SHA_SecureKey2025
    cryptographic-algorithm hmac-sha-256
    accept-lifetime 00:00:00 Jan 1 2025 infinite
    send-lifetime 00:00:00 Jan 1 2025 infinite

! Configure interface to R4
interface GigabitEthernet0/2
  description ** Link to R4 - OSPF SHA-256 Auth **
  ip address 10.3.3.1 255.255.255.252
  ip ospf authentication key-chain OSPF-SHA256
  ip ospf 1 area 0
  no shutdown

! Configure OSPF
router ospf 1
  router-id 2.2.2.2
  passive-interface GigabitEthernet0/0
  network 10.3.3.0 0.0.0.3 area 0
  network 192.168.2.0 0.0.0.255 area 0
```

```cisco
! ──────────────────────────────────────────────────────────
! ROUTER R4 - OSPF SHA-256 AUTHENTICATION
! ──────────────────────────────────────────────────────────

hostname R4

! Create MATCHING SHA-256 key chain
key chain OSPF-SHA256
  key 1
    key-string OSPF_SHA_SecureKey2025
    cryptographic-algorithm hmac-sha-256
    accept-lifetime 00:00:00 Jan 1 2025 infinite
    send-lifetime 00:00:00 Jan 1 2025 infinite

! Configure interface to R2
interface GigabitEthernet0/1
  description ** Link to R2 - OSPF SHA-256 Auth **
  ip address 10.3.3.2 255.255.255.252
  ip ospf authentication key-chain OSPF-SHA256
  ip ospf 1 area 0
  no shutdown

! Configure LAN interface (passive)
interface GigabitEthernet0/0
  description ** LAN - Passive Interface **
  ip address 192.168.4.1 255.255.255.0
  no shutdown

! Configure OSPF
router ospf 1
  router-id 4.4.4.4
  passive-interface GigabitEthernet0/0
  network 10.3.3.0 0.0.0.3 area 0
  network 192.168.4.0 0.0.0.255 area 0
```

---

### Example 3: Complete EIGRP Named Mode SHA-256

```cisco
! ──────────────────────────────────────────────────────────
! ROUTER R2 - EIGRP NAMED MODE SHA-256
! ──────────────────────────────────────────────────────────

hostname R2

! Create SHA-256 key chain
key chain EIGRP-SHA256
  key 1
    key-string EIGRP_SHA_Key2025
    cryptographic-algorithm hmac-sha-256
    accept-lifetime 00:00:00 Jan 1 2025 infinite
    send-lifetime 00:00:00 Jan 1 2025 infinite

! Configure EIGRP Named Mode
router eigrp SECURE-NETWORK
  address-family ipv4 unicast autonomous-system 100
    network 10.0.0.0
    network 192.168.2.0
    
    ! Passive interface
    af-interface GigabitEthernet0/0
      passive-interface
    
    ! Authentication on interface to R4
    af-interface GigabitEthernet0/2
      description ** Link to R4 - EIGRP SHA-256 **
      authentication mode hmac-sha-256 EIGRP-SHA256
      no passive-interface
    
    topology base
    exit-af-topology
  exit-address-family
```

```cisco
! ──────────────────────────────────────────────────────────
! ROUTER R4 - EIGRP NAMED MODE SHA-256
! ──────────────────────────────────────────────────────────

hostname R4

! Create MATCHING SHA-256 key chain
key chain EIGRP-SHA256
  key 1
    key-string EIGRP_SHA_Key2025
    cryptographic-algorithm hmac-sha-256
    accept-lifetime 00:00:00 Jan 1 2025 infinite
    send-lifetime 00:00:00 Jan 1 2025 infinite

! Configure EIGRP Named Mode
router eigrp SECURE-NETWORK
  address-family ipv4 unicast autonomous-system 100
    network 10.0.0.0
    network 192.168.4.0
    
    ! Passive interface
    af-interface GigabitEthernet0/0
      passive-interface
    
    ! Authentication on interface to R2
    af-interface GigabitEthernet0/1
      description ** Link to R2 - EIGRP SHA-256 **
      authentication mode hmac-sha-256 EIGRP-SHA256
      no passive-interface
    
    topology base
    exit-af-topology
  exit-address-family
```

---

## ✅ Verification and Troubleshooting

### Verification Checklist

```cisco
! ──────────────────────────────────────────────────────────
! COMPREHENSIVE VERIFICATION CHECKLIST
! ──────────────────────────────────────────────────────────

! 1. Verify routing protocol is running
show ip protocols

! 2. Verify neighbors are formed
show ip rip neighbors          ! RIP (if using unicast)
show ip ospf neighbor
show ip eigrp neighbors
show eigrp address-family ipv4 neighbors

! 3. Verify authentication is enabled
show ip ospf interface <interface>
show ip eigrp interfaces detail <interface>
show eigrp address-family ipv4 interfaces detail <interface>

! 4. Verify key chains
show key chain

! 5. Verify passive interfaces
show ip protocols | include Passive

! 6. Verify routes are being learned
show ip route rip
show ip route ospf
show ip route eigrp

! 7. Test connectivity
ping <remote-network>
traceroute <remote-network>
```

---

### Common Issues and Solutions

#### **Issue 1: Neighbors Not Forming**

**Symptoms:**
- No neighbor adjacencies
- Routes not learned
- Ping fails

**Diagnosis:**
```cisco
! Check if authentication is mismatched
show ip ospf interface gigabitethernet 0/1

! Look for:
! - "Authentication type mismatch"
! - "Authentication key mismatch"

! Debug authentication
debug ip ospf adj
debug eigrp packets

! Output will show:
! OSPF: Rcv pkt from 10.3.3.2 : Mismatched Authentication type
! EIGRP: pkt authentication failed
```

**Solution:**
```cisco
! Ensure BOTH routers have:
! 1. Same authentication type (MD5, SHA, etc.)
! 2. Same key-id
! 3. Same key-string (password)
! 4. Same cryptographic algorithm (if using SHA)

! Example fix:
Router(config)# key chain OSPF-SHA256
Router(config-keychain)# key 1
Router(config-keychain-key)# key-string CorrectPassword
Router(config-keychain-key)# cryptographic-algorithm hmac-sha-256
```

---

#### **Issue 2: Authentication Configured But Not Working**

**Symptoms:**
- Configuration looks correct
- Neighbors still not forming
- Debug shows "authentication failed"

**Diagnosis:**
```cisco
! Verify key chain is applied to interface
show running-config interface gigabitethernet 0/1

! Should show:
! ip ospf authentication key-chain <keychain>
! OR
! ip rip authentication key-chain <keychain>

! Verify key is active
show key chain

! Check for expired keys:
! send lifetime (expired) - [not valid now]
```

**Solution:**
```cisco
! Ensure key chain is applied correctly
interface gigabitethernet 0/1
  ip ospf authentication key-chain OSPF-SHA256

! Check key lifetimes
key chain OSPF-SHA256
  key 1
    accept-lifetime 00:00:00 Jan 1 2025 infinite
    send-lifetime 00:00:00 Jan 1 2025 infinite
```

---

#### **Issue 3: Passive Interface Blocking All Routes**

**Symptoms:**
- No routes learned from any neighbor
- All interfaces appear passive

**Diagnosis:**
```cisco
show ip protocols | include Passive

! If output shows:
! Passive Interface(s):
!   GigabitEthernet0/0
!   GigabitEthernet0/1  ← Should NOT be passive!
!   GigabitEthernet0/2

! Check if "passive-interface default" is configured
show running-config | section router
```

**Solution:**
```cisco
! Disable passive on routing interfaces
router ospf 1
  passive-interface default
  no passive-interface gigabitethernet 0/1
  no passive-interface gigabitethernet 0/2
```

---

#### **Issue 4: Key Rotation Causing Outage**

**Symptoms:**
- Neighbors drop during key change
- Temporary routing outage

**Solution (Proper Key Rotation):**
```cisco
! Step 1: Add NEW key alongside OLD key on BOTH routers
key chain OSPF-SHA256
  key 1
    key-string OldKey2024
  key 2
    key-string NewKey2025

! Step 2: Wait for convergence (both keys active)
! Verify neighbors stable

! Step 3: Remove old key from BOTH routers
key chain OSPF-SHA256
  no key 1
```

---

### Debugging Commands

```cisco
! ──────────────────────────────────────────────────────────
! DEBUGGING COMMANDS (Use with caution!)
! ──────────────────────────────────────────────────────────

! RIP debugging
debug ip rip
debug ip rip events
debug ip rip database

! OSPF debugging
debug ip ospf adj
debug ip ospf packet
debug ip ospf hello

! EIGRP debugging
debug eigrp packets
debug eigrp fsm
debug ip eigrp

! Key chain debugging
debug key-chain

! Disable all debugging
undebug all
! OR
no debug all
```

---

## 📋 Best Practices

### ✅ Authentication Best Practices

1. **Always use authentication on all routing protocols in production**
   ```cisco
   ! Use strongest available:
   ! - OSPF: SHA-256 (Type 3)
   ! - EIGRP Named: HMAC-SHA-256
   ! - RIP: MD5 (only option)
   ```

2. **Implement key rotation**
   ```cisco
   ! Use overlapping key lifetimes
   ! Old key accept: Jan 1 - Dec 31
   ! Old key send: Jan 1 - Jun 30
   ! New key accept: Jun 1 - infinite
   ! New key send: Jul 1 - infinite
   ```

3. **Use KeyChains for all protocols**
   - Easier management
   - Supports key rotation
   - Centralized configuration

4. **Document all passwords/keys**
   - Store in password manager
   - Include key-id mapping
   - Document rotation schedule

5. **Never use Type 1 (Plain Text) OSPF authentication**
   - Passwords visible in packet captures
   - Use Type 2 (MD5) minimum
   - Prefer Type 3 (SHA-256)

---

### ✅ Passive Interface Best Practices

1. **Use `passive-interface default`**
   ```cisco
   router ospf 1
     passive-interface default
     no passive-interface gi0/1
     no passive-interface gi0/2
   ```
   - Safer approach
   - Prevents accidental routing advertisements
   - Explicitly enable only routing interfaces

2. **Always make LAN interfaces passive**
   - User VLANs
   - Server subnets
   - Management networks

3. **Never make trunk/uplink passive**
   - Will break routing adjacencies
   - Causes routing failures

4. **Document passive interfaces**
   ```cisco
   interface gi0/0
     description ** LAN - PASSIVE INTERFACE **
   ```

---

### ✅ General Security Best Practices

1. **Defense in depth**
   - Authentication (prevents fake updates)
   - Passive interfaces (limits exposure)
   - Route filtering (validates routes)
   - GTSM/TTL security (prevents remote attacks)

2. **Regular audits**
   - Review authentication configs quarterly
   - Rotate keys annually
   - Verify passive interfaces monthly

3. **Monitoring**
   - Alert on neighbor flaps
   - Monitor authentication failures
   - Log configuration changes

4. **Change management**
   - Test key changes in lab first
   - Use maintenance windows
   - Have rollback plan

---

## 📚 CCNP SCOR Exam Topics

This lab covers the following **CCNP SCOR 350-701** exam objectives:

### 3.0 Network Security (20%)

#### 3.3 Configure and verify network infrastructure security methods

**Specifically:**
- ✅ **3.3.a Routing protocol authentication** ⭐ **HIGH PRIORITY**
  - RIP MD5
  - OSPF (Type 0, 1, 2, 3/SHA)
  - EIGRP MD5 and HMAC-SHA-256
- ✅ **3.3.b Passive interfaces**

---

### Exam Topic Breakdown

| Topic | Exam Weight | Lab Coverage | Importance |
|-------|-------------|--------------|------------|
| **RIP Authentication** | LOW | ✅ Complete | GOOD TO KNOW |
| **OSPF Authentication** | HIGH | ✅ Complete | CRITICAL |
| **EIGRP Authentication** | MEDIUM | ✅ Complete | IMPORTANT |
| **KeyChain Configuration** | MEDIUM | ✅ Complete | IMPORTANT |
| **Passive Interfaces** | MEDIUM | ✅ Complete | IMPORTANT |
| **Troubleshooting** | HIGH | ✅ Complete | CRITICAL |

---

### Exam Preparation Checklist

**Configuration Skills:**
- [ ] Configure RIP MD5 authentication
- [ ] Configure OSPF Type 1, 2, and 3 authentication
- [ ] Configure EIGRP Classic MD5 authentication
- [ ] Configure EIGRP Named HMAC-SHA-256
- [ ] Create KeyChains with key rotation
- [ ] Configure passive interfaces (all protocols)
- [ ] Troubleshoot authentication failures

**Verification Skills:**
- [ ] `show ip ospf interface`
- [ ] `show ip eigrp interfaces detail`
- [ ] `show key chain`
- [ ] `show ip protocols`
- [ ] `debug ip ospf adj`
- [ ] `debug eigrp packets`

**Conceptual Understanding:**
- [ ] Why authentication is needed
- [ ] Different authentication types (MD5 vs SHA)
- [ ] KeyChain operation and key rotation
- [ ] Passive interface behavior
- [ ] Security tradeoffs (Type 1 vs Type 2 vs Type 3)

---

## 🔒 Security Comparison Matrix

| Feature | RIP MD5 | OSPF Type 1 | OSPF Type 2 | OSPF Type 3 | EIGRP Classic MD5 | EIGRP Named SHA |
|---------|---------|-------------|-------------|-------------|-------------------|-----------------|
| **Algorithm** | MD5 | Plain Text | MD5 | SHA-256 | MD5 | HMAC-SHA-256 |
| **Security Level** | Medium | Very Low | Medium | High | Medium | High |
| **Key Length** | Any | 8 chars max | Any | Any | Any | Any |
| **Encryption** | Hash | None | Hash | Hash | Hash | Hash |
| **Sniffable** | No | Yes | No | No | No | No |
| **Key Rotation** | Yes (KeyChain) | No | Yes (multi-key) | Yes (KeyChain) | Yes (KeyChain) | Yes (KeyChain) |
| **Production Use** | ✅ Acceptable | ❌ Not Recommended | ✅ Acceptable | ✅ Recommended | ✅ Acceptable | ✅ Recommended |
| **Complexity** | Low | Very Low | Low | Medium | Medium | Medium |
| **IOS Requirement** | 12.x+ | 12.x+ | 12.x+ | 15.4+ | 12.x+ | 15.0+ |

---

## 💻 Lab Requirements

### Hardware Requirements

**Minimum:**
- 4x Cisco routers (1841, 2901, or higher)
- Console cables
- Ethernet cables

**Recommended:**
- 4x Cisco routers (2901, 4321, or ISR 4000 series)
- 2x Cisco switches (for LAN simulation)
- Serial or Ethernet connections between routers

---

### Software Requirements

**Cisco IOS:**
- Minimum: IOS 15.0 (for EIGRP Named + SHA)
- Recommended: IOS 15.4+ (for OSPF SHA)

**Features Required:**
- IP Base or higher
- Routing protocols (RIP, OSPF, EIGRP)
- Cryptographic features (for SHA)

**Verify IOS:**
```cisco
Router# show version
Cisco IOS Software, C2900 Software (C2900-UNIVERSALK9-M), Version 15.4(3)M2
```

---

### Virtualization Platforms

**Supported:**
- GNS3 (recommended)
- EVE-NG
- Cisco VIRL/CML
- Packet Tracer (limited authentication support)

---

## 📖 Additional Resources

### Official Cisco Documentation

- [Routing Protocol Authentication](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/configuration/xe-16/iro-xe-16-book/iro-cfg.html#GUID-F0F0C1E0-9F9E-4F9E-9F9E-F0F0C1E0F0F0)
- [OSPF Authentication](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13697-25.html)
- [EIGRP Authentication](https://www.cisco.com/c/en/us/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/82110-eigrp-authentication.html)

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
| **Time Required** | 6-8 hours |
| **SCOR Exam Relevance** | ⭐⭐⭐⭐⭐ (CRITICAL) |
| **Protocols Covered** | 3 (RIP, OSPF, EIGRP) |
| **Auth Types** | 7 (MD5, Type 0-3, Classic, Named) |

---

## ✅ Completion Checklist

### Setup
- [ ] Topology built
- [ ] IP addressing configured
- [ ] Basic routing verified

### RIP
- [ ] RIP configured
- [ ] MD5 authentication enabled
- [ ] KeyChain configured
- [ ] Passive interfaces set
- [ ] Neighbors verified

### OSPF
- [ ] OSPF configured
- [ ] Type 1 tested (then removed)
- [ ] Type 2 MD5 configured
- [ ] Type 3 SHA-256 configured
- [ ] KeyChain with rotation
- [ ] Passive interfaces set
- [ ] Neighbors verified

### EIGRP Classic
- [ ] EIGRP Classic configured
- [ ] MD5 authentication enabled
- [ ] KeyChain configured
- [ ] Passive interfaces set
- [ ] Neighbors verified

### EIGRP Named
- [ ] EIGRP Named configured
- [ ] HMAC-SHA-256 configured
- [ ] KeyChain with rotation
- [ ] Passive interfaces set
- [ ] Neighbors verified

### Verification
- [ ] All authentication verified
- [ ] All passive interfaces verified
- [ ] Routes learned correctly
- [ ] End-to-end connectivity
- [ ] Documentation completed

---

## 🎯 Key Takeaways

1. ✅ **Always authenticate routing protocols** in production
2. ✅ **Use strongest available** (SHA-256 > MD5 > Plain Text)
3. ✅ **KeyChains enable key rotation** without outages
4. ✅ **Passive interfaces** should be default on non-routing interfaces
5. ✅ **OSPF Type 3 (SHA)** is strongest OSPF authentication
6. ✅ **EIGRP Named HMAC-SHA-256** is strongest EIGRP authentication
7. ✅ **Test in lab** before production deployment
8. ✅ **Document all keys** and rotation schedules

---

**Good luck with your CCNP SCOR 350-701 exam! 🚀**
