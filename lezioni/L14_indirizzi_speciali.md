<a id="l14"></a>
# Lesson 14 · Public, private, and special addresses

*Part III · Addresses and destinations*

| | |
| --- | --- |
| **Time** | About an hour and a quarter. The natural place for a break is after section 14.4. |
| **You need** | A notebook. For the activity in section 14.7, a terminal and a browser. |
| **Before this lesson** | [L13 IPv4: address, mask, and gateway](L13_ipv4.md): octets, prefix, network. |
| **CCNA v2.0 exam** | 1.3: private addresses (RFC 1918) and the special addresses to recognize when you troubleshoot. |

**By the end of this lesson, you will be able to:**

1. explain why there are **not enough** IPv4 addresses for everyone, and what has been done about it;
2. recognize **private** addresses (RFC 1918) at a glance and explain why they cannot go out to the Internet on their own;
3. recognize the **special** addresses: loopback, APIPA (`169.254`), documentation, `0.0.0.0`, limited broadcast, and the providers' shared address space;
4. understand what it means to find one of these addresses on a PC that is not working;
5. recognize the old **classes** A, B, and C, and say why they are no longer used today.

---

<a id="l14_1"></a>
## 14.1 Today's problem: the mysterious 169.254

**Ferri & Co.**, a small accounting firm, calls to report a fault. On Monday morning, the secretary's PC cannot reach the Internet or the document server. The other PCs work.

With your help over the phone, the secretary types `ipconfig` and reads this:

| Setting | Value |
| --- | --- |
| Autoconfiguration IPv4 Address | 169.254.37.112 |
| Subnet Mask | 255.255.0.0 |
| Default Gateway | *(empty)* |

For these addresses Windows uses a slightly different label from the usual one, with the word “Autoconfiguration” in it (the exact form varies between versions). That is already a clue. The firm's network is `192.168.1.0/24`. Nobody ever configured that address, `169.254.37.112`. So where does it come from? And what does it tell you about the fault?

<a id="l14_p"></a>
### Take a guess

<a id="p-l14-01"></a>
**Take a guess · P-L14-01** · *prediction*

Where do you think the address `169.254.37.112` comes from?

- **A.** From a virus that changed the settings.
- **B.** From the PC itself, which could not get an address from the network.
- **C.** From the provider, which assigned a public address to the PC.
- **D.** From a second router hidden in the network.

<a id="p-l14-02"></a>
**Take a guess · P-L14-02** · *prediction*

Almost every home and office in Italy uses addresses that start with `192.168.`. How is it possible that they do not “collide” on the Internet?

- **A.** Every provider checks that no two customers have the same `192.168` address.
- **B.** Those addresses are valid only inside the local network and do not travel on the Internet: they are replaced on the way out.
- **C.** They really do collide, but the Internet resolves the conflicts by itself.
- **D.** Every city has its own `192.168` addresses, different from those of other cities.

You will find the answers in sections 14.3 and 14.4.

<a id="l14_r"></a>
### What you need to know already

<a id="r-l14-01"></a>
**Quick check · R-L14-01**

What is the network address of `172.20.8.1/16`?

<details>
<summary>Feedback</summary>

