# Lab 2: DHCP for 50 Users on Two Networks (Cisco Packet Tracer)

This lab builds on [Lab 1](../lab-01-dhcp-20-users/README.md). I used one router as a DHCP server for two separate networks of 50 users each. For the basics of DHCP and the command breakdown, see Lab 1.

## Network Topology

- 1 router, the gateway and DHCP server for both networks
- 6 switches, 3 per network
- 100 PCs, 50 per network
- 1 management PC connected to the router, used for configuration

I used 3 switches per network because a single switch only has 24 ports.

![Network Topology](topology.png)

## Subnetting

50 users need 6 host bits (2⁶ = 64 addresses, minus 2 = 62 usable hosts), which gives a `/26` with the mask `255.255.255.192`. Subnetting gave me 4 subnets, and I used 2 of them, one per network.

| Network | Network ID | Subnet Mask | Gateway |
|---|---|---|---|
| Network 1 | `[NETWORK ID 1]/26` | 255.255.255.192 | `[GATEWAY 1]` |
| Network 2 | `[NETWORK ID 2]/26` | 255.255.255.192 | `[GATEWAY 2]` |

## Cabling

- Router to one switch in each network: straight-through
- Switch to switch inside a network: crossover
- PCs to switches: straight-through

**Observation:** I accidentally connected two switches with a straight-through cable and it still worked. Modern switches have **Auto-MDIX**, which detects the cable type and adjusts the port automatically.

## Configuration

The same steps as Lab 1, done twice: one router interface and one DHCP pool for each network.

```
interface [INTERFACE 1]
 ip address [GATEWAY 1] 255.255.255.192
 no shutdown
interface [INTERFACE 2]
 ip address [GATEWAY 2] 255.255.255.192
 no shutdown

ip dhcp pool [POOL 1]
 network [NETWORK ID 1] 255.255.255.192
 default-router [GATEWAY 1]
ip dhcp pool [POOL 2]
 network [NETWORK ID 2] 255.255.255.192
 default-router [GATEWAY 2]
```

## Verification

**A PC in Network 1 received an IP address:**

![PC in Network 1](pc-network1-ip.png)

**A PC in Network 2 received an IP address:**

![PC in Network 2](pc-network2-ip.png)

## What I Learned

- How to subnet for 50 users and split a network into 4 subnets
- How to run two DHCP pools on one router
- Why 50 devices need more than one 24-port switch
- When to use straight-through and crossover cables
- What Auto-MDIX is and why a wrong cable can still work on modern switches
