
# 🛠️ Detailed Multi-Region MSTP Lab Guide

This document contains the full configuration for the multi-region MSTP topology. This lab demonstrates how MSTP treats different regions as a single "Virtual Bridge".

## 🖼️ Network Topology

The setup uses four IOU switches with the following region assignments:

* **Region A:** IOU1 (Revision 10)
* **Region B:** IOU2 (Revision 20)
* **Region C:** IOU3 & IOU4 (Revision 30)

---

## ⌨️ Switch Configurations

### 1. Global MST Configuration (Consistent across all)

All switches must share the same VLAN-to-Instance mapping for consistent traffic handling.

**VLAN Mapping:**

* **Instance 1:** VLAN 10-19
* **Instance 2:** VLAN 20-29
* **Instance 3:** VLAN 30-39

---

### 2. Individual Switch CLI Commands

#### **IOU1 (Region A)**

```ios
conf t
hostname IOU1
!
spanning-tree mode mst
spanning-tree mst configuration
 name MST
 revision 10
 instance 1 vlan 10-19
 instance 2 vlan 20-29
 instance 3 vlan 30-39
exit
!
! Setting IOU1 as the CIST Root for the entire multi-region domain
spanning-tree mst 0 priority 4096

```

#### **IOU2 (Region B)**

```ios
conf t
hostname IOU2
!
spanning-tree mode mst
spanning-tree mst configuration
 name MST
 revision 20
 instance 1 vlan 10-19
 instance 2 vlan 20-29
 instance 3 vlan 30-39
exit

```

#### **IOU3 (Region C)**

```ios
conf t
hostname IOU3
!
spanning-tree mode mst
spanning-tree mst configuration
 name MST
 revision 30
 instance 1 vlan 10-19
 instance 2 vlan 20-29
 instance 3 vlan 30-39
exit
!
! Root placement within Region C
spanning-tree mst 3 root primary

```

#### **IOU4 (Region C)**

```ios
conf t
hostname IOU4
!
spanning-tree mode mst
spanning-tree mst configuration
 name MST
 revision 30
 instance 1 vlan 10-19
 instance 2 vlan 20-29
 instance 3 vlan 30-39
exit

```

---

## 🔍 Verification & Analysis

### Verify Region Identity

Run this on all switches to see why they are in different regions despite having the same name.

```bash
show spanning-tree mst configuration

```

* **Expected Result:** You will see Revision 10, 20, and 30 respectively.

### Check Boundary Ports

Because IOU1, IOU2, and the IOU3/4 pair are in different regions, their interconnecting ports will be labeled as **Boundary** ports.

```bash
show spanning-tree mst interface e0/0

```

* **Observation:** Look for the line `Bound: yes` in the output.

### Verify the CIST

The CIST (Instance 0) handles the loop-free topology between the regions.

```bash
show spanning-tree mst 0

```

---

