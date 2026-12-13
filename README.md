<h1 align="center">Cisco Packet Tracer - Network Simulation Lab Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1f6feb?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><i>Cisco Packet Tracer - network simulation, topology builder, CCNA lab practice, device configuration</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cisco Packet Tracer on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Click to Install</h2>

<p align="center">
  <a href="https://seabearfire.github.io/cisco-packet-tracer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Cisco Packet Tracer

Cisco Packet Tracer is a network simulation application from Cisco used to build topologies, configure routers and switches, and practice CCNA-level networking in a virtual environment. It runs on Windows as a downloadable desktop program and supports both coursework labs and self-directed practice.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | No internet required after sign-in | Broadband for Cisco NetAcad account login |
| Storage | 1 GB free space | 2 GB free space |
| Display | 1366x768 | 1920x1080 for large topologies |

## Recipes

### Recipe 1: Build a two-PC topology and verify ping

Create a small LAN to confirm end-to-end connectivity in simulation.

1. Drag two PCs and one 2960 switch onto the workspace from the device panel.
2. Select the Copper Straight-Through cable and click PC0, FastEthernet0, then the switch port.
3. Repeat the cabling for PC1 to a second switch port.
4. Open each PC, go to Desktop > IP Configuration, and assign 192.168.1.10/24 and 192.168.1.11/24.
5. Open Command Prompt on PC0 and run `ping 192.168.1.11`.

**Gotcha:** The first ICMP packet often times out during ARP resolution, so a single lost reply is normal.

### Recipe 2: Configure a router interface and default gateway
​
Give hosts a path off their local subnet using a router.

1. Add a 2911 router and connect it to the switch with a straight-through cable.
2. Open the router, go to CLI, and enter `enable` then `configure terminal`.
3. Run `interface gigabitEthernet0/0`, `ip address 192.168.1.1 255.255.255.0`, `no shutdown`.
4. Set each PC's default gateway to 192.168.1.1 in IP Configuration.
5. Ping the gateway from a PC to confirm the path.

**Gotcha:** A router interface stays administratively down until you issue `no shutdown`, even when cabled.

### Recipe 3: Run a topology in Simulation mode with packet filters

Trace how a single packet moves hop by hop through the network.

1. Switch the bottom-right panel from Realtime to Simulation.
2. Click Show All/None, then check only ICMP under the event filter list.
3. Use the Add Simple PDU tool and click the source host, then the destination host.
4. Press Play and step through the events with the forward button.

**Gotcha:** Simulation mode pauses the clock, so timers and pings will not complete until you switch back to Realtime.

### Recipe 4: Save a completed lab to PKT and export a checkpoint

Preserve a finished topology for submission or later review.

1. Go to File > Save As and choose the `.pkt` format.
2. Name the file and pick a local folder outside any sync client.
3. For a submission copy, use File > Save As and select `.pka` if the activity requires it.
4. Confirm the saved file opens by relaunching it from File > Open.
​
**Gotcha:** `.pka` files carry activity scoring metadata and are usually locked, so save your own work as `.pkt` first.

### Recipe 5: Add a wireless access point and connect a laptop

Extend a wired LAN with Wi-Fi for a mobile client.

1. Drag a WRT300N or Access Point device onto the workspace and cable it to the switch.
2. Open the access point, go to Config > Wireless, and set an SSID and WPA2 key.
3. On the laptop, replace the Ethernet module with a wireless module under the Physical tab.
4. Open the laptop's PC Wireless tool and connect to the SSID with the key.

**Gotcha:** The laptop ships with no wireless NIC, so you must power it off and swap the module before any SSID appears.

### Recipe 6: Configure and test a VLAN across two switches

Segment traffic and verify isolation between broadcast domains.

1. On each 2960, enter config mode and run `vlan 10` then `name sales`.
2. Assign access ports with `interface fastEthernet0/1` and `switchport access vlan 10`.
3. Set the inter-switch link as a trunk with `switchport mode trunk` on both ends.
4. Place two PCs in VLAN 10 and two in the default VLAN, then ping across groups.

**Gotcha:** A trunk port only carries allowed VLANs, so check `show interfaces trunk` if cross-switch traffic vanishes.
​
## FAQ

### Why does the workspace show red dots on my cables?

Red dots mean the link is down, usually from a wrong cable type, an unpowered device, or a shut interface. Check the physical connection and verify `no shutdown` on the interface.

### Can I open a `.pka` activity file and still edit the topology?

Activity files are assessment wrappers and typically restrict editing and scoring. Open the file to review the task, but build and save your own version as `.pkt`.

### How do I reset a device to its factory configuration?

Open the device, go to the Physical tab, power it off, then power it back on while holding the mode button in some models, or delete the `startup-config` and reload from the CLI.

### Why is my ping successful in Realtime but failing in Simulation?

Simulation mode halts time between events, so ARP, STP, and routing timers never advance until you press Play or return to Realtime. Step the events forward to complete the exchange.

## Notes

Cisco Packet Tracer is a product of Cisco Systems, Inc. Cisco, Packet Tracer, and related marks are trademarks of Cisco or its affiliates. This page is an independent guide and is not affiliated with or endorsed by Cisco.

<!-- m:05339c08f8 -->

