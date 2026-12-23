<a id="l40"></a>
# Lesson 40 · OSPFv2: point-to-point and broadcast

*Part V · Finding the way*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural place for a break is after section 40.5. |
| **You need** | Your notebook and Packet Tracer with the file you saved in L39, `L39_ospf_tre_router_fatto.pkt`. |
| **Before this lesson** | [L39 OSPF: how routers talk to each other](L39_ospf.md#l39) (Hellos, neighbors, router ID, configuration and verification). |
| **CCNA v2.0 exam** | 3.3.a (adjacencies), 3.3.b (point-to-point), 3.3.c (broadcast: DR and BDR selection), 3.3.d (router ID). |

**By the end of this lesson, you will be able to:**

1. tell apart the OSPF network types **broadcast** and **point-to-point**, and configure `ip ospf network point-to-point`;
2. explain why the **DR** and the **BDR** exist and predict which routers are elected, knowing that the election **is not preemptive**;
3. list the **states** of a neighbor in order, from Down to Full, and say what happens in each one;
4. check the **requirements** two routers must meet to become adjacent;
5. recognize the two classic “stuck” states: **2-WAY** between two DROTHERs (normal) and **EXSTART** caused by a different **MTU** (a fault).

---

<a id="l40_1"></a>
## 40.1 Today's case: the “stuck” neighbors

*A separate case, with invented names.*

In the networking lab at Valle Alta Technical High School, the teacher, Ms. Bassi, has prepared an exercise: four routers, `RA`, `RB`, `RC`, and `RD`, each with its G0/0/0 port connected to the **same switch**, on the network `10.10.0.0/24` (addresses from `.1` to `.4`). The router IDs are `10.0.0.1`, `10.0.0.2`, `10.0.0.3`, and `10.0.0.4`. They all run OSPF in area 0 with the default values. Davide and Elena configure them, power them all on together, and check.

Davide, on `RA`, is worried:

```
RA# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.0.0.2          1   2WAY/DROTHER    00:00:31    10.10.0.2       GigabitEthernet0/0/0
10.0.0.3          1   FULL/BDR        00:00:35    10.10.0.3       GigabitEthernet0/0/0
10.0.0.4          1   FULL/DR         00:00:37    10.10.0.4       GigabitEthernet0/0/0
```

> “We're FULL with RC and RD, but with RB we're stuck in 2WAY. Is something broken?”

Elena, on `RB`, sees something else:

```
RB# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.0.0.1          1   2WAY/DROTHER    00:00:38    10.10.0.1       GigabitEthernet0/0/0
10.0.0.3          1   EXSTART/BDR     00:00:33    10.10.0.3       GigabitEthernet0/0/0
10.0.0.4          1   EXSTART/DR      00:00:36    10.10.0.4       GigabitEthernet0/0/0
```

> “I'm stuck in EXSTART with two neighbors out of three. Did we make the same mistake?”

The teacher smiles: “One of these two is a fault, the other isn't. At the end of the lesson, you'll tell me which is which.”

And at Rossi's Garage? After L39, OSPF works between `R1-GARAGE` and `R-BODYSHOP`. The technician looks at the output on R1 and points to one word: `FULL/BDR`. “On the link to the body shop there are two routers and nothing else. Why would we need a BDR?” You will find the answer to this question today, too.

<a id="l40_p"></a>
### Take a guess

<a id="p-l40-01"></a>
**Take a guess · P-L40-01** · *prediction*

On `RA`, the neighbor `RB` is in `2WAY/DROTHER`, while the DR and the BDR are in `FULL`. What do you think?

- **A.** It is a fault: all neighbors must reach FULL.
- **B.** RA and RB have different Hello timers.
- **C.** It is normal: two routers that are neither DR nor BDR stop at 2-WAY.
- **D.** RA and RB have the same router ID.

<a id="p-l40-02"></a>
**Take a guess · P-L40-02** · *prediction*

The DR of the segment is `RD`. Davide would like it to be `RA`, so on RA he raises the OSPF priority from 1 to 100. What happens?

- **A.** RA becomes the DR right away, at the first Hello.
- **B.** Nothing, as long as the current DR and BDR stay up.
- **C.** The election is repeated at once and all adjacencies go down.
- **D.** RA becomes the BDR right away, in place of RC.

The answers will come in sections 40.4 and 40.5.

<a id="l40_r"></a>
### What you need to know already

<a id="r-l40-01"></a>
**Quick check · R-L40-01**

What does a router write in its Hello, and when do two routers become “neighbors”?

<details>
<summary>Feedback</summary>

Its router ID, the area, the mask, the Hello and dead timers, and the list of neighbors it has already heard (plus the priority, the DR, and the BDR, which you will see today). Two routers are neighbors when each one finds **its own router ID** in the other's Hello. Reread [39.3 in L39](L39_ospf.md#l39_3).

</details>

<a id="r-l40-02"></a>
**Quick check · R-L40-02**

In what order does IOS choose the OSPF router ID?

<details>
<summary>Feedback</summary>

The `router-id` command; then the highest address among the active loopback interfaces; then the highest address among the other active interfaces. Reread [39.6 in L39](L39_ospf.md#l39_6).

</details>

<a id="r-l40-03"></a>
**Quick check · R-L40-03**

On one of its ports, a switch receives a multicast frame addressed to `01:00:5e:00:00:05` (the OSPF Hello for `224.0.0.5`). With no special features in use, where does it send the frame?

<details>
<summary>Feedback</summary>

It treats the frame like a broadcast: it **floods** it out of all the ports in the VLAN except the one it came in on. This is why, on a segment with a switch, one router's Hello reaches **all** the other routers. Reread [11.4 in L11](L11_ethernet_frame_mac.md#l11_4) and [12.3 in L12](L12_switch.md#l12_3).

</details>

---

<a id="l40_2"></a>
## 40.2 Two network types

OSPF does not treat all links the same way. Every interface has a **network type**, which decides how many neighbors to expect and how to organize the work with them.

- **Broadcast.** A segment that can have **many** routers, all reachable with a single multicast message. The typical case is several routers connected to the same Ethernet switch, as at Valle Alta. On this network type OSPF elects a **DR** and a **BDR** (40.3). It is the **default type on Ethernet interfaces**, even when there is only one router at the other end.
- **Point-to-point.** A link with **exactly two** routers, one at each end. There is no election: the two routers simply become adjacent. It is the default type on old serial interfaces (with HDLC or PPP); on Ethernet you set it yourself, at **both** ends, with `ip ospf network point-to-point` (40.8).

<a id="t-l40-01"></a>
**Table 40.1 · T-L40-01** · the two OSPF network types in the CCNA

| | Broadcast | Point-to-point |
| --- | --- | --- |
| Default on | Ethernet | serial interfaces (HDLC, PPP) |
| Routers on the segment | 2 or more | exactly 2 |
| DR and BDR | **yes**, elected | **no** |
| Default Hello / dead | 10 / 40 s | 10 / 40 s |
| Hello destination address | `224.0.0.5` | `224.0.0.5` |
| In `show ip ospf neighbor` | `FULL/DR`, `FULL/BDR`, `FULL/DROTHER`, `2WAY/DROTHER` | `FULL/  -` |
| In `show ip ospf interface brief`, State column | `DR`, `BDR`, `DROTH` | `P2P` |

There are other types too, designed for WAN technologies that are now rare (**NBMA** networks, *Non-Broadcast Multi-Access*, such as Frame Relay, with a Hello every 30 seconds and a dead interval of 120). For the exam, it is enough to know that they exist.

Here is the answer to the technician's question: the link between the garage and the body shop is Ethernet, so for OSPF it is **broadcast**, even though there are only two routers. That is why there was an election, and R-BODYSHOP ended up as the BDR. It works, but it is unnecessary work: you will fix it in 40.8.

---

<a id="l40_3"></a>
## 40.3 Why we need a DR

Imagine the Valle Alta segment with no special arrangement: every router becomes adjacent with **every** other router and synchronizes its database with each of them. With 4 routers there are 6 adjacencies; with 10 routers, 45. And when a link changes, every router tells all the others, which in turn send confirmations to each other. It is like a residents' meeting where everyone talks to everyone else at once.

OSPF solves it the way a well-run meeting does: the routers elect a **chairperson**.

- The **DR** (*Designated Router*) is the center of the segment. Every router becomes adjacent (FULL) **with the DR**, sends it any news, and receives news from it. The DR also writes the **Type 2 LSA** (*Network LSA*), which describes the segment and the routers connected to it ([39.4](L39_ospf.md#l39_4)).
- The **BDR** (*Backup Designated Router*) is the deputy. It too becomes adjacent with everyone and keeps its database ready, so if the DR goes down, the BDR takes over right away, without starting from scratch.
- All the rest are **DROTHERs** (“DR other”). They know each other (they are **neighbors**, in 2-WAY), but they do **not** become adjacent with one another.

Updates use two multicast addresses: the DROTHERs send their news to **`224.0.0.6`** (*AllDRouters*, “DR and BDR only”); the DR passes it on to everyone with **`224.0.0.5`** (*AllSPFRouters*).

With n routers on a segment, the number of adjacencies becomes 2 × (n − 2) + 1: each DROTHER with the DR and the BDR, plus the one between the DR and the BDR.

<a id="t-l40-02"></a>
**Table 40.2 · T-L40-02** · adjacencies on a shared segment

| Routers on the segment | Everyone with everyone: n × (n − 1) ÷ 2 | With DR and BDR: 2 × (n − 2) + 1 | Pairs of DROTHERs in 2-WAY |
| --- | --- | --- | --- |
| 4 (Valle Alta) | 6 | 5 | 1 |
| 6 | 15 | 9 | 6 |
| 10 | 45 | 17 | 28 |

<a id="f-l40-01"></a>
**Figure 40.1**

![Comparison of six routers on a switch. Without a DR there are 15 adjacencies, one for each pair. With a DR and a BDR, every router is adjacent only with those two: 9 adjacencies; the pairs of DROTHER routers stay neighbors in 2-WAY, with no adjacency.](../figure/L40/F-L40-01.svg)

Six routers on a switch: without a DR, every pair synchronizes its databases (15 adjacencies); with a DR and a BDR there are 9 adjacencies, and the pairs of DROTHERs stay in 2-WAY.

<a id="q-l40-01"></a>
**Stop and try · Q-L40-01** · *single choice*

On a broadcast segment, to which address does a DROTHER send an update meant for the DR and the BDR?

- **A.** `224.0.0.6`
- **B.** `224.0.0.5`
- **C.** `255.255.255.255`
- **D.** Only to the unicast address of the DR

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: only the DR and the BDR listen to `224.0.0.6`, *AllDRouters*.
- **B.** `224.0.0.5` means “all OSPF routers”: it is used by Hellos, and by the DR when it passes updates on.
- **C.** OSPF does not use IP broadcast.
- **D.** The BDR must receive the same updates to be ready to take over.

</details>

---

<a id="l40_4"></a>
## 40.4 Electing the DR and the BDR

The election takes place on **each broadcast segment** separately: a router can be the DR on one interface and a DROTHER on another. The rules:

1. The router with the highest **OSPF priority** on the interface wins. The priority goes from 0 to 255, **1 by default**, and you set it with `ip ospf priority <value>` on the interface.
2. If the priority is the same, the highest **router ID** wins.
3. A router with priority **0** cannot be the DR or the BDR: it takes part as a DROTHER. If **all** the routers on the segment have priority 0, none of them becomes the DR: they all stay in 2-WAY and do not exchange routes. That is a configuration mistake.
4. The router in second place (the runner-up) becomes the **BDR**.

And here is the rule that surprises everyone: **the election is not preemptive.** Once elected, the DR and the BDR keep their roles as long as they are up, even if a router with a higher priority or router ID arrives. The newcomer becomes a DROTHER and waits.

Here is the answer to **P-L40-02**: it is **B**. Raising RA's priority to 100 **changes nothing** as long as RD (DR) and RC (BDR) stay up: the priority only counts at the next election. Nothing happens “at the first Hello” (**A**), the election is not repeated by itself and the adjacencies do not go down (**C**), and RA does not overtake even the BDR (**D**). When the DR goes down, the BDR **becomes the DR** and a **new BDR** is elected; if the BDR goes down, only a new BDR is elected. That is the moment when RA's priority of 100 counts.

Why not preemptive? Because every change of DR forces all the routers on the segment to rebuild their adjacencies: a stable DR is better than an “ideal” one.

There is also a waiting period. When an OSPF interface comes up on a broadcast segment, the router stays in the **WAIT** state for a **wait time** equal to the dead interval (**40 seconds**), listening for Hellos to find out whether there is already a DR. If it hears no one, in the end it elects itself. That is why in L39 the role of DR depended on **which router you had configured first**: R1, alone for more than 40 seconds on each link, elected itself DR; R-BODYSHOP and R3, which arrived later, found the position taken and became BDRs. If instead you power on all the routers together, the highest router ID wins.

> **Common mistake · “The DR is the router with the highest router ID.”** This is true only if all the routers start together and have the same priority. In real life, the **order in which they are powered on** matters too: if the first active router on the segment is alone for 40 seconds, it becomes the DR and stays the DR. On the exam, read carefully whether the question is about an election “from scratch” or about a router that joins later.

<a id="es-l40-01"></a>
**Worked example · ES-L40-01** · five routers, all powered on together

Five routers are connected to a switch and powered on at the same moment:

| Router | Priority | Router ID |
| --- | --- | --- |
| R-NORTH | 1 | `10.1.1.1` |
| R-SOUTH | 50 | `10.1.1.2` |
| R-EAST | 50 | `10.1.1.9` |
| R-WEST | 0 | `10.1.1.200` |
| R-CENTER | 1 | `10.1.1.100` |

1. **Rule out** any router with priority 0: R-WEST will be a DROTHER, even though it has the highest router ID.
2. **Highest priority:** R-SOUTH and R-EAST, tied at 50.
3. **Break the tie with the router ID:** `10.1.1.9` is higher than `10.1.1.2`. **DR = R-EAST**.
4. **The runner-up:** R-SOUTH (priority 50) beats R-CENTER and R-NORTH (priority 1). **BDR = R-SOUTH**.
5. R-NORTH, R-CENTER, and R-WEST are DROTHERs: they stay in 2-WAY with one another (3 pairs).

**The reasoning in brief:** take out the 0s; then priority; then router ID; the first is the DR, the second the BDR. This works only if they all start together.

<a id="cg-l40-01"></a>
**Guided case · CG-L40-01** · how to make the router RA the DR

At Valle Alta the DR is RD (`10.0.0.4`) and the BDR is RC (`10.0.0.3`). Davide has set `ip ospf priority 100` on RA. Now he tries to “move” the DR. Fill in the blanks.

1. On RD he types `clear ip ospf process` and confirms. RD loses its adjacencies. The BDR, **____**, becomes the DR. A new BDR is elected from RA (priority 100), RB, and RD (priority 1): the winner is **____**.
2. Now the DR is RC and the BDR is RA. Davide repeats `clear ip ospf process` on **____**.
3. The BDR, RA, becomes the **____**. The new BDR, chosen from RB, RC, and RD, all with priority 1, is **____**, because it has the highest router ID.

<details>
<summary>Feedback</summary>

1. **RC** becomes the DR; the new BDR is **RA**, thanks to its priority of 100.
2. On **RC**, the current DR.
3. RA becomes the **DR**; the new BDR is **RD** (`10.0.0.4`).

The takeaway: because the election is not preemptive, RA becomes the DR only after **both the current DR and the current BDR** have gone down. The order does not matter: here Davide started with the DR; if he had started with the BDR, RA would have become the BDR right away, and then the DR when the DR went down. In a real network you choose the priorities **before** powering on the routers, so the election comes out right by itself.

</details>

<a id="f-l40-02"></a>
**Figure 40.2**

![Four routers on a switch elect the DR and the BDR: with the same priority the highest router IDs win, RD as the DR and RC as the BDR. When RA raises its priority to 100, nothing changes; only after both the original DR and the original BDR have gone down does RA move up to become the DR.](../figure/L40/F-L40-02.svg)

The election of the DR and the BDR on the Valle Alta segment, and what happens when a router gets a higher priority.

<a id="q-l40-02"></a>
**Stop and try · Q-L40-02** · *single choice*

Three routers on a switch are powered on together, all with the default priority: R-A (router ID `192.168.1.1`), R-B (`10.255.0.1`), and R-C (`172.31.0.1`). Which one becomes the DR?

- **A.** R-A
- **B.** R-B
- **C.** R-C
- **D.** None: when all the priorities are equal, there is no election.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: with equal priorities, the highest router ID wins, and `192` is higher than `172` and `10`.
- **B.** You looked at the second octet: the comparison starts from the first.
- **C.** `172.31.0.1` is the runner-up: it becomes the BDR.
- **D.** There is always an election on a broadcast segment; the router ID breaks the tie.

</details>

---

<a id="l40_5"></a>
## 40.5 The states of a neighbor

Between the first Hello and the FULL state, two routers go through a series of **states**. Knowing them is useful above all when something gets stuck: the state where it stops tells you where to look.

The states use the **five packet types** of OSPF: **Hello** (type 1), **Database Description** or DBD (type 2, the index of the router's own database), **Link-State Request** or LSR (type 3, “send me this LSA”), **Link-State Update** or LSU (type 4, the LSAs themselves), and **Link-State Acknowledgment** or LSAck (type 5, the receipt). Because OSPF does not use TCP, it provides its own reliability with these receipts.

<a id="t-l40-03"></a>
**Table 40.3 · T-L40-03** · the states of an OSPF neighbor

| State | What has happened | Packets |
| --- | --- | --- |
| **Down** | No Hello received from the neighbor in the last dead interval (or none yet). | — |
| **Init** | I have received a Hello from the neighbor, but my router ID is not in its list yet: it has not heard me yet. | Hello |
| **2-Way** | My router ID is in its Hello: communication works in both directions. On broadcast segments, this is where the DR and BDR are elected, and **two DROTHERs stop here**. | Hello |
| **ExStart** | The routers decide which one leads the database exchange (the *master*, with the highest router ID) and which number to start from. This is where a different **MTU** shows up. | empty DBDs |
| **Exchange** | Each router sends the other the index of its own LSDB. | DBD |
| **Loading** | Each router asks for the LSAs it is missing and receives them, with receipts. | LSR, LSU, LSAck |
| **Full** | The databases are identical: **full adjacency**. | Hello (and LSUs when something changes) |

There is also a state called **Attempt**, used only on NBMA networks with manually configured neighbors: you can ignore it.

Here is the answer to **P-L40-01**: it is **C**. `2WAY/DROTHER` between RA and RB is **normal**: they are two DROTHERs, they hear each other (2-Way), but they do not become adjacent, because each one synchronizes its database only with the DR and the BDR. It is not a fault (**A**): “everyone FULL” applies only to neighbors that are the DR or the BDR, or to point-to-point links. With different timers (**B**), they would not even reach 2-Way: the two would not be neighbors. With the same router ID (**D**), IOS would report an error and the adjacency would not work (40.6).

Elena's case, stuck in **EXSTART**, is different: it is a real fault, and you will solve it in 40.7.

<a id="f-l40-03"></a>
**Figure 40.3**

![The staircase of OSPF states: Down, Init, 2-Way, ExStart, Exchange, Loading, Full. Hellos take the routers to 2-Way; DBDs take them through ExStart and Exchange; requests and updates take them through Loading to Full. Two DROTHERs normally stop at 2-Way; a different MTU blocks them in ExStart or Exchange.](../figure/L40/F-L40-03.svg)

The states of an OSPF adjacency, from Down to Full, with the packets exchanged at each step; between two DROTHERs the climb stops at 2-Way.

<a id="q-l40-03"></a>
**Stop and try · Q-L40-03** · *put in order*

Put in order the states that two routers go through after Down, up to the full adjacency.

- **A.** Exchange
- **B.** Init
- **C.** Full
- **D.** ExStart
- **E.** 2-Way
- **F.** Loading

<details>
<summary>Feedback</summary>

**Correct order: B, E, D, A, F, C.**

Init (can you hear me?), 2-Way (we hear each other), ExStart (who leads?), Exchange (the indexes), Loading (the missing pieces), Full (identical).

</details>

> **Break.** If you need to, stop here. When you come back, answer these: why do two DROTHERs stay in 2-WAY? If a router with priority 200 joins a segment that already has a DR, does it become the DR?

---

<a id="l40_6"></a>
## 40.6 What must match

Two routers become neighbors, and then adjacent, only if certain parameters agree. Almost all of them are written in the Hellos: if one is wrong, the Hello is discarded, usually without any warning. The most common exception is a different area, which IOS often reports in the log with an `%OSPF-4-ERRRCV` message that mentions a *mismatch area ID*.

<a id="t-l40-04"></a>
**Table 40.4 · T-L40-04** · requirements for an OSPFv2 adjacency

| Parameter | What is needed | If it is wrong |
| --- | --- | --- |
| Area | **the same** on the interfaces at both ends | no neighbor |
| Subnet and mask | the **same** subnet; on broadcast segments also the **same mask** | no neighbor |
| Hello and dead intervals | **the same** (10 and 40 s by default) | no neighbor |
| Authentication | same type and same key | no neighbor |
| Area type (*stub*, mentioned in L69) | the same | no neighbor |
| Passive interface | **not** passive at either end | no neighbor (no Hellos) |
| Router ID | **different** | a message that begins with `%OSPF-4-DUP_RTRID`, and an adjacency that does not work |
| Interface MTU | **the same** | neighbors, but **stuck in EXSTART/EXCHANGE** |
| Network type | consistent at both ends | the adjacency may still come up, but routes are missing or wrong |
| Process ID, priority, cost | do **not** need to match | — |

Notice the difference between the rows. Almost all the problems prevent the routers from becoming **neighbors**: nothing at all appears in `show ip ospf neighbor`. A different MTU, on the other hand, is visible: the neighbors are there, but they do not reach FULL.

A duplicate router ID produces a message worth recognizing. Look at the beginning, `%OSPF-4-DUP_RTRID`, and the word *duplicate*: the rest changes with the situation and the version. For example:

```
%OSPF-4-DUP_RTRID1: Detected router with duplicate router ID 2.2.2.2 in area 0
```

This happens, for example, when you copy one router's configuration to another and forget to change `router-id`.

### The timers

You change the timers on each interface:

```
R1-GARAGE(config-if)# ip ospf hello-interval 5
R1-GARAGE(config-if)# ip ospf dead-interval 20
```

If you change only the Hello interval, IOS automatically sets the dead interval to **four times** the new value. But both ends must have **the same** values: if you change them on one router, change them on its neighbor too. Shorter timers mean that a dead neighbor is discovered sooner, at the price of more Hellos. You read them with `show ip ospf interface`:

```
R1-GARAGE# show ip ospf interface GigabitEthernet0/0/2
GigabitEthernet0/0/2 is up, line protocol is up
  Internet Address 192.168.10.241/30, Area 0, Attached via Network Statement
  Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 1
  …
  Transmit Delay is 1 sec, State DR, Priority 1
  Designated Router (ID) 1.1.1.1, Interface address 192.168.10.241
  Backup Designated router (ID) 2.2.2.2, Interface address 192.168.10.242
  Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5
  …
  Neighbor Count is 1, Adjacent neighbor count is 1
    Adjacent with neighbor 2.2.2.2  (Backup Designated Router)
```

This is the richest output for diagnosing an adjacency: area, network type, cost, the state and priority of the interface, which routers are the DR and the BDR, timers, how many neighbors there are, and how many of them are adjacent.

<a id="q-l40-04"></a>
**Stop and try · Q-L40-04** · *multiple choice (more than one correct answer)*

Which parameters **must match** for two OSPFv2 routers to become adjacent on an Ethernet segment? Select all the correct answers.

- **A.** The OSPF process number (`router ospf 1`).
- **B.** The area of the interface.
- **C.** The Hello and dead intervals.
- **D.** The OSPF priority.
- **E.** The MTU of the interface.

<details>
<summary>Feedback</summary>

**Correct answers: B, C, E.**

- **A.** The process ID is local: `router ospf 1` and `router ospf 7` can talk to each other.
- **B.** Correct.
- **C.** Correct.
- **D.** The priority is used only in the election; it is normal for it to differ.
- **E.** Correct: with different MTUs, the neighbors stay stuck in EXSTART/EXCHANGE.

</details>

---

<a id="l40_7"></a>
## 40.7 The case solved: EXSTART

Let's go back to Valle Alta. On RA everything looks right: RC and RD in FULL, RB in 2-WAY, which you now know is normal. RB, however, cannot synchronize with the DR and the BDR: it stays in **EXSTART**. After a while a message like this appears, and the attempt starts over:

```
%OSPF-5-ADJCHG: Process 1, Nbr 10.0.0.4 on GigabitEthernet0/0/0 from EXSTART to DOWN,
 Neighbor Down: Too many retransmissions
```

The neighbors are there, so the area, subnet, timers, and authentication are fine. The problem is in the DBD exchange. In its DBDs, each router writes the MTU of its own interface, that is, the largest IP packet it can send. A router that receives a DBD with an MTU **larger** than its own rejects it, because the neighbor's packets might be too big for it. Elena looks at the interface:

```
RB# show ip interface GigabitEthernet0/0/0
GigabitEthernet0/0/0 is up, line protocol is up
  Internet address is 10.10.0.2/24
  Broadcast address is 255.255.255.255
  …
  MTU is 1400 bytes
  …
```

On the other three routers the value is 1500. RB's configuration contained a line, `ip mtu 1400`, left over from an exercise the week before. The fix:

```
RB(config)# interface GigabitEthernet0/0/0
RB(config-if)# no ip mtu
```

Within a few seconds RB goes through Exchange and Loading and reaches FULL with RD and RC. With RA it stays in 2-WAY, as it should.

At the other end, on the routers with the larger MTU, the same neighbor may appear in EXSTART or in EXCHANGE: it depends on which router rejects what. The practical rule does not change: **neighbors stuck in EXSTART/EXCHANGE = check the MTU** of the two interfaces.

> **Under the hood · `ip ospf mtu-ignore`.** There is an interface command that tells OSPF not to check the MTU in DBDs. It makes the symptom disappear, but not the cause: if the MTUs really are different, sooner or later a large packet will be lost. Use it only when the difference is intentional and harmless; the normal solution is to make the MTUs equal.

So here is the answer to the teacher's question: Davide's 2-WAY is the expected behavior between DROTHERs; Elena's EXSTART is a fault, a different MTU.

<a id="q-l40-05"></a>
**Stop and try · Q-L40-05** · *single choice*

Two routers connected by a cable show each other in `EXSTART` for a long time. The Hello and dead intervals are the same. What do you check first?

- **A.** The OSPF priority of the two interfaces.
- **B.** The reference bandwidth.
- **C.** The process ID of the two routers.
- **D.** The IP MTU of the two interfaces.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The priority affects the election, not the database exchange.
- **B.** A different reference changes the costs; it does not block the adjacency.
- **C.** The process ID is local and is not compared.
- **D.** Correct: EXSTART/EXCHANGE is the classic symptom of different MTUs.

</details>

---

<a id="l40_8"></a>
## 40.8 Point-to-point, at the garage

Let's go back to the technician's question. The link between `R1-GARAGE` and `R-BODYSHOP` is a point-to-point link from the provider: at the other end of R1's cable there is only R-BODYSHOP, and that will always be the case. Electing a DR and a BDR between two routers is pointless: it means a 40-second wait at startup, one more Type 2 LSA in the database, and a role (`DR`/`BDR`) that confuses anyone reading the output.

You tell OSPF that the link is point-to-point, **at both ends**:

```
R1-GARAGE(config)# interface GigabitEthernet0/0/2
R1-GARAGE(config-if)# ip ospf network point-to-point
```

```
R-BODYSHOP(config)# interface GigabitEthernet0/0/0
R-BODYSHOP(config-if)# ip ospf network point-to-point
```

When you make the change, the adjacency goes down and comes back up within a few seconds: that is why you do it at the end of the day, when the body shop is closed. Between the first command and the second, the two ends have different types: do not leave the job half done.

```
R1-GARAGE# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           0   FULL/  -        00:00:36    192.168.10.242  GigabitEthernet0/0/2
```

The role is a dash: no DR, no BDR. In the *Pri* column you may find 0 or 1, depending on the version: it does not matter here, because there is no election on a point-to-point link. And the interface:

```
R1-GARAGE# show ip ospf interface brief
Interface    PID   Area            IP Address/Mask    Cost  State Nbrs F/C
Gi0/0/2      1     0               192.168.10.241/30  1     P2P   1/1
…
```

In `show ip ospf interface GigabitEthernet0/0/2` you would read `Network Type POINT_TO_POINT`, with no lines about the DR and BDR.

> **In the real world · Ethernet between two routers.** Between two routers connected directly, or through a point-to-point circuit from the provider, many administrators always configure `ip ospf network point-to-point`. Keep the broadcast type, however, wherever a segment can have more than two routers: a point-to-point link with three routers does not work.

<a id="q-l40-06"></a>
**Stop and try · Q-L40-06** · *true or false, with reasons*

“After `ip ospf network point-to-point` at both ends, `show ip ospf neighbor` shows the neighbor in `FULL/DR`.”

<details>
<summary>Feedback</summary>

**False.** No DR is elected on a point-to-point link: the state is `FULL/  -`. You see `FULL/DR` only where a DR is elected, for example on a broadcast segment.

</details>

---

<a id="l40_9"></a>
## 40.9 Lab: roles, priority, and point-to-point

<a id="a-l40-01"></a>
**Activity · A-L40-01** · roles on the triangle, then everything point-to-point

Open `L39_ospf_tre_router_fatto.pkt` (the triangle from L39, Figure 39.3).

1. **Election from scratch.** When you open the file, the three routers power on together. On a sheet of paper, draw the triangle and, using only the router IDs, **predict** the DR and BDR on each side. Then wait at least a minute (or use *Fast Forward Time*) and check on each of the three routers with `show ip ospf interface brief` and `show ip ospf neighbor`.
2. **The priority that waits.** On R1, interface G0/0/2 (toward the body shop): `ip ospf priority 100`. Look at `show ip ospf neighbor` on R1: has anything changed? Then on R-BODYSHOP type `clear ip ospf process`, confirm with `yes`, and look again once the adjacencies are back up. If the roles do not update in Packet Tracer, save the router configurations and the file, then close it and open it again.
3. **Priority 0.** On R3-LAB, interface G0/0/0 (toward R1): `ip ospf priority 0`. Which router is the DR on that side now? If the roles have not changed, use `clear ip ospf process` on R3 and check again. At the end, undo the two experiments with `no ip ospf priority`, on R1 G0/0/2 and on R3 G0/0/0.
4. **Everything point-to-point.** At **both ends** of each of the three links between routers (six interfaces): `ip ospf network point-to-point`. On real devices the adjacencies come back up within a few seconds; in Packet Tracer they may stay down. So, once you have done all six interfaces, run `copy running-config startup-config` and then `reload` on all three routers, confirming with Enter. When they have restarted, check `show ip ospf neighbor` and `show ip ospf interface brief` again.
5. The configuration is already saved on the routers: save the file, using *Save As*, with the name `L40_ospf_punto_punto.pkt`.

<details>
<summary>What to expect</summary>

1. The highest router ID wins on each side: R1–R-BODYSHOP → DR **R-BODYSHOP** (2.2.2.2), BDR R1; R1–R3 → DR **R3** (3.3.3.3), BDR R1; R-BODYSHOP–R3 → DR **R3**, BDR R-BODYSHOP. In L39, instead, R1 was the DR on its sides, because you had configured it first: same network, different order, different roles. If you still see something else, one router started a few seconds ahead of the others: because the election is not preemptive, it kept the role.
2. Raising the priority changes nothing: the DR is still R-BODYSHOP (R1 still sees it as `FULL/DR`). After the `clear`, R1, which was the BDR, becomes the DR, and R-BODYSHOP comes back as the BDR: now R1 sees it as `FULL/BDR`.
3. Zero is a special case. **Raising** a priority does not remove the current DR, but priority **0** makes the router **ineligible**: if R3 was the DR, it must give up its place without waiting for a failure. (If the simulator does not do this right away, `clear ip ospf process` forces it.) In the end, on the R1–R3 link, R1 is the DR and there is no BDR, because R3 cannot be one: R1 sees `3.3.3.3  0  FULL/DROTHER`, R3 sees `1.1.1.1  1  FULL/DR`.
4. All neighbors are in `FULL/  -` (the *Pri* column may show 0 or 1); all the interfaces between routers are in state `P2P` (Packet Tracer may show `POINT`). The passive LANs are still of the broadcast type (in `show ip ospf interface brief` they appear as `DR` with 0 neighbors), and that is fine. If you forget one end, you will see strange behavior on that link: the two ends do not agree on the network type.

In Packet Tracer the last column of `show ip ospf interface brief` (*Nbrs F/C*) may say `0/0` even when the neighbors are up: trust the ones in `show ip ospf neighbor`. If your version is old and rejects `ip ospf network point-to-point`, skip step 4: you can still do L41, and in OSPFv2 you will still see a DR and a BDR.

</details>

<a id="a-l40-02"></a>
**Activity · A-L40-02** · variation without instructions: the Valle Alta lab

In a new file, `L40_segmento_condiviso.pkt`, build the lab from 40.1: four ISR4331 routers with G0/0/0 connected to a 2960 switch, network `10.10.0.0/24`, router IDs from `10.0.0.1` to `10.0.0.4`, OSPF in area 0 with a single `network` command. Then:

- get **RD** as the DR and **RC** as the BDR (think about how to power them on “together”);
- make **RA** the DR without touching RB, RC, or RD, except with `clear ip ospf process`;
- **optional:** reproduce Elena's fault on RB and fix it. Packet Tracer may not simulate it.

<details>
<summary>What to expect</summary>

- Configure all four, save, close the file, and open it again: when the routers power on at the same time, the highest router IDs win, RD and RC. On RA, `show ip ospf neighbor` should look like the first output in 40.1 (without the fault). The command `network 10.10.0.0 0.0.0.255 area 0` works on all four.
- `ip ospf priority 100` on RA, then `clear ip ospf process` on RD (RC becomes the DR, RA the BDR), and then on RC (RA becomes the DR, RD the BDR), as in CG-L40-01.
- `ip mtu 1400` on RB's G0/0/0: RB stays in EXSTART (or EXCHANGE) with the DR and the BDR; `no ip mtu` fixes it. In Packet Tracer the adjacency may come up anyway, if the simulator does not check the MTU in DBDs: you have not made a mistake. You can see the fault on real IOS, for example in CML; for the exam, what matters is recognizing it from the outputs in 40.1 and 40.7.

</details>

<a id="ct-l40-01"></a>
**Your turn · CT-L40-01** · the neighbor that does not appear

A coworker who wanted to “make OSPF faster” has changed something on R-BODYSHOP. Now R1 has no neighbors on G0/0/2. On R-BODYSHOP you read:

```
R-BODYSHOP# show ip ospf interface GigabitEthernet0/0/0
GigabitEthernet0/0/0 is up, line protocol is up
  Internet Address 192.168.10.242/30, Area 0, Attached via Interface Enable
  Process ID 1, Router ID 2.2.2.2, Network Type POINT_TO_POINT, Cost: 1
  …
  Timer intervals configured, Hello 5, Dead 20, Wait 20, Retransmit 5
  …
  Neighbor Count is 0, Adjacent neighbor count is 0
```

On R1's interface at the other end of the link (G0/0/2), the timers are `Hello 10, Dead 40`. What is the problem, which command had the coworker typed, and how do you fix it? What do you see in `show ip ospf neighbor` during the fault?

<details>
<summary>Solution</summary>

The **timers do not match**: R-BODYSHOP uses Hello 5 and dead 20, R1 uses Hello 10 and dead 40. Each router discards the other's Hellos, and they do not become neighbors: in `show ip ospf neighbor` **nothing appears** (not a stuck neighbor: no neighbor at all). The coworker had typed `ip ospf hello-interval 5` on G0/0/0: the dead interval changed to 20 by itself.

Fix on R-BODYSHOP: `interface GigabitEthernet0/0/0`, `no ip ospf hello-interval` (it goes back to 10, and the dead interval to 40). Alternatively, if the shorter timers are a deliberate choice, set **the same ones** on R1. *Attached via Interface Enable* reminds you that on R-BODYSHOP OSPF is enabled with `ip ospf 1 area 0` (L39).

</details>

---

<a id="l40_10"></a>
## 40.10 Explain it in your own words

<a id="e-l40-01"></a>
**Explain it in your own words · E-L40-01** · *open answer*

Davide is still convinced that “all neighbors must be FULL”. Explain to him in 5–7 lines why a DR is elected on a switch with many routers and why his 2-WAY with RB is normal. Add one sentence about what should have worried him instead.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that with many routers, “everyone with everyone” makes the number of synchronizations grow a lot, and that the **DR** (with the **BDR** as a backup) acts as the center;
- explains that every router synchronizes its database **only** with the DR and the BDR, so two **DROTHERs** stay **neighbors** in 2-WAY without becoming adjacent;
- names as a warning sign a neighbor **stuck** in EXSTART/EXCHANGE (or a neighbor that does not appear at all).

**Example:** “On a switch with many routers, if each one had to agree with all the others, there would be a huge number of synchronizations. So they elect one to act as the center, the DR, with a deputy, the BDR. Every router takes its news to those two and gets news from them. You and RB are neither the DR nor the BDR: you hear each other and know the other is there, which is the 2-WAY state, but you don't need to synchronize with each other. You should worry if a neighbor stays stuck in EXSTART, as RB did with the DR, or if it doesn't appear at all.”

</details>

---

<a id="l40_r2"></a>
## Summary

- Network types: **broadcast** (default on Ethernet; DR and BDR) and **point-to-point** (default on serial interfaces; no election; on Ethernet, `ip ospf network point-to-point` at **both** ends). Hello/dead **10/40** in both; NBMA 30/120 (just so you know).
- The **DR** and **BDR** reduce the adjacencies on a shared segment: every router is FULL with them; **DROTHERs** stay in **2-WAY** with one another (normal). DROTHERs send updates to **`224.0.0.6`**, the DR to **`224.0.0.5`**. The DR writes the Type 2 LSA.
- **Election:** highest priority (0–255, default **1**; **0** = never DR/BDR), then highest **router ID**. **Not preemptive**: a better router that arrives later waits. At startup, a **wait** time of 40 s.
- **States:** Down, Init, 2-Way, ExStart, Exchange, Loading, Full. Packets: Hello, DBD, LSR, LSU, LSAck.
- **Requirements:** same area, same subnet (and mask on broadcast), same timers, same authentication, interfaces not passive, **different** router IDs, same MTU. The process ID, priority, and cost can differ.
- **Diagnosis:** no neighbor → area, subnet, timers, authentication, passive interface; neighbor stuck in **EXSTART/EXCHANGE** → **MTU**; `2WAY/DROTHER` → normal, if the segment has a DR; if no router becomes the DR because they all have priority 0, it is a configuration mistake. The most useful command: `show ip ospf interface`.

---

<a id="l40_v"></a>
## 40.11 Lesson quiz

Twelve questions; the last four review L39, L22, and L12. Write down how sure you are, then check your answers in section 40.12.

<a id="v-l40-01"></a>
### V-L40-01 · single choice

What does `ip ospf priority 0` mean on a broadcast interface?

- **A.** The router will certainly become the DR.
- **B.** The cost of the interface becomes 0.
- **C.** The interface no longer sends Hellos.
- **D.** The router cannot become the DR or the BDR.

<a id="v-l40-02"></a>
### V-L40-02 · calculation

Five routers on a switch, powered on together. Which one is the DR, and which one is the BDR?

| Router | Priority | Router ID |
| --- | --- | --- |
| X1 | 10 | `192.0.2.1` |
| X2 | 10 | `198.51.100.7` |
| X3 | 255 | `1.1.1.1` |
| X4 | 0 | `203.0.113.9` |
| X5 | 10 | `198.51.100.10` |

<a id="v-l40-03"></a>
### V-L40-03 · matching

Match each state with its description.

| State | | Description |
| --- | --- | --- |
| 1. Init | | a. The databases are identical. |
| 2. 2-Way | | b. The missing LSAs are requested and received. |
| 3. ExStart | | c. I have received a Hello, but the neighbor has not heard me yet. |
| 4. Loading | | d. The routers decide which one leads the database exchange. |
| 5. Full | | e. We hear each other; the DR is elected here. |

<a id="v-l40-04"></a>
### V-L40-04 · single choice

R1 has G0/0/0 in area 0; R3 has G0/0/0, on the same link, in area 1 (by mistake). What do you see on R1?

- **A.** The neighbor 3.3.3.3 stuck in EXSTART.
- **B.** The neighbor 3.3.3.3 in 2WAY/DROTHER.
- **C.** No neighbor on G0/0/0.
- **D.** The neighbor in FULL, but with a higher cost.

<a id="v-l40-05"></a>
### V-L40-05 · read an output

```
R2# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.9.9.1          1   FULL/DR         00:00:33    10.9.0.1        GigabitEthernet0/0/0
10.9.9.3          1   EXSTART/BDR     00:00:37    10.9.0.3        GigabitEthernet0/0/0
10.9.9.4          1   2WAY/DROTHER    00:00:31    10.9.0.4        GigabitEthernet0/0/0
```

Which line points to a problem, and what is the most likely cause?

<a id="v-l40-06"></a>
### V-L40-06 · true or false, with reasons

“If a router with priority 255 joins a segment that has an active DR, the election is repeated at the first opportunity and the new router becomes the DR.”

<a id="v-l40-07"></a>
### V-L40-07 · single choice

After `ip ospf network point-to-point` at both ends of an Ethernet link, what do you read in `show ip ospf neighbor`?

- **A.** `FULL/  -`
- **B.** `FULL/DR`
- **C.** `2WAY/DROTHER`
- **D.** `FULL/BDR`

<a id="v-l40-08"></a>
### V-L40-08 · calculation

Six OSPF routers are connected to the same switch, with the broadcast network type. How many FULL adjacencies are there? How many pairs of neighbors stay in 2-WAY? How many adjacencies would there be if every router were adjacent with all the others?

<a id="v-l40-09"></a>
### V-L40-09 · review L39 · scenario

On R3-LAB, with OSPF already running, you change `router-id 3.3.3.3` to `router-id 33.33.33.33`. `show ip protocols` still shows `Router ID 3.3.3.3`. Why, and what do you do?

<a id="v-l40-10"></a>
### V-L40-10 · review L39 · single choice

At Valle Alta someone types `passive-interface GigabitEthernet0/0/0` on RA (its only interface toward the switch). What happens?

- **A.** RA is still a DROTHER but keeps its adjacencies.
- **B.** RA loses all its neighbors on the segment.
- **C.** RA becomes the DR for all the routers on the segment.
- **D.** Nothing changes: passive only concerns LANs with PCs.

<a id="v-l40-11"></a>
### V-L40-11 · review L22 · single choice

Which transport protocol carries OSPF packets, and how do they get reliability?

- **A.** TCP, with TCP's handshake and acknowledgments.
- **B.** UDP, with no reliability at all.
- **C.** None: directly in IP (protocol 89), with OSPF's own receipts (LSAck).
- **D.** UDP on port 89, with UDP retransmissions.

<a id="v-l40-12"></a>
### V-L40-12 · review L12 · single choice

On the Valle Alta segment (four routers on a switch, a single VLAN), RA sends a Hello to `224.0.0.5`. How many routers receive it?

- **A.** None: the switch discards multicast frames.
- **B.** Only the DR.
- **C.** Only the DR and the BDR.
- **D.** All three of the other routers.

---

<a id="l40_s"></a>
## 40.12 Explained solutions

<a id="s-v-l40-01"></a>
### Solution V-L40-01

**Correct answer: D.**

- **A.** It is the opposite: 0 excludes the router from the election.
- **B.** The priority has nothing to do with the cost, which cannot be 0 anyway.
- **C.** The Hellos continue: the router is still a neighbor of the others and adjacent with the DR and the BDR. No Hellos is the effect of `passive-interface`.
- **D.** Correct: the router will be a DROTHER on that segment.

Reread [40.4](#l40_4).

<a id="s-v-l40-02"></a>
### Solution V-L40-02

X4 has priority 0: excluded. **X3** has the highest priority (255): it is the **DR**, even with the lowest router ID. Among X1, X2, and X5 (priority 10), the highest router ID wins: `198.51.100.10` beats `198.51.100.7` (10 > 7 in the last octet) and `192.0.2.1`. **BDR = X5**. Reread [ES-L40-01](#es-l40-01).

<a id="s-v-l40-03"></a>
### Solution V-L40-03

**1–c, 2–e, 3–d, 4–b, 5–a.** Reread [40.5](#l40_5).

<a id="s-v-l40-04"></a>
### Solution V-L40-04

**Correct answer: C.**

- **A.** To reach EXSTART, the routers must already be neighbors; with different areas they never become neighbors.
- **B.** 2-WAY also requires the routers to be neighbors.
- **C.** Correct: the area is written in the Hello and must match; the Hellos are discarded.
- **D.** The area has nothing to do with the cost, and the adjacency does not come up.

Reread [40.6](#l40_6).

<a id="s-v-l40-05"></a>
### Solution V-L40-05

The problem line is **10.9.9.3, `EXSTART/BDR`**: R2 should be FULL with the BDR. Most likely cause: **different MTUs** on R2's interface and the BDR's interface. The line `2WAY/DROTHER` is normal (two DROTHERs), and the line `FULL/DR` is correct. Reread [40.7](#l40_7).

<a id="s-v-l40-06"></a>
### Solution V-L40-06

**False.** The election **is not preemptive**: the new router becomes a DROTHER and waits. It will become the BDR only when one of the two goes down (if the DR goes down, the BDR takes its place and a new BDR is elected), and the DR only when, with the new router as the BDR, the current DR goes down. Reread [40.4](#l40_4).

<a id="s-v-l40-07"></a>
### Solution V-L40-07

**Correct answer: A.**

- **A.** Correct: the dash means that there are no roles.
- **B.** There is no DR on a point-to-point link.
- **C.** `2WAY/DROTHER` appears only where a DR is elected, for example on a broadcast segment, between two routers that are neither the DR nor the BDR. On a point-to-point link there is no election: the two routers reach FULL.
- **D.** There is no BDR on a point-to-point link either.

Reread [40.8](#l40_8).

<a id="s-v-l40-08"></a>
### Solution V-L40-08

With a DR and a BDR: 2 × (6 − 2) + 1 = **9** FULL adjacencies. There are 4 DROTHERs: their pairs, in 2-WAY, are 4 × 3 ÷ 2 = **6**. Everyone with everyone: 6 × 5 ÷ 2 = **15** (which is indeed 9 + 6). Reread [40.3](#l40_3).

<a id="s-v-l40-09"></a>
### Solution V-L40-09

The router ID is chosen **when the process starts**: the new value takes effect only when OSPF restarts. IOS tells you so with the message `Reload or use "clear ip ospf process"…`. Run `clear ip ospf process` (confirm with `yes`), knowing that R3's adjacencies will go down for a few seconds. Reread [39.6 in L39](L39_ospf.md#l39_6).

<a id="s-v-l40-10"></a>
### Solution V-L40-10

**Correct answer: B.**

- **A.** Without Hellos, RA is no longer anyone's neighbor.
- **B.** Correct: a passive interface does not send or accept Hellos, so all of RA's adjacencies on that segment go down; the other routers notice at the latest when the dead interval expires.
- **C.** Left alone, RA may declare itself the DR in its own `show ip ospf interface`, but the others do not hear it: they elect a DR and a BDR among themselves.
- **D.** `passive-interface` works on any interface: it is used on LANs precisely because no neighbors are needed there.

Reread [39.7 in L39](L39_ospf.md#l39_7).

<a id="s-v-l40-11"></a>
### Solution V-L40-11

**Correct answer: C.**

- **A.** OSPF does not use TCP.
- **B.** It does not use UDP, and it does have reliability: it provides its own.
- **C.** Correct: IP protocol 89; LSUs are acknowledged with LSAcks and retransmitted if no acknowledgment arrives.
- **D.** 89 is the protocol number in the IP header, not a port.

Reread [22.3 in L22](L22_tcp_udp.md#l22_3).

<a id="s-v-l40-12"></a>
### Solution V-L40-12

**Correct answer: D.**

- **A.** The switch does not discard multicast frames: with no special rules, it floods them like broadcasts.
- **B.** The Hello goes to “all OSPF routers”, not only to the DR.
- **C.** The address that only the DR and the BDR listen to is `224.0.0.6`.
- **D.** Correct: the switch floods the frame out of all the ports in the VLAN except RA's; the other three routers receive it.

Reread [12.3 in L12](L12_switch.md#l12_3).

---

<a id="l40_k"></a>
## 40.13 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L40-01 | What is the default OSPF network type on Ethernet? | Broadcast (with a DR and a BDR) |
| K-L40-02 | How do you avoid the election between two routers connected over Ethernet? | `ip ospf network point-to-point` at both ends |
| K-L40-03 | What are the rules of the DR/BDR election? | Highest priority (default 1, 0 = excluded), then highest router ID; not preemptive |
| K-L40-04 | What are `224.0.0.5` and `224.0.0.6` for? | All OSPF routers; only the DR and BDR |
| K-L40-05 | What are the states of a neighbor, in order? | Down, Init, 2-Way, ExStart, Exchange, Loading, Full |
| K-L40-06 | Is `2WAY/DROTHER` a problem? | No, if the segment has a DR: two DROTHERs do not become adjacent |
| K-L40-07 | A neighbor is stuck in EXSTART/EXCHANGE: why? | Different MTUs on the two interfaces |
| K-L40-08 | What must match for an adjacency? | Area, subnet (and mask), Hello/dead, authentication, MTU; router IDs different; interfaces not passive |
| K-L40-09 | What can differ between two neighbors? | Process ID, priority, cost |

---

<a id="l40_f"></a>
## Lesson sources

- J. Moy, *OSPF Version 2*, RFC 2328, 1998: network types, DR and BDR election, wait timer, neighbor state machine, MTU check in Database Description packets (§ 10.6).
- IANA, *IPv4 Multicast Address Space Registry*: `224.0.0.5` AllSPFRouters, `224.0.0.6` AllDRouters.
- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, OSPF chapter, and *Cisco IOS IP Routing: OSPF Command Reference*: `ip ospf network`, `ip ospf priority`, `ip ospf hello-interval` and `dead-interval`, `ip ospf mtu-ignore`, `clear ip ospf process`.
- Cisco, tech notes *Troubleshoot OSPF Neighbors Stuck in Exstart/Exchange State* (document 13684) and *Understand OSPF Neighbor States* (document 13685).
- Cisco, *OSPF, MTU and LSA Packing Tech Note*, document 116119 (the message `Too many retransmissions` with different MTUs): <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/116119-technote-ospf-mtu-00.html>.
- Cisco, tech note on duplicate router IDs in OSPF, document 23862 (`%OSPF-4-DUP_RTRID` messages): <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/23862-duplicate-router-id-ospf.html>.
- Cisco Networking Academy, *Lab 11.6.1: Basic OSPF Configuration Lab*, 2007 (point-to-point neighbors with *Pri* 0): <https://community.cisco.com/legacyfs/online/legacy/8/9/9/68998-OSPF%20Lab11-1.pdf>; Packet Tracer online help, frequently asked questions (*Pri* 0 or 1 depending on the version)..
- Cisco Networking Academy, *Packet Tracer* activity 2.3.11 *Determine the DR and BDR* (priority, `clear ip ospf process`, restarting Packet Tracer if the roles do not update), Radford University copy: <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/2.3.11%20Packet%20Tracer%20-%20Determine%20the%20DR%20and%20BDR.docx>.
- W. Odom, *Config Lab: OSPF Network Type*, <https://www.certskills.com/clab312/>, and *Big OSPF Lab 1*, <https://www.certskills.com/clab355/>: `ip ospf network point-to-point` in Packet Tracer 8.0, with `reload`; state `POINT`; neighbor column at `0/0`.
- Cisco, official exam topics for 200-301 v2.0, objectives 3.3.a–d.

Valle Alta Technical High School, Ms. Bassi, Davide, and Elena are invented, and so are the routers in the worked example and the questions. The outputs are reconstructed and shortened; the exact format of the log messages and the state shown by the end with the larger MTU (EXSTART or EXCHANGE) can vary with the IOS version. Whether Packet Tracer checks the MTU in DBDs is still to be confirmed.

---

[← Lesson 39 · OSPF: how routers talk to each other](L39_ospf.md) · [Contents](../README.md#contents) · [Lesson 41 · OSPFv3 for IPv6 →](L41_ospfv3.md)
