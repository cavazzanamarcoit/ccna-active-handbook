<a id="l30"></a>
# Lesson 30 · Why we need STP and the root bridge

*Part IV · Hands on the devices*

| | |
| --- | --- |
| **Time** | About two hours, including the lab. The natural break is after section 30.5. |
| **You need** | A notebook and pencils in two colors. For section 30.8, Packet Tracer. |
| **Before this lesson** | [L12 How a switch learns and forwards](L12_switch.md) (flooding and the MAC address table) and [L28 802.1Q trunks](L28_trunk.md) (the link between switches that carries several VLANs). |
| **CCNA v2.0 exam** | 2.5.a: root bridge, root port, and the other port names. This is the foundation for the whole of objective 2.5 (Rapid PVST+), which you will complete in L31. |

**By the end of this lesson, you will be able to:**

1. explain the three kinds of damage caused by a switching loop: a **broadcast storm**, an **unstable MAC address table**, and **duplicate frames**;
2. read a **bridge ID** (priority, extended system ID, MAC address) and predict which switch becomes the **root**;
3. calculate the **path cost** to the root, with both short and long costs;
4. find the **root port** of each switch, the **designated port** of each link, and the **blocked** port, tiebreakers included;
5. explain the states of the original STP, and why a new port stays orange for **about 30 seconds**.

---

<a id="l30_1"></a>
## 30.1 Today's problem: the “safety” cable that blocks a port

The third switch, `SW3-GARAGE`, arrives on the test bench. It is a compact Catalyst that, once the migration is done, will sit on the workshop floor near the car lifts, next to the diagnostic station. You connect it to `SW1-OFFICE` with a trunk, as you learned in L28: port `Fa0/23` on SW1, which you had left parked and shut down in L29 for exactly this purpose, goes to `Gi0/1` on SW3.

The technician looks at the diagram and frowns. “If that cable breaks, the workshop floor is cut off. Let's add a second one, from `SW2-STOREROOM` to SW3: a safety cable.” You connect `Fa0/23` on SW2 to `Gi0/2` on SW3 and configure that link as a trunk too. Now the three switches form a **triangle**.

For about half a minute the lights on the new ports stay orange, then they turn green. Now every light is green except one. And that one is not on the new cable: it is `Gi0/1` on SW2, the **1 Gbit/s** link to the office, which was working perfectly until yesterday.

Marta walks by with her coffee. “You added a cable and a different one went off? That sounds like a terrible deal.”

> “Better one port off than everything stuck”, the technician replies. “If every port in a triangle of switches forwarded traffic, the network would stop working within seconds. But when it came to which port to turn off, the switches made a choice I don't like. You explain to her why.”

Today you will discover the protocol that decided which port to turn off, the **Spanning Tree Protocol** (STP), and you will learn to redo its calculations by hand. In L31 you will persuade it to choose better.

<a id="l30_p"></a>
### Take a guess

<a id="p-l30-01"></a>
**Take a guess · P-L30-01** · *prediction*

Imagine the triangle with **no** port turned off. A PC connected to SW1 sends a broadcast. What happens?

- **A.** Every device receives it once, and that is the end of it.
- **B.** The broadcast goes around the triangle forever and, together with the ones that follow, saturates the network.
- **C.** The switch that sees it come back recognizes it and drops it.
- **D.** After a certain number of hops, the TTL eliminates it.

<a id="p-l30-02"></a>
**Take a guess · P-L30-02** · *prediction*

How does STP choose which port to turn off?

- **A.** It turns off the port that was connected last.
- **B.** It always turns off the slowest link.
- **C.** First it elects a reference switch; then every other switch keeps its cheapest path to that switch and turns off the rest.
- **D.** At random, but only once.

The answers are in sections 30.2 and 30.4.

<a id="l30_r"></a>
### What you need to know already

<a id="r-l30-01"></a>
**Quick check · R-L30-01**

What does a switch do with a broadcast frame? And with a unicast frame for a MAC address that is not in its table?

<details>
<summary>Feedback</summary>

