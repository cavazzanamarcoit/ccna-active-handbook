<a id="l18"></a>
# Lesson 18 · IPv6: why it exists and how to write it

*Part III · Addresses and destinations*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural place for a break is after section 18.4. |
| **You need** | Your notebook and the table of hexadecimal digits from L05. For the activity in 18.7, the terminal. |
| **Before this lesson** | [L05 Hexadecimal](L05_esadecimale.md) (reading an IPv6 group) and [L13 IPv4: address, mask, and gateway](L13_ipv4.md) (network portion and host portion, prefix). |
| **CCNA v2.0 exam** | 1.4: shortening (abbreviating) and expanding IPv6 addresses; recognizing the types (global, unique local, link-local, multicast, anycast). |

**By the end of this lesson, you will be able to:**

1. explain why we need IPv6 and how many addresses it offers;
2. **shorten** an IPv6 address according to the rules, and **expand** it back to its full form;
3. read the **prefix** and tell the network portion from the **interface ID**;
4. recognize the types of address: **global** (GUA), **unique local** (ULA), **link-local**, **multicast**, and **anycast**, plus loopback and unspecified;
5. explain why an IPv6 interface has **several addresses** at the same time, and why there is no broadcast in IPv6.

---

<a id="l18_1"></a>
## 18.1 Today's problem: the provider offers IPv6

One morning Marta gets an email from the provider: “Dear customer, IPv6 is now enabled on your line. No action is required.” Curious, she opens the status page of the provider's box, as you taught her, and finds this:

| Item | Value |
| --- | --- |
| WAN IPv4 address | 198.51.100.37 |
| WAN IPv6 address | 2001:db8:4f2a::2 |
| Delegated IPv6 prefix | 2001:db8:4f2a:1000::/56 |
| LAN IPv6 address | 2001:db8:4f2a:1010::1/64 |

And on her PC, `ipconfig` now shows **three** different IPv6 addresses in addition to the usual `192.168.10.23`.

> “What are all these colons? Why does my PC have three addresses? And most of all: do I have to do anything?”

For now, no: the network works as before, and it now speaks IPv6 as well. But one day you will have to read, write, and compare these addresses, and without the right rules they look like hieroglyphics.

<a id="l18_p"></a>
### Take a guess

<a id="p-l18-01"></a>
**Take a guess · P-L18-01** · *prediction*

Roughly how many IPv6 addresses are there?

- **A.** Twice as many as in IPv4: about 8.6 billion.
- **B.** 128 billion.
- **C.** About 3.4 × 10³⁸: a number with 39 digits.
- **D.** Infinitely many.

<a id="p-l18-02"></a>
**Take a guess · P-L18-02** · *prediction*

In IPv4, broadcast is used by ARP, for example. What about IPv6?

- **A.** It has the same kind of broadcast, `ffff:ffff:…`.
- **B.** There is no broadcast: it uses multicast addresses, which are more targeted.
- **C.** Broadcast exists, but only between routers.
- **D.** IPv6 does not need to send messages to several recipients.

You will find the answers in sections 18.2 and 18.5.

<a id="l18_r"></a>
### What you need to know already

<a id="r-l18-01"></a>
**Quick check · R-L18-01**

How many bits are there in one group of an IPv6 address, such as `0db8`, and why?

<details>
<summary>Feedback</summary>

