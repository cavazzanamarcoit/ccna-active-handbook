<a id="l32"></a>
# Lesson 32 · EtherChannel and LACP

*Part IV · Hands on the devices*

| | |
| --- | --- |
| **Time** | About an hour and three quarters, including the lab. The natural place for a break is after section 32.4. |
| **You need** | A notebook. For section 32.8, Packet Tracer and the file `L31_rapid.pkt`. |
| **Before this lesson** | [L28 802.1Q trunks](L28_trunk.md) (trunks, native VLAN, allowed VLANs) and [L31 Rapid PVST+ in practice](L31_rapid_pvst.md) (port roles, alternate ports). Also review the tiebreakers in [L30](L30_stp.md#l30_5). |
| **CCNA v2.0 exam** | 2.1.c: Layer 2 and Layer 3 port-channel/EtherChannel with LACP. 2.2: port channels and LACP, including toward hosts (for example, a server). |

**By the end of this lesson, you will be able to:**

1. explain why two cables between the same switches do not double the bandwidth unless they become an **EtherChannel**;
2. choose between **LACP** (*active*, *passive*), **PAgP**, and **`on`** mode, and predict which combinations form the channel;
3. list the **compatibility requirements** for the ports of a channel;
4. configure a Layer 2 (trunk) and a Layer 3 **port-channel**, and verify it by reading `show etherchannel summary`;
5. explain per-flow **load balancing** and why a single conversation never exceeds the speed of one cable.

---

<a id="l32_1"></a>
## 32.1 Today's problem: the link between the switches is full

Marta wants a copy of everything outside the office: every evening, in addition to the cloud backup (L06), the shop server and the cameras' video recorder (the NVR from L29) will copy their data to a network drive in the storeroom. The drive will be far from the office but in the **same VLAN** as the shop server, VLAN 10: a VLAN does not depend on the location (L27). That makes two heavy flows, and in the new network both will cross the link between `SW1-OFFICE` and `SW2-STOREROOM`.

The technician wants to know in advance whether the link can cope. On the test bench, they connect a server to SW1 and a network drive to SW2, and start a long copy. You look at the port on SW1:

```
SW1-OFFICE# show interfaces gigabitEthernet0/1
GigabitEthernet0/1 is up, line protocol is up (connected)
  …
  MTU 1500 bytes, BW 1000000 Kbit/sec, DLY 10 usec,
     reliability 255/255, txload 241/255, rxload 3/255
  …
```

`txload 241/255` means that **outgoing** traffic is using about 95% of the capacity (241 ÷ 255). One copy alone nearly fills the link: with two at once, plus the users at work, it would not be enough.

“Easy,” says the technician. “We set the `Gi0/2` ports aside for exactly this, on both switches. Let's add the second cable.” You take the two ports out of the parking VLAN (L29), configure them as trunks identical to the first one, enable them, connect the cable, and start **two** copies at once, from two different machines. No luck: `Gi0/1` is full, and almost nothing is passing through `Gi0/2`.

(In the story, the ports to the servers also run at 1 Gbit/s; on the 2960 in Packet Tracer the `Fa` ports stop at 100 Mbit/s, and you would not see numbers this high.)

<a id="l32_p"></a>
### Take a guess

<a id="p-l32-01"></a>
**Take a guess · P-L32-01** · *prediction*

Why did the second cable change nothing?

- **A.** The second cable is faulty.
- **B.** Rapid PVST+ has put one of SW2's two ports in *discarding*: two parallel cables are a loop.
- **C.** The traffic is already split between the two cables, but the server cannot go any faster.
- **D.** The switch only ever uses the first port that was configured.

<a id="p-l32-02"></a>
**Take a guess · P-L32-02** · *prediction*

In a moment the two cables will become a single 2 Gbit/s channel. What is the maximum speed for a single copy of a large file, from one PC to one server?

- **A.** 2 Gbit/s: the channel adds them together.
- **B.** 1 Gbit/s: a conversation uses only one cable.
- **C.** 500 Mbit/s: half on each cable.
- **D.** It depends on the STP root.

You will find the answers in sections 32.2 and 32.6.

<a id="l32_r"></a>
### What you need to know already

<a id="r-l32-01"></a>
**Quick check · R-L32-01**

Which two trunk settings must match at both ends for the VLANs to arrive correctly?

<details>
<summary>Feedback</summary>

The **native VLAN** and the list of **allowed VLANs** (in addition, of course, to trunk mode on both sides). Reread [28.5 in L28](L28_trunk.md#l28_5).

</details>

<a id="r-l32-02"></a>
**Quick check · R-L32-02**

Two cables of the same speed connect SW2 to the root, SW1. Same cost, same neighbor. What decides which SW2 port becomes the root port?

<details>
<summary>Feedback</summary>

The port ID **of the neighbor's port** that sends the BPDU: the lowest priority first, then the lowest port number. Reread [30.5 in L30](L30_stp.md#l30_5).

</details>

<a id="r-l32-03"></a>
**Quick check · R-L32-03**

In Rapid PVST+, what does an `Altn BLK` port do?

<details>
<summary>Feedback</summary>

It is a backup path to the root: it receives BPDUs but **does not forward** user frames until it has to replace the root port. Reread [31.2 in L31](L31_rapid_pvst.md#l31_2).

</details>

---

<a id="l32_2"></a>
## 32.2 Several cables, one channel

Look at what SW2 says after you add the second cable:

```
SW2-STOREROOM# show spanning-tree vlan 10 | begin Interface
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Fa0/23              Desg FWD 19        128.23   P2p
Gi0/1               Root FWD 4         128.25   P2p
Gi0/2               Altn BLK 4         128.26   P2p
```

This is the answer to **P-L32-01**: it is **B**. Two parallel cables between the same switches are a **loop**, the smallest one possible, and Rapid PVST+ does its job: it keeps `Gi0/1` as the root port (it receives BPDUs from SW1's `Gi0/1`, port ID `128.25`, which beats `128.26`) and holds `Gi0/2` in reserve. The cable is not faulty (**A**): the port is up and receives BPDUs. The traffic is not split (**C**): a `BLK` port forwards nothing. And there is no fixed rule about the “first port” (**D**): this is the tiebreaker from L30, which could choose differently with other connections.

We need a way to tell the switches: “these two cables are **a single link**”. That is what **EtherChannel** does: it groups several physical ports of the same type into one **logical interface** called a **port-channel** (in IOS, `interface Port-channel1`, shortened to `Po1`). The IEEE standard is called *link aggregation*; it started as 802.3ad and is now IEEE 802.1AX.

What changes:

- **STP sees only one port**, `Po1`: no loop, no blocked port. All the cables in the channel carry traffic.
- **The bandwidth adds up**: two 1 Gbit/s cables make a 2 Gbit/s channel, shared among all the conversations.
- **If a cable breaks**, the channel stays up: the traffic moves to the remaining cables automatically, usually in a fraction of a second, and STP does not have to unblock a backup port. But be careful: with less bandwidth, on many switches the STP **cost** of `Po1` goes up. In our network the port roles do not change; where there is another path with a similar cost, STP might switch to that one.
- **You configure it once**: you apply the trunk settings to the `Po1` interface, and they apply to all the members.

A channel can have up to **8 active ports**. All the members connect the same two devices (with one exception for “stacked” switches, which we do not cover here).

<a id="f-l32-01"></a>
**Figure 32.1**

![Two switches connected by two cables. Without EtherChannel, spanning tree blocks one of the two cables. With EtherChannel, the two cables form a single logical interface, Port-channel1, at 2 gigabits per second: spanning tree sees only one link, and the conversations are distributed over the two cables. If one cable breaks, its traffic moves to the other without stopping the channel.](../figure/L32/F-L32-01.svg)

Two cables between SW1 and SW2. If they are separate, STP blocks one of them; if you join them in an EtherChannel, they become a single logical link, and both carry traffic.

<a id="q-l32-01"></a>
**Stop and try · Q-L32-01** · *multiple choice (more than one correct answer)*

Which statements about an EtherChannel made of two 1 Gbit/s cables are true? Select all the correct answers.

- **A.** STP treats it as a single port.
- **B.** If one cable breaks, the channel keeps working with the other.
- **C.** STP blocks one of the two members, to be safe.
- **D.** The total capacity, adding up all the conversations, reaches 2 Gbit/s.
- **E.** The two cables can go to any two different switches.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D.**

- **A.** Correct.
- **B.** Correct.
- **C.** STP sees only `Po1`: there are no members for it to block.
- **D.** Correct, as the sum of several conversations (32.6).
- **E.** The members connect the same two devices.

</details>

---

<a id="l32_3"></a>
## 32.3 How the two sides agree: LACP, PAgP, and `on`

The two switches must agree on which ports form the channel. If one groups the cables and the other does not, you are back to a loop. That is why you normally use a **negotiation protocol**, which checks that the same channel really exists on the other side.

- **LACP** (*Link Aggregation Control Protocol*): the IEEE **standard**. It works between devices from different vendors and with servers. It is the one to use, and the one the exam asks about.
- **PAgP** (*Port Aggregation Protocol*): Cisco's old **proprietary** protocol. You still find it on older devices.
- **`on`**: **no** negotiation. The port simply joins the channel, without asking the other side anything.

<a id="t-l32-01"></a>
**Table 32.1 · T-L32-01** · the `channel-group` modes

| Mode | Protocol | What it does |
| --- | --- | --- |
| `active` | LACP | **proposes** the channel: it sends LACP messages |
| `passive` | LACP | **responds** if the other side proposes, but never proposes |
| `desirable` | PAgP | proposes the channel |
| `auto` | PAgP | responds if the other side proposes |
| `on` | none | forms the channel without negotiating |

<a id="t-l32-02"></a>
**Table 32.2 · T-L32-02** · which combinations form the channel

| Side A | Side B | Channel? |
| --- | --- | --- |
| `active` | `active` | **yes** |
| `active` | `passive` | **yes** |
| `passive` | `passive` | **no**: nobody proposes |
| `desirable` | `desirable` or `auto` | **yes** |
| `auto` | `auto` | **no** |
| `on` | `on` | **yes**, with no checks |
| `on` | `active` or `desirable` | **no**: the `on` side does not speak any protocol |
| LACP (any mode) | PAgP (any mode) | **no**: different languages |

The rule to remember: **at least one of the two must propose**, and both must speak the **same** protocol. The `on` mode only works with `on`.

> **Common mistake · “`on` is simpler.”** It is, as long as everything is right. But if there is no channel on the other side, or a cable ends up in the wrong port, the `on` side still forwards as if the channel existed, and you can get loops or traffic that disappears. With LACP, a port that does not find the right partner **does not join** the channel. Many Cisco switches have a protection against this mistake (*EtherChannel misconfig guard*, which can put the ports in err-disabled), but the right choice is to use LACP.

<a id="q-l32-02"></a>
**Stop and try · Q-L32-02** · *single choice*

The channel ports on SW1 are in `passive`. What must you configure on SW2 for the channel to form with LACP?

- **A.** `active`
- **B.** `passive`
- **C.** `on`
- **D.** `desirable`

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: `active` proposes, `passive` responds.
- **B.** Two `passive` sides each wait for the other to propose: the channel never forms.
- **C.** `on` does not speak LACP: SW1 would never receive a proposal.
- **D.** `desirable` is PAgP: a different protocol.

</details>

> **Under the hood · Who talks, and how often.** LACP messages (*LACPDUs*) travel in multicast frames to `0180.c200.0002`, usually every 30 seconds (or every second, in fast mode). Among other things, they contain the identity of the device (system priority and MAC address) and a “key” that says which ports can be grouped together. If a channel has more than 8 compatible ports, LACP keeps 8 active and the others ready to take over (*hot-standby*). The channel number (`channel-group 1`) has only **local** meaning: it does not have to match the number on the other switch, although using the same one keeps things tidy.

---

<a id="l32_4"></a>
## 32.4 The requirements: twin ports

The ports of a channel must be **identical** in the settings that matter. If one is different, the switch keeps it **out** of the channel (it suspends the port) and records this in the log.

<a id="t-l32-03"></a>
**Table 32.3 · T-L32-03** · what must match among the ports of a channel

| Setting | Example of a mistake |
| --- | --- |
| speed and duplex | one port forced to 100 Mbit/s, the other at 1 Gbit/s |
| port mode (access or trunk) | one in `access`, the other in `trunk` |
| for access ports: the VLAN | one in VLAN 10, the other in VLAN 20 |
| for trunks: native VLAN and allowed VLANs | native 999 on one, 1 on the other |
| layer: all Layer 2 or all Layer 3 | one with `no switchport`, the other without |

And, of course, the same protocol and compatible modes at the two ends (T-L32-02). Here is an example of the message for a port with the wrong native VLAN (the second port mentioned is one of those already in the channel; in some versions the channel, `Po1`, may appear in its place):

```
%EC-5-CANNOT_BUNDLE2: Gi0/2 is not compatible with Gi0/1 and will be suspended (native vlan …)
```

Practical advice: **first** make the ports identical, **then** put them in the channel. And once the channel has formed, change the settings on the `Port-channel` interface, not on the individual members: IOS copies them to all of them.

<a id="q-l32-03"></a>
**Stop and try · Q-L32-03** · *find the mistake*

A colleague is preparing a channel on SW2 and complains that `Gi0/2` will not join. Find the reason.

```
interface GigabitEthernet0/1
 switchport trunk native vlan 999
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet0/2
 switchport mode trunk
 channel-group 1 mode active
```

<details>
<summary>Feedback</summary>

`Gi0/2` is missing `switchport trunk native vlan 999`: its native VLAN is 1, while that of `Gi0/1` is 999. The ports are not twins, so `Gi0/2` is **suspended** (letter `s` in `show etherchannel summary`, 32.5). To fix it, add the missing line to `Gi0/2`.

</details>

> **Break.** Stop here if you need to. When you come back, answer these: which two LACP modes exist, and which combination does not work? Why is the `on` mode risky?

---

<a id="l32_5"></a>
## 32.5 Port-channel1 on the test bench

This is the design agreed with the technician: `Gi0/1` and `Gi0/2` on SW1 and SW2 form **`Port-channel1`**, a trunk, using **LACP** in `active` mode at both ends. On each switch:

```
SW1-OFFICE(config)# interface range gigabitEthernet0/1 - 2
SW1-OFFICE(config-if-range)# switchport mode trunk
SW1-OFFICE(config-if-range)# switchport trunk native vlan 999
SW1-OFFICE(config-if-range)# switchport trunk allowed vlan 10,20,30,40,50,60,99,999
SW1-OFFICE(config-if-range)# switchport nonegotiate
SW1-OFFICE(config-if-range)# channel-group 1 mode active
Creating a port-channel interface Port-channel 1

SW1-OFFICE(config-if-range)# end
```

On SW2, use the same commands, with the prompt `SW2-STOREROOM`. The trunk settings are the ones from L28 and L29, repeated on both ports **before** `channel-group`, so the ports are guaranteed to be twins. Using `passive` on one side would also have worked; `active` on both is the most common choice, because the channel forms whichever of the two LACP modes the other side uses.

A few seconds later, messages report that the `Port-channel1` interface has come up:

```
%LINK-3-UPDOWN: Interface Port-channel1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up
```

**The main check** is `show etherchannel summary`:

```
SW1-OFFICE# show etherchannel summary
Flags:  D - down        P - bundled in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator

        M - not in use, minimum links not met
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port

Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(P)
```

The letters in parentheses are the important part. The most common ones are:

<a id="t-l32-04"></a>
**Table 32.4 · T-L32-04** · the letters in `show etherchannel summary`

| Letter | Meaning | Where you find it |
| --- | --- | --- |
| **S** | *Layer2*: a Layer 2 channel | next to the port-channel |
| **R** | *Layer3*: a Layer 3 channel | next to the port-channel |
| **U** | *in use*: the channel is active | next to the port-channel |
| **D** | *down* | port-channel or port |
| **P** | *bundled in port-channel*: the port is in the channel and carrying traffic | next to the port |
| **I** | *stand-alone*: the port works on its own, outside the channel (for example, on some switches, when nobody on the other side speaks LACP) | next to the port |
| **s** | *suspended*: usually because the port is not a twin of the others; on some switches, also because nobody on the other side speaks LACP | next to the port |
| **H** | *Hot-standby*: a standby LACP port, beyond the 8 active ones | next to the port |
| **w** | *waiting to be aggregated*: waiting to join | next to the port |

So `Po1(SU)` is an active Layer 2 channel, and `Gi0/1(P)` `Gi0/2(P)` tell you that both ports are in it. You can recognize a channel that is not working at a glance: `Po1(SD)`, with the ports in `(I)`, `(s)`, or `(D)`. Recent IOS XE versions add a few letters to the list; the ones in the table stay the same. Pay attention to uppercase and lowercase: **S** and **s** are two different things.

**Other useful checks:**

- `show interfaces port-channel 1`: near the top, `BW 2000000 Kbit/sec` (2 Gbit/s) and, further down, `Members in this channel: Gi0/1 Gi0/2`.
- `show interfaces trunk`: the trunk is now `Po1`, no longer the two `Gi` ports.
- `show lacp neighbor`: the neighbor's ports that LACP has reached an agreement with.
- `show spanning-tree vlan 10`: instead of `Gi0/1` and `Gi0/2` there is a single line, `Po1`, which is SW2's root port. With short path costs, its **cost** is **3** (the value IOS assigns to a 2 Gbit/s channel); with long path costs it would be 10,000 (20 Tbit/s ÷ 2 Gbit/s). Nothing changes for SW3: the direct path (19) still beats the one through SW2 (19 + 3 = 22), and SW3's `Gi0/2` stays alternate.

**Now for root guard on SW2.** In [31.7](L31_rapid_pvst.md#l31_7) you had put it off: with only one cable between SW1 and SW2, a break in that cable would have isolated the storeroom. Now, if one cable breaks, `Po1` stays up, SW2 keeps its root port, and root guard is not triggered. The technician lets you finish the job, on the two ports to SW3:

```
SW1-OFFICE(config)# interface fastEthernet0/23
SW1-OFFICE(config-if)# spanning-tree guard root
```

```
SW2-STOREROOM(config)# interface fastEthernet0/23
SW2-STOREROOM(config-if)# spanning-tree guard root
```

The risk is now small, but not zero: if **both** cables break, or someone gets the channel configuration wrong and `Po1` goes down, the storeroom is isolated even though the cable to SW3 is fine. It is a good idea to run the two cables along different routes, and to remember root guard when you troubleshoot that fault.

<a id="es-l32-01"></a>
**Worked example · ES-L32-01** · reading a channel with a problem

Another test, with a deliberate mistake:

```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(s)
```

1. `Po1(SU)`: the channel is Layer 2 and **active**, so at least one port is carrying traffic.
2. `Gi0/1(P)`: in the channel.
3. `Gi0/2(s)`: **suspended**. The typical cause is a port that is not a twin (T-L32-03). Look in the log (`%EC-5-CANNOT_BUNDLE2`) and compare the two configurations.
4. Consequence: the channel works, but at **1 Gbit/s**. Nobody notices until the load goes up.

**The reasoning in brief:** first the letters of the port-channel (layer and state), then the letter of each port.

---

<a id="l32_6"></a>
## 32.6 Load balancing: per flow, not per frame

How does the switch decide which cable to send a frame on? It does not alternate them one by one: the frames of a single conversation would arrive out of order. Instead, it calculates a small number (a *hash*) from some of the frame's fields, for example the addresses, and uses that number to choose the cable. Frames with the same fields give the same number, so they **always go on the same cable**: the order is preserved.

This is the answer to **P-L32-02**: it is **B**. A single copy of a file is a single conversation, with the same addresses in every frame: it travels on **only one cable**, at 1 Gbit/s at most. The channel's 2 Gbit/s (**A**) is the total for all the conversations, not the speed of each one. The copy is not split in half between the cables (**C**). And STP (**D**) sees the channel as a single port: it does not decide how the traffic is shared out.

You choose the method in global configuration mode, and it is the same for all the channels on the switch:

```
SW1-OFFICE(config)# port-channel load-balance src-dst-ip
```

```
SW1-OFFICE# show etherchannel load-balance
EtherChannel Load-Balancing Configuration:
        src-dst-ip

EtherChannel Load-Balancing Addresses Used Per-Protocol:
Non-IP: Source XOR Destination MAC address
  IPv4: Source XOR Destination IP address
  IPv6: Source XOR Destination IP address
```

<a id="t-l32-05"></a>
**Table 32.5 · T-L32-05** · common load-balancing methods

| Method | Uses | Spreads traffic well when… |
| --- | --- | --- |
| `src-mac` | source MAC | there are many different senders |
| `dst-mac` | destination MAC | there are many different destinations |
| `src-dst-mac` | both MACs | in general, using only Layer 2 addresses |
| `src-ip` / `dst-ip` | source / destination IP | as above, but with IP addresses |
| `src-dst-ip` | both IPs | in general: it is the most balanced choice |

The default depends on the platform: on the 2960 it is `src-mac`; on other Catalyst switches it is different (on the 6500, for example, `src-dst-ip`). Some models can also use TCP and UDP ports. Always check it with `show etherchannel load-balance`.

Why does it matter? Think of the garage's evening copies. The shop server sends to **one** drive: with any method in the table, that is one cable only. The NVR sends to the same drive: with `dst-mac` or `dst-ip` the destination is identical, and the two copies would end up on the **same** cable; with `src-dst-ip` there are two pairs, and they **can** end up on different cables (this is not guaranteed: with only two flows the hash may give the same result). The channel works best when there are **many** flows: copies, phones, and PCs, all at the same time.

> **In the real world · Two, four, eight.** Many Cisco switches distribute the hash over 8 “buckets” assigned to the members of the channel. With 2, 4, or 8 cables the buckets are divided equally; with 3, two cables get 3 buckets each and the third gets 2, so the load is less balanced. That is why channels usually have 2, 4, or 8 ports.

<a id="q-l32-04"></a>
**Stop and try · Q-L32-04** · *single choice*

A channel has 2 cables and uses the `src-dst-ip` method. Ten cameras with different addresses send video to the same recorder. What do you expect?

- **A.** All the traffic on one cable, because there is only one destination.
- **B.** The traffic spread over the two cables, not necessarily in equal parts.
- **C.** Every frame from every camera alternating between the two cables.
- **D.** The channel stopping, because there are too few destinations.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** With `src-dst-ip` it is the source-destination **pair** that counts: ten different sources give ten pairs.
- **B.** Correct: each camera ends up on one cable, and the ten are shared between the two, not necessarily five and five.
- **C.** The frames of a conversation always stay on the same cable.
- **D.** The number of destinations does not stop anything.

</details>

---

<a id="l32_7"></a>
## 32.7 Layer 3 EtherChannel

So far the channel has been a **trunk**: a Layer 2 link. But some devices also work at Layer 3: routers and **multilayer switches** (switches that can also route, which you will see in L36). Between two of these, the channel can be a **Layer 3** link: the port-channel is not a trunk but an interface with an **IP address**, like a router port.

The key difference in the commands is **`no switchport`**, which turns the ports of a multilayer switch into Layer 3 ports. You enter it on the ports **before** `channel-group`.

<a id="cg-l32-01"></a>
**Guided case · CG-L32-01** · the channel between the two core switches of the logistics center

*Fictional case.* A logistics center has two multilayer switches, `CORE-A` and `CORE-B`, connected through ports `Gi1/0/1` and `Gi1/0/2`. The company wants a Layer 3 channel with LACP, on network `10.20.0.0/30`, with `.1` on `CORE-A`. Complete the configuration of `CORE-A`.

```
CORE-A(config)# interface range gigabitEthernet1/0/1 - 2
CORE-A(config-if-range)# ____________
CORE-A(config-if-range)# channel-group 2 mode ______
CORE-A(config-if-range)# exit
CORE-A(config)# interface port-channel 2
CORE-A(config-if)# ip address ____________ ____________
```

Then: what do you expect to see in `show etherchannel summary` next to `Po2` and the two ports?

<details>
<summary>Feedback</summary>

```
CORE-A(config)# interface range gigabitEthernet1/0/1 - 2
CORE-A(config-if-range)# no switchport
CORE-A(config-if-range)# channel-group 2 mode active
CORE-A(config-if-range)# exit
CORE-A(config)# interface port-channel 2
CORE-A(config-if)# ip address 10.20.0.1 255.255.255.252
```

`no switchport` makes the ports Layer 3; a port-channel created from Layer 3 ports is also Layer 3, and the address goes **on the port-channel**, not on the members. Do the same on `CORE-B`, with `10.20.0.2`. In `show etherchannel summary`: **`Po2(RU)`**, that is, Layer 3 (**R**) and in use (**U**), with `Gi1/0/1(P)` and `Gi1/0/2(P)`. A `ping 10.20.0.2` from `CORE-A` confirms that the link works.

</details>

> **In the real world · The channel to a server.** Objective 2.2 mentions port channels and LACP toward **hosts** too. A server or a virtualization host with two network cards can group them (the operating system often calls this *bonding* or *teaming*) and speak LACP with the switch. On the switch side, the configuration is the one from 32.5: the ports in a `channel-group` in `active` mode, and the port-channel as access or trunk depending on the server's VLANs (L29). If the server does not use LACP, do not use `on` just to make it work without checking the server's configuration first: ask whoever manages it how the cards are grouped.

---

<a id="l32_8"></a>
## 32.8 EtherChannel in the lab

<a id="a-l32-01"></a>
**Activity · A-L32-01** · Port-channel1 between SW1 and SW2

Open `L31_rapid.pkt`.

1. **The second cable.** The `Gi0/2` ports have been parked since L29. On SW1 and SW2, configure them as trunks identical to `Gi0/1` (native 999, same allowed VLANs, `nonegotiate`), update the `description`, and enter `no shutdown`. Connect `Gi0/2` to `Gi0/2` with a copper crossover cable. After a few seconds, on SW2: `show spanning-tree vlan 10`. Which port is `Altn BLK`?
2. **The channel.** On both SW1 and SW2, enter the configuration from 32.5: `interface range gigabitEthernet0/1 - 2`, the trunk settings, and `channel-group 1 mode active`.
3. **Check.** On both: `show etherchannel summary`, `show interfaces trunk`, `show spanning-tree vlan 10`.
4. **One cable fewer.** Delete the `Gi0/2`–`Gi0/2` cable (or turn the port off with `shutdown` on SW1) and repeat `show etherchannel summary`. Meanwhile, run a continuous ping between a PC on SW1 and one on SW2 (for example, between `PC-OFF2` and a PC you add to VLAN 10 on SW2, with `ping -t` from the PC's Command Prompt; if your version does not accept it, repeat the ping several times): are any replies lost?
5. **Restore** the cable.
6. **Root guard.** On SW1 and SW2, enter `spanning-tree guard root` on `Fa0/23`, as in 32.5. Check that no port is in `BKN`.
7. **Save** as `L32_etherchannel.pkt`.

<details>
<summary>What to expect</summary>

1. SW2's `Gi0/2` in `Altn BLK`: this is the tiebreaker on the neighbor's port ID, as in 32.2.
2. On each switch, `Creating a port-channel interface Port-channel 1` and then the `UPDOWN` lines for `Port-channel1`.
3. `Po1(SU)` with `Gi0/1(P)` and `Gi0/2(P)`; `show interfaces trunk` lists `Po1`; in `show spanning-tree vlan 10` there is a single `Po1` line (root port on SW2, designated on SW1). The cost of `Po1` is 3, as in 32.5; the type may appear as `Shr` instead of `P2p`.
4. `Gi0/2(D)` and `Po1(SU)`, still up: the channel stays alive with one member. The ping continues, with one lost reply at most.
5. With the cable back in place, after a few seconds `Gi0/2` returns to `(P)`.
6. Nothing changes: both `Fa0/23` ports stay `Desg FWD`, because no better BPDU arrives from SW3. Root guard stays invisible as long as it has nothing to stop.

</details>

<a id="a-l32-02"></a>
**Activity · A-L32-02** · variant without instructions: three faults to recognize

On a copy of the file (`L32_guasti.pkt`), create these three faults, **one at a time**. For each, note the `show etherchannel summary` line on SW1 and on SW2, and any messages. Then put everything back as it was.

1. On SW2, put the channel ports in `passive`, and do the same on SW1.
2. On SW2, remove `switchport trunk native vlan 999` from `Gi0/2` only.
3. On SW1, put the channel in `on` mode; on SW2, leave it `active`.

<details>
<summary>What to expect</summary>

1. Two `passive` sides: nobody proposes. The port-channel is down, `Po1(SD)`, and the ports are outside the channel: `(I)` or `(s)`, depending on the model and version. If they are `(I)`, they work on their own: STP sees two parallel cables again and blocks one. If they are `(s)`, they are suspended and nothing gets through.
2. SW2's `Gi0/2` is suspended, `(s)`, with an `EC-5-CANNOT_BUNDLE2` message or similar. On SW1, `Gi0/2` may also be outside the channel. The channel stays up with `Gi0/1`.
3. On SW1 the `on` channel looks up (`Po1(SU)`, ports `(P)`), while on SW2 the LACP ports find no partner and stay outside the channel, `(I)` or `(s)`: this is the dangerous mismatch from the Common mistake box in 32.3. Depending on the version, SW1 may also put the ports in err-disabled for *channel-misconfig*: then nothing gets through between SW1 and SW2, root guard blocks SW2's `Fa0/23`, and the storeroom is isolated. Packet Tracer does not always reproduce all these details: what matters is recognizing the right letter.

</details>

<a id="ct-l32-01"></a>
**Your turn · CT-L32-01** · the Friday phone call

*Fictional case.* A technician sends you this output from a switch at a print shop and says: “I connected four cables to the other switch, but the backup is no faster than before.”

```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Gi1/0/1(P)  Gi1/0/2(P)  Gi1/0/3(s)  Gi1/0/4(I)
```

```
SW-PRINT# show etherchannel load-balance
EtherChannel Load-Balancing Configuration:
        src-mac
```

The backup goes from a single server to a single NAS (a network drive). List **all** the problems you see, in order of importance, and say what you would do about each one.

<details>
<summary>Solution</summary>

1. **The backup is a single flow** (one server, one NAS): with any method in T-L32-05, it goes on **only one cable**. Four cables do not speed it up. Say this first, because it is the real answer to the question.
2. **`Gi1/0/3(s)`**: suspended, not a twin of the others. Compare the configurations (speed, duplex, mode, VLAN, native, allowed) and correct the difference.
3. **`Gi1/0/4(I)`**: works on its own, outside the channel: on the other side there is probably no LACP on that port, or the cable goes to a port that is not configured. Check the other switch (`show etherchannel summary` there too) and the cabling.
4. **`src-mac`**: for the mixed traffic of the whole print shop, `src-dst-ip` would spread the load better; for the backup, though, it changes nothing.

A good answer separates what the channel **can** do (add up many flows) from what it cannot do (speed up a single flow).

</details>

---

<a id="l32_9"></a>
## 32.9 Explain it in your own words

<a id="e-l32-01"></a>
**Explain it in your own words · E-L32-01** · *open answer*

Marta asks: “Why was the second cable useless on its own? And will the backup go twice as fast now?” Answer in 5–7 lines, using the words loop, channel, and conversation.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that two cables between the same switches are a **loop**, and that STP was keeping one in reserve;
- explains that the **channel** makes the two cables look like one, and that both now carry traffic;
- makes it clear that a single **conversation**, such as the backup, uses only one cable: the gain is for the traffic as a whole, not for the backup alone.

**Example:** “Two cables between the same two switches form a loop, and to stop messages from going around forever, the switches were keeping one idle, in reserve. Now we have joined them into a single ‘channel’: to the switches it is one wider link, and both cables carry traffic. The backup, though, is a single conversation and travels on one cable: it will not go twice as fast. It will run at the same speed as before, but the other cable will have room for everyone else's work. And if one cable breaks, the channel carries on with the other.”

</details>

---

<a id="l32_r2"></a>
## Summary

- Two parallel cables between switches are a loop: **STP blocks one of them**. **EtherChannel** joins them into a logical interface, the **port-channel** (`Po1`): STP sees only one port, the bandwidth adds up, and a broken cable does not stop the channel. Up to 8 active ports.
- **LACP** (IEEE 802.1AX, formerly 802.3ad): `active` proposes, `passive` responds; `passive`–`passive` does not work. **PAgP** (Cisco): `desirable`/`auto`. **`on`**: no negotiation, works only with `on`, risky.
- **Twin ports:** same speed, same duplex, same mode, same access VLAN or same native and allowed VLANs, all L2 or all L3. A port that differs is **suspended**.
- L2 configuration: `interface range …`, trunk settings, `channel-group 1 mode active`. L3: `no switchport` on the members, then `channel-group`, then the IP address on `interface port-channel N`.
- At the garage, now that the SW1–SW2 link is doubled, **root guard**, which L31 had put off, goes into service on `Fa0/23` of SW1 and SW2.
- `show etherchannel summary`: **S** L2, **R** L3, **U** in use, **D** down; ports **P** in the channel, **I** stand-alone, **s** suspended, **H** hot-standby, **w** waiting. A healthy channel: `Po1(SU)` with `(P)` ports.
- **Per-flow load balancing** (`port-channel load-balance`, `show etherchannel load-balance`): one conversation uses only one cable; the channel adds up many conversations.

---

<a id="l32_v"></a>
## 32.10 Lesson quiz

Twelve questions; the last four review L30, L31, L28, and L06. Note how sure you are, then check your answers in section 32.11.

<a id="v-l32-01"></a>
### V-L32-01 · single choice

Which combination of modes does **not** form an EtherChannel?

- **A.** `active` – `passive`
- **B.** `desirable` – `auto`
- **C.** `on` – `on`
- **D.** `passive` – `passive`

<a id="v-l32-02"></a>
### V-L32-02 · read an output

```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
3      Po3(RU)         LACP      Gi1/0/5(P)  Gi1/0/6(P)
```

Is the channel Layer 2 or Layer 3? Is it working? How many ports are carrying traffic?

<a id="v-l32-03"></a>
### V-L32-03 · multiple choice (more than one correct answer)

Which settings must match among the ports of a Layer 2 trunk EtherChannel? Select all the correct answers.

- **A.** Native VLAN
- **B.** Interface description (`description`)
- **C.** Speed and duplex
- **D.** Allowed VLANs
- **E.** The port number

<a id="v-l32-04"></a>
### V-L32-04 · put in order

Put in order the steps for creating a Layer 3 EtherChannel on a multilayer switch.

- **A.** `ip address` on the `port-channel` interface
- **B.** `interface range` on the physical ports
- **C.** `channel-group 2 mode active`
- **D.** `no switchport`

<a id="v-l32-05"></a>
### V-L32-05 · true or false, with reasons

“With an EtherChannel of 4 cables at 1 Gbit/s, a file copy between two PCs can reach 4 Gbit/s.”

<a id="v-l32-06"></a>
### V-L32-06 · single choice

What does `Gi0/2(I)` mean in `show etherchannel summary`?

- **A.** The port is a Layer 3 port.
- **B.** The port is suspended because its configuration is different.
- **C.** The port is in the channel and carrying traffic.
- **D.** The port works on its own, outside the channel.

<a id="v-l32-07"></a>
### V-L32-07 · find the mistake

On SW1 the channel is configured with `channel-group 1 mode on`, on SW2 with `channel-group 1 mode active`. Your colleague says: “On SW1 I see `Po1(SU)`, so everything is fine.” What is wrong?

<a id="v-l32-08"></a>
### V-L32-08 · open answer

Why doesn't the switch send frames over the channel's cables in turn, one per cable?

<a id="v-l32-09"></a>
### V-L32-09 · review L30 · scenario

SW2 has two 1 Gbit/s cables to the root, SW1, without EtherChannel: its `Gi0/1` goes to SW1's `Gi0/1`, its `Gi0/2` to SW1's `Gi0/2`. Which SW2 port becomes the root port, and why?

<a id="v-l32-10"></a>
### V-L32-10 · review L31 · single choice

After you set up Port-channel1, which SW3 port is `Altn BLK` in VLAN 10, with SW1 as the root?

- **A.** `Gi0/1`
- **B.** `Gi0/2`
- **C.** Neither: the EtherChannel has removed the loop in the triangle.
- **D.** Both.

<a id="v-l32-11"></a>
### V-L32-11 · review L28 · single choice

After the channel has formed, you need to add a new VLAN 70 to the allowed VLANs of the trunk between SW1 and SW2. Where do you enter `switchport trunk allowed vlan add 70`?

- **A.** On `Gi0/1` only.
- **B.** In global configuration mode.
- **C.** On the `Port-channel1` interface.
- **D.** On `Gi0/2` only.

<a id="v-l32-12"></a>
### V-L32-12 · review L06 · calculation

Port-channel1 has a total capacity of 2 Gbit/s. If it were completely full, how many megabytes per second would that be at most? And for a single flow?

---

<a id="l32_s"></a>
## 32.11 Explained solutions

<a id="s-v-l32-01"></a>
### Solution V-L32-01

**Correct answer: D.**

- **A.** It works: `active` proposes, `passive` responds.
- **B.** It works: it is the PAgP equivalent.
- **C.** It works, without negotiation.
- **D.** Correct: two `passive` sides both wait for a proposal that never arrives.

<a id="s-v-l32-02"></a>
### Solution V-L32-02

**R**: Layer **3**. **U**: in use, it is working. Two `(P)` ports: **two** ports are carrying traffic in the channel. Reread [32.5](#l32_5).

<a id="s-v-l32-03"></a>
### Solution V-L32-03

**Correct answers: A, C, D.**

- **A.** Correct.
- **B.** The description is only a label for people: it can be different.
- **C.** Correct.
- **D.** Correct.
- **E.** Port numbers are always different: they have nothing to do with it.

<a id="s-v-l32-04"></a>
### Solution V-L32-04

**Correct order: B, D, C, A.** The ports become Layer 3 **before** they join the channel; the address goes on the port-channel.

<a id="s-v-l32-05"></a>
### Solution V-L32-05

**False.** A file copy between two PCs is **one** conversation: all its frames go on the same cable, so the maximum is **1 Gbit/s**. The 4 Gbit/s is the total capacity for many conversations. Reread [32.6](#l32_6).

<a id="s-v-l32-06"></a>
### Solution V-L32-06

**Correct answer: D.**

- **A.** Layer 3 is shown by **R**, next to the port-channel.
- **B.** That is the lowercase letter **s**.
- **C.** That is the letter **P**.
- **D.** Correct: *stand-alone*.

<a id="s-v-l32-07"></a>
### Solution V-L32-07

`on` and `active` are **not** compatible: the `on` side does not speak LACP. SW1 forms the channel without asking anything, and that is why it shows `Po1(SU)`; but SW2 receives no LACP messages from the other side, so its ports stay outside the channel, `(I)` or `(s)` depending on the model. The two sides see different things: there is a risk of loops or lost traffic. You need to look at **both** switches, and use LACP (`active`) on SW1 too. Reread [32.3](#l32_3).

<a id="s-v-l32-08"></a>
### Solution V-L32-08

Because the frames of a single conversation would arrive **out of order** if they took different cables. The switch calculates a hash from some fields (MAC, IP) and keeps each flow on one cable: the order is guaranteed, and different flows are spread over the cables.

<a id="s-v-l32-09"></a>
### Solution V-L32-09

**`Gi0/1`**. Same cost (4), same neighbor (SW1): the deciding factor is the port ID **of the SW1 port** that sends the BPDU. SW2's `Gi0/1` receives it from SW1's `Gi0/1` (`128.25`), and its `Gi0/2` from SW1's `Gi0/2` (`128.26`): `128.25` wins. SW2's `Gi0/2` becomes alternate. Reread [30.5 in L30](L30_stp.md#l30_5).

<a id="s-v-l32-10"></a>
### Solution V-L32-10

**Correct answer: B.**

- **A.** `Gi0/1` stays the root port: the direct path (19) beats the one through SW2 (19 + 3 = 22).
- **B.** Correct: the SW1–SW2–SW3 triangle is still a loop, and SW3's `Gi0/2` stays in reserve.
- **C.** The channel removes only the loop between the two parallel cables, not the one in the triangle.
- **D.** SW3 needs a root port that forwards.

Reread [31.4 in L31](L31_rapid_pvst.md#l31_4).

<a id="s-v-l32-11"></a>
### Solution V-L32-11

**Correct answer: C.**

- **A.** One member would become different from the other and could be suspended.
- **B.** The allowed VLANs are an interface setting, not a global one.
- **C.** Correct: you apply the channel's settings to the port-channel, which copies them to the members.
- **D.** Same as A.

Reread [28.5 in L28](L28_trunk.md#l28_5).

<a id="s-v-l32-12"></a>
### Solution V-L32-12

2 Gbit/s = 2,000 Mbit/s ÷ 8 = **250 MB/s** at most, adding up all the traffic. A single flow, on one 1 Gbit/s cable: **125 MB/s**. In practice a little less, because of the headers (L06). Reread [6.2 in L06](L06_velocita_e_misure.md#l06_2).

---

<a id="l32_k"></a>
## 32.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L32-01 | Why don't two parallel cables double the bandwidth without EtherChannel? | STP blocks one of them: they are a loop |
| K-L32-02 | LACP modes, and the combination that does not work? | `active` and `passive`; `passive`–`passive` does not form the channel |
| K-L32-03 | PAgP modes? | `desirable` and `auto` (`auto`–`auto` does not work) |
| K-L32-04 | What does the `on` mode work with? | Only with `on`, without negotiation |
| K-L32-05 | What must the ports of a channel have in common? | Speed, duplex, mode, VLAN (access, or native and allowed), Layer 2 or 3 |
| K-L32-06 | Command to put a port in an LACP channel that proposes? | `channel-group 1 mode active` |
| K-L32-07 | What does `Po1(SU)` with `(P)` ports mean? | Layer 2 channel, in use, ports in the channel |
| K-L32-08 | Letters I, s, R, D? | Stand-alone, suspended, Layer 3, down |
| K-L32-09 | How do you make a Layer 3 EtherChannel? | `no switchport` on the members, `channel-group`, IP address on the port-channel |
| K-L32-10 | A single flow on a 2 × 1 Gbit/s channel? | 1 Gbit/s at most: a flow uses only one cable |

---

<a id="l32_f"></a>
## Lesson sources

- IEEE Std 802.1AX-2020, *Link Aggregation* (LACP; formerly IEEE 802.3ad).
- Cisco, *Layer 2 Configuration Guide* and *Command Reference, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*, and *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)*, EtherChannel: modes, requirements, `show etherchannel summary`, load balancing, and default values.
- Cisco, [*Change of EtherChannel Member Interface*](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol-stp-8021d/221588-change-of-etherchannel-member-interface.html) (document 221588, on the Catalyst 9000): the STP cost of the channel changes when a member leaves.
- Cisco, `EC-5-CANNOT_BUNDLE2` system messages.
- Cisco, [*EtherChannel Configuration Guide*, IOS XE 17 (Catalyst 9000)](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/etherchannel/etherchannel-configuration-guide/etherchannels.html) and [Catalyst 2960-L guide, IOS 15.2(5)E](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960l/software/15-2_5_e/config-guide/b_1525e_consolidated_2960l_cg/b_1525e_consolidated_2960l_cg_chapter_010010.html): LACP ports without a partner, stand-alone or suspended depending on the platform.
- Cisco, [document 109638 on the Catalyst 6500](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-virtual-switching-system-1440/109638-vss-pf-tshoot.html): format of `show etherchannel load-balance` and the default value `src-dst-ip`.
- Cisco Networking Academy, Packet Tracer activity [6.2.4, *Configure EtherChannel*](https://sites.radford.edu/~hlee3/classes/cs451_spring2026/lab/Cisco/CCNA2_v7_SRWE_spring2024/SRWE%20v7%20Student%20Packet%20Tracer%20Source%20Files/6.2.4%20Packet%20Tracer%20-%20Configure%20EtherChannel.docx): LACP and an STP cost of 3 for a channel of two Gigabit links. Student copy hosted by Radford University, accessed December 22, 2026.
- Cisco, official exam topics for 200-301 v2.0: objectives 2.1.c and 2.2.

The print shop and the logistics center are fictional cases. The outputs are reconstructed from the format of the 2960 with IOS 15 and shortened; the list of letters in `show etherchannel summary` varies slightly between versions. Still to be checked: the STP cost that IOS assigns to a 2 Gbit/s channel on real devices (in Packet Tracer it is 3), the default load-balancing method of the IOS XE switches in the story, the behavior of LACP ports without a partner (`I` or `s`), and the details that Packet Tracer reproduces.

---

[← Lesson 31 · Rapid PVST+ in practice](L31_rapid_pvst.md) · [Contents](../README.md#contents) · [Lesson 33 · CDP and LLDP →](L33_cdp_lldp.md)
