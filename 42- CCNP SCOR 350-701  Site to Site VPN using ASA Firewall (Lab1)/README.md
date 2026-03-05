[00:00:00]  
The video begins with an introduction to configuring a **Site-to-Site VPN** using **Cisco ASA Firewalls**. The presenter outlines the topology: two ASA firewalls connected through a service router, each belonging to different internal networks—192.168.10.0/24 and 192.168.20.0/24 respectively. The management interfaces of both firewalls are connected via a switch to a management PC, allowing unified management access. The focus is on setting up the VPN between these firewalls and capturing traffic to verify tunneling functionality.

- **Key devices:**  
  - Service router  
  - ASA Firewall 1 (network 192.168.10.0)  
  - ASA Firewall 2 (network 192.168.20.0)  
  - Management PC connected via switch  

- **Objective:** Configure Site-to-Site VPN between the two ASA firewalls and verify traffic is tunneled (encrypted or at least tunneled, using IPSec).

[00:00:42]  
The presenter explains the **management network setup**, emphasizing the importance of connecting the management interfaces of both firewalls through the switch rather than directly connecting cables to avoid issues with multiple interfaces on the same VLAN (specifically mentioning "VNET2" limitations).

- **Management connectivity:**  
  - Both firewalls’ management interfaces connected to a switch.  
  - A single management PC accesses both firewalls through this switch.  
  - This setup facilitates managing both ASA devices via one interface.

[00:01:23]  
The video clarifies that the **main task** is to configure a **Site-to-Site VPN** on the ASA firewalls using the management PC and service router for traffic tunneling verification. The presenter highlights that IPSec traffic will be tunneled and not visible in clear text, contrasting this with previous CLI-based configurations.

- **Key points:**  
  - VPN setup will be done on ASA firewalls.  
  - Traffic will be captured and analyzed on the service router to confirm tunneling.  
  - IPSec will encrypt traffic, unlike clear text traffic.

[00:02:00]  
The topology is revisited with a reminder that no IP addresses have been assigned yet. The presenter shifts to the devices and confirms that the ASA firewalls have booted and are ready for configuration.

[00:02:39]  
On the service router, two interfaces are configured:

| Interface | IP Address    | Status    | Notes                        |
|-----------|---------------|-----------|------------------------------|
| FastEthernet0/0 | 11.0.0.1/30  | Up        | Connected to ASA Firewall 1  |
| FastEthernet1/0 | 11.0.0.2/30  | Shutdown  | Connected to ASA Firewall 2  |

Additionally, the internal LAN PCs on 192.168.10.0/24 and 192.168.20.0/24 subnets are described:

- PC1: IP 192.168.10.100, gateway 192.168.10.1  
- PC2: IP 192.168.20.100, gateway 192.168.20.1  

The PCs cannot communicate directly at this stage; traffic must be routed via the service router and through the ASA firewalls.

[00:03:37]  
Initial configuration on ASA Firewalls begins. Passwords are set, and the devices are reset to factory defaults to ensure a clean starting point. The management interface on ASA1 is assigned IP 192.168.1.1/24, and the GigabitEthernet0/0 interface is named "inside" with IP 10.1.0.1. No security levels are manually assigned to the management interface as it defaults automatically.

- **Firewall 1 ASA configuration highlights:**  
  - Factory default reset  
  - Management interface: 192.168.1.1/24  
  - Inside interface: 10.1.0.1 (security level auto set to 100)  

[00:05:09]  
The same configuration approach is applied to ASA Firewall 2 with some IP adjustments to prevent conflicts. The management interface on ASA2 is also set to 192.168.1.1, but since it shares the same network as ASA1’s management interface, it is changed to avoid IP conflicts. The inside interface on ASA2 is set to 20.0.0.1.

- **Firewall 2 ASA configuration highlights:**  
  - Factory default reset  
  - Management interface: changed to avoid conflict (exact new IP *Not specified*)  
  - Inside interface: 20.0.0.1  

Additionally, DHCP bindings are cleared due to IP changes on the management interface.

[00:06:42]  
Default routes are configured on both ASA firewalls to direct traffic towards the service router via their outside interfaces. This routing ensures that traffic between the two internal LANs is routed via the service router and through the VPN tunnel once established.

| ASA Firewall | Default Route Destination | Interface  | Next-Hop IP    |
|--------------|---------------------------|------------|----------------|
| ASA1         | 0.0.0.0/0                 | Outside    | 11.0.0.1       |
| ASA2         | 0.0.0.0/0                 | Outside    | 11.0.0.2       |

The **Outside interface** on each ASA is configured to face the service router.