**16 bits**: 4 hexadecimal digits, each worth 4 bits. Reread [5.8 in L05](L05_esadecimale.md#l05_8).

</details>

<a id="r-l18-02"></a>
**Quick check · R-L18-02**

In `192.168.10.23/24`, what does the `/24` tell you?

<details>
<summary>Feedback</summary>

That the first **24 bits** are the network portion; the rest is the host portion. In IPv6 the prefix works the same way. Reread [13.3 in L13](L13_ipv4.md#l13_3).

</details>

---

<a id="l18_2"></a>
## 18.2 128 bits

IPv4 has run out of addresses (L14). NAT bought some time, but at a cost: it complicates life for applications that must be reachable from outside, it hides who is talking, and it needs devices that remember every connection. The lasting solution, standardized back in the late 1990s, is **IPv6**: addresses of **128 bits** instead of 32.

Here is the answer to **P-L18-01**: it is **C**. 2¹²⁸ ≈ **3.4 × 10³⁸**: 340 billion billion billion billion. Not twice as many (**A**: that would take one extra bit, not 96), not 128 billion (**B**: 128 is the number of bits), and not infinitely many (**D**), even if in practice they will not run out. To give you an idea: a single `/64` network, like the one you will see in Marta's office, contains 2⁶⁴ addresses, which is about four billion times the **entire** IPv4 Internet.

With so many addresses, the way you think changes:

- **no NAT** to make up for a shortage of addresses: every device can have a global address (protecting it is the firewall's job, Part VIII);
- **no need to save addresses** inside your networks: every local network is a `/64`, even if it has only three devices;
- **more than one address per interface**, each with its own job.

IPv4 and IPv6 live side by side: many networks today use **both** at once (*dual stack*), and that is the situation at the garage after the provider's email.

---

<a id="l18_3"></a>
## 18.3 Writing and shortening addresses

A full IPv6 address is made of **8 groups** of **4 hexadecimal digits**, separated by colons (L05):

`2001:0db8:0000:0000:0000:ff00:0042:8329`

Written like this, addresses are long and full of zeros. Two rules let you shorten, or *abbreviate*, them.

**Rule 1. You can drop the leading zeros of each group**, that is, the zeros at the start of the group. `0db8` → `db8`; `0042` → `42`; `0000` → `0`. Only the **leading** ones: `ff00` stays `ff00`, because the zeros at the end change the value.

`2001:db8:0:0:0:ff00:42:8329`

**Rule 2. Only one run of all-zero groups can be replaced with `::`.** A run is one or more zero groups in a row. The three `0` groups in a row become `::`:

`2001:db8::ff00:42:8329`

You can use `::` **only once**: if there were two, nobody could tell how many zero groups belong to each.

To get one unique form (useful when you compare or search), the guidelines in RFC 5952 add three details:

- if there is more than one run of zeros, shorten **the longest**; if they are equally long, **the first**;
- a **single** zero group is not replaced with `::`; write it as `0`;
- write the letters in **lowercase**.

<a id="t-l18-01"></a>
**Table 18.1 · T-L18-01** · examples of shortening

| Full form | Short form | What happened |
| --- | --- | --- |
| `2001:0db8:0000:0010:0000:0000:0000:0001` | `2001:db8:0:10::1` | the first `0000` is alone, so it stays as `0`; the three later ones become `::` |
| `2001:0db8:0000:0000:0001:0000:0000:0001` | `2001:db8::1:0:0:1` | two runs of two zero groups: shorten the first |
| `2001:0db8:1234:0000:abcd:0000:0000:0000` | `2001:db8:1234:0:abcd::` | the `::` can also go at the end |
| `0000:0000:0000:0000:0000:0000:0000:0001` | `::1` | the loopback |
| `fe80:0000:0000:0000:1c2b:9a4f:6d3e:21a7` | `fe80::1c2b:9a4f:6d3e:21a7` | the link-local address from L02 |

<a id="q-l18-01"></a>
**Stop and try · Q-L18-01** · *single choice*

What is the correct short form of `2001:0db8:0a00:0000:0000:0000:0000:00c1`?

- **A.** `2001:db8:a::c1`
- **B.** `2001:db8:a00::c1`
- **C.** `2001:db8:a00:0:0:0:0:c1`
- **D.** `2001:db8:a00::c1::`

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** `0a00` → `a00`, not `a`: you drop only the **leading** zeros.
- **B.** Correct.
- **C.** This is a valid way to write it, but it is not fully shortened: the run of zeros should be replaced with `::`.
- **D.** Two `::` are never allowed.

</details>

### Expanding

To get back to the full form, do the reverse:

1. count the groups that are written;
2. the `::` stands for as many `0000` groups as you need to reach **8**;
3. bring the shorter groups up to 4 digits by adding zeros **on the left**.

<a id="es-l18-01"></a>
**Worked example · ES-L18-01** · expanding `fd12:3456:789a:1::25`

1. Groups written: `fd12`, `3456`, `789a`, `1`, `25` → **5**.
2. The `::` stands for 8 − 5 = **3** groups: `0000:0000:0000`.
3. Filling in the digits: `1` → `0001`; `25` → `0025`.

Result: **`fd12:3456:789a:0001:0000:0000:0000:0025`**.

**The reasoning in brief:** count the groups, let the `::` fill up to eight, add zeros on the left.

<a id="cg-l18-01"></a>
**Guided case · CG-L18-01** · back and forth

Fill in the blanks.

| Short form | Groups written | The `::` stands for | Full form |
| --- | --- | --- | --- |
| `2001:db8:c::d` | **____** | **____** groups | **________________** |
| `2001:db8:0:a::5` | **____** | **____** groups | **________________** |
| **________** | | | `2001:0db8:aaaa:0001:0000:0000:0000:0100` |

<details>
<summary>Feedback</summary>

| Short form | Groups written | The `::` stands for | Full form |
| --- | --- | --- | --- |
| `2001:db8:c::d` | **4** | **4** groups | `2001:0db8:000c:0000:0000:0000:0000:000d` |
| `2001:db8:0:a::5` | **5** | **3** groups | `2001:0db8:0000:000a:0000:0000:0000:0005` |
| **`2001:db8:aaaa:1::100`** | | | `2001:0db8:aaaa:0001:0000:0000:0000:0100` |

In the last one, `0100` becomes `100`, not `1`: the zeros at the end stay.

</details>

---

<a id="l18_4"></a>
## 18.4 Prefix and interface ID

As in IPv4, an IPv6 address has a **network** portion and a portion that identifies the **device**. In IPv6 you do not write a mask: you **always** use the prefix with the slash.

In local networks the rule is almost always the same: **`/64`**. The first **64 bits** (the first 4 groups) are the network **prefix**; the last **64 bits** (the last 4 groups) are the **interface ID**, the equivalent of the host portion.

<a id="f-l18-01"></a>
**Figure 18.1**

![The address 2001:db8:4f2a:1010::1 with prefix /64: the first four groups form the network prefix, the last four the interface ID.](../figure/L18/F-L18-01.svg)

In an IPv6 local network, the first 64 bits identify the network and the last 64 identify the interface.

To find the prefix of a `/64` address, just keep the first 4 groups and set the rest to zero:

`2001:db8:4f2a:1010:a8b3:ff:fe12:3456/64` → prefix **`2001:db8:4f2a:1010::/64`**

In Marta's office, the prefix is `2001:db8:4f2a:1010::/64`, and the provider's box has taken the interface ID `::1` for itself. Where the numbers `4f2a` and `1010` come from, and how PCs choose their own interface ID, you will see in L19.

> **Common mistake · Counting the prefix in digits instead of bits.** `/64` means 64 **bits**, which is **16 hexadecimal digits**, or **4 groups**. A `/48` is 3 groups; a `/56` is 3 and a half groups (the half is the first 2 digits of the fourth group).

<a id="q-l18-02"></a>
**Stop and try · Q-L18-02** · *calculation*

What is the `/64` prefix of the address `2001:db8:0:a::5`?

<details>
<summary>Feedback</summary>

**`2001:db8:0:a::/64`**. When you expand the address, the first four groups are `2001:0db8:0000:000a`; set the others to zero and shorten again. If you wrote `2001:db8::a/64`, you moved the `a` into the last group: that is a completely different network (in fact, it is not even a valid prefix).

</details>

> **Break.** If you need one, stop here. When you start again, shorten `2001:0db8:0000:0000:0000:ff00:0042:8329` out loud (your old example from L05).

---

<a id="l18_5"></a>
## 18.5 The types of address

In IPv6 you recognize the **type** of an address from its first digits. It is the first thing to look at when you read one.

<a id="t-l18-02"></a>
**Table 18.2 · T-L18-02** · the types of IPv6 address

| Type | Prefix | How it starts | What it is for | IPv4 equivalent |
| --- | --- | --- | --- | --- |
| **Global unicast** (GUA) | `2000::/3` | `2` or `3` | reachable from the whole Internet | public address |
| **Unique local** (ULA) | `fc00::/7` | in practice `fd` | only inside an organization; does not travel on the Internet | private address (roughly) |
| **Link-local** | `fe80::/10` | `fe80` | only on the local link; **every** IPv6 interface has one, which it creates by itself | `169.254` (but here it is always present and in use) |
| **Multicast** | `ff00::/8` | `ff` | a group of recipients | multicast `224.0.0.0/4`, but here it also replaces broadcast |
| **Loopback** | `::1/128` | — | “myself” | `127.0.0.1` |
| **Unspecified** | `::/128` | — | “no address”, used as the source before the device has one | `0.0.0.0` |
| **Documentation** | `2001:db8::/32` | `2001:db8` | examples and books, like this one | `192.0.2.0/24` and the others like it |

**Link-local deserves a few words.** Every IPv6 interface creates this address by itself when it comes up, without any server: that is why you saw `fe80::…` in L02 even though nobody had configured it. It never crosses a router, but it is used all the time: devices use it to talk to their neighbors and to the router, and routers use it among themselves (Part V). In IPv4 a `169.254` address is a sign of a fault; in IPv6 an `fe80` address is **normal**.

**Multicast instead of broadcast.** Here is the answer to **P-L18-02**: it is **B**. In IPv6, broadcast **does not exist**. Targeted multicast groups take its place: a message for “all the devices on the link” goes to `ff02::1`, and one for “all the routers” goes to `ff02::2`. Devices that are not interested do not even have to open it. There is no `ffff:…` address (**A**), routers have no broadcast of their own either (**C**), and messages to several recipients are certainly needed (**D**), for example to find neighbors (L21).

**Anycast.** An **anycast** address is a unicast address assigned to **more than one** device, usually in different places: the packet reaches **the nearest one**. It has no special prefix; only the configuration tells you that an address is anycast. It is used, for example, for the big DNS servers spread around the world.

<a id="f-l18-02"></a>
**Figure 18.2**

![Map of the IPv6 space: global addresses start with 2 or 3, unique local with fd, link-local with fe80, multicast with ff; the loopback is ::1 and the unspecified address is ::.](../figure/L18/F-L18-02.svg)

The first digits of an IPv6 address tell you its type: 2 or 3 global, fd unique local, fe80 link-local, ff multicast.

<a id="q-l18-03"></a>
**Stop and try · Q-L18-03** · *matching*

Match each address to its type.

| Address | Type |
| --- | --- |
| 1. `fe80::a8b3:ff:fe12:3456` | a. Multicast |
| 2. `2001:db8:4f2a:1010::1` | b. Unique local |
| 3. `ff02::2` | c. Link-local |
| 4. `fd00:ab:cd::7` | d. Global (for documentation) |

<details>
<summary>Feedback</summary>

**1–c, 2–d, 3–a, 4–b.** The second one starts with `2`, like many (but not all) global addresses: this one is from the block reserved for examples, `2001:db8::/32`. In a real network you would see the prefix assigned by the provider instead.

</details>

---

<a id="l18_6"></a>
## 18.6 Why Marta's PC has three addresses

Now we can read what `ipconfig` was showing on Marta's PC:

| Address | Type | Where it comes from |
| --- | --- | --- |
| `2001:db8:4f2a:1010:91c4:7e2:3b5a:c08d` | global | built by the PC from the prefix advertised by the provider's box (L19) |
| `2001:db8:4f2a:1010:5d1e:a02f:9c33:417b` | **temporary** global | like the one above, but with a random interface ID that is renewed over time (the standard suggests every day), for privacy (like the randomized MAC address in L05) |
| `fe80::91c4:7e2:3b5a:c08d%12` | link-local | created by the PC by itself; the `%12` is the number of the network interface: every interface has an address that starts with `fe80::`, and the number tells Windows which one to use |

Three addresses, three jobs: the link-local address for talking to neighbors, the stable global one for being reachable, and the temporary one for going out to the Internet without always being recognizable by the same interface ID. This is normal: everything is working as intended.

<a id="es-l18-02"></a>
**Worked example · ES-L18-02** · reading an unknown address

The log of a network device shows `fd3c:91b7:20e4::53`. What can we say about it?

1. **Type:** it starts with `fd` → **unique local**. It does not come from the Internet: it is an internal address of some organization.
2. **Expansion:** 4 groups written (`fd3c`, `91b7`, `20e4`, `53`), so `::` = 4 groups: `fd3c:91b7:20e4:0000:0000:0000:0000:0053`.
3. **`/64` prefix:** `fd3c:91b7:20e4::/64` (the fourth group is 0).
4. **Interface ID:** `::53`, chosen by hand: a number this small almost always means that a person configured the address, often on a server.

**The reasoning in brief:** type from the first digits → expansion to see the groups → prefix and interface ID.

<a id="ct-l18-01"></a>
**Your turn · CT-L18-01** · four addresses in a log

For each one, give the type, the full form and, if it is unicast, the `/64` prefix.

1. `2001:db8:4f2a:1010::1`
2. `ff02::1`
3. `fe80::1`
4. `2001:db8::1:0:0:1`

<details>
<summary>Solution</summary>

1. **Global** (documentation). `2001:0db8:4f2a:1010:0000:0000:0000:0001`. Prefix `2001:db8:4f2a:1010::/64`. It is the provider's box, on Marta's office network.
2. **Multicast**, “all the nodes on the link”. `ff02:0000:0000:0000:0000:0000:0000:0001`. It makes no sense to talk about a `/64` prefix for a multicast address.
3. **Link-local**. `fe80:0000:0000:0000:0000:0000:0000:0001`. Prefix `fe80::/64`. An interface ID this short was almost certainly chosen by hand: for example, someone configuring a router may choose `fe80::1` because it is easy to remember.
4. **Global** (documentation). `2001:0db8:0000:0000:0001:0000:0000:0001`: the `::` replaces the first of the two runs of zeros. Prefix `2001:db8::/64`.

</details>

---

<a id="l18_7"></a>
## 18.7 Your computer's IPv6 addresses

<a id="a-l18-01"></a>
**Activity · A-L18-01** · count and classify

Find your computer's IPv6 addresses. These commands only **observe**; they change nothing.

| System | Command |
| --- | --- |
| Windows | `ipconfig` |
| macOS | `ifconfig en0 \| grep inet6` (or your own interface) |
| Linux | `ip -6 addr` |

1. How many IPv6 addresses does the interface you are using have?
2. For each one, write the type and, if it is unicast, the `/64` prefix.
3. Try `ping ::1` (on macOS `ping6 ::1`; on Linux `ping -6 ::1`, or `ping6 ::1` on older versions).

<details>
<summary>What to expect</summary>

Always at least one **link-local** address, `fe80::…`. If your provider and your home router use IPv6, you will also see one or more **global** addresses that start with `2` (often one stable and one or more temporary, with the same `/64` prefix). On Linux, the link-local address has `scope link` next to it, and the global ones have `scope global`. The ping to `::1` gets a reply right away: it is the loopback.

If you see only the `fe80` address, your line does not use IPv6, or your home router does not hand it out in the house: this is common, and it is not a fault.

</details>

---

<a id="l18_8"></a>
## 18.8 Explain it in your own words

<a id="e-l18-01"></a>
**Explain it in your own words · E-L18-01** · *open answer*

Answer Marta in 5–7 lines: “Why does my PC have three IPv6 addresses, and should I worry?” Use the words link-local, global, and temporary.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that in IPv6 every interface normally has several addresses with different jobs;
- describes the **link-local** address (only for neighbors, always present), the **global** one (reachable from the Internet), and the **temporary** one (for privacy);
- reassures her: this is how it is meant to work, and there is nothing to do.

**Example:** “With IPv6, every PC has several addresses, each with its own job. The one that starts with fe80 is the link-local address: the PC creates it by itself and uses it to talk to its neighbors and to the provider's box. Then there are two global addresses, built from the prefix that the provider gave the garage: a stable one, so that the PC can be found, and a temporary one that changes often, so that the websites you visit do not always recognize you by the same number. It is all normal: you do not have to touch anything.”

</details>

---

<a id="l18_r2"></a>
## Summary

- **IPv6:** addresses of **128 bits**, 2¹²⁸ ≈ 3.4 × 10³⁸. It lives side by side with IPv4 (**dual stack**).
- An address is written as **8 groups** of 4 hexadecimal digits separated by `:`.
- **To shorten:** drop the **leading** zeros of each group; replace **one** run of zero groups with `::` (the longest, or the first if they are equally long; never for a single group); use lowercase.
- **To expand:** the `::` stands for as many `0000` groups as you need to reach 8; bring every group up to 4 digits with zeros on the left.
- In local networks: **`/64`** = 64 bits of prefix + 64 bits of **interface ID**.
- Types: **global** `2000::/3` (2 or 3), **unique local** `fc00::/7` (`fd`), **link-local** `fe80::/10` (always present), **multicast** `ff00::/8`, **loopback** `::1`, **unspecified** `::`, **documentation** `2001:db8::/32`. **Anycast:** a unicast address assigned to more than one device.
- In IPv6 **there is no broadcast**: multicast is used instead (`ff02::1` all nodes, `ff02::2` all routers).

---

<a id="l18_v"></a>
## 18.9 Lesson quiz

Ten questions; the last three review L14, L13, and L05. Write down how sure you are of each answer, then check in section 18.10.

<a id="v-l18-01"></a>
### V-L18-01 · calculation

Shorten `2001:0db8:0000:0000:0000:0000:0000:0001` and `2001:0db8:0001:0000:0000:0000:0000:0000`.

<a id="v-l18-02"></a>
### V-L18-02 · calculation

Expand `2001:db8:c::d`. How many groups does the `::` stand for?

<a id="v-l18-03"></a>
### V-L18-03 · find the mistake

A student shortens `2001:0db8:0000:00a0:0000:0000:0000:0001` to `2001:db8::a::1`. Find the two mistakes and write the correct form.

<a id="v-l18-04"></a>
### V-L18-04 · single choice

Which address does **every** active IPv6 interface have, even with no server or router on the network?

- **A.** A global address, `2000::/3`
- **B.** A unique local address, `fd00::/8`
- **C.** A link-local address, `fe80::/10`
- **D.** The multicast address `ff02::2`

<a id="v-l18-05"></a>
### V-L18-05 · true or false, with reasons

“In IPv6, to send a message to all the devices on the local network, you use the address `ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff`.”

<a id="v-l18-06"></a>
### V-L18-06 · multiple choice (more than one correct answer)

Which addresses are **global unicast**? Select all the correct answers. (What counts is the type of address, not whether it is really used on the Internet.)

- **A.** `2a00:1450:4002:80a::200e`
- **B.** `fe80::1`
- **C.** `2600:3c00::1`
- **D.** `fd12::1`
- **E.** `2001:db8:4f2a:1010::1`

<a id="v-l18-07"></a>
### V-L18-07 · open answer

Why does the rule say that `::` can be used only once?

<a id="v-l18-08"></a>
### V-L18-08 · review L14 · matching

Match each IPv4 address to its IPv6 “equivalent”.

| IPv4 | IPv6 |
| --- | --- |
| 1. `127.0.0.1` | a. `2001:db8::/32` |
| 2. `0.0.0.0` | b. `::1` |
| 3. `192.0.2.0/24` | c. `::` |

<a id="v-l18-09"></a>
### V-L18-09 · review L13 · calculation

An IPv4 address has 32 bits, and with `/24`, 24 of them are network bits. How many bits of interface ID does an IPv6 `/64` address have? The whole IPv6 address is how many times as long as the IPv4 one?

<a id="v-l18-10"></a>
### V-L18-10 · review L05 · calculation

Convert the group `fe80` to binary, and say how many hexadecimal digits the first 10 bits of the prefix `fe80::/10` correspond to.

---

<a id="l18_s"></a>
## 18.10 Explained solutions

<a id="s-v-l18-01"></a>
### Solution V-L18-01

**`2001:db8::1`** and **`2001:db8:1::`**. In the second one, the `::` is at the end and stands for five groups.

<a id="s-v-l18-02"></a>
### Solution V-L18-02

`2001:0db8:000c:0000:0000:0000:0000:000d`: 4 groups are written, so the `::` stands for **4** groups.

<a id="s-v-l18-03"></a>
### Solution V-L18-03

Mistakes: **two `::`** (not allowed: nobody could tell how many zeros belong to each) and **`00a0` written as `a`** (the zero at the end changes the value: `00a0` → `a0`). Correct form: **`2001:db8:0:a0::1`**. The single zero group stays as `0`; the `::` goes on the longest run, the three zero groups before the `1`.

<a id="s-v-l18-04"></a>
### Solution V-L18-04

**Correct answer: C.**

- **A.** A global address does not appear by itself: it must be entered by hand or obtained from the network, through a router advertisement or DHCPv6 (L19).
- **B.** A unique local address must also be configured or advertised.
- **C.** Correct: every interface creates its link-local address by itself.
- **D.** This is a multicast group that routers join, not an address that every interface has.

<a id="s-v-l18-05"></a>
### Solution V-L18-05

**False.** In IPv6, broadcast does not exist. For “all the devices on the link” you use the multicast address **`ff02::1`**.

<a id="s-v-l18-06"></a>
### Solution V-L18-06

**Correct answers: A, C, E.**

- **A.** Correct: it starts with `2`.
- **B.** Link-local.
- **C.** Correct: it starts with `2`, inside `2000::/3`.
- **D.** Unique local.
- **E.** Correct: it has the form of a global unicast address, inside `2000::/3`. It belongs to the block reserved for documentation, so it is not routed on the Internet.

<a id="s-v-l18-07"></a>
### Solution V-L18-07

Because the `::` stands for “as many zero groups as you need to reach 8”. With a single `::` there is only one possible count; with two, the missing groups could be split between them in several ways, and the address would be ambiguous. A good answer mentions the ambiguity.

<a id="s-v-l18-08"></a>
### Solution V-L18-08

**1–b, 2–c, 3–a.** Reread [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

<a id="s-v-l18-09"></a>
### Solution V-L18-09

**64 bits** of interface ID (128 − 64). The IPv6 address is **4 times** as long (128 ÷ 32). Reread [13.3 in L13](L13_ipv4.md#l13_3).

<a id="s-v-l18-10"></a>
### Solution V-L18-10

`fe80` = `1111` `1110` `1000` `0000`. The first 10 bits are `1111111010`: the first **two** digits (`fe`, 8 bits) plus 2 bits of the third. That is why `fe80::/10` also includes `fe9…`, `fea…`, and `feb…`, but in practice you will see almost only `fe80`. Reread [5.5 in L05](L05_esadecimale.md#l05_5).

---

<a id="l18_k"></a>
## 18.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L18-01 | How many bits does an IPv6 address have, and how is it written? | 128 bits; 8 groups of 4 hexadecimal digits separated by `:` |
| K-L18-02 | The two rules for shortening? | Drop the leading zeros of each group; only one run of zero groups → `::` |
| K-L18-03 | More than one run of zeros: which do you shorten? | The longest; if they are equally long, the first. Never a single group |
| K-L18-04 | How do you expand the `::`? | As many `0000` as you need to reach 8 groups |
| K-L18-05 | Structure of an address in a local network? | `/64`: 64 bits of prefix + 64 of interface ID |
| K-L18-06 | Prefixes for global, unique local, link-local, multicast? | `2000::/3`, `fc00::/7` (`fd`), `fe80::/10`, `ff00::/8` |
| K-L18-07 | Loopback and unspecified in IPv6? | `::1` and `::` |
| K-L18-08 | What replaces broadcast in IPv6? | Multicast (`ff02::1` all nodes) |
| K-L18-09 | What is an anycast address? | A unicast address assigned to more than one device; the nearest one answers |

---

<a id="l18_f"></a>
## Lesson sources

- S. Deering, R. Hinden, *Internet Protocol, Version 6 (IPv6) Specification*, RFC 8200, 2017.
- R. Hinden, S. Deering, *IP Version 6 Addressing Architecture*, RFC 4291, 2006: format, types, anycast.
- S. Kawamura, M. Kawashima, *A Recommendation for IPv6 Address Text Representation*, RFC 5952, 2010: the canonical short form.
- R. Hinden, B. Haberman, *Unique Local IPv6 Unicast Addresses*, RFC 4193, 2005.
- F. Gont et al., *Temporary Address Extensions for Stateless Address Autoconfiguration in IPv6*, RFC 8981, 2021 (temporary addresses).
- RFC 3849 (`2001:db8::/32`).
- Cisco, official exam topics for 200-301 v2.0: objective 1.4.

The addresses of the provider's box and of Marta's PC use the documentation block: a real provider assigns its own prefix.

---

[← Lesson 17 · Subnetting 3: VLSM and the addressing plan](L17_subnetting_3.md) · [Contents](../README.md#contents) · [Lesson 19 · IPv6: prefixes and address assignment →](L19_ipv6_prefissi.md)
