# 🔐 CCNP SCOR 350-701 | Site-to-Site VPN using ASA Firewall (Lab 2 — Part 1)

> **Lab:** Multi-Site Routing Foundation — Inter-VLAN, DHCP, Static Routes, ASA NAT & Access Rules via ASDM  
> **Platform:** Cisco ASAv / IOU MLS / GNS3 / EVE-NG + ASDM  
> **Exam:** CCNP Security SCOR 350-701

---

## 📐 Topology

![Topology](screenshots/topology.png)

---

## 🗺️ Addressing Summary

### 🏢 HQ Site

| Component | Network / IP |
|-----------|-------------|
| VLAN 10 | 192.168.10.0/24 |
| VLAN 20 | 192.168.20.0/24 |
| ASA-1 Inside | 192.168.70.1/24 |
| ASA-1 Outside | 11.0.0.2/30 |
| HQ Router | 11.3.0.2/30 |

### 🌍 Branch 1

| Component | Network / IP |
|-----------|-------------|
| VLAN 30 | 192.168.30.0/24 |
| VLAN 40 | 192.168.40.0/24 |
| ASA-2 Inside | 192.168.80.1/24 |
| ASA-2 Outside | 11.1.0.2/30 |
| B1 Router | 11.4.0.2/30 |

### 🌎 Branch 2

| Component | Network / IP |
|-----------|-------------|
| VLAN 50 | 192.168.50.0/24 |
| VLAN 60 | 192.168.60.0/24 |
| ASA-3 Inside | 192.168.90.1/24 |
| ASA-3 Outside | 11.2.0.2/30 |
| B2 Router | 11.5.0.2/30 |

---

## 🎯 Lab Objectives

**Routing Objectives:**
- Configure Inter-VLAN routing using MLS SVIs on IOU1, IOU2, and IOU3
- Configure IOU switches as DHCP servers for each VLAN
- Configure default routes on IOU switches pointing to the ASA inside interfaces
- Configure static routes on ASA firewalls to reach internal VLANs
- Configure default routes from ASA firewalls toward the routers
- Configure default routes from HQ/Branch routers toward the ISP
- Configure ISP static routes to reach each site's public-facing ASA subnet

**ASA / Access Objectives:**
- Connect to each ASA firewall using ASDM
- Configure Dynamic PAT (NAT overload) on each ASA for internet access
- Configure access rules to allow inside hosts to reach outside

---

## 🔗 Final Connectivity Flow

```
PC → VLAN SVI (IOU) → ASA Inside → ASA Outside → Router → ISP
                                                         ↕
                                              (return path same in reverse)
```

---

## ✅ Step 1 — Inter-VLAN Routing on IOU Switches (MLS)

Enable Layer 3 routing on all three IOU switches first:

```
conf t
ip routing
```

### 🏢 IOU1 (HQ)

```
vlan 10
vlan 20

interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown

interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
```

### 🌍 IOU2 (Branch 1)

```
vlan 30
vlan 40

interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown

interface vlan 40
 ip address 192.168.40.1 255.255.255.0
 no shutdown
```

### 🌎 IOU3 (Branch 2)

```
vlan 50
vlan 60

interface vlan 50
 ip address 192.168.50.1 255.255.255.0
 no shutdown

interface vlan 60
 ip address 192.168.60.1 255.255.255.0
 no shutdown
```

---

## ✅ Step 2 — DHCP on IOU Switches

### IOU1 (HQ)

```
ip dhcp pool VLAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1

ip dhcp pool VLAN20
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
```

### IOU2 (Branch 1)

```
ip dhcp pool VLAN30
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1

ip dhcp pool VLAN40
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
```

### IOU3 (Branch 2)

```
ip dhcp pool VLAN50
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1

ip dhcp pool VLAN60
 network 192.168.60.0 255.255.255.0
 default-router 192.168.60.1
```

---

## ✅ Step 3 — Default Routes on IOU Switches (→ ASA Inside)

```
! IOU1 → ASA-1 Inside
ip route 0.0.0.0 0.0.0.0 192.168.70.1

! IOU2 → ASA-2 Inside
ip route 0.0.0.0 0.0.0.0 192.168.80.1

! IOU3 → ASA-3 Inside
ip route 0.0.0.0 0.0.0.0 192.168.90.1
```

---

## ✅ Step 4 — Static Routes on ASA Firewalls (→ Internal VLANs)

### ASA-1 (HQ)

```
route inside 192.168.10.0 255.255.255.0 192.168.70.2
route inside 192.168.20.0 255.255.255.0 192.168.70.2
```

### ASA-2 (Branch 1)

