<a id="l36"></a>
# Lesson 36 · Inter-VLAN routing

*Part V · Finding the way*

| | |
| --- | --- |
| **Time** | About two hours, including the lab. The natural break is after section 36.4. |
| **You need** | Packet Tracer, the file `L35_primo_router.pkt` you saved in the previous lesson, and your notebook. |
| **Before this lesson** | [L27 VLANs](L27_vlan.md#l27_2) (access ports, one VLAN = one network), [L28 802.1Q trunks](L28_trunk.md#l28_3) (tags, native VLAN, allowed VLANs), [L34 How a router decides](L34_router_decide.md), and [L35 First router](L35_primo_router.md) (L3 interfaces, connected routes). |
| **CCNA v2.0 exam** | 2.1.a (L3 interfaces, including subinterfaces) and 2.1.d (SVIs): configure and verify inter-VLAN routing with *router-on-a-stick* and with a Layer 3 switch, and recognize the common mistakes. |

**By the end of this lesson, you will be able to:**

1. explain why two different VLANs need a router to talk to each other;
2. configure **router-on-a-stick**: subinterfaces with `encapsulation dot1Q`, the native VLAN, and the trunk on the switch;
3. configure a **Layer 3 switch** with **SVIs**, `ip routing`, and a **routed port** (`no switchport`);
4. choose between the two solutions and give reasons for your choice;
5. diagnose the three most common mistakes: a VLAN not allowed on the trunk, a subinterface with the wrong VLAN, and an SVI that is down because its VLAN has no active ports.

---

<a id="l36_1"></a>
## 36.1 Today's problem: the office and the storeroom need to talk

On the test bench, the VLANs have been working for weeks: office, storeroom, and workshop floor are separate, just as Marta wanted (L27). Then Giorgio turns up with a practical question.

> “The labels for the shelves come out of the storeroom's label printer, but it gets its data from the shop software, which is in the office. If you put them in two different VLANs, will the label printer stop working?”

The technician nods.

> “With VLANs alone, yes. They are two different networks, and between different networks you need a router. But `R1-GARAGE` has only one port toward the switch, and there are seven VLANs.”

The test computer from L35 is still on the bench, playing the part of the shop server (`192.168.10.170`, VLAN 10). The technician has reopened Fa0/11 on `SW1-OFFICE`, one of the test ports from L27, and has connected a PC to it with the address the label printer will have after the migration: `192.168.10.201/28`, VLAN 20, gateway `192.168.10.193`. From the server, `ping 192.168.10.201` fails.

<a id="l36_p"></a>
### Take a guess

<a id="p-l36-01"></a>
**Take a guess · P-L36-01** · *prediction*

There is only one cable between `R1-GARAGE` and `SW1-OFFICE`. How can the router act as the gateway for all seven VLANs?

- **A.** It can't: a physical interface has only one address, so you need one cable per VLAN.
- **B.** You give seven addresses to the same physical interface, one per network.
- **C.** You make all the VLANs native, so they reach the router without a tag.
- **D.** The cable becomes a trunk, and on that same port the router creates one logical interface per VLAN.

<a id="p-l36-02"></a>
**Take a guess · P-L36-02** · *prediction*

With the right solution in place, a packet goes from the server (VLAN 10) to the storeroom PC (VLAN 20). Both are connected to `SW1-OFFICE`. How many times does the packet cross the cable between the switch and the router?

- **A.** None: they are on the same switch, so the switch delivers it directly.
- **B.** Once: it goes to the router, and the router delivers it.
- **C.** Twice: it goes up to the router with tag 10 and comes back down with tag 20.
- **D.** Four times: the ARP request there and back, plus the packet there and back.

The answers will come in sections 36.3 and 36.4.

<a id="l36_r"></a>
### What you need to know already

<a id="r-l36-01"></a>
**Quick check · R-L36-01**

On an 802.1Q trunk, how does the switch at the other end know which VLAN a frame belongs to? And which VLAN travels without this information?

<details>
<summary>Feedback</summary>

From the 802.1Q **tag** inserted in the frame, which contains the VLAN number. The **native VLAN** travels **without a tag**: in the garage's plan it is VLAN 999, which has no hosts. Reread [28.3](L28_trunk.md#l28_3) and [28.4 in L28](L28_trunk.md#l28_4).

</details>

<a id="r-l36-02"></a>
**Quick check · R-L36-02**

Why can't the server in VLAN 10 and the PC in VLAN 20 talk to each other, even though they are on the same switch?

<details>
<summary>Feedback</summary>

Because every VLAN is a separate **broadcast domain** and, in the garage's plan, a **different IP network** (`.160/27` and `.192/28`). The switch does not forward frames from one VLAN to another; and as far as IP is concerned, the destination is remote, so the packet goes to the gateway. Reread [27.2 in L27](L27_vlan.md#l27_2) and [13.5 in L13](L13_ipv4.md#l13_5).

</details>

<a id="r-l36-03"></a>
**Quick check · R-L36-03**

A router interface with `192.168.10.193/28` is `up/up`. Which lines does it produce in the routing table?

<details>
<summary>Feedback</summary>

`C 192.168.10.192/28` and `L 192.168.10.193/32`. Reread [35.5 in L35](L35_primo_router.md#l35_5).

</details>

---

<a id="l36_2"></a>
## 36.2 VLANs are networks: you need a router

Let's go over what happens when the server tries to reach `192.168.10.201`:

1. the server makes the decision you saw in L13: `.201` is not on its network `.160/27`, so the destination is **remote** and the packet goes to the gateway `192.168.10.161`;
2. the gateway must be in **VLAN 10**, because to reach it the server sends a frame that the switch delivers only inside VLAN 10;
3. once the gateway has received the packet, it must be able to deliver it in **VLAN 20**, where `.201` is.

So you need a Layer 3 device with **a foot in every VLAN**: an address on the network of each one. This is **inter-VLAN routing**, that is, routing between VLANs. There are three ways to do it.

<a id="f-l36-01"></a>
**Figure 36.1**

![Three ways to do inter-VLAN routing: a router with a separate cable for each VLAN; a router with a single trunk cable and one logical subinterface for each VLAN; a Layer 3 switch with a virtual interface for each VLAN inside it.](../figure/L36/F-L36-01.svg)

A router with one port per VLAN, a router with a single trunk and subinterfaces (router-on-a-stick), and a Layer 3 switch with one virtual interface per VLAN.

The first way, **one router port per VLAN**, works but uses up ports: `R1-GARAGE` has three, and there are seven VLANs. It is used only when there are very few VLANs. That leaves the other two, which are the heart of this lesson.

---

<a id="l36_3"></a>
## 36.3 Router-on-a-stick

The idea is in the name: the router sits “on a stick”, connected to the switch by **a single cable**, but that cable is a **trunk**. The trunk carries the frames of all the VLANs, each with its own tag (L28). On its side, the router divides the physical interface into several **subinterfaces**: **logical** interfaces, one per VLAN, each with its own address.

So the answer to **P-L36-01** is **D**. With subinterfaces, one physical interface becomes many logical interfaces, and the trunk brings each of them the frames of its VLAN. One cable per VLAN (**A**) is a possible solution, but not the only one, and here there are not enough ports. There is only **one** native VLAN (**C**) per trunk: by definition, it is the only one without a tag. And seven addresses on the same physical interface (**B**) would put seven networks in the same broadcast domain: exactly what the VLANs were meant to avoid.

**How to write it.** A subinterface has the same name as the physical interface, plus a dot and a number: `GigabitEthernet0/0/1.10`. Inside it, the command that matters is:

```
encapsulation dot1Q <VLAN number>
```

It tells the router: “the frames that arrive with this tag are mine; the ones I send, I mark with this tag”. The **number after the dot** is only a name: for clarity, people use the same number as the VLAN, but what ties the subinterface to the VLAN is **only** `encapsulation dot1Q`.

<a id="es-l36-01"></a>
**Worked example · ES-L36-01** · the subinterfaces of `R1-GARAGE`

We start from the L35 configuration: G0/0/1 has the gateway address of the office network directly on the physical port. First you remove that address, then you create the subinterfaces. Here are the first two; the others are the same, with the values from the table that follows.

```
R1-GARAGE#configure terminal
R1-GARAGE(config)#interface GigabitEthernet0/0/1
R1-GARAGE(config-if)#description Trunk to SW1-OFFICE Fa0/24
R1-GARAGE(config-if)#no ip address
R1-GARAGE(config-if)#no ipv6 address
R1-GARAGE(config-if)#exit
R1-GARAGE(config)#interface GigabitEthernet0/0/1.10
R1-GARAGE(config-subif)#description VLAN 10 OFFICE
R1-GARAGE(config-subif)#encapsulation dot1Q 10
R1-GARAGE(config-subif)#ip address 192.168.10.161 255.255.255.224
R1-GARAGE(config-subif)#ipv6 address 2001:db8:4f2a:1010::1/64
R1-GARAGE(config-subif)#ipv6 address fe80::1 link-local
R1-GARAGE(config-subif)#exit
R1-GARAGE(config)#interface GigabitEthernet0/0/1.20
R1-GARAGE(config-subif)#description VLAN 20 STOREROOM
R1-GARAGE(config-subif)#encapsulation dot1Q 20
R1-GARAGE(config-subif)#ip address 192.168.10.193 255.255.255.240
R1-GARAGE(config-subif)#ipv6 address 2001:db8:4f2a:1030::1/64
R1-GARAGE(config-subif)#ipv6 address fe80::1 link-local
R1-GARAGE(config-subif)#exit
…
R1-GARAGE(config)#interface GigabitEthernet0/0/1.999
R1-GARAGE(config-subif)#description VLAN 999 NATIVE, no hosts
R1-GARAGE(config-subif)#encapsulation dot1Q 999 native
R1-GARAGE(config-subif)#end
```

Notice the new prompt, `(config-subif)#`. The physical port stays on (you typed `no shutdown` in L35) and has **no address**: now it is just the “pipe” for the subinterfaces. The subinterfaces do not need `no shutdown`: they follow the state of the physical port.

<a id="t-l36-01"></a>
**Table 36.1 · T-L36-01** · the subinterfaces of `R1-GARAGE` G0/0/1

| Subinterface | VLAN | IPv4 (gateway of the VLAN) | IPv6 |
| --- | --- | --- | --- |
| `.10` | 10 OFFICE | `192.168.10.161/27` | `2001:db8:4f2a:1010::1/64` |
| `.20` | 20 STOREROOM | `192.168.10.193/28` | `2001:db8:4f2a:1030::1/64` |
| `.30` | 30 GARAGE | `192.168.10.209/28` | `2001:db8:4f2a:1020::1/64` |
| `.40` | 40 GUEST | `192.168.10.1/25` | `2001:db8:4f2a:1040::1/64` |
| `.50` | 50 VOICE | `192.168.11.1/26` | `2001:db8:4f2a:1070::1/64` |
| `.60` | 60 CAMERAS | `192.168.11.65/27` | — |
| `.99` | 99 MGMT | `192.168.10.225/28` | `2001:db8:4f2a:1050::1/64` |
| `.999` | 999 NATIVE (`native`) | — | — |

All the subinterfaces with IPv6 also have `ipv6 address fe80::1 link-local`: using the same link-local address on different links is fine, because each VLAN is a link of its own. Be careful with the IPv6 prefixes: in the L19 plan, the workshop floor is `…:1020::` and the storeroom is `…:1030::`, not the other way around. VLAN 50, created in L29 after that plan, takes the first free prefix, `…:1070::`. For now, the cameras stay IPv4 only.

> **In the real world · The bench and the old network.** Subinterface `.40` has `192.168.10.1`, the same address that the provider's box has today on the old network. On the bench this is not a problem, because the bench is isolated. On migration day (L37), the box will give up `.1` and move to `.246`, on the transit link.

**The native VLAN.** Frames of the native VLAN reach the router **without a tag**. The router must know which subinterface they belong to: the keyword `native` in `encapsulation dot1Q 999 native` tells it. At the garage, the native VLAN is 999, which has no hosts: subinterface `.999` has no address and serves only to keep the router in agreement with the switch. In a network where the native VLAN does carry hosts (for example VLAN 1, the default), the subinterface with `native` would have its own address like the others. As an alternative, IOS lets you put the address of the native VLAN on the **physical port**: the frames without a tag belong to it.

**The switch.** At the other end of the cable, port Fa0/24 of `SW1-OFFICE` changes from access to trunk, with the native VLAN and the allowed VLANs from the plan (L28 and, for 50 and 60, L29):

```
SW1-OFFICE(config)#interface FastEthernet0/24
SW1-OFFICE(config-if)#description Trunk to R1-GARAGE G0/0/1
SW1-OFFICE(config-if)#switchport mode trunk
SW1-OFFICE(config-if)#switchport trunk native vlan 999
SW1-OFFICE(config-if)#switchport trunk allowed vlan 10,20,30,40,50,60,99,999
SW1-OFFICE(config-if)#switchport nonegotiate
```

The router does not negotiate trunks with DTP. That is why on the switch you type `switchport mode trunk`, which turns the trunk on without waiting for the other side, and `switchport nonegotiate`, which stops sending DTP messages to a device that does not understand them (L28). The port has been on since L35; if it were still shut down in the parking VLAN, as in L29, you would also need `no shutdown`.

> **Common mistake · The address before the encapsulation.** If you type `ip address` in a subinterface **before** `encapsulation dot1Q`, IOS rejects the command with a message like `% Configuring IP routing on a LAN subinterface is only allowed if that subinterface is already configured as part of an IEEE 802.10, IEEE 802.1Q, or ISL vLAN.` In plain words: first tell me which VLAN it belongs to, then give it an address. The order in ES-L36-01 is the right one.

> **Common mistake · The address left on the physical port.** If you forget `no ip address` on G0/0/1, then when you give `.10` the address `192.168.10.161/27`, IOS answers `% 192.168.10.160 overlaps with GigabitEthernet0/0/1`: it is the overlapping networks error from L35. First remove the address from the physical port, then put it on the subinterface.

<a id="q-l36-01"></a>
**Stop and try · Q-L36-01** · *single choice*

A colleague configures `interface GigabitEthernet0/0/1.30` with `encapsulation dot1Q 20`. Which VLAN does the subinterface belong to?

- **A.** VLAN 20, because `encapsulation dot1Q` is what counts.
- **B.** VLAN 30, because the number after the dot is 30.
- **C.** Both: it receives frames with tag 20 and with tag 30.
- **D.** Neither: IOS rejects the command if the two numbers differ.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the encapsulation is what ties the subinterface to the VLAN.
- **B.** The number after the dot is only a name; making it the same as the VLAN is a good habit, not a rule.
- **C.** A subinterface has only **one** `encapsulation dot1Q`.
- **D.** IOS accepts any subinterface number: that is exactly why this mistake goes unnoticed (36.7).

</details>

---

<a id="l36_4"></a>
## 36.4 Checking the setup and following the packet

**The router.** In `show ip interface brief`, the subinterfaces appear as interfaces in their own right:

```
R1-GARAGE#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.168.10.245  YES manual up                    up
GigabitEthernet0/0/1   unassigned      YES manual up                    up
GigabitEthernet0/0/1.10 192.168.10.161 YES manual up                    up
GigabitEthernet0/0/1.20 192.168.10.193 YES manual up                    up
GigabitEthernet0/0/1.30 192.168.10.209 YES manual up                    up
GigabitEthernet0/0/1.40 192.168.10.1   YES manual up                    up
GigabitEthernet0/0/1.50 192.168.11.1   YES manual up                    up
GigabitEthernet0/0/1.60 192.168.11.65  YES manual up                    up
GigabitEthernet0/0/1.99 192.168.10.225 YES manual up                    up
GigabitEthernet0/0/1.999 unassigned    YES unset  up                    up
GigabitEthernet0/0/2   unassigned      YES unset  administratively down down
```

The physical port is `up/up` and `unassigned`: that is correct. (The Method column can say `manual`, `unset`, or `NVRAM` depending on how and when the interface was configured: it does not matter.) And here is the table:

```
R1-GARAGE#show ip route
…
Gateway of last resort is not set

      192.168.10.0/24 is variably subnetted, 12 subnets, 5 masks
C        192.168.10.0/25 is directly connected, GigabitEthernet0/0/1.40
L        192.168.10.1/32 is directly connected, GigabitEthernet0/0/1.40
C        192.168.10.160/27 is directly connected, GigabitEthernet0/0/1.10
L        192.168.10.161/32 is directly connected, GigabitEthernet0/0/1.10
C        192.168.10.192/28 is directly connected, GigabitEthernet0/0/1.20
L        192.168.10.193/32 is directly connected, GigabitEthernet0/0/1.20
C        192.168.10.208/28 is directly connected, GigabitEthernet0/0/1.30
L        192.168.10.209/32 is directly connected, GigabitEthernet0/0/1.30
C        192.168.10.224/28 is directly connected, GigabitEthernet0/0/1.99
L        192.168.10.225/32 is directly connected, GigabitEthernet0/0/1.99
C        192.168.10.244/30 is directly connected, GigabitEthernet0/0/0
L        192.168.10.245/32 is directly connected, GigabitEthernet0/0/0
      192.168.11.0/24 is variably subnetted, 4 subnets, 3 masks
C        192.168.11.0/26 is directly connected, GigabitEthernet0/0/1.50
L        192.168.11.1/32 is directly connected, GigabitEthernet0/0/1.50
C        192.168.11.64/27 is directly connected, GigabitEthernet0/0/1.60
L        192.168.11.65/32 is directly connected, GigabitEthernet0/0/1.60
```

Every VLAN is a **connected** network: the router knows them all without static routes or routing protocols, and it can pass packets between any pair. It is the table from 34.7 without the default route and the body shop, which will arrive in L37.

**The switch.** The command for the trunk is `show interfaces trunk`; with the name of the port, it shows only that one (if Packet Tracer does not accept the form with the port, use `show interfaces trunk`):

```
SW1-OFFICE#show interfaces FastEthernet0/24 trunk

Port        Mode             Encapsulation  Status        Native vlan
Fa0/24      on               802.1q         trunking      999

Port        Vlans allowed on trunk
Fa0/24      10,20,30,40,50,60,99,999

Port        Vlans allowed and active in management domain
Fa0/24      10,20,30,40,50,60,99,999

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/24      10,20,30,40,50,60,99,999
```

`Mode on` means a trunk forced with `switchport mode trunk`; `trunking` means the trunk is active; the native VLAN is 999. The three lists show the VLANs **allowed** by the configuration, those allowed **and existing** on the switch, and those actually **forwarding** (STP, L30). A VLAN missing from the first list will never get through.

**The packet.** From the server, `tracert 192.168.10.201` now shows two lines: `192.168.10.161` (the router) and `192.168.10.201`. There is only one router in between, so only one extra hop. But what path does the packet physically take?

<a id="t-l36-02"></a>
**Table 36.2 · T-L36-02** · from the server (VLAN 10) to the storeroom PC (VLAN 20)

| Segment | Tag | Source MAC | Destination MAC | Source → destination IP |
| --- | --- | --- | --- | --- |
| server → SW1 (access port) | none | server | R1 G0/0/1 | `.170` → `.201` |
| SW1 Fa0/24 → R1 G0/0/1 (trunk) | **10** | server | R1 G0/0/1 | `.170` → `.201` |
| R1 G0/0/1 → SW1 Fa0/24 (trunk) | **20** | R1 G0/0/1 | storeroom PC | `.170` → `.201` |
| SW1 → storeroom PC (access port) | none | R1 G0/0/1 | storeroom PC | `.170` → `.201` |

So the answer to **P-L36-02** is **C**. The packet **goes up** to the router on the trunk with tag 10 and enters subinterface `.10`. The router finds the destination in the connected route `.192/28` of `.20`, builds a new frame (L34), and **sends it back down** the same cable with tag 20. The switch cannot deliver it on its own (**A**): the VLANs are separate, and that is exactly why you need the router. Once (**B**) is not enough, because the router is connected to the switch by the same cable for both VLANs. And the ARP requests (**D**) do not cross the router: each stays in its own VLAN (the server asks for the gateway's MAC address in VLAN 10, the router asks for the PC's in VLAN 20), and in any case they do not count as trips made by the packet.

Look at the MAC address: normally, all the subinterfaces use the **MAC address of the physical port**. The switch learns it on Fa0/24 both in VLAN 10 and in VLAN 20: there is no conflict, because the MAC address table is divided by VLAN.

<a id="f-l36-02"></a>
**Figure 36.2**

![A packet from the server in VLAN 10 reaches the switch, goes up to the router along the trunk with tag 10, is routed from the VLAN 10 subinterface to the VLAN 20 subinterface, comes back down the same cable with tag 20, and the switch delivers it to the storeroom PC without a tag.](../figure/L36/F-L36-02.svg)

Router-on-a-stick: the packet goes up to the router on the trunk with the tag of the source VLAN and comes back down the same cable with the tag of the destination VLAN.

This is where the limit of router-on-a-stick comes from: all the traffic **between** VLANs crosses the same cable twice and goes through the router. In the lab, the cable runs at 100 Mbit/s (Fa0/24 on the 2960); in the story, at 1 Gbit/s. For a garage that is more than enough; for a school with three hundred PCs exchanging files between VLANs, it is not.

<a id="cg-l36-01"></a>
**Guided case · CG-L36-01** · the diagnostic station

On the bench, you add a PC that plays the part of the diagnostic station, with the address it will have after the migration (`192.168.10.210/28`, VLAN 30). Complete the chain of checks.

1. Gateway to configure on the station: **________** (first host of `.208/28`).
2. Router subinterface that must exist: **________**, with `encapsulation dot1Q` **____** and address **________** **________**.
3. Switch command that confirms that VLAN 30 crosses the trunk: **________**; VLAN 30 must appear in the line **________**.
4. Line that must exist in the router's table: **________**.
5. From the server, `tracert 192.168.10.210` shows as its first hop **________**.

<details>
<summary>Feedback</summary>

1. **`192.168.10.209`**.
2. **`GigabitEthernet0/0/1.30`**, with `encapsulation dot1Q` **30** and `ip address` **`192.168.10.209 255.255.255.240`**.
3. **`show interfaces trunk`** (or `show interfaces FastEthernet0/24 trunk`); VLAN 30 must appear at least under **“Vlans allowed on trunk”** and, for traffic to pass, also in the two lists that follow.
4. **`C 192.168.10.208/28 is directly connected, GigabitEthernet0/0/1.30`** (along with `L 192.168.10.209/32`).
5. **`192.168.10.161`**: the gateway **of the server**, that is, subinterface `.10`. The first hop is always the one on the sender's side.

</details>

> **Break.** If you need one, stop here. When you come back, answer these: what ties a subinterface to a VLAN? Why does a packet between two VLANs cross the trunk twice?

---

<a id="l36_5"></a>
## 36.5 The Layer 3 switch

The second way takes the router off the stick and puts the routing **inside the switch**. A **Layer 3 switch** (also called a *multilayer switch*) is a switch that can also route: besides matching MAC addresses, it reads IP addresses and has a routing table.

For this example we leave the garage, which will use router-on-a-stick, and go to a larger company.

**Lanzi Printers** has three departments, each in its own VLAN: OFFICES (VLAN 10, `10.20.10.0/24`), PRINT (VLAN 20, `10.20.20.0/24`), and GRAPHICS (VLAN 30, `10.20.30.0/24`). All day long, the graphic designers move files of hundreds of megabytes to the print department's servers. The center of the network is an L3 switch, `SW-LANZI`; toward the Internet there is a router with a firewall, connected over a small link, `10.20.255.0/30` (switch `.1`, router `.2`).

There are three ingredients.

**1. The SVIs.** An **SVI** (*Switch Virtual Interface*) is a **logical** interface that represents a VLAN inside the switch: `interface Vlan10`. You have already used one to manage the switch (L25): there, its job was to make the switch reachable; here, it acts as the **gateway** for the hosts in the VLAN.

**2. Routing turned on.** On many L3 switches, and on the 3560 in Packet Tracer, IPv4 routing is **off** by default: the SVIs have an address, but the switch does not pass packets from one to another. You turn it on with `ip routing` (and, for IPv6, `ipv6 unicast-routing`). It is off on recent switches too, such as the Catalyst 9300: always check.

**3. A routed port toward the router.** The link to the Internet router is not in any VLAN: it is a link between two L3 devices, like the ones in L35. On an L3 switch, a physical port becomes a router-style interface with `no switchport`: it is a **routed port**. It does not belong to any VLAN and does not take part in STP.

<a id="es-l36-02"></a>
**Worked example · ES-L36-02** · `SW-LANZI`

```
SW-LANZI(config)#ip routing
SW-LANZI(config)#vlan 10
SW-LANZI(config-vlan)#name OFFICES
SW-LANZI(config-vlan)#exit
SW-LANZI(config)#vlan 20
SW-LANZI(config-vlan)#name PRINT
SW-LANZI(config-vlan)#exit
SW-LANZI(config)#vlan 30
SW-LANZI(config-vlan)#name GRAPHICS
SW-LANZI(config-vlan)#exit
SW-LANZI(config)#interface Vlan10
SW-LANZI(config-if)#ip address 10.20.10.1 255.255.255.0
SW-LANZI(config-if)#no shutdown
SW-LANZI(config-if)#interface Vlan20
SW-LANZI(config-if)#ip address 10.20.20.1 255.255.255.0
SW-LANZI(config-if)#no shutdown
SW-LANZI(config-if)#interface Vlan30
SW-LANZI(config-if)#ip address 10.20.30.1 255.255.255.0
SW-LANZI(config-if)#no shutdown
SW-LANZI(config-if)#interface GigabitEthernet0/1
SW-LANZI(config-if)#description Routed port to the Internet router
SW-LANZI(config-if)#no switchport
SW-LANZI(config-if)#ip address 10.20.255.1 255.255.255.252
SW-LANZI(config-if)#no shutdown
SW-LANZI(config-if)#exit
SW-LANZI(config)#ip route 0.0.0.0 0.0.0.0 10.20.255.2
```

The PC ports remain access ports in their VLANs, as in L27. The last line is a static default route to the Internet router: you will learn the syntax in L37; here it is enough to know that it creates `S* 0.0.0.0/0` (L34). Typing `no shutdown` on the SVIs is a precaution: `Vlan1` starts out shut down, and on some platforms so do the others.

The result:

```
SW-LANZI#show ip route
…
Gateway of last resort is 10.20.255.2 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 10.20.255.2
      10.0.0.0/8 is variably subnetted, 8 subnets, 3 masks
C        10.20.10.0/24 is directly connected, Vlan10
L        10.20.10.1/32 is directly connected, Vlan10
C        10.20.20.0/24 is directly connected, Vlan20
L        10.20.20.1/32 is directly connected, Vlan20
C        10.20.30.0/24 is directly connected, Vlan30
L        10.20.30.1/32 is directly connected, Vlan30
C        10.20.255.0/30 is directly connected, GigabitEthernet0/1
L        10.20.255.1/32 is directly connected, GigabitEthernet0/1
```

In place of the subinterfaces you see `Vlan10`, `Vlan20`, and `Vlan30`; the rest is a routing table like a router's. And the traffic between graphics and print never leaves the switch: it moves from one VLAN to the other **inside** the device, in hardware, at the speed of the ports.

<a id="f-l36-03"></a>
**Figure 36.3**

![A Layer 3 switch contains a virtual router with one interface for each VLAN, the SVIs, connected to the groups of ports of each VLAN. A physical port configured as routed connects the virtual router to an external router without belonging to any VLAN.](../figure/L36/F-L36-03.svg)

The SVIs are the ports of a virtual router inside the switch: each VLAN has its own, and the routed port leads outside without belonging to any VLAN.

**When an SVI is `up/up`.** An SVI has no cable of its own, so the switch decides its state, using a rule called *autostate*. The SVI is `up/up` only if:

1. the **VLAN exists** in the switch's VLAN database (`show vlan brief`);
2. **at least one** Layer 2 port in that VLAN is `up` and in the STP forwarding state: an access port of the VLAN, or a trunk that allows it;
3. the SVI is **not shut down** with `shutdown`.

If any one of the three is missing, the SVI stays down, its network disappears from the table (L35), and the hosts in that VLAN lose their gateway. This is mistake 3 in 36.7.

<a id="q-l36-02"></a>
**Stop and try · Q-L36-02** · *single choice*

On `SW-LANZI`, you remove `ip routing` and leave everything else as it is. What happens?

- **A.** The SVIs go down.
- **B.** The VLANs merge into a single network.
- **C.** Every PC still reaches its own gateway, but packets between different VLANs do not get through.
- **D.** The switch automatically uses the routed port as a trunk.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The state of the SVIs depends on the three conditions, not on `ip routing`.
- **B.** The VLANs stay separate: removing routing isolates them even more.
- **C.** Correct: the SVIs can still be reached from their own VLAN, but the switch does not route. It is a sneaky mistake, because the ping to the gateway works.
- **D.** The routed port stays a routed port; and without routing it no longer serves a purpose.

</details>

---

<a id="l36_6"></a>
## 36.6 Which one to choose

<a id="t-l36-03"></a>
**Table 36.3 · T-L36-03** · the three solutions compared

| | One router port per VLAN | Router-on-a-stick | Layer 3 switch |
| --- | --- | --- | --- |
| Router–switch links | one per VLAN | **one** (trunk) | none: the routing is inside the switch |
| Where the VLANs' gateways are | physical interfaces of the router | **subinterfaces** | **SVIs** |
| Traffic between VLANs | goes through the router | crosses the trunk **twice** and goes through the router | stays in the switch, in hardware |
| Weak point | you soon run out of ports | the trunk and the router are a bottleneck and a single point of failure | the switch costs more; it often does not do NAT, VPN, or firewalling |
| When | very few VLANs, old networks | small sites, little traffic between VLANs | medium and large networks, a lot of traffic between VLANs |

**For the garage**, the technician chooses router-on-a-stick. There is little traffic between VLANs (a few labels, the tablets reading from the shop software), and `R1-GARAGE` is needed anyway: for the Internet, for the body shop, and later for NAT (L45) and the VPN (L59). An L3 switch would be an extra expense with no problem to solve.

**For Lanzi Printers** it is the opposite: the heavy files between graphics and print would saturate a 1 Gbit/s trunk that is crossed twice. The L3 switch routes at the speed of the ports, and the Internet router deals only with what goes outside.

> **In the real world · L3 switches are everywhere.** In medium-sized company networks, the center of the network is almost always an L3 switch, with one SVI per VLAN, and the links to other L3 switches or to routers are routed ports, often bundled into a Layer 3 EtherChannel (L32). Router-on-a-stick is still common at small sites and in labs.

> **On the exam.** Expect configurations to complete or correct: the missing command is almost always `encapsulation dot1Q`, the word `native`, `switchport mode trunk` on the switch, `ip routing` on the L3 switch, or `no switchport` on the port toward the router. Remember that on subinterfaces the encapsulation goes **before** the address.

---

<a id="l36_7"></a>
## 36.7 Three common mistakes and how to find them

The method is always the same: start from **who** has the problem (just one VLAN? all of them?), then check the path: host (address and gateway) → access port (right VLAN) → trunk (VLAN allowed) → router (subinterface or SVI `up/up`, right VLAN, right address).

**Mistake 1 · The VLAN is not allowed on the trunk.** Symptom: the devices in VLAN 20 cannot even reach their gateway, `.193`; all the other VLANs work. On the router, `GigabitEthernet0/0/1.20` is `up/up` and the line `C 192.168.10.192/28` is there: from the router, everything looks fine. You can see the problem on the switch:

```
SW1-OFFICE#show interfaces FastEthernet0/24 trunk

Port        Mode             Encapsulation  Status        Native vlan
Fa0/24      on               802.1q         trunking      999

Port        Vlans allowed on trunk
Fa0/24      10,30,40,50,60,99,999
…
```

VLAN 20 is missing. Fix: `switchport trunk allowed vlan add 20`.

> **Common mistake · Forgetting `add`.** `switchport trunk allowed vlan 20`, **without** `add`, does not add VLAN 20: it **replaces** the list with VLAN 20 alone, and all the other VLANs stop getting through. To change an existing list, use `add` and `remove`.

**Mistake 2 · The subinterface has the wrong VLAN.** Symptom: the diagnostic station (VLAN 30) cannot reach the gateway `.209`; the other VLANs work. The switch is fine (VLAN 30 is allowed), and subinterface `.30` is `up/up` with the right address. So you look at the configuration:

```
R1-GARAGE#show running-config interface GigabitEthernet0/0/1.30
…
interface GigabitEthernet0/0/1.30
 description VLAN 30 GARAGE
 encapsulation dot1Q 3
 ip address 192.168.10.209 255.255.255.240
 …
end
```

A missing `0`: `dot1Q 3` instead of `dot1Q 30`. The frames with tag 30 reach the router, but no subinterface claims them, and they are dropped. Fix: `encapsulation dot1Q 30` in the subinterface.

**Mistake 3 · The SVI is down because the VLAN has no active ports.** At Lanzi Printers, on Monday morning, the graphic designers are the first to arrive, and none of them can reach the gateway. On `SW-LANZI`:

```
SW-LANZI#show ip interface brief | include Vlan
Vlan10                 10.20.10.1      YES manual up                    up
Vlan20                 10.20.20.1      YES manual up                    up
Vlan30                 10.20.30.1      YES manual up                    down
```

`Vlan30` is `up/down`: it is not shut down (otherwise it would say `administratively down`), but there is no active port in its VLAN. With `show vlan brief` you find out why: over the weekend, a colleague tidied up the cables and put the designers' ports in VLAN 10. Fix: `switchport access vlan 30` on the right ports; as soon as one of them comes up, the SVI goes back to `up/up`. The same `up/down` line appears if all the PCs in the VLAN are turned off. If instead VLAN 30 **does not exist** on the switch (`vlan 30` is missing), the SVI stays down just the same, but the two columns are not enough to tell you so: you may still read `up/down` or, on other switches, `down/down`. That is why the decisive check is `show vlan brief`: it tells you whether the VLAN is there and which ports it has.

> **Under the hood · Why `up/down`, exactly.** For an SVI, the Status column tells you first of all whether the interface is turned on; the Protocol column tells you whether there is a working VLAN behind it, with at least one active port. This way the SVI does not “pretend” to work: if the VLAN is empty, its network disappears from the routing table, and the switch does not attract traffic it could not deliver.

<a id="q-l36-03"></a>
**Stop and try · Q-L36-03** · *find the mistake*

On `SW1-OFFICE`, the port toward the router is configured as shown below. All the VLANs work except VLAN 99: the switches cannot be reached for management from any other VLAN. Which line is wrong?

```
interface FastEthernet0/24
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,999
 switchport mode trunk
```

- **A.** `switchport trunk native vlan 999`: the native VLAN must be 1.
- **B.** `switchport trunk allowed vlan …`: VLAN 99 is missing.
- **C.** `switchport mode trunk`: toward a router you need `switchport mode access`.
- **D.** None: the problem is on the router.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The native VLAN can be any VLAN, as long as it is the same at both ends; 999 is the plan's choice.
- **B.** Correct: VLAN 99 is not in the list, so the management frames do not reach subinterface `.99`. Fix: `switchport trunk allowed vlan add 99`.
- **C.** A trunk is exactly what router-on-a-stick requires.
- **D.** Before you even look at the router, the list of allowed VLANs already shows the cause.

</details>

---

<a id="l36_8"></a>
## 36.8 Lab: the VLANs talk to each other

<a id="a-l36-01"></a>
**Activity · A-L36-01** · router-on-a-stick on the test bench

Open `L35_primo_router.pkt` and save it right away as `L36_inter_vlan.pkt`. Five VLANs are enough for the lab: 10, 20, 30, 99, and the native VLAN 999.

1. **Two new devices.** Add two PCs: `PC-STOREROOM` on Fa0/11 of `SW1-OFFICE` (`192.168.10.201`, `255.255.255.240`, gateway `192.168.10.193`) and `PC-GARAGE` on Fa0/13 (`192.168.10.210`, `255.255.255.240`, gateway `192.168.10.209`).
2. **The switch.** Create VLANs `20` (STOREROOM), `30` (GARAGE), `99` (MGMT), and `999` (NATIVE). Make Fa0/11 an access port in VLAN 20 and Fa0/13 an access port in VLAN 30. Turn Fa0/24 into a trunk as in 36.3, but with `switchport trunk allowed vlan 10,20,30,99,999`. Give the switch its management address: `interface Vlan99`, `ip address 192.168.10.226 255.255.255.240`, `no shutdown`; in global configuration, `ip default-gateway 192.168.10.225`.
3. **The router.** Remove the addresses from the physical port G0/0/1 and create subinterfaces `.10`, `.20`, `.30`, `.99`, and `.999` with the values from T-L36-01 (IPv6 on `.10` and `.20` is optional).
4. **Check on the router:** `show ip interface brief` and `show ip route`. **On the switch:** `show interfaces trunk` and `show vlan brief`.
5. **Test:** from the server, `ping 192.168.10.201`, `ping 192.168.10.210`, `ping 192.168.10.226`; then `tracert 192.168.10.201`.
6. **Save** the configuration on the router and the switch, and save the file.

<details>
<summary>What to expect</summary>

4. On the router, five subinterfaces `up/up` (`.999` without an address) and, in the table, the connected routes `.160/27`, `.192/28`, `.208/28`, and `.224/28` with their `L` routes, plus the transit link `.244/30` from L35. On the switch, Fa0/24 is `trunking` with native VLAN 999, and VLANs 10, 20, 30, 99, and 999 appear in all three lists.
5. The pings succeed (after the change to trunk, wait for the indicator on Fa0/24 to turn green again: it can take half a minute, L30). The first ones may be lost: the server needs an ARP exchange for the gateway, and the router needs one for the destination (L20). The ping to `.226` shows that the switch's management address can also be reached from another VLAN, thanks to its `ip default-gateway`. The `tracert` shows `192.168.10.161` and then `192.168.10.201`.

If a ping fails, follow the method in 36.7: VLAN of the access port (`show vlan brief`), VLANs allowed on the trunk, `encapsulation dot1Q` of the subinterface, gateway of the PC.

</details>

<a id="a-l36-02"></a>
**Activity · A-L36-02** · variation without instructions: the L3 switch at Lanzi Printers

In a new file, build the network from 36.5 with a **3560-24PS** switch, three PCs (one per VLAN, with gateway `.1` of their own network), and an ISR4331 router connected to the routed port Gi0/1 (on the router, all you need is the address `10.20.255.2/30` on an interface that is turned on and a route back to the VLANs: `ip route 10.20.0.0 255.255.0.0 10.20.255.1`, which you will understand in L37). Get ping working between the three PCs and from the OFFICES PC to the router. Then break the network in two ways, one at a time, and write down what you see with `show ip interface brief` and `show ip route`: (1) unplug the cable of the GRAPHICS PC; (2) remove `ip routing`. Put everything back in order and save as `L36_switch_l3.pkt`.

<details>
<summary>What to expect</summary>

With the configuration from ES-L36-02, the three PCs reach each other and the OFFICES PC reaches `10.20.255.2`. Do not look for the `L` lines in the switch's table: the 3560 in Packet Tracer has an old IOS (12.2) that does not show them. The `C` lines are enough.

If the PCs reach each other but the ping to `10.20.255.2` fails, check the route on the Internet router. Without it, the router receives the request but has no line for `10.20.10.0/24`, and its reply is dropped (L34).

1. Cable of the GRAPHICS PC unplugged: `Vlan30` becomes `up/down` and the line `C 10.20.30.0/24` disappears from the table. Once you plug the cable back in (and STP has had its few seconds), everything comes back. On a switch with a recent IOS, as in the output of ES-L36-02, `L 10.20.30.1/32` would disappear too.
2. Without `ip routing`: every PC reaches its own gateway, but not the other PCs. `show ip route` no longer shows a routing table: the switch behaves like a host. Instead of the `C` lines you may find its default gateway, for example `Default gateway is not set`; the text varies between versions and in the simulator.

</details>

<a id="ct-l36-01"></a>
**Your turn · CT-L36-01** · the Monday after the tidy-up

A few weeks after the migration, a colleague “tidies up” the trunk to the router, because the list of VLANs looked too long. On Monday morning, no PC, phone, or tablet can get to the Internet or reach the shop software from another VLAN; yet from the router you can still open SSH sessions to the switches. The switch shows:

```
SW1-OFFICE#show interfaces FastEthernet0/24 trunk

Port        Mode             Encapsulation  Status        Native vlan
Fa0/24      on               802.1q         trunking      999

Port        Vlans allowed on trunk
Fa0/24      99
…
```

Which command did the colleague probably type? Why does management still work? Which command repairs the fault, and how do you verify it?

<details>
<summary>Solution</summary>

The colleague typed `switchport trunk allowed vlan 99`, **without** `add`, thinking it would add VLAN 99 or “tidy up” the list: instead, the list was **replaced** by VLAN 99 alone. Only the management frames get through, which is why the switches can still be reached from the router through subinterface `.99`; all the other VLANs have lost their gateway.

Repair: `switchport trunk allowed vlan 10,20,30,40,50,60,99,999` (the complete list, typed again), or `switchport trunk allowed vlan add 10,20,30,40,50,60,999`. Verify with `show interfaces FastEthernet0/24 trunk`: all eight VLANs must appear in the three lists. Then ping from a PC in each VLAN to its gateway.

The lesson for the bench notebook: before you touch a trunk, run `show interfaces trunk` and keep a copy of the list.

</details>

---

<a id="l36_9"></a>
## 36.9 Explain it in your own words

<a id="e-l36-01"></a>
**Explain it in your own words · E-L36-01** · *open answer*

Answer Giorgio in 5–7 lines: will the label printer still receive its data from the shop software after the migration? Explain how, without jargon, and why the router does not “cancel” the separation between the VLANs.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says **yes**, thanks to the router;
- explains that the storeroom and the office are different networks and that the router acts as a “door” between them;
- explains in simple terms the single cable that carries all the VLANs, with a label for each one;
- explains that the separation remains: broadcasts do not get through, and the traffic between networks passes through a single point where rules can be added in the future (the ACLs in L55).

**Example:** “Yes. The storeroom and the office are now two separate networks, like two apartments. The router is the hallway between them: it has a door to each apartment, and anyone who needs to go from one to the other passes through it. All the router's ‘doors’ share the same cable, and every message carries a label with the number of its network, so nothing gets mixed up. The networks stay separate: the private chatter in each apartment does not get out, and everything that goes from one network to another passes through a single point, where one day we will also be able to decide who gets through.”

</details>

---

<a id="l36_r2"></a>
## Summary

- Every VLAN is an IP network: between VLANs you need a Layer 3 device with an address in each one. There are three ways: one router port per VLAN, **router-on-a-stick**, **L3 switch**.
- **Router-on-a-stick:** a trunk between switch and router; on the router, one **subinterface** per VLAN (`interface G0/0/1.10`), with `encapsulation dot1Q <VLAN>` **before** `ip address`. The number after the dot is only a name. The physical port stays on and has no address.
- **Native VLAN:** `encapsulation dot1Q <VLAN> native` (or the address on the physical port). At the garage, native VLAN 999 has no hosts.
- On the switch: `switchport mode trunk`, the same native VLAN as the router, `switchport trunk allowed vlan` with all the VLANs in use; to change the list, `add` and `remove`.
- Traffic between VLANs crosses the trunk **twice**; normally the subinterfaces use the MAC address of the physical port.
- **L3 switch:** `ip routing` (off by default on many models), one **SVI** per VLAN (`interface Vlan10`) as the gateway, a **routed port** with `no switchport`. An SVI is `up/up` only if the VLAN exists, has at least one active, forwarding port, and the SVI is not shut down.
- Checks: `show ip interface brief`, `show ip route`, `show interfaces trunk`, `show vlan brief`, `show running-config interface …`.
- Common mistakes: VLAN not allowed on the trunk, `encapsulation dot1Q` with the wrong VLAN, SVI down because the VLAN has no active ports or does not exist (check with `show vlan brief`), `ip routing` forgotten.

---

<a id="l36_v"></a>
## 36.10 Lesson quiz

Twelve questions; the last four review L28, L34, L35, and L27. Write down how sure you are, then check your answers in section 36.11.

<a id="v-l36-01"></a>
### V-L36-01 · single choice

Which command, inside `interface GigabitEthernet0/0/1.20`, ties the subinterface to VLAN 20?

- **A.** `switchport access vlan 20`
- **B.** `vlan 20`
- **C.** `encapsulation dot1Q 20`
- **D.** `switchport trunk allowed vlan 20`

<a id="v-l36-02"></a>
### V-L36-02 · find the mistake

A colleague types these commands, in this order, and gets an error message at the second one. Why, and how do you correct it?

```
R1-GARAGE(config)#interface GigabitEthernet0/0/1.30
R1-GARAGE(config-subif)#ip address 192.168.10.209 255.255.255.240
R1-GARAGE(config-subif)#encapsulation dot1Q 30
```

<a id="v-l36-03"></a>
### V-L36-03 · scenario

A packet goes from the workshop PC (`192.168.10.210`, VLAN 30) to the shop server (`192.168.10.170`, VLAN 10), using router-on-a-stick. By how much does the TTL decrease? Which tag does the packet have when it goes up to the router, and which when it comes back down?

<a id="v-l36-04"></a>
### V-L36-04 · true or false, with reasons

“For subinterface `GigabitEthernet0/0/1.50` to serve VLAN 50, its number must be 50.”

<a id="v-l36-05"></a>
### V-L36-05 · multiple choice (more than one correct answer)

Which conditions are needed for `interface Vlan20` on an L3 switch to be `up/up`? Select all the correct answers.

- **A.** VLAN 20 exists on the switch.
- **B.** At least one port in VLAN 20 (or a trunk that allows it) is active and forwarding.
- **C.** The SVI is not shut down with `shutdown`.
- **D.** The `ip routing` command is active.
- **E.** The switch has a routed port.

<a id="v-l36-06"></a>
### V-L36-06 · read an output

On an L3 switch you see this line. What does it mean, and what are two possible causes?

```
Vlan40                 10.20.40.1      YES manual up                    down
```

<a id="v-l36-07"></a>
### V-L36-07 · matching

Match each command to its role in inter-VLAN routing.

| Command | Role |
| --- | --- |
| 1. `encapsulation dot1Q 99 native` | a. turns on IPv4 routing on an L3 switch |
| 2. `no switchport` | b. turns a switch port into an L3 interface |
| 3. `ip routing` | c. associates a subinterface with the native VLAN |
| 4. `interface Vlan10` | d. creates the gateway of VLAN 10 on an L3 switch |

<a id="v-l36-08"></a>
### V-L36-08 · single choice

On an L3 switch, every PC can ping its own gateway, but no PC can reach the PCs in the other VLANs. The SVIs are all `up/up`. What is the most likely cause?

- **A.** `ip routing` is missing.
- **B.** `no switchport` is missing on the PC ports.
- **C.** The VLANs are not allowed on the trunks.
- **D.** `encapsulation dot1Q` is missing on the SVIs.

<a id="v-l36-09"></a>
### V-L36-09 · review L28 · single choice

On the trunk between `SW1-OFFICE` and `R1-GARAGE`, the native VLAN is 999. How do the frames of VLAN 999 travel?

- **A.** Without a tag.
- **B.** With tag 999.
- **C.** With tag 1, the default VLAN.
- **D.** They do not travel: the native VLAN never crosses trunks.

<a id="v-l36-10"></a>
### V-L36-10 · review L34 · read an output

In the table of `R1-GARAGE` in 36.4, which line does a packet for the camera `192.168.11.70` use, and which interface does it leave from?

<a id="v-l36-11"></a>
### V-L36-11 · review L35 · single choice

On the router-on-a-stick, someone types `shutdown` on the **physical** port G0/0/1. What happens?

- **A.** Nothing: the subinterfaces have an independent state.
- **B.** The subinterfaces stay `up` but lose their addresses.
- **C.** Only the subinterface of the native VLAN goes down.
- **D.** All the subinterfaces go down, and their connected routes disappear from the table.

<a id="v-l36-12"></a>
### V-L36-12 · review L27 · single choice

The shop server (VLAN 10) sends an ARP request as a broadcast. Who receives it?

- **A.** All the devices connected to `SW1-OFFICE`, in any VLAN.
- **B.** The devices in VLAN 10, and the router also forwards it to the other VLANs.
- **C.** The devices in VLAN 10 and subinterface `.10` of the router.
- **D.** Only the router.

---

<a id="l36_s"></a>
## 36.11 Explained solutions

<a id="s-v-l36-01"></a>
### Solution V-L36-01

**Correct answer: C.**

- **A.** It is a command for switch ports, not for router interfaces.
- **B.** `vlan 20` creates the VLAN on the switch, in global configuration.
- **C.** Correct.
- **D.** It is a command for the trunk on the switch.

Reread [36.3](#l36_3).

<a id="s-v-l36-02"></a>
### Solution V-L36-02

On a subinterface, IOS does not accept an IP address until it knows which VLAN the subinterface belongs to: the second command is rejected. You correct it by reversing the order: first `encapsulation dot1Q 30`, then `ip address 192.168.10.209 255.255.255.240`. After the error, the address has **not** been applied: you must type it again. Reread [36.3](#l36_3).

<a id="s-v-l36-03"></a>
### Solution V-L36-03

The TTL decreases by **1**: there is only one router. The packet goes up with tag **30** (it enters `.30`) and comes back down with tag **10** (it leaves from `.10`). It crosses the trunk twice, but it goes through just one router. Reread [36.4](#l36_4).

<a id="s-v-l36-04"></a>
### Solution V-L36-04

**False.** The number after the dot is only a name. What ties the subinterface to VLAN 50 is `encapsulation dot1Q 50`. Using the same number is an excellent habit, because it avoids confusion. Reread [36.3](#l36_3).

<a id="s-v-l36-05"></a>
### Solution V-L36-05

**Correct answers: A, B, C.**

- **A.** Correct.
- **B.** Correct.
- **C.** Correct.
- **D.** `ip routing` decides whether the switch routes between the SVIs, not whether they are `up`.
- **E.** The routed port is a separate L3 interface: it has nothing to do with the state of the SVI.

Reread [36.5](#l36_5).

<a id="s-v-l36-06"></a>
### Solution V-L36-06

The SVI of VLAN 40 is turned on (it is not `administratively down`), but the protocol is down: behind it there is no VLAN with at least one **active port** that is forwarding. Possible causes: no access port is in VLAN 40; its ports are all down (devices turned off, cables unplugged); the VLAN arrives only over a trunk, and the trunk is down or does not allow it. A VLAN 40 that was never created, or was deleted from the switch, also keeps the SVI down: you find out with `show vlan brief`. As long as it stays this way, the network `10.20.40.0/24` does not appear in the table. Reread [36.7](#l36_7).

<a id="s-v-l36-07"></a>
### Solution V-L36-07

**1–c, 2–b, 3–a, 4–d.** Reread [36.3](#l36_3) and [36.5](#l36_5).

<a id="s-v-l36-08"></a>
### Solution V-L36-08

**Correct answer: A.**

- **A.** Correct: the ping to the gateway works because the SVI is in the PC's VLAN, but without `ip routing` the switch does not pass packets from one SVI to another.
- **B.** The PC ports must remain access ports: `no switchport` would take them out of the VLAN.
- **C.** If the VLANs were not getting through, the SVIs would be down or the PCs could not reach their gateway.
- **D.** `encapsulation dot1Q` is a command for router subinterfaces, not for SVIs.

Reread [36.5](#l36_5).

<a id="s-v-l36-09"></a>
### Solution V-L36-09

**Correct answer: A.**

- **A.** Correct: the native VLAN travels without a tag; that is why the router must be told, with `native`, which subinterface the untagged frames belong to.
- **B.** It is the very VLAN that does not get a tag.
- **C.** VLAN 1 is the **default** native VLAN, but here it has been changed to 999. And the native VLAN does not carry a tag anyway.
- **D.** The native VLAN does cross the trunk, without a tag.

Reread [28.4 in L28](L28_trunk.md#l28_4).

<a id="s-v-l36-10"></a>
### Solution V-L36-10

`192.168.11.70` is on `192.168.11.64/27` (from .64 to .95). The winner is `C 192.168.11.64/27 is directly connected, GigabitEthernet0/0/1.60`: direct delivery from subinterface `.60`, that is, with tag 60 on the trunk. Reread [34.4 in L34](L34_router_decide.md#l34_4).

<a id="s-v-l36-11"></a>
### Solution V-L36-11

**Correct answer: D.**

- **A.** The subinterfaces depend on the physical port: if the “pipe” is closed, none of them can carry traffic.
- **B.** The addresses stay configured; it is the state that goes down.
- **C.** They all go down, not just the native one.
- **D.** Correct: they are all down, and the connected routes of all the VLANs disappear with them (L35). All the hosts lose their gateway.

Reread [35.5 in L35](L35_primo_router.md#l35_5).

<a id="s-v-l36-12"></a>
### Solution V-L36-12

**Correct answer: C.**

- **A.** The broadcast stays in its own VLAN: that is the purpose of VLANs.
- **B.** The router does not forward broadcasts: each of its interfaces is a boundary (L35).
- **C.** Correct: all the devices in VLAN 10 receive it, and so does the router, across the trunk (with tag 10, on `.10`).
- **D.** The broadcast goes to the whole VLAN, not just to the router.

Reread [27.2 in L27](L27_vlan.md#l27_2).

---

<a id="l36_k"></a>
## 36.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L36-01 | What is router-on-a-stick? | A router connected to the switch by a single trunk, with one subinterface per VLAN |
| K-L36-02 | What ties a subinterface to its VLAN? | `encapsulation dot1Q <VLAN>` (not the number after the dot) |
| K-L36-03 | In what order do you configure a subinterface? | First `encapsulation dot1Q`, then `ip address` |
| K-L36-04 | How do you specify the native VLAN on the router? | `encapsulation dot1Q <VLAN> native` (or the address on the physical port) |
| K-L36-05 | How many times does traffic between VLANs cross the trunk? | Twice: it goes up with one tag and comes down with the other |
| K-L36-06 | What is an SVI? | A logical interface for a VLAN on a switch (`interface Vlan10`) |
| K-L36-07 | Command to make an L3 switch route? | `ip routing` (IPv6: `ipv6 unicast-routing`) |
| K-L36-08 | Command for a routed port? | `no switchport` |
| K-L36-09 | Conditions for an SVI to be up/up? | The VLAN exists, at least one port is active and forwarding, the SVI is not shut down |
| K-L36-10 | How do you add a VLAN to a trunk without removing the others? | `switchport trunk allowed vlan add <VLAN>` |

---

<a id="l36_f"></a>
## Lesson sources

- IEEE Std 802.1Q-2022, *Bridges and Bridged Networks* (tags and native VLAN).
- Cisco, *LAN and WAN Configuration Guide, Cisco IOS XE 17.x* (subinterfaces, `encapsulation dot1Q … native`).
- Cisco, *Catalyst 3560 Switch Software Configuration Guide, Release 15.0(1)SE*, and the Catalyst 9300 guides, IOS XE 17.12.x, sections on SVIs, *autostate*, routed ports, and `ip routing` (off by default on the 9300).
- Cisco, technical document *Configure Inter-VLAN Routing with Catalyst Switches* (document 41260, January 23, 2024).
- Cisco Press, W. Odom, *IP Routing in the LAN* (sample chapter from *CCNA 200-301 Official Cert Guide, Volume 1*), February 13, 2020 (address of the native VLAN on the physical port; SVI `up/down` when the VLAN is deleted): <https://www.ciscopress.com/articles/article.asp?p=2990405&seqNum=2>, <https://www.ciscopress.com/articles/article.asp?p=2990405&seqNum=3>.
- Cisco Networking Academy, Packet Tracer: models ISR4331, 2960, and 3560-24PS.
- Cisco, official exam topics for 200-301 v2.0, objectives 2.1.a and 2.1.d.

Lanzi Printers is an invented case; the `10.20.x.x` addresses are private. The IOS error messages quoted here and some columns of `show ip interface brief` (Method) can vary slightly between versions and in Packet Tracer.

---

[← Lesson 35 · First router and Layer 3 links](L35_primo_router.md) · [Contents](../README.md#contents) · [Lesson 37 · IPv4 static routes →](L37_statiche_ipv4.md)
