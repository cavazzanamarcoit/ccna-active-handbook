<a id="l39"></a>
# Lesson 39 · OSPF: how routers talk to each other

*Part V · Finding the way*

| | |
| --- | --- |
| **Time** | About three and a half hours. This is one of the most demanding lessons in the book: do it in **four sessions**, as shown below. |
| **You need** | Your notebook, and Packet Tracer for the lab in section 39.9 (file `L39_ospf_tre_router.pkt`). |
| **Before this lesson** | [L37 IPv4 static routes](L37_statiche_ipv4.md#l37) (network routes, default routes, next hop) and, behind it, [L34 How a router decides](L34_router_decide.md#l34) (administrative distance and metric). |
| **CCNA v2.0 exam** | 3.3.a (neighbors and adjacencies) and 3.3.d (router ID). You also need this lesson for everything else in objective 3.3: cost, configuration, and verification of single-area OSPFv2. |

**By the end of this lesson, you will be able to:**

1. explain what a **dynamic** routing protocol does, and why OSPF is called **link-state**;
2. describe how two routers become **neighbors** with **Hello** messages, and what the **database** (LSDB) and the **LSAs** contain;
3. calculate the **cost** of an interface and the path chosen by the **SPF** algorithm, even when the **reference** changes with `auto-cost reference-bandwidth`;
4. predict a router's **router ID**, following the order in which IOS chooses it;
5. configure OSPFv2 in area 0 with `network` and a **wildcard** or with `ip ospf 1 area 0`, and use `passive-interface` and `default-information originate`;
6. verify the result with `show ip ospf neighbor`, `show ip route ospf`, `show ip protocols`, and `show ip ospf interface brief`.

> **How to split it up.** **First session**, 39.1–39.4: how the routers get to know each other and exchange the map. **Second session**, 39.5–39.6: how they calculate the path, and how each router gets its name (the router ID). **Third session**, 39.7–39.8 and steps 1–6 of the lab (39.9): you turn OSPF on and check it. **Fourth session**, from step 7 of the lab to the end: faults, costs, the garage's real network, and the quiz. Each of the first three sessions ends with a **Break**; the quiz can wait until the next day. You get less help as you go: first a worked example, then a guided case, a step-by-step lab, a variation without instructions, and a case that is all yours.

---

<a id="l39_1"></a>
## 39.1 Today's problem: three sites, too many static routes

The body shop has been up and running for a few weeks. In L37 you wrote the static routes it needs by hand: on `R1-GARAGE` the one to the body shop's LAN, on `R-BODYSHOP` the default route to the garage. Two routers, a few lines, no problems.

Then one evening Marta, holding a sheet of paper full of calculations, asks you a question:

> “I'm thinking about a third site, a tire store on the other side of town. Nothing's decided yet. But if we open it, do we have to write all those routes by hand again? And if a link breaks one day, will the network notice by itself, or do I have to call you?”

The technician smiles: “With three sites, it makes sense to connect them in a triangle, so that if one link fails, the traffic goes the other way. But with static routes, a triangle needs a lot of them, and none of them changes by itself. It's time to let the routers talk to each other.” Then he turns to you: “First we'll try it on the simulator: three routers, `R1-GARAGE`, `R-BODYSHOP`, and a test router, `R3-LAB`, which plays the part of the site that doesn't exist yet. The keyboard is yours.”

For now, the third site is just an idea: you will really design it in Part X (L66). Today you use it as a test bench for **OSPF** (*Open Shortest Path First*), the protocol that routers use to exchange information about networks and work out the best path on their own.

Here is the test triangle. Copy it into your notebook: you will need it for the whole lesson (the complete diagram, with the ports, is Figure 39.3).

```
     Office LAN                                    Body shop LAN
  192.168.10.160/27                               192.168.10.128/27
         |                                               |
     R1-GARAGE -------- 192.168.10.240/30 -------- R-BODYSHOP
           \                                          /
         10.0.13.0/30                         10.0.23.0/30
               \                                  /
                +------------ R3-LAB ------------+
                                |
                      Test LAN 172.16.3.0/24
```

<a id="l39_p"></a>
### Take a guess

<a id="p-l39-01"></a>
**Take a guess · P-L39-01** · *prediction*

In the test triangle, `R1-GARAGE` reaches the LAN of `R3-LAB` with a static route that uses the direct R1–R3 link. The R1–R3 link fails. There are no backup static routes. What happens to the traffic from R1 to R3's LAN?

- **A.** It is lost until someone changes the routes by hand.
- **B.** It goes through the body shop by itself, because the link exists.
- **C.** R1 broadcasts it to all the neighboring routers.
- **D.** R1 waits for the link to come back and then sends it.

<a id="p-l39-02"></a>
**Take a guess · P-L39-02** · *prediction*

When there are two possible paths, which one do you think OSPF chooses?

- **A.** The one that crosses fewer routers.
- **B.** The one that contains the single fastest link.
- **C.** The one it learned first.
- **D.** The one whose link costs add up to the lowest total.

You will find the answers in sections 39.2 and 39.5.

<a id="l39_r"></a>
### What you need to know already

<a id="r-l39-01"></a>
**Quick check · R-L39-01**

A router knows the same network from two different sources: a static route and a route learned from a routing protocol. What does it use to choose, and which one usually wins?

<details>
<summary>Feedback</summary>

It uses the **administrative distance** (AD): a number that says how much the router trusts the source. The lower the number, the more it trusts it. A static route has AD **1** and beats any dynamic routing protocol (OSPF has **110**). Reread [34.5 in L34](L34_router_decide.md#l34_5).

</details>

<a id="r-l39-02"></a>
**Quick check · R-L39-02**

Which decimal mask corresponds to `/30`, and how many hosts does a `/30` network have?

<details>
<summary>Feedback</summary>

`255.255.255.252`; **2** hosts (4 addresses minus the network and broadcast addresses). It is the classic size for links between two routers. Reread [15.2.1 in L15](L15_subnetting_1.md#l15_2_1).

</details>

<a id="r-l39-03"></a>
**Quick check · R-L39-03**

What does the command `ip route 172.16.3.0 255.255.255.0 10.0.13.2` tell the router?

<details>
<summary>Feedback</summary>

“To reach the network `172.16.3.0/24`, send the packets to the **next hop** `10.0.13.2`.” It is a static network route. Reread [37.5 in L37](L37_statiche_ipv4.md#l37_5).

</details>

---

<a id="l39_2"></a>
## 39.2 Static or dynamic?

A static route is a road sign that you planted yourself: it works as long as the road is there, but it does not know that another road exists.

Here is the answer to **P-L39-01**: it is **A**. When the R1–R3 link fails, R1's interface goes down, and the static route that used that next hop disappears from the table. R1 no longer has any route to R3's LAN, so it drops the packets (or sends them to the default route, if there is one, which does not lead to R3 anyway). They do not go through the body shop by themselves (**B**): nobody has told R1 that this path exists. A backup static route, the *floating* route from L37, could do it, but you have to write one by hand for every network. A router does not broadcast packets to its neighbors “to see if anyone wants them” (**C**), and it does not hold packets while it waits (**D**): either it has a route, or it drops them.

A **dynamic routing protocol** solves exactly this problem. The routers learn networks from each other, notice faults, and recalculate the paths on their own. The price is a little traffic, memory, and processing, and something more for you to understand.

<a id="t-l39-01"></a>
**Table 39.1 · T-L39-01** · static routes and dynamic routing compared

| | Static routes | Dynamic routing (OSPF) |
| --- | --- | --- |
| Who writes the routes | you, one by one, on every router | the routers, by exchanging information |
| Adding a new network | one line on **every** router that must reach it | you advertise it on one router, and the others learn it |
| A link fails | no alternative, unless you planned one | the routers notice and recalculate the path |
| Protocol traffic | none | small periodic messages between routers |
| Where it makes sense | small networks, the default way out, sites with a single link | several routers and several possible paths |

### Two families of protocols

The routing protocols used **inside** an organization are called **IGPs** (*Interior Gateway Protocols*). They come in two families, and an analogy makes the difference clear.

- **Distance vector**. Each router tells its neighbors only “I can reach this network, at this distance”. It is like traveling by following road signs: you know the direction and how many kilometers are left, but you never see the map. A historical example is **RIP** (L34).
- **Link-state**. Each router describes **its own links** to all the others, and each one builds the **complete map** of the network. Then it calculates the best path by itself. It is like having the same map in your pocket as everyone else.

**OSPF is a link-state protocol.** It is an open standard (Cisco and all the other vendors implement it), described for IPv4 in RFC 2328 (OSPF version 2). You will study it in three lessons: today how it works and its basic configuration, in L40 the network types and adjacencies, and in L41 the version for IPv6.

<a id="q-l39-01"></a>
**Stop and try · Q-L39-01** · *single choice*

What makes a **link-state** protocol like OSPF different from a distance vector protocol?

- **A.** It uses only static routes, written once and for all.
- **B.** Each router knows only the direction and distance advertised by its neighbors.
- **C.** Each router builds the complete map and calculates the path itself.
- **D.** It works only between routers from the same vendor.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The whole point of a routing protocol is that you do not write the routes by hand.
- **B.** This describes distance vector, the traveler who follows the road signs.
- **C.** Correct: each router describes its own links, they all have the same map, and each one does the calculation.
- **D.** OSPF is an open standard: a Cisco router and one from another vendor can talk to each other.

</details>

---

<a id="l39_3"></a>
## 39.3 Hello: meeting the neighbors

Before they exchange maps, two routers must **get to know each other**. OSPF does this with a very small message, the **Hello**.

- Every router with OSPF active on an interface sends a Hello out of that interface **every 10 seconds** (on Ethernet interfaces; this is the default value of the *hello interval*).
- The Hello goes to the **multicast address `224.0.0.5`**, “all OSPF routers” (*AllSPFRouters*). Remember the messages that “routers exchange with each other”, the example of multicast in L11, and the block `224.0.0.0/4` in L14? Here they are.
- OSPF messages travel **directly inside IP**, without TCP or UDP: in the IPv4 header, the Protocol field is **89**. Hellos have a TTL of 1: they never cross a router.

What does a Hello say? In essence: “I am router **1.1.1.1** (my *router ID*, 39.6), I am in **area 0**, my network has **this mask**, I send a Hello every **10** seconds, and I will consider you dead after **40**. And these are the neighbors I have already heard on this link.”

That last list is the trick that makes the introduction reliable. When R3 receives a Hello from R1 that contains **R3's own** router ID, it knows that R1 can hear it: communication works in **both** directions. At that point, the two are **neighbors**.

The **dead interval** (default **40 seconds**, four times the Hello) is how long a router is patient: if no Hello arrives from a neighbor for 40 seconds, the neighbor is considered dead, and the paths that went through it are recalculated. But if the interface physically goes down (an unplugged cable), the router does not wait: it notices right away.

Each router keeps the list of its neighbors in the **neighbor table**, which you will read with `show ip ospf neighbor` (39.8).

### Neighbors and adjacencies

Being neighbors is not enough. Once two neighbors have recognized each other, they **synchronize** their databases: they exchange descriptions of what they know and ask each other for the missing pieces. When they have exactly the same database, they are **adjacent**, and the final state is called **FULL**. On most links between two routers, neighbors also become adjacent. In L40 you will see the cases where two neighbors deliberately stop one step earlier, and all the states in between.

Two routers become neighbors only if some of the Hello parameters **match**: the same area, the same subnet and the same mask, the same Hello and dead timers, the same authentication. If one of these does not match, the two do not become neighbors. The complete list, with how to diagnose each case, is in [40.6 in L40](L40_ospf_reti.md#l40_6).

<a id="f-l39-01"></a>
**Figure 39.1**

![R1 and R3 send each other multicast Hello messages every 10 seconds. When each one finds its own ID in the other's Hello, they become neighbors; then they synchronize their databases and reach the FULL state. If a neighbor is silent for 40 seconds, it is considered dead.](../figure/L39/F-L39-01.svg)

Two routers exchange Hellos; when each one reads its own router ID in the other's Hello, they are neighbors. Then they synchronize their databases and become adjacent (FULL).

<a id="q-l39-02"></a>
**Stop and try · Q-L39-02** · *multiple choice (more than one correct answer)*

Which statements about OSPF Hellos, on an Ethernet interface with the default values, are true? Select all the correct answers.

- **A.** They are sent every 10 seconds.
- **B.** They go to the multicast address `224.0.0.5`.
- **C.** They travel inside TCP segments, for reliability.
- **D.** They contain the list of neighbors already heard on the link.
- **E.** They cross routers and reach the whole network.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D.**

- **A.** Correct: the default hello interval is 10 seconds (dead interval 40).
- **B.** Correct: “all OSPF routers” on the link.
- **C.** OSPF uses neither TCP nor UDP: it sits directly inside IP, protocol 89.
- **D.** Correct: this is how each router knows that the other one can hear it.
- **E.** Hellos stay on the link (TTL 1): their job is to discover directly connected neighbors.

</details>

---

<a id="l39_4"></a>
## 39.4 The shared map: LSAs and the LSDB

Once they are neighbors, the routers exchange what really matters: the description of the links.

Each router writes an **LSA** (*Link-State Advertisement*): a record that says “I am router 3.3.3.3, I have these links, to these neighbors or these networks, each with this **cost**”. LSAs travel inside update messages and are **flooded** through the whole area (this is called *flooding*): every router that receives a new LSA acknowledges it and passes it on to its own neighbors.

All these LSAs, the router's own and the ones it receives, make up the **LSDB** (*Link-State Database*). This is the **map**. And here is its key property:

> All the routers in the same **area** have **exactly the same LSDB**.

An **area** is a group of routers that share the same map. In the CCNA you work with a single area, **area 0**, also called the *backbone area*. When a network grows large, it is divided into several areas to keep the maps small: you will see this in L69, beyond the exam.

For now, you need to know just two types of LSA:

- **type 1, Router LSA**: **every** router writes one, and it describes that router's links in the area. In the test triangle there are three, one per router;
- **type 2, Network LSA**: it describes a network shared by several routers, such as an Ethernet segment with a switch and many routers. It is written by a special router on that segment, the **DR** (*Designated Router*), which you will meet in L40.

Other types exist (for example, those that describe networks in other areas, or external routes such as the default route you will see in 39.7), but they matter mostly when there are several areas.

LSAs are not sent all the time: a router sends its own again when something changes (a link that fails, a new network), and in any case it refreshes it every **30 minutes**. Between one change and the next, the network is quiet, apart from the Hellos.

<a id="q-l39-03"></a>
**Stop and try · Q-L39-03** · *true or false, with reasons*

“In the test triangle, every router has a different LSDB, because each one sees the network from its own point of view.”

<details>
<summary>Feedback</summary>

**False.** Within the same area, the **LSDB** is **identical** on all the routers: it is the same map. What changes from router to router is the **result of the calculation** made on that map, that is, the routing table: each router calculates the paths starting from itself (39.5).

</details>

> **Break · end of the first session.** Stop here. When you come back, answer without looking: how often are Hellos sent on Ethernet, and after how long a silence is a neighbor considered dead? What is the difference between an LSA and the LSDB? The answers are in [39.3](#l39_3) and [39.4](#l39_4).

---

<a id="l39_5"></a>
## 39.5 The shortest path: SPF and cost

Each router looks on the map for the best path to every network. It does this with the **SPF** algorithm (*Shortest Path First*), also called **Dijkstra's algorithm**, after the computer scientist who invented it.

### Cost

Every OSPF interface has a **cost**, a whole number. The cost of a path is the **sum of the costs of the interfaces that the packets leave from** along the way, up to and including the interface that connects the last router to the destination network. The lowest sum wins.

Here is the answer to **P-L39-02**: it is **D**. OSPF chooses the path with the lowest **total cost**, and by default the cost of each interface comes from its **speed**. The number of routers crossed does not matter (**A**): that is how RIP thinks. The order in which the information arrives does not matter (**C**): SPF recalculates everything on the complete map. And a single fast link is not enough (**B**): one slow stretch can ruin the sum.

### Where the cost comes from

IOS calculates the cost of an interface like this:

> **cost = reference bandwidth ÷ interface bandwidth**, truncated to a whole number, with a **minimum of 1**.

- The **reference bandwidth** is **100 Mbit/s** by default.
- The **interface bandwidth** is the value that IOS associates with the interface (you see it in `show interfaces`, next to `BW`, in kbit/s): usually its speed.

With the default reference, a 10 Mbit/s interface costs 100 ÷ 10 = **10**, and a FastEthernet 100 ÷ 100 = **1**. A GigabitEthernet would give 100 ÷ 1000 = 0.1; but the cost cannot go below 1, so it also costs **1**, just like a 10 Gigabit interface.

Here is the problem: **from 100 Mbit/s up, they all cost 1**, and to OSPF they are all equal. The default value comes from a time when 100 Mbit/s was a huge amount.

The solution is to raise the reference, with a command in the OSPF configuration:

```
R1-GARAGE(config)# router ospf 1
R1-GARAGE(config-router)# auto-cost reference-bandwidth 10000
% OSPF: Reference bandwidth is changed.
        Please ensure reference bandwidth is consistent across all routers.
```

The value is written in **Mbit/s**: `10000` means 10 Gbit/s. The IOS message is an important warning: you must change the reference **on all the routers**, to the same value.

<a id="t-l39-02"></a>
**Table 39.2 · T-L39-02** · OSPF cost by speed, with two references

| Interface | Bandwidth | Reference 100 Mbit/s (default) | Reference 10,000 Mbit/s (`auto-cost reference-bandwidth 10000`) |
| --- | --- | --- | --- |
| Ethernet | 10 Mbit/s | 10 | 1000 |
| FastEthernet | 100 Mbit/s | **1** | 100 |
| GigabitEthernet | 1 Gbit/s | **1** (minimum) | 10 |
| 10 Gigabit | 10 Gbit/s | **1** (minimum) | 1 |
| 40 Gigabit | 40 Gbit/s | 1 (minimum) | 1 (minimum) |

There are two other ways to influence the cost, on a single interface:

- `ip ospf cost 50` on the interface: it sets the cost **by hand** and ignores the calculation;
- `bandwidth 100000` on the interface: it changes the **declared** bandwidth (in kbit/s), and therefore the calculated cost. Be careful: it does not change the real speed of the port, only the number that IOS uses in its calculations. If a port also has `ip ospf cost`, that one wins.

> **Common mistake · Changing the reference on only one router.** If R1 and R3 use 10,000 and R-BODYSHOP keeps 100, the gigabit interfaces of R1 and R3 cost 10, and those of R-BODYSHOP cost 1. There is only one map, but the costs written in the LSAs are measured with different rulers: the routers may choose paths that are not the ones you designed.

### SPF step by step

In words, the algorithm does what you would do with a map and a pencil:

1. Start from yourself, at cost 0. Mark yourself “confirmed”.
2. Look at the neighbors of the node you have just confirmed and, for each one, write down the cost of reaching it through that node. If you find a cheaper path than the one you wrote down earlier, replace it.
3. Among all the nodes you have written down but not yet confirmed, choose **the one with the lowest cost** and confirm it.
4. Repeat from step 2 until you have confirmed everything.

The result is a **shortest path tree** with you as the root: for every network, you know the total cost and the **first hop**, that is, the neighbor to hand the packet to.

<a id="f-l39-02"></a>
**Figure 39.2**

![Animation of the SPF algorithm on the triangle: starting from R1, the routers and networks are confirmed one at a time in order of total cost. With all the costs set to 1, R3's LAN is reached directly at cost 2; with the R1–R3 link at cost 100, the best path goes through the body shop at cost 30.](../figure/L39/F-L39-02.svg)

The SPF algorithm run by R1 on the test triangle: the nodes are confirmed in order of increasing cost, and at the end the shortest path tree remains.

<a id="es-l39-01"></a>
**Worked example · ES-L39-01** · SPF on the triangle, with two references

Go back to the triangle in 39.1: the links and the LANs are all GigabitEthernet. Let's calculate, **from R1**, the cost to R3's LAN (`172.16.3.0/24`) and to the R-BODYSHOP–R3 link (`10.0.23.0/30`).

**Case 1: default reference.** All the interfaces cost 1.

| Destination | Path | Sum of the outgoing interface costs | Total |
| --- | --- | --- | --- |
| `172.16.3.0/24` | R1 → R3 → LAN | 1 (R1 G0/0/0) + 1 (R3 G0/0/2) | **2** |
| `172.16.3.0/24` | R1 → R-BODYSHOP → R3 → LAN | 1 + 1 + 1 | 3 |
| `10.0.23.0/30` | R1 → R-BODYSHOP | 1 (R1 G0/0/2) + 1 (R-BODYSHOP G0/0/2) | **2** |
| `10.0.23.0/30` | R1 → R3 | 1 (R1 G0/0/0) + 1 (R3 G0/0/1) | **2** |

To R3's LAN, the direct path wins, at cost 2. To `10.0.23.0/30`, the two paths cost **the same**: R1 puts **both** in the table and splits the traffic between them. This is the **ECMP** (*Equal-Cost Multi-Path*) from L34; for OSPF, IOS keeps up to 4 equal paths by default.

**Case 2: the “third site” with a slow line.** Imagine that the R1–R3 link is a 100 Mbit/s line: you declare this with `bandwidth 100000` on the two interfaces. With the default reference, its cost stays at **1** (100 ÷ 100): the traffic to R3's LAN keeps using the slow line.

Now you set `auto-cost reference-bandwidth 10000` on all three routers: the gigabit interfaces cost 10, and the 100 Mbit/s line costs 100.

| Destination | Path | Total |
| --- | --- | --- |
| `172.16.3.0/24` | R1 → R3 → LAN | 100 + 10 = 110 |
| `172.16.3.0/24` | R1 → R-BODYSHOP → R3 → LAN | 10 + 10 + 10 = **30** |
| `10.0.23.0/30` | R1 → R-BODYSHOP | 10 + 10 = **20** |
| `10.0.23.0/30` | R1 → R3 | 100 + 10 = 110 |

Now the **longer but faster** path wins, the one through the body shop, at cost 30. And the ECMP to `10.0.23.0/30` disappears: the path through R3 costs too much.

**How R1 gets there.** You compared the paths by eye; the router follows the four steps of SPF. In case 2:

| Round | Node confirmed | Total cost | What it writes down when it looks at that node's neighbors |
| --- | --- | --- | --- |
| 1 | R1 (the start) | 0 | R-BODYSHOP at 10; R3-LAB at 100 |
| 2 | R-BODYSHOP, the lowest | 10 | `10.0.23.0/30` at 10 + 10 = 20; R3-LAB at 10 + 10 = **20**: better than 100, so it replaces it |
| 3 | R3-LAB | 20 | `172.16.3.0/24` at 20 + 10 = **30** |

The first hop to R3-LAB is the one written down in round 2, R-BODYSHOP, and R3's LAN inherits it. The routing table will show cost 30 and that first hop.

**The reasoning in brief:** cost of each interface = reference ÷ bandwidth (minimum 1); cost of a path = sum of the outgoing interfaces, including the final LAN; the lowest sum wins; if the sums are equal, ECMP.

<a id="q-l39-04"></a>
**Stop and try · Q-L39-04** · *single choice*

With the default reference bandwidth, how much do a FastEthernet interface and a GigabitEthernet interface cost?

- **A.** 10 and 1
- **B.** 1 and 0.1
- **C.** 1 and 1
- **D.** 100 and 10

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** 10 is the cost of a 10 Mbit/s interface, not of a 100 Mbit/s one.
- **B.** The cost is a whole number and never goes below 1: the 0.1 becomes 1.
- **C.** Correct: 100 ÷ 100 = 1 and 100 ÷ 1000 → 1. This is why it is a good idea to raise the reference.
- **D.** These are the costs with the reference set to 10,000 Mbit/s.

</details>

<a id="q-l39-05"></a>
**Stop and try · Q-L39-05** · *calculation*

A company uses `auto-cost reference-bandwidth 100000` (100 Gbit/s) on all its routers. How much does a GigabitEthernet interface cost?

<details>
<summary>Feedback</summary>

**100.** The reference is 100,000 Mbit/s and the bandwidth is 1000 Mbit/s: 100,000 ÷ 1000 = 100. A 10 Gigabit interface would cost 10, and a 100 Gigabit one would cost 1.

</details>

---

<a id="l39_6"></a>
## 39.6 The router ID

Every OSPF router has a unique name inside the protocol: the **router ID** (RID). It is a **32-bit** number written like an IPv4 address, for example `1.1.1.1`. It appears in the Hellos, in the LSAs, and in the neighbor table: it is how the other routers recognize it. Two routers with the same router ID in the same area cause serious trouble (L40).

Be careful: it **looks like** an IPv4 address, but it is only a name. `1.1.1.1` does not have to exist on an interface, or answer a ping.

IOS chooses the router ID **when the OSPF process starts**, in this order:

1. the value written with the **`router-id`** command in the OSPF configuration, if there is one;
2. otherwise, the **highest** IPv4 address among the active **loopback** interfaces;
3. otherwise, the **highest** IPv4 address among the other **active** interfaces.

Two details matter on the exam. The interface chosen in step 2 or 3 **does not have to** take part in OSPF: it only needs to be active and have an address. And a **loopback** interface is a virtual interface on the router that is always up unless you shut it down (you create it with `interface Loopback0` and a `/32` address): so, without `router-id`, the loopback wins even if its address is lower than that of a physical port.

What would happen to the real `R1-GARAGE`, the one at the garage, without the `router-id` command? It has no loopbacks; among its active interfaces, the highest address is the one on the VLAN 60 subinterface, `192.168.11.65`. That is an awkward name to read in the outputs, and it would change if one day you shut down that subinterface and restarted the process. That is why, both in the lab and at the garage, you write it by hand: **R1 1.1.1.1, R-BODYSHOP 2.2.2.2, R3-LAB 3.3.3.3**.

```
R1-GARAGE(config)# router ospf 1
R1-GARAGE(config-router)# router-id 1.1.1.1
```

If the process is already running with another router ID and already has neighbors, IOS does not change it right away, and it tells you so:

```
% OSPF: Reload or use "clear ip ospf process" command, for this to take effect
```

The command `clear ip ospf process` restarts OSPF (IOS asks you to confirm: `Reset ALL OSPF processes? [no]:`, and you answer `yes`). It brings down all the adjacencies for a few seconds: in production, use it with care.

This is the classic behavior, the one to know for the exam. From IOS XE 17.13.1a on, the new router ID takes effect **immediately**, without `clear` or a reload, and the active adjacencies go down and come back up on their own: so, on a recent router, even the `router-id` command alone must be used with care.

<a id="q-l39-06"></a>
**Stop and try · Q-L39-06** · *single choice*

A router does not have the `router-id` command. It has two active loopbacks, `10.0.0.9` and `10.0.0.10`, and an active GigabitEthernet interface with `192.168.50.1`. What is its router ID?

- **A.** `10.0.0.10`
- **B.** `192.168.50.1`
- **C.** `10.0.0.9`
- **D.** None: without `router-id`, OSPF does not start.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: among the loopbacks, the highest address wins, and 10 is higher than 9 in the last octet.
- **B.** It is the highest address overall, but loopbacks come before physical interfaces.
- **C.** You compared the numbers as text (“9” after “1”): they are compared as numbers.
- **D.** In OSPFv2 the command is recommended but not required, as long as the router has at least one active IPv4 address. (In L41 you will see the case where it becomes required.)

</details>

> **Break · end of the second session.** Stop here. When you come back, answer without looking: why do FastEthernet and GigabitEthernet cost the same with the default reference? In the triangle with the slow line, why does R1 go through the body shop? In what order does IOS choose the router ID? The answers are in [39.5](#l39_5) and [39.6](#l39_6). Next time, you will start up Packet Tracer.

---

<a id="l39_7"></a>
## 39.7 Turning OSPF on: network, wildcards, and interfaces

Configuring OSPF has two parts: you create the **process**, and you say **on which interfaces** OSPF must work. The interfaces you choose will do two things: they will send Hellos to look for neighbors, and their network will be advertised to the other routers.

### The process

You create it with `router ospf 1`, and right after that you name it with `router-id`, as in 39.6. The number `1` is the **process ID**: a label that is **local** to the router, from 1 to 65535. It does not have to match the neighbors' process ID (R1 could use 1 and R3 could use 7, and they would still talk to each other), but using the same number everywhere makes the configurations easier to read.

### First way: the network command and the wildcard

```
R1-GARAGE(config-router)# network 10.0.13.0 0.0.0.3 area 0
```

Despite its name, the `network` command **does not advertise a network**. It says: “turn on OSPF in **area 0** on all the interfaces whose IP address falls in this range”. Then it is the interface that brings its own network into OSPF, with the interface's real mask.

You write the range with an address and a **wildcard** (or *wildcard mask*). You read a wildcard bit by bit:

- **0** = this bit **must** match the address you wrote;
- **1** = this bit **does not matter**.

The roles of 0 and 1 are swapped compared with a subnet mask. To turn a mask into the matching wildcard, just subtract each octet from 255: the mask `255.255.255.252` becomes `0.0.0.3`, and `255.255.255.224` becomes `0.0.0.31`.

<a id="t-l39-03"></a>
**Table 39.3 · T-L39-03** · masks and wildcards for the prefixes you will use

| Prefix | Mask | Wildcard | Example of `network` | What it turns on |
| --- | --- | --- | --- | --- |
| `/30` | `255.255.255.252` | `0.0.0.3` | `network 10.0.13.0 0.0.0.3 area 0` | the interfaces with an address from `10.0.13.0` to `10.0.13.3` |
| `/27` | `255.255.255.224` | `0.0.0.31` | `network 192.168.10.160 0.0.0.31 area 0` | those from `.160` to `.191` |
| `/24` | `255.255.255.0` | `0.0.0.255` | `network 172.16.3.0 0.0.0.255 area 0` | those from `172.16.3.0` to `172.16.3.255` |
| `/32` | `255.255.255.255` | `0.0.0.0` | `network 192.168.10.241 0.0.0.0 area 0` | only the interface with that exact address |
| everything | — | `255.255.255.255` | `network 0.0.0.0 255.255.255.255 area 0` | **all** the interfaces with IPv4 |

The last row is handy in a lab and dangerous in production: it turns on OSPF even where you do not want it, for example toward the provider.

> **Common mistake · The mask instead of the wildcard.** Writing `network 10.0.13.0 255.255.255.252 area 0` is the most common mistake. Do not count on the router to correct it: the right form, on the exam too, is **always** the wildcard. After every change, use `show ip protocols` (39.8) to check what was really written and on which interfaces OSPF is working.

<a id="cg-l39-01"></a>
**Guided case · CG-L39-01** · the network commands for R3-LAB

`R3-LAB` has three interfaces: G0/0/0 `10.0.13.2/30` (to R1), G0/0/1 `10.0.23.2/30` (to R-BODYSHOP), and G0/0/2 `172.16.3.1/24` (its LAN). You want to turn on OSPF in area 0 on all three, with one precise `network` command for each. Fill in the blanks.

1. `router ospf 1` and then `router-id ____`.
2. For G0/0/0: `network 10.0.13.0 ____ area 0`.
3. For G0/0/1: `network ____ 0.0.0.3 area 0`.
4. For G0/0/2: `network 172.16.3.0 ____ area 0`.
5. A single command that would cover G0/0/0 and G0/0/1 but not the LAN: `network 10.0.0.0 ____ area 0`.

<details>
<summary>Feedback</summary>

1. `router-id 3.3.3.3`.
2. `0.0.0.3` (the network is a `/30`).
3. `10.0.23.0`: the **network** address of the link, not the interface address (`10.0.23.2 0.0.0.3` would work too, because the free bits do not count, but the clean form uses the network).
4. `0.0.0.255` (a `/24` network).
5. `0.255.255.255`: “the first octet must be 10, the rest does not matter”. It covers `10.0.13.2` and `10.0.23.2`, but not `172.16.3.1`. It works, but it is less precise: if one day you added a `10.x.x.x` interface that must not speak OSPF, it would be turned on there too. A narrower wildcard is also right, such as `0.0.255.255` (“the first two octets must be 10.0”).

</details>

### Second way: OSPF directly on the interface

Instead of describing the addresses, you can go to the interface and say “you are in OSPF, process 1, area 0”:

```
R-BODYSHOP(config)# interface GigabitEthernet0/0/0
R-BODYSHOP(config-if)# ip ospf 1 area 0
```

The result is the same as with the `network` command, but this way is more explicit: when you look at the interface configuration, you know right away whether it is part of OSPF. You still have to create the process (`router ospf 1`), even if only for the router ID. If a router uses both ways for the same interface, the command on the interface wins.

> **In the real world · Which of the two?** The `network` command is the older one and the most widespread in existing networks, so you must be able to read it well. Many administrators today prefer `ip ospf … area` on the interface, because a wildcard mistake cannot turn on OSPF where you do not want it.

### Passive interfaces

There are no routers on the office LAN: only PCs, printers, and phones. Sending a Hello there every 10 seconds is useless, and also a small risk: anyone who connected a router there (or a program pretending to be one) could become R1's neighbor and advertise false networks.

The `passive-interface` command solves this: on a passive interface, OSPF **stops sending Hellos** and ignores the ones that arrive (so it does not form neighbors), but it **keeps advertising the interface's network** to the other routers.

```
R1-GARAGE(config-router)# passive-interface GigabitEthernet0/0/1
```

When there are many user-facing interfaces, you do the opposite: all passive, except those toward other routers.

```
R1-GARAGE(config-router)# passive-interface default
R1-GARAGE(config-router)# no passive-interface GigabitEthernet0/0/2
```

### The default route inside OSPF

At the garage, `R1-GARAGE` has a default route to the provider's box, and `R-BODYSHOP` has a static one to R1 (L37). With OSPF you can do better: R1 **advertises** its own default route to all the other routers.

```
R1-GARAGE(config-router)# default-information originate
```

The command works only if R1 already has a default route in its table. The other routers learn `0.0.0.0/0` as a route that is **external** to OSPF and see it in the table with the code `O*E2` (39.10). If one day R1's default route disappears, so does the advertisement. A router that brings external information into OSPF is called an **ASBR** (*Autonomous System Boundary Router*).

<a id="q-l39-07"></a>
**Stop and try · Q-L39-07** · *single choice*

What does `passive-interface GigabitEthernet0/0/1` do in the OSPF configuration?

- **A.** It shuts down interface G0/0/1.
- **B.** It removes G0/0/1's network from OSPF: the other routers no longer know it.
- **C.** It blocks user traffic on G0/0/1's LAN.
- **D.** It stops sending Hellos out of G0/0/1, but G0/0/1's network is still advertised.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The interface stays up and works normally: you turn it off with `shutdown`.
- **B.** This is the most common misunderstanding: the network is still advertised, and that is exactly the point.
- **C.** It does not touch user traffic: it only affects OSPF messages.
- **D.** Correct: no neighbors on that interface, but the LAN can still be reached from the whole network.

</details>

---

<a id="l39_8"></a>
## 39.8 Verifying: four commands

Imagine that the triangle is already configured (you will do it yourself shortly, in 39.9): R1 with `network` commands, R-BODYSHOP with `ip ospf 1 area 0` on the interfaces, R3 as in guided case CG-L39-01, and the LAN passive on each one. Here is what you see on R1, with the default reference.

<a id="t-l39-04"></a>
**Table 39.4 · T-L39-04** · the OSPFv2 verification commands

| Command | What question it answers |
| --- | --- |
| `show ip ospf neighbor` | Who are my neighbors, and what state are we in? |
| `show ip route ospf` | Which routes have I learned from OSPF, at what cost, and along which path? |
| `show ip protocols` | With which router ID, and on which networks and interfaces, is OSPF working? Which ones are passive? |
| `show ip ospf interface brief` | On which interfaces is OSPF active, in which area, and at what cost? |

**The neighbors.**

```
R1-GARAGE# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
3.3.3.3           1   FULL/BDR        00:00:36    10.0.13.2       GigabitEthernet0/0/0
2.2.2.2           1   FULL/BDR        00:00:33    192.168.10.242  GigabitEthernet0/0/2
```

Read it like this: **Neighbor ID** is the neighbor's router ID; **State** `FULL` means a complete adjacency (synchronized databases); after the slash comes the neighbor's role on that link (`BDR`: it will make sense in L40; for now, `FULL` is all you need); **Dead Time** is the 40-second countdown, which starts again from 40 with every Hello received and so moves between 30 and 40; **Address** is the address of the neighbor's interface; **Interface** is the R1 interface on which it hears the neighbor.

**The routes.**

```
R1-GARAGE# show ip route ospf
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       …

Gateway of last resort is not set

      10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
O        10.0.23.0/30 [110/2] via 192.168.10.242, 00:02:41, GigabitEthernet0/0/2
                      [110/2] via 10.0.13.2, 00:02:41, GigabitEthernet0/0/0
      172.16.0.0/24 is subnetted, 1 subnets
O        172.16.3.0 [110/2] via 10.0.13.2, 00:02:38, GigabitEthernet0/0/0
      192.168.10.0/24 is variably subnetted, 5 subnets, 3 masks
O        192.168.10.128/27 [110/2] via 192.168.10.242, 00:02:41, GigabitEthernet0/0/2
```

Each line with `O` is an OSPF route. The square brackets contain **[administrative distance / metric]**: 110 is the AD of OSPF, and 2 is the total **cost** from ES-L39-01. Then come the next hop (`via`), how long the route has existed, and the exit interface. The network `10.0.23.0/30` has **two lines**: this is the ECMP you predicted. The header lines (`is variably subnetted…`) count all the networks of that block in the table, including the connected and local ones, which are not shown here. The provider's box is not in the lab, so you see `Gateway of last resort is not set`.

**The big picture.**

```
R1-GARAGE# show ip protocols
…
Routing Protocol is "ospf 1"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Router ID 1.1.1.1
  Number of areas in this router is 1. 1 normal 0 stub 0 nssa
  Maximum path: 4
  Routing for Networks:
    10.0.13.0 0.0.0.3 area 0
    192.168.10.160 0.0.0.31 area 0
    192.168.10.240 0.0.0.3 area 0
  Passive Interface(s):
    GigabitEthernet0/0/1
  Routing Information Sources:
    Gateway         Distance      Last Update
    3.3.3.3              110      00:02:38
    2.2.2.2              110      00:02:41
  Distance: (default is 110)
```

Here you read the **router ID**, the `network` commands (with the wildcards, just as IOS understood them), the **passive** interfaces, the maximum number of equal-cost paths (`Maximum path: 4`), and, under *Routing Information Sources*, the router IDs of the routers that R1 has learned from. On R-BODYSHOP, you would find no range under `Routing for Networks:`; right after it would come the section `Routing on Interfaces Configured Explicitly (Area 0):`, with the list of interfaces configured with `ip ospf 1 area 0`.

**The interfaces and the costs.**

```
R1-GARAGE# show ip ospf interface brief
Interface    PID   Area            IP Address/Mask    Cost  State Nbrs F/C
Gi0/0/1      1     0               192.168.10.161/27  1     DR    0/0
Gi0/0/0      1     0               10.0.13.1/30       1     DR    1/1
Gi0/0/2      1     0               192.168.10.241/30  1     DR    1/1
```

The **Cost** column is the one to look at when a path is not the one you expect. `Nbrs F/C` tells you how many neighbors are in FULL out of the total: the passive LAN has 0, as it should. The *State* column will make sense in L40.

<a id="q-l39-08"></a>
**Stop and try · Q-L39-08** · *read an output*

In the line `O 172.16.3.0 [110/2] via 10.0.13.2, 00:02:38, GigabitEthernet0/0/0`, what are 110 and 2? And who is `10.0.13.2`?

<details>
<summary>Feedback</summary>

**110** is the administrative distance of OSPF; **2** is the total **cost** of the path (1 for R1's exit toward R3, and 1 for R3's LAN interface). `10.0.13.2` is the **next hop**: R3-LAB's interface on the link with R1.

</details>

---

<a id="l39_9"></a>
## 39.9 Lab: the triangle

In Packet Tracer you use three **ISR4331** routers, as in the rest of Part V: the ports are called `GigabitEthernet0/0/0`, `0/0/1`, and `0/0/2`. The provider's box is not in the lab: G0/0/0 on `R1-GARAGE`, which goes to it in the story, goes to R3-LAB here. The LANs are reduced to the essentials: one PC per router, connected directly.

Steps 1–6 complete the third session; steps 7–9 open the fourth.

<a id="f-l39-03"></a>
**Figure 39.3**

![Three routers connected in a triangle in OSPF area 0: R1-GARAGE, R-BODYSHOP, and R3-LAB, with router IDs 1.1.1.1, 2.2.2.2, and 3.3.3.3. Each router has a LAN with one PC.](../figure/L39/F-L39-03.svg)

The test triangle: R1-GARAGE, R-BODYSHOP, and R3-LAB in area 0, each with a PC on its own LAN.

<a id="t-l39-05"></a>
**Table 39.5 · T-L39-05** · lab addresses

| Router | Interface | Address | Connected to |
| --- | --- | --- | --- |
| R1-GARAGE | G0/0/0 | `10.0.13.1/30` | R3-LAB |
| R1-GARAGE | G0/0/1 | `192.168.10.161/27` | PC-OFFICE `192.168.10.175`, gateway `.161` |
| R1-GARAGE | G0/0/2 | `192.168.10.241/30` | R-BODYSHOP |
| R-BODYSHOP | G0/0/0 | `192.168.10.242/30` | R1-GARAGE |
| R-BODYSHOP | G0/0/1 | `192.168.10.129/27` | PC-BODYSHOP `192.168.10.130`, gateway `.129` |
| R-BODYSHOP | G0/0/2 | `10.0.23.1/30` | R3-LAB |
| R3-LAB | G0/0/0 | `10.0.13.2/30` | R1-GARAGE |
| R3-LAB | G0/0/1 | `10.0.23.2/30` | R-BODYSHOP |
| R3-LAB | G0/0/2 | `172.16.3.1/24` | PC-LAB `172.16.3.10`, gateway `.1` |

<a id="a-l39-01"></a>
**Activity · A-L39-01** · OSPF on the triangle, step by step

Open `L39_ospf_tre_router.pkt`. If you do not have it yet, build it with the routers, PCs, cables, and addresses in Table 39.5 (you have known how to set the addresses since L35). On all three routers, G0/0/2 is an SFP slot and needs the **GLC-T** module, installed with the router turned off, as in [A-L35-02](L35_primo_router.md#a-l35-02). If the R3-LAB port connected directly to PC-LAB stays down, put a 2960 switch in between.

1. **Starting check.** On R1, `show ip interface brief`: the three interfaces must be `up/up`. Then `show ip route`: only `C` and `L` networks. From PC-OFFICE, `ping 172.16.3.10`: it fails, because R1 does not know R3's LAN.
2. **R1 with network.** In global configuration mode:
   ```
   router ospf 1
    router-id 1.1.1.1
    network 10.0.13.0 0.0.0.3 area 0
    network 192.168.10.160 0.0.0.31 area 0
    network 192.168.10.240 0.0.0.3 area 0
    passive-interface GigabitEthernet0/0/1
   ```
   No neighbors for now: the other two routers are silent.
3. **R-BODYSHOP on the interfaces.** Create the process with `router ospf 1`, `router-id 2.2.2.2`, and `passive-interface GigabitEthernet0/0/1`; then, on **each** of the three interfaces, enter `ip ospf 1 area 0`. After a few seconds, a message like this appears:
   ```
   %OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/0/0 from LOADING to FULL, Loading Done
   ```
4. **R3-LAB on your own.** Use the commands you wrote in CG-L39-01, with the G0/0/2 LAN passive. Wait for the two `ADJCHG … to FULL` messages.
5. **Verification.** On R1: `show ip ospf neighbor` (two FULL neighbors), `show ip route ospf` (three routes, one of them with two lines), and `show ip protocols`. Compare with 39.8.
6. **Connectivity test.** From PC-OFFICE, `ping 172.16.3.10` and `tracert 172.16.3.10`. Then **save**: `copy running-config startup-config` on the three routers, and *File → Save As* with the name `L39_ospf_tre_router_fatto.pkt`. You can stop here (see the Break at the end of the activity).
7. **The fault.** On R1, interface G0/0/0, enter `shutdown`: it is like cutting the R1–R3 cable. Right after that, `show ip route ospf`. Repeat `tracert 172.16.3.10` from PC-OFFICE. Then turn the interface back on with `no shutdown`.
8. **The slow line**, in three moves, looking at `show ip ospf interface brief` on R1 each time.
   - On R1 G0/0/0 **and** on R3 G0/0/0, declare the speed: `bandwidth 100000`. Has the cost changed?
   - **On all three routers**, `router ospf 1` and `auto-cost reference-bandwidth 10000`. Before you look, calculate the new costs as in 39.5.
   - **Set the costs by hand.** In the design, the LANs are gigabit, but the network card of the Packet Tracer PCs runs at 100 Mbit/s, and the simulator may calculate a cost that differs from the design. With `ip ospf cost`, you decide: **100** on G0/0/0 of R1 and of R3, **10** on the LAN port of each router (G0/0/1 on R1 and on R-BODYSHOP, G0/0/2 on R3).

   Then `show ip route ospf`, and repeat the `tracert`.
9. **Save again**, with the same two steps and the same name: L40 and L41 start from this file, with the reference at 10,000, the slow line at cost 100, and the LANs at cost 10.

<details>
<summary>What to expect</summary>

1. The ping fails: from PC-OFFICE you usually see `Destination host unreachable`, returned by the gateway, or `Request timed out`.
2. On R1, no neighbors.
3. R1's first neighbor is R-BODYSHOP. You may see messages for more than one change of state (`from EXCHANGE to LOADING`, `from LOADING to FULL`): you will study them in L40.
4. R3 becomes FULL with R1 and with R-BODYSHOP.
5. As in 39.8. The role after the slash (`DR`, `BDR`) may differ from the one in the book: it depends on the order and the timing in which you turned on OSPF on the routers. You will understand it in L40; what matters is that the state is `FULL`.
6. The ping succeeds (sometimes the first packet is lost because of ARP). The `tracert` shows three lines: `192.168.10.161` (R1), `10.0.13.2` (R3), and finally `172.16.3.10`.
7. As soon as the link goes down, neighbor 3.3.3.3 disappears and the routes are recalculated: `172.16.3.0` is now `[110/3] via 192.168.10.242`. The `tracert` goes through the body shop: `192.168.10.161`, `192.168.10.242`, `10.0.23.2`, `172.16.3.10`. This is the answer to Marta's question.
8. After `bandwidth 100000`, the cost of G0/0/0 stays at **1**: with the default reference, 100 Mbit/s and 1 Gbit/s cost the same. After `auto-cost reference-bandwidth 10000` on all three, the IOS calculation gives **100** to G0/0/0 and **10** to the gigabit links; in Packet Tracer, G0/0/0 or the LAN port may show a different number. With `ip ospf cost`, the values are certain: G0/0/0 on R1 and on R3 **100**, all the other interfaces **10**. R1's routes become `10.0.23.0/30 [110/20]`, `192.168.10.128/27 [110/20]`, and `172.16.3.0 [110/30]`, all via `192.168.10.242`. The `tracert` goes through the body shop even though the direct link is up. If the costs do not add up, check that you have not forgotten the reference on one router, or `ip ospf cost 10` on a LAN port: calculated at 100 Mbit/s, the LAN would cost 100, and the totals to the body shop and to R3 would become 110 and 120.

In Packet Tracer, the `ADJCHG` message may have a slightly different format. Two more harmless differences: `show ip protocols` on R-BODYSHOP may not list the interfaces turned on with `ip ospf 1 area 0`, and the last column of `show ip ospf interface brief` may say `0/0` even when the neighbors are there. For the neighbors, trust `show ip ospf neighbor`.

</details>

> **Break · end of the third session (after step 6).** OSPF works: you have earned the rest. When you come back, open the file again, wait a minute, and, before you touch anything, answer: what does `network 10.0.13.0 0.0.0.3 area 0` do? In the line `[110/2]`, what are the two numbers? The answers are in [39.7](#l39_7) and [39.8](#l39_8). Then continue from step 7.

<a id="a-l39-02"></a>
**Activity · A-L39-02** · variation without instructions: a path that you choose

Work on a **copy** of the saved file (*Save As*, `L39_variante.pkt`): you need the original intact in L40. Remove the slow line: on G0/0/0 of R1 and of R3, enter `ip ospf cost 10`, and leave the reference at 10,000 everywhere. Now every interface costs 10.

Goal: the traffic **from R1 to R3's LAN** must go through the body shop, and you may change **only one value on only one router**, without touching the bandwidth or the reference. Then look at the **return** traffic, from R3 to R1's LAN: which path does it take? First predict the costs in your notebook; then check with `show ip route ospf` on R1 and R3 and with `tracert` from the two PCs.

<details>
<summary>What to expect</summary>

One solution: `ip ospf cost` on R1 G0/0/0, with a value of **at least 21**. With 21 or more, the direct path costs at least 31, and the one through the body shop 10 + 10 + 10 = **30**: the body shop wins. With **exactly 20**, both paths cost 30 and you have ECMP (two lines in the table). With less than 20, the direct path stays.

The return, from R3 to `192.168.10.160/27`, **does not change**: R3's G0/0/0 (10) plus R1's LAN (10) = 20, against 30 through the body shop. The traffic goes one way and comes back another: this is called **asymmetric routing**. The cost of a link is counted **on the side that the packets leave from**: to make a link “expensive” in both directions, you must change the cost at **both** ends.

</details>

<a id="ct-l39-01"></a>
**Your turn · CT-L39-01** · four sites on paper

A (made-up) company has a headquarters H and three sites S1, S2, and S3, all running OSPF in area 0 with `auto-cost reference-bandwidth 10000` on all the routers. The links: H–S1 at 1 Gbit/s; H–S2 at 100 Mbit/s; S1–S2 at 1 Gbit/s; S1–S3 at 100 Mbit/s; S2–S3 at 1 Gbit/s. S3's LAN is gigabit.

1. Calculate the cost of each link.
2. From H, what is the best path to S3's LAN, with what total cost and what first hop?
3. Do the calculation again with the **default** reference. What changes?

<details>
<summary>Solution</summary>

1. Gigabit: 10,000 ÷ 1000 = **10**; 100 Mbit/s: 10,000 ÷ 100 = **100**.
2. The main paths: H → S2 → S3 costs 100 + 10 + 10 (LAN) = 120; H → S1 → S3 costs 10 + 100 + 10 = 120; H → S1 → S2 → S3 costs 10 + 10 + 10 + 10 = **40**. The path with **more routers** wins, because it is gigabit all the way: cost **40**, first hop **S1**.
3. With the default reference, all the links cost 1: H → S1 → S3 and H → S2 → S3 both cost **3** (ECMP, first hops S1 and S2), and H → S1 → S2 → S3 costs 4. OSPF would split the traffic between two paths that **both** have a 100 Mbit/s stretch, and ignore the one that is gigabit all the way.

</details>

---

<a id="l39_10"></a>
## 39.10 At the garage: from the test to the real network

The test on the simulator convinces Marta: “A network that finds its own way: I want that between the garage and the body shop too. The third site stays on paper for now.” The technician suggests doing it at the end of the day, when the body shop closes. You prepare the commands, and he checks them.

The company has only two routers and one link between them: if it fails, OSPF cannot invent another one. But the networks are learned automatically, R-BODYSHOP gets its default route from R1, and on the day the third site opens, with the triangle, there really will be a backup.

`R1-GARAGE` has many networks (the subinterfaces from L36, the link to the body shop, the transit link to the provider's box), so you use two broad `network` commands and make all the interfaces passive except the one to the body shop:

```
R1-GARAGE(config)# router ospf 1
R1-GARAGE(config-router)# router-id 1.1.1.1
R1-GARAGE(config-router)# network 192.168.10.0 0.0.0.255 area 0
R1-GARAGE(config-router)# network 192.168.11.0 0.0.0.127 area 0
R1-GARAGE(config-router)# passive-interface default
R1-GARAGE(config-router)# no passive-interface GigabitEthernet0/0/2
R1-GARAGE(config-router)# default-information originate
```

The first `network` covers all the `192.168.10.x` networks: VLANs 10, 20, 30, 40, and 99, the link to the body shop, and **also** the transit network `192.168.10.244/30` to the provider's box. Thanks to `passive-interface default`, though, G0/0/0 does not send Hellos to the provider's box: the transit network is only advertised. The second `network` covers VLAN 50 (`192.168.11.0/26`) and VLAN 60 (`192.168.11.64/27`): `0.0.0.127` goes from `.0` to `.127`.

On `R-BODYSHOP` you use the interface method:

```
R-BODYSHOP(config)# router ospf 1
R-BODYSHOP(config-router)# router-id 2.2.2.2
R-BODYSHOP(config-router)# passive-interface GigabitEthernet0/0/1
R-BODYSHOP(config-router)# exit
R-BODYSHOP(config)# interface GigabitEthernet0/0/0
R-BODYSHOP(config-if)# ip ospf 1 area 0
R-BODYSHOP(config-if)# interface GigabitEthernet0/0/1
R-BODYSHOP(config-if)# ip ospf 1 area 0
```

The adjacency comes up in less than a minute. But on R1, `show ip route ospf` is **empty**. Why? Because R1 still has the **static route** from L37 to the body shop's LAN: same prefix, AD 1 against 110. The static route wins, and the OSPF route stays out of the table. The same happens on R-BODYSHOP with the default route. The garage's networks, on the other hand, appear on R-BODYSHOP right away, because there is no static route there for the same prefixes: the default route is a different route, with a shorter prefix.

The technician nods: “Now the static routes can go.” With `show running-config | include ip route`, you find the lines from L37 and delete them by putting `no` in front of the **same** command:

```
R1-GARAGE(config)# no ip route 192.168.10.128 255.255.255.224 192.168.10.242
R-BODYSHOP(config)# no ip route 0.0.0.0 0.0.0.0 192.168.10.241
```

You do **not** remove R1's default route to the provider's box: it is the one that `default-information originate` advertises.

```
R-BODYSHOP# show ip route ospf
…
Gateway of last resort is 192.168.10.241 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 192.168.10.241, 00:00:41, GigabitEthernet0/0/0
      192.168.10.0/24 is variably subnetted, 10 subnets, 5 masks
O        192.168.10.0/25 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.10.160/27 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.10.192/28 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.10.208/28 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.10.224/28 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.10.244/30 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
      192.168.11.0/24 is variably subnetted, 2 subnets, 2 masks
O        192.168.11.0/26 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.11.64/27 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
```

Read the first line: `O*E2` means an OSPF route (**O**), a candidate for default route (**\***), **external type 2** (**E2**: it comes from outside OSPF, and its metric stays the one that was advertised, 1 here, without adding the internal costs). The `Gateway of last resort` is now R1. All the garage's networks have cost 2: R-BODYSHOP's exit interface (1) plus R1's interface (1).

One last check: a ping from the body shop's PC to the shop server (`192.168.10.170`) and to an external site. Everything answers. The technician saves the configurations with `copy running-config startup-config` on both routers and writes in the network notebook: “OSPF area 0 between R1 and R-BODYSHOP; static routes between the two sites removed; default route advertised by R1”.

> **In the real world · The reference in production.** The garage has only one path between its sites, so the default reference causes no problems and you leave it as it is. Many companies, however, raise it from day one (to 10,000 or 100,000, that is, 10 or 100 Gbit/s) on **all** the routers, so that they do not have to come back to it when there are many paths.

<a id="q-l39-09"></a>
**Stop and try · Q-L39-09** · *single choice*

After you turn on OSPF, `show ip route ospf` on R1 does not show the body shop's LAN, even though neighbor 2.2.2.2 is FULL. What is the most likely cause?

- **A.** The body shop's LAN is passive, so it is not advertised.
- **B.** A static route to the same network, with AD 1, beats the OSPF one.
- **C.** R1 must receive the default route first.
- **D.** The process ID of R-BODYSHOP is different from that of R1.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** A passive interface does not send Hellos, but its network is advertised all the same (39.7).
- **B.** Correct: when the prefix is the same, the administrative distance decides ([34.5 in L34](L34_router_decide.md#l34_5)), and the static route from L37 wins.
- **C.** The default route has nothing to do with learning the other networks.
- **D.** The process ID is local: if the neighbor is FULL, the two are talking to each other just fine.

</details>

---

<a id="l39_11"></a>
## 39.11 Explain it in your own words

<a id="e-l39-01"></a>
**Explain it in your own words · E-L39-01** · *open answer*

Marta asks you: “So now the routers talk to each other. But what do they say, and how do they decide the path?” Answer her in 6–8 lines, without any unexplained acronyms. Use the words neighbors, map, and cost.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the routers **introduce themselves** to their neighbors with periodic messages and notice when one goes silent;
- explains that each one describes **its own links** and that together they all build the **same map**;
- explains that each one calculates the path with the lowest **sum of the costs**, and that the cost depends on the **speed** of the links;
- connects all this to the **fault**: if a link fails, they recalculate on their own.

**Example:** “Every ten seconds, each router says hello to the routers next to it: that way it knows who its neighbors are, and it notices if one stops answering. Then each one tells the others which links it has and how fast they are, and in the end they all hold the same map of the network. On that map, each router calculates the cheapest path to every network: each stretch has a cost, which is lower if the link is fast, and the path with the lowest sum wins. If a link breaks, the map changes, and the routers recalculate in a few seconds, without anyone having to step in.”

</details>

---

<a id="l39_r2"></a>
## Summary

- **Static** routes do not adapt to faults; a **dynamic** routing protocol lets the routers learn the networks and recalculates the paths. **OSPF** is a **link-state** IGP and an open standard (OSPFv2, RFC 2328), AD **110**.
- **Hello** every **10 s** to **`224.0.0.5`**, dead interval **40 s**; OSPF sits inside IP, protocol **89**. Two routers are **neighbors** when each one reads its own router ID in the other's Hello; they are **adjacent** (FULL) when they have synchronized their databases. To become neighbors, they must match on area, subnet and mask, timers, and authentication (L40).
- Each router describes its links in an **LSA** (type 1 *Router*; type 2 *Network*, from the DR, L40); the LSAs make up the **LSDB**, which is **identical** across the whole area. The CCNA uses **area 0**.
- **SPF** (Dijkstra) calculates, from each router, the shortest path tree. **Cost** = reference ÷ bandwidth, a whole number, minimum **1**; the default reference is **100 Mbit/s**, so Fa, Gi, and 10G cost **1**. You change it with `auto-cost reference-bandwidth` (in Mbit/s) **on all the routers**, or per interface with `ip ospf cost` and `bandwidth`. When costs are equal, **ECMP** (up to 4).
- **Router ID** (32 bits): the `router-id` command, then the highest active loopback, then the highest active interface. It is chosen at startup: to change it, use `clear ip ospf process`.
- Configuration: `router ospf 1` (local process ID); `network <address> <wildcard> area 0` or `ip ospf 1 area 0` on the interface; `passive-interface` (no Hellos or neighbors, network advertised); `default-information originate` (advertises the default route that the router already has: `O*E2` on the others).
- Verification: `show ip ospf neighbor`, `show ip route ospf` (`[110/cost]`), `show ip protocols`, `show ip ospf interface brief`.

---

<a id="l39_v"></a>
## 39.12 Lesson quiz

Ten questions; the last four review L14, L15, L17, and L06. Write down how sure you are, then check in section 39.13.

<a id="v-l39-01"></a>
### V-L39-01 · calculation

With `auto-cost reference-bandwidth 1000` on all the routers, how much do a FastEthernet interface (100 Mbit/s) and a GigabitEthernet interface cost?

<a id="v-l39-02"></a>
### V-L39-02 · scenario

Four routers in area 0. Interface costs (the same at both ends): A–B 1, B–D 100, A–C 10, C–D 10; D's LAN interface costs 1. From A, which path does OSPF choose to D's LAN, with what total cost and what first hop?

<a id="v-l39-03"></a>
### V-L39-03 · single choice

A router without the `router-id` command has: Loopback0 `10.255.255.1` (active), G0/0/0 `192.168.1.1` (active), G0/0/1 `172.16.0.1` (active). What is its OSPF router ID?

- **A.** `192.168.1.1`
- **B.** `172.16.0.1`
- **C.** `10.255.255.1`
- **D.** None, until you enter `router-id`.

<a id="v-l39-04"></a>
### V-L39-04 · find the mistake

R3-LAB does not become a neighbor of R-BODYSHOP, while with R1 everything is FULL. Addresses: G0/0/0 `10.0.13.2/30`, G0/0/1 `10.0.23.2/30`, G0/0/2 `172.16.3.1/24`. Configuration:

```
router ospf 1
 router-id 3.3.3.3
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.32.0 0.0.0.3 area 0
 network 172.16.3.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/0/2
```

Find the mistake and write the correction.

<a id="v-l39-05"></a>
### V-L39-05 · read an output

```
R-BODYSHOP# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/DR         00:00:34    192.168.10.241  GigabitEthernet0/0/0
3.3.3.3           1   FULL/BDR        00:00:38    10.0.23.2       GigabitEthernet0/0/2
```

How many neighbors does R-BODYSHOP have? Which routers are they? Are the databases synchronized? Through which of its interfaces does R-BODYSHOP reach R3-LAB?

<a id="v-l39-06"></a>
### V-L39-06 · multiple choice (more than one correct answer)

On R1 you enter `passive-interface GigabitEthernet0/0/1` (the office LAN). What effects does it have? Select all the correct answers.

- **A.** R1 stops sending Hellos on G0/0/1.
- **B.** G0/0/1's network is still advertised to the other routers.
- **C.** G0/0/1's network disappears from the other routers' tables.
- **D.** A router connected to the office LAN by mistake cannot become R1's neighbor.
- **E.** The office PCs can no longer use R1 as their gateway.

<a id="v-l39-07"></a>
### V-L39-07 · review L14 · single choice

Hellos go to `224.0.0.5`. What type of address is it?

- **A.** An RFC 1918 private address
- **B.** A documentation address
- **C.** A broadcast address
- **D.** A multicast address

<a id="v-l39-08"></a>
### V-L39-08 · review L15 · single choice

The garage's VLAN 99 is `192.168.10.224/28`. Which command turns on OSPF on the interface in that network and covers exactly that range, nothing wider?

- **A.** `network 192.168.10.224 0.0.0.15 area 0`
- **B.** `network 192.168.10.224 255.255.255.240 area 0`
- **C.** `network 192.168.10.224 0.0.0.16 area 0`
- **D.** `network 192.168.10.224 0.0.0.31 area 0`

<a id="v-l39-09"></a>
### V-L39-09 · review L17 · true or false, with reasons

“On `R1-GARAGE`, the command `network 192.168.10.0 0.0.0.255 area 0` also turns on OSPF on interface G0/0/0 toward the provider's box, `192.168.10.245/30`.”

<a id="v-l39-10"></a>
### V-L39-10 · review L06 · single choice

You want a reference bandwidth of **10 Gbit/s**. Which value do you enter in `auto-cost reference-bandwidth`?

- **A.** `10`
- **B.** `10000`
- **C.** `10000000`
- **D.** `1250`

---

<a id="l39_s"></a>
## 39.13 Explained solutions

<a id="s-v-l39-01"></a>
### Solution V-L39-01

FastEthernet: 1000 ÷ 100 = **10**. GigabitEthernet: 1000 ÷ 1000 = **1**. With this reference, gigabit and 10 Gigabit interfaces would still cost the same (1). Reread [39.5](#l39_5).

<a id="s-v-l39-02"></a>
### Solution V-L39-02

Through B: 1 + 100 + 1 = 102. Through C: 10 + 10 + 1 = **21**. OSPF chooses **A → C → D**, cost **21**, first hop **C**. The path through B has a cheaper first stretch, but the B–D stretch ruins it: what counts is the sum. Reread [ES-L39-01](#es-l39-01).

<a id="s-v-l39-03"></a>
### Solution V-L39-03

**Correct answer: C.**

- **A.** It is the highest address, but active loopbacks come before physical interfaces.
- **B.** It is neither the highest address nor a loopback.
- **C.** Correct: without `router-id`, the active loopback with the highest address wins, even if it is lower than the physical interfaces.
- **D.** In OSPFv2 the router ID is chosen automatically, as long as there is at least one active IPv4 address.

Reread [39.6](#l39_6).

<a id="s-v-l39-04"></a>
### Solution V-L39-04

The second `network` contains `10.0.32.0` instead of `10.0.23.0`: two digits are swapped. The address of G0/0/1, `10.0.23.2`, does not fall in the range `10.0.32.0`–`10.0.32.3`, so OSPF **is not active** on G0/0/1: no Hellos to R-BODYSHOP, and R3 does not advertise the network `10.0.23.0/30`. Correction:

```
router ospf 1
 no network 10.0.32.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
```

`show ip protocols` would have shown the wrong range under *Routing for Networks*. Reread [39.7](#l39_7).

<a id="s-v-l39-05"></a>
### Solution V-L39-05

**Two** neighbors: **1.1.1.1** (R1-GARAGE) and **3.3.3.3** (R3-LAB). Both are in **FULL**: synchronized databases. R-BODYSHOP reaches R3-LAB through **GigabitEthernet0/0/2**, at the address `10.0.23.2`. `DR` and `BDR` after the slash are the neighbors' roles on those links: you will see them in L40. Reread [39.8](#l39_8).

<a id="s-v-l39-06"></a>
### Solution V-L39-06

**Correct answers: A, B, D.**

- **A.** Correct: this is the main effect.
- **B.** Correct: the network stays in OSPF, and the other routers can still reach it.
- **C.** This is the typical misunderstanding: passive does not mean excluded.
- **D.** Correct: without Hellos, no neighbor relationship can form, and that is a security advantage.
- **E.** User traffic has nothing to do with it: G0/0/1 still works as the gateway.

Reread [39.7](#l39_7).

<a id="s-v-l39-07"></a>
### Solution V-L39-07

**Correct answer: D.**

- **A.** The private ranges are `10/8`, `172.16/12`, and `192.168/16`.
- **B.** The documentation blocks are `192.0.2.0/24`, `198.51.100.0/24`, and `203.0.113.0/24`.
- **C.** The limited broadcast address is `255.255.255.255`; OSPF uses multicast precisely so that it does not disturb everyone.
- **D.** Correct: `224.0.0.0/4` is multicast; `224.0.0.5` is the “all OSPF routers” group.

Reread [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

<a id="s-v-l39-08"></a>
### Solution V-L39-08

**Correct answer: A.**

- **A.** Correct: `/28` = `255.255.255.240`, wildcard 255 − 240 = **15**.
- **B.** This is the mask, not the wildcard (39.7, common mistake).
- **C.** 16 is the block size; the wildcard is the block size minus 1.
- **D.** `0.0.0.31` is the wildcard of a `/27`: it would also cover `.240`–`.255`, that is, the link to the body shop and the transit link.

Reread [15.2.1 in L15](L15_subnetting_1.md#l15_2_1).

<a id="s-v-l39-09"></a>
### Solution V-L39-09

**True.** `192.168.10.245` falls in `192.168.10.0`–`192.168.10.255`: the `network` command with the wildcard `0.0.0.255` covers the whole `/24` block, which contains **all** the `192.168.10.x` networks of the VLSM plan from L17, including the transit network. That is why R1 uses `passive-interface default` in 39.10: the transit network is advertised, but the provider's box does not receive any Hellos. Reread [17.6 in L17](L17_subnetting_3.md#l17_6).

<a id="s-v-l39-10"></a>
### Solution V-L39-10

**Correct answer: B.**

- **A.** The value is in **Mbit/s**, not in Gbit/s: `10` would mean 10 Mbit/s.
- **B.** Correct: 10 Gbit/s = 10 × 1000 Mbit/s = **10,000** Mbit/s.
- **C.** That would be 10,000,000 Mbit/s, that is, 10 Tbit/s: you used kbit/s (and IOS would reject the value: the maximum is 4294967).
- **D.** You divided by 8: you confused bits and bytes.

Reread [6.3 in L06](L06_velocita_e_misure.md#l06_3).

---

<a id="l39_k"></a>
## 39.14 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L39-01 | Is OSPF distance vector or link-state? AD? | Link-state; AD 110 |
| K-L39-02 | Default Hello and dead intervals on Ethernet? | 10 s and 40 s |
| K-L39-03 | Which address do OSPFv2 Hellos go to? Which IP protocol? | `224.0.0.5`; IP protocol 89 |
| K-L39-04 | What is the LSDB? | The map made up of all the LSAs; identical on all the routers in the area |
| K-L39-05 | Type 1 and type 2 LSAs? | Type 1 Router LSA (every router); type 2 Network LSA (the DR, on shared networks) |
| K-L39-06 | Cost formula and default reference? | Reference ÷ bandwidth, whole number, minimum 1; 100 Mbit/s |
| K-L39-07 | Why do Fa and Gi cost the same by default? | 100 ÷ 100 = 1 and 100 ÷ 1000 → minimum 1 |
| K-L39-08 | Order for choosing the router ID? | `router-id`; highest active loopback; highest active interface |
| K-L39-09 | What does `network 10.0.13.0 0.0.0.3 area 0` do? | Turns on OSPF in area 0 on the interfaces with an address from `10.0.13.0` to `10.0.13.3` |
| K-L39-10 | `passive-interface` and `default-information originate`? | No Hellos, but the network is advertised; advertises into OSPF the default route that the router already has (`O*E2`) |

---

<a id="l39_f"></a>
## Lesson sources

- J. Moy, *OSPF Version 2*, RFC 2328, 1998: Hello, neighbor states, type 1 and type 2 LSAs, flooding, LSRefreshTime of 30 minutes, SPF calculation.
- E. W. Dijkstra, *A note on two problems in connexion with graphs*, Numerische Mathematik 1, 1959 (the shortest path algorithm).
- IANA, *Protocol Numbers* (OSPF = 89) and *IPv4 Multicast Address Space Registry* (`224.0.0.5` AllSPFRouters, `224.0.0.6` AllDRouters).
- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, OSPF chapter, and, for `maximum-paths`, *IP Routing Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*: `router ospf`, `network … area`, `ip ospf … area`, `passive-interface`, `auto-cost reference-bandwidth` (default 100 Mbit/s), `default-information originate`, router ID selection, `maximum-paths` (default 4).
- Cisco, *Cisco IOS IP Routing: OSPF Command Reference*: format of `show ip ospf neighbor` and `show ip ospf interface brief`; *Protocol-Independent Command Reference*: format of `show ip protocols`.
- W. Odom, *CCNA 200-301 Official Cert Guide, Volume 1*, 2nd edition, Cisco Press, excerpt *Implementing OSPFv2 Using Interface Subcommands* (`show ip protocols` with OSPF turned on per interface): <https://www.ciscopress.com/articles/article.asp?p=3197438&seqNum=4>.
- Cisco Networking Academy, *Lab 11.6.1: Basic OSPF Configuration Lab*, 2007 (text of the messages for the router ID and the reference bandwidth, confirmation prompt of `clear ip ospf process`): <https://community.cisco.com/legacyfs/online/legacy/8/9/9/68998-OSPF%20Lab11-1.pdf>.
- Cisco Networking Academy, *Packet Tracer* activities: 2.2.13 *Point-to-Point Single-Area OSPFv2 Configuration* (OSPF turned on at the interface), 2.7.1 *Single-Area OSPFv2 Configuration* (reference, cost set by hand), 2.4.11 *Modify Single-Area OSPFv2* (`bandwidth` on a serial interface). Copies hosted by Radford University: <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/2.2.13%20Packet%20Tracer%20-%20Point-to-Point%20Single-Area%20OSPFv2%20Configuration.docx>, <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/2.7.1%20Packet%20Tracer%20-%20Single-Area%20OSPFv2%20Configuration.docx>, <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/2.4.11%20Packet%20Tracer%20-%20Modify%20Single-Area%20OSPFv2.docx>.
- Cisco, official exam topics for 200-301 v2.0, objectives 3.3.a and 3.3.d.

The outputs are reconstructed from the configuration shown and shortened with `…`; the order of the lines, the times, and the DR/BDR roles change from one run to the next. The four-site company in CT-L39-01 is invented.

---

[← Lesson 38 · IPv6 static routes](L38_statiche_ipv6.md) · [Contents](../README.md#contents) · [Lesson 40 · OSPFv2: point-to-point and broadcast →](L40_ospf_reti.md)
