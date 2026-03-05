# 🔗 Cisco UplinkFast Lab (CCNP SCOR)

## 📌 Overview

This lab demonstrates **UplinkFast**, a Cisco Spanning Tree enhancement designed to **reduce convergence time** when a switch loses its root port. UplinkFast is a **Layer 2 resiliency feature** relevant to **CCNP SCOR (350-701)** under infrastructure security and availability.

UplinkFast is typically enabled on **access-layer switches** that are **not root bridges**.

---

## 🎯 Lab Objectives

* Understand how **UplinkFast** works
* Configure UplinkFast on an access switch
* Observe **fast failover** when the root port fails
* Verify STP behavior before and after failure

---

## 🧱 Topology

The topology consists of:

* One **Root Bridge** (Distribution switch)
* One **Access Switch** with two uplinks
* Redundant links between access and distribution layer

![Topology](topology.png)

---

## ⚙️ Lab Requirements

* Cisco IOSv / IOU switches
* GNS3 / EVE-NG / Packet Tracer (if supported)
* Basic STP knowledge

---

## 🛠️ Configuration Steps

### 🔹 Step 1: Verify STP State (Before UplinkFast)

On the access switch:

```
show spanning-tree
```

You should observe:

* One **Root Port (Forwarding)**
* One **Alternate Port (Blocking)**

---

### 🔹 Step 2: Enable UplinkFast

On the **access switch only**:

```
conf t
spanning-tree uplinkfast
end
```

⚠️ Notes:

* UplinkFast automatically sets switch priority to **49152**
* Increases port cost to **3000** to prevent becoming root

---

### 🔹 Step 3: Verify UplinkFast

```
show spanning-tree uplinkfast
```

Expected output:

* UplinkFast: **enabled**
* BackboneFast: **disabled** (normal)

---

### 🔹 Step 4: Simulate Link Failure

Shutdown the **root port** on the access switch or disconnect the active uplink.

```
interface g0/1
shutdown
```

⏱️ Result:

* Blocked uplink transitions **immediately to forwarding**
* No 30–50 second STP delay

---

## ✅ Verification

```
show spanning-tree
```

Confirm:

* Alternate port becomes **Root Port** instantly
* No listening / learning delay

![Verification](verify.png)

---

## 🔐 Security & Design Notes (CCNP SCOR)

* Use **UplinkFast** on access-layer switches only
* Do **NOT** enable on root or distribution switches
* Modern networks may use **RSTP (802.1w)** instead
* Still tested conceptually in **CCNP SCOR**

---

## 🧠 Exam Tips

* UplinkFast = **fast failover for blocked uplinks**
* Works only when **root port fails**
* Automatically modifies bridge priority & cost
* Legacy STP enhancement (pre-RSTP)

---

## 📁 Files in This Repository

```
📦 uplinkfast-lab
 ┣ 📜 README.md
 ┣ 🖼️ topology.png
 ┣ 🖼️ verify.png
```

---

## ⚠️ Disclaimer

This lab is for **educational purposes only** and aligns with **Cisco CCNP SCOR** objectives.

---

