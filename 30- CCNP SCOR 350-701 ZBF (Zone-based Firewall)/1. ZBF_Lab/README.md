# CCNP SCOR 350-701: Zone-Based Firewall (ZBF) Configuration Lab

## Overview

This lab demonstrates the configuration and verification of a Cisco Zone-Based Firewall (ZBF) on a Cisco IOS router. The ZBF architecture replaces the older stateful firewall model with a more flexible, scalable approach using security zones and policies. This is a critical security technology for CCNP Security exam preparation.

## Lab Topology

![Network topology showing INSIDE, OUTSIDE, DMZ zones and router interfaces](topology.png)

**Network Architecture:**
```
INSIDE Network (172.16.0.0/24)
       |
   GigabitEthernet0/0
       |
  [Cisco Router]
  GigabitEthernet0/1---OUTSIDE (Internet)
       |
  GigabitEthernet0/2---DMZ Network (192.168.100.0/24)
```

**Zones:**
- **INSIDE**: Internal trusted network (GigabitEthernet0/0)
- **OUTSIDE**: Untrusted internet (GigabitEthernet0/1)
- **DMZ**: Semi-trusted server zone (GigabitEthernet0/2)
- **Self**: Router itself (implicit zone)

## Lab Objectives

![Diagram showing three main security objectives and traffic flows](objective.png)

### Objective 1: INSIDE → OUTSIDE (Outbound Traffic)
- **Direction**: Internal network to Internet
- **Action**: Inspect TCP, UDP, and ICMP traffic
- **Policy**: INSIDE_TO_OUTSIDE_POLICY
- **Result**: Allow outbound traffic with inspection

### Objective 2: OUTSIDE → DMZ (Inbound to DMZ)
- **Direction**: Internet to DMZ servers
- **Action**: Inspect TCP, UDP, and ICMP traffic
- **Policy**: OUTSIDE_TO_DMZ_POLICY
- **Result**: Allow inspected inbound traffic to DMZ

### Objective 3: OUTSIDE → SELF (Block Router Access)
- **Direction**: Internet to router itself
- **Action**: Block all traffic
- **Policy**: None (default drop action)
- **Result**: Protect router from direct attacks

## ZBF Concepts

### Zone Pairs and Policies

A zone-pair defines the relationship between two zones:
- **Source Zone**: Where traffic originates
- **Destination Zone**: Where traffic is destined
- **Service-Policy**: Which policy to apply

**Policy Components:**
- **Policy-Map**: Named set of rules
- **Class-Map**: Traffic classification (what to inspect)
- **Inspect Action**: Enable stateful inspection

### Traffic Flow Logic

```
Traffic between zones → Check zone-pair → Apply service-policy → Inspect/Allow/Drop

Traffic NOT between zones (no zone-pair defined) → Default action (DROP)
Traffic to Self zone → Default action (DROP) unless explicitly allowed
```

---

## Complete Configuration

### Step 1: Define Security Zones

```cisco
configure terminal
!
! Create INSIDE zone
zone security INSIDE
 description Internal Trusted Network
!
! Create OUTSIDE zone
zone security OUTSIDE
 description Untrusted Internet
!
! Create DMZ zone
zone security DMZ
 description Demilitarized Zone for Servers
```

**What this does:**
- Creates three security zones
- SELF zone exists implicitly (router itself)
- Zones are empty containers until interfaces are assigned

### Step 2: Create Class Maps for Traffic Classification

```cisco
!
! Create class-map to match all protocols
class-map type inspect ALL_PROTOCOLS
 match protocol tcp
 match protocol udp
 match protocol icmp
```

**What this does:**
- Defines what traffic to inspect
- Matches TCP, UDP, and ICMP
- Class-maps are referenced by policies

### Step 3: Create Policy Maps (Inspection Policies)

```cisco
!
! Create policy for INSIDE to OUTSIDE
policy-map type inspect INSIDE_TO_OUTSIDE_POLICY
 description Inspect outbound traffic from INSIDE
 class type inspect ALL_PROTOCOLS
  inspect
 class class-default
  drop
!
! Create policy for OUTSIDE to DMZ
policy-map type inspect OUTSIDE_TO_DMZ_POLICY
 description Inspect inbound traffic to DMZ
 class type inspect ALL_PROTOCOLS
  inspect
 class class-default
  drop
```

**What this does:**
- Defines inspection policies
- Specifies "inspect" action for matched traffic
- Default action is to drop unmatched traffic
- Stateful inspection enabled with "inspect" keyword

