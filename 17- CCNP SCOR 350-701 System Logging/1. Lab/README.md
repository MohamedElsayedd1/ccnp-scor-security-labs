# CCNP SCOR 350-701 - System Logging (Syslog) Configuration

[![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-blue)](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)
[![License](https://img.shields.io/badge/License-Educational-green.svg)](LICENSE)
[![Lab Status](https://img.shields.io/badge/Lab-Verified-success.svg)](README.md)
[![Topic](https://img.shields.io/badge/Topic-System%20Logging-orange.svg)](README.md)

> **Complete guide to Cisco System Logging (Syslog) configuration covering console, monitor (VTY/AUX), buffer, flash, and remote syslog server for CCNP Security SCOR 350-701 certification**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Topology](#lab-topology)
- [Understanding Cisco Logging](#understanding-cisco-logging)
- [Logging Severity Levels](#logging-severity-levels)
- [Logging Destinations](#logging-destinations)
  - [Console Logging](#console-logging)
  - [Monitor Logging (VTY/AUX)](#monitor-logging-vtyaux)
  - [Buffer Logging (Memory)](#buffer-logging-memory)
  - [Flash Logging](#flash-logging)
  - [Syslog Server Logging](#syslog-server-logging)
- [Complete Configuration Guide](#complete-configuration-guide)
- [Configuration Examples](#configuration-examples)
- [Verification Commands](#verification-commands)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [CCNP SCOR Exam Topics](#ccnp-scor-exam-topics)
- [Additional Resources](#additional-resources)

---

## 🔍 Overview

This repository provides comprehensive hands-on labs for implementing **Cisco System Logging (Syslog)** across all destinations. Proper logging is critical for security monitoring, troubleshooting, and compliance for the **Cisco CCNP Security SCOR 350-701** certification exam.

### What You'll Learn

✅ **Cisco logging architecture** and message format  
✅ **Severity levels** (0-7) and their meanings  
✅ **Console logging** configuration and use cases  
✅ **Monitor logging** for VTY and AUX lines  
✅ **Buffer logging** for in-memory log storage  
✅ **Flash logging** for persistent local storage  
✅ **Syslog server** configuration for centralized logging  
✅ **Logging synchronization** and timestamps  
✅ **Filtering logs** by severity and facility  
✅ **Best practices** for production deployment  

### Logging Destinations Summary

| Destination | Location | Persistent | Capacity | Use Case |
|-------------|----------|------------|----------|----------|
| **Console** | Console port | ❌ No | Real-time | Initial setup, troubleshooting |
| **Monitor** | VTY/AUX sessions | ❌ No | Real-time | Remote troubleshooting |
| **Buffer** | RAM | ❌ No | Limited (KB) | Recent events, debugging |
| **Flash** | Flash memory | ✅ Yes | Limited (MB) | Local persistent logs |
| **Syslog Server** | Remote server | ✅ Yes | Unlimited | Production, compliance, SIEM |

---

## 🌐 Lab Topology

![Network Topology](topology.png)

### Topology Overview

```
                    ┌─────────────────────┐
                    │   Syslog Server     │
                    │  192.168.100.10     │
                    │  Ubuntu/Windows     │
                    │  Port: UDP 514      │
                    └──────────┬──────────┘
                               │
                               │ Gi0/1
                               │
                    ┌──────────┴──────────┐
                    │   Core Switch       │
                    │  192.168.100.1/24   │
                    │  (Management VLAN)  │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
         Gi0/1 (Trunk)    Gi0/2 (Trunk)    Gi0/3 (Trunk)
              │                │                │
    ┌─────────┴─────────┬──────┴──────┬─────────┴─────────┐
    │                   │             │                   │
┌───┴──────────┐  ┌─────┴────────┐  ┌┴──────────┐  ┌─────┴────────┐
│  Router R1   │  │  Router R2   │  │ Switch S1 │  │  Switch S2   │
│ 192.168.100. │  │ 192.168.100. │  │ 192.168.  │  │ 192.168.100. │
│     11/24    │  │     12/24    │  │  100.13   │  │     14/24    │
└──────────────┘  └──────────────┘  └───────────┘  └──────────────┘
    │                   │                 │                │
    │                   │                 │                │
Console Port      Serial/Aux Port    Telnet/SSH      SSH Only
```

### Network Details

| Device | Management IP | Hostname | Logging Destinations |
|--------|---------------|----------|---------------------|
| **Router R1** | 192.168.100.11/24 | R1-CORE | Console, Buffer, Syslog |
| **Router R2** | 192.168.100.12/24 | R2-BRANCH | Console, Monitor, Buffer, Syslog |
| **Switch S1** | 192.168.100.13/24 | SW1-ACCESS | Buffer, Flash, Syslog |
| **Switch S2** | 192.168.100.14/24 | SW2-ACCESS | All destinations |
| **Syslog Server** | 192.168.100.10/24 | SYSLOG-01 | Receives from all devices |

### Management Access

| Device | Console | Telnet | SSH | AUX |
|--------|---------|--------|-----|-----|
| **R1** | ✅ Yes | ❌ No | ✅ Yes | ❌ N/A |
| **R2** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **S1** | ✅ Yes | ❌ No | ✅ Yes | ❌ N/A |
| **S2** | ✅ Yes | ✅ Yes | ✅ Yes | ❌ N/A |

---

## 📊 Understanding Cisco Logging

### Cisco Log Message Format

```
┌────────────────────────────────────────────────────────────────┐
│              Cisco Syslog Message Format                       │
└────────────────────────────────────────────────────────────────┘

*Jan 15 10:30:45.123: %SYS-5-CONFIG_I: Configured from console by admin on vty0 (192.168.100.5)
│                      │   │ │        │
│                      │   │ │        └─► Message Text
│                      │   │ │
│                      │   │ └──────────► Mnemonic (CONFIG_I = Config Info)
│                      │   │
│                      │   └────────────► Severity (5 = Notification)
│                      │
│                      └────────────────► Facility (SYS = System)
│
└───────────────────────────────────────► Timestamp

Complete Format:
*Timestamp: %FACILITY-SEVERITY-MNEMONIC: Message Text

Example Breakdown:
*Jan 15 10:30:45.123: %SYS-5-CONFIG_I: Configured from console
 │                     │   │ │        │
 │                     │   │ │        └─ What happened
 │                     │   │ └────────── Message code
 │                     │   └──────────── How serious (0-7)
 │                     └──────────────── Which subsystem
 └─────────────────────────────────────── When it happened
```

### Common Facilities

| Facility | Code | Description | Example |
|----------|------|-------------|---------|
| **SYS** | - | System messages | Configuration changes |
| **LINK** | - | Link status | Interface up/down |
| **LINEPROTO** | - | Line protocol | Protocol state changes |
| **SEC** | - | Security | Authentication failures |
| **OSPF** | - | OSPF routing | Neighbor changes |
| **EIGRP** | - | EIGRP routing | Route updates |
| **BGP** | - | BGP routing | Peer establishment |
| **IP** | - | IP subsystem | Address conflicts |

---

## 🔢 Logging Severity Levels

Cisco uses **8 severity levels** (0-7), where **0 is most severe** and **7 is least severe**.

### Severity Level Table

| Level | Name | Keyword | Description | Example | Use Case |
|-------|------|---------|-------------|---------|----------|
| **0** | Emergencies | emergencies | System unusable | Router crash, total failure | CRITICAL - Immediate action |
| **1** | Alerts | alerts | Immediate action needed | Temperature critical | CRITICAL - Wake up on-call |
| **2** | Critical | critical | Critical conditions | Hardware failure | URGENT - Investigate now |
| **3** | Errors | errors | Error conditions | Interface down, route loss | HIGH - Fix during business hours |
| **4** | Warnings | warnings | Warning conditions | Config error, duplicate IP | MEDIUM - Review and fix |
| **5** | Notifications | notifications | Normal but significant | Interface up, protocol change | INFO - Normal operations |
| **6** | Informational | informational | Informational messages | ACL matches, route learned | INFO - Detailed monitoring |
| **7** | Debugging | debugging | Debug messages | Packet details, state changes | DEBUG - Troubleshooting only |

### Severity Level Hierarchy

```
┌────────────────────────────────────────────────────────────────┐
│              Logging Level Hierarchy                           │
└────────────────────────────────────────────────────────────────┘

If you set logging level to 4 (Warnings):
You will receive messages from levels 0-4

Level 0 (Emergencies)     ─┐
Level 1 (Alerts)          ─┤
Level 2 (Critical)        ─┤── You receive these
Level 3 (Errors)          ─┤
Level 4 (Warnings)        ─┘
Level 5 (Notifications)   ─┐
Level 6 (Informational)   ─┤── You do NOT receive these
Level 7 (Debugging)       ─┘

Example:
Router(config)# logging console warnings

Receives: Levels 0, 1, 2, 3, 4
Does NOT receive: Levels 5, 6, 7
```

### Production Recommendations

| Destination | Recommended Level | Reasoning |
|-------------|-------------------|-----------|
| **Console** | 3 (errors) | Avoid overwhelming console |
| **Monitor (VTY)** | 5 (notifications) | Useful troubleshooting info |
| **Buffer** | 5-6 (notifications-informational) | Detailed recent history |
| **Flash** | 4-5 (warnings-notifications) | Important events only |
| **Syslog Server** | 6 (informational) | Comprehensive logging for analysis |

---

## 📺 Console Logging

### What is Console Logging?

**Console logging** sends log messages to the physical **console port** (typically a serial connection). This is the **default** logging destination.

```
┌────────────────────────────────────────────────────────────────┐
│                 Console Logging Flow                           │
└────────────────────────────────────────────────────────────────┘

Router/Switch
    │
    ├─► Event occurs (e.g., interface down)
    │
    ├─► Generates syslog message
    │
    └─► Sends to Console Port
            │
            └─► Display on connected terminal
                (PuTTY, SecureCRT, etc.)

Console Connection:
┌─────────────┐  Serial Cable   ┌──────────────┐
│   Laptop    │ ─────────────► │  Router/SW   │
│  Terminal   │  (115200 baud) │ Console Port │
└─────────────┘                 └──────────────┘
```

### Console Logging Configuration

```cisco
! ──────────────────────────────────────────────────────────
! CONSOLE LOGGING CONFIGURATION
! ──────────────────────────────────────────────────────────

! Enable console logging (enabled by default)
Router(config)# logging console

! Set severity level (0-7)
Router(config)# logging console warnings
! OR
Router(config)# logging console 4

! Disable console logging (not recommended)
Router(config)# no logging console

! Enable timestamps
Router(config)# service timestamps log datetime msec localtime show-timezone

! Enable sequence numbers
Router(config)# service sequence-numbers

! Configure logging synchronous (prevents log interruptions)
Router(config)# line console 0
Router(config-line)# logging synchronous
Router(config-line)# exec-timeout 15 0
Router(config-line)# exit
```

### Console Logging Verification

```cisco
! Check console logging status
Router# show logging | include Console

Console logging: level warnings, 125 messages logged, xml disabled,
                filtering disabled

! Generate test message
Router# send log Test message from console

! View current console settings
Router# show running-config | section line con
line con 0
 exec-timeout 15 0
 logging synchronous
```

### Console Logging Best Practices

✅ **Set to level 3-4 (errors/warnings)** - Avoid overwhelming output  
✅ **Enable `logging synchronous`** - Prevents logs from interrupting commands  
✅ **Enable timestamps** - Know when events occurred  
✅ **Use for initial setup** - Critical for routers without network connectivity  
❌ **Don't use level 7 (debugging)** - Will flood console, make router unusable  

---

## 💻 Monitor Logging (VTY/AUX)

![Monitor Logs](monitor_logs.png)

### What is Monitor Logging?

**Monitor logging** sends log messages to **active VTY sessions** (Telnet/SSH) and **AUX ports**. Unlike console, monitor logging is **disabled by default**.

```
┌────────────────────────────────────────────────────────────────┐
│              Monitor Logging Flow                              │
└────────────────────────────────────────────────────────────────┘

Router/Switch
    │
    ├─► Event occurs
    │
    ├─► Generates syslog message
    │
    └─► Sends to active VTY/AUX sessions
            │
            ├─► VTY 0 (SSH from 192.168.100.5) ✅ Receives
            ├─► VTY 1 (SSH from 192.168.100.6) ✅ Receives
            ├─► VTY 2 (Not connected)          ❌ No logs
            └─► AUX (Dial-up connection)       ✅ Receives

User must enable with: terminal monitor
```

### Monitor Logging Configuration

```cisco
! ──────────────────────────────────────────────────────────
! MONITOR LOGGING CONFIGURATION
! ──────────────────────────────────────────────────────────

! Enable monitor logging
Router(config)# logging monitor

! Set severity level
Router(config)# logging monitor notifications
! OR
Router(config)# logging monitor 5

! Configure VTY lines for better logging experience
Router(config)# line vty 0 15
Router(config-line)# logging synchronous
Router(config-line)# exec-timeout 30 0
Router(config-line)# transport input ssh
Router(config-line)# exit

! Configure AUX line
Router(config)# line aux 0
Router(config-line)# logging synchronous
Router(config-line)# exec-timeout 15 0
Router(config-line)# exit
```

### Enabling Monitor Logging in Session

**CRITICAL:** After connecting via SSH/Telnet, you must **manually enable** monitor logging:

```cisco
! Connect to router via SSH
$ ssh admin@192.168.100.11

! Enable logging for this session
Router# terminal monitor

! Verify
Router# show terminal | include Logging
Logging: enabled

! Disable monitor logging for this session
Router# terminal no monitor
```

### Monitor Logging Verification

```cisco
! Check monitor logging status
Router# show logging | include Monitor

Monitor logging: level notifications, 0 messages logged, xml disabled,
                filtering disabled

! Check active sessions
Router# show users

    Line       User       Host(s)              Idle       Location
*  0 con 0    admin      idle                 00:00:00   
   2 vty 0    engineer   idle                 00:01:23   192.168.100.5
   3 vty 1    netadmin   idle                 00:00:45   192.168.100.6

! Generate test message (will appear on VTY sessions with terminal monitor)
Router# send log Testing monitor logging
```

### Monitor vs Console Comparison

| Feature | Console | Monitor (VTY/AUX) |
|---------|---------|-------------------|
| **Default State** | Enabled | Disabled |
| **Requires Command** | No | Yes (`terminal monitor`) |
| **Persistent** | Yes | No (per session) |
| **Use Case** | Initial setup | Remote troubleshooting |
| **Security** | Physical access | Network access (SSH) |

---

## 🗃️ Buffer Logging (Memory)

![Buffer Logs](buffer_logs.png)

### What is Buffer Logging?

**Buffer logging** stores log messages in **RAM (memory buffer)**. Logs are lost on reload but useful for viewing recent events.

```
┌────────────────────────────────────────────────────────────────┐
│               Buffer Logging Architecture                      │
└────────────────────────────────────────────────────────────────┘

Router/Switch RAM
    │
    ├─► Circular Buffer (e.g., 32768 bytes)
    │       │
    │       ├─► Oldest Message 1 ────┐
    │       ├─► Message 2             │
    │       ├─► Message 3             │ Overwritten when
    │       ├─► Message 4             │ buffer is full
    │       ├─► ...                   │
    │       ├─► Message N-1           │
    │       └─► Newest Message N ─────┘
    │
    └─► View with: show logging

⚠️ Lost on reload/power loss
✅ Fast access, no disk I/O
✅ Good for recent troubleshooting
```

### Buffer Logging Configuration

```cisco
! ──────────────────────────────────────────────────────────
! BUFFER LOGGING CONFIGURATION
! ──────────────────────────────────────────────────────────

! Enable buffer logging (enabled by default)
Router(config)# logging buffered

! Set buffer size (bytes: 4096-4294967295)
Router(config)# logging buffered 32768
! Recommended sizes:
! - Small routers: 16384 (16KB)
! - Medium routers: 32768 (32KB)
! - Large routers: 65536 (64KB)

! Set severity level
Router(config)# logging buffered informational
! OR
Router(config)# logging buffered 6

! Combined command (size + level)
Router(config)# logging buffered 32768 informational

! Disable buffer logging
Router(config)# no logging buffered
```

### Viewing Buffer Logs

```cisco
! ──────────────────────────────────────────────────────────
! VIEWING BUFFER LOGS
! ──────────────────────────────────────────────────────────

! View all buffer logs
Router# show logging

! View last N lines
Router# show logging | tail 20

! View buffer info only
Router# show logging | include Buffered

Buffered logging: level informational, 245 messages logged, xml disabled,
                  filtering disabled

! Search for specific keywords
Router# show logging | include OSPF
Router# show logging | include %SEC
Router# show logging | include Failed

! Clear buffer logs
Router# clear logging

! Filter by severity
Router# show logging | include %SYS-[0-3]  ! Emergencies through Errors only
```

### Buffer Logging Examples

```cisco
! Example output from show logging
Router# show logging

Syslog logging: enabled (0 messages dropped, 3 messages rate-limited,
                0 flushes, 0 overruns, xml disabled, filtering disabled)

No Active Message Discriminator.

No Inactive Message Discriminator.

    Console logging: level warnings, 45 messages logged, xml disabled,
                    filtering disabled
    Monitor logging: level informational, 0 messages logged, xml disabled,
                    filtering disabled
    Buffer logging:  level informational, 245 messages logged, xml disabled,
                    filtering disabled
    Exception Logging: size (4096 bytes)
    Count and timestamp logging messages: disabled
    Persistent logging: disabled

No active filter modules.

    Trap logging: level informational, 312 message lines logged
        Logging to 192.168.100.10  (udp port 514, audit disabled,
              link up), 312 message lines logged,
              0 message lines rate-limited,
              0 message lines dropped-by-MD,
              xml disabled, sequence number disabled
              filtering disabled

Log Buffer (32768 bytes):

*Jan 15 10:30:45.123: %SYS-5-CONFIG_I: Configured from console by admin on vty0
*Jan 15 10:31:12.456: %LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to up
*Jan 15 10:31:13.457: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
*Jan 15 10:35:22.789: %OSPF-5-ADJCHG: Process 1, Nbr 10.1.1.2 on GigabitEthernet0/1 from LOADING to FULL, Loading Done
```

---

## 💾 Flash Logging

### What is Flash Logging?

**Flash logging** writes log messages to **flash memory** (persistent storage). Logs survive reboots.

```
┌────────────────────────────────────────────────────────────────┐
│                 Flash Logging Architecture                     │
└────────────────────────────────────────────────────────────────┘

Router/Switch Flash Memory
    │
    ├─► flash:/syslog/ directory
    │       │
    │       ├─► syslog-20250115-001.log (5 MB)
    │       ├─► syslog-20250115-002.log (5 MB)
    │       ├─► syslog-20250115-003.log (5 MB)
    │       └─► syslog-20250115-004.log (2 MB)
    │
    └─► Rotates when size/count limit reached

✅ Survives reboot/power loss
✅ Local persistent storage
⚠️ Limited by flash capacity
⚠️ Can fill up flash (monitor usage!)
```

### Flash Logging Configuration

```cisco
! ──────────────────────────────────────────────────────────
! FLASH LOGGING CONFIGURATION
! ──────────────────────────────────────────────────────────

! Enable flash logging
Router(config)# logging file flash:syslog.log

! Set severity level
Router(config)# logging file flash:syslog.log warnings

! Set maximum file size (bytes: 4096-2147483647)
Router(config)# logging file flash:syslog.log 5000000
! 5000000 bytes = ~5 MB

! Set maximum number of log files (1-1000)
Router(config)# logging file flash:syslog.log max-files 10

! Combined command (complete configuration)
Router(config)# logging file flash:syslog.log 5000000 warnings max-files 10

! Disable flash logging
Router(config)# no logging file
```

### Flash Logging File Rotation

When the log file reaches max size, Cisco IOS automatically:
1. Closes current log file
2. Renames it with timestamp (e.g., `syslog-20250115-001.log`)
3. Creates new log file
4. Deletes oldest file if max-files limit reached

### Viewing Flash Logs

```cisco
! ──────────────────────────────────────────────────────────
! VIEWING FLASH LOGS
! ──────────────────────────────────────────────────────────

! List log files in flash
Router# dir flash: | include syslog

  245  -rw-     5242880  Jan 15 2025 10:30:00 +00:00  syslog-20250115-001.log
  246  -rw-     5242880  Jan 15 2025 12:45:00 +00:00  syslog-20250115-002.log
  247  -rw-     2158456  Jan 15 2025 14:22:00 +00:00  syslog.log

! View a specific log file
Router# more flash:syslog.log

! View last lines of log file
Router# show file information flash:syslog.log

! Copy log file to TFTP server
Router# copy flash:syslog.log tftp://192.168.100.100/syslog-backup.log

! Delete old log files
Router# delete flash:syslog-20250115-001.log

! Delete all syslog files
Router# delete /force /recursive flash:syslog*
```

### Flash Logging Best Practices

✅ **Set max-files** - Prevent flash from filling up  
✅ **Monitor flash usage** - Regularly check `show flash:`  
✅ **Set appropriate size** - Balance between detail and storage  
✅ **Regular backups** - Copy logs to TFTP/FTP server  
✅ **Set severity 4-5** - Warnings/Notifications level  
⚠️ **Don't use level 7** - Debug logs will quickly fill flash  

---

## 🌐 Syslog Server Logging

![Syslog Server](syslog_server.png)

### What is Syslog Server Logging?

**Syslog server logging** sends log messages to a **remote syslog server** over the network (UDP port 514 or TCP). This is the **recommended solution** for production environments.

```
┌────────────────────────────────────────────────────────────────┐
│             Syslog Server Architecture                         │
└────────────────────────────────────────────────────────────────┘

Network Devices                         Syslog Server
                                       (192.168.100.10)
┌──────────────┐                             │
│  Router R1   │ ──── UDP 514 ────────────►  │
│ .100.11      │                             │
└──────────────┘                             │
                                             │
┌──────────────┐                             │
│  Router R2   │ ──── UDP 514 ────────────►  │
│ .100.12      │                             │
└──────────────┘                             │
                                             │
┌──────────────┐                             ├─► Storage (TB+)
│  Switch S1   │ ──── UDP 514 ────────────►  │
│ .100.13      │                             ├─► Indexing/Search
└──────────────┘                             │
                                             ├─► Correlation
┌──────────────┐                             │
│  Switch S2   │ ──── UDP 514 ────────────►  ├─► Alerting
│ .100.14      │                             │
└──────────────┘                             ├─► Reporting
                                             │
                                             └─► Long-term Archive

Popular Syslog Servers:
- Kiwi Syslog Server (Windows)
- Syslog-ng (Linux)
- rsyslog (Linux)
- Splunk (SIEM)
- ELK Stack (Elasticsearch, Logstash, Kibana)
```

### Syslog Server Configuration

```cisco
! ──────────────────────────────────────────────────────────
! SYSLOG SERVER CONFIGURATION
! ──────────────────────────────────────────────────────────

! Enable logging to syslog server
Router(config)# logging host 192.168.100.10

! Set severity level for syslog server
Router(config)# logging trap informational
! OR
Router(config)# logging trap 6

! Add multiple syslog servers (for redundancy)
Router(config)# logging host 192.168.100.10
Router(config)# logging host 192.168.100.11

! Specify UDP port (default is 514)
Router(config)# logging host 192.168.100.10 transport udp port 514

! Use TCP instead of UDP (more reliable)
Router(config)# logging host 192.168.100.10 transport tcp port 1470

! Set source interface for syslog packets
Router(config)# logging source-interface loopback0
! OR
Router(config)# logging source-interface gigabitethernet0/0

! Enable logging facility
Router(config)# logging facility local7

! Disable logging to syslog server
Router(config)# no logging host 192.168.100.10
```

### Syslog Server Verification

```cisco
! ──────────────────────────────────────────────────────────
! SYSLOG SERVER VERIFICATION
! ──────────────────────────────────────────────────────────

! Check syslog server configuration
Router# show logging | include Trap

Trap logging: level informational, 312 message lines logged
    Logging to 192.168.100.10  (udp port 514, audit disabled,
          link up), 312 message lines logged,
          0 message lines rate-limited,
          0 message lines dropped-by-MD,
          xml disabled, sequence number disabled
          filtering disabled

! Test connectivity to syslog server
Router# ping 192.168.100.10

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.100.10, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/4 ms

! Generate test message
Router# send log Test message to syslog server

! Verify message was sent
Router# show logging | include logged
    Trap logging: level informational, 313 message lines logged
                                        ↑ Count incremented
```

### Setting Up a Linux Syslog Server

#### **Option 1: rsyslog (Ubuntu/Debian)**

```bash
# ──────────────────────────────────────────────────────────
# RSYSLOG CONFIGURATION (Ubuntu/Debian)
# ──────────────────────────────────────────────────────────

# Install rsyslog (usually pre-installed)
sudo apt update
sudo apt install rsyslog -y

# Edit rsyslog configuration
sudo nano /etc/rsyslog.conf

# Uncomment these lines to enable UDP syslog reception:
module(load="imudp")
input(type="imudp" port="514")

# Optional: Enable TCP
module(load="imtcp")
input(type="imtcp" port="514")

# Create custom log file for Cisco devices
sudo nano /etc/rsyslog.d/10-cisco.conf

# Add this content:
# Cisco devices to separate file
if $fromhost-ip startswith '192.168.100.' then /var/log/cisco/cisco.log
& stop

# Create log directory
sudo mkdir -p /var/log/cisco
sudo chown syslog:adm /var/log/cisco

# Restart rsyslog
sudo systemctl restart rsyslog

# Verify rsyslog is listening
sudo netstat -tuln | grep 514
udp        0      0 0.0.0.0:514             0.0.0.0:*
udp6       0      0 :::514                  :::*

# Monitor logs in real-time
sudo tail -f /var/log/cisco/cisco.log
```

#### **Option 2: Kiwi Syslog Server (Windows)**

1. Download Kiwi Syslog Server from SolarWinds
2. Install and run
3. Configure UDP listener on port 514
4. Add rules to filter/forward Cisco messages
5. Set up log file rotation

---

### Syslog Server Best Practices

✅ **Use dedicated syslog server** - Don't run on router/switch  
✅ **Set level 6 (informational)** - Comprehensive logging  
✅ **Use source-interface** - Consistent source IP for filtering  
✅ **Configure multiple servers** - Redundancy  
✅ **Use TCP if possible** - More reliable than UDP  
✅ **Secure syslog traffic** - Use VPN/encrypted tunnels  
✅ **Monitor server disk space** - Logs can grow quickly  
✅ **Implement log rotation** - Prevent disk full  
✅ **Set up alerting** - Critical events trigger notifications  
✅ **Regular backups** - Archive logs for compliance  

---

## 📚 Complete Configuration Guide

### Step-by-Step Comprehensive Logging Configuration

```cisco
! ──────────────────────────────────────────────────────────
! COMPLETE LOGGING CONFIGURATION
! All destinations configured with best practices
! ──────────────────────────────────────────────────────────

hostname R1-CORE

! ============================================================
! STEP 1: GLOBAL LOGGING SETTINGS
! ============================================================

! Enable timestamps (CRITICAL for forensics)
service timestamps debug datetime msec localtime show-timezone
service timestamps log datetime msec localtime show-timezone

! Enable sequence numbers
service sequence-numbers

! Set logging rate limit (prevent DoS via log flooding)
logging rate-limit all 100 except critical

! ============================================================
! STEP 2: CONSOLE LOGGING
! ============================================================

! Enable console logging with severity level
logging console errors
! Level 3 (errors) - Avoids overwhelming console

! Configure console line
line console 0
 logging synchronous
 exec-timeout 15 0
 exit

! ============================================================
! STEP 3: MONITOR LOGGING (VTY/AUX)
! ============================================================

! Enable monitor logging
logging monitor notifications
! Level 5 (notifications) - Good detail for troubleshooting

! Configure VTY lines
line vty 0 15
 logging synchronous
 exec-timeout 30 0
 transport input ssh
 exit

! Configure AUX line (if applicable)
line aux 0
 logging synchronous
 exec-timeout 15 0
 exit

! ============================================================
! STEP 4: BUFFER LOGGING
! ============================================================

! Enable buffer logging with size and level
logging buffered 32768 informational
! 32KB buffer, level 6 (informational)

! ============================================================
! STEP 5: FLASH LOGGING
! ============================================================

! Enable flash logging with rotation
logging file flash:syslog.log 5000000 warnings max-files 10
! 5MB per file, level 4 (warnings), max 10 files

! ============================================================
! STEP 6: SYSLOG SERVER LOGGING
! ============================================================

! Configure primary syslog server
logging host 192.168.100.10 transport udp port 514

! Configure backup syslog server (redundancy)
logging host 192.168.100.11 transport udp port 514

! Set severity level for syslog server
logging trap informational
! Level 6 (informational) - Comprehensive logging

! Set source interface (consistent source IP)
logging source-interface loopback0

! Set facility (for syslog server filtering)
logging facility local7

! ============================================================
! STEP 7: OPTIONAL ADVANCED SETTINGS
! ============================================================

! Enable logging of user commands
archive
 log config
  logging enable
  notify syslog
  exit
 exit

! Hide sensitive info in logs
no logging console guaranteed
no logging userinfo

! ============================================================
! VERIFICATION
! ============================================================

end

! Save configuration
copy running-config startup-config

! Verify all logging settings
show logging

! Test logging
send log Testing all logging destinations
```

---

## 📝 Configuration Examples

### Example 1: Basic Logging (Small Network)

```cisco
! ──────────────────────────────────────────────────────────
! BASIC LOGGING CONFIGURATION
! Small office/branch router
! ──────────────────────────────────────────────────────────

hostname Branch-Router

! Enable timestamps
service timestamps log datetime msec

! Console logging
logging console errors
line con 0
 logging synchronous

! Buffer logging
logging buffered 16384 warnings

! Syslog server
logging host 192.168.100.10
logging trap informational

end
copy running-config startup-config
```

---

### Example 2: Comprehensive Logging (Enterprise)

```cisco
! ──────────────────────────────────────────────────────────
! COMPREHENSIVE LOGGING CONFIGURATION
! Enterprise core router
! ──────────────────────────────────────────────────────────

hostname Core-Router-01

! Global settings
service timestamps debug datetime msec localtime show-timezone
service timestamps log datetime msec localtime show-timezone
service sequence-numbers
logging rate-limit all 100 except critical

! Console logging
logging console critical
line con 0
 logging synchronous
 exec-timeout 15 0

! Monitor logging
logging monitor notifications
line vty 0 15
 logging synchronous
 exec-timeout 30 0
 transport input ssh

! Buffer logging
logging buffered 65536 informational

! Flash logging
logging file flash:syslog.log 10000000 warnings max-files 20

! Syslog servers (multiple for redundancy)
logging host 192.168.100.10 transport tcp port 1470
logging host 192.168.100.11 transport tcp port 1470
logging host 192.168.100.12 transport udp port 514
logging trap informational
logging source-interface loopback0
logging facility local7

! Command logging
archive
 log config
  logging enable
  notify syslog
  hidekeys

end
copy running-config startup-config
```

---

### Example 3: Security-Focused Logging

```cisco
! ──────────────────────────────────────────────────────────
! SECURITY-FOCUSED LOGGING
! Emphasis on security events and authentication
! ──────────────────────────────────────────────────────────

hostname Security-Router

! Enable comprehensive logging
service timestamps log datetime msec localtime show-timezone
service sequence-numbers

! Console - only critical errors
logging console critical

! Buffer - detailed logging
logging buffered 32768 informational

! Syslog - all security events
logging host 192.168.100.10
logging trap debugging
logging facility local7
logging source-interface gigabitethernet0/0

! Enable AAA logging
aaa new-model
aaa authentication login default local
aaa authorization exec default local
aaa accounting exec default start-stop group tacacs+
aaa accounting commands 15 default start-stop group tacacs+

! Enable login logging
login on-success log
login on-failure log every 1

! Archive configuration changes
archive
 log config
  logging enable
  notify syslog
  hidekeys

end
```

---

## ✅ Verification Commands

### Comprehensive Verification

```cisco
! ──────────────────────────────────────────────────────────
! VERIFICATION COMMANDS
! ──────────────────────────────────────────────────────────

! 1. View all logging configuration
Router# show logging

! Output shows:
! - Syslog status
! - Message counts
! - All destinations (console, monitor, buffer, trap)
! - Severity levels
! - Syslog servers

! 2. View specific sections
Router# show logging | section Buffer
Router# show logging | section Trap
Router# show logging | section Console

! 3. Check logging summary
Router# show logging summary

! 4. View last N log entries
Router# show logging | tail 50

! 5. Search logs
Router# show logging | include %SEC
Router# show logging | include Failed
Router# show logging | include OSPF

! 6. Clear buffer logs
Router# clear logging

! 7. View flash logs
Router# dir flash: | include syslog
Router# more flash:syslog.log

! 8. Test logging
Router# send log Level 5 test message

! 9. Check if terminal monitor is enabled (for current VTY session)
Router# show terminal | include Logging
Logging: enabled

! 10. View logging configuration
Router# show running-config | section logging
Router# show running-config | include logging
```

---

## 📋 Best Practices

### ✅ Configuration Best Practices

1. **Always enable timestamps**
   ```cisco
   service timestamps log datetime msec localtime show-timezone
   ```

2. **Use appropriate severity levels**
   ```
   Console: 3-4 (errors-warnings)
   Monitor: 5 (notifications)
   Buffer: 5-6 (notifications-informational)
   Flash: 4-5 (warnings-notifications)
   Syslog Server: 6 (informational)
   ```

3. **Enable logging synchronous**
   ```cisco
   line con 0
    logging synchronous
   line vty 0 15
    logging synchronous
   ```

4. **Set buffer size appropriately**
   ```cisco
   ! Small routers
   logging buffered 16384

   ! Medium routers
   logging buffered 32768

   ! Large routers
   logging buffered 65536
   ```

5. **Configure syslog server redundancy**
   ```cisco
   logging host 192.168.100.10
   logging host 192.168.100.11
   ```

6. **Use source-interface for consistency**
   ```cisco
   logging source-interface loopback0
   ```

7. **Rate limit logging**
   ```cisco
   logging rate-limit all 100 except critical
   ```

---

### ✅ Security Best Practices

1. **Encrypt syslog traffic**
   - Use VPN tunnel to syslog server
   - Or use TLS-enabled syslog (if supported)

2. **Restrict management access**
   ```cisco
   line vty 0 15
    transport input ssh
    access-class MGMT-ACCESS in
   ```

3. **Enable command logging**
   ```cisco
   archive
    log config
     logging enable
     notify syslog
     hidekeys
   ```

4. **Hide sensitive information**
   ```cisco
   no logging userinfo
   ```

5. **Monitor authentication failures**
   ```cisco
   login on-failure log every 1
   ```

---

### ✅ Operational Best Practices

1. **Regular log review**
   - Daily: Check critical/error messages
   - Weekly: Review warnings and notifications
   - Monthly: Audit all logs for patterns

2. **Automate log analysis**
   - Use SIEM tools (Splunk, ELK)
   - Set up alerting for critical events
   - Create dashboards for monitoring

3. **Archive logs regularly**
   ```bash
   # Weekly cron job to backup logs
   0 2 * * 0 scp root@192.168.100.10:/var/log/cisco/* /backup/cisco/
   ```

4. **Document logging configuration**
   - Maintain inventory of log destinations
   - Document severity levels and why chosen
   - Keep runbook for log analysis

5. **Test logging regularly**
   ```cisco
   ! Monthly test
   send log Testing monthly logging verification
   ```

---

## 🔍 Troubleshooting

### Common Issues

#### **Issue 1: Not Receiving Logs on Syslog Server**

**Symptoms:**
- Syslog server shows no messages from router
- Router shows messages logged to server

**Diagnosis:**
```cisco
! Check if syslog is configured
Router# show logging | include Trap

Trap logging: level informational, 0 message lines logged
                                    ↑ Zero messages = Problem!

! Test connectivity
Router# ping 192.168.100.10
```

**Solutions:**
```cisco
! 1. Verify server IP is correct
Router# show running-config | include logging host

! 2. Check firewall allows UDP 514
# On Linux server:
sudo ufw status
sudo ufw allow 514/udp

! 3. Verify server is listening
# On Linux:
sudo netstat -tuln | grep 514

! 4. Check source interface
Router(config)# logging source-interface gigabitethernet0/0

! 5. Generate test message
Router# send log Test syslog message
```

---

#### **Issue 2: Logs Interrupted by Command Input**

**Symptoms:**
- Log messages appear while typing commands
- Commands become difficult to read
- Frustrating user experience

**Example:**
```
Router# show ip inte
*Jan 15 10:30:45: %LINEPROTO-5-UPDOWN: Line protocol changed
rface brief  ← Command interrupted by log!
```

**Solution:**
```cisco
! Enable logging synchronous
Router(config)# line console 0
Router(config-line)# logging synchronous
Router(config-line)# exit

Router(config)# line vty 0 15
Router(config-line)# logging synchronous
Router(config-line)# exit
```

---

#### **Issue 3: Flash Full of Log Files**

**Symptoms:**
- Cannot save configuration
- Error: "Not enough space on device"
- Flash nearly full

**Diagnosis:**
```cisco
! Check flash usage
Router# show flash:

-#- --length-- -----date/time------ path
245   5242880  Jan 15 2025 10:30:00 +00:00  syslog-20250115-001.log
246   5242880  Jan 15 2025 12:45:00 +00:00  syslog-20250115-002.log
...
Total: 52428800 bytes used, 5242880 bytes free  ← Almost full!
```

**Solution:**
```cisco
! 1. Delete old log files
Router# delete flash:syslog-*.log

! 2. Reduce max-files
Router(config)# logging file flash:syslog.log 5000000 warnings max-files 5

! 3. Reduce file size
Router(config)# logging file flash:syslog.log 2000000 warnings max-files 10

! 4. Backup and delete
Router# copy flash:syslog*.log tftp://192.168.100.100/
Router# delete /force /recursive flash:syslog*
```

---

#### **Issue 4: No Logs in Buffer**

**Symptoms:**
- `show logging` shows empty buffer
- Buffer logging enabled but no messages

**Diagnosis:**
```cisco
! Check buffer status
Router# show logging | include Buffer

Buffer logging: level informational, 0 messages logged
                                     ↑ Zero messages!

! Check if buffer is disabled
Router# show running-config | include logging buffered
```

**Solution:**
```cisco
! 1. Enable buffer logging
Router(config)# logging buffered

! 2. Set appropriate level
Router(config)# logging buffered 32768 informational

! 3. Clear and regenerate
Router# clear logging
Router# send log Test buffer logging

! 4. Verify
Router# show logging | tail 5
```

---

#### **Issue 5: Terminal Monitor Not Working**

**Symptoms:**
- Connected via SSH/Telnet
- No logs appearing on terminal
- Monitor logging enabled globally

**Diagnosis:**
```cisco
! Check if terminal monitor is enabled for session
Router# show terminal | include Logging
Logging: disabled  ← Problem!
```

**Solution:**
```cisco
! Enable terminal monitor for this session
Router# terminal monitor

! Verify
Router# show terminal | include Logging
Logging: enabled  ← Fixed!

! Generate test
Router# send log Test monitor logging

! Note: terminal monitor must be enabled EVERY SESSION
```

---

## 📚 CCNP SCOR Exam Topics

This lab covers the following **CCNP SCOR 350-701** exam objectives:

### 3.0 Network Security (20%)

#### 3.3 Configure and verify network infrastructure security methods

**Specifically:**
- ✅ **3.3.d Logging (console, monitor, buffer, syslog server)** ⭐ **HIGH PRIORITY**

---

### Exam Topic Breakdown

| Topic | Exam Weight | Lab Coverage | Importance |
|-------|-------------|--------------|------------|
| **Logging Concept** | MEDIUM | ✅ Complete | IMPORTANT |
| **Severity Levels** | HIGH | ✅ Complete | CRITICAL |
| **Console Logging** | MEDIUM | ✅ Complete | IMPORTANT |
| **Monitor Logging** | MEDIUM | ✅ Complete | IMPORTANT |
| **Buffer Logging** | HIGH | ✅ Complete | CRITICAL |
| **Flash Logging** | LOW | ✅ Complete | GOOD TO KNOW |
| **Syslog Server** | HIGH | ✅ Complete | CRITICAL |
| **Verification** | HIGH | ✅ Complete | CRITICAL |

---

### Exam Preparation Checklist

**Configuration Skills:**
- [ ] Configure console logging with severity level
- [ ] Enable monitor logging and use terminal monitor
- [ ] Configure buffer logging with size
- [ ] Set up flash logging with rotation
- [ ] Configure syslog server with trap level
- [ ] Enable timestamps and sequence numbers
- [ ] Configure logging synchronous

**Verification Skills:**
- [ ] `show logging`
- [ ] `show logging | include [destination]`
- [ ] `show terminal`
- [ ] `terminal monitor`
- [ ] `clear logging`

**Conceptual Understanding:**
- [ ] 8 severity levels (0-7) and hierarchy
- [ ] Difference between destinations
- [ ] When to use each destination
- [ ] Why syslog server is recommended for production
- [ ] Logging synchronous purpose

---

### Sample Exam Questions

**Question 1:**
*Which logging destination is non-persistent and limited by available RAM?*

A. Console  
B. Buffer  
C. Flash  
D. Syslog Server  

**Answer:** B

---

**Question 2:**
*What command enables log messages on a SSH/Telnet session?*

A. `logging monitor`  
B. `terminal monitor`  
C. `show terminal`  
D. `logging enable`  

**Answer:** B

---

**Question 3:**
*Which severity level includes messages from levels 0-4?*

A. Critical (2)  
B. Errors (3)  
C. Warnings (4)  
D. Informational (6)  

**Answer:** C (Warnings includes 0, 1, 2, 3, 4)

---

## 📖 Additional Resources

### Official Cisco Documentation

- [System Message Logging Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/syslog/configuration/xe-16/syslog-xe-16-book.html)
- [CCNP Security SCOR 350-701 Official Cert Guide](https://www.ciscopress.com/store/ccnp-security-securing-networks-with-cisco-firepower-9780136595380)

### Syslog Server Software

- **rsyslog** (Linux) - https://www.rsyslog.com/
- **Kiwi Syslog Server** (Windows) - https://www.solarwinds.com/kiwi-syslog-server
- **Splunk** (Enterprise SIEM) - https://www.splunk.com/
- **ELK Stack** (Open Source) - https://www.elastic.co/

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
| **Difficulty** | Beginner-Intermediate |
| **Time Required** | 3-5 hours |
| **SCOR Exam Relevance** | ⭐⭐⭐⭐ (HIGH) |
| **Destinations** | 5 (Console, Monitor, Buffer, Flash, Syslog) |

---

## ✅ Completion Checklist

### Setup
- [ ] Lab topology built
- [ ] Syslog server installed and configured
- [ ] Network connectivity verified

### Configuration
- [ ] Console logging configured
- [ ] Monitor logging enabled
- [ ] Buffer logging with appropriate size
- [ ] Flash logging with rotation
- [ ] Syslog server configured
- [ ] Timestamps enabled
- [ ] Logging synchronous enabled
- [ ] Configuration saved

### Verification
- [ ] All destinations verified
- [ ] Logs appearing on syslog server
- [ ] Terminal monitor working
- [ ] Buffer logs viewable
- [ ] Flash logs rotating properly
- [ ] Test messages sent to all destinations
- [ ] Documentation completed

---

## 🎯 Key Takeaways

1. ✅ **5 logging destinations:** Console, Monitor, Buffer, Flash, Syslog Server
2. ✅ **8 severity levels (0-7):** Lower number = more critical
3. ✅ **Syslog server is production standard** - Centralized, unlimited storage
4. ✅ **Terminal monitor required** for VTY/AUX logging
5. ✅ **Logging synchronous prevents interruptions** - Essential for usability
6. ✅ **Buffer is RAM-based** - Lost on reload
7. ✅ **Flash can fill up** - Monitor usage, set rotation
8. ✅ **Always enable timestamps** - Critical for forensics

---

**Good luck with your CCNP SCOR 350-701 exam! 🚀**