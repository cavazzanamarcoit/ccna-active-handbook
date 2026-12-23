<a id="l13"></a>
# Lesson 13 · IPv4: address, mask, and gateway

*Part III · Addresses and destinations*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural break is after section 13.4. |
| **You need** | A notebook, a pencil, and the table of bit place values from L04. For the activity in 13.7, the terminal on your computer. |
| **Before this lesson** | [L04 Bits, bytes, and binary numbers](L04_bit_byte_binario.md) (8-bit conversions) and [L12 How a switch learns and forwards](L12_switch.md) (what a switch does, and what it does not do). |
| **CCNA v2.0 exam** | 1.3: *Troubleshoot IPv4 address configuration, assignment, and subnetting (public and private)*. Here you learn the basics: address, mask, prefix, gateway, and the local-or-remote decision. |

**By the end of this lesson, you will be able to:**

1. read an IPv4 address as **four octets** and as **32 bits**;
2. explain what the **mask** does: it separates the **network** portion from the **host** portion;
3. convert a mask to a **prefix** and back, for example 255.255.255.0 to `/24`;
4. find a host's **network** address with the **bitwise AND**;
5. decide, as a computer does, whether a destination is **local** or **remote**, and explain what the **gateway** is for.

---

<a id="l13_1"></a>
## 13.1 Today's problem: the PC that prints but can't get on the Internet

Two things have happened at the garage since last time.

First, the shop software has moved. It used to run on the PC at the back of the office, but people also needed that PC for their work, and every time someone turned it off, the storeroom could no longer use the shop software. The technician has installed a small **server**, a quiet box under the desk that is always on, and moved the shop software there. The PC at the back of the office is now a PC like any other.

Second, the vendor of the diagnostic equipment has updated the **diagnostic station**, the one connected to the office switch. The vendor set up the network by hand, and ever since:

> “It prints job sheets with no trouble. But it no longer downloads the updates for the cars' control units: it says there's no Internet. And yet the other PCs are online.”

The technician opens the diagnostic station's network settings and finds:

| Setting | Value |
| --- | --- |
| IP address | 192.168.10.40 |
| Mask | 255.255.255.0 |
| Default gateway | 192.168.1.1 |

For comparison, here are the settings of a PC that works:

| Setting | Value |
| --- | --- |
| IP address | 192.168.10.23 |
| Mask | 255.255.255.0 |
| Default gateway | 192.168.10.1 |

The IP addresses differ, but that is normal: every device has its own. The other row that differs is the gateway. But why does that row block the Internet and not printing? By the end of the lesson you will be able to explain it, with a line of reasoning that you will use for every network fault you ever work on.

<a id="l13_p"></a>
### Take a guess

<a id="p-l13-01"></a>
**Take a guess · P-L13-01** · *prediction*

When the diagnostic station sends job sheets to the printer, which is on the same office network, does it use the gateway?

- **A.** Yes, every message always goes through the gateway.
- **B.** No: for destinations on the same network, the computer delivers directly, without the gateway.
- **C.** Only if the printer is on the Wi-Fi.
- **D.** Only the first time; then it learns the direct path.

<a id="p-l13-02"></a>
**Take a guess · P-L13-02** · *prediction*

An IPv4 address such as `192.168.10.40` is made of…

- **A.** 4 numbers from 0 to 255, that is, 32 bits in all.
- **B.** 4 numbers from 0 to 999.
- **C.** 12 decimal digits of any kind.
- **D.** 6 bytes, like a MAC address.

The answers are in sections 13.2 and 13.5.

<a id="l13_r"></a>
### What you need to know already

<a id="r-l13-01"></a>
**Quick check · R-L13-01**

What is the largest number you can write with 8 bits? And how do you write it in binary?

<details>
<summary>Feedback</summary>

