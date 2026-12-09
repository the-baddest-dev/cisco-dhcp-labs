# DHCP Configuration on a Cisco Router (Cisco Packet Tracer)

A hands-on networking lab where I configured a Cisco router as a DHCP server to automatically assign IP addresses to 20 PCs on a small network.

## Objective

Set up a router to act as a DHCP server so that every PC on the network receives an IP address automatically, with no manual configuration on each device.

## What is DHCP?

DHCP (Dynamic Host Configuration Protocol) is a network service that automatically gives devices an IP address, subnet mask, and default gateway when they join a network. Without it, an administrator would have to type these settings into every device by hand.

## Network Topology

| Device | Quantity | Purpose |
|---|---|---|
| Router | 1 | Acts as the DHCP server and default gateway |
| Switch | 1 | Connects all the PCs to the router |
| PCs (DHCP clients) | 20 | Receive IP addresses automatically |
| PC (management) | 1 | Connected to the router to configure it |

![Network Topology](screenshots/topology.png)

## Subnetting

I calculated the subnet to fit 20 users.

| Item | Value |
|---|---|
| Network ID | `192.168.10.128` |
| Subnet Mask | `255.255.255.224` |
| Default Gateway (Router IP) | `192.168.10.129` |
| Usable Host Range | `192.168.10.129` to `192.168.10.158` |

## Configuration Steps

### 1. Configure the router interface and turn on the port

```
Router> enable
Router# configure terminal
Router(config)# interface gig0/0/0
Router(config-if)# ip address 192.168.10.129 255.255.255.224
Router(config-if)# no shutdown
Router(config-if)# exit
```

`no shutdown` turns the port on. Router ports are off by default.

### 2. Create the DHCP pool

```
Router(config)# ip dhcp pool marv
Router(dhcp-config)# network 192.168.10.128 255.255.255.224
Router(dhcp-config)# default-router 192.168.10.129
Router(dhcp-config)# exit
```

- `ip dhcp pool` creates the pool of addresses the router can hand out.
- `network` defines which addresses are in the pool.
- `default-router` tells clients which gateway to use. This is the same IP I set on the router interface.

![Router Configuration](Screenshot%20From%202026-12-08%2019-11-14.png)

### 3. Set the PCs to use DHCP

On each PC: **Desktop → IP Configuration → select DHCP**.

## Verification

After setting the PCs to DHCP, I checked each one and confirmed that every PC received an IP address from the pool.

![PC receiving IP address](screenshots/pc-ip-result.png)

## Results

- The router successfully acted as a DHCP server.
- All 20 PCs received IP addresses automatically from the configured pool.
- The default gateway matched the router interface IP.

## What I Learned

- How to calculate a subnet for a specific number of hosts
- How to configure a router interface and bring the port up
- How to create and configure a DHCP pool on a Cisco router
- How the `default-router` in a DHCP pool relates to the gateway
- How to verify that DHCP is working from the client side

## Tools Used

- Cisco Packet Tracer

## Possible Improvements

- Exclude the gateway address from the pool using `ip dhcp excluded-address`
- Add a DNS server to the pool with `dns-server`
- Check assigned leases on the router with `show ip dhcp binding`