### Step 4: Create Zone Pairs and Apply Policies

```cisco
!
! Objective 1: Allow INSIDE to OUTSIDE with inspection
zone-pair security IN_TO_OUT source INSIDE destination OUTSIDE
 description INSIDE to OUTSIDE policy
 service-policy type inspect INSIDE_TO_OUTSIDE_POLICY
!
! Objective 2: Allow OUTSIDE to DMZ with inspection
zone-pair security OUT_TO_DMZ source OUTSIDE destination DMZ
 description OUTSIDE to DMZ policy
 service-policy type inspect OUTSIDE_TO_DMZ_POLICY
!
! Objective 3: Block OUTSIDE to SELF (no policy = drop all)
zone-pair security OUT_TO_SELF source OUTSIDE destination self
 description Block all traffic from OUTSIDE to router
 # No service-policy; default action is DROP
```

**What this does:**
- Creates zone-pairs (directional relationships)
- Applies policies to zone-pairs
- Implicit DROP for traffic without zone-pair

### Step 5: Assign Interfaces to Zones

```cisco
!
! Configure INSIDE interface
interface GigabitEthernet0/0
 description Connects to Internal Network (INSIDE)
 ip address 172.16.0.1 255.255.255.0
 zone-member security INSIDE
 no shutdown
!
! Configure OUTSIDE interface
interface GigabitEthernet0/1
 description Connects to Internet (OUTSIDE)
 ip address 203.0.113.1 255.255.255.0
 zone-member security OUTSIDE
 no shutdown
!
! Configure DMZ interface
interface GigabitEthernet0/2
 description Connects to DMZ Servers (DMZ)
 ip address 192.168.100.1 255.255.255.0
 zone-member security DMZ
 no shutdown
```

**What this does:**
- Assigns each interface to a zone
- Zones now have members and can enforce policies
- Traffic between zone members follows zone-pair rules

### Step 6: Save Configuration

```cisco
end
write memory
! or
copy running-config startup-config
```

---

## Verification Commands

![Output showing verification of ZBF configuration and traffic flows](verify.png)

### View Security Zones

```cisco
show zone security
```

**Example Output:**
```
Zone Name                 Type    Interface List
----------                ----    ---------------
INSIDE                    Normal  Gi0/0
OUTSIDE                   Normal  Gi0/1
DMZ                       Normal  Gi0/2
```

**What to verify:**
- All three zones created
- Correct interfaces assigned
- Zone status shows "Normal"

### View Zone Pairs

```cisco
show zone-pair security
```

**Example Output:**
```
Zone Pair Name          Source Zone      Destination Zone  Policy Name
-----------             -----------      ----------------  -----------
IN_TO_OUT               INSIDE           OUTSIDE           INSIDE_TO_OUTSIDE_POLICY
OUT_TO_DMZ              OUTSIDE          DMZ               OUTSIDE_TO_DMZ_POLICY
OUT_TO_SELF             OUTSIDE          self              <none>
```

**What to verify:**
- Three zone-pairs defined
- Correct source and destination zones
- Policies assigned (except OUT_TO_SELF)

### View Policy Maps

```cisco
show policy-map type inspect
```

**Example Output:**
```
Policy Map (Inspect): INSIDE_TO_OUTSIDE_POLICY
  Class ALL_PROTOCOLS
    inspect
    
Policy Map (Inspect): OUTSIDE_TO_DMZ_POLICY
  Class ALL_PROTOCOLS
    inspect
```

**What to verify:**
- Both policies configured
- "inspect" action enabled
- Class-maps properly referenced

### View Policy Application to Zone Pairs

```cisco
show policy-map type inspect zone-pair
```

**Example Output:**
```
 Zone Pair: IN_TO_OUT -> INSIDE to OUTSIDE
  Service-policy : INSIDE_TO_OUTSIDE_POLICY
    Class ALL_PROTOCOLS
      Action: inspect
      
  Zone Pair: OUT_TO_DMZ -> OUTSIDE to DMZ
  Service-policy : OUTSIDE_TO_DMZ_POLICY
    Class ALL_PROTOCOLS
      Action: inspect
```

**What to verify:**
- Zone-pairs have correct policies attached
- Inspect action active
- Policies are being applied

### View Class Maps

```cisco
show class-map type inspect
```

**Example Output:**
```
Class Map (Inspect): ALL_PROTOCOLS
  Match protocol tcp
  Match protocol udp
  Match protocol icmp
```

**What to verify:**
- All_PROTOCOLS class includes TCP, UDP, ICMP
- Matches defined correctly

