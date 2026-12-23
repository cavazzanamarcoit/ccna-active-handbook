<a id="l19"></a>
# Lesson 19 · IPv6: prefixes and address assignment

*Part III · Addresses and destinations*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural place for a break is after section 19.4. |
| **You need** | A notebook, the table of hexadecimal digits from L05, and the summary of the U/L bit from L11. For the activity in 19.7, a terminal. |
| **Before this lesson** | [L18 IPv6: why it exists and how to write it](L18_ipv6.md): shortening addresses, `/64`, address types. |
| **CCNA v2.0 exam** | 1.4: sizing prefixes, modified EUI-64, SLAAC, and DHCPv6. |

**By the end of this lesson, you will be able to:**

1. say how many `/64` networks there are in a `/48`, a `/56`, and a `/60`, and plan the networks of a site;
2. build an interface ID with **modified EUI-64**, starting from a MAC address;
3. explain how a device gives itself a global address with **SLAAC**;
4. tell **SLAAC**, **stateless DHCPv6**, and **stateful DHCPv6** apart, and say which one a network uses by looking at its advertisements;
5. explain why IPv6 local networks are always `/64`.

---

<a id="l19_1"></a>
## 19.1 Today's problem: the garage's /64s

The IPv4 addressing plan from L17 is ready: guests, second site, office, storeroom, workshop floor, management. Now that the provider offers IPv6 too, the technician wants a matching plan for it. The settings page of the provider's box says:

| Setting | Value |
| --- | --- |
| Delegated IPv6 prefix | 2001:db8:4f2a:1000::/56 |
| LAN IPv6 address | 2001:db8:4f2a:1010::1/64 |

> “With IPv4 we had to work really hard to fit everything into 256 addresses. How many networks fit in here? And why did the box pick `1010`?”

These two questions lead straight to the IPv6 way of thinking: **you count networks in `/64`s**, and you never try to save addresses inside a network.

<a id="l19_p"></a>
### Take a guess

<a id="p-l19-01"></a>
**Take a guess · P-L19-01** · *prediction*

How many `/64` networks are there in the garage's `/56` prefix?

- **A.** 8
- **B.** 56
- **C.** 256
- **D.** 2⁶⁴

<a id="p-l19-02"></a>
**Take a guess · P-L19-02** · *prediction*

Marta's PC gave itself a global IPv6 address, without any DHCP server. How did it learn the prefix?

