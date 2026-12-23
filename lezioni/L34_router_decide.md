<a id="l34"></a>
# Lesson 34 · How a router decides

*Part V · Finding the way*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural break comes after section 34.4. |
| **You need** | A notebook. For lab 34.8, Packet Tracer and the file `L34_tabella.pkt`; for activity A-L34-01, the terminal on your computer. |
| **Before this lesson** | [L13 IPv4: address, mask, and gateway](L13_ipv4.md) (the local or remote decision, the gateway), [L17 Subnetting 3: VLSM and the addressing plan](L17_subnetting_3.md) (aligned blocks and summaries), [L20 ARP: from IP to MAC](L20_arp.md) (the MAC addresses that change at every hop), [L21 ICMP, ping, traceroute, and Neighbor Discovery](L21_icmp_ping_traceroute.md) (TTL and error messages), and [L24 First meeting with Cisco IOS](L24_ios.md#l24_4) (modes and `show` commands). |
| **CCNA v2.0 exam** | 3.1: interpret the components of the routing table: protocol code, prefix, mask, next hop, administrative distance, metric, gateway of last resort. This is one of the objectives the exam stresses most, with questions that ask you to read an output. |

**By the end of this lesson, you will be able to:**

1. describe what a router does with each packet, from the frame that arrives to the new frame that leaves;
2. read a line of `show ip route`: **code**, **prefix**, **administrative distance**, **metric**, **next hop**, **exit interface**;
3. apply the **longest prefix match** rule to predict which route a packet uses;
4. explain when **administrative distance** and **metric** matter, and remember the Cisco default values;
5. recognize the **default route** and the **gateway of last resort**, and know what happens to a packet that has no route.

---

<a id="l34_1"></a>
## 34.1 Today's problem: the router arrives

On the test bench, next to the new switches from Part IV, the technician opens a box. It is the router, a Cisco ISR 1000 Series. The label prepared for it already shows its name: `R1-GARAGE`. In a few weeks it will carry all the packets from the VLANs out of the garage's network: to the Internet and, one day, to the second site that Marta has in mind, a body shop.

Marta looks at it with suspicion.

> “We've just bought three switches. My cousin says a new router would have been enough, and now we're buying that too. So what exactly can this thing do that the switches can't?”

The technician does not answer right away. They take a printed sheet out of their bag. It is the table of a router they use for practice, their “gym router”. They put it on the bench in front of you.

> “A switch looks at MAC addresses and stays inside its own network. This one looks at IP addresses and chooses a path for every packet. All the paths it knows are here. Before we configure ours, learn to read them. Try this: a packet for `10.1.5.200`. Which way does it go?”

Among other lines, the sheet contains these three (you will read the whole table in 34.3):

```
D        10.0.0.0/8 [90/3072] via 10.1.255.3, 01:12:40, GigabitEthernet0/0/1
S        10.1.0.0/16 [1/0] via 10.1.255.4
O        10.1.5.0/24 [110/2] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1
```

<a id="l34_p"></a>
### Take a guess

<a id="p-l34-01"></a>
**Take a guess · P-L34-01** · *prediction*

The address `10.1.5.200` is inside all three networks in the lines above. Which line does the router use?

- **A.** The first, `10.0.0.0/8`: it is the largest network, so it is the safest.
- **B.** The second, `10.1.0.0/16`: the lowest number in brackets, 1, wins.
- **C.** The third, `10.1.5.0/24`: it is the most specific.
- **D.** None: with three valid lines, the router is confused and drops the packet.

<a id="p-l34-02"></a>
**Take a guess · P-L34-02** · *prediction*

A router receives a packet for an address that is not in **any** line of its table, and it has no default route. What does it do?

- **A.** It forwards it out all interfaces except the incoming one, like a switch with an unknown MAC address.
- **B.** It drops it and normally notifies the sender with an ICMP message.
- **C.** It sends it to its default gateway, as a PC would.
- **D.** It sends a broadcast ARP request to find out where the destination is.

The answers will come in sections 34.4 and 34.6.

<a id="l34_r"></a>
### What you need to know already

<a id="r-l34-01"></a>
**Quick check · R-L34-01**

Does the address `192.168.10.200` belong to the network `192.168.10.192/28`?

<details>
<summary>Feedback</summary>

**Yes.** A `/28` is a block of 16 addresses: `192.168.10.192/28` goes from .192 to .207, and .200 is inside it. Reread [15.6 in L15](L15_subnetting_1.md#l15_6).

</details>

<a id="r-l34-02"></a>
**Quick check · R-L34-02**

A PC sends a packet to a remote destination. Which destination MAC address does it put in the frame, and which destination IP address does it put in the packet?

<details>
<summary>Feedback</summary>

The MAC address **of the gateway** in the frame; the IP address **of the final destination** in the packet. Reread [20.5 in L20](L20_arp.md#l20_5) and [13.5 in L13](L13_ipv4.md#l13_5).

</details>

<a id="r-l34-03"></a>
**Quick check · R-L34-03**

What does every router do to the TTL field of an IPv4 packet it forwards, and what happens when the TTL reaches zero?

<details>
<summary>Feedback</summary>

It **decreases it by 1**. If it reaches 0, the router drops the packet and sends the sender an ICMP **Time Exceeded** message. Reread [21.2 in L21](L21_icmp_ping_traceroute.md#l21_2).

</details>

---

<a id="l34_2"></a>
## 34.2 What a router does with a packet

Do you remember the decision a host makes, from L13? Before sending, the PC asks itself: “Is the destination on my network?” If it is, the PC delivers directly; if not, it delivers to the gateway. It is a decision with **two** possible outcomes.

A router does the same thing on a larger scale. Instead of two possibilities, it has as many as there are lines in its **routing table**: the list of the networks it knows and the path to reach each one. For **every** packet it receives, it repeats these steps.

1. **It receives the frame.** It checks the FCS (L11) and looks at the destination MAC address. If it is the MAC address of its own interface (or a broadcast or multicast that concerns it), the frame is for the router, which opens it; otherwise, the router ignores it.
2. **It removes the frame and reads the packet.** The frame has done its job: it was only needed for that one link. Now the IP header is what matters.
3. **Is the packet for me?** If the destination IP address is one of the router's own addresses (for example, a ping or an SSH session to the router), the router keeps the packet and passes it to its own programs.
4. **It decreases the TTL.** If the TTL reaches 0, the router drops the packet and sends an ICMP Time Exceeded message to the sender (L21).
5. **It looks up the destination in the table.** Among all the lines that contain the destination IP address, it chooses the **most specific** one (34.4). If it finds none, it drops the packet (34.6).
6. **It decides who to deliver to.** The chosen line says which **interface** to use and, if the destination is not on a connected network, which neighboring router to deliver to: the **next hop**.
7. **It builds a new frame.** Source MAC address: the one of its own exit interface. Destination MAC address: the one of the next hop or, if the destination is on a connected network, the one of the destination itself. If the router does not know it, it asks for it with ARP (L20). Then it sends the frame.

Steps 4 and 5 can also be swapped, depending on the router: the result is the same.

Steps 6 and 7 are the local/remote decision from L13, seen from the router's side. If the destination network is **connected** to one of its interfaces, delivery is direct; otherwise, the packet goes to another router. And step 7 is the reason why, as you saw in L20, the MAC addresses change at every hop while the IP addresses stay the same.

<a id="f-l34-01"></a>
**Figure 34.1**

![A router receives a frame, removes it, lowers the packet's TTL by one, and looks up the destination address in the routing table. Among the lines that contain it, the router chooses the most specific one and puts the packet in a new frame, addressed to the next router.](../figure/L34/F-L34-01.svg)

The packet at the crossroads: the router removes the frame, lowers the TTL, looks up the destination in the table, and puts the packet in a new frame addressed to the next hop. The figure shows only three of the five lines that contain `10.1.5.200`: the `/8` and the `/22` are missing, and they also lose to the `/24` (34.4).

> **Under the hood · The table and the shortcut.** On real routers, step 5 does not really go through the table line by line: that would be too slow. Cisco IOS builds an optimized structure from it, the **FIB** used by **CEF** (*Cisco Express Forwarding*), together with a table of the neighbors' MAC addresses, ready to use. The result is the same one you would get with the rule in 34.4, only millions of times faster. On the exam, you always reason with the routing table.

<a id="q-l34-01"></a>
**Stop and try · Q-L34-01** · *single choice*

A router forwards a packet from an office PC to a distant server. What is different between the packet that comes in and the one that goes out?

- **A.** The destination IP address, which becomes that of the next hop.
- **B.** Nothing: the router changes only the frame.
- **C.** The source IP address, which becomes that of the router.
- **D.** The TTL, which decreases by 1.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The next hop is used only to choose the **MAC address** for the new frame; the packet keeps the final IP address.
- **B.** Almost: the frame is completely new, but inside the packet the TTL changes too.
- **C.** The source IP address changes only with NAT (L45), which is a different function.
- **D.** Correct: the TTL drops by 1 at every router (and the checksum in the IP header is recalculated, because it depends on the TTL).

</details>

---

<a id="l34_3"></a>
## 34.3 Reading `show ip route`

Here is the technician's whole sheet. You can get this output on any Cisco router with the `show ip route` command, from privileged EXEC mode (L24). The list of codes at the top is long: here it is shortened with `…`.

```
R-GYM#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       …
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       …, * - candidate default, U - per-user static route
       …

Gateway of last resort is 203.0.113.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 203.0.113.1
      10.0.0.0/8 is variably subnetted, 8 subnets, 7 masks
D        10.0.0.0/8 [90/3072] via 10.1.255.3, 01:12:40, GigabitEthernet0/0/1
S        10.1.0.0/16 [1/0] via 10.1.255.4
O        10.1.4.0/22 [110/3] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1
O        10.1.5.0/24 [110/2] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1
C        10.1.5.64/26 is directly connected, GigabitEthernet0/0/2
L        10.1.5.65/32 is directly connected, GigabitEthernet0/0/2
C        10.1.255.0/29 is directly connected, GigabitEthernet0/0/1
L        10.1.255.1/32 is directly connected, GigabitEthernet0/0/1
      203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C        203.0.113.0/30 is directly connected, GigabitEthernet0/0/0
L        203.0.113.2/32 is directly connected, GigabitEthernet0/0/0
```

This table was **built on purpose** for practice, like the ones on the exam. In a real network you would rarely find so many networks nested inside one another and learned in different ways. The router has three interfaces: G0/0/0 toward the provider (`203.0.113.2/30`), G0/0/1 on a segment shared with three other routers (`10.1.255.1/29`; the neighbors are `.2`, `.3`, and `.4`), and G0/0/2 toward a LAN (`10.1.5.65/26`).

### The code: where the line comes from

The first column tells you **who** put the line in the table.

<a id="t-l34-01"></a>
**Table 34.1 · T-L34-01** · the codes to know

| Code | Meaning | Where it comes from | You will see it in |
| --- | --- | --- | --- |
| `C` | *connected* | a network configured on a router interface that is up | L35 |
| `L` | *local* | the router's own address on that interface, as a `/32` | L35 |
| `S` | *static* | configured by hand by the administrator | L37 |
| `O` | OSPF | learned from a neighbor with the OSPF protocol | L39 |
| `D` | EIGRP | learned with EIGRP, a Cisco protocol (the “D” comes from DUAL, its algorithm) | only to recognize |
| `R` | RIP | learned with RIP, an old and simple protocol | only to recognize |
| `*` | *candidate default* | the line is a candidate default route | 34.6 |

Routes learned from a **routing protocol** (OSPF, EIGRP, RIP) are called **dynamic**: the routers exchange them on their own and update them when the network changes. Static and connected routes are not dynamic. You do not need to configure EIGRP or RIP for the exam, but their codes appear in outputs, and you must be able to recognize them.

### Connected and local routes

A `C` line appears by itself when you configure an address on an interface and the interface is up: `10.1.5.65/26` on G0/0/2 produces the network `10.1.5.64/26`, “directly connected”. The `L` line next to it contains the address **of the router itself** on that interface, with the prefix `/32`: a single address. It is used in step 3 of 34.2, to recognize packets addressed to the router right away. You will watch these lines appear in L35.

### Anatomy of a line

<a id="f-l34-02"></a>
**Figure 34.2**

![A line of the routing table divided into pieces: the code O means OSPF; 10.1.5.0/24 is the destination network; in square brackets, 110 is the administrative distance and 2 is the metric; via 10.1.255.2 is the next hop; 00:25:13 is how long the route has been known; GigabitEthernet0/0/1 is the exit interface.](../figure/L34/F-L34-02.svg)

A line of `show ip route` split into its seven pieces: code, prefix, administrative distance, metric, next hop, age, and exit interface.

Let's take the line `O 10.1.5.0/24 [110/2] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1`:

- **`O`**: learned with OSPF.
- **`10.1.5.0/24`**: the destination network, with its prefix length. This is the part the router compares with the destination IP address of the packets.
- **`[110/2]`**: two numbers in square brackets. The first is the **administrative distance** (AD): how much the router trusts the source that gave it the line. The second is the **metric**: how much the path “costs” according to that protocol. You will see both in 34.5.
- **`via 10.1.255.2`**: the **next hop**, the neighboring router to deliver to. It is normally an address on a connected network, so the router can reach it directly, like a PC's gateway (L13).
- **`00:25:13`**: how long ago the route was learned or updated (hours, minutes, seconds; after a day it looks like `2d03h`, for example).
- **`GigabitEthernet0/0/1`**: the **exit interface**.

The `C` and `L` lines have no brackets and no next hop: delivery is direct. The `S` lines with a next hop have no age and no interface. The line says only “for this network, deliver to `10.1.255.4`”, and the router works out the interface by itself (see the box below).

Finally, the lines without a code, such as `10.0.0.0/8 is variably subnetted, 8 subnets, 7 masks`, **are not routes**: they are headings that group the lines below them. This one says that under `10.0.0.0/8` there are 8 lines with 7 different prefix lengths (/8, /16, /22, /24, /26, /29, /32). Count them yourself: the numbers match.

> **Under the hood · The recursive lookup.** For the line `S 10.1.0.0/16 [1/0] via 10.1.255.4`, the router knows who to deliver to, but not which interface to use. So it does a second lookup in the table, for `10.1.255.4`, and finds it in the connected network `10.1.255.0/29`, on G0/0/1. This is a **recursive lookup**. If the router had no idea how to reach the next hop, the static route would stay out of the table. We will come back to this in L37.

<a id="q-l34-02"></a>
**Stop and try · Q-L34-02** · *read an output*

In the line `D        10.0.0.0/8 [90/3072] via 10.1.255.3, 01:12:40, GigabitEthernet0/0/1`, what does `3072` indicate?

- **A.** The administrative distance of EIGRP.
- **B.** The metric of the route according to EIGRP.
- **C.** The number of seconds the route has been known.
- **D.** The number of routers to cross.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The administrative distance is the **first** number in brackets, 90.
- **B.** Correct: the second number is the metric. EIGRP calculates it with a formula that uses the bandwidth and delay of the links, which is why the numbers are large.
- **C.** The age is `01:12:40`, after the next hop.
- **D.** The number of routers is the metric of RIP, not of EIGRP; and in any case it would not be 3072.

</details>

---

<a id="l34_4"></a>
## 34.4 The longest prefix match rule

Go back to the technician's question: a packet for `10.1.5.200`. Which lines contain it?

- `0.0.0.0/0`: yes, the default route contains **all** addresses (34.6);
- `10.0.0.0/8`: yes, everything that starts with `10.`;
- `10.1.0.0/16`: yes, everything that starts with `10.1.`;
- `10.1.4.0/22`: yes, it is the block from `10.1.4.0` to `10.1.7.255` (L17);
- `10.1.5.0/24`: yes, from `10.1.5.0` to `10.1.5.255`;
- `10.1.5.64/26`: **no**, it goes from `.64` to `.127`, and 200 is outside it;
- the others: no.

Five lines match. The router chooses the one with the **longest prefix**, that is, the one that fixes the most bits of the address and so describes the **smallest**, **most specific** block: `10.1.5.0/24`. This is called the **longest prefix match**, and it is the first rule, the one that always decides.

Here is the answer to **P-L34-01**: it is **C**. The `/24` wins, even though the `/16` has a lower administrative distance (**B**): administrative distance is not used to choose between **different** networks, only between different sources for the **same** network (34.5). The largest network (**A**) is the least specific, so it loses. And the router is never “confused” (**D**): having several valid lines is normal, and the rule always decides.

A good comparison is the address on a letter. “Italy” is true, “Lombardy” is true as well, and “12 Rome Street” tells you even more: the mail carrier follows the most specific information available. The less specific lines are not wrong: they are there for the addresses that the more specific ones do not cover.

<a id="f-l34-03"></a>
**Figure 34.3**

![A series of address blocks nested inside one another, from /0 to /26. The address 10.1.5.200 falls in the blocks /0, /8, /16, /22, and /24 but not in the /26: the router chooses the /24, the smallest one that contains it. The address 10.1.5.70 also falls in the /26, which wins. The address 172.16.1.1 falls only in the default route.](../figure/L34/F-L34-03.svg)

The longest prefix: the address falls inside nested blocks, and the smallest block that contains it wins.

<a id="es-l34-01"></a>
**Worked example · ES-L34-01** · six packets for `R-GYM`

For each destination: which lines contain it, which one wins, and where the packet goes.

| Destination | Lines that contain it (besides `/0`) | Winner | The packet goes… |
| --- | --- | --- | --- |
| `10.1.5.70` | /8, /16, /22, /24, /26 | `C 10.1.5.64/26` | by direct delivery on G0/0/2: ARP for `10.1.5.70` |
| `10.1.5.200` | /8, /16, /22, /24 | `O 10.1.5.0/24` | to `10.1.255.2`, out G0/0/1 |
| `10.1.6.9` | /8, /16, /22 | `O 10.1.4.0/22` | to `10.1.255.2`, out G0/0/1 |
| `10.1.9.1` | /8, /16 | `S 10.1.0.0/16` | to `10.1.255.4`, out G0/0/1 (recursive lookup) |
| `10.200.1.1` | /8 | `D 10.0.0.0/8` | to `10.1.255.3`, out G0/0/1 |
| `172.16.1.1` | none | `S* 0.0.0.0/0` | to `203.0.113.1`, out G0/0/0 |

The tricky case is `10.1.6.9`. Its third octet, 6, is in the `/22` block, which has a block size of 4 in the third octet (4, 5, 6, 7), but not in the `/24`, which requires exactly 5.

**The reasoning in brief:** list the lines that contain the address → take the one with the highest number after the slash → read the next hop and the interface.

<a id="cg-l34-01"></a>
**Guided case · CG-L34-01** · your turn, with the same table

Fill in the winning line and the next hop (or “direct delivery”).

1. `10.1.7.255`: is the third octet, 7, in the 4–7 block of the `/22`? **____**. In the `/24`, which requires 5? **____**. The winner is **________**, next hop **________**.
2. `10.1.3.1`: the `/22` starts at 4, so 3 is **____**. The winner is **________**, next hop **________**.
3. `10.1.255.5`: the winner is **________**, which means **________**.
4. `11.1.5.70`: is it in `10.0.0.0/8`? **____**. The winner is **________**.

<details>
<summary>Feedback</summary>

1. **Yes**; **no**. The winner is **`O 10.1.4.0/22`**, next hop **`10.1.255.2`**.
2. 3 is **outside** the 4–7 block. That leaves the `/16` and the `/8`: the winner is **`S 10.1.0.0/16`**, next hop **`10.1.255.4`**.
3. The winner is **`C 10.1.255.0/29`** (from .0 to .7): **direct delivery** on G0/0/1, with ARP for `10.1.255.5`.
4. **No**: the first octet is 11. The **default route** wins, `S* 0.0.0.0/0`, toward `203.0.113.1`. Don't be fooled by the last octets, which are the same as in `10.1.5.70`: what counts is the prefix, from the beginning.

</details>

> **Common mistake · Choosing by administrative distance before the prefix.** This is a very common mistake: seeing `[1/0]` next to a static route and concluding that “the static route wins”. Administrative distance comes into play only when two sources offer **the same** network with **the same** prefix length. Between different networks, the longest prefix always decides, and nothing else does.

> **Break.** If you need one, stop here. When you start again, answer this: for `10.1.5.100`, which line of `R-GYM` wins? (It is in the `/26`: from .64 to .127. The connected route wins.)

---

<a id="l34_5"></a>
## 34.5 Administrative distance and metric

The longest prefix match chooses among the lines that **are** in the table. But how do they get there? A router can hear about the **same** network from several sources: a static route you wrote, OSPF, EIGRP. However, only **one** source per prefix gets into the table. To choose, the router uses two criteria, in this order.

**1. Administrative distance.** This is a number from 0 to 255 that measures **trust** in the source: **the lower, the better**. Cisco gives each source a default value.

<a id="t-l34-02"></a>
**Table 34.2 · T-L34-02** · default administrative distances in Cisco IOS

| Source | Administrative distance |
| --- | --- |
| Connected network (`C`, and the router's own `L`) | 0 |
| Static route (`S`) | 1 |
| EIGRP summary route | 5 |
| External BGP (eBGP) | 20 |
| Internal EIGRP (`D`) | 90 |
| OSPF (`O`) | 110 |
| IS-IS (`i`) | 115 |
| RIP (`R`) | 120 |
| External EIGRP (`D EX`) | 170 |
| Internal BGP (iBGP) | 200 |
| Untrusted source: the route is never used | 255 |

Learn these by heart for the exam: **0, 1, 90, 110, 120**, and also 20 and 200 for BGP. You can change the distance by hand. A static route with a higher distance than the dynamic protocol's stays “in reserve” and enters the table only if the protocol loses the network. This is a **floating static route**, and you will see it in L37.

**2. Metric.** If the sources belong to the **same** protocol (for example, two OSPF paths to the same network), the distance is the same and the **metric** decides: **the lower the metric, the better the path**. Each protocol has its own:

- **RIP:** the number of routers to cross (*hop count*);
- **OSPF:** the **cost**, which depends on the speed of the links (L39);
- **EIGRP:** a formula with bandwidth and delay, which gives large numbers such as 3072.

Metrics from different protocols are **never compared**: an OSPF cost of 2 and an EIGRP metric of 3072 are numbers in different units. That is why we need administrative distance: it is what lets the router choose between protocols that do not speak the same language.

If two paths from the same protocol have **the same** metric, the router keeps **both** and splits the traffic between them. This is called **ECMP** (*Equal-Cost Multi-Path*). In the table, the line has two next hops:

```
O        10.1.5.0/24 [110/2] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1
                     [110/2] via 10.1.255.6, 00:25:13, GigabitEthernet0/0/1
```

(Here `10.1.255.6` is a fifth, hypothetical router on the same segment.)

<a id="t-l34-03"></a>
**Table 34.3 · T-L34-03** · who decides what

| Question | Criterion | When |
| --- | --- | --- |
| Which **line** does this packet use? | longest prefix | for every packet, between **different** prefixes |
| Which **source** enters the table for this prefix? | lowest administrative distance | when different sources offer the **same** prefix |
| Which **path** does the protocol choose? | lowest metric | within a single protocol; if there is a tie, ECMP |

**A little help to see the details.** The `show ip route` command followed by an **address** does the longest prefix match for you and shows the chosen line with all its fields:

```
R-GYM#show ip route 10.1.5.200
Routing entry for 10.1.5.0/24
  Known via "ospf 1", distance 110, metric 2, type intra area
  Last update from 10.1.255.2 on GigabitEthernet0/0/1, 00:25:13 ago
  Routing Descriptor Blocks:
  * 10.1.255.2, from 2.2.2.2, 00:25:13 ago, via GigabitEthernet0/0/1
      Route metric is 2, traffic share count is 1
```

Read it like this: the winning line is `10.1.5.0/24`, learned from OSPF (the number in “ospf 1” is the process ID, L39), distance 110, metric 2, next hop `10.1.255.2` on G0/0/1. The “from 2.2.2.2” part is the ID of the OSPF router that advertised it: it will make sense in L39.

> **On the exam.** You can solve almost all routing table questions with three fixed steps: (1) which lines contain the address; (2) among these, the longest prefix; (3) only if the question asks which source “enters the table” for a prefix, the administrative distance, and then the metric. Be suspicious of options that mention the “fastest route” or the “lowest metric” when the prefixes are different.

<a id="q-l34-03"></a>
**Stop and try · Q-L34-03** · *single choice*

A router learns `172.16.8.0/24` from OSPF with metric 20 and from EIGRP with metric 30720. There are no static routes. Which line enters the table?

- **A.** The EIGRP one, because its administrative distance, 90, is lower than 110.
- **B.** The OSPF one, because 20 is much less than 30720.
- **C.** Both, and the router splits the traffic into equal parts.
- **D.** The OSPF one, because its administrative distance is lower.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: same prefix, different sources → the lowest administrative distance wins. EIGRP's 90 beats OSPF's 110.
- **B.** Metrics from different protocols are not compared: they are in different units.
- **C.** ECMP applies only to paths from the **same** protocol with the **same** metric.
- **D.** The values are the other way around: OSPF has 110, EIGRP 90.

</details>

---

<a id="l34_6"></a>
## 34.6 The default route and the gateway of last resort

What happens to a packet for `172.16.1.1` on `R-GYM`? No specific network contains it, but there is a special line:

```
S*    0.0.0.0/0 [1/0] via 203.0.113.1
```

`0.0.0.0/0` is a prefix of **length zero**: it does not fix any bits, so it contains **all** IPv4 addresses. Under the longest prefix match rule it is always the **last choice**: it wins only if there is nothing else. This is the **default route**: “everything I don't know, send it there”. The asterisk says that it is a candidate default, and the `S` says that it is static.

The line at the top of the table sums it up:

```
Gateway of last resort is 203.0.113.1 to network 0.0.0.0
```

The *gateway of last resort* is the next hop of the default route. A router without a default route shows this instead:

```
Gateway of last resort is not set
```

You have seen this idea before: a PC's **default gateway** (L13) is exactly a default route. The PC has a table with two lines, “my network: direct delivery” and “everything else: to the gateway”, and it does the longest prefix match between the two. A router simply has more lines.

**And without a default route?** A packet that matches no line is **dropped**, and the router normally sends the sender an ICMP **Destination Unreachable** message (L21: it is the `U` you see when you ping from a Cisco device).

Here is the answer to **P-L34-02**: it is **B**. The router **does not flood** (**A**): that is what a switch does with an unknown MAC address (L12), and a router that flooded packets out of all its interfaces would cause chaos between different networks. A router **does not have a default gateway** separate from its table (**C**): its “gateway” is the default route itself, which is missing here. And ARP (**D**) is used to find the MAC address of a neighbor on a connected network, not to discover where a distant network is.

In a small office, the default route points to the Internet: it is almost always the only path for “everything else”. On `R-GYM` it points to the provider, `203.0.113.1`. At the garage it will point to the provider's box.

> **In the real world · The command that says “not there”.** On IOS, `show ip route 172.16.1.1` for an address covered **only** by the default route answers `% Network not in table`, even though the router would happily forward the packet to the gateway of last resort. Don't let it scare you: the command searches the specific networks. To see what the router will really do with that address, look at the `S*` line or use `show ip cef 172.16.1.1`. This command queries the FIB from 34.2, where the longest prefix match always applies, so you can expect to find the `0.0.0.0/0` entry.

<a id="q-l34-04"></a>
**Stop and try · Q-L34-04** · *single choice*

A router shows `Gateway of last resort is not set`. A packet arrives for `198.51.100.20`, which is not in any line. What happens?

- **A.** The router sends it to the next hop of the route with the lowest administrative distance.
- **B.** The router forwards it out the same interface it arrived on.
- **C.** The router drops it and can send the sender an ICMP Destination Unreachable message.
- **D.** The router holds it until a routing protocol learns the network.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Administrative distance does not come into play: no line contains the address.
- **B.** Sending it back without a route would be an error: no rule says to do that.
- **C.** Correct: no match and no default route → the packet is dropped, normally with an ICMP message to the sender.
- **D.** A router does not keep packets waiting for a route: it decides right away.

</details>

---

<a id="l34_7"></a>
## 34.7 The table of `R1-GARAGE`, a few weeks from now

The technician turns the sheet over. Written by hand on the back is what the table of `R1-GARAGE` will look like **after migration Saturday** (L37), when it will have the subinterfaces for the VLANs (L36) and the default route to the provider's box. It also includes the body shop, the second site planned in L17, as it will be if and when Marta opens it. It is a forecast, built from the addressing plan in L17 and the VLAN plan: you will write the commands that produce it in the next three lessons.

```
R1-GARAGE#show ip route
Codes: …

Gateway of last resort is 192.168.10.246 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 192.168.10.246
      192.168.10.0/24 is variably subnetted, 15 subnets, 5 masks
C        192.168.10.0/25 is directly connected, GigabitEthernet0/0/1.40
L        192.168.10.1/32 is directly connected, GigabitEthernet0/0/1.40
S        192.168.10.128/27 [1/0] via 192.168.10.242
C        192.168.10.160/27 is directly connected, GigabitEthernet0/0/1.10
L        192.168.10.161/32 is directly connected, GigabitEthernet0/0/1.10
C        192.168.10.192/28 is directly connected, GigabitEthernet0/0/1.20
L        192.168.10.193/32 is directly connected, GigabitEthernet0/0/1.20
C        192.168.10.208/28 is directly connected, GigabitEthernet0/0/1.30
L        192.168.10.209/32 is directly connected, GigabitEthernet0/0/1.30
C        192.168.10.224/28 is directly connected, GigabitEthernet0/0/1.99
L        192.168.10.225/32 is directly connected, GigabitEthernet0/0/1.99
C        192.168.10.240/30 is directly connected, GigabitEthernet0/0/2
L        192.168.10.241/32 is directly connected, GigabitEthernet0/0/2
C        192.168.10.244/30 is directly connected, GigabitEthernet0/0/0
L        192.168.10.245/32 is directly connected, GigabitEthernet0/0/0
      192.168.11.0/24 is variably subnetted, 4 subnets, 3 masks
C        192.168.11.0/26 is directly connected, GigabitEthernet0/0/1.50
L        192.168.11.1/32 is directly connected, GigabitEthernet0/0/1.50
C        192.168.11.64/27 is directly connected, GigabitEthernet0/0/1.60
L        192.168.11.65/32 is directly connected, GigabitEthernet0/0/1.60
```

You can recognize everything here. The seven VLAN networks are there (guests `.0/25`, office `.160/27`, storeroom `.192/28`, workshop floor `.208/28`, management `.224/28`, voice `192.168.11.0/26`, cameras `192.168.11.64/27`), each on a subinterface of G0/0/1 with its gateway as an `L` line. There is the link to the body shop (`.240/30`, G0/0/2) and the static route for its LAN (`.128/27` via `.242`). And there is the transit link to the provider's box (`.244/30`, G0/0/0) and the default route to `.246`.

Notice that the table **does not need** a line for the Internet: everything that does not belong to the garage ends up in the default route, and the provider's box knows the rest.

<a id="ct-l34-01"></a>
**Your turn · CT-L34-01** · where the packet goes, at the garage

Using the table above, write the winning line for each destination and what `R1-GARAGE` does.

1. `192.168.10.170` (the shop server)
2. `192.168.10.150` (a future PC at the body shop)
3. `192.168.11.70` (a camera)
4. `192.168.10.234` (`SRV-MGMT`)
5. `192.168.10.250`
6. `203.0.113.80` (the supplier's website)

<details>
<summary>Solution</summary>

1. `C 192.168.10.160/27`: direct delivery on subinterface G0/0/1.10 (VLAN 10), with ARP for `.170`.
2. `S 192.168.10.128/27` (from .128 to .159): to the next hop `192.168.10.242`, that is, to `R-BODYSHOP`, out G0/0/2 (recursive lookup on the connected network `.240/30`).
3. `C 192.168.11.64/27` (from .64 to .95): direct delivery on G0/0/1.60.
4. `C 192.168.10.224/28` (from .224 to .239): direct delivery on G0/0/1.99.
5. **No specific network**: .250 is in the free block of the plan (from .248 to .255). The **default route** wins: the packet goes to the provider's box, `192.168.10.246`. This is not what you would want (that address does not exist at the garage), but it is what the rule says. We will come back to this in L37.
6. Only the **default route**: to `192.168.10.246`, out G0/0/0.

If you got number 2 or number 5 wrong, review the block boundaries in [17.4 in L17](L17_subnetting_3.md#l17_4).

</details>

> **Under the hood · What about IPv6?** Everything you have read applies to IPv6 too. The command is `show ipv6 route`, the codes are the same (`C`, `L`, `S`, `O`…), the longest prefix match rule is the same, and the default route is written `::/0`. The differences are in the format: each route takes up two lines (the network with `[distance/metric]`, then `via …`), the `L` lines are `/128`, and there is an `L FF00::/8` line for multicast. You will see this table in L35 and use it in L38.

---

<a id="l34_8"></a>
## 34.8 Lab: reading real tables

<a id="a-l34-01"></a>
**Activity · A-L34-01** · your computer has a routing table too

These commands only **look**: they do not change anything.

| System | Command |
| --- | --- |
| Windows | `route print -4` |
| macOS | `netstat -rn -f inet` |
| Linux | `ip route` |

1. Find the line for the default route: on Windows it is `0.0.0.0` with mask `0.0.0.0`, on macOS `default`, on Linux `default via …`. Which address does it point to? Is it your gateway (A-L13-01)?
2. Find the line for your local network (for example, `192.168.1.0/24`): does it have a gateway?
3. How many lines are there in all? Many are service entries (multicast, broadcast, `127.0.0.0/8`): don't worry about understanding every one.

<details>
<summary>What to expect</summary>

1. The default route points to **your gateway**: it is the same thing, seen as a route. On Linux, for example, `default via 192.168.1.1 dev eth0` (with the name of your interface).
2. The local network has no gateway: on Windows the “Gateway” column says *On-link*, and on Linux the line looks like `192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.23`. It is the equivalent of a Cisco `C` line: direct delivery.
3. On Windows there are usually ten or more lines; on Linux often only two or three. Your computer applies the longest prefix match just like a router: for a local destination the local network wins, and for everything else the default route does.

</details>

<a id="a-l34-02"></a>
**Activity · A-L34-02** · the table of `R-GYM` in Packet Tracer

The file `L34_tabella.pkt` contains a version of `R-GYM` that is already configured: three neighboring routers on the segment `10.1.255.0/29` (one runs OSPF, one runs EIGRP, and one is the next hop of the static route), a router that acts as the provider, and a PC on the LAN `10.1.5.64/26`. You do not configure anything: you just read.

1. Open the file and wait until all the link lights are green (*Fast Forward Time* speeds this up). The routing protocols need a few tens of seconds to exchange routes.
2. Click `R-GYM`, open the **CLI** tab, press Enter, and enter privileged EXEC mode with `enable`.
3. Type `show ip route`. Find the `Gateway of last resort` line, count the `C`, `L`, `S`, `O`, and `D` lines, and compare them with the table in 34.3.
4. Type `show ip route 10.1.6.9` and then `show ip route 10.1.9.1`. Which line does the router choose? Does it match worked example ES-L34-01?
5. From the PC on the LAN (**Desktop** tab, **Command Prompt**), run `tracert 10.1.5.200` and then `tracert 10.1.9.1`. What is the second hop in each case?

<details>
<summary>What to expect</summary>

3. The same lines as in 34.3, with the same prefixes, codes, distances, and next hops. **The metrics** and the ages may differ from ours, because they depend on how the neighboring routers are built and on when you opened the file: this is normal. If some `O` or `D` line is missing, wait a little longer and repeat the command.
4. For `10.1.6.9`: `Routing entry for 10.1.4.0/22`, `Known via "ospf 1", distance 110`. For `10.1.9.1`: `Routing entry for 10.1.0.0/16`, `Known via "static", distance 1, metric 0`. These are exactly the choices in ES-L34-01. The Packet Tracer output may have a few lines fewer than the output of real IOS.
5. The first hop is always `10.1.5.65` (the PC's gateway, that is, `R-GYM`); the second is `10.1.255.2` for `10.1.5.200` and `10.1.255.4` for `10.1.9.1`. Traceroute shows you the next hop chosen by the table (L21).

</details>

<a id="a-l34-03"></a>
**Activity · A-L34-03** · variation without instructions: predict, then check

Use the same file. **Before** you touch the router, choose four addresses: one for each of the `/26`, `/22`, `/8`, and default lines. In your notebook, write the winning line for each one and the second hop of a traceroute from the PC. Be careful with the one in the `/26`: that is the PC's own network. Then check the first three with `show ip route <address>`, and all four with `tracert` from the PC. Finally, try `show ip route 172.16.1.1`: what does it answer, and why?

<details>
<summary>What to expect</summary>

Your predictions should match the router: if they don't, work through the blocks again as in CG-L34-01. For the address in the `/26` there is no second hop: the PC is on the same network, so it delivers directly and the router is not involved (L13). If the address belongs to a device that is on, such as `10.1.5.65`, you see a single line; if it doesn't, you see only asterisks. For the addresses in the `/22` and the `/8`, the second hop is `10.1.255.2` and `10.1.255.3`, respectively; the lines after that may be asterisks if the address does not exist (stop with Ctrl+C). For the default route, the second hop is `203.0.113.1`; the hops after it may not answer, because in this file the “provider” has no paths to anywhere else.

`show ip route 172.16.1.1` answers `% Network not in table`: the address is covered only by the default route (see the box in 34.6). If Packet Tracer gives a different answer, make a note of it: the simulator does not always reproduce the IOS messages.

</details>

---

<a id="l34_9"></a>
## 34.9 Explain it in your own words

<a id="e-l34-01"></a>
**Explain it in your own words · E-L34-01** · *open answer*

Explain to Marta, in 6–8 lines, what `R1-GARAGE` does that the switches don't, and how it chooses the path for a packet. Use the terms table, longest prefix, and default route. Answer her cousin too: why wasn't “a new router” enough on its own?

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- tells the switch (delivers inside one network, using MAC addresses) apart from the router (moves packets from one network to another, using IP addresses);
- explains the **table**: a list of networks with the path to each one;
- explains the **longest prefix** with an example or a comparison;
- explains the **default route** as “everything else”;
- answers the cousin: the router is needed, but on its own it does not separate or connect the VLANs on the switches; you need both.

**Example:** “The switches carry messages inside one network, like the hallways of a building. The router is the crossroads between different buildings: office, storeroom, workshop floor, the body shop, the Internet. For each message it looks at the IP address and searches for it in a table that lists the networks it knows, with the path to each one. If several lines match, it takes the most specific one, like a mail carrier who goes by the street and house number rather than just the city. Whatever it doesn't find goes down the path for ‘everything else’, toward the Internet. Your cousin was half right: you do need the router, but on its own it isn't enough, because it is the switches that create the networks to be connected.”

</details>

---

<a id="l34_r2"></a>
## Summary

- For every packet, a router checks the frame, removes it, checks whether the packet is for the router itself, **lowers the TTL**, looks up the destination in the **routing table**, and builds a **new frame** for the next hop (with ARP if needed).
- `show ip route`: **code** (`C`, `L`, `S`, `O`, `D`, `R`, `*`), **prefix**, `[administrative distance/metric]`, **next hop** (`via`), age, **exit interface**. The “is variably subnetted” lines are only headings.
- `C`: a network connected to an interface that is up; `L`: the router's own address on that interface, `/32`.
- **Longest prefix match**: among the lines that contain the address, the most specific one wins. This is the rule that always chooses the line.
- **Administrative distance** (lower = more trusted): chooses the source for **the same** prefix. Connected 0, static 1, eBGP 20, EIGRP 90, OSPF 110, IS-IS 115, RIP 120, external EIGRP 170, iBGP 200, untrusted 255.
- **Metric** (lower = better path): within a single protocol; if there is a tie, **ECMP**.
- **Default route** `0.0.0.0/0` (`::/0` in IPv6): wins only if there is nothing else. Its next hop is the **gateway of last resort**. With no match and no default route, the packet is dropped, normally with an ICMP Destination Unreachable message.
- `show ip route <address>` shows the line chosen for an address, with all the details.

---

<a id="l34_v"></a>
## 34.10 Lesson quiz

Twelve questions; the last four review L13, L20, L17, and L21. Where you need it, use the table of `R-GYM` in 34.3. Note how sure you are of each answer, then check in section 34.11.

<a id="v-l34-01"></a>
### V-L34-01 · single choice

What does the line `L 10.1.5.65/32 is directly connected, GigabitEthernet0/0/2` contain?

- **A.** The address of a PC connected to G0/0/2.
- **B.** The network connected to G0/0/2.
- **C.** The address of the router itself on interface G0/0/2.
- **D.** A route learned from a neighbor on G0/0/2.

<a id="v-l34-02"></a>
### V-L34-02 · read an output

In the line `O        10.1.4.0/22 [110/3] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1`, identify the source of the route, the administrative distance, the metric, the next hop, and the exit interface.

<a id="v-l34-03"></a>
### V-L34-03 · calculation

With the table of `R-GYM`, which line does a packet for `10.1.4.130` use, and which next hop does it go to?

<a id="v-l34-04"></a>
### V-L34-04 · multiple choice (more than one correct answer)

Which statements about administrative distance are true? Select all the correct answers.

- **A.** A lower value indicates a more trusted source.
- **B.** It is used to choose between prefixes of different lengths.
- **C.** The default value for a static route is 1.
- **D.** The default value for OSPF is 120.
- **E.** A route with a distance of 255 is never used.

<a id="v-l34-05"></a>
### V-L34-05 · scenario

A router knows `10.50.0.0/16` from a static route `[1/0]` and also from OSPF `[110/2]`. Which of the two appears in `show ip route`? What happens if you remove the static route?

<a id="v-l34-06"></a>
### V-L34-06 · true or false, with reasons

“A router that has a default route never drops a packet because of a missing route.”

<a id="v-l34-07"></a>
### V-L34-07 · put in order

Put the steps a router follows to forward a packet to a remote network in order, as in 34.2.

- **A.** It finds the line with the longest prefix that contains the destination.
- **B.** It builds a new frame with the next hop's MAC address as the destination.
- **C.** It receives the frame and checks that the destination MAC address is its own.
- **D.** It decreases the packet's TTL by 1.
- **E.** It removes the frame and reads the destination IP address.

<a id="v-l34-08"></a>
### V-L34-08 · find the mistake

A student writes: “For a packet addressed to `10.1.5.9`, `R-GYM` uses the static route `10.1.0.0/16`, because its administrative distance (1) is lower than that of OSPF (110), even though OSPF knows `10.1.5.0/24`.” Correct the mistake.

<a id="v-l34-09"></a>
### V-L34-09 · review L13 · scenario

A PC has `192.168.10.172/27` and gateway `192.168.10.161`. Write its “routing table” as two Cisco-style lines (destination network and where it delivers) and say which line it uses for `192.168.10.201`.

<a id="v-l34-10"></a>
### V-L34-10 · review L20 · single choice

`R-GYM` forwards a packet from its LAN to `10.1.9.1` (line `S 10.1.0.0/16 via 10.1.255.4`). What is the destination MAC address of the frame that leaves G0/0/1?

- **A.** The MAC address of `10.1.255.4`.
- **B.** The MAC address of `10.1.9.1`.
- **C.** `ff:ff:ff:ff:ff:ff`.
- **D.** The MAC address of the PC that sent the packet.

<a id="v-l34-11"></a>
### V-L34-11 · review L17 · calculation

To reach the garage, a distant router knows the four networks `192.168.10.192/28`, `192.168.10.208/28`, `192.168.10.224/28`, and `192.168.10.240/28`. Which **single** line can summarize them exactly?

<a id="v-l34-12"></a>
### V-L34-12 · review L21 · single choice

A router receives a packet to forward with a TTL of 1. What does it do?

- **A.** It forwards it with TTL 0: the next router will be the one to drop it.
- **B.** It drops it without notifying anyone.
- **C.** It forwards it without changing the TTL, because the destination is close.
- **D.** It drops it and sends the sender an ICMP Time Exceeded message.

---

<a id="l34_s"></a>
## 34.11 Explained solutions

<a id="s-v-l34-01"></a>
### Solution V-L34-01

**Correct answer: C.**

- **A.** The PCs on the LAN do not appear in the table one by one: their network does.
- **B.** The connected network is the line `C 10.1.5.64/26`.
- **C.** Correct: the `L` line is the router's address on that interface, with `/32`.
- **D.** Learned routes have codes such as `O` or `D`, with a next hop.

Reread [34.3](#l34_3).

<a id="s-v-l34-02"></a>
### Solution V-L34-02

Source **OSPF** (`O`); administrative distance **110**; metric **3**; next hop **`10.1.255.2`**; exit interface **GigabitEthernet0/0/1**. The age is `00:25:13`. Reread [34.3](#l34_3).

<a id="s-v-l34-03"></a>
### Solution V-L34-03

`10.1.4.130` is in `/0`, `/8`, `/16`, and `/22` (the 4–7 block in the third octet); it is **not** in `10.1.5.0/24`, because its third octet is 4. The winner is **`O 10.1.4.0/22`**, next hop **`10.1.255.2`**. Reread [34.4](#l34_4).

<a id="s-v-l34-04"></a>
### Solution V-L34-04

**Correct answers: A, C, E.**

- **A.** Correct.
- **B.** Between different prefixes, the longest prefix decides; distance chooses between sources for the **same** prefix.
- **C.** Correct.
- **D.** OSPF has **110**; 120 is RIP.
- **E.** Correct: 255 means “untrusted source”.

Reread [34.5](#l34_5).

<a id="s-v-l34-05"></a>
### Solution V-L34-05

Same prefix, different sources: the **static route** enters the table, with distance 1 against 110. `show ip route` shows `S 10.50.0.0/16 [1/0]`. If you remove the static route, the OSPF route, which the router knew about but kept aside, enters the table: `O 10.50.0.0/16 [110/2]`. Reread [34.5](#l34_5).

<a id="s-v-l34-06"></a>
### Solution V-L34-06

**True.** The default route `0.0.0.0/0` contains all addresses: there is always at least one line that matches. The router can still drop packets for **other** reasons (the TTL reaches zero, a next hop does not answer ARP, an ACL forbids it, as in L55), but not for “no route”. Reread [34.6](#l34_6).

<a id="s-v-l34-07"></a>
### Solution V-L34-07

**Correct order: C, E, D, A, B**, as in 34.2.

**C, E, A, D, B** is also fine: some routers look up the line first and then decrease the TTL, and the result is the same. The other steps have a fixed place: first the router checks and removes the frame, and at the end it builds the new one. Reread [34.2](#l34_2).

<a id="s-v-l34-08"></a>
### Solution V-L34-08

The mistake is using administrative distance between **different** prefixes. `10.1.5.9` is in both `10.1.0.0/16` and `10.1.5.0/24` (and also in the `/22` and the `/8`): the **longest prefix** wins, that is, **`O 10.1.5.0/24`** via `10.1.255.2`. Administrative distance matters only if two sources offer the **same** network. Reread [34.4](#l34_4).

<a id="s-v-l34-09"></a>
### Solution V-L34-09

- `C 192.168.10.160/27`: direct delivery (the PC's network: `.172` with a `/27` mask gives `.160`).
- `S* 0.0.0.0/0 via 192.168.10.161`: everything else goes to the gateway.

`192.168.10.201` is in the block `.192`–`.207`, outside the PC's `/27` (`.160`–`.191`): the **default route** wins, and the PC delivers to the gateway, `.161`. This is the “remote” decision from L13, read as a table. Reread [13.5 in L13](L13_ipv4.md#l13_5).

<a id="s-v-l34-10"></a>
### Solution V-L34-10

**Correct answer: A.**

- **A.** Correct: the MAC address of the **next hop**, found with ARP if it is not already in the ARP table.
- **B.** `10.1.9.1` is far away: the frame travels only as far as the next router.
- **C.** The broadcast address is used for the ARP request, not to deliver the packet.
- **D.** The PC's MAC address was the **source** of the frame on the first link, which the router has thrown away.

Reread [20.5 in L20](L20_arp.md#l20_5).

<a id="s-v-l34-11"></a>
### Solution V-L34-11

**`192.168.10.192/26`.** Four consecutive `/28` networks make 64 addresses (from .192 to .255), and 192 is a multiple of 64: the block is aligned. Four networks = 2 bits fewer: from `/28` to `/26`. Reread [17.6 in L17](L17_subnetting_3.md#l17_6).

<a id="s-v-l34-12"></a>
### Solution V-L34-12

**Correct answer: D.**

- **A.** This router itself brings the TTL to 0 and drops the packet: a packet with TTL 0 is never forwarded.
- **B.** The router normally notifies the sender with a Time Exceeded message.
- **C.** Every router decreases the TTL, whatever the distance.
- **D.** Correct: this is the mechanism that traceroute is based on.

Reread [21.2 in L21](L21_icmp_ping_traceroute.md#l21_2).

---

<a id="l34_k"></a>
## 34.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L34-01 | Which rule does a router use to choose the line for a packet? | The longest prefix that contains the destination |
| K-L34-02 | What are the two numbers in `[110/2]`? | Administrative distance / metric |
| K-L34-03 | Administrative distances of connected, static, EIGRP, OSPF, RIP? | 0, 1, 90, 110, 120 |
| K-L34-04 | Distances of eBGP and iBGP? | 20 and 200 |
| K-L34-05 | When does administrative distance matter? | When different sources offer the same prefix |
| K-L34-06 | What are the `C` and `L` lines? | A network connected to an interface that is up; the router's address on that interface (/32) |
| K-L34-07 | What is the gateway of last resort? | The next hop of the default route `0.0.0.0/0` |
| K-L34-08 | A packet with no matching route and no default route? | Dropped, normally with an ICMP Destination Unreachable message to the sender |
| K-L34-09 | What is ECMP? | Several paths from the same protocol with the same metric, used together |
| K-L34-10 | Which command shows the line chosen for an address? | `show ip route <address>` |

---

<a id="l34_f"></a>
## Lesson sources

- F. Baker (ed.), *Requirements for IP Version 4 Routers*, RFC 1812, 1995 (§ 5.2.4, route lookup and longest prefix; § 5.3.1, TTL).
- V. Fuller, T. Li, *Classless Inter-domain Routing (CIDR)*, RFC 4632, 2006 (longest prefix).
- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, sections on the routing table and on administrative distance (table of default values).
- Cisco, technical document *Understand Administrative Distance* (ID 15986, July 20, 2026).
- Cisco, *IP Switching: Cisco Express Forwarding* and *IP Routing Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* (CEF and FIB).
- Cisco, technical document 47121, *Configure Policy-based Routing with Next-Hop Commands* (November 20, 2023) (`% Network not in table` on a router that has a default route): <https://www.cisco.com/c/en/us/support/docs/ip/ip-routed-protocols/47121-pbr-cmds-ce.html>.
- Cisco, official exam topics for 200-301 v2.0, objective 3.1.

The table of `R-GYM` was built for teaching and the name is invented. The list of codes at the top of `show ip route` changes between versions of IOS and IOS XE: here it is shortened. The format of `show ip route <address>` and the message `% Network not in table` are those of classic IOS and IOS XE; they may differ in Packet Tracer.

---

[← Lesson 33 · CDP and LLDP](L33_cdp_lldp.md) · [Contents](../README.md#contents) · [Lesson 35 · First router and Layer 3 links →](L35_primo_router.md)
