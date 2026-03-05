# CCNP SCOR 350-701: Adaptive Security Appliance (ASA) Configuration Lab

## Overview

This comprehensive lab covers the Cisco Adaptive Security Appliance (ASA), a next-generation firewall solution that combines firewall, VPN, and intrusion prevention capabilities. ASA is a cornerstone technology for CCNP Security professionals and critical for the 350-701 SCOR exam. This lab covers security levels, deployment modes, failover, and clustering.

## ASA Architecture Overview

The Cisco ASA is a multi-threat security device that provides:
- **Stateful Packet Inspection (SPI)**: Monitors connection states
- **Threat Prevention**: IPS, malware inspection, file reputation
- **VPN Services**: IPsec, SSL/TLS VPN, clientless VPN
- **High Availability**: Active/Standby failover and clustering
- **Application Visibility**: Deep packet inspection (DPI)
- **Centralized Management**: ASDM, Cisco Defense Orchestrator

---

## Security Levels and Interface Classification

![ASA security levels and interface classification](Security_level.png)

### Security Level Fundamentals

**Security Levels Range:** 0-100

```
INSIDE (Level 100)          [Trusted/High Security]
    ↓
APP SERVER (Level 90)       [Semi-Trusted]
DMZ (Level 50)              [Semi-Trusted/Lower Security]
    ↓
OUTSIDE (Level 0)           [Untrusted/Low Security]
```

### Default Security Level Rules

**By Default:**
- **Higher to Lower**: ALLOWED (Inside to Outside = YES)
- **Lower to Higher**: BLOCKED (Outside to Inside = NO)
- **Same Level**: BLOCKED (no traffic between same-level interfaces)
- **Asymmetrical**: Can configure access-lists to allow Lower → Higher

### Common Security Level Assignments

| Interface | Purpose | Default Level | Typical Use |
|-----------|---------|---|---|
| INSIDE | Corporate Network | 100 | Trusted internal network |
| DMZ | Web/Mail Servers | 50 | Public-facing servers |
| OUTSIDE | Internet | 0 | Untrusted internet |
| MANAGEMENT | Management | 100 | Admin access |

### Configuring Security Levels

```cisco
interface GigabitEthernet0/0
 nameif INSIDE
 security-level 100
 ip address 192.168.1.1 255.255.255.0
!
interface GigabitEthernet0/1
 nameif DMZ
 security-level 50
 ip address 192.168.100.1 255.255.255.0
!
interface GigabitEthernet0/2
 nameif OUTSIDE
 security-level 0
 ip address 203.0.113.1 255.255.255.0
```

### Traffic Flow Examples

**INSIDE (100) → OUTSIDE (0)**: ✅ ALLOWED
```
Policy: Higher security → Lower security = Permitted by default
```

**OUTSIDE (0) → INSIDE (100)**: ❌ BLOCKED
```
Policy: Lower security → Higher security = Denied by default
Require: Access-list to explicitly allow
```

**DMZ (50) → DMZ (50)**: ❌ BLOCKED
```
Policy: Same security level = Denied by default
Require: Same-security-traffic permit intra-interface
```

---

## Routed Mode vs Transparent Mode

![Deployment modes comparison diagram](RoutedvsTransparentMode.jpg)

### Routed Mode (Default)

**Behavior**: ASA acts as a router

**Characteristics:**
- Appears as router hop in network
- Performs routing
- Issues ARP requests
- Modifies TTL values
- Has unique IP on each interface
- Acts as gateway for connected subnets

**Benefits:**
- ✅ High performance
- ✅ Full routing capabilities
- ✅ Advanced features enabled
- ✅ Traditional network topology

**Drawbacks:**
- ❌ Requires network redesign (subnet change)
- ❌ Both interfaces must have IPs
- ❌ Not transparent to network

**Configuration:**
```cisco
firewall mode routed
!
interface GigabitEthernet0/0
 nameif INSIDE
 security-level 100
 ip address 192.168.1.1 255.255.255.0
!
interface GigabitEthernet0/1
 nameif OUTSIDE
 security-level 0
 ip address 203.0.113.1 255.255.255.0
```

