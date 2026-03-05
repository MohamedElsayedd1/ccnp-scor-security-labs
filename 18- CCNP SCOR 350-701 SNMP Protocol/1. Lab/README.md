# 📡 SNMP Server v2 & v3 Monitoring Lab (CCNP SCOR 350-701)

**Exam:** CCNP SCOR 350-701
**Domain:** Network Monitoring, Telemetry & Infrastructure Security

---

## 📌 Overview

This lab demonstrates how to configure **SNMP v2c and SNMP v3** on Cisco devices and integrate them with a **network monitoring system (Cacti)**.

SNMP is a **core protocol** for monitoring, fault management, and performance analysis, and **SNMPv3 security concepts are heavily tested in CCNP SCOR**.

---

## 🎯 Lab Objectives

* Configure **SNMP v2c** (community-based)
* Configure **SNMP v3** (secure, authenticated, encrypted)
* Understand SNMP security differences
* Monitor devices using **Cacti**
* Visualize performance data using graphs

---

## 🧱 Topology

The topology includes:

* Cisco Router / Switch (SNMP Agent)
* Cacti Server (SNMP Manager)
* Management network

![Cacti Dashboard](cacti.png)

---

## 🛠️ Part 1: SNMP v2c Configuration

### 🔹 What is SNMP v2c?

* Community-string based authentication
* No encryption ❌
* Vulnerable to sniffing and replay attacks

⚠️ **Use only in trusted or lab environments**

---

### 🔹 Configure SNMP v2c (Read-Only)

```
conf t
snmp-server community PUBLIC RO
end
```

---

### 🔹 (Optional) Restrict SNMP v2c with ACL

```
conf t
access-list 10 permit 192.168.1.10
snmp-server community PUBLIC RO 10
end
```

---

### 🔹 Verification

```
show snmp community
show running-config | include snmp
```

---

## 🛠️ Part 2: SNMP v3 Configuration (Secure)

### 🔹 Why SNMP v3?

SNMP v3 provides:

* ✅ Authentication
* ✅ Encryption
* ✅ Message integrity

---

### 🔹 Step 1: Define SNMP Group

```
conf t
snmp-server group NMS v3 priv
end
```

---

### 🔹 Step 2: Create SNMP v3 User

```
conf t
snmp-server user snmpadmin NMS v3 auth sha AUTHpass123 priv aes 128 PRIVpass123
end
```

---

### 🔹 Step 3: (Optional) Restrict Access with ACL

```
conf t
access-list 20 permit 192.168.1.10
snmp-server group NMS v3 priv access 20
end
```

---

### 🔹 Verification

```
show snmp user
show snmp group
```

---

## 📊 Monitoring with Cacti

Cacti polls SNMP counters periodically and generates **real-time graphs** for:

* Interface bandwidth usage
* CPU utilization
* Memory consumption

![Cacti Graphs](cacti_graphs.webp)

---

## 🔐 Security Comparison (SCOR Focus)

| Feature             | SNMP v2c         | SNMP v3         |
| ------------------- | ---------------- | --------------- |
| Authentication      | Community string | Username + Auth |
| Encryption          | ❌ No             | ✅ AES / DES     |
| Integrity           | ❌ No             | ✅ Yes           |
| Exam Recommendation | ❌ Avoid          | ✅ Preferred     |

---

## 🧠 Exam Tips (Very Important)

* SNMP v2c community strings = **clear text**
* SNMP v3 = **Auth + Privacy (authPriv)**
* SHA > MD5, AES > DES
* CCNP SCOR prefers **SNMP v3** in secure designs

---

## 📁 Files in This Repository

```
📦 snmp-monitoring-lab
 ┣ 📜 README.md
 ┣ 🖼️ cacti.png
 ┣ 🖼️ cacti_graphs.webp
```

---

## ⚠️ Disclaimer

This lab is for **educational purposes only** and aligned with **CCNP SCOR 350-701** objectives.

---
