<a id="l12"></a>
# Lesson 12 · How a switch learns and forwards

*Part II · How messages travel*

| | |
| --- | --- |
| **Time** | About an hour and a half. The natural place for a break is after section 12.4. |
| **You need** | A notebook and two pencils of different colors. For the activity in 12.7, Packet Tracer and the file `L02_primo_lab.pkt`. |
| **Before this lesson** | [L11 Ethernet: the frame and the MAC address](L11_ethernet_frame_mac.md): frame fields, broadcast, unicast. |
| **CCNA v2.0 exam** | Foundation for 2.4 and for all of Part IV: MAC learning, forwarding, flooding, the MAC address table, the `show mac address-table` command. |

**By the end of this lesson, you will be able to:**

1. explain how a switch **learns** where devices are by reading the **source** MAC address;
2. describe the three forwarding decisions: **forward**, **filter**, and **flood**;
3. predict, frame by frame, what a switch does and how its **MAC address table** changes;
4. read the output of `show mac address-table` on a Cisco switch;
5. explain why the switch replaced the hub, and what a **broadcast domain** is.

---

<a id="l12_1"></a>
## 12.1 Today's problem: the new switch in the office

The provider's box has **four ports** for cables. Three are taken by the office PCs. For a few weeks now, the fourth has been taken by the **diagnostic station** on the workshop floor, the computer that reads the cars' electronic control units and downloads updates. Now the **label printer** for the storeroom arrives, and it needs a cable too. There are no free ports left.

The technician (the installer from L08) brings a small 8-port **switch**, one of the cheap ones that you do not configure (*unmanaged*), and puts it in the office: one cable from the switch to the provider's box, and all the wired devices plugged into the switch. The technician turns it on, connects the cables, and it works. No configuration at all.

Marta, whose questions have been getting sharper for a few lessons now, asks:

> “But how does it know where the printer is and where the shop software PC is? Nobody told it.”

An excellent question. Today you get the answer.

<a id="l12_p"></a>
### Take a guess

<a id="p-l12-01"></a>
**Take a guess · P-L12-01** · *prediction*

The switch has just been turned on and knows nothing. Marta's PC sends a frame to the shop software PC. What does the switch do?

- **A.** It drops the frame, because it does not know where the recipient is.
- **B.** It holds the frame in memory until the shop software PC “introduces itself”.
- **C.** It sends the frame out all ports except the one it arrived on.
- **D.** It sends the frame back to Marta's PC with an error.

<a id="p-l12-02"></a>
**Take a guess · P-L12-02** · *prediction*

To work out where a device is, the switch looks at the…

- **A.** destination MAC address of the frames that arrive.
- **B.** source MAC address of the frames that arrive.
- **C.** MAC address that the technician writes in the configuration.
- **D.** MAC address that the router sends it every minute.

The answers will come in sections 12.2 and 12.3.

<a id="l12_r"></a>
### What you need to know already

<a id="r-l12-01"></a>
**Quick check · R-L12-01**

In an Ethernet frame, which comes first: the destination MAC address or the source MAC address?

<details>
<summary>Feedback</summary>