### View Zone Pair Statistics

```cisco
show policy-map type inspect zone-pair sessions
```

**Example Output:**
```
Zone Pair: IN_TO_OUT 
  Established Sessions: 45
  Packets Inspected: 2354
  Bytes Inspected: 1845670
  
Zone Pair: OUT_TO_DMZ
  Established Sessions: 12
  Packets Inspected: 856
  Bytes Inspected: 234560
```

**What to verify:**
- Sessions being tracked
- Packets being inspected
- Statistics increasing during traffic

### View Interface Zone Membership

```cisco
show interface | include zone|nameif
show zone security interface
```

**Example Output:**
```
Interface             Zone
---------             ----
GigabitEthernet0/0    INSIDE
GigabitEthernet0/1    OUTSIDE
GigabitEthernet0/2    DMZ
```

**What to verify:**
- All interfaces assigned to zones
- No interfaces without zone membership

---

## Testing and Validation

### Test 1: INSIDE → OUTSIDE (Should Work)

**From INSIDE (172.16.0.0/24):**
```bash
ping 203.0.113.100  # OUTSIDE network
```

**Expected Result:** ✅ **SUCCESS**
- Ping replies received
- Outbound traffic inspected
- Return traffic allowed (stateful)

**Why it works:**
- Zone-pair IN_TO_OUT allows INSIDE → OUTSIDE
- INSIDE_TO_OUTSIDE_POLICY inspects traffic
- Stateful inspection allows return traffic

### Test 2: OUTSIDE → DMZ (Should Work)

**From OUTSIDE (203.0.113.0/24):**
```bash
curl http://192.168.100.10  # DMZ web server
```

**Expected Result:** ✅ **SUCCESS**
- Web server responds
- Inbound traffic inspected
- Connection established

**Why it works:**
- Zone-pair OUT_TO_DMZ allows OUTSIDE → DMZ
- OUTSIDE_TO_DMZ_POLICY inspects traffic
- Stateful inspection allows return traffic

### Test 3: OUTSIDE → SELF (Should Fail)

**From OUTSIDE (203.0.113.0/24):**
```bash
ssh 203.0.113.1  # Router SSH (SELF zone)
ping 203.0.113.1  # Router IP
```

**Expected Result:** ❌ **FAILURE**
- Connection times out
- No response from router
- Packets dropped at firewall

**Why it fails:**
- Zone-pair OUT_TO_SELF has no service-policy
- Default action is DROP
- Router protected from direct attacks

### Test 4: INSIDE → DMZ (Should Work - Same Zone)

**From INSIDE (172.16.0.0/24):**
```bash
ping 192.168.100.10  # DMZ server
```

**Expected Result:** ✅ **SUCCESS**
- Ping replies received
- No zone-pair defined but traffic allowed
- Zone-pairs only restrict inter-zone traffic

**Why it works:**
- No zone-pair between INSIDE and DMZ
- Default behavior for unspecified flows is allow
- Alternative: Create zone-pair to restrict if needed

---

## Key Concepts

### Zone-Based Firewall Advantages

| Feature | Traditional ACL | ZBF |
|---------|---|---|
| **Flexibility** | Limited to IP/protocol | Flexible class-maps |
| **Scalability** | Many ACLs on interfaces | Centralized policies |
| **Inspection** | Manual per protocol | Unified inspection |
| **Stateful** | Requires separate ACLs | Built-in stateful |
| **Logging** | Complex | Integrated logging |

### Default Actions

```
Traffic between zones with zone-pair + policy → Apply policy
Traffic between zones with no zone-pair → DROP
Traffic to/from Self zone with no zone-pair → DROP
Traffic within same zone → ALLOW (no firewall applied)
```

### Inspection Benefits

- **Stateful**: Tracks connection state
- **Application-aware**: Can inspect deep packet content
- **Bidirectional**: Return traffic automatically allowed
- **DoS Protection**: Limits concurrent connections
- **Protocol Validation**: Detects malformed packets

---

## Common Configuration Errors

### Error 1: Interface Not Assigned to Zone

```
% Policy application failed: Zone member is not configured
```

**Solution:** Assign interface to zone
```cisco
interface GigabitEthernet0/0
 zone-member security INSIDE
```

### Error 2: Policy Not Applied to Zone Pair

**Symptom:** No inspection happening

**Solution:** Apply service-policy to zone-pair
```cisco
zone-pair security IN_TO_OUT source INSIDE destination OUTSIDE
 service-policy type inspect INSIDE_TO_OUTSIDE_POLICY
```

