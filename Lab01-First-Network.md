# Lab 01: Your First Network — Two PCs, One Switch

**Level:** 🟢 Beginner | **Time:** 15 minutes

---

## What You'll Learn

- How to place devices in Packet Tracer
- How to connect devices with cables
- How to assign IP addresses to PCs
- How to test connectivity with `ping`

---

## Concepts for Beginners

### What is a Switch?
A switch connects devices on the **same network** (same LAN). When PC1 sends data to PC2, the switch looks at the destination MAC address and forwards the frame to the correct port. Unlike an old hub, a switch is smart — it only sends data where it needs to go.

### What is an IP Address?
An IP address is like a mailing address for a device on a network. Every device needs a unique IP address to communicate. IPv4 addresses look like `192.168.1.1` — four numbers (0-255) separated by dots.

### What is a Subnet Mask?
The subnet mask tells the device which part of the IP address is the **network** part and which part is the **host** (device) part. `255.255.255.0` means the first three numbers are the network, and the last number identifies the specific device.

### What is Ping?
`ping` sends a small test packet to another device and waits for a reply. If you get a reply, the connection works. If you get "Request timed out," something is wrong.

---

## Topology

```
    [PC1] ─── Gi0/1 [Switch1] Gi0/2 ─── [PC2]
  192.168.1.10                        192.168.1.20
```

**Devices needed:**
- 1× Switch (2960)
- 2× PC

**Cables:**
- PC1 to Switch: **Copper Straight-Through** cable
- PC2 to Switch: **Copper Straight-Through** cable

---

## Step-by-Step Instructions

### Step 1: Place the Devices

1. Open Packet Tracer
2. From the bottom panel, click **Network Devices** → **Switches** → drag a **2960 Switch** to the workspace
3. Click **End Devices** → drag two **PCs** onto the workspace (one on each side of the switch)

### Step 2: Connect the Cables

1. Click the **Connections** icon (lightning bolt) at the bottom
2. Select **Copper Straight-Through** cable
3. Click **PC1** → select **FastEthernet0** → click **Switch1** → select **GigabitEthernet0/1**
4. Click **PC2** → select **FastEthernet0** → click **Switch1** → select **GigabitEthernet0/2**
5. Wait for the link lights to turn **green** (this takes a few seconds)

> 💡 **Cable types:** Use **straight-through** to connect different device types (PC to switch). Use **crossover** to connect same device types (switch to switch, PC to PC). In modern networks, auto-MDIX handles this automatically, but Packet Tracer may still require the correct cable.

### Step 3: Configure PC1's IP Address

1. Click on **PC1**
2. Go to the **Desktop** tab
3. Click **IP Configuration**
4. Set:
   - **IP Address:** `192.168.1.10`
   - **Subnet Mask:** `255.255.255.0`
   - **Default Gateway:** (leave blank for now — we have no router)

### Step 4: Configure PC2's IP Address

1. Click on **PC2**
2. Go to **Desktop** → **IP Configuration**
3. Set:
   - **IP Address:** `192.168.1.20`
   - **Subnet Mask:** `255.255.255.0`
   - **Default Gateway:** (leave blank)

### Step 5: Test Connectivity

1. Click on **PC1**
2. Go to **Desktop** → **Command Prompt**
3. Type:
```
ping 192.168.1.20
```

**Expected output:**
```
Pinging 192.168.1.20 with 32 bytes of data:

Reply from 192.168.1.20: bytes=32 time<1ms TTL=128
Reply from 192.168.1.20: bytes=32 time<1ms TTL=128
Reply from 192.168.1.20: bytes=32 time<1ms TTL=128
Reply from 192.168.1.20: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.20:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

> ⚠️ **First ping may fail!** The very first ping often shows "Request timed out" because the switch is still learning MAC addresses (ARP process). This is normal. Try again.

---

## Verification Commands

From **PC1's command prompt:**
```
ipconfig                    ! Shows your IP configuration
ping 192.168.1.20           ! Tests connectivity to PC2
arp -a                      ! Shows learned MAC addresses
```

---

## Deep Dive: What Actually Happened?

When PC1 pinged PC2, here's what occurred behind the scenes:

1. **PC1 checks:** "Is 192.168.1.20 on my subnet?" → YES (same /24 network)
2. **PC1 needs PC2's MAC address** → sends an **ARP Request** (broadcast): "Who has 192.168.1.20?"
3. **Switch floods** the ARP request out all ports (except the source port)
4. **PC2 replies** with an ARP Reply: "That's me! My MAC is XX:XX:XX:XX:XX:XX"
5. **Switch learns** both MAC addresses and their ports
6. **PC1 sends** the ping (ICMP Echo Request) to PC2's MAC address
7. **Switch forwards** directly to PC2's port (no flooding — it knows the MAC now)
8. **PC2 replies** with ICMP Echo Reply

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Link lights are orange/red | Wait 30 seconds — STP is converging. Or check cable type. |
| "Request timed out" on all pings | Verify IP addresses and subnet masks match on both PCs |
| Can't find cable option | Make sure you click the Connections icon (lightning bolt), not Auto |

---

## Challenge: Try This Next

1. Add a **third PC** (192.168.1.30) to the switch and ping all three PCs from each other
2. Try giving PC3 a **different subnet** (192.168.**2**.30) — can it ping the others? Why not?

---

*[Next Lab: Router Basics →](Lab02-Router-Basics.md)*
