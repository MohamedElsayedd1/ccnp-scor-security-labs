# CCNP SCOR 350-701 - AAA Privilege Levels & Telnet Security Lab

[![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-blue)](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)
[![License](https://img.shields.io/badge/License-Educational-green.svg)](LICENSE)
[![Lab Status](https://img.shields.io/badge/Lab-Verified-success.svg)](README.md)
[![Topic](https://img.shields.io/badge/Topic-AAA%20Security-red.svg)](README.md)

> **Complete guide to Cisco AAA (Authentication, Authorization, and Accounting) with privilege levels, command authorization, and Telnet security for CCNP Security SCOR 350-701 certification**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Topology](#lab-topology)
- [Lab Objectives](#lab-objectives)
- [Understanding Privilege Levels](#understanding-privilege-levels)
- [Understanding AAA](#understanding-aaa)
- [Step-by-Step Configuration](#step-by-step-configuration)
  - [User Creation](#step-1-create-users-with-privilege-levels)
  - [Privilege Level 2 Commands](#step-2-configure-privilege-level-2-commands)
  - [Privilege Level 5 Commands](#step-3-configure-privilege-level-5-commands)
  - [AAA Configuration](#step-4-configure-aaa)
  - [Telnet Security](#step-5-configure-telnet-security)
- [Verification and Testing](#verification-and-testing)
- [Complete Configuration Example](#complete-configuration-example)
- [Troubleshooting](#troubleshooting)
- [Security Best Practices](#security-best-practices)
- [CCNP SCOR Exam Topics](#ccnp-scor-exam-topics)
- [Additional Resources](#additional-resources)

---

## 🔍 Overview

This repository provides comprehensive hands-on labs for implementing **AAA (Authentication, Authorization, and Accounting)** with **custom privilege levels** and **Telnet security** features. These are critical security topics for the **Cisco CCNP Security SCOR 350-701** certification exam.

### What You'll Learn

✅ **Privilege levels** (0-15) and custom levels  
✅ **User creation** with specific privilege assignments  
✅ **Command authorization** per privilege level  
✅ **AAA new-model** configuration  
✅ **AAA authentication** for Telnet  
✅ **AAA authorization** for exec access  
✅ **Telnet security** and DNS enforcement  
✅ **VTY line** configuration and restrictions  

### Key Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| **Privilege Levels** | 0-15 access levels (15=full, 0=minimal) | Level 2, Level 5 |
| **AAA Authentication** | Who can log in? | Local username/password |
| **AAA Authorization** | What can they do? | Exec shell, commands |
| **Command Authorization** | Which commands per level | `show run` at level 2 |
| **Telnet Security** | Restrict access methods | Require DNS lookup |

---

## 🌐 Lab Topology

![Network Topology](topology.png)

### Topology Overview

```
┌────────────────────────────────────────────────────────────────┐
│              AAA Privilege Level Lab Topology                  │
└────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────┐
                    │  Management PC      │
                    │  192.168.1.100/24   │
                    │  (Telnet Client)    │
                    └──────────┬──────────┘
                               │
                               │ Telnet
                               │
                    ┌──────────┴──────────┐
                    │      Router         │
                    │  192.168.1.1/24     │
                    │  AAA Enabled        │
                    │                     │
                    │  Users:             │
                    │  - abeer (Level 2)  │
                    │  - malek (Level 5)  │
                    └─────────────────────┘

Network: 192.168.1.0/24
Telnet: Restricted to DNS lookup (no direct IP)
```

### Device Details

| Device | Role | IP Address | Users |
|--------|------|------------|-------|
| **Router** | AAA Server (local) | 192.168.1.1/24 | abeer, malek |
| **Management PC** | Telnet Client | 192.168.1.100/24 | N/A |

---

## 🎯 Lab Objectives

![Lab Objectives](objective.png)

### Primary Objectives

1. ✅ **Create user `abeer` with privilege level 2**
   - Password: YOUR_PASSWORD
   - Limited command access

2. ✅ **Create user `malek` with privilege level 5**
   - Password: YOUR_PASSWORD
   - Enhanced command access

3. ✅ **Configure Privilege Level 2 commands:**
   - `show running-config`
   - `show startup-config`
   - `write memory`
   - `configure terminal`
   - `hostname`

4. ✅ **Configure Privilege Level 5 commands:**
   - `ip route`
   - `router`
   - `network`
   - `interface`
   - `ip address`
   - `shutdown`
   - `telnet`
   - `ping`

5. ✅ **Configure AAA for Telnet:**
   - Authentication using local database
   - Authorization for exec access

6. ✅ **Restrict Telnet:**
   - Prevent direct IP Telnet
   - Require DNS/hostname lookup

### Success Criteria

- ✅ User `abeer` can only execute Level 2 commands
- ✅ User `malek` can execute Level 5 commands
- ✅ Telnet authentication via AAA works
- ✅ Direct IP Telnet is blocked (DNS required)
- ✅ Unauthorized commands are denied

---

## 🔐 Understanding Privilege Levels

### Cisco Privilege Levels (0-15)

```
┌────────────────────────────────────────────────────────────────┐
│              Cisco IOS Privilege Levels                        │
└────────────────────────────────────────────────────────────────┘

Level 15 (Privilege EXEC)
    ├─► Full administrative access
    ├─► All commands available
    └─► Default for `enable` mode

Level 1 (User EXEC)
    ├─► Basic monitoring
    ├─► Limited show commands
    └─► Default for console/VTY login

Level 0
    ├─► Minimal access
    └─► Logout, enable, help, disable

Custom Levels (2-14)
    ├─► User-defined command access
    ├─► Granular control
    └─► Our lab: Level 2 and Level 5
```

### Default Privilege Levels

| Level | Name | Default Commands | Typical Use |
|-------|------|------------------|-------------|
| **15** | Privileged EXEC | All commands | Administrator |
| **1** | User EXEC | Basic show, ping | Read-only user |
| **0** | Zero | Minimal (logout, enable) | Restricted |
| **2-14** | Custom | User-defined | Custom roles |

---

### Our Lab Privilege Levels

#### **Privilege Level 2 (User: abeer)**

**Role:** Basic Configuration Viewer

**Allowed Commands:**
```
┌────────────────────────────────────────────┐
│ Privilege Level 2 - Command Access        │
└────────────────────────────────────────────┘

EXEC Mode:
  ├─► show running-config
  ├─► show startup-config
  ├─► write memory
  └─► configure terminal (enter config mode)

Configuration Mode:
  └─► hostname (change hostname)

Use Case:
  - Junior admin
  - Backup operator
  - Configuration viewer
```

---

#### **Privilege Level 5 (User: malek)**

**Role:** Network Operator

**Allowed Commands:**
```
┌────────────────────────────────────────────┐
│ Privilege Level 5 - Command Access        │
└────────────────────────────────────────────┘

EXEC Mode:
  ├─► telnet
  └─► ping

Configuration Mode:
  ├─► ip route
  ├─► router (enter router config)
  ├─► interface (enter interface config)
  
Router Config Mode:
  └─► network

Interface Config Mode:
  ├─► ip address
  └─► shutdown

Use Case:
  - Network operator
  - Routing administrator
  - Troubleshooting engineer
```

---

## 🔒 Understanding AAA

### What is AAA?

**AAA (Authentication, Authorization, and Accounting)** provides centralized access control.

```
┌────────────────────────────────────────────────────────────────┐
│                    AAA Framework                               │
└────────────────────────────────────────────────────────────────┘

1. Authentication (Who are you?)
   ├─► Verify identity
   ├─► Username and password
   └─► Our lab: Local database

2. Authorization (What can you do?)
   ├─► Grant permissions
   ├─► Exec shell access
   ├─► Command access per privilege level
   └─► Our lab: Local privilege levels

3. Accounting (What did you do?)
   ├─► Log actions
   ├─► Audit trail
   └─► Not configured in this lab
```

### AAA Methods

| Method | Description | Our Lab |
|--------|-------------|---------|
| **Local** | Router local database | ✅ Used |
| **RADIUS** | Remote authentication server | ❌ Not used |
| **TACACS+** | Cisco remote authentication | ❌ Not used |
| **None** | No authentication | ❌ Not used |

---

## ⚙️ Step-by-Step Configuration

### Step 1: Create Users with Privilege Levels

```cisco
! ──────────────────────────────────────────────────────────
! CREATE USERS WITH PRIVILEGE LEVELS
! ──────────────────────────────────────────────────────────

Router(config)# username abeer privilege 2 password Abeer123!
!                        │          │               │
!                        │          │               └─ Password (use strong!)
!                        │          └───────────────── Privilege level 2
!                        └──────────────────────────── Username

Router(config)# username malek privilege 5 password Malek456!
!                        │          │               │
!                        │          │               └─ Password (use strong!)
!                        │          └───────────────── Privilege level 5
!                        └──────────────────────────── Username

! Verify users created
Router(config)# do show running-config | include username
username abeer privilege 2 password 7 <encrypted>
username malek privilege 5 password 7 <encrypted>
```

**Important Notes:**
- ⚠️ Replace `YOUR_PASSWORD` with strong passwords
- ✅ Use `secret` instead of `password` for better encryption:
  ```cisco
  username abeer privilege 2 secret Abeer123!
  username malek privilege 5 secret Malek456!
  ```
- 🔒 Passwords are type 7 (reversible) - consider `secret` for type 5/9

---

### Step 2: Configure Privilege Level 2 Commands

```cisco
! ──────────────────────────────────────────────────────────
! PRIVILEGE LEVEL 2 - COMMAND CONFIGURATION (User: abeer)
! ──────────────────────────────────────────────────────────

! EXEC mode commands
Router(config)# privilege exec level 2 show running-config
Router(config)# privilege exec level 2 show startup-config
Router(config)# privilege exec level 2 write memory
Router(config)# privilege exec level 2 configure terminal

! Configuration mode commands
Router(config)# privilege configure level 2 hostname

! Verify privilege level 2 commands
Router(config)# do show privilege
Current privilege level is 15
```

**Command Breakdown:**

| Command | Mode | Description |
|---------|------|-------------|
| `privilege exec level 2 show running-config` | EXEC | View running config |
| `privilege exec level 2 show startup-config` | EXEC | View startup config |
| `privilege exec level 2 write memory` | EXEC | Save config |
| `privilege exec level 2 configure terminal` | EXEC | Enter config mode |
| `privilege configure level 2 hostname` | Config | Change hostname |

---

### Step 3: Configure Privilege Level 5 Commands

```cisco
! ──────────────────────────────────────────────────────────
! PRIVILEGE LEVEL 5 - COMMAND CONFIGURATION (User: malek)
! ──────────────────────────────────────────────────────────

! Configuration mode commands
Router(config)# privilege configure level 5 ip route
Router(config)# privilege configure level 5 router
Router(config)# privilege configure level 5 interface

! Router configuration mode commands
Router(config)# privilege router level 5 network

! Interface configuration mode commands
Router(config)# privilege interface level 5 ip address
Router(config)# privilege interface level 5 shutdown

! EXEC mode commands
Router(config)# privilege exec level 5 telnet
Router(config)# privilege exec level 5 ping
```

**Command Breakdown:**

| Command | Mode | Description |
|---------|------|-------------|
| `privilege configure level 5 ip route` | Config | Configure static routes |
| `privilege configure level 5 router` | Config | Enter router config |
| `privilege router level 5 network` | Router | Advertise networks |
| `privilege configure level 5 interface` | Config | Enter interface config |
| `privilege interface level 5 ip address` | Interface | Set IP address |
| `privilege interface level 5 shutdown` | Interface | Shutdown interface |
| `privilege exec level 5 telnet` | EXEC | Telnet to other devices |
| `privilege exec level 5 ping` | EXEC | Ping test |

---

### Step 4: Configure AAA

```cisco
! ──────────────────────────────────────────────────────────
! AAA CONFIGURATION
! ──────────────────────────────────────────────────────────

! Enable AAA
Router(config)# aaa new-model

! Configure authentication for login (use local database)
Router(config)# aaa authentication login default local
!                                    │      │
!                                    │      └─ Method: local (router database)
!                                    └──────── List name: default (applies to all)

! Configure authorization for exec shell
Router(config)# aaa authorization exec default local
!                                  │    │      │
!                                  │    │      └─ Method: local
!                                  │    └──────── List name: default
!                                  └───────────── Type: exec (shell access)
```

**AAA Commands Explained:**

| Command | Purpose |
|---------|---------|
| `aaa new-model` | Enable AAA globally |
| `aaa authentication login default local` | Authenticate logins using local database |
| `aaa authorization exec default local` | Authorize exec access based on local privilege level |

---

### Step 5: Configure Telnet Security

#### **Part A: Apply AAA to VTY Lines**

```cisco
! ──────────────────────────────────────────────────────────
! TELNET SECURITY - VTY LINE CONFIGURATION
! ──────────────────────────────────────────────────────────

Router(config)# line vty 0 4
Router(config-line)# login authentication default
!                          │              │
!                          │              └─ Use "default" AAA list
!                          └──────────────── Authenticate on login

Router(config-line)# authorization exec default
!                              │    │
!                              │    └─ Use "default" AAA list
!                              └──────── Authorize exec access

Router(config-line)# transport input telnet
!                              │     │
!                              │     └─ Allow only Telnet
!                              └───────── Restrict input protocols

Router(config-line)# exit
```

---

#### **Part B: Prevent Direct IP Telnet (DNS Enforcement)**

```cisco
! ──────────────────────────────────────────────────────────
! RESTRICT TELNET TO DNS LOOKUP ONLY
! ──────────────────────────────────────────────────────────

! Enable domain lookup
Router(config)# ip domain-lookup

! Method 1: Transport preferred none (strict)
Router(config)# line vty 0 4
Router(config-line)# transport preferred none
!                              │        │
!                              │        └─ No preferred protocol (forces name resolution)
!                              └──────────── Transport preference
Router(config-line)# exit

! This prevents direct IP Telnet like:
!   telnet 192.168.1.1  ← Blocked
! 
! Only hostname works:
!   telnet router1      ← Allowed (requires DNS or host table)
```

**Alternative Method (ACL-based):**

```cisco
! Method 2: Use ACL to restrict source (optional)
Router(config)# access-list 10 permit 192.168.1.0 0.0.0.255
Router(config)# line vty 0 4
Router(config-line)# access-class 10 in
Router(config-line)# exit
```

---

## ✅ Verification and Testing

### Verification Commands

```cisco
! ──────────────────────────────────────────────────────────
! VERIFICATION COMMANDS
! ──────────────────────────────────────────────────────────

! 1. Verify users created
Router# show running-config | include username
username abeer privilege 2 secret 5 $1$...
username malek privilege 5 secret 5 $1$...

! 2. Verify AAA configuration
Router# show running-config | include aaa
aaa new-model
aaa authentication login default local
aaa authorization exec default local

! 3. Verify privilege level assignments
Router# show privilege
Current privilege level is 15

! 4. Verify VTY line configuration
Router# show line vty 0 4

! 5. Check who's logged in
Router# show users
    Line       User       Host(s)              Idle       Location
*  0 con 0    admin      idle                 00:00:00   
   2 vty 0    abeer      idle                 00:01:23   192.168.1.100

! 6. Test privilege level
Router# show privilege
Current privilege level is 2  ← When logged in as abeer
```

---

### Testing User Access

#### **Test 1: Login as User `abeer` (Level 2)**

```bash
# From Management PC
$ telnet router1

# Or if DNS not configured, use IP (will be blocked if strict):
$ telnet 192.168.1.1

# Login prompt:
Username: abeer
Password: Abeer123!

# Now at privilege level 2
Router> show privilege
Current privilege level is 2

# Test allowed commands:
Router> show running-config
! Should work ✅

Router> write memory
! Should work ✅

Router> configure terminal
Router(config)# hostname Test-Router
Test-Router(config)#
! Should work ✅

# Test denied commands:
Router> ping 8.8.8.8
% Invalid input detected at '^' marker.
! Should be denied ❌ (not at level 5)

Router> enable
Password: <enter enable password>
Router#
! If enable password set, can escalate to level 15
```

---

#### **Test 2: Login as User `malek` (Level 5)**

```bash
# From Management PC
$ telnet router1

Username: malek
Password: Malek456!

# Now at privilege level 5
Router> show privilege
Current privilege level is 5

# Test allowed commands:
Router> ping 8.8.8.8
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 8.8.8.8, timeout is 2 seconds:
!!!!!
! Should work ✅

Router> telnet 192.168.1.10
! Should work ✅

Router> configure terminal
Router(config)# ip route 10.0.0.0 255.0.0.0 192.168.1.254
! Should work ✅

Router(config)# interface gigabitethernet 0/1
Router(config-if)# ip address 10.1.1.1 255.255.255.0
! Should work ✅

# Test denied commands:
Router> show running-config
% Invalid input detected at '^' marker.
! Should be denied ❌ (only at level 2, not inherited)
```

---

#### **Test 3: Direct IP Telnet (Should Fail)**

```bash
# With "transport preferred none" configured:
$ telnet 192.168.1.1

# Expected result:
Trying 192.168.1.1...
% Preferred transport is none
Connection refused

# Only hostname works:
$ telnet router1
Username: abeer
Password: Abeer123!
Router>
# Success! ✅
```

---

## 📝 Complete Configuration Example

```cisco
! ──────────────────────────────────────────────────────────
! COMPLETE AAA PRIVILEGE LEVEL CONFIGURATION
! ──────────────────────────────────────────────────────────

hostname Router

! ============================================================
! STEP 1: CREATE USERS
! ============================================================

username abeer privilege 2 secret Abeer123!
username malek privilege 5 secret Malek456!

! ============================================================
! STEP 2: PRIVILEGE LEVEL 2 COMMANDS (User: abeer)
! ============================================================

! EXEC mode
privilege exec level 2 show running-config
privilege exec level 2 show startup-config
privilege exec level 2 write memory
privilege exec level 2 configure terminal

! Configuration mode
privilege configure level 2 hostname

! ============================================================
! STEP 3: PRIVILEGE LEVEL 5 COMMANDS (User: malek)
! ============================================================

! Configuration mode
privilege configure level 5 ip route
privilege configure level 5 router
privilege configure level 5 interface

! Router configuration mode
privilege router level 5 network

! Interface configuration mode
privilege interface level 5 ip address
privilege interface level 5 shutdown

! EXEC mode
privilege exec level 5 telnet
privilege exec level 5 ping

! ============================================================
! STEP 4: AAA CONFIGURATION
! ============================================================

aaa new-model
aaa authentication login default local
aaa authorization exec default local

! ============================================================
! STEP 5: TELNET SECURITY
! ============================================================

! Enable domain lookup
ip domain-lookup

! Configure VTY lines
line vty 0 4
 login authentication default
 authorization exec default
 transport input telnet
 transport preferred none
 exit

! ============================================================
! OPTIONAL: ENABLE PASSWORD FOR PRIVILEGE ESCALATION
! ============================================================

enable secret EnablePass123!

! ============================================================
! SAVE CONFIGURATION
! ============================================================

end
write memory
```

---

## 🔍 Troubleshooting

### Common Issues and Solutions

#### **Issue 1: Cannot Login via Telnet**

**Symptoms:**
- Telnet connection refused
- "Login failed" message

**Diagnosis:**
```cisco
! Check if AAA is enabled
Router# show running-config | include aaa
! Should show:
! aaa new-model

! Check VTY line configuration
Router# show line vty 0 4
! Verify authentication and authorization applied

! Check user database
Router# show running-config | include username
```

**Solutions:**
```cisco
! Ensure AAA is enabled
Router(config)# aaa new-model

! Verify VTY lines
Router(config)# line vty 0 4
Router(config-line)# login authentication default
Router(config-line)# authorization exec default

! Verify users exist
Router# show users
```

---

#### **Issue 2: User Has Wrong Privilege Level**

**Symptoms:**
- User can't execute expected commands
- Commands return "Invalid input"

**Diagnosis:**
```cisco
! Login as user and check privilege
Router> show privilege
Current privilege level is 1  ← Should be 2 or 5!

! Verify user privilege assignment
Router# show running-config | include username
username abeer privilege 2 secret ...
```

**Solution:**
```cisco
! Re-create user with correct privilege
Router(config)# no username abeer
Router(config)# username abeer privilege 2 secret Abeer123!
```

---

#### **Issue 3: Commands Not Available at Custom Privilege Level**

**Symptoms:**
- Command configured but not working at privilege level

**Diagnosis:**
```cisco
! Check privilege configuration
Router# show running-config | include privilege

! Verify command syntax
privilege exec level 2 show running-config
```

**Solution:**
```cisco
! Ensure correct mode specified
! For EXEC commands:
privilege exec level 2 <command>

! For configuration commands:
privilege configure level 2 <command>

! For router config:
privilege router level 5 <command>

! For interface config:
privilege interface level 5 <command>
```

---

#### **Issue 4: Direct IP Telnet Still Works**

**Symptoms:**
- Can Telnet using IP despite restrictions

**Diagnosis:**
```cisco
! Check transport preferred
Router# show line vty 0 4 | include preferred
Preferred transport is none  ← Should show this
```

**Solution:**
```cisco
! Re-apply transport preferred
Router(config)# line vty 0 4
Router(config-line)# transport preferred none
Router(config-line)# exit
```

---

#### **Issue 5: AAA Not Working**

**Symptoms:**
- Login works but privilege level ignored
- Users have full access

**Diagnosis:**
```cisco
! Check AAA authorization
Router# show running-config | include aaa authorization
! Should show:
! aaa authorization exec default local

! Check if applied to VTY
Router# show line vty 0 4
! Should show:
! Authorization EXEC is default
```

**Solution:**
```cisco
! Add authorization
Router(config)# aaa authorization exec default local

! Apply to VTY lines
Router(config)# line vty 0 4
Router(config-line)# authorization exec default
```

---

## 📋 Security Best Practices

### ✅ User Account Security

1. **Use strong passwords**
   ```cisco
   ! Bad:
   username admin password admin
   
   ! Good:
   username admin secret C0mpl3x!Pass#2025
   ```

2. **Use `secret` instead of `password`**
   ```cisco
   ! Type 7 (weak, reversible):
   username user1 password mypass
   
   ! Type 5/9 (strong, hashed):
   username user1 secret mypass
   ```

3. **Limit user accounts**
   - Only create necessary users
   - Delete unused accounts
   - Regular audit

4. **Use external AAA server for production**
   ```cisco
   ! For production, use TACACS+ or RADIUS
   tacacs-server host 192.168.1.50
   aaa authentication login default group tacacs+ local
   ```

---

### ✅ Privilege Level Security

1. **Principle of least privilege**
   - Give minimum access needed
   - Start low, increase as needed

2. **Document privilege assignments**
   ```
   Level 2: Help Desk (view-only)
   Level 5: NOC Engineer (routing)
   Level 10: Senior Engineer (interfaces)
   Level 15: Administrator (full access)
   ```

3. **Regularly review command assignments**
   ```cisco
   show running-config | include privilege
   ```

4. **Enable password for escalation**
   ```cisco
   enable secret StrongEnablePass!
   ```

---

### ✅ Telnet Security (Better: Use SSH!)

**⚠️ Telnet transmits passwords in clear text!**

**Recommended: Replace Telnet with SSH**

```cisco
! Enable SSH (recommended over Telnet)
Router(config)# ip domain-name example.com
Router(config)# crypto key generate rsa
The name for the keys will be: Router.example.com
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 2048

Router(config)# ip ssh version 2

! Update VTY lines for SSH only
Router(config)# line vty 0 4
Router(config-line)# transport input ssh
Router(config-line)# exit
```

**If Telnet is required:**
1. ✅ Use on isolated management network only
2. ✅ Apply ACLs to restrict source IPs
3. ✅ Enable logging
4. ✅ Monitor for suspicious activity

---

### ✅ AAA Best Practices

1. **Always use AAA in production**
   ```cisco
   aaa new-model
   aaa authentication login default group tacacs+ local
   aaa authorization exec default group tacacs+ local
   aaa accounting exec default start-stop group tacacs+
   ```

2. **Enable accounting (logging)**
   ```cisco
   aaa accounting exec default start-stop group tacacs+
   aaa accounting commands 15 default start-stop group tacacs+
   ```

3. **Fallback to local**
   ```cisco
   ! If TACACS+ fails, use local database
   aaa authentication login default group tacacs+ local
   ```

4. **Test before production**
   - Test in lab first
   - Keep console access
   - Have rollback plan

---

## 📚 CCNP SCOR Exam Topics

This lab covers the following **CCNP SCOR 350-701** exam objectives:

### 2.0 Security Protocols and Concepts (25%)

#### 2.5 Describe identity management and secure network access

**Specifically:**
- ✅ **2.5.a AAA (Authentication, Authorization, Accounting)** ⭐ **HIGH PRIORITY**

---

### Exam Topic Breakdown

| Topic | Exam Weight | Lab Coverage | Importance |
|-------|-------------|--------------|------------|
| **Privilege Levels** | HIGH | ✅ Complete | CRITICAL |
| **AAA new-model** | HIGH | ✅ Complete | CRITICAL |
| **AAA Authentication** | HIGH | ✅ Complete | CRITICAL |
| **AAA Authorization** | HIGH | ✅ Complete | CRITICAL |
| **Command Authorization** | MEDIUM | ✅ Complete | IMPORTANT |
| **VTY Security** | MEDIUM | ✅ Complete | IMPORTANT |
| **Local AAA** | MEDIUM | ✅ Complete | IMPORTANT |

---

### Exam Preparation Checklist

**Configuration Skills:**
- [ ] Create users with privilege levels
- [ ] Assign commands to privilege levels
- [ ] Enable AAA new-model
- [ ] Configure AAA authentication
- [ ] Configure AAA authorization
- [ ] Apply AAA to VTY lines
- [ ] Secure Telnet access

**Verification Skills:**
- [ ] `show privilege`
- [ ] `show users`
- [ ] `show running-config | include aaa`
- [ ] `show running-config | include privilege`
- [ ] `show line vty 0 4`

**Conceptual Understanding:**
- [ ] Privilege levels 0-15
- [ ] AAA authentication vs authorization
- [ ] Local vs RADIUS vs TACACS+
- [ ] Command authorization per privilege level
- [ ] VTY line security

---

## 📖 Additional Resources

### Official Cisco Documentation

- [AAA Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/security/a1/sec-a1-cr-book/sec-cr-a1.html)
- [Privilege Levels Guide](https://www.cisco.com/c/en/us/support/docs/security-vpn/remote-authentication-dial-user-service-radius/13860-priv-levels.html)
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
| **Difficulty** | Intermediate |
| **Time Required** | 2-4 hours |
| **SCOR Exam Relevance** | ⭐⭐⭐⭐⭐ (CRITICAL) |
| **Users Created** | 2 (abeer, malek) |
| **Privilege Levels** | 2 (Level 2, Level 5) |

---

## ✅ Completion Checklist

### User Creation
- [ ] User `abeer` created with privilege level 2
- [ ] User `malek` created with privilege level 5
- [ ] Strong passwords configured

### Privilege Level 2 (abeer)
- [ ] `show running-config` assigned
- [ ] `show startup-config` assigned
- [ ] `write memory` assigned
- [ ] `configure terminal` assigned
- [ ] `hostname` assigned

### Privilege Level 5 (malek)
- [ ] `ip route` assigned
- [ ] `router` assigned
- [ ] `network` assigned
- [ ] `interface` assigned
- [ ] `ip address` assigned
- [ ] `shutdown` assigned
- [ ] `telnet` assigned
- [ ] `ping` assigned

### AAA Configuration
- [ ] `aaa new-model` enabled
- [ ] AAA authentication configured
- [ ] AAA authorization configured
- [ ] Applied to VTY lines

### Telnet Security
- [ ] VTY lines configured
- [ ] `transport input telnet` set
- [ ] `transport preferred none` set
- [ ] DNS lookup enabled
- [ ] Direct IP Telnet blocked

### Testing
- [ ] User `abeer` login tested
- [ ] User `malek` login tested
- [ ] Command access verified
- [ ] Direct IP Telnet blocked
- [ ] Hostname Telnet works

---

## 🎯 Key Takeaways

1. ✅ **Privilege levels 0-15** - Custom levels provide granular access control
2. ✅ **AAA separates** authentication, authorization, and accounting
3. ✅ **Local AAA** uses router database (production should use RADIUS/TACACS+)
4. ✅ **Command authorization** requires privilege configuration per command
5. ✅ **VTY security** controls remote access methods
6. ✅ **Transport preferred none** enforces DNS/hostname for Telnet
7. ✅ **Use SSH instead of Telnet** in production (security!)
8. ✅ **Privilege levels do NOT inherit** - must explicitly assign commands

---

**Good luck with your CCNP SCOR 350-701 exam! 🚀**
