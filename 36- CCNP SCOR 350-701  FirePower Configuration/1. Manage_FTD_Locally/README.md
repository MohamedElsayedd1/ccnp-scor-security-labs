# CCNP SCOR 350-701 | Cisco Firepower Local Configuration (FDM)

![Cisco FTD](https://img.shields.io/badge/Cisco-FTD-blue?style=for-the-badge&logo=cisco)
![FDM](https://img.shields.io/badge/Management-FDM%20Local-orange?style=for-the-badge)
![CCNP SCOR](https://img.shields.io/badge/CCNP-SCOR%20350--701-red?style=for-the-badge)
![VLANs](https://img.shields.io/badge/Inter--VLAN-Routing-green?style=for-the-badge)

A hands-on lab demonstrating how to configure **Cisco Firepower Threat Defense (FTD)** locally using **Firepower Device Manager (FDM)** — covering VLAN subinterfaces, inter-VLAN routing, DHCP services, NAT/internet access, and application-layer Facebook blocking.

---

## 📋 Table of Contents

- [Lab Overview](#-lab-overview)
- [Lab Topology](#-lab-topology)
- [Lab Objectives](#-lab-objectives)
- [Network Addressing](#-network-addressing)
- [Prerequisites](#-prerequisites)
- [Part 1 — Local Management via FDM](#-part-1--local-management-via-fdm)
- [Part 2 — Interface & VLAN Configuration](#-part-2--interface--vlan-configuration)
- [Part 3 — Switch Configuration](#-part-3--switch-configuration)
- [Part 4 — DHCP Server Configuration](#-part-4--dhcp-server-configuration)
- [Part 5 — Internet Connectivity & NAT](#-part-5--internet-connectivity--nat)
- [Part 6 — Access Control Policies](#-part-6--access-control-policies)
- [Part 7 — Block Facebook](#-part-7--block-facebook)
- [Part 8 — Deploy Configuration](#-part-8--deploy-configuration)
- [Verification & Testing](#-verification--testing)
- [Screenshots](#-screenshots)
- [Troubleshooting](#-troubleshooting)
- [Exam Tips](#-exam-tips)

---

## 🎯 Lab Overview

This lab covers the complete local management configuration of a Cisco FTD firewall using **FDM (Firepower Device Manager)** — the on-box web GUI that requires no external FMC appliance. You will build a segmented network with two VLANs, enable routing and DHCP between them, configure internet access via NAT, and enforce an application-layer policy to block Facebook.

**Key Technologies:**
- Firepower Device Manager (FDM) — local, browser-based management
- VLAN subinterfaces for Layer 2/3 segmentation
- Dynamic PAT (NAT) for internet access
- Access Control Policy (ACP) with Application filtering (AVC)
- Cisco Talos-powered application detection

---

## 🌐 Lab Topology

![Lab Topology](topology.png)

```
                        ┌─────────────────┐
                        │    Internet/ISP  │
                        └────────┬─────────┘
                                 │ DHCP / Static IP
                         Ethernet 1/1 (Outside)
                        ┌────────┴─────────┐
                        │   Cisco FTD      │
                        │  (FDM Managed)   │
                        └────────┬─────────┘
                         Ethernet 1/2 (Trunk)
                                 │
                        ┌────────┴─────────┐
                        │   Layer 2 Switch  │
                        └────┬──────────┬───┘
                             │          │
                         VLAN 10     VLAN 20
                       (Access)     (Access)
                             │          │
                        ┌────┴───┐  ┌───┴────┐
                        │  PC-1  │  │  PC-2  │
                        │.10.x/24│  │.20.x/24│
                        └────────┘  └────────┘
```

---

## 📝 Lab Objectives

| # | Objective | Status |
|---|-----------|--------|
| 1 | Configure Firepower to be managed locally using FDM | ✅ |
| 2 | Assign IP addresses to Firepower interfaces per topology | ✅ |
| 3 | Create VLAN 10 and VLAN 20 subinterfaces | ✅ |
| 4 | Assign VLAN membership on the switch | ✅ |
| 5 | Configure inter-VLAN routing using the FTD firewall | ✅ |
| 6 | Configure FTD as DHCP server for both VLANs | ✅ |
| 7 | Configure FTD to connect to the internet (NAT/PAT) | ✅ |
| 8 | Allow VLAN 10 and VLAN 20 traffic to the internet | ✅ |
| 9 | Block all access to Facebook | ✅ |

---

## 📐 Network Addressing

| Interface | Name | IP Address | Zone | Description |
|-----------|------|------------|------|-------------|
| **Ethernet 1/1** | Outside | DHCP / Static ISP | Outside_Zone | Internet-facing interface |
| **Ethernet 1/2.10** | Inside_V10 | 192.168.10.1 / 24 | Inside_V10_Zone | VLAN 10 gateway |
| **Ethernet 1/2.20** | Inside_V20 | 192.168.20.1 / 24 | Inside_V20_Zone | VLAN 20 gateway |

| VLAN | Subnet | Gateway | DHCP Pool | Description |
|------|--------|---------|-----------|-------------|
| **VLAN 10** | 192.168.10.0/24 | 192.168.10.1 | .50 – .100 | Internal Segment 1 |
| **VLAN 20** | 192.168.20.0/24 | 192.168.20.1 | .50 – .100 | Internal Segment 2 |

---

## ⚙️ Prerequisites

**Hardware / Software:**
- Cisco FTD appliance (physical or virtual — FTDv on GNS3/EVE-NG/CML)
- Layer 2 managed switch (Cisco Catalyst or virtual switch)
- 2 end-user PCs or VMs for testing
- Modern web browser (Chrome/Firefox) for FDM access

**Default Credentials:**
```
Username : admin
Password : Admin123
```

**Knowledge Requirements:**
- Basic understanding of VLANs and trunking (802.1Q)
- Familiarity with NAT/PAT concepts
- Understanding of Access Control Lists (ACLs)

---

## 🖥️ Part 1 — Local Management via FDM

![Local Management Setup](local_management.png)

By default, FTD can be managed by a remote FMC. This step switches it to **local FDM management**.

### Step 1.1 — Connect to the CLI

Connect via **Console cable** or **SSH** to the FTD management interface and log in:

```
Username: admin
Password: Admin123
```

### Step 1.2 — Enable Local Management

```bash
configure manager local
```

Expected output:
```
Deleting task list
Manager successfully configured.
```

### Step 1.3 — Run the Setup Wizard (if needed)

If this is the first boot, follow the interactive setup wizard:

```
Configure IPv4 via DHCP or manually? [DHCP]: manual
Enter an IPv4 address for the management interface [192.168.45.45]: 192.168.1.100
Enter the netmask for the management interface [255.255.255.0]: 255.255.255.0
Enter the gateway for the management interface []: 192.168.1.1
```

### Step 1.4 — Access FDM Web UI

Open your browser and navigate to:

```
https://192.168.1.100
```

Login with:
- **Username:** `admin`
- **Password:** `Admin123`

> 💡 **Note:** Accept the self-signed certificate warning on first login.

Complete the **FDM Setup Wizard** — configure DNS, NTP, and smart licensing as prompted.

---

## 🔌 Part 2 — Interface & VLAN Configuration

![Subinterfaces Configuration](subinterfaces.png)

Navigate to: **Device ➜ Interfaces**

### Step 2.1 — Enable the Parent Trunk Interface

1. Click the **Edit** (pencil) icon on **Ethernet 1/2**
2. Toggle **Status** to **Enabled**
3. Leave the **IPv4** address **blank** (the physical interface acts as a trunk — no IP needed)
4. Click **OK**

> ⚠️ **Important:** Do NOT assign an IP to the physical parent interface. IPs are assigned to subinterfaces only.

---

### Step 2.2 — Create VLAN 10 Subinterface

1. Click **Add Subinterface** (`+`)
2. Fill in the following:

| Field | Value |
|-------|-------|
| **Parent Interface** | Ethernet 1/2 |
| **Sub Interface ID** | 10 |
| **VLAN ID** | 10 |
| **Name** | `Inside_V10` |
| **Security Zone** | Create new → `Inside_V10_Zone` |
| **IPv4 Mode** | Static |
| **IP Address** | `192.168.10.1` |
| **Netmask** | `255.255.255.0` |

3. Click **OK**

---

### Step 2.3 — Create VLAN 20 Subinterface

1. Click **Add Subinterface** again
2. Fill in the following:

| Field | Value |
|-------|-------|
| **Parent Interface** | Ethernet 1/2 |
| **Sub Interface ID** | 20 |
| **VLAN ID** | 20 |
| **Name** | `Inside_V20` |
| **Security Zone** | Create new → `Inside_V20_Zone` |
| **IPv4 Mode** | Static |
| **IP Address** | `192.168.20.1` |
| **Netmask** | `255.255.255.0` |

3. Click **OK**

---

### Step 2.4 — Configure the Outside Interface

1. Click **Edit** on **Ethernet 1/1**
2. Fill in the following:

| Field | Value |
|-------|-------|
| **Name** | `Outside` |
| **Security Zone** | Create new → `Outside_Zone` |
| **IPv4 Mode** | DHCP (or static ISP IP) |
| **Status** | Enabled |

3. Click **OK**

---

## 🔀 Part 3 — Switch Configuration

![Switch Configuration](switch_cnfig.png)

The Layer 2 switch connects end devices to the FTD. The uplink to the FTD must be configured as a **trunk** and client ports as **access** ports.

### Step 3.1 — Configure Trunk Port (Uplink to FTD)

```bash
Switch(config)# interface GigabitEthernet0/1
Switch(config-if)# description Uplink_to_FTD_Eth1/2
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20
Switch(config-if)# no shutdown
```

### Step 3.2 — Configure Access Port for VLAN 10

```bash
Switch(config)# interface GigabitEthernet0/2
Switch(config-if)# description PC1_VLAN10
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# no shutdown
```

### Step 3.3 — Configure Access Port for VLAN 20

```bash
Switch(config)# interface GigabitEthernet0/3
Switch(config-if)# description PC2_VLAN20
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# no shutdown
```

### Step 3.4 — Create VLANs on Switch

```bash
Switch(config)# vlan 10
Switch(config-vlan)# name VLAN10_Users
Switch(config-vlan)# exit

Switch(config)# vlan 20
Switch(config-vlan)# name VLAN20_Users
Switch(config-vlan)# exit

Switch(config)# end
Switch# write memory
```

### Verify Switch VLANs

```bash
Switch# show vlan brief
Switch# show interfaces trunk
```

---

## 📡 Part 4 — DHCP Server Configuration

![DHCP Server Configuration](dhcp_server.png)

The FTD will act as the DHCP server for both VLAN segments, automatically assigning IP addresses to connected clients.

Navigate to: **Device ➜ System Settings ➜ DHCP Server**

### Step 4.1 — Enable DHCP for VLAN 10

1. Click **Add Server**
2. Configure the following:

| Field | Value |
|-------|-------|
| **Interface** | `Inside_V10` |
| **DHCP Pool Start** | `192.168.10.50` |
| **DHCP Pool End** | `192.168.10.100` |
| **DNS Server 1** | `8.8.8.8` |
| **DNS Server 2** | `8.8.4.4` |
| **Default Gateway** | `192.168.10.1` *(auto-assigned)* |

3. Click **OK**

---

### Step 4.2 — Enable DHCP for VLAN 20

1. Click **Add Server** again
2. Configure the following:

| Field | Value |
|-------|-------|
| **Interface** | `Inside_V20` |
| **DHCP Pool Start** | `192.168.20.50` |
| **DHCP Pool End** | `192.168.20.100` |
| **DNS Server 1** | `8.8.8.8` |
| **DNS Server 2** | `8.8.4.4` |
| **Default Gateway** | `192.168.20.1` *(auto-assigned)* |

3. Click **OK**

### DHCP Address Allocation Summary

| VLAN | Interface | Pool Range | Gateway | DNS |
|------|-----------|------------|---------|-----|
| VLAN 10 | Inside_V10 | .50 – .100 | 192.168.10.1 | 8.8.8.8 |
| VLAN 20 | Inside_V20 | .50 – .100 | 192.168.20.1 | 8.8.8.8 |

---

## 🌍 Part 5 — Internet Connectivity & NAT

### Step 5.1 — Configure Default Route

![Default Route](DefaultRoute.png)

Navigate to: **Device ➜ Routing ➜ Static Routes**

1. Click **Add Route**
2. Configure:

| Field | Value |
|-------|-------|
| **Interface** | `Outside` |
| **Network** | `any` (0.0.0.0/0) |
| **Gateway** | ISP gateway IP (e.g., `203.0.113.1`) |
| **Metric** | 1 |

3. Click **OK**

**Verify route is installed:**

![Route Table](show_route.png)

---

### Step 5.2 — Configure NAT (PAT) for Internet Access

Navigate to: **Policies ➜ NAT**

1. Click **+** to add a new NAT rule
2. Configure:

| Field | Value |
|-------|-------|
| **Title** | `Internet_Access` |
| **Create Rule For** | Auto NAT |
| **Type** | Dynamic (PAT) |
| **Source Zone** | `Inside_V10_Zone`, `Inside_V20_Zone` |
| **Destination Zone** | `Outside_Zone` |
| **Original Packet — Source Network** | Any |
| **Translated Packet — Source Address** | `Outside` (interface PAT) |

3. Click **OK**

> 💡 **How PAT Works:** All private IPs from both VLANs are translated to the single Outside interface IP when accessing the internet — this conserves public IP addresses.

```
VLAN 10: 192.168.10.x  ──┐
                          ├──► NAT/PAT ──► Outside IP ──► Internet
VLAN 20: 192.168.20.x  ──┘
```

---

## 🔐 Part 6 — Access Control Policies

![VLAN Access Rules](VLANS_access_rules.png)

Navigate to: **Policies ➜ Access Control**

Access Control Policies are processed **top-down** — the first matching rule wins.

### Rule Order (Critical):

```
┌─────┬─────────────────────┬──────────────┬──────────────────┐
│  #  │ Rule Name           │ Action       │ Purpose          │
├─────┼─────────────────────┼──────────────┼──────────────────┤
│  1  │ Block_Facebook      │ BLOCK  🔴    │ App-layer block  │
│  2  │ Allow_Internet      │ ALLOW  🟢    │ Permit internet  │
│  3  │ Default             │ BLOCK  🔴    │ Implicit deny    │
└─────┴─────────────────────┴──────────────┴──────────────────┘
```

### Step 6.1 — Allow Internet Access for Both VLANs

![VLAN to Internet Access Rules](VLANS_to_internet_access_rules.png)

1. Click **Add Rule**
2. Configure:

| Field | Value |
|-------|-------|
| **Name** | `Allow_Internet` |
| **Action** | `Allow` |
| **Source Zones** | `Inside_V10_Zone`, `Inside_V20_Zone` |
| **Destination Zone** | `Outside_Zone` |
| **Source Networks** | `192.168.10.0/24`, `192.168.20.0/24` |
| **Destination Networks** | `any` |
| **Applications** | `any` |
| **Logging** | ✅ `Log at End of Connection` |

3. Click **OK**

> ✅ This rule permits all internet-bound traffic from both internal VLANs, except what is explicitly blocked by rules above it.

---

## 🚫 Part 7 — Block Facebook

![Block Facebook Rule](Block_facebook.png)

Using Cisco's **Application Visibility and Control (AVC)** powered by **Talos Intelligence**, the FTD can identify and block Facebook traffic at **Layer 7** — regardless of port or IP, even over HTTPS.

Navigate to: **Policies ➜ Access Control**

### Step 7.1 — Create the Block_Facebook Rule

1. Click **Add Rule**
2. Configure the **Order** tab — set this rule to **Position 1** (top of list)
3. Configure the **Basic** tab:

| Field | Value |
|-------|-------|
| **Name** | `Block_Facebook` |
| **Action** | `Block` |
| **Source Zones** | `Inside_V10_Zone`, `Inside_V20_Zone` |
| **Destination Zone** | `Outside_Zone` |

4. Click the **Applications** tab:
   - Search for `Facebook`
   - Select **Facebook** ✅
   - Also select **Facebook Messenger** ✅ (optional)
   - Click **Add**

5. **Logging** tab:
   - Enable `Log at Beginning of Connection`
   - Enable `Log at End of Connection`

6. Click **OK**

> ⚠️ **Critical:** The `Block_Facebook` rule **must** be placed **above** the `Allow_Internet` rule. Since policies are processed top-to-bottom, if `Allow_Internet` is evaluated first, Facebook traffic will be permitted before the block rule is reached.

### How the Block Works:

```
PC sends request to facebook.com
    ↓
FTD inspects Layer 7 application (AVC / Talos)
    ↓
Application identified: Facebook
    ↓
Rule Match: Block_Facebook → Action: BLOCK
    ↓
Connection dropped + Event logged
    ↓
User sees: Connection Reset / Blocked Page
```

### Facebook Access Denied Confirmation

![Facebook Access Denied](facebook_access_denied.png)

---

## 🚀 Part 8 — Deploy Configuration

> ⚠️ **No changes take effect until you Deploy!**

All configurations made in FDM are staged and only applied to the FTD when explicitly deployed.

### Step 8.1 — Deploy

1. Click the **Deploy Changes** button (🔄 circle arrow icon) in the top-right corner of FDM
2. Review the pending changes summary
3. Click **Deploy Now**
4. Wait for deployment to complete (typically 1–3 minutes)

**Deployment Status:**
```
✅ Deploying configuration...
✅ Compiling access control policy...
✅ Applying NAT rules...
✅ Committing changes...
✅ Deployment successful!
```

---

## ✅ Verification & Testing

### Verify Interfaces

In FDM: **Device ➜ Interfaces** — all interfaces should show **green** status.

Or via CLI:
```bash
show interface ip brief
```

Expected output:
```
Interface      IP-Address      Status    Protocol
Ethernet1/1    203.0.113.10    up        up       (Outside)
Ethernet1/2    unassigned      up        up       (Trunk - no IP)
Ethernet1/2.10 192.168.10.1    up        up       (Inside_V10)
Ethernet1/2.20 192.168.20.1    up        up       (Inside_V20)
```

---

### Verify Routing Table

```bash
show route
```

Expected output:
```
S*   0.0.0.0 0.0.0.0 [1/0] via 203.0.113.1, Outside
C    192.168.10.0/24 is directly connected, Ethernet1/2.10
C    192.168.20.0/24 is directly connected, Ethernet1/2.20
```

---

### Verify DHCP

From **PC1 (VLAN 10):**
```bash
ipconfig /release
ipconfig /renew
ipconfig /all
```

Expected: PC receives an IP in range `192.168.10.50 – 192.168.10.100`

From **PC2 (VLAN 20):**

Expected: PC receives an IP in range `192.168.20.50 – 192.168.20.100`

---

### Verify Inter-VLAN Routing

From **PC1 (VLAN 10)** — ping VLAN 20 gateway:
```bash
ping 192.168.20.1    # Should SUCCEED (FTD routes between VLANs)
ping 192.168.20.50   # Should SUCCEED (if PC2 is active)
```

---

### Verify Internet Access

From **PC1 or PC2:**
```bash
ping 8.8.8.8         # Should SUCCEED
curl http://example.com   # Should SUCCEED
```

---

### Verify Facebook is Blocked

From **PC1 or PC2:**
```bash
ping www.facebook.com    # Should FAIL (blocked by FTD)
```

Or open a browser and navigate to `https://www.facebook.com`

Expected result: **Connection refused / Reset / Blocked**

---

### Verify NAT Translations

```bash
show conn
show xlate
show nat
```

---

### Verify DHCP Leases

```bash
show dhcp lease
```

---

### Verify Access Control Policy Hits

In FDM: **Monitoring ➜ Events** — you should see:

- `Block_Facebook` rule showing **hit count** increasing when Facebook is accessed
- `Allow_Internet` rule showing hit counts for normal browsing

---

## 📸 Screenshots

| Screenshot | Description |
|------------|-------------|
| ![Topology](topology.png) | **Network Topology** — Full lab diagram with interfaces and VLANs |
| ![Objectives](objective.png) | **Lab Objectives** — Summary of configuration goals |
| ![Local Management](local_management.png) | **FDM Local Mode** — CLI command and browser login |
| ![Switch Config](switch_cnfig.png) | **Switch Configuration** — Trunk and access port setup |
| ![Subinterfaces](subinterfaces.png) | **VLAN Subinterfaces** — Ethernet 1/2.10 and 1/2.20 in FDM |
| ![Default Route](DefaultRoute.png) | **Default Route** — Static route to ISP gateway |
| ![Show Route](show_route.png) | **Routing Table** — Verified routes including default |
| ![DHCP Server](dhcp_server.png) | **DHCP Server** — Pools configured for both VLANs |
| ![VLAN Access Rules](VLANS_access_rules.png) | **Access Rules** — Policy overview for both VLANs |
| ![Internet Access Rules](VLANS_to_internet_access_rules.png) | **Internet Allow Rule** — Permit VLAN 10 & 20 to outside |
| ![Block Facebook](Block_facebook.png) | **Block Facebook Rule** — Layer 7 application rule |
| ![Facebook Denied](facebook_access_denied.png) | **Facebook Blocked** — Browser showing access denied |

---

## 🐛 Troubleshooting

### ❌ Cannot Access FDM Web UI

| Possible Cause | Fix |
|----------------|-----|
| Wrong management IP | Re-run `configure manager local` wizard |
| Browser HTTPS warning | Accept self-signed certificate |
| Firewall blocking port 443 | Confirm `https server enable` in CLI |
| PC not on management subnet | Check PC IP/gateway matches FDM management network |

### ❌ DHCP Not Working

| Possible Cause | Fix |
|----------------|-----|
| DHCP pool not deployed | Click **Deploy Now** in FDM |
| PC connected to wrong switch port | Verify switch access VLAN assignment |
| Subinterface disabled | Check interface status in FDM — toggle to Enabled |
| Wrong VLAN on switch trunk | Verify `switchport trunk allowed vlan 10,20` |

### ❌ No Internet Access

| Possible Cause | Fix |
|----------------|-----|
| NAT rule not deployed | Deploy changes in FDM |
| Missing default route | Add static route `0.0.0.0/0` via ISP gateway |
| Outside interface not getting IP | Check ISP DHCP or enter static IP manually |
| ACL blocking traffic | Review Access Control Policy order in FDM |

### ❌ Facebook Still Accessible

| Possible Cause | Fix |
|----------------|-----|
| Block rule is below Allow rule | Move `Block_Facebook` to **Position 1** |
| DNS over HTTPS (DoH) active | Disable DoH in browser settings |
| Changes not deployed | Click **Deploy Now** |
| Accessing via IP not hostname | Add Facebook IP ranges to block rule |
| Missing application signatures | Update VDB in **System ➜ Updates** |

### ❌ Inter-VLAN Routing Not Working

| Possible Cause | Fix |
|----------------|-----|
| Subinterface IPs wrong | Verify .10.1 and .20.1 gateways |
| Trunk not configured on switch | Run `switchport mode trunk` on uplink port |
| VLAN IDs mismatched | Ensure FTD subinterface VLAN ID matches switch VLAN |
| ACL between zones | Check Access Control Policy allows zone-to-zone traffic |

---

### 🔧 Useful Debug Commands

```bash
# Check all interface states
show interface ip brief

# Verify VLAN subinterfaces
show interface Ethernet1/2.10
show interface Ethernet1/2.20

# Check routing table
show route

# Check NAT translations (active sessions)
show xlate
show conn

# Check DHCP leases
show dhcp lease

# Check access-list hit counts
show access-list

# Check AVC (application detection)
show conn detail

# Real-time packet capture
capture CAP interface Inside_V10 match icmp any any
show capture CAP

# Check deployment status
show running-config
```

---

## 🎓 Exam Tips

### Key Concepts to Know for SCOR 350-701:

✅ **FDM vs FMC:**
- FDM = Local management (on-box, no extra hardware, max 1 device)
- FMC = Centralized management (up to 750 sensors, advanced analytics)

✅ **Subinterfaces for Inter-VLAN Routing:**
- Physical interface = trunk (no IP)
- Subinterfaces carry VLAN tags (802.1Q) and act as Layer 3 gateways
- This is the "Router-on-a-Stick" model applied to FTD

✅ **Access Control Policy Rule Order:**
- Rules processed **top-down**, first match wins
- **Block rules must always precede Allow rules** for the same traffic
- Default action at the bottom is implicit deny

✅ **Application Blocking (AVC):**
- Powered by Cisco **Talos** threat intelligence
- Identifies apps at **Layer 7** regardless of port or IP
- Works on encrypted HTTPS traffic (with SSL inspection enabled)
- Facebook = application, not just a URL/IP

✅ **NAT/PAT on FTD:**
- Auto NAT = per-object, simple, processed first
- Manual NAT = policy-based, processed in order
- PAT = many-to-one translation using interface IP

✅ **DHCP on FTD:**
- FTD can act as DHCP server per interface/subinterface
- Each VLAN gets its own pool, gateway is subinterface IP

---

## 📚 Additional Resources

| Resource | Link |
|----------|------|
| Cisco FTD Documentation | [Cisco FTD Config Guide](https://www.cisco.com/c/en/us/support/security/firepower-ngfw/series.html) |
| FDM User Guide | [FDM Configuration Guide](https://www.cisco.com/c/en/us/td/docs/security/firepower/fdm/fptd-fdm-config-guide.html) |
| Cisco Talos Intelligence | [talosintelligence.com](https://talosintelligence.com) |
| SCOR 350-701 Exam Topics | [Cisco Learning Network](https://learningnetwork.cisco.com/s/scor-exam-topics) |
| CCNP Security Study Group | [Cisco Community](https://community.cisco.com) |

---

## ⚠️ Disclaimer

This repository is for **educational purposes only** as part of CCNP Security SCOR 350-701 certification preparation. Always test configurations in a lab environment before deploying to production networks.

---

**Last Updated:** February 2026  
**Lab Version:** 1.0  
**Tested On:** Cisco FTDv 7.x, FDM 7.x

---

*Secure your network locally with Cisco FDM! 🔐🚀*
