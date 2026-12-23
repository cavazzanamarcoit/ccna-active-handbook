<a id="l20"></a>
# Lesson 20 · ARP: from IP to MAC

*Part III · Addresses and destinations*

| | |
| --- | --- |
| **Time** | About an hour and a half. The natural break is after section 20.4. |
| **You need** | A notebook. For activity 20.7, Packet Tracer and the terminal. |
| **Before this lesson** | [L12 How a switch learns and forwards](L12_switch.md) (broadcasts and the MAC address table) and [L13 IPv4: address, mask, and gateway](L13_ipv4.md) (the local-or-remote decision, the gateway). |
| **CCNA v2.0 exam** | Groundwork for 1.3 and 2.4: the link between IP and MAC addresses, the ARP table, what changes and what stays the same in a packet that crosses a router. |

**By the end of this lesson, you will be able to:**

1. explain **why** we need ARP: a device that knows the IP address has to find out the MAC address;
2. describe an **ARP request** (broadcast) and an **ARP reply** (unicast), with their fields;
3. predict **whose** MAC address a host asks for: the recipient's if it is local, the **gateway's** if it is remote;
4. read a PC's **ARP table** and know how long its entries last, on PCs and on Cisco devices;
5. explain what changes at every hop (the MAC addresses) and what stays the same (the IP addresses).

---

<a id="l20_1"></a>
## 20.1 Today's problem: the first message of the day

The technician, the curious one from the capture in L11, has left Marta a present: a small program that records her PC's frames as soon as it is turned on. Every morning, when Marta sends the first print job of the day, the log shows **two lines** before the document itself:

| No. | Source | Destination | Type | Contents |
| --- | --- | --- | --- | --- |
| 1 | `00:1a:2b:3c:4d:5e` | `ff:ff:ff:ff:ff:ff` | ARP | Who has 192.168.10.31? Tell 192.168.10.23 |
| 2 | `a4:5e:60:0b:3c:9f` | `00:1a:2b:3c:4d:5e` | ARP | 192.168.10.31 is at a4:5e:60:0b:3c:9f |
| 3 | `00:1a:2b:3c:4d:5e` | `a4:5e:60:0b:3c:9f` | IPv4 | (the document for the printer) |

> “Every morning, before it prints, my PC asks everyone a question and the printer answers. Then it doesn't do it again for the rest of the day. What is this ritual?”

It is **ARP**, and you have already come across it without knowing: it is the reason why the first ping in L02 sometimes got lost. Today you will understand why it exists, what it asks, and why the “ritual” is not repeated with every print job.

<a id="l20_p"></a>
### Take a guess

<a id="p-l20-01"></a>
**Take a guess · P-L20-01** · *prediction*

Marta's PC (`192.168.10.23/24`) has to send a packet to the supplier's website, `203.0.113.80`. Which device's MAC address does it ask for with ARP?

- **A.** The gateway, `192.168.10.1`.
- **B.** The supplier's server, `203.0.113.80`.
- **C.** None: ARP is not needed for remote destinations.
- **D.** The DNS server.

<a id="p-l20-02"></a>
**Take a guess · P-L20-02** · *prediction*

A packet goes from Marta's PC to a server on the Internet, through the provider's box and many other routers. What stays the same during the trip?

- **A.** The source and destination MAC addresses.
- **B.** Both the MAC addresses and the IP addresses.
- **C.** The source and destination IP addresses (except for NAT).
- **D.** Neither the MAC addresses nor the IP addresses.

The answers will come in sections 20.4 and 20.5.

<a id="l20_r"></a>
### What you need to know already

<a id="r-l20-01"></a>
**Quick check · R-L20-01**

What does a switch do with a frame whose destination is `ff:ff:ff:ff:ff:ff`?

<details>
<summary>Feedback</summary>

