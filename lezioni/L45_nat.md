<a id="l45"></a>
# Lesson 45 · NAT and PAT

*Part VI · Services that make everything work*

| | |
| --- | --- |
| **Time** | About two hours. The natural place for a break is after section 45.5. |
| **You need** | A notebook, and Packet Tracer for the lab in 45.9. |
| **Before this lesson** | [L14 Public, private, and special addresses](L14_indirizzi_speciali.md) (RFC 1918 private addresses), [L22 TCP and UDP](L22_tcp_udp.md) (ports), and [L37 IPv4 static routes](L37_statiche_ipv4.md#l37) (default route). |
| **CCNA v2.0 exam** | 4.3: configuring NAT and PAT on IOS XE routers. |

**By the end of this lesson, you will be able to:**

1. explain **why** private addresses cannot go out to the Internet as they are, and what **NAT** does;
2. use the four names **inside local**, **inside global**, **outside local**, and **outside global** without mixing them up;
3. tell apart **static NAT**, **dynamic NAT** with a pool of addresses, and **PAT** (*overload*), and choose the right one;
4. configure PAT on IOS XE with `ip nat inside`, `ip nat outside`, a **standard ACL** as a selector, and `overload`;
5. verify with `show ip nat translations` and `show ip nat statistics`, and recognize the common mistakes.

---

<a id="l45_1"></a>
## 45.1 Today's problem: the provider's box in bridge mode

Until yesterday, the garage's road to the Internet went through the **provider's box**. `R1-GARAGE` handed it the packets over the small transit link `192.168.10.244/30`, and the box, as it had done since day one (L14), replaced the private addresses with its own public address, `198.51.100.37`.

The technician was never happy with this solution. The garage's real router does not see the public address and does not know who is using the line, and to make it all work the provider had to write routes to the internal networks on the box (L37). That is why the technician liked the change announced a few weeks ago (L44): the box switches to **bridge** mode. From today it is just a modem that passes frames along without looking inside them. The public address moves to `R1-GARAGE`.

The provider has sent the details of the new link: network `198.51.100.36/30`, the garage's address **`198.51.100.37`**, the provider's gateway **`198.51.100.38`**. On Saturday morning, at eight o'clock, the box changes mode. The technician hands you the keyboard: you configure the new address on `G0/0/0` and replace the default route. From the router, the test works right away:

```
R1-GARAGE# ping 203.0.113.80
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 203.0.113.80, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 7/8/10 ms
```

From the office PC, however, nothing: the supplier's website does not open, and pinging `203.0.113.80` gives only “Request timed out.” The PC's gateway answers, the router reaches the Internet, and yet the PC does not.

<a id="l45_p"></a>
### Take a guess

<a id="p-l45-01"></a>
**Take a guess · P-L45-01** · *prediction*

Why does the router reach `203.0.113.80` while the office PC does not?

- **A.** The PC has the wrong gateway.
- **B.** The PC's packets leave with a private source address, and the replies cannot come back.
- **C.** The provider blocks any ping that does not come from the router.
- **D.** The router does not know how to reach the internal networks.

<a id="p-l45-02"></a>
**Take a guess · P-L45-02** · *prediction*

The garage and the body shop have about forty devices that, at certain times, are all online together. The provider has given them **only one** public address. How many public addresses would they need, at minimum, to be online at the same time?

- **A.** One per device: about forty.
- **B.** One per VLAN.
- **C.** Just one is enough.
- **D.** One for every 254 devices.

The answers will come in sections 45.2 and 45.4.

<a id="l45_r"></a>
### What you need to know already

<a id="r-l45-01"></a>
**Quick check · R-L45-01**

What are the three blocks of private addresses? Does an Internet router forward a packet addressed to `192.168.10.175`?

<details>
<summary>Feedback</summary>

`10.0.0.0/8`, `172.16.0.0/12` (from 172.16 to 172.31), and `192.168.0.0/16` (RFC 1918). **No**: no Internet router has a route for private addresses, which are valid only inside a local network. Reread [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

</details>

<a id="r-l45-02"></a>
**Quick check · R-L45-02**

Marta's PC opens three tabs on the same website, and the browser uses one connection for each. Which value tells the three connections apart?

<details>
<summary>Feedback</summary>

The **source port**, a temporary number that the operating system chooses for each connection: the other four values (source and destination IP, destination port, protocol) are the same. Reread [22.2 in L22](L22_tcp_udp.md#l22_2).

</details>

<a id="r-l45-03"></a>
**Quick check · R-L45-03**

Write the command that gives `R1-GARAGE` a default route to `198.51.100.38`.

<details>
<summary>Feedback</summary>

`ip route 0.0.0.0 0.0.0.0 198.51.100.38`, in global configuration mode. Reread [37.3 in L37](L37_statiche_ipv4.md#l37_3).

</details>

---

<a id="l45_2"></a>
## 45.2 What NAT does

Follow the packet from the office PC, `192.168.10.175`, to the supplier's website.

1. The PC sends it to its gateway, `R1-GARAGE`. Source `192.168.10.175`, destination `203.0.113.80`.
2. `R1-GARAGE` checks its routing table, finds the default route, and sends the packet to the provider **just as it is**.
3. The provider may drop it immediately, because many providers reject packets with a private source; or it may forward it, and then the supplier's server receives a request from `192.168.10.175`.
4. The server replies **to `192.168.10.175`**. But on the Internet that number leads nowhere: no router has a route for private addresses, and thousands of other networks use the same address. The reply is lost.

The ping from the router works because the router uses the address of its exit interface, `198.51.100.37`, as the source: a public address, which replies know how to get back to.

Here is the answer to **P-L45-01**: it is **B**. The problem is not on the way out but on the **way back**: a private address cannot serve as a return address on the Internet. The PC's gateway works (**A** is ruled out because the PC reaches the router). The provider has nothing against ping: if it drops the PC's packet, it does so because of the private source, whatever the message is (**C**). And the router knows the internal networks perfectly well: they are connected to its interfaces (**D**).

Someone has to stand on the border between the internal network and the Internet, **replace** the private address with the public one on the way out, **remember** having done so, and put the original address back when the reply arrives. This is **NAT** (*Network Address Translation*). Until now the provider's box did it; from today it is `R1-GARAGE`'s job.

NAT works with a **translation table**:

- on the **way out**, the router changes the **source** (`192.168.10.175` → `198.51.100.37`) and writes the pair in the table;
- on the **way back**, the router looks up the packet's **destination** (`198.51.100.37`) in the table, finds which device it corresponds to, changes it back (`198.51.100.37` → `192.168.10.175`), and then delivers the packet.

The supplier's server will never know that behind `198.51.100.37` there is a PC with a private address.

<a id="f-l45-01"></a>
**Figure 45.1**

![A PC with a private address sends a packet to a server on the Internet. The edge router replaces the private source address with its own public address and records the replacement in a table. When the reply arrives, addressed to the public address, the router checks the table and puts the private address back as the destination.](../figure/L45/F-L45-01.svg)

NAT replaces the source address on the way out and the destination address on the way back, with the help of the translation table.

<a id="q-l45-01"></a>
**Stop and try · Q-L45-01** · *single choice*

A **reply** packet arrives at `R1-GARAGE` from the Internet. What does NAT change?

- **A.** The source address.
- **B.** The destination address.
- **C.** Both.
- **D.** Neither: NAT works only on the way out.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** That is what changes on the **way out**. On the way back, the source is the Internet server, and it must not be touched.
- **B.** Correct: thanks to the table, the public destination becomes the PC's private address again.
- **C.** In our examples NAT translates only one address, the internal device's.
- **D.** Without the translation on the way back, the reply would reach the router and stop there.

</details>

---

<a id="l45_3"></a>
## 45.3 Four names for an address

To talk about NAT, Cisco uses two pairs of words. It pays to learn them now, because they appear in the outputs and on the exam.

- **Inside** and **outside** tell you **whose** address it is: it belongs to a device on the internal network (the office PC) or to an external one (the supplier's server).
- **Local** and **global** tell you **where you are looking from**: how the address appears inside the internal network, or how it appears outside, on the Internet.

<a id="t-l45-01"></a>
**Table 45.1 · T-L45-01** · the four NAT addresses

| Name | Whose | Seen from | In the example in 45.2 |
| --- | --- | --- | --- |
| **Inside local** | internal device | inside | `192.168.10.175` (the PC, private address) |
| **Inside global** | internal device | outside | `198.51.100.37` (the PC as the Internet sees it) |
| **Outside global** | external device | outside | `203.0.113.80` (the server, its real address) |
| **Outside local** | external device | inside | `203.0.113.80` (the server as the PC sees it) |

In almost every case, the **outside local** and the **outside global** are the same: NAT translates the internal device's address and leaves the external one alone. Some configurations translate the external address too, but they are beyond the scope of the exam.

<a id="f-l45-02"></a>
**Figure 45.2**

![A grid with four boxes. Inside local 192.168.10.175 and inside global 198.51.100.37 are the PC seen from inside and from outside; outside local and outside global are both 203.0.113.80, the server seen from inside and from outside.](../figure/L45/F-L45-02.svg)

The four NAT names on a grid: the rows tell you whose address it is, the columns which side you are looking from.

<a id="es-l45-01"></a>
**Worked example · ES-L45-01** · the diagnostic station's four addresses

The diagnostic station (`192.168.10.210`, VLAN 30) downloads updates for the cars' electronic control units from a manufacturer's server, `203.0.113.160`. NAT on `R1-GARAGE` uses `198.51.100.37`.

1. **Whose** address is `192.168.10.210`? It belongs to the station, which is inside: it is an **inside** address. How does it appear inside? Just as it is: **inside local**.
2. How does the station appear **outside**? With the router's address: `198.51.100.37` is the **inside global**.
3. `203.0.113.160` belongs to the server, which is outside: it is the **outside global** (its real address) and, since nobody translates it, also the **outside local**.

**The reasoning in brief:** first ask yourself whose address it is (inside or outside), then which side you are looking from (local or global).

<a id="q-l45-02"></a>
**Stop and try · Q-L45-02** · *single choice*

What does NAT call `198.51.100.37` when it represents the storeroom tablet on the Internet?

- **A.** Inside local
- **B.** Outside local
- **C.** Inside global
- **D.** Outside global

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The inside local is the tablet's private address, the one the internal network sees.
- **B.** Outside refers to devices on the Internet, not to the tablet.
- **C.** Correct: it is the tablet (inside) seen from outside (global).
- **D.** You thought “public = outside”. But the address represents the tablet, so it is inside, even though it is public.

</details>

> **Common mistake · “Global means public, outside means Internet.”** This is often true, but it is not the definition. Inside and outside tell you **whose** address it is; local and global tell you **where you are looking from**. The inside global is public, but it belongs to an internal device.

---

<a id="l45_4"></a>
## 45.4 Three ways to translate: static, dynamic, PAT

NAT comes in three forms.

**Static NAT.** A **fixed** pair, written by hand: an internal address always corresponds to the same public address, in both directions. You need it when someone on the Internet must be able to **reach** an internal device, such as a server: people outside know its public address, and the translation exists even if the server has not sent anything yet. This is the “NAT rule on the edge router” that L14 mentioned for making a server reachable.

**Dynamic NAT.** The router has a **pool** of public addresses and lends them to the internal devices as they go out, **one each**. When the conversation is over, after a period of inactivity, the address goes back to the pool. If more devices want to go out at once than there are addresses, the last ones are left out.

**PAT** (*Port Address Translation*), also called **NAT overload**. All the internal devices go out with **the same** public address, and the router tells them apart by their **ports**. Every connection has a source port (L22); in the table, the router records the pair “internal address and port” ↔ “public address and port”. When the reply arrives at port 51734 of `198.51.100.37`, the router knows which PC and which connection to return it to. If two PCs happen to use the same source port, the router assigns a different, free one to one of them.

Here is the answer to **P-L45-02**: it is **C**. With PAT, **one** public address is enough: connections are told apart by port, and there are tens of thousands of ports for each protocol. This is how the box in your home works, and it is how `R1-GARAGE` will work. You would need one address per device (**A**) with dynamic NAT without overload, or with static NAT. One per VLAN (**B**) and one for every 254 devices (**D**) confuse NAT with subnetting: NAT does not look at networks, it looks at connections.

<a id="t-l45-02"></a>
**Table 45.2 · T-L45-02** · the three forms of NAT

| | Static NAT | Dynamic NAT | PAT (overload) |
| --- | --- | --- | --- |
| Mapping | 1 internal ↔ 1 public, fixed | 1 internal ↔ 1 public, taken from the pool | many internal ↔ 1 public, using ports |
| Who creates it | the administrator, in the configuration | the router, when the device goes out | the router, for every new connection |
| Reachable from outside? | **yes**, always | only while the translation exists | no, unless you add static rules |
| Public addresses needed | one per device you expose | as many as the devices that go out at once | **one** (or a few) |
| Typical use | servers to expose | rare today | offices, homes, almost everywhere |

<a id="f-l45-03"></a>
**Figure 45.3**

![Three PCs with private addresses send requests to the Internet, two to the same server and one to another. The router replaces everyone's source address with the single public address 198.51.100.37 and keeps the source ports; when two PCs use the same port toward the same server, it assigns a different one to the second PC. The replies all arrive at the public address, and the router sorts them by port.](../figure/L45/F-L45-03.svg)

With PAT, three devices go out with the same public address; the router tells them apart by their ports.

<a id="q-l45-03"></a>
**Stop and try · Q-L45-03** · *matching*

Match each need with the most suitable form of NAT.

| Need | Form |
| --- | --- |
| 1. Thirty PCs browse the Internet with a single public address | a. Static NAT |
| 2. An internal web server must always be reachable from the Internet at the same address | b. Dynamic NAT |
| 3. Ten devices, ten public addresses, given out first come, first served | c. PAT |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–b.**

</details>

> **In the real world · CGNAT, the provider's NAT.** Public IPv4 addresses are scarce (L14), and many providers do not give one to every home customer: they give the customer an address from the shared space `100.64.0.0/10` and apply a **second** NAT inside their own network. This is **CGNAT** (*Carrier-Grade NAT*), and it puts thousands of customers behind a few public addresses. The garage is not in this situation: it has a public address **of its own**, `198.51.100.37`, and that is exactly what it needs. Behind CGNAT, nobody on the Internet could reach the garage's network, and the VPN with the body shop (L59) would be much more complicated.

---

<a id="l45_5"></a>
## 45.5 Configuring PAT on IOS XE

Configuring NAT on a Cisco router takes **three** things:

1. say which interfaces are **inside** and which one is **outside**;
2. say **who** gets translated: you do this with an **ACL**;
3. write the **rule** that ties the two together: “when the addresses chosen by the ACL go out, they take the address of the outside interface, with ports”.

### Inside and outside

On the interface toward the provider you type `ip nat outside`; on every interface toward the internal networks, `ip nat inside`. On `R1-GARAGE`, the internal networks are the subinterfaces of the trunk to `SW1-OFFICE` (L36), one per VLAN. You already changed the address of `G0/0/0` and the default route at eight o'clock (45.1): they appear here so that you can see the complete configuration in one place.

```
R1-GARAGE(config)# interface GigabitEthernet0/0/0
R1-GARAGE(config-if)# description WAN to the provider (box in bridge mode)
R1-GARAGE(config-if)# ip address 198.51.100.37 255.255.255.252
R1-GARAGE(config-if)# ip nat outside
R1-GARAGE(config-if)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/1.10
R1-GARAGE(config-subif)# ip nat inside
R1-GARAGE(config-subif)# interface GigabitEthernet0/0/1.20
R1-GARAGE(config-subif)# ip nat inside
R1-GARAGE(config-subif)# interface GigabitEthernet0/0/1.30
R1-GARAGE(config-subif)# ip nat inside
R1-GARAGE(config-subif)# interface GigabitEthernet0/0/1.40
R1-GARAGE(config-subif)# ip nat inside
R1-GARAGE(config-subif)# interface GigabitEthernet0/0/1.50
R1-GARAGE(config-subif)# ip nat inside
R1-GARAGE(config-subif)# interface GigabitEthernet0/0/1.60
R1-GARAGE(config-subif)# ip nat inside
R1-GARAGE(config-subif)# interface GigabitEthernet0/0/1.99
R1-GARAGE(config-subif)# ip nat inside
R1-GARAGE(config-subif)# exit
R1-GARAGE(config)# no ip route 0.0.0.0 0.0.0.0 192.168.10.246
R1-GARAGE(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.38
```

The last two lines remove the old default route to the provider's box and add the one to the provider: without a route to the Internet, NAT has nothing to translate, because the router would not know where to send the packets. The transit network `192.168.10.244/30` is free from today. You don't have to tell the body shop anything: R1 advertises a default route to it with OSPF (L39), and `default-information originate` works for the new one too.

Before you retire an address, always ask yourself **who is still using it**. `192.168.10.246` was also the DNS server for the whole garage and the body shop: if in L44 you had not switched the DHCP pools and the two devices configured by hand (the diagnostic station and Luca's PC) to `R1-GARAGE`, from today those devices could no longer resolve any names.

**What about `R2-GARAGE`?** It does nothing toward the Internet, and it gets no NAT commands. The WAN arrives at a single port, R1's `G0/0/0`, and R2 has no Internet connection of its own (L42). As long as R1 is alive, it is the active router of the HSRP groups, and all the traffic to the Internet goes through it; if R1 stops, R2 keeps the traffic **between the VLANs** going, but the Internet stays down, with or without NAT. A backup connection would need a second line ([70.11](L70_bgp.md#l70_11)).

### Who gets translated: the standard ACL as a selector

An **ACL** (*Access Control List*) is a list of numbered lines that **describe** packets. ACLs are used mostly to filter traffic, and you will study them properly in L55. Here we use the simplest type, the **standard** ACL, only as a **selector**: each line says “the source addresses in this range”.

You write a range with an address and a **wildcard mask**, which reads the opposite way from a subnet mask: **0** means “this bit must match”, **1** means “this bit can be anything”. For a whole block, the wildcard mask is the subnet mask “flipped”: a /24 (`255.255.255.0`) becomes `0.0.0.255`, a /26 (`255.255.255.192`) becomes `0.0.0.63`.

Marta has decided one thing: the parking lot **cameras** (VLAN 60, `192.168.11.64/27`) record on the internal video recorder and must not go out to the Internet. Voice (VLAN 50, `192.168.11.0/26`) may, because the phone system is hosted by a supplier. Here is the selector:

```
R1-GARAGE(config)# access-list 1 remark Networks that go out to the Internet with PAT
R1-GARAGE(config)# access-list 1 permit 192.168.10.0 0.0.0.255
R1-GARAGE(config)# access-list 1 permit 192.168.11.0 0.0.0.63
```

- The first permit line selects all of `192.168.10.0`–`192.168.10.255`: office, storeroom, workshop floor, guests, management, and the body shop too (`192.168.10.128/27`).
- The second selects `192.168.11.0`–`192.168.11.63`: voice. The cameras, from `.64` up, match no line.
- Every ACL ends with an invisible **implicit “deny everything else”**: an address that matches no line is “not selected”.

### The rule

```
R1-GARAGE(config)# ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
```

Read it from left to right: “translate the **source** of the packets that arrive from **inside** (`inside source`), if ACL **1** selects them, using the address of **interface** `G0/0/0`, and **share it** by means of ports (`overload`)”. Naming the interface instead of writing the address has an advantage: if one day the provider changes the public address, the rule keeps working.

Without the word `overload`, the same rule would be dynamic NAT with a pool of **a single** address: the first PC would get out, and all the others would be stuck until its translation expired. (With the `interface` form, Packet Tracer adds `overload` by itself, and this can happen on a real router too; always type it anyway, and check it in the configuration. With a pool, on the other hand, nothing adds it for you.)

> **Common mistake · The NAT ACL is not a filter.** A packet that the ACL does not select is **not dropped**: it is simply not translated, and it leaves with its private address. So the only reason the cameras cannot use the Internet is that the replies cannot come back. If Marta wants their packets not to leave at all, she needs an ACL that **filters** on the interface, and that is the job of L55 and L56.

> **Common mistake · A subnet mask in place of the wildcard mask.** `access-list 1 permit 192.168.10.0 255.255.255.0` does not select the network `192.168.10.0/24`: with that wildcard mask, the first three octets can be anything and the last one must be `0`. It selects only addresses that end in `.0`, which means almost no real device. The router accepts the line without complaining, and NAT simply translates nobody.

> **Under the hood · First the route, then the translation.** For a packet going from inside to outside, the router first **routes** (it chooses the exit interface with the routing table, using the destination) and then **translates** the source. For a packet arriving from outside, it first **translates** the destination and then routes it toward the inside. That is why the NAT ACL describes the **private** addresses (inside local), and why a missing default route blocks everything even when NAT is perfect.

<a id="q-l45-04"></a>
**Stop and try · Q-L45-04** · *multiple choice (more than one correct answer)*

Which elements **must appear** in the router's configuration for PAT on the interface to work? Select all the correct answers.

- **A.** `ip nat inside` on the interfaces toward the internal networks.
- **B.** `ip nat outside` on the interface toward the provider.
- **C.** A pool of addresses created with `ip nat pool`.
- **D.** An ACL that selects the internal addresses to translate.
- **E.** The word `overload` in the rule.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D, E.**

- **A.** Correct: without it, the router does not treat the PCs' packets as coming “from inside”.
- **B.** Correct: without it, the router does not know where the border with the outside is.
- **C.** A pool is for **dynamic** NAT. PAT on the interface uses the interface's address, with no pool.
- **D.** Correct: the rule refers to the ACL (`list 1`).
- **E.** Correct: it is the word that turns the rule into PAT. Without it, the address would not be shared and only one device at a time would get out (if your version adds it by itself, you will still find it in the configuration).

</details>

> **Break.** If you need to, stop here. When you come back, write the three parts of the PAT configuration from memory, and explain in one sentence what the word `overload` does.

---

<a id="l45_6"></a>
## 45.6 Verifying: the translation table

Once PAT is configured, the office PC opens the supplier's website on the first try. The technician asks you to show the proof, and you open the translation table.

```
R1-GARAGE# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
tcp  198.51.100.37:51734   192.168.10.175:51734  203.0.113.80:443      203.0.113.80:443
tcp  198.51.100.37:51735   192.168.10.175:51735  203.0.113.80:443      203.0.113.80:443
icmp 198.51.100.37:1       192.168.10.175:1      203.0.113.80:1        203.0.113.80:1
udp  198.51.100.37:50211   192.168.10.176:50211  203.0.113.200:443     203.0.113.200:443
tcp  198.51.100.37:1024    192.168.10.177:51734  203.0.113.80:443      203.0.113.80:443
Total number of translations: 5
```

Here is how to read it, line by line:

- the **Pro** column gives the protocol; the other four are the four names from 45.3, in the order inside global, inside local, outside local, outside global, each with its port;
- the first two lines are two browser tabs on PC `.175`, connected to the supplier's website on port 443: the **inside global** is always `198.51.100.37`, and the router has **kept** the original source ports;
- the `icmp` line is the PC's ping: ICMP has no ports, so in their place the router uses the echo message's **identifier**, which here is 1;
- the `udp` line toward port 443 is the browser on PC `.176` opening the garage's website with HTTP/3, over UDP (remember QUIC in L22?);
- the last line is the most interesting one: PC `.177` chose source port 51734, the same one that `.175` was already using toward the same server. Two translations of `198.51.100.37:51734` toward `203.0.113.80:443` would be impossible to tell apart, so the router gave `.177` a different, free port, **1024**. This is the case in Figure 45.3. The exact number it chooses depends on the software version.

The second command gives you the overall picture:

```
R1-GARAGE# show ip nat statistics
Total active translations: 5 (0 static, 5 dynamic; 5 extended)
Outside interfaces:
  GigabitEthernet0/0/0
Inside interfaces:
  GigabitEthernet0/0/1.10, GigabitEthernet0/0/1.20, GigabitEthernet0/0/1.30
  GigabitEthernet0/0/1.40, GigabitEthernet0/0/1.50, GigabitEthernet0/0/1.60
  GigabitEthernet0/0/1.99
…
Expired translations: 37
Dynamic mappings:
-- Inside Source
[Id: 1] access-list 1 interface GigabitEthernet0/0/0 refcount 5
…
```

- **Total active translations:** how many entries there are now; *extended* means “with ports”, like those of PAT.
- **Outside / Inside interfaces:** this is the first thing to check when NAT does not work. An interface missing from here is an interface without `ip nat inside` or `ip nat outside`.
- **Dynamic mappings:** the rule, with the ACL and the interface; *refcount* counts the translations that are using it.
- The final lines, which we have cut here with `…`, count the packets dropped for various reasons and change a lot between versions.

Dynamic translations **expire** by themselves after a period of inactivity: a few minutes for UDP, longer for an open TCP connection (the default values depend on the version). To empty the table right away, for example after changing the rule, there is this command:

```
R1-GARAGE# clear ip nat translation *
```

It clears all the **dynamic** translations (the static ones stay, because they are part of the configuration). Connections in progress may be interrupted, and then the devices will have to open them again: during working hours, warn people first.

> **On the exam.** Being able to read `show ip nat translations` is the heart of objective 4.3. Remember the order of the columns (inside global comes **before** inside local) and that with PAT the inside global is repeated on every line, with different ports. Packet Tracer shows the same table, but its `show ip nat statistics` is shorter, and the ports it chooses may differ from those of a real router.

<a id="q-l45-05"></a>
**Stop and try · Q-L45-05** · *read an output*

In this line, what is the device's **private** address, and at which port of the router will the server's reply arrive?

```
tcp  198.51.100.37:1031   192.168.10.201:49170  203.0.113.80:443      203.0.113.80:443
```

<details>
<summary>Feedback</summary>

The private address is the **inside local**, the **second** column: `192.168.10.201` (the storeroom's label printer), port 49170. The server saw the connection come from `198.51.100.37:1031`, so the reply will arrive at port **1031** of the public address; the router will translate it to `192.168.10.201:49170`. If you looked for the private address in the first column, remember: the output puts the inside global first.

</details>

---

<a id="l45_7"></a>
## 45.7 Static and dynamic NAT: the medical lab

The garage uses only PAT, but on the exam, and on the job, you will come across the other two forms as well. Let's look at them in a separate case.

**Bruni Medical Lab** has an internal network, `10.1.1.0/24`, and a router, `RT-BRUNI`. The provider has assigned it a small block of public addresses, `203.0.113.64/29`: six usable addresses, from `.65` to `.70`.

<a id="t-l45-03"></a>
**Table 45.3 · T-L45-03** · the lab's public addresses

| Address | Use |
| --- | --- |
| `203.0.113.65` | the provider's router (gateway) |
| `203.0.113.66` | `RT-BRUNI`, interface `G0/0/0` |
| `203.0.113.67` | **static** NAT for the test results server `10.1.1.20` |
| `203.0.113.68`–`203.0.113.70` | pool for the PCs' **dynamic** NAT (three addresses) |

Doctors outside the lab must be able to open the test results website: this needs a fixed public address, so **static NAT**. For the PCs, the owner wanted dynamic NAT, “so that everyone has their own address”.

```
RT-BRUNI(config)# interface GigabitEthernet0/0/0
RT-BRUNI(config-if)# ip nat outside
RT-BRUNI(config-if)# interface GigabitEthernet0/0/1
RT-BRUNI(config-if)# ip nat inside
RT-BRUNI(config-if)# exit
RT-BRUNI(config)# ip nat inside source static 10.1.1.20 203.0.113.67
RT-BRUNI(config)# access-list 10 permit 10.1.1.0 0.0.0.255
RT-BRUNI(config)# ip nat pool BRUNI 203.0.113.68 203.0.113.70 netmask 255.255.255.248
RT-BRUNI(config)# ip nat inside source list 10 pool BRUNI
```

- `ip nat inside source static 10.1.1.20 203.0.113.67` ties the server to its public address permanently. It needs no ACL: the pair is written out in full. The addresses from `.67` to `.70` are not on any interface, but they belong to the network between the two routers: when the provider's router looks for them with ARP (L20), `RT-BRUNI` answers.
- `ip nat pool BRUNI 203.0.113.68 203.0.113.70 netmask 255.255.255.248` creates the pool: first address, last address, and the mask of the network they belong to (instead of `netmask` you can write `prefix-length 29`).
- `ip nat inside source list 10 pool BRUNI` is the dynamic rule: whoever ACL 10 selects takes an address from the pool. There is no `overload`.

The server `10.1.1.20` is also inside the network that ACL 10 selects: the static translation applies to it, because static takes precedence. Cisco still recommends avoiding the overlap by excluding that address from the ACL (a `deny host 10.1.1.20` above the `permit`): here we keep the ACL short for simplicity. If you add the static rule when dynamic NAT is already running, also clear that address's old dynamic translations.

Monday morning: three PCs are already at work, and the fourth cannot open any website. The table and the statistics explain why.

```
RT-BRUNI# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
---  203.0.113.67          10.1.1.20             ---                   ---
---  203.0.113.68          10.1.1.101            ---                   ---
---  203.0.113.69          10.1.1.102            ---                   ---
---  203.0.113.70          10.1.1.103            ---                   ---
…
RT-BRUNI# show ip nat statistics
Total active translations: 4 (1 static, 3 dynamic; 0 extended)
…
Dynamic mappings:
-- Inside Source
[Id: 1] access-list 10 pool BRUNI refcount 3
 pool BRUNI: id 1, netmask 255.255.255.248
        start 203.0.113.68 end 203.0.113.70
        type generic, total addresses 3, allocated 3 (100%), misses 6
…
```

- The lines with `---` in the protocol column and in the “outside” columns are **simple** translations: just address ↔ address, with no ports. The first one is the static one, always present; the other three are the PCs that have taken an address from the pool. Depending on the version, lines with ports for the individual connections may also appear next to these.
- `allocated 3 (100%)`: the pool is **exhausted**. `misses 6`: six times a PC asked for an address and did not get one. That is the fourth PC.

There are two ways out: give the pool more addresses (which the lab does not have), or add `overload`, so that the three addresses in the pool are shared by means of ports. To change the rule, you have to remove the old one; if the router refuses because the rule is in use, empty the table first:

```
RT-BRUNI# clear ip nat translation *
RT-BRUNI# configure terminal
RT-BRUNI(config)# no ip nat inside source list 10 pool BRUNI
RT-BRUNI(config)# ip nat inside source list 10 pool BRUNI overload
```

> **In the real world · Port forwarding.** With a single public address, you can also expose **just one port**: `ip nat inside source static tcp 10.1.1.20 443 203.0.113.66 443` sends the internal server only what arrives at port 443 of the public address, and leaves the other ports free for PAT. This is static NAT with ports, which home modem-routers call *port forwarding*. But exposing a service means exposing it to the whole Internet: at the garage, Marta will reach the shop software from home with a VPN (L59), not like this.

<a id="cg-l45-01"></a>
**Guided case · CG-L45-01** · the same configuration at another site

Bruni Medical Lab opens a blood test center with the internal network `10.2.2.0/24`, the router `RT-BLOODTEST` (inside `G0/0/1`, toward the provider `G0/0/0`), and the public block `198.51.100.80/29`, usable from `.81` to `.86`. The provider's gateway is `.81`, the router has `.82`, the booking server `10.2.2.15` must be exposed as `.83`, and the PCs go out **with PAT** on the pool `.84`–`.86`. Fill in the blanks.

```
RT-BLOODTEST(config)# interface GigabitEthernet0/0/0
RT-BLOODTEST(config-if)# ip nat ________
RT-BLOODTEST(config-if)# interface GigabitEthernet0/0/1
RT-BLOODTEST(config-if)# ip nat ________
RT-BLOODTEST(config-if)# exit
RT-BLOODTEST(config)# ip nat inside source static ________ ________
RT-BLOODTEST(config)# access-list 20 permit 10.2.2.0 ________
RT-BLOODTEST(config)# ip nat pool BLOODTEST ________ ________ netmask ________
RT-BLOODTEST(config)# ip nat inside source list 20 pool BLOODTEST ________
```

<details>
<summary>Feedback</summary>

```
RT-BLOODTEST(config)# interface GigabitEthernet0/0/0
RT-BLOODTEST(config-if)# ip nat outside
RT-BLOODTEST(config-if)# interface GigabitEthernet0/0/1
RT-BLOODTEST(config-if)# ip nat inside
RT-BLOODTEST(config-if)# exit
RT-BLOODTEST(config)# ip nat inside source static 10.2.2.15 198.51.100.83
RT-BLOODTEST(config)# access-list 20 permit 10.2.2.0 0.0.0.255
RT-BLOODTEST(config)# ip nat pool BLOODTEST 198.51.100.84 198.51.100.86 netmask 255.255.255.248
RT-BLOODTEST(config)# ip nat inside source list 20 pool BLOODTEST overload
```

Checks: in the static rule, the internal address comes **first**, then the public one; the wildcard mask of a /24 is `0.0.0.255`; the pool's mask is that of the /29 block, `255.255.255.248`; `overload` turns dynamic NAT into PAT on the pool.

</details>

---

<a id="l45_8"></a>
## 45.8 When NAT does not work

On Monday morning the phone rings at 8:10. It is Luca, from the body shop: “The Internet isn't working here. The garage's shop software works, but websites don't.” At the garage, meanwhile, everything works.

Before you read the solution, look at the configuration you wrote on Saturday in 45.5 and at the list of interfaces in `show ip nat statistics` in 45.6. Is anything missing?

<a id="ct-l45-01"></a>
**Your turn · CT-L45-01** · the body shop without Internet

The body shop (`192.168.10.128/27`) is connected to `R1-GARAGE` on interface `G0/0/2`, over the provider's point-to-point link (L37). The shop server `192.168.10.170` is reachable; the Internet is not. ACL 1 is the one from 45.5. Find the cause, write the fix, and name a command to verify it.

<details>
<summary>Solution</summary>

ACL 1 already selects the body shop (`192.168.10.0 0.0.0.255` includes `192.168.10.128`–`.159`), and the default route is there. But on Saturday you typed `ip nat inside` only on the trunk's subinterfaces: **`G0/0/2` is not an inside interface**, and the *Inside interfaces* list in 45.6 already confirmed it. The body shop's packets enter through an interface that NAT does not consider “inside”, so they leave **without translation**, with their private source, and the replies do not come back. The shop software works because its traffic is internal, and NAT does not touch it.

```
R1-GARAGE(config)# interface GigabitEthernet0/0/2
R1-GARAGE(config-if)# ip nat inside
```

To verify: `show ip nat statistics` must list `GigabitEthernet0/0/2` among the *Inside interfaces*; then, while Luca opens a website, `show ip nat translations` must show lines with an inside local from the body shop, for example `192.168.10.130`, Luca's PC.

</details>

There are only a few reasons why NAT fails, and it is best to check them always in the same order.

<a id="t-l45-04"></a>
**Table 45.4 · T-L45-04** · common NAT mistakes and how to spot them

| Mistake | Symptom | Where you see it |
| --- | --- | --- |
| `ip nat inside` missing on an internal interface | that one internal network cannot get out, while the others can | *Inside interfaces* in `show ip nat statistics` |
| `ip nat inside` and `ip nat outside` swapped | nobody gets out | the two lists in `show ip nat statistics` |
| ACL that does not select the right addresses (wrong wildcard mask, forgotten network) | some devices get out, others do not; no lines in the table for them | `show access-lists` and `show running-config` |
| `overload` forgotten | only as many devices get out at once as there are public addresses: with just the interface's address, one at a time | `show running-config \| include ip nat` |
| pool exhausted in dynamic NAT | the first devices get out, the last ones do not | `allocated … (100%)` and `misses` in `show ip nat statistics` |
| default route missing or wrong | nobody gets out, and the table stays empty | `show ip route` |
| rule changed while old translations are still active | “mixed” behavior for a few minutes | `show ip nat translations`; then `clear ip nat translation *` |

> **In the real world · IPv6 without NAT.** From today `R1-GARAGE` also has the WAN's IPv6 address, `2001:db8:4f2a::2/64`, and the provider answers at `2001:db8:4f2a::1`. The default route from L38, which went through the link-local address of the provider's box, must be replaced just like the IPv4 one: first the address, with `ipv6 address 2001:db8:4f2a::2/64` on `G0/0/0`, then `no ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1` and `ipv6 route ::/0 2001:db8:4f2a::1`. The provider, for its part, now sends R1 the garage's whole prefix. For IPv6 **there is no translation**: every device at the garage already has a global address from the prefix `2001:db8:4f2a:1000::/56` (L19), and the packets go out and come back with their real addresses. IPv4 NAT was born because addresses are scarce, and in IPv6 they are not. The protection that NAT gave “by accident” (internal devices cannot be reached from outside) comes, in IPv6, from a real filter, on the router or on a firewall: you will see it in Part VIII. Translation mechanisms for IPv6 do exist (for example NAT64, which lets IPv6-only networks talk to IPv4-only servers), but they are beyond the scope of the exam.

---

<a id="l45_9"></a>
## 45.9 Lab: PAT at the garage

<a id="a-l45-01"></a>
**Activity · A-L45-01** · configure and verify PAT

Build this network and save it as `L45_nat.pkt`, with the addresses configured and without NAT. The topology is simpler than the real garage: instead of the trunk with subinterfaces, `R1-GARAGE` (an ISR4331) has only the office network on `G0/0/1`, `192.168.10.161/27`, with a switch and two PCs, `PC-OFFICE1` (`192.168.10.175`) and `PC-OFFICE2` (`192.168.10.176`), gateway `.161`. On `G0/0/0` it has `198.51.100.37/30`, connected to the router `PROVIDER` (`198.51.100.38`), and behind that is the server `SUPPLIER-SITE`, `203.0.113.80`, with its web service turned on. The `PROVIDER` router has **no** routes to the private networks, just like a real Internet router.

1. From the CLI of `R1-GARAGE`, run `ping 203.0.113.80` (the default route is missing from the file on purpose). Then add it, `ip route 0.0.0.0 0.0.0.0 198.51.100.38`, and repeat.
2. From the *Command Prompt* of `PC-OFFICE1`, run the same ping. Write down the two results: the router's and the PC's.
3. Configure PAT: `ip nat outside` on `G0/0/0`, `ip nat inside` on `G0/0/1`, `access-list 1 permit 192.168.10.160 0.0.0.31`, and the rule `ip nat inside source list 1 interface GigabitEthernet0/0/0 overload`.
4. Repeat the ping from `PC-OFFICE1`. Then, from both PCs, open `http://203.0.113.80` in the *Web Browser* on the *Desktop* tab.
5. Right after that, on `R1-GARAGE`: `show ip nat translations` and `show ip nat statistics`.
6. `clear ip nat translation *`, then `show ip nat translations` again.
7. Save under another name, `L45_nat_fatto.pkt`, so that the starting file stays clean.

<details>
<summary>What to expect</summary>

1. Without the route, no reply: `R1-GARAGE` does not know where to send the packet. With the route, the ping from the router works.
2. From the PC, on the other hand, nothing: this is the problem from 45.1. The road to the Internet is there, but the packets leave with the source `192.168.10.175`, and `PROVIDER` does not know how to send the reply back. In *Simulation* mode you can watch the request reach the server and the reply stop at `PROVIDER`.
3. No messages: configuring NAT does not produce any notices.
4. The ping gets replies (the first one may be lost because of ARP), and the page opens from both PCs.
5. `tcp` lines with inside global `198.51.100.37` for both PCs, and outside `203.0.113.80:80`; for the ping from `PC-OFFICE1`, `icmp` lines with the identifier in place of the port. Packet Tracer chooses ports in its own way: the PCs' ports may be numbers just above 1023, and the table does not have the final line with the total. The statistics are shorter than those in 45.6, but they do list the inside and outside interfaces.
6. The table is empty (or a few lines come back right away, if a PC is still communicating). The `icmp` lines disappear by themselves anyway after about a minute.

If in Packet Tracer the PC does not get out right after step 3 and the configuration is correct, save on the router and in the file, then close and reopen it: sometimes the simulator's NAT behaves properly only after that. If the PC still does not get out, check the two lists of interfaces in `show ip nat statistics` and the ACL's wildcard mask: `0.0.0.31` for a /27.

</details>

<a id="a-l45-02"></a>
**Activity · A-L45-02** · variation without instructions: Bruni Medical Lab

Build the network from 45.7 and save it as `L45_nat_bruni.pkt`, with `RT-BRUNI`, the test results server `10.1.1.20`, four PCs from `10.1.1.101` to `10.1.1.104`, the provider's router `203.0.113.65` and, behind it, the PC `DOCTOR`, `198.51.100.77`. Configure the addresses and, on `RT-BRUNI`, the default route `ip route 0.0.0.0 0.0.0.0 203.0.113.65`; the provider's router has no route to `10.1.1.0/24`. Stop before you configure NAT.

Goals, with no guided steps:

1. `DOCTOR` opens `http://203.0.113.67` and sees the test results server's page;
2. the PCs go out with dynamic NAT on the pool `203.0.113.68`–`203.0.113.70`; verify that the fourth PC is left out, and find the proof in the statistics;
3. turn dynamic NAT into PAT on the pool and verify that all four get out.

<details>
<summary>What to expect</summary>

1. With static NAT alone, `DOCTOR` reaches the server; `show ip nat translations` shows the fixed line `203.0.113.67 ↔ 10.1.1.20` and, during the visit, a `tcp` line with outside `198.51.100.77`.
   In Packet Tracer the lines may show port numbers **even without PAT**, both here and in step 2. On real IOS, for a static or dynamic translation that changes only the address, the line that ties inside local to inside global has no ports.
2. After the traffic from the first three PCs, the fourth does not get out; the statistics show the pool at 100%. Packet Tracer may not show the `misses` counter, but the practical proof is enough: the table contains only the pool's three addresses, and the fourth PC does not get out.
3. After `clear ip nat translation *` and the rule with `overload`, all four get out; the lines become `tcp`/`icmp` with ports, all with addresses from the pool.

The complete configuration is the one in 45.7. If `DOCTOR` cannot see the server, check that `ip nat outside` is on `G0/0/0` and that the order in the static rule is “internal, then public”.

</details>

---

<a id="l45_10"></a>
## 45.10 Explain it in your own words

<a id="e-l45-01"></a>
**Explain it in your own words · E-L45-01** · *open answer*

Marta asks you: “The provider's box used to do it, and now the router does: but what exactly does this PAT do? And how does it avoid mixing up the computers?” Answer in 5–7 lines, using the words public address, port, and table.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the internal devices have addresses that are valid only inside, and that outside they all appear with the single **public address**;
- explains that the router tells conversations apart by their **port** number;
- explains the **table** where the router writes down who sent what, so that it can deliver the replies.

**Example:** “Our computers have ‘home’ addresses that are not valid outside. When a computer goes on the Internet, the router replaces the sender with the only public address the provider gave us, like an office phone system that shows the same number for every outgoing call. To avoid mixing things up, it gives each conversation a different extension number, the port, and writes down in a table who started it. When the reply arrives, it looks at the number, checks the table, and passes the reply to the right computer.”

</details>

---

<a id="l45_r2"></a>
## Summary

- **Private** addresses cannot serve as return addresses on the Internet. **NAT** on the edge router replaces the source on the way out and the destination on the way back, and keeps a **translation table**.
- **Inside/outside** = whose address it is; **local/global** = which side you are looking from. Inside local = the device's private address; inside global = how the Internet sees the device; outside local and outside global are usually the same.
- **Static NAT:** a fixed pair, to expose a server (`ip nat inside source static <internal> <public>`). **Dynamic:** a pool of addresses, one each (`ip nat pool` + `ip nat inside source list … pool …`). **PAT/overload:** everyone on one address, told apart by ports.
- Configuring PAT: `ip nat inside` / `ip nat outside` on the interfaces, a **standard ACL** as a selector (wildcard mask: 0 = must match, 1 = anything; implicit “deny all”), `ip nat inside source list 1 interface G0/0/0 overload`. You also need the default route.
- The NAT ACL **selects**, it does not filter: what is not selected leaves without translation.
- Verifying: `show ip nat translations` (inside global, inside local, outside local, outside global, with ports), `show ip nat statistics` (interfaces, rules, pool), `clear ip nat translation *` (only the dynamic ones).
- **CGNAT:** the provider's NAT, with the space `100.64.0.0/10`. **IPv6:** no NAT, global addresses and real filters.

---

<a id="l45_v"></a>
## 45.11 Lesson quiz

Twelve questions; the last four review L14, L22, L37, and L20. Write down how sure you are, then check your answers in section 45.12.

<a id="v-l45-01"></a>
### V-L45-01 · single choice

What is the **inside local**?

- **A.** The public address that an internal device uses to go out to the Internet.
- **B.** The address of the router's `ip nat inside` interface.
- **C.** The address of an Internet server as seen from the internal network.
- **D.** The address of an internal device as the internal network sees it.

<a id="v-l45-02"></a>
### V-L45-02 · read an output

```
Pro  Inside global         Inside local          Outside local         Outside global
udp  198.51.100.37:62001   192.168.10.196:62001  203.0.113.123:123     203.0.113.123:123
```

Which internal device opened this translation, with which protocol, and toward which service (use the well-known ports from L22)?

<a id="v-l45-03"></a>
### V-L45-03 · find the mistake

A colleague configured PAT like this, and nobody can get out to the Internet. `G0/0/0` goes to the provider, `G0/0/1` to the LAN `192.168.50.0/24`. Find the two mistakes.

```
interface GigabitEthernet0/0/0
 ip nat inside
interface GigabitEthernet0/0/1
 ip nat outside
access-list 1 permit 192.168.50.0 255.255.255.0
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
```

<a id="v-l45-04"></a>
### V-L45-04 · scenario

After a change, `show ip nat statistics` shows `type generic, total addresses 4, allocated 4 (100%), misses 23`. Users say that “the Internet works for some people and not for others”. Which form of NAT is configured, what is happening, and what is the simplest fix?

<a id="v-l45-05"></a>
### V-L45-05 · true or false, with reasons

“ACL 1 does not select the cameras in VLAN 60, so the router drops their packets to the Internet.”

<a id="v-l45-06"></a>
### V-L45-06 · single choice

Which command makes the server `10.0.0.25` always reachable from the Internet at the address `203.0.113.10`?

- **A.** `ip nat inside source static 203.0.113.10 10.0.0.25`
- **B.** `ip nat outside source static 10.0.0.25 203.0.113.10`
- **C.** `ip nat inside source static 10.0.0.25 203.0.113.10`
- **D.** `ip nat inside source list 1 pool 203.0.113.10`

<a id="v-l45-07"></a>
### V-L45-07 · calculation

You want the NAT ACL to select **only** the office, `192.168.10.160/27`. Write the line of standard ACL number 2, and give the first and last addresses it selects.

<a id="v-l45-08"></a>
### V-L45-08 · put in order

A server's reply is on its way back to an internal PC through a router with PAT. Put the steps in order.

- **A.** The router delivers the packet to the PC on the internal network.
- **B.** The packet arrives on the `ip nat outside` interface with destination `198.51.100.37:51734`.
- **C.** The router looks up port 51734 in the translation table.
- **D.** The router routes the packet toward the right internal interface.
- **E.** The router replaces the destination with `192.168.10.175:51734`.

<a id="v-l45-09"></a>
### V-L45-09 · review L14 · single choice

Which of these addresses is **private** and therefore needs NAT to go out to the Internet?

- **A.** `172.32.4.10`
- **B.** `172.31.4.10`
- **C.** `100.64.4.10`
- **D.** `192.0.2.10`

<a id="v-l45-10"></a>
### V-L45-10 · review L22 · single choice

With PAT, two internal PCs open a connection to the same web server, on the same port 443. What allows the router not to mix up the replies?

- **A.** The source ports, which are different in the translation table.
- **B.** The MAC addresses of the two PCs.
- **C.** The TCP sequence number.
- **D.** The TTL of the packets.

<a id="v-l45-11"></a>
### V-L45-11 · review L37 · scenario

After the provider's box switches to bridge mode, NAT is configured correctly, but `show ip nat translations` stays empty and the PCs cannot get out. In `show running-config` you still find `ip route 0.0.0.0 0.0.0.0 192.168.10.246`. Why doesn't it work, and how do you fix it?

<a id="v-l45-12"></a>
### V-L45-12 · review L20 · single choice

A packet goes from the PC `192.168.10.175` to `203.0.113.80` through `R1-GARAGE` (with PAT) and three of the provider's routers. On how many links does the packet have `192.168.10.175` as its **source** IP?

- **A.** On none.
- **B.** On one: from the PC to `R1-GARAGE`.
- **C.** On all the links.
- **D.** On all except the last one.

---

<a id="l45_s"></a>
## 45.12 Explained solutions

<a id="s-v-l45-01"></a>
### Solution V-L45-01

**Correct answer: D.**

- **A.** That is the **inside global**: the internal device seen from outside.
- **B.** The address of the router's interface has no special name in NAT: `ip nat inside` only says which side the interface is on.
- **C.** That is the **outside local**.
- **D.** Correct: inside = it belongs to an internal device; local = seen from inside. It is usually a private address.

Reread [45.3](#l45_3).

<a id="s-v-l45-02"></a>
### Solution V-L45-02

The inside local, second column, is `192.168.10.196`: a device in VLAN 20 (storeroom), a tablet with an address from the DHCP pool. For now all the tablets are there, including the mechanics' (L42). The protocol is **UDP** and the destination port is **123**: it is **NTP**, a request for the time to an external server (L46). The device goes out as `198.51.100.37:62001`. Reread [45.6](#l45_6) and [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l45-03"></a>
### Solution V-L45-03

1. **Inside and outside swapped**: `G0/0/0`, toward the provider, must be `ip nat outside`; `G0/0/1`, toward the LAN, `ip nat inside`.
2. **Wrong wildcard mask**: `255.255.255.0` is a subnet mask, not a wildcard mask. The right line is `access-list 1 permit 192.168.50.0 0.0.0.255`.

The rule `ip nat inside source …` is correct. Reread [45.5](#l45_5) and table [T-L45-04](#t-l45-04).

<a id="s-v-l45-04"></a>
### Solution V-L45-04

It is **dynamic NAT with a pool**, without `overload`: the pool line tells you so, with 4 addresses, all allocated. The first four devices have taken one address each; the others ask and get nothing (`misses 23`). The simplest fix is to add **`overload`** to the rule (after `clear ip nat translation *`, if the router does not let you change it): the four addresses can then be shared by means of ports. Reread [45.7](#l45_7).

<a id="s-v-l45-05"></a>
### Solution V-L45-05

**False.** The NAT ACL **selects** who gets translated; it does not filter. The cameras' packets leave **without translation**, with source `192.168.11.x`, and the communication fails because the replies cannot come back. To really drop them, you need an ACL that filters (L55, L56). Reread [45.5](#l45_5).

<a id="s-v-l45-06"></a>
### Solution V-L45-06

**Correct answer: C.**

- **A.** The order is reversed: in the static rule the **internal** address comes first, then the public one.
- **B.** `outside source` translates the addresses of **external** devices: that is not what we need here.
- **C.** Correct.
- **D.** This is the form of the dynamic rule, and `pool` expects the name of a pool, not an address.

Reread [45.7](#l45_7).

<a id="s-v-l45-07"></a>
### Solution V-L45-07

`access-list 2 permit 192.168.10.160 0.0.0.31`. A /27 has the mask `255.255.255.224`; the wildcard mask is its complement, 255 − 224 = **31**. It selects from **`192.168.10.160`** to **`192.168.10.191`** (160 + 31). Reread [45.5](#l45_5).

<a id="s-v-l45-08"></a>
### Solution V-L45-08

**Correct order: B, C, E, D, A.**

From outside to inside, the router first **translates** (it looks up and replaces the destination) and then **routes**. Reread the box “First the route, then the translation” in [45.5](#l45_5).

<a id="s-v-l45-09"></a>
### Solution V-L45-09

**Correct answer: B.**

- **A.** `172.32` is outside the block `172.16.0.0/12`, which stops at `172.31`: it is public.
- **B.** Correct: `172.31.4.10` is in the last part of the private block `172.16.0.0/12`.
- **C.** `100.64.0.0/10` is the providers' shared space (CGNAT), not an RFC 1918 block.
- **D.** `192.0.2.0/24` is a documentation block.

Reread [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

<a id="s-v-l45-10"></a>
### Solution V-L45-10

**Correct answer: A.**

- **A.** Correct: each connection has its own source port; if two are the same, the router assigns a different one in the inside global.
- **B.** The PCs' MAC addresses do not leave the local network, and the router does not use them for NAT.
- **C.** TCP uses sequence numbers to put the bytes in order; the router does not use them to sort the replies.
- **D.** The TTL keeps packets from circulating forever.

Reread [22.2 in L22](L22_tcp_udp.md#l22_2).

<a id="s-v-l45-11"></a>
### Solution V-L45-11

The default route still points to the provider's box (`192.168.10.246`), which in bridge mode no longer has that address, and the transit network no longer exists: the next hop is unreachable, and the route is not used. Without a route to the Internet, the router does not send the packets out and does not create translations. The fix: `no ip route 0.0.0.0 0.0.0.0 192.168.10.246` and `ip route 0.0.0.0 0.0.0.0 198.51.100.38`. Reread [37.3 in L37](L37_statiche_ipv4.md#l37_3).

<a id="s-v-l45-12"></a>
### Solution V-L45-12

**Correct answer: B.**

- **A.** On the first link the packet has not been translated yet.
- **B.** Correct: `R1-GARAGE` replaces the source with `198.51.100.37`, which stays the same on all the following links.
- **C.** This would be true without NAT, which is precisely the exception to the rule “the IP addresses stay the same”.
- **D.** The translation happens at the first router, not at the last one.

Reread [20.5 in L20](L20_arp.md#l20_5).

---

<a id="l45_k"></a>
## 45.13 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L45-01 | Why can't a private address go out to the Internet without NAT? | The replies cannot come back: no Internet router routes private addresses |
| K-L45-02 | Inside local and inside global? | The internal device seen from inside (private) and seen from outside (public) |
| K-L45-03 | Static, dynamic, PAT: what does each one do? | Fixed pair; pool, one address each; everyone on one address, told apart by ports |
| K-L45-04 | The three parts of the PAT configuration? | `ip nat inside`/`outside`; an ACL that selects; `ip nat inside source list … interface … overload` |
| K-L45-05 | Wildcard mask of a /24 and of a /27? | `0.0.0.255` and `0.0.0.31` |
| K-L45-06 | What happens to a packet that the NAT ACL does not select? | It leaves without translation: the NAT ACL does not filter |
| K-L45-07 | Order of the columns in `show ip nat translations`? | Pro, inside global, inside local, outside local, outside global |
| K-L45-08 | How do you spot an exhausted pool? | `allocated … (100%)` and `misses` in `show ip nat statistics` |
| K-L45-09 | What does `clear ip nat translation *` clear? | All the dynamic translations (not the static ones) |
| K-L45-10 | What is CGNAT? | The provider's NAT, which puts many customers behind a few public addresses, using the space `100.64.0.0/10` |

---

<a id="l45_f"></a>
## Lesson sources

- P. Srisuresh, M. Holdrege, *IP Network Address Translator (NAT) Terminology and Considerations*, RFC 2663, 1999.
- P. Srisuresh, K. Egevang, *Traditional IP Network Address Translator (Traditional NAT)*, RFC 3022, 2001 (NAT and NAPT).
- Y. Rekhter et al., *Address Allocation for Private Internets*, RFC 1918, 1996.
- J. Weil et al., RFC 6598, 2012 (shared space `100.64.0.0/10`, CGNAT).
- Cisco, *IP Addressing Configuration Guide, Cisco IOS XE 17.x*, chapters on NAT: inside/outside local/global terminology, `ip nat inside source`, `ip nat pool`, `show ip nat translations`, `show ip nat statistics`, timeouts; choice of port in case of conflict: → source not yet confirmed.
- Cisco, *NAT Configuration Guide, Cisco IOS XE 17* (Catalyst 9000): precedence of the static rule, caution when clearing active translations, https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr3-fwd/nat/nat-configuration-guide/nat.html.
- Cisco Packet Tracer, online help, frequently asked questions: `overload` added automatically with the `interface` form, ICMP entries that expire after one minute, https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm.
- Cisco Networking Academy, *Packet Tracer* activities 6.4.5 *Configure Static NAT* and 6.6.7 *Configure PAT*, copies from Radford University: <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/6.4.5%20Packet%20Tracer%20-%20Configure%20Static%20NAT.docx>, <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/6.6.7%20Packet%20Tracer%20-%20Configure%20PAT.docx>.
- W. Odom, *Config Lab: Static NAT 1* and *Dynamic NAT 1*, <https://www.certskills.com/clab126/>, <https://www.certskills.com/clab127/>: ports shown by Packet Tracer even without PAT.
- W. Odom, *Config Lab: Interface PAT 1*, https://www.certskills.com/clab128/: save and reopen the file if Packet Tracer's NAT does not start.
- Cisco Networking Academy, Packet Tracer: output format on the ISR4331. Check it on the version you are using.
- Cisco, official exam topics for 200-301 v2.0: objective 4.3.

The outputs are reconstructed and shortened for teaching purposes; the ports and counters are examples. Bruni Medical Lab and its blood test center are fictional.

---

[← Lesson 44 · DNS](L44_dns.md) · [Contents](../README.md#contents) · [Lesson 46 · Syslog and clocks →](L46_syslog_ntp.md)
