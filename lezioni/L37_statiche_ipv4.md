<a id="l37"></a>
# Lesson 37 · IPv4 static routes

*Part V · Finding the way*

| | |
| --- | --- |
| **Time** | About three hours. This is a long lesson: do it in **three sessions**, as shown below. |
| **You need** | Your notebook, and Packet Tracer for the lab in 37.8. |
| **Before this lesson** | [L34 How a router decides](L34_router_decide.md#l34) (longest prefix, administrative distance, default route) and [L35 First router and Layer 3 links](L35_primo_router.md#l35) (interfaces, connected and local routes). It helps to have [L36 Inter-VLAN routing](L36_inter_vlan.md#l36) fresh in your mind. |
| **CCNA v2.0 exam** | 3.2: configuring and verifying IPv4 and IPv6 static routes. Here you study the IPv4 part: default (a), network (b), host (c), and floating (d) routes. IPv6 is in [L38](L38_statiche_ipv6.md#l38). |

**By the end of this lesson, you will be able to:**

1. explain **when** you need a static route, and write it with `ip route`;
2. configure a **default route**, a **network route**, a **host route**, and a **floating route**;
3. choose between a **next hop**, an **exit interface**, or **both**, and explain **recursive lookup**;
4. recognize and fix the **forgotten return route**, the most common mistake;
5. verify with `show ip route`, `show ip route static`, `ping` (also with a source you choose), and `traceroute`.

> **How to split it up.** **First session**, 37.1–37.4: the migration, the default route, and the way back. **Second session**, 37.5–37.7: the body shop, the forms of the command, host routes, and floating routes. **Third session**, from 37.8 to the end: the lab and the quiz. The first two sessions end with a **Break**; the second one opens with a reminder of where the network stands.

---

<a id="l37_1"></a>
## 37.1 Today's problem: migration Saturday

It is Saturday, and the garage is closed. For weeks, on the test bench next to the network cabinet, the new network has been waiting for its turn: three switches with VLANs (Part IV) and the router `R1-GARAGE`, which lets the VLANs talk to each other (L36). Today the new network goes **into production**: it takes the place of the old flat network `192.168.10.0/24` and puts into practice the VLSM plan that you and the technician wrote in L17.

Before you touch the cables, a router that goes into production must be locked down, just like the switches. On `R1-GARAGE` you repeat the basic configuration from [25.7 in L25](L25_configurazione_base_ssh.md#l25_7): `enable secret`, the users `tech` and `student`, the banner, and SSH. You skip the lines about VLAN 99, `Fa0/22`, and `ip default-gateway`, which are for the switch: the router already has an address on every network.

Then the technician takes out the list of changes. You read them out, and the technician moves the cables.

<a id="t-l37-01"></a>
**Table 37.1 · T-L37-01** · what changes on migration Saturday

| Device | Before | After | New network |
| --- | --- | --- | --- |
| The provider's box (LAN side) | `192.168.10.1/24`, everyone's gateway | `192.168.10.246/30`, only toward `R1-GARAGE` | transit `192.168.10.244/30` |
| `R1-GARAGE` G0/0/0 | `192.168.10.245/30`, connected to the technician's laptop (L35) | `192.168.10.245/30`, connected to the provider's box | transit |
| Shop server | `192.168.10.10` | **`192.168.10.170`** | VLAN 10 OFFICE, `.160/27` |
| Printer | `192.168.10.31`, on Wi-Fi | **`192.168.10.171`**, with a cable | VLAN 10 |
| Office PCs | automatic (Marta's PC had `.23`) | automatic, between `.175` and `.188` | VLAN 10 |
| Label printer | `192.168.10.210` | **`192.168.10.201`** | VLAN 20 STOREROOM, `.192/28` |
| Diagnostic station | `192.168.10.40` | **`192.168.10.210`** | VLAN 30 GARAGE, `.208/28` |
| The devices' gateway | `.1` for everyone | the first host of each network: `.161`, `.193`, `.209`… | |

Some details that the table does not tell you:

- the address `.210` **changes owner**: it belonged to the label printer, and now it belongs to the diagnostic station. That is why the technician changes the label printer first and the station second, never the other way around;
- the diagnostic station has a **static** configuration (L13, L23): the technician types in the address `192.168.10.210/28`, the gateway `192.168.10.209`, and the DNS server `192.168.10.246`, because the provider's box still handles DNS, at its new address;
- the shop server changes address, so the software on every PC has to be updated by hand with `192.168.10.170`. The technician sighs: “Once we have a name for it (L44), we won't have to do this job anymore”;
- the PCs and tablets still get their address automatically (DHCP). But from its transit link, the provider's box can no longer reach their networks: for now, the addresses are handed out by an old mini PC that the technician has placed next to the switches. You will see how it works in L43. Marta's PC receives `192.168.10.175`;
- the Wi-Fi of the provider's box is turned off: its LAN side is now a link with only two addresses. Until Part VII, the phones will use the mobile network; for the tablets, the technician leaves a small temporary access point in the office. The unmanaged 8-port switch from L12 goes into a drawer;
- `SW2-STOREROOM` leaves the bench and moves to the actual storeroom, 120 m away: too far for copper (L09). The technician has had a **multimode fiber** cable installed, and a 1000BASE-SX SFP module goes into each of the two ports Gi0/1 and Gi0/2 on both switches ([L10](L10_fibra_e_moduli.md#l10)). Not one line of the Port-channel1 configuration (L32) changes. On the bench, and in Packet Tracer, the two copper cables were enough;
- the network drive for the evening backups (L32) is connected to Fa0/4 on `SW2-STOREROOM`, in VLAN 10, with the static address `192.168.10.173`.

By eleven o'clock, everything **inside** works: Marta's PC prints, the shop software responds, and Giorgio can print his labels. Then Marta opens the supplier's website, `203.0.113.80`, and the browser just keeps loading. **Nobody can get to the Internet.**

> “The cable from the provider's box is plugged into the router, and the lights are green. What's missing?”

What is missing is something a router cannot guess: the **route**. Today you learn to write one by hand.

<a id="l37_p"></a>
### Take a guess

<a id="p-l37-01"></a>
**Take a guess · P-L37-01** · *prediction*

The routing table of `R1-GARAGE` contains only the networks connected to its interfaces. A packet for `203.0.113.80` arrives from Marta's PC. What does R1 do?

- **A.** It sends it to the provider's box, the only other router it knows.
- **B.** It discards it and informs the PC with an ICMP message.
- **C.** It forwards it out all interfaces, like a switch with an unknown destination.
- **D.** It uses ARP to ask for the MAC address of `203.0.113.80`.

<a id="p-l37-02"></a>
**Take a guess · P-L37-02** · *prediction*

On R1, the technician adds the route “everything else goes to the provider's box”. Now the ping from R1 to `203.0.113.80` works, but the one from Marta's PC does not. What do you think is missing?

- **A.** The same route on Marta's PC too.
- **B.** A second identical route on R1, to be safe.
- **C.** A restart of R1, so that the new route becomes active.
- **D.** On the provider's box, the route **back** to the office network.

The answers come in sections 37.3 and 37.4.

<a id="l37_r"></a>
### What you need to know already

<a id="r-l37-01"></a>
**Quick check · R-L37-01**

A router has `192.168.10.0/24` and `192.168.10.128/27` in its table. Which line does it use for a packet to `192.168.10.130`? And if it had, for the same network, one route learned from OSPF and one static route, which would it put in the table?

<details>
<summary>Feedback</summary>

The `/27`: among the lines that contain the destination, the **longest prefix** wins. When the same network is learned in two ways, the lowest **administrative distance** wins: static **1**, OSPF **110**, so the static route goes in. Reread [34.4](L34_router_decide.md#l34_4) and [34.5 in L34](L34_router_decide.md#l34_5).

</details>

<a id="r-l37-02"></a>
**Quick check · R-L37-02**

In the network `192.168.10.244/30`, which addresses can you give to interfaces? Which one is the network address, and which one is the broadcast address?

<details>
<summary>Feedback</summary>

The usable ones are **`.245`** and **`.246`**; `.244` is the network address, and `.247` is the broadcast address. A `/30` has exactly two hosts: perfect for a link between two routers. Reread [17.4 in L17](L17_subnetting_3.md#l17_4).

</details>

<a id="r-l37-03"></a>
**Quick check · R-L37-03**

What does a router do when the TTL of a packet reaches zero? Which tool takes advantage of this behavior?

<details>
<summary>Feedback</summary>

It discards the packet and sends an ICMP **Time Exceeded** to the sender. The tool is **traceroute**, which sends packets with TTL 1, 2, 3… Reread [21.4 in L21](L21_icmp_ping_traceroute.md#l21_4).

</details>

---

<a id="l37_2"></a>
## 37.2 How a router knows the way

The letters in the table (L34) tell you how a router knows its networks: **connected** (`C` and `L`), which appear on their own when the interfaces are up; **static** (`S`), which **you** write, one by one; **dynamic** (`O` and others), which other routers tell it about through a protocol such as OSPF (L39). Today we look at static routes.

A **static route** is a road sign that you put up: “to get to that network, hand the packet to that router”. The analogy works up to a precise point: the sign **does not check** that the road is open after the next intersection. The router trusts what you wrote; if the road is broken beyond the neighboring router, the packets are lost there.

The command, in global configuration mode, has three forms. Angle brackets mark what you must replace with your own values, and square brackets mark what is optional: you never type either kind.

```
ip route <network> <mask> <next hop> [<distance>]
ip route <network> <mask> <exit interface> [<distance>]
ip route <network> <mask> <exit interface> <next hop> [<distance>]
```

- **network and mask:** the destination, written as a **network address** and a **mask in dotted decimal**. IOS does not accept `/27` in this command.
- **next hop:** the IP address of the **neighboring router** that will receive the packet. It must be on a network that the router can reach, usually a connected network.
- **exit interface:** the port the packet leaves from.
- **distance** (*administrative distance*): optional; if you leave it out, it is **1**. You need it for floating routes (37.7).

Static routes have four typical uses, all of them on the exam.

<a id="t-l37-02"></a>
**Table 37.2 · T-L37-02** · the four types of static route

| Type | Destination | Example | What it is for |
| --- | --- | --- | --- |
| **Default** (*default route*) | `0.0.0.0 0.0.0.0` | `ip route 0.0.0.0 0.0.0.0 192.168.10.246` | “everything I don't know goes there”: the way out to the Internet, or the only way out of a small site |
| **Network** (*network route*) | a whole network | `ip route 192.168.10.128 255.255.255.224 192.168.10.242` | reaching a specific network behind another router |
| **Host** (*host route*) | a single address, `/32` | `ip route 203.0.113.45 255.255.255.255 10.0.2.1` | sending traffic for one host along a different path from the rest |
| **Floating** (*floating static*) | any | `ip route 0.0.0.0 0.0.0.0 10.0.2.1 10` | a **backup** path: it has a higher distance and enters the table only if the main route disappears |

<a id="f-l37-01"></a>
**Figure 37.1**

![The garage's router in the center: on the left the garage's VLANs, at the top the transit link 192.168.10.244/30 to the provider's box and the Internet, on the right the link 192.168.10.240/30 to the body shop's router, which has the network 192.168.10.128/27 behind it.](../figure/L37/F-L37-01.svg)

The three paths in this lesson: from the garage to the provider's box (the Internet), from the garage to the body shop, and the networks behind each router.

<a id="q-l37-01"></a>
**Stop and try · Q-L37-01** · *single choice*

Which command correctly creates a route to the network `192.168.10.128/27` through `192.168.10.242`?

- **A.** `ip route 192.168.10.128/27 192.168.10.242`
- **B.** `ip route 192.168.10.130 255.255.255.224 192.168.10.242`
- **C.** `ip route 192.168.10.128 255.255.255.224 192.168.10.242`
- **D.** `ip route 192.168.10.128 255.255.255.240 192.168.10.242`

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** IOS wants the mask in dotted decimal: it does not accept the `/27` notation in this command.
- **B.** `.130` is a host address, not the network address. IOS rejects the command with `%Inconsistent address and mask`.
- **C.** Correct: network `.128`, mask `/27` = `255.255.255.224`, next hop `.242`.
- **D.** `255.255.255.240` is a `/28`: it covers only `.128` to `.143`, half of the network.

</details>

---

<a id="l37_3"></a>
## 37.3 The default route

Back to Saturday. The technician passes you the keyboard: “Take a look at R1's table.”

```
R1-GARAGE#show ip route
…
Gateway of last resort is not set

      192.168.10.0/24 is variably subnetted, 12 subnets, 5 masks
C        192.168.10.0/25 is directly connected, GigabitEthernet0/0/1.40
L        192.168.10.1/32 is directly connected, GigabitEthernet0/0/1.40
C        192.168.10.160/27 is directly connected, GigabitEthernet0/0/1.10
…
C        192.168.10.192/28 is directly connected, GigabitEthernet0/0/1.20
…
C        192.168.10.208/28 is directly connected, GigabitEthernet0/0/1.30
…
C        192.168.10.224/28 is directly connected, GigabitEthernet0/0/1.99
…
C        192.168.10.244/30 is directly connected, GigabitEthernet0/0/0
L        192.168.10.245/32 is directly connected, GigabitEthernet0/0/0
      192.168.11.0/24 is variably subnetted, 4 subnets, 3 masks
…
```

It is the table you saw in [36.4](L36_inter_vlan.md#l36_4), shortened here: only `C` and `L` lines. And above all, **`Gateway of last resort is not set`**: there is no default route. For R1, the world ends at its own interfaces. On Marta's PC:

```
C:\> ping 203.0.113.80

Pinging 203.0.113.80 with 32 bytes of data:
Reply from 192.168.10.161: Destination host unreachable.
Reply from 192.168.10.161: Destination host unreachable.
…
```

So here is the answer to **P-L37-01**: it is **B**. A router that finds no matching line **discards** the packet and informs the sender with an ICMP **Destination Unreachable**: that is the reply coming from `.161`, the gateway. Without a line in the table, the provider's box is just a neighbor to R1, not a way out (**A**); flooding is something switches do, never routers (**C**); and ARP is only for addresses on a connected network, not for a remote address (**D**).

The solution is a single line:

```
R1-GARAGE#configure terminal
R1-GARAGE(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.246
R1-GARAGE(config)#end
```

`0.0.0.0` with the mask `0.0.0.0` is the `0.0.0.0/0` from L34: it contains every address, but it is the shortest possible prefix, so it wins only when no other line matches. That is exactly what we want: “if you don't know the destination, give the packet to the provider's box”.

```
R1-GARAGE#show ip route
…
Gateway of last resort is 192.168.10.246 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 192.168.10.246
      192.168.10.0/24 is variably subnetted, 12 subnets, 5 masks
C        192.168.10.0/25 is directly connected, GigabitEthernet0/0/1.40
…
```

Read the new line: `S` means static, `*` means candidate default, `0.0.0.0/0` is the destination, and `via 192.168.10.246` is the next hop. In square brackets, `[1/0]`: the **administrative distance** (1, the default value for a static route) and the **metric** (0: a static route has no cost). At the top, the `Gateway of last resort` is now the provider's box.

```
R1-GARAGE#ping 203.0.113.80
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 203.0.113.80, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 17/18/21 ms
```

The first dot is not a fault: it is the time R1 needs to ask with ARP for the MAC address of `.246`, which it did not have yet (L20). The other four come back.

> **Common mistake · `ip default-gateway` on a router.** On a switch ([25.5 in L25](L25_configurazione_base_ssh.md#l25_5)), you set the gateway with `ip default-gateway`. On a router that is routing, that command **has no effect**: it only works when routing is turned off (`no ip routing`). On a router, you write the default route with `ip route 0.0.0.0 0.0.0.0 …`.

<a id="q-l37-02"></a>
**Stop and try · Q-L37-02** · *single choice*

R1 has the connected networks in the table above and the default route via `.246`. A packet arrives for `192.168.10.150`, an address that today does not belong to any configured network. What does R1 do?

- **A.** It discards it, because it is part of `192.168.10.0/24`, which R1 knows.
- **B.** It uses ARP to ask for the MAC address of `192.168.10.150` on all interfaces.
- **C.** It sends it out G0/0/1.10, the network with the closest number.
- **D.** It sends it to the provider's box, following the default route.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The line `192.168.10.0/24 is variably subnetted` is only a heading that groups the subnets: it is not a route. R1 compares the destination with the real lines, and none of them contains `.150`.
- **B.** ARP is only for destinations on a connected network.
- **C.** The router does not choose by how “close” the numbers are: the line must **contain** the destination. `.150` is not in `.160/27`.
- **D.** Correct: no more specific line matches, so that leaves `0.0.0.0/0`.

</details>

---

<a id="l37_4"></a>
## 37.4 The way back

With the default route, R1 can reach the supplier. Marta's PC cannot:

```
C:\> ping 203.0.113.80

Pinging 203.0.113.80 with 32 bytes of data:
Request timed out.
Request timed out.
Request timed out.
Request timed out.
```

The message has changed: it is no longer “unreachable” from `.161`, but silence. Now R1 **forwards** the packet. So where does it get lost?

The technician shows you a trick: a ping **from R1**, but with a source address from Marta's network. This way, the router acts as if it were a PC in the office.

```
R1-GARAGE#ping 203.0.113.80 source GigabitEthernet0/0/1.10
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 203.0.113.80, timeout is 2 seconds:
Packet sent with a source address of 192.168.10.161
.....
Success rate is 0 percent (0/5)
```

Same router, same destination, same route. Only the **source** changes. Without `source`, R1 uses the address of the interface the packet leaves from, `.245` (the transit network); with `source`, it used `.161` (the office network). It works with `.245`, but not with `.161`.

So here is the answer to **P-L37-02**: it is **D**. A ping is a **round trip**. On the way out, the packet reaches the provider's box, which replaces the private address with its own public one (this is NAT, the address translation from L14) and sends it to the Internet. On the way back, the provider's box puts the private address back, `192.168.10.161` (or `.175`, if the ping comes from Marta's PC), and looks in its table: it knows only its connected network `192.168.10.244/30` and the Internet. As far as the box is concerned, the office network no longer exists: it sends the reply toward the Internet, where it gets lost. With the source `.245` it worked, because `.245` is on the box's connected network.

The other options: the PC already has its own default route, the gateway `.161` (**A**); a second identical route (**B**) changes nothing, because the fault is not on R1; IOS routes are active as soon as you write them, with no restart (**C**).

<a id="f-l37-02"></a>
**Figure 37.2**

![The PC's packet reaches the server through R1 and the provider's box. The reply comes back to the provider's box, which has no route to the office network and sends it back toward the Internet, where it gets lost. After the route for 192.168.10.0/24 via R1 is added on the provider's box, the reply gets back to the PC.](../figure/L37/F-L37-02.svg)

The way out works, but the way back does not: the provider's box does not know that the office network is behind R1. To keep things simple, the figure does not show the box's NAT: on the Internet, the reply travels to the box's public address, and the box itself puts the destination `.175` back.

The provider's box is not yours: the provider manages it. Marta calls support (the “business” contract includes changes like these), and the provider adds two static routes on the box:

| Network | Next hop |
| --- | --- |
| `192.168.10.0/24` | `192.168.10.245` (R1) |
| `192.168.11.0/24` | `192.168.10.245` (R1) |

Two wide lines instead of seven precise ones: the `/24` covers all the networks in the L17 plan, including those that do not exist yet, such as the body shop's `.128/27`. What about the transit network? `.244/30` is inside the `/24` too, but on the provider's box the connected `/30` line is longer and wins: there is no conflict. The provider also checks that NAT translates the addresses of all the new networks: the box will do this job until L45.

Ten minutes later, Marta's PC opens the supplier's website. You save R1's configuration with `copy running-config startup-config` (L24): otherwise, the route would disappear at the first restart.

> **Common mistake · The forgotten return route.** You configure the route out, you test it, it doesn't work, and you look for the fault **on the router you just configured**. But every packet needs a route **in both directions**, on **every** router along the path. When a ping fails and the route out is right, always ask yourself: “does the device that has to reply know the way back?”

> **On the exam.** Questions about static routes often show two or three routers and the configuration of only one of them. Before you look for a mistake in the line you can see, check whether a line is **missing** on the other router.

<a id="q-l37-03"></a>
**Stop and try · Q-L37-03** · *multiple choice (more than one correct answer)*

What is needed for Marta's PC (`192.168.10.175`) to open the website `203.0.113.80`? Select all the correct answers.

- **A.** On the PC, the gateway `192.168.10.161`.
- **B.** On R1, a specific route for `203.0.113.0/24`.
- **C.** On R1, a route for `0.0.0.0/0` via `192.168.10.246`.
- **D.** On the provider's box, a route for `0.0.0.0/0` via `192.168.10.245`.
- **E.** On the provider's box, a route via `192.168.10.245` for a network that contains `192.168.10.175`.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct: without a gateway, the PC sends nothing outside its own network.
- **B.** Not needed: the default route already covers `203.0.113.80`.
- **C.** Correct: it is the route out from R1.
- **D.** Wrong and dangerous: the provider's box would send R1 **everything** it does not know, the Internet included, and R1 would send it straight back.
- **E.** Correct: it is the return route. The provider's `/24` is fine, because it contains `.175`.

</details>

> **Under the hood · The packet that bounces.** Think back to the packet for `.150` in Q-L37-02. R1 sends it to the provider's box, which now has a route for the whole of `192.168.10.0/24` via R1 and sends it back; R1 sends it to the box again… until the TTL reaches zero. It is a small **routing loop** that affects only unused addresses. In large networks you avoid it with a route to the `Null0` interface, a “trash can” that discards everything it receives: this is beyond the exam topics.

> **Break · end of the first session.** Stop here: the migration is finished, and the garage's network can reach the Internet. Before you close the book, explain out loud why the ping from R1 worked and the one from Marta's PC did not, and what the `source` option changed. If you want to get your hands on the keyboard right away, **steps 1–5** of A-L37-01, in [37.8](#l37_8), use only what you have read so far.

---

<a id="l37_5"></a>
## 37.5 The body shop arrives: network routes

> **We pick up from here.** `R1-GARAGE` knows its seven VLANs and has a default route to the provider's box, `192.168.10.246`. The box has the return routes for `192.168.10.0/24` and `192.168.11.0/24` via R1, `192.168.10.245`. The rule to remember: every packet needs a way out **and** a way back.

Three weeks after the migration, Marta takes over the body shop of a friend who is retiring, a few kilometers from the garage. The person in charge is **Luca**, the most experienced body repairer, who has a precise request: “I want to open the job sheets in the shop software, just like you do, and I want the Internet. I don't care about the rest.”

The provider has installed a **point-to-point link** between the two sites: to the routers, it is like a long Ethernet cable. The technician has installed the second router, `R-BODYSHOP`, at the body shop and has already configured the interfaces according to the L17 plan:

| Router | Interface | Address | Network |
| --- | --- | --- | --- |
| `R1-GARAGE` | G0/0/2 | `192.168.10.241/30` | link `192.168.10.240/30` |
| `R-BODYSHOP` | G0/0/0 | `192.168.10.242/30` | link |
| `R-BODYSHOP` | G0/0/1 | `192.168.10.129/27` | body shop LAN `192.168.10.128/27` |

For now, the body shop has just one network, with no VLANs; the reception PC, the one Luca uses, has the static address `192.168.10.130` and the gateway `.129`. “The routes”, says the technician, “are yours to write.”

**R1** needs a route to the body shop's network. It is a **network route**:

```
R1-GARAGE(config)#ip route 192.168.10.128 255.255.255.224 192.168.10.242
```

**On R-BODYSHOP** you could write one route for each of the garage's networks: seven, plus one for the Internet. But look at things from the point of view of the body shop's router: **any** destination that is not its own LAN is on the other side of the link. A network with only one way out is called a **stub network**, and for it the right choice is a single default route:

```
R-BODYSHOP(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.241
```

One line instead of eight, and when the garage adds a VLAN, nothing will need to change at the body shop.

To see only the static routes, use `show ip route static`:

```
R1-GARAGE#show ip route static
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       …

Gateway of last resort is 192.168.10.246 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 192.168.10.246
      192.168.10.0/24 is variably subnetted, 15 subnets, 5 masks
S        192.168.10.128/27 [1/0] via 192.168.10.242
```

The heading line counts **all** the subnets of `192.168.10.0/24` in the table (now 15: the 12 from before, the link's network with its local address, and the static route), even though the command shows only one of them.

```
R-BODYSHOP#show ip route
…
Gateway of last resort is 192.168.10.241 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 192.168.10.241
      192.168.10.0/24 is variably subnetted, 4 subnets, 3 masks
C        192.168.10.128/27 is directly connected, GigabitEthernet0/0/1
L        192.168.10.129/32 is directly connected, GigabitEthernet0/0/1
C        192.168.10.240/30 is directly connected, GigabitEthernet0/0/0
L        192.168.10.242/32 is directly connected, GigabitEthernet0/0/0
```

And what about the provider's box, when Luca browses the web? There is no need to call the provider again: its `192.168.10.0/24` route via R1 already covers `.128/27`, and R1 passes the replies to R-BODYSHOP with the network route.

<a id="q-l37-04"></a>
**Stop and try · Q-L37-04** · *single choice*

Luca opens a website on the Internet. Which routers does the website's **reply** go through, and which line does each of them use to forward it?

- **A.** Provider's box (`0.0.0.0/0`), then R1 (`0.0.0.0/0`), then R-BODYSHOP (connected network).
- **B.** Provider's box (`192.168.10.0/24` → `.245`), then R1 (`192.168.10.128/27` → `.242`), then R-BODYSHOP (connected network).
- **C.** Provider's box (`192.168.10.0/24` → `.245`), then R-BODYSHOP directly, without going through R1.
- **D.** Provider's box (no line: a `.128/27` route is needed on the box), then R1.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The default routes lead **to** the Internet, not back: R1 would return the packet to the provider's box.
- **B.** Correct: each router uses the most specific line that contains `192.168.10.130`.
- **C.** The provider's box is not connected to the body shop: its next hop is `.245`, that is, R1.
- **D.** The `/24` already contains `.128/27`: an extra route is not needed.

</details>

---

<a id="l37_6"></a>
## 37.6 Next hop, exit interface, or both

You wrote the routes with the **next hop**. There are two other ways, and you will find all three on the exam.

<a id="t-l37-03"></a>
**Table 37.3 · T-L37-03** · three ways to give the route to `192.168.10.128/27`

| Form | Command | How it appears in the table | How the router finds the way |
| --- | --- | --- | --- |
| Next hop | `ip route 192.168.10.128 255.255.255.224 192.168.10.242` | `S 192.168.10.128/27 [1/0] via 192.168.10.242` | it looks up `.242` in the table (recursive lookup), finds G0/0/2, and asks with ARP for the MAC address of `.242` |
| Exit interface | `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2` | `S 192.168.10.128/27 is directly connected, GigabitEthernet0/0/2` | it treats the destination as if it were on the cable: it asks with ARP for the MAC address of **every** destination (`.130`, `.131`…) |
| Both | `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2 192.168.10.242` | `S 192.168.10.128/27 [1/0] via 192.168.10.242, GigabitEthernet0/0/2` | it sends the packet out G0/0/2 to `.242`, with no recursive lookup |

**Recursive lookup.** You saw it in [34.3](L34_router_decide.md#l34_3): with only the next hop, R1 does **two** lookups. It looks up `192.168.10.130` and finds “via `192.168.10.242`”; then it looks up `.242` and finds the connected line `192.168.10.240/30` on G0/0/2. Now it knows which interface to use: it asks with ARP for the MAC address of `.242` (only once: it stays in the ARP table, L20) and puts it in the frame.

**In Packet Tracer**, the third form, with the interface and the next hop together, is **not accepted** for IPv4: this is a limit of the simulator, not of IOS. So in the labs you use only the next hop; you learn the full form here, because you need it on real devices.

<a id="f-l37-03"></a>
**Figure 37.3**

![R1 looks up the destination 192.168.10.130 and finds the static route via 192.168.10.242; then it looks up 192.168.10.242 and finds the connected network on GigabitEthernet0/0/2. The packet leaves from that interface, with the MAC address of the body shop's router in the frame.](../figure/L37/F-L37-03.svg)

Recursive lookup: the first line says who gets the packet, the second which interface it leaves from.

**When a static route disappears from the table.** A static route stays in the configuration, but it enters the **table** only if it can be used:

- with the **next hop**, only if another line in the table leads to the next hop. If G0/0/2 goes down, the connected line `.240/30` disappears, and it is the only one that really leads to `.242`;
- with the **exit interface**, alone or together with the next hop, only if the interface is up (*up/up*).

But the router does not notice a fault **beyond** the next hop: the route stays there, and the packets are lost further along.

> **Common mistake · The route that won't go away.** If the link goes down but **another**, wider route contains the next hop, the recursive lookup still finds an answer, and the static route **stays** in the table, pointing in the wrong direction. For example: the route uses the next hop `10.10.10.2` and its link is down, but there is also a route for the whole of `10.0.0.0/8` via another router. When the only wider route is the default route, the behavior can change from one IOS version to another. The remedy is the form with **both** the interface and the next hop: when the interface goes down, the route always leaves the table. This matters most for the backup routes in the next section. In Packet Tracer, where this form is missing, you remove the cause: on the router with the backup route, you do not configure a default route that could “catch” the next hop. You will try this in [F.4](../appendici/F_laboratori_integrati.md#f_4).

**Which form to choose.** On an Ethernet link, use the **next hop**, or both. The interface alone is fine on old point-to-point serial links, where there is only one device at the other end. On Ethernet it works only if the neighboring router answers ARP requests “on behalf of” the hosts behind it (*proxy ARP*, enabled by default on IOS): the ARP table fills up with one line for each destination and, if someone turns off proxy ARP, everything stops.

> **Common mistake · A default route to an Ethernet interface.** `ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0/0` looks convenient, but it forces R1 to ask with ARP for the MAC address of **every Internet address** that anyone visits. IOS itself may warn you, when you type it, that performance will suffer without a gateway. For a default route over Ethernet, always give the next hop.

> **Under the hood · Recursion on several levels.** The next hop can also be far away, as long as another line in the table contains it: the router does one more lookup. It works, but every level is one more place to make a mistake: in small networks, always use a next hop on the direct link.

<a id="q-l37-05"></a>
**Stop and try · Q-L37-05** · *read an output*

On a router, you read this line:

```
S        192.168.10.128/27 is directly connected, GigabitEthernet0/0/2
```

Which command created it?

- **A.** `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2`
- **B.** `ip route 192.168.10.128 255.255.255.224 192.168.10.242`
- **C.** `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2 192.168.10.242`
- **D.** None: it is a connected network, configured on the interface.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: with only the interface, the static route appears as “directly connected”, without `via`.
- **B.** With the next hop, the line would show `[1/0] via 192.168.10.242`.
- **C.** With both, you would see `via 192.168.10.242, GigabitEthernet0/0/2`.
- **D.** The letter at the beginning is `S`, not `C`: it is a static route, even though the text says “directly connected”.

</details>

---

<a id="l37_7"></a>
## 37.7 Host routes and floating routes: the 4G case

Let's leave the garage for a moment. **Bianchi's Bakery** (a fictional case) also sells online, and without the Internet it receives no orders. It has two connections: **fiber**, which is fast, and a backup **4G** router. The bakery's router, `R-BAKERY`, is connected to both.

| Interface of `R-BAKERY` | Address | Toward |
| --- | --- | --- |
| G0/0/0 | `10.0.1.2/30` | fiber router, `10.0.1.1` |
| G0/0/1 | `10.0.2.2/30` | 4G router, `10.0.2.1` |
| G0/0/2 | `192.168.50.1/24` | bakery LAN |

The provider's two routers do NAT for the LAN, so they take care of the way back.

**The floating route.** The goal is: “go out through the fiber; if the fiber is down, go out through 4G”. You need two default routes with **different administrative distances**:

```
R-BAKERY(config)#ip route 0.0.0.0 0.0.0.0 10.0.1.1
R-BAKERY(config)#ip route 0.0.0.0 0.0.0.0 10.0.2.1 10
```

The first has distance 1 (the default value), the second **10**. For the same destination, only the lowest distance enters the table (L34): the second route stays in the configuration but does not show in the table. It is “floating”: ready, but not working.

**The host route.** The bakery's cash register sends its sales data online. The company that supplies it requires the register to always reach the company's server, `203.0.113.45`, over 4G, because the SIM card belongs to the company and the traffic to that server is included in the contract. You need a route for **a single address**, with the mask `255.255.255.255` (`/32`):

```
R-BAKERY(config)#ip route 203.0.113.45 255.255.255.255 10.0.2.1
```

The `/32` is the longest possible prefix and beats the default route, which has the same distance: between **different** networks, the prefix decides, not the distance (L34).

```
R-BAKERY#show ip route static
…
Gateway of last resort is 10.0.1.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 10.0.1.1
      203.0.113.0/32 is subnetted, 1 subnets
S        203.0.113.45 [1/0] via 10.0.2.1
```

The floating route is not there. Then, one Tuesday, an excavator cuts the fiber in the street, and the fiber router loses its connection; to keep things simple, in this case the bakery's G0/0/0 port goes down too:

```
%LINK-3-UPDOWN: Interface GigabitEthernet0/0/0, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/0, changed state to down
```

```
R-BAKERY#show ip route static
…
Gateway of last resort is 10.0.2.1 to network 0.0.0.0

S*    0.0.0.0/0 [10/0] via 10.0.2.1
      203.0.113.0/32 is subnetted, 1 subnets
S        203.0.113.45 [1/0] via 10.0.2.1
```

The network `10.0.1.0/30` is no longer connected, the next hop `10.0.1.1` is no longer reachable, the main route leaves the table, and the floating route **enters** it: `[10/0]` shows its distance. The online orders start again over 4G. When the fiber comes back, the main route returns to the table and the floating route goes back to waiting, all on its own.

<a id="f-l37-04"></a>
**Figure 37.4**

![The router has two default routes in the configuration, with distance 1 via the fiber and 10 via 4G. Only the fiber route is in the table. When the fiber is cut and the interface goes down, the main route disappears and the 4G route enters the table; when the fiber comes back, everything returns to how it was.](../figure/L37/F-L37-04.svg)

The floating route takes over: there are two routes in the configuration but only one in the table, until the main one disappears.

> **In the real world · When the floating route does not take over.** The floating route takes over only if the main route **leaves the table**, that is, if the interface goes down or no line leads to the next hop anymore (37.6). But often the fault is further away: the fiber router stays on, the port toward the bakery stays green, and the line is broken **beyond** it. The main route stays, the floating route keeps waiting, and the bakery is cut off. For these cases, IOS can monitor a distant destination with automatic pings (IP SLA) and withdraw the route when the destination stops answering: this is beyond the exam topics.

> **On the exam · Floating routes and dynamic protocols.** A floating route must have a **higher** distance than the route it backs up. Against a static route (1), 2 or more is enough. Against an OSPF route (110, L39) you need more than 110, for example **111** or 130: a static route with distance 10 **would beat** OSPF and take its place instead of waiting.

<a id="q-l37-06"></a>
**Stop and try · Q-L37-06** · *scenario*

The fiber is cut, and the bakery is working over 4G. Is the cash register's server, `203.0.113.45`, still reachable? And when the fiber comes back, which path does the register use to reach it?

<details>
<summary>Feedback</summary>

Yes, and **always over 4G**, in both situations: the `/32` host route via `10.0.2.1` stays in the table as long as G0/0/1 is up, and it beats the default route (whichever one is active) because it has the longest prefix. If, instead, the port toward **4G** went down, the register would also use the fiber, the only path left. Reread section [37.7](#l37_7).

</details>

<a id="cg-l37-01"></a>
**Guided case · CG-L37-01** · the bike shop

The router `R-BIKES` (a fictional case) has the LAN `192.168.60.0/24`, a main link to the provider's router `172.16.0.1` (network `172.16.0.0/30`, interface G0/0/0), and a backup link to a second router `172.16.0.5` (network `172.16.0.4/30`, G0/0/1). In addition, the shop's camera must send its images to the insurance company's server, `198.51.100.77`, always over the backup link. Fill in the blanks.

1. Main default route: `ip route ________ ________ ________`
2. Backup default route, with distance 5: `ip route 0.0.0.0 0.0.0.0 ________ ____`
3. Host route for the server: `ip route ________ ________ 172.16.0.5`
4. What does `show ip route static` show when everything works? How many `S` lines?

<details>
<summary>Feedback</summary>

1. `ip route 0.0.0.0 0.0.0.0 172.16.0.1`
2. `ip route 0.0.0.0 0.0.0.0 172.16.0.5 5`
3. `ip route 198.51.100.77 255.255.255.255 172.16.0.5`
4. **Two** `S` lines: the main default route `S* 0.0.0.0/0 [1/0] via 172.16.0.1` and the host route `S 198.51.100.77 [1/0] via 172.16.0.5`. The floating route does not appear as long as the main one is in the table.

</details>

> **Break · end of the second session.** Stop here. When you start again, before the lab, answer without looking: which two routes did you write to connect the body shop, and on which routers? Why can't you see a floating route with distance 10 in `show ip route`? The answers are in sections [37.5](#l37_5) and [37.7](#l37_7).

---

<a id="l37_8"></a>
## 37.8 Lab: the migration and the body shop

In the lab, the routers are Packet Tracer **ISR4331** models: the ports have the same names as in the story (G0/0/0, G0/0/1, G0/0/2). Watch out for **G0/0/2**: it is an empty SFP slot, and before you connect a copper cable to it you need a **GLC-T** module. The ready-made file already has it; if you build the network from scratch, install it with the router turned off, as in [A-L35-02](L35_primo_router.md#a-l35-02).

First a worked example, then it is your turn.

<a id="es-l37-01"></a>
**Worked example · ES-L37-01** · the forgotten return route, at the body shop

In 37.5 you saw the two routes already written. In reality, on that day, you first write the one on R1 to `.128/27` and immediately test it from Marta's PC to Luca's PC: it fails. Here is how to think it through.

**Step 1. Where does it stop?** From Marta's PC:

```
C:\> tracert 192.168.10.130

Tracing route to 192.168.10.130 over a maximum of 30 hops

  1    <1 ms    <1 ms    <1 ms  192.168.10.161
  2     *        *        *     Request timed out.
  3     *        *        *     Request timed out.
…
```

The first hop answers, then silence. Be careful: traceroute does **not** tell you whether the packet is lost on the way out or on the way back. It only tells you that, from the second hop on, the replies **do not arrive**.

**Step 2. Test from R1, with two sources.**

```
R1-GARAGE#ping 192.168.10.130
…
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/2 ms
R1-GARAGE#ping 192.168.10.130 source GigabitEthernet0/0/1.10
…
Packet sent with a source address of 192.168.10.161
.....
Success rate is 0 percent (0/5)
```

Without `source`, the source is `.241`, the address of the exit interface, on a network that R-BODYSHOP **knows** (it is connected). With the source `.161`, it does not work. It is the same pattern as with the provider's box: the way out is there, but the way back is missing.

**Step 3. Look at the other router's table.**

```
R-BODYSHOP#show ip route
…
Gateway of last resort is not set

      192.168.10.0/24 is variably subnetted, 4 subnets, 3 masks
C        192.168.10.128/27 is directly connected, GigabitEthernet0/0/1
…
```

No route to `192.168.10.160/27`, and no gateway of last resort. The reply from Luca's PC reaches its gateway, R-BODYSHOP, which discards it.

**Step 4. Fix it and check.** `ip route 0.0.0.0 0.0.0.0 192.168.10.241` on R-BODYSHOP. Then try again:

```
C:\> tracert 192.168.10.130

Tracing route to 192.168.10.130 over a maximum of 30 hops

  1    <1 ms    <1 ms    <1 ms  192.168.10.161
  2     1 ms     1 ms     1 ms  192.168.10.242
  3     2 ms     1 ms     1 ms  192.168.10.130

Trace complete.
```

The second hop is R-BODYSHOP, with the address of the interface that received the packet, `.242`.

**The reasoning in brief:** traceroute tells you where the replies stop; the ping from R1 with two sources tells you whether the way out or the way back is missing; the table of the **other** router tells you which line is missing.

<a id="a-l37-01"></a>
**Activity · A-L37-01** · the garage's static routes in Packet Tracer

Build this network and save it as `L37_statiche.pkt`. Configure the addresses, but **no static routes**:

- `R1-GARAGE`: G0/0/0 `192.168.10.245/30`, G0/0/1.10 `192.168.10.161/27` (the office LAN, reduced to VLAN 10 only, with `SW1-OFFICE`), G0/0/2 `192.168.10.241/30`;
- `PC-MARTA` `192.168.10.175/27` and `SRV-SHOPAPP` `192.168.10.170/27`, gateway `.161` (in the lab, the addresses are static);
- `BOX`, an ISR4331 that plays the part of the provider's box: G0/0/0 `192.168.10.246/30`, G0/0/1 `203.0.113.1/24` toward `SRV-SUPPLIER` `203.0.113.80` (gateway `203.0.113.1`). In the lab, the Internet is reduced to this server, and there is no NAT;
- `R-BODYSHOP`: G0/0/0 `192.168.10.242/30`, G0/0/1 `192.168.10.129/27`, a switch, and `PC-LUCA` `192.168.10.130/27`, gateway `.129`.

Steps 1–5 follow the first session, and steps 6–9 the second.

1. On each router, run `show ip interface brief`: the interfaces you use must be `up up`. From R1, run `ping 192.168.10.246` and `ping 192.168.10.242`: the neighbors answer even without routes, because they are on connected networks.
2. From `PC-MARTA` (*Desktop → Command Prompt*), run `ping 203.0.113.80`. Write down the message.
3. On R1, configure the default route via `192.168.10.246`. Check with `show ip route`: look for the `S*` line and `Gateway of last resort`.
4. From R1, run `ping 203.0.113.80`; then do the same again from `PC-MARTA`. Write down the difference.
5. Play the part of the provider: on `BOX`, configure `ip route 192.168.10.0 255.255.255.0 192.168.10.245`. Try again from `PC-MARTA`.
6. On R1, configure the network route to `192.168.10.128/27`. From `PC-MARTA`, run `ping 192.168.10.130` and `tracert 192.168.10.130`.
7. Fix the problem as in ES-L37-01 and try again. Then, from `PC-LUCA`, run `ping 203.0.113.80` and `ping 192.168.10.170`.
8. Experiment: on R1, remove the network route with `no ip route 192.168.10.128 255.255.255.224 192.168.10.242` and replace it with the interface-only form, `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2`. Look at `show ip route static`, ping from `PC-MARTA` to `PC-LUCA`, and then look at `show ip arp` on R1. At the end, go back to the form with the next hop.
9. Save the configuration on all three routers (`copy running-config startup-config`) and save the file under a name of your own: this same lab, once completed, is the starting point for L38.

<details>
<summary>What to expect</summary>

2. `Reply from 192.168.10.161: Destination host unreachable.`: this is the ICMP message from R1, which has no route.
3. `S* 0.0.0.0/0 [1/0] via 192.168.10.246` and `Gateway of last resort is 192.168.10.246 to network 0.0.0.0`.
4. From R1 the ping works (the first packet may be lost because of ARP). From `PC-MARTA`, however, you get `Request timed out.`: the provider's box does not know the way back to `.160/27`.
5. Now `PC-MARTA` can reach `SRV-SUPPLIER`.
6. The ping fails; `tracert` shows `192.168.10.161` and then asterisks. The return route is missing on R-BODYSHOP.
7. With `ip route 0.0.0.0 0.0.0.0 192.168.10.241` on R-BODYSHOP, everything works: `PC-LUCA` can reach the supplier too, because the `/24` route on the provider's box covers the body shop.
8. When you enter the command, a warning about the route without a gateway may appear: it is the one from 37.6. The line becomes `S 192.168.10.128/27 is directly connected, GigabitEthernet0/0/2`. If the ping works, it is thanks to proxy ARP on R-BODYSHOP; in `show ip arp` on R1, a line appears for `192.168.10.130` with the MAC address of R-BODYSHOP G0/0/0, the same MAC address as in the line for `.242`. If the ping stops working instead, the simulator is probably not doing proxy ARP: on Ethernet, this form depends entirely on the neighbor. Switch to the form with the next hop.

In Packet Tracer, a ping with `source` on a single line may be rejected. In that case, type only `ping` and press Enter: the extended ping asks you for the options one by one. When it asks for the source, type an **IP address** of the router, for example `192.168.10.161`, not the name of the interface. If `show ip route static` is not accepted, use `show ip route` and look at the `S` lines.

</details>

<a id="a-l37-02"></a>
**Activity · A-L37-02** · a version without instructions: the bakery's floating route

In Packet Tracer, build the Bianchi's Bakery network from 37.7 from scratch, with three ISR4331 routers (`R-BAKERY`, `FIBER`, `MODEM-4G`), a PC on the LAN (`192.168.50.10/24`, gateway `.1`), and a server `203.0.113.80/24` connected through a switch to both `FIBER` (G0/0/1 `203.0.113.1`) and `MODEM-4G` (G0/0/1 `203.0.113.2`); the server's gateway is `203.0.113.1`. The bakery's LAN is on G0/0/2 of `R-BAKERY`: remember the GLC-T module.

**Goal:** the PC reaches the server over the fiber; if you unplug the cable between `R-BAKERY` and `FIBER`, it reaches the server over 4G; when you plug the cable back in, traffic returns to the fiber. Check each state with `show ip route static` and with `tracert` from the PC.

Just one hint: in the lab there is no NAT, so **the way back too** needs its own routes, and its own floating route.

<details>
<summary>What to expect</summary>

- On `R-BAKERY`: `ip route 0.0.0.0 0.0.0.0 10.0.1.1` and `ip route 0.0.0.0 0.0.0.0 10.0.2.1 10`.
- On `MODEM-4G`: `ip route 192.168.50.0 255.255.255.0 10.0.2.2`.
- On `FIBER`: `ip route 192.168.50.0 255.255.255.0 10.0.1.2` and the floating return route `ip route 192.168.50.0 255.255.255.0 203.0.113.2 10`: when the link to the bakery goes down, the server's replies still arrive at `FIBER` (it is the server's gateway), which passes them to `MODEM-4G`. The next hop alone is enough, because `FIBER` has no default route that could keep the main route alive (37.6).
- Fiber working: `tracert` from the PC shows `192.168.50.1`, `10.0.1.1`, `203.0.113.80`. Cable unplugged: `192.168.50.1`, `10.0.2.1`, `203.0.113.80`, and the table shows `S* 0.0.0.0/0 [10/0] via 10.0.2.1`. When you plug the cable back in, traffic returns to the fiber as soon as the interface is `up` again.
- If you forgot the floating return route on `FIBER`, then with the cable unplugged `tracert` shows the first two hops, `192.168.50.1` and `10.0.2.1`, and then asterisks. `MODEM-4G` answers because it has its own route to the LAN; the server's replies, however, arrive at `FIBER`, which no longer has a route to the bakery. It is the forgotten return route again.

In real life, the provider's two routers would do NAT, and the return problem would not exist: the lab forces you to see it.

</details>

<a id="ct-l37-01"></a>
**Your turn · CT-L37-01** · the agency with a branch office

The Neri real estate agency (a fictional case) has a main office and a branch office.

| Router | Interface | Address | Toward |
| --- | --- | --- | --- |
| `R-MAIN` | G0/0/0 | `198.51.100.6/30` | provider's router `198.51.100.5` (Internet) |
| `R-MAIN` | G0/0/1 | `10.10.1.1/24` | main office LAN |
| `R-MAIN` | G0/0/2 | `10.10.255.1/30` | link to the branch |
| `R-BRANCH` | G0/0/0 | `10.10.255.2/30` | link to the main office |
| `R-BRANCH` | G0/0/1 | `10.10.2.1/24` | branch LAN |
| `R-BRANCH` | G0/0/2 | `10.10.3.2/30` | 4G router `10.10.3.1` (backup Internet) |

`R-MAIN` does NAT to the Internet for both LANs; the 4G router does NAT too. Write:

1. the static routes for `R-MAIN`;
2. the static routes for `R-BRANCH`, including a backup route to the Internet over 4G;
3. if the link between the main office and the branch goes down, can the branch still reach the Internet? And can it still reach the main office LAN?

<details>
<summary>Solution</summary>

1. `R-MAIN`: `ip route 0.0.0.0 0.0.0.0 198.51.100.5` and `ip route 10.10.2.0 255.255.255.0 10.10.255.2`.
2. `R-BRANCH`: `ip route 0.0.0.0 0.0.0.0 10.10.255.1` (the branch is a stub network: everything goes through the main office) and the floating route `ip route 0.0.0.0 0.0.0.0 10.10.3.1 10` (any distance greater than 1 is fine).
3. **The Internet, yes**: G0/0/0 goes down, the main default route leaves the table, and the floating route sends everything to the 4G router, which does NAT. **The main office LAN, no**: the packets for `10.10.1.0/24` follow the default route to 4G and end up on the Internet, where private addresses are not routed (L14). To connect the two LANs across the Internet you need a VPN, which you will see in L59.

**How to know you succeeded:** every route has its destination written as a network and a mask, the next hop is on a connected network, and no route out is without its return route.

</details>

---

<a id="l37_9"></a>
## 37.9 Explain it in your own words

<a id="e-l37-01"></a>
**Explain it in your own words · E-L37-01** · *open answer*

Luca asks you: “The garage's router knew the way to the body shop. So why couldn't Marta's PC reach me until you changed something on my router?” Answer him in 5–7 lines, without acronyms, using the words way out, way back, and road sign.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that every message needs a reply, so there are two trips;
- says that the garage's router had the sign for the way out, but the body shop's router did not have the sign for the way back;
- explains why the garage's router, on its own, seemed to work (it was speaking from an address that the body shop already knew).

**Example:** “Every message from Marta's PC waits for a reply from your PC: that makes two trips, the way out and the way back. The garage's router had the road sign to get to you, so the way out worked. Your PC answered and handed the reply to your router, but your router had no road sign for Marta's office, and it threw the reply away. When I tested from the garage's router, everything looked fine, because that router was speaking from its own end of the cable that joins the two sites, and your router knows that cable. I added just one road sign on your router: ‘everything that is not here goes to the garage’.”

</details>

---

<a id="l37_r2"></a>
## Summary

- Without a matching line in the table, a router **discards** the packet and normally sends an ICMP Destination Unreachable. It learns about networks that are not connected in one of two ways: from you, through **static** routes (`S`), or from a protocol.
- `ip route <network> <mask> {next hop | interface | interface next hop} [distance]`. The mask is in dotted decimal; the default distance is **1**.
- **Default:** `0.0.0.0 0.0.0.0`, the `S*` line, and `Gateway of last resort`. It is the natural solution for **stub networks**. On a router, you do not use `ip default-gateway`.
- **Network:** one specific network. **Host:** mask `255.255.255.255`, `/32`; it beats everything because it has the longest prefix. **Floating:** a higher distance than the main route; it enters the table only when the main route leaves it.
- With the **next hop**, the router does a **recursive lookup**; with only the **interface** on Ethernet, it sends an ARP request for every destination and depends on proxy ARP. On Ethernet: use the next hop, or both.
- A static route leaves the table if the interface it names goes down or if no line leads to the next hop anymore, but **not** if the fault is beyond the neighboring router. For a path that has a backup, the safest form is interface **and** next hop.
- **Way out and way back:** every router on the path must know the way back. To find a missing return route: `traceroute`, `ping … source …` from the router, and `show ip route` on the **other** router.
- The garage: R1 `0.0.0.0/0` → `.246` and `192.168.10.128/27` → `.242`; R-BODYSHOP `0.0.0.0/0` → `.241`; the provider's box `192.168.10.0/24` and `192.168.11.0/24` → `.245`.

---

<a id="l37_v"></a>
## 37.10 Lesson quiz

Twelve questions; the four before the last one review L34, L17, L21, and L20. Write down how sure you are, then check in section 37.11.

<a id="v-l37-01"></a>
### V-L37-01 · single choice

Which command creates a default route via `10.0.1.1` on a router?

- **A.** `ip default-gateway 10.0.1.1`
- **B.** `ip route 0.0.0.0 255.255.255.255 10.0.1.1`
- **C.** `ip route 0.0.0.0/0 10.0.1.1`
- **D.** `ip route 0.0.0.0 0.0.0.0 10.0.1.1`

<a id="v-l37-02"></a>
### V-L37-02 · read an output

In the line `S        192.168.10.128/27 [1/0] via 192.168.10.242`, what do the numbers in square brackets mean?

- **A.** The number of hops and the number of routes.
- **B.** The administrative distance and the metric.
- **C.** The metric and the administrative distance.
- **D.** The priority and the interface number.

<a id="v-l37-03"></a>
### V-L37-03 · true or false, with reasons

“A floating route appears in the routing table with its high distance, ready to take over: that is why `show ip route` shows two default routes.”

<a id="v-l37-04"></a>
### V-L37-04 · scenario

To “tidy things up”, the provider replaces the route `192.168.10.0/24` → `.245` on its box with four precise routes: `192.168.10.0/25`, `192.168.10.160/27`, `192.168.10.192/28`, and `192.168.10.208/28`, all via `.245`. On Monday, who is left without Internet access? Why?

<a id="v-l37-05"></a>
### V-L37-05 · calculation

Write a host route on `R-BODYSHOP` to the shop server, through R1. Is it really needed in today's configuration?

<a id="v-l37-06"></a>
### V-L37-06 · find the mistake

R1 has these lines:

```
ip route 0.0.0.0 0.0.0.0 192.168.10.246
ip route 192.168.10.128 255.255.255.240 192.168.10.242
```

R-BODYSHOP has its default route via `.241`. From Marta's PC, Luca's PC (`.130`) answers, but the body shop's new printer, `192.168.10.150`, does not. Find the mistake and write the correct line.

<a id="v-l37-07"></a>
### V-L37-07 · put in order

Put in order what R1 does to forward a packet to `192.168.10.130`, with the route `ip route 192.168.10.128 255.255.255.224 192.168.10.242`.

- **A.** It looks up `192.168.10.242` in the table and finds the connected network on G0/0/2.
- **B.** It sends the frame out G0/0/2, with the MAC address of R-BODYSHOP as the destination.
- **C.** It looks up `192.168.10.130` in the table and finds the line `192.168.10.128/27` via `.242`.
- **D.** It finds the MAC address of `.242` in the ARP table, or asks for it with ARP.

<a id="v-l37-08"></a>
### V-L37-08 · review L34 · single choice

A router learns `172.16.3.0/24` from OSPF and also has `ip route 172.16.3.0 255.255.255.0 10.0.13.1 130`. Which route does it put in the table?

- **A.** The static route, because static routes always beat routing protocols.
- **B.** Both, and it splits the traffic between them.
- **C.** The OSPF route, because 110 is less than 130.
- **D.** The static route, because 130 is greater than 110.

<a id="v-l37-09"></a>
### V-L37-09 · review L17 · calculation

After the migration, the transit link uses `192.168.10.244/30` from the free block `.244`–`.255` in the L17 plan. Which addresses are still free, and which network, with which prefix, contains them all?

<a id="v-l37-10"></a>
### V-L37-10 · review L21 · single choice

A `tracert` shows the first hop with its times and then only asterisks to the end. What can you conclude for certain?

- **A.** The router at the second hop is off.
- **B.** The destination blocks pings, but the path is fine.
- **C.** The first router does not have a route to the destination.
- **D.** After the first hop, the replies do not arrive: the cause may be a fault or a filter, on the way out or on the way back.

<a id="v-l37-11"></a>
### V-L37-11 · review L20 · single choice

A packet from Marta's PC (`192.168.10.175`) to Luca's PC (`192.168.10.130`) leaves R1 through G0/0/2. Which addresses does the frame carry?

- **A.** Destination MAC of Luca's PC; destination IP `192.168.10.130`.
- **B.** Destination MAC of R-BODYSHOP G0/0/0; destination IP `192.168.10.242`.
- **C.** Destination MAC of R-BODYSHOP G0/0/0; destination IP `192.168.10.130`.
- **D.** Broadcast destination MAC; destination IP `192.168.10.130`.

<a id="v-l37-12"></a>
### V-L37-12 · open answer

Why did you put a single default route on `R-BODYSHOP` instead of one route for each of the garage's networks? In what future situation would this choice no longer be enough?

---

<a id="l37_s"></a>
## 37.11 Explained solutions

<a id="s-v-l37-01"></a>
### Solution V-L37-01

**Correct answer: D.**

- **A.** `ip default-gateway` works on switches, or on routers with routing turned off: on a router that is routing, it has no effect.
- **B.** The mask `255.255.255.255` means a single address, `0.0.0.0`: it is not a default route.
- **C.** The IPv4 command does not accept slash notation.
- **D.** Correct: network `0.0.0.0`, mask `0.0.0.0`.

Reread [37.3](#l37_3).

<a id="s-v-l37-02"></a>
### Solution V-L37-02

**Correct answer: B.**

- **A.** Hops do not appear in a static route.
- **B.** Correct: `[administrative distance/metric]`. For a static route, 1 and 0.
- **C.** This is the reverse order.
- **D.** These fields do not exist in the line.

Reread [37.3](#l37_3).

<a id="s-v-l37-03"></a>
### Solution V-L37-03

**False.** For the same destination, only the route with the lowest distance enters the table. The floating route stays **only in the configuration** (you can see it with `show running-config`) and enters the table when the main route leaves it. Reread [37.7](#l37_7).

<a id="s-v-l37-04"></a>
### Solution V-L37-04

The **body shop** (`192.168.10.128/27`) and the **management** network (`192.168.10.224/28`) have no Internet: none of the four new routes contains them. The voice and camera networks still work, because the route `192.168.11.0/24` is still there. The requests from the body shop and from management do go out (R1 and R-BODYSHOP have their default routes), but the replies reach the provider's box, which no longer has a line that contains those addresses and sends them back toward the Internet. It is the forgotten return route. A single `/24` was simpler **and** more complete. Reread [37.4](#l37_4).

<a id="s-v-l37-05"></a>
### Solution V-L37-05

`ip route 192.168.10.170 255.255.255.255 192.168.10.241`. **It is not needed:** the default route on R-BODYSHOP already sends R1 everything that is not at the body shop, including traffic for the server. A host route makes sense when that single address must follow a **different** path from the others, like the bakery's cash register. Reread [37.7](#l37_7).

<a id="s-v-l37-06"></a>
### Solution V-L37-06

The mask is wrong: `255.255.255.240` is a `/28`, which goes from `.128` to `.143`. Luca's PC, `.130`, is inside it; the printer, `.150`, is not, and for the printer R1 uses the default route to the provider's box. The correct line, after you remove the wrong one with `no ip route 192.168.10.128 255.255.255.240 192.168.10.242`:

```
ip route 192.168.10.128 255.255.255.224 192.168.10.242
```

Reread Q-L37-01 in [37.2](#l37_2).

<a id="s-v-l37-07"></a>
### Solution V-L37-07

**Correct order: C, A, D, B.** First the destination (longest prefix), then the recursive lookup of the next hop, then the MAC address of the next hop, and finally the frame. Reread [37.6](#l37_6).

<a id="s-v-l37-08"></a>
### Solution V-L37-08

**Correct answer: C.**

- **A.** Static routes win only because their default distance (1) is low; here it has been raised to 130.
- **B.** With different distances, traffic is not split: only the best route enters the table.
- **C.** Correct: the lowest distance wins, OSPF 110. The static route is a floating route, waiting for OSPF to lose the network.
- **D.** This is the rule turned upside down: it is the **lowest** distance that counts.

Reread [34.5 in L34](L34_router_decide.md#l34_5).

<a id="s-v-l37-09"></a>
### Solution V-L37-09

The addresses from **`.248` to `.255`** are still free: 8 addresses, that is, the network **`192.168.10.248/29`**. The transit `/30` took `.244`–`.247`, 4 of the 12 free addresses in L17; the other 8 form the `/29`. Reread [17.4 in L17](L17_subnetting_3.md#l17_4).

<a id="s-v-l37-10"></a>
### Solution V-L37-10

**Correct answer: D.**

- **A.** Possible, but not certain: it could be on, with no route for its reply.
- **B.** If the destination were the only problem, at least the routers in between would answer.
- **C.** Without a matching line, the first router would normally send a Destination Unreachable, and `tracert` would show it instead of the asterisks.
- **D.** Correct: traceroute sees only the replies; it cannot tell the way out from the way back.

Reread [21.4 in L21](L21_icmp_ping_traceroute.md#l21_4) and ES-L37-01.

<a id="s-v-l37-11"></a>
### Solution V-L37-11

**Correct answer: C.**

- **A.** Luca's PC is not on the `.240/30` link: the frame goes to the neighboring router.
- **B.** The destination IP does not change here (only NAT would change it): it is still the address of Luca's PC.
- **C.** Correct: the MAC address changes at every hop (now it is the next hop's), while the IP address is still the final one.
- **D.** Broadcast is used for the ARP request, not for the data.

Reread [20.5 in L20](L20_arp.md#l20_5).

<a id="s-v-l37-12"></a>
### Solution V-L37-12

The body shop is a **stub network**: any destination that is not its own LAN is beyond the link to the garage. A default route says exactly this, in one line, and does not need to change when the garage adds networks. It would no longer be enough if the body shop had **a second way out**: for example, a backup link or its own Internet line. Then you would have to decide which networks go which way (network routes, floating routes) or move to a dynamic protocol such as OSPF (L39). Reread [37.5](#l37_5).

---

<a id="l37_k"></a>
## 37.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L37-01 | Syntax of an IPv4 static route? | `ip route <network> <mask> {next hop \| interface \| interface next hop} [distance]` |
| K-L37-02 | IPv4 default route? | `ip route 0.0.0.0 0.0.0.0 <next hop>`; in the table, `S*` and `Gateway of last resort` |
| K-L37-03 | IPv4 host route? | Mask `255.255.255.255` (`/32`): a single address |
| K-L37-04 | What is a floating route? | A static route with a higher distance than the main one: it enters the table only if the main one leaves it |
| K-L37-05 | Default distance of a static route? And of OSPF? | 1; 110 |
| K-L37-06 | What does `[1/0]` mean? | Administrative distance 1, metric 0 |
| K-L37-07 | What is a recursive lookup? | Looking up the next hop in the table too, to find the exit interface |
| K-L37-08 | Why avoid using only the exit interface on Ethernet? | ARP for every destination, dependence on proxy ARP |
| K-L37-09 | When does a static route leave the table? | If the interface it names goes down, or no line leads to the next hop anymore; not for faults beyond the neighbor |
| K-L37-10 | Ping from R1 works, but not from the PC: first suspect? | The return route to the PC's network is missing on another router |

---

<a id="l37_f"></a>
## Lesson sources

- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x* (chapter on IPv4 static routes: next hop, exit interface, floating) and *Cisco IOS IP Routing: Protocol-Independent Command Reference* (`ip route`, `show ip route`).
- Cisco, technical document 118263, *Configure a Next Hop IP Address for Static Routes* (a route that stays in the table because of recursion, the form with interface and next hop), accessed December 20, 2026.
- Cisco, technical document *Understand Administrative Distance* (document 15986) (default values: connected 0, static 1, OSPF 110).
- F. Baker (ed.), *Requirements for IP Version 4 Routers*, RFC 1812, 1995 (forwarding, route selection, ICMP messages generated by routers).
- J. Postel, *Internet Control Message Protocol*, RFC 792, 1981 (Destination Unreachable, Time Exceeded).
- Cisco Networking Academy, *Packet Tracer* activities 6.2.2.4 *Configuring IPv4 Static and Default Routes* (the form with interface and next hop is not available in the simulator) and 6.4.3.4 *Configuring a Floating Static Route* (the backup takes over), copies from the Technical University of Sofia: <https://cisco.tu-sofia.bg/wp-content/uploads/courses/CCNA2/course/files/6.2.2.4%20Packet%20Tracer%20-%20Configuring%20IPv4%20Static%20and%20Default%20Routes%20Instructions.pdf>, <https://cisco.tu-sofia.bg/wp-content/uploads/courses/CCNA2/course/files/6.4.3.4%20Packet%20Tracer%20-%20Configuring%20a%20Floating%20Static%20Route%20Instructions.pdf>. Cisco Packet Tracer, online help, frequently asked questions: <https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm>.
- Cisco Networking Academy, Packet Tracer online help, list of commands for the 4331 (`show ip route static`, `ip proxy-arp`; for `ping` it does not list the form with `source`): <https://tutorials.ptnetacad.net/help/default/commandReference/4331_universal_security_16.6.4.html>. The frequently asked questions say that in the extended ping the source is an IP address of the device.
- Cisco, official exam topics for 200-301 v2.0: objective 3.2.a–d.

Bianchi's Bakery, the bike shop, and the Neri real estate agency are **fictional** cases. The times in the outputs are examples. The exact text of IOS and Windows messages may vary slightly between versions.

---

[← Lesson 36 · Inter-VLAN routing](L36_inter_vlan.md) · [Contents](../README.md#contents) · [Lesson 38 · IPv6 static routes →](L38_statiche_ipv6.md)
