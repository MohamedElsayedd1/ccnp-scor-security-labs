

# MSTP Load Balancing Lab

This repository contains the configuration and topology details for a **Multiple Spanning Tree Protocol (MSTP)** lab. The goal of this lab is to demonstrate how to group multiple VLANs into instances to achieve efficient traffic distribution and redundancy in a switched network.

## 🌐 Topology Overview

The network consists of four IOU (IOS on Unix) switches connected in a square topology with additional diagonal cross-links for maximum redundancy, as illustrated in `
![](topology-1.png).

### Device Connectivity

| From Device | Port | To Device | Port |
| --- | --- | --- | --- |
| **IOU1** | e0/0 | **IOU2** | e0/0 |
| **IOU1** | e0/1 | **IOU3** | e0/1 |
| **IOU1** | e0/2 | **IOU4** | e0/2 |
| **IOU2** | e0/1 | **IOU4** | e0/1 |
| **IOU2** | e0/2 | **IOU3** | e0/2 |
| **IOU3** | e0/0 | **IOU4** | e0/0 |

## 🛠 MST Region Parameters

Based on `topology.png`, all switches must be configured with the following identical attributes to stay within the same MST region:

* **Region Name:** `MST`
* **Revision Number:** `100`
* **VLAN Mapping:**
* **Instance 1:** VLANs 10-19
* **Instance 2:** VLANs 20-29
* **Instance 3:** VLANs 30-39
* **Instance 0 (IST):** All other VLANs (default)



---

## 🚀 Configuration Guide

### 1. Global MST Configuration

Apply these settings to **all switches** (IOU1 through IOU4). If these do not match, the switches will treat each other as "External" to the region.

```ios
conf t
spanning-tree mode mst
!
spanning-tree mst configuration
 name MST
 revision 100
 instance 1 vlan 10-19
 instance 2 vlan 20-29
 instance 3 vlan 30-39
exit

```

### 2. Strategic Root Bridge Placement

To optimize the mesh shown in the topology, we distribute the Root Bridge role. This ensures that different links are blocked for different instances, utilizing all available bandwidth.

* **IOU1:** Primary Root for Instance 1
* **IOU2:** Primary Root for Instance 2
* **IOU3:** Primary Root for Instance 3

**Example Configuration (IOU1):**

```ios
spanning-tree mst 1 root primary
spanning-tree mst 2 root secondary

```

---

## 🔍 Verification & Troubleshooting

Use these commands to verify that the topology is loop-free and instances are mapped correctly:

* `show spanning-tree mst`: Displays the overall MST status and Root Bridge IDs.
* `show spanning-tree mst configuration`: Verifies the Region Name, Revision, and VLAN mapping.
* `show spanning-tree mst interface <int>`: Checks the port role (Root, Desg, Altn) for specific instances.

## 📝 Lab Objectives

1. **Region Consistency:** Change the revision number on **IOU4** and observe how it affects the `show spanning-tree mst` output (Boundary ports).
2. **Traffic Engineering:** Use port costs to ensure VLAN 10-19 traffic prefers the diagonal `e0/1` link over the `e0/0` link.
3. **Convergence Test:** Simulate a link failure on the cross-links and measure reconvergence time.

---