First the **destination**, then the **source**. Reread [11.2 in L11](L11_ethernet_frame_mac.md#l11_2).

</details>

<a id="r-l12-02"></a>
**Quick check · R-L12-02**

Who receives a frame with the destination `ff:ff:ff:ff:ff:ff`?

<details>
<summary>Feedback</summary>

**All** the devices on the local network: it is the **broadcast** address. Reread [11.4 in L11](L11_ethernet_frame_mac.md#l11_4).

</details>

---

<a id="l12_2"></a>
## 12.2 Learning: the source MAC address

A switch keeps a small address book inside, the **MAC address table** (Cisco also calls it the *CAM table*, after the type of memory that stores it). Each entry says: “this MAC address is behind this port”.

When the switch is turned on, the table is **empty**. How does it fill up? With a simple idea: **every frame that arrives says who sent it**. If a frame comes in on port 3, its **source** MAC address must belong to a device that can be reached through port 3.

So, for **every** frame it receives, the switch:

1. reads the **source MAC address** and the **port** on which the frame came in;
2. if that pair is not there, **adds** it to the table; if it is already there, **refreshes** its timer; if the MAC address was there but on another port (the device has been moved), **updates** the port.

Here is the answer to **P-L12-02**: it is **B**, the **source** MAC address. The destination MAC address (**A**) says where the frame wants to go, not where a device is: the switch uses it to **decide**, not to **learn**. Nobody has to write anything in the configuration (**C**): that is why the technician's switch worked as soon as it was turned on. And the router has nothing to do with it (**D**): the switch learns on its own.

**Forgetting.** An entry that is not refreshed for a certain time is **deleted**: the device may have been turned off or moved. On Cisco switches this time (the *aging time*) is **300 seconds**, that is, 5 minutes, unless you change it. This keeps the table up to date and stops it from filling up with devices that are no longer there.

<a id="q-l12-01"></a>
**Stop and try · Q-L12-01** · *single choice*

A frame comes in on port 5 with source `aa:aa:aa:00:00:05` and destination `bb:bb:bb:00:00:01`. What does the switch learn?

- **A.** That `bb:bb:bb:00:00:01` is behind port 5.
- **B.** That `aa:aa:aa:00:00:05` is behind port 5.
- **C.** Both of these things.
- **D.** Nothing, until the recipient replies.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The frame did not come from the recipient: it is the **sender** that is behind port 5.
- **B.** Correct: source + the port the frame came in on.
- **C.** From a frame, the switch learns only about the sender.
- **D.** The switch learns right away, from the frame itself.

</details>

---

<a id="l12_3"></a>
## 12.3 Deciding: forward, filter, or flood

After learning, the switch has to decide what to do with the frame. It looks at the **destination MAC address** and checks the table. The port on which the frame came in is called the *ingress port*. There are three cases.

<a id="t-l12-01"></a>
**Table 12.1 · T-L12-01** · the switch's decisions

| Destination | What the switch does | Name |
| --- | --- | --- |
| Unicast address **in** the table, on a port **different** from the ingress port | Sends the frame out that port **only** | **forwarding** |
| Unicast address in the table, on the **same** port the frame came in on | **Drops** the frame: the recipient has already received it another way | **filtering** |
| Unicast address **not in** the table (*unknown unicast*), or **broadcast** (or multicast, unless special features are in use) | Sends the frame out **all ports except the ingress port** | **flooding** |

Here is the answer to **P-L12-01**: it is **C**. The switch does not know where the shop software PC is, so it **floods**: it sends the frame everywhere except back where it came from. The shop software PC receives it; the others see that the destination is not their MAC address and ignore it. The switch does not drop the frame (**A**): the network would not work until everyone had spoken. It does not hold the frame (**B**): it has neither the time nor the space to do that. And it does not report an error (**D**): as far as the switch is concerned, there is no error.

When the shop software PC **replies**, its frame comes in on a port: the switch learns where it is, and from then on frames for it are **forwarded** only there. After a short exchange, the table contains every device that has spoken, and flooding becomes rare.

The **filtering** case seems strange: how can a recipient be on the same port as the sender? It happens when behind a port there is **another switch** (or an old hub) with several devices: two PCs connected to the same small switch talk to each other there, and if the frame reaches the main switch anyway, it must not go back.

> **Common mistake · “Flooding means there is a problem.”** No: it is the normal behavior with an unknown recipient or with a broadcast. It becomes a problem only if it never stops, for example because the table is too small or because the cables between switches form a loop (L30).

<a id="f-l12-01"></a>
**Figure 12.1**

![A switch with four devices and an empty MAC address table. The first frame from Marta's PC to the shop software PC teaches the switch where Marta's PC is and is sent out all the other ports. The reply from the shop software PC teaches the switch where that PC is and goes only to Marta's PC. From then on, frames between the two go out only the right ports. A broadcast is always sent out all ports except the ingress port.](../figure/L12/F-L12-01.svg)

The MAC address table fills up frame by frame: the first frame is flooded, the reply teaches the switch where the recipient is, and the frames that follow go straight there.

<a id="q-l12-02"></a>
**Stop and try · Q-L12-02** · *single choice*

A switch's table is **complete and up to date**: it already lists every device on the network. A frame arrives with destination `ff:ff:ff:ff:ff:ff`. What does the switch do?

- **A.** It forwards it only to the router.
- **B.** It drops it, because `ff:ff:ff:ff:ff:ff` is not in the table.
- **C.** It floods it out all ports except the ingress port.
- **D.** It floods it out all ports, including the ingress port.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** A broadcast is for everyone, not just for the router.
- **B.** The broadcast address is never learned in the table (it is nobody's source MAC address), but that does not mean the frame is dropped.
- **C.** Correct: a broadcast is always flooded, whatever the state of the table.
- **D.** Never out the ingress port: the sender does not need to receive its own frame.

</details>

> **Break.** If you need one, stop here. When you start again, try saying the two rules out loud: **learn** from the source, **decide** from the destination.

---

<a id="l12_4"></a>
## 12.4 Step by step: the table fills up

<a id="es-l12-01"></a>
**Worked example · ES-L12-01** · four frames in the new switch

The new switch has just been turned on. To keep things simple, we shorten the MAC addresses to their last two digits.

| Port | Device | MAC address (shortened) |
| --- | --- | --- |
| 1 | Marta's PC | `…:5e` |
| 2 | shop software PC | `…:0c` |
| 3 | label printer | `…:e7` |
| 8 | link to the provider's box | `…:01` (the router inside the box) |

**Frame 1:** from Marta's PC (port 1) to the shop software PC (`…:0c`).

- *Learns:* `…:5e` → port 1. Table: {5e→1}.
- *Decides:* `…:0c` is unknown → **flooding** out ports 2, 3, 8 (and any other port with a cable connected).

**Frame 2:** the shop software PC (port 2) replies to Marta's PC (`…:5e`).

- *Learns:* `…:0c` → port 2. Table: {5e→1, 0c→2}.
- *Decides:* `…:5e` is on port 1 → **forwarding** out port 1 only.

**Frame 3:** the label printer (port 3) sends a **broadcast**.

- *Learns:* `…:e7` → port 3. Table: {5e→1, 0c→2, e7→3}.
- *Decides:* broadcast → **flooding** out all ports except 3.

**Frame 4:** Marta's PC (port 1) sends another frame to the shop software PC.

- *Learns:* `…:5e` is already on port 1: it refreshes the timer.
- *Decides:* `…:0c` is on port 2 → **forwarding** out port 2 only.

**The reasoning in brief:** for every frame, two moves, in this order. First **learn** (source + port), then **decide** (destination: known → forward or filter; unknown or broadcast → flood).

<a id="cg-l12-01"></a>
**Guided case · CG-L12-01** · now you continue

Start from the table after frame 4: {5e→1, 0c→2, e7→3}. Fill in the blanks.

**Frame 5:** the router inside the provider's box (port 8) sends a frame to Marta's PC.

- *Learns:* **____** → port **____**.
- *Decides:* **____** (forwarding / filtering / flooding) out port or ports **____**.

**Frame 6:** the shop software PC (port 2) sends a frame to the printer, which is on the Wi-Fi of the provider's box and has MAC address `…:9f`. The switch has not seen any frame from the printer yet.

- *Learns:* **____**.
- *Decides:* **____** out ports **____**.

<details>
<summary>Feedback</summary>

**Frame 5.** Learns `…:01` → port **8**. Decides: `…:5e` is known on port 1 → **forwarding** out port **1** only.

**Frame 6.** Learns: `…:0c` is already on port 2, so it refreshes the timer. Decides: `…:9f` is **unknown** → **flooding** out ports **1, 3, 8** and any other port with a cable connected (all except 2). The frame reaches the provider's box through port 8, and the box delivers it to the printer over Wi-Fi.

When the printer replies, its frame will reach the switch on **port 8**: the switch will write `…:9f` → port 8. As far as the switch is concerned, the printer is “behind” port 8, just like the provider's box. It does not know, or care, that there is Wi-Fi in between.

</details>

<a id="ct-l12-01"></a>
**Your turn · CT-L12-01** · the PC that changes desks

Marta unplugs her PC from port 1 and plugs it into port 6, because she has moved to another desk. Right after that, the shop software PC sends her PC a frame. What happens, and when does the situation fix itself? Describe the state of the table at each moment.

<details>
<summary>Solution</summary>

1. The PC is unplugged from port 1. When a port goes down, many switches **immediately delete** the entries for that port; in that case `…:5e` disappears from the table and the frame from the shop software PC is **flooded**, so it reaches port 6 too. Everything works.
2. Suppose instead that the entry `…:5e` → 1 were still there (for example, because the PC was not connected directly to port 1, but through a small switch: that switch stays on, so port 1 does not go down). The frame would then be **forwarded out port 1**, where Marta's PC no longer is, and it would be lost.
3. In any case, as soon as the PC **sends a frame** from port 6, the switch **updates** the entry: `…:5e` → 6. From then on, everything is back to normal.
4. In the worst case, if the PC stayed silent, the old entry would expire after **300 seconds**.

A good answer mentions that the entry is updated when the PC speaks from the new port. In practice, computers send frames all the time: the table fixes itself within a few seconds.

</details>

---

<a id="l12_5"></a>
## 12.5 Before the switch: the hub

Before switches, local networks used the **hub**. A hub is a **multiport repeater**: everything that comes in on one port is repeated out **all** the others, always, as an electrical signal. It does not read MAC addresses and it has no tables: it works at Layer 1.

The consequences:

- everyone receives everything: the network is **a single shared road**;
- if two devices transmit at the same time, the signals overlap: this is a **collision**, and the data has to be sent again. For this reason, devices on a hub work in **half duplex**: they either talk or listen, taking turns, with a mechanism for handling collisions (CSMA/CD);
- the more devices there are, the more collisions, and the slower the network.

The switch changed everything. Each port is a **separate** link, and the frame goes only where it is needed. With one device per port and **full duplex** (sending and receiving at the same time, on different pairs in the cable or with special techniques), collisions **disappear**. Each 1 Gbit/s port has its own gigabit in each direction.

<a id="t-l12-02"></a>
**Table 12.2 · T-L12-02** · hub and switch compared

| | Hub | Switch |
| --- | --- | --- |
| Layer | 1 (physical) | 2 (data link) |
| Does it read MAC addresses? | no | yes, source and destination |
| Where it sends a frame | always out all the other ports | only where it is needed (except when flooding) |
| Duplex | half | full |
| Collisions | yes, frequent | no, with full duplex |
| Today | gone | everywhere |

One last term from that vocabulary: a **collision domain** is the set of devices whose transmissions can collide with each other. All the devices connected to a hub form **a single** collision domain; each port of a switch, by contrast, is a domain **of its own**, because the switch keeps the links separate. The rule for counting them: **each cable connected to a switch port or a router port is one collision domain; a hub, with everything attached to it, is a single domain.** Count the cables, not the ports: a cable between two switches, or between a switch and a router, uses two ports but is only one domain. And the cable between a switch and a hub is already part of the hub's domain.

<a id="q-l12-05"></a>
**Stop and try · Q-L12-05** · *calculation*

A switch has 5 ports in use: four have a PC each, and the fifth has an old hub with 3 PCs. How many collision domains are there?

<details>
<summary>Feedback</summary>

**Five**: one for each cable connected to the switch. The hub's 3 PCs and the switch port the hub is connected to form **one** domain together, because the hub repeats everything to everyone. If you answered 7, you counted one domain per PC; if you answered 8, you counted every cable, as if the hub were a switch.

</details>

Why talk about hubs if they are gone? Because their vocabulary still comes up on the exam and in technical discussions: **collision**, **half duplex**, **collision domain**. And because sometimes a wrong **duplex** setting (one end in full, the other in half) produces hub-like symptoms on a modern network: you will see this in L26.

<a id="q-l12-03"></a>
**Stop and try · Q-L12-03** · *multiple choice (more than one correct answer)*

Which statements are true? Select all the correct answers.

- **A.** A hub repeats every signal out all the other ports.
- **B.** A switch learns destination MAC addresses.
- **C.** With one device per port in full duplex, there are no collisions.
- **D.** A switch with no VLANs configured sends broadcasts out all ports except the ingress port.
- **E.** A hub works at Layer 2.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, D.**

- **A.** Correct.
- **B.** It learns **source** MAC addresses; it uses the destination to decide.
- **C.** Correct.
- **D.** Correct.
- **E.** A hub works at Layer 1: it does not read frames.

</details>

---

<a id="l12_6"></a>
## 12.6 The broadcast domain

A broadcast flooded by a switch goes out all its other ports. If there is another switch behind one of them, that switch floods the broadcast out all its other ports too. And so on: the broadcast reaches **every** connected device, through any number of switches.

The set of devices that a broadcast reaches is called a **broadcast domain**. What stops the broadcast? The **router**: a router **does not forward** broadcasts from one network to another. Each port of the same router is in a different broadcast domain.

Why does this matter? Because every broadcast disturbs **everyone**: every device has to receive it and open it. In an office with ten devices this is not a problem; on a flat network with two thousand devices, broadcasts become background noise that uses up bandwidth and processing time. This is why large networks are **divided** into several broadcast domains: with routers, and with the **VLANs** you will see in L27, which let you do it even inside a single switch. The broadcast domain is also, usually, the **IP network** that you will learn to calculate from L13 on.

> **On the exam · Counting the domains.** A classic question shows a diagram with switches and routers and asks how many broadcast domains there are. The rule: with a single router, there are as many domains as **interfaces in use** on it. With more than one router, do not add up the interfaces: the link between two routers uses one interface on each, but it is **a single domain**. For example, two routers connected to each other, each with one switch, make **three** domains, not four. Switches (without VLANs) do not divide anything. Two switches connected to each other and to a single router port form **one** domain.

<a id="f-l12-02"></a>
**Figure 12.2**

![A router separates two groups of switches and PCs. A broadcast sent by a PC in the first group reaches all the devices in the first group, crossing both switches, but it stops at the router and does not reach the second group.](../figure/L12/F-L12-02.svg)

The broadcast crosses the switches but stops at the router: each port of this router is in a different broadcast domain.

<a id="q-l12-04"></a>
**Stop and try · Q-L12-04** · *calculation*

A router has **three** interfaces in use. The first has two switches connected to each other; the second has a single switch; the third has a direct link to another router. How many broadcast domains do you see? (No VLANs.)

<details>
<summary>Feedback</summary>

**Three**: one for each router interface in use. The two switches on the first interface form a single domain; the link between the two routers is a domain too, a small one with only two members.

</details>

---

<a id="l12_7"></a>
## 12.7 The MAC address table in Packet Tracer

On Cisco switches, you read the MAC address table with the command **`show mac address-table`**. It is your first command on a Cisco device: in L24 you will learn properly how the command line works; here you only need to know where to type it.

<a id="a-l12-01"></a>
**Activity · A-L12-01** · watching the switch learn

1. Open `L02_primo_lab.pkt`. PC0, PC1, and PC2 are connected to the switch (if PC2 is missing in your version of the file, that is fine). Here we assume that the switch is a 2960, as suggested in L02; with another model, the port names may be different.
2. Click the switch, open the **CLI** tab, and press Enter until the `Switch>` prompt appears.
3. Type `show mac address-table` and press Enter. Write down how many entries you see.
4. From PC0, run `ping 192.168.1.11`.
5. Go back to the switch's CLI and repeat `show mac address-table`. Write down the new entries: MAC address and port.
6. Compare the MAC addresses with those of the PCs: on each PC, under **Desktop → Command Prompt**, the command `ipconfig /all` shows the *Physical Address*.

<details>
<summary>What to expect</summary>

In step 3 the table may be empty, or it may already contain a few entries if the PCs have already sent some frames in the background. After the ping you will see at least two entries like these (the MAC addresses and ports will be different in your lab):

```
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.4290.1a3b    DYNAMIC     Fa0/1
   1    0060.2f84.7c11    DYNAMIC     Fa0/2
```

How to read it:

- **Vlan**: the port's VLAN. For now it is always 1, the default one; you will find out what it means in L27.
- **Mac Address**: the Cisco format, three groups of four digits separated by dots. `0001.4290.1a3b` is the same address as `00:01:42:90:1a:3b`.
- **Type**: **DYNAMIC** means learned from frames, as in this lesson. There are also **STATIC** entries, typed in by hand or put there by the switch itself.
- **Ports**: the port, for example **Fa0/1** (FastEthernet, module 0, port 1). The 2960-24TT model has 24 FastEthernet ports and two Gigabit ports: you will usually see them as Fa0/1–Fa0/24 and Gi0/1–Gi0/2.

If you wait more than 5 minutes with no traffic and repeat the command, the entries may disappear: that is the 300-second aging time at work. In Packet Tracer, simulation time may run at a different speed from real time.

</details>

---

<a id="l12_8"></a>
## 12.8 Explain it in your own words

<a id="e-l12-01"></a>
**Explain it in your own words · E-L12-01** · *open answer*

Answer Marta's question in 5–7 lines: “How does the switch know where the printer is and where the shop software PC is, if nobody told it?” Use the words source, table, and flood.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the switch **learns** from the **source** MAC address of every frame and from the port on which it comes in, and builds a **table**;
- explains that, if it does not know the recipient yet, it **floods** the frame out all ports except the ingress port;
- says that after a few exchanges it knows everyone and sends frames only where they are needed.

**Example:** “Every frame carries the address of its source, the device that sent it. When a frame from the shop software PC comes in on port 2, the switch writes in its table: ‘the shop software PC is on port 2’. At first it knows nothing: if it has to deliver a frame to a device it does not know, it floods the frame, that is, it sends it out all the other ports and lets the recipient recognize it. As soon as that device replies, the switch learns where it is too. After a few seconds it knows everyone, and each frame goes out only the right port.”

</details>

---

<a id="l12_r2"></a>
## Summary

- The switch **learns** from the **source MAC address** and the ingress port; it builds the **MAC address table** (or CAM table). Entries that are not refreshed expire after **300 s** (the Cisco default).
- The switch **decides** from the **destination MAC address**:
  - known on another port → **forwarding** out that port only;
  - known on the same port the frame came in on → **filtering** (the frame is dropped);
  - unknown (*unknown unicast*) or **broadcast** → **flooding** out all ports except the ingress port.
- The switch never **learns** the broadcast address (it is nobody's source MAC address) and always floods broadcasts. On some Cisco switches the table shows an entry `ffff.ffff.ffff` of type **STATIC** with port CPU: the switch put it there itself; it was not learned.
- **Hub**: Layer 1, repeats everything everywhere, half duplex, collisions, a single **collision domain**. **Switch**: Layer 2, full duplex, no collisions, one collision domain for each connected cable.
- **Broadcast domain**: the devices that a broadcast reaches. Switches extend it, the **router** stops it; VLANs (L27) divide it.
- `show mac address-table`: columns **Vlan**, **Mac Address** (format `xxxx.xxxx.xxxx`), **Type** (DYNAMIC/STATIC), **Ports**.

---

<a id="l12_v"></a>
## 12.9 Lesson quiz

Ten questions; the last three review L08, L10, and L11. Write down how sure you are, then check your answers in section 12.10.

<a id="v-l12-01"></a>
### V-L12-01 · single choice

What does the switch use to **fill** the MAC address table?

- **A.** The destination MAC address and the egress port.
- **B.** The source MAC address and the ingress port.
- **C.** The source IP address.
- **D.** The Type field of the frame.

<a id="v-l12-02"></a>
### V-L12-02 · scenario

A switch's table: {`…:11` → Fa0/1, `…:22` → Fa0/2}. A frame arrives on Fa0/3 with source `…:33` and destination `…:44`. What does the switch learn, and out which ports does it send the frame? (The switch has 4 ports with a cable connected: Fa0/1–Fa0/4.)

<a id="v-l12-03"></a>
### V-L12-03 · scenario

The same table, after the frame in V-L12-02. A frame arrives on Fa0/1 with source `…:11` and destination `…:22`. What does the switch do?

<a id="v-l12-04"></a>
### V-L12-04 · put in order

Put the switch's operations in order when it receives a frame.

- **A.** It looks up the destination MAC address in the table.
- **B.** It receives the frame on a port.
- **C.** It forwards, filters, or floods.
- **D.** It adds or refreshes the entry for the source MAC address.

<a id="v-l12-05"></a>
### V-L12-05 · true or false, with reasons

“A switch that has just been turned on, with an empty table, cannot deliver frames until the technician configures it.”

<a id="v-l12-06"></a>
### V-L12-06 · read an output

The technician has rebuilt the office in Packet Tracer, with a 2960 switch in place of the small one, and reads this table:

```
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    a45e.600b.3c9f    DYNAMIC     Gi0/1
   1    3e91.c257.081d    DYNAMIC     Gi0/1
   1    001a.2b3c.4d5e    DYNAMIC     Fa0/4
```

Two different MAC addresses are on the same port, Gi0/1. What is probably behind that port? Compare the first two addresses with what you know about Rossi's Garage (L05 and L11): which devices do they belong to?

<a id="v-l12-07"></a>
### V-L12-07 · calculation

Two switches are connected to each other, and one of them is connected to a router port. On the router's other port there is a third switch. How many broadcast domains are there? (No VLANs.)

<a id="v-l12-08"></a>
### V-L12-08 · review L11 · single choice

Which MAC address can **never** appear in a switch's table as a learned address?

- **A.** `00:1a:2b:3c:4d:5e`
- **B.** `3e:91:c2:57:08:1d`
- **C.** `ff:ff:ff:ff:ff:ff`
- **D.** `a4:5e:60:0b:3c:9f`

<a id="v-l12-09"></a>
### V-L12-09 · review L10 · single choice

The managed switch that the garage will buy later will have two SFP ports. Which modules do you need to connect the storeroom, 120 m away, at 1 Gbit/s over multimode fiber?

- **A.** Two 1000BASE-SX SFP modules.
- **B.** Two 10GBASE-LR SFP+ modules.
- **C.** One 1000BASE-SX SFP module and one 1000BASE-LX SFP module.
- **D.** None: SFP ports accept an RJ-45 connector directly.

<a id="v-l12-10"></a>
### V-L12-10 · review L08 · single choice

In a three-tier campus, at which layer do you find switches like the garage's, the ones the PCs connect to?

- **A.** Core
- **B.** Distribution
- **C.** Access
- **D.** Spine

---

<a id="l12_s"></a>
## 12.10 Explained solutions

<a id="s-v-l12-01"></a>
### Solution V-L12-01

**Correct answer: B.**

- **A.** The destination is used to decide, not to learn.
- **B.** Correct.
- **C.** The switch works with MAC addresses, at Layer 2; it does not look at IP addresses to learn.
- **D.** The Type field says what is inside, not who sent it.

<a id="s-v-l12-02"></a>
### Solution V-L12-02

*Learns* `…:33` → Fa0/3. *Decides*: `…:44` is unknown → **flooding** out **Fa0/1, Fa0/2, Fa0/4** (all except Fa0/3). Table: {11→Fa0/1, 22→Fa0/2, 33→Fa0/3}.

<a id="s-v-l12-03"></a>
### Solution V-L12-03

*Learns*: refreshes `…:11` → Fa0/1. *Decides*: `…:22` is known on **Fa0/2**, which is not the ingress port → **forwarding** out Fa0/2 only.

<a id="s-v-l12-04"></a>
### Solution V-L12-04

**Correct order: B, D, A, C**: it receives, learns from the source, looks up the destination, decides.

<a id="s-v-l12-05"></a>
### Solution V-L12-05

**False.** With an empty table, the switch **floods** frames with an unknown destination: they still reach their destination. Meanwhile, it learns from the source MAC addresses. A switch needs no configuration to do its basic job: this is what happened to the technician in 12.1.

<a id="s-v-l12-06"></a>
### Solution V-L12-06

Behind Gi0/1 there are **several devices**: most likely another network device that connects a number of them, for example the provider's box with its Wi-Fi. In fact, the first two MAC addresses are those of the **printer** (`a4:5e:60:0b:3c:9f`, the label in L05) and of **Marta's phone** (`3e:91:c2:57:08:1d`, the randomized MAC address in ES-L11-01), both on the Wi-Fi of the provider's box. The switch sees them “behind” the port that connects it to the box.

<a id="s-v-l12-07"></a>
### Solution V-L12-07

**Two.** The two switches connected to each other and to the first router port form one domain; the third switch, on the router's other port, forms a second one.

<a id="s-v-l12-08"></a>
### Solution V-L12-08

**Correct answer: C.**

- **A.** A universal unicast MAC address: it can appear.
- **B.** A local (randomized) unicast MAC address: it can appear.
- **C.** Correct: the table is filled with **source** MAC addresses, and the broadcast address is never a source (L11).
- **D.** The printer's MAC address: it can appear.

Reread [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

<a id="s-v-l12-09"></a>
### Solution V-L12-09

**Correct answer: A.**

- **A.** Correct: 1 Gbit/s over multimode, 120 m is well within the limit of about 550 m, two identical modules.
- **B.** 10 Gbit/s and single-mode: that is not what you need, and SFP+ is not the right form factor for these ports.
- **C.** The two ends must match.
- **D.** SFP ports need a module; SFP modules with an RJ-45 port do exist, but they are for copper, and the storeroom is 120 m away.

Reread [10.6 in L10](L10_fibra_e_moduli.md#l10_6).

<a id="s-v-l12-10"></a>
### Solution V-L12-10

**Correct answer: C.**

- **A.** The core connects the distribution switches to each other.
- **B.** The distribution layer brings together the access switches.
- **C.** Correct: the switches that end devices connect to are access switches.
- **D.** Spine is a term from the spine-leaf architectures used in data centers.

Reread [8.5 in L08](L08_dispositivi_e_topologie.md#l08_5).

---

<a id="l12_k"></a>
## 12.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L12-01 | What does the switch learn from? | The source MAC address and the ingress port |
| K-L12-02 | What does the switch base its decision on? | The destination MAC address |
| K-L12-03 | What does it do with an unknown unicast? | Flooding: out all ports except the ingress port |
| K-L12-04 | What does it do with a broadcast? | Flooding, always |
| K-L12-05 | What is filtering? | Dropping a frame whose recipient is on the same port it came in on |
| K-L12-06 | Default aging time on Cisco switches? | 300 seconds |
| K-L12-07 | Hub versus switch? | Hub: Layer 1, repeats everywhere, half duplex, collisions. Switch: Layer 2, targeted forwarding, full duplex |
| K-L12-08 | What stops a broadcast? | The router (and VLANs divide the broadcast domain) |
| K-L12-09 | Command to read the MAC address table? | `show mac address-table` |
| K-L12-10 | What is a collision domain, and how do you count them? | The devices whose transmissions can collide. Each cable connected to a switch or router port is one domain (a cable between two network devices counts only once); a hub with everything attached to it is a single domain |

---

<a id="l12_f"></a>
## Lesson sources

- IEEE Std 802.1Q-2022, *Bridges and Bridged Networks*, clause 8: learning, forwarding, filtering, aging.
- RFC 4188, *Definitions of Managed Objects for Bridges*, object `dot1dTpAgingTime`: 300 seconds is the value recommended by IEEE 802.1D-1998. <https://www.rfc-editor.org/rfc/rfc4188.txt>.
- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*: half and full duplex, CSMA/CD.
- Cisco, *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)*, MAC address table (default aging time), and *Consolidated Platform Command Reference, Cisco IOS Release 15.2(7)E* (format of `show mac address-table`).
- Cisco, *Catalyst 2960 Switch Hardware Installation Guide*, *Product Overview*: ports of the 2960-24TT-L. <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/hardware/installation/guide/2960_hg/higover.html>.
- Cisco Networking Academy, Packet Tracer: check the ports of the 2960 model in the version you are using.
- Cisco, official exam topics for 200-301 v2.0.

The behavior when a port goes down (entries deleted immediately) is common, but it is not guaranteed on every device. The `show mac address-table` output is an example: the MAC addresses and ports are invented, the format is that of Catalyst switches.

---

[← Lesson 11 · Ethernet: the frame and the MAC address](L11_ethernet_frame_mac.md) · [Contents](../README.md#contents) · [Lesson 13 · IPv4: address, mask, and gateway →](L13_ipv4.md)
