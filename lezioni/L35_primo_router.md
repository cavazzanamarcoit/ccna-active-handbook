<a id="l35"></a>
# Lesson 35 · First router and Layer 3 links

*Part V · Finding the way*

| | |
| --- | --- |
| **Time** | About an hour and three quarters, lab included. The natural place for a break is after section 35.4. |
| **You need** | Packet Tracer and your notebook. |
| **Before this lesson** | [L24 First meeting with Cisco IOS](L24_ios.md#l24_4) (modes, `configure terminal`, saving the configuration), [L26 Interfaces: status, speed, duplex, and errors](L26_interfacce.md#l26_3) (interface status), [L34 How a router decides](L34_router_decide.md) (`C` and `L` routes). Also useful: [L19](L19_ipv6_prefissi.md) (link-local and SLAAC) and [L09](L09_rame.md) (straight-through and crossover cables). |
| **CCNA v2.0 exam** | 2.1.a: configure and verify physical Layer 3 interfaces (IPv4 and IPv6 addresses, status, description). This is the practical foundation for all of Part V. |

**By the end of this lesson, you will be able to:**

1. recognize the interfaces of a Cisco router and their names, and remember that they start out **shut down**;
2. configure an interface with `description`, `ip address`, `ipv6 address`, and `no shutdown`, and enable IPv6 routing with `ipv6 unicast-routing`;
3. read `show ip interface brief` and `show ipv6 interface brief`, and use the status columns to work out where the fault is;
4. explain when **connected** and **local** routes appear and when they disappear;
5. connect a router to a switch and give the PCs the router as their gateway.

---

<a id="l35_1"></a>
## 35.1 Today's problem: connecting the LAN to the provider

From today, the technician lets you type the commands on the router too, and sits down next to the test bench with a cup of coffee.

> “The router has three ports. G0/0/0 will go to the provider's box: that's the way to the Internet. G0/0/1 goes to the office switch: that's the way to the LAN. We're keeping G0/0/2 for the second site, the body shop Marta is thinking about. Today we turn on the first two. Handling all the VLANs together can wait until next time: today we connect the router only to the office.”

The technician has already spoken to the provider about the box. On migration day (L37), the box will get the address `192.168.10.246` on a small **transit link**, the network `192.168.10.244/30` from the free block in the L17 plan, and the router will have `.245`. Until then, on the bench, the technician's laptop takes the place of the box. It is configured with `192.168.10.246/30`.

> “Remember: don't connect the bench to the old network. The box there has `192.168.10.1/24`, which covers all the addresses we're using here: it would make a mess.”

The real shop server also stays where it is, on the old network. On the bench, a test computer plays its part. It is connected to Fa0/5 on `SW1-OFFICE` and has the address that the server will have after the migration: `192.168.10.170`. In this lesson and the next, “the server” means this computer.

You run the cable between G0/0/1 on the router and port Fa0/24 on `SW1-OFFICE`, which the two of you have just taken out of the L29 parking VLAN and turned back on (the commands are in 35.7). You configure the address on the router and look at the port's light. It stays off.

<a id="l35_p"></a>
### Take a guess

<a id="p-l35-01"></a>
**Take a guess · P-L35-01** · *prediction*

On a new router, you have just typed the IP address of interface G0/0/1, and the cable to the switch is connected. What does `show ip interface brief` say for G0/0/1?

- **A.** `up` and `up`: the address and the cable are there, so it works.
- **B.** `administratively down` and `down`: the interface is shut down.
- **C.** `up` and `down`: the cable is there, but the routing protocol is missing.
- **D.** `down` and `down`: the switch refuses the router until you configure a trunk.

<a id="p-l35-02"></a>
**Take a guess · P-L35-02** · *prediction*

When G0/0/1 is working, with `192.168.10.161/27`, which lines appear in the routing table without you typing anything else?

- **A.** Only `C 192.168.10.160/27`.
- **B.** None: routes appear only with a routing protocol or a static route.
- **C.** `C 192.168.10.0/24`, because the garage's network is a `/24`.
- **D.** `C 192.168.10.160/27` and `L 192.168.10.161/32`.

The answers will come in sections 35.2 and 35.5.

<a id="l35_r"></a>
### What you need to know already

<a id="r-l35-01"></a>
**Quick check · R-L35-01**

From which IOS mode do you enter interface configuration mode, and which command takes you to that mode from privileged EXEC mode?

<details>
<summary>Feedback</summary>

From **global configuration**, `(config)#`, with `interface <name>`; you get to global configuration from `#` with **`configure terminal`**. Reread [24.4 in L24](L24_ios.md#l24_4).

</details>

<a id="r-l35-02"></a>
**Quick check · R-L35-02**

Which mask in decimal notation corresponds to `/27`, and which to `/30`?

<details>
<summary>Feedback</summary>

`/27` = **255.255.255.224**; `/30` = **255.255.255.252**. Reread [15.3 in L15](L15_subnetting_1.md#l15_3).

</details>

<a id="r-l35-03"></a>
**Quick check · R-L35-03**

Which prefix does an IPv6 link-local address start with, and what do PCs that use SLAAC need the router's link-local address for?

<details>
<summary>Feedback</summary>

It starts with **`fe80::`** (`fe80::/10`). The PCs use it as their **gateway**: it is the address that the router's advertisement comes from. Reread [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

</details>

---

<a id="l35_2"></a>
## 35.2 The router's interfaces

The ports of a router are called **interfaces**, like those of a switch, and their names follow the same pattern: type and position. On the lab router, an **ISR4331** in Packet Tracer, the three built-in Gigabit ports are:

- `GigabitEthernet0/0/0`, `GigabitEthernet0/0/1`, `GigabitEthernet0/0/2`, abbreviated `G0/0/0`, `G0/0/1`, `G0/0/2` (or `Gi0/0/0`…).

The three numbers are **slot / subslot / port**: slot 0 (the router itself), subslot 0 (the built-in ports), port 0, 1, or 2. Add-on modules would have other numbers (for example `0/1/0`).

The ports are not all the same. Across its three ports, the ISR4331 has two copper RJ-45 jacks and two **SFP** slots (L10), so one port offers both kinds of connection. In the labs we use G0/0/0 and G0/0/1 with copper cables, and we treat G0/0/2 as an SFP slot, empty until you put a module in it. On a real device, look at the labels next to the ports. Today you use only the first two; you will need the module in A-L35-02.

> **In the real world · The router in the story and the one in the lab.** The garage's router is an ISR 1000 Series; the one in the lab is an ISR4331, because it is the model that Packet Tracer simulates best. Both run IOS XE and use the same commands. The port names, however, change from model to model: on many ISR 1000 routers the main network ports are `Gi0/0/0` and `Gi0/0/1`, and the others are built-in **switch ports** (`Gi0/1/0`…). To keep things simple, this book uses the ISR4331 names in the story too.

What makes a router interface different from a switch port?

<a id="t-l35-01"></a>
**Table 35.1 · T-L35-01** · switch port and router interface

| | Switch port (L2) | Router interface (L3) |
| --- | --- | --- |
| What it looks at | MAC addresses (L12) | IP addresses (L34) |
| Does it have an IP address? | no (the management SVI has it, L25) | **yes**, one per interface: each interface is on a different network |
| Does it belong to a VLAN? | yes | no: it is a boundary between networks |
| Does it forward broadcasts? | yes, within its VLAN | **no**: the broadcast stops at the router (L12) |
| Initial state | on (`no shutdown`) | **off** (`shutdown`) |

The last row solves the mystery of the light that stays off.

Here is the answer to **P-L35-01**: it is **B**. On Cisco routers, interfaces start out **administratively down**, that is, shut down in the configuration: until you type `no shutdown`, the interface transmits nothing, even with the cable connected and the address configured. It is a cautious choice: a router connects different networks, and an interface turned on by mistake could join things that were meant to stay separate. The address and the cable are not enough (**A**). No routing protocol is needed for the interface to come up (**C**): connected networks work without one. And the switch does not refuse the router (**D**): an access port is perfectly fine for a single VLAN; you will need the trunk in L36.

<a id="q-l35-01"></a>
**Stop and try · Q-L35-01** · *single choice*

Which difference between a switch and a router explains why the router “separates” broadcast domains?

- **A.** The router has more ports than the switch.
- **B.** The router's interfaces start out shut down.
- **C.** The router uses crossover cables.
- **D.** Each router interface is on a different IP network, and the router does not forward broadcasts.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** In fact it usually has far fewer: the number of ports has nothing to do with it.
- **B.** This is true, but it is about the initial state, not about what the interface does once it is on.
- **C.** The type of cable concerns the physical layer (L09), not broadcasts.
- **D.** Correct: each interface is a boundary between networks, and the broadcast stays on its own side.

</details>

---

<a id="l35_3"></a>
## 35.3 Giving an interface an address

You configure an L3 interface with four commands, in interface configuration mode.

| Command | What it does |
| --- | --- |
| `description <text>` | a label for humans: where the cable goes. It does not change how the interface works |
| `ip address <address> <mask>` | the router's IPv4 address on this network. You write the mask **in decimal**, not as `/27` |
| `ipv6 address <address>/<prefix>` | an IPv6 address; here you write the prefix **with the slash** |
| `no shutdown` | turns the interface on |

<a id="es-l35-01"></a>
**Worked example · ES-L35-01** · the two interfaces of `R1-GARAGE`

The plan: G0/0/0 to the provider's box, `192.168.10.245/30`; G0/0/1 to the office, `192.168.10.161/27`, which is the **first host** of the office network and will be the **gateway** for its PCs (L17). You will add the IPv6 part in 35.6.

```
R1-GARAGE>enable
R1-GARAGE#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
R1-GARAGE(config)#interface GigabitEthernet0/0/0
R1-GARAGE(config-if)#description Transit to the provider box 192.168.10.246
R1-GARAGE(config-if)#ip address 192.168.10.245 255.255.255.252
R1-GARAGE(config-if)#no shutdown
R1-GARAGE(config-if)#exit
R1-GARAGE(config)#interface GigabitEthernet0/0/1
R1-GARAGE(config-if)#description To SW1-OFFICE Fa0/24
R1-GARAGE(config-if)#ip address 192.168.10.161 255.255.255.224
R1-GARAGE(config-if)#no shutdown
R1-GARAGE(config-if)#end
R1-GARAGE#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

After each `no shutdown`, if there is a powered-on device at the other end of the cable, IOS prints two messages:

```
%LINK-3-UPDOWN: Interface GigabitEthernet0/0/1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/1, changed state to up
```

The first says that the **physical link** has come up; the second says that the **line protocol** (Layer 2) has come up too. On a real router, the date and time appear in front of these lines; in Packet Tracer the first message may be `%LINK-5-CHANGED`. The meaning is the same.

**The reasoning in brief:** enter the interface → label → address with decimal mask → turn it on → save.

<a id="f-l35-01"></a>
**Figure 35.1**

![The router R1-GARAGE has interface G0/0/0 connected to a laptop that simulates the provider's box, on network 192.168.10.244/30, and interface G0/0/1 connected to port Fa0/24 of the switch SW1-OFFICE, on the office network 192.168.10.160/27. The test computer that acts as the shop server, 192.168.10.170, is connected to the switch.](../figure/L35/F-L35-01.svg)

`R1-GARAGE` on the bench: G0/0/0 to the laptop that takes the place of the provider's box, G0/0/1 to `SW1-OFFICE`, which carries the office's VLAN 10.

> **Common mistake · The network address instead of a host address.** `ip address 192.168.10.160 255.255.255.224` is not accepted: `.160` is the **network** address of the `/27`, not a host address. IOS rejects the command with a message such as `Bad mask /27 for address 192.168.10.160`. The same happens with the broadcast address, `.191`. The message talks about a “bad mask” because, to IOS, it is the combination of address and mask that does not work.

> **Common mistake · Two interfaces on the same network.** If G0/0/1 already has `192.168.10.161/27` and you try to give G0/0/2 an address from the same network, for example `192.168.10.170 255.255.255.224`, IOS replies `% 192.168.10.160 overlaps with GigabitEthernet0/0/1`. Depending on the version, and on whether the interface is on or off, it either rejects the address at once or rejects the `no shutdown` (`incorrect IP address assignment`). Either way, the interface will not work. A router connects **different** networks: each interface must be on a network of its own, with no overlaps.

An interface has **one** primary IPv4 address: if you type a second `ip address`, it **replaces** the first. (The keyword `secondary` exists for adding others, but you do not need it.)

<a id="q-l35-02"></a>
**Stop and try · Q-L35-02** · *single choice*

Which command gives G0/0/1 the first host address of the network `192.168.10.192/28`?

- **A.** `ip address 192.168.10.193/28`
- **B.** `ip address 192.168.10.193 255.255.255.240`
- **C.** `ip address 192.168.10.192 255.255.255.240`
- **D.** `ipv4 address 192.168.10.193 255.255.255.240`

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** In IOS, an IPv4 address needs the mask **in decimal**: the slash is for IPv6.
- **B.** Correct: `.193` is the first host of the block .192–.207, and `/28` = 255.255.255.240.
- **C.** `.192` is the network address: IOS rejects it.
- **D.** The command is called `ip address`, not `ipv4 address`.

</details>

---

<a id="l35_4"></a>
## 35.4 Checking: `show ip interface brief`

The command you will use most often on a router is also the quickest to read:

```
R1-GARAGE#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.168.10.245  YES manual up                    up
GigabitEthernet0/0/1   192.168.10.161  YES manual up                    up
GigabitEthernet0/0/2   unassigned      YES unset  administratively down down
…
```

There is one line per interface. On a real router you will also see other lines, for example the management port `GigabitEthernet0`; Packet Tracer may show different ones. For now, the three `GigabitEthernet0/0/x` lines are the ones that matter.

- **IP-Address:** the IPv4 address, or `unassigned` if there is none. **The mask is not shown**: to see it you need `show ip interface` or `show running-config`.
- **OK?** and **Method:** whether the address is valid and where it comes from: `manual` if you typed it, `NVRAM` if it was read from the saved configuration at startup, `DHCP` if the interface asked a server for it, `unset` if it has never been set.
- **Status:** the state of **Layer 1**, the physical link.
- **Protocol:** the state of **Layer 2**, the line protocol.

Read together, the Status and Protocol columns tell you where to look. You have already seen them on switches (L26): on a router they work the same way.

<a id="t-l35-02"></a>
**Table 35.2 · T-L35-02** · the four status combinations

| Status | Protocol | What it means | What to check |
| --- | --- | --- | --- |
| `up` | `up` | it works up to Layer 2 | if something is wrong, look at the addresses (Layer 3) |
| `administratively down` | `down` | turned off with `shutdown` (or never turned on) | `no shutdown` |
| `down` | `down` | no signal on the cable | cable unplugged or broken, device at the other end powered off or with its port shut down |
| `up` | `down` | there is a signal, but the two ends do not agree at Layer 2 | rare on Ethernet; on serial links, different encapsulation at the two ends |

To see one interface in detail, use `show interfaces`:

```
R1-GARAGE#show interfaces GigabitEthernet0/0/1
GigabitEthernet0/0/1 is up, line protocol is up
  Hardware is ISR4331-3x1GE, address is 0050.0f3a.6c02 (bia 0050.0f3a.6c02)
  Description: To SW1-OFFICE Fa0/24
  Internet address is 192.168.10.161/27
  …
  Full Duplex, 100Mbps, link type is auto, media type is RJ45
  …
```

Here you find the status in words, the interface's **MAC** address (the one the office PCs will learn with ARP when they look for the gateway, L20), the description, the address **with its prefix**, and the negotiated speed. The MAC address in the example is made up: yours will be different. And why 100 Mbit/s on a gigabit port? Because in the lab, port Fa0/24 on the 2960 switch is a FastEthernet port: the two ends agree on the highest speed they have **in common** (L26). On the garage's real switch, the ports are gigabit.

To see the configuration of a single interface:

```
R1-GARAGE#show running-config interface GigabitEthernet0/0/1
Building configuration...

Current configuration : … bytes
!
interface GigabitEthernet0/0/1
 description To SW1-OFFICE Fa0/24
 ip address 192.168.10.161 255.255.255.224
 negotiation auto
end
```

The line `negotiation auto` is a default setting on the ISR4331's ports: speed and duplex are negotiated automatically. In Packet Tracer you may see `duplex auto` and `speed auto` instead.

<a id="cg-l35-01"></a>
**Guided case · CG-L35-01** · reading the columns

After the lunch break, `show ip interface brief` on `R1-GARAGE` says:

```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.168.10.245  YES NVRAM  down                  down
GigabitEthernet0/0/1   192.168.10.161  YES NVRAM  up                    up
GigabitEthernet0/0/2   unassigned      YES NVRAM  administratively down down
```

Fill in the blanks.

1. The Method column says `NVRAM`: this means that the router was **________** and read the addresses from the **________**.
2. G0/0/0 is `down/down`: the problem is at Layer **____**. Is the interface turned on? **____** (otherwise it would say **________**).
3. The causes to check are: **________**, **________**.
4. G0/0/2 is not a fault: **________**.

<details>
<summary>Feedback</summary>

1. **Restarted** (or powered back on); from the **startup-config**, the configuration saved with `copy running-config startup-config`.
2. Layer **1**. **Yes**: if it were shut down it would say **`administratively down`**.
3. The **cable** between G0/0/0 and the laptop (unplugged, broken) and the **laptop** at the other end (powered off, network card disabled). Sure enough, the technician had taken the laptop along to lunch.
4. It is the port reserved for the second site, **never configured and shut down** on purpose. (After a restart, Method says `NVRAM` here too: the router read in the startup-config that there is no address.)

</details>

> **Break.** If you need one, stop here. When you come back, answer these: what do `administratively down` and `down/down` mean? How do you write the mask in the `ip address` command?

---

<a id="l35_5"></a>
## 35.5 Connected and local routes

As soon as the two interfaces are `up/up`, look at the table:

```
R1-GARAGE#show ip route
Codes: L - local, C - connected, S - static, …

Gateway of last resort is not set

      192.168.10.0/24 is variably subnetted, 4 subnets, 3 masks
C        192.168.10.160/27 is directly connected, GigabitEthernet0/0/1
L        192.168.10.161/32 is directly connected, GigabitEthernet0/0/1
C        192.168.10.244/30 is directly connected, GigabitEthernet0/0/0
L        192.168.10.245/32 is directly connected, GigabitEthernet0/0/0
```

Here is the answer to **P-L35-02**: it is **D**. For each interface that is up and has an address, IOS adds **two** lines by itself: the **`C`** line, with the **network** (the address with the host bits set to zero: `.161/27` → `.160/27`), and the **`L`** line, with the address **of the router** as a `/32`. **A** is missing the `L` line. **C** uses the garage's `/24`, but the router calculates the network with the mask **of the interface**, `/27`. And connected routes do not need any protocol (**B**): the router knows the networks it is connected to because it is right there.

<a id="f-l35-02"></a>
**Figure 35.2**

![When interface G0/0/1 with address 192.168.10.161/27 is active, the routing table contains the connected network 192.168.10.160/27 and the local address 192.168.10.161/32. If the interface goes down, both lines disappear.](../figure/L35/F-L35-02.svg)

One address on an active interface produces two lines: the connected network (`C`) and the router's address (`L`). If the interface goes down, both disappear.

This has two practical consequences:

- **A connected route exists only if the interface is `up/up`.** If you unplug the cable from G0/0/0, the `.244/30` and `.245/32` lines disappear from the table; when you plug it back in, they return. An interface that has an address but is shut down produces no routes.
- **Between networks connected to the same router, routing works right away.** The shop server (`192.168.10.170`, gateway `.161`) can already reach the laptop on the transit link (`192.168.10.246`, gateway `.245`): both networks are `C` on the same router, and no other configuration is needed. You will try it in the lab.

<a id="q-l35-03"></a>
**Stop and try · Q-L35-03** · *single choice*

You configure G0/0/2 with `192.168.10.241 255.255.255.252`, but you forget `no shutdown`. Which new lines appear in the routing table?

- **A.** `C 192.168.10.240/30` and `L 192.168.10.241/32`.
- **B.** Only `L 192.168.10.241/32`.
- **C.** None.
- **D.** `C 192.168.10.240/30` with the note “administratively down”.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Connected routes exist only when the interface is `up/up`.
- **B.** The `L` line needs an active interface too.
- **C.** Correct: an interface that is shut down produces no routes. After `no shutdown`, with the cable connected to a powered-on device, both will appear.
- **D.** The routing table does not show interfaces that are shut down: you see their status with `show ip interface brief`.

</details>

---

<a id="l35_6"></a>
## 35.6 IPv6 on the router

IPv6 takes two steps: one **global** and one per **interface**.

**1. Turn on IPv6 routing.** By default, a Cisco router **does not forward** IPv6 packets between its interfaces, and it does not send the advertisements (RAs) that PCs need for SLAAC (L19). You turn this on just once, in global configuration:

```
R1-GARAGE(config)#ipv6 unicast-routing
```

**2. The interface addresses.** For the office LAN, the L19 plan says `2001:db8:4f2a:1010::/64`, with the router at `::1`. The technician adds a personal rule: on every LAN, the router's link-local address is `fe80::1`. That way the PCs' gateway is always the same and easy to remember.

```
R1-GARAGE(config)#interface GigabitEthernet0/0/1
R1-GARAGE(config-if)#ipv6 address 2001:db8:4f2a:1010::1/64
R1-GARAGE(config-if)#ipv6 address fe80::1 link-local
R1-GARAGE(config-if)#end
```

If you leave out the second command, the interface creates a link-local address **by itself**, with `fe80::` and the **EUI-64** identifier derived from its MAC address (L19). It works just as well, but it is long, and it changes if you replace the router. You write the link-local address **without** a prefix: it is always a `/64` within `fe80::/10`.

For now, there is no IPv6 on G0/0/0: you will complete the link to the provider's box in L38.

The check:

```
R1-GARAGE#show ipv6 interface brief
GigabitEthernet0/0/0   [up/up]
    unassigned
GigabitEthernet0/0/1   [up/up]
    FE80::1
    2001:DB8:4F2A:1010::1
GigabitEthernet0/0/2   [administratively down/down]
    unassigned
…
```

The square brackets contain Status and Protocol, as in the IPv4 version. Below them are the addresses: first the link-local, then the global ones. IOS shows them in **uppercase**: that is just its way of writing them, and `fe80::1` and `FE80::1` are the same address.

And the IPv6 table:

```
R1-GARAGE#show ipv6 route
IPv6 Routing Table - default - 3 entries
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
       …
C   2001:DB8:4F2A:1010::/64 [0/0]
     via GigabitEthernet0/0/1, directly connected
L   2001:DB8:4F2A:1010::1/128 [0/0]
     via GigabitEthernet0/0/1, receive
L   FF00::/8 [0/0]
     via Null0, receive
```

The ideas are the same as in IPv4 (L34): the `C` line with the `/64` network, the `L` line with the router's address as a `/128`. The `FF00::/8` line is multicast, which the router handles itself: it is always there. The link-local address does not appear: it is never routed off its own link.

> **Common mistake · The router has its IPv6 addresses, but the PCs do not get theirs.** Without `ipv6 unicast-routing`, the interface addresses work (the router answers a ping to its own address), but the router does not send RAs. PCs that use SLAAC are left with only their link-local address and **no IPv6 gateway**, and the router would not forward their packets to other networks anyway. The typical symptom: “IPv6 only works as far as the router”.

<a id="q-l35-04"></a>
**Stop and try · Q-L35-04** · *single choice*

Which sequence gives G0/0/1 the global address `2001:db8:4f2a:1010::1/64` and the link-local address `fe80::1`, with the router forwarding IPv6?

- **A.** `ipv6 unicast-routing` in global configuration; on the interface, `ipv6 address 2001:db8:4f2a:1010::1/64` and `ipv6 address fe80::1 link-local`.
- **B.** On the interface, `ipv6 address 2001:db8:4f2a:1010::1 255.255.255.255.255.255.255.255` and `ipv6 address fe80::1/64`.
- **C.** `ipv6 routing` on the interface; `ipv6 address 2001:db8:4f2a:1010::1/64 link-local`.
- **D.** `ip routing ipv6` in global configuration; `ipv6 address fe80::1/10`.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the global command for routing, then the global address with its prefix and the link-local address with the keyword `link-local`.
- **B.** IPv6 has no decimal mask: you use `/64`. And to set the link-local address, the correct form is `ipv6 address fe80::1 link-local`, without a prefix and with the keyword.
- **C.** `ipv6 unicast-routing` is a global command; and the keyword `link-local` goes with the `fe80::` address, not with the global one.
- **D.** The command does not exist in this form, and the link-local address is written without a prefix.

</details>

---

<a id="l35_7"></a>
## 35.7 Connecting the router and the switch

The link between a router and a switch has three ingredients.

**The cable.** Routers and switches belong to different “families” (L09), so a **straight-through** cable is all you need. Between the router and a PC, on the other hand, you would need a crossover cable, and the same goes for the router and the technician's laptop. But almost all modern ports have **Auto-MDIX** and sort it out themselves. In Packet Tracer, the automatic cable chooses for you.

**The switch port.** For today, the router serves a single network, the office one. So port Fa0/24 is a simple **access port** in VLAN 10 (L27). In L29 you parked it in VLAN 998 and **shut it down**: besides changing the VLAN, you must turn it back on.

```
SW1-OFFICE(config)#interface FastEthernet0/24
SW1-OFFICE(config-if)#description To R1-GARAGE G0/0/1
SW1-OFFICE(config-if)#switchport mode access
SW1-OFFICE(config-if)#switchport access vlan 10
SW1-OFFICE(config-if)#no shutdown
```

If you forget this last command, the router has done its part, but G0/0/1 stays `down/down`: the port that is shut down is the one at the other end.

To the switch, the router is a device like any other: its MAC address appears in the MAC address table on port Fa0/24, in VLAN 10. If you have done L33, `show cdp neighbors` on `SW1-OFFICE` also shows you the name `R1-GARAGE` and its port G0/0/1.

**The devices' gateway.** For the devices in VLAN 10, the router is the **gateway**: the shop server has `192.168.10.170`, mask `255.255.255.224`, gateway `192.168.10.161`. The PCs' gateway is **the address of the router's interface** on their network: a simple rule that holds throughout Part V.

This configuration is **temporary**. With an access port, the router is in only **one** VLAN. The others (storeroom, workshop floor, management…) stay isolated. In the next lesson, port Fa0/24 will become a trunk, and the router will serve all the VLANs over a single cable.

<a id="q-l35-05"></a>
**Stop and try · Q-L35-05** · *single choice*

Imagine connecting the storeroom's label printer to `SW1-OFFICE`, with the address it will have after the migration (`192.168.10.201/28`, VLAN 20). With today's configuration, can it use `R1-GARAGE` as its gateway?

- **A.** Yes: you just need to configure `192.168.10.161` as the gateway.
- **B.** Yes: the switch forwards VLAN 20 traffic to the router's port because it is Fa0/24.
- **C.** No: the router is connected only to VLAN 10, and VLAN 20 has no router interface.
- **D.** No: the label printer would need an IPv6 address.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** `.161` is on another network (`.160/27`): a gateway must be on the host's network (L13). And in any case the label printer, in VLAN 20, could not reach it.
- **B.** An access port carries a single VLAN, whatever its number.
- **C.** Correct: today the router “lives” only in VLAN 10. You will need L36.
- **D.** IPv6 has nothing to do with it: the problem is the VLAN and the network.

</details>

---

<a id="l35_8"></a>
## 35.8 Lab: the first router

<a id="a-l35-01"></a>
**Activity · A-L35-01** · build the test bench

In Packet Tracer, in a new file:

1. **The devices.** From the router category, drag in an **ISR4331** and name it `R1-GARAGE` (click the name under the icon to change it). From the switches, a **2960**: `SW1-OFFICE`. From the end devices, a **Server** (`SERVER-SHOPAPP`) and a **PC** (`BOX-SIM`, which plays the part of the technician's laptop).
2. **The cables**, with the automatic connection: `R1-GARAGE` G0/0/1 ↔ `SW1-OFFICE` Fa0/24; `SW1-OFFICE` Fa0/5 ↔ `SERVER-SHOPAPP`; `R1-GARAGE` G0/0/0 ↔ `BOX-SIM`. If the automatic connection does not choose the right port, use the straight-through cable (*Copper Straight-Through*) to the switch and the crossover cable (*Copper Cross-Over*) between the router and `BOX-SIM`, and choose the ports yourself from the menu that appears. The indicators on the router stay **red**: that is correct, because the interfaces are shut down.
3. **The switch.** In the CLI of `SW1-OFFICE`: `enable`, `configure terminal`, `hostname SW1-OFFICE`, `vlan 10`, `name OFFICE`, `exit`; then make Fa0/5 and Fa0/24 access ports in VLAN 10 as in 35.7.
4. **The router.** In the router's CLI, answer `no` to the question *Would you like to enter the initial configuration dialog?* Then type `enable`, `configure terminal`, `hostname R1-GARAGE`, and configure G0/0/0 and G0/0/1 as in ES-L35-01. Add the IPv6 part from 35.6.
5. **The two end devices.** `SERVER-SHOPAPP`, **Desktop** tab, **IP Configuration**: `192.168.10.170`, `255.255.255.224`, gateway `192.168.10.161`; for IPv6 choose *Static*, `2001:db8:4f2a:1010::10/64`, gateway `fe80::1`. `BOX-SIM`: `192.168.10.246`, `255.255.255.252`, gateway `192.168.10.245`.
6. **The checks** on the router: `show ip interface brief`, `show ipv6 interface brief`, `show ip route`, `show ipv6 route`. Then `ping 192.168.10.170` and `ping 192.168.10.246`.
7. **Routing.** From the server's Command Prompt: `ping 192.168.10.246` and `tracert 192.168.10.246`. Then `ping 2001:db8:4f2a:1010::1`.
8. **Save.** `copy running-config startup-config` on the router and on the switch, then *File* → *Save As*: `L35_primo_router.pkt`. You will need it in L36.

<details>
<summary>What to expect</summary>

2. Red indicators on the router side until you enter `no shutdown`; after that, green (on the switch side it may take a few seconds, L30).
6. The three lines of `show ip interface brief` as in 35.4 (G0/0/0 and G0/0/1 `up/up`, G0/0/2 `administratively down`); the four `C`/`L` lines from 35.5; the two IPv6 interfaces as in 35.6. The pings from the router succeed; the first one may be lost because of ARP (L20): in IOS you see this as `.!!!!`, with a success rate of 80%.
7. The ping from the server to the laptop succeeds: the packet crosses the router, which uses its two connected routes. The `tracert` shows **two** lines: `192.168.10.161` (the router) and then `192.168.10.246`. The IPv6 ping to the router succeeds.

If the ping from the server fails, check the server's gateway (`.161`), the mask (`.224`, not `.0`), the VLAN of Fa0/5 and Fa0/24 (`show vlan brief` on the switch), and `show ip interface brief` on the router.

</details>

<a id="a-l35-02"></a>
**Activity · A-L35-02** · a version without instructions: the body shop port

Work on a copy of the A-L35-01 file, saved as `L35_carrozzeria.pkt` (*carrozzeria* is Italian for body shop): you need the original untouched in L36. Add a second ISR4331, `R-BODYSHOP`, and connect its G0/0/0 to G0/0/2 on `R1-GARAGE`.

Before the cable, there is a physical step. G0/0/2 is an SFP slot. On `R1-GARAGE`, after saving the configuration, open the **Physical** tab, turn the router off with its switch, drag a **GLC-T** module (an SFP with a copper jack) into the G0/0/2 slot, and turn the router back on. If the port does not appear right away, save the file, close it, and reopen it. Then use a copper cable: a crossover between two routers, or the automatic one.

Configure the link according to the plan: `192.168.10.241/30` on R1, `192.168.10.242/30` on the other router; for IPv6, `2001:db8:4f2a:10f0::1/64` and `::2/64`, with link-local `fe80::1` on R1 and `fe80::2` on the other router. Remember `ipv6 unicast-routing` on the new router too. Check with the commands from this lesson and with a ping from each router to the other, in IPv4 and in IPv6. Finally, try a ping from the **server** to `192.168.10.242`, and explain the result.

<details>
<summary>What to expect</summary>

The pings between the two routers succeed in IPv4 and in IPv6 (in IPv6 you can ping the global address `2001:db8:4f2a:10f0::2`). On R1, the lines `C 192.168.10.240/30` and `L 192.168.10.241/32` appear; with `show ip route` on `R-BODYSHOP` you find `C 192.168.10.240/30` and `L 192.168.10.242/32`, and **nothing else**.

The ping from the server to `.242` **fails**. On the way out the packet arrives (R1 has the connected route `.240/30`). But to reply to `192.168.10.170`, `R-BODYSHOP` searches its table: no line contains that address, and there is no default route. It drops the reply (L34). The body shop's router does not know the way back to the office: static routes will teach it that, in L37.

In later labs you will sometimes connect a **PC** to G0/0/2. If the port is there but the link to the PC stays down, put a 2960 switch with its factory configuration in between: the addresses and commands do not change.

Why `fe80::2` and not `fe80::1` on `R-BODYSHOP`? A link-local address must be unique **on the link**: two interfaces with `fe80::1` on the same cable would conflict. On different links, the same `fe80::1` is perfectly fine.

</details>

<a id="ct-l35-01"></a>
**Your turn · CT-L35-01** · the bakery that cannot reach the Internet

Gallo's Bakery has a router with three interfaces. The owner says that “since this morning nobody in production and nobody in the store can get on the Internet”. The router shows:

```
Router#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   203.0.113.6     YES manual up                    up
GigabitEthernet0/0/1   172.16.20.1     YES manual administratively down down
GigabitEthernet0/0/2   172.16.30.1     YES manual down                  down
```

G0/0/0 goes to the provider, with mask `255.255.255.252`; G0/0/1 to the production LAN (`172.16.20.0/24`); G0/0/2 to the store LAN (`172.16.30.0/24`). For each of the two LANs: what is the likely fault, and what do you do? And which `C` lines does the routing table contain right now?

<details>
<summary>Solution</summary>

- **Production (G0/0/1):** `administratively down`. Someone typed `shutdown`. (It is not the result of a restart: in that case the Method column would say `NVRAM`, not `manual`.) Fix: `interface GigabitEthernet0/0/1`, `no shutdown`, and then save.
- **Store (G0/0/2):** `down/down` with the interface turned on: a **physical** problem. Check the cable between the router and the store switch, that the switch is powered on, and that its port is not shut down.
- **Table:** just one `C` line, for the provider's network: with the `/30` mask, `203.0.113.6` is in the block from .4 to .7, so `C 203.0.113.4/30` (with `L 203.0.113.6/32`). The networks `172.16.20.0/24` and `172.16.30.0/24` **are not there**: their interfaces are not `up/up`. Even if you fix one of the two faults, the other LAN stays cut off.

Gallo's Bakery is a fictional case.

</details>

---

<a id="l35_9"></a>
## 35.9 Explain it in your own words

<a id="e-l35-01"></a>
**Explain it in your own words · E-L35-01** · *open answer*

The technician asks you to write, in the test bench notebook, a 5–7 line “recipe” for turning on a router interface and checking that it works, to leave for whoever comes next. Include IPv4 and IPv6, and explain what to look at if something is wrong.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- gives the commands in the right order, with the mode: `interface`, `description`, `ip address` with a decimal mask, `ipv6 address` with a prefix and the link-local address, `no shutdown`;
- mentions `ipv6 unicast-routing`, once per router;
- lists the checks: `show ip interface brief`, `show ipv6 interface brief`, `show ip route` (`C` and `L` lines);
- explains how to read `administratively down` and `down/down`;
- reminds the reader to save.

**Example:** “1. In `configure terminal`: `ipv6 unicast-routing` (just once). 2. `interface G0/0/x`, `description` with where the cable goes. 3. `ip address` with the address and the mask in decimal; `ipv6 address` prefix/64 and `ipv6 address fe80::1 link-local`. 4. `no shutdown`: router interfaces start out shut down. 5. Check: `show ip interface brief` must say `up up`; if it says `administratively down`, `no shutdown` is missing; if it says `down down`, look at the cable and the device at the other end. 6. `show ip route` must show the `C` line for the network and the `L` line for the router. 7. `copy running-config startup-config`.”

</details>

---

<a id="l35_r2"></a>
## Summary

- The interfaces of the ISR4331 are called `GigabitEthernet0/0/0`, `0/0/1`, `0/0/2` (slot/subslot/port). Each router interface is on a **different network** and does not forward broadcasts.
- Router interfaces start out **shut down**: you need `no shutdown`.
- Configuration: `description`, `ip address <address> <decimal mask>`, `ipv6 address <address>/<prefix>`, `ipv6 address fe80::1 link-local`, `no shutdown`. In global configuration, once: `ipv6 unicast-routing`.
- IOS rejects network and broadcast addresses as interface addresses, and it does not let two interfaces work if their networks overlap.
- `show ip interface brief`: address, Method, **Status** (Layer 1), and **Protocol** (Layer 2). `administratively down` = shut down; `down/down` = physical problem. `show ipv6 interface brief`: status in square brackets, link-local and global addresses.
- Each `up/up` interface with an address creates a **`C`** route (the network) and an **`L`** route (the router's address, `/32` or `/128`). If the interface goes down, they disappear.
- Router ↔ switch: straight-through cable; the switch port is an access port in the network's VLAN (for a single VLAN); the PCs' gateway is the address of the router's interface.

---

<a id="l35_v"></a>
## 35.10 Lesson quiz

Twelve questions; the last four review L19, L34, L09, and L15. Note how sure you are of each answer, then check it in section 35.11.

<a id="v-l35-01"></a>
### V-L35-01 · single choice

Which command lets a Cisco router forward IPv6 packets and send RAs?

- **A.** `ipv6 enable`
- **B.** `ipv6 address autoconfig`
- **C.** `ip routing`
- **D.** `ipv6 unicast-routing`

<a id="v-l35-02"></a>
### V-L35-02 · read an output

What does this line tell you, and what do you have to do to make the interface work?

```
GigabitEthernet0/0/2   192.168.10.241  YES manual administratively down down
```

<a id="v-l35-03"></a>
### V-L35-03 · find the mistake

A colleague configures the interface to the workshop floor VLAN (`192.168.10.208/28`, gateway at the first host address):

```
R1-GARAGE(config)#interface GigabitEthernet0/0/2
R1-GARAGE(config-if)#ip address 192.168.10.208 255.255.255.240
R1-GARAGE(config-if)#no shutdown
```

What is wrong, and what is the right command?

<a id="v-l35-04"></a>
### V-L35-04 · single choice

Interface G0/0/0 is `up/up` with `192.168.10.245 255.255.255.252`. Which lines has it produced in the routing table?

- **A.** `C 192.168.10.244/30` and `L 192.168.10.245/32`
- **B.** `C 192.168.10.245/30` and `L 192.168.10.245/32`
- **C.** `C 192.168.10.0/24` and `L 192.168.10.245/32`
- **D.** `C 192.168.10.244/30` and `L 192.168.10.246/32`

<a id="v-l35-05"></a>
### V-L35-05 · true or false, with reasons

“Like the ports of a switch, the interfaces of a Cisco router that has just been powered on for the first time are active and only waiting for an address.”

<a id="v-l35-06"></a>
### V-L35-06 · multiple choice (more than one correct answer)

What is needed for an interface's network to appear as `C` in the IPv4 routing table? Select all the correct answers.

- **A.** An IPv4 address on the interface.
- **B.** The `no shutdown` command.
- **C.** A powered-on device connected at the other end of the cable.
- **D.** A routing protocol such as OSPF.
- **E.** The `ipv6 unicast-routing` command.

<a id="v-l35-07"></a>
### V-L35-07 · matching

Match each `show ip interface brief` status to its most likely cause.

| Status / Protocol | Cause |
| --- | --- |
| 1. `administratively down` / `down` | a. cable unplugged or remote device powered off |
| 2. `down` / `down` | b. it works up to Layer 2 |
| 3. `up` / `up` | c. `no shutdown` is missing |

<a id="v-l35-08"></a>
### V-L35-08 · put in order

Put in order the steps to configure and save the address of G0/0/1, starting from user EXEC mode.

- **A.** `copy running-config startup-config`
- **B.** `interface GigabitEthernet0/0/1`
- **C.** `configure terminal`
- **D.** `enable`
- **E.** `ip address 192.168.10.161 255.255.255.224` and `no shutdown`
- **F.** `end`

<a id="v-l35-09"></a>
### V-L35-09 · review L19 · single choice

On G0/0/1 you type only `ipv6 address 2001:db8:4f2a:1010::1/64`, without the link-local command. Which link-local address will the interface have?

- **A.** None: without the command, there is no link-local address.
- **B.** `fe80::1`, the same as the end of the global address.
- **C.** `fe80::` followed by an EUI-64 identifier derived from the MAC address.
- **D.** `2001:db8:4f2a:1010::1`, because the global address is also valid on the link.

<a id="v-l35-10"></a>
### V-L35-10 · review L34 · scenario

After the lab, the table of `R1-GARAGE` contains only the four lines from 35.5 and `Gateway of last resort is not set`. From the shop server you run `ping 203.0.113.80`. What does the router do with the packet, and what does the server see?

<a id="v-l35-11"></a>
### V-L35-11 · review L09 · single choice

Between G0/0/0 on the router and the network card of the technician's laptop, with no Auto-MDIX on either one, which cable do you need?

- **A.** Crossover, because routers and PCs belong to the same family (MDI).
- **B.** Straight-through, because they are devices from different families.
- **C.** A console cable.
- **D.** Any cable: routers always adapt.

<a id="v-l35-12"></a>
### V-L35-12 · review L15 · calculation

Write the `ip address` command that gives the router's interface the **first host** address of the management network, `192.168.10.224/28`. What is the last usable host address on the same network?

---

<a id="l35_s"></a>
## 35.11 Explained solutions

<a id="s-v-l35-01"></a>
### Solution V-L35-01

**Correct answer: D.**

- **A.** `ipv6 enable` (on an interface) activates IPv6 with only a link-local address, but it does not turn on forwarding.
- **B.** It makes the interface get an address with SLAAC, like a client: the opposite of what you need.
- **C.** `ip routing` is for IPv4 (it is already on by default on routers; you will see it again on L3 switches in L36).
- **D.** Correct: it is the global command for IPv6 routing.

Reread [35.6](#l35_6).

<a id="s-v-l35-02"></a>
### Solution V-L35-02

The interface has the address `192.168.10.241`, typed by hand (`manual`), but it is **administratively shut down**. You need `no shutdown` in interface configuration mode. As long as it is shut down, its network does not appear in the table. Reread [35.4](#l35_4).

<a id="s-v-l35-03"></a>
### Solution V-L35-03

`192.168.10.208` is the **network address** of the `/28`: IOS rejects the command. The first host is `.209`: `ip address 192.168.10.209 255.255.255.240`. Reread [35.3](#l35_3).

<a id="s-v-l35-04"></a>
### Solution V-L35-04

**Correct answer: A.**

- **A.** Correct: the network is `.245` AND `/30` = `.244`; the local route is the router's address.
- **B.** The `C` line contains the **network**, with the host bits set to zero, not the address.
- **C.** The router uses the interface's mask, `/30`, not the `/24`.
- **D.** `.246` is the laptop, not the router.

Reread [35.5](#l35_5).

<a id="s-v-l35-05"></a>
### Solution V-L35-05

**False.** The interfaces of Cisco routers start out `administratively down`: they need the address **and** `no shutdown`. On switches, on the other hand, the ports are on by default. Reread [35.2](#l35_2).

<a id="s-v-l35-06"></a>
### Solution V-L35-06

**Correct answers: A, B, C.**

- **A.** Correct: without an address, there is no network to list.
- **B.** Correct: an interface that is shut down produces no routes.
- **C.** Correct: the physical link must be active, that is, `up/up`.
- **D.** Connected routes do not need routing protocols.
- **E.** This is about IPv6, and even IPv6 connected routes do not need it.

Reread [35.5](#l35_5).

<a id="s-v-l35-07"></a>
### Solution V-L35-07

**1–c, 2–a, 3–b.** Reread [35.4](#l35_4).

<a id="s-v-l35-08"></a>
### Solution V-L35-08

**Correct order: D, C, B, E, F, A.**

You enter `copy running-config startup-config` from privileged EXEC mode, after `end`. Reread [35.3](#l35_3).

<a id="s-v-l35-09"></a>
### Solution V-L35-09

**Correct answer: C.**

- **A.** Every interface with IPv6 enabled always has a link-local address: if you do not type one, it creates its own.
- **B.** The link-local address does not copy the end of the global one: either you type it, or it is EUI-64.
- **C.** Correct: `fe80::` plus the modified EUI-64 identifier built from the interface's MAC address.
- **D.** The global and link-local addresses are two separate addresses with different roles.

Reread [19.3 in L19](L19_ipv6_prefissi.md#l19_3).

<a id="s-v-l35-10"></a>
### Solution V-L35-10

The router looks up `203.0.113.80` in its table: no line contains it, and there is no default route. It **drops** the packet and sends the server an ICMP **Destination Unreachable** message. The server sees lines that say “Destination host unreachable” (in Packet Tracer, as in Windows, `Reply from 192.168.10.161: Destination host unreachable.`). They come from the router's address. Reread [34.6 in L34](L34_router_decide.md#l34_6).

<a id="s-v-l35-11"></a>
### Solution V-L35-11

**Correct answer: A.**

- **A.** Correct.
- **B.** Routers and PCs are **both** MDI: the same family.
- **C.** The console cable is for configuring the router from the PC, not for carrying network traffic.
- **D.** Only ports with Auto-MDIX adapt, and the question says there is none here.

Reread [9.5 in L09](L09_rame.md#l09_5).

<a id="s-v-l35-12"></a>
### Solution V-L35-12

`ip address 192.168.10.225 255.255.255.240`. The `/28` is a block of 16: from .224 (network) to .239 (broadcast). The last host is **`.238`**. Reread [15.6 in L15](L15_subnetting_1.md#l15_6).

---

<a id="l35_k"></a>
## 35.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L35-01 | Initial state of the interfaces on a Cisco router? | Shut down (`administratively down`): you need `no shutdown` |
| K-L35-02 | How do you write the mask in `ip address`? | In decimal: `ip address 192.168.10.161 255.255.255.224` |
| K-L35-03 | Global command for IPv6 routing? | `ipv6 unicast-routing` |
| K-L35-04 | How do you set an interface's link-local address? | `ipv6 address fe80::1 link-local` |
| K-L35-05 | `down/down` in `show ip interface brief`? | Physical problem: cable or remote device |
| K-L35-06 | Which routes does an up/up interface with an address create? | `C` (the network) and `L` (the router's address, /32 or /128) |
| K-L35-07 | What happens to connected routes if the interface goes down? | They disappear from the table |
| K-L35-08 | Command for the interfaces' IPv6 addresses and status? | `show ipv6 interface brief` |
| K-L35-09 | Cable between a router and a switch? | Straight-through (with Auto-MDIX, either type works) |
| K-L35-10 | What is the gateway of the PCs on a LAN connected to the router? | The address of the router's interface on that network |

---

<a id="l35_f"></a>
## Lesson sources

- Cisco, *Cisco 4000 Series ISRs Software Configuration Guide, Cisco IOS XE 17*: interface names, `shutdown`, `negotiation auto`.
- Cisco, *IP Addressing Configuration Guide, Cisco IOS XE 17.x* (IPv4 and IPv6): `ip address`, `ipv6 address … link-local`, `ipv6 unicast-routing`.
- Cisco, *Hardware Installation Guide for the Cisco 1000 Series Integrated Services Router* (October 29, 2025) (WAN ports and built-in switch ports).
- R. Hinden, S. Deering, *IP Version 6 Addressing Architecture*, RFC 4291, 2006 (link-local, `fe80::/10`).
- T. Narten et al., *Neighbor Discovery for IP version 6*, RFC 4861, 2007 (router advertisements).
- Cisco Networking Academy, Packet Tracer: ISR4331 model and log messages.
- Cisco, *Cisco 4000 Family Integrated Services Router Data Sheet* (built-in ports of the ISR4331: copper and SFP).
- Cisco Press, *Routing Concepts* (from *Routing and Switching Essentials v6 Companion Guide*), January 1, 2018 (router interfaces shut down by default): <https://www.ciscopress.com/articles/article.asp?p=2756479&seqNum=4>.
- Cisco, official exam topics for 200-301 v2.0, objective 2.1.a.

The outputs are shortened with `…`; the interface's MAC address is an example. The IOS error messages (`Bad mask…`, `… overlaps with …`) and some lines of `show running-config` may vary slightly between versions and in Packet Tracer. Gallo's Bakery is a fictional case.

---

[← Lesson 34 · How a router decides](L34_router_decide.md) · [Contents](../README.md#contents) · [Lesson 36 · Inter-VLAN routing →](L36_inter_vlan.md)
