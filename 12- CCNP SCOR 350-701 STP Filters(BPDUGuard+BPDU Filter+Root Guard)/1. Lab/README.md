# 🛡️ STP Filters & Protection Lab (BPDU Guard, BPDU Filter, Root Guard)

**Exam:** CCNP SCOR 350-701
**Topic:** Layer 2 Infrastructure Protection

---

## 📌 Overview

This lab covers **critical STP protection mechanisms** used to secure Layer 2 networks against misconfigurations and attacks:

* **BPDU Guard** – Protects access ports from rogue switches
* **BPDU Filter** – Suppresses BPDU transmission/reception (use with caution)
* **Root Guard** – Prevents unauthorized switches from becoming STP root

These features are **highly testable** in **CCNP SCOR (350-701)** and frequently used in **enterprise campus networks**.

---

## 🎯 Lab Objectives

* Configure and test **BPDU Guard**
* Configure and observe **BPDU Filter** behavior
* Protect root bridge placement using **Root Guard**
* Verify switch reactions and STP states

---

## 🧱 Topology

The topology consists of:

* One **Root Bridge**
* One **Access Switch**
* One **Rogue / Attacker Switch**
* Access ports with PortFast enabled

![Topology](topology.png)

---

## ⚙️ Lab Requirements

* Cisco IOSv / IOU switches
* GNS3 / EVE-NG
* STP mode: **PVST+ or Rapid-PVST**

---

## 🛠️ Part 1: BPDU Guard

### 🔹 Purpose

Automatically **err-disables** a PortFast-enabled port if a BPDU is received.

---

### 🔹 Configuration

Enable PortFast + BPDU Guard on access ports:

```
conf t
interface range g0/1 - 2
spanning-tree portfast
spanning-tree bpduguard enable
end
```

(Recommended global method)

```
conf t
spanning-tree portfast default
spanning-tree bpduguard default
end
```

---

### 🔹 Trigger BPDU Guard

Connect a switch to the protected access port.

Expected behavior:

* Port moves to **err-disabled** state

---

### 🔹 Verification

```
show interface status err-disabled
show spanning-tree interface g0/1 detail
```

![BPDU Guard Err-Disable](bpduguard_errdisable.png)

---

## 🛠️ Part 2: BPDU Filter

### ⚠️ Warning

BPDU Filter can **break STP** and cause loops. Use **only when justified**.

---

### 🔹 Purpose

Suppresses sending and/or receiving BPDUs on a port.

---

### 🔹 Configuration (Interface Level)

```
conf t
interface g0/3
spanning-tree portfast
spanning-tree bpdufilter enable
end
```

---

### 🔹 Global Configuration (PortFast Ports Only)

```
conf t
spanning-tree portfast bpdufilter default
end
```

---

### 🔹 Verification

```
show spanning-tree interface g0/3 detail
```

Expected behavior:

* No BPDUs sent or received
* Port remains forwarding

![BPDU Filter](bpdufilter.png)

---

## 🛠️ Part 3: Root Guard

### 🔹 Purpose

Prevents downstream switches from becoming **STP Root Bridge**.

---

### 🔹 Configuration

Enable Root Guard on **designated ports** toward access switches:

```
conf t
interface g0/2
spanning-tree guard root
end
```

---

### 🔹 Trigger Root Guard

Configure a lower STP priority on the downstream switch:

```
conf t
spanning-tree vlan 1 priority 0
end
```

---

### 🔹 Expected Behavior

* Port enters **root-inconsistent** state
* Traffic is blocked (not err-disabled)

---

### 🔹 Verification

```
show spanning-tree inconsistentports
show spanning-tree interface g0/2 detail
```

![Root Guard](rootguard.jpg)

---

## 🔐 Security Mapping (CCNP SCOR)

| Feature     | Protects Against            | Result            |
| ----------- | --------------------------- | ----------------- |
| BPDU Guard  | Rogue switch on access port | Err-disable       |
| BPDU Filter | Unwanted STP participation  | BPDU suppression  |
| Root Guard  | Unauthorized root election  | Root-inconsistent |

---

## 🧠 Exam Tips (Very Important)

* **BPDU Guard** = shuts down PortFast ports on BPDU receipt
* **BPDU Filter** = hides BPDUs (dangerous)
* **Root Guard** = enforces root placement
* Root Guard ≠ BPDU Guard
* Err-disable ≠ Root-inconsistent

---

## 📁 Files in This Repository

```
📦 stp-protection-lab
 ┣ 📜 README.md
 ┣ 🖼️ topology.png
 ┣ 🖼️ bpduguard_errdisable.png
 ┣ 🖼️ bpdufilter.png
 ┣ 🖼️ rootguard.jpg
```

---
