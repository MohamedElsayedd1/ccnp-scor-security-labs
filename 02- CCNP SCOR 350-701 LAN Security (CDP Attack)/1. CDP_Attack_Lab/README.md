# 🚨 CDP Attack Lab (CCNP SCOR)

This repository demonstrates **Cisco Discovery Protocol (CDP) attacks** using common offensive security tools. The goal is to understand how CDP can be abused for **network reconnaissance and denial-of-service preparation**, and how this maps directly to **CCNP SCOR (350-701)** security objectives.

> ⚠️ **Disclaimer**: This lab is for **educational and defensive purposes only**. Perform these actions **only in controlled lab environments**.

---

## 📌 What is CDP?

Cisco Discovery Protocol (CDP) is a **Cisco proprietary Layer 2 protocol** that advertises information about directly connected Cisco devices.

CDP messages are:

* Unencrypted ❌
* Sent every 60 seconds
* Accepted without authentication

This makes CDP a **valuable target for attackers**.

---

## 🎯 Lab Objectives

* Capture CDP packets passively
* Perform active CDP flooding
* Identify leaked network information
* Understand real-world security impact
* Map attacks to CCNP SCOR exam topics

---

## 🧰 Tools Used

* **cdpsnarf** – Passive CDP packet sniffer
* **Yersinia** – Active Layer 2 attack framework
* **Wireshark** (optional for verification)

---

## 🧪 Lab Environment

* GNS3
* Cisco Router / Switch (CDP enabled)
* Linux VM (attacker)
* Same Layer 2 segment (Ethernet)

---

## 🔍 Attack 1: Passive CDP Sniffing (cdpsnarf)

### 📖 Description

This attack listens silently for CDP advertisements without generating any traffic. It is **stealthy and extremely dangerous**.

### 🧾 Command

```bash
cdpsnarf -i eth0
```

### 📤 Result

The attacker learns:

* Device hostname
* Management IP address
* IOS version
* Platform/model
* Connected interface

### 🖼 Screenshot

![Receiving CDP](Receiving_CDP.png)

---

## ⚔️ Attack 2: Active CDP Flooding (Yersinia)

### 📖 Description

Yersinia can generate **fake CDP packets** to:

* Flood the network
* Confuse topology discovery
* Stress switch CPU
* Prepare for further Layer 2 attacks

### 🧾 Command

```bash
yersinia -G
```

Then:

* Select **CDP**
* Launch **CDP Flooding Attack**

### 🖼 Screenshot

![Flooding CDP](Flooding_CDP.png)

---

## 🗺️ Observing CDP Neighbors

On the Cisco device, CDP information can be verified using:

```cisco
show cdp neighbors detail
```

This confirms what an attacker can see remotely.

### 🖼 Screenshot

![CDP Neighbors](CDP_Neighbors.png)

---

## 🚨 Security Impact

CDP attacks can lead to:

* Network topology discovery
* Identification of core/distribution devices
* IOS version fingerprinting
* Targeted exploit development
* Preparation for VLAN hopping or DoS

---

## 🛡️ Mitigation & Defense (SCOR Exam Focus)

### ✅ Disable CDP on Untrusted Interfaces

```cisco
interface GigabitEthernet0/1
 no cdp enable
```

### ✅ Disable CDP Globally (If Not Needed)

```cisco
no cdp run
```

### ✅ Apply Port Security / NAC

* Prevent unauthorized access to switch ports

### ❌ Ineffective Mitigation

* ACLs (CDP is Layer 2)

---

## 🧠 SCOR Exam Mapping

| SCOR Topic              | Relation                   |
| ----------------------- | -------------------------- |
| Layer 2 Security        | CDP information disclosure |
| Network Reconnaissance  | Passive discovery          |
| Infrastructure Security | Control plane exposure     |
| Threat Mitigation       | Disable unused protocols   |

---

## 📚 Key Takeaway

> **CDP is a convenience protocol that becomes a liability when left enabled on untrusted interfaces.**

Understanding CDP attacks is essential for both **CCNP SCOR exam success** and **real-world network defense**.

---

## 📂 Files in This Repository

```
Receiving_CDP.png
Flooding_CDP.png
CDP_Neighbors.png
README.md
```

---

## 👨‍💻 Author

Mohamed Elsayed
CCNP SCOR Candidate | Network & Security Enthusiast

---

⭐ If you find this lab useful, give the repo a star and use it as part of your **security portfolio**.
