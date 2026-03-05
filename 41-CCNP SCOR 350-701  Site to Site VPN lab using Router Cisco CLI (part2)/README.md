# 🔐 CCNP SCOR 350-701 | Site-to-Site VPN Lab using Router Cisco CLI (Part 2)

> **Lab:** IPsec Site-to-Site VPN — IKEv1 Phase 1 & Phase 2, Crypto Map, NAT Exemption  
> **Platform:** Cisco IOU / GNS3 / EVE-NG  
> **Exam:** CCNP Security SCOR 350-701  
> **Part 1:** [Inter-VLAN, DHCP, Static Routes, OSPF between ISPs, NAT PAT](../40-site-to-site-vpn-part1/README.md)

---

## 📐 Topology

![Topology](screenshots/topology.png)

---

## 📸 Screenshots

| Screenshot | Description |
|---|---|
| ![topology](screenshots/topology.png) | Lab Topology Overview |
| ![ISAKMP](screenshots/HQ_isakmp.png) | HQ — ISAKMP SA (Phase 1) |
| ![Transform Set](screenshots/HQ_ipsec_transformset.png) | HQ — IPsec Transform Set (Phase 2) |
| ![Crypto Map](screenshots/HQ_cryptomap.png) | HQ — Crypto Map |
| ![Tunnel Verify](screenshots/verify_tunneling.png) | Tunnel Verification (`show crypto ipsec sa`) |
| ![LAN Ping](screenshots/LAN_to_LAN_ping.png) | LAN-to-LAN Ping Test |
| ![Traffic Captured](screenshots/traffic_captured.png) | Wireshark — ESP Encrypted Traffic |

---

## 🧠 VPN Concept Overview

```
HQ LAN ──► HQ Router ──[ESP Encrypted Tunnel]──► Branch Router ──► Branch LAN
               ↑                                        ↑
           11.0.0.2                                11.2.0.2
           (ISP-1)                                  (ISP-2)
```

- **Phase 1 (ISAKMP):** Authenticates peers and establishes a secure management channel using pre-shared keys.
- **Phase 2 (IPsec):** Negotiates the actual data encryption tunnel using the transform set.
- **Crypto Map:** Ties together the peer address, transform set, and interesting traffic ACL.
- **NAT Exemption:** Ensures VPN-bound traffic is **not** NATted before being encrypted.

---

## 🔹 1️⃣ HQ Router — IPsec Site-to-Site VPN Configuration

### Phase 1 — ISAKMP Policy

```
crypto isakmp policy 10
 encryption aes
 hash sha256
 authentication pre-share
 group 5
 lifetime 86400
```

### Pre-Shared Key

```
crypto isakmp key CCNPSEC address 11.2.0.2
```

### Phase 2 — IPsec Transform Set

```
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
 mode tunnel
```

### Interesting Traffic ACL

```
ip access-list extended VPN-TRAFFIC
 permit ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip 192.168.10.0 0.0.0.255 192.168.40.0 0.0.0.255
 permit ip 192.168.10.0 0.0.0.255 192.168.60.0 0.0.0.255
 permit ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip 192.168.20.0 0.0.0.255 192.168.40.0 0.0.0.255
 permit ip 192.168.20.0 0.0.0.255 192.168.60.0 0.0.0.255
 permit ip 192.168.50.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip 192.168.50.0 0.0.0.255 192.168.40.0 0.0.0.255
 permit ip 192.168.50.0 0.0.0.255 192.168.60.0 0.0.0.255
```

### Crypto Map

```
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 11.2.0.2
 set transform-set VPN-SET
 match address VPN-TRAFFIC
```

### Apply to WAN Interface

```
interface s1/0
 crypto map VPN-MAP
```

### NAT Exemption (replace original NAT ACL)

