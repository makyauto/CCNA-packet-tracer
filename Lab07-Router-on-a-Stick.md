# Lab 07: Inter-VLAN Routing (Router-on-a-Stick)

**Level:** 🟢 Beginner | **Time:** 25 minutes

---

## What You'll Learn

- Why VLANs can't communicate without a router
- How Router-on-a-Stick (ROAS) works with subinterfaces
- Full configuration of VLANs + trunking + routing in one lab

---

## Concepts for Beginners

### Why Can't VLANs Talk to Each Other?
Each VLAN is its own broadcast domain — its own isolated network. A switch only forwards frames within the same VLAN. To send traffic between VLANs, you need a **Layer 3 device** (a router or Layer 3 switch) to route packets between the subnets.

### What is Router-on-a-Stick?
Instead of using a separate router port for each VLAN, you use **one physical link** configured as a trunk, with **subinterfaces** — virtual interfaces on the router, one per VLAN. Each subinterface acts as the **default gateway** for its VLAN.

```
Physical: ONE cable (trunk)
Logical:  Multiple subinterfaces

Router Gi0/0 ──trunk──→ Switch
  ├── Gi0/0.10  (VLAN 10 gateway: 192.168.10.1)
  └── Gi0/0.20  (VLAN 20 gateway: 192.168.20.1)
```

---

## Topology

```
  [PC1]  [PC2]  [PC3]  [PC4]
  V10    V10    V20    V20
    │      │      │      │
   Gi0/1  Gi0/2  Gi0/3  Gi0/4
            [SW1]
              │ Gi0/5 (trunk)
              │
            Gi0/0 (trunk)
            [R1]
          .10 = Gi0/0.10 (VLAN 10)
          .20 = Gi0/0.20 (VLAN 20)
```

| PC | VLAN | IP Address | Gateway |
|----|------|-----------|---------|
| PC1 | 10 | 192.168.10.10 | 192.168.10.1 |
| PC2 | 10 | 192.168.10.20 | 192.168.10.1 |
| PC3 | 20 | 192.168.20.10 | 192.168.20.1 |
| PC4 | 20 | 192.168.20.20 | 192.168.20.1 |

---

## Step-by-Step Configuration

### Step 1: Configure the Switch

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1

! Create VLANs
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config-vlan)# exit
SW1(config)# vlan 20
SW1(config-vlan)# name ENGINEERING
SW1(config-vlan)# exit

! Assign access ports
SW1(config)# interface range Gi0/1-2
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# exit

SW1(config)# interface range Gi0/3-4
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 20
SW1(config-if-range)# exit

! Configure trunk to router
SW1(config)# interface Gi0/5
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20
SW1(config-if)# exit

SW1(config)# end
SW1# copy running-config startup-config
```

### Step 2: Configure the Router (The "Stick")

```
Router> enable
Router# configure terminal
Router(config)# hostname R1

! Bring up the physical interface (no IP on the main interface!)
R1(config)# interface GigabitEthernet0/0
R1(config-if)# no shutdown
R1(config-if)# exit

! Create subinterface for VLAN 10
R1(config)# interface GigabitEthernet0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
R1(config-subif)# exit

! Create subinterface for VLAN 20
R1(config)# interface GigabitEthernet0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
R1(config-subif)# exit

R1(config)# end
R1# copy running-config startup-config
```

**Key commands explained:**

| Command | What It Does |
|---------|-------------|
| `interface Gi0/0.10` | Creates subinterface .10 (the number can be anything, but matching the VLAN ID is best practice) |
| `encapsulation dot1Q 10` | Tags traffic on this subinterface with VLAN 10 |
| `ip address 192.168.10.1 ...` | This becomes the default gateway for VLAN 10 |

> ⚠️ **Common mistakes:**
> - Forgetting `no shutdown` on the main physical interface (Gi0/0)
> - Putting an IP on the main interface instead of subinterfaces
> - Mismatching the VLAN ID in `encapsulation dot1Q` with the actual VLAN

### Step 3: Configure PCs

Set each PC via Desktop → IP Configuration:

| PC | IP Address | Subnet Mask | Default Gateway |
|----|-----------|-------------|----------------|
| PC1 | 192.168.10.10 | 255.255.255.0 | **192.168.10.1** |
| PC2 | 192.168.10.20 | 255.255.255.0 | **192.168.10.1** |
| PC3 | 192.168.20.10 | 255.255.255.0 | **192.168.20.1** |
| PC4 | 192.168.20.20 | 255.255.255.0 | **192.168.20.1** |

> ⚠️ **The gateway is critical!** Each VLAN's gateway is the router subinterface IP for that VLAN.

---

## Verification

### On the Router:
```
R1# show ip interface brief
```

Expected:
```
Interface              IP-Address      OK? Method Status Protocol
GigabitEthernet0/0     unassigned      YES unset  up     up
GigabitEthernet0/0.10  192.168.10.1    YES manual up     up
GigabitEthernet0/0.20  192.168.20.1    YES manual up     up
```

```
R1# show ip route
```

You should see connected routes for both 192.168.10.0/24 and 192.168.20.0/24.

---

## Testing Inter-VLAN Routing

### From PC1 (VLAN 10):
```
ping 192.168.10.20      ! Same VLAN → should work ✅
ping 192.168.10.1       ! Gateway → should work ✅
ping 192.168.20.1       ! Other VLAN gateway → should work ✅
ping 192.168.20.10      ! PC3 in other VLAN → should work ✅ (ROUTED!)
```

### The packet path for inter-VLAN ping (PC1 → PC3):
```
PC1 (192.168.10.10)
  → SW1 (VLAN 10 → trunk, tagged VLAN 10)
    → R1 subinterface Gi0/0.10 (receives, routes to 192.168.20.0/24)
      → R1 subinterface Gi0/0.20 (sends out, tagged VLAN 20)
        → SW1 (trunk → VLAN 20)
          → PC3 (192.168.20.10)
```

The packet goes **down to the switch, up to the router, back down to the switch** — that's why it's called Router-on-a-Stick!

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Same VLAN works, inter-VLAN fails | Check router subinterfaces are `up/up`. Check `encapsulation dot1Q` matches VLAN IDs. |
| "Destination unreachable" | Check default gateway on PCs — must point to the router subinterface for their VLAN |
| Subinterface is `down/down` | Main interface (Gi0/0) needs `no shutdown` |
| Trunk not working | `show interfaces trunk` on switch — is the port trunking? Are VLANs allowed? |

---

## Challenge

1. Add **VLAN 30** (192.168.30.0/24) with a subinterface on the router and verify all three VLANs can communicate
2. Configure **DHCP pools** on R1 for each VLAN so PCs get addresses automatically

---

*[← Previous: DHCP](Lab06-DHCP.md) | [Next: Single-Area OSPF →](Lab08-OSPF-Single-Area.md)*