- **A.** It made one up at random.
- **B.** The router (the provider's box) announced it in a message it sends periodically.
- **C.** It read it from its own MAC address.
- **D.** The provider gave it to the PC directly, over the Internet.

You will find the answers in sections 19.2 and 19.4.

<a id="l19_r"></a>
### What you need to know already

<a id="r-l19-01"></a>
**Quick check · R-L19-01**

On an IPv6 local network, how many bits long is the prefix, and how many bits long is the interface ID?

<details>
<summary>Feedback</summary>

**64 and 64.** Reread [18.4 in L18](L18_ipv6.md#l18_4).

</details>

<a id="r-l19-02"></a>
**Quick check · R-L19-02**

In the first byte of a MAC address, which bit says whether the address is universal or local, and what is its place value?

<details>
<summary>Feedback</summary>

The **U/L** bit, the one with place value **2** (the second from the right). 0 = universal, 1 = local. You will use it again today. Reread [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

</details>

---

<a id="l19_2"></a>
## 19.2 Counting networks: /48, /56, /64

In IPv4 we divided a block into subnets by borrowing bits. IPv6 works the same way, but on a different scale: **a local network always has a 64-bit prefix**, and the bits from the end of the prefix you receive up to bit 64 are there to number the networks.

| Prefix received | Bits for numbering networks | `/64` networks available | Who usually receives it |
| --- | --- | --- | --- |
| `/48` | 64 − 48 = 16 | 2¹⁶ = **65,536** | a company, a large site |
| `/56` | 64 − 56 = 8 | 2⁸ = **256** | a home or a small office |
| `/60` | 64 − 60 = 4 | 2⁴ = **16** | a home, if the provider assigns less than a `/56` |
| `/64` | 0 | **1** | a single link |

Here is the answer to **P-L19-01**: it is **C**, **256**. The `/56` leaves 8 bits, up to and including bit 64, for numbering the networks: 2⁸ = 256 networks. Not 8 (**A**: that is the number of bits), not 56 (**B**), and not 2⁶⁴ (**D**: that is the number of addresses **inside** each network).

**Where are those 8 bits?** A `/56` covers 3 and a half groups: the first 3 groups and the first **2 digits** of the fourth. The last **2 digits** of the fourth group number the networks. In the garage's prefix, `2001:db8:4f2a:1000::/56`, the fourth group starts with `10`, and the networks run from `1000` to `10ff`.

That explains the `1010` on the provider's box: it is one of the 256 networks, chosen by the box's software. The technician can decide the rest.

<a id="es-l19-01"></a>
**Worked example · ES-L19-01** · the garage's IPv6 plan

A good habit is to number networks so that they are **easy to read**. The technician uses the third digit of the fourth group as the “network number”, following the order of the first IPv4 plan, the one in L16 (office, workshop floor, storeroom, guests), with management at the end:

<a id="t-l19-01"></a>
**Table 19.1 · T-L19-01** · the garage's IPv6 plan (draft)

| Network | IPv6 prefix | Router (gateway) | In the IPv4 plan (L17) |
| --- | --- | --- | --- |
| Office | `2001:db8:4f2a:1010::/64` | `2001:db8:4f2a:1010::1` | `192.168.10.160/27` |
| Workshop floor | `2001:db8:4f2a:1020::/64` | `2001:db8:4f2a:1020::1` | `192.168.10.208/28` |
| Storeroom | `2001:db8:4f2a:1030::/64` | `2001:db8:4f2a:1030::1` | `192.168.10.192/28` |
| Guests | `2001:db8:4f2a:1040::/64` | `2001:db8:4f2a:1040::1` | `192.168.10.0/25` |
| Management | `2001:db8:4f2a:1050::/64` | `2001:db8:4f2a:1050::1` | `192.168.10.224/28` |

There is no capacity to calculate: every `/64` contains 2⁶⁴ addresses, whether it is for guests or for three printers. Of the 256 networks, 251 are still free. And the second site? Either it will receive its own prefix from its provider, or the garage will set aside part of its own prefix for it: the plan will settle this in Part V.

**The reasoning in brief:** prefix received → bits up to 64 → how many networks; number the networks so they are easy to read; every local network is a `/64`, and the gateway takes `::1` by convention.

<a id="q-l19-01"></a>
**Stop and try · Q-L19-01** · *calculation*

A company receives `2001:db8:ab00::/48`.

1. How many `/64` networks can it create?
2. Which group of the address numbers the networks?
3. Write the first and the last `/64` network.

<details>
<summary>Feedback</summary>

1. 64 − 48 = 16 bits → **65,536** networks.
2. The **fourth** group, all of it (16 bits = 4 digits).
3. First: **`2001:db8:ab00:0::/64`**, which is the same as `2001:db8:ab00::/64`; last: **`2001:db8:ab00:ffff::/64`**.

</details>

---

<a id="l19_3"></a>
## 19.3 The interface ID: modified EUI-64

The prefix comes from the network. What about the other 64 bits, the interface ID? A device can get them in three ways:

1. **set by hand**, like `::1` for the router;
2. **derived from its own MAC address**, with the **modified EUI-64** method;
3. **at random**, either for privacy (the temporary address from L18) or with a method that gives a random-looking number that stays the same on each network.

Today, computers and phones almost always use the third way. But **EUI-64** is used by Cisco devices (for example, to build the link-local addresses of router interfaces), and it is an exam classic. It takes three steps.

<a id="es-l19-02"></a>
**Worked example · ES-L19-02** · the printer's EUI-64

MAC address of the garage's printer: `a4:5e:60:0b:3c:9f` (L05).

**Step 1. Split the MAC address in half** (3 bytes and 3 bytes): `a45e60` | `0b3c9f`.

**Step 2. Insert `fffe` in the middle:** `a45e60` **`fffe`** `0b3c9f`. Now there are 8 bytes, or 64 bits: `a45e:60ff:fe0b:3c9f`.

**Step 3. Flip the U/L bit** (the bit with place value 2 in the first byte, L11):

| | Hexadecimal | Binary |
| --- | --- | --- |
| First byte before | `a4` | `1010 0100` |
| Bit with place value 2 flipped | | `1010 0110` |
| First byte after | **`a6`** | |

Interface ID: **`a65e:60ff:fe0b:3c9f`**.

With the office prefix: **`2001:db8:4f2a:1010:a65e:60ff:fe0b:3c9f`**.

**The reasoning in brief:** half the MAC address + `fffe` + the other half, then flip the second bit from the right in the first byte. The second hexadecimal digit changes like this: 0↔2, 4↔6, 8↔a, c↔e (it works in both directions).

Why flip that bit? It is an IPv6 convention, and it is the “modified” in the name: a universal MAC address (U/L = 0) produces an interface ID with that bit set to 1. This way, interface IDs chosen by hand, such as `::1`, have the bit set to 0 and are not confused with the ones derived from a universal MAC address.

> **How to spot one at a glance.** An EUI-64 interface ID always has **`ff:fe`** in the middle: `…xxff:fexx…`. If you see it, the ID almost certainly comes from a MAC address (in a random number this happens about one time in 65,536), and you can work backwards to find that MAC address.

<a id="f-l19-01"></a>
**Figure 19.1**

![The MAC address a4:5e:60:0b:3c:9f is split in half, fffe is inserted in the middle, and in the first byte the bit with place value 2 is flipped, which turns a4 into a6. The result is the interface ID a65e:60ff:fe0b:3c9f.](../figure/L19/F-L19-01.svg)

Modified EUI-64 in three steps: split the MAC address, insert `fffe`, flip the U/L bit.

<a id="cg-l19-01"></a>
**Guided case · CG-L19-01** · two more MAC addresses

Fill in the blanks.

| MAC address | After inserting `fffe` | First byte: before → after | EUI-64 interface ID |
| --- | --- | --- | --- |
| `00:1a:2b:3c:4d:5e` | **________** | `00` → **____** | **________** |
| `c8:d3:ff:12:34:56` | **________** | `c8` → **____** | **________** |

<details>
<summary>Feedback</summary>

| MAC address | After inserting `fffe` | First byte: before → after | EUI-64 interface ID |
| --- | --- | --- | --- |
| `00:1a:2b:3c:4d:5e` | `001a:2bff:fe3c:4d5e` | `00` → **`02`** | **`021a:2bff:fe3c:4d5e`** |
| `c8:d3:ff:12:34:56` | `c8d3:ffff:fe12:3456` | `c8` → **`ca`** | **`cad3:ffff:fe12:3456`** |

The second one is tricky: the MAC address already contains an `ff`, so after the insertion you see `ffff:fe`. The `fffe` still goes **exactly in the middle**, after the third byte.

</details>

> **Break.** If you need one, stop here. When you start again, build the EUI-64 interface ID of `a4:5e:60:0b:3c:9f` out loud, without looking.

---

<a id="l19_4"></a>
## 19.4 SLAAC: the do-it-yourself address

In IPv4, a PC that has just been turned on has no address and asks a DHCP server for one (L43). IPv6 has a simpler alternative that needs no server at all: **SLAAC** (*Stateless Address Autoconfiguration*). “Stateless” means that nobody keeps a list of who has which address.

It works like this:

1. the PC creates its **link-local** address (`fe80::` + an interface ID). With it, the PC can already talk to its neighbors;
2. the PC listens for, or asks for, the messages called **Router Advertisements** (RAs). The network's router, if it is configured to do so (L35), sends them periodically, as multicast to `ff02::1`, and also right away when someone asks for one (*Router Solicitation*, RS, to `ff02::2`);
3. the advertisement carries the network's **prefix** (for example `2001:db8:4f2a:1010::/64`) and comes from the address **of the router**, more precisely its link-local address;
4. the PC joins the prefix to its own interface ID (EUI-64 or random) and gets a **global address**;
5. before using it, the PC checks that nobody else already has it (*Duplicate Address Detection*, DAD, L21);
6. as its **gateway**, the PC uses the link-local address of the router that sent the advertisement.

Here is the answer to **P-L19-02**: it is **B**. The prefix was **announced by the router**, the provider's box, in a Router Advertisement. It is not random (**A**: the interface ID can be random, the prefix cannot), the MAC address can provide the interface ID at most (**C**), and the provider does not talk to individual PCs (**D**): it gave the `/56` to the box, and the box advertises a `/64` on the local network.

**This is why local networks are `/64`.** SLAAC works only if 64 bits are left for the interface ID: with a `/65` or a `/80`, devices could not build their own addresses. It is one of the reasons why, in IPv6, you don't try to “save” addresses inside a network.

<a id="f-l19-02"></a>
**Figure 19.2**

![The PC creates a link-local address, asks for the router's advertisements, receives an advertisement with the network's prefix, joins the prefix to its own interface ID, and gets its global address; as its gateway it uses the router's link-local address.](../figure/L19/F-L19-02.svg)

SLAAC: the PC creates its link-local address, listens for the router's advertisement with the prefix, and builds its own global address.

---

<a id="l19_5"></a>
## 19.5 SLAAC, stateless DHCPv6, stateful DHCPv6

SLAAC provides the address and the gateway. But a PC needs other things too, such as the address of the **DNS** server (L44). And some organizations want to **know and decide** which address each device has, as they do with DHCP in IPv4. That is why there are three methods, and the router says which one to use with two “flags” (single bits) in its advertisements:

<a id="t-l19-02"></a>
**Table 19.2 · T-L19-02** · three ways to assign IPv6 addresses

| Method | Who decides the address | Who provides DNS and the other information | Flags in the advertisement |
| --- | --- | --- | --- |
| **SLAAC only** | the device (prefix from the router) | the router itself, inside the advertisement (RDNSS option) | M = 0, O = 0 |
| **SLAAC + stateless DHCPv6** | the device (prefix from the router) | a DHCPv6 server, which **does not keep** a list of addresses | M = 0, **O = 1** |
| **Stateful DHCPv6** | the **DHCPv6 server**, which keeps the list of who has which address | the DHCPv6 server | **M = 1** |

M stands for *Managed* (“a DHCPv6 server gives out the addresses”), and O stands for *Other* (“ask the server for the other information”). Watch out: M = 1 on its own **does not turn SLAAC off**. Each advertised prefix has a flag of its own, **A** (*Autonomous*): if it is 1, the device can also build an address with SLAAC, and so end up with two. If you want global addresses to come only from the server, you need M = 1 and A = 0.

There is an important difference from IPv4: **even with stateful DHCPv6, the gateway comes from the router's advertisement**, not from the DHCPv6 server. DHCPv6 has no option for the gateway.

> **In the real world · The phone that never gets an address.** Some operating systems, because their designers chose so, do not ask a DHCPv6 server for their own address. The best-known case is Android (since 2025 it can use DHCPv6 to ask for a whole prefix, but not for a single address). On a network that assigns addresses **only** with stateful DHCPv6, one per device, those phones are left without a global address. That is why networks with guests, like the one in the garage's waiting room, almost always use SLAAC.

<a id="q-l19-02"></a>
**Stop and try · Q-L19-02** · *single choice*

A router advertises the prefix `2001:db8:4f2a:1040::/64` with M = 0 and O = 1. How does a PC get its address and its DNS server?

- **A.** Address and DNS from the DHCPv6 server.
- **B.** Address with SLAAC; DNS from the DHCPv6 server.
- **C.** Address from the DHCPv6 server; DNS from the advertisement.
- **D.** Address and DNS set by hand.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** That would be M = 1.
- **B.** Correct: M = 0 → the PC builds its own address with SLAAC; O = 1 → it asks stateless DHCPv6 for the other information, such as DNS.
- **C.** The server does not give out addresses if M = 0.
- **D.** No manual configuration is needed.

</details>

<a id="ct-l19-01"></a>
**Your turn · CT-L19-01** · which method would you choose?

For each of these networks in the garage's plan, choose between SLAAC only, SLAAC + stateless DHCPv6, stateful DHCPv6, and addresses set by hand, and give your reasons.

1. Guests (customers' phones and tablets).
2. Office (three PCs and a server, managed by the technician).
3. Management (switches and access points).

<details>
<summary>Solution</summary>

1. **Guests: SLAAC only, with DNS inside the advertisement** (RDNSS). It works even with phones that do not ask DHCPv6 for an address or for DNS, such as Android phones, and there is no need to know which address each phone has. You can add stateless DHCPv6, but on its own it would not give those phones an IPv6 DNS server.
2. **Office: SLAAC + stateless DHCPv6**, or **SLAAC only** with DNS in the advertisement. The shop **server**, instead, will have an address **set by hand** that is easy to remember (for example `2001:db8:4f2a:1010::10`, like the `.10` in IPv4). Stateful DHCPv6 is a possible choice if the technician wants a record of who has which address.
3. **Management: addresses set by hand.** Network devices must have fixed, known addresses, so that you can always reach them (L25).

More than one answer can be defended. A good answer bases its reasons on device compatibility and on whether you need to know who has which address.

</details>

---

<a id="l19_6"></a>
## 19.6 All together: from the provider to the PC

Let's retrace the prefix's journey at the garage:

1. the **provider** delegates the prefix **`2001:db8:4f2a:1000::/56`** to its box (with a mechanism called *DHCPv6 Prefix Delegation*);
2. the **box** picks one of the 256 networks, `2001:db8:4f2a:1010::/64`, takes the address `::1` on it, and **advertises** it on the office network;
3. each **PC** builds its own global addresses with **SLAAC** (a stable one and a temporary one) and uses the box's **link-local** address as its gateway.

When the managed switch and the router arrive (Parts IV and V), the other networks in plan T-L19-01 will be advertised in the same way, each on its own network.

---

<a id="l19_7"></a>
## 19.7 Your interface ID: EUI-64 or random?

<a id="a-l19-01"></a>
**Activity · A-L19-01** · where your address comes from

1. With the command from A-L18-01, read the IPv6 addresses of your network interface card and its MAC address (A-L05-01).
2. Look at the last 64 bits of each address (link-local and, if there are any, global). Is there an `ff:fe` in the middle?
3. If so, work backwards to rebuild the MAC address (remove `fffe`, flip the U/L bit back) and compare it with the real one.
4. If you use Linux, `ip -6 addr` also shows the word `temporary` next to temporary addresses; on Windows, `ipconfig` calls them “Temporary IPv6 Address”.

<details>
<summary>What to expect</summary>

On Windows, on macOS, and on recent phones, you will most likely **not** find `ff:fe`: interface IDs are random, for privacy, even in the link-local address. On some Linux systems and on simpler devices (printers, network devices) you may find an EUI-64 ID and be able to rebuild the MAC address. This shows why modern systems avoid it in global addresses: the MAC address would make the device recognizable wherever it went.

</details>

---

<a id="l19_8"></a>
## 19.8 Explain it in your own words

<a id="e-l19-01"></a>
**Explain it in your own words · E-L19-01** · *open answer*

Explain to Marta, in 5–7 lines, how her PC can give itself an IPv6 address without any server. Use the words advertisement, prefix, and interface ID.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that the router (the provider's box) periodically sends an **advertisement** with the network's **prefix**;
- explains that the PC adds its own **interface ID** (from the MAC address or random) and gets the complete address;
- mentions that the PC uses the router that sent the advertisement as its gateway, and that it checks that the address is not already in use.

**Example:** “Every so often, the provider's box sends everyone an advertisement: ‘the prefix of the office network is 2001:db8:4f2a:1010’. It is like the name of the street. The PC adds its own house number, the interface ID, which it chooses by itself: today it is almost always a random number, for privacy. Before using the address, it asks the other devices whether any of them already has it. Then, to get out of the network, it uses as its gateway the same box that sent the advertisement. No server has to keep a list.”

</details>

---

<a id="l19_r2"></a>
## Summary

- IPv6 local networks are **`/64`**. A `/p` prefix gives you **2^(64 − p)** networks: `/48` → 65,536, `/56` → 256, `/60` → 16.
- In a `/56`, you number the networks with the **last 2 digits of the fourth group**; in a `/48`, with the **whole fourth group**.
- **Modified EUI-64:** half the MAC address + `fffe` + the other half, then **flip the U/L bit** (the bit with place value 2 in the first byte). You can recognize it by the `ff:fe` in the middle. Today, PCs and phones prefer random interface IDs.
- **SLAAC:** the router advertises the prefix (RA, to `ff02::1`; the PC can ask for it with an RS to `ff02::2`); the PC adds its interface ID, checks for duplicates, and uses the **router's link-local address** as its gateway.
- Flags in the advertisement: **M = 1** → **stateful** DHCPv6 (address from the server, but SLAAC is turned off only by A = 0 on the prefix); **O = 1** → **stateless** DHCPv6 (only DNS and other information). The gateway **always** comes from the advertisement.
- The prefix's journey: provider → `/56` to the box (DHCPv6-PD) → `/64` advertised on the LAN → SLAAC on the PCs.

---

<a id="l19_v"></a>
## 19.9 Lesson quiz

Ten questions; the last three review L11, L17, and L18. Note how sure you are of each answer, then check in section 19.10.

<a id="v-l19-01"></a>
### V-L19-01 · calculation

How many `/64` networks does a `/52` contain? And a `/60`?

<a id="v-l19-02"></a>
### V-L19-02 · calculation

Build the modified EUI-64 interface ID of the MAC address `02:00:4c:4f:4f:50`.

<a id="v-l19-03"></a>
### V-L19-03 · scenario

An interface has the interface ID `021a:2bff:fe3c:4d5e`. Which MAC address does it come from? Explain the steps.

<a id="v-l19-04"></a>
### V-L19-04 · single choice

With SLAAC, which address does a PC use as its default gateway?

- **A.** The network's global `::1` address.
- **B.** The link-local address of the router that sent the advertisement.
- **C.** The one given by the DHCPv6 server.
- **D.** `ff02::2`.

<a id="v-l19-05"></a>
### V-L19-05 · true or false, with reasons

“To save addresses, the garage's guest network can be configured as a `/120`, with 256 addresses, and the phones will use SLAAC.”

<a id="v-l19-06"></a>
### V-L19-06 · matching

Match the flags in the advertisement to the assignment method.

| Flags | Method |
| --- | --- |
| 1. M = 0, O = 0 | a. Stateful DHCPv6 |
| 2. M = 0, O = 1 | b. SLAAC only |
| 3. M = 1 | c. SLAAC + stateless DHCPv6 |

<a id="v-l19-07"></a>
### V-L19-07 · open answer

Why do modern operating systems avoid EUI-64 in global addresses?

<a id="v-l19-08"></a>
### V-L19-08 · review L18 · calculation

Shorten `2001:0db8:4f2a:1030:0000:0000:0000:0001` and say which network in plan T-L19-01 it belongs to.

<a id="v-l19-09"></a>
### V-L19-09 · review L17 · single choice

In the garage's IPv4 plan, the guest network is a `/25` with 126 hosts. In the IPv6 plan it is a `/64`. Why don't we use VLSM in IPv6 to save addresses on local networks?

- **A.** Because IPv6 does not allow prefixes other than `/64`.
- **B.** Because there are so many addresses that there is no need, and SLAAC requires a `/64`.
- **C.** Because subnets do not exist in IPv6.
- **D.** Because VLSM is not allowed on the exam.

<a id="v-l19-10"></a>
### V-L19-10 · review L11 · single choice

In the MAC address `a4:5e:60:0b:3c:9f`, the U/L bit is 0. What does this mean?

- **A.** That the address is multicast.
- **B.** That the address is universal, assigned by the manufacturer.
- **C.** That the address is local, chosen by an administrator.
- **D.** That the address is the broadcast address.

---

<a id="l19_s"></a>
## 19.10 Explained solutions

<a id="s-v-l19-01"></a>
### Solution V-L19-01

`/52`: 64 − 52 = 12 bits → 2¹² = **4,096** networks. `/60`: 4 bits → **16** networks.

<a id="s-v-l19-02"></a>
### Solution V-L19-02

Split: `02004c` | `4f4f50`. Insert `fffe`: `0200:4cff:fe4f:4f50`. Flip the U/L bit of the first byte: `02` = `0000 0010` → `0000 0000` = `00`. Interface ID: **`0000:4cff:fe4f:4f50`**, shortened to **`0:4cff:fe4f:4f50`**. Here the MAC address was **local** (U/L = 1), and flipping the bit sets it to 0.

<a id="s-v-l19-03"></a>
### Solution V-L19-03

1. Remove `ff:fe` from the middle: `021a:2b` | `3c:4d5e` → `02 1a 2b 3c 4d 5e`.
2. Flip the U/L bit of the first byte back: `02` → `00`.
3. MAC address: **`00:1a:2b:3c:4d:5e`** (it is Marta's PC; you saw this address in L11).

<a id="s-v-l19-04"></a>
### Solution V-L19-04

**Correct answer: B.**

- **A.** The router may well have `::1` too, but with SLAAC the gateway is the link-local address that the advertisement comes from.
- **B.** Correct.
- **C.** DHCPv6 does not provide the gateway.
- **D.** It is the multicast group of the routers, not a gateway.

<a id="s-v-l19-05"></a>
### Solution V-L19-05

**False.** SLAAC works only with **`/64`** prefixes: with a `/120`, the phones cannot build their own addresses. And there is nothing to save: the garage has 256 `/64` networks, each with 2⁶⁴ addresses.

<a id="s-v-l19-06"></a>
### Solution V-L19-06

**1–b, 2–c, 3–a.**

<a id="s-v-l19-07"></a>
### Solution V-L19-07

Because an EUI-64 ID contains the **MAC address**, and a network card's factory MAC address never changes: a device could be recognized wherever it connects, on any network in the world, from the last 64 bits of its address. Random interface IDs (temporary ones, or ones that stay the same on one network but differ from network to network) protect **privacy**.

<a id="s-v-l19-08"></a>
### Solution V-L19-08

**`2001:db8:4f2a:1030::1`**: it is the gateway of the **storeroom** network, `2001:db8:4f2a:1030::/64`. Reread [18.3 in L18](L18_ipv6.md#l18_3).

<a id="s-v-l19-09"></a>
### Solution V-L19-09

**Correct answer: B.**

- **A.** IPv6 allows prefixes of any length (for example `/127` between two routers), but local networks with SLAAC are `/64`.
- **B.** Correct.
- **C.** Subnets do exist: every `/64` is one.
- **D.** VLSM is an exam topic for IPv4.

Reread [17.2 in L17](L17_subnetting_3.md#l17_2).

<a id="s-v-l19-10"></a>
### Solution V-L19-10

**Correct answer: B.**

- **A.** It is the I/G bit, with place value 1, that tells you whether an address is multicast.
- **B.** Correct.
- **C.** That would be U/L = 1.
- **D.** The broadcast address has all its bits set to 1.

Reread [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

---

<a id="l19_k"></a>
## 19.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L19-01 | How many `/64`s in a `/48`, `/56`, `/60`? | 65,536, 256, 16 |
| K-L19-02 | What are the three steps of modified EUI-64? | Split the MAC address, insert `fffe` in the middle, flip the U/L bit |
| K-L19-03 | How do you recognize an EUI-64 interface ID? | `ff:fe` in the middle |
| K-L19-04 | What does a Router Advertisement contain? | The network's prefix and the M and O flags; it comes from the router's link-local address |
| K-L19-05 | What is the gateway with SLAAC? | The link-local address of the router that sends the advertisement |
| K-L19-06 | M = 1? O = 1? | M: stateful DHCPv6 (address from the server; SLAAC is turned off only by A = 0 on the prefix). O: stateless DHCPv6 (DNS and other information) |
| K-L19-07 | Does DHCPv6 provide the gateway? | No: the gateway always comes from the router's advertisement |
| K-L19-08 | Why are IPv6 LANs `/64`? | SLAAC needs a 64-bit interface ID |

---

<a id="l19_f"></a>
## Lesson sources

- Android Developers Blog, *Simplifying advanced networking with DHCPv6 Prefix Delegation*, September 2025: <https://android-developers.googleblog.com/2025/09/simplifying-advanced-networking-with.html>.
- S. Thomson et al., *IPv6 Stateless Address Autoconfiguration*, RFC 4862, 2007.
- T. Narten et al., *Neighbor Discovery for IPv6*, RFC 4861, 2007: Router Advertisement, Router Solicitation, M and O flags.
- Cisco, *Implementing IPv6 Addressing and Basic Connectivity*, IOS 15.0SY (router advertisements, periodic and in response to solicitations): <https://www.cisco.com/en/US/docs/ios-xml/ios/ipv6/configuration/15-0sy/ip6-addrg-bsc-con.html>.
- R. Hinden, S. Deering, *IPv6 Addressing Architecture*, RFC 4291, 2006, Appendix A: modified EUI-64.
- T. Mrugalski et al., *Dynamic Host Configuration Protocol for IPv6 (DHCPv6)*, RFC 9915, 2026 (replaces RFC 8415 from 2018): stateless and stateful, prefix delegation.
- J. Jeong et al., *IPv6 Router Advertisement Options for DNS Configuration*, RFC 8106, 2017 (RDNSS).
- F. Gont, *A Method for Generating Semantically Opaque Interface Identifiers with IPv6 Stateless Address Autoconfiguration (SLAAC)*, RFC 7217, 2014; RFC 8981 (temporary addresses).
- RIPE NCC, *Best Current Operational Practice for Operators: IPv6 prefix assignment for end-users*, RIPE-690, 2017: `/48` and `/56`.
- Cisco, official exam topics for 200-301 v2.0: objective 1.4.

Android does not ask for a single address with DHCPv6; since 2025 it has supported prefix delegation.

---

[← Lesson 18 · IPv6: why it exists and how to write it](L18_ipv6.md) · [Contents](../README.md#contents) · [Lesson 20 · ARP: from IP to MAC →](L20_arp.md)