**When to Use:**
- Traditional networks with routing
- Need for multiple subnets
- Enterprise deployments
- VPN services required
- Performance-critical environments

---

### Transparent Mode

**Behavior**: ASA acts as a "bump on the wire" (bridge)

**Characteristics:**
- Appears invisible in network topology
- Bridges traffic between interfaces
- No routing functionality
- No ARP request issues
- Interfaces can share same subnet
- Transparent to routing protocols

**Benefits:**
- ✅ No network redesign needed
- ✅ Transparent deployment
- ✅ Easier migration
- ✅ No IP changes required

**Drawbacks:**
- ❌ Limited routing capabilities
- ❌ Reduced performance
- ❌ Some features unavailable
- ❌ Not suitable for complex networks

**Configuration:**
```cisco
firewall mode transparent
!
interface GigabitEthernet0/0
 nameif INSIDE
 security-level 100
 bridge-group 1
!
interface GigabitEthernet0/1
 nameif OUTSIDE
 security-level 0
 bridge-group 1
!
interface BVI 1
 ip address 192.168.1.254 255.255.255.0
```

**When to Use:**
- Network redesign not possible
- Temporary firewall deployment
- Branch office rollout
- Transparent migration scenarios
- Inline deployment

---

### Mode Comparison Table

| Feature | Routed Mode | Transparent Mode |
|---------|---|---|
| **Routing** | Full routing capabilities | No routing (bridge) |
| **Network Impact** | Requires topology change | No topology change |
| **Performance** | Higher | Lower |
| **IP Addresses** | Required on each interface | Optional |
| **TTL Modification** | Decrements TTL | Doesn't modify TTL |
| **ARP Proxy** | Yes | No |
| **VPN** | Full support | Limited support |
| **Complexity** | Higher | Lower |
| **Use Case** | Enterprise networks | Transparent deployment |

---

## Failover Configuration

![ASA failover architecture and state transitions](failover.png)

### Failover Overview

Failover provides high availability by automatically switching to standby ASA if primary fails.

### Types of Failover

#### 1. Stateless Failover

**Behavior**: Standby takes over but connections are lost

**Characteristics:**
- Connections NOT preserved during failover
- Faster failover time (sub-second)
- Simpler configuration
- Lower hardware cost

**When to Use:**
- Non-critical services
- Quick failover acceptable
- Cost-sensitive deployments

**Configuration:**
```cisco
failover
failover lan unit primary
failover lan interface FAILOVER GigabitEthernet0/3
failover lan key MySecretKey123
```

#### 2. Stateful Failover

**Behavior**: Standby inherits connection states from primary

**Characteristics:**
- Connections PRESERVED during failover
- Users don't notice failover
- Slower failover time (several seconds)
- Higher hardware cost
- Requires failover link (1GB+ recommended)

**When to Use:**
- Mission-critical services
- User experience critical
- Long-running connections (VPN, databases)
- Enterprise deployments

**Configuration:**
```cisco
failover
failover lan unit primary
failover lan interface FAILOVER GigabitEthernet0/3
failover lan key MySecretKey123
failover link FAILOVER GigabitEthernet0/4
!
failover group 1
 primary
```

### Failover States

```
ACTIVE (Primary)
    ↓ (Failure detected)
STANDBY (Waiting)
    ↓ (Assumes control)
ACTIVE (New primary)
```

### Failover Monitoring

**Health Checks:**
- Interface monitoring (hello packets)
- Unit health (CPU, memory)
- Link status
- Configuration sync

**Failover Timers:**
- **Hello interval**: 1 second (default)
- **Dead time**: 3 * hello interval (3 seconds default)
- **Poll interval**: 30 seconds

**Configuration:**
```cisco
failover hello-time 1
failover holdtime 3
```

### Failover Configuration Example