```
route inside 192.168.30.0 255.255.255.0 192.168.80.2
route inside 192.168.40.0 255.255.255.0 192.168.80.2
```

### ASA-3 (Branch 2)

```
route inside 192.168.50.0 255.255.255.0 192.168.90.2
route inside 192.168.60.0 255.255.255.0 192.168.90.2
```

---

## ✅ Step 5 — Default Routes on ASA Firewalls (→ Routers)

```
! ASA-1 → HQ Router
route outside 0.0.0.0 0.0.0.0 11.0.0.1

! ASA-2 → B1 Router
route outside 0.0.0.0 0.0.0.0 11.1.0.1

! ASA-3 → B2 Router
route outside 0.0.0.0 0.0.0.0 11.2.0.1
```

---

## ✅ Step 6 — Default Routes on HQ & Branch Routers (→ ISP)

```
! HQ Router
ip route 0.0.0.0 0.0.0.0 11.3.0.1

! B1 Router
ip route 0.0.0.0 0.0.0.0 11.4.0.1

! B2 Router
ip route 0.0.0.0 0.0.0.0 11.5.0.1
```

---

## ✅ Step 7 — ISP Router Static Routes (→ Public ASA Networks)

The ISP must have specific routes to reach each site's public-facing /30 subnet:

```
ip route 11.0.0.0 255.255.255.252 11.3.0.2
ip route 11.1.0.0 255.255.255.252 11.4.0.2
ip route 11.2.0.0 255.255.255.252 11.5.0.2
```

---

## 🖥️ Part 1 — Connect to ASA via ASDM

Perform the following steps on **each ASA**.

### Enable HTTP Server & ASDM Access (CLI)

```
conf t
interface management0/0
 nameif management
 security-level 100
 ip address 192.168.1.X 255.255.255.0
 no shutdown

http server enable
http 192.168.1.0 255.255.255.0 management
```

### Create Local Admin User

```
username admin password cisco privilege 15
aaa authentication http console LOCAL
```

### Launch ASDM

From the Management PC, open a browser and go to:

```
https://192.168.1.X
```

Accept the certificate warning and launch ASDM.

---

## 🌐 Part 2 — Configure Internet Access via ASDM (NAT + Access Rules)

**Goal:** Allow internal PCs to reach the ISP router via Dynamic PAT.

---

### ✅ 1️⃣ Configure Dynamic PAT (ASDM)

Navigate to:
**Configuration → Firewall → NAT Rules → Add**

| Field | Value |
|-------|-------|
| NAT Type | Dynamic PAT |
| Source Interface | inside |
| Destination Interface | outside |
| Source Address | 192.168.10.0/24, 192.168.20.0/24 (adjust per site) |
| Translated Address | Interface (outside IP) |

Equivalent CLI (generated by ASDM):

```
! ASA-1 — HQ VLANs
object network LAN-VLAN10
 subnet 192.168.10.0 255.255.255.0
 nat (inside,outside) dynamic interface

object network LAN-VLAN20
 subnet 192.168.20.0 255.255.255.0
 nat (inside,outside) dynamic interface
```

> Repeat on ASA-2 using subnets `192.168.30.0/24` and `192.168.40.0/24`,  
> and on ASA-3 using `192.168.50.0/24` and `192.168.60.0/24`.

---

### ✅ 2️⃣ Configure Access Rule (ASDM)

Navigate to:
**Configuration → Firewall → Access Rules → Add**

| Field | Value |
|-------|-------|
| Interface | inside |
| Action | Permit |
| Source | any |
| Destination | any |
| Service | ip |

Click **Apply**.

---

## 🧪 Verification Checklist

### On IOU Switches:

```
show ip route
show ip dhcp binding
```

### On ASA Firewalls:

```
show route
show nat
show conn
```

### On Routers:

```
show ip route
```

### End-to-End Test (from PC):

```
ping 11.3.0.1
```

A successful ping to the ISP confirms the full chain is working: DHCP → Inter-VLAN routing → Default routing → ASA NAT → Router → ISP.

---

## 📁 Repository Structure

```
.
├── README.md
└── screenshots/
    └── topology.png
```

---

## 📚 Related

- [Lab 1 — ASA Site-to-Site VPN (Simple ASDM Wizard)](../42-site-to-site-vpn-asa-lab1/README.md)
- [Lab 2 Part 2 — IPsec VPN on ASA (coming soon)](../44-site-to-site-vpn-asa-lab2-part2/README.md)
- [CCNP SCOR 350-701 Official Exam Topics](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)

---

> 💡 **Tip:** Place all screenshots in a `screenshots/` folder at the repo root for image links to render correctly on GitHub.