In both cases it **floods** the frame: it sends it out all ports except the one it came in on. Reread [12.3 in L12](L12_switch.md#l12_3).

</details>

<a id="r-l30-02"></a>
**Quick check · R-L30-02**

What does a switch learn from a frame that comes in on port 7?

<details>
<summary>Feedback</summary>

That the frame's **source MAC address** is behind port 7. If it had already learned that address on another port, it **updates** the entry. Reread [12.2 in L12](L12_switch.md#l12_2).

</details>

<a id="r-l30-03"></a>
**Quick check · R-L30-03**

What is the TTL of an IPv4 packet for, and who decreases it?

<details>
<summary>Feedback</summary>

It keeps a packet from circulating forever: **every router** decreases it by 1 and drops the packet when it reaches 0. Reread [21.2 in L21](L21_icmp_ping_traceroute.md#l21_2).

</details>

---

<a id="l30_2"></a>
## 30.2 When an extra cable does harm

The technician's idea is a good one: two paths are better than one. This is called **redundancy**: if a cable or a switch fails, the traffic goes the other way. The trouble is that, between switches, two paths between the same points form a **loop**, and a Layer 2 loop does three kinds of damage.

**1. The broadcast storm.** The PC sends a broadcast to SW1. SW1 floods it: one copy goes to SW2, one to SW3. SW2 floods its copy, including toward SW3; SW3 floods its own toward SW2. Each switch passes on the copies it receives, and two copies travel around the triangle in opposite directions, **forever**. It gets worse: on every lap, all the PCs receive the same copies again, and every **new** broadcast (a PC sends them all the time, for example the ARP requests in L20) adds another two copies that never stop. Within seconds the links are full of broadcasts, the switches' CPUs are overwhelmed, and nobody can work anymore.

Why does nothing stop them? Because the Ethernet frame **has no TTL**. The TTL is in the IP packet, and it is the routers that look at it (L21): a switch neither reads it nor decreases it. And a switch does not remember the frames it has already seen: to the switch, every copy is a new frame.

So here is the answer to **P-L30-01**: it is **B**. **A** would be true without loops: that is exactly the situation STP restores. **C** gives the switch a memory it does not have: it decides frame by frame, with no history. **D** mixes up the layers: the TTL exists in the IP packet, not in the frame, and in any case no switch would decrease it.

**2. The unstable MAC address table** (*MAC flapping*). Copies of the broadcast reach SW3 sometimes on `Gi0/1` and sometimes on `Gi0/2`, always with the same source MAC address, the PC's. SW3 learns the PC first on one port, then on the other, then on the first again: the entry **jumps** back and forth constantly. Replies meant for the PC end up going out the wrong port. Many Cisco switches notice this and write it in the log, with a message like this one:

```
%SW_MATM-4-MACFLAP_NOTIF: Host 001a.2b3c.4d5e in vlan 10 is flapping between port Gi0/1 and port Gi0/2
```

**3. Duplicate frames.** A unicast frame for a MAC address that the switches do not have in their tables yet is flooded: the recipient gets one copy along one path and another copy along the other. Many programs do not expect duplicates and get confused.

<a id="f-l30-01"></a>
**Figure 30.1**

![Three switches connected in a triangle, with no blocked ports. A broadcast sent by a PC is forwarded in both directions around the loop and keeps circulating, because the Ethernet frame has no time-to-live counter. Every new broadcast adds more copies, which saturate the links, and one switch's MAC address table keeps changing the port for the same address.](../figure/L30/F-L30-01.svg)

Without STP, a single broadcast enters the triangle and never leaves it: two copies circulate in opposite directions, and every new broadcast adds more.

<a id="q-l30-01"></a>
**Stop and try · Q-L30-01** · *multiple choice (more than one correct answer)*

Which of these are consequences of a loop between switches without STP? Select all the correct answers.

- **A.** Broadcasts circulate endlessly and saturate the links.
- **B.** The same MAC address is learned on different ports in turn.
- **C.** A host can receive two copies of the same frame.
- **D.** The routers in the loop drop the frames when the TTL reaches 0.
- **E.** The switches turn off the slowest cable by themselves.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, C.**

- **A.** Correct: this is the broadcast storm.
- **B.** Correct: this is MAC address table instability.
- **C.** Correct: these are the duplicate frames.
- **D.** The loop contains switches, not routers; and the frame has no TTL.
- **E.** Without STP, nothing gets turned off: that is exactly the problem.

</details>

> **In the real world · The loop under the desk.** The most common storm does not come from a bad design, but from a cable: someone plugs both ends of a patch cable into the same little switch under the desk, or connects two wall outlets in the same office to each other. A minute later “nothing works anymore”, on the whole floor. In L31 you will see the defenses that shut the port before this happens.

---

<a id="l30_3"></a>
## 30.3 The idea behind STP: a tree inside the triangle

The solution was found in 1985 by Radia Perlman, and it became the **IEEE 802.1D** standard: the **Spanning Tree Protocol** (STP). The idea is simple to state.

- The switches exchange small messages and agree on a **tree**: a set of links that **reaches every switch** (this is what *spanning* means) but has **no loops**, so there is **only one path** between any two points.
- The ports that would close a loop are put in the **blocking** state: they stay on and connected, and they listen, but they do not forward user frames.
- If a link in the tree fails, the switches notice and **unblock** a backup port. The redundancy is still there: it is just kept in reserve.

This is exactly what you saw on the test bench: three cables, a tree made of two of them, one orange port.

**STP messages** are called **BPDUs** (*Bridge Protocol Data Units*; *bridge* is the old name for a switch, and you still find it in all the commands). They travel in multicast frames that switches do not forward like normal frames: they read them and process them. In essence, a BPDU says: “I think the root is this switch; I can reach it at this cost; I am this switch, and I am speaking to you from this port”. In the original STP, the root sends one every **2 seconds** (the *hello* time), and the other switches pass it on downstream, updated with their own data.

The tree is calculated in three steps, which you will see one section at a time:

1. the switches elect the reference switch, the **root** (*root bridge*);
2. every other switch chooses its best port toward the root, the **root port**;
3. on each link, one port is chosen to forward, the **designated port**; the ports that are left over are **blocked**.

> **Under the hood · One root for each VLAN.** The original 802.1D standard calculated a single tree for the whole network. On switches with VLANs, Cisco calculates a **separate tree for each VLAN**, with separate BPDUs on the trunks. This is **PVST+** (*Per-VLAN Spanning Tree Plus*), the default mode on the 2960 in the lab. Recent Catalyst switches with IOS XE start in **Rapid PVST+** instead, the fast version you will see in L31: there, too, each VLAN has its own tree. This way, different VLANs can have different roots and use different cables. The BPDUs defined by the standard go to the multicast address `0180.c200.0000`; those that PVST+ and Rapid PVST+ send for VLANs other than 1 go to `0100.0ccc.cccd`. In the rest of the lesson we calculate the tree for **VLAN 10**: for the others, the reasoning is the same.

---

<a id="l30_4"></a>
## 30.4 Who is in charge: the bridge ID and the root election

For STP, every switch has an identity, the **bridge ID** (BID), which is 8 bytes long. It has two parts:

- the **priority** (*bridge priority*), 2 bytes, chosen by the administrator; the default value is **32768**;
- the switch's **MAC address**, 6 bytes: an address that belongs to its system board, different on every device.

With PVST+ there is one more detail. The 2 bytes of the priority are split: the first **4 bits** are the actual priority, and the other **12 bits** contain the **VLAN number**, the *extended system ID*. This way the same switch has a different BID for each VLAN, without using up one MAC address per VLAN. There are two practical consequences:

- the priority can be set only in **multiples of 4096** (the 4 high-order bits are worth 4096, 8192, 16384, and 32768): from 0 to 61440, **16 possible values**;
- the priority you see in outputs is **priority + VLAN number**: for VLAN 10, with the default value, `32768 + 10 = 32778`.

<a id="f-l30-02"></a>
**Figure 30.2**

![The bridge ID is 64 bits long: 4 priority bits, worth 32768 by default, 12 bits with the VLAN number, here 10, and 48 bits with the switch's MAC address. Priority and VLAN added together give 32778.](../figure/L30/F-L30-02.svg)

The bridge ID of SW1 in VLAN 10: 4 bits of priority, 12 bits of VLAN, 48 bits of MAC address.

**The election.** The switch with the **lowest bridge ID** wins. The comparison works like comparing two whole numbers: first the **priority** (with the VLAN), and only if the priorities are equal the **MAC address**, digit by digit.

When it starts up, every switch believes it is the root and sends BPDUs that name itself. When it receives a BPDU that names a **better** root (with a lower BID), it stops claiming to be the root, accepts that one, and passes it on. Within a few seconds only one root is left, the same for everyone.

<a id="t-l30-01"></a>
**Table 30.1 · T-L30-01** · the three switches on the test bench, VLAN 10, default values

| Switch | Priority + VLAN | MAC address | Who wins |
| --- | --- | --- | --- |
| `SW1-OFFICE` | 32778 | `5c5a.c7d1.8a00` | |
| `SW2-STOREROOM` | 32778 | `5c5a.c7d1.9b00` | |
| `SW3-GARAGE` | 32778 | `0026.0b5e.4300` | **root**: equal priorities, lowest MAC address |

The priorities are equal, so the MAC address decides: `0026…` is lower than `5c5a…` (the first digit, 0 versus 5, is enough). **The root is SW3-GARAGE**, the compact switch on the workshop floor: not the biggest, not the fastest, not the most central. Just the one with the lowest MAC address. And the MAC address says nothing about how suitable a switch is as the root: the job could go to the **oldest and slowest** switch on the network.

So here is the answer to **P-L30-02**: it is **C**. STP does not look at the order in which links were connected (**A**), and it does not decide at random (**D**). Nor does it turn off “the slowest cable” (**B**): speed enters the calculation through the costs, but only **after** the root election. In fact, on the test bench it was the fastest cable that ended up turned off. You will soon see why.

> **Common mistake · “The most powerful switch becomes the root.”** No: STP does not know how powerful a switch is. The lowest BID wins, and with default priorities the MAC address decides. That is why a good design **does not leave** the election to chance: it chooses the root by lowering its priority (L31).

<a id="q-l30-02"></a>
**Stop and try · Q-L30-02** · *calculation*

A switch has priority 4096, and you are looking at its `show spanning-tree` output for VLAN 20. What number appears as the priority in the bridge ID? And with the default priority?

<details>
<summary>Feedback</summary>

**4116** (4096 + 20) and **32788** (32768 + 20). The VLAN number is always added to the configured priority.

</details>

<a id="q-l30-03"></a>
**Stop and try · Q-L30-03** · *single choice*

Three switches in VLAN 1. Which one becomes the root?

| Switch | Priority + VLAN | MAC address |
| --- | --- | --- |
| X | 32769 | `0001.0000.0001` |
| Y | 24577 | `00d0.ba11.2233` |
| Z | 24577 | `00d0.ba11.2230` |

- **A.** X, because it has the lowest MAC address.
- **B.** Y, because its MAC address ends with a higher digit.
- **C.** Z, because with equal priorities it has the lower MAC address.
- **D.** None: with different priorities, the election cannot finish.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The MAC address counts only when priorities are equal: X has the highest priority value (32769), so it is out.
- **B.** The **lowest** BID wins, not the highest.
- **C.** Correct: Y and Z have the same priority, and `…2230` is lower than `…2233`.
- **D.** Different priorities actually settle it sooner: the lowest one wins.

</details>

---

<a id="l30_5"></a>
## 30.5 The cheapest path: costs and root ports

Once the root has been elected, every other switch asks itself: **which of my ports gets me to the root at the lowest cost?** To answer, STP gives every port a **cost** (*port cost*) that depends on its **speed**: the faster the port, the lower the cost.

There are two cost tables. The **short** one is the historical 802.1D table, with small numbers; the **long** one was created when speeds arrived that the short table could no longer tell apart. Its values, in the table below, all come from one division: **20,000,000,000,000 divided by the speed in bit/s**.

<a id="t-l30-02"></a>
**Table 30.2 · T-L30-02** · port costs

| Speed | Short cost (802.1D-1998) | Long cost (802.1D-2004, 802.1t) |
| --- | --- | --- |
| 10 Mbit/s | 100 | 2,000,000 |
| 100 Mbit/s | 19 | 200,000 |
| 1 Gbit/s | 4 | 20,000 |
| 10 Gbit/s | 2 | 2,000 |
| 25 Gbit/s | — | 800 |
| 40 Gbit/s | — | 500 |
| 100 Gbit/s | — | 200 |

In IOS outputs, the long numbers appear without commas: `200000`, `20000`. Which table is in use depends on the model and the version: the 2960 in the lab uses the **short** one; on the Catalyst 9000 it changes from one IOS XE version to another. You can read it with `show spanning-tree summary`, on the line *Pathcost method used* (on some models it starts with *Configured*). The table must be the same **on all the switches**, otherwise the costs cannot be compared: you choose it with `spanning-tree pathcost method long` (or `short`). In this lesson, unless we say otherwise, the calculations use the **short** costs.

**The path cost to the root** (*root path cost*) is calculated like this: the root advertises cost **0**; every switch that receives a BPDU on a port **adds the cost of that port** and advertises the total downstream. In practice, the cost of a path is the sum of the costs of the ports that each switch uses to **send** traffic toward the root, which are the same ports on which it **receives** the BPDUs. The ports at the other end of the cables do not count.

**The root port** of a switch is the port with the lowest path cost. Every switch that is not the root has **exactly one**. The root has none: it is already there.

Watch out for one detail on the test bench: SW3's ports are called `Gi0/1` and `Gi0/2`, but at the other end are the `Fa0/23` ports of SW1 and SW2, which only go up to 100 Mbit/s. A link runs at the speed of its slower side, so **SW3's Gi ports also run at 100 Mbit/s and cost 19**. The cost depends on the speed the port is actually running at, not on its name.

> **A note on port names.** In the story, the switches are Catalysts with IOS XE, whose ports have names like `GigabitEthernet1/0/1`. In this book we use the names from the Packet Tracer model (2960-24TT): 24 ports `Fa0/1`–`Fa0/24` at 100 Mbit/s and two ports `Gi0/1`–`Gi0/2` at 1 Gbit/s. On the real switches all the ports run at 1 Gbit/s, and the three links would all have the same cost (4 with the short table, 20,000 with the long one); the tree with SW3 as root and the one in L31 would stay the same. Only the guided case CG-L30-01 would change: SW2 and SW3 would tie on cost, the lower MAC address, SW3's, would decide, and SW2's port would be blocked. The model's different speeds are there to give you some calculations to do.

<a id="es-l30-01"></a>
**Worked example · ES-L30-01** · the root ports on the test bench

Root: **SW3** (30.4). Short costs. Links: SW1 `Gi0/1` – SW2 `Gi0/1` at 1 Gbit/s (cost 4); SW1 `Fa0/23` – SW3 `Gi0/1` at 100 Mbit/s (19); SW2 `Fa0/23` – SW3 `Gi0/2` at 100 Mbit/s (19).

**SW1.** Two paths to SW3:
- direct, going out `Fa0/23`: **19**;
- through SW2: SW1 goes out `Gi0/1` (4), then SW2 goes out `Fa0/23` (19): 4 + 19 = **23**.

SW1's root port: **`Fa0/23`**, cost 19.

**SW2.** By symmetry: direct, out `Fa0/23`, **19**; through SW1, 4 + 19 = **23**. SW2's root port: **`Fa0/23`**, cost 19.

**SW3** is the root: no root port, cost 0.

**The reasoning in brief:** for each switch, list the paths to the root, add up the costs of the ports the traffic goes out of, and take the lowest total.

**Tiebreakers.** What if two ports have the same cost? STP never leaves the choice to chance: it compares, in order, the data in the BPDUs received on each port.

<a id="t-l30-03"></a>
**Table 30.3 · T-L30-03** · how the root port is chosen, in order

| Step | The winner is the port that… |
| --- | --- |
| 1 | has the lowest **path cost** to the root |
| 2 | receives BPDUs from the neighbor with the **lowest bridge ID** |
| 3 | receives BPDUs from the neighbor's port with the lowest **port priority** (default 128) |
| 4 | receives BPDUs from the neighbor's port with the lowest **port number** |

Step 2 is for when two paths of equal cost go through different neighbors. Steps 3 and 4 are for when there are **two parallel cables to the same neighbor**: there, the neighbor's bridge ID is the same, so the decision falls to the *port ID* **of the neighbor's port**, that is, its priority and number, which you see in outputs as `128.25` (priority 128, port number 25). In this lesson's outputs, `Fa0/1`–`Fa0/24` have the numbers 1 to 24, `Gi0/1` has 25, and `Gi0/2` has 26; on other models the numbers are different, so always read them in the output.

<a id="q-l30-04"></a>
**Stop and try · Q-L30-04** · *single choice*

SW2 has two 1 Gbit/s cables to the root, SW1: its `Gi0/1` goes to `Gi0/2` on SW1, and its `Gi0/2` goes to `Gi0/1` on SW1. The *port ID* of `Gi0/1` on SW1 is `128.25`, and that of `Gi0/2` on SW1 is `128.26`. Which port on SW2 becomes the root port?

- **A.** `Gi0/1` on SW2, because it has the lowest number.
- **B.** `Gi0/2` on SW2, because it is connected to the SW1 port with the lowest number.
- **C.** Both: they have the same cost.
- **D.** Neither: with equal costs, STP blocks both.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** This is the most common mistake: the tiebreaker looks at the port ID **of the neighbor** that sends the BPDU, not at the switch's own.
- **B.** Correct: same cost (4), same neighbor (SW1); what decides is the SW1 port the BPDU comes from: `Gi0/1` (128.25) beats `Gi0/2` (128.26).
- **C.** There is only one root port: two active ports toward the same neighbor would create the loop again.
- **D.** Blocking both would isolate SW2: STP always chooses one root port.

</details>

> **Break.** If you need one, stop here. When you come back, answer from memory: who wins the root election? How do you calculate the cost of a path to the root?

---

<a id="l30_6"></a>
## 30.6 One doorkeeper per cable: designated ports and the blocked port

Root ports lead each switch **toward** the root. But the tree must also carry traffic **from** the root out to all the links. For this reason, on **every link** (STP calls it a *segment*) there is exactly one port in charge of forwarding onto that link: the **designated port**. Think of a doorkeeper: each hallway has only one, standing at the end closer to the root.

On each link, the designated port belongs to the switch that **advertises the lowest cost to the root**. If there is a tie, the same kind of tiebreakers apply: lowest bridge ID, then lowest port ID.

Three rules that will save you time:

1. all the active ports of the **root** are designated (they advertise cost 0, and nobody can do better);
2. on a link that has a root port at one end, the other end is **designated**;
3. a port that is neither root nor designated is **blocked**. In the original STP it is called a *non-designated* port in the blocking state; in today's Cisco outputs you find it as **`Altn BLK`**, a blocked alternate port (the name “alternate” comes from Rapid STP, L31).

<a id="es-l30-02"></a>
**Worked example · ES-L30-02** · which port is blocked on the test bench

Let's continue from ES-L30-01.

| Link | End A | End B | Which is designated | The other end |
| --- | --- | --- | --- | --- |
| SW1–SW3 | SW1 `Fa0/23` (root port) | SW3 `Gi0/1` | SW3 (it is the root) | SW1's root port |
| SW2–SW3 | SW2 `Fa0/23` (root port) | SW3 `Gi0/2` | SW3 (it is the root) | SW2's root port |
| SW1–SW2 | SW1 `Gi0/1` | SW2 `Gi0/1` | ? | ? |

On the SW1–SW2 link, neither end is a root port. Which one is designated? SW1 advertises cost **19**, SW2 advertises **19**: a tie. The tiebreaker is the bridge ID. The priorities are equal (32778), and SW1's MAC address, `5c5a.c7d1.8a00`, is lower than SW2's, `5c5a.c7d1.9b00`. **SW1** wins: its `Gi0/1` is designated, and **`Gi0/1` on SW2 is blocked**.

That is the orange port from 30.1. And that is why the technician does not like it: the 1 Gbit/s link between the office and the storeroom is sitting idle, and the traffic between SW1 and SW2 takes a detour **through the workshop floor**, over two 100 Mbit/s cables. The “safety cable” is not a spare at all: it is now part of the main path.

**The reasoning in brief:** root → each switch's root port → a designated port on every link → whatever is left is blocked.

<a id="f-l30-03"></a>
**Figure 30.3**

![Three switches in a triangle. SW3 has the lowest MAC address and is elected root. SW1 and SW2 choose the port on their direct link to SW3 as their root port, with cost 19. On the 1-gigabit link between SW1 and SW2, both advertise cost 19; SW1 wins because it has the lower bridge ID, and SW2's port is blocked. Traffic between SW1 and SW2 therefore goes through SW3.](../figure/L30/F-L30-03.svg)

The VLAN 10 tree on the test bench with default priorities: SW3 is the root, and the blocked port is Gi0/1 on SW2.

**How you see it on the switch.** The command is `show spanning-tree`, optionally limited to one VLAN. Here is SW2, in VLAN 10, with the switch in PVST+ mode as it comes from the factory (output from the 2960 in the lab, shortened):

```
SW2-STOREROOM# show spanning-tree vlan 10

VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    32778
             Address     0026.0b5e.4300
             Cost        19
             Port        23 (FastEthernet0/23)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     5c5a.c7d1.9b00
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  300 sec

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Fa0/23              Root FWD 19        128.23   P2p
Gi0/1               Altn BLK 4         128.25   P2p
```

How to read it:

- **`protocol ieee`**: this is the original STP, 802.1D, run per VLAN (PVST+). In L31 you will see `rstp`.
- **Root ID**: who the root is (priority and MAC address), the **cost** at which SW2 reaches it (19), and its **root port** (port number 23, `Fa0/23`).
- **Bridge ID**: SW2's identity in this VLAN, broken down as `priority 32768 sys-id-ext 10`.
- **Port table**: role (`Root`, `Desg`, `Altn`), state (`FWD` forwards, `BLK` blocks), cost **of the port** (not of the path), port ID, and link type (`P2p`, point-to-point). The cost 4 of `Gi0/1` is the cost of the port itself: SW2 would add it if it ever used that port as its root port.

On the root, instead of the cost and port you see the line `This bridge is the root`, and all the ports are `Desg FWD`.

<a id="q-l30-05"></a>
**Stop and try · Q-L30-05** · *read an output*

This is SW1, in the same VLAN and at the same moment (the ports to the PCs are left out). Complete the two rows of the port table: role, state, cost.

```
SW1-OFFICE# show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    32778
             Address     0026.0b5e.4300
             Cost        19
             Port        23 (FastEthernet0/23)
…
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Fa0/23              ____ ___ __        128.23   P2p
Gi0/1               ____ ___ __        128.25   P2p
```

<details>
<summary>Feedback</summary>

`Fa0/23` **Root FWD 19**: it is the root port, at 100 Mbit/s. `Gi0/1` **Desg FWD 4**: SW1 won the tiebreaker on the link with SW2 (same advertised cost, 19; lower BID), so its port forwards. Reread ES-L30-02.

</details>

<a id="cg-l30-01"></a>
**Guided case · CG-L30-01** · what if SW1 were the root?

The technician suggests giving SW1 priority **4096** in VLAN 10; SW2 and SW3 stay at 32768. Short costs, same links. Fill in the blanks.

1. SW1's bridge ID in VLAN 10: priority **____**. The root is **____**.
2. SW2: direct path out `Gi0/1` = **____**; through SW3 = 19 + 19 = **____**. Root port: **____**.
3. SW3: direct path out `Gi0/1` = **____**; through SW2 = **____** + **____** = **____**. Root port: **____**.
4. SW2–SW3 link: SW2 advertises **____**, SW3 advertises **____**. Designated: **____**. Blocked port: **____**.

<details>
<summary>Feedback</summary>

1. **4106** (4096 + 10). The root is **SW1**: 4106 beats 32778, and the MAC address no longer matters.
2. Direct **4**; through SW3 **38**. Root port: **`Gi0/1`**.
3. Direct **19**; through SW2: SW3 goes out `Gi0/2` (19) + SW2 goes out `Gi0/1` (4) = **23**. Root port: **`Gi0/1`**.
4. SW2 advertises **4**, SW3 advertises **19**. Designated: **`Fa0/23` on SW2**. Blocked: **`Gi0/2` on SW3**.

Now the 1 Gbit/s link forwards, and the one in reserve is the safety cable, just as the technician wanted. This is the configuration you will do in L31, with a more convenient command.

</details>

---

<a id="l30_7"></a>
## 30.7 Port states and the 30 seconds

In L02, when you connected the first PC to the switch, we asked you to wait for the green light, which could take “a little over half a minute”. We promised you an explanation: here it is.

A port that has just come up **cannot forward right away**: it might close a loop that STP has not seen yet. The original STP takes it through a series of **states** (*port states*), with fixed times.

<a id="t-l30-04"></a>
**Table 30.4 · T-L30-04** · the states of a port in the original STP (802.1D)

| State | Forwards user frames? | Learns MAC addresses? | Handles BPDUs? | How long it lasts |
| --- | --- | --- | --- | --- |
| *disabled* | no | no | no | as long as the port is down, because of its configuration or a fault |
| *blocking* | no | no | receives them | until STP chooses the port; after a remote failure, up to 20 s (*max age*) |
| *listening* | no | no | receives and sends them | 15 s (*forward delay*) |
| *learning* | no | **yes** | receives and sends them | 15 s (*forward delay*) |
| *forwarding* | **yes** | yes | yes | normal state of root and designated ports |

Why two waits? In **listening**, the port waits until BPDUs from the whole network have had time to arrive, so that nobody forwards before the tree has been decided. In **learning**, it fills the MAC address table, so that when it starts forwarding it does not have to flood everything. Here is the math behind the orange light:

- new port, no failure: listening + learning = **15 + 15 = 30** seconds;
- blocked port that must take over after the failure of a **remote** link (one that the switch does not see directly): first it waits for the old information to expire (*max age*, 20 s), then listening and learning: **20 + 15 + 15 = 50** seconds.

If the link that failed is the one on the switch's own root port, the switch notices immediately that the cable is down: the backup port skips the 20 s wait, and only the 30 s remain.

<a id="t-l30-05"></a>
**Table 30.5 · T-L30-05** · the three STP timers (default values)

| Timer | Value | What it is for |
| --- | --- | --- |
| *Hello Time* | 2 s | how often the root sends BPDUs |
| *Max Age* | 20 s | how long the information in a BPDU is kept if it is no longer refreshed |
| *Forward Delay* | 15 s | how long the listening state and the learning state each last |

These are the three timers you see in every `show spanning-tree`. **Do not change them** to shorten the waits: it is easy to get it wrong, and you risk creating loops. For a PC, 30 seconds is an eternity (so long that a DHCP request may fail, L43): the right cure is **PortFast** and **Rapid STP**, which you will see in L31 and which bring the times down to less than a second.

> **On the exam · Names and states.** Questions about the original STP often ask for the order of the states (*blocking → listening → learning → forwarding*), the state in which MAC addresses are learned (*learning*), and the timers (2, 20, 15). But the v2.0 exam topics are about **Rapid PVST+**: the RSTP states (L31) matter more.

<a id="q-l30-06"></a>
**Stop and try · Q-L30-06** · *put in order*

Put in order the states that a port goes through in the original STP when it has just come up and is going to become designated.

- **A.** *forwarding*
- **B.** *learning*
- **C.** *blocking*
- **D.** *listening*

<details>
<summary>Feedback</summary>

**Correct order: C, D, B, A.** Blocking when it comes up, then listening (15 s), learning (15 s), forwarding.

</details>

> **Under the hood · When the tree changes.** If the tree changes, many MAC addresses are now behind different ports. The switch that notices the change alerts the root with a special BPDU (*Topology Change Notification*, TCN); the root tells everyone, and for a while the switches **shorten** the aging time of the entries in the MAC address table from 300 to 15 seconds, so that old entries disappear quickly. That is why, for a few seconds after a failure, you see more flooding than usual.

---

<a id="l30_8"></a>
## 30.8 STP in the lab

<a id="a-l30-01"></a>
**Activity · A-L30-01** · the triangle in Packet Tracer

Start from `L29_bordo_rete.pkt`: SW1 and SW2 are connected by a trunk between their `Gi0/1` ports, the native VLAN is 999, and port `Fa0/23` on both switches is parked in VLAN 998 and shut down.

1. **The third switch.** Add a **2960** switch and name it `SW3-GARAGE`. Give it the basic configuration as in L25, with management on `interface vlan 99`, address `192.168.10.228 255.255.255.240`.
2. **The VLANs on SW3.** Create the same VLANs, as in L27: `vlan 10`, `name OFFICE`, and so on for 20 (`STOREROOM`), 30 (`GARAGE`), 40 (`GUEST`), 50 (`VOICE`), 60 (`CAMERAS`), 99 (`MGMT`), and 999 (`NATIVE`). Without VLAN 10 on SW3, SW3 does not take part in the VLAN 10 tree.
3. **The cables.** Among the connections, choose the copper crossover cable (*Copper Cross-Over*): when you click each switch, Packet Tracer lets you pick the port from a menu. Connect SW1 `Fa0/23` – SW3 `Gi0/1` and SW2 `Fa0/23` – SW3 `Gi0/2`.
4. **The trunks.** On SW1 and SW2, port `Fa0/23`; on SW3, ports `Gi0/1` and `Gi0/2`:

   ```
   SW3-GARAGE(config)# interface range gigabitEthernet0/1 - 2
   SW3-GARAGE(config-if-range)# switchport mode trunk
   SW3-GARAGE(config-if-range)# switchport trunk native vlan 999
   SW3-GARAGE(config-if-range)# switchport trunk allowed vlan 10,20,30,40,50,60,99,999
   SW3-GARAGE(config-if-range)# switchport nonegotiate
   SW3-GARAGE(config-if-range)# end
   ```

   (On SW1 and SW2 do the same, with `interface fastEthernet0/23`; in addition, update the `description` and enter `no shutdown`, because the port was parked.)
5. **Wait.** Watch the lights: orange, then green after about 30 s; one stays orange. To avoid waiting, press *Fast Forward Time*.
6. **Read the tree.** On each switch: `show spanning-tree vlan 10`. For each switch, write down the priority and MAC address of the Root ID, the cost, and the root port; for each port, write down the role and the state.
7. **Predict, then check.** The MAC addresses in your file **are not** the ones in the story: Packet Tracer makes them up. With **your** MAC addresses, redo by hand the calculation in ES-L30-01 and ES-L30-02 (root, root ports, designated ports, blocked port) and compare it with the outputs.
8. **Save** as `L30_triangolo.pkt`.

<details>
<summary>What to expect</summary>

The links between switches use six ports in all (two per switch); then there are the active PC ports in VLAN 10. Exactly **one** port is in `BLK`, and all the others are in `FWD`. The root is the switch with the lowest MAC address, with the line `This bridge is the root`. If the root in your file is SW1 or SW2, the result is different from the story, but the method is the same, and your calculation must match the outputs.

- Packet Tracer may show a **cost of 19** on SW3's `Gi` ports too: this is right, because they are running at 100 Mbit/s.
- If a port stays in `BLK` and your calculation said something else, check that you compared the MAC addresses starting from the first digit, and that on the link you compared the **advertised costs**, not the port costs.
- If SW3 does not appear in the VLAN 10 tree, either VLAN 10 is missing on SW3 or the trunk is not active (`show interfaces trunk`, L28).

</details>

<a id="a-l30-02"></a>
**Activity · A-L30-02** · a variation without instructions: the 30 seconds and the storm

Make a **copy** of the file (`L30_tempesta.pkt`). Two goals, with no step-by-step guidance.

1. Shut down (`shutdown`) and bring back up (`no shutdown`) a port in `FWD` on a link between switches, for example `Fa0/23` on SW1. Repeat `show spanning-tree vlan 10` every few seconds and watch the port go through the intermediate states. Time it.
2. SW1 already has `PC-OFF2` in VLAN 10; add a PC in VLAN 10 on SW2 as well (access port, L27; if the port was parked, bring it back up). Then **disable** STP for VLAN 10 on all three switches with `no spanning-tree vlan 10`. In *Simulation* mode, ping an address that nobody has, and watch what the ARP requests do. At the end, **enable** STP again with `spanning-tree vlan 10`.

<details>
<summary>What to expect</summary>

1. In the outputs, the port goes from `BLK` to the intermediate states, abbreviated `LIS` (*listening*) and `LRN` (*learning*), and then to `FWD`, in about **30 s**. Packet Tracer may abbreviate the states a little differently: what matters is the transition, not the three letters. If you use *Fast Forward Time*, simulated time runs faster than real time.
2. The copies of the ARP request travel in both directions and never stop; on every lap the PCs receive them again, and every new ping adds more: this is the storm in F-L30-01. In *Realtime* mode the simulator may slow down a lot. Remember to enable STP again, and **never** try this on a real network.

</details>

<a id="ct-l30-01"></a>
**Your turn · CT-L30-01** · the wholesale warehouse's square

*Fictional case.* A wholesale warehouse has four switches connected in a ring. In VLAN 1:

| Switch | Configured priority | MAC address |
| --- | --- | --- |
| SW-A | 4096 | `001e.7a10.0100` |
| SW-B | 32768 | `001e.7a10.0200` |
| SW-C | 32768 | `001e.7a10.0300` |
| SW-D | 32768 | `001e.7a10.0400` |

Links: SW-A `Gi0/1` – SW-B `Gi0/1` (1 Gbit/s); SW-B `Gi0/2` – SW-C `Gi0/1` (1 Gbit/s); SW-C `Gi0/2` – SW-D `Gi0/1` (1 Gbit/s); SW-D `Fa0/24` – SW-A `Fa0/24` (100 Mbit/s). Short costs.

Find the root, the root port and path cost of each switch, the designated port of each link, and the blocked port. Then answer: does the result change with the long costs?

<details>
<summary>Solution</summary>

**Root: SW-A** (4097 versus 32769).

| Switch | Root port | Cost to the root |
| --- | --- | --- |
| SW-B | `Gi0/1` | 4 |
| SW-C | `Gi0/1` | 4 + 4 = 8 (the other path, through SW-D, costs 4 + 19 = 23) |
| SW-D | `Gi0/1` | 4 + 4 + 4 = 12 (the direct path out `Fa0/24` costs 19) |

Designated: SW-A–SW-B → SW-A `Gi0/1`; SW-B–SW-C → SW-B `Gi0/2` (advertises 4 versus 8); SW-C–SW-D → SW-C `Gi0/2` (8 versus 12); SW-D–SW-A → SW-A `Fa0/24` (the root advertises 0). **Blocked: SW-D `Fa0/24`.**

With the long costs (20,000 for 1 Gbit/s, 200,000 for 100 Mbit/s) the result is **the same**: three 1 Gbit/s hops cost 60,000, less than the 200,000 of the slow link. That is a good sign: here it is the slowest cable that STP keeps in reserve, because the root was chosen well.

</details>

---

<a id="l30_9"></a>
## 30.9 Explain it in your own words

<a id="e-l30-01"></a>
**Explain it in your own words · E-L30-01** · *open answer*

Answer Marta in 5–7 lines: why did the technician say “better one port off than everything stuck”, and why was the port that went off not the one you would expect? Use the words loop, root, and cost.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that three switches connected in a triangle form a **loop** in which broadcasts would circulate endlessly;
- explains that STP turns off one port to leave only one path, and keeps the other in reserve;
- explains that the choice starts from the **root**, which is elected without looking at speed, and that the **costs** are calculated toward it.

**Example:** “With three switches in a triangle, there are two paths between every pair, and a message ‘for everyone’ would go around the loop forever; every new message would join the others, until the network was completely stuck. The switches know this, and they agree to keep one port in reserve: if a cable breaks, they turn it back on. To decide which one, they first elect a boss, the root, and then each of them chooses the path with the lowest cost to get there. They picked the boss based on a factory number, and it turned out to be the workshop switch: that is why the fast cable between the office and the storeroom ended up in reserve. Next time, we choose the boss.”

</details>

---

<a id="l30_r2"></a>
## Summary

- A switching **loop** causes a **broadcast storm**, an **unstable MAC address table**, and **duplicate frames**: the Ethernet frame has no TTL, and switches do not remember frames.
- **STP** (IEEE 802.1D) blocks the extra ports and leaves a **tree** with no loops; the blocked ports stay ready to take over. Its messages are **BPDUs**. Cisco calculates one tree for each VLAN: with **PVST+** on the 2960 in the lab, with **Rapid PVST+** (L31) on recent Catalyst switches.
- **Bridge ID** = priority (multiples of 4096, default 32768) + **extended system ID** (the VLAN) + MAC address. The **lowest** BID becomes the **root**: first the priority, then the MAC address.
- Short **costs**: 100, 19, 4, 2 for 10 M, 100 M, 1 G, 10 G. Long costs: 20 Tbit/s ÷ speed (2,000,000, 200,000, 20,000, 2,000). The cost to the root is the sum of the costs of the ports each switch uses to go out toward the root.
- **Root port:** one per non-root switch, the one with the lowest cost. Tiebreakers: cost, the neighbor's BID, then the priority and then the number of the **neighbor's port**.
- **Designated port:** one per link, on the side of the switch that advertises the lowest cost (tiebreakers: BID, port ID). All the root's ports are designated. The other ports are **blocked** (`Altn BLK`).
- Original STP: *blocking → listening (15 s) → learning (15 s) → forwarding*: **30 s** for a new port, up to **50 s** after a remote failure. Timers: hello 2, max age 20, forward delay 15.

---

<a id="l30_v"></a>
## 30.10 Lesson quiz

Twelve questions; the last four review L12, L28, L21, and L06. Write down how sure you are, then check your answers in section 30.11.

<a id="v-l30-01"></a>
### V-L30-01 · single choice

Why can a broadcast circulate forever in a switching loop?

- **A.** Because the switches send it back out the ingress port.
- **B.** Because broadcasts have priority over other frames.
- **C.** Because the MAC address table is full.
- **D.** Because the Ethernet frame has no field that counts down at every hop.

<a id="v-l30-02"></a>
### V-L30-02 · calculation

In VLAN 30, a switch shows `Bridge ID Priority 24606`. What priority was configured? Was it an allowed value?

<a id="v-l30-03"></a>
### V-L30-03 · single choice

Which of these bridge IDs wins the root election?

- **A.** 32769 · `0000.0c00.0001`
- **B.** 61441 · `0000.0000.0001`
- **C.** 32769 · `0001.4200.0001`
- **D.** 28673 · `00d0.ffff.fffe`

<a id="v-l30-04"></a>
### V-L30-04 · calculation

A switch's path to the root goes out, in order, one port at 100 Mbit/s, one at 1 Gbit/s, and another at 1 Gbit/s. What does the path cost with the short costs? And with the long costs?

<a id="v-l30-05"></a>
### V-L30-05 · true or false, with reasons

“Every switch has a root port, including the root.”

<a id="v-l30-06"></a>
### V-L30-06 · read an output

This output comes from SW3, in a different configuration of the test bench. Work out from it: who is the root? What does it cost SW3 to reach it? Which port is blocked?

```
SW3-GARAGE# show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    4106
             Address     5c5a.c7d1.8a00
             Cost        19
             Port        25 (GigabitEthernet0/1)
…
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi0/1               Root FWD 19        128.25   P2p
Gi0/2               Altn BLK 19        128.26   P2p
```

<a id="v-l30-07"></a>
### V-L30-07 · matching

Match each state of the original STP to what the port does.

| State | What it does |
| --- | --- |
| 1. *blocking* | a. forwards user frames |
| 2. *listening* | b. learns MAC addresses but does not forward |
| 3. *learning* | c. receives BPDUs, does not send them, does not forward |
| 4. *forwarding* | d. sends and receives BPDUs, does not learn or forward |

<a id="v-l30-08"></a>
### V-L30-08 · find the mistake

A student writes: “On the link between SW1 and SW2, the designated port is the one with the lowest port cost: the 1 Gbit/s port always beats the 100 Mbit/s one”. Correct this statement.

<a id="v-l30-09"></a>
### V-L30-09 · review L12 · single choice

A switch receives the same source MAC address first on port `Gi0/1` and then, a moment later, on `Gi0/2`. What does it do with its MAC address table?

- **A.** It keeps the first entry and drops the frame.
- **B.** It creates two entries, one per port.
- **C.** It updates the entry: now the MAC address is behind `Gi0/2`.
- **D.** It deletes the whole table.

<a id="v-l30-10"></a>
### V-L30-10 · review L28 · single choice

On the test bench, the trunks use native VLAN 999. What does this mean for VLAN 999 frames that cross a trunk?

- **A.** They travel with the 802.1Q tag 999.
- **B.** They travel without a tag.
- **C.** They are dropped.
- **D.** They travel with the tag of VLAN 1.

<a id="v-l30-11"></a>
### V-L30-11 · review L21 · single choice

Who decreases the TTL of an IPv4 packet?

- **A.** Every router that forwards the packet.
- **B.** Every switch that forwards the frame.
- **C.** Only the recipient.
- **D.** Only the sender, before sending it.

<a id="v-l30-12"></a>
### V-L30-12 · review L06 · calculation

On the test bench, with SW3 as root, a 600 MB file goes from a PC on SW1 to a server on SW2 and passes through SW3, over 100 Mbit/s links. How long does it take, at least? And if the whole path, including the ports of the two computers, ran at 1 Gbit/s?

---

<a id="l30_s"></a>
## 30.11 Explained solutions

<a id="s-v-l30-01"></a>
### Solution V-L30-01

**Correct answer: D.**

- **A.** A switch never sends a frame back out the port it came in on: the endless trip comes from the loop, not from a bounce.
- **B.** Broadcasts have no priority; they circulate because nothing stops them.
- **C.** The MAC address table has nothing to do with broadcasts: they are flooded in any case.
- **D.** Correct: the frame has no TTL, and the switch does not remember the frames it has already seen.

Reread [30.2](#l30_2).

<a id="s-v-l30-02"></a>
### Solution V-L30-02

24606 − 30 = **24576**, which is 6 × 4096: an **allowed** value (it is also the one set by the `root primary` command in L31). Reread [30.4](#l30_4).

<a id="s-v-l30-03"></a>
### Solution V-L30-03

**Correct answer: D.**

- **A.** The MAC address is very low, but priority 32769 loses to 28673.
- **B.** Priority 61441 is the highest possible: the MAC address, almost all zeros, does not save it.
- **C.** Same priority as A and a higher MAC address: it loses twice.
- **D.** Correct: the priority is compared first, and 28673 is the lowest. The high MAC address does not matter.

Reread [30.4](#l30_4).

<a id="s-v-l30-04"></a>
### Solution V-L30-04

Short: 19 + 4 + 4 = **27**. Long: 200,000 + 20,000 + 20,000 = **240,000**. Reread [30.5](#l30_5).

<a id="s-v-l30-05"></a>
### Solution V-L30-05

**False.** The **root** has no root port: it is itself the destination, and all its active ports are designated. Every **other** switch has exactly one. Reread [30.5](#l30_5) and [30.6](#l30_6).

<a id="s-v-l30-06"></a>
### Solution V-L30-06

Root: the switch with MAC address `5c5a.c7d1.8a00`, that is, **SW1**, with priority 4096 (4106 − 10). SW3 reaches it at cost **19**, through its root port `Gi0/1`. The blocked port is **`Gi0/2`** (`Altn BLK`). This is the situation in the guided case CG-L30-01.

<a id="s-v-l30-07"></a>
### Solution V-L30-07

**1–c, 2–d, 3–b, 4–a.** Reread [30.7](#l30_7).

<a id="s-v-l30-08"></a>
### Solution V-L30-08

What counts is not the cost **of the port**, but the cost **to the root** that each switch **advertises** on the link. Besides, the two ends of a link always run at the same speed. If the advertised costs are equal, the lowest bridge ID wins, then the lowest port ID. Reread [30.6](#l30_6).

<a id="s-v-l30-09"></a>
### Solution V-L30-09

**Correct answer: C.**

- **A.** The switch does not drop frames for this reason: it always learns from the last frame it saw.
- **B.** A MAC address has only one entry per VLAN.
- **C.** Correct: the entry is updated. If it happens constantly, it is the *MAC flapping* of a loop.
- **D.** The table is not deleted as a whole.

Reread [12.2 in L12](L12_switch.md#l12_2).

<a id="s-v-l30-10"></a>
### Solution V-L30-10

**Correct answer: B.**

- **A.** It is the **non**-native VLANs that get a tag.
- **B.** Correct: the native VLAN is the one that travels without a tag.
- **C.** They are not dropped: they travel normally, without a tag.
- **D.** VLAN 1 is the native VLAN only if you do not change it.

Reread [28.4 in L28](L28_trunk.md#l28_4).

<a id="s-v-l30-11"></a>
### Solution V-L30-11

**Correct answer: A.**

- **A.** Correct.
- **B.** Switches do not look at the IP packet: that is exactly why a Layer 2 loop is so dangerous.
- **C.** The recipient reads it but does not decrease it.
- **D.** The sender sets it but does not decrease it.

Reread [21.2 in L21](L21_icmp_ping_traceroute.md#l21_2).

<a id="s-v-l30-12"></a>
### Solution V-L30-12

600 MB = 600 × 8 = 4,800 Mbit. At 100 Mbit/s: at least **48 seconds** (crossing two links in a row does not double the time, but it does not reduce it either). At 1 Gbit/s: **4.8 seconds**. Watch out: on the test bench, changing only the root is not enough to get down to 4.8 seconds, because the computers' ports also run at 100 Mbit/s, and the slowest link always sets the pace. A badly chosen root hurts when the computers' ports run at 1 Gbit/s, or when several transfers share the same 100 Mbit/s cables. Reread [6.6 in L06](L06_velocita_e_misure.md#l06_6).

---

<a id="l30_k"></a>
## 30.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L30-01 | Three kinds of damage caused by a loop between switches? | Broadcast storm, unstable MAC address table, duplicate frames |
| K-L30-02 | Why does the frame circulate forever? | The Ethernet frame has no TTL |
| K-L30-03 | What is the bridge ID made of with PVST+? | Priority (4 bits, multiples of 4096) + extended system ID (VLAN, 12 bits) + MAC address |
| K-L30-04 | Who becomes the root? | The lowest bridge ID: first the priority, then the MAC address |
| K-L30-05 | Short costs for 10 M, 100 M, 1 G, 10 G? | 100, 19, 4, 2 |
| K-L30-06 | Long costs for 100 M, 1 G, 10 G? | 200,000, 20,000, 2,000 |
| K-L30-07 | Tiebreakers for the root port? | Cost, the neighbor's BID, the priority of the neighbor's port, the number of the neighbor's port |
| K-L30-08 | How many designated ports per link? And the root's ports? | One; all designated |
| K-L30-09 | States of the original STP? | Blocking, listening, learning, forwarding (plus disabled) |
| K-L30-10 | STP timers, and the wait for a new port? | Hello 2 s, max age 20 s, forward delay 15 s; 30 s (up to 50 after a remote failure) |

---

<a id="l30_f"></a>
## Lesson sources

- IEEE Std 802.1D-1998 (STP, states, timers, short costs) and IEEE Std 802.1D-2004 (long costs, introduced by 802.1t); today bridges are described in IEEE Std 802.1Q-2022, clause 13.
- R. Perlman, *An Algorithm for Distributed Computation of a Spanning Tree in an Extended LAN*, ACM SIGCOMM 1985.
- Cisco, *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)* and *Layer 2 Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*, STP chapter: extended system ID, costs, default cost method (it changes with the version); *Troubleshoot STP Issues on Catalyst Switches* (document 28943): format of `show spanning-tree`.
- Cisco, *Troubleshoot Layer-2 Loops on Catalyst 9000* (document 221191): the line *Configured Pathcost method used* in `show spanning-tree summary`; cost 800 on 25 Gbit/s ports. <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9200-series-switches/221191-troubleshoot-layer-2-loops.html>.
- Cisco, `SW_MATM-4-MACFLAP_NOTIF` system messages.
- Cisco, official exam topics for 200-301 v2.0: objective 2.5.a.

The MAC addresses of the switches in the story are invented. The outputs are reconstructed in the format of the 2960 with IOS 15 and shortened; on IOS XE some lines change slightly. The default cost method depends on the platform and version: it is short on the 2960; on the Catalyst 9300, the IOS XE 17.6 guide says long, while the 17.12 guide contradicts itself: a note says short, and the table of default values lists the long costs. Always check with `show spanning-tree summary`.

---

[← Lesson 29 · Connecting the network edge](L29_bordo_rete.md) · [Contents](../README.md#contents) · [Lesson 31 · Rapid PVST+ in practice →](L31_rapid_pvst.md)
