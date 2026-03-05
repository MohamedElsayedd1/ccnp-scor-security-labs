# CCNP SCOR 350-701 - Role-Based Access Control (RBAC) with Parser Views

[![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-blue)](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)
[![License](https://img.shields.io/badge/License-Educational-green.svg)](LICENSE)
[![Lab Status](https://img.shields.io/badge/Lab-Verified-success.svg)](README.md)
[![Topic](https://img.shields.io/badge/Topic-RBAC%20Security-purple.svg)](README.md)

> **Advanced guide to Cisco Role-Based Access Control (RBAC) using Parser Views for granular command-level authorization - CCNP Security SCOR 350-701 certification**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Understanding Parser Views](#understanding-parser-views)
- [Lab Objectives](#lab-objectives)
- [RBAC Concepts](#rbac-concepts)
- [Step-by-Step Configuration](#step-by-step-configuration)
  - [Enable AAA and Root View](#step-0-enable-aaa-and-root-view)
  - [Create TOOLS View](#step-1-create-tools-view)
  - [Create ROUTING View](#step-2-create-routing-view)
  - [Create VPN View](#step-3-create-vpn-view)
  - [Create SUPER_ADMIN Super View](#step-4-create-super_admin-super-view)
  - [Create User Abeer](#step-5-create-user-abeer)
  - [Delete Super View](#step-6-delete-super-view)
- [Verification and Testing](#verification-and-testing)
- [Complete Configuration Example](#complete-configuration-example)
- [Troubleshooting](#troubleshooting)
- [Security Best Practices](#security-best-practices)
- [CCNP SCOR Exam Topics](#ccnp-scor-exam-topics)
- [Additional Resources](#additional-resources)

---

## 🔍 Overview

![RBAC Overview](RBAC.png)

This repository provides comprehensive hands-on labs for implementing **RBAC (Role-Based Access Control)** using **Cisco Parser Views**. Parser Views provide **command-level authorization** beyond traditional privilege levels, critical for the **Cisco CCNP Security SCOR 350-701** certification exam.

### What You'll Learn

✅ **Parser Views** - Command-level access control  
✅ **View creation** and password protection  
✅ **Command inclusion** (include/exclude)  
✅ **Super Views** - Combining multiple views  
✅ **User-to-view assignment**  
✅ **View management** and deletion  
✅ **Root view** access and privileges  
✅ **RBAC best practices** for production  

### Key Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| **Parser View** | Custom command set | TOOLS, ROUTING, VPN |
| **Root View** | Administrator view | Full access to create views |
| **Super View** | Combines multiple views | SUPER_ADMIN |
| **View Password** | Authentication for view | Separate from enable password |
| **Command Authorization** | Granular command control | Only `ping`, not `configure` |

---

## 🎯 Lab Objectives

![Lab Objectives](objective.png)

### Objectives List

1. ✅ **Create View "TOOLS"**
   - Include: `ping`, `telnet`, `traceroute`
   - Include: `show running-config interface FastEthernet1/0`
   - Include: `show ip interface brief`

2. ✅ **Create View "ROUTING"**
   - Include: All routing-related commands
   - Include: `router` commands
   - Include: `ip route` commands
   - Include: `show ip route`

3. ✅ **Create View "VPN"**
   - Include: All `crypto` commands
   - Include: All `show crypto` commands

4. ✅ **Create Super View "SUPER_ADMIN"**
   - Combine TOOLS, ROUTING, and VPN views
   - Provide comprehensive access

5. ✅ **User Assignment**
   - Create user "Abeer"
   - Assign to SUPER_ADMIN view

6. ✅ **Cleanup**
   - Delete SUPER_ADMIN super view
   - Ensure original views (TOOLS, ROUTING, VPN) remain intact

---

## 🔐 Understanding Parser Views

### What are Parser Views?

**Parser Views** provide **Role-Based CLI Access** by restricting which commands a user can execute, regardless of privilege level.

```
┌────────────────────────────────────────────────────────────────┐
│              Parser View Architecture                          │
└────────────────────────────────────────────────────────────────┘

Traditional Privilege Levels:
    ├─► Level 15: All commands
    ├─► Level 1: Basic show commands
    └─► Problem: Not granular enough

Parser Views (RBAC):
    ├─► TOOLS View: ping, telnet, traceroute
    ├─► ROUTING View: router, ip route
    ├─► VPN View: crypto commands
    └─► SUPER_ADMIN: Combines all views

Benefit: Precise control over WHICH commands, not just access levels
```

### Parser View Types

| Type | Description | Example |
|------|-------------|---------|
| **CLI View** | Standard view with specific commands | TOOLS, ROUTING, VPN |
| **Super View** | Combines multiple CLI views | SUPER_ADMIN |
| **Root View** | Administrative view for creating views | Default admin view |

---

### Parser Views vs Privilege Levels

| Feature | Privilege Levels | Parser Views |
|---------|------------------|--------------|
| **Granularity** | Coarse (0-15) | Fine (per command) |
| **Command Control** | By level | Explicit inclusion |
| **Flexibility** | Limited | High |
| **Complexity** | Low | Medium |
| **Best For** | Simple scenarios | Role-based access |
| **CCNP Relevance** | Important | Critical (RBAC) |

**Example Comparison:**

```
Privilege Level 5:
  ├─► Gets ALL commands assigned to level 5
  └─► Cannot control individual commands

Parser View "TOOLS":
  ├─► Gets ONLY: ping, telnet, traceroute
  ├─► Explicitly defined
  └─► No other commands allowed
```

---

## 📚 RBAC Concepts

### Role-Based Access Control (RBAC)

**RBAC** assigns permissions based on **roles** rather than individual users.

```
┌────────────────────────────────────────────────────────────────┐
│                    RBAC Model                                  │
└────────────────────────────────────────────────────────────────┘

Users           Roles (Views)         Permissions (Commands)
──────          ──────────────        ────────────────────────

Abeer    ──►    SUPER_ADMIN    ──►    TOOLS Commands
                (Super View)    ──►    ROUTING Commands
                                ──►    VPN Commands

John     ──►    TOOLS          ──►    ping, telnet, traceroute
                (CLI View)

Sarah    ──►    ROUTING        ──►    router, ip route commands
                (CLI View)

Benefits:
  ✅ Scalable: Assign roles, not individual permissions
  ✅ Maintainable: Change role definition once
  ✅ Secure: Least privilege principle
  ✅ Auditable: Clear role assignments
```

---

## ⚙️ Step-by-Step Configuration

### Step 0: Enable AAA and Root View

**Before creating views, AAA must be enabled and root view accessed.**

```cisco
! ──────────────────────────────────────────────────────────
! PREREQUISITE: ENABLE AAA AND ACCESS ROOT VIEW
! ──────────────────────────────────────────────────────────

Router(config)# aaa new-model

! Exit to enable mode
Router(config)# exit

! Enable root view (administrative view)
Router# enable view
Password: <enable-secret-password>

! You are now in root view
*Jan 15 10:30:45.123: %PARSER-6-VIEW_SWITCH: successfully set to view 'root'.

Router# show parser view
Current view is 'root'
```

**Important:**
- ✅ `aaa new-model` **MUST** be enabled first
- ✅ Must be in **root view** to create/modify views
- ✅ Root view password = enable secret password

---

### Step 1: Create TOOLS View

![TOOLS Commands](TOOLS_commands.png)

```cisco
! ──────────────────────────────────────────────────────────
! CREATE TOOLS VIEW
! ──────────────────────────────────────────────────────────

! Ensure you're in root view
Router# enable view
Router# show parser view
Current view is 'root'

! Enter configuration mode
Router# configure terminal

! Create TOOLS view
Router(config)# parser view TOOLS
Router(config-view)# 

! Set view password
Router(config-view)# secret ToolsPass123!
! OR
Router(config-view)# password ToolsPass123!

! Include ping command
Router(config-view)# commands exec include ping

! Include telnet command
Router(config-view)# commands exec include telnet

! Include traceroute command
Router(config-view)# commands exec include traceroute

! Include show running-config for specific interface
Router(config-view)# commands exec include show running-config interface FastEthernet1/0

! Include show ip interface brief
Router(config-view)# commands exec include show ip interface brief

! Exit view configuration
Router(config-view)# exit
Router(config)# exit
```

**Command Breakdown:**

| Command | Purpose |
|---------|---------|
| `parser view TOOLS` | Create view named "TOOLS" |
| `secret ToolsPass123!` | Set view password (hashed) |
| `commands exec include ping` | Allow `ping` command in EXEC mode |
| `commands exec include telnet` | Allow `telnet` command |
| `commands exec include traceroute` | Allow `traceroute` command |
| `commands exec include show running-config interface Fa1/0` | Allow specific show command |
| `commands exec include show ip interface brief` | Allow interface summary |

---

### Step 2: Create ROUTING View

![ROUTING Commands](ROUTING_commands.png)

```cisco
! ──────────────────────────────────────────────────────────
! CREATE ROUTING VIEW
! ──────────────────────────────────────────────────────────

! Ensure in root view
Router# enable view

Router# configure terminal

! Create ROUTING view
Router(config)# parser view ROUTING

! Set view password
Router(config-view)# secret RoutingPass456!

! Include ALL router commands (OSPF, EIGRP, BGP, RIP)
Router(config-view)# commands exec include all router
!                                       │    │
!                                       │    └─ Command
!                                       └────── "all" = all subcommands

! Include ALL ip route commands (static routing)
Router(config-view)# commands exec include all ip route

! Include show ip route (view routing table)
Router(config-view)# commands exec include show ip route

! Optional: Include configure terminal to enter config mode
Router(config-view)# commands exec include configure terminal

! Optional: Include configure mode commands
Router(config-view)# commands configure include router
Router(config-view)# commands configure include ip route

! Exit
Router(config-view)# exit
Router(config)# exit
```

**"all" Keyword:**
- ✅ `commands exec include all router` - Includes `router ospf`, `router eigrp`, `router bgp`, etc.
- ✅ `commands exec include all ip route` - Includes all variations of `ip route`

---

### Step 3: Create VPN View

![VPN Commands](VPN_commands.png)

```cisco
! ──────────────────────────────────────────────────────────
! CREATE VPN VIEW
! ──────────────────────────────────────────────────────────

! Ensure in root view
Router# enable view

Router# configure terminal

! Create VPN view
Router(config)# parser view VPN

! Set view password
Router(config-view)# secret VpnPass789!

! Include ALL crypto commands
Router(config-view)# commands exec include all crypto
!                                       │    │
!                                       │    └─ crypto commands
!                                       └────── All variations

! Include ALL show crypto commands
Router(config-view)# commands exec include all show crypto

! Optional: Include configure terminal
Router(config-view)# commands exec include configure terminal

! Optional: Include crypto config commands
Router(config-view)# commands configure include all crypto

! Exit
Router(config-view)# exit
Router(config)# exit
```

**Crypto Commands Included:**
- ✅ `crypto isakmp policy`
- ✅ `crypto ipsec transform-set`
- ✅ `crypto map`
- ✅ `crypto key generate rsa`
- ✅ `show crypto isakmp sa`
- ✅ `show crypto ipsec sa`
- ✅ All other crypto-related commands

---

### Step 4: Create SUPER_ADMIN Super View

![Super View Commands](SUPERVIEW_commands.png)

```cisco
! ──────────────────────────────────────────────────────────
! CREATE SUPER_ADMIN SUPER VIEW
! ──────────────────────────────────────────────────────────

! Ensure in root view
Router# enable view

Router# configure terminal

! Create SUPER_ADMIN as a super view
Router(config)# parser view SUPER_ADMIN superview
!                                       │
!                                       └─ "superview" keyword

! Set super view password
Router(config-view)# secret SuperPass000!

! Add TOOLS view to super view
Router(config-view)# view TOOLS
!                        │
!                        └─ Existing view to include

! Add ROUTING view to super view
Router(config-view)# view ROUTING

! Add VPN view to super view
Router(config-view)# view VPN

! Exit
Router(config-view)# exit
Router(config)# exit
```

**Super View Characteristics:**
- ✅ **Combines multiple CLI views** into one
- ✅ **Inherits all commands** from member views
- ✅ User in SUPER_ADMIN can execute:
  - All TOOLS commands (ping, telnet, traceroute, show)
  - All ROUTING commands (router, ip route)
  - All VPN commands (crypto)
- ❌ **Cannot add commands directly** to super view
  - Must add via member views

---

### Step 5: Create User Abeer

![User Abeer](abeer_user.png)

```cisco
! ──────────────────────────────────────────────────────────
! CREATE USER AND ASSIGN TO SUPER VIEW
! ──────────────────────────────────────────────────────────

Router# configure terminal

! Create user "Abeer" and assign to SUPER_ADMIN view
Router(config)# username Abeer view SUPER_ADMIN secret AbeerPass2025!
!                        │     │    │                │
!                        │     │    │                └─ User password
!                        │     │    └──────────────────── View assignment
!                        │     └───────────────────────── "view" keyword
!                        └─────────────────────────────── Username

! Exit
Router(config)# exit

! Verify user creation
Router# show running-config | include username
username Abeer view SUPER_ADMIN secret 5 $1$...
```

**Important:**
- ✅ User **must** be assigned to a view (not a privilege level)
- ✅ View password and user password are **different**:
  - **View password**: To access the view (enable view TOOLS)
  - **User password**: To authenticate as user (login)
- ✅ When user "Abeer" logs in, automatically placed in SUPER_ADMIN view

---

### Step 6: Delete Super View

```cisco
! ──────────────────────────────────────────────────────────
! DELETE SUPER VIEW (CLEANUP)
! ──────────────────────────────────────────────────────────

! Ensure in root view
Router# enable view
Password: <enable-secret>

Router# configure terminal

! Delete SUPER_ADMIN super view
Router(config)# no parser view SUPER_ADMIN
!               │                │
!               │                └─ Super view name
!               └──────────────────── "no" removes view

! Exit
Router(config)# exit

! Verify deletion
Router# show parser view all

Views/SuperViews Present in System:
  -----
  View Name: TOOLS
  View Name: ROUTING
  View Name: VPN
  ! SUPER_ADMIN is gone ✅

! Verify original views remain
Router# show parser view
```

**Important:**
- ✅ Deleting super view does **NOT** delete member views
- ✅ TOOLS, ROUTING, and VPN views remain intact
- ✅ User "Abeer" will need reassignment (no longer valid view)

---

## ✅ Verification and Testing

### Verification Commands

```cisco
! ──────────────────────────────────────────────────────────
! VERIFICATION COMMANDS
! ──────────────────────────────────────────────────────────

! 1. List all views (from root view)
Router# show parser view all

Views/SuperViews Present in System:
  -----
  View Name: TOOLS
  View Name: ROUTING
  View Name: VPN
  View Name: SUPER_ADMIN
    *SuperView*
    View TOOLS is a member of SuperView SUPER_ADMIN
    View ROUTING is a member of SuperView SUPER_ADMIN
    View VPN is a member of SuperView SUPER_ADMIN

! 2. Check current view
Router# show parser view
Current view is 'root'

! 3. View specific view details
Router# enable view TOOLS
Password: <tools-password>

Router# show parser view
Current view is 'TOOLS'

! 4. List commands in current view
Router# ?
Exec commands:
  exit                 Exit from the EXEC
  ping                 Send echo messages
  telnet               Open a telnet connection
  traceroute           Trace route to destination
  show                 Show running system information

! 5. Check user configuration
Router# show running-config | include username
username Abeer view SUPER_ADMIN secret 5 $1$...

! 6. Test command access (in TOOLS view)
Router# ping 8.8.8.8
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 8.8.8.8, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5)

! 7. Test denied command (in TOOLS view)
Router# configure terminal
% Invalid input detected at '^' marker.
! ❌ Denied (not in TOOLS view)
```

---

### Testing User Access

#### **Test 1: Login as User Abeer**

```bash
# From client PC or console
$ ssh Abeer@192.168.1.1
# OR
$ telnet 192.168.1.1

Username: Abeer
Password: AbeerPass2025!

# User is automatically placed in SUPER_ADMIN view
Router> show parser view
Current view is 'SUPER_ADMIN'

# Test TOOLS commands (inherited from TOOLS view)
Router> ping 8.8.8.8
!!!!!
Success rate is 100 percent (5/5)  ✅

Router> telnet 192.168.1.10
Trying 192.168.1.10 ...  ✅

# Test ROUTING commands (inherited from ROUTING view)
Router> enable
Router# configure terminal
Router(config)# router ospf 1
Router(config-router)# network 10.0.0.0 0.255.255.255 area 0
✅ Works!

# Test VPN commands (inherited from VPN view)
Router# show crypto isakmp sa
✅ Works!

# Test non-included command
Router# show running-config
% Invalid input detected at '^' marker.
❌ Denied (not in SUPER_ADMIN's member views)
```

---

#### **Test 2: Switch Between Views**

```cisco
! Start in root view
Router# enable view
Password: <enable-secret>

Router# show parser view
Current view is 'root'

! Switch to TOOLS view
Router# enable view TOOLS
Password: ToolsPass123!

*Jan 15 10:30:45.123: %PARSER-6-VIEW_SWITCH: successfully set to view 'TOOLS'.

Router# show parser view
Current view is 'TOOLS'

! Test TOOLS commands
Router# ping 8.8.8.8
✅ Works

Router# telnet 192.168.1.10
✅ Works

! Test non-TOOLS command
Router# configure terminal
% Invalid input detected at '^' marker.
❌ Denied

! Switch to ROUTING view
Router# enable view ROUTING
Password: RoutingPass456!

Router# show parser view
Current view is 'ROUTING'

! Test ROUTING commands
Router# configure terminal
Router(config)# ip route 10.0.0.0 255.0.0.0 192.168.1.254
✅ Works

! Return to root view
Router# enable view
Password: <enable-secret>

Router# show parser view
Current view is 'root'
```

---

## 📝 Complete Configuration Example

```cisco
! ──────────────────────────────────────────────────────────
! COMPLETE PARSER VIEW CONFIGURATION
! ──────────────────────────────────────────────────────────

! ============================================================
! PREREQUISITE: ENABLE AAA
! ============================================================

Router(config)# aaa new-model

! ============================================================
! ACCESS ROOT VIEW
! ============================================================

Router# enable view
Password: <enable-secret-password>

! ============================================================
! CREATE TOOLS VIEW
! ============================================================

Router# configure terminal
Router(config)# parser view TOOLS
Router(config-view)# secret ToolsPass123!
Router(config-view)# commands exec include ping
Router(config-view)# commands exec include telnet
Router(config-view)# commands exec include traceroute
Router(config-view)# commands exec include show running-config interface FastEthernet1/0
Router(config-view)# commands exec include show ip interface brief
Router(config-view)# exit

! ============================================================
! CREATE ROUTING VIEW
! ============================================================

Router(config)# parser view ROUTING
Router(config-view)# secret RoutingPass456!
Router(config-view)# commands exec include all router
Router(config-view)# commands exec include all ip route
Router(config-view)# commands exec include show ip route
Router(config-view)# commands exec include configure terminal
Router(config-view)# commands configure include router
Router(config-view)# commands configure include ip route
Router(config-view)# exit

! ============================================================
! CREATE VPN VIEW
! ============================================================

Router(config)# parser view VPN
Router(config-view)# secret VpnPass789!
Router(config-view)# commands exec include all crypto
Router(config-view)# commands exec include all show crypto
Router(config-view)# commands exec include configure terminal
Router(config-view)# commands configure include all crypto
Router(config-view)# exit

! ============================================================
! CREATE SUPER_ADMIN SUPER VIEW
! ============================================================

Router(config)# parser view SUPER_ADMIN superview
Router(config-view)# secret SuperPass000!
Router(config-view)# view TOOLS
Router(config-view)# view ROUTING
Router(config-view)# view VPN
Router(config-view)# exit

! ============================================================
! CREATE USER AND ASSIGN TO SUPER VIEW
! ============================================================

Router(config)# username Abeer view SUPER_ADMIN secret AbeerPass2025!

! ============================================================
! VERIFICATION
! ============================================================

Router(config)# exit
Router# show parser view all

! ============================================================
! SAVE CONFIGURATION
! ============================================================

Router# copy running-config startup-config

! ============================================================
! OPTIONAL: DELETE SUPER VIEW (CLEANUP)
! ============================================================

Router# enable view
Router# configure terminal
Router(config)# no parser view SUPER_ADMIN
Router(config)# exit
```

---

## 🔍 Troubleshooting

### Common Issues and Solutions

#### **Issue 1: Cannot Create Views**

**Symptoms:**
- Error: "AAA must be configured"
- Cannot enter `parser view` command

**Diagnosis:**
```cisco
Router# show running-config | include aaa
! If no output, AAA is not enabled

Router# show parser view
% AAA must be configured.
```

**Solution:**
```cisco
! Enable AAA
Router(config)# aaa new-model

! Exit and enable root view
Router(config)# exit
Router# enable view
Password: <enable-secret>

! Now you can create views
Router# configure terminal
Router(config)# parser view TOOLS
```

---

#### **Issue 2: Not in Root View**

**Symptoms:**
- Cannot create/modify views
- Error: "Must be in root view"

**Diagnosis:**
```cisco
Router# show parser view
Current view is 'TOOLS'  ← Not root!
```

**Solution:**
```cisco
! Switch to root view
Router# enable view
Password: <enable-secret>

Router# show parser view
Current view is 'root'  ✅

! Now can create/modify views
```

---

#### **Issue 3: Command Not Working in View**

**Symptoms:**
- User in view cannot execute expected command
- "Invalid input detected"

**Diagnosis:**
```cisco
! Check which commands are in the view
Router# enable view TOOLS
Password: <tools-password>

Router# ?
Exec commands:
  exit                 Exit from the EXEC
  ping                 Send echo messages
  telnet               Open a telnet connection
  ! Missing command?
```

**Solution:**
```cisco
! Go to root view
Router# enable view

! Add missing command to view
Router# configure terminal
Router(config)# parser view TOOLS
Router(config-view)# commands exec include <missing-command>
Router(config-view)# exit
```

---

#### **Issue 4: Super View Not Combining Views**

**Symptoms:**
- Super view doesn't have expected commands
- Member view commands not accessible

**Diagnosis:**
```cisco
! Check super view membership
Router# show parser view all

View Name: SUPER_ADMIN
  *SuperView*
  ! Check if member views are listed
```

**Solution:**
```cisco
! Ensure member views are added
Router# enable view
Router# configure terminal
Router(config)# parser view SUPER_ADMIN superview
Router(config-view)# view TOOLS
Router(config-view)# view ROUTING
Router(config-view)# view VPN
Router(config-view)# exit
```

---

#### **Issue 5: User Cannot Login**

**Symptoms:**
- User "Abeer" cannot authenticate
- Login failed

**Diagnosis:**
```cisco
! Check user configuration
Router# show running-config | include username
! Should show:
! username Abeer view SUPER_ADMIN secret ...

! Verify view exists
Router# show parser view all
! Should list SUPER_ADMIN
```

**Solution:**
```cisco
! Re-create user
Router(config)# no username Abeer
Router(config)# username Abeer view SUPER_ADMIN secret AbeerPass2025!

! Verify view exists
Router# show parser view all
```

---

## 📋 Security Best Practices

### ✅ View Security

1. **Use strong view passwords**
   ```cisco
   ! Bad:
   parser view TOOLS
     password tools
   
   ! Good:
   parser view TOOLS
     secret T00ls!P@ss#2025
   ```

2. **Use `secret` instead of `password`**
   ```cisco
   ! Type 7 (weak, reversible):
   parser view TOOLS
     password mypass
   
   ! Type 5/9 (strong, hashed):
   parser view TOOLS
     secret mypass
   ```

3. **Principle of least privilege**
   - Only include necessary commands
   - Don't over-grant permissions
   - Regular review of view definitions

4. **Separate passwords**
   - View password ≠ User password
   - View password ≠ Enable password
   - Unique passwords for each view

---

### ✅ User Management

1. **Assign users to appropriate views**
   ```
   Junior Admin → TOOLS view
   Network Engineer → ROUTING view
   Security Engineer → VPN view
   Senior Admin → SUPER_ADMIN super view
   ```

2. **Regular user audits**
   ```cisco
   show running-config | include username
   ```

3. **Disable unused users**
   ```cisco
   no username <old-user>
   ```

4. **Strong password policy**
   - Minimum 12 characters
   - Uppercase, lowercase, numbers, symbols
   - No dictionary words

---

### ✅ Operational Best Practices

1. **Document view definitions**
   ```
   TOOLS View:
     - Purpose: Basic troubleshooting
     - Users: Help desk staff
     - Commands: ping, telnet, traceroute, show
   
   ROUTING View:
     - Purpose: Routing configuration
     - Users: Network engineers
     - Commands: router, ip route
   ```

2. **Test in lab first**
   - Don't create views directly in production
   - Test command access thoroughly
   - Verify user experience

3. **Backup view configuration**
   ```cisco
   show running-config | include parser view
   show running-config | include username
   ```

4. **Monitor view usage**
   ```cisco
   show users
   show parser view
   ```

5. **Regular reviews**
   - Quarterly review of views
   - Update as job roles change
   - Remove obsolete views

---

### ✅ Advanced Security

1. **Combine with AAA server**
   ```cisco
   ! Use TACACS+ for centralized management
   aaa authentication login default group tacacs+ local
   aaa authorization exec default group tacacs+ local
   ```

2. **Enable logging**
   ```cisco
   ! Log view switches
   archive
     log config
       logging enable
       notify syslog
   ```

3. **Restrict access to root view**
   - Limit who knows enable secret
   - Use TACACS+ for enable authentication

4. **Regular password rotation**
   - Change view passwords quarterly
   - Update user passwords monthly

---

## 📚 CCNP SCOR Exam Topics

This lab covers the following **CCNP SCOR 350-701** exam objectives:

### 2.0 Security Protocols and Concepts (25%)

#### 2.5 Describe identity management and secure network access

**Specifically:**
- ✅ **2.5.a Parser Views (RBAC)** ⭐ **HIGH PRIORITY**
- ✅ **2.5.b Role-Based Access Control** ⭐ **HIGH PRIORITY**

---

### Exam Topic Breakdown

| Topic | Exam Weight | Lab Coverage | Importance |
|-------|-------------|--------------|------------|
| **Parser Views** | HIGH | ✅ Complete | CRITICAL |
| **CLI Views** | HIGH | ✅ Complete | CRITICAL |
| **Super Views** | MEDIUM | ✅ Complete | IMPORTANT |
| **Root View** | MEDIUM | ✅ Complete | IMPORTANT |
| **Command Authorization** | HIGH | ✅ Complete | CRITICAL |
| **User-to-View Assignment** | HIGH | ✅ Complete | CRITICAL |
| **RBAC Concepts** | HIGH | ✅ Complete | CRITICAL |

---

### Exam Preparation Checklist

**Configuration Skills:**
- [ ] Enable AAA new-model
- [ ] Access root view
- [ ] Create CLI views
- [ ] Add commands to views (include/exclude)
- [ ] Create super views
- [ ] Assign users to views
- [ ] Delete views

**Verification Skills:**
- [ ] `show parser view`
- [ ] `show parser view all`
- [ ] `enable view <view-name>`
- [ ] `show running-config | include parser`
- [ ] Test command access per view

**Conceptual Understanding:**
- [ ] Parser views vs privilege levels
- [ ] CLI view vs super view vs root view
- [ ] RBAC principles
- [ ] Command authorization granularity
- [ ] View password vs user password

---

## 📖 Additional Resources

### Official Cisco Documentation

- [Parser Views Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_usr_aaa/configuration/xe-16/sec-usr-aaa-xe-16-book/sec-cfg-role-based-cli.html)
- [Role-Based CLI Access](https://www.cisco.com/c/en/us/support/docs/security-vpn/remote-authentication-dial-user-service-radius/82218-config-rbac.html)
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
| **Difficulty** | Advanced |
| **Time Required** | 3-5 hours |
| **SCOR Exam Relevance** | ⭐⭐⭐⭐⭐ (CRITICAL) |
| **Views Created** | 4 (3 CLI + 1 Super) |
| **Users Created** | 1 (Abeer) |

---

## ✅ Completion Checklist

### Prerequisites
- [ ] AAA new-model enabled
- [ ] Enable secret configured
- [ ] Root view accessible

### TOOLS View
- [ ] View created
- [ ] Password set
- [ ] `ping` included
- [ ] `telnet` included
- [ ] `traceroute` included
- [ ] `show running-config interface Fa1/0` included
- [ ] `show ip interface brief` included

### ROUTING View
- [ ] View created
- [ ] Password set
- [ ] All `router` commands included
- [ ] All `ip route` commands included
- [ ] `show ip route` included

### VPN View
- [ ] View created
- [ ] Password set
- [ ] All `crypto` commands included
- [ ] All `show crypto` commands included

### SUPER_ADMIN Super View
- [ ] Super view created
- [ ] Password set
- [ ] TOOLS view added
- [ ] ROUTING view added
- [ ] VPN view added

### User Assignment
- [ ] User "Abeer" created
- [ ] Assigned to SUPER_ADMIN view
- [ ] Password configured

### Testing
- [ ] Login as Abeer tested
- [ ] TOOLS commands verified
- [ ] ROUTING commands verified
- [ ] VPN commands verified
- [ ] Denied commands tested

### Cleanup
- [ ] SUPER_ADMIN deleted
- [ ] Original views verified intact
- [ ] Configuration saved

---

## 🎯 Key Takeaways

1. ✅ **Parser Views = RBAC** - Role-based CLI access
2. ✅ **AAA must be enabled** before creating views
3. ✅ **Root view required** to create/modify views
4. ✅ **CLI views** contain specific commands
5. ✅ **Super views** combine multiple CLI views
6. ✅ **"all" keyword** includes all command variations
7. ✅ **View password ≠ User password** - Different purposes
8. ✅ **More granular than privilege levels** - Per-command control
9. ✅ **Production: Use external AAA** (TACACS+/RADIUS)
10. ✅ **Delete super view ≠ Delete member views** - Members remain

---

**Good luck with your CCNP SCOR 350-701 exam! 🚀**
