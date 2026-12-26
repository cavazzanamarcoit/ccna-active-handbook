<a id="l69"></a>
# Lesson 69 · Multi-area OSPF

*Part XI · Beyond the exam*

| | |
| --- | --- |
| **Time** | About two hours. The natural break is after section 69.5. |
| **You need** | A notebook, and Packet Tracer for the lab in section 69.9 (file `L69_ospf_due_aree.pkt`, a variation of the triangle from L39). |
| **Before this lesson** | [L39 OSPF](L39_ospf.md#l39) (LSAs, LSDB, SPF, cost) and [L40 Network types](L40_ospf_reti.md#l40) (DR, adjacencies). You read about summarizing networks in [17.6 in L17](L17_subnetting_3.md#l17_6). |
| **CCNA v2.0 exam** | **Beyond the exam**: the exam topics ask for single-area OSPF. This is the first topic you will find when you go further, for example toward the CCNP. |

**By the end of this lesson, you will be able to:**

1. explain **why** a large OSPF network is divided into **areas**, and why they all connect to **area 0**;
2. recognize an **ABR** and an **ASBR** and say what each one does;
3. say in simple words what **type 1, 2, 3, and 5** LSAs carry and how far they travel;
4. read **`O`**, **`O IA`**, and **`O*E2`** routes in the table and predict which one wins;
5. calculate a summary, configure it on the ABR with **`area N range`**, and explain the route to **`Null0`** that appears by itself.

---

<a id="l69_1"></a>
## 69.1 Today's problem: the port that keeps flapping

You have finished the exam topics. From here on, nobody is testing you: you keep going because the garage's network, and the ones you will work on later, keep growing.

Rossi Tires, the store you designed in [L66](L66_progetto_finale.md#l66), has opened. Marta looks at the sheet with the three sites and asks the question you have learned to expect:

> “Three sites are fine. But what if one day there were thirty? This business of routers telling each other everything: does it still hold up?”

The technician does not answer right away. In the simulator, the technician reopens the triangle from L39 and turns off one link, so that the three routers are left **in a row**: `R1-GARAGE`, `R-BODYSHOP`, `R3-LAB`. `R3-LAB` gets three test networks, in addition to the one it already had. Then, on R3, the technician turns one of those networks off and on ten times in a row, as a port with a faulty cable would do.

“Look at R1,” says the technician, and types `show ip ospf`: the line *SPF algorithm executed* counts how many times the router has redone the calculation, and the number keeps going up. “R1 is at the other end; it will never use that network. And yet every time the network goes up or down, R1 receives the news and **redoes the whole calculation**. With three routers, that takes the blink of an eye. With three hundred, every router works because of everyone else's faulty cables. And look at the table: four networks over there, four lines over here.”

This is a test setup, not the real network: in the lab, port G0/0/2 on R-BODYSHOP goes to R3-LAB, as in L39, while at the real body shop, since L59, that port has been used by the second Internet line.

Today you will see the two remedies: **areas**, which keep the noise inside a fence, and **summaries**, which shorten the tables.

<a id="l69_p"></a>
### Take a guess

<a id="p-l69-01"></a>
**Take a guess · P-L69-01** · *prediction*

An OSPF network is divided into two areas. Inside area 1, a port keeps going up and down. Which routers redo the full path calculation (SPF) every time?

- **A.** All the routers in the network.
- **B.** Only the routers that have an interface in area 1.
- **C.** Only the router with the faulty port.
- **D.** None: areas block all news.

<a id="p-l69-02"></a>
**Take a guess · P-L69-02** · *prediction*

A router advertises to the others “you can reach all of `172.16.0.0/22` through me”, instead of the four `/24` networks that make it up. Today the network `172.16.2.0/24` is down. A packet for `172.16.2.50` arrives. What is the right thing for that router to do with it?

- **A.** Send it to its own default route.
- **B.** Discard it.
- **C.** Send it to one of the other three networks, the closest one.
- **D.** Hold it until the network comes back.

You will find the answers in sections 69.2 and 69.7.

<a id="l69_r"></a>
### What you need to know already

<a id="r-l69-01"></a>
**Quick check · R-L69-01**

What do all the routers in the same OSPF area have in common, and what does each one calculate for itself?

<details>
<summary>Feedback</summary>

They have **exactly the same LSDB**, the map made of LSAs. Each router uses SPF to calculate for itself the tree of shortest paths, starting from itself, and so its own routing table. Reread [39.4 in L39](L39_ospf.md#l39_4) and [39.5](L39_ospf.md#l39_5).

</details>

<a id="r-l69-02"></a>
**Quick check · R-L69-02**

Who writes the type 2 LSA, and on which network type?

<details>
<summary>Feedback</summary>

The **DR**, on **broadcast** segments. On a point-to-point link there is no DR and no type 2 LSA. Reread [40.3 in L40](L40_ospf_reti.md#l40_3).

</details>

<a id="r-l69-03"></a>
**Quick check · R-L69-03**

The table contains `172.16.0.0/22` toward one router and `172.16.1.0/24` toward another. Where does a packet for `172.16.1.9` go?

<details>
<summary>Feedback</summary>

To the `/24`: the **longest prefix** always wins, before distance and metric are considered. Reread [34.4 in L34](L34_router_decide.md#l34_4).

</details>

---

<a id="l69_2"></a>
## 69.2 Why divide

In a single area, every router has the complete map. That is OSPF's strength and, as the network grows, also its burden. Three things increase with the number of routers and links:

- the **map**: more LSAs to keep in memory and to refresh;
- the **calculation**: every time a router LSA or a network LSA changes, **all** the routers in the area run SPF again;
- the **table**: one line for every network, in every router, including networks that the router has no interest in.

The second point is the most annoying, because it turns a **local** defect (a loose connector, in one store) into work **for everyone**.

The solution is to stop telling everything to everyone. You divide the network into **areas**: groups of routers that share the **detailed** map among themselves and tell everyone else only “you can reach these networks through me, at this cost”.

Think of a road atlas. To get around a city you need the map with all its streets; to travel to another city, the highway map is enough, and the street map of that city matters only to the people who live there. If an alley there is closed for repairs, your map does not change.

Here is the answer to **P-L69-01**: it is **B**. The detailed map of area 1 is held only by the routers that have an interface **in that area**, and only they run a full SPF when it changes. Not all the routers (**A**): this is the advantage of areas. Not only the router with the faulty port (**C**): all the routers that have the same map must update it. And it is not true that nothing is known outside the area (**D**): if a network disappears, the others receive the news “that network is gone” and remove it from the table. This is a light touch-up, not a recalculation of the whole map; with the summaries in 69.6, often not even that news arrives.

> **In the real world · How many routers per area?** Old guides recommended no more than 50 routers per area. Today's devices can handle many more, and networks with hundreds of routers run in a single area. There is no magic number: what counts is how stable the links are, how powerful the smallest router is, and how much you want to **contain faults**. Dividing has a price: more to understand, and more possible mistakes.

<a id="q-l69-01"></a>
**Stop and try · Q-L69-01** · *multiple choice (more than one correct answer)*

Which of these are real advantages of an OSPF network divided into areas? Select all the correct answers.

- **A.** An unstable link causes SPF recalculations only in its own area.
- **B.** Each router keeps a smaller detailed map.
- **C.** Routers in different areas no longer need OSPF.
- **D.** At the boundary between areas, you can summarize networks.
- **E.** User packets travel encrypted from one area to another.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D.**

- **A.** Correct: the noise stays inside the fence.
- **B.** Correct: only the detailed LSAs of its own area.
- **C.** They still speak OSPF: OSPF itself carries the information from one area to another.
- **D.** Correct: for networks inside OSPF, the boundary between areas is the only place where you can do it (69.6).
- **E.** Areas are about exchanging routing information, not about protecting traffic: for that there is IPsec (L59).

</details>

---

<a id="l69_3"></a>
## 69.3 The backbone and the border routers

You cannot connect areas to each other in just any way. There is only one rule:

> Every area must touch **area 0**, the **backbone**. Traffic from one area to another goes through area 0.

Imagine a star: area 0 in the center, the others around it. Area 1 and area 2 do not exchange networks directly: the news goes through the center. A router with one port in area 1 and one in area 2, but none in area 0, does not connect them. If, however, the router they share **also** touches area 0, that router is itself a piece of the center, and the traffic between the two areas goes through it.

Why so strict? **Inside** an area every router has the map, and with the map nobody goes around in circles. **Between** areas, however, the routers tell each other only “this network is this far from me”: this is the road-sign logic of distance vector protocols ([39.2 in L39](L39_ospf.md#l39_2)), which can create loops if no precautions are taken. Because everyone must go through the center, the loop cannot form.

Areas have a number (`0`, `1`, `51`…), which can also be written like an address: `0.0.0.1` is area 1. It is only a label, but all the routers in the area must use **the same one**: the area is written in the Hellos and, if it does not match, two routers do not become neighbors ([40.6 in L40](L40_ospf_reti.md#l40_6)).

Notice something that is confusing at first: in OSPF, it is the **interface** that belongs to an area, not the router. The same router can have one port in area 0 and one in area 1. This is where the roles come from.

<a id="t-l69-01"></a>
**Table 69.1 · T-L69-01** · router roles in a multi-area network

| Role | What it is | In the lab |
| --- | --- | --- |
| **Internal router** | all its OSPF interfaces are in a single area | `R3-LAB` (area 1), `R1-GARAGE` (area 0) |
| **Backbone router** | at least one interface in area 0 | `R1-GARAGE`, `R-BODYSHOP` |
| **ABR** (*Area Border Router*) | interfaces in two or more areas, one of which is area 0 | `R-BODYSHOP` |
| **ASBR** (*Autonomous System Boundary Router*) | brings into OSPF routes that come **from outside** OSPF | `R1-GARAGE`, which advertises the default route |

A router can have several roles at once. The ABR has **one map for each area** it touches, keeps the maps separate, and advertises a condensed version of each one to the other side. You have already seen an ASBR: R1 has been one ever since it received the command `default-information originate` in [39.7](L39_ospf.md#l39_7).

<a id="f-l69-01"></a>
**Figure 69.1**

![Three routers in a row: R1 in area 0, R-BODYSHOP on the boundary between area 0 and area 1, R3 in area 1. When one of R3's networks goes down, only R3 and R-BODYSHOP, which have the map of area 1, recalculate the paths. At most, R1 receives a short notice about the network that disappeared.](../figure/L69/F-L69-01.svg)

Two areas and their boundary: a network on R3 that comes and goes creates extra work only in area 1; the ABR passes only short notices to area 0.

> **Under the hood · What if an area does not touch the backbone?** It happens when two companies merge and an area gets attached where it should not be. OSPF provides a remedy, the **virtual link**: an extension of area 0 through another area. It is a patch, useful during a migration; you do not use it in new designs.

<a id="q-l69-02"></a>
**Stop and try · Q-L69-02** · *single choice*

A router has G0/0/0 in area 0, G0/0/1 in area 0, and G0/0/2 in area 5. It does not import any routes from outside OSPF. What is its role?

- **A.** ASBR
- **B.** DR
- **C.** Internal router
- **D.** ABR

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** An ASBR brings in external routes: the question says that this router does not.
- **B.** The DR is a role on a broadcast **segment** (L40): it has nothing to do with areas.
- **C.** An internal router has all its interfaces in the same area.
- **D.** Correct: it has interfaces in two areas, and one of them is the backbone.

</details>

---

<a id="l69_4"></a>
## 69.4 The LSA records: 1, 2, 3, and 5

In L39 you saw type 1 and type 2 LSAs, and read that the other types “matter mostly when there are several areas”. Here they are. Keep thinking of them as paper **records**: what changes is who writes them and how far they can travel.

<a id="t-l69-02"></a>
**Table 69.2 · T-L69-02** · the LSA types in simple words

| Type | Name | Written by | What it says | How far it goes |
| --- | --- | --- | --- | --- |
| **1** | *Router LSA* | every router | “this is me, and these are my links in this area” | only its own area |
| **2** | *Network LSA* | the DR of a segment | “on this segment there are me, this router, and that router” | only its own area |
| **3** | *Summary LSA* | the ABR | “network X exists, you can reach it through me, at this cost” | the area the ABR writes it into; other ABRs rewrite it for their own areas |
| **4** | *ASBR Summary LSA* | the ABR | “you can reach the ASBR you are looking for through me” | like type 3 |
| **5** | *AS External LSA* | the ASBR | “outside OSPF there is network Y” | **all** normal areas |

Three observations clear up almost every doubt.

**Type 3 does not merge networks.** It is called *summary*, and the name is misleading: by default the ABR writes **one type 3 LSA for each network**, without merging any of them. It “summarizes” in the sense that, instead of the whole map, only the network and its cost get through. To really merge networks, you need a command (69.6).

**The ABR does not let types 1 and 2 through.** They stop at the boundary. The ABR reads the map of area 1, calculates what each network costs it, and writes **new** type 3 records for area 0. It does the same in the other direction.

**Type 4 is the companion of type 5.** Type 5 travels everywhere unchanged and says “go through 1.1.1.1”. But the routers in area 1 have never seen 1.1.1.1 on their own map: type 4 tells them which ABR leads to it. It is created automatically; you do not have to do anything.

You will not come across type 6, and **type 7** exists only in certain special areas (see the box below).

Here is the map of `R3-LAB` in today's lab, where R1 has the office LAN, R-BODYSHOP has the body shop LAN, and R3 has its four test networks:

```
R3-LAB# show ip ospf database

            OSPF Router with ID (3.3.3.3) (Process ID 1)

                Router Link States (Area 1)

Link ID         ADV Router      Age         Seq#       Checksum Link count
2.2.2.2         2.2.2.2         212         0x80000003 0x00A1C4 1
3.3.3.3         3.3.3.3         208         0x80000004 0x005E0B 5

                Net Link States (Area 1)

Link ID         ADV Router      Age         Seq#       Checksum
10.0.23.1       2.2.2.2         212         0x80000001 0x00D37A

                Summary Net Link States (Area 1)

Link ID         ADV Router      Age         Seq#       Checksum
192.168.10.128  2.2.2.2         251         0x80000001 0x00B618
192.168.10.160  2.2.2.2         251         0x80000001 0x007F2D
192.168.10.240  2.2.2.2         251         0x80000001 0x004C91

                Summary ASB Link States (Area 1)

Link ID         ADV Router      Age         Seq#       Checksum
1.1.1.1         2.2.2.2         251         0x80000001 0x003EA7

                Type-5 AS External Link States

Link ID         ADV Router      Age         Seq#       Checksum Tag
0.0.0.0         1.1.1.1         640         0x80000001 0x001D8F 1
```

Read it one block at a time. *ADV Router* is the router that wrote the record.

- **Type 1** (*Router Link States*): only 2.2.2.2 and 3.3.3.3. Router 1.1.1.1 **is not there**: it is in another area, and R3 does not know its links. R3 has 5 links: the one to R-BODYSHOP and the four networks.
- **Type 2** (*Net Link States*): the segment between R-BODYSHOP and R3, described by its DR, 2.2.2.2.
- **Type 3** (*Summary Net*): three networks of area 0, all signed by the ABR 2.2.2.2.
- **Type 4** (*Summary ASB*): how to get to the ASBR 1.1.1.1.
- **Type 5**: the default route, signed directly by 1.1.1.1.

> **Under the hood · *Stub* areas.** A remote site with a single way out does not need to know the external routes: to get out, it goes through the ABR anyway. If you declare its area **stub** (`area 1 stub` on **all** the routers in the area), type 5 and type 4 LSAs do not enter, and the ABR advertises a default route in their place. In the **totally stubby** variant (`area 1 stub no-summary` on the ABR), the type 3 LSAs disappear too: only the default route is left. This is the “area type” in the table of requirements in [L40](L40_ospf_reti.md#l40_6): if one router is configured as stub and the other is not, in the same area, they do not become neighbors. Finally, there is the **NSSA**, a stub area that can contain an ASBR: there, external routes travel as type 7.

<a id="q-l69-03"></a>
**Stop and try · Q-L69-03** · *matching*

Match each LSA with the router that writes it.

| LSA | Author |
| --- | --- |
| 1. Type 1 | a. the DR of the segment |
| 2. Type 2 | b. the ASBR |
| 3. Type 3 | c. every OSPF router |
| 4. Type 5 | d. the ABR |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–d, 4–b.** Every router describes itself; the DR describes the segment; the ABR tells one area about the networks of another; the ASBR describes what is outside OSPF.

</details>

---

<a id="l69_5"></a>
## 69.5 Reading the table: O, O IA, E2

The records become routes, and the code at the start of the line tells you which type of record the route comes from. Here is `R3-LAB`:

```
R3-LAB# show ip route ospf
…
Gateway of last resort is 10.0.23.1 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 10.0.23.1, 00:03:27, GigabitEthernet0/0/1
      192.168.10.0/24 is variably subnetted, 3 subnets, 2 masks
O IA     192.168.10.128/27 [110/2] via 10.0.23.1, 00:03:27, GigabitEthernet0/0/1
O IA     192.168.10.160/27 [110/3] via 10.0.23.1, 00:03:27, GigabitEthernet0/0/1
O IA     192.168.10.240/30 [110/2] via 10.0.23.1, 00:03:27, GigabitEthernet0/0/1
```

<a id="t-l69-03"></a>
**Table 69.3 · T-L69-03** · the codes of OSPF routes

| Code | Name | From which LSA | Metric |
| --- | --- | --- | --- |
| `O` | inside the area (*intra-area*) | types 1 and 2 | cost calculated with SPF |
| `O IA` | between areas (*inter-area*) | type 3 | cost to the ABR **plus** the cost written by the ABR |
| `O E1` | external type 1 | type 5 | cost to the ASBR **plus** the external metric |
| `O E2` | external type 2 (the type used by default) | type 5 | **only** the external metric, the same everywhere; in a tie, the closest ASBR wins |

Check one calculation: `192.168.10.160/27` is the office LAN, on R1. R-BODYSHOP reaches it at cost 1 (its exit interface toward R1) + 1 (R1's LAN) = 2, and this is what it writes in the type 3 LSA. R3 adds the cost of its own exit interface: 1 + 2 = **3**.

The default route, on the other hand, has metric 1 everywhere, on R3 and on R-BODYSHOP alike: it is an **E2** route, and its external metric does not grow along the way. The router still knows the cost to the ASBR and uses it as a tiebreaker: with two E2 ways out that have the same metric, each router chooses the closest one. If, however, you want the external metric and the internal path to be **added together**, for example because one of the two ways out is slower and you have given it a higher metric, you use **E1** (`default-information originate metric-type 1`).

**Which one wins?** If OSPF knows the **same** network, with the same prefix length, in more than one way, it does not look at the cost first. It looks at the type first, in this order:

> **O** → **O IA** → **E1** → **E2**. The cost decides only **between routes of the same type**.

A path that stays entirely inside the area beats an inter-area path even if it costs more. The administrative distance is 110 for all of them, so it cannot help you explain the choice.

> **Common mistake · Confusing `IA` and `E`.** `IA` means that the network is **inside OSPF**, in another area. `E1` and `E2` mean that the network comes **from outside OSPF**: a static route or another protocol, brought in by an ASBR. If a site's LAN shows up as `E2` instead of `IA`, someone has **redistributed** it instead of turning on OSPF on that interface.

<a id="q-l69-04"></a>
**Stop and try · Q-L69-04** · *single choice*

An ABR knows the same network, `10.9.0.0/24`, in two ways: as an internal route in area 1 with cost 40, and as an inter-area route, through area 0, with cost 12. Which one does it put in the table?

- **A.** The one with cost 12, because it costs less.
- **B.** Both, and it splits the traffic.
- **C.** The one with cost 40, because it is internal to the area.
- **D.** Neither, until the duplicate is removed.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** You compared the costs, but the type comes first: the cost counts only between routes of the same type.
- **B.** ECMP requires the same type and the same cost.
- **C.** Correct: `O` beats `O IA`, whatever the cost.
- **D.** Knowing a network in more than one way is normal: OSPF has a precise order for choosing.

</details>

> **Break.** If you need to, stop here. When you come back, answer without looking: which LSAs stop at the area boundary? Who writes type 3? Why can an `O IA` route cost 3 while the `O*E2` route stays at 1?

---

<a id="l69_6"></a>
## 69.6 Summarizing on the ABR: `area range`

With areas, R1 no longer redoes its calculations every time something moves on R3. But its table is still long, because the ABR tells it about the networks one by one:

```
R1-GARAGE# show ip route ospf
…
      10.0.0.0/30 is subnetted, 1 subnets
O IA     10.0.23.0 [110/2] via 192.168.10.242, 00:06:11, GigabitEthernet0/0/2
      172.16.0.0/24 is subnetted, 4 subnets
O IA     172.16.0.0 [110/3] via 192.168.10.242, 00:05:48, GigabitEthernet0/0/2
O IA     172.16.1.0 [110/3] via 192.168.10.242, 00:05:48, GigabitEthernet0/0/2
O IA     172.16.2.0 [110/3] via 192.168.10.242, 00:05:48, GigabitEthernet0/0/2
O IA     172.16.3.0 [110/3] via 192.168.10.242, 00:05:48, GigabitEthernet0/0/2
      192.168.10.0/24 is variably subnetted, 5 subnets, 3 masks
O        192.168.10.128/27 [110/2] via 192.168.10.242, 00:06:15, GigabitEthernet0/0/2
```

Four lines that say the same thing: “that way”. In L17 you learned that contiguous, aligned networks can be **summarized** into a single block. From `172.16.0.0/24` to `172.16.3.0/24` there are four `/24` networks that start at a multiple of 4: together they make exactly `172.16.0.0/22`.

You configure the summary **on the ABR**, naming the area **that the networks come from**:

```
R-BODYSHOP(config)# router ospf 1
R-BODYSHOP(config-router)# area 1 range 172.16.0.0 255.255.252.0
```

Watch out for three details.

- `area 1` is the area **that contains** the networks, not the one that will receive the summary.
- You write the normal **mask**, `255.255.252.0`, not the wildcard. It is one of the historical inconsistencies of IOS: `network` wants the wildcard, `area range` wants the mask.
- The command has no effect on an internal router: only the ABR writes type 3 LSAs.

Now R1 sees this:

```
R1-GARAGE# show ip route ospf
…
      10.0.0.0/30 is subnetted, 1 subnets
O IA     10.0.23.0 [110/2] via 192.168.10.242, 00:09:30, GigabitEthernet0/0/2
      172.16.0.0/22 is subnetted, 1 subnets
O IA     172.16.0.0 [110/3] via 192.168.10.242, 00:00:24, GigabitEthernet0/0/2
      192.168.10.0/24 is variably subnetted, 5 subnets, 3 masks
O        192.168.10.128/27 [110/2] via 192.168.10.242, 00:09:34, GigabitEthernet0/0/2
```

A single line. And there is a second effect, more valuable than the first: as long as **at least one** of the four networks exists, the summary stays. If the port of one of the four keeps going up and down (*flapping*), **no** news reaches R1 (here the four networks have the same cost; if their costs were different, the cost of the summary could change, and then an update would be sent). The noise is over.

The network `10.0.23.0/30`, the link between R-BODYSHOP and R3, stays separate: it is not part of the block.

<a id="es-l69-01"></a>
**Worked example · ES-L69-01** · thirty-two stores in one line

**Valli Supermarkets**, from [L61](L61_gestione_rete.md#l61_1) and [L62](L62_ansible.md#l62_1), keep `10.20.0.0/24` for the central storeroom and give each store a `/24` with its number: store 1 is `10.20.1.0/24`, store 2 is `10.20.2.0/24`, and so on. The 32 stores in the North zone are numbers 32 to 63, from `10.20.32.0/24` to `10.20.63.0/24`, and they are all in area 10. What is the summary?

1. **How many networks?** 32 = 2⁵. You need 5 more “free” bits than in the `/24`: 24 − 5 = **/19**.
2. **Is it aligned?** A block of 32 in the third octet must start at a multiple of 32. It starts at 32: yes.
3. **Mask:** `/19` = `255.255.224.0` (256 − 32 = 224).
4. **Does it cover more than it should?** It goes from `10.20.32.0` to `10.20.63.255`: exactly the 32 stores, nothing more.
5. **The command**, on the North zone's ABR: `area 10 range 10.20.32.0 255.255.224.0`.

From 32 type 3 LSAs to **one**, in every other area.

**The reasoning in brief:** how many networks (a power of 2), alignment, mask, and a check that the block does not stick out.

<a id="cg-l69-01"></a>
**Guided case · CG-L69-01** · eight offices

A (made-up) city council has eight offices, from `10.40.8.0/24` to `10.40.15.0/24`, all in area 4. Fill in the blanks.

1. Eight networks = 2 to the power of ____: the prefix of the summary is 24 − ____ = /____.
2. The block starts at 8 in the third octet. 8 is a multiple of ____, the block size: the alignment is ____.
3. Mask: 256 − 8 = ____, so `255.255.____.0`.
4. Command on the ABR: `area ____ range ____ ____`.
5. Last address covered: `10.40.____.255`.

<details>
<summary>Feedback</summary>

1. 2 to the power of **3**; 24 − **3** = **/21**.
2. A multiple of **8**: the alignment is **correct**.
3. **248**, so `255.255.248.0`.
4. `area 4 range 10.40.8.0 255.255.248.0`.
5. `10.40.15.255`: 8 + 8 − 1 = 15.

</details>

> **Common mistake · The summary that is too wide.** Writing `area 10 range 10.20.0.0 255.255.0.0` “because it covers everything anyway” seems convenient, but `10.20.x.x` also contains the central storeroom and the other zones: the North ABR declares “`10.20.70.0`? Through me!” even though that store is in the South. Usually the longest prefix saves the day; but if the South network goes down, its traffic ends up in the North. A summary is a **promise**: promise only what you have.

> **In the real world · The plan comes first.** Summaries work only if the addresses were assigned **in contiguous zones**. At the garage you cannot do it: the body shop network, `192.168.10.128/27`, sits **in the middle** of the garage's networks, because in L17 there was little space and the plan had to fit everything in. For three sites that is perfectly fine. For thirty, you reserve a block for each zone on day one.

<a id="q-l69-05"></a>
**Stop and try · Q-L69-05** · *single choice*

The networks from `10.60.16.0/24` to `10.60.19.0/24` are in area 2. Which command, on the ABR, advertises them to area 0 with a single, exact line?

- **A.** `area 0 range 10.60.16.0 255.255.252.0`
- **B.** `area 2 range 10.60.16.0 0.0.3.255`
- **C.** `area 2 range 10.60.16.0 255.255.252.0`
- **D.** `area 2 range 10.60.0.0 255.255.0.0`

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** You wrote the area that receives the summary: you must name the one **where the networks are**.
- **B.** This is the wildcard: `area range` wants the mask.
- **C.** Correct: four `/24` networks starting at 16 (a multiple of 4) = `/22` = `255.255.252.0`.
- **D.** It is a single line, but it covers 256 networks instead of 4: it promises what it does not have.

</details>

---

<a id="l69_7"></a>
## 69.7 The route to `Null0`

On the ABR, after the `range` command, a line appears that you did not write:

```
R-BODYSHOP# show ip route ospf
…
Gateway of last resort is 192.168.10.241 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 192.168.10.241, 00:12:02, GigabitEthernet0/0/0
      172.16.0.0/16 is variably subnetted, 5 subnets, 2 masks
O        172.16.0.0/22 is a summary, 00:00:41, Null0
O        172.16.0.0/24 [110/2] via 10.0.23.2, 00:11:20, GigabitEthernet0/0/2
O        172.16.1.0/24 [110/2] via 10.0.23.2, 00:11:20, GigabitEthernet0/0/2
O        172.16.2.0/24 [110/2] via 10.0.23.2, 00:11:20, GigabitEthernet0/0/2
O        172.16.3.0/24 [110/2] via 10.0.23.2, 00:11:20, GigabitEthernet0/0/2
      192.168.10.0/24 is variably subnetted, 5 subnets, 3 masks
O        192.168.10.160/27 [110/2] via 192.168.10.241, 00:12:06, GigabitEthernet0/0/0
```

`172.16.0.0/22 is a summary, … Null0`. You know **`Null0`** from [66.7 in L66](L66_progetto_finale.md#l66_7): it is an interface that does not physically exist, the router's “trash can”. A packet sent there is discarded; at most, the sender receives an ICMP destination unreachable message. It is also the trash can mentioned in [37.4 in L37](L37_statiche_ipv4.md#l37_4), when we talked about the packet that bounces.

Why does OSPF create one by itself, and exactly when you summarize? Follow a packet, with R3's network `172.16.2.0/24` **down**.

**Without the route to `Null0`:**

1. R1 receives a packet for `172.16.2.50`. In its table it has `172.16.0.0/22` toward R-BODYSHOP: it sends the packet there. R1 does not know, and does not need to know, that one of the four networks is down.
2. R-BODYSHOP no longer has the `/24` for `172.16.2.0`. It looks for the best route left… and finds the **default route**, toward R1.
3. It sends the packet back to R1. R1 sends it to R-BODYSHOP again. Back and forth, until the TTL reaches zero.

**With the route to `Null0`:** at step 2, R-BODYSHOP finds `172.16.0.0/22 → Null0`, which is a longer prefix than the default route. The packet goes straight into the trash can. The three networks that are up are not affected: their `/24` prefixes are longer still, and they beat the `/22`.

Here is the answer to **P-L69-02**: it is **B**. The router has promised that it knows the whole `/22`; if a piece is missing, there is nobody else to ask, and **discarding** the packet is the only sensible choice. Sending it to the default route (**A**) creates the loop you have just seen. Sending it to one of the other three networks (**C**) makes no sense: the destination is not there. And a router does not hold packets while it waits (**D**): either it has a route, or it discards them.

This is called a **discard route**. The rule applies beyond OSPF, and you will see it again in BGP (L70):

> Whoever advertises a summary must have, for that summary, a route to `Null0`.

When OSPF makes the summary with `area … range`, the discard route is created automatically. When you advertise the summary with a static route, you write it yourself: `ip route 172.16.0.0 255.255.252.0 Null0`. This was also the way to stop the loop in L37 between R1 and the provider's box: a static route `ip route 192.168.10.0 255.255.255.0 Null0` on R1 would have sent the packets for unused addresses to the trash can, while the real subnets, with longer prefixes, kept working. R-TIRES's route `192.168.0.0/16` to `Null0`, in 66.7, applies the same idea to all the private networks that start with `192.168`.

<a id="f-l69-02"></a>
**Figure 69.2**

![Two scenes compared. Without a discard route, a packet for the network 172.16.2.0, which is down, bounces between R1 and R-BODYSHOP until the TTL runs out. With the route 172.16.0.0/22 to Null0, R-BODYSHOP discards it right away; the packets for the networks that are up continue normally.](../figure/L69/F-L69-02.svg)

The same packet for a network that is down: without a discard route it bounces between two routers until it dies; with the route to Null0 it stops right away.

<a id="q-l69-06"></a>
**Stop and try · Q-L69-06** · *true or false, with reasons*

“The line `172.16.0.0/22 is a summary, Null0` on the ABR means that the traffic for all four networks is discarded.”

<details>
<summary>Feedback</summary>

**False.** The four `/24` networks are **longer** prefixes than the `/22`, and they win as long as they exist. Only what does not match any `/24` ends up in the trash can: the addresses of a network that is down or was never created.

</details>

---

<a id="l69_8"></a>
## 69.8 Configuring two areas

The good news: moving to several areas needs no new commands, apart from `range`. All that changes is the **area number** you write for each interface. In the lab all the interfaces are gigabit, with the default reference bandwidth: every cost is 1.

**`R1-GARAGE`**, everything in area 0, and ASBR for the default route:

```
R1-GARAGE(config)# router ospf 1
R1-GARAGE(config-router)# router-id 1.1.1.1
R1-GARAGE(config-router)# network 192.168.10.160 0.0.0.31 area 0
R1-GARAGE(config-router)# network 192.168.10.240 0.0.0.3 area 0
R1-GARAGE(config-router)# passive-interface GigabitEthernet0/0/1
R1-GARAGE(config-router)# default-information originate always
```

The keyword `always` says: “advertise the default route **even if I do not have one**”. You need it here because there is no provider in the lab. On the real network, do **not** use it: if the Internet line goes down, the advertisement should disappear (L39).

**`R-BODYSHOP`**, one port per area. The interface command makes the boundary easy to see:

```
R-BODYSHOP(config)# router ospf 1
R-BODYSHOP(config-router)# router-id 2.2.2.2
R-BODYSHOP(config-router)# passive-interface GigabitEthernet0/0/1
R-BODYSHOP(config-router)# exit
R-BODYSHOP(config)# interface GigabitEthernet0/0/0
R-BODYSHOP(config-if)# ip ospf 1 area 0
R-BODYSHOP(config-if)# interface GigabitEthernet0/0/1
R-BODYSHOP(config-if)# ip ospf 1 area 0
R-BODYSHOP(config-if)# interface GigabitEthernet0/0/2
R-BODYSHOP(config-if)# ip ospf 1 area 1
```

**`R3-LAB`**, everything in area 1. The three extra networks are **loopback** interfaces, a handy way to simulate LANs without buying ports:

```
R3-LAB(config)# interface Loopback0
R3-LAB(config-if)# ip address 172.16.0.1 255.255.255.0
R3-LAB(config-if)# ip ospf network point-to-point
R3-LAB(config-if)# interface Loopback1
R3-LAB(config-if)# ip address 172.16.1.1 255.255.255.0
R3-LAB(config-if)# ip ospf network point-to-point
R3-LAB(config-if)# interface Loopback2
R3-LAB(config-if)# ip address 172.16.2.1 255.255.255.0
R3-LAB(config-if)# ip ospf network point-to-point
R3-LAB(config-if)# exit
R3-LAB(config)# router ospf 1
R3-LAB(config-router)# router-id 3.3.3.3
R3-LAB(config-router)# network 10.0.23.0 0.0.0.3 area 1
R3-LAB(config-router)# network 172.16.0.0 0.0.3.255 area 1
R3-LAB(config-router)# passive-interface GigabitEthernet0/0/2
```

> **Common mistake · The loopback advertised as a `/32`.** For OSPF, a loopback is a single host: even if you give it a `/24`, OSPF advertises it as a `/32`. The command `ip ospf network point-to-point` on the loopback makes OSPF advertise the real mask. Without it, you would see `172.16.0.1/32` instead of `172.16.0.0/24`.

**Verification on the ABR.** The right place to look is `show ip ospf interface brief`: the *Area* column tells you at once whether each port is where it should be.

```
R-BODYSHOP# show ip ospf interface brief
Interface    PID   Area            IP Address/Mask    Cost  State Nbrs F/C
Gi0/0/1      1     0               192.168.10.129/27  1     DR    0/0
Gi0/0/0      1     0               192.168.10.242/30  1     P2P   1/1
Gi0/0/2      1     1               10.0.23.1/30       1     DR    1/1
```

```
R-BODYSHOP# show ip protocols
…
Routing Protocol is "ospf 1"
…
  Router ID 2.2.2.2
  It is an area border router
  Number of areas in this router is 2. 2 normal 0 stub 0 nssa
…
```

`It is an area border router`: the router itself tells you its role. The link to R1 is `P2P` because in the lab you set it up as in [40.8](L40_ospf_reti.md#l40_8); the one to R3 stays broadcast, so you also see a type 2 LSA in the database.

<a id="q-l69-07"></a>
**Stop and try · Q-L69-07** · *find the mistake*

R3 does not become a neighbor of R-BODYSHOP. On R-BODYSHOP, `show ip ospf interface brief` shows Gi0/0/2 in area 1. On R3 you find this:

```
router ospf 1
 router-id 3.3.3.3
 network 10.0.23.0 0.0.0.3 area 0
 network 172.16.0.0 0.0.3.255 area 1
```

What is wrong, and what would you see in `show ip ospf neighbor`?

<details>
<summary>Feedback</summary>

The link is in area **0** on R3 and in area **1** on R-BODYSHOP. The area is written in the Hello and must match: the two routers ignore each other, and the neighbor table stays **empty**. The fix on R3: `no network 10.0.23.0 0.0.0.3 area 0`, then `network 10.0.23.0 0.0.0.3 area 1`. IOS usually reports it in the log too, with an `%OSPF-4-ERRRCV` message that mentions a *mismatch area ID*. When one of the two ends is in area 0, however, the message appears only on the other end: here you find it on R-BODYSHOP, not on R3. Reread [40.6 in L40](L40_ospf_reti.md#l40_6).

</details>

---

<a id="l69_9"></a>
## 69.9 Lab: two areas, one summary

<a id="a-l69-01"></a>
**Activity · A-L69-01** · from a single area to two areas

Start from `L39_ospf_tre_router.pkt` (the routers, cables, and addresses in Table 39.5, **without** OSPF) and save it as `L69_ospf_due_aree.pkt`. It is a **lab** topology, separate from the production network: OSPF at the garage stays as it is. If you rebuild it from scratch, remember that G0/0/2 on the ISR4331 is an SFP slot: it needs the **GLC-T** module, installed with the router turned off, on all three routers, as in [39.9](L39_ospf.md#l39_9).

1. **The row.** Remove the cable between `R1-GARAGE` G0/0/0 and `R3-LAB` G0/0/0 (or turn off both ports with `shutdown`).
2. **The point-to-point link.** On R1 G0/0/2 and on R-BODYSHOP G0/0/0, enter `ip ospf network point-to-point`. Do it **before** you turn on OSPF; if later in Packet Tracer the neighbor does not come up, save and restart the two routers with `reload`.
3. **OSPF.** Configure the three routers as in 69.8, in the order R1, R-BODYSHOP, R3. Wait a minute between R-BODYSHOP and R3, so that the DR roles match the ones in the book.
4. **The areas.** On R-BODYSHOP, `show ip ospf interface brief` and `show ip ospf neighbor`: one neighbor per area.
5. **The records.** On R3 and on R1, `show ip ospf database`. Look for router 1.1.1.1 among the type 1 LSAs on R3. Is it there?
6. **The routes.** On R1 and on R3, `show ip route ospf`. How many `O IA` lines does R1 have?
7. **Test.** From PC-OFFICE, `ping 172.16.3.10` and `ping 172.16.1.1`.

At this point the lab is complete. **Steps 8 and 9 are optional**: in Packet Tracer the `area … range` command may be missing, or it may work only in part, without the route to `Null0`. Try them; if the simulator rejects them, read what to expect below and, if you want to see them for real, do them in CML or GNS3, where real IOS runs.

8. **The summary.** On R-BODYSHOP, `area 1 range 172.16.0.0 255.255.252.0`. Check R1 again (step 6) and R-BODYSHOP: do you find the route to `Null0`?
9. **The network that is down.** On R3, `interface Loopback2` and `shutdown`. From PC-OFFICE, `tracert 172.16.2.1`. What has changed in the table on R1? And on R-BODYSHOP?

<details>
<summary>What to expect</summary>

4. Neighbors 1.1.1.1 on G0/0/0 (`FULL/  -`) and 3.3.3.3 on G0/0/2 (`FULL/BDR`, if you followed the order). In Packet Tracer, the state of G0/0/0 may be written `POINT` instead of `P2P`.
5. No: 1.1.1.1 appears as the **author** of the type 5 LSA and as the entry in the type 4 LSA, never among the Router Link States of area 1. The same happens in the other direction, and even more so: on R1, 3.3.3.3 does not appear anywhere.
6. **Five** `O IA` lines: the four `172.16.x.0` networks and `10.0.23.0`. The body shop LAN is `O`, because it is in area 0. If the simulator does not accept `point-to-point` on the loopbacks, three lines appear as `/32` (for example `172.16.0.1/32`): the count does not change, and the pings in step 7 still work.
7. Both reply.
8. On R1 the four lines become one, `172.16.0.0/22`, and there are now two `O IA` lines. On R-BODYSHOP, `172.16.0.0/22 is a summary, … Null0` appears.
9. On R1, **nothing**: the summary is identical, with the same metric. On R-BODYSHOP the `/24` for `172.16.2.0` is missing. The `tracert` shows R1 (`192.168.10.161`) and then stops at R-BODYSHOP, which discards the packet: you see `192.168.10.242` with “Destination host unreachable” or “Destination net unreachable”, or only asterisks, depending on the version. There is no endless bouncing.

Steps 8 and 9 describe real IOS. If the loopbacks are advertised as `/32`, the summary works in the same way, because those addresses are also inside `172.16.0.0/22`.

</details>

<a id="a-l69-02"></a>
**Activity · A-L69-02** · variation without instructions: a lighter remote area

Start again from the finished lab and turn Loopback2 back on. Goal: `R3-LAB` must have **only one** OSPF route in its table, a default route, and still reach everything. Do not touch R1. The box on *stub* areas in 69.4 is all you need. Before you type anything, predict: which routers need the command? What happens in the seconds when you have entered it on only one of them?

<details>
<summary>What to expect</summary>

On R3, `area 1 stub`; on R-BODYSHOP, `area 1 stub no-summary`. As soon as you configure the first of the two, the adjacency **goes down**: the area type does not match. It comes back up when you configure the second.

At the end, on R3, `show ip route ospf` shows only `O*IA 0.0.0.0/0 [110/2] via 10.0.23.1`: this is an **inter-area** default route (type 3, written by the ABR with cost 1, plus 1 for R3's exit interface), no longer R1's `E2` route, which does not enter the stub area. In `show ip ospf database`, the type 4 and type 5 blocks are gone, and only `0.0.0.0` is left in type 3.

</details>

<a id="ct-l69-01"></a>
**Your turn · CT-L69-01** · the South zone

The South zone of Valli Supermarkets has **20** stores, numbers 64 to 83: from `10.20.64.0/24` to `10.20.83.0/24`, area 20. Their technician proposes `area 20 range 10.20.64.0 255.255.224.0`.

1. What does that command really cover?
2. Write a solution that covers **exactly** the 20 stores with the smallest number of lines.
3. In which case is the technician's proposal still reasonable?

<details>
<summary>Solution</summary>

1. `255.255.224.0` is a `/19`, 32 networks: from `10.20.64.0` to `10.20.95.255`. It also includes 12 networks (84 to 95) that do not belong to the South zone.
2. 20 is not a power of 2, so a single line is not enough: 20 = 16 + 4.
   - `area 20 range 10.20.64.0 255.255.240.0`: `/20`, from 64 to 79 (16 networks, and 64 is a multiple of 16);
   - `area 20 range 10.20.80.0 255.255.252.0`: `/22`, from 80 to 83 (4 networks, and 80 is a multiple of 4).
3. Only if the numbers from 84 to 95 are **free** and the plan **reserves** them for the South zone, for future stores. Then the `/19` promises space that really belongs to it: packets for stores that have not opened yet end up in the route to `Null0` on the South ABR, with no harm done. If, instead, those numbers belong to another zone, the proposal is the “summary that is too wide” from 69.6.

</details>

---

<a id="l69_10"></a>
## 69.10 And at the garage?

Let's go back to Marta's question: “does it still hold up?” The honest answer is that **the garage does not need areas**. With three sites, a handful of routers, and stable links, a single area is easier to understand and to repair, and one more area would not solve any problem that actually exists. The technician writes two lines in the network notebook:

- “OSPF stays in area 0. We will talk about areas again beyond a few dozen routers, or if the sites are grouped into zones.”
- “From today, every new site gets its own contiguous block, and we leave a free one next to it: that way, one day, we can summarize.”

The second line costs nothing today and is worth a lot tomorrow. Rossi Tires already has this: its `192.168.30.0/24` is a whole block, separate from the others.

> **In the real world · And IPv6?** In OSPFv3 ([L41](L41_ospfv3.md#l41)), areas, the ABR, and the ASBR are identical, and there is summarization too: `area 1 range` followed by an IPv6 prefix. The names of some LSAs change: type 3, for example, is called *Inter-Area Prefix*.

---

<a id="l69_11"></a>
## 69.11 Explain it in your own words

<a id="e-l69-01"></a>
**Explain it in your own words · E-L69-01** · *open answer*

Explain to Marta, in 6–8 lines, what areas are and what the border router does, using the road atlas or another image of your own. Then tell her why, for now, you are not using them at the garage.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that inside an area the routers know **all the details**, and outside it only the networks and the costs;
- explains that the border router **translates** the detailed map into short notices;
- connects areas to **faults**: a local defect stays local;
- explains honestly that complexity has a price, and that with three sites it is not worth it.

**Example:** “Today every router has the complete map of all our sites, and when a cable comes loose in one of them, they all redraw the map. With thirty sites, that would never stop. So you divide the network into zones: each zone keeps its own detailed map, and the router on the boundary tells the others only ‘you can reach these networks through me’. If a cable in one zone acts up, the others do not even notice. But we have three sites: the whole map fits on one sheet of paper, and adding zones would only mean more things to get wrong. Let's keep the addresses in order, so that the day we need it, it will be easy.”

</details>

---

<a id="l69_r2"></a>
## Summary

- **Areas** limit the detailed map and the SPF recalculations: an unstable link creates extra work only in its own area. Every area must touch **area 0** (the *backbone*). It is the **interface** that belongs to an area.
- **ABR:** interfaces in several areas, including area 0; one map per area. **ASBR:** brings external routes into OSPF, for example the default route.
- **LSAs:** type **1** (every router) and type **2** (the DR) stay **in the area**; type **3** (ABR) advertises the networks to the other areas, one by one unless you use `range`; type **5** (ASBR) carries external routes into all normal areas; type 4 says how to reach the ASBR.
- **Codes:** `O` inside the area, `O IA` between areas, `O E1`/`O E2` external (E2 is the type used by default, and its metric does not grow). Order of preference: **O, O IA, E1, E2**; the cost decides only between routes of the same type.
- **Summary on the ABR:** `area N range <network> <mask>`, where N is the area **that contains** the networks and the mask is the normal one. Fewer lines, and the other areas no longer see individual networks going up and down.
- The summary creates a route to **`Null0`** on the ABR: it discards packets for the missing pieces and prevents the loop with the default route. Whoever advertises a summary must have a discard route for it.
- Summaries work only with a plan based on **contiguous blocks**. With only a few sites, a single area is still the best choice.

---

<a id="l69_v"></a>
## 69.12 Lesson quiz

Eleven questions; the last four review L40, L39, L17, and L34. Note how sure you are, then check your answers in section 69.13.

<a id="v-l69-01"></a>
### V-L69-01 · single choice

Which LSAs from area 3 are also found in the database of an internal router in area 0?

- **A.** The type 1 and type 2 LSAs of area 3
- **B.** All of them, because area 0 sees everything
- **C.** Only the type 1 LSAs, because type 2 LSAs stay on the segment
- **D.** None of types 1 and 2: only type 3 LSAs written by the ABR

<a id="v-l69-02"></a>
### V-L69-02 · read an output

```
O*E2  0.0.0.0/0 [110/1] via 10.1.1.1, 00:20:11, GigabitEthernet0/0/0
O IA     10.50.0.0/22 [110/21] via 10.1.1.1, 00:20:15, GigabitEthernet0/0/0
O        10.60.4.0/24 [110/11] via 10.1.2.2, 00:31:40, GigabitEthernet0/0/1
```

For each line, say whether the network is in the same area as the router, in another area, or outside OSPF. Which of the three is probably a summary?

<a id="v-l69-03"></a>
### V-L69-03 · calculation

Area 7 contains 16 networks, from `10.70.64.0/24` to `10.70.79.0/24`. Write the summary command for the ABR.

<a id="v-l69-04"></a>
### V-L69-04 · single choice

On an ABR you have configured `area 1 range 10.8.0.0 255.255.248.0`. In area 1, only `10.8.0.0/24` and `10.8.1.0/24` exist. What does the ABR do with a packet for `10.8.5.5`, if it also has a default route?

- **A.** It sends it to the default route.
- **B.** It sends it to `10.8.0.0/24`, the first network in the block.
- **C.** It discards it, because of the route to `Null0`.
- **D.** It returns it to the router that sent it.

<a id="v-l69-05"></a>
### V-L69-05 · put in order

Put in order what happens from the moment a new LAN is turned on in area 1 until it appears in the table of an internal router in area 2. (No summaries.)

- **A.** The ABR between area 0 and area 2 rewrites the news in a type 3 LSA for area 2.
- **B.** The LAN's router updates its own type 1 LSA, which is flooded through area 1.
- **C.** The internal router in area 2 adds an `O IA` line.
- **D.** The ABR between area 1 and area 0 writes a type 3 LSA for area 0.

<a id="v-l69-06"></a>
### V-L69-06 · true or false, with reasons

“A router has one interface in area 1 and one in area 2, and none in area 0. Through it, the two areas learn each other's networks and exchange traffic.”

<a id="v-l69-07"></a>
### V-L69-07 · find the mistake

On `R3-LAB`, an internal router in area 1, a coworker enters `area 1 range 172.16.0.0 255.255.252.0`. On R1, four separate networks still appear. Why? What would you do?

<a id="v-l69-08"></a>
### V-L69-08 · review L40 · single choice

In the lab, the R1–R-BODYSHOP link is configured as point-to-point at both ends. Which LSA does **not** exist for that link?

- **A.** Type 1
- **B.** Type 2
- **C.** Type 3
- **D.** None: they all exist

<a id="v-l69-09"></a>
### V-L69-09 · review L39 · calculation

All the routers have `auto-cost reference-bandwidth 10000`, and all the interfaces are gigabit. From R3, you reach the office LAN through R-BODYSHOP and R1. What total cost do you see on R3?

<a id="v-l69-10"></a>
### V-L69-10 · review L17 · single choice

Why is it impossible to summarize `192.168.10.0/25` (guests) and `192.168.10.160/27` (office) **exactly** into a single block?

- **A.** Because they are not contiguous: the body shop network is between them.
- **B.** Because their prefixes have different lengths, and you can summarize only networks of the same size.
- **C.** Because they are private addresses.
- **D.** Because a summary needs at least four networks.

<a id="v-l69-11"></a>
### V-L69-11 · review L34 · scenario

A router has `O IA 172.16.0.0/22 [110/3]` and `S 172.16.2.0/24 [200/0]` in its table. Which route does a packet for `172.16.2.50` take? And one for `172.16.3.50`? Does the administrative distance matter here?

---

<a id="l69_s"></a>
## 69.13 Explained solutions

<a id="s-v-l69-01"></a>
### Solution V-L69-01

**Correct answer: D.**

- **A.** They stay confined to their own area: that is the purpose of areas.
- **B.** Area 0 carries the **traffic** in transit, but it does not have the maps of the other areas.
- **C.** Type 1 LSAs stop at the boundary too.
- **D.** Correct: the ABR rewrites the networks as type 3 LSAs.

Reread [69.4](#l69_4).

<a id="s-v-l69-02"></a>
### Solution V-L69-02

`0.0.0.0/0` with `E2`: **outside OSPF**, brought in by an ASBR. `10.50.0.0/22` with `IA`: in **another area**. `10.60.4.0/24` with `O`: **in the same area**. The probable summary is `10.50.0.0/22`: a `/22` is an unusual size for a LAN, and typical of four `/24` networks merged by an ABR. You cannot be certain from this output. Reread [69.5](#l69_5).

<a id="s-v-l69-03"></a>
### Solution V-L69-03

16 = 2⁴, so 24 − 4 = `/20`, mask `255.255.240.0`. 64 is a multiple of 16: aligned. Command: `area 7 range 10.70.64.0 255.255.240.0`, which covers from `10.70.64.0` to `10.70.79.255`. Reread [ES-L69-01](#es-l69-01).

<a id="s-v-l69-04"></a>
### Solution V-L69-04

**Correct answer: C.**

- **A.** That would happen without the discard route: `10.8.0.0/21` to `Null0` is a longer prefix than the default route, and it wins.
- **B.** `10.8.5.5` does not belong to that network.
- **C.** Correct: no `/24` matches; the `/21` to `Null0` does.
- **D.** This is the loop that the discard route is there to prevent.

Reread [69.7](#l69_7).

<a id="s-v-l69-05"></a>
### Solution V-L69-05

**Correct order: B, D, A, C.**

First the details in area 1, then a short notice in area 0, then the same notice rewritten for area 2, and finally the line in the table. Reread [69.4](#l69_4).

<a id="s-v-l69-06"></a>
### Solution V-L69-06

**False.** The exchange between areas always goes through **area 0**: a router with interfaces only in area 1 and area 2 does not act as an ABR between them, and the two areas stay isolated from each other. If the same router also had a port in area 0, it would be an ABR and would connect them. Reread [69.3](#l69_3).

<a id="s-v-l69-07"></a>
### Solution V-L69-07

A summary between areas is made only by the router that writes type 3 LSAs, that is, the **ABR**. R3 is an internal router: the command is accepted but has no effect. You need to remove it from R3 (`no area 1 range 172.16.0.0 255.255.252.0`) and enter it on `R-BODYSHOP`. Reread [69.6](#l69_6).

<a id="s-v-l69-08"></a>
### Solution V-L69-08

**Correct answer: B.**

- **A.** Every router always writes its own type 1 LSA, which describes point-to-point links too.
- **B.** Correct: the type 2 LSA is written by the DR, and no DR is elected on a point-to-point link.
- **C.** The ABR uses a type 3 LSA to advertise the network `192.168.10.240/30` to area 1.
- **D.** Type 2 is missing.

Reread [40.2 in L40](L40_ospf_reti.md#l40_2).

<a id="s-v-l69-09"></a>
### Solution V-L69-09

Each gigabit interface costs 10,000 ÷ 1000 = 10. The exit interfaces along the path: R3 toward R-BODYSHOP (10), R-BODYSHOP toward R1 (10), R1's LAN (10): total **30**. Reread [39.5 in L39](L39_ospf.md#l39_5).

<a id="s-v-l69-10"></a>
### Solution V-L69-10

**Correct answer: A.**

- **A.** Correct: between `.127` and `.160` there is `.128/27`, the body shop. A block that includes both networks, the `/24`, also promises that one.
- **B.** Networks of different sizes can be summarized if together they fill an aligned block (for example, a `/25` and two adjacent `/26` networks).
- **C.** Private or public makes no difference to a summary.
- **D.** Two are enough, if they are contiguous and aligned.

Reread [17.6 in L17](L17_subnetting_3.md#l17_6).

<a id="s-v-l69-11"></a>
### Solution V-L69-11

`172.16.2.50` follows the **static** `/24` route; `172.16.3.50` follows the `O IA` `/22` route. The administrative distance does **not** matter: it is used to choose between routes with the **same** prefix, and here the prefixes are different. The longest prefix decides, even though the static route has distance 200. Reread [34.4 in L34](L34_router_decide.md#l34_4) and [34.5](L34_router_decide.md#l34_5).

---

<a id="l69_k"></a>
## 69.14 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L69-01 | Why do you divide OSPF into areas? | Smaller maps, SPF recalculations only inside the area, summaries at the boundary |
| K-L69-02 | What is area 0? | The backbone: every other area must touch it, and traffic between areas goes through it |
| K-L69-03 | ABR and ASBR? | ABR: interfaces in several areas, including area 0. ASBR: imports routes from outside OSPF |
| K-L69-04 | Which LSAs stay in the area? | Type 1 (every router) and type 2 (DR) |
| K-L69-05 | Type 3 and type 5? | 3: the ABR advertises the networks of another area. 5: the ASBR advertises external routes |
| K-L69-06 | `O`, `O IA`, `O E2`? | Same area; another area; external, with a metric that does not grow |
| K-L69-07 | Order of preference among OSPF routes? | O, O IA, E1, E2; the cost only between routes of the same type |
| K-L69-08 | Command to summarize four /24 networks in area 1, starting at `172.16.0.0`? | On the ABR: `area 1 range 172.16.0.0 255.255.252.0` |
| K-L69-09 | Why does the summary create a route to `Null0`? | To discard packets for the missing pieces and avoid the loop with the default route |
| K-L69-10 | `default-information originate always`? | Advertises the default route even if the router does not have one; handy in a lab, risky in production |

---

<a id="l69_f"></a>
## Lesson sources

- J. Moy, *OSPF Version 2*, RFC 2328, 1998: areas and backbone (§ 3), LSA types (§ 12 and appendix A.4), order of preference of the paths (§ 11), area address ranges (§ 12.4.3).
- P. Murphy, *The OSPF Not-So-Stubby Area (NSSA) Option*, RFC 3101, 2003 (type 7).
- R. Coltun and others, *OSPF for IPv6*, RFC 5340, 2008 (names of the LSAs in OSPFv3).
- Cisco, *IP Routing Configuration Guide*, IOS XE 17.x, chapters “Configuring OSPF” and “OSPFv2 Local RIB”, and *OSPF Command Reference*: `area range`, discard route, stub areas, `default-information originate always`. Network type of loopbacks → source not yet confirmed.
- Cisco Networking Academy, *Packet Tracer* activity 9.2.2.6 *Configuring Multiarea OSPFv2*, Radford University copy: <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/Labs/Cisco_ScalingNetworks/ScaNv6/ScaN%20v6%20Student%20Packet%20Tracer%20Source%20Files/9.2.2.6%20Packet%20Tracer%20-%20Configuring%20Multiarea%20OSPFv2%20Instructions.docx>.
- Cisco, *IP Routing: OSPF Command Reference*: format of `show ip ospf database` and `show ip protocols` (it only mentions `show ip protocols`: format → source not yet confirmed).

The outputs are reconstructed from the configuration shown and shortened with `…`; the ages, sequence numbers, and checksums of the LSAs are examples. The summaries were checked with Python (`ipaddress` module). Valli Supermarkets and the city council with eight offices are invented. Whether Packet Tracer accepts `area range` and `ip ospf network point-to-point` on loopbacks is still to be confirmed; this is why steps 8 and 9 of the lab are optional.

---

[← Lesson 68 · Getting ready for the exam](L68_verso_esame.md) · [Contents](../README.md#contents) · [Lesson 70 · BGP: talking to the Internet →](L70_bgp.md)