```cisco
! Primary ASA
configure terminal
!
failover
failover lan unit primary
failover lan interface FAILOVER GigabitEthernet0/3 255.255.255.0
failover lan key MySecureKey
failover link FAILOVER GigabitEthernet0/4
!
! Standby ASA (identical config except):
failover lan unit secondary
```

### Verification Commands

```cisco
show failover
show failover history
show failover interface
show failover state
```

### Active/Active Failover Groups

**Objective**: Multiple active units handling different traffic

**Configuration:**
```cisco
failover group 1
 primary

failover group 2
 secondary
```

**Benefits:**
- Load balancing
- Better resource utilization
- Higher overall throughput

---

## ASA Clustering

![ASA clustering architecture with multiple members](cluster.png)

### Clustering Overview

Clustering allows multiple ASAs to act as a single logical unit, providing:
- Load balancing across members
- Scalability beyond single-unit limits
- Non-disruptive upgrades
- Automatic failover between cluster members

### Cluster Architecture

```
Internet
    ↓
[Load Balancer]
    ↓
┌───────┬───────┬───────┐
│ ASA1  │ ASA2  │ ASA3  │
│(Active)│(Active)│(Active)│
└───────┴───────┴───────┘
    ↓
Internal Network
```

### Cluster Members

**Cluster Member Types:**

- **Active Members**: Processing traffic
- **Standby Members**: Ready to take over
- **Max Members**: 16 units per cluster

**Cluster Requirements:**
- Same ASA model/version
- Same license types
- Dedicated cluster link
- Synchronized time (NTP)
- Same configuration (auto-synced)

### Clustering Configuration

```cisco
! Enable clustering
cluster group CLUSTER1
 cluster name CLUSTER1
 cluster key MyClusterKey123
 local-unit ASA1
 join-window 120
!
! Cluster interface (dedicated link)
interface GigabitEthernet0/3
 nameif CLUSTER_LINK
 ip address 10.0.0.1 255.255.255.0
 cluster-link
```

### Traffic Distribution

**Load Balancing Methods:**
1. **Connection-based**: Based on flow hash
2. **Packet-based**: Per-packet distribution
3. **Session-aware**: Respects connection state

**Configuration:**
```cisco
cluster group CLUSTER1
 cluster master-unit
 hello-interval 3
 hello-timeout 10
 priority 255
```

### Cluster Member States

```
INIT (Initializing)
    ↓
JOINING (Joining cluster)
    ↓
ACTIVE (Processing traffic)
    ↓
STANDBY (Ready to take over)
```

### Cluster Benefits vs Failover

| Feature | Failover | Clustering |
|---------|---|---|
| **Active Units** | 1 active, 1 standby | Multiple active |
| **Scalability** | Single unit capacity | Linear scaling |
| **Throughput** | Single-unit performance | N × unit performance |
| **Upgrades** | Service disruption | Non-disruptive |
| **Complexity** | Simple | Complex |
| **Cost** | 2 units | 3+ units |
| **Use Case** | HA requirement | Scaling needed |

### Cluster Monitoring

**View Cluster Status:**
```cisco
show cluster info
show cluster members
show cluster statistics
```

**Example Output:**
```
Cluster Name: CLUSTER1
Cluster Size: 3
Cluster Master: ASA1
Member Status:
  ASA1 (This unit) - ACTIVE
  ASA2 - ACTIVE
  ASA3 - STANDBY
```

### Non-Disruptive Upgrades

**Procedure:**
1. Remove cluster member from cluster
2. Upgrade ASA software and licenses
3. Rejoin cluster
4. Traffic redistributed automatically
5. Repeat for each member

---

## ASA Configuration Essentials

### Basic Configuration

```cisco
! System configuration
configure terminal
hostname ASA1
domain-name example.com
clock timezone EST -5

! Enable password and username
enable password MyPassword123
username admin password AdminPassword123 privilege 15

! Interface configuration
interface GigabitEthernet0/0
 nameif INSIDE
 security-level 100
 ip address 192.168.1.1 255.255.255.0
 no shutdown

interface GigabitEthernet0/1
 nameif OUTSIDE
 security-level 0
 ip address 203.0.113.1 255.255.255.0
 no shutdown

! Default route
route OUTSIDE 0.0.0.0 0.0.0.0 203.0.113.254 1

! Save configuration
write memory
```

