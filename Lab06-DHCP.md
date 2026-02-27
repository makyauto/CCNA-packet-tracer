# Lab 06: DHCP Server on a Router

**Level:** 🟢 Beginner | **Time:** 20 minutes

---

## What You'll Learn

- How DHCP automatically assigns IP addresses
- How to configure a Cisco router as a DHCP server
- How to exclude addresses from the pool
- How to verify DHCP bindings

---

## Concepts for Beginners

### What is DHCP?
**Dynamic Host Configuration Protocol** automatically assigns IP addresses to devices. Instead of manually configuring every PC (like we've been doing), DHCP does it for you. When a PC boots up, it asks "Does anyone have an IP for me?" and the DHCP server responds with an address, subnet mask, default gateway, and DNS server.

### The DORA Process
1. **D**iscover — Client broadcasts "I need an IP!" (I don't have one yet)
2. **O**ffer — Server replies "Here's 192.168.1.10, want it?"
3. **R**equest — Client broadcasts "Yes, I'll take 192.168.1.10!"
4. **A**ck — Server confirms "It's yours for 24 hours"

---

## Topology

```
  [PC1]  [PC2]  [PC3]
    │      │      │
   Gi0/1  Gi0/2  Gi0/3
        [SW1]
         │ Gi0/5
         │
        Gi0/0
        [R1]  ← DHCP Server
     192.168.1.1
```

---

## Step-by-Step Configuration

### Step 1: Configure the Router

```
Router> enable
Router# configure terminal
Router(config)# hostname R1

! Configure the LAN interface
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

### Step 2: Exclude Addresses

Reserve some IPs for devices that need static addresses (routers, servers, printers):

```
R1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
! Addresses .1 through .10 will NOT be handed out by DHCP
```

### Step 3: Create the DHCP Pool

```
R1(config)# ip dhcp pool LAN_POOL
R1(dhcp-config)# network 192.168.1.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.1.1
R1(dhcp-config)# dns-server 8.8.8.8 8.8.4.4
R1(dhcp-config)# domain-name lab.local
R1(dhcp-config)# lease 7
R1(dhcp-config)# exit
```

| Command | What It Does |
|---------|-------------|
| `network` | Defines the subnet for this pool |
| `default-router` | Gateway IP given to clients |
| `dns-server` | DNS server IP(s) given to clients |
| `domain-name` | Domain suffix given to clients |
| `lease 7` | IP lease duration: 7 days (default is 1 day) |

### Step 4: Save

```
R1(config)# end
R1# copy running-config startup-config
```

---

## Step 5: Configure PCs for DHCP

For each PC:
1. Click the PC → **Desktop** → **IP Configuration**
2. Select **DHCP** (not Static)
3. Wait a moment — the PC will receive an IP address automatically

**PC1 should get:** 192.168.1.11 (first available after excluded range)
**PC2 should get:** 192.168.1.12
**PC3 should get:** 192.168.1.13

---

## Verification

### On the Router:

```
R1# show ip dhcp binding
```

Expected:
```
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.1.11     00E0.A3AA.1111          Feb 28 2026 03:00 PM    Automatic
192.168.1.12     00E0.B4BB.2222          Feb 28 2026 03:00 PM    Automatic
192.168.1.13     00E0.C5CC.3333          Feb 28 2026 03:00 PM    Automatic
```

```
R1# show ip dhcp pool
```

Shows pool statistics: total addresses, leased, available.

```
R1# show ip dhcp conflict
```

Shows any IP address conflicts detected.

### On PCs:

Open Command Prompt:
```
ipconfig /all
```

Look for:
```
DHCP Enabled:            Yes
IPv4 Address:            192.168.1.11
Subnet Mask:             255.255.255.0
Default Gateway:         192.168.1.1
DNS Servers:             8.8.8.8, 8.8.4.4
```

To release and renew a DHCP lease:
```
ipconfig /release
ipconfig /renew
```

---

## Deep Dive: DHCP Relay

What if the DHCP server is on a **different subnet**? DHCP Discover is a broadcast — broadcasts don't cross routers!

**Solution: `ip helper-address`** on the router interface facing the clients.

```
! On the router interface where clients are:
R1(config)# interface Gi0/0
R1(config-if)# ip helper-address 10.0.0.5
! 10.0.0.5 = the remote DHCP server
! Converts DHCP broadcasts to unicast and forwards them
```

This is called a **DHCP relay agent**.

---

## Deep Dive: Why Exclude Addresses?

Without exclusions, DHCP could hand out the router's own IP (.1) or reserved server IPs to a random laptop. Best practice:

```
ip dhcp excluded-address 192.168.1.1 192.168.1.10
! Reserve .1-.10 for:
! .1 = router/gateway
! .2 = server
! .3 = printer
! .4-.10 = future static devices
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| PC says "APIPA" (169.254.x.x) | DHCP not working — check router interface is `no shutdown`, pool config correct |
| PC gets wrong gateway | Check `default-router` in the DHCP pool |
| Router's own IP was assigned to a PC | Add `ip dhcp excluded-address` for the router's IP |
| PC gets IP from wrong pool | Check `network` statement matches the interface subnet |

---

## Challenge

1. Add a second DHCP pool for VLAN 20 (192.168.20.0/24) with gateway .1 and DNS 1.1.1.1
2. Try `ipconfig /release` then `ipconfig /renew` on a PC to see the DORA process in action

---

*[← Previous: Trunking](Lab05-Trunking.md) | [Next: Router-on-a-Stick →](Lab07-Router-on-a-Stick.md)*
