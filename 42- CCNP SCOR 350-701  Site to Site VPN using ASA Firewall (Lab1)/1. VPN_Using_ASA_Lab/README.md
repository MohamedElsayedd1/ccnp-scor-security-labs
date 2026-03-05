# 🔐 CCNP SCOR 350-701 | Site-to-Site VPN using ASA Firewall (Lab 1)

> **Lab:** IPsec Site-to-Site VPN configured via ASDM Wizard on Cisco ASA Firewalls  
> **Platform:** Cisco ASAv / GNS3 / EVE-NG + ASDM  
> **Exam:** CCNP Security SCOR 350-701

---

## 📐 Topology

![Topology](screenshots/topology.png)

---

## 🗺️ Lab Addressing Summary

| Device | Interface | IP Address |
|--------|-----------|------------|
| ASA-1 | Inside | 192.168.10.0/24 |
| ASA-1 | Outside | 11.0.0.2 |
| ASA-2 | Inside | 192.168.20.0/24 |
| ASA-2 | Outside | 11.1.0.2 |
| Pre-Shared Key | — | `CCNPSEC` |

---

## 📸 Screenshots

| Screenshot | Description |
|---|---|
| ![topology](screenshots/topology.png) | Lab Topology Overview |
| ![VPN Wizard 1](screenshots/VPN_wizard1.png) | ASDM — VPN Wizard Step 1 (Tunnel Type) |
| ![VPN Wizard 2](screenshots/VPN_wizard2.png) | ASDM — VPN Wizard Step 2 (Peer & Auth) |
| ![Pre-Shared Key](screenshots/simple_config_preshared_key.png) | Pre-Shared Key Configuration |
| ![Network Object & NAT](screenshots/add_network_object_and_nat.png) | Add Network Object & NAT Exemption |
| ![NAT Exempt](screenshots/nat_exempt.png) | NAT Exemption Rule Verified |
| ![Config Summary](screenshots/config_summary.png) | ASDM Configuration Summary |
| ![VPN Verify](screenshots/VPN_verify.png) | VPN Session Verified (MM_ACTIVE) |
| ![Ping Test](screenshots/ping_test.png) | PC1 → PC2 Ping Test |
| ![Traffic Captured](screenshots/traffic_captured.png) | Wireshark — ESP Encrypted Traffic on ISP |

---

## 🧠 VPN Traffic Flow Overview

```
PC1 (192.168.10.x)
       │
   ASA-1 Inside (192.168.10.1)
       │
   ASA-1 Outside ──[ESP Encrypted]──► ASA-2 Outside
      (11.0.0.2)                         (11.1.0.2)
                                              │
                                       ASA-2 Inside (192.168.20.1)
                                              │
                                      PC2 (192.168.20.x)
```

- The ISP **only sees ESP-encrypted packets** between `11.0.0.2 ↔ 11.1.0.2`
- The original `192.168.10.x ↔ 192.168.20.x` traffic is **never visible** in transit

---

## 🧭 ASDM VPN Wizard Steps (ASA-1)

Navigate to:
**Wizards → VPN Wizards → Site-to-Site VPN Wizard**

---

### 1️⃣ VPN Tunnel Type

![VPN Wizard 1](screenshots/VPN_wizard1.png)

Select:
- ✔ **Site-to-Site VPN**
- ✔ **L2L (LAN-to-LAN)**

Click **Next**.

---

### 2️⃣ Peer Information & Authentication

![VPN Wizard 2](screenshots/VPN_wizard2.png)

![Pre-Shared Key](screenshots/simple_config_preshared_key.png)

| Field | Value |
|-------|-------|
| Peer IP Address | `11.1.0.2` |
| Authentication Method | Pre-Shared Key |
| Pre-Shared Key | `CCNPSEC` |
| Interface | `outside` |

Click **Next**.

---

### 3️⃣ Local Network

| Field | Value |
|-------|-------|
| Interface | Inside |
| Network | `192.168.10.0/24` |

---

### 4️⃣ Remote Network

| Field | Value |
|-------|-------|
| Remote Network | `192.168.20.0/24` |

Click **Next**.

---

### 5️⃣ IKE Policy (Phase 1)

Ensure both ASAs match exactly:

| Parameter | Value |
|-----------|-------|
| Encryption | AES |
| Hash | SHA |
| Authentication | Pre-Shared Key |
| DH Group | 5 |
| Lifetime | 86400 sec |

Click **Next**.

---

### 6️⃣ IPsec Proposal (Phase 2)

| Parameter | Value |
|-----------|-------|
| Encryption | AES |
| Integrity | SHA |

Click **Finish**.

---

## 🔁 Repeat on ASA-2 (Mirror Settings)

Same wizard steps with the following changes:

