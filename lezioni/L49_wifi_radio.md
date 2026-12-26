<a id="l49"></a>
# Lesson 49 · Radio waves and Wi-Fi

*Part VII · Without wires*

| | |
| --- | --- |
| **Time** | About two and a quarter hours. The natural place for a break is after section 49.4. |
| **You need** | A notebook, a calculator, and your own phone or laptop with Wi-Fi. For the activity in 49.10, Packet Tracer. |
| **Before this lesson** | [L06 Speed and units](L06_velocita_e_misure.md) (nominal and real speed), [L11 Ethernet: the frame and the MAC address](L11_ethernet_frame_mac.md) (MAC addresses), and [L12 How a switch learns and forwards](L12_switch.md) (hubs and collisions). |
| **CCNA v2.0 exam** | 1.5.a choosing bands and channels; 1.5.b radio frequency (RF) characteristics; 1.5.d causes of interference. |

**By the end of this lesson, you will be able to:**

1. explain what **frequency** and **wavelength** are, and what happens to a radio wave between the access point and the client (**attenuation**, **absorption**, **reflection**);
2. convert between **milliwatts** and **dBm** with the rule of 3 and 10, and read **RSSI** and **SNR**;
3. describe the **2.4**, **5**, and **6 GHz** bands and choose **channels** that do not overlap;
4. tell **SSID**, **BSSID**, **BSS**, and **ESS** apart, and explain how Wi-Fi decides who gets to talk (**CSMA/CA**);
5. match the **802.11** standards with their commercial names (**Wi-Fi 4, 5, 6, 6E, 7**);
6. recognize the **causes of interference** and propose a channel plan for a small building.

---

<a id="l49_1"></a>
## 49.1 Today's problem: the Wi-Fi that doesn't reach the storeroom

The garage's new network works: VLANs, router, DHCP, DNS, everything is in place. Only one piece is missing, and everybody notices it because it is **not** there: the Wi-Fi.

The old Wi-Fi of the provider's box has been off since migration Saturday (L37). The phones use the mobile network, and for the tablets the technician left a small temporary access point in the office, on 2.4 GHz. It is plugged into an **access** port in VLAN 20, so for now **all** the tablets, even the mechanics', end up on the STOREROOM network. It is a stopgap that will last until the real Wi-Fi network arrives (L50 and L51). It is also a single access point, and Giorgio has been complaining about it for months: the storeroom tablet works well near the door, but it loses the signal at the back, behind the shelves of spare parts. And there is something strange that nobody can explain: around noon the tablet loses its connection **even near the door**, for a few minutes, and then everything goes back to normal.

Marta has decided: Wi-Fi throughout the garage, for the employees and for the customers in the waiting room. The technician already has three access points on the bench (AP1, AP2, AP3). Before mounting them on the ceiling, though, the technician suggests that you do what every professional does: a **site survey**. You switch on a test AP in the office and walk around with the laptop, measuring the signal room by room.

> “But can't we just buy a more powerful access point and put it in the middle?” asks Marta.

By the end of the lesson you will be able to answer her with numbers.

<a id="l49_p"></a>
### Take a guess

<a id="p-l49-01"></a>
**Take a guess · P-L49-01** · *prediction*

Giorgio's tablet, on 2.4 GHz, loses its connection around noon, even near the storeroom door. Next to the door is the employees' kitchen corner. What is the most likely cause?

- **A.** At noon too many tablets connect at once.
- **B.** The microwave oven in the kitchen corner.
- **C.** The DHCP server runs out of addresses at lunchtime.
- **D.** The access point restarts every day at noon.

<a id="p-l49-02"></a>
**Take a guess · P-L49-02** · *prediction*

In Europe the 2.4 GHz band offers **13 channels**. According to the rule used on the exam and in practice, how many Wi-Fi networks in the same place can transmit on channels that **do not overlap**?

- **A.** 13, one per channel.
- **B.** Only 1.
- **C.** 3.
- **D.** 6.

The answers will come in sections 49.5 and 49.9.

<a id="l49_r"></a>
### What you need to know already

<a id="r-l49-01"></a>
**Quick check · R-L49-01**

The box of an access point says “up to 1200 Mbit/s”. Why do you measure much less on your laptop in another room?

<details>
<summary>Feedback</summary>