### Error 3: Class-Map References Non-Existent Class

```
% Class not found
```

**Solution:** Create class-map first
```cisco
class-map type inspect ALL_PROTOCOLS
 match protocol tcp
```

### Error 4: Unidirectional Thinking

**Issue:** Created OUT_TO_INSIDE but expecting INSIDE to OUTSIDE to work

**Solution:** Remember zone-pairs are directional
- IN_TO_OUT allows INSIDE → OUTSIDE
- OUT_TO_IN would allow OUTSIDE → INSIDE (separate policy)

---

## Troubleshooting Commands

### Debug Traffic

```cisco
debug policy-firewall
debug zone-based-firewall detailed
```

### View Live Traffic

```cisco
show policy-map type inspect zone-pair sessions
```

### View Dropped Packets

```cisco
show access-lists
show policy-map type inspect zone-pair drop-stats
```

### Test Connectivity with ACL Simulation

```cisco
show access-lists
access-list 101 permit ip 172.16.0.0 0.0.0.255 203.0.113.0 0.0.0.255
show access-lists
```

---

## Complete Configuration Summary

| Component | Purpose | Example |
|-----------|---------|---------|
| **Zones** | Define security boundaries | INSIDE, OUTSIDE, DMZ, self |
| **Class-Maps** | Classify traffic | ALL_PROTOCOLS |
| **Policy-Maps** | Define actions | INSIDE_TO_OUTSIDE_POLICY |
| **Zone-Pairs** | Connect zones with policies | IN_TO_OUT |
| **Interface Assignments** | Attach zones to interfaces | zone-member security INSIDE |

---

## Verification Checklist

```
✓ Three zones created (show zone security)
✓ All interfaces assigned to zones (show zone security interface)
✓ Class-map defined with TCP/UDP/ICMP (show class-map type inspect)
✓ Two policy-maps created with inspect actions (show policy-map type inspect)
✓ Three zone-pairs configured (show zone-pair security)
✓ Policies applied to zone-pairs (show policy-map type inspect zone-pair)
✓ INSIDE → OUTSIDE traffic works (ping/curl test)
✓ OUTSIDE → DMZ traffic works (curl/http test)
✓ OUTSIDE → SELF traffic blocked (ssh/ping fails)
✓ No errors in "show run" output
✓ Configuration saved (write memory)
```

---

## Lab Completion Checklist

- [ ] All zones created
- [ ] All interfaces assigned to zones
- [ ] Class-map for ALL_PROTOCOLS created
- [ ] Two inspection policy-maps created
- [ ] Three zone-pairs configured
- [ ] Service-policies applied to zone-pairs
- [ ] INSIDE → OUTSIDE inspection verified
- [ ] OUTSIDE → DMZ inspection verified
- [ ] OUTSIDE → SELF blocking verified
- [ ] Configuration saved
- [ ] All show commands output verified

---

## CCNP SCOR 350-701 Relevance

This lab covers essential exam topics:
- ✅ Zone-based firewall architecture
- ✅ Security zones and zone-pairs
- ✅ Class-maps and policy-maps
- ✅ Stateful inspection
- ✅ Traffic flow and policy application
- ✅ Default drop action
- ✅ Zone-pair directionality
- ✅ Self zone implicit behavior
- ✅ Verification and troubleshooting

---

## References

- Cisco IOS Zone-Based Firewall: https://www.cisco.com/c/en/us/support/docs/security/zone-based-firewall/
- CCNP Security 350-701 SCOR Guide
- Cisco Firewall Services Module Configuration Guide
- ZBF Best Practices: https://www.cisco.com/c/en/us/td/docs/

---

## Additional Notes

### Why Zone-Based Firewall?

Traditional firewalls use interface-based ACLs, which are:
- Difficult to scale
- Hard to manage across multiple interfaces
- Lack unified inspection policies
- Require multiple configurations for bidirectional traffic

ZBF provides:
- Centralized policy management
- Flexible classification
- Unified inspection
- Easier troubleshooting

### Self Zone Special Behavior

The **self zone** represents the router itself:
- All router interfaces belong to self
- Protects router from direct attacks
- Requires explicit zone-pair to allow traffic TO router
- Most organizations want to restrict access to router

### Future Enhancements (Not in This Lab)

- Add HTTP inspection (deep packet inspection)
- Create access-lists for more granular control
- Enable logging for security monitoring
- Add QoS policies
- Implement application-aware policies

---

**Lab Status**: Ready for CCNP SCOR 350-701 exam preparation