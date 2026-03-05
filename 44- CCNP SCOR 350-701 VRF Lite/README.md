

# 🧠 Design Summary

| Customer | Left LAN      | Right LAN     | VRF    | OSPF Process |
| -------- | ------------- | ------------- | ------ | ------------ |
| CUST_A   | 10.10.10.0/24 | 20.20.20.0/24 | CUST-A | 10           |
| CUST_B   | 10.10.10.0/24 | 20.20.20.0/24 | CUST-B | 20           |

Core link:
30.30.30.0/30 (Used inside both VRFs logically)

---

# 🔵 R1 CONFIGURATION (Core Left)

```bash
conf t

ip vrf CUST-A
 rd 1:1

ip vrf CUST-B
 rd 2:2
```

---

## Interfaces

```bash
! Customer A
interface f1/0
 ip vrf forwarding CUST-A
 ip address 10.10.10.1 255.255.255.0
 no shut

! Customer B
interface f1/1
 ip vrf forwarding CUST-B
 ip address 10.10.10.1 255.255.255.0
 no shut

! Core link for CUST_A
interface f0/0
 ip vrf forwarding CUST-A
 ip address 30.30.30.1 255.255.255.252
 no shut

! Subinterface for CUST_B core
interface f0/0.2
 encapsulation dot1Q 2
 ip vrf forwarding CUST-B
 ip address 30.30.30.5 255.255.255.252
```

(If no trunking allowed, use separate physical link simulation)

---

## OSPF for Customer A

```bash
router ospf 10 vrf CUST-A
 router-id 1.1.1.1
 network 10.10.10.0 0.0.0.255 area 0
 network 30.30.30.0 0.0.0.3 area 0
```

---

## OSPF for Customer B

```bash
router ospf 20 vrf CUST-B
 router-id 2.2.2.2
 network 10.10.10.0 0.0.0.255 area 0
 network 30.30.30.4 0.0.0.3 area 0
```

---

# 🔵 R2 CONFIGURATION (Core Right)

```bash
conf t

ip vrf CUST-A
 rd 1:1

ip vrf CUST-B
 rd 2:2
```

---

## Interfaces

```bash
! Customer A
interface f1/0
 ip vrf forwarding CUST-A
 ip address 20.20.20.1 255.255.255.0
 no shut

! Customer B
interface f1/1
 ip vrf forwarding CUST-B
 ip address 20.20.20.1 255.255.255.0
 no shut

! Core CUST_A
interface f0/0
 ip vrf forwarding CUST-A
 ip address 30.30.30.2 255.255.255.252
 no shut

! Core CUST_B
interface f0/0.2
 encapsulation dot1Q 2
 ip vrf forwarding CUST-B
 ip address 30.30.30.6 255.255.255.252
```

---

## OSPF CUST_A

```bash
router ospf 10 vrf CUST-A
 router-id 3.3.3.3
 network 20.20.20.0 0.0.0.255 area 0
 network 30.30.30.0 0.0.0.3 area 0
```

---

## OSPF CUST_B

```bash
router ospf 20 vrf CUST-B
 router-id 4.4.4.4
 network 20.20.20.0 0.0.0.255 area 0
 network 30.30.30.4 0.0.0.3 area 0
```

---

# 🟢 R3 (Customer A Left)

```bash
interface f0/0
 ip address 10.10.10.2 255.255.255.0
 no shut

router ospf 10
 router-id 5.5.5.5
 network 10.10.10.0 0.0.0.255 area 0
```

---

# 🟢 R4 (Customer B Left)

```bash
interface f0/0
 ip address 10.10.10.2 255.255.255.0
 no shut

router ospf 20
 router-id 6.6.6.6
 network 10.10.10.0 0.0.0.255 area 0
```

---

# 🟢 R5 (Customer A Right)

```bash
interface f0/0
 ip address 20.20.20.2 255.255.255.0
 no shut

router ospf 10
 router-id 7.7.7.7
 network 20.20.20.0 0.0.0.255 area 0
```

---

# 🟢 R6 (Customer B Right)

```bash
interface f0/0
 ip address 20.20.20.2 255.255.255.0
 no shut

router ospf 20
 router-id 8.8.8.8
 network 20.20.20.0 0.0.0.255 area 0
```

---

# 🔎 VERIFICATION

On R1:

```bash
show ip route vrf CUST-A
show ip route vrf CUST-B
```

Check OSPF neighbors:

```bash
show ip ospf neighbor vrf CUST-A
show ip ospf neighbor vrf CUST-B
```

Test:

```bash
ping vrf CUST-A 20.20.20.2
ping vrf CUST-B 20.20.20.2
```

---

# ✅ Expected Results

✔ Customer A reaches only Customer A
✔ Customer B reaches only Customer B
✔ Overlapping IPs coexist
✔ Separate OSPF instances per VRF
✔ Separate routing tables

---

# 📄 Updated README.md (OSPF Version)

```markdown
# VRF-Lite with OSPF Lab

## Overview

This lab demonstrates VRF-Lite with separate OSPF processes per VRF to support overlapping IP addressing.

Two customers use identical subnets:
- 10.10.10.0/24
- 20.20.20.0/24

Traffic isolation is achieved using:

- VRF-Lite
- OSPF per VRF
- Separate routing tables

---

## VRFs

- CUST-A (OSPF Process 10)
- CUST-B (OSPF Process 20)

---

## Key Features

- Separate OSPF adjacency per VRF
- Overlapping IP support
- Customer traffic isolation
- No MPLS required

---

## Verification

show ip vrf
show ip route vrf CUST-A
show ip route vrf CUST-B
show ip ospf neighbor vrf CUST-A
show ip ospf neighbor vrf CUST-B
```

---
