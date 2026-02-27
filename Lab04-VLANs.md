# Lab 04: Creating VLANs and Assigning Ports

**Level:** 🟢 Beginner | **Time:** 20 minutes

---

## What You'll Learn

- What VLANs are and why they matter
- How to create VLANs on a switch
- How to assign switch ports to VLANs
- How to verify VLAN configuration

---

## Concepts for Beginners

### What is a VLAN?
A **Virtual LAN** divides one physical switch into multiple **separate logical networks**. Devices in VLAN 10 can talk to each other but CANNOT talk to devices in VLAN 20 — even though they're plugged into the same switch. It's like having separate switches without buying separate hardware.

### Why Use VLANs?
- **Security:** Keep sensitive departments (HR, Finance) isolated
- **Performance:** Reduce broadcast traffic — broadcasts stay within the VLAN
- **Organization:** Group users by function, not physical location
- **Flexibility:** Move a user to a different VLAN without moving their desk

### The Rule: 1 VLAN = 1 Subnet = 1 Broadcast Domain
Each VLAN is its own network. VLAN 10 devices use one subnet (e.g., 192.168.10.0/24), VLAN 20 uses another (192.168.20.0/24). To communicate BETWEEN VLANs, you need a router (covered in Lab 07).

---

## Topology

```
         [Switch1]
        /    |    \
    Gi0/1  Gi0/2  Gi0/3  Gi0/4
     │      │      │      │
   [PC1]  [PC2]  [PC3]  [PC4]
  VLAN 10  VLAN 10  VLAN 20  VLAN 20
  .10      .20      .10      .20
```

| PC | VLAN | IP Address | Subnet |
|----|------|-----------|--------|
| PC1 | 10 (Sales) | 192.168.10.10 | 255.255.255.0 |
| PC2 | 10 (Sales) | 192.168.10.20 | 255.255.255.0 |
| PC3 | 20 (Engineering) | 192.168.20.10 | 255.255.255.0 |
| PC4 | 20 (Engineering) | 192.168.20.20 | 255.255.255.0 |

---

## Step-by-Step Configuration

### Step 1: Configure PCs

Set each PC's IP address via **Desktop → IP Configuration** (no default gateway needed yet):

- **PC1:** 192.168.10.10 / 255.255.255.0
- **PC2:** 192.168.10.20 / 255.255.255.0
- **PC3:** 192.168.20.10 / 255.255.255.0
- **PC4:** 192.168.20.20 / 255.255.255.0

### Step 2: Create VLANs on the Switch

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1

! Create VLAN 10
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config-vlan)# exit

! Create VLAN 20
SW1(config)# vlan 20
SW1(config-vlan)# name ENGINEERING
SW1(config-vlan)# exit
```

### Step 3: Assign Ports to VLANs

```
! Assign Gi0/1 and Gi0/2 to VLAN 10 (Sales)
SW1(config)# interface GigabitEthernet0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# exit

SW1(config)# interface GigabitEthernet0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# exit

! Assign Gi0/3 and Gi0/4 to VLAN 20 (Engineering)
SW1(config)# interface GigabitEthernet0/3
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20
SW1(config-if)# exit

SW1(config)# interface GigabitEthernet0/4
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20
SW1(config-if)# exit
```

**Shortcut — assign a range of ports:**
```
SW1(config)# interface range GigabitEthernet0/1-2
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# exit
```

### Step 4: Save

```
SW1(config)# end
SW1# copy running-config startup-config
```

---

## Verification

### Check VLANs exist:
```
SW1# show vlan brief
```

Expected output:
```
VLAN Name                             Status    Ports
---- -------------------------------- --------- ----------------------------
1    default                          active    Gi0/5, Gi0/6 (remaining ports)
10   SALES                            active    Gi0/1, Gi0/2
20   ENGINEERING                      active    Gi0/3, Gi0/4
```

### Check a specific interface:
```
SW1# show interfaces GigabitEthernet0/1 switchport
```

Look for:
```
Access Mode VLAN: 10 (SALES)
```

---

## Testing VLAN Isolation

### Test within VLAN 10:
From PC1:
```
ping 192.168.10.20       ! → PC2 — should SUCCEED ✅
```

### Test within VLAN 20:
From PC3:
```
ping 192.168.20.20       ! → PC4 — should SUCCEED ✅
```

### Test between VLANs:
From PC1:
```
ping 192.168.20.10       ! → PC3 — should FAIL ❌
```

**This failure is expected!** VLANs are isolated. Even though all PCs are on the same switch, VLAN 10 and VLAN 20 can't communicate without a router. You'll fix this in Lab 07 (Router-on-a-Stick).

---

## Deep Dive: VLAN 1 — The Default

Every switch comes with **VLAN 1** as the default VLAN. All ports start in VLAN 1. It's also used for management traffic (CDP, STP BPDUs).

**Best practice:** Don't use VLAN 1 for user traffic. Move user ports to other VLANs and keep VLAN 1 as a management VLAN (or don't use it at all for security).

---

## Deep Dive: Access Port vs Trunk Port

| Port Type | Carries | Connects To |
|-----------|---------|-------------|
| **Access** | ONE VLAN only | End devices (PCs, printers, phones) |
| **Trunk** | MULTIPLE VLANs | Other switches, routers |

In this lab, all ports are **access ports** because they connect to PCs. In the next lab (Lab 05), you'll configure **trunk ports** between switches.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `show vlan brief` doesn't show the VLAN | Did you create it? `vlan 10` / `name SALES` |
| Port not in the right VLAN | Check with `show vlan brief` — did you assign it? |
| PCs in same VLAN can't ping | Check IPs and subnet masks are in the same subnet |
| PCs in different VLANs CAN ping | Something's wrong — check port assignments |

---

## Challenge

1. Create a **VLAN 30** called "MANAGEMENT" and assign port Gi0/5 to it
2. Add a PC with IP 192.168.30.10 and verify it's isolated from VLANs 10 and 20

---

*[← Previous: Static Routing](Lab03-Static-Routing.md) | [Next: Trunking →](Lab05-Trunking.md)*
