<a id="l09"></a>
# Lesson 9 · Copper: signals, cables, and connectors

*Part II · How messages travel*

| | |
| --- | --- |
| **Time** | About an hour and a half. The natural place for a break is after section 9.4. |
| **You need** | A notebook and colored pencils (orange, green, blue, brown), if you have them. If there is a network cable at home, keep it handy. For the activity in 9.7, the terminal. |
| **Before this lesson** | [L06 Speed and units](L06_velocita_e_misure.md) (Ethernet speeds) and [L08 Devices and topologies](L08_dispositivi_e_topologie.md) (switches, routers, and what they do). |
| **CCNA v2.0 exam** | Objective 1.1 (interfaces and cables): copper cable types, categories, distances, connectors, straight-through and crossover cables. |

**By the end of this lesson, you will be able to:**

1. explain why the wires in network cables are **twisted in pairs**;
2. tell cable **categories** apart (Cat5e, Cat6, Cat6a) and state the **100-meter** limit;
3. read the **T568A** and **T568B** color sequences in an **RJ-45** connector;
4. choose between a **straight-through** and a **crossover** cable, and say what **Auto-MDIX** does;
5. read the actual link speed of your PC and relate it to the condition of the cable.

---

<a id="l09_1"></a>
## 9.1 Today's problem: the cable that half works

Do you remember the slow shop software, Marta's second problem? Today we find at least part of the answer.

When you look at the status of the network interface card (NIC, or simply network card) in each of the three PCs (you will see how in a moment), something odd turns up: Marta's PC and PC 2 are connected at **1 Gbit/s**, but the shop server, the PC that runs the shop software, is connected at **100 Mbit/s**. The PCs are the same model, with the same type of card. You follow the shop server's cable and find that it runs under the desk, right where the wheels of the chair rest. At one point the cable's outer jacket is crushed.

The cable works: the shop software opens, the network is there. But it only “half works”. Why?

<a id="l09_p"></a>
### Take a guess

<a id="p-l09-01"></a>
**Take a guess · P-L09-01** · *prediction*

Why does a crushed cable make the link run at exactly 100 Mbit/s, and not at some random speed or at zero?

- **A.** Because the crushed cable “wears out” and carries fewer bits.
- **B.** Because 100 Mbit/s uses only two of the four pairs of wires.
- **C.** Because the provider limits the speed of PCs with old cables.
- **D.** Because Windows measures the speed incorrectly.

<a id="p-l09-02"></a>
**Take a guess · P-L09-02** · *prediction*

What is the maximum length of an Ethernet link over twisted-pair copper cable?

- **A.** 10 meters
- **B.** 100 meters
- **C.** 1 kilometer
- **D.** There is no limit, as long as the cable is good quality.

You will find the answers in sections 9.3 and 9.6.

<a id="l09_r"></a>
### What you need to know already

<a id="r-l09-01"></a>
**Quick check · R-L09-01**

Which OSI layer do cables, connectors, and signals belong to?

<details>
<summary>Feedback</summary>

