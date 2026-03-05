# ⚡ Cisco BackboneFast Lab (CCNP SCOR)

## 📌 Overview
This lab demonstrates **BackboneFast**, a Cisco Spanning Tree enhancement that **reduces STP convergence time** when an **indirect link failure** occurs.

BackboneFast is a **Layer 2 availability feature** tested in **CCNP SCOR (350-701)** and is mainly used in **legacy 802.1D STP environments**.

---

## 🎯 Lab Objectives
- Understand the purpose of **BackboneFast**
- Configure BackboneFast on Cisco switches
- Simulate an **indirect link failure**
- Verify faster STP convergence

---

## 🧱 Topology

The topology consists of:
- One **Root Bridge**
- One **Distribution Switch**
- One **Access Switch**

An indirect failure occurs when the access switch loses connectivity to the root bridge **without directly losing its root port**.

![Topology](topology.png)

---

## ⚙️ Lab Requirements
- Cisco IOSv / IOU switches
- GNS3 / EVE-NG
- STP running in **PVST+ (802.1D)** mode

---

## 🛠️ Configuration Steps

### 🔹 Step 1: Verify STP State (Before BackboneFast)

On all switches:
```
show spanning-tree
```

Observe:
- Root Bridge
- Root Ports
- Designated & Blocking Ports

---

### 🔹 Step 2: Enable BackboneFast

⚠️ BackboneFast must be enabled on **ALL switches** in the STP domain.

On each switch:
```
conf t
spanning-tree backbonefast
end
```

---

### 🔹 Step 3: Verify BackboneFast Status

```
show spanning-tree backbonefast
```

Expected output:
- BackboneFast: **enabled**

---

### 🔹 Step 4: Simulate Indirect Link Failure

Shutdown the interface **between the root bridge and distribution switch**.

On the root or distribution switch:
```
interface g0/1
shutdown
```

⏱️ Behavior:
- Switch detects **inferior BPDUs**
- Sends **Root Link Query (RLQ)** packets
- Quickly transitions blocked ports to forwarding

---

## ✅ Verification

On the affected switch:
```
show spanning-tree
```

Confirm:
- Faster convergence compared to normal STP
- No 30–50 second listening/learning delay

![Verification](verify.png)

---

## 🔐 Security & Design Notes (CCNP SCOR)
- BackboneFast handles **indirect failures only**
- Works with **UplinkFast** for optimal STP recovery
- Must be enabled **globally on all switches**
- Replaced by **RSTP (802.1w)** in modern networks

---

## 🧠 Exam Tips (Very Important)
- BackboneFast = **fast convergence for indirect failures**
- Uses **RLQ (Root Link Query)** mechanism
- Does NOT work for direct link failures
- Legacy STP enhancement (pre-RSTP)

---

## 📁 Files in This Repository
```
📦 backbonefast-lab
 ┣ 📜 README.md
 ┣ 🖼️ topology.png
 ┣ 🖼️ verify.png
```

---

## ⚠️ Disclaimer
This lab is for **educational purposes only** and aligned with **Cisco CCNP SCOR** objectives.

---

🔥 Recommended Next Labs
- UplinkFast + BackboneFast combined
- STP Root Bridge Attack
- BPDU Guard / Root Guard
- RSTP vs PVST+ comparison

Let me know which one you want next 🚀

