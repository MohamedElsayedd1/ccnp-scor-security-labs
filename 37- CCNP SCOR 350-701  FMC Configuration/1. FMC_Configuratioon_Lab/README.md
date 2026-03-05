# CCNP SCOR 350-701 | Cisco Firepower Management Center (FMC) Configuration

![Cisco FMC](https://img.shields.io/badge/Cisco-FMC-blue?style=for-the-badge&logo=cisco)
![FTD](https://img.shields.io/badge/Firepower-FTD-red?style=for-the-badge)
![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-green?style=for-the-badge)
![Centralized](https://img.shields.io/badge/Management-Centralized-orange?style=for-the-badge)

A comprehensive hands-on lab for configuring **Cisco Firepower Threat Defense (FTD)** using **Firepower Management Center (FMC)** — covering FTD registration, VLAN subinterfaces, inter-VLAN routing, DHCP, NAT, and Access Control Policies managed entirely through the FMC GUI.

---

## 📋 Table of Contents

- [Lab Overview](#-lab-overview)
- [Lab Topology](#-lab-topology)
- [Lab Objectives](#-lab-objectives)
- [Network Addressing](#-network-addressing)
- [Prerequisites](#-prerequisites)
- [Phase 1 — FTD Registration to FMC](#-phase-1--ftd-registration-to-fmc)
- [Phase 2 — Interface & Security Zone Configuration](#-phase-2--interface--security-zone-configuration)
- [Phase 3 — Switch Configuration](#-phase-3--switch-configuration)
- [Phase 4 — Inter-VLAN Routing](#-phase-4--inter-vlan-routing)
- [Phase 5 — DHCP Server Configuration](#-phase-5--dhcp-server-configuration)
- [Phase 6 — NAT Configuration](#-phase-6--nat-configuration)
- [Phase 7 — Access Control Policy](#-phase-7--access-control-policy)
- [Phase 8 — Deploy Configuration](#-phase-8--deploy-configuration)
- [Verification & Testing](#-verification--testing)
- [Traffic Flow Diagram](#-traffic-flow-diagram)
- [Screenshots](#-screenshots)
- [Troubleshooting](#-troubleshooting)
- [FDM vs FMC Comparison](#-fdm-vs-fmc-comparison)
- [Exam Tips](#-exam-tips)

---

## 🎯 Lab Overview

This lab demonstrates how to manage a **Cisco FTD firewall** using the **Firepower Management Center (FMC)** — Cisco's centralized, enterprise-grade security management platform. Unlike FDM (local management), FMC enables centralized policy control, advanced event correlation, and multi-device management from a single pane of glass.

**Key Technologies Covered:**
- FMC centralized management with pre-shared key registration
- FTD device onboarding and management
- VLAN subinterface configuration via FMC GUI
- Router-on-a-Stick inter-VLAN routing using FTD
- DHCP server provisioning from FMC
- Dynamic PAT for internet access
- Access Control Policy (ACP) for traffic enforcement

---

## 🌐 Lab Topology

![Lab Topology](topology.png)

### **Three-Zone Architecture:**

```
══════════════════════════════════════════════════════════════
         MANAGEMENT PLANE (192.168.1.0/24)
══════════════════════════════════════════════════════════════

  ┌──────────────────┐     ┌─────────────────┐
  │  FMCv7.2-1       │     │  FMC-MGMT Host  │
  │  192.168.1.100   │     │  192.168.1.101  │
  │  (Control Brain) │     │ (Admin PC/Browser)│
  └────────┬─────────┘     └────────┬────────┘
           │                        │
           └──────────┬─────────────┘
                   ┌──┴───┐
                   │ IOU2 │  (Mgmt Switch)
                   └──┬───┘
                      │
              FTD Mgmt (.1) 192.168.1.1

══════════════════════════════════════════════════════════════
         OUTSIDE / WAN ZONE (192.168.x.0/24 — VMnet8)
══════════════════════════════════════════════════════════════

         [Internet / ISP Gateway 192.168.x.2]
                        │
               FTD GigabitEthernet0/1
                  (Outside — .10)
                        │
                ┌───────┴────────┐
                │   Cisco FTD    │
                │ (FMC-Managed)  │
                └───────┬────────┘
               FTD GigabitEthernet0/0
                  (Inside Trunk)

══════════════════════════════════════════════════════════════
         INSIDE / TRUST ZONE (VLANs)
══════════════════════════════════════════════════════════════

                   ┌──────┐
                   │ IOU1 │  (Distribution Switch)
                   └──┬───┘
          ┌───────────┴───────────┐
          │                       │
       VLAN 10                 VLAN 20
  (192.168.10.0/24)        (192.168.20.0/24)
       VMnet3                  VMnet4
          │                       │
        [PC]                    [PC1]
   192.168.10.x             192.168.20.x
```

---

## 📝 Lab Objectives

| # | Objective | Phase | Status |
|---|-----------|-------|--------|
| 1 | Configure FTD to be managed by FMC using pre-shared key `CISCO` | Phase 1 | ✅ |
| 2 | Assign IP addresses to FTD and FMC interfaces per topology | Phase 1–2 | ✅ |
| 3 | Create VLAN 10 and VLAN 20 subinterfaces on FTD | Phase 2 | ✅ |
| 4 | Assign VLAN membership on distribution switch (IOU1) | Phase 3 | ✅ |
| 5 | Configure inter-VLAN routing via FTD using FMC | Phase 4 | ✅ |
| 6 | Configure FTD as DHCP server for both VLANs via FMC | Phase 5 | ✅ |
| 7 | Configure FTD to connect to the internet via FMC | Phase 6 | ✅ |
| 8 | Allow VLAN 10 and VLAN 20 to access the internet via FMC | Phase 7 | ✅ |

---

## 📐 Network Addressing

### **Management Plane (192.168.1.0/24)**

| Device | Interface | IP Address | Role |
|--------|-----------|------------|------|
| **FMCv7.2-1** | Management | 192.168.1.100 | FMC Controller |
| **FMC-MGMT Host** | NIC | 192.168.1.101 | Admin Browser Access |
| **FTD** | Management0/0 | 192.168.1.1 | FTD Management Port |

### **Outside Zone (VMnet8 — 192.168.x.0/24)**

| Device | Interface | IP Address | Role |
|--------|-----------|------------|------|
| **FTD** | GigabitEthernet0/1 | 192.168.x.10/24 | Outside (Internet) |
| **ISP Gateway** | — | 192.168.x.2 | Default Gateway |

### **Inside Zone — VLANs**

| VLAN | Interface | Gateway | Subnet | DHCP Pool |
|------|-----------|---------|--------|-----------|
| **VLAN 10** | Gig0/0.10 | 192.168.10.1 | 192.168.10.0/24 | .10 – .100 |
| **VLAN 20** | Gig0/0.20 | 192.168.20.1 | 192.168.20.0/24 | .10 – .100 |

---

## ⚙️ Prerequisites

**Hardware / Software:**
- Cisco FTDv (virtual appliance — GNS3, EVE-NG, or CML)
- Cisco FMCv 7.2+ (VMware ESXi or workstation)
- IOU / IOSvL2 for virtual switching
- FMC-MGMT host (Windows/Linux with browser)

**Network Connectivity Requirements:**
- FMC must reach FTD management IP (192.168.1.1)
- FTD management must reach FMC IP (192.168.1.100)
- FMC-MGMT host must reach FMC on port 443

**Default Credentials:**

| Device | Username | Password |
|--------|----------|----------|
| FTD CLI | `admin` | `Admin123` |
| FMC Web UI | `admin` | `Admin123` |

> ⚠️ **Pre-Shared Key for Registration:** `CISCO`

---

## 🔑 Phase 1 — FTD Registration to FMC

### Step 1.1 — Configure Management IP on FTD (CLI)

Connect to the FTD via **Console** and set the management interface:

```bash
configure network ipv4 manual 192.168.1.1 255.255.255.0 192.168.1.254
configure network dns servers 8.8.8.8
configure network hostname FTD
```

Verify the network configuration:

```bash
show network
```

Expected output:
```
Management port:        8305
IPv4 Default route
  Gateway:              192.168.1.254

======================[ eth0 ]======================
State                         : Enabled
Channels                      : Management & Events
Mode                          : Non-Autonegotiation
MDI/MDIX                      : Auto/MDIX
MTU                           : 1500
Address                       : 192.168.1.1
Netmask                       : 255.255.255.0
```

---

### Step 1.2 — Register FTD to FMC (CLI)

On the FTD CLI, point it to the FMC using the pre-shared key:

```bash
configure manager add 192.168.1.100 CISCO
```

| Parameter | Value | Description |
|-----------|-------|-------------|
| `192.168.1.100` | FMC IP | IP address of FMCv |
| `CISCO` | Registration Key | Pre-shared key (case-sensitive) |

Expected output:
```
Manager successfully configured.
Please make note of reg_key as this will be required while adding Device in FMC.
```

Verify manager status:
```bash
show managers
```

Expected:
```
Host                   : 192.168.1.100
Registration          : Pending
RPC Status            :
```

---

### Step 1.3 — Add FTD Device in FMC GUI

![FMC Configuration](FMC_config.png)

Open browser on FMC-MGMT and navigate to:
```
https://192.168.1.100
```

Log in with: `admin` / `Admin123`

Navigate to:
```
Devices ➜ Device Management ➜ Add ➜ Add Device
```

Fill in the registration form:

| Field | Value |
|-------|-------|
| **Host** | `192.168.1.1` |
| **Display Name** | `FTD` |
| **Registration Key** | `CISCO` |
| **Access Control Policy** | `Create New` → Name: `FTD_ACP` |
| **Performance Tier** | FTDv — FTDv10 (or appropriate tier) |
| **Transfer Packets** | ✅ Enabled |

Click **Register** and wait for the device to be added (may take 2–5 minutes).

---

### Step 1.4 — Verify FTD is Managed by FMC

![Managed by FMC](managed_by_FMC.png)

After successful registration:

**In FMC:** `Devices ➜ Device Management`

You should see:
```
✅ FTD   |   192.168.1.1   |   Online   |   FTDv   |   7.2.x
```

**On FTD CLI:**
```bash
show managers
```

Expected:
```
Host                   : 192.168.1.100
Registration          : Completed
```

![FTD Added](FTD_Added.png)

---

## 🔌 Phase 2 — Interface & Security Zone Configuration

![Configure Interfaces](configure_interfaces.png)

Navigate in FMC to:
```
Devices ➜ Device Management ➜ Edit FTD (pencil icon)
➜ Interfaces tab
```

---

### Step 2.1 — Configure Outside Interface (GigabitEthernet0/1)

1. Click **Edit** on `GigabitEthernet0/1`
2. Configure the **General** tab:

| Field | Value |
|-------|-------|
| **Name** | `outside` |
| **Enabled** | ✅ |
| **Mode** | None |
| **Security Zone** | Create new → `OUTSIDE` |
| **Description** | Internet-facing interface |

3. Configure the **IPv4** tab:

| Field | Value |
|-------|-------|
| **IPv4 Configuration** | Static |
| **IP Address** | `192.168.x.10` |
| **Subnet Mask** | `255.255.255.0` |

4. Click **OK**

---

### Step 2.2 — Enable Parent Inside Interface (GigabitEthernet0/0)

1. Click **Edit** on `GigabitEthernet0/0`
2. Toggle **Enabled** to ON
3. Leave IPv4 **blank** — this is the trunk parent, no IP needed
4. Click **OK**

> ⚠️ **Important:** Do NOT assign an IP to the physical parent interface. IPs live on the subinterfaces only.

---

### Step 2.3 — Create VLAN 10 Subinterface

![Subinterfaces](subinterfaces.png)

1. Click **Add Interfaces ➜ Sub Interface**
2. Configure:

| Field | Value |
|-------|-------|
| **Parent Interface** | GigabitEthernet0/0 |
| **Sub Interface ID** | 10 |
| **VLAN ID** | 10 |
| **Name** | `inside_vlan10` |
| **Enabled** | ✅ |
| **Security Zone** | Create new → `INSIDE` |
| **IPv4 Mode** | Static |
| **IP Address** | `192.168.10.1` |
| **Subnet Mask** | `255.255.255.0` |

3. Click **OK**

---

### Step 2.4 — Create VLAN 20 Subinterface

1. Click **Add Interfaces ➜ Sub Interface** again
2. Configure:

| Field | Value |
|-------|-------|
| **Parent Interface** | GigabitEthernet0/0 |
| **Sub Interface ID** | 20 |
| **VLAN ID** | 20 |
| **Name** | `inside_vlan20` |
| **Enabled** | ✅ |
| **Security Zone** | `INSIDE` (use existing zone) |
| **IPv4 Mode** | Static |
| **IP Address** | `192.168.20.1` |
| **Subnet Mask** | `255.255.255.0` |

3. Click **OK**

> 💡 **Tip:** Both VLAN subinterfaces share the same `INSIDE` security zone — this allows a single zone-based policy to apply to all internal VLANs.

---

### Security Zone Summary

| Zone Name | Interfaces | Purpose |
|-----------|------------|---------|
| `OUTSIDE` | GigabitEthernet0/1 | Untrusted — Internet |
| `INSIDE` | Gig0/0.10, Gig0/0.20 | Trusted — Internal VLANs |

---

## 🔀 Phase 3 — Switch Configuration (IOU1)

![Switch Configuration](switch_config.png)

The IOU1 distribution switch connects internal PCs to the FTD. The uplink to FTD must be a **trunk** and client-facing ports must be **access** ports.

### Step 3.1 — Create VLANs

```bash
IOU1# configure terminal

IOU1(config)# vlan 10
IOU1(config-vlan)# name VLAN10_Users
IOU1(config-vlan)# exit

IOU1(config)# vlan 20
IOU1(config-vlan)# name VLAN20_Users
IOU1(config-vlan)# exit
```

---

### Step 3.2 — Configure Trunk Port (Uplink to FTD Gig0/0)

```bash
IOU1(config)# interface Ethernet0/0
IOU1(config-if)# description Trunk_to_FTD_Gig0/0
IOU1(config-if)# switchport trunk encapsulation dot1q
IOU1(config-if)# switchport mode trunk
IOU1(config-if)# switchport trunk allowed vlan 10,20
IOU1(config-if)# no shutdown
IOU1(config-if)# exit
```

---

### Step 3.3 — Configure Access Port for VLAN 10

```bash
IOU1(config)# interface Ethernet0/1
IOU1(config-if)# description PC_VLAN10
IOU1(config-if)# switchport mode access
IOU1(config-if)# switchport access vlan 10
IOU1(config-if)# no shutdown
IOU1(config-if)# exit
```

---

### Step 3.4 — Configure Access Port for VLAN 20

```bash
IOU1(config)# interface Ethernet0/2
IOU1(config-if)# description PC1_VLAN20
IOU1(config-if)# switchport mode access
IOU1(config-if)# switchport access vlan 20
IOU1(config-if)# no shutdown
IOU1(config-if)# exit

IOU1(config)# end
IOU1# write memory
```

---

### Step 3.5 — Verify Switch Configuration

```bash
IOU1# show vlan brief
IOU1# show interfaces trunk
IOU1# show interfaces status
```

Expected trunk output:
```
Port        Mode       Encapsulation   Status        Native vlan
Et0/0       on         802.1q          trunking      1

Port       Vlans allowed on trunk
Et0/0      10,20
```

---

## 🔁 Phase 4 — Inter-VLAN Routing

With FMC-managed FTD, **inter-VLAN routing is automatic** once the subinterfaces are configured:

```
How It Works:
┌─────────────────────────────────────────────────┐
│ PC (VLAN 10) sends packet to 192.168.20.x       │
│     ↓                                           │
│ Switch forwards tagged frame (VLAN 10 tag)      │
│     ↓                                           │
│ FTD Gig0/0.10 receives → strips VLAN tag        │
│     ↓                                           │
│ FTD routing table: 192.168.20.0 → Gig0/0.20     │
│     ↓                                           │
│ FTD forwards → Gig0/0.20 → adds VLAN 20 tag     │
│     ↓                                           │
│ Switch → Access port → PC1 (VLAN 20)            │
└─────────────────────────────────────────────────┘
```

> ✅ **No routing configuration required on IOU1** — FTD acts as the Layer 3 gateway for all VLANs (Router-on-a-Stick model).

> ✅ **No additional FMC routing configuration needed** — the directly connected routes for `192.168.10.0/24` and `192.168.20.0/24` are automatically added when subinterfaces are activated.

---

## 📡 Phase 5 — DHCP Server Configuration

![DHCP Server](DHCP_Server.png)

Navigate in FMC to:
```
Devices ➜ Device Management ➜ Edit FTD ➜ DHCP tab
```

Or alternatively:
```
Devices ➜ DHCP ➜ Add DHCP Server
```

---

### Step 5.1 — DHCP Server for VLAN 10

1. Click **Add**
2. Configure:

| Field | Value |
|-------|-------|
| **Interface** | `inside_vlan10` |
| **Address Pool — Start** | `192.168.10.10` |
| **Address Pool — End** | `192.168.10.100` |
| **Enable DHCP Server** | ✅ |

3. Click the **DNS/WINS** tab:

| Field | Value |
|-------|-------|
| **Domain Name** | `lab.local` |
| **DNS Server 1** | `8.8.8.8` |
| **DNS Server 2** | `8.8.4.4` |

4. Click **OK**

---

### Step 5.2 — DHCP Server for VLAN 20

1. Click **Add** again
2. Configure:

| Field | Value |
|-------|-------|
| **Interface** | `inside_vlan20` |
| **Address Pool — Start** | `192.168.20.10` |
| **Address Pool — End** | `192.168.20.100` |
| **Enable DHCP Server** | ✅ |

3. Click the **DNS/WINS** tab:

| Field | Value |
|-------|-------|
| **Domain Name** | `lab.local` |
| **DNS Server 1** | `8.8.8.8` |
| **DNS Server 2** | `8.8.4.4` |

4. Click **OK**

### DHCP Summary Table

| VLAN | Interface | Pool Start | Pool End | Gateway (Auto) | DNS |
|------|-----------|------------|----------|----------------|-----|
| 10 | inside_vlan10 | 192.168.10.10 | 192.168.10.100 | 192.168.10.1 | 8.8.8.8 |
| 20 | inside_vlan20 | 192.168.20.10 | 192.168.20.100 | 192.168.20.1 | 8.8.8.8 |

---

## 🌍 Phase 6 — NAT Configuration

![NAT Rules](NAT_Rules.png)

### Step 6.1 — Configure Default Route

![Default Route](Default_route.png)

Navigate to:
```
Devices ➜ Device Management ➜ Edit FTD ➜ Routing tab ➜ Static Route ➜ Add Route
```

| Field | Value |
|-------|-------|
| **Interface** | `outside` |
| **Network** | `any` (IPv4 default) |
| **Gateway** | `192.168.x.2` *(ISP gateway — VMnet8)* |
| **Metric** | 1 |

Click **OK**

---

### Step 6.2 — Create NAT Policy

Navigate to:
```
Policies ➜ NAT ➜ New Policy ➜ Threat Defense NAT
```

Name the policy: `FTD_NAT_Policy`

Assign to device: `FTD`

Click **Save**

---

### Step 6.3 — Add Dynamic PAT Rule

1. Click **Add Rule**
2. Configure:

| Field | Value |
|-------|-------|
| **NAT Rule** | Auto NAT Rule |
| **Type** | Dynamic |
| **Original Packet — Source Interface** | `INSIDE` |
| **Original Packet — Source Address** | `any` |
| **Translated Packet — Destination Interface** | `outside` |
| **Translated Packet — Source Address** | `Destination Interface IP` |

3. Click **Save**

> 💡 **How PAT Works Here:**
> ```
> VLAN 10 PC: 192.168.10.50 ──┐
>                              ├──► PAT ──► 192.168.x.10 ──► Internet
> VLAN 20 PC: 192.168.20.50 ──┘
> (Many-to-one using FTD outside IP)
> ```

---

## 🔐 Phase 7 — Access Control Policy

Navigate to:
```
Policies ➜ Access Control ➜ Edit FTD_ACP
```

### Rule Processing Order

```
┌─────┬──────────────────────────────┬──────────┬───────────────────────────┐
│  #  │ Rule Name                    │ Action   │ Purpose                   │
├─────┼──────────────────────────────┼──────────┼───────────────────────────┤
│  1  │ Block_Facebook               │ BLOCK 🔴 │ App-layer Facebook block   │
│  2  │ Allow_VLAN10_VLAN20_Internet │ ALLOW 🟢 │ Permit VLANs to internet   │
│  3  │ Default Action               │ BLOCK 🔴 │ Implicit deny all          │
└─────┴──────────────────────────────┴──────────┴───────────────────────────┘
```

---

### Step 7.1 — Allow Internet Access for Both VLANs

![VLAN to Internet Policy](VLANs_To_Internet_Policy.png)

1. Click **Add Rule**
2. Configure the **Basic** tab:

| Field | Value |
|-------|-------|
| **Name** | `Allow_VLAN10_VLAN20_Internet` |
| **Action** | `Allow` |
| **Insert** | At the bottom |

3. Configure the **Zones** tab:

| Field | Value |
|-------|-------|
| **Source Zones** | `INSIDE` |
| **Destination Zone** | `OUTSIDE` |

4. Configure the **Networks** tab:

| Field | Value |
|-------|-------|
| **Source Networks** | `192.168.10.0/24`, `192.168.20.0/24` |
| **Destination Networks** | `any` |

5. Configure the **Logging** tab:
   - ✅ `Log at End of Connection`
   - ✅ `Send Connection Events to` → FMC

6. Click **OK**

---

### Step 7.2 — Configure VLAN 10 and VLAN 20 Policy

![VLAN 10 and VLAN 20 Policy](VLAN10_And_VLAN20_Policy.png)

This view in FMC shows the combined security zones policy that governs both internal VLAN segments. The `INSIDE` zone groups both subinterfaces, meaning a single rule covers both VLANs simultaneously.

---

### Step 7.3 — Block Facebook (Application Layer)

![Block Facebook Policy](Block_facebook_policy.png)

1. Click **Add Rule**
2. Set the position to **1** (top of list — must be above Allow rule)
3. Configure the **Basic** tab:

| Field | Value |
|-------|-------|
| **Name** | `Block_Facebook` |
| **Action** | `Block` |

4. Configure the **Zones** tab:

| Field | Value |
|-------|-------|
| **Source Zones** | `INSIDE` |
| **Destination Zone** | `OUTSIDE` |

5. Click the **Applications** tab:
   - Search: `Facebook`
   - Select ✅ **Facebook**
   - Select ✅ **Facebook Messenger** *(optional)*
   - Click **Add to Rule**

6. **Logging** tab → Enable both beginning and end of connection logging

7. Click **OK**

---

### Step 7.4 — Set Default Action

At the bottom of the Access Control Policy:

```
Default Action: Block All Traffic
☑ Log at End of Connection
```

> This ensures any traffic not explicitly permitted is silently dropped and logged.

---

## 🚀 Phase 8 — Deploy Configuration

> ⚠️ **Nothing applies to the FTD until you deploy from FMC!**

### Step 8.1 — Initiate Deployment

1. Click the **Deploy** button (🔄) in the upper-right corner of FMC
2. Select your **FTD device** from the list
3. Review the **Deployment Preview** — verify what changes will be pushed
4. Click **Deploy Now**

### Deployment Progress:

```
[▓▓▓▓▓░░░░░]  Compiling Access Control Policy...
[▓▓▓▓▓▓▓░░░]  Applying NAT Rules...
[▓▓▓▓▓▓▓▓▓░]  Pushing Routing Configuration...
[▓▓▓▓▓▓▓▓▓▓]  ✅ Deployment Successful!
```

### Step 8.2 — Monitor Deployment

Navigate to:
```
Deploy ➜ Deployment History
```

Confirm status shows: **✅ Succeeded**

---

## ✅ Verification & Testing

### Verify FTD Registration

On FTD CLI:
```bash
show managers
```

Expected:
```
Host          : 192.168.1.100
Registration  : Completed
RPC Status    :
```

---

### Verify Interfaces

On FTD CLI:
```bash
show interface ip brief
```

Expected:
```
Interface            IP-Address      OK? Method Status Protocol
GigabitEthernet0/1   192.168.x.10   YES manual up     up
GigabitEthernet0/0   unassigned      YES unset  up     up
GigabitEthernet0/0.10 192.168.10.1  YES manual up     up
GigabitEthernet0/0.20 192.168.20.1  YES manual up     up
Management0/0        192.168.1.1    YES manual up     up
```

---

### Verify Routing Table

```bash
show route
```

Expected:
```
S*   0.0.0.0/0 [1/0] via 192.168.x.2, outside
C    192.168.10.0/24 is directly connected, inside_vlan10
C    192.168.20.0/24 is directly connected, inside_vlan20
C    192.168.x.0/24 is directly connected, outside
C    192.168.1.0/24 is directly connected, management0/0
```

---

### Verify DHCP on Client PCs

**On PC (VLAN 10):**
```
ipconfig /release
ipconfig /renew
ipconfig /all
```

Expected: IP in range `192.168.10.10 – 192.168.10.100`, Gateway `192.168.10.1`

**On PC1 (VLAN 20):**

Expected: IP in range `192.168.20.10 – 192.168.20.100`, Gateway `192.168.20.1`

---

### Verify Inter-VLAN Routing

**From PC (VLAN 10):**
```
ping 192.168.10.1    ✅ Gateway (VLAN 10 subinterface)
ping 192.168.20.1    ✅ VLAN 20 gateway (inter-VLAN route)
ping 192.168.20.50   ✅ PC1 in VLAN 20
```

---

### Verify Internet Access

**From PC or PC1:**
```
ping 8.8.8.8         ✅ Internet connectivity
ping 1.1.1.1         ✅ Cloudflare DNS
```

---

### Verify Facebook is Blocked

**From any internal PC:**
```
ping www.facebook.com    ❌ Should fail — blocked by FTD
```

Or open browser → `https://www.facebook.com` → Connection reset/refused

---

### Verify in FMC — Monitor Traffic

Navigate to:
```
Analysis ➜ Connections ➜ Events
```

You should see:
- **Allow** entries for internet traffic
- **Block** entries with `Block_Facebook` rule name when Facebook is accessed

---

### FTD CLI Verification Commands

```bash
# Active connections
show conn

# NAT translations
show xlate
show nat

# DHCP leases
show dhcp lease

# Access list counters
show access-list

# System stats
show version
show cpu usage
show memory

# Capture packets on interface
capture CAP interface inside_vlan10 match ip any any
show capture CAP
```

---

## 📊 Traffic Flow Diagram

```
PC (VLAN 10)
192.168.10.50
     │
     │  VLAN 10 tagged frame
     ▼
IOU1 Distribution Switch
     │
     │  802.1Q Trunk (VLAN 10 + VLAN 20)
     ▼
FTD Gig0/0.10 (192.168.10.1)
     │
     │  FTD strips VLAN tag
     │  Layer 7 inspection (AVC/IPS/AMP)
     │  ACP Policy: Allow_VLAN10_VLAN20_Internet ✅
     │  NAT: 192.168.10.50 → 192.168.x.10 (PAT)
     ▼
FTD Gig0/1 (Outside)
     │
     │  Packet exits with public IP
     ▼
ISP Gateway (192.168.x.2)
     │
     ▼
🌐 Internet
```

---

## 📸 Screenshots

| Screenshot | Description |
|------------|-------------|
| ![Topology](topology.png) | **Network Topology** — Three-zone architecture (Mgmt, Outside, Inside) |
| ![Objectives](objective.png) | **Lab Objectives** — Summary of all configuration goals |
| ![FMC Config](FMC_config.png) | **FMC Web UI** — Add Device registration form |
| ![FTD Added](FTD_Added.png) | **FTD Successfully Registered** — Device Management view |
| ![Managed by FMC](managed_by_FMC.png) | **FTD Managed Status** — Showing Online/Managed state |
| ![Configure Interfaces](configure_interfaces.png) | **Interface Configuration** — FTD interfaces in FMC |
| ![Subinterfaces](subinterfaces.png) | **VLAN Subinterfaces** — Gig0/0.10 and Gig0/0.20 created |
| ![Switch Config](switch_config.png) | **IOU1 Switch** — Trunk and access port configuration |
| ![DHCP Server](DHCP_Server.png) | **DHCP Server** — Pools for VLAN 10 and VLAN 20 |
| ![Default Route](Default_route.png) | **Default Route** — Static route to ISP gateway |
| ![NAT Rules](NAT_Rules.png) | **NAT Policy** — Dynamic PAT rule for internet access |
| ![VLAN Policy](VLAN10_And_VLAN20_Policy.png) | **VLAN Access Policy** — Combined INSIDE zone rules |
| ![Internet Policy](VLANs_To_Internet_Policy.png) | **Internet Allow Rule** — Permitting VLANs to OUTSIDE |
| ![Block Facebook](Block_facebook_policy.png) | **Block Facebook** — Layer 7 AVC application rule |

---

## 🐛 Troubleshooting

### ❌ FTD Not Registering to FMC

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| `show managers` shows `Pending` | FMC hasn't accepted device | Add device in FMC GUI with matching key |
| Connection timeout | Network unreachable | Verify 192.168.1.100 is reachable from FTD (`ping 192.168.1.100`) |
| Registration key mismatch | Typo in CISCO key | Re-run `configure manager add` with exact key — case sensitive |
| FMC not reachable | Wrong FMC IP | Verify FMC management IP assignment |

### ❌ Interfaces Not Showing in FMC

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| No interfaces listed | Registration not complete | Wait and refresh FMC page |
| Subinterfaces missing | Parent not enabled | Enable GigabitEthernet0/0 first, then add subinterfaces |

### ❌ DHCP Not Assigning Addresses

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| PC gets 169.254.x.x | DHCP not deployed | Click Deploy in FMC |
| DHCP pool overlap | Wrong pool range | Verify pools don't overlap between VLANs |
| Wrong VLAN on switch | Misconfigured access port | Check `show vlan brief` on IOU1 |

### ❌ No Internet Access

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| Can ping gateway, not internet | Missing default route | Add `0.0.0.0/0` static route via ISP gateway in FMC |
| Ping works, HTTP fails | ACL blocking | Review ACP — ensure Allow rule covers INSIDE → OUTSIDE |
| NAT not working | PAT rule not deployed | Deploy changes in FMC |

### ❌ Facebook Still Accessible

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| Facebook loads normally | Block rule below Allow rule | Move `Block_Facebook` to **Position 1** |
| Partial block | DoH in browser | Disable DNS over HTTPS in browser settings |
| Still accessible | VDB outdated | Update VDB: `System ➜ Updates ➜ Rule Updates` |

---

## ⚖️ FDM vs FMC Comparison

| Feature | FDM (Local) | FMC (Centralized) |
|---------|-------------|-------------------|
| **Management Location** | On-box web UI | Separate appliance/VM |
| **Max Devices** | 1 | Up to 750 |
| **Pre-Shared Key** | Not needed | Required (`CISCO` in this lab) |
| **Event Correlation** | Basic | Advanced (Analysis tab) |
| **Policy Templates** | None | Yes |
| **Multi-Tenancy** | No | Yes (Domains) |
| **API** | Limited | Full REST API |
| **Connection Events** | Local only | Centralized Analysis |
| **Best For** | SMB / Branch | Enterprise / Multi-site |
| **Requires Extra HW/VM** | ❌ | ✅ (FMCv or physical) |
| **Registration Method** | N/A | Pre-shared key + GUI |

---

## 🎓 Exam Tips

### Key Concepts for SCOR 350-701:

✅ **FMC Registration Process:**
- FTD side: `configure manager add <FMC-IP> <KEY>`
- FMC side: `Devices ➜ Device Management ➜ Add Device` + matching key
- Registration key is **case-sensitive**

✅ **Security Zones:**
- Zones group interfaces for policy application
- INSIDE zone can contain multiple subinterfaces
- Zone-based rules apply to all interfaces in that zone

✅ **Router-on-a-Stick with FTD:**
- Physical interface = trunk (no IP)
- Subinterfaces = Layer 3 gateways per VLAN
- FTD routes between subnets automatically via connected routes

✅ **ACP Rule Order:**
- Top-down processing — **first match wins**
- Block rules must be above Allow rules for same traffic
- Default action = implicit deny at bottom

✅ **Deploy Requirement:**
- All FMC changes are **staged** until deployed
- No configuration takes effect without explicit **Deploy**
- Monitor deployment status under `Deploy ➜ Deployment History`

✅ **NAT on FTD via FMC:**
- Auto NAT → per-object, simple cases
- Manual NAT → ordered, complex scenarios
- PAT = many-to-one using interface IP

---

## 📚 Additional Resources

| Resource | Description |
|----------|-------------|
| [Cisco FMC Admin Guide](https://www.cisco.com/c/en/us/td/docs/security/firepower/70/configuration/guide/fpmc-config-guide-v70.html) | Official FMC configuration documentation |
| [FTD Getting Started](https://www.cisco.com/c/en/us/td/docs/security/firepower/quick_start/fmc/ftd-fmc-qsg.html) | Quick start guide for FTD with FMC |
| [Cisco Talos](https://talosintelligence.com) | Threat intelligence powering AVC/IPS |
| [SCOR 350-701 Exam Topics](https://learningnetwork.cisco.com/s/scor-exam-topics) | Official exam blueprint |
| [Cisco dCloud](https://dcloud.cisco.com) | Free FMC/FTD lab sandboxes |

---

## ⚠️ Disclaimer

This repository is for **educational purposes only** as part of CCNP Security SCOR 350-701 certification preparation. Always validate configurations in a lab environment before production deployment.

---

**Last Updated:** February 2026 | **Lab Version:** 1.0 | **Target Exam:** CCNP SCOR 350-701

---

*Master centralized firewall management with Cisco FMC! 🔐🚀*