**Layer 1**, the physical layer. This whole lesson and the next one live there. Reread [7.5 in L07](L07_protocolli_e_livelli.md#l07_5).

</details>

<a id="r-l09-02"></a>
**Quick check · R-L09-02**

What are the 100 Mbit/s and 1 Gbit/s generations of Ethernet called?

<details>
<summary>Feedback</summary>

**Fast Ethernet** (100 Mbit/s) and **Gigabit Ethernet** (1 Gbit/s = 1,000 Mbit/s). Reread [6.4 in L06](L06_velocita_e_misure.md#l06_4).

</details>

---

<a id="l09_2"></a>
## 9.2 Bits on copper, and the enemies of the signal

On a copper cable, bits travel as **changes in voltage**: levels, and shifts between levels, that the card at the other end interprets as 0s and 1s. (Real encodings are more sophisticated than “high = 1, low = 0”, but that is the idea.)

The signal has two enemies.

- **External interference** (*electromagnetic interference*, or EMI): electric motors, fluorescent lights, power cables running alongside. In a garage with car lifts and air compressors, there is plenty of it.
- **Crosstalk**: the wires inside the same cable disturb each other, because the signal on one wire induces a small signal in the wires next to it.

The solution, invented more than a hundred years ago for telephones, is simple and brilliant: **twist the wires together in pairs**. Each pair carries the signal in **differential** form: one wire carries the signal, the other carries its inverted copy. External noise hits both wires in almost the same way; the receiver looks only at the **difference** between the two, and the noise cancels out. The twisting makes sure that both wires really are exposed equally, because they keep swapping positions. And different pairs are twisted at different rates, to reduce crosstalk between them.

<a id="f-l09-01"></a>
**Figure 9.1**

![A twisted pair of wires carries a signal and its opposite. External noise adds to both wires in the same way; the receiver calculates the difference and the noise disappears. With untwisted wires the noise is different on the two wires and does not cancel out.](../figure/L09/F-L09-01.svg)

In a twisted pair, the two wires carry the signal and its inverted copy: noise that hits both of them cancels out when the receiver takes the difference.

<a id="q-l09-01"></a>
**Stop and try · Q-L09-01** · *single choice*

Why are the wires in a network cable twisted in pairs?

- **A.** To make the cable harder to break when pulled.
- **B.** To reduce interference and crosstalk.
- **C.** To make the wires easy to tell apart.
- **D.** To make the bits travel faster.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The cable's strength comes from the jacket, not from the twisting.
- **B.** Correct: differential signaling plus twisting cancels out most of the noise.
- **C.** That is what the colors are for.
- **D.** The signal does not travel along the cable any faster. What improves is its quality, and that allows higher transmission speeds.

</details>

---

<a id="l09_3"></a>
## 9.3 UTP cable and its categories

The most common network cable is called **UTP** (*Unshielded Twisted Pair*). Inside the jacket there are **8 wires** in **4 pairs**, each with its own color: **orange**, **green**, **blue**, and **brown**. In each pair, one wire is the solid color and the other is white with a stripe of that color.

There are also **shielded** cables, with metal foil or braid around the pairs or around the whole cable (you will see names such as F/UTP and S/FTP). They cost more and must be grounded correctly, but they resist noise better: in a garage full of motors they can be worth the money.

Cables are classified into **categories** (*Cat*), according to the frequencies they can handle and therefore the speeds they can support.

<a id="t-l09-01"></a>
**Table 9.1 · T-L09-01** · the most common categories

| Category | Typical speed | Maximum distance at that speed | Where you find it |
| --- | --- | --- | --- |
| **Cat5e** | 1 Gbit/s | 100 m | cabling from the 2000s, still very widespread |
| **Cat6** | 1 Gbit/s; 10 Gbit/s over short distances | 100 m at 1 Gbit/s; about 55 m at 10 Gbit/s | recent cabling |
| **Cat6a** | 10 Gbit/s | 100 m | new cabling, links to modern access points |
| **Cat8** | 25 and 40 Gbit/s | 30 m | data centers, between servers and switches in the same rack |

Here is the answer to **P-L09-02**: it is **B**, **100 meters**. This is the limit for all the common Ethernet speeds over twisted-pair copper. Of those 100 meters, usually 90 are fixed cable in the walls and 10 are short connecting cables (*patch cables*) at the two ends. Beyond that, the signal arrives too weak and distorted. A better-quality cable does not move the limit (**D**): that is how the standard is written. 10 meters (**A**) would be too short for any office; for 1 kilometer (**C**) you use fiber, which you will see in L10.

> **Common mistake · “The cable is new, so it must be fine”.** A brand-new Cat6 cable with badly fitted connectors, a 90-degree bend, or a crushed section can perform worse than an old Cat5e cable that was installed properly. The category tells you what the cable **can** do if the whole installation is done right.

---

<a id="l09_4"></a>
## 9.4 The RJ-45 connector and its colors

The connector on network cables is commonly called **RJ-45** (the technical name is 8P8C: 8 positions, 8 contacts). Put the connector on the table with the plastic clip facing down, the gold contacts facing up, and the cable coming toward you: the pins are numbered from **1** to **8**, from left to right.

In what order do the colors go? There are two standard sequences, both valid: **T568A** and **T568B**.

<a id="t-l09-02"></a>
**Table 9.2 · T-L09-02** · the two color sequences

| Pin | T568A | T568B |
| --- | --- | --- |
| 1 | white-green | **white-orange** |
| 2 | green | **orange** |
| 3 | white-orange | **white-green** |
| 4 | blue | blue |
| 5 | white-blue | white-blue |
| 6 | orange | **green** |
| 7 | white-brown | white-brown |
| 8 | brown | brown |

The trick for remembering them: **the two sequences are identical, except that orange and green swap places**. Blue and brown are always on 4-5 and 7-8. And in each pair the white wire with the colored stripe comes **before** the solid-color wire, except for blue, where solid blue is on 4 and white-blue is on 5.

Which one should you use? In any installation, **the same one** at both ends of every cable and, if possible, the same one throughout the building. Both are widely used: what matters is consistency.

<a id="f-l09-02"></a>
**Figure 9.2**

![Two RJ-45 connectors with the pins numbered from 1 to 8. In the T568A sequence: white-green, green, white-orange, blue, white-blue, orange, white-brown, brown. In T568B orange and green are swapped: white-orange, orange, white-green, blue, white-blue, green, white-brown, brown.](../figure/L09/F-L09-02.svg)

The RJ-45 connector seen from the contact side, with pins 1 to 8: T568A on the left, T568B on the right. Only the orange and green pairs change.

<a id="cg-l09-01"></a>
**Guided case · CG-L09-01** · rebuilding T568B

Without looking at the table, complete the T568B sequence. Three rules will help you: blue and brown never change places; in T568B the orange pair is on 1-2; the white wire with the stripe comes before the solid-color one, except for blue.

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Color | **____** | **____** | **____** | blue | **____** | **____** | **____** | brown |

<details>
<summary>Feedback</summary>

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Color | **white-orange** | **orange** | **white-green** | blue | **white-blue** | **green** | **white-brown** | brown |

The green pair is “split”: white-green on 3, green on 6, with the blue pair in between. This surprises everyone the first time, which is why it is worth learning well.

</details>

> **Break.** If you need to, stop here. When you come back, try writing T568A from memory. Remember that it differs from the B sequence only because orange and green are swapped.

---

<a id="l09_5"></a>
## 9.5 Straight-through or crossover?

Fast Ethernet (100 Mbit/s) needs only **two pairs**: one to transmit and one to receive. They are the ones on pins **1-2** and **3-6**. And this creates a problem: if one device **transmits** on 1-2, the device at the other end must **receive** on 1-2.

The standard solved this by dividing devices into two families:

| Family | Transmits on | Receives on | Devices |
| --- | --- | --- | --- |
| **MDI** | 1-2 | 3-6 | PCs, servers, routers, access points, printers |
| **MDI-X** (the X stands for *crossover*) | 3-6 | 1-2 | switches (and old hubs) |

This gives us the rule:

- between devices from **different families** (PC ↔ switch, router ↔ switch), a **straight-through** cable is enough: the same sequence, for example T568B, at both ends;
- between devices from the **same family** (switch ↔ switch, PC ↔ PC, router ↔ router, PC ↔ router), you need a **crossover** cable: T568A at one end and T568B at the other, so that pairs 1-2 and 3-6 swap places.

<a id="f-l09-03"></a>
**Figure 9.3**

![A PC and a switch with a straight-through cable: what the PC transmits on pins 1 and 2 arrives at the pins where the switch receives. Two switches with a crossover cable: pairs 1-2 and 3-6 swap places, so what one transmits reaches the other's receiving pins.](../figure/L09/F-L09-03.svg)

In a straight-through cable, each pin goes to the same pin; in a crossover cable, pairs 1-2 and 3-6 swap places, so what one device transmits arrives where the other receives.

**The good news: Auto-MDIX.** Almost all modern devices have a feature called **Auto-MDIX**: the port detects how the cable is wired and, if necessary, swaps transmit and receive by itself. With Auto-MDIX either cable will do, straight-through or crossover. And Gigabit Ethernet, which uses all four pairs in both directions, handles the pairs automatically.

So why study the rule? Because you will still see it on old devices, in Packet Tracer (where you are the one who chooses between straight-through and crossover), and on the **exam**, which expects you to know it.

> **On the exam.** A typical question shows two devices and asks which cable you need “without Auto-MDIX”. Think in families: **same family → crossover; different families → straight-through**. Remember the tricky case: PC ↔ router is the **same family** (both MDI), so it needs a crossover.

<a id="q-l09-02"></a>
**Stop and try · Q-L09-02** · *multiple choice (more than one correct answer)*

Without Auto-MDIX, which links need a **crossover** cable? Select all the correct answers.

- **A.** Switch ↔ switch
- **B.** PC ↔ switch
- **C.** PC ↔ router
- **D.** Router ↔ switch
- **E.** PC ↔ PC

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct: both are MDI-X.
- **B.** MDI ↔ MDI-X: straight-through cable.
- **C.** Correct: the PC and the router are both MDI. This is the case that catches the most people.
- **D.** MDI ↔ MDI-X: straight-through cable.
- **E.** Correct: both are MDI.

</details>

---

<a id="l09_6"></a>
## 9.6 The names in the standard, and the answer to the crushed cable

The names of the copper Ethernet standards look like secret codes, but they are easy to read: **speed + BASE + type of medium**. “BASE” means that the cable carries a single signal (*baseband*); the “T” after it stands for *twisted pair*.

| Name | Speed | Pairs used | Minimum category |
| --- | --- | --- | --- |
| **10BASE-T** | 10 Mbit/s | 2 | Cat3 (historical) |
| **100BASE-TX** | 100 Mbit/s | 2 | Cat5 |
| **1000BASE-T** | 1 Gbit/s | **4** | Cat5e (recommended; old Cat5 is also allowed, if in good condition) |
| **10GBASE-T** | 10 Gbit/s | 4 | Cat6 (up to about 55 m), Cat6a (100 m) |

Here is the answer to **P-L09-01**: it is **B**. Gigabit Ethernet needs **all four** pairs; Fast Ethernet gets by with **two**. When a pair is damaged and the 1 Gbit/s link fails, several models of network card do not give up: they **fall back** to 100 Mbit/s, which can do without two of the pairs. The crushed cable under the chair has probably damaged one of the pairs that only Gigabit needs. The cable has not “worn out” so that it carries fewer bits (**A**), and the provider has nothing to do with it (**C**): the cable is inside the office. And Windows is not wrong (**D**): it is showing exactly the speed that the two ends of the link agreed on.

Does this explain the slow shop software? In part: at 100 Mbit/s instead of 1,000, anyone opening large records from the shop server waits longer. It may not be the only cause, but it is a real fault, and you fix it by replacing a cable that costs a few euros.

> **In the real world · Power over the network cable.** The same cables can also carry electrical **power** to phones, cameras, and access points: this is called **PoE** (*Power over Ethernet*). The cameras Marta wants in the parking lot could each run on a single cable, with no power outlet. You will see it in L29.

---

<a id="l09_7"></a>
## 9.7 Check the speed of your link

<a id="a-l09-01"></a>
**Activity · A-L09-01** · what speed is your network card running at?

If your PC is connected by cable, check the speed of the link. These commands only **observe**: they change nothing.

| System | How | Where to look |
| --- | --- | --- |
| Windows | In PowerShell: `Get-NetAdapter` | the **LinkSpeed** column for the Ethernet card (for example, “1 Gbps”) |
| macOS | `ifconfig en0` (or your Ethernet port: often `en0` on desktops, a different number on laptops with an adapter) | the **media** line, for example `1000baseT <full-duplex>` |
| Linux | `cat /sys/class/net/NAME/speed`, where NAME is your card as shown by `ip link` (for example, `enp3s0`) | the number in Mbit/s, for example `1000` |

Write the speed down in your notebook. If you are on Wi-Fi, try with a cable if you can; otherwise, note the Wi-Fi speed shown in your network settings, keeping in mind that it follows different rules (Part VII).

<details>
<summary>What to expect</summary>

On a recent PC with a cable in good condition, connected to a Gigabit modem-router or switch, you should see **1 Gbit/s** (1000). If you see 100, and both the PC and the device at the other end support Gigabit, suspect the cable: a damaged pair, a badly fitted connector, or an old cable with only two pairs connected. Try replacing it and check again.

On Linux, if the card is not connected, the file may return `-1` or an error: this is normal.

</details>

<a id="es-l09-01"></a>
**Worked example · ES-L09-01** · choosing the right cable

Let's think through four situations at the garage. Each time, we ask about **speed**, **distance**, **environment**, and the **devices at the two ends**.

| Situation | Reasoning | Choice |
| --- | --- | --- |
| New PC in the office, 15 m from the provider's box, 1 Gbit/s | Short distance, Gigabit speed, quiet environment | UTP **Cat6** (Cat5e is fine too), **straight-through** cable |
| Modern access point in the storeroom, 70 m away, 10 Gbit/s in the future | 10 Gbit/s up to 100 m requires Cat6a | **Cat6a**, straight-through |
| Cable running next to the air compressors | A lot of electrical noise | **shielded** cable (e.g. F/UTP), correctly grounded |
| Two old switches without Auto-MDIX | Same family (MDI-X ↔ MDI-X) | **crossover** cable |

**The reasoning in brief:** speed and distance decide the category; the environment decides the shielding; the devices at the ends decide straight-through or crossover (if there is no Auto-MDIX).

<a id="ct-l09-01"></a>
**Your turn · CT-L09-01** · the faraway storeroom

Marta wants a PC at the far end of the storeroom. The provider's box, with its switch ports, is **120 m** away along the cable route, across the yard. The link must run at 1 Gbit/s. What do you suggest? Give at least two solutions and the drawback of each.

<details>
<summary>Solution</summary>

A single copper cable **will not do**: 120 m is over the 100 m limit, and no category goes further.

Possible solutions:

1. **An intermediate switch** partway along (for example, at the storeroom entrance), with two cable runs of less than 100 m each. Drawback: you need a protected spot with power, the switch is one more device that can fail, and copper crossing the yard can carry voltage surges from one building to the other (you will see this in L10).
2. **Optical fiber** between the office and the storeroom, with a switch in the storeroom. Fiber covers hundreds of meters or even kilometers and is not affected by electrical noise. Drawback: you need devices with the right ports and a little more skill. It is the topic of the next lesson.
3. **A dedicated wireless link** between the two buildings. Drawback: it depends on a clear line of sight, the weather, and interference.

A good answer recognizes the 100 m limit and suggests at least one solution that respects it.

</details>

---

<a id="l09_8"></a>
## 9.8 Explain it in your own words

<a id="e-l09-01"></a>
**Explain it in your own words · E-L09-01** · *open answer*

Explain to Marta, in 4–6 lines, why the shop server's crushed cable “half works” and what you are going to do about it. Use the words pairs, Gigabit, and 100 Mbit/s.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the cable has **4 pairs**, all of them needed for **Gigabit**, while **2** are enough for **100 Mbit/s**;
- says that, when a pair is damaged, the network cards can fall back to the lower speed;
- suggests **replacing the cable** and routing it where it cannot be crushed, then checking the speed again.

**Example:** “Inside the cable there are four pairs of wires. To run at Gigabit speed you need all four; to run at 100 Mbit/s, two are enough. The chair crushed the cable and damaged one of the pairs, so the PC and the provider's box agreed to run at 100, ten times slower. I'll replace the cable, run it along the wall, and then we'll check that it is back to Gigabit speed.”

</details>

---

<a id="l09_r2"></a>
## Summary

- On copper, bits are **changes in voltage**. Their enemies: **external interference** (EMI) and **crosstalk**.
- **Twisted pairs** with **differential** signaling cancel out most of the noise.
- **UTP** cable: 8 wires in **4 pairs** (orange, green, blue, brown). **Shielded** cables are for electrically noisy environments.
- Categories: **Cat5e** 1 Gbit/s; **Cat6** 1 Gbit/s (10 Gbit/s up to about 55 m); **Cat6a** 10 Gbit/s at 100 m.
- Limit for twisted-pair copper: **100 meters**.
- **T568B:** white-orange, orange, white-green, blue, white-blue, green, white-brown, brown. **T568A:** the same, with orange and green swapped.
- **MDI** (PC, router, server, AP) transmits on 1-2; **MDI-X** (switch) on 3-6. Same family → **crossover**; different families → **straight-through**. With **Auto-MDIX**, you rarely need to worry about it.
- **100BASE-TX** uses 2 pairs; **1000BASE-T** uses all 4: with a broken pair, the link may fall back to 100 Mbit/s.

---

<a id="l09_v"></a>
## 9.9 Lesson quiz

Ten questions; the last three review L06, L07, and L08. Note how sure you are of each answer, then check it in section 9.10.

<a id="v-l09-01"></a>
### V-L09-01 · single choice

Which category do you choose for a 10 Gbit/s link that is 90 m long?

- **A.** Cat5e
- **B.** Cat6
- **C.** Cat6a
- **D.** Any category, if the cable is shielded

<a id="v-l09-02"></a>
### V-L09-02 · put in order

Put the colors of the **T568A** sequence in order, from pin 1 to pin 8.

- **A.** orange
- **B.** blue
- **C.** white-green
- **D.** white-orange
- **E.** green
- **F.** white-blue

*(white-brown and brown are already on pins 7 and 8.)*

<a id="v-l09-03"></a>
### V-L09-03 · scenario

You connect an old router, whose port is already enabled, directly to the Ethernet port of an old PC with a straight-through cable. Neither device has Auto-MDIX, and the link does not come up. The cable is in good condition. What do you change, and why?

<a id="v-l09-04"></a>
### V-L09-04 · true or false, with reasons

“A top-quality Cat6a cable can carry a 1 Gbit/s link up to 150 meters.”

<a id="v-l09-05"></a>
### V-L09-05 · find the mistake

A coworker makes a cable to connect a PC to a switch, using T568A at one end and T568B at the other, “because they are both standard”. Without Auto-MDIX, what happens, and what was the mistake?

<a id="v-l09-06"></a>
### V-L09-06 · single choice

How many pairs of wires does 1000BASE-T use?

- **A.** 1
- **B.** 2
- **C.** 4
- **D.** 8

<a id="v-l09-07"></a>
### V-L09-07 · open answer

Explain in your own words why the receiver does not pick up external noise that hits a twisted pair.

<a id="v-l09-08"></a>
### V-L09-08 · review L08 · single choice

In a three-tier campus network, where are you most likely to find a 10 Gbit/s link over fiber or Cat6a, rather than a 1 Gbit/s one?

- **A.** Between the access switches and the office printers.
- **B.** Between the access switches and the distribution layer.
- **C.** Between a PC and its network wall jack.
- **D.** Between the IP phone and the PC.

<a id="v-l09-09"></a>
### V-L09-09 · review L07 · single choice

A badly fitted connector is a problem at which OSI layer?

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 7

<a id="v-l09-10"></a>
### V-L09-10 · review L06 · calculation

The shop server was running at 100 Mbit/s instead of 1 Gbit/s. Ideally, how long would it take to copy a 500 MB archive from it at each of the two speeds?

---

<a id="l09_s"></a>
## 9.10 Explained solutions

<a id="s-v-l09-01"></a>
### Solution V-L09-01

**Correct answer: C.**

- **A.** Cat5e is normally used at 1 Gbit/s (with specific devices it can go up to 2.5 or 5 Gbit/s), but it is not specified for 10 Gbit/s.
- **B.** Cat6 carries 10 Gbit/s only up to about 55 m.
- **C.** Correct: Cat6a carries 10 Gbit/s up to 100 m.
- **D.** Shielding protects against noise, but it does not change the category.

<a id="s-v-l09-02"></a>
### Solution V-L09-02

**Correct order: C, E, D, B, F, A**: white-green, green, white-orange, blue, white-blue, orange (then white-brown, brown). It is T568B with orange and green swapped.

<a id="s-v-l09-03"></a>
### Solution V-L09-03

You need a **crossover** cable (in Packet Tracer, *Copper Cross-Over*). The router and the PC are both **MDI**: they transmit on the same pins, and with a straight-through cable the transmit pins of one are connected to the transmit pins of the other. Follow this rule in Packet Tracer too, when you choose the cable by hand: with the wrong cable the link lights may stay red, although the behavior can depend on the version. With the automatic cable from L02 you do not have to choose: Packet Tracer uses the right one.

Watch out, though: the ports on a Cisco router are **shut down** by default. In Packet Tracer, on a router you have just added, the link lights stay red even with the right cable, until you turn the port on with the `no shutdown` command (you will learn it in L35).

<a id="s-v-l09-04"></a>
### Solution V-L09-04

**False.** No category carries Ethernet over twisted-pair copper beyond **100 m**, not even at lower speeds. A better category allows higher speeds, not longer distances. In fact, at the highest speeds the distance can be shorter: Cat8 at 25 and 40 Gbit/s stops at 30 m.

<a id="s-v-l09-05"></a>
### Solution V-L09-05

Your coworker made a **crossover** cable (A at one end, B at the other) to connect devices from **different families** (PC: MDI, switch: MDI-X), which need a **straight-through** cable. Without Auto-MDIX the link does not work: the switch (MDI-X) has already “swapped” transmit and receive internally; the crossover cable swaps them a second time, so what the PC transmits arrives on the pins where the switch transmits too. The mistake: both sequences are standard, but in a straight-through cable you must use **the same one** at both ends.

<a id="s-v-l09-06"></a>
### Solution V-L09-06

**Correct answer: C.**

- **A.** None of the common Ethernet standards over UTP uses a single pair.
- **B.** 10BASE-T and 100BASE-TX are the ones that use 2 pairs.
- **C.** Correct: all 4.
- **D.** 8 is the number of **wires**, not of pairs.

<a id="s-v-l09-07"></a>
### Solution V-L09-07

The two wires in the pair carry the signal and its **inverted copy**. Thanks to the twisting, the noise hits **both in the same way**. The receiver looks only at the **difference** between the two wires: the signal (opposite on the two wires) gets stronger, and the noise (the same on both) cancels out. A good answer mentions the difference and the equal exposure of the two wires.

<a id="s-v-l09-08"></a>
### Solution V-L09-08

**Correct answer: B.**

- **A.** A printer does not need 10 Gbit/s.
- **B.** Correct: the traffic of all the users on the access switch passes through there.
- **C.** A single PC normally runs at 1 Gbit/s.
- **D.** This link carries the traffic of just one PC, so Gigabit is plenty. The phone itself needs very little bandwidth.

Reread [8.5 in L08](L08_dispositivi_e_topologie.md#l08_5).

<a id="s-v-l09-09"></a>
### Solution V-L09-09

**Correct answer: A.**

- **A.** Correct: it is a physical problem, Layer 1.
- **B.** Layer 2 is about frames and MAC addresses.
- **C.** Layer 3 is about IP and routes.
- **D.** Layer 7 is about applications.

Reread [7.5 in L07](L07_protocolli_e_livelli.md#l07_5).

<a id="s-v-l09-10"></a>
### Solution V-L09-10

500 MB × 8 = 4,000 Mbit.

- At **100 Mbit/s**: 4,000 ÷ 100 = **40 seconds**.
- At **1 Gbit/s**: 4,000 ÷ 1,000 = **4 seconds**.

Ten times as long: that is why anyone using the shop software could feel the effect of the crushed cable. Reread [6.6 in L06](L06_velocita_e_misure.md#l06_6).

---

<a id="l09_k"></a>
## 9.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L09-01 | Why are the wires twisted in pairs? | Differential signaling + twisting cancel out external interference and crosstalk |
| K-L09-02 | Maximum length of twisted-pair copper? | 100 m |
| K-L09-03 | Cat5e, Cat6, Cat6a: speeds? | 1 Gbit/s; 1 Gbit/s (10 up to about 55 m); 10 Gbit/s at 100 m |
| K-L09-04 | The T568B sequence? | white-orange, orange, white-green, blue, white-blue, green, white-brown, brown |
| K-L09-05 | Difference between T568A and T568B? | The orange and green pairs are swapped |
| K-L09-06 | When do you need a crossover cable (without Auto-MDIX)? | Between devices from the same family: switch–switch, PC–PC, router–router, PC–router |
| K-L09-07 | What does Auto-MDIX do? | The port adapts transmit and receive to the cable by itself |
| K-L09-08 | Pairs used by 100BASE-TX and 1000BASE-T? | 2; 4 |

---

<a id="l09_f"></a>
## Lesson sources

- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*: clauses 25 (100BASE-TX), 40 (1000BASE-T), 55 (10GBASE-T), Auto-MDIX, maximum length of 100 m.
- ANSI/TIA-568.2-D, *Balanced Twisted-Pair Telecommunications Cabling and Components Standard*, 2018 (replaced in 2024 by ANSI/TIA-568.2-E): categories, T568A and T568B sequences.
- Cisco, *Cisco URWB FM3200 Base*, user manual: T568A and T568B sequences, pin by pin. <https://www.cisco.com/c/dam/en/us/td/docs/wireless/ultra-reliable-wireless-backhaul/outdoor-devices/cisco-urwb-fm3200-base-usermanual.pdf>.
- Texas Instruments, *DP83867IR/CR*, datasheet SNLS484, *Speed optimization* (*link downshift*): fallback from 1 Gbit/s to 100 Mbit/s. <https://www.ti.com/document-viewer/lit/html/SNLS484J/GUID-D620BDEB-08CB-40F0-ACCE-CEEE3FAFA4EB>.
- Cisco Networking Academy, Packet Tracer online help, *Connections / Links*: copper cable types and examples of use. The page is based on OSI layers and does not mention the PC–router case: for that, use the MDI/MDI-X rule in 9.5. <https://tutorials.ptnetacad.net/help/default/connectionsLinks.htm>.
- Cisco, official exam topics for 200-301 v2.0: objective 1.1.

The “fallback” to 100 Mbit/s when a pair is damaged is a feature of several models of network card, not a requirement of the standard: another device might simply fail to connect.

---

[← Lesson 8 · Devices and topologies](L08_dispositivi_e_topologie.md) · [Contents](../README.md#contents) · [Lesson 10 · Fiber and transceivers →](L10_fibra_e_moduli.md)
