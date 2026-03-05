# 🔁 Loop Guard & UDLD Lab (CCNP SCOR 350-701)

**Exam:** CCNP SCOR 350-701  
**Domain:** Layer 2 Infrastructure Protection & Availability

---

## 📌 Overview
This lab focuses on **Layer 2 loop-prevention mechanisms** that protect the network from **unidirectional link failures** and STP malfunctions:

- **Loop Guard** – Prevents STP loops when BPDUs stop arriving
- **UDLD (UniDirectional Link Detection)** – Detects and disables unidirectional links

Both features are **highly relevant for CCNP SCOR** and commonly deployed in enterprise and data center networks.

---

## 🎯 Lab Objectives
- Understand unidirectional link failures
- Configure and test **Loop Guard**
- Configure and verify **UDLD (Normal & Aggressive)**
- Observe switch behavior during failures

---

## 🧱 Topology

The topology includes:
- Two switches connected via redundant links
- STP running (PVST+ / Rapid-PVST)
- Simulated unidirectional link failure

![Topology](loopguard.png)

---

## 🛠️ Part 1: Loop Guard

### 🔹 What Problem Does Loop Guard Solve?

If BPDUs stop arriving on a **non-designated port**, STP may incorrectly move the port to forwarding, causing a loop.

Loop Guard prevents this by placing the port into a **loop-inconsistent** state.

---

### 🔹 Configuration (Recommended – Interface Level)

Enable Loop Guard on non-designated (root/alternate) ports:
```
conf t
interface g0/1
spanning-tree guard loop
end
```

---

### 🔹 Global Configuration (Optional)

```
conf t
spanning-tree loopguard default
end
```

---

### 🔹 Triggering Loop Guard

Simulate BPDU loss or a unidirectional link.

Expected behavior:
- Port enters **loop-inconsistent** state
- Traffic is blocked (not err-disabled)

---

### 🔹 Verification

```
show spanning-tree inconsistentports
show spanning-tree interface g0/1 detail
```

![Loop Inconsistent](loop_inconsistant.png)

---

## 🛠️ Part 2: UDLD (UniDirectional Link Detection)

### 🔹 What Problem Does UDLD Solve?

UDLD detects **one-way communication** on Ethernet links that STP alone cannot detect.

---

### 🔹 UDLD Modes

- **Normal** – Detects issue, logs event
- **Aggressive** – Detects issue and **err-disables the port** (recommended)

---

### 🔹 Enable UDLD Globally (Aggressive Mode)

```
conf t
udld aggressive
end
```

---

### 🔹 Enable UDLD Per Interface

```
conf t
interface g0/2
udld port aggressive
end
```

---

### 🔹 Triggering UDLD

Simulate a unidirectional fiber or copper failure.

Expected behavior:
- Port moves to **err-disabled** (aggressive mode)

---

### 🔹 Verification

```
show udld neighbors
show udld interface g0/2
show interface status err-disabled
```

![UDLD](udld.png)
![UDLD Verification](udld_verify.png)

---

## 🔐 Security & Design Notes (SCOR)

| Feature | Detects | Port State |
|------|--------|-----------|
| Loop Guard | Missing BPDUs | Loop-inconsistent |
| UDLD Normal | One-way link | Log only |
| UDLD Aggressive | One-way link | Err-disabled |

---

## 🧠 Exam Tips (Very Important)
- Loop Guard protects **non-designated ports only**
- Loop Guard ≠ Root Guard
- UDLD works at **Layer 2**, independent of STP
- UDLD Aggressive = shuts the port
- Loop-inconsistent ≠ Err-disabled

---

## 📁 Files in This Repository
```
📦 loopguard-udld-lab
 ┣ 📜 README.md
 ┣ 🖼️ loopguard.png
 ┣ 🖼️ loop_inconsistant.png
 ┣ 🖼️ udld.png
 ┣ 🖼️ udld_verify.png
```

---

## ⚠️ Disclaimer
This lab is for **educational purposes only** and aligned with **CCNP SCOR 350-701** objectives.

---

🔥 Suggested Next Labs
- Complete STP Security Suite (BPDU Guard, Root Guard, Loop Guard)
- EtherChannel Misconfiguration Attacks
- RSTP vs STP Failure Scenarios
- Layer 2 Attack & Defense Playbook

Let me know what you want next 🚀

