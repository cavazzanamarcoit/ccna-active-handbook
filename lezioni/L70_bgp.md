<a id="l70"></a>
# Lesson 70 · BGP: talking to the Internet

*Part XI · Beyond the exam*

| | |
| --- | --- |
| **Time** | About two and a quarter hours. The natural break is after section 70.5. |
| **You need** | A notebook, and Packet Tracer for the lab in section 70.10 (file `L70_bgp_due_provider.pkt`). For filters and preferences you need real IOS (CML or GNS3). |
| **Before this lesson** | [L37 IPv4 static routes](L37_statiche_ipv4.md#l37) (default and floating routes), [L45 NAT and PAT](L45_nat.md#l45). Also useful: [L34](L34_router_decide.md#l34) and [L69](L69_ospf_multiarea.md#l69) (routes to `Null0`). |
| **CCNA v2.0 exam** | **Beyond the exam.** For the CCNA, you only need to recognize the letter `B` in a routing table. Here you learn what is behind it. |

**By the end of this lesson, you will be able to:**

1. say what an **autonomous system** and its number are, and tell **eBGP** from **iBGP**;
2. explain why the address your provider gives you is **not enough** to use two providers with BGP;
3. predict which path BGP chooses by looking at **local preference**, **AS path**, and the other basic attributes;
4. configure a simple **peering**, advertise a prefix, and read `show ip bgp summary` and `show ip bgp`;
5. keep your network from becoming a **transit path** between two providers, with an outbound filter;
6. decide when you really need BGP, and when two lines can be managed in a simpler way.

---

<a id="l70_1"></a>
## 70.1 Today's problem: the second line

Do you remember the Friday evening test, when you turned off `R1-GARAGE` on purpose ([42.6 in L42](L42_hsrp_vrrp.md#l42_6))? Inside the garage everything kept working. The Internet did not, because the line reached only one router.

Today the phone system, email, and bookings are all outside, on the Internet. Marta has made up her mind:

> “I want a second line, from **another** company. That way, if one of them digs up the street and cuts the cable, we still have the other. I talked to someone I know who has a big company: he has two providers, and he told me he uses ‘BGP’. Shall we do it too?”

The technician hesitates: “BGP is the protocol that the pieces of the Internet use to talk to each other. Before you say yes or no, you should see it up close. You have the laptop: let's build a miniature Internet, with two providers, and make it work. Then we'll decide for the real garage.”

<a id="l70_p"></a>
### Take a guess

<a id="p-l70-01"></a>
**Take a guess · P-L70-01** · *prediction*

Provider A gave you `198.51.100.36/30`, a small network taken from its own block. You activate a second line with provider B. Can you ask B to advertise to the whole Internet that `198.51.100.36/30` can be reached through B **too**?

- **A.** Yes, as long as B agrees to do it.
- **B.** Yes, but only while A's line is down.
- **C.** No: the block belongs to A, and it is too small for the Internet to accept.
- **D.** No, because public addresses cannot be advertised with BGP.

<a id="p-l70-02"></a>
**Take a guess · P-L70-02** · *prediction*

Your router learns the same distant network from two providers. Nobody has configured any preferences. What does BGP mainly use to choose the path?

- **A.** The line with the most bandwidth.
- **B.** The path that crosses **the fewest networks** (the fewest autonomous systems).
- **C.** The path with the lowest latency at that moment.
- **D.** The path with the lowest OSPF cost.

The answers will come in sections 70.4 and 70.5.

<a id="l70_r"></a>
### What you need to know already

<a id="r-l70-01"></a>
**Quick check · R-L70-01**

What is a **floating** route, and when does it enter the routing table?

<details>
<summary>Feedback</summary>

It is a static route with a **higher** administrative distance than normal. It stays out of the table, ready, as long as the main route is there, and takes over when that route disappears. Reread [37.7 in L37](L37_statiche_ipv4.md#l37_7).

</details>

<a id="r-l70-02"></a>
**Quick check · R-L70-02**

With PAT, which source address do the garage's PCs use when they go out to the Internet? Who does that address come from?

<details>
<summary>Feedback</summary>

They use `198.51.100.37`, the address of R1's outside interface. It belongs to the **provider's** block. Reread [45.5 in L45](L45_nat.md#l45_5).

</details>

<a id="r-l70-03"></a>
**Quick check · R-L70-03**

What does a **TCP** connection guarantee that UDP does not?

<details>
<summary>Feedback</summary>

Complete delivery, in order: acknowledgments, retransmissions, flow control. Reread [22.3 in L22](L22_tcp_udp.md#l22_3).

</details>

---

<a id="l70_2"></a>
## 70.2 The Internet is made of autonomous systems

In L03 you read that the Internet is “a network of networks”. Now you can be more precise. The pieces it is made of are called **autonomous systems** (**AS**). Each one is a set of networks under **a single administration**, which decides for itself how to route traffic internally and shows the others one consistent policy. A provider is an AS; so are a large search engine company, many universities, and a bank.

**Inside** its own AS, everyone uses whichever protocol they like: OSPF, as you do, or another one. These are the **IGPs** from [39.2](L39_ospf.md#l39_2). **Between** one AS and another, only one protocol is used, the same for everybody: **BGP** (*Border Gateway Protocol*), version 4. It is the only **EGP** (*Exterior Gateway Protocol*, a routing protocol that works between autonomous systems) in use.

Why not use OSPF outside too? Because OSPF needs all the routers to share the same map and measure with the same yardstick. That cannot work between competing companies: nobody shows the others their own network, and everyone also chooses paths for **business reasons** (“that provider costs me more”). BGP does not look for the fastest path: it applies **agreements**.

Every AS has a number, the **ASN** (*AS Number*). As with IP addresses, ASNs are assigned by the regional registries; in Europe, that is the RIPE NCC.

<a id="t-l70-01"></a>
**Table 70.1 · T-L70-01** · the ASN ranges to recognize

| Range | What it is for | Its “cousin” among addresses |
| --- | --- | --- |
| 1–64495 | public, assigned by the registries (with a few reserved ones) | public addresses |
| **64496–64511** | **documentation**: books and examples, like this one | `192.0.2.0/24` and the other documentation blocks |
| **64512–65534** | **private**: used between you and your provider, never seen on the Internet | `192.168.0.0/16` and the other private blocks |
| above 65535 | 32-bit ASNs, perfectly normal today (with documentation and private blocks here too) | — |

In the pages that follow you will use these numbers, all reserved for documentation:

- **AS 64496**: your network, the “lab version” of the garage;
- **AS 64500**: provider A, the one the garage already has;
- **AS 64501**: provider B, the new one;
- **AS 64510**: the rest of the Internet, where the server `203.0.113.80` is.

<a id="f-l70-01"></a>
**Figure 70.1**

![Four autonomous systems in a diamond: the garage at the bottom, providers A and B at the sides, the rest of the Internet at the top. The advertisement for the network 203.0.113.0/24 starts at the top and gets longer at each provider, which adds its own number: the garage receives two paths, 64500 64510 and 64501 64510.](../figure/L70/F-L70-01.svg)

Advertisements pass from one AS to the next, and each AS adds its own number at the front of the path.

<a id="q-l70-01"></a>
**Stop and try · Q-L70-01** · *single choice*

A company uses BGP only with its provider, and the provider has asked it to use a number that will never appear on the Internet. Which ASN is suitable?

- **A.** 64499
- **B.** 65535
- **C.** 3356
- **D.** 65010

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** This is a documentation ASN: it belongs in books, not in a real network.
- **B.** 65535 is reserved: the private range ends at 65534.
- **C.** This is a public ASN, assigned to someone else.
- **D.** Correct: it is between 64512 and 65534, the private ASNs.

</details>

---

<a id="l70_3"></a>
## 70.3 Two routers shake hands: eBGP and iBGP

OSPF discovers its neighbors by itself, with multicast Hello packets. BGP does not: you don't run into another company by chance, you make an agreement with it. You type in each neighbor (*neighbor* or *peer*) **by hand**, with its address and its ASN, **on both sides**.

The two routers then open a normal **TCP connection on port 179**. TCP is what guarantees that the advertisements arrive complete and in order, so BGP can afford to send each piece of news **only once**. To show that they are alive, the two exchange a *keepalive* message every 60 seconds; after 180 seconds of silence, the neighbor is declared lost (Cisco default values).

The relationship is called a **peering** or a BGP session, and there are two types:

<a id="t-l70-02"></a>
**Table 70.2 · T-L70-02** · eBGP and iBGP

| | **eBGP** (*external*) | **iBGP** (*internal*) |
| --- | --- | --- |
| Between | routers in **different** ASes | routers in the **same** AS |
| Usually | directly connected | possibly far apart, reachable through the IGP |
| Administrative distance on Cisco | **20** | **200** |
| AS path | the router adds its own ASN when the advertisement leaves the AS | does not change |
| Next hop | becomes the router that sends the advertisement | does **not** change, unless you configure it to |

What is iBGP for? If your two providers arrive at **two different routers**, those routers have to tell each other what they have heard; otherwise, each one knows only half the story. They do it with an iBGP session. There are two traps, for the day you work with it:

- a router that receives a route through iBGP finds, as the next hop, the address of the other router's **provider**, which it often cannot reach. The fix is `neighbor … next-hop-self`;
- a route learned from one iBGP neighbor is **not** passed on to another iBGP neighbor: this is the rule that prevents loops inside the AS. So all the iBGP routers must have a session **with each of the others**, or you use other techniques that are beyond this lesson.

### The states of a session

Before it works, the session goes through several states. You need three of them:

- **Idle**: stopped. It is not trying, or it has just failed.
- **Active**: the name is misleading. It means “I am **still trying** to open the TCP connection”. If you see it for a long time, something is wrong.
- **Established**: the session is up. It is the only good state.

In between there are *Connect*, *OpenSent*, and *OpenConfirm*, which usually last only a moment.

> **Common mistake · “It's in Active, so it works.”** This is BGP's best-known trap. `Active` means that the router is knocking and nobody is opening the door. The usual causes: a wrong neighbor address, a neighbor that cannot be reached, an ACL that blocks TCP 179, or the other side hasn't configured you yet.

<a id="q-l70-02"></a>
**Stop and try · Q-L70-02** · *multiple choice (more than one correct answer)*

Which statements about BGP are true? Select all the correct answers.

- **A.** It uses TCP, port 179.
- **B.** It discovers its neighbors by itself with multicast messages.
- **C.** A session between AS 64496 and AS 64500 is eBGP.
- **D.** An eBGP route has administrative distance 20 on Cisco devices.
- **E.** The `Active` state indicates a session that is exchanging routes.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, D.**

- **A.** Correct: a normal TCP connection.
- **B.** You configure the neighbors by hand, on both sides.
- **C.** Correct: different ASNs, so it is *external*.
- **D.** Correct; iBGP has 200.
- **E.** The state in which routes are exchanged is `Established`. `Active` is an attempt that has not succeeded yet.

</details>

---

<a id="l70_4"></a>
## 70.4 What gets advertised: prefixes

In BGP, one neighbor tells the other: “you can reach this **prefix** through me, by crossing these ASes”. A prefix is a network with its length, for example `192.0.2.0/24`.

You don't advertise a single address, or a line. And this is where Marta is disappointed, because the garage **does not have** a prefix of its own.

### Why the provider's `/30` is not enough

The address `198.51.100.37` comes from the network `198.51.100.36/30`, which provider A carved out of its own block, `198.51.100.0/24`. To the rest of the Internet, A advertises **a single line**: “`198.51.100.0/24`, go through me”.

Suppose you want to use those same addresses through B as well. There are two obstacles, and either one would be enough to stop you:

1. **They are not yours.** The block is assigned to A. B cannot advertise a piece of a competitor's network without written permission, and a serious provider will refuse to do it.
2. **It is too small.** If every customer in the world advertised their own `/30`, the routers' tables would explode. By convention, almost all operators **discard** IPv4 prefixes longer than **`/24`** (in IPv6, longer than `/48`).

Here is the answer to **P-L70-01**: it is **C**. Even if B were willing (**A**), the others would throw away an advertisement for a `/30`, and the block would still belong to A. Whether A's line is down or not (**B**) changes neither who owns the block nor its size. And public addresses certainly are advertised (**D**): that is exactly BGP's job.

This has a practical consequence. With two providers and addresses taken **from them**:

- you can go **out** through both, but each line has its own public address. If you move from one to the other, the source address of the packets changes, and open connections drop;
- anyone outside who looks for you at A's address **cannot find you** when A is down.

To be reachable at the same address by two paths (**multihoming** with BGP), you need:

1. **your own block**, at least a `/24` in IPv4, that the providers agree to advertise;
2. your own **ASN**;
3. two providers willing to run BGP with you, and a router that can do it.

A block like this is called **provider independent** (PI), as opposed to one taken from the provider, which is called *provider aggregatable* (PA). Today, with IPv4 addresses used up (L14), getting one is difficult and expensive: you buy or rent it from someone who has one, or you join a waiting list. In IPv6 it is much easier.

In the lab, you pretend that you have one: your network will be `192.0.2.0/24`.

> About the numbers in the lab. There are only three documentation blocks for IPv4, so they have to do several jobs: `192.0.2.0/24` is **your** block (in L59 it appeared on the body shop's line), `198.51.100.0/24` belongs to provider A, and `203.0.113.0/24` is the network of the server on the Internet. The link to B, `198.51.100.200/30`, has to come from there too: imagine that it is a small piece of B's network.

<a id="q-l70-03"></a>
**Stop and try · Q-L70-03** · *true or false, with reasons*

“With a second line and a floating route, a customer who connects from outside to our address `198.51.100.37` can still reach us even when provider A is down.”

<details>
<summary>Feedback</summary>

**False.** The floating route changes the **outbound** path. From outside, packets for `198.51.100.37` go where the Internet knows `198.51.100.0/24` is: to provider A, which is down. The backup works for traffic you start from inside, not for connections that start outside.

</details>

---

<a id="l70_5"></a>
## 70.5 How BGP chooses

Every advertisement carries some **attributes**: properties written on it like notes on a card, which BGP compares in a fixed order. Four are enough for you.

- **AS path**. The list of ASes crossed. Each AS writes its own number **at the front** when it passes the advertisement to another AS. The list does two jobs: it **measures** (fewer ASes is better) and it **prevents loops**: if a router receives an advertisement that already contains its own ASN, it discards it.
- **Next hop**. The address to deliver the packets to. If the router does not know how to reach it, the advertisement cannot be used, whatever the other attributes say.
- **Local preference**. A number that **you** decide, valid only inside your AS: **higher is better**, and the default is 100. It is your way of saying “I prefer to go out through A”.
- **MED** (*Multi-Exit Discriminator*). A hint that **you** give to a neighboring AS when you have more than one link to it: “if you can, come in through this one”. **Lower is better**. The neighbor can ignore it. In the output of `show ip bgp`, it is the *Metric* column.

<a id="t-l70-03"></a>
**Table 70.3 · T-L70-03** · the order of choice, simplified

| Step | What is compared | Which wins |
| --- | --- | --- |
| 0 | is the next hop reachable? | if not, the route is out of the comparison |
| 1 | *weight* (Cisco only, and only on that router) | the highest |
| 2 | **local preference** | the **highest** |
| 3 | local origin | the route that originates on this router |
| 4 | **AS path** | the **shortest** |
| 5 | origin code (`i` before `?`) | `i` |
| 6 | **MED**, if the neighboring AS is the same | the **lowest** |
| 7 | eBGP or iBGP | eBGP |
| 8 | tiebreakers: closest exit, eBGP route received first, lowest router ID | — |

You go down one step **only if there is a tie**. As soon as one step decides, the others are not looked at.

Here is the answer to **P-L70-02**: it is **B**. With no preferences configured, the first steps are tied, and the length of the **AS path** decides. BGP does not know how much bandwidth a line has (**A**) or how slow it is right now (**C**): it counts the “countries” crossed, not the kilometers or the traffic. So it can choose a slower path that has one AS fewer. And the OSPF cost (**D**) matters only as a final tiebreaker, for the closest exit **inside** your AS.

> **Under the hood · Two different choices.** Don't confuse this ranking with the one in L34. BGP chooses **its own** best route among the advertisements for the **same prefix**; only that one is offered to the routing table, where administrative distance compares it with the other sources. And, as always, the **longest prefix** beats everything: a `/24` wins over a `/22` even if its AS path is extremely long.

<a id="es-l70-01"></a>
**Worked example · ES-L70-01** · three advertisements, one choice

A router (an invented case) receives three eBGP advertisements for `203.0.113.0/24`, all with a reachable next hop:

| Advertisement | Local preference | AS path | MED |
| --- | --- | --- | --- |
| X | 100 | 64500 64510 | 0 |
| Y | 150 | 64501 64505 64507 64510 | 50 |
| Z | 100 | 64502 64510 | 0 |

1. *Weight*: none configured, so it is a tie.
2. **Local preference**: 150 beats 100. **Y** wins. Done.

Y's AS path is twice as long as the others and its MED is the worst, but nobody even looks at them. And if Y disappeared? Between X and Z: same preference, same length (2), same origin. The MED is not compared, because they come from different ASes. That leaves the tiebreakers, for example the route received first.

**The reasoning in brief:** go down the table one step at a time, and stop at the first one that decides.

<a id="q-l70-04"></a>
**Stop and try · Q-L70-04** · *single choice*

No preferences are configured. For the same prefix, the path `64500 64503 64510` arrives from A and the path `64501 64510` arrives from B. A's line is ten times faster. Which way does the traffic go out?

- **A.** Through A, because it has more bandwidth.
- **B.** Through both, in proportion to their speed.
- **C.** Through B, because its path has two ASes instead of three.
- **D.** Through A, because 64500 is lower than 64501.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** BGP does not know the bandwidth of the lines.
- **B.** By default, BGP chooses only **one** path.
- **C.** Correct: when the preference is the same, the shortest AS path wins. If you want A, you say so yourself with local preference.
- **D.** The value of the number does not matter: what counts is how many numbers there are.

</details>

> **Break.** If you need to, stop here. When you start again, answer without looking: why can't you advertise a provider's `/30` over another line? Which is compared first, local preference or AS path? Is `Active` good news?

---

<a id="l70_6"></a>
## 70.6 The first peering

Let's move to the keyboard. In the lab, `R1-GARAGE` has three interfaces:

| Interface | Address | Toward |
| --- | --- | --- |
| G0/0/0 | `198.51.100.37/30` | provider A, `198.51.100.38` |
| G0/0/1 | `198.51.100.201/30` | provider B, `198.51.100.202` |
| G0/0/2 | `192.0.2.1/24` | the LAN with “your” block |

```
R1-GARAGE(config)# router bgp 64496
R1-GARAGE(config-router)# bgp router-id 1.1.1.1
R1-GARAGE(config-router)# neighbor 198.51.100.38 remote-as 64500
R1-GARAGE(config-router)# neighbor 198.51.100.38 description PROVIDER-A
R1-GARAGE(config-router)# neighbor 198.51.100.202 remote-as 64501
R1-GARAGE(config-router)# neighbor 198.51.100.202 description PROVIDER-B
R1-GARAGE(config-router)# network 192.0.2.0 mask 255.255.255.0
```

Line by line:

- `router bgp 64496`: the number is **your ASN**, not a local label as in `router ospf 1`. A router belongs to only one AS.
- `neighbor … remote-as …`: the neighbor's address and ASN. Its ASN is different from yours, so the session is eBGP.
- `network 192.0.2.0 mask 255.255.255.0`: careful, this is **not** OSPF's `network` command. It does not turn on any interfaces. It says: “advertise this prefix **if** my routing table contains **exactly** this network with this mask”.

> **Common mistake · The advertisement that never leaves.** You have divided your `/24` into four `/26` networks, and only those are in the table: `network 192.0.2.0 mask 255.255.255.0` **advertises nothing**, because the exact `/24` is not there. You know the fix from [69.7 in L69](L69_ospf_multiarea.md#l69_7): `ip route 192.0.2.0 255.255.255.0 Null0`. This discard route puts the `/24` in the table, and the longer `/26` routes keep working.

On the other side, each of the two providers configures its half of the peering. After a few seconds:

```
%BGP-5-ADJCHANGE: neighbor 198.51.100.38 Up
%BGP-5-ADJCHANGE: neighbor 198.51.100.202 Up
```

### The neighbors: `show ip bgp summary`

```
R1-GARAGE# show ip bgp summary
BGP router identifier 1.1.1.1, local AS number 64496
BGP table version is 5, main routing table version 5
3 network entries using 744 bytes of memory
5 path entries using 680 bytes of memory
…
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
198.51.100.38   4        64500      18      17        5    0    0 00:12:41        2
198.51.100.202  4        64501      17      17        5    0    0 00:11:58        2
```

The column that matters is the last one. If it contains a **number**, the session is up, and that is the number of prefixes received: 2 from each provider. If it contains a **word** (`Idle`, `Active`), the session is down. `Up/Down` tells you for how long.

### The routes: `show ip bgp`

```
R1-GARAGE# show ip bgp
BGP table version is 5, local router ID is 1.1.1.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              …
Origin codes: i - IGP, e - EGP, ? - incomplete
…
     Network          Next Hop            Metric LocPrf Weight Path
 *>   192.0.2.0        0.0.0.0                  0         32768 i
 *    198.51.100.0     198.51.100.202                         0 64501 64510 64500 i
 *>                    198.51.100.38            0             0 64500 i
 *    203.0.113.0      198.51.100.202                         0 64501 64510 i
 *>                    198.51.100.38                          0 64500 64510 i
```

(The networks appear without `/24` because that is the “classful” mask of those addresses, [14.6 in L14](L14_indirizzi_speciali.md#l14_6). Some versions always show it.)

- `*` = valid, meaning that the next hop is reachable; `>` = **the best**, the one that goes into the routing table.
- **`192.0.2.0`**, next hop `0.0.0.0`: it is yours, it originates here. *Weight* 32768 is the value given to local routes.
- **`198.51.100.0`** (A's network): directly from A the path has length 1; through B it has length 3 (`64501 64510 64500`). A wins on **AS path**.
- **`203.0.113.0`** (the server): two ASes on one side and two on the other. **A tie**. It came down to the tiebreakers, and the route received first won: A's, because its session came up a minute earlier.
- The `i` at the end of each line is the origin code: the prefix was advertised with `network`.
- `LocPrf` is empty: eBGP routes use the default, 100, which is not shown here.

The lines with `>` reach the routing table with the letter **`B`** and eBGP's distance, **20**:

```
R1-GARAGE# show ip route bgp
…
      198.51.100.0/24 is variably subnetted, 5 subnets, 3 masks
B        198.51.100.0/24 [20/0] via 198.51.100.38, 00:12:40
B     203.0.113.0/24 [20/0] via 198.51.100.38, 00:12:40
```

Your own `192.0.2.0/24` does not appear among the `B` routes: it is a connected network, and in the table it wins with distance 0.

<a id="q-l70-05"></a>
**Stop and try · Q-L70-05** · *read an output*

```
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
198.51.100.38   4        64500     212     209        9    0    0 03:22:10        2
198.51.100.202  4        64501       0       0        1    0    0 never    Active
```

What state are the two sessions in? Where do you start looking?

<details>
<summary>Feedback</summary>

The one with A has been **up** for more than three hours: 2 prefixes received. The one with B **has never come up** (`never`): R1 is trying to open the TCP connection and nobody answers. In order: `ping 198.51.100.202`; if it answers, check the ASN and the address in the `neighbor` command; then look for an ACL that might block TCP port 179; finally, ask B whether they have configured their side.

</details>

---

<a id="l70_7"></a>
## 70.7 Choosing the way out, suggesting the way in

It is only a coincidence that the server is reached through A: if A's session restarts tomorrow, the tiebreaker may pick B. You want to **decide** it. The way out and the way in are two different problems.

**On the way out, you are in charge**, with local preference. You set it with a **route map**, a list of instructions of the form “for the advertisements that match this, change that”; here one instruction is enough, with no conditions:

```
R1-GARAGE(config)# route-map FROM-PROVIDER-A permit 10
R1-GARAGE(config-route-map)# set local-preference 200
R1-GARAGE(config-route-map)# exit
R1-GARAGE(config)# router bgp 64496
R1-GARAGE(config-router)# neighbor 198.51.100.38 route-map FROM-PROVIDER-A in
R1-GARAGE(config-router)# end
R1-GARAGE# clear ip bgp 198.51.100.38 soft in
```

The last command asks the router to **reconsider** the advertisements it has already received **without dropping** the session. The command without `soft` and without `in` or `out`, that is, `clear ip bgp 198.51.100.38`, would instead close the session and start it again.

```
     Network          Next Hop            Metric LocPrf Weight Path
 *>   192.0.2.0        0.0.0.0                  0         32768 i
 *>   198.51.100.0     198.51.100.38            0    200      0 64500 i
 *                     198.51.100.202                         0 64501 64510 64500 i
 *>   203.0.113.0      198.51.100.38                 200      0 64500 64510 i
 *                     198.51.100.202                         0 64501 64510 i
```

Now `203.0.113.0` goes through A at **step 2**, by choice. If A goes down, A's advertisements disappear and B takes over by itself.

**On the way in, you can only suggest.** The others decide where they enter your network. The most common hint is to make your path longer on purpose on the side you want to keep as a backup, by repeating your own ASN (**AS path prepending**):

```
R1-GARAGE(config)# route-map TO-PROVIDER-B permit 10
R1-GARAGE(config-route-map)# set as-path prepend 64496 64496
R1-GARAGE(config-route-map)# exit
R1-GARAGE(config)# router bgp 64496
R1-GARAGE(config-router)# neighbor 198.51.100.202 route-map TO-PROVIDER-B out
R1-GARAGE(config-router)# end
R1-GARAGE# clear ip bgp 198.51.100.202 soft out
```

Here `soft out` sends the advertisements to B again with the new path, still without dropping the session.

A distant network sees `64500 64496` on one side and `64501 64496 64496 64496` on the other: 2 against 4, so it prefers A. But it is only a hint. Provider B, for example, will still send its own customers' traffic to you **directly**, because a provider usually gives the highest preference to its customers' routes, and local preference is checked before AS path.

<a id="cg-l70-01"></a>
**Guided case · CG-L70-01** · the cheap line

A company (invented), AS 64499, has provider C (`203.0.113.1`, fast) and provider D (`203.0.113.5`, billed by usage). It wants to go out through C and use D only when there is a failure, and it wants incoming traffic to prefer C too. Fill in the blanks.

1. Way out: the advertisements received from ____ get a local preference that is ____ **than** 100, for example ____.
2. The route map is applied to the neighbor `203.0.113.____` in the ____ direction.
3. Way in: the AS path is made longer in the advertisements sent to ____, by repeating the number ____, in the ____ direction.
4. If C fails, the outgoing traffic goes through ____ because ____.

<details>
<summary>Feedback</summary>

1. From **C**; **higher**; **200** (any value above 100 is fine).
2. `203.0.113.1`, direction **in**.
3. To **D**; **64499**, the company's own ASN; direction **out**.
4. Through **D**, because C's advertisements **disappear** and only D's are left. A preference is for choosing between advertisements that are there.

</details>

---

<a id="l70_8"></a>
## 70.8 Don't become a shortcut for others

There is a flaw in the configuration. It has been there since 70.6, and it is serious. Look at what R1 is telling B:

```
R1-GARAGE# show ip bgp neighbors 198.51.100.202 advertised-routes
…
     Network          Next Hop            Metric LocPrf Weight Path
 *>   192.0.2.0        0.0.0.0                  0         32768 i
 *>   198.51.100.0     198.51.100.38            0    200      0 64500 i
 *>   203.0.113.0      198.51.100.38                 200      0 64500 64510 i
```

(The 200 is the preference that R1 uses **internally**, from 70.7: local preference does not travel to another AS. B receives the prefix with its path, made longer by the *prepending*.)

By default, a BGP router tells **every** eBGP neighbor all its best routes, including the ones it learned from the others. So R1 is telling provider B: “A's network? Go through me. The rest of the Internet? Go through me.”

And B may believe it. Providers usually prefer routes from **customers** (the ones who pay) to all others. The result: traffic between provider B and provider A starts crossing the garage's line. You have become a **transit AS**: your line fills up with strangers' traffic, and whatever was going from A to B is slow or never arrives.

For a customer with two providers, there is just one rule:

> Outbound, advertise **only your own prefixes**. To **all** your providers.

You do this with a **prefix list**, a list of permitted prefixes. As in ACLs, there is an implicit “deny everything” at the end:

```
R1-GARAGE(config)# ip prefix-list OURS-ONLY seq 5 permit 192.0.2.0/24
R1-GARAGE(config)# router bgp 64496
R1-GARAGE(config-router)# neighbor 198.51.100.38 prefix-list OURS-ONLY out
R1-GARAGE(config-router)# neighbor 198.51.100.202 prefix-list OURS-ONLY out
R1-GARAGE(config-router)# end
R1-GARAGE# clear ip bgp * soft out
R1-GARAGE# show ip bgp neighbors 198.51.100.202 advertised-routes
…
     Network          Next Hop            Metric LocPrf Weight Path
 *>   192.0.2.0        0.0.0.0                  0         32768 i

Total number of prefixes 1
```

A prefix list is more precise than an ACL: `permit 192.0.2.0/24` permits that prefix **with that length**, and not, for example, `192.0.2.0/25`.

In a real network you also filter **inbound** (you don't accept your own prefixes, private addresses, or prefixes longer than `/24`), and you set a limit on the number of prefixes with `neighbor … maximum-prefix`. A full Internet table now holds about **one million** IPv4 prefixes: a small router cannot handle it. A customer can simply ask the provider to send **only a default route**, or the default route plus the provider's own networks.

<a id="f-l70-02"></a>
**Figure 70.2**

![Two scenes. Without a filter, the garage's router also advertises provider A's networks to provider B, and the traffic between the two providers crosses the garage's line and fills it up. With an outbound prefix list, only the network 192.0.2.0/24 is advertised, and the strangers' traffic disappears.](../figure/L70/F-L70-02.svg)

Without an outbound filter, the garage becomes the shortcut between two providers; with the filter, it advertises only its own network.

> **Under the hood · Who protects you from yourself?** A recent standard (RFC 8212) asks routers **not** to exchange anything on an eBGP session until a filter is configured. Not all systems follow it: by default, IOS XE advertises even without filters. From version 17.2.1 you can ask it to follow the standard, with `bgp safe-ebgp-policy`. Don't rely on a protection that nobody has turned on.

<a id="q-l70-06"></a>
**Stop and try · Q-L70-06** · *single choice*

You have applied `OURS-ONLY` outbound **only** toward provider B. What can still happen?

- **A.** Nothing: filtering on one side is enough.
- **B.** Traffic that comes from A and is going to networks learned from B can pass through you.
- **C.** B can lose the route to your network.
- **D.** The session with A can go down.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** You keep advertising to A the best routes you learned from B, when there are any.
- **B.** Correct: to close off transit, you have to filter toward **all** your providers.
- **C.** The list permits `192.0.2.0/24`: B still knows about it.
- **D.** A filter changes what you advertise, not the state of the session.

</details>

---

<a id="l70_9"></a>
## 70.9 Who guarantees that you are telling the truth? RPKI

BGP was born in a small Internet, where everyone knew each other: if you advertise a prefix, the others take your word for it. If someone advertises a network that is **not theirs**, by mistake or on purpose, part of the traffic for that network goes to them; if their prefix is longer, almost all of it does. This is called **prefix hijacking**. It has really happened: in February 2008, a Pakistani operator that wanted to block YouTube in its own country advertised a piece of YouTube's network to the whole world by mistake, and for about two hours the service was unreachable from much of the Internet.

The most widespread defense today is **RPKI** (*Resource Public Key Infrastructure*). Here is the idea, without the details:

1. whoever holds a block publishes a digitally signed statement, the **ROA** (*Route Origin Authorization*): “the prefix `192.0.2.0/24` may be **originated** only by AS 64496, with a maximum length of `/24`”;
2. the other operators' routers compare every advertisement with the ROAs. The result is **valid** (it matches), **invalid** (it contradicts a ROA), or **not found** (nobody has published anything);
3. many operators **discard** *invalid* advertisements.

Remember its limit: RPKI checks **who originates** the prefix, that is, the last number in the AS path, not the whole path. If one day you have your own block, publishing the ROA takes a few minutes on the registry's portal: it is the first thing to do.

<a id="q-l70-07"></a>
**Stop and try · Q-L70-07** · *scenario*

There is a ROA for “`192.0.2.0/24`, AS 64496, maximum length 24”. Three advertisements arrive: (1) `192.0.2.0/24` originated by 64496; (2) `192.0.2.0/25` originated by 64496; (3) `192.0.2.0/24` originated by 64511. What is the result for each one?

<details>
<summary>Feedback</summary>

(1) **Valid**. (2) **Invalid**: the AS is right, but `/25` exceeds the maximum length. (3) **Invalid**: another AS is originating your network, the classic hijack. Notice case 2: if tomorrow you wanted to advertise two `/25` networks, you would have to update the ROA first.

</details>

---

<a id="l70_10"></a>
## 70.10 Lab: a miniature Internet

Four ISR4331 routers, a PC, and a server. This is a test network, separate from the real garage: here `R1-GARAGE` has both lines and nothing else. Port G0/0/2 on R1 and on R-INTERNET is an SFP slot: with the router turned off, insert a **GLC-T** module in it (L35). The links between the providers and the “Internet” use private addresses: only the two routers on each link need them, and nobody advertises them.

<a id="t-l70-04"></a>
**Table 70.4 · T-L70-04** · addresses in the lab

| Router | AS | Interface | Address | Toward |
| --- | --- | --- | --- | --- |
| `R1-GARAGE` | 64496 | G0/0/0 | `198.51.100.37/30` | R-PROV-A |
| | | G0/0/1 | `198.51.100.201/30` | R-PROV-B |
| | | G0/0/2 | `192.0.2.1/24` | PC-GAR `192.0.2.10` |
| `R-PROV-A` | 64500 | G0/0/0 | `198.51.100.38/30` | R1-GARAGE |
| | | G0/0/1 | `10.0.1.1/30` | R-INTERNET |
| `R-PROV-B` | 64501 | G0/0/0 | `198.51.100.202/30` | R1-GARAGE |
| | | G0/0/1 | `10.0.2.1/30` | R-INTERNET |
| `R-INTERNET` | 64510 | G0/0/0 | `10.0.1.2/30` | R-PROV-A |
| | | G0/0/1 | `10.0.2.2/30` | R-PROV-B |
| | | G0/0/2 | `203.0.113.1/24` | SERVER `203.0.113.80` |

<a id="a-l70-01"></a>
**Activity · A-L70-01** · peering, advertisements, failure (Packet Tracer)

1. Configure addresses and ports (L35) and check every direct link with a ping. Gateway of the two hosts: the first address of their network.
2. On `R-INTERNET`: `router bgp 64510`, the two neighbors `10.0.1.1` (AS 64500) and `10.0.2.1` (AS 64501), `network 203.0.113.0 mask 255.255.255.0`.
3. On `R-PROV-A`: `router bgp 64500`, neighbors `198.51.100.37` (AS 64496) and `10.0.1.2` (AS 64510). To advertise its block, it needs the exact `/24` in the table: `ip route 198.51.100.0 255.255.255.0 Null0`, then `network 198.51.100.0 mask 255.255.255.0`. If Packet Tracer rejects `Null0`, build a homemade trash can: `interface Loopback0` with `ip address 172.31.255.1 255.255.255.252`, then `ip route 198.51.100.0 255.255.255.0 172.31.255.2`, a next hop that does not exist.
4. On `R-PROV-B`: `router bgp 64501`, neighbors `198.51.100.201` (AS 64496) and `10.0.2.2` (AS 64510). It has no networks to advertise.
5. On `R1-GARAGE`: the configuration from 70.6, **first** neighbor A and, one minute later, neighbor B.
6. Check on R1: `show ip bgp summary`, `show ip bgp`, `show ip route`. Compare with 70.6.
7. From PC-GAR: `ping 203.0.113.80` and `tracert 203.0.113.80`. Which provider do you go through?
8. **The failure.** Shut down G0/0/0 on R1. Look at `show ip bgp` and repeat the `tracert`. Then turn the port back on.
9. **The gossip.** On `R-PROV-B`, `show ip bgp`: how many paths does it know for `198.51.100.0`? Does one of them go through 64496?

<details>
<summary>What to expect</summary>

2–5. The `%BGP-5-ADJCHANGE … Up` messages arrive after quite a few seconds, even a minute: BGP is in no hurry.
6. Two neighbors, `PfxRcd` 2 for each. In Packet Tracer the header may be shorter, and the line with the RPKI codes may be missing.
7. You go through A: `192.0.2.1`, `198.51.100.38`, `10.0.1.2`, `203.0.113.80`.
8. With the interface shut down, the session drops immediately and B's advertisements are left: the `tracert` now shows `192.0.2.1`, `198.51.100.202`, `10.0.2.2`, `203.0.113.80`. When you turn the port back on, the path for `203.0.113.0` stays with B: now B's route is the one received first. It is the “coincidence” from 70.7. **The PC's address has not changed**: this is the advantage of having your own block. Always test **from the PC**: a ping sent from R1 would use the address of the link as its source. That address does not belong to your block, and the reply could get lost.
9. Yes: besides the path `64510 64500`, B has `64496 64500`, which goes **through your garage**. They are the same length, and which one wins depends on the tiebreakers. It is the transit from 70.8 in action.

The trash can in step 3, `Null0` or loopback, makes no difference to BGP: `network` only asks for the `/24` to be in the table with that mask. A loopback **inside** `198.51.100.0/24` would not work: it would overlap with the `/30` network on G0/0/0, and IOS rejects it (L35).

Packet Tracer simulates only part of BGP: it accepts eBGP neighbors, as in this activity. Depending on the version, it may lack iBGP, `neighbor … prefix-list`, `neighbor … route-map` (and so local preference), and `show ip bgp neighbors … advertised-routes`.

</details>

<a id="a-l70-02"></a>
**Activity · A-L70-02** · a version without instructions, on real IOS

In CML or GNS3, on the same topology: go out through provider **B** as your first choice, keep A as the backup, and make sure that neither of them can use you for transit. Before you touch the keyboard, write in your notebook which advertisements you expect to see in `advertised-routes` toward A and toward B, and what you will find in the `LocPrf` column.

<details>
<summary>What to expect</summary>

A route map with `set local-preference 200` applied **in** to the neighbor `198.51.100.202`, and the prefix list `OURS-ONLY` applied **out** to both. Use `clear ip bgp * soft` to make the changes take effect. In `show ip bgp`, the lines with `>` for `203.0.113.0` and **also** for `198.51.100.0` now go through `198.51.100.202` with `LocPrf` 200: preference comes before AS path, so even A's network is reached the long way around, through B. If you don't want this, the route map must act only on some prefixes. Toward each provider, `advertised-routes` shows a single prefix, `192.0.2.0`.

</details>

<a id="ct-l70-01"></a>
**Your turn · CT-L70-01** · the clinic

The Santa Chiara Clinic (invented) hosts its test results portal **on site**: patients reach it from home day and night. It has two lines from two providers, each with a `/29` from the provider. The director says: “We have two lines, so we're safe.”

1. What happens to the patients when the line whose address is in DNS fails?
2. What would the clinic need to stay reachable at the same address?
3. Suggest an alternative **without** BGP.

<details>
<summary>Solution</summary>

1. The portal's name points to an address of the provider that is down: patients cannot reach it, even though the other line works. You can change the DNS record, but someone has to notice the problem, and then you have to wait for the TTL (L44).
2. Its own block, at least a `/24`, an ASN, BGP sessions with the two providers, and the outbound filter. It cannot be done with the two `/29` networks: they belong to the providers and they are too small.
3. Move the portal **off site**: to a hosting company or a data center, which has already solved the BGP problem for all its customers. The clinic then needs the two lines only to go **out**, and a default route and a floating route are enough. This is often the best choice for an organization with no network staff.

</details>

---

<a id="l70_11"></a>
## 70.11 Marta's decision

You go back to Marta with a clear picture. The garage:

- **does not host any services for the public**: the website is with a hosting company, email is with the provider, and the phone system is on the Internet. Only its own VPNs come in from outside, and they point to A's address: a limit you will find at the end of this section;
- **does not have** a block or an ASN, and getting them would cost more than the problem does.

So: second line, **yes**; BGP, **no**. Provider B's line arrives at **`R2-GARAGE`**, port G0/0/0, with `198.51.100.201/30` and gateway `198.51.100.202` (the same numbers as in the lab: here too, imagine a small piece of B's network). This way, the failure of one router does not take both lines down. Here is what changes, router by router.

**1. R2 becomes an exit.** It gets the recipe from [45.5](L45_nat.md#l45_5): `ip nat inside` on its subinterfaces, the same ACL 1 as the selector (the cameras stay inside), PAT on the new port, and a default route to B. The port also gets the same inbound filters as R1: `INTERNET-IN` from [56.7](L56_acl_estese.md#l56_7), with the two DNS lines added in [66.10](L66_progetto_finale.md#l66_10).

```
R2-GARAGE(config)# interface GigabitEthernet0/0/0
R2-GARAGE(config-if)# description WAN to provider B
R2-GARAGE(config-if)# ip address 198.51.100.201 255.255.255.252
R2-GARAGE(config-if)# ip nat outside
R2-GARAGE(config-if)# ip access-group INTERNET-IN in
R2-GARAGE(config-if)# no shutdown
R2-GARAGE(config-if)# exit
R2-GARAGE(config)# ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
R2-GARAGE(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.202
R2-GARAGE(config)# ip route 192.168.10.128 255.255.255.224 192.168.10.237
R2-GARAGE(config)# ip route 192.168.0.0 255.255.0.0 Null0 250
```

(You write the subinterfaces with `ip nat inside`, ACL 1, and `INTERNET-IN` as on R1, so we don't repeat them here.) The second-to-last line is for the body shop: R2 does not take part in OSPF and does not know about it, so it sends the replies for `192.168.10.128/27` back to R1, which is on the other side of the management VLAN ([37.4](L37_statiche_ipv4.md#l37_4)). The last line is the discard route from [66.7](L66_progetto_finale.md#l66_7) and [69.7](L69_ospf_multiarea.md#l69_7): traffic for a private network that R2 does not know, for example Rossi Tires' network when R1 is off, goes into the trash can instead of going out to B.

**2. R1 keeps A and prepares the backup.** The default route to A stays; as a backup there is a **floating** route to R2, across the management VLAN. The traffic reaches R2 with its private address unchanged, because R1's `.99` is `ip nat inside` and does not translate, and R2 is the one that does PAT. The body shop goes out this way too: R1 keeps advertising the default route to it with OSPF, because it always has a default route in its table.

A's line, however, can break **far away**, with R1's port still up: the floating route on its own would not take over ([37.7](L37_statiche_ipv4.md#l37_7)). The technician adds **IP SLA**, the feature mentioned there: R1 sends a ping every 10 seconds to a distant address, and an object called a *track* withdraws the default route to A when the replies stop arriving.

```
R1-GARAGE(config)# ip sla 1
R1-GARAGE(config-ip-sla)# icmp-echo 203.0.113.123 source-interface GigabitEthernet0/0/0
R1-GARAGE(config-ip-sla-echo)# frequency 10
R1-GARAGE(config-ip-sla-echo)# exit
R1-GARAGE(config)# ip sla schedule 1 life forever start-time now
R1-GARAGE(config)# track 1 ip sla 1 reachability
R1-GARAGE(config-track)# exit
R1-GARAGE(config)# ip route 203.0.113.123 255.255.255.255 GigabitEthernet0/0/0 198.51.100.38
R1-GARAGE(config)# no ip route 0.0.0.0 0.0.0.0 198.51.100.38
R1-GARAGE(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.38 track 1
R1-GARAGE(config)# ip route 0.0.0.0 0.0.0.0 192.168.10.238 10
R1-GARAGE(config)# ip route 192.168.0.0 255.255.0.0 Null0 250
```

- The monitored address is the preferred NTP server (L46). The host route makes sure that it is **always** reached over line A, and it is written with both the port **and** the next hop. With the next hop alone, the route stays in the table as long as R1 finds any path at all to `198.51.100.38`, even over another line; with the port included, it disappears as soon as the port goes down ([37.6](L37_statiche_ipv4.md#l37_6)). Without the host route, once the default route moved to R2, the ping would leave through B with A's address as its source: B could discard it, and the router would never notice that A is working again. The price: with A down, R1 cannot hear that NTP server, and uses the second one, `192.0.2.123`.
- The route to `Null0` prevents a rare but possible bounce: if line A, the point-to-point link, and `Tunnel1` all go down together, R1 would send the packets for the body shop to R2, and R2, with its static route, would send them back.

**3. If R1 fails.** HSRP moves the gateway to R2, which now **has** an exit of its own. But DNS and DHCP are on R1 ([44.7](L44_dns.md#l44_7), L43): without names, the Internet would not be much use. The technician now carries out the proposal left open in 44.7: R2 becomes a DNS server too, with the same `ip name-server`, `ip host`, and `ip dns server` lines as R1, and every pool gets a second DNS server, R2's real address in the same VLAN (for the office, `dns-server 192.168.10.189 192.168.10.190`). In `GUEST-IN`, identical on R1 and R2, two lines (UDP and TCP) permit DNS to `.126` too. DHCP, on the other hand, stays only on R1: with R1 down, devices already on the network keep their address until the lease expires, but a new device does not get one. This limit was already known from L43, and it is accepted.

The box in [42.6](L42_hsrp_vrrp.md#l42_6) suggested making HSRP track the state of the line, but there is no need to do that here: if only line A goes down, R1 stays the gateway and passes the traffic to R2. And it is better this way, because the body shop, the tunnels, and IPv6 reach only R1.

When the line changes, the public address changes: a phone call in progress may drop, and you call again. For a garage, that is perfectly fine. Some limits remain, to write in the notebook in order of importance:

- Rossi Tires' tunnel ([66.7](L66_progetto_finale.md#l66_7)) points to **A's** address: if that line goes down, the store has no shop software until someone sets up a second tunnel for it, to B. The technician puts this at the top of the to-do list;
- Marta's VPN from home ([59.7](L59_vpn_ipsec.md#l59_7)) connects to A's address too;
- R2 does not have IPv6: during a failure of A, the garage goes out over IPv4 only. The PCs notice by themselves after a few moments, and fall back to IPv4;
- the body shop's backup VPN ([59.6 in L59](L59_vpn_ipsec.md#l59_6)) is built between `192.0.2.130` and **A's** address: if line A and the point-to-point link fail together, the tunnel does not come up on B by itself;
- if R1 stops, the body shop is still cut off from the garage, as before, because the point-to-point link and the tunnel both end there.

The last two are double or rare failures: Marta accepts them, for now.

The man Marta knows, with his own servers on site and hundreds of employees, is right to use BGP. For you, it was the right tool for the wrong problem.

---

<a id="l70_12"></a>
## 70.12 Explain it in your own words

<a id="e-l70-01"></a>
**Explain it in your own words · E-L70-01** · *open answer*

Write to Marta, in 7–9 lines, what BGP is and why you can have two providers without using it. Use the words advertise, path, and block of addresses.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that the Internet is made of networks that belong to different companies, which **advertise** to each other which addresses can be reached through them;
- explains that to be reached by two **paths** you need a **block** of addresses of your own, not one taken from the provider;
- separates those who go **out** (you) from those who must **be reached**;
- ends with the choice and its small price.

**Example:** “The Internet is made of many networks that belong to different companies. BGP is how they pass the word along: they advertise ‘this block of addresses can be reached through me’. A company with its own addresses can have two providers advertise them, and if one path breaks, the world finds it by the other. Our addresses are on loan from the provider: the second provider can't advertise the first one's. But the public doesn't need to ‘find’ us: the website, email, and phone system are outside, and we are the ones who go out to them. Only our own VPNs come in from outside, and for those we accept a limit: they point to the first line. To go out, all we need is two lines and a router that uses the second when the first one doesn't work. At worst, at the moment of the switch, a phone call drops.”

</details>

---

<a id="l70_r2"></a>
## Summary

- An **autonomous system** (AS) is a set of networks under a single administration; its number is the **ASN**. Documentation **64496–64511**, private **64512–65534**. Inside the AS you use an IGP (OSPF); between ASes, **BGP**.
- You configure BGP neighbors **by hand**, and they talk over **TCP 179**. **eBGP** is between different ASes (distance 20), **iBGP** within the same AS (distance 200). The good state is **Established**; `Active` means “I'm still trying”.
- You advertise **prefixes**. A `/30` from the provider is not enough for multihoming: it is a piece of **the provider's** block, and it is longer than **`/24`**, the smallest block the Internet usually accepts. You need your own block, an ASN, and two peerings.
- The choice, in order: weight, **local preference** (high), local origin, **AS path** (short), origin, **MED** (low), eBGP before iBGP, tiebreakers. BGP does not know about bandwidth or latency.
- On the way **out**, you decide with local preference; on the way **in**, you can only suggest, for example with *prepending*.
- `network … mask …` advertises a prefix only if it is **exactly** in the table (if necessary, with a route to `Null0`).
- **Outbound filter** toward all providers: only your own prefixes. Without it, you become a **transit** AS.
- **RPKI:** ROAs say which AS may originate a prefix and with what maximum length.
- Checking: `show ip bgp summary` (a number = session up), `show ip bgp` (`*` valid, `>` best), `show ip bgp neighbors … advertised-routes`.
- If you only need to go **out**, you can use two lines with a default route and a floating route, without BGP.

---

<a id="l70_v"></a>
## 70.13 Lesson quiz

Eleven questions; the last four review L37, L45, L22, and L34. Note how sure you are of each answer, then check in section 70.14.

<a id="v-l70-01"></a>
### V-L70-01 · single choice

Two routers in AS 64496 exchange the routes they have learned from their own providers. What kind of session do they use?

- **A.** iBGP
- **B.** eBGP
- **C.** External OSPF
- **D.** None: within the same AS it is not needed

<a id="v-l70-02"></a>
### V-L70-02 · read an output

```
     Network          Next Hop            Metric LocPrf Weight Path
 *    192.0.2.0        198.51.100.6                  100      0 64507 64496 i
 *>                    198.51.100.10                 300      0 64508 64509 64496 i
```

Which path is in use? Why, if the other one is shorter?

<a id="v-l70-03"></a>
### V-L70-03 · find the mistake

R5 has `192.0.2.0/26`, `192.0.2.64/26`, `192.0.2.128/26`, and `192.0.2.192/26` in its routing table. The BGP configuration contains `network 192.0.2.0 mask 255.255.255.0` and the session is up, but the provider receives nothing. Why? Write the correction.

<a id="v-l70-04"></a>
### V-L70-04 · single choice

A router in AS 64500 receives an advertisement with the AS path `64501 64500 64496`. What does it do with it?

- **A.** It uses it, if it is the shortest.
- **B.** It uses it only as a backup.
- **C.** It discards it, because it contains its own ASN.
- **D.** It removes its own number and sends it on.

<a id="v-l70-05"></a>
### V-L70-05 · multiple choice (more than one correct answer)

A company with two providers wants to avoid carrying transit traffic. Which measures help it do this? Select all the correct answers.

- **A.** An outbound prefix list toward the first provider, with only its own prefixes.
- **B.** An outbound prefix list toward the second provider, with only its own prefixes.
- **C.** A higher local preference on one of the two providers.
- **D.** Checking what it advertises with `show ip bgp neighbors … advertised-routes`.
- **E.** A ROA for its own prefixes.

<a id="v-l70-06"></a>
### V-L70-06 · matching

Match each attribute with its description.

| Attribute | Description |
| --- | --- |
| 1. Local preference | a. a hint to a neighboring AS: the lowest value is preferred |
| 2. AS path | b. the address to deliver to; if it is not reachable, the route is not used |
| 3. MED | c. a choice internal to the AS: the highest value is preferred |
| 4. Next hop | d. the list of ASes crossed; it also protects against loops |

<a id="v-l70-07"></a>
### V-L70-07 · true or false, with reasons

“If I prefer A over the other provider with local preference, the traffic that comes from the Internet to me will go through A too.”

<a id="v-l70-08"></a>
### V-L70-08 · review L37 · single choice

R1 has its default route to A and wants a backup default route to `192.168.10.238`. Which command is right?

- **A.** `ip route 0.0.0.0 0.0.0.0 192.168.10.238`
- **B.** `ip route 0.0.0.0 255.255.255.255 192.168.10.238 10`
- **C.** `ip route 0.0.0.0 0.0.0.0 192.168.10.238 10`
- **D.** `ip route 192.168.10.238 255.255.255.255 0.0.0.0 10`

<a id="v-l70-09"></a>
### V-L70-09 · review L45 · scenario

Line A goes down and the office's traffic moves to B, where R2 does PAT with its own public address. A long download in progress stops. Why doesn't it continue by itself on the other line?

<a id="v-l70-10"></a>
### V-L70-10 · review L22 · single choice

An ACL on the interface toward the provider lets in only web reply traffic, and the BGP session does not come up. Which line is missing, for connections opened by the provider to you (`198.51.100.37`)?

- **A.** `permit udp host 198.51.100.38 host 198.51.100.37 eq 179`
- **B.** `permit tcp host 198.51.100.38 host 198.51.100.37 eq 443`
- **C.** `permit ospf host 198.51.100.38 host 198.51.100.37`
- **D.** `permit tcp host 198.51.100.38 host 198.51.100.37 eq 179`

<a id="v-l70-11"></a>
### V-L70-11 · review L34 · single choice

The table contains `B 203.0.113.0/24 [20/0]` toward A and `O E2 203.0.113.64/26 [110/20]` toward an internal router. Where does a packet for `203.0.113.80` go?

- **A.** To A: 20 is lower than 110.
- **B.** To A: BGP always wins for Internet networks.
- **C.** To the internal router: `/26` is longer.
- **D.** Half one way and half the other.

---

<a id="l70_s"></a>
## 70.14 Explained solutions

<a id="s-v-l70-01"></a>
### Solution V-L70-01

**Correct answer: A.**

- **A.** Correct: same AS, so it is *internal*.
- **B.** eBGP is between different ASes.
- **C.** There is no such thing as “external OSPF” as a session: OSPF can carry external routes, but it is not the tool for this job.
- **D.** Without it, each router would know only what its own provider says.

Reread [70.3](#l70_3).

<a id="s-v-l70-02"></a>
### Solution V-L70-02

The one with `>` is in use, via `198.51.100.10`. It has local preference **300** against 100, and preference (step 2) is checked before the length of the AS path (step 4): so three ASes beat two. Someone in that AS decided it. Reread [70.5](#l70_5).

<a id="s-v-l70-03"></a>
### Solution V-L70-03

BGP's `network` command advertises a prefix only if it is in the table **with the same mask**. Here there are four `/26` routes, not the `/24`. Correction: `ip route 192.0.2.0 255.255.255.0 Null0`. The `/24` enters the table and is advertised, and the four longer `/26` routes keep carrying the traffic. Advertising the `/26` networks would not help: they are longer than `/24` and would be discarded. Reread [70.6](#l70_6).

<a id="s-v-l70-04"></a>
### Solution V-L70-04

**Correct answer: C.**

- **A.** Length is compared only between accepted advertisements.
- **B.** It is not kept: using it would create a loop.
- **C.** Correct: its own number in the path means that the advertisement has already passed through here.
- **D.** A router does not rewrite the path written by others: it adds its own number, it does not remove it.

Reread [70.5](#l70_5).

<a id="s-v-l70-05"></a>
### Solution V-L70-05

**Correct answers: A, B, D.**

- **A.** Correct: the filter is needed toward every provider.
- **B.** Correct, for the same reason.
- **C.** It decides which way you go **out**, not what you advertise.
- **D.** Correct: it is the check that shows that the filter works.
- **E.** It protects your prefixes from someone else advertising them in your place; it does not stop you from advertising other people's prefixes.

Reread [70.8](#l70_8).

<a id="s-v-l70-06"></a>
### Solution V-L70-06

**1–c, 2–d, 3–a, 4–b.** Reread [70.5](#l70_5).

<a id="s-v-l70-07"></a>
### Solution V-L70-07

**False.** Local preference is valid only **inside** your AS and decides the way **out**. The others decide where traffic comes in, by looking at your advertisements: you can influence them, for example by making the path through B longer, but you cannot force them. Outgoing and incoming traffic can use different lines. Reread [70.7](#l70_7).

<a id="s-v-l70-08"></a>
### Solution V-L70-08

**Correct answer: C.**

- **A.** Distance 1, the same as the main route: the router would use both at the same time.
- **B.** The mask of the default route is `0.0.0.0`.
- **C.** Correct: distance 10, so it stays in reserve as long as the main route is in the table.
- **D.** This is a route to the single host `.238`, written backward.

Reread [37.7 in L37](L37_statiche_ipv4.md#l37_7).

<a id="s-v-l70-09"></a>
### Solution V-L70-09

A TCP connection is identified by the addresses and ports of its two ends. When the traffic moves to B, R2 translates the PC to a **different** public address: to the server, it is a stranger sending segments of a connection that was never opened, so the server rejects them. The program has to start again. With your own block advertised over both lines, the address would stay the same. Reread [45.4 in L45](L45_nat.md#l45_4) and [70.4](#l70_4).

<a id="s-v-l70-10"></a>
### Solution V-L70-10

**Correct answer: D.**

- **A.** The port is right but the protocol is not: BGP uses TCP.
- **B.** 443 is HTTPS.
- **C.** OSPF is IP protocol 89, and it has nothing to do with this.
- **D.** Correct: TCP, destination port 179.

If you were the one opening the connection, the replies would arrive with 179 as the **source** port: in real networks, you permit both cases. Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l70-11"></a>
### Solution V-L70-11

**Correct answer: C.**

- **A.** Distance is compared only between **identical** prefixes.
- **B.** No protocol wins by principle.
- **C.** Correct: `203.0.113.64/26` goes from `.64` to `.127`, so it contains `.80`, and it is the longest prefix.
- **D.** Load sharing requires routes to the same prefix, from the same source.

Reread [34.4 in L34](L34_router_decide.md#l34_4).

---

<a id="l70_k"></a>
## 70.15 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L70-01 | What is an autonomous system? | A set of networks under a single administration, with a number (ASN) |
| K-L70-02 | Documentation and private ASNs (16-bit)? | 64496–64511 and 64512–65534 |
| K-L70-03 | BGP's transport protocol and port? | TCP 179; neighbors are configured by hand |
| K-L70-04 | Administrative distance of eBGP and iBGP (Cisco)? | 20 and 200 |
| K-L70-05 | `Active` state in `show ip bgp summary`? | The session is **not** up: it is still trying. A good one shows a number |
| K-L70-06 | Why is a provider's /30 not enough for two providers with BGP? | It is a piece of the provider's block, and it is longer than /24 |
| K-L70-07 | Local preference and AS path: which is checked first, and what wins? | First local preference (highest), then AS path (shortest) |
| K-L70-08 | When does BGP's `network X mask Y` really advertise? | When X/Y is exactly in the routing table |
| K-L70-09 | How do you avoid becoming a transit network? | An outbound prefix list with only your own prefixes, toward every provider |
| K-L70-10 | What does a ROA (RPKI) say? | Which AS may originate a prefix, and with what maximum length |

---

<a id="l70_f"></a>
## Lesson sources

- Y. Rekhter, T. Li, S. Hares (eds.), *A Border Gateway Protocol 4 (BGP-4)*, RFC 4271, 2006: TCP 179, states, attributes, decision process.
- G. Huston, *Autonomous System (AS) Number Reservation for Documentation Use*, RFC 5398, 2008; J. Mitchell, *AS Reservation for Private Use*, RFC 6996, 2013.
- J. Arkko et al., *IPv4 Address Blocks Reserved for Documentation*, RFC 5737, 2010.
- J. Durand, I. Pepelnjak, G. Doering, *BGP Operations and Security*, RFC 7454 (BCP 194), 2015: filters and maximum prefix length.
- J. Mauch et al., *Default EBGP Route Propagation Behavior without Policies*, RFC 8212, 2017.
- M. Lepinski, S. Kent, *An Infrastructure to Support Secure Internet Routing*, RFC 6480, 2012; P. Mohapatra et al., *BGP Prefix Origin Validation*, RFC 6811, 2013.
- RIPE NCC, *YouTube Hijacking: A RIPE NCC RIS case study*, 2008: hijack from 18:47 to 21:01 UTC on February 24.
- Cisco, *IP Routing Configuration Guide* (IOS XE 17.x and Catalyst 9300, 17.17) and tech note *Select BGP Best-path Algorithm*, document 13753: order of choice, distances, default timers 60/180.
- Cisco, *IP Routing Configuration Guide* (IOS XE 17.x), chapter “Connecting to a Service Provider Using External BGP” (eBGP advertisements without filters, `bgp safe-ebgp-policy`): <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_irg-external-sp-0.html>.
- Cisco, *Configure a Next Hop IP Address for Static Routes*, document 118263 (static route with only the next hop, and recursive lookup).

The order of choice in T-L70-03 is simplified. The outputs are reconstructed from the configuration shown and shortened with `…`; counters, times, and table version are examples. The size of the Internet table grows over time. The Santa Chiara Clinic and the other companies in the cases are invented. The BGP features available in Packet Tracer depend on the version.

---

[← Lesson 69 · Multi-area OSPF](L69_ospf_multiarea.md) · [Contents](../README.md#contents) · [Lesson 71 · QoS: setting priorities →](L71_qos.md)