### Access Control Lists

```cisco
! Allow traffic from INSIDE to OUTSIDE
access-list INSIDE_OUT permit ip any any
access-group INSIDE_OUT in interface INSIDE

! Allow specific traffic from OUTSIDE to DMZ
access-list OUTSIDE_DMZ permit tcp any host 192.168.100.10 eq 80
access-group OUTSIDE_DMZ in interface OUTSIDE
```

### NAT Configuration

```cisco
! Dynamic PAT
object network INSIDE_NETWORK
 subnet 192.168.1.0 255.255.255.0
nat (INSIDE,OUTSIDE) dynamic interface
```

### VPN Configuration (IPsec)

```cisco
! Crypto ACL
access-list VPN_ACL permit ip 192.168.1.0 255.255.255.0 192.168.200.0 255.255.255.0

! Transform set
crypto ipsec transform-set ESP-AES-128-SHA esp-aes esp-sha-hmac

! Crypto map
crypto map VPN_MAP 1 match address VPN_ACL
crypto map VPN_MAP 1 set pfs group14
crypto map VPN_MAP 1 set peer 203.0.113.254
crypto map VPN_MAP 1 set transform-set ESP-AES-128-SHA

! Apply to interface
crypto map VPN_MAP interface OUTSIDE
```

---

## Verification and Monitoring Commands

### View Configuration

```cisco
show running-config
show configuration
show version
show hardware
```

### Monitor Connections

```cisco
show connections
show conn state
show perfmon
```

### View Statistics

```cisco
show statistics
show interface
show throughput
```

### Troubleshooting

```cisco
debug crypto ipsec
debug crypto isakmp
packet-tracer input OUTSIDE tcp 203.0.113.100 80 192.168.100.10 80
```

---

## ASA Management Interfaces

### ASDM (Adaptive Security Device Manager)

**GUI-based management:**
- Web-based interface
- Graphical configuration
- Real-time monitoring
- Topology viewer
- Traffic analysis

**Access:**
```cisco
http server enable
http 203.0.113.0 255.255.255.0 OUTSIDE
```

### CLI (Command Line Interface)

**Text-based management:**
- Direct command access
- Script automation
- Precise control
- Faster for experts

**Access:**
```
SSH: ssh -i key.pem admin@203.0.113.1
Telnet: telnet 203.0.113.1 (not recommended)
Console: Serial connection
```

### Cisco Defense Orchestrator (CDO)

**Cloud-based management:**
- Centralized policy management
- Multiple device control
- Threat intelligence integration
- Analytics and reporting
- Automated threat response

---

## CCNP SCOR 350-701 Exam Coverage

This lab covers essential exam topics:

✅ **ASA Fundamentals**
- Security levels and interface classification
- Routed vs transparent mode
- Default traffic flows

✅ **High Availability**
- Stateless failover
- Stateful failover
- Failover configuration and monitoring

✅ **Scalability**
- ASA clustering
- Load distribution
- Non-disruptive upgrades

✅ **Configuration**
- Interface configuration
- Access control lists
- NAT and routing
- VPN setup

✅ **Management**
- ASDM interface
- CLI commands
- Monitoring and troubleshooting
- Syslog and SNMP

✅ **Threat Defense**
- IPS/IDS integration
- Malware inspection
- Application visibility and control

---

## Common Configuration Scenarios

### Scenario 1: Protect Internal Network from Internet

```cisco
! Allow internal to outside
access-list INSIDE_OUT permit ip 192.168.1.0 255.255.255.0 any
access-group INSIDE_OUT in interface INSIDE

! Block everything from outside to inside (default)
! Only allow specific services
access-list OUTSIDE_IN permit tcp any host 192.168.1.50 eq 443
access-list OUTSIDE_IN permit tcp any host 192.168.1.50 eq 80
access-group OUTSIDE_IN in interface OUTSIDE
```