[00:09:24]  
User accounts are created on both ASA devices to allow privileged access via ASDM:

- Username: "Abeer"  
- Password: "C123"  
- Privilege level: 15 (full access)  

The presenter verifies connectivity from the management PC to both ASAs through ASDM (Cisco’s GUI management tool), emphasizing the benefit of managing both devices from a single interface.

[00:12:02]  
The presenter demonstrates how to assign and verify interface IP addresses and names using ASDM’s "Interface Settings" tab, rather than only relying on CLI commands. This graphical interface simplifies configuration, especially for complex tasks like VPN setup.

[00:12:41]  
The video proceeds to the **Site-to-Site VPN configuration wizard** in ASDM. Two VPN types are presented:

- Remote Access VPN  
- Site-to-Site VPN  

The wizard simplifies the VPN configuration process by guiding the user through:

- Defining peer IP addresses (public IPs of the remote firewall)  
- Selecting interfaces (outside interface for VPN traffic)  
- Creating network objects representing local and remote networks  
- Defining security policies (IKE/IPSec phase 1 and 2 parameters)  

The presenter stresses the importance of understanding the peer IP address and interface selection for successful VPN establishment.

[00:14:05]  
Network objects are created for both local and remote networks, which are essential in defining VPN policy and encryption scopes:

| Network Object Name | Network/Subnet          | Description              |
|---------------------|------------------------|--------------------------|
| Local LAN           | 192.168.10.0/24 (or 20.0.0.0/24 on ASA2) | Local internal subnet     |
| Remote LAN          | 192.168.20.0/24 (or 10.0.0.0/24 on ASA1) | Remote internal subnet    |

These network objects are used to define which traffic should be tunneled via the VPN.

[00:15:39]  
The wizard offers two configuration modes for policies:

- **Simple configuration:** Uses default policies with minimal manual input.  
- **Custom configuration:** Allows detailed control over encryption algorithms, Diffie-Hellman groups, lifetimes, etc.

The presenter chooses the **simple configuration** for initial setup, noting that it automatically generates a default policy. The only manual input needed is the **pre-shared key** (PSK), example "Cisco".

- The inside interface is excluded from NAT to avoid VPN-related issues.

[00:17:09]  
The simple configuration finishes by sending the generated commands to the ASA. The presenter saves the configuration to startup-config to ensure persistence after reboot.

The ability to edit VPN policies via ASDM after creation is highlighted, allowing modifications to encryption settings, lifetime, and Diffie-Hellman groups.

[00:19:00]  
The same configuration process is repeated for the second ASA firewall, creating network objects and policies matching the first firewall’s configuration but reversed for the local and remote networks.

- Both firewalls share the same pre-shared key and matching VPN policies to establish a tunnel.

[00:20:16]  
Traffic capture is demonstrated on the service router to verify encrypted VPN traffic. The capture shows encapsulated IPSec packets flowing between the two ASA firewalls.

- The presenter notes that because traffic is encrypted, the internal payloads are not visible; only outer headers are seen.

[00:21:03]  
Advanced VPN settings are briefly reviewed, including:

- Security association lifetimes  
- Diffie-Hellman group selection (the video references the importance of matching groups on both sides, as discussed in previous lessons)  
- Monitoring VPN sessions using ASDM’s monitoring tools to view active tunnels and session details

[00:22:33]  
The video concludes by inviting questions and confirming understanding of the first VPN configuration segment, reinforcing that once the theory and basic configuration are understood, further customization and troubleshooting become straightforward.

---

### Summary of Key Insights and Steps  
- **Topology:** Two ASA firewalls connected via a service router with distinct internal LANs, managed from a single management PC via a switch.  
- **Initial Setup:** Factory reset, management interface IP assignment, inside/outside interface naming and IP assignment.  
- **Routing:** Default route on each ASA pointing to the service router to route traffic between LANs.  
- **Management:** Single user account with full privileges created for ASDM access.  
- **ASDM Configuration:** Interface setup, network object creation for local and remote LANs, simple VPN wizard usage.  
- **VPN Setup:** Site-to-Site IPSec VPN with pre-shared key, exclusion of inside interface from NAT, default policies generated automatically.  
- **Verification:** Traffic capture on the service router shows encapsulated VPN traffic, confirming tunnel operation.  
- **Advanced Options:** Option to customize encryption, DH groups, lifetimes; monitoring active VPN sessions via ASDM.  

This video provides a step-by-step practical demonstration of configuring Site-to-Site VPNs on Cisco ASA firewalls using ASDM, emphasizing ease of use with the wizard and importance of matching policies on both ends for successful tunneling.