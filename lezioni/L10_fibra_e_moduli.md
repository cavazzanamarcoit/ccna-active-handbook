<a id="l10"></a>
# Lesson 10 · Fiber and transceivers

*Part II · How messages travel*

| | |
| --- | --- |
| **Time** | About an hour and a quarter. The natural break is after section 10.4. |
| **You need** | A notebook. For the activity in section 10.7, if you have fiber at home, you will look at the optical outlet (look, do not touch). |
| **Before this lesson** | [L09 Copper: signals, cables, and connectors](L09_rame.md): the 100-meter limit and interference. |
| **CCNA v2.0 exam** | Objective 1.1 (interfaces and cables): single-mode and multimode fiber, connectors, SFP modules, matching the choice to the distance. |

**By the end of this lesson, you will be able to:**

1. explain how light travels in a fiber, and why electrical noise does not affect fiber;
2. tell **multimode** fiber from **single-mode** fiber: core, light source, distances, colors;
3. recognize **LC**, **SC**, **ST**, and **MPO** connectors;
4. explain what **SFP**, **SFP+**, and **QSFP** modules are and why they have to “match”;
5. choose the fiber and the modules for a link, given the distance and the speed.

---

<a id="l10_1"></a>
## 10.1 Today's problem: two buildings

**Conti Woodworking** has two buildings in the same industrial park: one is where they cut the wood, and the other holds the offices and the storeroom. Between the two run **400 meters** of underground conduit. The owner wants to connect the two networks at **10 Gbit/s**, because the computer-controlled (CNC) machines download very large design files from the server in the offices.

Copper is out of the question: 400 meters is four times the limit you saw in L09. There is also a second, less obvious problem: the two buildings have separate electrical systems and are exposed to lightning. A copper cable between two buildings can carry power surges from one to the other, and those surges can damage network devices.

We need a medium that goes a long way and **does not conduct electricity**. We need optical fiber.

<a id="l10_p"></a>
### Take a guess

<a id="p-l10-01"></a>
**Take a guess · P-L10-01** · *prediction*

How do bits travel in an optical fiber?

- **A.** As electric current in a very thin glass wire.
- **B.** As radio waves in a plastic tube.
- **C.** As pulses of light, guided inside a strand of glass.
- **D.** As sound waves at a very high frequency.

<a id="p-l10-02"></a>
**Take a guess · P-L10-02** · *prediction*

There are two main types of fiber: one with a “wide” glass core (about 50 thousandths of a millimeter) and one with a “narrow” core (about 9). Which one reaches farther?

- **A.** The one with the narrow core.
- **B.** The one with the wide core: more light gets through.
- **C.** They reach the same distance; only the price is different.
- **D.** It depends on the color of the jacket.

You will find the answers in sections 10.2 and 10.3.

<a id="l10_r"></a>
### What you need to know already

<a id="r-l10-01"></a>
**Quick check · R-L10-01**

What is the maximum length of an Ethernet link over twisted-pair copper?

<details>
<summary>Feedback</summary>