**`172.20.0.0`**: with `/16` you keep the first two octets and set the others to zero. Reread [section 13.4 in L13](L13_ipv4.md#l13_4).

</details>

<a id="r-l14-02"></a>
**Quick check · R-L14-02**

What can a PC without a gateway reach?

<details>
<summary>Feedback</summary>

Only the devices on **its own network**. To get out of it, the PC needs the gateway. Reread [section 13.5 in L13](L13_ipv4.md#l13_5).

</details>

---

<a id="l14_2"></a>
## 14.2 Four billion are not enough

With 32 bits you can write 2³² = **4,294,967,296** addresses: a little over four billion. In the '80s that looked like an endless supply. Today there are more people than addresses, and each person has a phone, a computer, a TV, a watch…

The free IPv4 addresses have **run out**. The organization that distributes them worldwide (IANA) handed the last blocks to the regional registries in **2011**, and the registry for Europe (RIPE NCC) used up its own in 2019. Today you buy a public IPv4 address, rent it, or get it from your provider, and providers ration them.

To keep going, three remedies have been used. You will see them one by one:

1. **private addresses** with **NAT**: many networks reuse the same addresses internally (section 14.3 and L45);
2. more **careful** distribution, without the old classes (section 14.6);
3. the permanent remedy: **IPv6**, with 128-bit addresses (L18).

<a id="l14_3"></a>
## 14.3 Public and private

A **public** address is unique in the whole world and can travel on the Internet. Examples are the address of a web server, or the one the provider gives to the line side of the garage's box (the side connected to the Internet line).

A **private** address can be used only **inside** a local network. RFC 1918 reserves three blocks for this purpose, and **they are not valid on the Internet**: providers must neither accept them nor forward them.

<a id="t-l14-01"></a>
**Table 14.1 · T-L14-01** · private addresses (RFC 1918)

| Block | From… to… | Where you find it |
| --- | --- | --- |
| **`10.0.0.0/8`** | 10.0.0.0 – 10.255.255.255 | large companies with many networks |
| **`172.16.0.0/12`** | 172.16.0.0 – 172.31.255.255 | medium-sized companies, some lab networks |
| **`192.168.0.0/16`** | 192.168.0.0 – 192.168.255.255 | homes and small offices, like the garage |

The middle block is the tricky one. With `/12` the network portion is 12 bits long, that is, the first octet plus **4 bits** of the second. This is why the block goes from `172.16` to `172.31`, and is not “everything that starts with 172”. `172.15.0.1` and `172.32.0.1` are **public** addresses. You will understand why there are exactly 16 numbers once you are familiar with prefixes that end in the middle of an octet (L15).

Here is the answer to **P-L14-02**: it is **B**. Private addresses are valid only inside the local network. Millions of homes use `192.168.1.x` without disturbing each other, because each one uses those addresses only internally. On the way out, the box **replaces** the private address with its own public address. This is **NAT** (*Network Address Translation*), which you will see in L45. No provider checks its customers' `192.168` addresses (**A**), there are no conflicts to resolve (**C**), and geography has nothing to do with it (**D**).

<a id="f-l14-01"></a>
**Figure 14.1**

![Two homes both use the private address 192.168.1.10. As it passes through the modem-router, each packet gets the public address of that home, different from the other one; only public addresses travel on the Internet.](../figure/L14/F-L14-01.svg)

Two home networks with the same private addresses reach the Internet with two different public addresses: NAT replaces the address on the way out.

<a id="q-l14-01"></a>
**Stop and try · Q-L14-01** · *multiple choice (more than one correct answer)*

Which of these addresses are **private**? Select all the correct answers.

- **A.** `10.250.3.4`
- **B.** `172.20.1.1`
- **C.** `172.40.1.1`
- **D.** `192.169.1.1`
- **E.** `192.168.200.7`

<details>
<summary>Feedback</summary>

**Correct answers: A, B, E.**

- **A.** Correct: everything that starts with `10.` is private.
- **B.** Correct: 20 is between 16 and 31.
- **C.** 40 is outside the range 16–31: public.
- **D.** `192.169` is not `192.168`: public. This is the most common reading mistake.
- **E.** Correct.

</details>

---

<a id="l14_4"></a>
## 14.4 Special addresses

Besides the private blocks, a few others have a fixed meaning. Recognizing them is half of the diagnosis.

<a id="t-l14-02"></a>
**Table 14.2 · T-L14-02** · the special addresses to recognize

| Block | Name | What it means |
| --- | --- | --- |
| **`127.0.0.0/8`** | loopback | “myself”. A packet for `127.0.0.1` never leaves the computer and does not even reach the network interface card (NIC). `ping 127.0.0.1` checks that the networking software works |
| **`169.254.0.0/16`** | link-local, called **APIPA** on Windows | the computer **did not receive** an address from the network, so it gave itself one. As a rule, it is only good for talking to neighbors that also have a `169.254` address |
| **`0.0.0.0`** | “no address” or “any” | a computer that does not have an address yet uses it as the source while it asks for one (L43); in routing tables, `0.0.0.0/0` means “any destination”, the default route (L34) |
| **`255.255.255.255`** | limited broadcast | “everyone on my local network”. It never crosses a router |
| **`192.0.2.0/24`**, **`198.51.100.0/24`**, **`203.0.113.0/24`** | documentation | reserved for books and examples: they do not exist on the Internet. This book uses them for the generic servers in its examples |
| **`100.64.0.0/10`** | shared address space (for providers) | used by providers that put **many customers behind a single public address** (CGNAT). If the line side of your box has an address between `100.64` and `100.127`, this applies to you |
| **`224.0.0.0/4`** | multicast | from 224 to 239 in the first octet: group destinations, like the multicast MAC addresses in L11 |

Here is the answer to **P-L14-01**: it is **B**. An address like `169.254.x.x` means that the computer asked the network for an address, **got no answer**, and gave itself one so as not to be completely cut off. (It asks the **DHCP** server, which in homes and small offices is usually inside the modem-router; see L43.) It is not a virus (**A**). It is not a public address (**C**): the block is reserved, and there is no gateway either. And a hidden router (**D**) would hand out addresses from a real network, not `169.254`.

> **On the exam and in real life · 169.254 = “DHCP did not answer”.** This is one of the easiest symptoms to recognize. The typical causes are a cable or connector making poor contact, a switch port in the wrong VLAN, where no DHCP server answers (L27), or a DHCP server that is off or has no free addresses. But if the cable is **completely** unplugged or the switch port is disabled, `ipconfig` does not show a `169.254` address: it says “Media disconnected”, with no address at all. The next step is to check the physical connection, then the DHCP server.

<a id="q-l14-02"></a>
**Stop and try · Q-L14-02** · *matching*

Match each address found on a PC with its meaning.

| Address | Meaning |
| --- | --- |
| 1. `127.0.0.1` | a. The PC did not receive an address from DHCP |
| 2. `169.254.10.20` | b. The PC itself |
| 3. `192.168.1.35` | c. An ordinary private address |
| 4. `203.0.113.9` | d. An address used in examples, which does not exist on the Internet |

<details>
<summary>Feedback</summary>

**1–b, 2–a, 3–c, 4–d.**

</details>

> **Break.** If you need one, stop here. When you start again, try to write down from memory the three private blocks and the meaning of `169.254`.

---

<a id="l14_5"></a>
## 14.5 Back to Ferri & Co.

<a id="es-l14-01"></a>
**Worked example · ES-L14-01** · reading the address as a symptom

1. **The address** `169.254.37.112` is an **APIPA** address: the PC got no answer from DHCP.
2. **The mask** 255.255.0.0 and the **empty gateway** confirm it: this is the automatic emergency configuration, not one that came from the network.
3. **What works?** Almost nothing. From the PC's point of view, the document server (`192.168.1.x`) is on another network, and there is no gateway.
4. **Where should you look?** The firm's DHCP server works for the other PCs, so the problem affects **only this PC**. The first suspect is the **physical connection**. You check the cable, the connectors, and the lights on the NIC and on the switch port.
5. **The culprit:** during the weekend cleaning, someone pulled the cable, and the connector came halfway out of the network wall jack. It makes poor contact: the link light goes on and off, and the DHCP messages get lost. (If the connector were all the way out, Windows would have said “Media disconnected”.)
6. **Fix:** push the connector back in properly, then renew the address (on Windows with `ipconfig /renew`, or by unplugging the cable and plugging it back in). The PC receives a `192.168.1.x` address, a mask, and a gateway.

**The reasoning in brief:** `169.254` is not the fault, it is the **symptom**. It says “DHCP did not answer this PC”. If the other PCs work, look near this PC; if none of them work, look at the DHCP server.

<a id="cg-l14-01"></a>
**Guided case · CG-L14-01** · everyone on 169.254

On Tuesday, **all** the PCs at Ferri & Co. have `169.254.x.x` addresses. Complete the reasoning.

1. If the problem affects everyone, the first suspect is not a cable but **____**.
2. In this office, the DHCP server is inside the **____**.
3. So the first check to make is **____**.
4. Can the PCs talk to each other? **____**, because **____**.

<details>
<summary>Feedback</summary>

1. The **DHCP server** (or something that sits between it and all the PCs, such as the main switch).
2. In the **modem-router**, as in almost all small offices.
3. Check that the modem-router is **on** and connected to the switch; then that its DHCP service is running and has free addresses.
4. **Partly, yes**: they all have addresses on the network `169.254.0.0/16` and are connected to the same switch, so they see each other as neighbors and can talk directly. But programs that look for the server at its real address (`192.168.1.x`) cannot find it.

</details>

---

<a id="l14_6"></a>
## 14.6 The old classes, and why they are no longer used

In the early years of the Internet, nobody wrote the mask: it was **worked out** from the first octet of the address. Addresses were divided into **classes**.

<a id="t-l14-03"></a>
**Table 14.3 · T-L14-03** · the historical classes

| Class | First octet | First bits | Implied mask | Use |
| --- | --- | --- | --- | --- |
| **A** | 1 – 126 | `0` | 255.0.0.0 (`/8`) | huge networks |
| **B** | 128 – 191 | `10` | 255.255.0.0 (`/16`) | medium-sized networks |
| **C** | 192 – 223 | `110` | 255.255.255.0 (`/24`) | small networks |
| **D** | 224 – 239 | `1110` | — | multicast |
| **E** | 240 – 255 | `1111` | — | experimental, reserved |

(Going by its first bits, 127 would be class A, but it is reserved for loopback; 0 has its own special uses.)

The flaw was **waste**. A company with 300 devices was too big for a class C (254 hosts), so it was given a class B: **65,534** host addresses, almost all of them unused. With classes, the four billion addresses would have run out much earlier.

From **1993** on, classes were abandoned in favor of **CIDR** (*Classless Inter-Domain Routing*): the mask is always written, using the prefix, and it can have any length. A company with 300 devices gets a `/23` (510 hosts), not a `/16`. This is the system you have been using since L13, and you will study it in depth in L15–L17.

So why learn about classes? Because the vocabulary has survived. People say “a class C” when they mean “a `/24`”, some devices and programs still suggest the “classful” mask when you type an address, and an exam question may still mention classes.

> **Common mistake · “10.1.1.0/24 is a class A, so the mask is 255.0.0.0”.** No. Today the mask is the one that is **written**: `10.1.1.0/24` has the mask 255.255.255.0. The class only tells you which old family the first octet comes from.

<a id="q-l14-03"></a>
**Stop and try · Q-L14-03** · *single choice*

Which historical class does the address `172.16.5.9` belong to?

- **A.** A
- **B.** B
- **C.** C
- **D.** D

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** Class A stops at 126.
- **B.** Correct: 172 is between 128 and 191. Notice that it is also a **private** address: class and public/private are two different ways of classifying an address.
- **C.** Class C starts at 192.
- **D.** Class D starts at 224.

</details>

---

<a id="l14_7"></a>
## 14.7 Your address, inside and outside

<a id="a-l14-01"></a>
**Activity · A-L14-01** · private and public

1. Use the command from L13 (A-L13-01) to read your computer's address. Is it private? Which block does it belong to?
2. Open a browser and search for “what is my IP address”. The search engine or a website shows you the address the **Internet** sees for your home.
3. Try `ping 127.0.0.1` (on macOS and Linux, `ping -c 4 127.0.0.1`).
4. Write down your private address, your public address, and the result of the ping.

<details>
<summary>What to expect</summary>

1. Almost certainly a **private** address from the block `192.168.0.0/16`, sometimes `10.x` or `172.16`–`172.31`.
2. A **different** address, a public one: it belongs to the line side of your modem-router. If it is an IPv6 address (with colons), your provider uses IPv6 (L18): look for the IPv4 entry on the same page, if there is one.
3. Replies in less than a millisecond: the packet never left the computer.

If the public address you read is different from the line-side address on your modem-router's status page, look at how the address on the status page starts:

- if it is between `100.64` and `100.127`, your provider uses **CGNAT**: many customers behind a single public address;
- if it is a **private** address, it may still be CGNAT, or your router may be connected behind another router in your home, which also translates addresses (this is the **NAT** of L45).

</details>

<a id="ct-l14-01"></a>
**Your turn · CT-L14-01** · three phone calls

Three customers call you. For each one, say what the address means and which check you would make first.

1. A PC shows `169.254.200.3`; the other PCs in the office work.
2. A colleague says: “I gave my server the address `10.0.0.5` so it can be reached from the Internet”.
3. A test program connects to `127.0.0.1` and works, but from another PC it cannot connect to that computer.

<details>
<summary>Solution</summary>

1. **APIPA**: this PC got no answer from DHCP. First check: the PC's **physical connection** (cable, wall jack, link light, Wi-Fi), because the others work.
2. `10.0.0.5` is **private**: as it stands, it cannot be reached from the Internet. To make a server reachable from outside, you need a public address or a NAT rule on the edge router (L45).
3. `127.0.0.1` is the **loopback** address: it proves that the program works **on that same computer**, not that it can be reached from the network. From another PC, you use the computer's real address; if that does not work, you check the address, the network, and the firewall (Part VIII).

</details>

---

<a id="l14_8"></a>
## 14.8 Explain it in your own words

<a id="e-l14-01"></a>
**Explain it in your own words · E-L14-01** · *open answer*

In 4–6 lines, explain to the owner of Ferri & Co. what the `169.254` address meant and why it was useful to find it.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the PC did not receive an address from the network and gave itself an “emergency” one;
- explains that with that address it cannot reach the server or the Internet;
- says that the address showed right away **where** to look: that PC's connection.

**Example:** “When it starts up, every PC asks the network for an address. The secretary's PC got no answer, because its cable was halfway out of the wall jack and was making poor contact, so it gave itself an emergency address that starts with 169.254. With that address it can't see the server or the Internet. Finding it told us right away that the problem was between that PC and the network, not in the server or the Internet line: we checked the cable and found the cause in two minutes.”

</details>

---

<a id="l14_r2"></a>
## Summary

- IPv4 has 2³² ≈ **4.3 billion** addresses, and the free ones have **run out**. Remedies: private addresses + NAT, CIDR, IPv6.
- **Private (RFC 1918):** `10.0.0.0/8`, `172.16.0.0/12` (from 172.16 to **172.31**), `192.168.0.0/16`. They do not travel on the Internet; **NAT** replaces them on the way out (L45).
- **Special:** `127.0.0.0/8` loopback; `169.254.0.0/16` **APIPA** = “DHCP did not answer”; `0.0.0.0` “none / any”; `255.255.255.255` limited broadcast; `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` documentation; `100.64.0.0/10` providers using CGNAT; `224.0.0.0/4` multicast.
- **Historical classes:** A 1–126 (`/8`), B 128–191 (`/16`), C 192–223 (`/24`), D 224–239 multicast, E 240–255. Abandoned since 1993 (CIDR): today only the **written prefix** counts.

---

<a id="l14_v"></a>
## 14.9 Lesson quiz

Ten questions; the last three review L13, L11, and L06. Note how sure you are of each answer, then check it in section 14.10.

<a id="v-l14-01"></a>
### V-L14-01 · single choice

Which of these addresses is **public**?

- **A.** `172.31.255.1`
- **B.** `10.10.10.10`
- **C.** `172.32.0.1`
- **D.** `192.168.0.1`

<a id="v-l14-02"></a>
### V-L14-02 · scenario

A user writes: “`ping 127.0.0.1` works, so my Internet connection is fine”. Are they right?

<a id="v-l14-03"></a>
### V-L14-03 · single choice

After a thunderstorm, all the PCs in an office have `169.254.x.x` addresses. What is the most sensible first step?

- **A.** Replace the cables of all the PCs.
- **B.** Check that the device acting as the DHCP server is on and working.
- **C.** Change the mask on each PC by hand.
- **D.** Call the provider and ask for public addresses.

<a id="v-l14-04"></a>
### V-L14-04 · matching

Match the first octet with the historical class.

| First octet | Class |
| --- | --- |
| 1. 10 | a. C |
| 2. 191 | b. D |
| 3. 200 | c. A |
| 4. 230 | d. B |

<a id="v-l14-05"></a>
### V-L14-05 · find the mistake

In a technical document you read: “The server has the address `10.1.1.20/24`. Since it is class A, its mask is 255.0.0.0”. Correct it.

<a id="v-l14-06"></a>
### V-L14-06 · true or false, with reasons

“Two different homes can both use the network `192.168.1.0/24` without any problem.”

<a id="v-l14-07"></a>
### V-L14-07 · open answer

Why does this book use addresses like `203.0.113.80` for “servers on the Internet”, instead of real addresses?

<a id="v-l14-08"></a>
### V-L14-08 · review L13 · calculation

A PC has the address `169.254.37.112/16`. The firm's server is `192.168.1.5`. According to the PC, is the server local or remote? What happens, given that there is no gateway?

<a id="v-l14-09"></a>
### V-L14-09 · review L11 · single choice

On the local network, the IP broadcast `255.255.255.255` travels inside a frame. Which destination MAC address does that frame have?

- **A.** The gateway's MAC address
- **B.** `ff:ff:ff:ff:ff:ff`
- **C.** `01:00:5e:00:00:01`
- **D.** The DHCP server's MAC address

<a id="v-l14-10"></a>
### V-L14-10 · review L06 · calculation

There are 2³² IPv4 addresses. Roughly how many billion is that? And how many would there be with 2³³?

---

<a id="l14_s"></a>
## 14.10 Explained solutions

<a id="s-v-l14-01"></a>
### Solution V-L14-01

**Correct answer: C.**

- **A.** 31 is the last value in the block 172.16–172.31: private.
- **B.** Everything that starts with `10.` is private.
- **C.** Correct: 32 is just outside the block.
- **D.** Private, from the most common block of all.

<a id="s-v-l14-02"></a>
### Solution V-L14-02

**No.** `127.0.0.1` is the **loopback** address: the packet does not even reach the NIC. The ping only proves that the computer's networking software works. To reach the Internet you need the NIC, the connection, an address, a gateway, and everything else.

<a id="s-v-l14-03"></a>
### Solution V-L14-03

**Correct answer: B.**

- **A.** It is unlikely that all the cables failed together: a shared symptom points to a shared cause.
- **B.** Correct: if no PC receives an address, the DHCP server (often the modem-router, perhaps knocked out by the storm) is the first suspect.
- **C.** The APIPA mask is not the cause, it is an effect.
- **D.** The addresses of the PCs in an office are private; the provider has nothing to do with the internal DHCP server.

<a id="s-v-l14-04"></a>
### Solution V-L14-04

**1–c, 2–d, 3–a, 4–b.** 10 is class A (1–126); 191 is the last value of class B (128–191); 200 is class C (192–223); 230 is class D (224–239).

<a id="s-v-l14-05"></a>
### Solution V-L14-05

Classes are no longer used: the mask is the one that is **written**. `10.1.1.20/24` has the mask **255.255.255.0**. The fact that the first octet belongs to the old class A changes nothing.

<a id="s-v-l14-06"></a>
### Solution V-L14-06

**True.** `192.168.1.0/24` is private: it is valid only inside each home, and on the way out the modem-router's NAT replaces the private addresses with the home's public one. The two networks never come into contact.

<a id="s-v-l14-07"></a>
### Solution V-L14-07

Because `203.0.113.0/24` (like `192.0.2.0/24` and `198.51.100.0/24`) is reserved for **documentation**: it does not belong to anyone on the Internet. If a reader copies an example into a real network, they will not send packets to somebody else's real server. A good answer mentions that these addresses are reserved.

<a id="s-v-l14-08"></a>
### Solution V-L14-08

`169.254.37.112` AND 255.255.0.0 = `169.254.0.0`; `192.168.1.5` AND 255.255.0.0 = `192.168.0.0`. The networks are different, so for the PC the server is **remote**. The PC would need the gateway, which is missing: it cannot reach the server. Reread [section 13.5 in L13](L13_ipv4.md#l13_5).

<a id="s-v-l14-09"></a>
### Solution V-L14-09

**Correct answer: B.**

- **A.** The broadcast is for everyone, not for the gateway.
- **B.** Correct: on the local network, an IP broadcast travels in a broadcast frame.
- **C.** This is an IPv4 multicast MAC address, not the broadcast one.
- **D.** A device asking for an address often does not know the DHCP server yet: that is why it uses the broadcast (L43).

Reread [section 11.4 in L11](L11_ethernet_frame_mac.md#l11_4).

<a id="s-v-l14-10"></a>
### Solution V-L14-10

2³² = 4,294,967,296, about **4.3 billion**. Each extra bit doubles the number: 2³³ would be about **8.6 billion**, still too few for all the devices in the world. IPv6, with 128 bits, solves the problem for good (L18). Reread [section 6.3 in L06](L06_velocita_e_misure.md#l06_3) for the prefixes kilo, mega, and giga.

---

<a id="l14_k"></a>
## 14.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L14-01 | What are the three private RFC 1918 blocks? | `10.0.0.0/8`, `172.16.0.0/12` (172.16–172.31), `192.168.0.0/16` |
| K-L14-02 | What does a `169.254.x.x` address mean? | APIPA: DHCP did not answer, so the PC gave itself the address |
| K-L14-03 | What is `127.0.0.1`? | Loopback: the computer itself; the packet never leaves it |
| K-L14-04 | Which blocks are reserved for documentation? | `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` |
| K-L14-05 | What is `100.64.0.0/10`? | The providers' shared address space (CGNAT) |
| K-L14-06 | Classes A, B, C: first octet and implied mask? | A 1–126 `/8`; B 128–191 `/16`; C 192–223 `/24` |
| K-L14-07 | Classes D and E? | D 224–239 multicast; E 240–255 reserved |
| K-L14-08 | Why were classes abandoned? | They wasted addresses; since 1993, CIDR with the written prefix |

---

<a id="l14_f"></a>
## Lesson sources

- Y. Rekhter et al., *Address Allocation for Private Internets*, RFC 1918, 1996.
- M. Cotton et al., *Special-Purpose IP Address Registries*, RFC 6890, 2013: loopback, link-local, documentation, limited broadcast.
- S. Cheshire et al., *Dynamic Configuration of IPv4 Link-Local Addresses*, RFC 3927, 2005 (169.254).
- Microsoft Learn, *How to use automatic TCP/IP addressing without a DHCP server*: APIPA on Windows. <https://learn.microsoft.com/en-us/windows-server/troubleshoot/how-to-use-automatic-tcpip-addressing-without-a-dh>.
- Microsoft Learn, *Guidance for troubleshooting DHCP*: cables, free addresses, and VLANs among the checks. <https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/troubleshoot-dhcp-guidance>.
- J. Arkko et al., *IPv4 Address Blocks Reserved for Documentation*, RFC 5737, 2010.
- J. Weil et al., *IANA-Reserved IPv4 Prefix for Shared Address Space*, RFC 6598, 2012 (100.64.0.0/10).
- V. Fuller, T. Li, *CIDR*, RFC 4632, 2006, and RFC 1519 (1993, made obsolete by RFC 4632).
- RIPE NCC, announcement that its IPv4 addresses had run out (November 25, 2019); Number Resource Organization, announcement that IANA's central pool had run out (February 3, 2011).
- Cisco, official exam topics for 200-301 v2.0: objective 1.3.

Ferri & Co. is fictional.

---

[← Lesson 13 · IPv4: address, mask, and gateway](L13_ipv4.md) · [Contents](../README.md#contents) · [Lesson 15 · Subnetting 1: finding the network, broadcast, and hosts →](L15_subnetting_1.md)