```
ip access-list extended NAT-EXEMPT
 deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny ip 192.168.10.0 0.0.0.255 192.168.40.0 0.0.0.255
 deny ip 192.168.10.0 0.0.0.255 192.168.60.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.40.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.60.0 0.0.0.255
 deny ip 192.168.50.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny ip 192.168.50.0 0.0.0.255 192.168.40.0 0.0.0.255
 deny ip 192.168.50.0 0.0.0.255 192.168.60.0 0.0.0.255
 permit ip 192.168.10.0 0.0.0.255 any
 permit ip 192.168.20.0 0.0.0.255 any
 permit ip 192.168.50.0 0.0.0.255 any

ip nat inside source list NAT-EXEMPT interface s1/0 overload
```

---

## 🔹 2️⃣ Branch Router — IPsec Site-to-Site VPN Configuration

### Phase 1 — ISAKMP Policy

```
crypto isakmp policy 10
 encryption aes
 hash sha256
 authentication pre-share
 group 5
 lifetime 86400
```

### Pre-Shared Key

```
crypto isakmp key CCNPSEC address 11.0.0.2
```

### Phase 2 — IPsec Transform Set

```
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
 mode tunnel
```

### Interesting Traffic ACL

```
ip access-list extended VPN-TRAFFIC
 permit ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip 192.168.30.0 0.0.0.255 192.168.50.0 0.0.0.255
 permit ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip 192.168.40.0 0.0.0.255 192.168.50.0 0.0.0.255
 permit ip 192.168.60.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip 192.168.60.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip 192.168.60.0 0.0.0.255 192.168.50.0 0.0.0.255
```

### Crypto Map

```
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 11.0.0.2
 set transform-set VPN-SET
 match address VPN-TRAFFIC
```

### Apply to WAN Interface

```
interface s1/0
 crypto map VPN-MAP
```

### NAT Exemption (replace original NAT ACL)

```
ip access-list extended NAT-EXEMPT
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.50.0 0.0.0.255
 deny ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.40.0 0.0.0.255 192.168.50.0 0.0.0.255
 deny ip 192.168.60.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.60.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.60.0 0.0.0.255 192.168.50.0 0.0.0.255
 permit ip 192.168.30.0 0.0.0.255 any
 permit ip 192.168.40.0 0.0.0.255 any
 permit ip 192.168.60.0 0.0.0.255 any

ip nat inside source list NAT-EXEMPT interface s1/0 overload
```

---

## 🔥 Verification Commands

```
! Verify Phase 1 (ISAKMP SA)
show crypto isakmp sa

! Verify Phase 2 (IPsec SA) — check encaps/decaps counters
show crypto ipsec sa

! Verify Crypto Map
show crypto map

! Check ACLs
show ip access-lists VPN-TRAFFIC
show ip access-lists NAT-EXEMPT

! Confirm NAT is NOT translating VPN traffic
show ip nat translations
```

---

## ⚠️ Key Notes

**Why NAT Exemption is critical:**  
Without NAT exemption, VPN-bound traffic gets translated (NATted) before the router checks the crypto map. The remote peer receives packets with the public IP as source, causing the IPsec SA to never match — the tunnel will not form.

**ACL mirroring:**  
The `VPN-TRAFFIC` and `NAT-EXEMPT` ACLs on Branch are the exact mirror of HQ's ACLs (source/destination swapped). This is required for bidirectional tunnel matching.

**DH Group 5:**  
Group 5 (1536-bit) is used here for lab purposes. In production, use Group 14 (2048-bit) or higher.

---

## 📁 Repository Structure

```
.
├── README.md
├── configurations.txt
└── screenshots/
    ├── topology.png
    ├── HQ_isakmp.png
    ├── HQ_ipsec_transformset.png
    ├── HQ_cryptomap.png
    ├── verify_tunneling.png
    ├── LAN_to_LAN_ping.png
    └── traffic_captured.png
```

---

## 📚 Related

- [Part 1 — Inter-VLAN, DHCP, Static Routes, OSPF, NAT](../40-site-to-site-vpn-part1/README.md)
- [CCNP SCOR 350-701 Official Exam Topics](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)

---

> 💡 **Tip:** Place all screenshots in a `screenshots/` folder at the repo root for image links to render correctly on GitHub.
