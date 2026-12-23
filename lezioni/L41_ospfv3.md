<a id="l41"></a>
# Lesson 41 · OSPFv3 for IPv6

*Part V · Finding the way*

| | |
| --- | --- |
| **Time** | About an hour and a half. The natural break is after section 41.4. |
| **You need** | Your notebook and Packet Tracer, with the file you saved in L40, `L40_ospf_punto_punto.pkt`. |
| **Before this lesson** | [L38 IPv6 static routes](L38_statiche_ipv6.md#l38) (link-local next hops, `ipv6 unicast-routing`) and [L40 OSPFv2: point-to-point and broadcast](L40_ospf_reti.md#l40) (states, DR and BDR, requirements). |
| **CCNA v2.0 exam** | 3.3: the same skills as in L39 and L40 (adjacencies, point-to-point, broadcast, router ID), applied to single-area OSPFv3. |

**By the end of this lesson, you will be able to:**

1. say what **stays the same** and what **changes** between OSPFv2 and OSPFv3;
2. explain why OSPFv3 neighbors talk to each other using **link-local** addresses, and what this means for the routing table;
3. configure OSPFv3 in area 0 with `ipv6 router ospf` and `ipv6 ospf 1 area 0`;
4. predict when you must set the **router ID** by hand;
5. verify and diagnose with `show ipv6 ospf neighbor`, `show ipv6 route ospf`, and `show ipv6 ospf interface brief`.

---

<a id="l41_1"></a>
## 41.1 Today's problem: what about IPv6?

For a few days now, the garage and the body shop have been exchanging routes with OSPF. But the technician opens the configuration of R1 and points to a line you know well, because you wrote it yourself in L38:

```
ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2
```

“For IPv4, the routers manage on their own. For IPv6, we are still putting up road signs by hand,” the technician says. “When the third site opens, are we going to rewrite all the IPv6 static routes?”

Marta, who is walking by with a coffee, has a more direct question:

> “But didn't you already turn OSPF on? Can't it carry those other addresses around too, the long ones?”

It is a good question. The OSPF you configured in L39 is **version 2**, and its messages only have room for IPv4 addresses. For IPv6 there is **version 3**, **OSPFv3**: the same logic, with redesigned messages. The good news is that almost everything you know still applies. Today you learn the few things that change.

<a id="l41_p"></a>
### Take a guess

<a id="p-l41-01"></a>
**Take a guess · P-L41-01** · *prediction*

Two OSPFv3 routers send each other Hellos on the link that connects them. Which address do they use as the **source** of those packets?

- **A.** Their global IPv6 address on the link.
- **B.** Their **link-local** address on the link.
- **C.** Their IPv4 address, because OSPF was created for IPv4.
- **D.** The router ID, for example `1.1.1.1`.

<a id="p-l41-02"></a>
**Take a guess · P-L41-02** · *prediction*

A router has **only** IPv6 addresses, with no IPv4 on any interface. You turn on OSPFv3 without typing `router-id`. What happens?

- **A.** The highest IPv6 address becomes the router ID.
- **B.** The router ID is derived from the MAC address.
- **C.** OSPFv3 cannot choose a router ID and does not work until you configure one.
- **D.** OSPFv3 does not need a router ID.

The answers will come in sections 41.3 and 41.5.

<a id="l41_r"></a>
### What you need to know already

<a id="r-l41-01"></a>
**Quick check · R-L41-01**

In a router's IPv6 table, why must a route with next hop `fe80::1` also show the interface?

<details>
<summary>Feedback</summary>

Because a link-local address is valid **only on its own link**: the same `fe80::1` can exist on several of the router's links. Without the interface, the next hop is ambiguous. Reread [38.4 in L38](L38_statiche_ipv6.md#l38_4).

</details>

<a id="r-l41-02"></a>
**Quick check · R-L41-02**

Which parameters must match for two OSPFv2 routers to become adjacent? Name at least four.

<details>
<summary>Feedback</summary>

Area, subnet (and mask on broadcast segments), Hello and dead intervals, authentication, MTU. The router IDs, on the other hand, must be **different**. Reread [40.6 in L40](L40_ospf_reti.md#l40_6).

</details>

<a id="r-l41-03"></a>
**Quick check · R-L41-03**

Which global command does a Cisco router need before it forwards IPv6 packets?

<details>
<summary>Feedback</summary>

`ipv6 unicast-routing`. Without it, the router has its addresses but does not act as an IPv6 router. Reread [38.2 in L38](L38_statiche_ipv6.md#l38_2).

</details>

---

<a id="l41_2"></a>
## 41.2 What stays the same

Almost everything. If you close your eyes and think back to L39 and L40, you will find all of this in OSPFv3 too:

- routers that introduce themselves with **Hellos**, every **10** seconds, with a dead interval of **40**;
- the same **states**, from Down to Full, and the same five packet types;
- an **LSDB** that is identical throughout the area, and the **SPF** algorithm that uses it to calculate the paths;
- the **cost** = reference ÷ bandwidth, with the same default reference of 100 Mbit/s and the same flaws;
- the **broadcast** network type (with a DR and a BDR, and the same election rules) and the **point-to-point** network type;
- the **areas**, with area 0 as the backbone;
- the administrative distance of **110**;
- transport directly inside IP, with protocol number **89** (in IPv6 you find it in the *Next Header* field).

If you can diagnose an OSPFv2 adjacency, you already know nine-tenths of what you need to diagnose an OSPFv3 adjacency.

---

<a id="l41_3"></a>
## 41.3 What changes

### Neighbors talk using link-local addresses

Here is the answer to **P-L41-01**: it is **B**. Hellos leave from the interface's **link-local** address and go to the multicast address **`ff02::5`**, “all OSPF routers” on the link. (The DR and BDR also listen on `ff02::6`, just like `224.0.0.6` in IPv4.)

It makes sense: Hellos never leave the link, and the link-local address is the one address that **every** IPv6 interface is sure to have. The global address (**A**) may not even be there: remember the transit link to the provider's box in L38, where R1 has only `fe80::2`? IPv4 (**C**) has nothing to do with it: OSPFv3 messages travel in IPv6 packets. And the router ID (**D**) is a name written **inside** the message, not an address to send from.

Two important things follow.

1. **Next hops are link-local.** The routes learned from OSPFv3 have the neighbor's `fe80::…` address as their next hop, always together with the interface.
2. **Neighbors do not need the same prefix.** In OSPFv2, two interfaces on different subnets do not become neighbors. In OSPFv3 that check does not exist: two routers with different global prefixes on the same link, or even with no global prefixes at all, still become adjacent.

### You turn it on only on the interface

In OSPFv2 you had two ways: the `network` command with the wildcard mask, or `ip ospf 1 area 0` on the interface. In OSPFv3 **there is no `network` command**: you go to the interface and type `ipv6 ospf 1 area 0`. No wildcard mask, and one less thing to get wrong.

### The router ID is still 32 bits

This is the detail that surprises people: even in an all-IPv6 world, the OSPFv3 router ID is a **32-bit** number written like `1.1.1.1`. In 41.5 you will see the consequence.

### LSAs are organized differently

In OSPFv2, type 1 and type 2 LSAs contain both the shape of the network (“I am connected to these routers”) and the addresses. OSPFv3 separates the two: type 1 and type 2 LSAs describe **only the shape**, and the IPv6 prefixes travel in a separate LSA, the *Intra-Area Prefix LSA* (type 9). Another new LSA, the *Link LSA* (type 8), tells the neighbors the router's link-local address and the prefixes on the link, and it never leaves that link. For the exam, the idea is enough: the map on one side, the addresses on the other.

<a id="t-l41-01"></a>
**Table 41.1 · T-L41-01** · OSPFv2 and OSPFv3 compared

| | OSPFv2 | OSPFv3 |
| --- | --- | --- |
| Carries routes for | IPv4 | IPv6 |
| Standard | RFC 2328 | RFC 5340 |
| Source of the messages | the interface's IPv4 address | the interface's **link-local** address |
| “All OSPF routers” | `224.0.0.5` | `ff02::5` |
| “DR and BDR” | `224.0.0.6` | `ff02::6` |
| Creating the process | `router ospf 1` | `ipv6 router ospf 1` |
| Turning it on for the interfaces | `network …` or `ip ospf 1 area 0` | **only** `ipv6 ospf 1 area 0` |
| Same subnet between neighbors | required | not required |
| Router ID | 32 bits | 32 bits; **by hand** if there is no IPv4 at all |
| Next hop in the routes | the neighbor's IPv4 address | the neighbor's **link-local** address, with the interface |
| Authentication | in the protocol (password or hash) | left to IPsec, or to a more recent extension |
| Hello and dead intervals, cost, SPF, DR and BDR, states, AD 110 | as in L39 and L40 | **identical** |

<a id="f-l41-01"></a>
**Figure 41.1**

![Two separate conversations travel between two routers: OSPFv2, with IPv4 addresses and multicast 224.0.0.5, and OSPFv3, with link-local addresses and multicast ff02::5. Each one fills its own database; if one stops, the other carries on.](../figure/L41/F-L41-01.svg)

The same link, two conversations: OSPFv2 Hellos go from the IPv4 addresses to 224.0.0.5, and OSPFv3 Hellos go from the link-local addresses to ff02::5. The two protocols exchange nothing with each other.

### Two processes, side by side

OSPFv2 and OSPFv3 on the same router are **two separate protocols**: two processes, two neighbor tables, two databases, two calculations. They do not help each other, and they do not get in each other's way. If the IPv4 adjacency goes down because of a mistake in the OSPFv2 configuration, the IPv6 adjacency stays up, and vice versa. The cost reference and the passive interfaces must also be set **twice**.

> **Under the hood · `router ospfv3`.** IOS XE also has a newer form, `router ospfv3 1`, which uses *address families* to carry IPv4 and IPv6 routes under the same configuration; on the interface you type `ospfv3 1 ipv6 area 0`, and you verify with `show ospfv3 neighbor`. Here we use the classic form, `ipv6 router ospf`, which is the one in Packet Tracer. If you come across the other one in a real configuration, the reasoning is the same.

<a id="q-l41-01"></a>
**Stop and try · Q-L41-01** · *multiple choice (more than one correct answer)*

Which statements about OSPFv3 are true? Select all the correct answers.

- **A.** Hellos go to `ff02::5`.
- **B.** You enable it with the `network` command and an IPv6 prefix.
- **C.** The router ID is a 32-bit number.
- **D.** Two neighbors must have global addresses in the same prefix.
- **E.** On a broadcast segment, a DR and a BDR are elected.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct: it is the counterpart of `224.0.0.5`.
- **B.** In OSPFv3 `network` does not exist: you configure the interface.
- **C.** Correct, even though the networks are IPv6.
- **D.** Link-local addresses are enough; the global prefixes can be different or missing.
- **E.** Correct: the same rules as in L40.

</details>

---

<a id="l41_4"></a>
## 41.4 OSPFv3 at the garage

The job is short: the routers already forward IPv6 (`ipv6 unicast-routing` has been on in both since L38), and the addresses are in place. Remember the map of the link: R1 has `2001:db8:4f2a:10f0::1` and `fe80::1`, and R-BODYSHOP has `…10f0::2` and `fe80::2`.

**On R1**, first the process, then the interfaces:

```
R1-GARAGE(config)# ipv6 router ospf 1
R1-GARAGE(config-rtr)# router-id 1.1.1.1
R1-GARAGE(config-rtr)# passive-interface default
R1-GARAGE(config-rtr)# no passive-interface GigabitEthernet0/0/2
R1-GARAGE(config-rtr)# default-information originate
R1-GARAGE(config-rtr)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/2
R1-GARAGE(config-if)# ipv6 ospf 1 area 0
R1-GARAGE(config-if)# ipv6 ospf network point-to-point
R1-GARAGE(config-if)# interface GigabitEthernet0/0/1.10
R1-GARAGE(config-subif)# ipv6 ospf 1 area 0
```

Notice the prompt of the process, `(config-rtr)#`, which is different from OSPFv2's `(config-router)#`. You repeat the last line on the other subinterfaces that have an IPv6 address: `.20`, `.30`, `.40`, `.50`, and `.99`. VLAN 60, the one for the cameras, has no IPv6, so there is nothing to do there. And the transit link on G0/0/0? You do not put it into OSPFv3: the provider's box does not speak it, and there is no global prefix there to advertise.

The commands `passive-interface` and `default-information originate` and the point-to-point type do exactly what they did in L39 and L40. The default route to advertise is there: it is the static `::/0` toward the provider's box that you wrote in L38.

The process ID `1` is the same number as in OSPFv2 only to make reading easier: they are two different processes, and you could have used another number. The same goes for the router ID: reusing `1.1.1.1` causes no conflict, and anyone who reads the outputs recognizes the router at once.

**On R-BODYSHOP:**

```
R-BODYSHOP(config)# ipv6 router ospf 1
R-BODYSHOP(config-rtr)# router-id 2.2.2.2
R-BODYSHOP(config-rtr)# passive-interface GigabitEthernet0/0/1
R-BODYSHOP(config-rtr)# exit
R-BODYSHOP(config)# interface GigabitEthernet0/0/0
R-BODYSHOP(config-if)# ipv6 ospf 1 area 0
R-BODYSHOP(config-if)# ipv6 ospf network point-to-point
R-BODYSHOP(config-if)# interface GigabitEthernet0/0/1
R-BODYSHOP(config-if)# ipv6 ospf 1 area 0
```

After a few seconds, the log announces the adjacency. This time the protocol name is `OSPFv3`:

```
%OSPFv3-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/0/0 from LOADING to FULL, Loading Done
```

You won't fall into the trap from L39 again: as long as the static routes are in place, the OSPF routes to the same destinations stay out of the table (AD 1 versus 110). You remove the static routes **after** you have seen the FULL adjacency:

```
R1-GARAGE(config)# no ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2
R-BODYSHOP(config)# no ipv6 route ::/0 2001:db8:4f2a:10f0::1
```

R1's default route toward the provider's box, on the other hand, **stays**.

### Verifying

```
R1-GARAGE# show ipv6 ospf neighbor

            OSPFv3 Router with ID (1.1.1.1) (Process ID 1)

Neighbor ID     Pri   State           Dead Time   Interface ID    Interface
2.2.2.2           0   FULL/  -        00:00:36    5               GigabitEthernet0/0/2
```

Compare it with the output in L40: the *Address* column is gone, and in its place there is **Interface ID**, a number the neighbor uses to identify its own interface (it changes from one device to another, and you hardly ever need it). To see the neighbor's address, you ask for the details:

```
R1-GARAGE# show ipv6 ospf neighbor detail
…
 Neighbor 2.2.2.2
    In the area 0 via interface GigabitEthernet0/0/2
    Neighbor: interface-id 5, link-local address FE80::2
    Neighbor priority is 0, State is FULL, 6 state changes
    …
```

There it is, the link-local address of R-BODYSHOP. And on the other side, the routes:

```
R-BODYSHOP# show ipv6 route ospf
IPv6 Routing Table - default - 12 entries
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
       …
       O - OSPF Intra, OI - OSPF Inter, OE1 - OSPF ext 1, OE2 - OSPF ext 2
       …
OE2 ::/0 [110/1], tag 1
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1010::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1020::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1030::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1040::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1050::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1070::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
```

Six networks, one for each VLAN with IPv6, all with a cost of 2 (R-BODYSHOP's exit interface plus R1's interface), and the default route **`OE2`**: it is the `O*E2` from L39 written the IPv6 way, without the asterisk (`tag 1` is a label that comes with external routes: you can ignore it). They all have the same next hop: `FE80::1`, R1's link-local address **on that link**. The 12 entries in the heading count the whole table: these seven, the two `C` and two `L` entries for the interfaces, and `FF00::/8`.

The technician checks, saves the configurations, and writes in the network notebook: “OSPFv3 area 0, same router IDs as OSPFv2; IPv6 static routes between the sites removed”. And Marta has her answer: OSPF can carry the long addresses too, but it took the right version.

<a id="q-l41-02"></a>
**Stop and try · Q-L41-02** · *read an output*

On R-BODYSHOP you read:

```
O   2001:DB8:4F2A:1010::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
```

Who is `FE80::1`?

- **A.** R-BODYSHOP itself, which does have `fe80::1` on its LAN.
- **B.** The segment's DR, chosen with a reserved address.
- **C.** The provider's box, the way out to the Internet.
- **D.** R1-GARAGE, on the link between the two sites.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** It is true that R-BODYSHOP has `fe80::1`, but on G0/0/1. Here the interface is G0/0/0.
- **B.** On a point-to-point link there is no DR, and no address is reserved for the DR.
- **C.** The provider's box also has `fe80::1`, but on the transit link with R1: R-BODYSHOP cannot see it.
- **D.** Correct: the interface G0/0/0 tells you which link we are talking about, and there `fe80::1` is R1.

</details>

> **Break.** If you need one, stop here. When you come back, answer these: why don't OSPFv3 neighbors need a prefix in common? Which OSPFv2 command does not exist in OSPFv3?

---

<a id="l41_5"></a>
## 41.5 The router ID when there is no IPv4

OSPFv3 chooses the router ID in the **same order** as OSPFv2 (L39): the `router-id` command; then the highest **IPv4** address on an active loopback; then the highest **IPv4** address on another active interface. You read that right: it looks for **IPv4** addresses, because it needs 32 bits.

Here is the answer to **P-L41-02**: it is **C**. On a router with no IPv4 address at all, the search finds nothing, and the router says so with a message like this:

```
R-NEW(config)# ipv6 router ospf 1
%OSPFv3-4-NORTRID: Process OSPFv3-1-IPv6 could not pick a router-id, please configure manually
```

The wording changes from version to version, but the meaning is always “I have no router ID, configure one yourself”.

The process exists in the configuration, but it sends no Hellos and forms no neighbors until you type `router-id`. An IPv6 address (**A**) has 128 bits and cannot fit in a 32-bit number; the MAC address (**B**) has 48, and its role is a different one: building the interface identifier (L19). And a router ID is certainly needed (**D**): it is the name each router signs its LSAs with.

In our network, R1 and R-BODYSHOP also have IPv4, so each would have chosen a router ID on its own. But always writing it is the good habit: the name is easy to read, it does not change when the addresses change, and the configuration will still work on the day IPv4 is gone.

If you change the router ID of a process that is already running, what you already know applies: it needs a restart, here with `clear ipv6 ospf process`.

> **Common mistake · `ip` and `ipv6`.** The two processes are separate in the commands too. `clear ip ospf process` restarts only OSPFv2, and `show ip ospf neighbor` shows only the OSPFv2 neighbors. If you look for an IPv6 neighbor in the wrong output, you will conclude that it is not there. When in doubt, look at the word after `show`.

<a id="q-l41-03"></a>
**Stop and try · Q-L41-03** · *single choice*

A router has an active loopback with only the address `2001:db8::9/128`, and an active interface with `192.0.2.14/24` and `2001:db8:0:a::1/64`. There is no `router-id`. Which router ID does OSPFv3 use?

- **A.** None: with IPv6 you must always set it by hand.
- **B.** `2001:db8::9`
- **C.** `192.0.2.14`
- **D.** `0.0.0.9`

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** It is required only if there is **no** active IPv4 address. Here there is one.
- **B.** It is the loopback, but it has only IPv6: a router ID has 32 bits, not 128.
- **C.** Correct: no loopback has an IPv4 address, so the choice moves on to the other active interfaces.
- **D.** IOS does not build the router ID from an IPv6 address.

</details>

---

<a id="l41_6"></a>
## 41.6 Separate costs, different paths

The fact that the two processes are independent has a curious effect, which you will see for yourself in the lab.

<a id="es-l41-01"></a>
**Worked example · ES-L41-01** · the same destination, two paths

In the triangle from L39, the R1–R3 link is declared as 100 Mbit/s (`bandwidth 100000`), and in **OSPFv2** you set `auto-cost reference-bandwidth 10000` on all the routers. Now you turn on OSPFv3 without touching its reference. From R1, which path does traffic take to R3's LAN?

| | Cost of R1 G0/0/0 (100 Mbit/s) | Cost of the gigabit ports | Direct path | Through the body shop | Winner |
| --- | --- | --- | --- | --- | --- |
| IPv4 (OSPFv2, reference 10,000) | 100 | 10 | 100 + 10 = 110 | 10 + 10 + 10 = 30 | the body shop, cost **30** |
| IPv6 (OSPFv3, default reference 100) | 1 | 1 | 1 + 1 = 2 | 1 + 1 + 1 = 3 | the direct path, cost **2** |

Same cables, same destination, two different paths: IPv4 avoids the slow line, and IPv6 uses it. Neither of them is wrong: they calculate with different references. The fix is to give OSPFv3 the **same** reference, on all the routers:

```
R1-GARAGE(config)# ipv6 router ospf 1
R1-GARAGE(config-rtr)# auto-cost reference-bandwidth 10000
```

Now IPv6 also goes through the body shop, at cost 30.

**The reasoning in brief:** the interface has a single `bandwidth` value, and it applies to everyone; the **reference** belongs to the process and must be set in each one. If you need to change the cost by hand on an interface, there are two commands for that too: `ip ospf cost` and `ipv6 ospf cost`.

<a id="q-l41-04"></a>
**Stop and try · Q-L41-04** · *true or false, with reasons*

“I set `auto-cost reference-bandwidth 10000` in `router ospf 1` on all the routers, so the OSPFv3 costs are fine too.”

<details>
<summary>Feedback</summary>

**False.** The reference applies only to the process in which it is written. OSPFv3 keeps using 100 Mbit/s until you change it in `ipv6 router ospf 1`, on all the routers.

</details>

<a id="cg-l41-01"></a>
**Guided case · CG-L41-01** · OSPFv3 on R3-LAB

`R3-LAB` has G0/0/0 toward R1, G0/0/1 toward R-BODYSHOP, and G0/0/2 toward its LAN. The IPv6 addresses are already there. Complete the configuration.

1. Turn on IPv6 routing: `____________________`
2. Create the process: `______ router ospf 1`
3. Give it its name: `router-id ________`
4. No Hellos on the LAN: `____________________ GigabitEthernet0/0/2`
5. On **which** interfaces must you type `ipv6 ospf 1 area 0`? ________
6. If you forget the command on G0/0/2, do the neighbors still come up? And what are the other routers missing?

<details>
<summary>Feedback</summary>

1. `ipv6 unicast-routing`
2. `ipv6`
3. `3.3.3.3`
4. `passive-interface`
5. On **all three**: on the LAN too, which is passive but must be advertised.
6. Yes, the neighbors come up: they depend on G0/0/0 and G0/0/1. But the prefix of R3's LAN does not enter OSPFv3, and the other routers **do not know about it**. It is the classic “everything is FULL, but the ping fails” mistake.

</details>

---

<a id="l41_7"></a>
## 41.7 When the adjacency does not come up

The method is the one from L40. Only a few items on the list change.

<a id="t-l41-02"></a>
**Table 41.2 · T-L41-02** · symptoms and causes in OSPFv3

| Symptom | Where to look | Typical cause |
| --- | --- | --- |
| No neighbors, and a message asking you to configure the router ID (for example `NORTRID`) | the log, `show running-config` | router with no IPv4 and no `router-id` |
| No neighbors, usually no message | `show ipv6 ospf interface` on **both** sides | `ipv6 ospf 1 area 0` missing on the interface, passive interface, different timers |
| No neighbors, often a log message about a wrong area (*incorrect area*) | the log, `show ipv6 ospf interface brief` on **both** sides | different areas at the two ends |
| Neighbor stuck in EXSTART/EXCHANGE | `show ipv6 interface` | different IPv6 MTU |
| Neighbor FULL, one network missing | `show ipv6 ospf interface brief` on the router that **has** the network | OSPFv3 not active on the LAN |
| Neighbor FULL, the route in the table is `S` and not `O` | `show ipv6 route` | a static route with AD 1 for the same prefix |
| `ipv6 router ospf 1` is rejected | the error message, `show running-config` | `ipv6 unicast-routing` is off: you must turn it on before OSPFv3 |
| Routes are fine, but the hosts cannot communicate | the hosts' address and gateway | hosts with no gateway, or with a wrong prefix |

One item **disappears** compared with L40: different prefixes at the two ends. In OSPFv3 they do not prevent the adjacency.

```
R1-GARAGE# show ipv6 ospf interface brief
Interface    PID   Area            Intf ID    Cost  State Nbrs F/C
Gi0/0/2      1     0               7          1     P2P   1/1
Gi0/0/1.10   1     0               12         1     DR    0/0
…
```

Here too a number, the *Intf ID*, takes the place of the address. The useful columns are the others: area, cost, state, neighbors.

<a id="q-l41-05"></a>
**Stop and try · Q-L41-05** · *single choice*

By mistake, two directly connected OSPFv3 routers have `2001:db8:0:a::1/64` on one side and `2001:db8:0:b::2/64` on the other. Link-local addresses, area, and timers are fine. What happens?

- **A.** The adjacency comes up normally.
- **B.** The two routers do not see each other, as in OSPFv2.
- **C.** The two routers get stuck in EXSTART.
- **D.** The two routers get stuck in 2-WAY.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: Hellos use link-local addresses, and OSPFv3 does not compare the global prefixes.
- **B.** That is what would happen in OSPFv2 with two different subnets.
- **C.** EXSTART is the symptom of a different MTU.
- **D.** Two DROTHERs on a broadcast segment stop in 2-WAY; here there are only two routers and, with the default priority, one is the DR and the other the BDR.

</details>

---

<a id="l41_8"></a>
## 41.8 Lab: the triangle in IPv6

Start from `L40_ospf_punto_punto.pkt`: the triangle with OSPFv2 working, the reference at 10,000, and the R1–R3 line declared as 100 Mbit/s. You add IPv6 to it.

The networks that do not exist in the story, the ones around R3-LAB, use **lab-only** prefixes that recall their IPv4 twins: `10.0.13.0` becomes `2001:db8:0:13::`, `10.0.23.0` becomes `2001:db8:0:23::`, and `172.16.3.0` becomes `2001:db8:0:3::`.

<a id="t-l41-03"></a>
**Table 41.3 · T-L41-03** · IPv6 addresses for the lab

| Router | Interface | Global | Link-local | Toward |
| --- | --- | --- | --- | --- |
| R1-GARAGE | G0/0/0 | `2001:db8:0:13::1/64` | `fe80::1` | R3-LAB |
| R1-GARAGE | G0/0/1 | `2001:db8:4f2a:1010::1/64` | `fe80::1` | PC-OFFICE `2001:db8:4f2a:1010::20` |
| R1-GARAGE | G0/0/2 | `2001:db8:4f2a:10f0::1/64` | `fe80::1` | R-BODYSHOP |
| R-BODYSHOP | G0/0/0 | `2001:db8:4f2a:10f0::2/64` | `fe80::2` | R1-GARAGE |
| R-BODYSHOP | G0/0/1 | `2001:db8:4f2a:1060::1/64` | `fe80::1` | PC-BODYSHOP `2001:db8:4f2a:1060::20` |
| R-BODYSHOP | G0/0/2 | `2001:db8:0:23::1/64` | `fe80::2` | R3-LAB |
| R3-LAB | G0/0/0 | `2001:db8:0:13::2/64` | `fe80::3` | R1-GARAGE |
| R3-LAB | G0/0/1 | `2001:db8:0:23::2/64` | `fe80::3` | R-BODYSHOP |
| R3-LAB | G0/0/2 | `2001:db8:0:3::1/64` | `fe80::1` | PC-LAB `2001:db8:0:3::10` |

On the PCs, the IPv6 gateway is `fe80::1`. As in L39, the provider's box is not in the lab, and R1's G0/0/0 goes to R3-LAB: that is why R1 has `fe80::1` there and not the `fe80::2` it uses at the garage.

<a id="f-l41-02"></a>
**Figure 41.2**

![Triangle of three routers in area 0 with IPv6 addresses. Each link has a /64 prefix and two different link-local addresses at its ends: fe80::1 for R1, fe80::2 for R-BODYSHOP, fe80::3 for R3. Each LAN has fe80::1 as its gateway.](../figure/L41/F-L41-02.svg)

The triangle from L39 with IPv6: on the links between routers, the link-local addresses are what matters, and they differ at the two ends; on the LANs, the gateway is always fe80::1.

<a id="a-l41-01"></a>
**Activity · A-L41-01** · OSPFv3 on the triangle, step by step

1. **Addresses.** On each router, type `ipv6 unicast-routing`, then the addresses in table 41.3: on each interface, one line `ipv6 address <global>/64` and one line `ipv6 address <link-local> link-local`. Configure the three PCs. Check with `show ipv6 interface brief`.
2. **The process on R1:**
   ```
   ipv6 router ospf 1
    router-id 1.1.1.1
    passive-interface GigabitEthernet0/0/1
   ```
   Then `ipv6 ospf 1 area 0` on the three interfaces. Leave the default network type.
3. **R-BODYSHOP and R3-LAB.** Do the same, with router IDs `2.2.2.2` and `3.3.3.3` and their LANs passive (for R3, use CG-L41-01).
4. **Neighbors.** On R1, run `show ipv6 ospf neighbor` and `show ip ospf neighbor`, and compare the two outputs. Why do you see DR or BDR in one and a dash in the other?
5. **Routes.** Before you look, predict the cost from R1 to `2001:db8:0:3::/64` and the number of next hops to `2001:db8:0:23::/64`. Then, on R1, run `show ipv6 route ospf`.
6. **Two paths.** From PC-OFFICE, run `tracert 172.16.3.10` and then `tracert 2001:db8:0:3::10`. Do they go through the same routers?
7. **The same reference.** On **all three** routers, in `ipv6 router ospf 1`, type `auto-cost reference-bandwidth 10000`. Then, as in L39, set by hand the costs that may not come out right in the simulator: `ipv6 ospf cost 100` on G0/0/0 of R1 and of R3, and `ipv6 ospf cost 10` on the LAN port of every router. It is a separate command: the `ip ospf cost` from L39 applies only to OSPFv2. Repeat steps 5 and 6.
8. **Independence.** On R1 G0/0/2, toward the body shop, type `ip ospf hello-interval 5`. After a minute, what has happened to neighbor 2.2.2.2 in OSPFv2? And in OSPFv3? Then put things back with `no ip ospf hello-interval`.
9. Save: `copy running-config startup-config` on the three routers, then *Save As* with the name `L41_ospfv3_fatto.pkt`.

<details>
<summary>What to expect</summary>

1. Every interface is `up/up` with two addresses: the `FE80::…` one and the global one.
2. No neighbors: the other routers are silent.
3. The adjacencies come up, sometimes after a pause: with the broadcast type, the 40-second *wait* may have to pass before the election (L40).
4. In OSPFv2 the links are point-to-point (you changed them in L40): `FULL/  -`. In OSPFv3 the type is still the default one, broadcast: `FULL/DR` or `FULL/BDR`, depending on the order in which the routers started. This proves that `ip ospf network` does not touch OSPFv3: you would need `ipv6 ospf network point-to-point`.
5. With the default reference, all the costs are 1:
   ```
   O   2001:DB8:0:3::/64 [110/2]
        via FE80::3, GigabitEthernet0/0/0
   O   2001:DB8:0:23::/64 [110/2]
        via FE80::2, GigabitEthernet0/0/2
        via FE80::3, GigabitEthernet0/0/0
   O   2001:DB8:4F2A:1060::/64 [110/2]
        via FE80::2, GigabitEthernet0/0/2
   ```
   Two next hops to `2001:db8:0:23::/64`: the ECMP from L39, in IPv6.
6. No: IPv4 goes through the body shop (`192.168.10.161`, `192.168.10.242`, `10.0.23.2`, destination), while IPv6 goes straight there (`2001:db8:4f2a:1010::1`, `2001:db8:0:13::2`, destination). It is ES-L41-01.
7. Now `2001:DB8:0:3::/64` is `[110/30] via FE80::2, GigabitEthernet0/0/2`; `2001:DB8:0:23::/64` and `2001:DB8:4F2A:1060::/64` are `[110/20]`, also via `FE80::2`. The two `tracert` commands go through the same routers. If instead the costs do not change after `ipv6 ospf cost`, use `show ipv6 ospf interface` to check whether the value was accepted. If the command is in the configuration but the cost stays the old one, it is the simulator: the network works anyway, and you do the math (100 for the direct path, 10 + 10 through the body shop, plus 10 for the LAN) in your notebook.
8. In OSPFv2, neighbor 2.2.2.2 goes down, because the timers no longer match; in OSPFv3 it stays FULL. Two separate protocols.

If in step 4 you see DR and BDR in OSPFv2 as well, your starting file does not have the point-to-point links from L40: this changes nothing for the rest of the activity. In Packet Tracer, `show ipv6 protocols` may have a different format from the one in IOS: for neighbors and routes, use the commands in steps 4 and 5.

</details>

<a id="a-l41-02"></a>
**Activity · A-L41-02** · variation without instructions: a link with no global addresses

Work on a copy of `L41_ospfv3_fatto.pkt`. On the R-BODYSHOP–R3 link, remove the **global** IPv6 addresses from both sides and leave the link-local ones. Before you do it, write three predictions in your notebook: does the OSPFv3 adjacency stay up? Can PC-OFFICE still reach PC-LAB over IPv6? Which network disappears from R1's table? Then check.

<details>
<summary>What to expect</summary>

The command is `no ipv6 address 2001:db8:0:23::1/64` on R-BODYSHOP G0/0/2, and `no ipv6 address 2001:db8:0:23::2/64` on R3 G0/0/1. Remove **only** the global line: `no ipv6 address` by itself would also delete the link-local address you typed by hand.

- The adjacency **stays** FULL: it lives on the link-local addresses.
- PC-LAB can still be reached, still through the body shop: the next hops were already `FE80::…` before.
- Only `2001:db8:0:23::/64` disappears from R1: the network that no longer exists.

In an IPv6 `tracert`, the R3 hop may now show another of R3's global addresses, or an asterisk: the interface the packet came in on no longer has a global address of its own to reply with. That is the price of this choice: fewer addresses to manage, but slightly less convenient troubleshooting.

</details>

<a id="ct-l41-01"></a>
**Your turn · CT-L41-01** · the winery moves to OSPFv3

Remember **Moretti Winery** from L38 (a fictional case)? `R-MAIN` and `R-WINERY` are connected by a fiber link (G0/0/0 on both) and by a backup radio bridge (G0/0/1 on both); the two LANs are on the G0/0/2 interfaces. The routers have **only IPv6**. The winery's technician has replaced the static routes with OSPFv3, but no neighbor comes up. On R-MAIN everything is correct, with router ID `10.0.0.1` and area 0 everywhere. On R-WINERY you find:

```
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 ipv6 address 2001:db8:c5:f1::2/64
 ipv6 address fe80::2 link-local
 ipv6 ospf 1 area 0
!
interface GigabitEthernet0/0/1
 ipv6 address 2001:db8:c5:f2::2/64
 ipv6 address fe80::2 link-local
 ipv6 ospf 1 area 1
!
interface GigabitEthernet0/0/2
 ipv6 address 2001:db8:c5:20::1/64
 ipv6 ospf 1 area 0
!
ipv6 router ospf 1
 passive-interface GigabitEthernet0/0/2
```

1. Find the **two** mistakes. Which of the two explains why **no** neighbor comes up?
2. Once the mistakes are fixed, with the default costs (all gigabit ports), which paths does R-MAIN use to reach the winery's LAN?
3. The radio bridge must be **only** the backup. Which command do you type, and where? What does the path over the fiber cost then, and what does the one over the radio bridge cost?

<details>
<summary>Solution</summary>

1. **The `router-id` is missing**: without IPv4, the process cannot choose one and does not work at all. This is what prevents **all** the neighbors. The second mistake is **area 1** on G0/0/1: even with the router ID in place, the routers would not become neighbors over the radio bridge. Fix: `router-id 10.0.0.2` in the process and `ipv6 ospf 1 area 0` on G0/0/1.
2. The fiber and the radio bridge both cost 1: to `2001:db8:c5:20::/64`, R-MAIN has **two** paths at cost 1 + 1 = **2**, and it splits the traffic (ECMP). OSPF does not know that the radio bridge is slower: it sees two gigabit ports.
3. `ipv6 ospf cost 100` on **G0/0/1 of both** routers: the cost is counted on the exit side (L39), so it must be raised in both directions. Over the fiber: 1 + 1 = **2**. Over the radio bridge: 100 + 1 = **101**. Only the fiber stays in the table; if it goes down, the radio bridge takes over on its own, with no floating route to write.

</details>

---

<a id="l41_9"></a>
## 41.9 Explain it in your own words

<a id="e-l41-01"></a>
**Explain it in your own words · E-L41-01** · *open answer*

A study partner has a good grasp of OSPFv2 and asks you: “Do I have to study OSPFv3 from scratch?” Answer in 6–8 lines: what can they reuse, and what are the three differences to remember?

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that it works **the same way**: Hellos, states, database, SPF, costs, DR and BDR;
- mentions **link-local** addresses as the source of the messages and as next hops;
- mentions that you configure it **only on the interface**, without `network`;
- mentions the **32-bit router ID**, to be set by hand if there is no IPv4;
- if possible, points out that the two processes are **separate**.

**Example:** “No, you already know nine-tenths of it: Hellos every ten seconds, the same states, the same map, the same cost calculation, the same DR election. Remember three things. The routers talk to each other using link-local addresses, so in the table you will see next hops that start with fe80, with the interface next to them. You turn on OSPFv3 interface by interface: the network command with the wildcard mask is gone. And the router ID is still a number like 1.1.1.1: if the router has no IPv4 address, you have to set it yourself, otherwise the process does not work. And keep in mind that OSPFv2 and OSPFv3 are two distinct processes: what you set in one does not apply to the other.”

</details>

---

<a id="l41_r2"></a>
## Summary

- **OSPFv3** (RFC 5340) carries **IPv6** routes with the same logic as OSPFv2: Hello 10/40, states, LSDB, SPF, cost, DR and BDR, areas, AD **110**, protocol 89.
- Messages leave from the **link-local** address and go to **`ff02::5`** (everyone) or **`ff02::6`** (DR and BDR). **Next hops** are link-local, with the interface; neighbors do **not** need a prefix in common.
- Configuration: `ipv6 unicast-routing`; `ipv6 router ospf 1` with `router-id`; `ipv6 ospf 1 area 0` on **every** interface to include, LANs too. The `network` command **does not exist**.
- **Router ID** of **32 bits**, chosen in the same order as in OSPFv2. With no active IPv4 address, you **must** set it, otherwise the process does not work and a log message tells you so.
- OSPFv2 and OSPFv3 are **separate processes**: passive interfaces, network type, cost reference, timers, and `clear` must be handled in each one.
- Verification: `show ipv6 ospf neighbor` (with `detail` for the link-local address), `show ipv6 route ospf` (`O`, and `OE2` for the default route), `show ipv6 ospf interface brief`.
- At the garage: OSPFv3 in area 0 between R1 and R-BODYSHOP, point-to-point, default route advertised by R1; IPv6 static routes between the sites removed.

---

<a id="l41_v"></a>
## 41.10 Lesson quiz

Twelve questions; the last four review L18, L19, L39, and L40. Write down how sure you are, then check in section 41.11.

<a id="v-l41-01"></a>
### V-L41-01 · single choice

To which address does a router send OSPFv3 Hellos?

- **A.** `224.0.0.5`
- **B.** `ff02::1`
- **C.** `ff02::2`
- **D.** `ff02::5`

<a id="v-l41-02"></a>
### V-L41-02 · single choice

A router has the LAN `2001:db8:0:3::/64` on G0/0/1. How do you include it in OSPFv3, area 0, process 1?

- **A.** In `ipv6 router ospf 1`, with `network 2001:db8:0:3::/64 area 0`.
- **B.** On G0/0/1, with `ipv6 ospf 1 area 0`.
- **C.** On G0/0/1, with `ip ospf 1 area 0`.
- **D.** You do nothing: OSPFv3 includes all interfaces with IPv6.

<a id="v-l41-03"></a>
### V-L41-03 · matching

Match each OSPFv2 item with its OSPFv3 counterpart.

| OSPFv2 | | OSPFv3 |
| --- | --- | --- |
| 1. `224.0.0.6` | | a. `show ipv6 route ospf` |
| 2. `router ospf 1` | | b. `OE2 ::/0` |
| 3. `O*E2 0.0.0.0/0` | | c. `ff02::6` |
| 4. `show ip route ospf` | | d. `clear ipv6 ospf process` |
| 5. `clear ip ospf process` | | e. `ipv6 router ospf 1` |

<a id="v-l41-04"></a>
### V-L41-04 · find the mistake

A new, IPv6-only router forms no neighbors. The configuration:

```
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 ipv6 address 2001:db8:0:40::2/64
 ipv6 ospf 1 area 0
!
ipv6 router ospf 1
```

The neighbor on the other side is configured correctly. What is missing, and what message do you expect in the log?

<a id="v-l41-05"></a>
### V-L41-05 · read an output

```
R9# show ipv6 route ospf
…
O   2001:DB8:0:70::/64 [110/3]
     via FE80::5, GigabitEthernet0/0/1
     via FE80::5, GigabitEthernet0/0/2
```

How many paths does R9 have to `2001:db8:0:70::/64`? Is the next hop `FE80::5` necessarily the same router in both cases?

<a id="v-l41-06"></a>
### V-L41-06 · multiple choice (more than one correct answer)

Which conditions are necessary for two directly connected OSPFv3 routers to become adjacent? Select all the correct answers.

- **A.** The same area on the interface.
- **B.** Global addresses in the same `/64`.
- **C.** The same Hello and dead intervals.
- **D.** Different router IDs.
- **E.** The same process ID.

<a id="v-l41-07"></a>
### V-L41-07 · scenario

On the triangle, all the OSPFv3 neighbors are FULL, but R1 cannot reach R3's LAN (`2001:db8:0:3::/64`): the network does not appear in `show ipv6 route`. The other networks are there. Which router do you check, with which command, and what do you expect to find?

<a id="v-l41-08"></a>
### V-L41-08 · true or false, with reasons

“If I delete `router ospf 1` on R1 by mistake, the IPv6 routes learned from R-BODYSHOP disappear too.”

<a id="v-l41-09"></a>
### V-L41-09 · review L18 · single choice

Which of these values can appear as the next hop in a route learned from OSPFv3?

- **A.** `fe80::2`
- **B.** `ff02::5`
- **C.** `::1`
- **D.** `2001:db8:0:13::/64`

<a id="v-l41-10"></a>
### V-L41-10 · review L19 · calculation

Nobody has configured a link-local address by hand on an interface, so the Cisco router builds it with modified EUI-64 from the MAC address `5c:71:0d:a4:0b:02`. Which link-local address will its OSPFv3 neighbor see?

<a id="v-l41-11"></a>
### V-L41-11 · review L39 · calculation

OSPFv3, reference 10,000 on all the routers. From R-X to a LAN, the path leaves through these ports, in order: a 10 Gigabit port, a GigabitEthernet port, and a FastEthernet port; the final LAN is GigabitEthernet. What is the total cost?

<a id="v-l41-12"></a>
### V-L41-12 · review L40 · single choice

Three OSPFv3 routers on the same switch are turned on together. Priority and router ID: RX has 1 and `9.9.9.9`; RY has 5 and `1.1.1.1`; RZ has 5 and `2.2.2.2`. Which one is the DR?

- **A.** RX
- **B.** RY
- **C.** RZ
- **D.** None: there is no DR in IPv6

---

<a id="l41_s"></a>
## 41.11 Explained solutions

<a id="s-v-l41-01"></a>
### Solution V-L41-01

**Correct answer: D.**

- **A.** This is the OSPFv2 group, in IPv4.
- **B.** `ff02::1` is **all** the nodes on the link, PCs included.
- **C.** `ff02::2` is all the routers, even those without OSPF: Router Solicitations use it (L19).
- **D.** Correct: all the OSPF routers on the link.

Reread [41.3](#l41_3).

<a id="s-v-l41-02"></a>
### Solution V-L41-02

**Correct answer: B.**

- **A.** In OSPFv3 there is no `network` command.
- **B.** Correct: you go to the interface.
- **C.** `ip ospf` is for OSPFv2: it would advertise that interface's IPv4 network.
- **D.** No interface enters OSPFv3 without the command.

Reread [41.3](#l41_3).

<a id="s-v-l41-03"></a>
### Solution V-L41-03

**1–c, 2–e, 3–b, 4–a, 5–d.** Almost always, you just swap `ip` for `ipv6`; in the table, the default route loses its asterisk. Reread [table 41.1](#t-l41-01).

<a id="s-v-l41-04"></a>
### Solution V-L41-04

The **`router-id`** is missing: the router has no IPv4 address to take it from. The process does not get a router ID, and the log asks you to configure it. The fix is, for example, `router-id 4.4.4.4` in `ipv6 router ospf 1`. The lack of a link-local address typed by hand is not a mistake: the router creates one on its own. Reread [41.5](#l41_5).

<a id="s-v-l41-05"></a>
### Solution V-L41-05

**Two** paths with equal cost, 3: ECMP, one through G0/0/1 and one through G0/0/2. No, `FE80::5` is **not** necessarily the same router: a link-local address is valid only on its own link, and two different routers can use `fe80::5` on different links. To find out, look at `show ipv6 ospf neighbor`, which gives the router ID for each interface. Reread [41.4](#l41_4).

<a id="s-v-l41-06"></a>
### Solution V-L41-06

**Correct answers: A, C, D.**

- **A.** Correct: the area is written in the messages and must be the same.
- **B.** This is an OSPFv2 requirement. In OSPFv3, link-local addresses are enough.
- **C.** Correct: as in OSPFv2.
- **D.** Correct: the router ID is the name, and two routers with the same name cannot become adjacent.
- **E.** The process ID is local, as in OSPFv2.

Reread [41.3](#l41_3).

<a id="s-v-l41-07"></a>
### Solution V-L41-07

On **R3-LAB**, the router that owns the network: `show ipv6 ospf interface brief`. You expect **not** to find G0/0/2: `ipv6 ospf 1 area 0` is missing on the LAN. The neighbors are FULL because they depend on the other two interfaces. If G0/0/2 is there instead, check that it is up and has the right address. The passive interface is not a suspect: a passive interface is still advertised. Reread [CG-L41-01](#cg-l41-01).

<a id="s-v-l41-08"></a>
### Solution V-L41-08

**False.** `router ospf 1` is the OSPFv2 process: the **IPv4** routes disappear. OSPFv3 is a separate process, with its own neighbors and database, and it keeps working. Reread [41.3](#l41_3).

<a id="s-v-l41-09"></a>
### Solution V-L41-09

**Correct answer: A.**

- **A.** Correct: a link-local address, with its interface.
- **B.** This is a multicast address: a group of recipients, never a next hop.
- **C.** This is the loopback address: it means the device itself.
- **D.** This is a prefix, that is, a network, not a neighbor's address.

Reread [18.5 in L18](L18_ipv6.md#l18_5).

<a id="s-v-l41-10"></a>
### Solution V-L41-10

1. Split the MAC address in half and insert `ff:fe`: `5c:71:0d:ff:fe:a4:0b:02`.
2. Flip the seventh bit of the first byte: `5c` = `01011100` → `01011110` = `5e`.
3. Group the digits: `5e71:0dff:fea4:0b02`.

Link-local address: **`fe80::5e71:dff:fea4:b02`**. Reread [19.3 in L19](L19_ipv6_prefissi.md#l19_3).

<a id="s-v-l41-11"></a>
### Solution V-L41-11

10 Gigabit: 10,000 ÷ 10,000 = 1. GigabitEthernet: 10. FastEthernet: 100. Final GigabitEthernet LAN: 10. Total: 1 + 10 + 100 + 10 = **121**. The formula is the same as in OSPFv2. Reread [39.5 in L39](L39_ospf.md#l39_5).

<a id="s-v-l41-12"></a>
### Solution V-L41-12

**Correct answer: C.**

- **A.** It has the highest router ID, but priority is compared **first**.
- **B.** It has the same priority as RZ but a lower router ID: it is the BDR.
- **C.** Correct: priority 5, and `2.2.2.2` beats `1.1.1.1`.
- **D.** OSPFv3 elects a DR and a BDR just like OSPFv2.

Reread [40.4 in L40](L40_ospf_reti.md#l40_4).

---

<a id="l41_k"></a>
## 41.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L41-01 | Which address do OSPFv3 Hellos leave from, and where do they go? | From the interface's link-local address to `ff02::5` |
| K-L41-02 | How do you enable OSPFv3 on an interface? | `ipv6 ospf 1 area 0` on the interface; `network` does not exist |
| K-L41-03 | How many bits does the OSPFv3 router ID have? | 32, written like an IPv4 address |
| K-L41-04 | When is `router-id` required in OSPFv3? | When the router has no active IPv4 address |
| K-L41-05 | What next hop do OSPFv3 routes have? | The neighbor's link-local address, with the exit interface |
| K-L41-06 | Must two OSPFv3 neighbors have the same global prefix? | No: link-local addresses are enough |
| K-L41-07 | Does `auto-cost` in `router ospf 1` also apply to OSPFv3? | No: you must repeat it in `ipv6 router ospf 1` |
| K-L41-08 | What does the default route advertised by OSPFv3 look like? | `OE2 ::/0 [110/1]` |
| K-L41-09 | Where do you read an OSPFv3 neighbor's address? | `show ipv6 ospf neighbor detail` (*link-local address* field) |

---

<a id="l41_f"></a>
## Lesson sources

- R. Coltun, D. Ferguson, J. Moy, A. Lindem, *OSPF for IPv6*, RFC 5340, 2008: link-local addresses as the source, no subnet check, 32-bit router ID, Link LSA and Intra-Area Prefix LSA, `ff02::5` and `ff02::6`.
- M. Gupta, N. Melam, *Authentication/Confidentiality for OSPFv3*, RFC 4552, 2006 (IPsec); M. Bhatia, V. Manral, A. Lindem, *Supporting Authentication Trailer for OSPFv3*, RFC 7166, 2014.
- A. Lindem and others, *Support of Address Families in OSPFv3*, RFC 5838, 2010 (box on `router ospfv3`).
- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, OSPFv3 chapter, and the Catalyst C9000 *OSPF Configuration Guide*: `ipv6 router ospf`, `ipv6 ospf area`, router ID selection, `default-information originate`, `auto-cost`.
- Cisco, *Cisco IOS IPv6 Command Reference*, `router-id` (IPv6): with no router ID and no IPv4 addresses, the OSPFv3 process does not get a router ID; `(config-rtr)#` prompt. <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/command/ipv6-cr-book/ipv6-r1.html>.
- Cisco Networking Academy, *Packet Tracer* activity 8.3.3.5 *Configuring Basic OSPFv3 in a Single Area* (process, router ID, `auto-cost` in OSPFv3), Radford University copy: <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/Labs/Cisco_ScalingNetworks/ScaNv6/ScaN%20v6%20Student%20Packet%20Tracer%20Source%20Files/8.3.3.5%20Packet%20Tracer%20-%20Configuring%20Basic%20OSPFv3%20in%20a%20Single%20Area%20Instructions.docx>.
- Cisco, official exam topics for 200-301 v2.0, item 3.3.

The outputs are reconstructed from the configuration shown and abbreviated; interface numbers, times, and state-change counts vary. The exact text of the message about the missing router ID depends on the version. The `2001:db8:0:…` prefixes are used only in the lab. `R-NEW`, `R9`, `R-X`, RX, RY, RZ, and Moretti Winery are invented.

---

[← Lesson 40 · OSPFv2: point-to-point and broadcast](L40_ospf_reti.md) · [Contents](../README.md#contents) · [Lesson 42 · HSRP and VRRP →](L42_hsrp_vrrp.md)