Because that is the **nominal speed**, the theoretical maximum. The real **throughput** is always lower: headers, a shared medium and, for Wi-Fi, distance, walls, and interference. Reread [6.7 in L06](L06_velocita_e_misure.md#l06_7).

</details>

<a id="r-l49-02"></a>
**Quick check · R-L49-02**

On a hub, how many devices can transmit at the same time without causing trouble? What do we call the way of working in which devices take turns to talk?

<details>
<summary>Feedback</summary>

**Only one**: if two transmit together, the signals mix, and that is a **collision**. Taking turns, never talking at the same time, is **half duplex**. Reread [12.5 in L12](L12_switch.md#l12_5). As you will see, Wi-Fi works in a very similar way.

</details>

<a id="r-l49-03"></a>
**Quick check · R-L49-03**

Is the MAC address `3e:91:c2:57:08:1d` of Marta's phone universal or locally administered? Why does a phone use a MAC address like this on Wi-Fi?

<details>
<summary>Feedback</summary>

**Local**: the second digit is `e`, so the U/L bit is 1. It is a **randomized MAC address**, which the phone uses on Wi-Fi to protect its owner's privacy. Reread [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

</details>

---

<a id="l49_2"></a>
## 49.2 Waves: frequency and wavelength

Throw a stone into a pond: circles spread out from the point where it falls. Wi-Fi does something similar with an **electromagnetic** wave, which belongs to the same family as light but is invisible. The access point's antenna produces it by making an electric current swing back and forth, a huge number of times per second, and the wave spreads out through space.

Two numbers describe every wave.

- **Frequency**: how many complete oscillations the wave makes in one second. It is measured in **hertz** (Hz): 1 Hz is one oscillation per second. Wi-Fi uses frequencies of **billions** of hertz, or **gigahertz** (GHz): 2.4 GHz is 2,400,000,000 oscillations per second.
- **Wavelength**: the distance between two consecutive crests, like the distance between two circles in the pond.

The two are linked. The wave travels at the speed of light, about 300,000 km per second. If it makes more oscillations in one second, each oscillation has to take up **less space**. The rule is a division:

**wavelength = speed of light ÷ frequency**

<a id="t-l49-01"></a>
**Table 49.1 · T-L49-01** · the Wi-Fi bands and their wavelengths

| Band | Frequency | Wavelength (approx.) |
| --- | --- | --- |
| 2.4 GHz | 2,400–2,483.5 MHz | **12.5 cm** |
| 5 GHz | 5,150–5,725 MHz in Europe | **6 cm** |
| 6 GHz | from 5,945 MHz up | **5 cm** |

The calculation for 2.4 GHz: 300,000,000 m/s ÷ 2,400,000,000 Hz = 0.125 m, which is 12.5 cm. Try 5 GHz yourself: you should get 6 cm.

Why does this matter to you? Because of a practical consequence: **at the same power, higher frequencies do not reach as far** and get through obstacles less well. Client antennas are small and collect less energy from a shorter wave, and walls and bodies weaken it more. In a building, all other things being equal, 5 GHz coverage is smaller than 2.4 GHz coverage, and 6 GHz coverage is a little smaller still.

<a id="f-l49-01"></a>
**Figure 49.1**

![Two waves compared: the 2.4 GHz wave has crests 12.5 centimeters apart, the 5 GHz wave has crests 6 centimeters apart. A higher frequency means a shorter wavelength.](../figure/L49/F-L49-01.svg)

Frequency and wavelength: the more oscillations per second, the closer together the crests.

<a id="q-l49-01"></a>
**Stop and try · Q-L49-01** · *single choice*

An access point transmits with the same power on 2.4 GHz and on 5 GHz. At the back of the storeroom, behind two walls, which network do you expect to receive better?

- **A.** The 2.4 GHz one, because at a lower frequency the wave reaches farther and gets through obstacles better.
- **B.** The 5 GHz one, because it is faster.
- **C.** Both the same: the power is the same.
- **D.** The 5 GHz one, because it has the shorter wavelength.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct.
- **B.** Maximum speed has nothing to do with range. If anything, the 5 GHz signal arrives weaker.
- **C.** The power at the start is the same, but the 5 GHz wave loses more along the way.
- **D.** The shorter wavelength is exactly why 5 GHz does **not** reach as far.

</details>

---

<a id="l49_3"></a>
## 49.3 What happens to the wave along the way

Between the access point's antenna and the one in Giorgio's tablet, the wave meets air, walls, shelves, and people. Each of them takes something away from it or changes its path. These behaviors are the **RF characteristics** that the exam expects you to know.

- **Attenuation with distance** (*free space path loss*). Even in a vacuum, the wave spreads out like the circles in the pond: the same energy is shared over a larger and larger surface. **When the distance doubles, the received signal drops to a quarter.**
- **Absorption**. Some materials turn part of the wave into a little heat: above all water, and therefore human bodies, plants, and damp concrete too. It is the same principle as a microwave oven, which works at around 2.45 GHz.
- **Reflection**. Metal surfaces make the wave bounce, as a mirror does with light: metal shelves, fire doors, cabinets, a car lift. Behind a metal obstacle there is a **shadow** area.
- **Multipath**. Because of reflections, several copies of the same signal reach the client, each with a slightly different delay. Modern network cards can take advantage of them, but the copies can also combine badly and weaken the signal.
- **Refraction**, **diffraction**, and **scattering**. The wave bends when it passes from one material to another (glass, hot and cold air), goes around corners, and scatters off uneven surfaces, such as a pile of wheel rims.

<a id="t-l49-02"></a>
**Table 49.2 · T-L49-02** · how much obstacles weaken the signal (approximate values at 2.4 GHz)

| Obstacle | Typical loss | Main effect |
| --- | --- | --- |
| Drywall partition | about 3 dB | slight absorption |
| Ordinary glass | about 2–3 dB | slight |
| Brick wall | about 6–10 dB | absorption |
| Reinforced concrete wall | 10–20 dB and more | absorption and reflection |
| Metal shelves full of goods | very high, shadow behind it | reflection |
| People, plants, water | a few dB, varies | absorption |

What does “dB” mean? You will see in a moment, in 49.4: for now, read it as “how much is lost”. The values are only a guide: they change with thickness, humidity, and frequency (at 5 GHz you usually lose more).

<a id="f-l49-02"></a>
**Figure 49.2**

![Floor plan of the garage with a test access point in the office. The signal is strong in the office, gets weaker in the hallway past the wall, and becomes very weak at the back of the storeroom, behind the metal shelves that reflect it.](../figure/L49/F-L49-02.svg)

The site survey at the garage: distance, walls, and metal shelves all weaken the signal of the test AP.

<a id="q-l49-02"></a>
**Stop and try · Q-L49-02** · *matching*

Match each situation with the phenomenon.

| Situation | Phenomenon |
| --- | --- |
| 1. Behind the metal shelves the signal disappears | a. Absorption |
| 2. When the waiting room is full of customers, the signal drops | b. Attenuation with distance |
| 3. As you walk away from the AP in an empty warehouse, the signal drops | c. Reflection |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–b.** Metal reflects and leaves a shadow; bodies, which are mostly water, absorb; in the empty warehouse only distance is left.

</details>

---

<a id="l49_4"></a>
## 49.4 Measuring the signal: milliwatts, dBm, RSSI, and SNR

An access point transmits with a power of a few tens of **milliwatts** (mW). In Europe, 100 mW is the maximum allowed at 2.4 GHz, and this includes the **gain** of the antenna, which is how much the antenna concentrates the wave in certain directions (the total is called **EIRP**). The antennas of ceiling-mounted APs are usually **omnidirectional**: they spread the signal all around. **Directional** antennas concentrate it in one direction, for example along a hallway. But the power that reaches Giorgio's tablet is tiny: for example, 0.0000001 mW. Writing numbers like this is awkward, and it is easy to get a zero wrong.

That is why we use **decibels** (dB), which turn **multiplications** into **additions**. You do not need any other math: two rules are enough.

- **+3 dB = double the power**; −3 dB = half the power.
- **+10 dB = power times 10**; −10 dB = power divided by 10.

**dBm** are decibels relative to **1 milliwatt**: **0 dBm = 1 mW**. From there you go up and down with the two rules.

<a id="t-l49-03"></a>
**Table 49.3 · T-L49-03** · milliwatts and dBm

| Power | dBm | How you get there |
| --- | --- | --- |
| 1 W = 1000 mW | 30 dBm | 1 mW × 10 × 10 × 10 |
| 200 mW | 23 dBm | 100 mW × 2 |
| 100 mW | 20 dBm | 1 mW × 10 × 10 |
| 50 mW | 17 dBm | 100 mW ÷ 2 |
| 25 mW | 14 dBm | 50 mW ÷ 2 |
| 10 mW | 10 dBm | 1 mW × 10 |
| 2 mW | 3 dBm | 1 mW × 2 |
| 1 mW | **0 dBm** | the reference |
| 0.001 mW (one millionth of a watt) | −30 dBm | 1 mW ÷ 10 ÷ 10 ÷ 10 |
| 0.000001 mW | −60 dBm | ÷ 10 six times |
| 0.0000001 mW | −70 dBm | ÷ 10 seven times |

The values that use the rule of 3 are rounded: 2 mW is 3.01 dBm, 50 mW is 16.99 dBm. In everyday work the difference does not matter.

> **Common mistake · Thinking that −70 is “just a little less” than −60.** These are negative numbers on a scale that multiplies: −70 dBm is a signal **ten times weaker** than −60 dBm, and −80 dBm is a hundred times weaker. The closer the number is to zero, the stronger the signal.

<a id="es-l49-01"></a>
**Worked example · ES-L49-01** · from the ceiling to the tablet

The test AP transmits at **20 dBm** (100 mW). At the back of the storeroom the laptop receives **−84 dBm**. How much was lost along the way?

1. With dBm you only need a subtraction: 20 − (−84) = 20 + 84 = **104 dB** of loss.
2. What does that mean? Every 10 dB is a “÷ 10”: 100 dB is ten divisions by 10, so the power is divided by **10,000,000,000** (ten billion). The remaining 4 dB are worth a little more than one more halving.
3. Compare this with the middle of the storeroom, where you receive **−74 dBm**: 10 dB more, which means a signal **10 times stronger** than the one at the back.

**The reasoning in brief:** with dBm, you **subtract** losses and **add** gains; every 3 dB the power doubles or halves, every 10 dB it is multiplied or divided by 10.

**RSSI.** The power that the client receives is called **RSSI** (*Received Signal Strength Indicator*). Strictly speaking, it is an index that each manufacturer calculates in its own way; in practice, programs show it in **dBm**, always as a negative number. Some systems show it as a **percentage** or as bars: handy, but you cannot compare the values of different devices.

**Noise and SNR.** Even when nobody is transmitting, the antenna picks up a background hiss: the **noise floor**, usually between −90 and −100 dBm. What matters is not the signal alone, but **how far it is above the noise**. This is the **signal-to-noise ratio** (**SNR**), and with dB it is a simple subtraction:

**SNR (dB) = signal (dBm) − noise (dBm)**

Example: signal −67 dBm, noise −92 dBm → SNR = −67 − (−92) = **25 dB**. Think of a conversation in a busy café: what counts is how much your friend's voice rises above the din, not just how loud it is.

<a id="t-l49-04"></a>
**Table 49.4 · T-L49-04** · how to read RSSI and SNR (reference values)

| RSSI | Rating | SNR | Rating |
| --- | --- | --- | --- |
| from −30 to −50 dBm | excellent | over 40 dB | excellent |
| down to **−67 dBm** | good, even for voice and video | **25 dB** or more | good, even for voice and video |
| down to −70 dBm | enough for browsing and email | 15–25 dB | enough for data |
| −80 dBm | poor: slow, drops | below 15 dB | poor |
| −90 dBm | almost unusable | below 10 dB | unusable |

The thresholds **−67 dBm** and **25 dB** are the ones that Cisco recommends in its design guides for voice and video: remember them.

<a id="t-l49-05"></a>
**Table 49.5 · T-L49-05** · the site survey at the garage (test AP in the office, 2.4 GHz and 5 GHz)

| Measurement point | 2.4 GHz | 5 GHz | Noise at 2.4 GHz |
| --- | --- | --- | --- |
| Office, 3 m from the AP | −42 dBm | −48 dBm | −95 dBm |
| Hallway, past the brick wall | −63 dBm | −71 dBm | −95 dBm |
| Middle of the storeroom | −74 dBm | −83 dBm | −95 dBm |
| Back of the storeroom, behind the shelves | −84 dBm | −90 dBm | −95 dBm |
| Storeroom door, at noon | −61 dBm | −69 dBm | **−70 dBm** |

<a id="cg-l49-01"></a>
**Guided case · CG-L49-01** · reading the site survey

Use T-L49-04 and T-L49-05. Fill in the blanks.

1. At the back of the storeroom, at 2.4 GHz: SNR = −84 − (**____**) = **____** dB. Rating: **____**.
2. In the middle of the storeroom, the 5 GHz signal is **____** dB weaker than the 2.4 GHz one: about **____** times weaker.
3. At the storeroom door at noon the 2.4 GHz signal is good (−61 dBm), but the SNR is −61 − (−70) = **____** dB. The problem is not the signal, it is the **____**.

<details>
<summary>Feedback</summary>

1. SNR = −84 − (**−95**) = **11** dB. Rating: **poor** (below 15 dB). Now it is clear why the tablet loses its connection.
2. −74 versus −83: **9** dB less. 9 dB is 3 + 3 + 3, which means three halvings: about **8** times weaker.
3. SNR = **9** dB: unusable. The problem is the **noise**, which has gone up from −95 to −70 dBm. At noon, something is “shouting” on the same band: we will come back to it in 49.9.

</details>

> **Break.** If you need one, stop here. When you come back, answer these out loud: how many mW is 20 dBm? With a signal of −72 dBm and noise of −94 dBm, what is the SNR?

---

<a id="l49_5"></a>
## 49.5 Bands and channels

A **band** is a range of frequencies that the law sets aside for a certain use. Wi-Fi uses **unlicensed** bands: anyone can transmit without asking for permission, as long as they respect the power limits. The price is that you share them with your neighbors, with Bluetooth, and with the microwave oven. Inside each band, the space is divided into **channels**: slices of frequencies on which a network works.

### The 2.4 GHz band

It runs from 2,400 to 2,483.5 MHz: just 83.5 MHz. In Europe it is divided into **13 channels** (11 in the United States; channel 14 concerns only Japan, with special rules). Here is the tricky part: the **centers** of the channels are **5 MHz** apart (channel 1 = 2,412 MHz, channel 2 = 2,417, … channel 13 = 2,472), but each network occupies a slice **20 MHz** wide (22 MHz with the old 802.11b). So a channel overlaps its **four neighbors** on each side (with 20 MHz slices, the fourth one barely touches it).

Let's do the math with the 22 MHz of 802.11b:

- channel **1**: from 2,401 to 2,423 MHz;
- channel **6**: from 2,426 to 2,448 MHz;
- channel **11**: from 2,451 to 2,473 MHz.

A few MHz stay free between one and the next: **1, 6, and 11 do not overlap**. Channel 3, on the other hand (2,411–2,433), gets in the way of both 1 and 6.

Here is the answer to **P-L49-02**: it is **C**, three. Not 13 (**A**): thirteen networks on thirteen channels would almost all overlap. Not just one (**B**): there is enough space for three separate slices. Not 6 (**D**): six 20 MHz slices do not fit into 83.5 MHz.

> **Under the hood · And in Europe, with 13 channels?** With 13 channels there would be room for other combinations. For example, **1, 7, 13** do not overlap even at 22 MHz, and **1, 5, 9, 13** fit if everyone uses 20 MHz channels (802.11g and later): these are four slices that touch, with no margin. So why is **1, 6, 11** recommended in Europe too? For three practical reasons. **First:** the neighbors' networks almost all use 1, 6, and 11. If you choose 9, you partly overlap **two** of them (6 and 11); if you choose 5, three quarters of your channel overlaps 6 and you sit right against 1, with no margin. In both cases it is worse than sharing a channel cleanly with just one network. **Second:** some devices, set up for the American market, do not see channels 12 and 13: for them, a network on 13 does not exist. **Third:** 20 MHz slices do not have perfectly sharp edges; with no margin, a little energy spills into the neighboring channel. So the rule to remember for the exam and for work is **1, 6, 11**, knowing that in an isolated and controlled environment a four-channel plan is technically possible.

<a id="f-l49-03"></a>
**Figure 49.3**

![The 2.4 GHz band with 13 channels whose centers are 5 MHz apart. Each channel is about 20–22 MHz wide, so it overlaps its neighbors. Channels 1, 6, and 11 are highlighted: they are the three in the recommended plan and do not overlap each other.](../figure/L49/F-L49-03.svg)

The 13 channels of the 2.4 GHz band: centers 5 MHz apart, slices 20–22 MHz wide. With the recommended plan, 1, 6, and 11, the three networks stay separate.

### The 5 and 6 GHz bands

At **5 GHz** the channels are numbered so that each 20 MHz channel does **not** overlap its neighbors: 36, 40, 44, 48, then 52–64, then 100–140 (the center of channel n is at 5,000 + 5 × n MHz: channel 36 is at 5,180 MHz). In Europe there are about **19** channels of 20 MHz; the exact number depends on the country (in the United States, channels 149 and up are used too). The limits are different as well: in Europe channels 36 to 64 are meant for **indoor** use, up to 200 mW; channels 100 to 140 can also be used **outdoors**, with more power. On many channels (52 to 140 in Europe) the access point has to listen for **radar** (weather, airports, ships) and, if it hears any, change channel: this is **DFS** (*Dynamic Frequency Selection*). For a client, it means a brief interruption now and then.

At **6 GHz** there is new space, used only by the most recent devices (Wi-Fi 6E and 7). In Europe the lower part is open today, from 5,945 to 6,425 MHz: **24 channels** of 20 MHz. In the United States the band goes up to 7,125 MHz (59 channels of 20 MHz). The future of the upper part in Europe is **still under discussion**, between Wi-Fi and mobile networks: this can change, so check it when you read this. At 6 GHz, ordinary APs in Europe may be used only **indoors**, at reduced power (200 mW); outdoors, only very low power devices (25 mW) are allowed. At 6 GHz only the most modern security is allowed: WPA3 or, for networks without a password, Enhanced Open (L51).

### Channel width

You can **join** several 20 MHz channels into a single one of **40, 80, 160** and, with Wi-Fi 7 at 6 GHz, **320 MHz**. A wider channel is like a highway with more lanes: it carries more data. But the total number of lanes does not change: if you use them all yourself, fewer are left for the other APs.

<a id="t-l49-06"></a>
**Table 49.6 · T-L49-06** · the three bands compared

| | 2.4 GHz | 5 GHz | 6 GHz |
| --- | --- | --- | --- |
| 20 MHz channels (Europe) | 13, but only **3** separate ones in the recommended plan (1, 6, 11) | about 19, all separate | 24 (lower part) |
| Range and obstacles | **best** | medium | the shortest range |
| Crowding | very high (neighbors, Bluetooth, microwave ovens) | medium | low |
| Recommended width in an office | **20 MHz** | 20 or 40 MHz | up to 80–160 MHz |
| Who uses it | all kinds of devices, including old ones and “smart” objects | almost all recent devices | only Wi-Fi 6E and Wi-Fi 7 |

> **On the exam.** Three facts to know by heart: at 2.4 GHz the channels that do not overlap are **1, 6, 11**; at 5 GHz the 20 MHz channels do **not** overlap, and there are many more of them; at 2.4 GHz you use **20 MHz** channels, because a 40 MHz channel would take up almost half of the band.

<a id="q-l49-03"></a>
**Stop and try · Q-L49-03** · *single choice*

You have three access points close to each other, all on 2.4 GHz with 20 MHz channels. Which channel plan do you choose?

- **A.** 1, 2, 3
- **B.** 3, 8, 13
- **C.** 6, 6, 6
- **D.** 1, 6, 11

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** Consecutive channels: they overlap almost completely. This is the worst plan.
- **B.** They would be separate from each other, but 3 and 8 partly overlap the neighbors' networks on 1, 6, and 11, and 13 is invisible to devices set up for the United States.
- **C.** Three APs on the same channel share the transmission time: they hear each other and wait their turn, as if they were all in one crowded room.
- **D.** Correct: three separate channels, the same ones the neighbors use, and visible to every device.

</details>

---

<a id="l49_6"></a>
## 49.6 Who talks to whom: SSID, BSSID, BSS, and ESS

When you open the list of networks on your phone, you see **names**. Behind each name there are a few precise ideas.

- **SSID** (*Service Set Identifier*): the **name** of the network, chosen by whoever configures it, at most 32 bytes long. For the garage they will be `Rossi-Staff` and `Rossi-Customers`. An access point can transmit **several SSIDs** at the same time.
- **BSS** (*Basic Service Set*): one access point with the clients **associated** with it. To *associate* means to “attach” to an AP: after association, the client sends and receives everything through that AP. The area where the AP's signal is usable is called the **BSA** (*Basic Service Area*), or simply the **cell**.
- **BSSID**: the identifier of a BSS. It is a **MAC address** of the AP, the one of its radio (L11). Each radio uses a different BSSID for each SSID it transmits, usually with only the last digits changing. This way the client knows **which AP** it is associated with, and on which band.
- **ESS** (*Extended Service Set*): several APs that transmit **the same SSID**, connected to each other by the wired network (the *distribution system*, that is, switches and cables). For the user it is a single network; as the user moves around, the client passes from one AP to another: this is **roaming**.

There is also a mode without an access point, in which devices talk directly to each other (**IBSS**, *ad hoc*): it is not used much today, but you will find it in books and on the exam.

<a id="f-l49-04"></a>
**Figure 49.4**

![Three access points, each with its own cell and BSSID, transmit the same SSID on different channels, 1, 6, and 11. They are connected to the same switch and together they form an ESS.](../figure/L49/F-L49-04.svg)

Three BSSs form one ESS: the same SSID on three APs, each with its own BSSID and its own channel, connected by the wired network.

<a id="q-l49-04"></a>
**Stop and try · Q-L49-04** · *single choice*

On your laptop you see two networks: `Rossi-Staff` with BSSID `…:4e:21:a1` and `Rossi-Customers` with BSSID `…:4e:21:a2`. What is the most likely explanation?

- **A.** They are two different access points.
- **B.** The two networks form an ESS.
- **C.** It is a single AP transmitting two SSIDs, each with its own BSSID.
- **D.** There is a MAC address conflict.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Almost identical BSSIDs that differ in the last digit are the typical sign of **one** radio with several SSIDs.
- **B.** An ESS is made of several APs with the **same** SSID; here the SSIDs are different.
- **C.** Correct.
- **D.** The MAC addresses are different: there is no conflict.

</details>

---

<a id="l49_7"></a>
## 49.7 One at a time: CSMA/CA

Remember the hub from L12? One shared wire, one device at a time, and collisions when two of them talk together. Wi-Fi is in a very similar situation: **all the devices on a channel share the same “wire”, the air**. On top of that, a radio cannot listen while it transmits: its own voice drowns out the others, so it **does not notice** a collision while it is happening. Wi-Fi is always **half duplex**.

Instead of detecting collisions as old Ethernet did (CSMA/CD), Wi-Fi tries to **avoid** them: this is **CSMA/CA** (*Carrier Sense Multiple Access with Collision Avoidance*). It works like this:

1. **Listen.** Before transmitting, the device checks whether the channel is free (*carrier sense*). If someone is talking, it waits.
2. **Wait a fixed time, then a random time.** When the channel becomes free, the device waits a short fixed interval and then a **random** number of small intervals (*backoff*). The random part keeps the devices from all starting together as soon as the channel is free.
3. **Transmit** the frame.
4. **Wait for the confirmation.** A device that receives a frame addressed to it replies immediately with an **ACK**. If the ACK does not arrive, the sender assumes there was a collision or a disturbance and **retransmits**, with a longer random wait.

A classic problem is the **hidden node**: two clients far from each other, on opposite sides of the AP, cannot hear each other. Each one thinks the channel is free, they transmit together, and the AP receives a jumble. One defense is the **RTS/CTS** exchange (*Request to Send / Clear to Send*): the client asks to speak, and the AP says yes out loud, so everyone knows that the channel is busy.

<a id="f-l49-05"></a>
**Figure 49.5**

![Timeline of two clients and one access point. When the channel becomes free, the two clients wait a random time; the one with the shorter wait transmits and receives an ACK from the AP, the other waits and transmits right after.](../figure/L49/F-L49-05.svg)

CSMA/CA: listen, wait a random time, transmit, receive the ACK. Whoever loses the race waits for the next turn.

Two practical consequences:

- **Airtime is shared.** If one client on a channel talks slowly (because it is far away and uses a low speed), it occupies the air for longer and **slows everyone down**. That is why a single device with a weak signal can make the network worse for a whole room.
- **On weak or disturbed Wi-Fi, response times jump around.** Lost frames, waits, retransmissions: this is the ping “from 1 to 310 ms” in the case from L21, which pointed straight at the Wi-Fi. Now you know why.

<a id="q-l49-05"></a>
**Stop and try · Q-L49-05** · *put in order*

Put the steps of a CSMA/CA transmission in order.

- **A.** The sender transmits the frame.
- **B.** The sender checks that the channel is free.
- **C.** The recipient replies with an ACK.
- **D.** The sender waits a random time.

<details>
<summary>Feedback</summary>

**Correct order: B, D, A, C.** First you listen, then you wait a random time, then you transmit; the confirmation completes the exchange. Without an ACK, the sender retransmits.

</details>

---

<a id="l49_8"></a>
## 49.8 The 802.11 standards and the Wi-Fi names

Wi-Fi is described by the **IEEE 802.11** family of standards (L07). Each new version has one or two letters after the number. Since 2018 the **Wi-Fi Alliance**, the group of manufacturers that certifies devices, has also used simpler names: **Wi-Fi 4, 5, 6, 6E, 7**.

<a id="t-l49-07"></a>
**Table 49.7 · T-L49-07** · the main standards

| IEEE standard | Commercial name | Year | Bands | Theoretical maximum speed |
| --- | --- | --- | --- | --- |
| 802.11 | — | 1997 | 2.4 GHz | 2 Mbit/s |
| 802.11b | — | 1999 | 2.4 GHz | 11 Mbit/s |
| 802.11a | — | 1999 | 5 GHz | 54 Mbit/s |
| 802.11g | — | 2003 | 2.4 GHz | 54 Mbit/s |
| 802.11n | **Wi-Fi 4** | 2009 | 2.4 and 5 GHz | 600 Mbit/s |
| 802.11ac | **Wi-Fi 5** | 2013 | 5 GHz | about 6.9 Gbit/s |
| 802.11ax | **Wi-Fi 6** | certification from 2019, standard in 2021 | 2.4 and 5 GHz | about 9.6 Gbit/s |
| 802.11ax at 6 GHz | **Wi-Fi 6E** | certification from 2021 | 6 GHz (in addition to 2.4 and 5) | about 9.6 Gbit/s |
| 802.11be | **Wi-Fi 7** | certification from 2024, standard approved in 2024 and published in 2025 | 2.4, 5, and 6 GHz | about 46 Gbit/s (calculated with 16 radio streams: real products stop far short of this) |

The maximum speeds are **theoretical** values, obtained with all the antennas, the widest channels, and a perfect signal. Marta's laptop, with two antennas and an 80 MHz channel, does not even come close: as in L06, real speed is another matter.

What each generation brings, in brief: **Wi-Fi 4**, several antennas transmitting together (MIMO) and 40 MHz channels; **Wi-Fi 5**, wider channels, only at 5 GHz; **Wi-Fi 6**, better efficiency when there are many clients (the AP divides a channel among several clients at the same instant, with OFDMA) and battery savings; **Wi-Fi 6E**, the 6 GHz band; **Wi-Fi 7**, 320 MHz channels and the ability to use several bands together (*Multi-Link Operation*). The successor, 802.11bn, is in the works: check how far it has come when you read this.

> **On the exam.** Be able to match standard, name, and band: **802.11n = Wi-Fi 4** (2.4 and 5), **802.11ac = Wi-Fi 5** (5 only), **802.11ax = Wi-Fi 6** (2.4 and 5) and **Wi-Fi 6E** (6 GHz too), **802.11be = Wi-Fi 7**. The names 1, 2, and 3 were never used officially.

<a id="q-l49-06"></a>
**Stop and try · Q-L49-06** · *matching*

Match each standard with its commercial name.

| Standard | Name |
| --- | --- |
| 1. 802.11ax | a. Wi-Fi 4 |
| 2. 802.11n | b. Wi-Fi 5 |
| 3. 802.11be | c. Wi-Fi 6 |
| 4. 802.11ac | d. Wi-Fi 7 |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–d, 4–b.**

</details>

---

<a id="l49_9"></a>
## 49.9 Interference and choosing channels

Now you have all the tools you need to understand what disturbs Wi-Fi. The **causes of interference** fall into three families.

1. **Co-channel interference**: other Wi-Fi networks **on the same channel**, yours or the neighbors'. They do not ruin frames: with CSMA/CA they all hear each other and **wait their turn**. But the airtime is divided: two networks on the same channel each go slower.
2. **Adjacent channel interference**: networks on channels that **partly overlap** (3 next to 1 and 6). This is worse than the first kind: the devices do not understand each other, so they do not wait their turn, and the other network's signals arrive as **noise** that ruins the frames. More retransmissions, lower speeds.
3. **Non-Wi-Fi interference**: devices that use the same frequencies without speaking Wi-Fi. At 2.4 GHz: **microwave ovens**, **Bluetooth** devices, some types of old cordless phones and baby monitors, cheap wireless cameras. At 5 GHz: **radar**, which forces APs to change channel (DFS).

Then there are the “physical” causes from 49.3 (obstacles, distance) and one cause that surprises many people: **too much power**. An AP that shouts covers a large area, but the clients, which have weaker transmitters, cannot answer it from far away. In addition, cells that are too large overlap on the same channel, which increases co-channel interference.

Here is the answer to **P-L49-01**: it is **B**. The **microwave oven** works at around 2.45 GHz, in the middle of the Wi-Fi band, and its shielding is not perfect: when someone turns it on to heat up lunch, the noise near the door rises from −95 to −70 dBm (T-L49-05) and the SNR collapses. Too many tablets at once (**A**) would slow the network down, but would not make it drop only at noon and only there. DHCP (**C**) has nothing to do with it: the tablet loses its association, not its address. And an access point restart (**D**) would take the Wi-Fi away everywhere, not just near the kitchen. The confirmation: with the test AP, on 5 GHz and at the same time of day, the tablet has no problems.

> **In the real world · The estimate that wouldn't print.** During the site survey, at 2.4 GHz, the analyzer on the laptop shows seven neighboring networks in the office, two of them on “in-between” channels (3 and 9): channel 3 disturbs 1 and 6, channel 9 disturbs 6 and 11. This is also a very likely explanation for a problem that Marta was already talking about in L01: the printer, which back then was on the Wi-Fi of the provider's box, sometimes did not receive the estimate. A crowded, disturbed channel makes frames get lost and associations drop. Since the migration (L37) the printer has been on a cable, and the problem has not come back: if something does not move, connect it by cable whenever you can.

### How to choose

1. **Measure first.** With an analyzer app (or the commands in L52), look at which channels the neighbors use and how strong their signals are.
2. **At 2.4 GHz: only 1, 6, 11, at 20 MHz.** If a strong neighbor occupies 6, use 1 or 11 for the AP of yours that is closest to it. Sharing a channel cleanly (co-channel) is better than partly overlapping (adjacent channel).
3. **Nearby APs on different channels.** Two APs of the same ESS that hear each other strongly must not be on the same channel. Their cells, however, should **overlap a little** (guides often say 10–20%): this way, someone who is walking around connects to the new AP before losing the old one.
4. **Push clients to 5 GHz** (and to 6 GHz, if they support it): more channels, less crowding, no microwave oven. Many APs do this by themselves (*band steering*).
5. **Power: the right amount, not the maximum.** Several APs at medium power give better coverage than one AP at maximum power.
6. **With many APs, let the controller decide.** Controllers choose channels and power levels automatically (L50).

And here is the answer for Marta: one more powerful AP in the middle is **not** enough. The signal might reach the back of the storeroom, but the tablet could not answer with the same strength; the shelves would still cast a shadow; and the microwave oven would still be there.

<a id="es-l49-02"></a>
**Worked example · ES-L49-02** · the garage's channel plan

Data from the site survey: in the **waiting room**, the network of the café next door is strong, on channel **6** (−62 dBm); in the **storeroom**, a neighbor on channel **1** is weak (−80 dBm); in the **office** there are two home networks on “in-between” channels, a weak one on **3** (−75 dBm) and a stronger one on **9** (−66 dBm).

1. **Where the APs go.** AP1 in the office, AP2 in the middle of the storeroom, above the aisle between the shelves (so the shelves do not put it in shadow), AP3 in the waiting room.
2. **2.4 GHz.** AP3 in the waiting room **avoids the café's channel 6**: channel **11**. AP2 in the storeroom: the neighbor on 1 is weak, but 6 is free there, so channel **6**. AP1 in the office: channel **1**. No channel is completely clean there: the network on 3 disturbs 1 and 6, and the one on 9 disturbs 6 and 11. Channel 1 suffers only from the weaker of the two.
3. **5 GHz, 40 MHz channels.** AP1 **36–40**, AP2 **44–48**, AP3 **52–56** (a DFS channel: if it hears radar it will move, with a brief interruption in the waiting room, where it matters least).
4. **Power** medium, not maximum, to be adjusted after a second measurement with the APs in place.
5. **Storeroom tablet** on 5 GHz if possible: the microwave oven does not disturb it there.

**The reasoning in brief:** measure, then three separate channels at 2.4 GHz, chosen according to the neighbors; at 5 GHz, different channels for nearby APs; moderate power and a final check.

<a id="cg-l49-02"></a>
**Guided case · CG-L49-02** · what if the café changes channel?

A month later, the café next door moves its network from 6 to 11 (−62 dBm in the waiting room). Complete the reasoning.

1. Now AP3 (waiting room, channel 11) suffers **____** interference from the café: the two share the airtime.
2. There are now two channels that the café does not use: 1, used by AP1 in the nearby office, and **____**, used by **____** in the storeroom.
3. AP3 and AP2 are far apart and separated by two walls: in the waiting room, AP2 is received at −82 dBm. A reasonable solution is to put AP3 on **____** and leave AP2 where it is.
4. With a controller, this move would happen **____**.

<details>
<summary>Feedback</summary>

1. **Co-channel.**
2. Channel **6**, used by **AP2**.
3. On **6**: at −82 dBm, AP2 is weak in the waiting room, and sharing a channel with such a weak signal costs little. Alternatively, you can leave AP3 on 11 and push the customers' devices to 5 GHz.
4. **Automatically**: the controller measures the interference and changes the channels by itself (L50).

</details>

<a id="ct-l49-01"></a>
**Your turn · CT-L49-01** · the two-story office

An architecture firm (an invented case) has two floors, with two APs on each floor. The two floors are separated by a reinforced concrete slab that takes away about 15 dB. On the ground floor, the analyzer sees a strong neighbor on channel 1. Propose the 2.4 GHz channels for the four APs and give your reasons in two lines. Then answer: would you use 40 MHz channels at 2.4 GHz?

<details>
<summary>Solution</summary>

A good solution: on the **ground floor**, the APs on **6** and **11** (this avoids the strong neighbor on 1); on the **upper floor**, on **1** and **6**, taking care that the upper floor's 6 is **not directly above** the ground floor's 6 (for example, place them diagonally). The concrete slab helps: 15 dB means over thirty times less power, so reusing a channel between floors is acceptable. Channels are reused because there are only three at 2.4 GHz: what matters is that **nearby APs** are on different channels.

40 MHz channels at 2.4 GHz: **no**. A 40 MHz channel takes up almost half of the band: with the necessary margin, there would be room for only one other 20 MHz channel, and overlapping with the neighbors would be certain. A good answer mentions the numbers: 83.5 MHz in all.

</details>

---

<a id="l49_10"></a>
## 49.10 The Wi-Fi around you

<a id="a-l49-01"></a>
**Activity · A-L49-01** · your own site survey

These commands only **observe**. The labels may change with the version of the system; you will take a closer look at them in L52.

| System | Command or tool |
| --- | --- |
| Windows | `netsh wlan show networks mode=bssid` (on recent versions of Windows 11 you may need to turn on location in the privacy settings) |
| macOS | hold down the **Option** key and click the Wi-Fi icon in the menu bar; or use the *Wireless Diagnostics* app |
| Linux | `nmcli dev wifi` |

1. List the networks you see: SSID, BSSID, channel, signal.
2. How many 2.4 GHz networks use 1, 6, or 11? And how many use other channels?
3. Can you find the same AP with two SSIDs (almost identical BSSIDs)?
4. Move two rooms away from your access point and read the signal of your network again: how much has it dropped?

<details>
<summary>What to expect</summary>

1. In an apartment building it is normal to see ten or twenty networks. On Windows the signal is a **percentage**; on macOS (Option menu) and in many apps it is in **dBm**; `nmcli` shows a percentage and some bars.
2. Usually most are on 1, 6, 11, because many APs choose their channel automatically from those three; there are almost always a few networks on in-between channels.
3. Often yes: the “guest” network of a neighbor's modem router has a BSSID that differs by one digit from that of the main network. You will also see different BSSIDs for the same network at 2.4 and at 5 GHz.
4. Something like 10–25 dB, depending on the walls. If you measure in percentages, the drop cannot be converted exactly into dB.

</details>

<a id="a-l49-02"></a>
**Activity · A-L49-02** · three APs on the right channels in Packet Tracer

Packet Tracer simplifies radio a lot: do not expect the measurements of a real room. It is useful, though, for getting used to configuring SSIDs and channels.

1. New file. Add a **2960** switch and three **AccessPoint-PT** access points (category *Wireless Devices*), connected to the switch with straight-through cables. Rename them AP1, AP2, AP3.
2. On each AP: **Config** tab, wireless port (usually called **Port 1**). Set the **SSID** `Test-Rossi`, **WPA2-PSK** authentication with the example key `Example-Only-Lab-1` (it is only for the lab), and the **channel**: 1 on AP1, 6 on AP2, 11 on AP3.
3. Add a **Laptop-PT**. In the *Physical* tab, turn it off, remove the wired network card, insert the **WPC300N** wireless card, and turn it back on. In *Config → Wireless0*, enter the same SSID, choose WPA2-PSK, and enter the same key.
4. Look at the logical view: a wireless link appears between the laptop and one of the APs. Which one? With *Desktop → PC Wireless* (if your version has it), read the link status and the signal.

**Variant without instructions.** Add a fourth AP for a fourth room, far from AP1 but close to AP2 and AP3. Choose the channel and write the reason in one line. Then answer: in a real network, what would happen if two nearby APs used the same channel?

<details>
<summary>What to expect</summary>

The laptop associates with one of the three APs, usually the closest one in the workspace; in the logical view, the wireless link to that AP appears. The cards and the names of the windows change a little between versions of Packet Tracer: if you cannot find *PC Wireless*, the configuration in *Config → Wireless0* is enough.

Variant: the fourth AP goes on channel **1**, the only one that none of its neighbors uses (AP2 on 6, AP3 on 11); AP1 uses channel 1 too, but it is far away. If two nearby APs used the same channel, their clients would share the airtime: this is co-channel interference. Do not look for proof of it in the simulator: for radio you need real measurements, as in A-L49-01.

</details>

---

<a id="l49_11"></a>
## 49.11 Explain it in your own words

<a id="e-l49-01"></a>
**Explain it in your own words · E-L49-01** · *open answer*

Marta asks again: “Isn't one more powerful access point, in the middle, enough?” Answer her in 5–7 lines. Use the words obstacles, noise, and channels.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that **obstacles** (walls, metal shelves) absorb and reflect the signal, and that more power does not remove the shadows;
- points out that the conversation goes **both** ways: the tablet transmits more quietly than the AP;
- links the noon problem to the **noise** of the microwave oven, which more power does not remove;
- proposes several APs on different **channels** (1, 6, 11, plus the 5 GHz band).

**Example:** “Wi-Fi is a conversation, not a loudspeaker. Even if the AP shouted louder, Giorgio's tablet has to answer, and it has a small voice. On top of that, the metal shelves cast a shadow and the wall absorbs part of the signal: behind the shelves it wouldn't get through anyway. Then at noon the microwave oven makes a noise that covers everything at 2.4 GHz. With three APs close to people, on different channels that don't disturb each other, and with the tablets on 5 GHz, every device has an AP within earshot.”

</details>

---

<a id="l49_r2"></a>
## Summary

- **Frequency** (Hz) and **wavelength** are linked: λ = speed of light ÷ frequency; 2.4 GHz ≈ 12.5 cm, 5 GHz ≈ 6 cm. At the same power, a higher frequency means less range.
- **RF characteristics:** attenuation with distance (double the distance, a quarter of the signal), **absorption** (water, bodies, concrete), **reflection** (metal, shadows, multipath), refraction, diffraction, scattering.
- **dBm:** 0 dBm = 1 mW; +3 dB = ×2, +10 dB = ×10. 20 dBm = 100 mW. **RSSI** in dBm (negative, closer to zero = stronger); **SNR = signal − noise**. Reference values for voice and video: **−67 dBm** and **25 dB**.
- **2.4 GHz:** 13 channels in Europe, centers 5 MHz apart, slices of 20–22 MHz; **non-overlapping: 1, 6, 11**; 20 MHz channels. **5 GHz:** about 19 non-overlapping 20 MHz channels, DFS because of radar. **6 GHz:** only Wi-Fi 6E/7; in Europe the lower part, 24 channels.
- **SSID** = name; **BSS** = an AP and its clients; **BSSID** = MAC address of the AP's radio for that SSID; **ESS** = several APs with the same SSID, connected by the wired network; roaming.
- **CSMA/CA:** listen, random wait, transmit, ACK; half duplex; hidden node and RTS/CTS; airtime is shared.
- **Standards:** n = Wi-Fi 4, ac = Wi-Fi 5, ax = Wi-Fi 6 (6E at 6 GHz), be = Wi-Fi 7.
- **Interference:** co-channel (the time is shared), adjacent channel (noise, worse), non-Wi-Fi (microwave ovens, Bluetooth, radar), too much power. **Choosing:** measure, 1/6/11 at 20 MHz, nearby APs on different channels, clients on 5–6 GHz, moderate power.

---

<a id="l49_v"></a>
## 49.12 Lesson quiz

Twelve questions; the last four review L06, L11, L12, and L21. Write down how sure you are, then check your answers in section 49.13.

<a id="v-l49-01"></a>
### V-L49-01 · calculation

An access point transmits at 50 mW. How many dBm is that? And if the power drops to 25 mW? Use the rule of 3 and 10.

<a id="v-l49-02"></a>
### V-L49-02 · single choice

A client measures a signal of −70 dBm and noise of −88 dBm. What is the SNR?

- **A.** 158 dB
- **B.** −18 dB
- **C.** 18 dB
- **D.** 0.8 dB

<a id="v-l49-03"></a>
### V-L49-03 · multiple choice (more than one correct answer)

Which of these cause interference for a 2.4 GHz network? Select all the correct answers.

- **A.** A microwave oven.
- **B.** A neighbor's network on channel 3, while yours is on channel 1.
- **C.** A Cat6 network cable near the AP.
- **D.** Bluetooth headphones.
- **E.** A weather radar.

<a id="v-l49-04"></a>
### V-L49-04 · true or false, with reasons

“In Europe, since there are 13 channels at 2.4 GHz, 13 networks can share the same place without disturbing each other.”

<a id="v-l49-05"></a>
### V-L49-05 · single choice

What is the BSSID?

- **A.** The MAC address of the AP's radio that identifies a BSS.
- **B.** The name of the network that appears on the phone.
- **C.** The set of several APs with the same name.
- **D.** The password of the network.

<a id="v-l49-06"></a>
### V-L49-06 · matching

Match each commercial name with the band or bands it works in.

| Name | Bands |
| --- | --- |
| 1. Wi-Fi 5 (802.11ac) | a. 2.4 and 5 GHz |
| 2. Wi-Fi 4 (802.11n) | b. 5 GHz only |
| 3. Wi-Fi 6E | c. 6 GHz too |

<a id="v-l49-07"></a>
### V-L49-07 · scenario

In a meeting room full of people, the laptop's signal is −66 dBm, down from −58 dBm when the room is empty. Which RF characteristic explains this? By roughly how many times has the received power decreased?

<a id="v-l49-08"></a>
### V-L49-08 · open answer

Why does Wi-Fi use CSMA/CA, which **avoids** collisions, and not CSMA/CD, which **detects** them?

<a id="v-l49-09"></a>
### V-L49-09 · review L12 · single choice

A hub receives a frame on one port. What does it do?

- **A.** It sends it only to the recipient's port, which it has learned from the MAC address.
- **B.** It sends it to the router.
- **C.** It drops it if the recipient is unknown.
- **D.** It repeats it out all the other ports, without looking at the addresses.

<a id="v-l49-10"></a>
### V-L49-10 · review L11 · single choice

The BSSID of an AP is `02:4e:7a:10:22:31`. What does the second digit tell you?

- **A.** That it is a multicast address.
- **B.** That it is a universal address assigned by the manufacturer.
- **C.** That it is a locally administered address.
- **D.** That it is a broadcast address.

<a id="v-l49-11"></a>
### V-L49-11 · review L06 · calculation

Marta's laptop, on Wi-Fi, shows a link speed of 400 Mbit/s. The real throughput is about half of that. About how long does it take to copy a 500 MB file from the shop server?

<a id="v-l49-12"></a>
### V-L49-12 · review L21 · scenario

From the laptop in the meeting room, the ping to the gateway shows times between 3 and 240 ms and a few “Request timed out” messages. The same ping from a wired PC is steady, under 1 ms. Where do you look for the problem, and which Wi-Fi value do you measure first?

---

<a id="l49_s"></a>
## 49.13 Explained solutions

<a id="s-v-l49-01"></a>
### Solution V-L49-01

50 mW = 100 mW ÷ 2 → 20 − 3 = **17 dBm**. 25 mW = 50 mW ÷ 2 → 17 − 3 = **14 dBm**. (Exact values: 16.99 and 13.98 dBm.) Reread [49.4](#l49_4).

<a id="s-v-l49-02"></a>
### Solution V-L49-02

**Correct answer: C.**

- **A.** You added the two numbers without their signs: the SNR is a **subtraction**.
- **B.** You calculated noise − signal: the result has the wrong sign.
- **C.** Correct: −70 − (−88) = 18 dB. Enough for data, not for voice and video.
- **D.** You divided the two numbers: with dB you subtract, you do not divide.

Reread [49.4](#l49_4).

<a id="s-v-l49-03"></a>
### Solution V-L49-03

**Correct answers: A, B, D.**

- **A.** Correct: the oven works at around 2.45 GHz.
- **B.** Correct: this is adjacent channel interference, the most harmful kind between Wi-Fi networks.
- **C.** A network cable does not transmit radio waves in the Wi-Fi band.
- **D.** Correct: Bluetooth uses the 2.4 GHz band.
- **E.** Radar affects the **5 GHz** band (DFS), not the 2.4 GHz band.

Reread [49.9](#l49_9).

<a id="s-v-l49-04"></a>
### Solution V-L49-04

**False.** The centers of the channels are only 5 MHz apart, but each network occupies 20–22 MHz: every channel overlaps its neighbors. In the recommended plan there are **three** separate networks, on channels **1, 6, 11**. With great care and only 20 MHz channels you can fit four (1, 5, 9, 13), never thirteen. Reread [49.5](#l49_5).

<a id="s-v-l49-05"></a>
### Solution V-L49-05

**Correct answer: A.**

- **A.** Correct.
- **B.** The name is the **SSID**.
- **C.** Several APs with the same SSID form an **ESS**.
- **D.** The password has nothing to do with the identifiers.

Reread [49.6](#l49_6).

<a id="s-v-l49-06"></a>
### Solution V-L49-06

**1–b, 2–a, 3–c.** Wi-Fi 5 works only at 5 GHz; Wi-Fi 4 at 2.4 and 5; Wi-Fi 6E adds 6 GHz. Reread [49.8](#l49_8).

<a id="s-v-l49-07"></a>
### Solution V-L49-07

It is **absorption**: people's bodies, which are mostly water, absorb the wave. From −58 to −66 dBm is **8 dB** less: about 3 + 3 + 2, so between 4 and 8 times less power, closer to **6 times**. (Exact value: 10^0.8 ≈ 6.3.) Reread [49.3](#l49_3).

<a id="s-v-l49-08"></a>
### Solution V-L49-08

Because a radio **cannot listen while it transmits**: its own transmission covers everything else, so it would not notice a collision while it was happening. So Wi-Fi tries to **avoid** collisions: it listens, waits a random time, transmits, and uses the **ACK** to find out whether the frame arrived; without an ACK, it retransmits. Reread [49.7](#l49_7).

<a id="s-v-l49-09"></a>
### Solution V-L49-09

**Correct answer: D.**

- **A.** That is what a **switch** does: it learns MAC addresses.
- **B.** A hub does not know what a router is.
- **C.** Neither a hub nor a switch drops a frame because the recipient is unknown (a switch floods it).
- **D.** Correct: a hub repeats the bits out all its other ports, much like Wi-Fi on a channel, where everyone hears everything.

Reread [12.5 in L12](L12_switch.md#l12_5).

<a id="s-v-l49-10"></a>
### Solution V-L49-10

**Correct answer: C.**

- **A.** Multicast is shown by the **last** bit of the first byte: `02` = `00000010`, last bit 0, so unicast.
- **B.** A universal address would have the second-to-last bit of the first byte set to 0.
- **C.** Correct: second digit **2** → U/L bit set to 1, local address. Many APs use local addresses for the BSSIDs of their additional SSIDs.
- **D.** The broadcast address is `ff:ff:ff:ff:ff:ff`.

Reread [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

<a id="s-v-l49-11"></a>
### Solution V-L49-11

Throughput about **200 Mbit/s**. 500 MB = 500 × 8 = **4000 Mbit**. 4000 ÷ 200 = about **20 seconds**. The common mistake is forgetting the × 8 between bytes and bits. Reread [6.6 in L06](L06_velocita_e_misure.md#l06_6).

<a id="s-v-l49-12"></a>
### Solution V-L49-12

The problem is **local** and concerns the laptop's **wireless link**: the wired side is clean. First you measure **signal (RSSI) and noise**, which give you the **SNR**, at the spot where the laptop is, and you check which channel and band it is using. Times that jump around and losses are the sign of CSMA/CA retransmissions and waits (49.7). Reread [21.7 in L21](L21_icmp_ping_traceroute.md#l21_7).

---

<a id="l49_k"></a>
## 49.14 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L49-01 | Wavelength at 2.4 and at 5 GHz? | About 12.5 cm and 6 cm |
| K-L49-02 | The rule of 3 and 10? | +3 dB = ×2, +10 dB = ×10 (and the opposite with a minus sign) |
| K-L49-03 | 0 dBm, 20 dBm, 30 dBm? | 1 mW, 100 mW, 1 W |
| K-L49-04 | How do you calculate the SNR? | Signal (dBm) − noise (dBm) |
| K-L49-05 | Thresholds for voice and video? | RSSI at least −67 dBm, SNR at least 25 dB |
| K-L49-06 | Non-overlapping channels at 2.4 GHz? | 1, 6, 11 (at 20 MHz) |
| K-L49-07 | SSID, BSSID, BSS, ESS? | Name; MAC address of the radio for that SSID; an AP and its clients; several APs with the same SSID |
| K-L49-08 | Steps of CSMA/CA? | Listen, random wait, transmit, ACK (no ACK: retransmit) |
| K-L49-09 | 802.11n, ac, ax, be? | Wi-Fi 4, 5, 6 (6E at 6 GHz), 7 |
| K-L49-10 | Three families of interference? | Co-channel, adjacent channel, non-Wi-Fi (microwave ovens, Bluetooth, radar) |

---

<a id="l49_f"></a>
## Lesson sources

- IEEE, *IEEE Std 802.11-2024* (replaces 802.11-2020 and its amendments, including 802.11ax): physical layer, 2.4 and 5 GHz channels, medium access with CSMA/CA (DCF), BSS, ESS, and BSSID.
- IEEE, *IEEE Std 802.11ax-2021* (merged into 802.11-2024) and *IEEE Std 802.11be-2024* (approved on September 26, 2024, published on July 22, 2025).
- Wi-Fi Alliance, announcements of the new naming scheme (October 3, 2018) and of the certification programs for Wi-Fi 6 (September 16, 2019), Wi-Fi 6E (January 7, 2021), and Wi-Fi 7 (January 8, 2024).
- ETSI EN 300 328 V2.2.2, 2019 (2.4 GHz, 100 mW EIRP) and ETSI EN 301 893 V2.2.1, 2024 (5 GHz, DFS); Implementing Decision (EU) 2022/179, amended by 2022/2307 (5 GHz); Implementing Decision (EU) 2021/1067, amended by 2024/3157 and 2025/913 (5,945–6,425 MHz band; indoor use at 200 mW and very low power at 25 mW). Opinion RSPG25-031 (November 2025) on the upper part of the 6 GHz band: proposal to give mobile networks priority from 6,585 to 7,125 MHz and to decide on 6,425–6,585 MHz after the WRC-27 world conference; the situation is **still changing**.
- Cisco, *Voice Over Wireless LAN Troubleshooting Guide*, chapter on radio coverage, and *Understand Site Survey Guidelines for WLAN Deployment*, document 116057 (thresholds of −67 dBm and 25 dB SNR).
- Cisco, *Enterprise Mobility 3.0 Design Guide*, WLAN Radio Frequency Design Considerations (2.4 GHz channels by country), https://www.cisco.com/en/US/docs/solutions/Enterprise/Mobility/emob30dg/RFDesign.html.
- Cisco, *The WiFi buffet: a high level guide to WiFi*, 2026 (Wi-Fi 7: 46 Gbit/s, 320 MHz, 16 streams), https://www.cisco.com/c/dam/en_us/training-events/events/engage-tech-days/2026/nyc/the-wifi-buffet-a-high-level-guide-to-wifi.pdf.
- Cisco, official exam topics for 200-301 v2.0: objectives 1.5.a, 1.5.b, 1.5.d.

The material losses (T-L49-02) and the thresholds in T-L49-04 are approximate values, common in design guides: they change with the environment and the frequency. The site survey numbers are made up for teaching purposes. The architecture firm in CT-L49-01 is invented. The maximum speeds in T-L49-07 are theoretical; the 46 Gbit/s of Wi-Fi 7 is calculated with 320 MHz channels and 16 streams.

---

[← Lesson 48 · Managing configurations and software](L48_configurazioni_software.md) · [Contents](../README.md#contents) · [Lesson 50 · Wireless architectures →](L50_architetture_wireless.md)