**255**, that is, `11111111`: 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1. Reread [4.4 in L04](L04_bit_byte_binario.md#l04_4).

</details>

<a id="r-l13-02"></a>
**Quick check · R-L13-02**

Two PCs are connected to the same switch. Is that enough for them to talk to each other?

<details>
<summary>Feedback</summary>

**No.** The switch delivers the frames, but each PC decides **for itself** whether the other one is a neighbor, by looking at the IP addresses. You saw this in L02 (CT-L02-01): with addresses from different networks the ping failed, even on the same switch. Today you will find out why. Reread [12.6 in L12](L12_switch.md#l12_6).

</details>

---

<a id="l13_2"></a>
## 13.2 The IPv4 address

Every device that communicates using the IP protocol has an **IP address** on each network interface card (NIC) it uses. Here we use version 4, **IPv4**: it is the most widespread, although its successor, IPv6, is gaining ground (you will see it in L18).

An IPv4 address is a **32-bit** number. Written in binary, it would be unreadable:

`11000000101010000000101000101000`

To make it easier, we divide it into **4 groups of 8 bits**, called **octets**. Each octet is written in decimal and separated from the next by a dot. This is **dotted decimal notation**:

| | 1st octet | 2nd octet | 3rd octet | 4th octet |
| --- | --- | --- | --- | --- |
| Binary | `11000000` | `10101000` | `00001010` | `00101000` |
| Decimal | 192 | 168 | 10 | 40 |

Here is the answer to **P-L13-02**: it is **A**. Four numbers, each **from 0 to 255** because that is the largest value that fits in 8 bits, for a total of **32 bits**. A number like 300 in an IPv4 address is always a typing mistake (**B**). There are at most 12 decimal digits, but they cannot be “of any kind”: every octet has a maximum value (**C**). And 6 bytes is the length of a MAC address (**D**): an IPv4 address has 4.

**MAC and IP: two addresses, two jobs.** The MAC address (L11) is written into the card by the manufacturer and is used to deliver frames **inside** a local network. The IP address is chosen by whoever manages the network and is used to reach a device **anywhere**, even across many networks. Think of the name on an apartment's doorbell and the full postal address: the first is enough for someone already standing in the hallway; the second is what you need to get there from another city.

<a id="q-l13-01"></a>
**Stop and try · Q-L13-01** · *multiple choice (more than one correct answer)*

Which of these are correctly written IPv4 addresses? Select all the correct answers.

- **A.** `10.0.0.1`
- **B.** `192.168.1.256`
- **C.** `172.16.254.3`
- **D.** `192.168.1`
- **E.** `0.0.0.0`

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct: four octets between 0 and 255.
- **B.** 256 does not fit in 8 bits.
- **C.** Correct.
- **D.** One octet is missing: there are always four.
- **E.** Correct as far as the notation goes: it is an address with a special meaning, which you will see in L14.

</details>

---

<a id="l13_3"></a>
## 13.3 Network and host: the mask and the prefix

An IP address has **two parts**, just as a postal address has a street and a house number:

- the **network** portion says **which network** the device is on; it is the same for all the devices on that network;
- the **host** portion says **which device** it is on that network.

In the garage's office, all the addresses start with `192.168.10.`: that is the network portion. The last number changes from device to device: `.1` is the provider's box, `.10` the server, `.23` a PC, `.40` the diagnostic station.

But where does the network portion end and the host portion begin? It is not always after the third octet. A second 32-bit number, which always goes with the address, tells you: the **subnet mask**, or simply the mask.

A mask is **a run of 1s followed by a run of 0s**. The 1s cover the network portion, the 0s the host portion.

| | 1st octet | 2nd octet | 3rd octet | 4th octet |
| --- | --- | --- | --- | --- |
| Address | 192 | 168 | 10 | 40 |
| Mask | 255 | 255 | 255 | 0 |
| Mask in binary | `11111111` | `11111111` | `11111111` | `00000000` |
| | network | network | network | host |

Because the 1s are always all on the left, you can describe the mask just by saying **how many there are**. That number is the **prefix** (in full, *prefix length*), written after the address with a slash: 255.255.255.0 has 24 bits set to 1, so you write **`/24`**. The diagnostic station's address, together with its mask, becomes **`192.168.10.40/24`**.

<a id="t-l13-01"></a>
**Table 13.1 · T-L13-01** · the three simplest masks

| Mask | Prefix | Network portion | Example |
| --- | --- | --- | --- |
| 255.0.0.0 | `/8` | the 1st octet | `10.20.30.40/8` → network `10.` |
| 255.255.0.0 | `/16` | the first two octets | `172.16.5.9/16` → network `172.16.` |
| 255.255.255.0 | `/24` | the first three octets | `192.168.10.40/24` → network `192.168.10.` |

There are also masks whose boundary falls **inside** an octet, such as 255.255.255.192 (`/26`). They are the heart of *subnetting*, which you will learn in L15. Today these three are enough, because the reasoning is the same.

> **Common mistake · “255.0.255.0 is a mask.”** No. In a mask, the 1s must all be consecutive, starting from the left: in binary, 255.0.255.0 has 0s in between the 1s, so it is not valid. Windows, for example, rejects it with an error message. For the same reason, only a few values can appear in each octet of a mask: 0, 128, 192, 224, 240, 248, 252, 254, 255. You will see them again in L15.

<a id="q-l13-02"></a>
**Stop and try · Q-L13-02** · *calculation*

1. Which prefix corresponds to the mask 255.255.0.0?
2. Which mask corresponds to the prefix `/8`?
3. In the address `172.16.5.9/16`, what is the host portion?

<details>
<summary>Feedback</summary>

1. **`/16`**: two octets of 8 bits, all set to 1.
2. **255.0.0.0**.
3. **`5.9`**: the last two octets. The network portion is `172.16`.

</details>

---

<a id="l13_4"></a>
## 13.4 The bitwise AND: finding the network

A computer does not “look at” octets the way we do. To find the network it belongs to, it performs a mechanical operation on the bits: the **bitwise AND** of the address and the mask.

The AND of two bits gives **1 only if both are 1**:

| a | b | a AND b |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Write the address and the mask one above the other, in binary, and do the AND column by column. Where the mask has a **1**, the address bit **passes through** unchanged; where the mask has a **0**, the result is **0**. What you get is the **network address**: the network portion of the address, with the host portion zeroed out.

<a id="es-l13-01"></a>
**Worked example · ES-L13-01** · the diagnostic station's network

Address `192.168.10.40`, mask 255.255.255.0.

| | 1st octet | 2nd octet | 3rd octet | 4th octet |
| --- | --- | --- | --- | --- |
| Address | `11000000` | `10101000` | `00001010` | `00101000` |
| Mask | `11111111` | `11111111` | `11111111` | `00000000` |
| AND | `11000000` | `10101000` | `00001010` | `00000000` |
| Decimal | 192 | 168 | 10 | 0 |

The network is **`192.168.10.0/24`**.

Notice the shortcut: where an octet of the mask is **255**, the result is the address octet, unchanged; where it is **0**, the result is 0. So with today's masks, you just copy the network octets and zero out the others. The bit-by-bit calculation becomes essential when the boundary falls inside an octet, in L15.

**The reasoning in brief:** address AND mask = network address. Mask octet 255 → copy; 0 → zero out.

<a id="f-l13-01"></a>
**Figure 13.1**

![The address 192.168.10.40 and the mask 255.255.255.0 written in binary, one above the other. In the first 24 bits, where the mask is 1, the address bits pass through to the result; in the last 8, where it is 0, the result is 0. This gives 192.168.10.0.](../figure/L13/F-L13-01.svg)

The bitwise AND: where the mask has a 1, the address bit passes through; where it has a 0, the bit is zeroed out. The result is the network address.

<a id="cg-l13-01"></a>
**Guided case · CG-L13-01** · three networks

Fill in the blanks. For the third one, use binary for at least the octet that changes.

| Address | Mask | Network |
| --- | --- | --- |
| `10.20.30.40` | 255.0.0.0 | **________** |
| `172.16.200.9` | 255.255.0.0 | **________** |
| `192.168.37.129` | 255.255.255.0 | **________** |

<details>
<summary>Feedback</summary>

| Address | Mask | Network |
| --- | --- | --- |
| `10.20.30.40` | 255.0.0.0 | **`10.0.0.0/8`** |
| `172.16.200.9` | 255.255.0.0 | **`172.16.0.0/16`** |
| `192.168.37.129` | 255.255.255.0 | **`192.168.37.0/24`** |

In the third one: 129 = `10000001`, which ANDed with `00000000` gives `00000000`. If you wrote `172.16.200.0` for the second one, you copied one octet too many: with `/16`, the network portion is only the first two.

</details>

> **Break.** If you need to, stop here. When you come back, answer out loud: what does `/24` tell you? What does the AND of an address and its mask give you?

---

<a id="l13_5"></a>
## 13.5 Local or remote? The host's decision and the gateway

Every time a computer has to send a packet, it first asks itself: **is the recipient on my network?**

- If **yes** (a **local** destination), it delivers the packet **directly**: it puts the recipient's MAC address in the frame and hands the frame to the switch.
- If **no** (a **remote** destination), it delivers the packet to the **default gateway**: the router on its network, which knows how to send it onward. In the frame it puts the **gateway's** MAC address, while in the packet the destination IP address is still that of the final recipient.

How does it decide? With the AND, twice:

1. **my network:** my address AND **my** mask;
2. **the recipient's network, as I see it:** the recipient's address AND **my** mask;
3. if the two results are **the same** → local; if they are **different** → remote.

Pay attention to step 2: the computer always uses its **own** mask, because it does not know the recipient's. That is why a wrong mask on a single device causes strange faults, as you will see in L15.

Here is the answer to **P-L13-01**: it is **B**. The printer is on the same network: the diagnostic station delivers the job sheets to it **directly**, and the gateway plays no part. Not everything goes through the gateway (**A**): only what leaves the network does. Wi-Fi does not change the decision (**C**): the printer uses the Wi-Fi of the provider's box, but it is still on the same IP network. And there is no “learned path” (**D**): the computer makes the same decision, in the same way, for every packet.

<a id="f-l13-02"></a>
**Figure 13.2**

![Diagram: the computer compares the destination's network, calculated with its own mask, with its own network. If they match, it delivers directly to the recipient; if not, it delivers to the default gateway, which takes the packet out of the network.](../figure/L13/F-L13-02.svg)

The host's decision: if the destination address AND the host's own mask gives the host's own network, delivery is direct; otherwise, the packet goes to the gateway.

**Two rules about the gateway** follow from this mechanism:

- the gateway must be **on the same network** as the host: the host has to be able to reach it **directly**, because the gateway is where it delivers everything it cannot deliver by itself;
- with no gateway, or with a wrong one, the host talks perfectly well to its **neighbors** and to **no one else**.

On the garage's network, the gateway is the provider's box, `192.168.10.1`: the router is inside it (L03).

> **Under the hood · And who tells the computer the gateway's MAC address?** The computer knows the gateway's IP address, but to build the frame it needs the gateway's MAC address. It asks for it with a broadcast: “who has 192.168.10.1?”. This is ARP, the star of L20.

<a id="q-l13-03"></a>
**Stop and try · Q-L13-03** · *single choice*

A PC has the address `192.168.10.23/24`. It has to send one packet to the shop server, `192.168.10.10`, and then one to the supplier's website, `203.0.113.80`. Where does it deliver the two packets?

- **A.** Both to the gateway.
- **B.** The first directly to the server, the second to the gateway.
- **C.** The first to the gateway, the second directly.
- **D.** Both directly.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The server is on the same network: no gateway needed.
- **B.** Correct: `192.168.10.10` AND 255.255.255.0 = `192.168.10.0`, the PC's network; `203.0.113.80` gives `203.0.113.0`, a different network.
- **C.** It is the other way around.
- **D.** The supplier's website cannot be reached without a router.

</details>

---

<a id="l13_6"></a>
## 13.6 Back to the diagnostic station

Now let's look at the settings again with fresh eyes.

- **Its network:** `192.168.10.40` AND 255.255.255.0 = **`192.168.10.0`**.
- **The printer** (`192.168.10.31`): same network → direct delivery. **It works.**
- **The update server** (on the Internet): different network → the packet goes to the gateway. The configured gateway is `192.168.1.1`.
- **Is the gateway on its network?** `192.168.1.1` AND 255.255.255.0 = `192.168.1.0`, which is different from `192.168.10.0`. **No.** The diagnostic station cannot reach it directly: it is as if someone had told it that its neighborhood post office is in another city.

**Diagnosis:** the gateway is wrong. Most likely, the vendor left in a value from another installation, where the network was `192.168.1.0/24`. **Fix:** gateway `192.168.10.1`. (Windows warns you when the gateway is not on the same network as the address, but it still lets you save. Other systems behave differently: don't count on a warning.)

That is why the symptom “it prints but can't get on the Internet” is so valuable. It tells you that the **local** part works (the cable, the card, the address, and the mask are fine for reaching neighbors) and that the problem is on the way **out**. The first suspect is the gateway.

<a id="ct-l13-01"></a>
**Your turn · CT-L13-01** · the third PC

A third device in the office, the PC at the back, has these settings: address `192.168.10.24`, mask 255.255.255.0, **no gateway**. What works and what doesn't? Think about three destinations: the printer (`192.168.10.31`), the shop server (`192.168.10.10`), and the supplier's website (`203.0.113.80`).

<details>
<summary>Solution</summary>

- **Printer:** same network → direct delivery. **It works.**
- **Shop server:** same network → direct delivery. **It works.**
- **Supplier's website:** different network → it would need the gateway, which is missing. **It does not work.**

The symptom is identical to the diagnostic station's: everything local works, nothing remote does. The fix: gateway `192.168.10.1`. If you sorted the destinations into local and remote before deciding, you followed the right reasoning.

</details>

---

<a id="l13_7"></a>
## 13.7 Your three numbers

<a id="a-l13-01"></a>
**Activity · A-L13-01** · your computer's address, mask, and gateway

Find these three values on your computer and write them down. The commands only **look**: they change nothing.

| System | Command | Where to look |
| --- | --- | --- |
| Windows | `ipconfig` | under the adapter in use: **IPv4 Address**, **Subnet Mask**, **Default Gateway** |
| macOS | `ipconfig getifaddr en0` for the address, `ipconfig getoption en0 subnet_mask` for the mask, `netstat -rn -f inet` (the `default` line) for the gateway | replace `en0` with your own interface if it is different. If the address was set by hand, the command for the mask may return nothing: use `ifconfig en0`, which shows the mask in hexadecimal after `netmask` (`0xffffff00` is 255.255.255.0) |
| Linux | `ip -4 addr` for the address and prefix; `ip route` (the `default via` line) for the gateway | the prefix is written with a slash, for example `/24` |

Then:

1. write the prefix that corresponds to the mask (or the mask that corresponds to the prefix);
2. calculate the **network** address with the AND;
3. check that the gateway is **on the same network**.

<details>
<summary>What to expect</summary>

At home you will almost always find the mask 255.255.255.0 (`/24`), an address like `192.168.1.x` or `192.168.0.x`, and a gateway that starts the same way and usually ends in `.1` or `.254`: it is your home router. To get the network, zero out the last octet.

If the address starts with `169.254`, the computer has not received a configuration from the network: that is the mystery case in L14. If you find a different mask, such as 255.255.254.0, keep it for L15.

</details>

---

<a id="l13_8"></a>
## 13.8 Explain it in your own words

<a id="e-l13-01"></a>
**Explain it in your own words · E-L13-01** · *open answer*

Explain to Marta, in 5–7 lines, why the diagnostic station could print but could not get on the Internet. Use the words network, gateway, and “directly”.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the computer delivers **directly** whatever is on its own **network**, and hands everything else to the **gateway**;
- says that the printer is on the same network, so no gateway is needed;
- explains that the configured gateway belonged to another network, so the station could not reach it, and that it must be changed to `192.168.10.1`.

**Example:** “Every computer divides destinations into near and far. It reaches the near ones, those on the same office network, directly: that's why the printer worked. For the far ones, like the update servers, it has to go through the gateway, which here is the provider's box. The vendor had entered a gateway address from another network, which the diagnostic station can't reach. I've put in the right gateway, 192.168.10.1, and now it can get on the Internet too.”

</details>

---

<a id="l13_r2"></a>
## Summary

- An **IPv4** address is a **32-bit** number, written as **4 octets** in decimal, from 0 to 255, separated by dots.
- The address has a **network** portion and a **host** portion. The **mask** (a run of 1s followed by a run of 0s) tells you where the network portion ends.
- The **prefix** counts the 1s in the mask: 255.0.0.0 = `/8`, 255.255.0.0 = `/16`, 255.255.255.0 = `/24`.
- **Address AND mask = network address.** Mask octet 255 → copy; 0 → zero out.
- **The host's decision:** destination AND **my** mask = my network? Yes → **direct** delivery; no → **default gateway**.
- The gateway must be **on the host's network**. Missing or wrong gateway → everything local works, nothing remote does.
- At the garage: network `192.168.10.0/24`, gateway `192.168.10.1` (the provider's box), shop server `192.168.10.10`.

---

<a id="l13_v"></a>
## 13.9 Lesson quiz

Ten questions; the last three review L12, L04, and L07. Write down how sure you are of each answer, then check in section 13.10.

<a id="v-l13-01"></a>
### V-L13-01 · single choice

Which of these is a valid mask?

- **A.** 255.0.255.0
- **B.** 255.255.256.0
- **C.** 255.255.255.0
- **D.** 0.255.255.255

<a id="v-l13-02"></a>
### V-L13-02 · calculation

Write the address `10.4.5.6` with mask 255.255.0.0 in prefix notation, and calculate its network address.

<a id="v-l13-03"></a>
### V-L13-03 · scenario

A host has the address `10.1.2.3/8`. It needs to reach `10.200.0.1`. Local or remote? Give your reasons using the AND.

<a id="v-l13-04"></a>
### V-L13-04 · find the mistake

A PC is configured with address `192.168.10.50`, mask 255.255.255.0, and gateway `192.168.20.1`. The PC can reach the printer but not the Internet. Where is the mistake, and how do you fix it?

<a id="v-l13-05"></a>
### V-L13-05 · true or false, with reasons

“To send a document to a printer on the same network, the PC delivers it to the gateway, which passes it on to the printer.”

<a id="v-l13-06"></a>
### V-L13-06 · single choice

A host has to send a packet to a remote destination. Which destination MAC address does it put in the frame that leaves its network card?

- **A.** The MAC address of the final recipient.
- **B.** The MAC address of the gateway.
- **C.** The broadcast address `ff:ff:ff:ff:ff:ff`.
- **D.** Its own MAC address.

<a id="v-l13-07"></a>
### V-L13-07 · open answer

To decide whether a destination is local, a computer applies its **own** mask to the recipient's address too. Why doesn't it use the recipient's mask?

<a id="v-l13-08"></a>
### V-L13-08 · review L12 · scenario

PC A (`192.168.10.5/24`) and PC B (`192.168.20.5/24`) are connected to the same switch, with no router. Does a ping between the two work? What part does the switch play in this result?

<a id="v-l13-09"></a>
### V-L13-09 · review L04 · calculation

Write the four octets of the address `172.16.5.9` in binary, using 8 bits for each.

<a id="v-l13-10"></a>
### V-L13-10 · review L07 · single choice

In which PDU, and at which layer, is the destination IP address found?

- **A.** In the frame, Layer 2
- **B.** In the packet, Layer 3
- **C.** In the segment, Layer 4
- **D.** In the bits, Layer 1

---

<a id="l13_s"></a>
## 13.10 Explained solutions

<a id="s-v-l13-01"></a>
### Solution V-L13-01

**Correct answer: C.**

- **A.** The 1s are not consecutive: there is an octet of 0s in between.
- **B.** 256 does not fit in 8 bits.
- **C.** Correct: 24 bits set to 1 followed by 8 bits set to 0.
- **D.** The 1s must be on the **left**, not on the right.

<a id="s-v-l13-02"></a>
### Solution V-L13-02

**`10.4.5.6/16`**; network **`10.4.0.0`**: with 255.255.0.0, you copy the first two octets and zero out the others.

<a id="s-v-l13-03"></a>
### Solution V-L13-03

**Local.** With `/8`, only the first octet counts: `10.1.2.3` AND 255.0.0.0 = `10.0.0.0`; `10.200.0.1` AND 255.0.0.0 = `10.0.0.0`. Same network. It does not matter that the other octets differ: they are the host portion.

<a id="s-v-l13-04"></a>
### Solution V-L13-04

The **gateway**: `192.168.20.1` is on network `192.168.20.0`, while the PC is on `192.168.10.0`. The PC cannot reach it directly, so it cannot get out of its network. The printer works because it is local. Fix: use the network's real gateway, which at the garage is **`192.168.10.1`**.

<a id="s-v-l13-05"></a>
### Solution V-L13-05

**False.** The printer is on the same network: the PC reaches it **directly**, by putting the printer's MAC address in the frame. The gateway is needed only for destinations on **other** networks.

<a id="s-v-l13-06"></a>
### Solution V-L13-06

**Correct answer: B.**

- **A.** The final recipient is on another network: its MAC address is not needed, and the host has no way of knowing it.
- **B.** Correct: the frame goes to the gateway, while the destination IP address in the packet is still that of the final recipient.
- **C.** A broadcast reaches **all** the devices on the local network: it is used, for example, to ask for a MAC address with ARP. A packet for a single remote host travels instead in a frame addressed to the gateway.
- **D.** Its own MAC address is the **source**.

<a id="s-v-l13-07"></a>
### Solution V-L13-07

Because it **does not know it**: the packet contains only the recipient's IP address, not its mask. The host knows only what its **own** network looks like, and asks itself whether the recipient is on it. That is why all the hosts on a network must have the **same** mask: if one has the wrong mask, it gets the wrong idea of who its neighbors are (this is the case of the tablet in L15).

<a id="s-v-l13-08"></a>
### Solution V-L13-08

**No.** PC A calculates B's network with its own mask: `192.168.20.0`, which is different from its own. To PC A, B is **remote**, so it would need a gateway, and there isn't one. The switch is not to blame: it would gladly deliver the frames, but the PCs never even send them to it, because it is the host that decides “local or remote”. This is what you saw in L02, CT-L02-01. Reread [12.6 in L12](L12_switch.md#l12_6).

<a id="s-v-l13-09"></a>
### Solution V-L13-09

`10101100` . `00010000` . `00000101` . `00001001`

172 = 128 + 32 + 8 + 4; 16 = 16; 5 = 4 + 1; 9 = 8 + 1. Reread [4.4 in L04](L04_bit_byte_binario.md#l04_4).

<a id="s-v-l13-10"></a>
### Solution V-L13-10

**Correct answer: B.**

- **A.** The frame contains the MAC addresses.
- **B.** Correct.
- **C.** The segment contains the port numbers (L22).
- **D.** At Layer 1 there are only signals.

Reread [7.6 in L07](L07_protocolli_e_livelli.md#l07_6).

---

<a id="l13_k"></a>
## 13.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L13-01 | How many bits does an IPv4 address have, and how is it written? | 32 bits; 4 octets in decimal, from 0 to 255, separated by dots |
| K-L13-02 | What does the mask do? | It separates the network portion (bits set to 1) from the host portion (bits set to 0) |
| K-L13-03 | Prefixes of 255.0.0.0, 255.255.0.0, 255.255.255.0? | `/8`, `/16`, `/24` |
| K-L13-04 | How do you find the network address? | Address AND mask |
| K-L13-05 | How does a host decide whether a destination is local? | Destination AND its own mask = its own network? |
| K-L13-06 | Where does a packet for a remote destination go? | To the default gateway (frame to the gateway's MAC address, packet still addressed to the final recipient's IP address) |
| K-L13-07 | Where must the gateway be? | On the same network as the host |
| K-L13-08 | Typical symptom of a wrong gateway? | Everything local works, nothing remote does |

---

<a id="l13_f"></a>
## Lesson sources

- J. Postel (ed.), *Internet Protocol*, RFC 791, 1981: format of the IPv4 address.
- R. Braden (ed.), *Requirements for Internet Hosts — Communication Layers*, RFC 1122, 1989, § 3.3.1: the host's local/remote decision and the gateway.
- J. Mogul, J. Postel, *Internet Standard Subnetting Procedure*, RFC 950, 1985: subnet mask.
- V. Fuller, T. Li, *CIDR*, RFC 4632, 2006: prefix notation.
- Cisco, official exam topics for 200-301 v2.0: objective 1.3.

The `203.0.113.x` addresses are reserved for documentation (RFC 5737) and stand for “any server on the Internet”. Check the macOS commands against the version you are using.

---

[← Lesson 12 · How a switch learns and forwards](L12_switch.md) · [Contents](../README.md#contents) · [Lesson 14 · Public, private, and special addresses →](L14_indirizzi_speciali.md)