It **floods** it out all ports except the ingress port. Reread [12.3 in L12](L12_switch.md#l12_3).

</details>

<a id="r-l20-02"></a>
**Quick check · R-L20-02**

A host is sending to a remote destination: which destination MAC address does it put in the frame?

<details>
<summary>Feedback</summary>

The **gateway's**. The destination IP address in the packet is still that of the final destination. Reread [13.5 in L13](L13_ipv4.md#l13_5).

</details>

---

<a id="l20_2"></a>
## 20.2 The gap between two addresses

Let's sum up what Marta's PC knows when it has to print:

- the printer's **IP address**, `192.168.10.31`: the technician entered it in the PC's printer settings;
- that the printer is **local** (L13): the PC must deliver to it directly;
- that delivering on the local network takes a **frame**, and a frame needs a destination **MAC address** (L11).

But the PC **does not know** the printer's MAC address. Nobody has told it. The IP address is a logical address, chosen by whoever manages the network; the MAC address is in the network card. We need a way to get from the first to the second.

That way is **ARP** (*Address Resolution Protocol*): “I know the IP address; who can tell me the MAC address?”. It is a tiny protocol that lives between Layer 2 and Layer 3: it travels directly inside an Ethernet frame, with the Type field set to **`0x0806`** (L11), and not inside an IP packet.

---

<a id="l20_3"></a>
## 20.3 Request and reply

ARP works with two messages.

**The request** (*ARP request*). The PC does not know who to ask, so it asks **everyone**: the frame's destination is the **broadcast** address `ff:ff:ff:ff:ff:ff`. Inside, the message says, in essence: “I am `192.168.10.23`, and my MAC address is `00:1a:2b:3c:4d:5e`. Who has `192.168.10.31`?”.

**The reply** (*ARP reply*). Everyone receives the request (the switch floods it) and everyone opens it, but **only** the device with the requested IP address replies. The printer replies **only to the PC**, in **unicast**: it already knows the PC's MAC address, because it was written in the request. “I am `192.168.10.31`, and my MAC address is `a4:5e:60:0b:3c:9f`.”

<a id="t-l20-01"></a>
**Table 20.1 · T-L20-01** · the main fields of ARP

| Field | Request | Reply |
| --- | --- | --- |
| Operation | 1 (request) | 2 (reply) |
| Sender MAC address | `00:1a:2b:3c:4d:5e` (PC) | `a4:5e:60:0b:3c:9f` (printer) |
| Sender IP address | `192.168.10.23` | `192.168.10.31` |
| Target MAC address | `00:00:00:00:00:00` (unknown: this is the very thing being asked) | `00:1a:2b:3c:4d:5e` |
| Target IP address | `192.168.10.31` | `192.168.10.23` |
| **Frame:** destination MAC address | `ff:ff:ff:ff:ff:ff` (broadcast) | `00:1a:2b:3c:4d:5e` (unicast) |

Notice two details. In the request, the “target MAC address” field is all zeros, because that is what the PC is asking for. And the **frame** that carries the request is a broadcast, while the frame that carries the reply is a unicast.

<a id="f-l20-01"></a>
**Figure 20.1**

![Marta's PC sends an ARP request as a broadcast: the switch delivers it to everyone, but only the printer replies, with a unicast reply that contains its MAC address. The PC saves the match between IP address and MAC address in its ARP table and sends the document directly to the printer.](../figure/L20/F-L20-01.svg)

The ARP request goes to everyone as a broadcast; only the device with the requested IP address replies, in unicast. Meanwhile, the switch learns where both of them are.

<a id="q-l20-01"></a>
**Stop and try · Q-L20-01** · *multiple choice (more than one correct answer)*

Which statements about ARP are true? Select all the correct answers.

- **A.** The ARP request travels in a broadcast frame.
- **B.** The ARP reply travels in a broadcast frame.
- **C.** Every device on the network receives the request, but only the one with the requested IP address replies.
- **D.** ARP travels inside an IPv4 packet.
- **E.** The Type field of a frame that carries ARP is `0x0806`.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct.
- **B.** The reply is unicast: the device that replies already knows who sent the request.
- **C.** Correct.
- **D.** ARP sits directly in the Ethernet frame, with no IP header.
- **E.** Correct.

</details>

---

<a id="l20_4"></a>
## 20.4 The ARP table, and whose MAC address to ask for

Asking everyone a question for every single packet would be a waste. So each device keeps an **ARP table** (or ARP *cache*): the list of IP → MAC matches it has discovered recently. Before asking, it looks there. If it finds the entry, it uses the MAC address right away; if it does not, it asks.

Entries do not stay forever: they expire, because a device can change its network card or its address. On PCs they last from a few seconds to several minutes, depending on the system and on how much they are used; on Cisco devices, by default, **4 hours**.

This explains Marta's “ritual”. In the morning her PC's ARP table is empty (the PC has been off), so the first print job triggers a request. For the rest of the day the PC does not start from scratch: when the printer's entry gets old, the system can check it with a question sent **only** to the printer, not to everyone (Linux, for example, starts this way). It also explains why the first ping in L02 sometimes gets lost: while PC0 is waiting for the ARP reply, the first ping request can be dropped.

**Whose MAC address does the PC ask for?** This is where the decision from L13 comes back.

- **Local** destination → ARP for the **recipient's** IP address.
- **Remote** destination → ARP for the **gateway's** IP address. The PC does not need the distant server's MAC address (and could not even get it: broadcasts do not cross routers). It needs the MAC address of the first “mail carrier”, the gateway.

Here is the answer to **P-L20-01**: it is **A**. The PC asks for the MAC address of the **gateway**, `192.168.10.1`. A request for `203.0.113.80` (**B**) would get no reply: nobody on the local network has that IP address. ARP is needed for remote destinations too (**C**); it is just that it asks about the gateway. And DNS (**D**) translates names into IP addresses, not IP addresses into MAC addresses (L44).

<a id="es-l20-01"></a>
**Worked example · ES-L20-01** · three destinations, three lines of reasoning

Marta's PC (`192.168.10.23/24`, gateway `192.168.10.1`) has just been turned on and its ARP table is empty. It sends three packets, one after another.

| Destination | Local or remote? | ARP for… | Frame: destination MAC address | Packet: destination IP address |
| --- | --- | --- | --- | --- |
| Shop server `192.168.10.10` | local | `192.168.10.10` | the server's MAC address | `192.168.10.10` |
| Supplier's website `203.0.113.80` | remote | `192.168.10.1` | the MAC address of the provider's box | `203.0.113.80` |
| Update server `198.51.100.20` | remote | **no request**: the gateway's MAC address is already in the table | the MAC address of the provider's box | `198.51.100.20` |

After the three packets, the ARP table has **two** entries: the shop server and the gateway. There is no entry for the servers on the Internet.

**The reasoning in brief:** first the local-or-remote decision; then ARP for the recipient or for the gateway; and before asking, check the table.

<a id="cg-l20-01"></a>
**Guided case · CG-L20-01** · the diagnostic station with the wrong gateway

Remember the diagnostic station from L13 (`192.168.10.40/24`, wrong gateway `192.168.1.1`)? Fill in the blanks.

1. To send a packet to the Internet, the station decides that the destination is **____** and that it must use ARP for **____**.
2. But is `192.168.1.1`, from its point of view, on its own network? **____**.
3. What happens next depends on the system: it may stop before it even sends the ARP request, or it may send it. But on the garage's network **____** has the address `192.168.1.1`. Either way, the station is missing the gateway's **____**.

<details>
<summary>Feedback</summary>

1. **Remote**; ARP for **the gateway, `192.168.1.1`**.
2. **No**: `192.168.1.1` AND 255.255.255.0 = `192.168.1.0`, which is different from `192.168.10.0`.
3. **Nobody** has that address, so the gateway's **MAC address** is missing: without it, packets for the Internet cannot leave. A router with *proxy ARP* enabled may reply anyway and hide the mistake ([37.6 in L37](L37_statiche_ipv4.md#l37_6)), but the gateway setting still has to be corrected.

</details>

> **Break.** Stop here if you need to. When you come back, answer these: why is the ARP reply unicast? For a remote destination, whose MAC address does the host ask for?

---

<a id="l20_5"></a>
## 20.5 What changes at every hop

Let's follow a packet from Marta's PC to a server on the Internet, through the provider's box and one of the provider's routers. Each stretch of the trip, from one of these devices to the next, is called a *hop*.

<a id="t-l20-02"></a>
**Table 20.2 · T-L20-02** · the addresses on each hop

| Hop | Source MAC address | Destination MAC address | Source IP address | Destination IP address |
| --- | --- | --- | --- | --- |
| PC → provider's box | Marta's PC | provider's box (office side) | `192.168.10.23` | `203.0.113.80` |
| provider's box → provider's router | provider's box (line side) | provider's router | `198.51.100.37` (NAT, L45) | `203.0.113.80` |
| … other routers … | changes on every hop | changes on every hop | `198.51.100.37` | `203.0.113.80` |

Here is the answer to **P-L20-02**: it is **C**. The **IP addresses** stay the same for the whole trip: they say where the packet comes from and where it is going. The **MAC addresses**, on the other hand, change on **every** hop (**A** and **B** are wrong). As you saw in L07, each router removes the frame it received and builds a new one, with its own MAC address as the source and the MAC address of the next device as the destination (found with ARP, if needed). Not everything changes (**D**).

The only exception for the IP addresses is **NAT** in the provider's box (L14, L45): the private source IP address is replaced with the public one on the way out to the Internet. From then on it stays the same.

<a id="f-l20-02"></a>
**Figure 20.2**

![A packet travels from the PC to a server through several routers. At each router the outer frame is replaced with a new one, with different MAC addresses; the packet's IP addresses stay the same, except for the source address, which NAT replaces in the modem-router.](../figure/L20/F-L20-02.svg)

The IP packet crosses the routers with the same IP addresses; the frame wrapped around it is rebuilt on every hop, with new MAC addresses.

<a id="q-l20-02"></a>
**Stop and try · Q-L20-02** · *single choice*

A frame leaves the provider's box for the provider's router, carrying a packet for `203.0.113.80`. What is its destination MAC address?

- **A.** The MAC address of the server `203.0.113.80`.
- **B.** The MAC address of Marta's PC.
- **C.** `ff:ff:ff:ff:ff:ff`.
- **D.** The MAC address of the provider's router.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The server is many routers away: the frame only gets as far as the next router.
- **B.** That is the source on the first hop, not the destination on this one.
- **C.** The broadcast address is used for the ARP request, not to deliver the packet.
- **D.** Correct: the MAC address of the **next** device along the way.

</details>

---

<a id="l20_6"></a>
## 20.6 Good to know: gratuitous ARP and conflicts

**Gratuitous ARP.** When a device has just been turned on, or when it changes its address, it can send an ARP request **for its own IP address**. It does not expect a reply: the purpose is to announce to everyone “`192.168.10.31` is now at this MAC address”, so that the other devices update their tables. If someone **does reply**, it means that another device is already using that IP address: this is an **address conflict**, and the system warns you (Windows shows an “IP address conflict” message).

**One IP address, two MAC addresses.** Suppose you look at the ARP table and see the MAC address for the gateway's IP address change all the time, or another device appear with the same MAC address as the gateway. Something is wrong: either an address conflict, or someone **pretending** to be the gateway to intercept traffic (*ARP spoofing*). You will see the defenses, such as *Dynamic ARP Inspection* on Cisco switches, in Part VIII.

**What about IPv6?** ARP does not exist in IPv6. The same job is done by **Neighbor Discovery**, with ICMPv6 messages sent to a small multicast group instead of a broadcast: you will see it in L21.

---

<a id="l20_7"></a>
## 20.7 ARP live

<a id="a-l20-01"></a>
**Activity · A-L20-01** · your computer's ARP table

These commands only **look**; they change nothing.

| System | Command |
| --- | --- |
| Windows | `arp -a` |
| macOS | `arp -a` |
| Linux | `ip neigh` |

1. Read the table. Can you find your gateway's IP address (A-L13-01)? With which MAC address?
2. Ping another device on your network (your phone, for example, if you know its IP address) and read the table again: is there a new entry?
3. Ping a site on the Internet (for example `ping 1.1.1.1`) and read it again: is there an entry for `1.1.1.1`?

<details>
<summary>What to expect</summary>

1. Yes: the gateway is almost always there, because the computer uses it all the time. On Windows its entry is marked “dynamic”; you will also find “static” entries for broadcast and multicast addresses, which the system writes by itself.
2. Yes, a new entry for that device (on Linux with the state `REACHABLE` or `STALE`).
3. **No**: `1.1.1.1` is remote. The computer used the gateway's MAC address, already in the table. This confirms what you read in 20.4.

</details>

<a id="a-l20-02"></a>
**Activity · A-L20-02** · ARP in Packet Tracer

1. Open `L02_primo_lab.pkt` (with the original addresses, as at the end of A-L16-01). Switch to **Simulation** and, in *Edit Filters*, leave **ARP** and **ICMP** visible.
2. In PC0's Command Prompt, type `arp -a`: is the table empty? If not, clear it with `arp -d`.
3. Run `ping 192.168.1.11` and step forward one event at a time. Count the ARP envelopes: how many go to everyone, and how many to just one device?
4. Click the ARP reply envelope and look at the fields (on the tab with the outgoing details).
5. When the ping has finished, run `arp -a` on PC0. Then do the same on PC1: has it learned something too?

<details>
<summary>What to expect</summary>

One ARP request, which the switch copies to PC1 and PC2, and a single reply, from PC1 to PC0. In the details of the reply you find the four address fields from T-L20-01. At the end, PC0's table contains PC1's address with its MAC address. **PC1** has an entry for PC0 too: it learned PC0's IP and MAC addresses from the request itself, where they were written. This is one of the reasons why the ARP reply can be unicast, and why the ping reply does not need another ARP request.

The `arp -d` command is available on Packet Tracer PCs; if your version does not have it, close the file and open it again to start with empty tables.

</details>

<a id="ct-l20-01"></a>
**Your turn · CT-L20-01** · the server that moved

Imagine this scene: one Friday evening the technician replaces the shop server with a new one, and gives it the **same IP address** as the old one, `192.168.10.10`. On Monday everything works. But a less experienced technician, at another company, does the same thing in the middle of the morning, with the PCs turned on. For a few minutes some PCs “can't see” the new server; then suddenly they can. Explain why, and how gratuitous ARP can prevent the problem.

<details>
<summary>Solution</summary>

The PCs that are on have this entry in their **ARP table**: `192.168.10.10` → **MAC address of the old server**. They keep sending frames to that MAC address, which is no longer on the network: the switch floods the frames (the MAC address is unknown, L12), but nobody accepts them. When the entry **expires**, the PC sends the ARP request again, receives the new MAC address, and everything works again: that explains the “then suddenly they can”.

On Monday, at the garage, the problem did not appear because the PCs had been turned off: their tables were empty.

If the new server sends a **gratuitous ARP** for `192.168.10.10` when it starts up, the PCs that receive it update their entry immediately, and the problem disappears. Many systems do this on their own; where they do not, just clear the PCs' ARP tables or wait for the entry to expire.

</details>

---

<a id="l20_8"></a>
## 20.8 Explain it in your own words

<a id="e-l20-01"></a>
**Explain it in your own words · E-L20-01** · *open answer*

Explain the morning “ritual” to Marta in 5–7 lines: why the PC asks everyone, why only the printer replies, and why it does not happen again with every print job. Use the words IP address, MAC address, and table.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the PC knows the printer's **IP address** but, to send something on the local network, it needs the **MAC address**;
- explains the question to everyone (broadcast) and the reply from the printer alone;
- explains the ARP **table**, which avoids repeating the question and is emptied when the PC is turned off.

**Example:** “The PC knows the printer's IP address, but on the office network letters are delivered using the MAC address, the serial number of the network card. In the morning it doesn't remember it, because it forgot everything when it was turned off, so it asks everyone out loud: ‘who has this address?’. Everyone hears, but only the printer replies. The PC writes the answer down in a table, and uses that for the rest of the day.”

</details>

---

<a id="l20_r2"></a>
## Summary

- **ARP** finds the **MAC address** that matches an **IP address** on the local network. It travels directly in the Ethernet frame, Type **`0x0806`**.
- **Request** as a **broadcast** (`ff:ff:ff:ff:ff:ff`), with the target MAC address set to zero; **reply** in **unicast**, only from the device that has the IP address.
- **ARP table:** IP → MAC matches discovered recently; a device checks it before asking; entries expire (PCs: seconds or minutes; Cisco: 4 hours). `arp -a` (Windows, macOS), `ip neigh` (Linux).
- **Local** destination → ARP for the recipient; **remote** → ARP for the **gateway**. A correctly configured PC never sends an ARP request for an IP address on another network. (For routers there is an exception: you will see it in L37.)
- At every hop the **MAC addresses change**, the **IP addresses stay the same** (except for NAT).
- **Gratuitous ARP:** a device announces its own IP address; if someone replies, there is a conflict. **ARP spoofing:** a fake gateway (defenses in Part VIII). In IPv6, ARP is replaced by **Neighbor Discovery** (L21).

---

<a id="l20_v"></a>
## 20.9 Lesson quiz

Ten questions; the last three review L11, L12, and L16. Write down how sure you are, then check your answers in section 20.10.

<a id="v-l20-01"></a>
### V-L20-01 · single choice

Inside the ARP request message (not in the frame header), what is the value of the “target MAC address” field?

- **A.** `00:00:00:00:00:00`
- **B.** `ff:ff:ff:ff:ff:ff`
- **C.** The gateway's MAC address
- **D.** The sender's MAC address

<a id="v-l20-02"></a>
### V-L20-02 · scenario

A PC with `10.0.5.20/24` and gateway `10.0.5.1` has to reach `10.0.6.20`. Which IP address does it send the ARP request for? Which destination MAC address will the frame carrying the packet have?

<a id="v-l20-03"></a>
### V-L20-03 · put in order

Put in order the steps a PC with an empty ARP table takes to send the first packet to a local host.

- **A.** It receives the ARP reply in unicast and writes the entry in the table.
- **B.** It decides that the destination is local.
- **C.** It sends the packet in a frame with the recipient's MAC address.
- **D.** It looks for the IP address in the ARP table and does not find it.
- **E.** It sends the ARP request as a broadcast.

<a id="v-l20-04"></a>
### V-L20-04 · true or false, with reasons

“After you visit ten different websites, the PC's ARP table contains the MAC addresses of the ten servers.”

<a id="v-l20-05"></a>
### V-L20-05 · single choice

A packet crosses three routers to reach its destination. How many times is the Ethernet frame that carries it rebuilt after it has left the source PC?

- **A.** Never
- **B.** Once
- **C.** Three times, once per router
- **D.** It depends on the number of switches

<a id="v-l20-06"></a>
### V-L20-06 · find the mistake

A student writes: “To reach `8.8.8.8`, the PC sends a broadcast ARP request asking who has `8.8.8.8`; the router forwards it across the Internet until the server replies with its MAC address”. Correct it.

<a id="v-l20-07"></a>
### V-L20-07 · open answer

After a successful ping from PC0 to PC1, PC1 also has an entry for PC0 in its ARP table, even though it never sent a request. How did it get it?

<a id="v-l20-08"></a>
### V-L20-08 · review L16 · scenario

In the garage's addressing plan, the office is `192.168.10.0/26` and the workshop floor is `192.168.10.64/26` (the plan from L16). An office PC, `.20`, wants to reach `.70`. Which IP address does it use ARP for, assuming the gateway is `.1`?

<a id="v-l20-09"></a>
### V-L20-09 · review L12 · single choice

When the printer sends the ARP reply to Marta's PC, what does the office switch learn?

- **A.** Nothing: ARP replies teach the switch nothing.
- **B.** That the printer's MAC address is behind the port where the reply came in.
- **C.** The printer's IP address.
- **D.** That Marta's PC is on the printer's port.

<a id="v-l20-10"></a>
### V-L20-10 · review L11 · single choice

How many bytes does an Ethernet frame carrying an ARP request (28 bytes of ARP data) take up, from the destination MAC address to the FCS?

- **A.** 60
- **B.** 28 + 18 = 46
- **C.** 28
- **D.** 46 + 18 = 64

---

<a id="l20_s"></a>
## 20.10 Explained solutions

<a id="s-v-l20-01"></a>
### Solution V-L20-01

**Correct answer: A.**

- **A.** Correct: it is unknown; it is the very thing being asked.
- **B.** That is the destination MAC address of the **frame**, not the field inside ARP.
- **C.** The gateway has nothing to do with it, unless the request is for the gateway; and even then the field is set to zero.
- **D.** The sender's MAC address goes in its own field.

<a id="s-v-l20-02"></a>
### Solution V-L20-02

`10.0.6.20` AND 255.255.255.0 = `10.0.6.0`, which is different from `10.0.5.0`: **remote**. ARP for **`10.0.5.1`** (the gateway); the frame's destination will be the **gateway's MAC address**, and the packet's destination will be the IP address `10.0.6.20`.

<a id="s-v-l20-03"></a>
### Solution V-L20-03

**Correct order: B, D, E, A, C.**

<a id="s-v-l20-04"></a>
### Solution V-L20-04

**False.** The servers are **remote**: the PC does not use ARP for them, only for the **gateway**. The table contains the gateway (and the local devices the PC has talked to), not the distant servers.

<a id="s-v-l20-05"></a>
### Solution V-L20-05

**Correct answer: C.**

- **A.** Every router removes the frame and builds a new one.
- **B.** It would be once with a single router.
- **C.** Correct: each router rebuilds the frame for the next hop.
- **D.** Switches forward frames without rebuilding them.

<a id="s-v-l20-06"></a>
### Solution V-L20-06

`8.8.8.8` is **remote**: the PC uses ARP for the **gateway**, not for `8.8.8.8`. And a router **does not forward** broadcasts (L12): an ARP request never leaves the local network. Nobody outside the distant server's own network needs its MAC address.

<a id="s-v-l20-07"></a>
### Solution V-L20-07

From PC0's **ARP request**: it contained the sender's IP and MAC addresses. PC1, which the question was about, saved that pair in its table before replying. So, when it has to send the ping reply, it already has PC0's MAC address.

<a id="s-v-l20-08"></a>
### Solution V-L20-08

`.70` is on the `.64/26` network, which is different from the office network (`.0/26`): **remote**. ARP for the **gateway `192.168.10.1`**. Reread [16.3 in L16](L16_subnetting_2.md#l16_3).

<a id="s-v-l20-09"></a>
### Solution V-L20-09

**Correct answer: B.**

- **A.** Every frame teaches the switch its source MAC address, ARP frames included.
- **B.** Correct.
- **C.** The switch does not read IP addresses.
- **D.** The switch learns the sender of the frame, that is, the printer.

Reread [12.2 in L12](L12_switch.md#l12_2).

<a id="s-v-l20-10"></a>
### Solution V-L20-10

**Correct answer: D.**

- **A.** 60 is the minimum frame **without** the 4 bytes of the FCS, which must be counted here.
- **B.** You forgot the padding: 46 is the **minimum for the data**, not for the frame.
- **C.** That is only the ARP data.
- **D.** Correct: 28 bytes of ARP are less than the minimum of 46, so padding is added to reach 46; 46 + 18 = **64**, the minimum frame.

Reread [11.2 in L11](L11_ethernet_frame_mac.md#l11_2).

---

<a id="l20_k"></a>
## 20.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L20-01 | What is ARP for? | Finding the MAC address that matches an IP address on the local network |
| K-L20-02 | ARP request and reply: broadcast or unicast? | Request broadcast; reply unicast |
| K-L20-03 | EtherType of ARP? | `0x0806` |
| K-L20-04 | For a remote destination, ARP for which device? | For the gateway |
| K-L20-05 | Commands for the ARP table? | `arp -a` (Windows, macOS); `ip neigh` (Linux) |
| K-L20-06 | Default lifetime of ARP entries on Cisco? | 4 hours |
| K-L20-07 | What changes and what stays the same at every hop? | The MAC addresses change; the IP addresses stay the same (except for NAT) |
| K-L20-08 | What is gratuitous ARP? | An announcement of a device's own IP address; a reply indicates a conflict |
| K-L20-09 | What replaces ARP in IPv6? | Neighbor Discovery (ICMPv6) |

---

<a id="l20_f"></a>
## Lesson sources

- D. Plummer, *An Ethernet Address Resolution Protocol*, RFC 826, 1982.
- S. Cheshire, *IPv4 Address Conflict Detection*, RFC 5227, 2008 (gratuitous ARP and conflicts).
- R. Braden (ed.), RFC 1122, 1989, § 2.3.2 (ARP cache).
- Cisco, *IP Addressing Configuration Guide, Cisco IOS XE 17.x*, ARP chapter: default timeout of 4 hours.
- Linux man-pages, *arp(7)* (unicast check of old entries): <https://man7.org/linux/man-pages/man7/arp.7.html>.
- Cisco, *Understand Proxy ARP*, document 13718, 2026: <https://www.cisco.com/c/en/us/support/docs/ip/dynamic-address-allocation-resolution/13718-5.html>.
- Cisco, official exam topics for 200-301 v2.0.

Marta's frame log is simplified: a real capture program, such as Wireshark, shows the same information in more detail. How long ARP entries last on PCs varies between systems and versions.

---

[← Lesson 19 · IPv6: prefixes and address assignment](L19_ipv6_prefissi.md) · [Contents](../README.md#contents) · [Lesson 21 · ICMP, ping, traceroute, and Neighbor Discovery →](L21_icmp_ping_traceroute.md)
