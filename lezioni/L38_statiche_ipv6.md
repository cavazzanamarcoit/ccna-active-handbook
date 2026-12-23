<a id="l38"></a>
# Lesson 38 · IPv6 static routes

*Part V · Finding the way*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural place for a break is after section 38.4. |
| **You need** | Your notebook, and Packet Tracer for the lab in 38.7. |
| **Before this lesson** | [L37 IPv4 static routes](L37_statiche_ipv4.md#l37) (syntax, default, floating, return) and [L19 IPv6: prefixes and address assignment](L19_ipv6_prefissi.md#l19) (the garage's IPv6 plan). You also need the link-local addresses from [18.5](L18_ipv6.md#l18_5) and Neighbor Discovery from [21.6](L21_icmp_ping_traceroute.md#l21_6). |
| **CCNA v2.0 exam** | 3.2: configuring and verifying IPv4 and IPv6 static routes. Here you study the IPv6 part: default, network, host, and floating routes, with a global or link-local next hop. |

**By the end of this lesson, you will be able to:**

1. write an IPv6 static route with `ipv6 route`, and remember what a router needs before it forwards IPv6;
2. use a **global** address or a **link-local** address as the next hop, and explain why the link-local one **requires the interface**;
3. configure in IPv6 the **default** route `::/0`, a **network** route, a **host** route `/128`, and a **floating** route;
4. read `show ipv6 route` and `show ipv6 route static`, and notice what changes compared with IPv4;
5. diagnose the typical faults: return routes, a mistyped next hop, a missing interface.

---

<a id="l38_1"></a>
## 38.1 Today's problem: IPv6 between the sites

The body shop has been running on IPv4 for a week. But the technician has some unfinished business. “Before the migration”, they remind you, “Marta's PC used IPv6 with the provider's box (L18). You wrote the IPv6 addresses on R1's interfaces yourself, on the test bench (L35, L36). They went into service on migration Saturday, and that's where we stopped: one step at a time.”

The result is odd. The office PCs have an address `2001:db8:4f2a:1010:…` again, because R1 sends router advertisements (RA, L19) and the PCs configure themselves with SLAAC. But IPv6 websites do not open: the browser notices in an instant and falls back to IPv4, so nobody has seen anything wrong. Only the technician noticed, with a test site that answers **only** over IPv6:

```
C:\> ping -6 2001:db8:80::80

Pinging 2001:db8:80::80 with 32 bytes of data:
Reply from 2001:db8:4f2a:1010::1: Destination net unreachable.
…
```

(`2001:db8:80::80` is the technician's test address, taken from the documentation range.) The reply comes from R1, `…1010::1`, to say that it has no route: it is the same scene as in L37, this time in IPv6. And at the body shop, Luca has no IPv6 at all.

Today you finish the job: the IPv6 default route to the provider's box, and the routes between the two sites. There is one new twist: on its link to the provider's box, R1 **has no global address**. Only link-local.

<a id="l38_p"></a>
### Take a guess

<a id="p-l38-01"></a>
**Take a guess · P-L38-01** · *prediction*

On the transit link, the provider's box has only the link-local address `fe80::1`. On R1 you type `ipv6 route ::/0 fe80::1`. What happens?

- **A.** The route enters the table and works.
- **B.** IOS rejects the command: with a link-local next hop, you must also give the interface.
- **C.** The route enters the table, but it applies only to link-local destinations.
- **D.** IOS automatically replaces `fe80::1` with the global address of the provider's box.

<a id="p-l38-02"></a>
**Take a guess · P-L38-02** · *prediction*

Can a link between two routers work **without** global IPv6 addresses, with link-local addresses only?

- **A.** No: the next hop of a route must be a global address.
- **B.** Only with a routing protocol such as OSPFv3.
- **C.** Only if the routers do NAT.
- **D.** Yes: to deliver a packet to the neighboring router, its link-local address is enough.

The answers come in section 38.4.

<a id="l38_r"></a>
### What you need to know already

<a id="r-l38-01"></a>
**Quick check · R-L38-01**

What does an IPv6 link-local address start with? How far can a packet travel if its destination is a link-local address?

<details>
<summary>Feedback</summary>

It starts with **`fe80`** (it belongs to `fe80::/10`). It is valid **only on the link**: no router forwards it. Every IPv6 interface has one. Reread [18.5 in L18](L18_ipv6.md#l18_5).

</details>

<a id="r-l38-02"></a>
**Quick check · R-L38-02**

Write the IPv4 default route of `R-BODYSHOP`, and explain why that single route is enough for the body shop.

<details>
<summary>Feedback</summary>

`ip route 0.0.0.0 0.0.0.0 192.168.10.241`. The body shop is a **stub network**: everything outside its own LAN lies beyond the link to the garage. Reread [37.5 in L37](L37_statiche_ipv4.md#l37_5).

</details>

<a id="r-l38-03"></a>
**Quick check · R-L38-03**

There is no ARP in IPv6. How does a router find the MAC address of the neighboring router?

<details>
<summary>Feedback</summary>

With **Neighbor Discovery**: it sends a **Neighbor Solicitation** (as a multicast) and receives a **Neighbor Advertisement** with the MAC address. The result is kept in the neighbor table (*neighbor cache*). Reread [21.6 in L21](L21_icmp_ping_traceroute.md#l21_6).

</details>

---

<a id="l38_2"></a>
## 38.2 The `ipv6 route` command

The logic is the same as in L37: a road sign that you write by hand. Only the grammar changes.

```
ipv6 route <prefix>/<length> <next hop>
ipv6 route <prefix>/<length> <exit interface>
ipv6 route <prefix>/<length> <exit interface> <next hop>
ipv6 route <prefix>/<length> <…> <distance>
```

- You write the destination with a **slash**, `2001:db8:4f2a:1060::/64`: IPv6 has no dotted decimal masks.
- The three ways to point to the path also have names in the Cisco documentation: next hop only, a **recursive** route; interface only, a **directly attached** route; both, a **fully specified** route.
- The default distance is **1**, as in IPv4.

There is one extra condition: the router forwards IPv6 **only** if IPv6 routing is turned on, with the global command `ipv6 unicast-routing`. Without it, the router has its own IPv6 addresses and answers pings, but it does not act as a router for IPv6: it does not forward other devices' packets, and it does not send RAs. On R1 it is already on: if it were not, the office PCs would not have received their address with SLAAC.

<a id="t-l38-01"></a>
**Table 38.1 · T-L38-01** · IPv4 and IPv6 static routes compared

| | IPv4 | IPv6 |
| --- | --- | --- |
| Routing | on by default (`ip routing`) | you must turn it on: `ipv6 unicast-routing` |
| Command | `ip route 192.168.10.128 255.255.255.224 …` | `ipv6 route 2001:db8:4f2a:1060::/64 …` |
| Destination | network and **mask** | prefix and **length**, with a slash |
| Default | `0.0.0.0 0.0.0.0` | `::/0` |
| Host | mask `255.255.255.255` (`/32`) | `/128` |
| Floating | distance at the end of the command | the same |
| Link-local next hop | does not exist | possible, but the **interface** is mandatory |
| MAC address of the next hop | ARP | Neighbor Discovery |
| In the table | a single line; `Gateway of last resort` at the top | two lines per route (destination, then `via`); no “gateway of last resort” line |
| Verification | `show ip route static` | `show ipv6 route static` |

<a id="q-l38-01"></a>
**Stop and try · Q-L38-01** · *single choice*

Which command creates a route to the body shop's LAN, `2001:db8:4f2a:1060::/64`, through `2001:db8:4f2a:10f0::2`?

- **A.** `ip route 2001:db8:4f2a:1060:: /64 2001:db8:4f2a:10f0::2`
- **B.** `ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:1060::1`
- **C.** `ipv6 route 2001:db8:4f2a:1060:: ffff:ffff:ffff:ffff:: 2001:db8:4f2a:10f0::2`
- **D.** `ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2`

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The IPv4 command `ip route` does not accept IPv6 addresses.
- **B.** `…1060::1` is the gateway **inside** the body shop's LAN, the interface on the far side of R-BODYSHOP: R1 cannot reach it directly. The next hop must be on the link, `…10f0::2`.
- **C.** In IPv6, you do not write the prefix length as a mask.
- **D.** Correct: prefix with a slash, then the global next hop.

</details>

---

<a id="l38_3"></a>
## 38.3 Global next hop: the route to the body shop

The link between the sites uses the prefix from the plan, `2001:db8:4f2a:10f0::/64`. You have known how to configure interface addresses since L35: on R1, the technician already added them when they installed the link, and they are leaving R-BODYSHOP's addresses to you.

```
R-BODYSHOP(config)#ipv6 unicast-routing
R-BODYSHOP(config)#interface GigabitEthernet0/0/0
R-BODYSHOP(config-if)#ipv6 address 2001:db8:4f2a:10f0::2/64
R-BODYSHOP(config-if)#ipv6 address fe80::2 link-local
R-BODYSHOP(config-if)#interface GigabitEthernet0/0/1
R-BODYSHOP(config-if)#ipv6 address 2001:db8:4f2a:1060::1/64
R-BODYSHOP(config-if)#ipv6 address fe80::1 link-local
R-BODYSHOP(config-if)#end
```

On the link, R1 has `2001:db8:4f2a:10f0::1` and the link-local address `fe80::1`; R-BODYSHOP has `…10f0::2` and `fe80::2`. The two link-local addresses must be **different**, because they are on the same link. On the body shop's LAN, however, R-BODYSHOP uses `fe80::1`, like all the garage's gateways: it is a different link, and nobody there has that address yet.

Now the routes, with the **global next hop**. On R1, a network route:

```
R1-GARAGE(config)#ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2
```

On R-BODYSHOP, whose site is a stub network in IPv6 too, a default route:

```
R-BODYSHOP(config)#ipv6 route ::/0 2001:db8:4f2a:10f0::1
```

`::/0` is the prefix of length zero: it contains every IPv6 address, and it is the shortest prefix possible. Like `0.0.0.0/0` in IPv4, it wins only when no other line matches.

With a global next hop, the router does the same **recursive lookup** as in L37: it looks up the destination, finds “via `…10f0::2`”, looks up `…10f0::2`, and finds the connected network `…10f0::/64` on G0/0/2. Then it finds the MAC address of `…10f0::2` with Neighbor Discovery.

```
R-BODYSHOP#show ipv6 route
IPv6 Routing Table - default - 6 entries
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
       B - BGP, R - RIP, H - NHRP, I1 - ISIS L1
       …
S   ::/0 [1/0]
     via 2001:DB8:4F2A:10F0::1
C   2001:DB8:4F2A:1060::/64 [0/0]
     via GigabitEthernet0/0/1, directly connected
L   2001:DB8:4F2A:1060::1/128 [0/0]
     via GigabitEthernet0/0/1, receive
C   2001:DB8:4F2A:10F0::/64 [0/0]
     via GigabitEthernet0/0/0, directly connected
L   2001:DB8:4F2A:10F0::2/128 [0/0]
     via GigabitEthernet0/0/0, receive
L   FF00::/8 [0/0]
     via Null0, receive
```

What to notice compared with IPv4:

- each route takes up **two lines**: the destination with `[distance/metric]`, then `via …` below it;
- IOS writes the addresses in **uppercase**: `2001:DB8:…` is the same address as `2001:db8:…`;
- there is no `Gateway of last resort` line: the default route is the `::/0` line, with no asterisk;
- the interfaces' link-local addresses do **not** appear as `L` lines; instead you see `FF00::/8`, the multicast range, which the router handles separately.

For the tests, the technician has given Luca's PC the static address `2001:db8:4f2a:1060::20`. Now you can reach it from the office:

```
C:\> tracert -6 2001:db8:4f2a:1060::20

Tracing route to 2001:db8:4f2a:1060::20 over a maximum of 30 hops

  1    <1 ms    <1 ms    <1 ms  2001:db8:4f2a:1010::1
  2     1 ms     1 ms     1 ms  2001:db8:4f2a:10f0::2
  3     2 ms     1 ms     1 ms  2001:db8:4f2a:1060::20

Trace complete.
```

This time, the **way back** was in place from the start too: you wrote R-BODYSHOP's IPv6 default route right away. You learned your lesson in L37.

<a id="q-l38-02"></a>
**Stop and try · Q-L38-02** · *read an output*

On a router you read:

```
S   2001:DB8:4F2A:1060::/64 [1/0]
     via 2001:DB8:4F2A:10F0::2
```

Which statement is correct?

- **A.** It is a recursive static route: the router has to look up `…10F0::2` in the table to know which interface to use.
- **B.** It is a connected route, because there is no interface.
- **C.** It is a floating route, because the metric is 0.
- **D.** It is a host route, because it has only one next hop.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: next hop only, no interface, so a recursive lookup.
- **B.** The letter is `S`: static. Connected routes have `C` and the words `directly connected`.
- **C.** You recognize a floating route by its high **distance**, not by its metric; here the distance is 1.
- **D.** A host route has the length `/128`; this is a `/64`, a whole network.

</details>

---

<a id="l38_4"></a>
## 38.4 Link-local next hop: the route to the provider's box

In IPv4, the transit link to the provider's box is `192.168.10.244/30`. In IPv6, the technician and the provider decided **not** to give it a global prefix: the provider's box keeps its link-local address `fe80::1` (L19), and R1 takes `fe80::2`. This is a common choice on links between routers: no addresses to use up or document, and nothing on that stretch that can be reached from far away.

```
R1-GARAGE(config)#interface GigabitEthernet0/0/0
R1-GARAGE(config-if)#ipv6 address fe80::2 link-local
R1-GARAGE(config-if)#exit
R1-GARAGE(config)#ipv6 route ::/0 fe80::1
% Interface has to be specified for a link-local nexthop
R1-GARAGE(config)#ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1
```

Configuring a link-local address is enough to turn on IPv6 on the interface. Then the first attempt at the route is **rejected**, and the second is accepted.

Here is the answer to **P-L38-01**: it is **B**. Every link has its own link-local addresses, and the **same** address can exist on different links. Look at R1: it is `fe80::1` on the trunk to the office (the PCs' gateway) and on the link to the body shop, while the provider's box is `fe80::1` on the transit link. If you type only `fe80::1`, R1 cannot know **on which** link to look for it: that is why IOS wants the interface. An ambiguous route does not enter the table (**A**); the destination `::/0` covers all addresses, not only link-local ones (**C**); and IOS never translates a link-local address into a global one (**D**).

<a id="f-l38-01"></a>
**Figure 38.1**

![The garage's router has three links. The address fe80::1 appears on all three: on the transit link it is the provider's box, while toward the office and toward the body shop it is the router itself. Without the interface, the next hop fe80::1 does not say which link it refers to.](../figure/L38/F-L38-01.svg)

`fe80::1` is a house number that repeats on different streets: to find the house, the router also needs the street, that is, the interface.

Here is the answer to **P-L38-02** too: it is **D**. To deliver a packet to the neighboring router, R1 needs only the neighbor's **MAC address**, and it finds it with Neighbor Discovery, starting from the link-local address. The next hop's address never ends up in the packet: the packet keeps the source and destination addresses of the two ends of the communication, as in IPv4 (L20). A global address on the link is not needed (**A**), NAT has nothing to do with it (**C**), and you do not need a dynamic protocol either (**B**): in fact, OSPFv3 itself uses link-local addresses as next hops (L41).

And the way back? The provider's box must know that the garage's whole prefix is behind R1. Once again, it is the provider that adds the route, on its box, with a link-local next hop:

| Prefix | Next hop |
| --- | --- |
| `2001:db8:4f2a:1000::/56` (the whole delegated prefix, L18) | `fe80::2` (R1), on the LAN interface of the provider's box |

A single line covers the 256 `/64` networks of the delegated prefix (L19): office, garage, storeroom, guest, management, voice, the link `…10f0`, and the body shop `…1060`.

```
R1-GARAGE#show ipv6 route static
IPv6 Routing Table - default - 17 entries
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
       …
S   ::/0 [1/0]
     via FE80::1, GigabitEthernet0/0/0
S   2001:DB8:4F2A:1060::/64 [1/0]
     via 2001:DB8:4F2A:10F0::2
```

The 17 entries are the ones in R1's whole table: for six VLANs (10, 20, 30, 40, 99, 50) and for the link to the body shop, one `C` line and one `L` line each (14), plus `FF00::/8` and the two static routes. The transit link adds no lines: it has only a link-local address.

The route with the link-local next hop is **fully specified**: interface and next hop. The router does no recursive lookup; it only has to find the MAC address of `fe80::1` on G0/0/0.

**Global or link-local, on the link to the body shop?** Both work. On R-BODYSHOP, instead of the route from 38.3, you can write:

```
R-BODYSHOP(config)#ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1
```

| | Global next hop | Link-local next hop |
| --- | --- | --- |
| Command | shorter | needs the interface |
| If the link's prefix changes one day | must be rewritten | stays valid |
| Readability | you see at once which router it points to | you need to know which router has that link-local address |
| Recursive lookup | yes | no |

The technician keeps the global version toward the body shop and the link-local version toward the provider's box, where there is no choice. For the exam, you need to know both. At the end, you save the configuration on both routers, as always.

<a id="q-l38-03"></a>
**Stop and try · Q-L38-03** · *single choice*

On R-BODYSHOP you want the IPv6 default route to R1 with the link-local next hop. Which command do you use?

- **A.** `ipv6 route ::/0 fe80::1`
- **B.** `ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1`
- **C.** `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1`
- **D.** `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::2`

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The interface is missing: IOS rejects the command.
- **B.** G0/0/1 is the body shop's LAN: there, `fe80::1` is R-BODYSHOP itself, not R1.
- **C.** Correct: G0/0/0 is the link to the garage, where R1 has `fe80::1`.
- **D.** `fe80::2` is R-BODYSHOP's own link-local address on that link: the route would point to the router itself.

</details>

> **Common mistake · Whose link-local address?** The command takes the link-local address of the **neighbor**, not yours, and the interface is **yours**, the one you leave from. Before you write the route, look at the neighbor with `show ipv6 neighbors` or, if it is a Cisco device, with `show cdp neighbors detail` (L33), which also shows its IPv6 addresses.

> **Break.** If you need one, stop here. When you start again, explain why `fe80::1` on its own is not enough as a next hop, using the example of R1's three interfaces.

---

<a id="l38_5"></a>
## 38.5 Default, host, and floating routes in IPv6: the winery

**Moretti Winery** (a fictional case) has its main site, the offices, in the village (router R-MAIN) and its wine cellar on a hill, two kilometers away (router R-WINERY). The two sites are connected by a **fiber** link and, as a backup, by a slower **radio bridge**. The company's prefix is `2001:db8:c5::/48`.

| Router | Interface | Address | Toward |
| --- | --- | --- | --- |
| `R-MAIN` | G0/0/0 | `2001:db8:c5:f1::1/64`, `fe80::1` | fiber |
| `R-MAIN` | G0/0/1 | `2001:db8:c5:f2::1/64`, `fe80::1` | radio bridge |
| `R-MAIN` | G0/0/2 | `2001:db8:c5:10::1/64` | office LAN |
| `R-WINERY` | G0/0/0 | `2001:db8:c5:f1::2/64`, `fe80::2` | fiber |
| `R-WINERY` | G0/0/1 | `2001:db8:c5:f2::2/64`, `fe80::2` | radio bridge |
| `R-WINERY` | G0/0/2 | `2001:db8:c5:20::1/64` | cellar LAN |

**Network route with a floating route, at the offices.** The cellar LAN is reached over the fiber; if the fiber goes down, over the radio bridge:

```
R-MAIN(config)#ipv6 route 2001:db8:c5:20::/64 GigabitEthernet0/0/0 2001:db8:c5:f1::2
R-MAIN(config)#ipv6 route 2001:db8:c5:20::/64 GigabitEthernet0/0/1 2001:db8:c5:f2::2 5
```

With a global next hop, the interface is not mandatory: so why write it? Because of the trap in [37.6](L37_statiche_ipv4.md#l37_6). When the fiber is down, if another, wider route contains `…f1::2`, for example one for the whole `2001:db8:c5::/48` toward another router, the main route can stay in the table. The default route `::/0`, on the other hand, normally does not cause this problem: by default, IOS does not use it to look up the next hop of an IPv6 static route. With the interface you do not have to think about it: if G0/0/0 goes down, the route is sure to leave the table.

**Default route with a floating route, at the cellar.** The cellar is a stub network: everything goes through the offices. Here the winery's technician uses link-local addresses. Look closely at the result:

```
R-WINERY(config)#ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1
R-WINERY(config)#ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1 5
```

The **same** next hop, `fe80::1`, in two different routes: it is R-MAIN on the fiber and R-MAIN on the radio bridge. Only the interfaces tell them apart. This case makes it obvious why IOS insists on them.

As in IPv4, the floating route stays out of the table as long as the main route is there:

```
R-WINERY#show ipv6 route static
…
S   ::/0 [1/0]
     via FE80::1, GigabitEthernet0/0/0
```

When the fiber fails and G0/0/0 goes down:

```
R-WINERY#show ipv6 route static
…
S   ::/0 [5/0]
     via FE80::1, GigabitEthernet0/0/1
```

The same limits as in L37 apply: the floating route takes over only if the main route **leaves the table**, that is, if the interface goes down or no line leads to the next hop anymore. And you need floating routes **on both sides**: if R-MAIN did not have its own, it could no longer reply to the cellar once the fiber was down.

**Host route `/128`.** The cellar's cameras send video, nonstop, to the video recorder at the offices, `2001:db8:c5:10::80`. To keep the fiber free for the business software, the video must go over the radio bridge. On R-WINERY, one route for that single address is enough:

```
R-WINERY(config)#ipv6 route 2001:db8:c5:10::80/128 GigabitEthernet0/0/1 2001:db8:c5:f2::1
```

A `/128` is the longest prefix possible, so it beats the default route over the fiber. What about the video recorder's replies to the cameras? If you want them to use the radio bridge too, R-MAIN needs a `/128` for each camera, toward `2001:db8:c5:f2::2`. Otherwise they follow the network route over the fiber: traffic goes out one way and comes back another. It works, and most of the video still stays off the fiber, but anyone looking for a fault needs to know about it.

> **On the exam · How to recognize an IPv6 floating route.** In the configuration: two `ipv6 route` commands with the **same destination** and a number at the end of one of them. In the table you see only one, with its distance in square brackets. But if the two routes have the **same** distance, both enter the table and the router splits the traffic: there is no backup anymore.

<a id="q-l38-04"></a>
**Stop and try · Q-L38-04** · *single choice*

On R-WINERY, after the fiber fails, with which administrative distance does the default route appear in the table, and which interface does it use?

- **A.** `[1/0]`, out G0/0/0.
- **B.** `[5/0]`, out G0/0/1.
- **C.** `[1/0]`, out G0/0/1.
- **D.** `[5/0]`, out G0/0/0.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** This is the main route, which leaves the table when G0/0/0 is down.
- **B.** Correct: the floating route enters with its own distance, 5, toward the radio bridge.
- **C.** The distance does not drop when a route takes over: it stays the one you configured.
- **D.** G0/0/0 is exactly the interface that is down.

</details>

<a id="cg-l38-01"></a>
**Guided case · CG-L38-01** · the routes at the offices

Complete the configuration of Moretti Winery's **R-MAIN**. The offices also have a router to the Internet, on the office LAN, with the address `2001:db8:c5:10::fe`.

1. Route to the cellar LAN over the fiber, with a link-local next hop: `ipv6 route 2001:db8:c5:20::/64 ________________ fe80::2`
2. The same route, as a backup over the radio bridge: `ipv6 route 2001:db8:c5:20::/64 GigabitEthernet0/0/1 ________ ___`
3. Default route to the Internet: `ipv6 route ____ ____________________`
4. Why don't you need the interface in step 3?

<details>
<summary>Feedback</summary>

1. `GigabitEthernet0/0/0`
2. `fe80::2 5`
3. `ipv6 route ::/0 2001:db8:c5:10::fe`
4. Because the next hop is a **global** address: the router looks it up in the table and finds by itself the connected network `2001:db8:c5:10::/64` on G0/0/2. The interface is mandatory only with link-local addresses.

And the way back? The Internet router must know that the cellar is behind R-MAIN: it needs a route to `2001:db8:c5:20::/64` (or to the whole `2001:db8:c5::/48`) via `2001:db8:c5:10::1`.

</details>

---

<a id="l38_6"></a>
## 38.6 Verifying and diagnosing

The tools are the ones from L37, under their IPv6 names:

| What | On IOS | On Windows |
| --- | --- | --- |
| Table | `show ipv6 route`, `show ipv6 route static` | `route print -6` |
| One destination | `show ipv6 route 2001:db8:4f2a:1060::20` | — |
| Neighbors (the “ARP” of IPv6) | `show ipv6 neighbors` | `netsh interface ipv6 show neighbors` |
| Test | `ping 2001:db8:…` (also with `source`) | `ping -6 …` |
| Path | `traceroute 2001:db8:…` | `tracert -6 …` |

<a id="t-l38-02"></a>
**Table 38.2 · T-L38-02** · typical faults with IPv6 static routes

| Symptom | Likely cause | What to look at |
| --- | --- | --- |
| The router rejects the route | link-local next hop without the interface | the error message |
| The route is in the configuration but not in the table | mistyped global next hop, or an interface that is down | `show running-config`, `show ipv6 route static`, `show ipv6 interface brief` |
| The PCs have no global address and the router does not forward | `ipv6 unicast-routing` is missing | `show running-config` |
| Ping works from the router but not from the PCs | the return route is missing on another router | `ping … source …`, the other router's table |
| IPv4 works but IPv6 does not (or the other way around) | the routes are **separate**: an IPv4 route does not apply to IPv6 | `show ip route` and `show ipv6 route` |

<a id="es-l38-01"></a>
**Worked example · ES-L38-01** · the misplaced zero

The next day, Luca calls: after a change made by one of the technician's colleagues, IPv6 no longer works from the body shop, but IPv4 does.

**Step 1. Where does it stop?** From R-BODYSHOP, `ping 2001:db8:4f2a:1010::1` (the office gateway): `% No valid route for destination`. The router itself has no route: the problem is **on** the body shop's router, not beyond it.

**Step 2. The table.**

```
R-BODYSHOP#show ipv6 route static
IPv6 Routing Table - default - 5 entries
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
       …
R-BODYSHOP#
```

No `S` line, and 5 entries instead of 6: the default route is not there.

**Step 3. The configuration.**

```
R-BODYSHOP#show running-config | include ipv6 route
ipv6 route ::/0 2001:DB8:4F2A:10F::1
```

The route is there, but the next hop is `…10F::1`, not `…10F0::1`.

**Step 4. Read the address in full.** The zeros you can leave out in a group are the ones **on the left** (L18). So `10f` is `010f`, not `10f0`:

| As written | In full |
| --- | --- |
| `2001:db8:4f2a:10f::1` | `2001:0db8:4f2a:010f:0000:0000:0000:0001` |
| `2001:db8:4f2a:10f0::1` | `2001:0db8:4f2a:10f0:0000:0000:0000:0001` |

`…010f::1` is not on any network connected to R-BODYSHOP: the recursive lookup fails, and IOS leaves the route **out of the table**. Do not count on a warning: you find out by comparing the configuration with the table. To ask for the reason, use `show ipv6 static detail`.

**Step 5. Fix it.**

```
R-BODYSHOP(config)#no ipv6 route ::/0 2001:db8:4f2a:10f::1
R-BODYSHOP(config)#ipv6 route ::/0 2001:db8:4f2a:10f0::1
```

`show ipv6 route static` shows `S ::/0 [1/0] via 2001:DB8:4F2A:10F0::1` again, and Luca is back on IPv6.

**The reasoning in brief:** if the route is in the configuration but not in the table, the router cannot find the next hop. Read the next hop in full, group by group, and look for the connected network that should contain it.

---

<a id="l38_7"></a>
## 38.7 Lab: IPv6 between the sites

<a id="a-l38-01"></a>
**Activity · A-L38-01** · the garage's IPv6 routes in Packet Tracer

Open your completed lab from L37 (all the IPv4 routes work) and save it as `L38_statiche_ipv6.pkt`. Add `ipv6 unicast-routing` on the three routers and the IPv6 addresses listed here, but **no IPv6 routes**:

- `R1-GARAGE`: G0/0/0 only link-local `fe80::2`; G0/0/1.10 `2001:db8:4f2a:1010::1/64`, `fe80::1`; G0/0/2 `2001:db8:4f2a:10f0::1/64`, `fe80::1`;
- `BOX`: G0/0/0 only link-local `fe80::1`; G0/0/1 `2001:db8:80::1/64` toward `SRV-SUPPLIER` `2001:db8:80::80` (the technician's “test site”);
- `R-BODYSHOP`: as in 38.3;
- `PC-MARTA` `2001:db8:4f2a:1010::175/64` and `PC-LUCA` `2001:db8:4f2a:1060::20/64`, with gateway `fe80::1` (in the lab, the addresses are static).

1. On each router, `show ipv6 interface brief`: G0/0/0 on R1 and on the provider's box shows only an `FE80::` address.
2. From `PC-MARTA`, `ping 2001:db8:80::80`. Write down the message.
3. On R1, type `ipv6 route ::/0 fe80::1` and read the response. Then type the correct form. Check with `show ipv6 route`.
4. Try again from `PC-MARTA`. Then play the provider, and on `BOX` type: `ipv6 route 2001:db8:4f2a:1000::/56 GigabitEthernet0/0/0 fe80::2`. Try once more. If your Packet Tracer rejects the form with the interface and the link-local address, use **plan B**, described after the steps.
5. On R1, add the network route to the body shop with a global next hop; on R-BODYSHOP, the default route with a global next hop. From `PC-MARTA`: `ping` and `tracert` to `2001:db8:4f2a:1060::20`.
6. From `PC-LUCA`, `ping 2001:db8:80::80`.
7. Experiment: on R-BODYSHOP, replace the default route with the link-local version (`no ipv6 route …`, then `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1`). Check that everything still works. Then reproduce the mistake from ES-L38-01 and look at the table. This step is optional: if the link-local form is not accepted, keep the global default route.

**Plan B: the transit link with global addresses.** You need it only if the route with the link-local address is rejected in steps 3 and 4, or if it is in the table but the ping does not get through. Give the transit link the prefix `2001:db8:4f2a::/64`, the same one the real network will use later (L45):

```
R1-GARAGE(config)#interface GigabitEthernet0/0/0
R1-GARAGE(config-if)#ipv6 address 2001:db8:4f2a::2/64
R1-GARAGE(config-if)#exit
R1-GARAGE(config)#ipv6 route ::/0 2001:db8:4f2a::1
```

```
BOX(config)#interface GigabitEthernet0/0/0
BOX(config-if)#ipv6 address 2001:db8:4f2a::1/64
BOX(config-if)#exit
BOX(config)#ipv6 route 2001:db8:4f2a:1000::/56 2001:db8:4f2a::2
```

If you had already entered the routes with the link-local address, remove them with `no ipv6 route …`. The rest of the activity does not change.

<details>
<summary>What to expect</summary>

2. A destination unreachable message from `2001:db8:4f2a:1010::1`, or a timeout, depending on your version of Packet Tracer: R1 has no IPv6 default route.
3. The first command is rejected with a message that asks for the interface (the text may differ from the one in IOS). With the interface, the table shows `S ::/0 [1/0]` and, below it, `via FE80::1, GigabitEthernet0/0/0`. With plan B, the line below is `via 2001:DB8:4F2A::1`.
4. Before the route on the provider's box: `Request timed out.`. It is the return route, again. After it: replies.
5. `ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2` on R1, `ipv6 route ::/0 2001:db8:4f2a:10f0::1` on R-BODYSHOP. The `tracert` shows three hops: `…1010::1`, `…10f0::2`, `…1060::20`.
6. It answers: the `/56` route on the provider's box also covers `…1060::/64`.
7. With the link-local address, everything works as before. With the next hop `…10f::1`, the default route disappears from `show ipv6 route`, even though it stays in the configuration.

If your version of Packet Tracer does not accept `show ipv6 route static`, use `show ipv6 route` and look for the `S` lines.

</details>

<a id="a-l38-02"></a>
**Activity · A-L38-02** · a variant without instructions: the winery

In Packet Tracer, build the Moretti Winery network from 38.5: two ISR4331 routers connected by two cables (the “fiber” and the “radio bridge”), with a PC on each LAN. The two LANs are on the G0/0/2 ports, which are SFP slots: install a GLC-T module in each router while the router is powered off, as in [A-L35-02](L35_primo_router.md#a-l35-02). Configure the addresses, the routes with **global** next hops and no interface, and the floating routes on both sides. Do not add any default route on `R-MAIN`: there is no Internet here.

**Goal:** the two PCs can talk over IPv6; if you unplug the fiber cable, they can still talk, over the radio bridge; when you plug it back in, the traffic returns to the fiber. Check each state with `show ipv6 route static` and with `tracert` to the other PC's IPv6 address. As the PCs' gateway, use the global address of their router, `…:10::1` or `…:20::1`.

**Optional variant.** When everything works, save a copy and rewrite the four routes with **link-local** next hops, as the winery's technician does in 38.5. Before you try, answer this: what extra item does each command need, and why?

<details>
<summary>What to expect</summary>

- `ipv6 unicast-routing` on both routers and, on each interface, the global and link-local addresses from the table in 38.5.
- `R-MAIN`: `ipv6 route 2001:db8:c5:20::/64 2001:db8:c5:f1::2` and `ipv6 route 2001:db8:c5:20::/64 2001:db8:c5:f2::2 5`.
- `R-WINERY`: `ipv6 route ::/0 2001:db8:c5:f1::1` and `ipv6 route ::/0 2001:db8:c5:f2::1 5`.
- Why is the next hop enough here, when in 38.5 `R-MAIN` also had the interface? Because in the lab, once the fiber is down, no line in the table contains `…f1::2` anymore, and the main route leaves. On IOS, by default, it would leave even with a default route `::/0`, which is not used to look up the next hop of an IPv6 static route. The form with interface and next hop is still the safest: it works even if another, wider route contains the next hop.
- The `tracert` from the PC at the cellar to the PC at the offices shows `2001:db8:c5:20::1`, then the office router with the address of the interface that received the packet (`2001:db8:c5:f1::1` over the fiber, `2001:db8:c5:f2::1` over the radio bridge), then the PC.
- **Link-local variant.** You need the interface, because `fe80::2` on its own does not say which cable to look on. On `R-MAIN`: `ipv6 route 2001:db8:c5:20::/64 GigabitEthernet0/0/0 fe80::2` and `ipv6 route 2001:db8:c5:20::/64 GigabitEthernet0/0/1 fe80::2 5`; on `R-WINERY`: `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1` and `ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1 5`. The result is the same. If Packet Tracer rejects these commands, you have not made a mistake: they are correct on IOS; go back to the file with the global next hops.
- If you forget the floating route on R-MAIN, with the fiber unplugged the cellar's packets reach the offices, but the replies have no way back: R-MAIN has no route to `2001:db8:c5:20::/64`.

</details>

<a id="ct-l38-01"></a>
**Your turn · CT-L38-01** · the agency goes IPv6

The Neri real estate agency from CT-L37-01 is turning on IPv6. The agency's prefix is `2001:db8:a9::/48`.

| Router | Interface | IPv6 addresses | Toward |
| --- | --- | --- | --- |
| `R-MAIN` | G0/0/0 | only link-local `fe80::2` | the provider's router, link-local `fe80::1` |
| `R-MAIN` | G0/0/1 | `2001:db8:a9:1::1/64` | main office LAN |
| `R-MAIN` | G0/0/2 | `2001:db8:a9:ff::1/64`, `fe80::1` | link to the branch |
| `R-BRANCH` | G0/0/0 | `2001:db8:a9:ff::2/64`, `fe80::2` | link to the main office |
| `R-BRANCH` | G0/0/1 | `2001:db8:a9:2::1/64` | branch LAN |

Write:

1. the IPv6 static routes on `R-MAIN` (Internet and branch);
2. the IPv6 static route on `R-BRANCH`, in two versions: with a global next hop and with a link-local next hop;
3. which route the provider must add, and toward which next hop.

<details>
<summary>Solution</summary>

1. `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1` (the link to the provider has only link-local addresses, so the interface is mandatory) and `ipv6 route 2001:db8:a9:2::/64 2001:db8:a9:ff::2` (or `ipv6 route 2001:db8:a9:2::/64 GigabitEthernet0/0/2 fe80::2`).
2. Global: `ipv6 route ::/0 2001:db8:a9:ff::1`. Link-local: `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1`.
3. On the provider's router: `2001:db8:a9::/48` toward `fe80::2` (R-MAIN), on its interface facing the agency. A single line covers the main office, the branch, and the link.

**How to know you succeeded:** every link-local next hop has its interface; every route out has its route back; the prefixes are written with a slash.

</details>

---

<a id="l38_8"></a>
## 38.8 Explain it in your own words

<a id="e-l38-01"></a>
**Explain it in your own words · E-L38-01** · *open answer*

Marta's cousin, who has read something about IPv6, claims: “Those `fe80` addresses are fake addresses, they only work inside one room. A serious router should use real addresses.” Answer him in 5–7 lines: what a link-local address is good for as a next hop, and why the command also needs the interface.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that to deliver a packet to the neighboring router, you only need to reach it on the link, and that is exactly what the link-local address is for;
- says that the next hop's address does not travel in the packet: it is used only to find the neighbor's MAC address;
- explains that the same link-local address can repeat on different links, so you must say which one (the interface).

**Example:** “They aren't fake: they work only on that cable, which is exactly what two neighboring routers need. To pass a packet to the router next door, I don't have to be able to call it from anywhere in the world: I only have to find it on that cable and learn its MAC address. And the neighbor's address isn't written in the packet, which keeps its real sender and recipient. But since the same `fe80::1` can exist on several cables, the router also wants to know which port to use. It's like saying ‘number 1’: you have to give the street too.”

</details>

---

<a id="l38_r2"></a>
## Summary

- `ipv6 route <prefix>/<length> {next hop | interface | interface next hop} [distance]`. Default distance **1**. Without `ipv6 unicast-routing`, the router does not forward IPv6 and does not send RAs.
- **Default** `::/0`; **host** `/128`; **network**, a prefix, usually `/64`; **floating**, with a higher distance, out of the table as long as the main route is there.
- **Global** next hop: a recursive route, the router looks up the next hop in the table. **Link-local** next hop: the **interface is mandatory**, because the same link-local address can exist on several links.
- A link between routers can work with **link-local addresses only**: the next hop is used to find the neighbor's MAC address with Neighbor Discovery.
- `show ipv6 route`: two lines per route, addresses in uppercase, no `Gateway of last resort`, no lines for link-local addresses.
- A route whose global next hop cannot be found stays in the configuration and does **not** enter the table: compare the two. Read addresses in full: the zeros left out are the ones on the left.
- IPv4 and IPv6 routes are **independent**: each protocol needs its own, there and back.
- The garage: R1 `::/0` via `fe80::1` on G0/0/0 and `…1060::/64` via `…10f0::2`; R-BODYSHOP `::/0` via `…10f0::1`; the provider's box (configured by the provider) `2001:db8:4f2a:1000::/56` via `fe80::2`.

---

<a id="l38_v"></a>
## 38.9 Lesson quiz

Twelve questions; four of them, marked “review”, go back to L37, L19, L18, and L21. Note how sure you are, then check in section 38.10.

<a id="v-l38-01"></a>
### V-L38-01 · single choice

Which command creates on R1 the IPv6 default route to the provider's box, which has only the link-local address `fe80::1` on the transit link?

- **A.** `ipv6 route ::/0 fe80::1`
- **B.** `ip route ::/0 GigabitEthernet0/0/0 fe80::1`
- **C.** `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1`
- **D.** `ipv6 route ::/128 GigabitEthernet0/0/0 fe80::1`

<a id="v-l38-02"></a>
### V-L38-02 · read an output

```
S   ::/0 [1/0]
     via FE80::1, GigabitEthernet0/0/0
```

Which statement is correct?

- **A.** It is a fully specified route: the router does no recursive lookup.
- **B.** It is a floating route with distance 0.
- **C.** It is a connected route to a link-local neighbor.
- **D.** It is a host route to `FE80::1`.

<a id="v-l38-03"></a>
### V-L38-03 · true or false, with reasons

“To use the link-local address of a neighboring router as the next hop, that router must also have a global address on the link.”

<a id="v-l38-04"></a>
### V-L38-04 · scenario

On a new router, the technician configures the IPv6 addresses on all the interfaces and the static routes, but forgets `ipv6 unicast-routing`. What do you notice on the PCs on the LANs, and what happens to their IPv6 packets to other networks?

<a id="v-l38-05"></a>
### V-L38-05 · calculation

On R1, write a host route to Luca's PC, `2001:db8:4f2a:1060::20`, with R-BODYSHOP's link-local address on the link as the next hop. Do you really need it?

<a id="v-l38-06"></a>
### V-L38-06 · find the mistake

R-WINERY has:

```
ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1
ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1
```

The radio bridge was meant to be only the backup, but monitoring shows that some of the traffic always goes over it, even when the fiber is up. Find the mistake and fix it.

<a id="v-l38-07"></a>
### V-L38-07 · put in order

R1 receives a packet for `2001:db8:4f2a:1060::20` and uses the route `ipv6 route 2001:db8:4f2a:1060::/64 GigabitEthernet0/0/2 fe80::2`. Its neighbor table does not contain `fe80::2` yet. Put the steps in order.

- **A.** R1 sends the frame out G0/0/2 with R-BODYSHOP's MAC address as the destination.
- **B.** R-BODYSHOP replies with a Neighbor Advertisement that contains its MAC address.
- **C.** R1 looks up the destination in the table and finds the route to `fe80::2` on G0/0/2.
- **D.** R1 sends a Neighbor Solicitation for `fe80::2` out G0/0/2.

<a id="v-l38-08"></a>
### V-L38-08 · review L37 · scenario

From Marta's PC, Luca's PC answers over IPv6 but not over IPv4. R1 has both `ip route 192.168.10.128 255.255.255.224 192.168.10.242` and the IPv6 route to `…1060::/64`. What do you check first, and where?

<a id="v-l38-09"></a>
### V-L38-09 · review L19 · calculation

The provider has delegated `2001:db8:4f2a:1000::/56` to the garage. How many `/64` networks does it contain? Of `2001:db8:4f2a:10f0::/64` and `2001:db8:4f2a:1100::/64`, which one is covered by the `/56` route on the provider's box?

<a id="v-l38-10"></a>
### V-L38-10 · review L18 · single choice

What is the expanded form of `2001:db8:4f2a:10f::1`?

- **A.** `2001:0db8:4f2a:10f0:0000:0000:0000:0001`
- **B.** `2001:0db8:4f2a:010f:0000:0000:0000:0001`
- **C.** `2001:db80:4f2a:010f:0000:0000:0000:0001`
- **D.** `2001:0db8:4f2a:010f:0001:0000:0000:0000`

<a id="v-l38-11"></a>
### V-L38-11 · review L21 · single choice

Which Neighbor Discovery message does a router use to ask for the MAC address of an IPv6 neighbor?

- **A.** Router Solicitation.
- **B.** Router Advertisement.
- **C.** ARP Request.
- **D.** Neighbor Solicitation.

<a id="v-l38-12"></a>
### V-L38-12 · open answer

For R-BODYSHOP's default route, the technician chose the global next hop. Give one advantage of this choice and one advantage of the link-local choice. Why was there no choice toward the provider's box?

---

<a id="l38_s"></a>
## 38.10 Explained solutions

<a id="s-v-l38-01"></a>
### Solution V-L38-01

**Correct answer: C.**

- **A.** Link-local next hop without the interface: IOS rejects the command.
- **B.** `ip route` is the IPv4 command.
- **C.** Correct: exit interface and the neighbor's link-local address.
- **D.** `::/128` is a host route to the unspecified address, not the default route `::/0`.

Reread [38.4](#l38_4).

<a id="s-v-l38-02"></a>
### Solution V-L38-02

**Correct answer: A.**

- **A.** Correct: interface and next hop together; the router only has to find the MAC address of `FE80::1` on G0/0/0.
- **B.** `[1/0]` means distance 1, metric 0: it is the main route, not a floating one.
- **C.** The letter is `S`: static.
- **D.** The destination is `::/0`, everything; `FE80::1` is the next hop.

Reread [38.4](#l38_4).

<a id="s-v-l38-03"></a>
### Solution V-L38-03

**False.** The router only needs to find the neighbor's MAC address on the link, and Neighbor Discovery works with the link-local address. The transit link between R1 and the provider's box has **only** link-local addresses. Reread [38.4](#l38_4).

<a id="s-v-l38-04"></a>
### Solution V-L38-04

Without `ipv6 unicast-routing`, the router **does not send RAs**: PCs that use SLAAC receive neither the prefix nor the gateway, and are left with only their link-local address (or with IPv4 only). Even a PC whose IPv6 address and gateway were typed in by hand does not get far: the router **does not forward** other devices' IPv6 packets, even though the routes are configured. The router itself, however, answers pings to its own addresses: that is why this fault is easy to miss. Reread [38.2](#l38_2).

<a id="s-v-l38-05"></a>
### Solution V-L38-05

`ipv6 route 2001:db8:4f2a:1060::20/128 GigabitEthernet0/0/2 fe80::2`. **You do not need it:** the network route to `…1060::/64` already covers Luca's PC, along the same path. A `/128` makes sense when a single address must follow a **different** path, like the winery's video recorder. Reread [38.5](#l38_5).

<a id="s-v-l38-06"></a>
### Solution V-L38-06

The **distance** is missing from the second route. With the same distance (1), both routes enter the table and the router splits the traffic between the fiber and the radio bridge. The fix:

```
no ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1
ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1 5
```

Reread [38.5](#l38_5).

<a id="s-v-l38-07"></a>
### Solution V-L38-07

**Correct order: C, D, B, A.** First the route, then Neighbor Discovery for the MAC address of the next hop (question and answer), and finally the frame. The packet inside the frame keeps the destination `…1060::20`. Reread [38.4](#l38_4).

<a id="s-v-l38-08"></a>
### Solution V-L38-08

IPv4 and IPv6 routes are independent: the fact that IPv6 works tells you nothing about IPv4. On R1, the outbound IPv4 route is there; the first suspect is the **IPv4 return route**: on **R-BODYSHOP**, check `show ip route` and look for the default route `0.0.0.0/0` via `192.168.10.241`. A quick test from R1: `ping 192.168.10.130 source GigabitEthernet0/0/1.10`. Reread [37.4 in L37](L37_statiche_ipv4.md#l37_4) and ES-L37-01.

<a id="s-v-l38-09"></a>
### Solution V-L38-09

From `/56` to `/64` there are 8 bits: **2⁸ = 256** `/64` networks, from `…1000::/64` to `…10ff::/64`. `…10f0::/64` is covered; `…1100::/64` is **not**, because the group `1100` is outside the range `1000`–`10ff`. Reread [19.2 in L19](L19_ipv6_prefissi.md#l19_2).

<a id="s-v-l38-10"></a>
### Solution V-L38-10

**Correct answer: B.**

- **A.** The zeros left out in a group are the ones **on the left**: `10f` becomes `010f`, not `10f0`.
- **B.** Correct.
- **C.** The second group `db8` becomes `0db8`, not `db80`: the same mistake as in A.
- **D.** The `::` replaces the groups of zeros **where it appears**, that is, before the last group `1`.

Reread [18.3 in L18](L18_ipv6.md#l18_3) and ES-L38-01.

<a id="s-v-l38-11"></a>
### Solution V-L38-11

**Correct answer: D.**

- **A.** A host sends a Router Solicitation to ask routers for their advertisements.
- **B.** The Router Advertisement is the router's announcement with the prefix and the gateway.
- **C.** ARP does not exist in IPv6.
- **D.** Correct: the Neighbor Solicitation asks for the MAC address; the answer is a Neighbor Advertisement.

Reread [21.6 in L21](L21_icmp_ping_traceroute.md#l21_6).

<a id="s-v-l38-12"></a>
### Solution V-L38-12

**Global:** the command is shorter and easier to read, and you can ping the next hop even from far away. **Link-local:** it stays valid even if the link's prefix changes, and it needs no global addresses on the link. Toward the provider's box there was no choice because the transit link has **only** link-local addresses: the only possible form is the interface plus `fe80::1`. Reread [38.4](#l38_4).

---

<a id="l38_k"></a>
## 38.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L38-01 | Syntax of an IPv6 static route? | `ipv6 route <prefix>/<length> {next hop \| interface \| interface next hop} [distance]` |
| K-L38-02 | IPv6 default route? IPv6 host route? | `::/0`; `/128` |
| K-L38-03 | What does a router need before it forwards IPv6? | `ipv6 unicast-routing` |
| K-L38-04 | Link-local next hop: what is mandatory? | The exit interface |
| K-L38-05 | Why? | The same link-local address can exist on several links |
| K-L38-06 | Recursive, directly attached, fully specified? | Next hop only; interface only; interface and next hop |
| K-L38-07 | `show ipv6 route` compared with IPv4? | Two lines per route, uppercase, no `Gateway of last resort` |
| K-L38-08 | Route in the configuration but not in the table? | No line leads to the next hop (mistyped?), or an interface is down |
| K-L38-09 | IPv6 floating route? | Same destination, higher distance at the end of the command |

---

<a id="l38_f"></a>
## Lesson sources

- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, chapter *IPv6 Routing: Static Routing* (recursive, directly attached, fully specified, and floating routes) and *Cisco IOS IPv6 Command Reference* (`ipv6 route`, `show ipv6 route`, `ipv6 unicast-routing`).
- Cisco, *Implementing Static Routes for IPv6* (IOS 12.2SR; `show ipv6 static detail` and the reason why a route is not valid): <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/12-2sr/ipv6-12-2sr-book/ip6-stat-routes.html>.
- Cisco, *Local Host Routes Installed in the Routing Table on Cisco IOS and Cisco IOS-XR*, document 116264 (format of `show ipv6 route`: `C`, `L`, and `FF00::/8` lines): <https://www.cisco.com/c/en/us/support/docs/ip/ip-routing/116264-technote-ios-00.html>.
- R. Hinden, S. Deering, *IP Version 6 Addressing Architecture*, RFC 4291, 2006 (link-local addresses, notation).
- S. Kawamura, M. Kawashima, *A Recommendation for IPv6 Address Text Representation*, RFC 5952, 2010 (leading zeros, `::`).
- T. Narten et al., *Neighbor Discovery for IP version 6*, RFC 4861, 2007.
- M. Behringer, E. Vyncke, *Using Only Link-Local Addressing inside an IPv6 Network*, RFC 7404, 2014 (links between routers with link-local addresses only: advantages and limits).
- Cisco Networking Academy, *Packet Tracer* activities 15.6.1 *Configure IPv4 and IPv6 Static and Default Routes* (IPv6 default and floating routes with a global next hop): <https://www.netacad.com/authoring-resources/courses/ff9e491c-49be-4734-803e-a79e6e83dab1/b5144120-5c0a-5da7-85ce-7ead5cb5284e/en-US/assets/15.6.1-packet-tracer---configure-ipv4-and-ipv6-static-and-default-routes.pdf_en-US_e72529fa-40de-4e2d-ab98-28f857b63a76.pdf>; 6.2.4.4 *Configuring IPv6 Static and Default Routes*, copy at the Technical University of Sofia: <https://cisco.tu-sofia.bg/wp-content/uploads/courses/CCNA2/course/files/6.2.4.4%20Packet%20Tracer%20-%20Configuring%20IPv6%20Static%20and%20Default%20Routes%20Instructions.pdf>.
- Cisco Packet Tracer: routes with a link-local next hop; support for `show ipv6 route static`; text of the message for a link-local next hop without the interface. → version to be confirmed.
- Cisco, official exam topics for 200-301 v2.0: objective 3.2.

Moretti Winery and the Neri real estate agency are **fictional** cases. `2001:db8:80::80` is a documentation address used as a “test site”. The exact text of IOS and Windows messages may vary between versions.

---

[← Lesson 37 · IPv4 static routes](L37_statiche_ipv4.md) · [Contents](../README.md#contents) · [Lesson 39 · OSPF: how routers talk to each other →](L39_ospf.md)