**100 meters**. A higher-category cable does not extend this limit. In fact, at higher speeds the distance can be shorter (Cat6 at 10 Gbit/s stops at about 55 m). Reread [9.3 in L09](L09_rame.md#l09_3).

</details>

<a id="r-l10-02"></a>
**Quick check · R-L10-02**

What are the two enemies of a signal on copper?

<details>
<summary>Feedback</summary>

**External interference** (EMI) and **crosstalk** between the wires. Today you will see a medium that is not affected by either one. Reread [9.2 in L09](L09_rame.md#l09_2).

</details>

---

<a id="l10_2"></a>
## 10.2 Light in glass

Here is the answer to **P-L10-01**: it is **C**. In an optical fiber, bits are **pulses of light**: light that goes on and off, or changes in intensity, millions or billions of times per second. There is no electric current (**A**): glass is an insulator. There are no radio waves (**B**) and no sound (**D**).

A fiber is made of two layers of extremely pure glass, and the whole strand is as thin as a hair:

- at the center is the **core**, where the light travels;
- around it is the **cladding**, made of a slightly different glass.

The trick is this: when light hits the boundary between core and cladding at a shallow angle, it **bounces** off it and stays in the core, as if it were in a tube of mirrors. This is called **total internal reflection**. Around the cladding there are layers of plastic that protect the fiber and make it easier to handle.

This is where the big advantages of fiber come from:

- **long distances**: light loses very little strength in glass, so it can travel for kilometers or tens of kilometers;
- **immunity to interference**: motors and power cables do not disturb the light;
- **electrical isolation**: no current passes between two buildings, and no lightning surges either;
- **very high speeds**: today fiber carries from 1 to 400 Gbit/s and more.

A connection normally uses **two fibers**: one to transmit and one to receive. This is why fiber patch cords often come in pairs (*duplex*).

<a id="f-l10-01"></a>
**Figure 10.1**

![An optical fiber cut lengthwise: the light travels in the core, bouncing off the boundary with the cladding, and follows the fiber even when it curves. If the bend is too tight, some of the light is lost.](../figure/L10/F-L10-01.svg)

In the core, the light bounces off the boundary with the cladding and stays trapped, even when the fiber curves.

<a id="q-l10-01"></a>
**Stop and try · Q-L10-01** · *multiple choice (more than one correct answer)*

Which of these are advantages of fiber over copper? Select all the correct answers.

- **A.** It is not affected by electromagnetic interference.
- **B.** It does not conduct electricity between two buildings.
- **C.** You can bend it any way you like, even at a right angle.
- **D.** It covers much longer distances.
- **E.** It uses the same RJ-45 connector as copper.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D.**

- **A.** Correct: electromagnetic fields do not disturb the light.
- **B.** Correct: glass is an insulator.
- **C.** The opposite is true: if the bend is too tight, light escapes from the core, and the glass can break. Every fiber has a **minimum bend radius**.
- **D.** Correct.
- **E.** Fiber has its own connectors (section 10.5).

</details>

---

<a id="l10_3"></a>
## 10.3 Multimode and single-mode

In a **wide** core, light can take many different paths: some rays go almost straight, while others bounce more and travel farther. Each of these paths is called a **mode**. Because the paths have different lengths, the rays of a single pulse arrive at slightly different times: the pulse “spreads out”. After a certain distance (usually a few hundred meters, less at higher speeds), the spread-out pulses overlap, and the receiver can no longer tell one bit from the next. This is called **modal dispersion**.

In a **narrow** core (about 9 µm), light has practically **only one path**: there is no modal dispersion, and the pulses stay sharp for kilometers.

Here is the answer to **P-L10-02**: it is **A**. It may seem surprising, but the **narrow** core is the one that reaches farther. Less light gets through (which is the idea behind **B**), but that light stays orderly. The distances are not the same (**C**), and the color of the jacket (**D**) only helps you recognize the type of fiber: it does not decide anything.

<a id="t-l10-01"></a>
**Table 10.1 · T-L10-01** · the two types of fiber

| | **Multimode** (MMF) | **Single-mode** (SMF) |
| --- | --- | --- |
| Core | 50 µm (or 62.5 µm in older fibers) | about 9 µm |
| Cladding | 125 µm | 125 µm |
| Light source | LEDs or low-cost lasers (VCSELs), light at 850 nm | laser, light at 1310 or 1550 nm |
| Typical distances | usually a few hundred meters; up to about 1 km at 1 Gbit/s, less than 100 m with old fibers or very high speeds | from a few km to tens of km |
| Cost of the modules | lower | higher |
| Typical jacket color | **aqua** (OM3, OM4; OM4 is sometimes violet), **orange** (OM1, OM2, older) | **yellow** |
| Where | inside a building, data centers, small campuses | between distant buildings, provider networks, the fiber that reaches your home |

Multimode fibers also have a **class**: OM1, OM2, OM3, OM4, OM5. From OM1 to OM4, the higher the number, the more speed and distance the fiber supports. OM5 usually reaches the same distance as OM4: it does better only with special modules that use several “colors” of light at once. The “nm” (nanometers) value indicates the **color** of the light, which in fiber is almost always infrared and therefore invisible.

<a id="f-l10-02"></a>
**Figure 10.2**

![Comparison between multimode fiber, where rays on different paths arrive at different times and spread out the pulse, and single-mode fiber, where the light has only one path and the pulse stays sharp even over long distances.](../figure/L10/F-L10-02.svg)

In the wide core of multimode fiber, the rays take paths of different lengths and the pulse spreads out. In the narrow core of single-mode fiber there is only one path, and the pulse stays sharp.

<a id="q-l10-02"></a>
**Stop and try · Q-L10-02** · *single choice*

In a network cabinet you find a spool of fiber with a **yellow** jacket. What kind of fiber is it, most likely?

- **A.** Single-mode
- **B.** Multimode OM1
- **C.** Multimode OM3
- **D.** It is not fiber: yellow is used for Cat6 copper

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: yellow is the conventional color for single-mode.
- **B.** The old OM1 and OM2 multimode fibers are usually orange.
- **C.** OM3 and OM4 are usually aqua.
- **D.** Copper cables can have jackets of many colors, but a spool of yellow fiber is single-mode. The color is a very common convention, not a guarantee: if in doubt, read the text printed on the jacket.

</details>

---

<a id="l10_4"></a>
## 10.4 Typical distances

Ethernet standards for fiber are named like the ones for copper, but they have two letters after the hyphen. The **first** one tells you the type of optics: **S** for *short* (multimode, 850 nm), **L** for *long* (normally single-mode, 1310 nm), **E** for *extended* (single-mode, 1550 nm).

<a id="t-l10-02"></a>
**Table 10.2 · T-L10-02** · some fiber standards and their approximate distances

| Standard | Speed | Fiber | Approximate distance |
| --- | --- | --- | --- |
| **1000BASE-SX** | 1 Gbit/s | multimode | about 550 m (on OM2; more on OM3 and OM4) |
| **1000BASE-LX** | 1 Gbit/s | single-mode (normal use); also multimode | 5 km on single-mode (10 km in the LX10 variant and in Cisco LX/LH modules); about 550 m on multimode |
| **10GBASE-SR** | 10 Gbit/s | multimode | 300 m on OM3, 400 m on OM4 |
| **10GBASE-LR** | 10 Gbit/s | single-mode | 10 km |
| **10GBASE-ER** | 10 Gbit/s | single-mode | 40 km |

You do not need to memorize every number. What you need is the **reasoning**: multimode for hundreds of meters, single-mode for kilometers; and the higher the speed, the shorter the distance you can reach on multimode.

There is one exception you should know: at 1 Gbit/s, an **LX** module can also work over multimode (with older fibers you need a special adapter cord). A **10GBASE-LR** module, on the other hand, needs single-mode.

> **Break.** If you need one, stop here. When you start again, try to answer out loud: why does the narrow core reach farther? What color is single-mode usually?

---

<a id="l10_5"></a>
## 10.5 Connectors

<a id="f-l10-03"></a>
**Figure 10.3**

![Four fiber connectors: LC, small with a latch, often in pairs; SC, square and larger; ST, round with a bayonet ring; MPO, wide and rectangular with many fibers side by side.](../figure/L10/F-L10-03.svg)

The most common connectors: LC (small, the most widely used on modules), SC (square), ST (bayonet, from older installations), MPO (many fibers together).

| Connector | What it looks like | Where you find it |
| --- | --- | --- |
| **LC** | Small, with a latch that clicks, often in pairs | The most common one: on the SFP modules in switches |
| **SC** | Square, larger, push-pull | Patch panels, the fiber outlet at home |
| **ST** | Round, with a bayonet ring | Old installations |
| **MPO** | Wide, with 12 or more fibers in a single connector | Data centers, 40 and 100 Gbit/s links |

> **In the real world · The green connector.** The outlet for home fiber (FTTH, fiber to the home) usually has a **green** SC connector: green indicates a version with a tip polished at an angle (*APC*), which reflects less light back. Connectors with a flat tip, polished without that angle (*UPC*), are usually blue. Do not connect one to the other: they fit into the same adapter, but the tips do not line up, light is lost, and the surfaces can be damaged.

---

<a id="l10_6"></a>
## 10.6 The modules: SFP and family

A switch cannot know in advance whether you will connect it with 300 meters of multimode fiber or 10 km of single-mode. This is why fiber ports are almost always **empty**: they are slots for a **module**. The module is also called a *transceiver* (transmitter + receiver), and it contains the laser, the receiver, and the connector. It is *hot-swappable*: you can insert and remove it without turning off the switch.

<a id="t-l10-03"></a>
**Table 10.3 · T-L10-03** · module form factors

| Form factor | Typical speed |
| --- | --- |
| **SFP** (*Small Form-factor Pluggable*) | 1 Gbit/s |
| **SFP+** | 10 Gbit/s |
| **SFP28** | 25 Gbit/s |
| **QSFP+** (*Quad SFP*) | 40 Gbit/s |
| **QSFP28** | 100 Gbit/s |

The **module** is what determines the type of fiber and the distance. An SFP+ **10GBASE-SR** module needs multimode fiber and reaches a few hundred meters; an SFP+ **10GBASE-LR** module needs single-mode and reaches 10 km. You can put either one in the same port.

The golden rule: **the two ends must match**. The same standard (for example, LR with LR), the right type of fiber all the way between them, the same speed. An SR module at one end and an LR module at the other cannot talk to each other: they use different colors of light and are made for different types of fiber.

The two fibers of a pair must also be **crossed**: the transmit side of one end must reach the receive side of the other. Ready-made duplex cords do this for you; with patch panels, be careful not to cross the pair twice.

> **In the real world · Copper modules and DAC cables.** There are also SFP modules with an RJ-45 jack, which let you use copper in a port designed for fiber. And in data centers, devices in the same rack are often connected with **DAC** (*Direct Attach Copper*) cables: short copper cables with a module permanently attached to each end. They are inexpensive for distances of a few meters.

<a id="es-l10-01"></a>
**Worked example · ES-L10-01** · the solution for Conti Woodworking

Let's work through four questions.

1. **Distance:** 400 m.
2. **Speed:** 10 Gbit/s.
3. **Type of fiber:** on multimode, 10GBASE-SR reaches 300 m on OM3 and 400 m on OM4. 400 m is **exactly the limit** of OM4: there is no margin for connectors, splices, aging, or a future upgrade to higher speeds. With **single-mode** and 10GBASE-LR you can reach 10 km: a huge margin.
4. **Modules:** two SFP+ **10GBASE-LR** modules, one per building, and a pair of single-mode fibers with LC connectors.

**Choice:** **single-mode** fiber and **LR** modules. The modules cost a little more, but the fiber laid in the conduit will last for decades, and single-mode will be able to carry higher speeds in the future just by changing the modules.

**The reasoning in brief:** distance and speed determine the type of fiber; always leave some **margin**; the fiber stays, the modules can be replaced.

<a id="cg-l10-01"></a>
**Guided case · CG-L10-01** · the module at the other end

The technician has put an SFP+ 10GBASE-LR module in the switch in building A. Fill in the blanks.

1. The switch in building B needs a module of type **____** (form factor) **____** (standard).
2. The fiber between the two must be **____** (multimode / single-mode).
3. The most likely connector on the modules is **____**.
4. The fiber that leaves the transmit side of module A must reach the **____** side of module B.

<details>
<summary>Feedback</summary>

1. **SFP+**, **10GBASE-LR**: the two ends must match.
2. **Single-mode**.
3. **LC** (duplex).
4. The **receive** side: the two fibers are crossed between the two ends.

</details>

<a id="ct-l10-01"></a>
**Your turn · CT-L10-01** · Marta's storeroom

In L09 (CT-L09-01) the storeroom of Rossi's Garage was 120 m from the provider's box in the office, too far for copper. The link has to run at **1 Gbit/s**. In the office, however, there is only the provider's box, which has RJ-45 ports and no slots for modules.

Propose a complete fiber solution: type of fiber, standard, modules, and devices at the two ends.

<details>
<summary>Solution</summary>

A reasonable solution:

- **OM3 multimode fiber** (or OM4) between the office and the storeroom: 120 m is well within the roughly 550 m of 1000BASE-SX. Single-mode with 1000BASE-LX would also work very well, with more margin for the future.
- **At both ends** you need devices with an SFP slot. The provider's box does not have one, so:
  - in the office, a **switch** with at least one SFP port, connected to the provider's box with a copper cable; or a small **media converter**, which has an RJ-45 jack on one side and an SFP module on the other;
  - in the storeroom, a switch with an SFP port, where you connect the PC (and perhaps, in the future, the cameras and an access point).
- **Modules:** two SFP **1000BASE-SX** modules (or two 1000BASE-LX if you choose single-mode), the same at both ends.

If your solution follows the three rules (a type of fiber that suits the distance, matching modules at the two ends, a device with an SFP slot at each end), it is correct.

</details>

---

<a id="l10_7"></a>
## 10.7 Safety and care

> **Common mistake · Looking into a fiber “to see if there is light”.** The light in fiber is almost always **infrared**, so you cannot see it, and the lasers used with single-mode can damage your eyes. Never look into a module that is powered on, or into a connector that may be carrying light. To check for light, technicians use dedicated instruments.

Two more practical rules:

- **cleanliness**: on the tip of a connector, a speck of dust as big as the core can block the light. Keep the dust caps on connectors, and clean them with the proper tools before you plug them in;
- **bends**: never bend fiber sharply or crush it with cable ties pulled too tight.

<a id="a-l10-01"></a>
**Activity · A-L10-01** · the fiber in your home

If your home has a fiber connection that comes all the way inside (FTTH), look for the **optical outlet** on the wall. A thin cord runs from it to the modem-router or to a separate little box (the ONT, the provider's optical terminal).

1. Look, **without unplugging anything**: what color is the cord? And the connector?
2. In your notebook, write down what type of fiber and connector you expect, based on this lesson.

<details>
<summary>What to expect</summary>

**Single-mode** fiber, because the provider's network covers kilometers, and usually a **green SC** connector (tip polished at an angle, APC). The cord may be **yellow**, the typical color of single-mode, but it may also be white or another color: it depends on who supplies it. If you do not have fiber at home, no problem: you will see these items again in any network cabinet.

</details>

---

<a id="l10_8"></a>
## 10.8 Explain it in your own words

<a id="e-l10-01"></a>
**Explain it in your own words · E-L10-01** · *open answer*

The owner of the woodworking company asks: “Why don't we use the orange fiber I have in the storeroom, left over from an old job? It wouldn't cost anything.” Answer in 4–6 lines.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- recognizes that orange usually means **old multimode** (OM1 or OM2);
- explains that at **10 Gbit/s** old multimode does not even reach 100 meters (about 33 m for OM1, about 80 m for OM2), much less than the **400 m** needed, because of modal dispersion;
- concludes that **single-mode** is needed, perhaps with a higher initial cost but with enough margin for decades.

**Example:** “The orange fiber is an old generation of multimode. In its wide core the light takes many different paths, and at 10 gigabits the pulses get mixed up before 100 meters: it would not cover the 400 meters between the buildings. Yellow single-mode fiber has a very narrow core, so the light takes just one path and travels for kilometers. It costs a little more now, but it will stay in the conduit for twenty years.”

</details>

---

<a id="l10_r2"></a>
## Summary

- In fiber, bits are **pulses of light**; the light stays in the **core** thanks to **total internal reflection** at the boundary with the **cladding**.
- Advantages: **long distances**, **immunity to interference**, **electrical isolation** between buildings, very high speeds. Links normally use **two fibers**, one per direction.
- **Multimode** (50 or 62.5 µm core, 850 nm, hundreds of meters, aqua or orange jacket). **Single-mode** (core of about 9 µm, laser at 1310 or 1550 nm, kilometers, yellow jacket).
- **Modal dispersion** limits the distance of multimode.
- Standards: **SX/SR** = short-range multimode; **LX/LR** = long-range single-mode; **ER** = extended-range single-mode.
- Connectors: **LC** (the most common on modules), **SC**, **ST**, **MPO**.
- Modules: **SFP** 1G, **SFP+** 10G, **SFP28** 25G, **QSFP+** 40G, **QSFP28** 100G. The module determines the fiber and the distance; **the two ends must match**.
- Never look into a fiber; keep connectors clean; avoid tight bends.

---

<a id="l10_v"></a>
## 10.9 Lesson quiz

Ten questions; the last three review L06, L08, and L09. Note how sure you are of each answer, then check in section 10.10.

<a id="v-l10-01"></a>
### V-L10-01 · single choice

What limits the distance of a multimode fiber?

- **A.** Electromagnetic interference.
- **B.** Crosstalk between the two fibers of the pair.
- **C.** The color of the jacket.
- **D.** Modal dispersion: the rays take different paths and the pulse spreads out.

<a id="v-l10-02"></a>
### V-L10-02 · matching

Match each module to its most suitable use.

| Module | Use |
| --- | --- |
| 1. SFP 1000BASE-SX | a. 10 Gbit/s between two sites 25 km apart |
| 2. SFP+ 10GBASE-LR | b. 1 Gbit/s between two cabinets in the same building, over multimode |
| 3. SFP+ 10GBASE-ER | c. 10 Gbit/s between two buildings 3 km apart |

<a id="v-l10-03"></a>
### V-L10-03 · find the mistake

A technician connects two switches with a single-mode fiber: on one side they put a 10GBASE-LR module, on the other a 10GBASE-SR they had in the storeroom. The link does not come up. What is the mistake?

<a id="v-l10-04"></a>
### V-L10-04 · true or false, with reasons

“Between two buildings, fiber is the better choice even when the distance is less than 100 m.”

<a id="v-l10-05"></a>
### V-L10-05 · single choice

Which connector will you find most often on the SFP modules in switches?

- **A.** RJ-45
- **B.** LC
- **C.** ST
- **D.** MPO

<a id="v-l10-06"></a>
### V-L10-06 · scenario

A data center has to connect two racks that stand side by side, 3 meters apart, at 10 Gbit/s, spending as little as possible. What do you suggest?

<a id="v-l10-07"></a>
### V-L10-07 · open answer

Explain why the **narrow** core of single-mode allows longer distances than the wide core of multimode.

<a id="v-l10-08"></a>
### V-L10-08 · review L09 · single choice

Without Auto-MDIX, which copper cable do you need between two switches?

- **A.** Straight-through
- **B.** Crossover
- **C.** Shielded
- **D.** Any Cat6a

<a id="v-l10-09"></a>
### V-L10-09 · review L08 · single choice

In a spine-leaf network, each leaf has just one link to each spine, for a total of 4 QSFP28 links per leaf. How many spines are there?

- **A.** 1
- **B.** 2
- **C.** 4
- **D.** 8

<a id="v-l10-10"></a>
### V-L10-10 · review L06 · calculation

Between Conti Woodworking's two buildings, at 10 Gbit/s, how long does it ideally take to transfer a 5 GB design file?

---

<a id="l10_s"></a>
## 10.10 Explained solutions

<a id="s-v-l10-01"></a>
### Solution V-L10-01

**Correct answer: D.**

- **A.** Fiber is not affected by electromagnetic interference.
- **B.** Crosstalk is a problem of copper wires that run close together.
- **C.** The color only helps you recognize the type.
- **D.** Correct.

<a id="s-v-l10-02"></a>
### Solution V-L10-02

**1–b, 2–c, 3–a.** SX: multimode, hundreds of meters. LR: single-mode, up to 10 km (3 km is fine). ER: single-mode, up to 40 km (25 km is fine).

<a id="s-v-l10-03"></a>
### Solution V-L10-03

The two ends **do not match**: LR (single-mode, 1310 nm) on one side, SR (multimode, 850 nm) on the other. They use different colors of light and are designed for different fibers. You need two identical modules: with single-mode, two **10GBASE-LR**.

<a id="s-v-l10-04"></a>
### Solution V-L10-04

**True**, in most cases. Distance is not the only criterion: between two buildings, fiber provides **electrical isolation** (no surges, and no grounding problems between separate electrical systems) and **immunity to interference** along an outdoor path. A good answer mentions at least electrical isolation.

<a id="s-v-l10-05"></a>
### Solution V-L10-05

**Correct answer: B.**

- **A.** RJ-45 is the connector for copper (copper SFP modules exist, but they are not the norm).
- **B.** Correct: LC, often in pairs.
- **C.** ST is an old connector, not used on SFPs.
- **D.** MPO is used on high-speed QSFP modules, not on SFPs.

<a id="s-v-l10-06"></a>
### Solution V-L10-06

An SFP+ **DAC** (*Direct Attach Copper*) cable: copper with the modules already on the ends, the cheapest option for a few meters. Alternatively, two SR modules with a short multimode patch cord, which costs more. At 3 meters, Cat6a copper with 10GBASE-T would also be possible, if the switches have 10 Gbit/s RJ-45 ports.

<a id="s-v-l10-07"></a>
### Solution V-L10-07

In the wide core, light follows **many paths** of different lengths: the rays of a single pulse arrive at different times, and the pulse spreads out until it blends into the next one (modal dispersion). In the narrow core there is practically **only one** path: the pulses stay sharp for kilometers.

<a id="s-v-l10-08"></a>
### Solution V-L10-08

**Correct answer: B.**

- **A.** A straight-through cable connects devices of different families.
- **B.** Correct: two switches are both MDI-X.
- **C.** Shielding deals with interference, not with the order of the wires.
- **D.** The category does not change which wires transmit and which receive.

Reread [9.5 in L09](L09_rame.md#l09_5).

<a id="s-v-l10-09"></a>
### Solution V-L10-09

**Correct answer: C.**

- **A.** With only one spine, each leaf would need only one link.
- **B.** With 2 spines, 2 links per leaf are enough.
- **C.** Correct: each leaf is connected to **every** spine, so 4 links to the spines mean 4 spines.
- **D.** With 8 spines, each leaf would need 8 links.

Reread [8.5 in L08](L08_dispositivi_e_topologie.md#l08_5).

<a id="s-v-l10-10"></a>
### Solution V-L10-10

**4 seconds.** 5 GB × 8 = 40 Gbit; 40 ÷ 10 = 4 s. Reread [6.6 in L06](L06_velocita_e_misure.md#l06_6).

---

<a id="l10_k"></a>
## 10.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L10-01 | How does light stay inside the fiber? | Total internal reflection at the boundary between core and cladding |
| K-L10-02 | Core size of multimode and single-mode? | 50 (or 62.5) µm; about 9 µm |
| K-L10-03 | Which one reaches farther, and why? | Single-mode: only one path, no modal dispersion |
| K-L10-04 | Typical jacket colors? | Single-mode yellow; multimode aqua (OM3/OM4) or orange (OM1/OM2) |
| K-L10-05 | What do SR/SX, LR/LX, and ER indicate? | Short-range multimode; long-range single-mode; extended-range single-mode |
| K-L10-06 | SFP, SFP+, SFP28, QSFP+, QSFP28? | 1, 10, 25, 40, 100 Gbit/s |
| K-L10-07 | The golden rule of modules? | The two ends must match: same standard, same fiber, same speed |
| K-L10-08 | Most common connector on SFP modules? | LC |
| K-L10-09 | Why use fiber between two buildings even below 100 m? | Electrical isolation and immunity to interference |

---

<a id="l10_f"></a>
## Lesson sources

- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*: clauses 38 (1000BASE-SX/LX) and 52 (10GBASE-SR/LR/ER), nominal distances.
- IEEE Std 802.3ah-2004, clause 59: 1000BASE-LX10, up to 10 km on single-mode. <https://www.ieee802.org/21/doctree/2006_Meeting_Docs/2006-11_meeting_docs/802.3ah-2004.pdf>.
- ISO/IEC 11801-1:2017, *Information technology — Generic cabling for customer premises — Part 1: General requirements*, with Amendment 1 of 2025: OM and OS fiber classes.
- SFF Committee / SNIA, SFF-8472, *Management Interface for SFP+*, rev. 12.5a, 2026; Cisco, *Cisco SFP Modules for Gigabit Ethernet Applications Data Sheet* and *Cisco 10GBASE SFP+ Modules Data Sheet*, updated as of October 2026.
- Cisco, official exam topics for 200-301 v2.0: objective 1.1.

The distances are the nominal ones from the standards: in a real installation they depend on the quality of the fibers, connectors, and splices. Conti Woodworking is a made-up company.

---

[← Lesson 9 · Copper: signals, cables, and connectors](L09_rame.md) · [Contents](../README.md#contents) · [Lesson 11 · Ethernet: the frame and the MAC address →](L11_ethernet_frame_mac.md)
