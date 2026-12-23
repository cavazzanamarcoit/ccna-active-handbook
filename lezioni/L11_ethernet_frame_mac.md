<a id="l11"></a>
# Lesson 11 · Ethernet: the frame and the MAC address

*Part II · How messages travel*

| | |
| --- | --- |
| **Time** | About an hour and a half. The natural place for a break is after section 11.4. |
| **You need** | A notebook and the table of hexadecimal digits from L05. For the activity in 11.7, Packet Tracer. |
| **Before this lesson** | [L05 Hexadecimal](L05_esadecimale.md) (reading a MAC address, hexadecimal ↔ binary) and [L07 Shared rules: protocols and layers](L07_protocolli_e_livelli.md) (encapsulation, the frame). |
| **CCNA v2.0 exam** | Groundwork for 1.1 and for reading captures and outputs (2.4): the fields of the frame, the types of MAC address. You will use it in L12, L20, L27, and L28. |

**By the end of this lesson, you will be able to:**

1. list the fields of an **Ethernet frame** and say what each one is for;
2. explain the **Type** field and recognize the values for IPv4, IPv6, and ARP;
3. explain what the **FCS** check field does and what happens to a damaged frame;
4. tell **unicast**, **broadcast**, and **multicast** MAC addresses apart, including by reading one bit of the first byte;
5. recognize a **locally administered** MAC address, such as the randomized MAC addresses that phones use.

---

<a id="l11_1"></a>
## 11.1 Today's problem: who is “ff:ff:ff:ff:ff:ff”?

The installer Marta called for a quote (L08) is back at the garage. From now on we will call this person “the technician”. The technician is the curious type: before leaving, they ran a program on their laptop for a few minutes that **captures** the frames traveling on the garage's network. Then they showed Marta the list.

Among dozens of lines with addresses she can now read, such as `a4:5e:60:0b:3c:9f`, there is one that keeps coming back, with a strange recipient:

`Destination: ff:ff:ff:ff:ff:ff`

> “All f's. Who is this? Some mystery device?”

It is not a device. It is a special address, and understanding it is the first step toward understanding how a switch works.

<a id="l11_p"></a>
### Take a guess

<a id="p-l11-01"></a>
**Take a guess · P-L11-01** · *prediction*

A frame has the destination `ff:ff:ff:ff:ff:ff`. Who receives it?

- **A.** Nobody: the address is not valid and the frame is discarded.
- **B.** The router, which is the “main” device of the network.
- **C.** Only the switch.
- **D.** All the devices on the local network.

<a id="p-l11-02"></a>
**Take a guess · P-L11-02** · *prediction*

A frame arrives with some bits changed by interference. What does the network card that receives it do?

- **A.** It corrects the frame by itself.
- **B.** It notices and discards the frame.
- **C.** It does not notice and passes the frame up to the next layer as it is.
- **D.** It immediately asks the sender to send the frame again.

The answers are coming in sections 11.4 and 11.5.

<a id="l11_r"></a>
### What you need to know already

<a id="r-l11-01"></a>
**Quick check · R-L11-01**

How many bits does a MAC address have, and how many hexadecimal digits?

<details>
<summary>Feedback</summary>

