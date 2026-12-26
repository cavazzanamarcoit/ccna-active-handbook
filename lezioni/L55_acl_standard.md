<a id="l55"></a>
# Lesson 55 · Standard ACLs

*Part VIII · Defending the network*

| | |
| --- | --- |
| **Time** | About two hours, including the lab. The natural place for a break is after section 55.5. |
| **You need** | A notebook for the wildcards, and Packet Tracer for the lab in 55.9. |
| **Before this lesson** | [L34 How a router decides](L34_router_decide.md#l34) and [L53 Thinking about security](L53_sicurezza_concetti.md#l53) (segmentation). [L36](L36_inter_vlan.md#l36) (subinterfaces) and [45.5 in L45](L45_nat.md#l45_5) (the first ACL you wrote) will also help. |
| **CCNA v2.0 exam** | 4.6: configure and verify IPv4 ACLs. This lesson covers **standard** ACLs; extended ACLs are in L56. |

**By the end of this lesson, you will be able to:**

1. predict what happens to a packet by reading an ACL: order, **first match**, **implicit `deny`**;
2. work out a **wildcard** from a prefix, and use `host` and `any`;
3. write **numbered** (1–99, 1300–1999) and **named** standard ACLs;
4. choose the **interface and direction** (`in`, `out`), and say why a standard ACL goes close to the **destination**;
5. **edit** an ACL with sequence numbers and check it with the counters;
6. limit SSH access to the devices with **`access-class`**.

---

<a id="l55_1"></a>
## 55.1 Today's problem: the storeroom must not see the office

It is Friday afternoon, and time for the second step of Marta's plan (L53). In the reconnaissance test, a storeroom tablet could reach everything: the office PCs, the printer, the servers. The VLANs separate the networks, but the router joins them back together **with no conditions**.

> “A lot of people use the tablets, even the seasonal workers”, says Marta. “The payroll files are on the office PCs. From tonight, the storeroom must not get into that network anymore.”
>
> “The whole storeroom?” asks the technician. “There's the label printer. It gets its data from the shop software, and that server is in the office.”
>
> “That has to keep working.”

Here are the details, which you already know:

| Device | Address | VLAN |
| --- | --- | --- |
| office network | `192.168.10.160/27` | 10 |
| shop server | `192.168.10.170` | 10 |
| Marta's PC (address from DHCP) | `192.168.10.175` | 10 |
| storeroom network | `192.168.10.192/28` | 20 |
| a tablet (address from DHCP) | `192.168.10.195` | 20 |
| label printer | `192.168.10.201` | 20 |

The technician hands you the keyboard: “The right place is the router, because it is the only way from one VLAN to the other. Let's start with the simplest tool: a **standard ACL**”.

<a id="l55_p"></a>
### Take a guess

<a id="p-l55-01"></a>
**Take a guess · P-L55-01** · *prediction*

An ACL has two entries: the first **permits** the storeroom network, the second **denies** the tablet `.195`. A packet arrives from the tablet. What happens?

- **A.** It passes: the first entry that matches decides.
- **B.** It is dropped: the last entry that matches decides.
- **C.** It is dropped: the most specific entry wins, as in the routing table.
- **D.** It is dropped: a `deny` always beats a `permit`.

<a id="p-l55-02"></a>
**Take a guess · P-L55-02** · *prediction*

The router drops everything that goes **from the storeroom** to the office. The shop server, in the office, opens a TCP connection to the label printer, in the storeroom. Do the labels come out?

- **A.** Yes: the connection starts in the office, and the office is not blocked.
- **B.** Yes: the router recognizes the replies and lets them through.
- **C.** No: the label printer's replies go from the storeroom to the office, and they are dropped.
- **D.** No: the router always blocks both directions together.

You will find the answers in sections 55.2 and 55.6.

<a id="l55_r"></a>
### What you need to know already

<a id="r-l55-01"></a>
**Quick check · R-L55-01**

What are the mask, the first address, and the last address of the block `192.168.10.192/28`?

<details>
<summary>Feedback</summary>

Mask `255.255.255.240`; a block of **16** addresses, from `192.168.10.192` to `192.168.10.207`. Reread [15.2.1 in L15](L15_subnetting_1.md#l15_2_1) and [15.6](L15_subnetting_1.md#l15_6).

</details>

<a id="r-l55-02"></a>
**Quick check · R-L55-02**

To choose where to send a packet, which address does the router look at: the source or the destination?

<details>
<summary>Feedback</summary>

The **destination**, which it looks up in the routing table. Keep this in mind: today's standard ACL looks at **the other** address. Reread [34.2 in L34](L34_router_decide.md#l34_2).

</details>

<a id="r-l55-03"></a>
**Quick check · R-L55-03**

A tablet in VLAN 20 sends a packet to the server in VLAN 10. Through which subinterface of `R1-GARAGE` does the packet come in, and through which one does it go out?

<details>
<summary>Feedback</summary>

It comes in through `G0/0/1.20` and goes out through `G0/0/1.10`, even though the cable is the same. Reread [36.3 in L36](L36_inter_vlan.md#l36_3).

</details>

---

<a id="l55_2"></a>
## 55.2 How the router reads an ACL

An **ACL** (*Access Control List*) is a list of entries. Each entry, also called an ACE (*Access Control Entry*), says **`permit`** (let it through) or **`deny`** (drop it), and describes the packets it applies to. Think of a doorman who has a sheet of paper, reads it from the top, and, at the first line about you, does what it says.

There are three rules, and the whole lesson rests on them:

1. **In order.** The entries are read from top to bottom.
2. **First match.** The first entry that matches decides, and the router **stops reading**.
3. **Implicit `deny`.** If no entry matches, the packet is **dropped**. At the bottom of every ACL there is a “deny everything else” that you cannot see.

A **standard** ACL, today's type, describes packets with **a single** piece of information: the **source IP address**. It does not know where the packet is going, or which service it carries. To look at the destination, the protocol, and the port as well, you need **extended** ACLs (L56).

Here is the answer to **P-L55-01**: it is **A**. The first entry is about the storeroom network, and the tablet is part of it: the router permits the packet and stops. The second entry is **never** reached. The last entry has no special weight (**B**), and `deny` gets no priority (**D**). **C** is the most dangerous trap: “the most specific wins” is true for the **routing table** (L34), not for ACLs. In an ACL, that job is **yours**: you must put the exceptions **before** the general rule.

<a id="f-l55-01"></a>
**Figure 55.1**

![Three packets go down an ACL with three entries. The one with source 192.168.10.201 is permitted by the first entry, the one with source 192.168.10.195 is dropped by the second, and the one with source 192.168.10.210 is permitted by the third. Without the third entry, the last packet would be dropped by the implicit deny.](../figure/L55/F-L55-01.svg)

The packet goes down the entries from the top: the first one that matches decides. If none matches, the implicit `deny` is waiting at the bottom.

**What is an ACL for?** On its own, the list only describes packets: the effect depends on **where you use it**.

- Applied to an **interface**, it filters: `permit` lets packets through, `deny` drops them. This is today's job.
- Used by **NAT** (L45), it chooses which addresses to translate: there, a “denied” packet is **not** dropped, it is just not translated.
- Applied to the **VTY lines**, it decides who can connect to the device (55.8).

<a id="q-l55-01"></a>
**Stop and try · Q-L55-01** · *single choice*

An ACL applied to an interface contains a single entry: `deny 192.168.10.192 0.0.0.15` (the storeroom network). What happens to a packet with source `192.168.10.210`, on the workshop floor?

- **A.** It passes: the entry is only about the storeroom.
- **B.** It is dropped by the implicit `deny`.
- **C.** It is dropped by the entry you can see.
- **D.** It passes: an ACL without a `permit` has no effect.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** It is true that the entry is not about this packet, but after the last entry comes the implicit `deny`.
- **B.** Correct: no entry matches, so the packet is dropped. An ACL that contains only `deny` entries blocks **everything**.
- **C.** `.210` is outside the block `.192`–`.207`.
- **D.** It does have an effect, and the strongest one possible: nothing gets through anymore.

</details>

> **Common mistake · Forgetting `permit any`.** If you want to block **someone** and let everyone else through, the last entry must be `permit any`. If instead you want to allow **only someone**, the `permit` entries are enough: the implicit `deny` takes care of the rest. Before you write, ask yourself which of these two jobs your ACL does.

---

<a id="l55_3"></a>
## 55.3 The wildcard: which bits matter

To say “the whole storeroom network” in a single entry, you need an address plus a **wildcard** (*wildcard mask*). You have already used one with OSPF (L39) and with NAT (L45). You read it bit by bit:

- **0** = this bit **must match**;
- **1** = this bit **does not matter**.

Look at the last octet of `192.168.10.192 0.0.0.15`. The first three octets of the wildcard are `0`: they must all match.

| | Last octet in binary |
| --- | --- |
| address in the entry, 192 | `1100 0000` |
| wildcard, 15 | `0000 1111` |
| what must match | `1100 ----` |
| the tablet, 195 | `1100 0011` → matches |
| the diagnostic station, 210 | `1101 0010` → does not match (the fourth bit is different) |

**From prefix to wildcard.** For a whole block, the wildcard is the mask with every bit flipped, and the calculation is a subtraction, octet by octet: **255 minus the mask**. For a /28: 255 − 240 = **15**. There is also a quick check for prefixes of /24 or longer: the last octet of the wildcard is the **block size minus 1** (16 − 1 = 15).

<a id="t-l55-01"></a>
**Table 55.1 · T-L55-01** · prefixes, masks, and wildcards

| Prefix | Mask | Wildcard | At the garage |
| --- | --- | --- | --- |
| /32 | `255.255.255.255` | `0.0.0.0` | a single address |
| /30 | `255.255.255.252` | `0.0.0.3` | link to the body shop `192.168.10.240` |
| /28 | `255.255.255.240` | `0.0.0.15` | storeroom `192.168.10.192`, management `192.168.10.224` |
| /27 | `255.255.255.224` | `0.0.0.31` | office `192.168.10.160` |
| /26 | `255.255.255.192` | `0.0.0.63` | voice `192.168.11.0` |
| /25 | `255.255.255.128` | `0.0.0.127` | guests `192.168.10.0` |
| /24 | `255.255.255.0` | `0.0.0.255` | all of `192.168.10.0` |
| /20 | `255.255.240.0` | `0.0.15.255` | — |
| /0 | `0.0.0.0` | `255.255.255.255` | any address |

**Two shortcuts** for the extreme cases:

- `host 192.168.10.201` means `192.168.10.201 0.0.0.0`: **one** address, every bit matters;
- `any` means `0.0.0.0 255.255.255.255`: **any** address, no bit matters.

<a id="es-l55-01"></a>
**Worked example · ES-L55-01** · from a request to an address and its wildcard

“Select the addresses from `172.16.32.0` to `172.16.47.255`.”

1. **Which octets are fixed?** The first two: `172.16`. Their wildcard is `0.0`.
2. **The third octet** goes from 32 to 47: that is 16 values, and 32 is a multiple of 16. It is a valid block; wildcard 16 − 1 = **15**.
3. **The fourth** goes from 0 to 255: it does not matter, wildcard **255**.
4. Result: `172.16.32.0 0.0.15.255`, that is, the network `172.16.32.0/20`. Check: 32 + 15 = 47. Correct.

**The reasoning in brief:** if you **add** the wildcard to the starting address, you get the last address in the block. It is the fastest check you can do in your head, as long as the starting address really is the start of a block.

<a id="cg-l55-01"></a>
**Guided case · CG-L55-01** · three wildcards

Fill in the blanks.

1. The office, `192.168.10.160/27`: wildcard 255 − 224 = **____**; last address 160 + **____** = **____**.
2. The first half of VLAN 30, from `192.168.10.208` to `.215`: **____** addresses, so the wildcard is `0.0.0.`**____**.
3. The network `10.4.8.0/21`: mask `255.255.248.0`, wildcard **____**; last address **____**.

<details>
<summary>Feedback</summary>

1. **31**; 160 + **31** = **191**. The address and wildcard are `192.168.10.160 0.0.0.31`.
2. **8** addresses, wildcard `0.0.0.`**7** (it is a /29).
3. 255 − 248 = 7, so **`0.0.7.255`**; 8 + 7 = 15, last address **`10.4.15.255`**.

</details>

> **Common mistake · The mask instead of the wildcard.** `deny 192.168.10.192 255.255.255.240` does not mean the storeroom. Read as a wildcard, `255.255.255.240` says: the first three octets do not matter, and in the last one only the last four bits must match, and they must be `0000`. So it matches the addresses **of any network** that end in 0, 16, 32, 48… 240. The tablet `.195` does **not** match. IOS accepts the entry and often shows it rewritten as `0.0.0.0, wildcard bits 255.255.255.240`: if you see a wildcard that starts with 255 and it is not `any`, stop and check.

> **Under the hood · Wildcards with “holes”.** In a wildcard, the 1s do not have to be all together at the end. For example, `192.168.10.0 0.0.0.254` makes only the last bit matter: it selects the **even** addresses of the network. This is allowed but rare, because it is hard to read. If you see a strange wildcard, write it in binary and look for the zeros.

<a id="q-l55-02"></a>
**Stop and try · Q-L55-02** · *single choice*

Which entry denies **only** the guests, and **all** the guests, `192.168.10.0/25`?

- **A.** `deny 192.168.10.0 255.255.255.128`
- **B.** `deny 192.168.10.0 0.0.0.255`
- **C.** `deny 192.168.10.0 0.0.0.127`
- **D.** `deny 192.168.10.0 0.0.0.128`

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** This is the **mask**, not the wildcard.
- **B.** This is the wildcard of a /24: it would also deny the office, the storeroom, the workshop floor, and management.
- **C.** Correct: 255 − 128 = 127, from `.0` to `.127`.
- **D.** You used the block size without subtracting 1. In binary, 128 is `1000 0000`: only `.0` and `.128` match.

</details>

---

<a id="l55_4"></a>
## 55.4 Writing it: numbered and named

**Numbered.** The number tells IOS what type of list it is: for standard ACLs, **1–99** and **1300–1999**. Each line you type repeats the number, and the new entry goes **at the bottom**, after the previous ones.

```text
R1-GARAGE(config)# access-list 50 remark Example: storeroom blocked
R1-GARAGE(config)# access-list 50 deny 192.168.10.192 0.0.0.15
R1-GARAGE(config)# access-list 50 permit any
```

**Named.** You give it a name, and you enter a dedicated mode, `(config-std-nacl)#`:

```text
R1-GARAGE(config)# ip access-list standard TEST
R1-GARAGE(config-std-nacl)# remark Example: storeroom blocked
R1-GARAGE(config-std-nacl)# deny 192.168.10.192 0.0.0.15
R1-GARAGE(config-std-nacl)# permit any
```

`remark` is a comment: the router ignores it, but the colleague who reads it two years from now will not. If you write an address **without** a wildcard in a standard ACL, IOS takes it as a single host: `deny 192.168.10.195` and `deny host 192.168.10.195` are the same.

<a id="t-l55-02"></a>
**Table 55.2 · T-L55-02** · numbered and named

| | Numbered | Named |
| --- | --- | --- |
| You create it with | `access-list 50 …` | `ip access-list standard NAME` |
| Identifier | 1–99 or 1300–1999 | a name, which you must always type identically, including uppercase and lowercase |
| Says what it is for | no | yes, if the name is well chosen |
| Editing one entry | from the named ACL mode: `ip access-list standard 50` | `ip access-list standard NAME` |

To the router, the two forms are equivalent. The garage already has two numbered ACLs: **1** is the NAT selector (L45), and **10** says who can query the devices with SNMP (L47). **Do not touch them**: an extra entry would end up at the bottom of a list that does a different job. For filters, you will use names. The numbers **100–199** and **2000–2699** belong to extended ACLs: you will see them in L56.

<a id="q-l55-03"></a>
**Stop and try · Q-L55-03** · *multiple choice (more than one correct answer)*

Which statements are true? Select all the correct answers.

- **A.** `access-list 1350 permit any` creates a standard ACL.
- **B.** A standard ACL can check the destination port.
- **C.** In a standard ACL, `permit 192.168.10.170` and `permit 192.168.10.170 0.0.0.0` have the same effect.
- **D.** A named ACL checks more information than a numbered ACL of the same type.
- **E.** The number 150 indicates an extended ACL.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct: 1300–1999 is the second range for standard ACLs.
- **B.** A standard ACL sees only the **source**; ports belong to extended ACLs.
- **C.** Correct: in a standard ACL, no wildcard means a single host.
- **D.** The name and the convenience change, not what they can check.
- **E.** Correct: 100–199 belongs to extended ACLs.

</details>

---

<a id="l55_5"></a>
## 55.5 Applying it: which direction, and where

Until you apply it, an ACL filters nothing. On an interface, the command is `ip access-group`, with the **direction** seen **from the router**:

- **`in`**: checks the packets that **enter** the router through that interface, before routing;
- **`out`**: checks the packets that **leave** the router through that interface, after routing.

The trick is to imagine that you are **inside** the router, looking out. A packet from the tablet to the server enters through `.20` (`in`) and leaves through `.10` (`out`).

Three rules for using it:

- **only one** IPv4 ACL per interface and per direction: if you apply another one in the same direction, it replaces the first;
- an **outbound** ACL does not check the packets **generated by the router itself** (its pings, the HSRP Hellos, the replies from its DHCP server);
- the check happens **on the router**: two PCs in the **same** VLAN talk to each other through the switch, and the router's ACL does not see them.

**Where should you put it?** A standard ACL knows only the **source**. If you put it close to the storeroom, the storeroom is blocked from **everything**. So you have to wait until the packet is **close to the destination** you want to protect: at that point, the only traffic left to filter is the traffic that is really going there.

> **On the exam.** The classic rule: **standard** ACLs close to the **destination**; **extended** ACLs close to the **source** (L56). The first half is not a preference but a limitation: a standard ACL is short-sighted, and sees only where a packet comes from.

<a id="es-l55-02"></a>
**Worked example · ES-L55-02** · same ACL, two different places

The list `deny 192.168.10.192 0.0.0.15` + `permit any`, applied at two points of `R1-GARAGE`:

| The tablet `.195` goes to… | Inbound on `.20` (close to the source) | Outbound on `.10` (close to the destination) |
| --- | --- | --- |
| Marta's PC, `.175` | dropped | dropped |
| a site on the Internet, `203.0.113.80` | **dropped** | passes: it does not leave through `.10` |
| the diagnostic station on the workshop floor, `.210` | **dropped** | passes: it does not leave through `.10` |

In the middle column you have blocked the office, but also the Internet and everything else. In the right-hand column, only the office. **The list is identical: only the place changes.**

**The reasoning in brief:** “close to the destination” means **outbound** on the interface that leads to the network you want to protect: here `G0/0/1.10`, `out`.

<a id="f-l55-02"></a>
**Figure 55.2**

![The router with the storeroom on the left and, on the right, the office, the workshop floor, and the Internet. The ACL is a gate on the way out to the office: it stops the tablet and lets the label printer through. Toward the workshop floor and the Internet, the tablet passes without meeting any gate.](../figure/L55/F-L55-02.svg)

The tablet enters through subinterface .20 and leaves for the office through .10: the standard ACL is outbound on .10, and the rest of the storeroom's traffic never meets it.

<a id="q-l55-04"></a>
**Stop and try · Q-L55-04** · *single choice*

Imagine a network with no other filters. You want to keep the **guests** (VLAN 40) out of the **management** network (VLAN 99), but still let them browse the Internet. You have a standard ACL that denies the guests and permits the rest. Where do you apply it?

- **A.** `G0/0/1.40`, `in`
- **B.** `G0/0/1.40`, `out`
- **C.** `G0/0/1.99`, `in`
- **D.** `G0/0/1.99`, `out`

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** This is close to the source: the guests would lose the Internet too.
- **B.** The packets that go out toward the guests have their source **somewhere else**: the `deny` entry does not match.
- **C.** The packets that come in on `.99` are the ones **from management**, not the guests' packets.
- **D.** Correct: outbound toward the network you want to protect, close to the destination.

</details>

> **Break.** If you need to, stop here. When you come back, repeat the three reading rules and explain in one sentence why a standard ACL goes close to the destination.

---

<a id="l55_6"></a>
## 55.6 The office ACL

Now you have everything you need. Let's go back to Friday afternoon.

**First idea.** Deny the storeroom, permit everyone else, outbound on `.10`. Before you apply it, the technician stops you: “What about the label printer?”

Here is the answer to **P-L55-02**: it is **C**. The server `.170` opens the connection, and its SYN goes out to the storeroom with no trouble. But the label printer has to **reply**: its SYN + ACK has source `.201`, must leave through `.10`, and is dropped. The connection never opens. It is not enough that the office speaks first (**A**), because every conversation needs **both directions**. The router does not recognize replies by itself (**B**): this ACL checks each packet on its own, with no memory (it is *stateless*); the devices that remember conversations are *stateful* firewalls (L73). And it does not block both directions together (**D**): it blocks only the direction in which you applied it. Losing **one** direction was enough.

**The right ACL** permits the label printer before it denies the rest of the storeroom:

```text
R1-GARAGE(config)# ip access-list standard PROTECT-OFFICE
R1-GARAGE(config-std-nacl)# remark Label printer: gets its data from the shop server
R1-GARAGE(config-std-nacl)# permit host 192.168.10.201
R1-GARAGE(config-std-nacl)# remark The rest of the storeroom stays out of the office
R1-GARAGE(config-std-nacl)# deny 192.168.10.192 0.0.0.15
R1-GARAGE(config-std-nacl)# permit any
R1-GARAGE(config-std-nacl)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/1.10
R1-GARAGE(config-subif)# ip access-group PROTECT-OFFICE out
R1-GARAGE(config-subif)# end
```

Why this order? The label printer **is part of** `192.168.10.192/28`: if the `deny` came first, the label printer's entry would never be reached. **First the exception, then the rule, then everyone else.**

**The test on paper.** Before you apply an ACL, run it on paper with the traffic flows that matter. Here the entries have the numbers 10, 20, and 30, the ones IOS usually assigns. For each flow, ask yourself: does the **outgoing** packet meet the ACL? And the **return** packet?

<a id="t-l55-03"></a>
**Table 55.3 · T-L55-03** · the garage's flows and `PROTECT-OFFICE`

| Who opens → to whom | Outgoing | Return | Does it work? |
| --- | --- | --- | --- |
| tablet `.195` → Marta's PC `.175` | entry 20, **dropped** | — | **no** (intended) |
| tablet `.195` → shop server `.170` | entry 20, **dropped** | — | **no** (a limit, see below) |
| shop server `.170` → label printer `.201` | no ACL: leaves through `.20` | entry 10, passes | **yes** |
| Marta's PC `.175` → tablet `.195` | no ACL: leaves through `.20` | entry 20, **dropped** | **no** (side effect) |
| tablet `.195` → Internet | no ACL | no ACL | **yes** |
| diagnostic station `.210` → shop server `.170` | entry 30, passes | no ACL | **yes** |
| Marta's PC `.175` → Internet | no ACL | source on the Internet: entry 30, passes | **yes** |

The last row deserves a look: the **replies** from the Internet also leave through `.10`. Without `permit any`, the office would have lost the Internet.

**The limit.** Look at the second row of the table. The tablets can no longer reach **even the shop server**, and there is no way around it here: to say “the tablet yes, but only to `.170`”, you would have to name the **destination**, and a standard ACL does not see it. You can let a device reach either the **whole** office, like the label printer, or **none** of it.

You tell Marta this **before** you apply it. She thinks for a moment:

> “We close it tonight. The payroll files worry me more than the storeroom's stock records: apply it, and on Monday find a way to give the tablets the shop software back. I'll tell Giorgio myself.”

She will forget to tell him, and you will find the way in L56.

> **In the real world · Two routers and two protocols.** At the garage, `R1-GARAGE` and `R2-GARAGE` share the gateways with HSRP ([42.4 in L42](L42_hsrp_vrrp.md#l42_4)). If the ACL is only on R1, the day R1 fails the filter disappears: configure it right away, **identical**, on `R2-GARAGE` too, on its own `G0/0/1.10`. The Hellos that the two routers exchange are not affected: each router **generates** its own (and the outbound ACL does not see them) and receives the other's **inbound**. The second hole: since L36 the VLANs also carry **IPv6**, and an IPv4 ACL does not see it. You need a twin IPv6 ACL: you will write it in [56.8](L56_acl_estese.md#l56_8).

> **Under the hood · What if we filtered the replies?** Here is a clever trick: outbound on `.20`, toward the storeroom, apply a standard ACL that permits the source `.170` and denies the rest of the office. The tablets could use the shop software and would get no reply from the PCs. The connections would fail, but the tablets' packets would still **reach** the office PCs: a hostile program that does not need a reply would get through. To protect a network, you stop the traffic **that goes in**, not the replies.

<a id="q-l55-05"></a>
**Stop and try · Q-L55-05** · *find the mistake*

On a test device, a colleague writes the same ACL like this:

```text
10 deny 192.168.10.192 0.0.0.15
20 permit host 192.168.10.201
30 permit any
```

Does the label printer work? Why?

<details>
<summary>Feedback</summary>

**No.** `.201` is in the block `.192`–`.207`: it matches entry 10 and is dropped, and entry 20 is never reached. The exception goes **before** the general rule.

Some IOS versions help you: in a **standard** ACL, they refuse a host that is already covered by an earlier entry, with an error message. Other versions, or Packet Tracer, may accept it silently: do not count on it.

</details>

---

<a id="l55_7"></a>
## 55.7 Checking it and editing it

**What is there, and how hard it works.** One hour later:

```text
R1-GARAGE# show access-lists PROTECT-OFFICE
Standard IP access list PROTECT-OFFICE
    10 permit 192.168.10.201 (326 matches)
    20 deny   192.168.10.192, wildcard bits 0.0.0.15 (87 matches)
    30 permit any (41873 matches)
```

- The number on the left is the **sequence number**: if you do not type one, IOS starts from 10 and goes up in tens. Before you remove or insert an entry, read the numbers on **your** device: with `remark` lines in between, in some versions they may be different from these.
- The number in parentheses is the **counter** of the packets that entry has decided.
- Look for the `remark` lines in `show running-config`: here, what matters is the entries that filter.
- The **implicit** `deny` does not appear and has no counter. If you want to count it, write an explicit `deny any` at the bottom of an ACL that has no `permit any`.

The 87 packets on entry 20 come from the storeroom and were going to the office: they are the tablets' attempts, but also their **replies** to anyone trying to reach them from the office. If that counter stayed at zero while a tablet was trying, the ACL would be in the wrong place, in the wrong direction, or on another router. `clear access-list counters PROTECT-OFFICE` resets the counters before a test.

**Where it is applied.** `show access-lists` does **not** tell you. You need `show ip interface` (output shortened):

```text
R1-GARAGE# show ip interface GigabitEthernet0/0/1.10
GigabitEthernet0/0/1.10 is up, line protocol is up
  Internet address is 192.168.10.189/27
  …
  Outgoing access list is PROTECT-OFFICE
  …
  Inbound  access list is not set
  …
```

(`.189` is R1's real address in VLAN 10; `.161` is the HSRP virtual address, L42.)

<a id="es-l55-03"></a>
**Worked example · ES-L55-03** · adding and removing an entry

The technician has to test the shop software from a service tablet with the static address `192.168.10.194`, for one hour. At the bottom of the list, the entry would be useless. The sequence numbers go up in tens to leave room for exactly this:

```text
R1-GARAGE(config)# ip access-list standard PROTECT-OFFICE
R1-GARAGE(config-std-nacl)# 15 permit host 192.168.10.194
R1-GARAGE(config-std-nacl)# do show access-lists PROTECT-OFFICE
Standard IP access list PROTECT-OFFICE
    10 permit 192.168.10.201 (326 matches)
    15 permit 192.168.10.194
    20 deny   192.168.10.192, wildcard bits 0.0.0.15 (87 matches)
    30 permit any (41902 matches)
```

When the test is over, you remove **only** that entry: `no 15`.

**The reasoning in brief:** a lower number than the `deny` = before the `deny`. Changes take effect **immediately**, and you do not need to reapply the ACL.

If you run out of room between the numbers, `ip access-list resequence PROTECT-OFFICE 10 10` renumbers from 10 in steps of 10 (Packet Tracer may not have it).

> **Common mistake · `no access-list 50 …`.** With the numbered syntax, `no access-list 50 deny 192.168.10.192 0.0.0.15` does **not** remove one entry: it deletes the **whole** ACL. To edit a numbered ACL, use the named ACL mode: `ip access-list standard 50`, then `no 20`.

> **Under the hood · Two surprises.** In a standard ACL, IOS may show the entries for single hosts in an order that differs from the order of the numbers: it is an internal optimization and does **not** change the result. And if you apply to an interface an ACL that **does not exist**, for example because you misspelled the name, all the traffic passes, with no warning.

<a id="q-l55-06"></a>
**Stop and try · Q-L55-06** · *read an output*

In a lab test, the label printer has stopped working. On the router you read:

```text
Standard IP access list PROTECT-OFFICE
    10 permit 192.168.10.210
    20 deny   192.168.10.192, wildcard bits 0.0.0.15 (54 matches)
    30 permit any (9120 matches)
```

What is the most likely cause?

- **A.** Entry 10 permits the wrong address.
- **B.** A `deny any` is missing at the bottom of the list.
- **C.** The wildcard in entry 20 is too small.
- **D.** The ACL is not applied to any interface.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the label printer is `.201`. `.210` was its address before the migration in L37, and now it belongs to the diagnostic station. Entry 10 has no counter, so it has never decided anything; the replies from `.201` fall into entry 20. The fix: `no 10`, then `10 permit host 192.168.10.201`.
- **B.** After `permit any`, a `deny any` would never be reached, and it would certainly not help the label printer get through.
- **C.** `0.0.0.15` covers exactly `.192`–`.207`, VLAN 20.
- **D.** The counters are going up: the ACL is applied and working.

</details>

---

<a id="l55_8"></a>
## 55.8 Who can open an SSH session: `access-class`

In L53, the management network could also be reached from the tablet. SSH (L25) and AAA (L54) ask for a username and password, but people with no reason to connect are better off not even seeing the prompt. This is defense in depth.

You could filter on the interfaces, but a router has **one address for each interface**, and it answers SSH on every one of them. It is simpler to put the check on the door they all share: the **VTY lines**. The ACL is the same as always; what changes is the command that applies it.

```text
R1-GARAGE(config)# ip access-list standard MGMT-VTY
R1-GARAGE(config-std-nacl)# remark Only VLAN 99 opens SSH sessions
R1-GARAGE(config-std-nacl)# permit 192.168.10.224 0.0.0.15
R1-GARAGE(config-std-nacl)# exit
R1-GARAGE(config)# line vty 0 15
R1-GARAGE(config-line)# access-class MGMT-VTY in
```

- **`access-class`** is used on **lines**; `ip access-group` on **interfaces**.
- Here the ACL is **named**: routers with IOS XE 17 accept this. Some guides, for example the one for the Catalyst 9300, allow only **numbered** ACLs on the lines: if the switch refuses the name, write the same entry in an ACL from 1 to 99.
- **`in`**: the connections that arrive **at this device**.
- There is a single `permit` entry, because here the job is “allow only these”: the implicit `deny` takes care of the rest. `SRV-MGMT` (`.234`) and the consultant's laptop (`.235`, L54) get in.
- It applies to **all** the lines: if you forget some of them (`0 4` yes, `5 15` no), access stays open through those.

The same block goes on every device: the switches, `R2-GARAGE`, and `R-BODYSHOP`.

**And how do you and the technician get in?** From today, not just any PC at the garage will do. There are three ways: `SRV-MGMT`, on Fa0/9 of `SW1-OFFICE`, always in VLAN 99; the **service port** Fa0/22 of the same switch, normally in VLAN 998 and shut down (L29), which you open again in VLAN 99 for the technician's or the consultant's laptop, only for as long as you need it; and the console, always. This also settles the question left open in [29.8 in L29](L29_bordo_rete.md#l29_8).

**IPv6 is not covered yet.** `access-class` checks only IPv4 connections, and `R1-GARAGE` also has IPv6 addresses (L36). You need a second command, with an IPv6 ACL: you will add it in [56.8](L56_acl_estese.md#l56_8).

> **Common mistake · Locking yourself out, again.** If you type `access-class` from a PC that the ACL does **not** permit, your next connection is refused. The session that is already open may keep working and make you think that all is well: the check happens when a connection arrives. As in L54: keep the first session open, try a second one, and only then save. The console does not go through the VTY lines and remains your backup way in.

<a id="q-l55-07"></a>
**Stop and try · Q-L55-07** · *single choice*

With `MGMT-VTY` applied to the VTY lines of `R1-GARAGE`, Marta tries two things from her PC (`192.168.10.175`): a ping to the router and an SSH connection to the router. What happens?

- **A.** Both work.
- **B.** The ping fails; SSH asks for the password.
- **C.** The ping works; SSH is refused.
- **D.** Both fail.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** `.175` is not in the network `.224`–`.239`: SSH does not get through.
- **B.** It is the other way around.
- **C.** Correct: `access-class` checks only the connections to the **VTY lines**. Ping does not use them.
- **D.** To block the ping as well, you would need an ACL on the interface.

</details>

---

<a id="l55_9"></a>
## 55.9 Lab: closing the right door

<a id="a-l55-01"></a>
**Activity · A-L55-01** · `PROTECT-OFFICE` in Packet Tracer

Open the network from L54, or the one from L53, and save it as `L55_acl_standard.pkt`: `R1-GARAGE` (ISR4331) connected by a trunk to `SW1-OFFICE` (2960), without R2 and without HSRP. So the gateways are on the subinterfaces: `.161` (VLAN 10), `.193` (VLAN 20), `.225` (VLAN 99). You have the shop server `.170` and Marta's PC `.175` (VLAN 10); `TABLET-STO` `.195` and the label printer `.201` (VLAN 20, two PC-PTs); `SRV-MGMT` `.234` and `LAPTOP-CONS` `.235` (VLAN 99). All the addresses are `192.168.10.x`.

1. **Before the ACL.** Try all the pings in step 3: they must succeed. If they do not, fix the VLANs and the trunk first (L36). Repeat them until no more packets are lost to ARP.
2. On the router, create `PROTECT-OFFICE` with the three entries from 55.6 and apply it **outbound** on `G0/0/1.10`.
3. Predict the result of these pings, write it down, then run them, **once each**: (a) tablet → `.175`; (b) tablet → `.170`; (c) tablet → `.234`; (d) shop server → `.201`; (e) Marta's PC → `.195`; (f) `SRV-MGMT` → `.175`.
4. `show access-lists` and `show ip interface GigabitEthernet0/0/1.10`. Which entries counted your pings? How many packets each?
5. **The wrong place.** Remove the ACL from `.10` (`no ip access-group PROTECT-OFFICE out`) and put it inbound on `.20`. Repeat (c). Then put everything back as in step 2.

<details>
<summary>What to expect</summary>

Step 3: **(a)**, **(b)**, and **(e)** fail. **(c)** (it does not leave through `.10`), **(d)** (the reply from `.201` passes thanks to entry 10), and **(f)** (entry 30) succeed. In (a) and (b), instead of *Request timed out*, the tablet may see a message from the gateway, *Destination host unreachable*: the router tells the sender about the dropped packet. In (e), Marta's PC sees only *Request timed out*, because its ping **arrived**, and what is dropped is the reply.

Step 4: a ping from a PC sends 4 requests. Entry 10: **4** (the replies in d). Entry 20: **12** (the requests in a and b, the replies in e). Entry 30: **4** (the requests in f). If you repeated the tests, the numbers are higher. Packet Tracer writes `(4 match(es))` and may show `permit host 192.168.10.201`.

Step 5: now **(c)** fails too. Close to the source, the tablet is blocked from **everything**: it is ES-L55-02 live.

</details>

<a id="a-l55-02"></a>
**Activity · A-L55-02** · protecting the VTY lines, without instructions

In the same file, SSH is already running on the router (user `tech`, sample password `Example-Only-Lab-3`). Make sure that only VLAN 99 can open SSH sessions to `R1-GARAGE`, while pings to the router keep working from all the VLANs. Prove it with two tests that succeed and two that fail.

<details>
<summary>What to expect</summary>

A standard ACL with just `permit 192.168.10.224 0.0.0.15`, and `access-class … in` on all the VTY lines. These succeed: `ssh -l tech 192.168.10.225` from `LAPTOP-CONS`; a ping to the router from the tablet. These fail: `ssh -l tech 192.168.10.193` from the tablet and `ssh -l tech 192.168.10.161` from Marta's PC, with a message saying that the connection was refused or closed. From the tablet, also try `192.168.10.225`: it fails just the same. It does not matter which of the router's addresses you use: what matters is **where** you come from.

</details>

<a id="ct-l55-01"></a>
**Your turn · CT-L55-01** · guests kept out of everything

Marta wants the customers on the Wi-Fi (VLAN 40, `192.168.10.0/25`) to browse the Internet but not to reach the office, the storeroom, the workshop floor, or management (VLANs 10, 20, 30, 99). The temporary filter that the technician set up in L50, which you will replace in L56, already takes care of this. Here, as an exercise on paper, get the same result with standard ACLs only.

1. Which subinterfaces must you use, and in which direction?
2. `.10` already has `PROTECT-OFFICE`. What do you do? Write the commands.
3. Write the ACL for the other three VLANs and apply it.
4. What convinces you that a standard ACL is not the best tool here?

<details>
<summary>Solution</summary>

1. Close to each destination: **outbound** on `.10`, `.20`, `.30`, and `.99`. Inbound on `.40`, the guests would lose the Internet.
2. There is room for **one** ACL per direction: applying a new one would remove the protection against the storeroom. You **add an entry** to the existing one, before `permit any`:

```text
ip access-list standard PROTECT-OFFICE
 25 deny 192.168.10.0 0.0.0.127
```

3. The other three can use the same list:

```text
ip access-list standard NO-GUEST
 deny 192.168.10.0 0.0.0.127
 permit any
interface GigabitEthernet0/0/1.20
 ip access-group NO-GUEST out
interface GigabitEthernet0/0/1.30
 ip access-group NO-GUEST out
interface GigabitEthernet0/0/1.99
 ip access-group NO-GUEST out
```

4. You have to apply ACLs in four places on every router, and you must remember every other network (voice, cameras, body shop) yourself. With an **extended** ACL, which sees the destination, **one** list inbound on `.40` is enough: that tool is in L56.

A good answer also notices that the guests can still reach **the router's own** addresses: for SSH, `MGMT-VTY` takes care of that.

</details>

---

<a id="l55_10"></a>
## 55.10 Explain it in your own words

<a id="e-l55-01"></a>
**Explain it in your own words · E-L55-01** · *open answer*

Explain to Marta, in 5–7 lines, what Friday evening's rule does, why the label printer still works, and why the tablets can no longer open the shop software. Use the words order, source, and exception.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that the router reads the entries in **order** and stops at the first one that matches;
- explains the **exception** for the label printer, written before the ban;
- explains that the rule looks only at the **source**, so it cannot tell the shop server from the other computers in the office;
- does not promise more than the ACL does.

**Example:** “I put a doorman at the office door, with a sheet of paper. The doorman reads the lines in order and stops at the first one that is about you. The first is an exception: the label printer gets in. The second says: anyone else who comes from the storeroom stays out. The third: everybody else may pass. But the doorman sees only where you come from, the source, and does not ask where you are going, so there is no way to tell the tablet ‘you may go in, but only as far as the shop server’. For that we need a doorman who reads the whole ticket, and we will put one there next time.”

</details>

---

<a id="l55_r2"></a>
## Summary

- An **ACL** is read in **order**; the **first match** decides; at the bottom there is an **implicit `deny`**. Exceptions first, general rule after, `permit any` if everyone else must get through.
- A **standard** ACL sees only the **source**. Numbers **1–99** and **1300–1999**, or a name (`ip access-list standard NAME`).
- **Wildcard:** 0 = must match, 1 = does not matter; for a block, **255 − mask**. `host X` = `X 0.0.0.0`; `any` = `0.0.0.0 255.255.255.255`.
- You apply it with `ip access-group NAME in|out`, with the direction seen **from the router**; one per interface and per direction. `out` does not check the packets generated by the router.
- **Placement:** standard ACLs close to the **destination** (outbound toward the network you want to protect). Always check the **return** traffic too: this ACL has no memory.
- **Edit** it with sequence numbers: `15 permit …`, `no 15`. `no access-list 50 …` deletes the whole list.
- **Check** it: `show access-lists` (entries and counters), `show ip interface` (where and in which direction).
- **VTY:** `access-class NAME in` on all the lines: SSH over IPv4 only from VLAN 99. IPv6 has a separate command (L56).

---

<a id="l55_v"></a>
## 55.11 Lesson quiz

Twelve questions; the last four review L34, L36, L45, and L54. Write down how sure you are, then check your answers in section 55.12.

<a id="v-l55-01"></a>
### V-L55-01 · matching

Match each source address to the entry of this ACL that decides.

```text
Standard IP access list FILTER
    10 deny   172.16.8.20
    20 permit 172.16.8.0, wildcard bits 0.0.0.63
    30 deny   172.16.8.0, wildcard bits 0.0.0.255
    40 permit any
```

| Source | Entry |
| --- | --- |
| 1. `172.16.8.64` | a. entry 10 |
| 2. `172.16.9.5` | b. entry 20 |
| 3. `172.16.8.20` | c. entry 30 |
| 4. `172.16.8.63` | d. entry 40 |

<a id="v-l55-02"></a>
### V-L55-02 · single choice

A standard ACL applied to an interface ends with `permit any`. Someone deletes that entry. What happens to a packet that no other entry describes?

- **A.** It passes, as before.
- **B.** It is dropped by the implicit `deny`.
- **C.** It is decided by the last entry left.
- **D.** It is decided by the routing table.

<a id="v-l55-03"></a>
### V-L55-03 · calculation

Write the address and wildcard for: (a) `10.4.0.0/22`; (b) `192.168.50.64/26`; (c) the single host `192.168.50.9`. For (a) and (b), also give the last address.

<a id="v-l55-04"></a>
### V-L55-04 · single choice

Which entry denies the whole network `192.168.30.0/24` in a standard ACL?

- **A.** `access-list 100 deny 192.168.30.0 0.0.0.255`
- **B.** `access-list 20 deny host 192.168.30.0`
- **C.** `access-list 20 deny 192.168.30.0 255.255.255.0`
- **D.** `access-list 20 deny 192.168.30.0 0.0.0.255`

<a id="v-l55-05"></a>
### V-L55-05 · put in order

You want: the host `10.1.1.5` allowed, the rest of the network `10.1.1.0/24` blocked, the rest of the network `10.1.0.0/16` allowed, and everyone else blocked and counted. Put the entries in order.

- **A.** `deny any`
- **B.** `permit 10.1.0.0 0.0.255.255`
- **C.** `permit host 10.1.1.5`
- **D.** `deny 10.1.1.0 0.0.0.255`

<a id="v-l55-06"></a>
### V-L55-06 · find the mistake

To block the storeroom from the office, a colleague writes this. Right afterward, the storeroom can no longer browse the Internet or reach any other VLAN. Find the two mistakes.

```text
ip access-list standard BLOCK
 deny 192.168.10.192 0.0.0.15
interface GigabitEthernet0/0/1.20
 ip access-group BLOCK in
```

<a id="v-l55-07"></a>
### V-L55-07 · multiple choice (more than one correct answer)

Which statements about `access-class … in` are true? Select all the correct answers.

- **A.** You configure it on the VTY lines.
- **B.** It also blocks pings to the router.
- **C.** It checks the source of whoever opens the session, whichever router address they use.
- **D.** It replaces the password: whoever is permitted gets in without authenticating.
- **E.** Applied to the VTY lines, it does not limit access from the console.

<a id="v-l55-08"></a>
### V-L55-08 · scenario

You applied `PROTECT-OFFICE` only to `R1-GARAGE`. A month later R1 fails, `R2-GARAGE` takes over, and a storeroom tablet opens the shared folder on an office PC. Why? How do you prevent it?

<a id="v-l55-09"></a>
### V-L55-09 · review L34 · single choice

A router has the routes `10.0.0.0/8` and `10.1.1.0/24`, in this order in the table. A packet is going to `10.1.1.5`. Which one does the router use, and why?

- **A.** The `/8`, because it comes first in the list.
- **B.** The `/8`, because it contains more addresses.
- **C.** The `/24`, because it has the longest prefix.
- **D.** The `/24`, because it is the last one that matches.

<a id="v-l55-10"></a>
### V-L55-10 · review L36 · single choice

Which command ties the subinterface `G0/0/1.20` to VLAN 20?

- **A.** `encapsulation dot1Q 20`
- **B.** `switchport access vlan 20`
- **C.** `ip access-group 20 in`
- **D.** None: the `.20` in the name is enough.

<a id="v-l55-11"></a>
### V-L55-11 · review L45 · single choice

A packet from `192.168.11.70` does not match any entry of ACL 1, which is used **only** in `ip nat inside source list 1 …`. What does the router do with the packet when it is going to the Internet?

- **A.** It drops it, because of the implicit `deny`.
- **B.** It sends it out without translating the address.
- **C.** It translates it with the first free port.
- **D.** It returns it to the sender with an error.

<a id="v-l55-12"></a>
### V-L55-12 · review L54 · true or false, with reasons

“With the list `group MGMT-TACACS local`, if the server rejects the consultant's password, the router tries the local users.”

---

<a id="l55_s"></a>
## 55.12 Explained solutions

<a id="s-v-l55-01"></a>
### Solution V-L55-01

**1–c, 2–d, 3–a, 4–b.** `.64` is just outside the block of entry 20 (`.0`–`.63`) and falls into entry 30: dropped. `172.16.9.5` has a different third octet: entry 40, it passes. `.20` stops at entry 10, even though entry 20 would permit it. `.63` is the last address covered by entry 20: it passes. Reread [55.2](#l55_2) and [55.3](#l55_3).

<a id="s-v-l55-02"></a>
### Solution V-L55-02

**Correct answer: B.**

- **A.** It passed precisely because of `permit any`.
- **B.** Correct: no entry matches, so the “deny everything else” that you cannot see applies.
- **C.** An entry decides only the packets it describes: being the last one gives it no extra powers.
- **D.** The routing table chooses the path; it does not save a packet dropped by an ACL.

Reread [55.2](#l55_2).

<a id="s-v-l55-03"></a>
### Solution V-L55-03

(a) `10.4.0.0 0.0.3.255`: 255 − 252 = 3; last `10.4.3.255`. (b) `192.168.50.64 0.0.0.63`: 64 + 63 = 127, last `192.168.50.127`. (c) `host 192.168.50.9`, that is, `192.168.50.9 0.0.0.0`. Reread [55.3](#l55_3).

<a id="s-v-l55-04"></a>
### Solution V-L55-04

**Correct answer: D.**

- **A.** 100 is a number for an **extended** ACL, which also needs a protocol and a destination: IOS refuses the entry.
- **B.** `host` means a single address, and here it is the network address.
- **C.** `255.255.255.0` is the mask. As a wildcard, it would select the addresses of any network that end in `.0`.
- **D.** Correct: 20 is between 1 and 99, and the wildcard of a /24 is `0.0.0.255`.

Reread [55.4](#l55_4).

<a id="s-v-l55-05"></a>
### Solution V-L55-05

**Correct order: C, D, B, A.** From the most specific to the most general: the host, its /24, the /16 that contains it, everything else. With B before D, the whole network `10.1.1.0/24` would pass. `deny any` repeats the implicit `deny`, but it also **counts**. Reread [55.2](#l55_2) and [55.7](#l55_7).

<a id="s-v-l55-06"></a>
### Solution V-L55-06

First mistake: **`permit any`** is missing, so the list drops everything. Second: it is **close to the source**, inbound on `.20`, and it cuts the storeroom off from every destination. Adding `permit any` alone would not be enough: the `deny` would still block the storeroom from the Internet and from the other VLANs. The solution: add `permit any` and move the ACL **outbound** on `G0/0/1.10` (and remember the exception for the label printer). Reread [55.5](#l55_5).

<a id="s-v-l55-07"></a>
### Solution V-L55-07

**Correct answers: A, C, E.**

- **A.** Correct: `line vty …`, then `access-class NAME in`.
- **B.** Ping does not use the VTY lines.
- **C.** Correct: this is the advantage over an ACL on every interface.
- **D.** Whoever is permitted still has to authenticate (L25, L54): these are two layers.
- **E.** Correct: the console is a different line.

Reread [55.8](#l55_8).

<a id="s-v-l55-08"></a>
### Solution V-L55-08

ACLs do **not** copy themselves from one router to another: HSRP shares the gateway address, not the configuration. `R2-GARAGE` does not have the filter, and when R2 becomes active the storeroom can see everything again. You prevent this by configuring the same ACL, outbound on R2's `G0/0/1.10`, and testing it with R1 powered off at an agreed time. Reread [55.6](#l55_6).

<a id="s-v-l55-09"></a>
### Solution V-L55-09

**Correct answer: C.**

- **A.** Order matters in **ACLs**, not in the routing table.
- **B.** More addresses means less specific: that is why it loses.
- **C.** Correct: among the routes that contain the destination, the longest prefix wins.
- **D.** The route is right, the reason is not: the position in the list does not matter.

Reread [34.4 in L34](L34_router_decide.md#l34_4).

<a id="s-v-l55-10"></a>
### Solution V-L55-10

**Correct answer: A.**

- **A.** Correct: it ties the subinterface to the frames with tag 20.
- **B.** This is a command for the ports of a **switch**.
- **C.** It would apply ACL number 20: it has nothing to do with the VLAN.
- **D.** The number in the name is only there to help the people who read it.

Reread [36.3 in L36](L36_inter_vlan.md#l36_3).

<a id="s-v-l55-11"></a>
### Solution V-L55-11

**Correct answer: B.**

- **A.** This would happen if the ACL were applied to an interface with `ip access-group`; here it works as a selector.
- **B.** Correct: “not selected” means “not translated”. The packet leaves with its private address, and the replies do not come back.
- **C.** PAT translates only what the list selects.
- **D.** The router reports no error: the NAT rule simply does not apply to this packet.

Reread [45.5 in L45](L45_nat.md#l45_5).

<a id="s-v-l55-12"></a>
### Solution V-L55-12

**False.** A rejection is an **answer**: the decision has been made. The router tries the next method only if the server **does not respond**. It is similar to the logic of ACLs: whoever decides first settles the matter. Reread [54.5 in L54](L54_aaa.md#l54_5).

---

<a id="l55_k"></a>
## 55.13 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L55-01 | The three rules for reading an ACL? | In order; first match; implicit `deny` at the bottom |
| K-L55-02 | What does a standard ACL check? | Only the source IP address |
| K-L55-03 | Numbers for standard ACLs? | 1–99 and 1300–1999 |
| K-L55-04 | In a wildcard, what do 0 and 1 mean? | 0 = the bit must match; 1 = it does not matter |
| K-L55-05 | Wildcards for /25, /27, /28, /30? | `0.0.0.127`, `0.0.0.31`, `0.0.0.15`, `0.0.0.3` |
| K-L55-06 | `host X` and `any` written out in full? | `X 0.0.0.0` and `0.0.0.0 255.255.255.255` |
| K-L55-07 | Where do you put a standard ACL, and why? | Close to the destination: it sees only the source, and closer to the source it would block everything |
| K-L55-08 | How do you insert an entry between 10 and 20? | `ip access-list standard NAME`, then `15 permit …` |
| K-L55-09 | Which command tells you where an ACL is applied? | `show ip interface` (the counters are in `show access-lists`) |
| K-L55-10 | How do you limit who can open SSH to a device? | A standard ACL with `access-class NAME in` on the VTY lines |

---

<a id="l55_f"></a>
## Lesson sources

- Cisco, *Security and VPN Configuration Guide*, IOS XE 17.x, and *ACLs Configuration Guide*, Catalyst 9000 (overview of ACLs, numbered and named standard ACLs, sequence numbers, `access-class`).
- Cisco, *Application Services Configuration Guide, Cisco IOS XE 17.x*, chapter *VRF Awareness Access Class Line* (`access-class` accepts numbered and named ACLs).
- Cisco, *Security Command Reference*, entries `access-class` and `show access-lists`; command reference, entry `show ip interface` (output format still to be checked on real IOS XE). Entries `access-list (IP standard)`, `ip access-list`, `ip access-group` → source not yet confirmed.
- Cisco, official exam topics for 200-301 v2.0, objective 4.6.

The counters in the outputs in 55.7 are examples. What IOS does with a host already covered by an earlier entry, and the order in which it shows hosts, vary between versions. The service tablet `192.168.10.194` is invented for the example.

---

[← Lesson 54 · AAA with TACACS+ and RADIUS](L54_aaa.md) · [Contents](../README.md#contents) · [Lesson 56 · Extended ACLs →](L56_acl_estese.md)