### Scenario 2: DMZ with Public Servers

```cisco
! Create DMZ interface
interface GigabitEthernet0/2
 nameif DMZ
 security-level 50
 ip address 192.168.100.1 255.255.255.0

! Allow outside to DMZ for web
access-list WEB_SERVERS permit tcp any host 192.168.100.10 eq 80
access-list WEB_SERVERS permit tcp any host 192.168.100.10 eq 443
access-group WEB_SERVERS in interface OUTSIDE
```

### Scenario 3: Site-to-Site VPN

```cisco
! Configure IPsec tunnel to remote site
crypto ipsec transform-set ESP-AES esp-aes esp-sha-hmac
crypto map SITE_TO_SITE 1 match address VPN_ACL
crypto map SITE_TO_SITE 1 set peer 203.0.113.254
crypto map SITE_TO_SITE 1 set transform-set ESP-AES
crypto map SITE_TO_SITE interface OUTSIDE
```

---

## Troubleshooting Checklist

```
□ Verify interface IP addresses (show interface)
□ Check security levels assigned (show nameif)
□ Verify default route (show route)
□ Check access lists (show access-list)
□ Monitor NAT translations (show nat)
□ Verify failover status (show failover)
□ Check cluster members (show cluster info)
□ View system resources (show processes)
□ Check logs (show log)
□ Verify VPN status (show crypto ipsec sa)
```

---

## Best Practices

**Security:**
- ✅ Use strong passwords
- ✅ Enable AAA authentication
- ✅ Restrict management access
- ✅ Use SSH, not Telnet
- ✅ Enable syslog for auditing

**Performance:**
- ✅ Configure NTP for accurate time
- ✅ Use hardware acceleration
- ✅ Enable connection limiting
- ✅ Monitor resource usage
- ✅ Balance failover vs clustering needs

**Maintenance:**
- ✅ Regular configuration backups
- ✅ Test failover procedures
- ✅ Document network topology
- ✅ Keep licenses current
- ✅ Plan upgrades in advance

---

## Lab Completion Checklist

- [ ] Understand security levels and traffic flow
- [ ] Compare routed vs transparent mode
- [ ] Configure basic ASA interfaces and routes
- [ ] Implement failover (stateless or stateful)
- [ ] Set up clustering (if lab environment supports)
- [ ] Create access control lists
- [ ] Configure NAT/PAT
- [ ] Test all traffic flows
- [ ] Verify failover functionality
- [ ] Monitor cluster status
- [ ] Document configuration
- [ ] Pass verification checks

---

## References

- Cisco ASA Series Documentation: https://www.cisco.com/c/en/us/support/security/asa-5500-series-adaptive-security-appliance/
- CCNP Security 350-701 SCOR Guide
- Cisco ASA Best Practices
- ASDM User Guide: https://www.cisco.com/c/en/us/support/docs/security/asa-5500-series-adaptive-security-appliance/
- Cisco Firewall Administration: https://learningnetwork.cisco.com/

---

## Additional Resources

### Learning Path
1. ASA Architecture and Modes
2. Security Levels and Traffic Flow
3. Failover Configuration
4. Clustering and Load Balancing
5. VPN Implementation
6. Advanced Threat Defense

### Hands-On Practice
- Configure ASA in GNS3 or Cisco Modeling Labs
- Set up failover pair in lab environment
- Test cluster functionality
- Implement various VPN scenarios
- Monitor real-time traffic flows

### Exam Tips
- Know security level rules thoroughly
- Understand routed vs transparent mode trade-offs
- Practice failover configuration
- Be familiar with key monitoring commands
- Understand cluster member states
- Know when to use each deployment mode

---

**Lab Status**: Ready for CCNP SCOR 350-701 exam preparation

**Last Updated**: February 2026

**Difficulty Level**: Intermediate to Advanced

**Estimated Completion Time**: 4-6 hours