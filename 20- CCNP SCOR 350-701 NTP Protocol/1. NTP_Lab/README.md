# ⏱️ NTP Authentication, Peering & Broadcast Lab (CCNP SCOR 350-701)

**Exam:** CCNP SCOR 350-701
**Domain:** Infrastructure Security, Time Synchronization & Monitoring

---

## 📌 Overview

This lab demonstrates a **complete enterprise NTP deployment** using Cisco IOS, covering:

* Authoritative NTP source (NTP Master)
* NTP access control
* NTP client/server and peer relationships
* NTP authentication
* NTP broadcast configuration
* Time zone and summer-time settings

These topics are **highly relevant for CCNP SCOR**, especially in the context of **logging, security events, and network consistency**.

---

## 🎯 Lab Objectives

* Configure **R1** as an authoritative NTP time source
* Restrict NTP synchronization to the **10.0.0.0/24** network
* Configure **R2** to synchronize time from R1
* Configure **time zone and summer time** on R2
* Configure **NTP peering** between R2 and R3
* Secure NTP using **authentication key (CISCO)**
* Configure **NTP broadcast** from R1 and listening on R2

![Lab Tasks](task.png)

---

## 🧱 Topology

The topology includes:

* **R1** – NTP Master (Authoritative Time Source)
* **R2** – NTP Client + Peer
* **R3** – NTP Peer

![Topology](topology.png)

---

## 🛠️ Configuration Steps

---

## 1️⃣ Configure R1 as NTP Master

```
conf t
ntp master
end
```

* Default stratum = **8**
* R1 acts as the authoritative time source

---

## 2️⃣ Restrict NTP Access (10.0.0.0/24 Only)

### ✅ R1

```
conf t
access-list 10 permit 10.0.0.0 0.0.0.255
ntp access-group serve-only 10
end
```

* Only hosts in **10.0.0.0/24** can synchronize time

---

## 3️⃣ Configure R2 as NTP Client of R1

### ✅ R2

```
conf t
ntp server <R1-IP>
end
```

---

## 4️⃣ Configure Time Zone & Summer Time on R2

### ✅ R2

```
conf t
clock timezone EET 2
clock summer-time EEST recurring
end
```

> Time zone settings affect **local clock display only**, not NTP operation.

---

## 5️⃣ Configure NTP Peering Between R2 and R3

### ✅ R2

```
conf t
ntp peer <R3-IP>
end
```

### ✅ R3

```
conf t
ntp peer <R2-IP>
end
```

* NTP peer mode allows **bidirectional synchronization**

---

## 6️⃣ Configure NTP Authentication (Key: CISCO)

### 🔐 Step 1: Define Authentication Key (R1 & R2)

```
conf t
ntp authentication-key 1 md5 CISCO
ntp authenticate
ntp trusted-key 1
end
```

---

### 🔐 Step 2: Apply Authentication to NTP Server (R2)

```
conf t
ntp server <R1-IP> key 1
end
```

---

## 7️⃣ Configure NTP Broadcast

### ✅ R1 – Broadcast NTP Updates

```
conf t
interface f0/0
ntp broadcast
end
```

### ✅ R2 – Listen for Broadcasts

```
conf t
interface f1/0
ntp broadcast client
end
```

> Broadcast NTP is **unauthenticated** and typically used in LAN environments.

---

## ✅ Verification

Run the following on all routers:

```
show ntp status
show ntp associations
show clock
```

Expected results:

* `*` indicates the active NTP source
* Status shows **synchronized**
* Correct local time on R2

![NTP Verification](ntp.jpg)

---

## 🔐 Security & Design Notes (SCOR)

* Use **NTP authentication** to prevent time spoofing
* Restrict NTP using **ntp access-group**
* Prefer **internal trusted NTP servers**
* Accurate time is critical for:

  * Syslog
  * SIEM
  * Certificates
  * Incident response

---

## 🧠 Exam Tips (Very Important)

* `ntp master` ≠ most accurate source (authoritative only)
* NTP authentication uses **keys + hashing**
* NTP peers synchronize **both ways**
* Broadcast NTP is **one-way & unauthenticated**
* Time zone ≠ NTP synchronization

---

## 📁 Files in This Repository

```
📦 ntp-lab
 ┣ 📜 README.md
 ┣ 🖼️ ntp.jpg
 ┣ 🖼️ topology.png
 ┣ 🖼️ task.png
```

---

## ⚠️ Disclaimer

This lab is for **educational purposes only** and aligns with **CCNP SCOR 350-701** objectives.

---