| Field | ASA-2 Value |
|-------|-------------|
| Peer IP Address | `11.0.0.2` |
| Local Network | `192.168.20.0/24` |
| Remote Network | `192.168.10.0/24` |
| Pre-Shared Key | `CCNPSEC` |

---

## 🔐 VERY IMPORTANT — NAT Exemption

The ASDM wizard usually creates NAT exemption automatically. **Always verify it exists.**

![Network Object & NAT](screenshots/add_network_object_and_nat.png)

![NAT Exempt](screenshots/nat_exempt.png)

Navigate to: **Configuration → Firewall → NAT Rules**

You should see a rule like:

```
Source:      192.168.10.0
Destination: 192.168.20.0
Action:      Static Identity NAT (NAT Exempt)
```

> ✅ Rule exists → you're good.  
> ❌ Rule missing → VPN will build but **no traffic will pass**.

### Equivalent CLI (if adding manually)

**ASA-1:**
```
object network LOCAL-NET
 subnet 192.168.10.0 255.255.255.0

object network REMOTE-NET
 subnet 192.168.20.0 255.255.255.0

nat (inside,outside) source static LOCAL-NET LOCAL-NET
                     destination static REMOTE-NET REMOTE-NET
```

**ASA-2:**
```
object network LOCAL-NET
 subnet 192.168.20.0 255.255.255.0

object network REMOTE-NET
 subnet 192.168.10.0 255.255.255.0

nat (inside,outside) source static LOCAL-NET LOCAL-NET
                     destination static REMOTE-NET REMOTE-NET
```

---

## 🚀 Testing & Verification

**From PC1:**
```
ping 192.168.20.x
```

**ASDM Monitoring:**  
Navigate to: **Monitoring → VPN → VPN Statistics → Sessions**

**CLI Verification:**
```
show crypto ikev1 sa
show crypto ipsec sa
show run crypto
show run nat
show route
```

**Expected output — Phase 1 UP:**
```
show crypto ikev1 sa
State : MM_ACTIVE
```

**Expected output — Phase 2 passing traffic:**
```
show crypto ipsec sa
#pkts encaps: X    ← increasing = traffic being encrypted
#pkts decaps: X    ← increasing = traffic being decrypted
```

---

## 🔍 How to Confirm Traffic Is Hidden

On the ISP router, run:
```
show ip traffic
```

**You WILL see:** ESP packets between `11.0.0.2 ↔ 11.1.0.2`  
**You will NOT see:** `192.168.10.x ↔ 192.168.20.x`

This confirms the original LAN traffic is fully encrypted inside the ESP tunnel.

![Traffic Captured](screenshots/traffic_captured.png)

---

## 🚨 Troubleshooting — Tunnel Builds But No Traffic Passes

90% of the time the cause is one of:

| # | Issue | Fix |
|---|-------|-----|
| 1 | NAT not exempted | Add identity NAT rule (see above) |
| 2 | Wrong local/remote network in wizard | Re-check ACL / crypto map |
| 3 | Inside interface security-level issue | Set `security-level 100` on inside |
| 4 | No default route to ISP | Add default route (see below) |

**Default route — verify on each ASA:**
```
! ASA-1
route outside 0.0.0.0 0.0.0.0 11.0.0.1

! ASA-2
route outside 0.0.0.0 0.0.0.0 11.1.0.1
```

**Quick diagnostic bundle to share when troubleshooting:**
```
show run crypto
show run nat
show route
show crypto ikev1 sa
show crypto ipsec sa
```

---

## 🎯 Final Result

When correctly configured:

- ✅ ISP only sees **encrypted ESP traffic** between the two outside IPs
- ✅ Inside networks (`192.168.10.0/24 ↔ 192.168.20.0/24`) communicate securely
- ✅ NAT does **not** modify VPN-bound traffic
- ✅ `show crypto ipsec sa` shows **encaps/decaps incrementing**

---

## 📁 Repository Structure

```
.
├── README.md
└── screenshots/
    ├── topology.png
    ├── VPN_wizard1.png
    ├── VPN_wizard2.png
    ├── simple_config_preshared_key.png
    ├── add_network_object_and_nat.png
    ├── nat_exempt.png
    ├── config_summary.png
    ├── VPN_verify.png
    ├── ping_test.png
    └── traffic_captured.png
```

---

## 📚 Related

- [Site-to-Site VPN using Router CLI — Part 1](../40-site-to-site-vpn-router-part1/README.md)
- [Site-to-Site VPN using Router CLI — Part 2](../41-site-to-site-vpn-router-part2/README.md)
- [CCNP SCOR 350-701 Official Exam Topics](https://www.cisco.com/c/en/us/training-events/training-certifications/exams/current-list/scor-350-701.html)

---

> 💡 **Tip:** Place all screenshots in a `screenshots/` folder at the repo root for image links to render correctly on GitHub.
