# CCNP SCOR 350-701 - NetFlow v5 & v9 Configuration and Analysis

[![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-blue)](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)
[![License](https://img.shields.io/badge/License-Educational-green.svg)](LICENSE)
[![Lab Status](https://img.shields.io/badge/Lab-Verified-success.svg)](README.md)
[![Topic](https://img.shields.io/badge/Topic-NetFlow%20Monitoring-green.svg)](README.md)

> **Complete guide to Cisco NetFlow v5 and v9 configuration, verification, and traffic analysis for CCNP Security SCOR 350-701 certification**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Tasks](#lab-tasks)
- [Understanding NetFlow](#understanding-netflow)
- [NetFlow v5 Configuration](#netflow-v5-configuration)
- [NetFlow v9 Configuration](#netflow-v9-configuration)
- [Verification Commands](#verification-commands)
- [NetFlow Analyzer Setup](#netflow-analyzer-setup)
- [Complete Configuration Examples](#complete-configuration-examples)
- [Best Practices](#best-practices)
- [CCNP SCOR Exam Topics](#ccnp-scor-exam-topics)

---

## 🔍 Overview

![Lab Tasks](task.png)

NetFlow provides detailed traffic visibility for security monitoring, capacity planning, and troubleshooting.

### What You'll Learn

✅ **NetFlow v5** - Legacy but widely supported  
✅ **NetFlow v9** - Modern with flexible templates  
✅ **Flow exporters and collectors**  
✅ **Traffic analysis** and security monitoring  
✅ **Verification commands** for both versions  

---

## ⚙️ NetFlow v5 Configuration

![NetFlow v5 Verification](NetFlowV5_verify.png)

### Quick Configuration

```cisco
! Enable NetFlow export
ip flow-export destination 192.168.1.100 2055
ip flow-export source loopback0
ip flow-export version 5

! Enable on interfaces
interface gigabitethernet 0/0
  ip flow ingress
  ip flow egress
```

### Verification

```cisco
show ip flow export
show ip cache flow
```

---

## 🔧 NetFlow v9 Configuration

![NetFlow v9 Verification](NetFlowV9_verify.png)

### Complete Configuration

```cisco
! Flow Record
flow record NETFLOW-RECORD-V9
  match ipv4 protocol
  match ipv4 source address
  match ipv4 destination address
  collect counter bytes
  collect counter packets

! Flow Exporter
flow exporter NETFLOW-EXPORTER-V9
  destination 192.168.1.100
  transport udp 9996
  export-protocol netflow-v9

! Flow Monitor
flow monitor NETFLOW-MONITOR-V9
  record NETFLOW-RECORD-V9
  exporter NETFLOW-EXPORTER-V9

! Apply to Interface
interface gigabitethernet 0/0
  ip flow monitor NETFLOW-MONITOR-V9 input
  ip flow monitor NETFLOW-MONITOR-V9 output
```

### Verification

```cisco
show flow monitor
show flow exporter
show flow record
show flow monitor NETFLOW-MONITOR-V9 cache
```

---

## 📊 NetFlow Analyzer

![NetFlow Analyzer](NetFlow_analyzer.gif)

### Popular Collectors

- **nfdump** (Linux, Free)
- **ntopng** (GUI, Free/Paid)
- **SolarWinds** (Enterprise, Paid)
- **Scrutinizer** (Full-featured, Free/Paid)

---

## ✅ Best Practices

1. ✅ Use **NetFlow v9** for new deployments
2. ✅ Enable on **critical interfaces** only
3. ✅ Set appropriate **timeouts** (1-5 min active)
4. ✅ Configure **redundant collectors**
5. ✅ Monitor **CPU impact** on router

---

## 📚 CCNP SCOR Exam Topics

**Exam Topic:** 3.3.e NetFlow ⭐ HIGH PRIORITY

**Skills Required:**
- Configure NetFlow v5 and v9
- Verify flow export
- Understand use cases

---

**Good luck with your CCNP SCOR 350-701 exam! 🚀**