**48 bits**, which is 6 bytes, or **12 hexadecimal digits**. Reread [5.7 in L05](L05_esadecimale.md#l05_7).

</details>

<a id="r-l11-02"></a>
**Quick check · R-L11-02**

Convert the hexadecimal number `A4` to 8-bit binary.

<details>
<summary>Feedback</summary>

**`10100100`**: A = `1010`, 4 = `0100`. Today you will be reading the last two bits of this very byte. Reread [5.5 in L05](L05_esadecimale.md#l05_5).

</details>

<a id="r-l11-03"></a>
**Quick check · R-L11-03**

Which layer adds not only a header but also a trailer at the end of the PDU?

<details>
<summary>Feedback</summary>

The **data link** layer (Layer 2): the frame has a trailer used for checking. Today you will find out how it works. Reread [7.6 in L07](L07_protocolli_e_livelli.md#l07_6).

</details>

---

<a id="l11_2"></a>
## 11.2 Anatomy of a frame

**Ethernet** is the family of standards (IEEE 802.3) that governs wired local networks. It covers Layers 1 and 2. You have already seen the cables and fibers of the physical layer; today we look at Layer 2, that is, the **frame**.

Here is how an Ethernet frame is built, in the order it travels on the cable:

<a id="t-l11-01"></a>
**Table 11.1 · T-L11-01** · the fields of the Ethernet frame

| Field | Length | What it is for |
| --- | --- | --- |
| **Preamble** | 7 bytes | A fixed sequence of alternating 1s and 0s: it “wakes up” the receiver and synchronizes it |
| **SFD** (*Start Frame Delimiter*) | 1 byte | Marks the real start of the frame |
| **Destination MAC address** | 6 bytes | Who the frame is for |
| **Source MAC address** | 6 bytes | Who sent it |
| **Type** (*EtherType*) | 2 bytes | What is inside: an IPv4 packet, IPv6, ARP… |
| **Data** (*payload*) | 46 to 1,500 bytes | The contents: usually the IP packet |
| **FCS** (*Frame Check Sequence*) | 4 bytes | The check that reveals whether the frame has been damaged |

Three points matter here.

- The **destination comes before** the source. This is no accident: the receiver needs to know as soon as possible whether the frame is for it. A fast switch can start deciding where to send the frame as soon as it has read the first 6 bytes.
- The preamble and the SFD help the physical layer lock on to the signal. When people talk about the “size of the frame”, they usually do **not** count them.
- The **data** can be at most **1,500 bytes**: this limit is called the Ethernet **MTU** (*Maximum Transmission Unit*). A larger packet has to be divided first.

**How big is a frame?** Counting from the destination MAC address to the FCS: 6 + 6 + 2 + 4 = **18 bytes** of header and trailer, plus the data. The smallest frame, with 46 bytes of data, is **64 bytes** long; the largest, with 1,500 bytes of data, is **1,518 bytes** long. If there are fewer than 46 bytes of data, the network card (NIC, *network interface card*) adds filler (*padding*) to reach 46.

<a id="f-l11-01"></a>
**Figure 11.1**

![Ethernet frame: 7-byte preamble, 1-byte SFD, destination and source MAC addresses of 6 bytes each, 2-byte Type field, 46 to 1,500 bytes of data, and 4-byte FCS. From the destination to the FCS, the frame measures 64 to 1,518 bytes.](../figure/L11/F-L11-01.svg)

The fields of the Ethernet frame, with approximate widths: the destination comes before the source, the data takes up almost all the space, and the FCS closes the frame.

<a id="q-l11-01"></a>
**Stop and try · Q-L11-01** · *calculation*

A frame carries **1,000 bytes** of data. How long is it, counting from the destination MAC address to the FCS? And how long is a frame with **20 bytes** of data?

<details>
<summary>Feedback</summary>

- **1,018 bytes**: 1,000 of data plus 18 of header and trailer (6 + 6 + 2 + 4).
- **64 bytes**: 20 bytes of data is less than the minimum of 46, so the network card adds 26 bytes of padding. 46 + 18 = 64.

If you answered 38 for the second one (20 + 18), you forgot the minimum: no valid Ethernet frame is shorter than 64 bytes.

</details>

---

<a id="l11_3"></a>
## 11.3 The Type field: what is inside

When a network card receives a frame and opens it, it needs to know which “department” of the layer above should get the contents. The **Type** field tells it: 2 bytes, usually written in hexadecimal.

| Value | Contents |
| --- | --- |
| `0x0800` | an **IPv4** packet |
| `0x86DD` | an **IPv6** packet |
| `0x0806` | an **ARP** message (L20) |
| `0x8100` | a frame with a **VLAN** tag (802.1Q, L28) |

As you saw in L05, the `0x` in front simply means “this is hexadecimal”.

> **Under the hood · Type or length?** The original Ethernet (now called Ethernet II) already used these 2 bytes for the type. The IEEE 802.3 standard, which came later, used them for the **length** of the data. Today both meanings are allowed, and IP packets normally travel in frames that use the Type. How does the network card know which of the two meanings applies? Simple: a length cannot be more than 1,500, while all Type values are 1,536 (`0x0600`) or higher. A small number is a length; a large number is a type.

<a id="q-l11-02"></a>
**Stop and try · Q-L11-02** · *single choice*

In a capture you see a frame with Type `0x86DD`. What does it contain?

- **A.** An IPv4 packet.
- **B.** An ARP message.
- **C.** A frame with a VLAN tag.
- **D.** An IPv6 packet.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** IPv4 is `0x0800`.
- **B.** ARP is `0x0806`.
- **C.** The VLAN tag is `0x8100`.
- **D.** Correct: `0x86DD` is IPv6.

To remember them: IPv4 and ARP are “neighbors” (`08 00`, `08 06`); IPv6 is the odd one out, `86 DD`.

</details>

---

<a id="l11_4"></a>
## 11.4 Unicast, broadcast, multicast

The destination MAC address can point to **one** network card, to **all** network cards, or to **a group** of them.

- **Unicast**: a single recipient. This is the normal case: the frame from Marta's PC to the printer.
- **Broadcast**: **all** the devices on the local network. There is only one such address, with all 48 bits set to 1: **`ff:ff:ff:ff:ff:ff`**.
- **Multicast**: a **group** of devices that have “signed up” for a certain stream, for example a video sent to several screens, or the messages that routers exchange with each other.

Here is the answer to **P-L11-01**: it is **D**. `ff:ff:ff:ff:ff:ff` is the **broadcast** address: the frame goes to **all** the devices on the local network, and each of them opens it. It is not an invalid address (**A**): it is one of the most widely used. It is not reserved for the router (**B**) or the switch (**C**). In fact, the switch is the device that **distributes** it to everyone, as you will see in L12.

What is the use of a message to everyone? It lets you **ask** for something when you do not know who to ask. This is what ARP does, the mechanism that made the first ping get “lost” in L02: “Who has this IP address? Tell me your MAC address.” The lines with `ff:ff:ff:ff:ff:ff` in the technician's capture were almost certainly questions of this kind (you will see this in L20), or requests for an IP address, sent to a server that the PC does not know yet (L43).

<a id="f-l11-02"></a>
**Figure 11.2**

![Three scenes on the same network: a unicast frame reaches only the printer, a broadcast frame reaches all the devices, and a multicast frame is accepted only by the two devices that have joined a group.](../figure/L11/F-L11-02.svg)

A unicast frame is for one device, a broadcast is for everyone, and a multicast is for the members of the group. Watch out: a switch without special features sends the multicast out of every port except the one it came in on. It is the devices outside the group that ignore it (L12).

### How to recognize a multicast address: one bit of the first byte

Every MAC address has a specific bit that says whether the address is for an individual or for a group. It is the **least significant bit of the first byte**: the last one on the right in the first pair of digits, with place value 1.

- If it is **0**: an **individual** address (unicast).
- If it is **1**: a **group** address (multicast; broadcast is the case where the group is “everyone”).

This bit is called **I/G** (*Individual/Group*). To read it, you only need the second hexadecimal digit of the first byte: if that digit is **odd**, the I/G bit is 1.

| First byte | In binary | Last bit | Type |
| --- | --- | --- | --- |
| `a4` | `10100100` | 0 | unicast |
| `01` | `00000001` | 1 | multicast (for example `01:00:5e:…`, IPv4 multicast) |
| `33` | `00110011` | 1 | multicast (for example `33:33:…`, IPv6 multicast) |
| `ff` | `11111111` | 1 | broadcast (when the whole address is 1s) |

<a id="q-l11-03"></a>
**Stop and try · Q-L11-03** · *single choice*

Which of these is a **multicast** address?

- **A.** `01:00:5e:00:00:fb`
- **B.** `00:1a:2b:3c:4d:5e`
- **C.** `a4:5e:60:0b:3c:9f`
- **D.** `ff:ff:ff:ff:ff:ff`

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the first byte is `01`, the second digit is odd, and the I/G bit is 1. It also belongs to the `01:00:5e` family, IPv4 multicast.
- **B.** First byte `00`: the second digit is even, the I/G bit is 0, so it is unicast.
- **C.** First byte `a4`: the second digit is 4, which is even, so it is unicast.
- **D.** This one also has the I/G bit set to 1, but it is the special case of **broadcast**: everyone, not just one group. When a question treats multicast and broadcast as separate types, this address counts as broadcast.

</details>

> **Break.** If you need one, stop here. When you come back, try to write the fields of the frame from memory, in order, with their lengths.

---

<a id="l11_5"></a>
## 11.5 The FCS: the damaged frame

The last field, the **FCS**, contains 4 bytes that the sender calculates over **everything** from the destination MAC address to the end of the data (the preamble and SFD are left out), using a formula called **CRC** (*Cyclic Redundancy Check*). It is a kind of “fingerprint” of the contents.

The receiver repeats the same calculation on the frame that arrived and compares the result with the FCS:

- if they match, the frame is intact;
- if they do not match, some bits have changed along the way, and the frame is **discarded**, silently.

Here is the answer to **P-L11-02**: it is **B**. Thanks to the FCS, the network card notices and discards the frame. It does not correct it (**A**): the CRC detects errors, but it does not say which bit was wrong. It does not let the frame through (**C**): the FCS exists precisely to prevent that. And Ethernet does not ask for the frame to be sent again (**D**): it has no mechanism for that. If the missing piece matters, a higher layer will notice: at the transport layer, TCP makes sure the data is sent again (L22).

Switches and routers **count** the frames they discard because of FCS errors. On a Cisco device you will see them in the “CRC” counter of each interface (L26). If the number keeps growing, there is almost always a physical problem, such as a damaged cable or a dirty connector. If the link with the crushed cable in L09 had stayed at 1 Gbit/s, it would have produced plenty of CRC errors.

<a id="q-l11-04"></a>
**Stop and try · Q-L11-04** · *scenario*

On a switch interface, the CRC error counter keeps going up. At which OSI layer do you look for the cause first, and what could the cause be?

<details>
<summary>Feedback</summary>

At **Layer 1**, the physical layer. CRC errors tell you that frames are arriving **damaged**: their bits changed during the trip. Typical causes are a cable that is damaged or of the wrong category, a connector that is badly fitted or dirty, or strong interference (L09, L10). Layer 2 does the checking, but the fault is almost always at Layer 1.

</details>

---

<a id="l11_6"></a>
## 11.6 Universal and local: the second bit

There is a second special bit in the first byte of a MAC address: the one **just to the left** of the I/G bit, with place value 2. It is called **U/L** (*Universal/Local*).

- If it is **0**: the address is **universal**, assigned by the manufacturer under IEEE rules (the first half is the OUI, L05).
- If it is **1**: the address is **locally administered**, which means it was chosen by someone or something other than the manufacturer: an administrator, a program, an operating system.

Remember the **randomized MAC address** that phones use on Wi-Fi to protect your privacy (L05)? It is a locally administered address: its U/L bit is 1. To recognize one at a glance, look at the second digit of the first byte: if it is **2, 6, A**, or **E**, the address is local and unicast.

| First byte | Last two bits (U/L, I/G) | Meaning |
| --- | --- | --- |
| `a4` = `10100100` | 0, 0 | universal, unicast |
| `a6` = `10100110` | 1, 0 | **local**, unicast (typical of a randomized MAC address) |
| `01` = `00000001` | 0, 1 | universal, multicast |

<a id="f-l11-03"></a>
**Figure 11.3**

![The first byte of the MAC address, a6, written in binary as 10100110. The bit with place value 2 is 1 and indicates a locally administered address; the bit with place value 1 is 0 and indicates an individual address.](../figure/L11/F-L11-03.svg)

In the first byte of a MAC address, the bit with place value 1 says whether the address is individual or group (I/G), and the bit with place value 2 says whether it is universal or local (U/L).

<a id="es-l11-01"></a>
**Worked example · ES-L11-01** · reading three MAC addresses from the capture

Three source MAC addresses appear in the technician's capture. What can we say about each one?

1. **`a4:5e:60:0b:3c:9f`** (the printer). First byte `a4` = `10100100`. Last bit 0: **unicast**. Second-to-last bit 0: **universal**, assigned by the manufacturer.
2. **`3e:91:c2:57:08:1d`** (Marta's phone). First byte `3e` = `00111110`. Last bit 0: **unicast**. Second-to-last bit 1: **local**. In all likelihood, this is the randomized MAC address the phone uses on the garage's Wi-Fi.
3. **`00:1a:2b:3c:4d:5e`** (a PC). First byte `00`: unicast and universal.

What if we found a **source** MAC address with the I/G bit set to 1 in a capture? That would be an error: a frame always leaves from **one** network card, so the source is always unicast. Only the **destination** can be a group.

**The reasoning in brief:** look at the second digit of the first byte. Odd → group. Otherwise, 2, 6, A, E → local; 0, 4, 8, C → universal.

<a id="cg-l11-01"></a>
**Guided case · CG-L11-01** · what type of address?

Complete the table.

| MAC address | First byte in binary | I/G | U/L | Type |
| --- | --- | --- | --- | --- |
| `02:00:4c:4f:4f:50` | `00000010` | 0 | **____** | **____** |
| `33:33:00:00:00:01` | **________** | **____** | 1 | **____** |
| `c8:d3:ff:12:34:56` | **________** | **____** | **____** | **____** |

<details>
<summary>Feedback</summary>

| MAC address | First byte in binary | I/G | U/L | Type |
| --- | --- | --- | --- | --- |
| `02:00:4c:4f:4f:50` | `00000010` | 0 | **1** | **unicast, local** |
| `33:33:00:00:00:01` | **`00110011`** | **1** | 1 | **multicast** (the `33:33` family, IPv6) |
| `c8:d3:ff:12:34:56` | **`11001000`** | **0** | **0** | **unicast, universal** |

Look at the second one: its U/L bit is also 1, but for multicast addresses that bit rarely matters. What counts is that it is a group address.

</details>

<a id="ct-l11-01"></a>
**Your turn · CT-L11-01** · your own MAC address

Go back to the MAC address of your network card, which you found in L05 (A-L05-01). Add your phone's Wi-Fi MAC address, if you can read it in the details of the Wi-Fi network the phone is connected to (“Wi-Fi Address” or something similar). For each one, write the first byte in binary and decide: unicast or multicast? Universal or local?

<details>
<summary>Solution</summary>

The MAC addresses of PC network cards are almost always **universal unicast**: second digit 0, 4, 8, or C. The phone's Wi-Fi MAC address, if the private or randomized address feature is on, is **local unicast**: second digit 2, 6, A, or E. If you find a “universal” MAC address on the phone too, check where you read it. The general “About” page may show a different address from the one in use, for example the factory MAC address. The one that counts is in the details of the Wi-Fi network you are connected to: if it is universal there too, the feature is off for that network.

In any case, you will **not** find a multicast address: network cards always have individual addresses.

</details>

---

<a id="l11_7"></a>
## 11.7 A frame in Packet Tracer

<a id="a-l11-01"></a>
**Activity · A-L11-01** · opening a frame

1. Open `L02_primo_lab.pkt` and switch to **Simulation**. This time, in *Edit Filters*, leave **ARP** and **ICMP** visible.
2. From PC0, run `ping 192.168.1.11`. If PC0's “address book” (its list of known MAC addresses) is empty, the first envelope to leave is an **ARP** one. An ICMP envelope may also appear on PC0 right away: ignore it for now and wait for the ARP reply.
3. Click the ARP envelope and open the tab with the details of the outgoing frame (*Outbound PDU Details*). Write down the **destination MAC address** and the **Type**.
4. Step forward until the ARP reply gets back to PC0 and the ICMP envelope leaves for the switch. Look at the same tab and write down the destination MAC address and the Type again.

<details>
<summary>What to expect</summary>

- In the **ARP** envelope, the destination MAC address is the broadcast address, all `F`s (it may be in Cisco format, `FFFF.FFFF.FFFF`), and the type is `0x0806`. This is the question “to everyone” from 11.4.
- In the **ICMP** envelope, the destination MAC address is PC1's (unicast) and the type is `0x0800`, IPv4.

If the ARP envelope does not appear, PC0's address book already contains PC1's MAC address: empty it by typing `arp -d` in PC0's Command Prompt, then try again. In your version of Packet Tracer, the names of the tabs may be slightly different.

</details>

---

<a id="l11_8"></a>
## 11.8 Explain it in your own words

<a id="e-l11-01"></a>
**Explain it in your own words · E-L11-01** · *open answer*

Explain to Marta, in 4–6 lines, what `ff:ff:ff:ff:ff:ff` is and why it appears so often in the capture. Use the words broadcast, frame, and “everyone”.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that it is the **broadcast** address, with all bits set to 1;
- explains that a **frame** with that destination reaches **all** the devices on the local network;
- explains what it is for: asking a question when you do not know who to ask (for example “who has this IP address?”).

**Example:** “It isn't a device: it's the broadcast address, the one that means ‘everyone’. A frame sent to ff:ff:ff:ff:ff:ff, with all the bits set to one, reaches every device on the local network. It's used when a PC has to ask something but doesn't know who to ask, for example ‘Who has this IP address? Tell me your MAC address’. It's normal to see a lot of them: every device asks a question like this now and then.”

</details>

---

<a id="l11_r2"></a>
## Summary

- Ethernet frame: **preamble** (7) and **SFD** (1), then **destination** (6), **source** (6), **Type** (2), **data** (46–1,500), **FCS** (4).
- Size of the frame, from the destination to the FCS: **64 to 1,518 bytes**. The Ethernet **MTU** is **1,500** bytes of data.
- **Type**: `0x0800` IPv4, `0x86DD` IPv6, `0x0806` ARP, `0x8100` VLAN tag.
- **FCS**: a CRC check. A damaged frame is **discarded**; Ethernet does not resend it. A growing number of CRC errors → almost always a **physical** problem.
- **Unicast** (one), **broadcast** `ff:ff:ff:ff:ff:ff` (everyone), **multicast** (a group).
- First byte of the MAC address: the bit with place value 1 = **I/G** (1 = group: second digit odd); the bit with place value 2 = **U/L** (1 = local: second digit 2, 6, A, E for unicast addresses).
- The **source** MAC address is always unicast.

---

<a id="l11_v"></a>
## 11.9 Lesson quiz

Ten questions; the last three review L05, L07, and L09. Note how sure you are of each answer, then check section 11.10.

<a id="v-l11-01"></a>
### V-L11-01 · put in order

Put the fields of the Ethernet frame in order, from the first one to travel on the cable to the last.

- **A.** Source MAC address
- **B.** FCS
- **C.** Preamble and SFD
- **D.** Type
- **E.** Destination MAC address
- **F.** Data

<a id="v-l11-02"></a>
### V-L11-02 · calculation

A frame carries **1,500 bytes** of data. How long is it, from the destination to the FCS? And how long is it if you also count the preamble and SFD?

<a id="v-l11-03"></a>
### V-L11-03 · single choice

What happens to a frame whose FCS does not match the receiver's calculation?

- **A.** It is corrected.
- **B.** It is discarded.
- **C.** It is forwarded with a warning.
- **D.** It is automatically sent again by Ethernet.

<a id="v-l11-04"></a>
### V-L11-04 · multiple choice (more than one correct answer)

Which of these addresses are both **locally administered** and **unicast**? Select all the correct answers.

- **A.** `02:11:22:33:44:55`
- **B.** `0a:bb:cc:dd:ee:ff`
- **C.** `08:00:27:12:34:56`
- **D.** `fe:01:02:03:04:05`
- **E.** `01:00:5e:7f:00:01`

<a id="v-l11-05"></a>
### V-L11-05 · true or false, with reasons

“The source MAC address of a frame can be `ff:ff:ff:ff:ff:ff`, when a PC wants to introduce itself to everyone.”

<a id="v-l11-06"></a>
### V-L11-06 · find the mistake

A student writes: “The Type field `0x0806` indicates that the frame is carrying an IPv4 packet”. Correct the statement.

<a id="v-l11-07"></a>
### V-L11-07 · open answer

Why do you think the destination MAC address comes **before** the source MAC address in the Ethernet frame?

<a id="v-l11-08"></a>
### V-L11-08 · review L09 · single choice

CRC errors are increasing on a port connected with a cable that runs next to a large electric motor. Which solution addresses the most likely cause?

- **A.** Use a shielded cable or reroute the cable.
- **B.** Change the PC's IP address.
- **C.** Switch from T568B to T568A.
- **D.** Increase the MTU.

<a id="v-l11-09"></a>
### V-L11-09 · review L07 · single choice

In which PDU do you find MAC addresses?

- **A.** Segment
- **B.** Packet
- **C.** Frame
- **D.** Data

<a id="v-l11-10"></a>
### V-L11-10 · review L05 · calculation

Convert the first byte of the MAC address `5c:26:0a:11:22:33` to 8-bit binary, then say whether the address is unicast or multicast.

---

<a id="l11_s"></a>
## 11.10 Explained solutions

<a id="s-v-l11-01"></a>
### Solution V-L11-01

**Correct order: C, E, A, D, F, B**: preamble and SFD, destination, source, Type, data, FCS.

<a id="s-v-l11-02"></a>
### Solution V-L11-02

- **1,518 bytes** from the destination to the FCS: 1,500 + 18.
- **1,526 bytes** with the preamble and SFD: 1,518 + 8. This is the largest standard frame without a VLAN tag.

<a id="s-v-l11-03"></a>
### Solution V-L11-03

**Correct answer: B.**

- **A.** The CRC detects errors; it does not correct them.
- **B.** Correct.
- **C.** Ethernet has no “warnings”: a device that checks the FCS and finds an error discards the frame. (Some very fast switches start transmitting before they have read the FCS. In that case the damaged frame can get through, and the next device that receives it discards it.)
- **D.** Ethernet does not resend frames discarded because of a bad FCS: if needed, TCP takes care of that, higher up.

<a id="s-v-l11-04"></a>
### Solution V-L11-04

**Correct answers: A, B, D.**

- **A.** Correct: second digit **2** → U/L bit 1, I/G bit 0.
- **B.** Correct: second digit **A** → `00001010`, U/L 1, I/G 0.
- **C.** Second digit **8** → `00001000`, U/L 0: universal. (`08:00:27` is an OUI registered with the IEEE.)
- **D.** Correct: second digit **E** → `11111110`, U/L 1, I/G 0.
- **E.** Second digit **1**, odd: multicast.

<a id="s-v-l11-05"></a>
### Solution V-L11-05

**False.** The source MAC address is **always unicast**: a frame leaves from a single network card. `ff:ff:ff:ff:ff:ff` is used only as a **destination**. A PC that wants to talk to everyone uses the broadcast address as the destination and **its own** MAC address as the source.

<a id="s-v-l11-06"></a>
### Solution V-L11-06

`0x0806` indicates **ARP**. IPv4 is `0x0800`. The two values are very similar, so they are easy to mix up.

<a id="s-v-l11-07"></a>
### Solution V-L11-07

Because the receiver needs to know **as soon as possible** whether the frame concerns it and, in the case of a switch, **where** to send it. With the destination at the front, a network card can immediately ignore a frame that is not for it, and a switch can start deciding after reading just 6 bytes. A good answer mentions how quickly the decision can be made.

<a id="s-v-l11-08"></a>
### Solution V-L11-08

**Correct answer: A.**

- **A.** Correct: electromagnetic interference from the motor changes the bits; shielding or a different route addresses the cause.
- **B.** IP is at Layer 3 and has nothing to do with damaged frames.
- **C.** The two wiring sequences are equivalent; swapping them gives no protection from interference.
- **D.** The MTU is about the size of the data, not about errors.

Reread [9.2 in L09](L09_rame.md#l09_2).

<a id="s-v-l11-09"></a>
### Solution V-L11-09

**Correct answer: C.**

- **A.** The segment contains the port numbers.
- **B.** The packet contains the IP addresses.
- **C.** Correct.
- **D.** The data is the application content.

Reread [7.6 in L07](L07_protocolli_e_livelli.md#l07_6).

<a id="s-v-l11-10"></a>
### Solution V-L11-10

`5c` = `0101` `1100` = **`01011100`**. Last bit 0: **unicast** (and second-to-last bit 0: universal). Reread [5.5 in L05](L05_esadecimale.md#l05_5).

---

<a id="l11_k"></a>
## 11.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L11-01 | The fields of the Ethernet frame, in order? | Preamble, SFD, destination, source, Type, data, FCS |
| K-L11-02 | Minimum and maximum frame size? | 64 and 1,518 bytes (from the destination to the FCS) |
| K-L11-03 | What is the Ethernet MTU? | 1,500 bytes: the maximum amount of data in a frame |
| K-L11-04 | Type values for IPv4, IPv6, ARP? | `0x0800`, `0x86DD`, `0x0806` |
| K-L11-05 | What happens to a frame with a bad FCS? | It is discarded; Ethernet does not resend it |
| K-L11-06 | The broadcast address? | `ff:ff:ff:ff:ff:ff` |
| K-L11-07 | How do you recognize a group MAC address? | The second digit of the first byte is odd (I/G bit = 1) |
| K-L11-08 | How do you recognize a local unicast MAC address? | The second digit of the first byte is 2, 6, A, or E (U/L bit = 1) |
| K-L11-09 | Can the source MAC address be a group address? | No, it is always unicast |

---

<a id="l11_f"></a>
## Lesson sources

- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*, clause 3: frame structure, minimum and maximum lengths, FCS.
- Cisco, *Inter-Switch Link and IEEE 802.1Q Frame Format*: the fields covered by the FCS. <https://www.cisco.com/c/en/us/support/docs/lan-switching/8021q/17056-741-4.html>.
- Cisco Press, *Ethernet Switching*, 7.1 *Ethernet Frames*: a frame with a bad FCS is discarded. <https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=4>.
- Cisco Press, *Ethernet Switching*, 7.2 *Ethernet MAC Address*: the source MAC address is always unicast. <https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=5>.
- IEEE Registration Authority, list of OUIs: `08:00:27`. <https://standards-oui.ieee.org/oui/oui.csv>.
- Cisco Packet Tracer, online help, *Simulation Mode: PDU Information*: the detail tabs. <https://tutorials.ptnetacad.net/help/default/mode_simulation_PDUinfo.htm>.
- IEEE Std 802-2024, *Overview and Architecture*, § 8: the I/G and U/L bits of MAC addresses (replaces the 2014 edition).
- IEEE Registration Authority, list of EtherTypes: `0x0800`, `0x0806`, `0x86DD`, `0x8100`.
- RFC 1112 (IPv4 multicast over Ethernet, `01:00:5e`) and RFC 2464 (IPv6 over Ethernet, `33:33`).
- RFC 4541, *Considerations for IGMP and MLD Snooping Switches*: what a switch does with multicast frames. <https://www.rfc-editor.org/rfc/rfc4541.html>.
- Cisco, official exam topics for 200-301 v2.0.

The MAC addresses in the examples are invented, except for the standard group prefixes (`01:00:5e`, `33:33`) and the prefix `08:00:27` mentioned in the solution to V-L11-04.

---

[← Lesson 10 · Fiber and transceivers](L10_fibra_e_moduli.md) · [Contents](../README.md#contents) · [Lesson 12 · How a switch learns and forwards →](L12_switch.md)
