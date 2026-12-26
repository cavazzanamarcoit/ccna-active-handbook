<a id="l66"></a>
# Lesson 66 · Final project: the third site

*Part X · Putting it all together*

| | |
| --- | --- |
| **Time** | About six hours, lab included, in **five sessions**. Do not do it all in one day: the schedule is in 66.1, and there is a break between one session and the next. |
| **You need** | Your notebook (a lot), a calculator, and Packet Tracer for the lab in 66.12. |
| **Before this lesson** | Parts I–IX. You do not have to remember everything: each stage tells you which sections to reread. The ones you will use most are [L17 VLSM](L17_subnetting_3.md), [L36 inter-VLAN routing](L36_inter_vlan.md), [L39 OSPF](L39_ospf.md), [L56 extended ACLs](L56_acl_estese.md), and [L59 VPNs](L59_vpn_ipsec.md). |
| **CCNA v2.0 exam** | No new objectives: here you combine the ones you have already studied, from 1.3 (subnetting) to 4.5 (VPNs). Design itself goes **beyond** the exam, but it is the most complete review you can do. |

**By the end of this lesson, you will be able to:**

1. turn a conversation into a list of measurable **requirements** and **constraints**;
2. build a plan of VLANs, IPv4 addresses, and IPv6 prefixes for a new site, without overlapping the existing ones;
3. choose the link between the sites and **justify** your choice, including the alternatives you rejected;
4. write configurations for a router and a switch that match the plan;
5. adapt the **old** site to the arrival of the new one;
6. write and carry out an **acceptance test plan** with tests that must succeed, tests that must fail, and faults you cause on purpose.

---

<a id="l66_1"></a>
## 66.1 Today's problem: a blank sheet of paper

Monday, February 28, 2028, Marta's office. On the desk is the floor plan of a building.

> “Remember the tire store I was talking about? It's happening. The place on the other side of town wasn't right; I found the right one in the next town, forty kilometers away. It will be called **Rossi Tires**. On April 15 the winter tire requirement ends, and everyone rushes to change them. I want to be open **before** that: Saturday, April 8.”

Next to her is **Nadia**, who will run the store. The technician stays standing near the door. You expect the laptop to come out, as always. It doesn't.

“You're designing this one,” the technician tells you. “I'll read it, I'll ask questions, and on the day of the acceptance tests I'll come with you. But the blank sheet is yours.”

So far, every lesson has given you the solution to a problem that was already well defined. A project is different in three ways: nobody tells you **which** tools you need, your choices affect one another, and there is **more than one** acceptable solution.

### The five sessions

| Session | Sections | What you produce in your notebook | Time |
| --- | --- | --- | --- |
| 1 | 66.1–66.4 | requirements, constraints, IPv4 plan | 75 min |
| 2 | 66.5–66.8 | IPv6, cabling, link between sites, services | 80 min |
| 3 | 66.9–66.10 | access matrix and configurations | 90 min |
| 4 | 66.11–66.12 | acceptance test sheet and lab | 90 min |
| 5 | 66.13–66.16 | review and quiz | 35 min |

### How to use this lesson

The work is divided into **nine stages**. Every stage has the same format:

1. the **requirement**: what you have to decide, and what to reread;
2. **your proposal**: a template to copy and fill in **in your notebook**;
3. the **self-check criteria**: questions to answer before you look at the solution;
4. the **reference solution**, with the alternatives that are acceptable and those that are not.

If your proposal is different from ours but meets the criteria, it is a good proposal: keep it in your notebook. For the following stages, though, continue with the reference solution, because the addresses in the next sections are based on it.

<a id="l66_p"></a>
### Take a guess

<a id="p-l66-01"></a>
**Take a guess · P-L66-01** · *prediction*

Which of these decisions will be the **hardest to change** a year from now, with the store open?

- **A.** The password of the customer Wi-Fi.
- **B.** The name of the switch.
- **C.** The position of a line in an ACL.
- **D.** The addressing plan.

<a id="p-l66-02"></a>
**Take a guess · P-L66-02** · *prediction*

One Saturday morning the link between Rossi Tires and the garage goes down, while the store's Internet line keeps working. In a **well-made** design, what happens in the store?

- **A.** Everything stops: the garage is the one that hands out addresses.
- **B.** The shop software does not respond, but the PCs have their addresses and the Internet works.
- **C.** Everything works, including the shop software.
- **D.** Only the customer Wi-Fi works.

The answers will come in sections 66.4 and 66.8.

<a id="l66_r"></a>
### What you need to know already

<a id="r-l66-01"></a>
**Quick check · R-L66-01**

In a VLSM plan, which network do you start with, and why?

<details>
<summary>Feedback</summary>

With the **largest**, then in descending order: this way every block falls on a valid boundary for its size, and no unusable gaps are left. Reread [17.2 in L17](L17_subnetting_3.md#l17_2).

</details>

<a id="r-l66-02"></a>
**Quick check · R-L66-02**

GRE and IPsec: which of the two carries multicast, and which of the two encrypts?

<details>
<summary>Feedback</summary>

**GRE** wraps almost anything, including multicast, but it does not encrypt. **IPsec** encrypts and protects. Together (*GRE over IPsec*) they do both. Reread [59.6 in L59](L59_vpn_ipsec.md#l59_6).

</details>

<a id="r-l66-03"></a>
**Quick check · R-L66-03**

A router with a single port toward the switch has to be the gateway for six VLANs. What is this solution called, and what do you write on each subinterface **before** the IP address?

<details>
<summary>Feedback</summary>

**Router-on-a-stick**. Before the address, you write `encapsulation dot1Q` with the VLAN number. Reread [36.3 in L36](L36_inter_vlan.md#l36_3).

</details>

---

<a id="l66_2"></a>
## 66.2 Requirements, constraints, solutions

Keep these three words separate, because in a conversation they arrive all mixed together.

- A **requirement** is what the network must make possible. “Waiting customers can go online with their phones.”
- A **constraint** is a limit that you did not choose. “We open on April 8.”
- A **solution** is one way to meet the requirement. “Let's set up a Wi-Fi network with the password on a sign.”

People often hand you a solution straight away. Marta's cousin has heard the news and has already sent a message: “Just open a port on the garage's router and you can see the shop software from the Internet.” That is not a requirement. The requirement hidden behind the sentence is “Nadia has to use the shop software from the store”, and there are many ways to get there. When someone gives you a solution, ask: **what is it for?**

### The conversation

Here is the conversation, almost word for word. Read it with a pen in your hand.

> **You:** “Who works in the store, and with what?”
>
> **Nadia:** “At the counter and in the little office behind it there are five of us, each with a PC, plus a printer. In the storeroom, two young workers with handhelds and a label printer, like Giorgio's. In the fitting area there are the wheel balancer and the wheel alignment machine, which connect with a cable, and three tablets.”
>
> **You:** “And three years from now?”
>
> **Marta:** “If things go well, twice as many people. Not three times as many: the building isn't big enough for that.”
>
> **You:** “What about customers?”
>
> **Nadia:** “In April and November there's a line. On the worst days, about fifty people in the waiting room, all with a phone in their hand and some with a laptop too. We need Wi-Fi.”
>
> **Marta:** “But they mustn't see my data. Same as at the garage.”
>
> **You:** “What absolutely has to work?”
>
> **Nadia:** “The shop software. Without it, I don't know which tires I have in stock. And card payments: the reader is connected to the till PC and uses the Internet.”
>
> **Marta:** “And I'd like to see the store's cameras from my office. Four, for now. The seller says to plan for eight.”
>
> **You:** “Phones?”
>
> **Nadia:** “We'll use our cell phones. Maybe a phone system one day, but not now.”
>
> **Marta:** “Two things. First, the cost. At the garage we have two routers and three switches; here, **one and one**, and if something breaks, I accept the risk. Second, nobody over there knows anything about networks. If there's a problem, you have to be able to look at it from here.”
>
> **The technician**, from the door: “The local provider takes three weeks to activate an Internet line with a static public address. For a direct link like the body shop's, they want three months. And R1 has three ports, all in use.”

<a id="q-l66-01"></a>
**Stop and try · Q-L66-01** · *single choice*

Which of these sentences is a **requirement**, and not a constraint or a ready-made solution?

- **A.** “The provider activates a direct link in three months.”
- **B.** “Let's open a port on the router toward the shop software.”
- **C.** “Marta must be able to see the store's cameras from her office.”
- **D.** “The store will have only one router and only one switch.”

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** This is a constraint: a time limit that does not depend on you.
- **B.** This is a solution, and a terrible one: it exposes the shop software to the whole Internet. The requirement behind it is “use the shop software from the store”.
- **C.** Correct: it says what must be possible, for whom, and from where, without saying how.
- **D.** This is a constraint: Marta decided it to keep costs down, and she accepted the risk.

</details>

---

<a id="l66_3"></a>
## 66.3 Stage 1: from conversation to requirements

<a id="ct-l66-01"></a>
**Your turn · CT-L66-01** · Stage 1, requirements and constraints

**Stage requirement.** Turn the conversation in 66.2 into a list that another person could use without having been at the meeting.

**Your proposal.** Copy the template and fill it in. Aim for 8–10 requirements and 5–6 constraints.

| No. | Requirement | How many / who | How I check that it is met |
| --- | --- | --- | --- |
| R1 | … | … | … |

| No. | Constraint | Possible effect on the design |
| --- | --- | --- |
| V1 | … | … |

**Self-check criteria.**

1. Does every requirement have a **number** or a **name** (how many people, which service)? You cannot check “fast Wi-Fi”.
2. For every requirement, can you describe a **test** that says yes or no?
3. Did you also write down what will **not** be done now?
4. Did you find the requirement hidden in Marta's sentence “you have to be able to look at it from here”?

<details>
<summary>Solution</summary>

| No. | Requirement | How many / who | Test |
| --- | --- | --- | --- |
| R1 | The counter and office use the shop software, the printer, and the Internet | 5 PCs and 1 printer today; 10 PCs in three years | from a counter PC, the shop software opens and a page prints |
| R2 | The storeroom uses the shop software from handhelds; labels are sent by the shop software | 2 handhelds and 1 label printer; up to about 8 devices | a handheld opens the shop software, a label comes out |
| R3 | The fitting area uses wired machines and tablets | 2 machines and 3 tablets; up to about 10 | a tablet opens the shop software |
| R4 | Wi-Fi for customers | 50 people at the busiest times | a phone goes online |
| R5 | Customers cannot reach any internal network, at any site | — | the tests toward internal networks **fail** |
| R6 | Cameras recorded in the store, visible to Nadia and to Marta | 4 today, 8 planned, 1 recorder (NVR) | Marta opens the video from the garage |
| R7 | Payments and Internet work even if the garage is unreachable | everyone | disconnect the link between the sites and go online |
| R8 | The network devices are managed from the garage | the technician and you | SSH, logs, and alarms work from the other site |
| R9 | Nobody on the Internet can get into the network devices or the shop software | — | attempts from outside **fail** |

| No. | Constraint | Effect |
| --- | --- | --- |
| V1 | Opening on Saturday, April 8 | no direct link from the provider (three months): you need an Internet line (three weeks) |
| V2 | The router R1 has no free ports | the new link must go through its Internet port |
| V3 | One router and one switch | no redundancy at the site: a risk **accepted by Marta**, to be written down |
| V4 | No expert on site | remote management, clear labels, a console cable left in the cabinet |
| V5 | The existing networks must not be touched | the new addresses must not overlap `192.168.10.0/24` or `192.168.11.0/24` |

**Outside the project, for now:** IP phones, a second router, a second Internet line. Writing this down saves you from hearing “but I thought that…” on opening day.

You may have more or fewer rows. What matters is that R5, R7, and R8 are there: nobody stated them in technical words.

**Not acceptable:** a list of devices (“24-port switch, access points…”). That is the answer to a question you have not written yet.

</details>

> **In the real world · Get the risk in writing.** “If the router breaks, the store has no network until the replacement arrives.” Marta can accept that, because the business is hers. You cannot: your job is to **tell her beforehand** and write it down. One line in the project document, with the date, is worth more than an argument on the day of the failure.

---

<a id="l66_4"></a>
## 66.4 Stage 2: VLANs and the IPv4 plan

Marta and the technician have already set the block: `192.168.30.0/24`, all of it for Rossi Tires. One whole block per site is a valuable habit: from the third number of an address you know right away which town it is in, and one day you will be able to advertise the site with a single line.

Before you divide it, here is a calculation that catches many people out.

<a id="es-l66-01"></a>
**Worked example · ES-L66-01** · how many addresses for 50 customers?

1. **People are not devices.** Fifty people, “some with a laptop too”: let's estimate one and a half devices each. 50 × 1.5 = **75** devices.
2. **Addresses are not freed right away.** Customers who leave the store do not give back their lease (L43): the address stays taken until the lease expires. With an 8-hour lease, someone who came by in the morning is still taking up a place at noon.
3. **The sizes available.** A `/26` has 62 usable addresses: already too few for the 75 devices that are there. A `/25` has 126.
4. **Choice:** `/25`, and a **short** lease of 2 hours, so that addresses go back into circulation.

**The reasoning in brief:** count the devices, add the people who have just left, then choose the size. And adjust the length of the lease too, not just the mask.

<a id="ct-l66-02"></a>
**Your turn · CT-L66-02** · Stage 2, VLANs and VLSM

**Stage requirement.** Divide `192.168.30.0/24` among the networks you need. Reread [17.2](L17_subnetting_3.md#l17_2) for the method and [27.2](L27_vlan.md#l27_2) for VLANs.

**Your proposal.**

| VLAN | Name | Hosts today | Hosts planned | Network and mask | Gateway | Last host |
| --- | --- | --- | --- | --- | --- | --- |
| … | … | … | … | … | … | … |

Decide these too: which VLAN numbers will you use? Where will you put the static addresses? What will you leave free?

**Self-check criteria.**

1. Does every network start at a multiple of its size?
2. Is every network free of overlaps, both with the others and with those of the garage and the body shop?
3. When you counted hosts, did you include the **gateway**?
4. Does the management network have room to grow? At the garage, the `/28` of VLAN 99 is **full**: 14 addresses, 14 assigned.
5. Do the same VLAN numbers mean the same thing at every site?

<details>
<summary>Solution</summary>

| VLAN | Name | Planned (gateway included) | Network | Mask | Gateway | Last host |
| --- | --- | --- | --- | --- | --- | --- |
| 40 | GUEST | more than 75 | `192.168.30.0/25` | 255.255.255.128 | .1 | .126 |
| 99 | MGMT | about 10 | `192.168.30.128/27` | 255.255.255.224 | .129 | .158 |
| 10 | COUNTER | 12 | `192.168.30.160/28` | 255.255.255.240 | .161 | .174 |
| 20 | STOREROOM | 9 | `192.168.30.176/28` | 255.255.255.240 | .177 | .190 |
| 30 | FITTING | 11 | `192.168.30.192/28` | 255.255.255.240 | .193 | .206 |
| 60 | CAMERAS | 10 | `192.168.30.208/28` | 255.255.255.240 | .209 | .222 |
| (50) | VOICE, **reserved** | — | `192.168.30.224/28` | 255.255.255.240 | (.225) | (.238) |
| — | free | — | `192.168.30.240/28` | 255.255.255.240 | — | — |

There are also two VLANs with no IP network: **999 NATIVE** and **998 PARKING**, as at the other sites.

**Why this plan**

- **Same numbers, same meaning.** VLAN 20 is the storeroom at every site. These are separate broadcast domains: between the two towns there is a router, not a trunk, so the matching numbers never touch. But anyone who reads a configuration understands it at once.
- **Management /27.** This is the only network that is larger than it needs to be, and that is deliberate: at the garage, the management `/28` has run out. More access points will arrive here, and maybe a second switch.
- **Counter /28.** Ten PCs, the printer, and the gateway make 12 out of 14. It can handle the growth Marta described. If the store ever outgrew it, the free `/28` at the end is not contiguous with this one, so the plan would have to be redone. That is a limit, and we write it down.
- **Voice reserved, not configured.** You do not create VLAN 50. The plan says who that block belongs to.

**The static addresses**, always at the start of the network, right after the gateway:

| Network | Device | Address |
| --- | --- | --- |
| COUNTER | printer | .162 |
| STOREROOM | label printer | .178 |
| FITTING | wheel balancer, wheel alignment machine | .194, .195 |
| CAMERAS | NVR; cameras | .210; .211–.214 (up to .218) |
| MGMT | `R-TIRES`, `SW-TIRES` | .129, .130 |
| MGMT | (future switches) | .131–.133 |
| MGMT | `AP-TIRES1`, `AP-TIRES2` | .134, .135 |
| MGMT | service laptop | .140 |

**Acceptable alternatives:** a different order for the four `/28`s; a `/28` for management with a contiguous reserve; guests in a block of their own, for example `192.168.31.0/24`, keeping the `/24` for work (more space, but the site takes up two `/24` blocks; because they are contiguous, you can still advertise them with a single line, `192.168.30.0/23`).

**Not acceptable:** guests in a `/26` (62 places for 75 devices); a single `/24` network for everyone (breaks R5); reusing `192.168.11.0/24` because “it's almost empty” (it holds the garage's VOICE and CAMERAS networks); giving `192.168.30.0/25` to a small network and splitting the guests across two blocks.

</details>

Here is the answer to **P-L66-01**: it is **D**. Changing the Wi-Fi password (A) takes a minute, and at the garage it happens every month. The name of the switch (B) changes with one command. An ACL line (C) can be moved by using sequence numbers. Addresses (D), on the other hand, are everywhere: in the gateways, the pools, the ACLs, the routing of the other sites, and the printers configured by hand. That is why you make the plan first, and take your time over it.

<a id="q-l66-02"></a>
**Stop and try · Q-L66-02** · *multiple choice (more than one correct answer)*

A colleague suggests giving one of these blocks to a new VLAN at Rossi Tires. Which ones are **valid as networks** and **free** in the reference plan?

- **A.** `192.168.30.240/28`
- **B.** `192.168.30.232/28`
- **C.** `192.168.30.248/29`
- **D.** `192.168.30.192/27`
- **E.** `192.168.30.240/29`

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct: it is the block that was left free, from .240 to .255.
- **B.** 232 is not a multiple of 16, so it is not the address of a `/28`.
- **C.** Correct: it is the second half of the free block, and 248 is a multiple of 8.
- **D.** It is a valid network, but it covers .192 to .223, that is, FITTING and CAMERAS.
- **E.** Correct: it is the first half of the free block.

</details>

> **End of session 1.** You have requirements, constraints, and an IPv4 plan. When you come back, answer without looking: which requirement forces you to separate the guests? Why is their network a `/25`?

---

<a id="l66_5"></a>
## 66.5 Stage 3: the IPv6 prefixes

The garage's provider delegated the block `2001:db8:4f2a:1000::/56` to Marta ([19.2 in L19](L19_ipv6_prefissi.md#l19_2)): 256 `/64` networks, from `1000` to `10ff`. These are already in use:

| `/64` prefix | Where |
| --- | --- |
| `…:1010::`, `…:1020::`, `…:1030::`, `…:1040::` | garage: OFFICE, GARAGE, STOREROOM, GUEST |
| `…:1050::`, `…:1070::` | garage: MGMT, VOICE |
| `…:1060::` | body shop |
| `…:10f0::` | garage–body shop link |

<a id="ct-l66-03"></a>
**Your turn · CT-L66-03** · Stage 3, IPv6 plan

**Stage requirement.** Choose the prefixes for Rossi Tires. In this stage you do not need to count hosts: you need **order**.

**Your proposal.** Write down: the block reserved for the site; the `/64` of each VLAN that will have IPv6; which VLANs go without it, and why; a `/64` for the link between the sites.

**Self-check criteria.**

1. Are all the prefixes inside `2001:db8:4f2a:1000::/56`?
2. Are they all unused so far?
3. Is the site's block **single and contiguous**, so that one line can represent it?
4. Did you think about where replies to the addresses in the `/56` go? The **garage's** provider routes them to R1, not to the next town.

<details>
<summary>Solution</summary>

The site gets a **/60**: `2001:db8:4f2a:10a0::/60`, that is, 16 networks, from `10a0` to `10af`. The last digit is a reminder of the VLAN number.

| VLAN | Prefix | Gateway | Notes |
| --- | --- | --- | --- |
| 10 COUNTER | `2001:db8:4f2a:10a1::/64` | `::1`, `fe80::1` | active |
| 20 STOREROOM | `2001:db8:4f2a:10a2::/64` | `::1`, `fe80::1` | active |
| 30 FITTING | `2001:db8:4f2a:10a3::/64` | `::1`, `fe80::1` | active |
| 40 GUEST | `2001:db8:4f2a:10a4::/64` | — | **reserved**, not configured |
| 99 MGMT | `2001:db8:4f2a:10a9::/64` | `::1`, `fe80::1` | active |
| 60 CAMERAS | none | — | local devices, a smaller attack surface |
| link to R1 | `2001:db8:4f2a:10f1::/64` | R1 `::1`, R-TIRES `::2` | next to `10f0` |

Check: `10a0` in binary ends with four zeros, so a `/60` can start there. The block runs from `10a0` to `10af`, and none of the prefixes in use (`1010`–`1070`, `10f0`) falls inside it. `10f1` is in the `/56` but outside the `/60`: it is a link, not one of the store's LANs.

**The tricky point: where IPv6 traffic goes out.** That `/56` belongs to the garage's line. If a PC in the store goes out to the Internet with a `10a1` address, the reply comes back **to the garage**. So the store's IPv6 crosses the link between the sites and goes out through R1, while its IPv4, which is translated locally, goes out over the store's own line. If the link goes down, IPv6 to the Internet stops, and programs fall back to IPv4. The guests, the largest group, have no IPv6 for exactly this reason: to keep their traffic off that path.

**Acceptable alternatives:** asking the new town's provider for a **separate** prefix, one that belongs to the store's own line, and going out locally with IPv6 too (cleaner; the price is a second plan and separate filters); starting with IPv4 only and keeping the `/60` reserved, with a note in the document.

**Not acceptable:** prefixes picked at random (`1011`, `1035`…), which cannot be summarized; `fd00::/8` “because it's like 192.168” with no real reason; one `/64` divided among several VLANs (SLAAC would not work, L19).

</details>

---

<a id="l66_6"></a>
## 66.6 Stage 4: devices and cabling

From here on, the site starts to take shape.

<a id="ct-l66-04"></a>
**Your turn · CT-L66-04** · Stage 4, topology and ports

**Stage requirement.** Draw the site: devices, ports, cables, and the type of each port. Then check the **PoE** ([29.5 in L29](L29_bordo_rete.md#l29_5)): four class 3 cameras and two class 4 access points.

**Your proposal.**

| Switch port | Connected to | Access or trunk | VLAN | PoE |
| --- | --- | --- | --- | --- |
| … | … | … | … | … |

PoE budget reserved: ____ W today, ____ W with eight cameras.

**Self-check criteria.**

1. Does every device from stage 1 have a port or an access point?
2. Have you decided what to do with the leftover ports? Will there still be enough in three years?
3. Is the port toward each access point an access port or a trunk? It depends on where the Wi-Fi traffic enters the wired network: you will come back to this in stage 6.
4. Where does the technician plug in when visiting in person?

<details>
<summary>Solution</summary>

One router, `R-TIRES`, from the same series as R1; one 24-port PoE+ switch, `SW-TIRES`, identical to `SW1-OFFICE`; two access points. **Same models**, because you already know the software, the commands, and the spare parts.

| `SW-TIRES` port | Connected to | Type | VLAN |
| --- | --- | --- | --- |
| Fa0/1–5 | counter and office PCs | access | 10 |
| Fa0/6 | printer | access | 10 |
| Fa0/7, Fa0/8 | `AP-TIRES1` (waiting room), `AP-TIRES2` (fitting area and storeroom) | trunk | native 99; 10, 20, 30, 40 |
| Fa0/9 | label printer | access | 20 |
| Fa0/11, Fa0/12 | wheel balancer, wheel alignment machine | access | 30 |
| Fa0/16 | NVR | access | 60 |
| Fa0/17–20 | cameras | access | 60 |
| Fa0/22 | **service port** for the laptop (.140) | access, shut down | 998; moved to 99 and enabled when needed |
| Fa0/24 | `R-TIRES` G0/0/1 | trunk | native 999; 10, 20, 30, 40, 60, 99 |
| Fa0/10, 13–15, 21, 23, Gi0/1–2 | nothing | access, shut down | 998 |

`R-TIRES` G0/0/0 goes to the Internet line; G0/0/2 stays free (for a second line, one day).

(The names Fa0/x are the ones in Packet Tracer; on the real switch the ports are called `GigabitEthernet1/0/x`.)

**The ports in three years.** Today six are left free, plus the two `Gi0` ports. If all five extra PCs **and** all four extra cameras arrived, you would need nine: at that point you need a second switch, and the addresses for it (.131–.133) are already in the plan. This is a limit to write down.

**PoE reserved:** 4 × 15.4 W = 61.6 W; 2 × 30 W = 60 W; total **121.6 W**. With eight cameras, 183.2 W. A 370 W budget like that of `SW1-OFFICE` is more than enough.

**Acceptable alternatives:** a **multilayer** switch that routes between the VLANs in place of the router ([L36](L36_inter_vlan.md#l36)): faster between VLANs, but here almost all the traffic goes to the garage or to the Internet, and the rules would end up split between two devices. Three access points, if the site survey calls for them (L49).

**Not acceptable:** an unmanaged switch “to save money” (no VLANs, so no R5); unused ports left enabled in VLAN 10; a single access point without a site survey, with fifty people in one room.

</details>

<a id="f-l66-01"></a>
**Figure 66.1**

![Diagram of three sites. The garage is connected to the body shop by a direct line and by a backup tunnel over the Internet, and to Rossi Tires by a tunnel over the Internet. The /30s of the links and the body shop's /27 are pieces of the network 192.168.10.0/24.](../figure/L66/F-L66-01.svg)

The complete network after Rossi Tires arrives: three sites, the direct link to the body shop, its backup, and the new tunnel. The block `192.168.10.0/24` is written next to the garage, but not all of it is there: the body shop's `/27` and the three `/30`s of the links are pieces of it.

---

<a id="l66_7"></a>
## 66.7 Stage 5: the link to the garage

After the addresses, this is the most important choice. The shop server is at the garage, behind R1; the store is forty kilometers away.

<a id="ct-l66-05"></a>
**Your turn · CT-L66-05** · Stage 5, the path between sites and routing

**Stage requirement.** Decide **what** carries the traffic between the sites, **how** the routers learn the paths, and **where** traffic to the Internet goes out. Reread [59.6 in L59](L59_vpn_ipsec.md#l59_6), [39.7 in L39](L39_ospf.md#l39_7), and [41.4 in L41](L41_ospfv3.md#l41_4).

**Your proposal.**

| Decision | Choice | Reason | Rejected alternative, and why |
| --- | --- | --- | --- |
| Medium | | | |
| Type of tunnel (if any) | | | |
| Network for the link | | | |
| IPv4 and IPv6 routing | | | |
| Exit to the Internet | | | |

**Self-check criteria.**

1. Will the solution be ready by April 8, and does it work without a free port on R1?
2. Is the data **encrypted**?
3. If you use a routing protocol: do its multicast messages get through the tunnel? And IPv6?
4. How does `R-TIRES` reach R1's public address? The answer must not be “through the tunnel”.
5. If the tunnel goes down, where does a packet from the counter addressed to `192.168.10.170` go?

<details>
<summary>Solution</summary>

| Decision | Choice | Reason |
| --- | --- | --- |
| Medium | Internet line with a static IP address: `192.0.2.66/30`, gateway `192.0.2.65` | three weeks instead of three months; no extra port on R1 |
| Tunnel | **GRE over IPsec**, interface `Tunnel2` on both routers, IKEv2 with the same algorithms as in L59, a **different** key from the body shop's | it carries OSPF, OSPFv3, and IPv6, and it is encrypted |
| Network for the link | `192.168.10.248/30`: R1 `.249`, R-TIRES `.250`; IPv6 `2001:db8:4f2a:10f1::/64` | it was free, next to the other two links |
| Routing | **OSPFv2 and OSPFv3**, process 1, area 0; R-TIRES router ID `3.3.3.3` | the new networks are advertised automatically, in both directions |
| Internet | IPv4 **locally**, with a static default route; IPv6 through R1 | payments do not depend on the garage (R7) |

The router ID `3.3.3.3` belonged to `R3-LAB`, which exists only in the lab: in production it is free.

**Why not the VTI tunnel from L59?** The body shop's tunnel uses `ipsec ipv4` mode: it carries only IPv4, and for a backup that was enough. Here the tunnel is the **main** path and must carry IPv6 too. With GRE, a single interface does everything.

**The question from L41.** “When the third site opens, are we going to rewrite all the IPv6 static routes?” No: you turn on OSPFv3 on the new interfaces, and that's it.

**If the tunnel goes down.** Without the OSPF routes, the only match left for `192.168.10.170` would be the default route: the packet would go to the provider **in clear text**, with a private address inside. The provider would drop it, but it should never get there in the first place. One line prevents this:

```
ip route 192.168.0.0 255.255.0.0 Null0 250
```

`Null0` is an interface that does not physically exist: the router's trash can. As long as OSPF works, its routes win because they are more **specific** than the `/16`. When they disappear, internal traffic ends up in the trash can and not on the Internet.

**And at the other end?** The same reasoning applies to R1: with the tunnel down, traffic for `192.168.30.0/24` would follow its default route. So R1 gets a discard route too, `ip route 192.168.30.0 255.255.255.0 Null0 250`, and a twin for the IPv6 `/60`. This second route also prevents packets from bouncing back and forth: the provider sends the whole `/56` to R1, and R1, with no path to the store, would send the store's packets back to the provider.

**Acceptable alternatives:** a point-to-point link from the provider, if there were three months and a port (you would need a module, or a switch in front of R1); a VTI for IPv4, with a stated decision to give up IPv6; **static routes** instead of OSPF: with a single path they work, but they have to be written on three routers, and the body shop would learn nothing on its own.

**Not acceptable:** opening a port on R1 toward the shop software (the cousin's advice: it breaks R9); GRE **without** IPsec (encapsulated, not encrypted); sending all of the store's Internet traffic through the garage (breaks R7); a “virtual” trunk that joins the VLANs of the two towns into a single broadcast domain.

</details>

<a id="f-l66-02"></a>
**Figure 66.2**

![R-TIRES looks at its table: traffic for the garage's networks goes into the encrypted tunnel without changing address; everything else goes out to the Internet with a translated address. When the tunnel is down, traffic for the private networks is dropped.](../figure/L66/F-L66-02.svg)

Two packets from the same counter PC: the one for the shop software enters the tunnel, the one for the Internet goes out over the store's line with a translated address.

> **Under the hood · How much two envelopes weigh.** A 1400-byte packet gets 4 bytes of GRE, then the ESP padding and headers (with AES-CBC and SHA-256), and a new 20-byte IP header: in transport mode the total is **1468** bytes, or 1476 if there is a NAT along the way. That fits in 1500. This is why the tunnel has `ip mtu 1400`. The line `ip tcp adjust-mss 1360` does the same job for TCP: 1400 minus 20 for IP and 20 for TCP. For IPv6, which has a 40-byte header, the value is 1340.

<a id="q-l66-03"></a>
**Stop and try · Q-L66-03** · *read an output*

“For completeness”, a colleague adds the WAN network to OSPF on R1: `network 198.51.100.36 0.0.0.3 area 0`. A few seconds later this appears on R-TIRES, and it repeats every minute:

```
%TUN-5-RECURDOWN: Tunnel2 temporarily disabled due to recursive routing
%LINEPROTO-5-UPDOWN: Line protocol on Interface Tunnel2, changed state to down
```

What happened?

- **A.** R-TIRES is reaching the other end of the tunnel **through the tunnel**.
- **B.** The pre-shared key has expired, and IKE tries to renegotiate it every minute.
- **C.** The two routers have the same router ID, and OSPF tears down the adjacency.
- **D.** The tunnel's MTU is too high, and the large packets are lost.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct. R-TIRES has learned the network `198.51.100.36/30` from OSPF, and it is more specific than the default route: to reach R1, the router would have to use the tunnel, which can exist only if it can reach R1. IOS notices and takes the tunnel down; the route disappears, the tunnel comes back up, and the cycle starts again. The rule: **never advertise the outside network inside the tunnel**. It is the same trap as the host route in L59.
- **B.** A key problem would not produce a *recursive routing* message.
- **C.** With identical router IDs, OSPF reports a duplicate and the adjacency does not form; the tunnel stays up.
- **D.** A wrong MTU makes large packets get lost or leaves OSPF stuck in ExStart, but it does not generate this message.

</details>

---

<a id="l66_8"></a>
## 66.8 Stage 6: the services

You have four services to place: addresses, names, the exit to the Internet, and Wi-Fi. For each one the question is the same: **does it belong in the store or at the garage?** And what happens when the tunnel goes down?

<a id="ct-l66-06"></a>
**Your turn · CT-L66-06** · Stage 6, DHCP, DNS, NAT, Wi-Fi, time, and logs

**Stage requirement.** Fill in the table. Reread [43.5](L43_dhcpv4.md#l43_5) for the pools, [45.5](L45_nat.md#l45_5) for PAT, and [50.4](L50_architetture_wireless.md#l50_4) for FlexConnect.

| Service | Where it is | With the tunnel down | Details (pool, ACL, SSID…) |
| --- | --- | --- | --- |
| DHCP | | | |
| DNS | | | |
| NAT/PAT | | | |
| Wi-Fi | | | |
| NTP, syslog, SNMP, AAA | | | |

**Self-check criteria.**

1. Do the pools exclude all the static addresses from stage 2?
2. Which VLANs must **not** go out to the Internet?
3. Is traffic to `192.168.10.170` translated? Should it be?
4. Does guest data go the long way around through the garage, or does it go out locally?

<details>
<summary>Solution</summary>

**DHCP: in the store, on R-TIRES.** A relay to R1 would work, but with the tunnel down, PCs could no longer get an address (breaks R7).

| Pool | Excluded | Handed out | Lease time |
| --- | --- | --- | --- |
| COUNTER | .161–.162 | .163–.174 (12) | 1 day |
| STOREROOM | .177–.178 | .179–.190 (12) | 1 day |
| FITTING | .193–.195 | .196–.206 (11) | 1 day |
| GUEST | .1–.9 | .10–.126 (117) | 2 hours |

Management and cameras have only static addresses, so they have no pool.

**DNS: R-TIRES answers its own clients**. It knows the name `shopapp.rossisgarage.example` and forwards everything else to `203.0.113.53`, as R1 does ([44.7 in L44](L44_dns.md#l44_7)). First, check that this server also accepts queries from the new line: providers' DNS servers often answer only their own customers.

**NAT: PAT on G0/0/0**, for everyone except the **cameras**, as at the garage (L45). ACL 1 is the selector, with three lines: `192.168.30.0/25` (guests), `192.168.30.128/26` (management, counter, storeroom), and `192.168.30.192/28` (fitting). Toward the garage, **nothing is translated**: `Tunnel2` is not `ip nat outside`, so NAT does not touch that traffic.

**Wi-Fi: access points in FlexConnect mode**, controlled by `WLC-GARAGE` (`192.168.10.232`) through the tunnel. The data enters the wired network **locally**, in the right VLAN: that is why the ports are trunks, with native VLAN 99. The SSIDs are the same, `Rossi-Staff` and `Rossi-Customers`: anyone coming from the garage connects without doing anything. With the tunnel down, the customer Wi-Fi keeps going. Employees who are already connected stay connected until their session expires, but for **new** logins to `Rossi-Staff`, the server that checks the credentials is at the garage and does not answer. This limit is accepted: at the counter, the PCs are wired.

**Management: at the garage.** Time from R1 (`192.168.10.237`); logs, SNMP, TACACS+, and backup copies on `SRV-MGMT` (`192.168.10.234`). The local user `emergency` stays on the router, for when the tunnel is down.

**Acceptable alternatives:** cloud-managed access points; a public DNS server for guests only; a small log server in the store as well.

**Not acceptable:** DHCP only at the garage; APs in *local* mode, with guest data crossing the tunnel, going out through R1, and using up the garage's line; translating addresses inside the tunnel (the shop software's logs would see a single address for the whole store).

</details>

Here is the answer to **P-L66-02**: it is **B**. The shop software is at the other site, so C is impossible without a local copy. But addresses, names, and the exit to the Internet are provided by R-TIRES: A describes a design with DHCP far away, and D forgets that the counter PCs use the same exit as the customers.

<a id="q-l66-04"></a>
**Stop and try · Q-L66-04** · *single choice*

An app on the counter PCs opens both the shop software and an external website. With which **source** addresses do the packets arrive at the shop server and at the website?

- **A.** `192.0.2.66` at both.
- **B.** `192.0.2.66` at the shop server, `198.51.100.37` at the website.
- **C.** `192.168.10.250` at the shop server, `192.0.2.66` at the website.
- **D.** The PC's private address at the shop server, `192.0.2.66` at the website.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** PAT acts only on traffic that leaves through G0/0/0, not on traffic that enters the tunnel.
- **B.** `198.51.100.37` is R1's address: the store's IPv4 traffic does not go out there.
- **C.** `.250` is the tunnel's address: a device that routes a packet does not replace the source with its own address.
- **D.** Correct: routed without translation toward the garage, translated toward the Internet.

</details>

> **End of session 2.** You are halfway: stop here, even until tomorrow. When you come back, answer without looking: which block does Rossi Tires have? Which network does the tunnel use? Why is DHCP in the store? What does the route to `Null0` do?

---

<a id="l66_9"></a>
## 66.9 Stage 7: security

<a id="ct-l66-07"></a>
**Your turn · CT-L66-07** · Stage 7, who can talk to whom

**Stage requirement.** Start with a **matrix**: who can reach what. Only then write the ACLs. After that come the protections on the switch and on the network devices themselves. Reread [56.5](L56_acl_estese.md#l56_5) and [56.7](L56_acl_estese.md#l56_7) for ACLs, and [57.3](L57_port_security.md#l57_3), [58.6](L58_snooping_dai.md#l58_6), and [28.4](L28_trunk.md#l28_4) for the switch.

**Your proposal.** Fill in every box with “yes”, “no”, or “only…”.

| From \ to | Shop software | Internal networks | NVR | Internet |
| --- | --- | --- | --- | --- |
| COUNTER | | | | |
| STOREROOM and FITTING | | | | |
| GUEST | | | | |
| CAMERAS | | | | |
| Internet | | | | — |

Then list: the protections for the PC ports; those for the access point ports; who can open an SSH session on the network devices; and what has to change **at the garage**.

**Self-check criteria.**

1. Do the inbound ACLs let **DHCP** and **DNS** through to the router?
2. Can the NVR **reply** to Marta? An ACL looks at replies too.
3. Can the **garage's** guests reach the **store's** network? The rules for them were written when `192.168.30.0/24` did not exist.
4. Does IPv6 have its own ACLs, or have you locked the door and left the window open?
5. Devices with a static address are not in the DHCP snooping binding table: do they get past DAI?

<details>
<summary>Solution</summary>

| From \ to | Shop software | Internal networks | NVR | Internet |
| --- | --- | --- | --- | --- |
| COUNTER | yes | yes | yes | yes |
| STOREROOM and FITTING | HTTPS only | no | no | yes |
| GUEST | no | no | no | yes |
| CAMERAS | no | only replies to COUNTER and to Marta's office | — | no |
| Internet | no | no | no | — |

**ACLs on R-TIRES**, all inbound, close to the source:

- `GUEST-IN` on `.40`: DHCP; DNS to the gateway; a deny toward the **three entire private blocks**, which also protects sites that do not exist yet; then the Internet.
- `PRODUCTION-IN` on `.20` and `.30`: DHCP, DNS, HTTPS to the shop software, replies from the label printer, a deny toward `192.168.0.0/16`, then the Internet. It has a twin for IPv6.
- `CAMERAS-IN` on `.60`: replies from the NVR (`established`), time from the gateway, nothing else.
- `INTERNET-IN` on G0/0/0: no **new** TCP connections from outside, no DNS or SNMP to the router, ESP only from R1. It is stricter than the ACL with the same name on R1 (L56), which denies only SNMP. Denying DNS matters: the router acts as a DNS server, and without a filter it would answer **anyone** on the Internet.
- `INTERNET-IN-V6` on `Tunnel2`. In IPv6 there is no NAT: the store's PCs have global addresses, reachable from the Internet **through R1**, which does not yet filter inbound IPv6 traffic: you will add that filter in [73.8](L73_sicurezza_avanzata.md#l73_8). The ACL accepts OSPFv3, ICMPv6, and Marta's networks; from the rest of the world it accepts only TCP replies and UDP to the high ports, the ones replies come back to.

**Switch.** On the PC ports: PortFast, BPDU guard, port security with *sticky*, DHCP snooping with a rate limit, RA guard. DAI on VLANs 10, 20, and 30, with an ARP ACL for the four static addresses. CDP and LLDP turned off toward the cameras. The **access point** ports are an exception: no port security, because there are dozens of MAC addresses behind them, and they are trusted for DAI. The reason is that the binding table ties each device to the port where it asked for its address ([58.6](L58_snooping_dai.md#l58_6)): a device that moves from one access point to the other changes port, and its genuine ARP messages could be dropped. For snooping, though, these ports stay **untrusted**: no DHCP server should ever answer from there.

**Management.** SSH only, and only from the garage's VLAN 99 (`192.168.10.224/28`) and the store's (`192.168.30.128/27`); TACACS+ with a local fallback; a TACACS+ key and local passwords different from the garage's.

**At the garage** (`GUEST-IN`, `STOREROOM-IN`)**.** On `R1-GARAGE` **and** on `R2-GARAGE` (the ACLs must be identical, L56), the storeroom and the guests get one more line: a deny toward `192.168.30.0/24`. Without it, the final `permit` would let them into the store through the tunnel. The guests' IPv6 ACL, on the other hand, does not change: it already denies the whole `/56`, which includes the store's block. And while you reread the rules, you find something that was forgotten: R1 acts as a DNS server too (L44), but its `INTERNET-IN` does not filter port 53. You fix that now. An inbound IPv6 filter on R1's line goes on the list of open work instead: that is a topic for [L73](L73_sicurezza_avanzata.md#l73). `BODYSHOP-IN` ([65.8](L65_troubleshooting.md#l65_8)) does not change: everything the body shop's LAN sends to the store is permitted by its line 10.

**Acceptable alternatives:** filtering the COUNTER network too, permitting only what it uses (more secure, more maintenance); a stateful firewall in place of `INTERNET-IN` (L73).

**Not acceptable:** “the guests are in another VLAN, so they are isolated”: the router routes between VLANs until an ACL forbids it. Also not acceptable: a temporary `permit ip any any` on G0/0/0, “we'll fix it later”.

</details>

<a id="q-l66-05"></a>
**Stop and try · Q-L66-05** · *single choice*

You have finished Rossi Tires and have not touched the garage's ACLs. A customer sitting in the waiting room **at the garage** (VLAN 40) tries to open the store's printer, `192.168.30.162`. What happens to the customer's packets on R1? The ACL for the guests denies `192.168.10.0 0.0.1.255` and then permits everything else.

- **A.** They are dropped by the implicit `deny`.
- **B.** They get through, and enter the tunnel thanks to the OSPF route.
- **C.** They are dropped because the tunnel does not carry guest traffic.
- **D.** They go out to the Internet with a translated address, because the destination is not at the garage.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The final `permit` comes before the implicit `deny`.
- **B.** Correct. `192.168.10.0 0.0.1.255` covers `192.168.10.0`–`192.168.11.255`; `192.168.30.162` is outside it. Opening a new site forces you to **reread the rules of the old ones**.
- **C.** The tunnel carries everything that routing sends to it: it does not know who is a guest.
- **D.** R1 has an OSPF route for `192.168.30.160/28`, more specific than the default route: the packet enters the tunnel.

</details>

---

<a id="l66_10"></a>
## 66.10 Stage 8: the configurations

<a id="ct-l66-08"></a>
**Your turn · CT-L66-08** · Stage 8, from the design to the commands

**Stage requirement.** Write the configurations of `R-TIRES` and `SW-TIRES`, and the **additions** for the garage. Work in blocks, in the order in which you would use them: identity and access; interfaces; tunnel; routing; services; filters; management.

**Where to find the models.** You have already written almost every block: only the names and numbers change.

| Block | Model to reread |
| --- | --- |
| name, users, SSH | [25.7](L25_configurazione_base_ssh.md#l25_7) |
| subinterfaces | [36.3](L36_inter_vlan.md#l36_3) |
| IKEv2 and tunnel | [59.6](L59_vpn_ipsec.md#l59_6), with the differences explained after the table |
| OSPFv2 and OSPFv3 | [39.10](L39_ospf.md#l39_10), [41.4](L41_ospfv3.md#l41_4) |
| DHCP, DNS, PAT | [43.5](L43_dhcpv4.md#l43_5), [44.7](L44_dns.md#l44_7), [45.5](L45_nat.md#l45_5) |
| IPv4 and IPv6 ACLs | [56.7](L56_acl_estese.md#l56_7), [56.8](L56_acl_estese.md#l56_8) |
| time, logs, SNMP | [46.6](L46_syslog_ntp.md#l46_6), [46.4](L46_syslog_ntp.md#l46_4), [47.6](L47_snmp.md#l47_6) |
| AAA and VTY lines | [54.6](L54_aaa.md#l54_6), [55.8](L55_acl_standard.md#l55_8) |
| VLANs, trunks, ports | [27.4](L27_vlan.md#l27_4), [28.5](L28_trunk.md#l28_5), [29.8](L29_bordo_rete.md#l29_8) |
| port security, snooping, DAI, RA guard | [57.3](L57_port_security.md#l57_3), [58.5](L58_snooping_dai.md#l58_5), [58.6](L58_snooping_dai.md#l58_6), [58.7](L58_snooping_dai.md#l58_7) |

Compared with `Tunnel1` in L59, only a few lines are **new**: `tunnel mode gre ip` instead of `tunnel mode ipsec ipv4`; `mode transport` in the transform set instead of `mode tunnel`; and the IPv6 counterparts `ipv6 mtu` and `ipv6 tcp adjust-mss`.

**Your proposal.** One text file per device. It does not have to be perfect: it has to be **yours**. Only then compare it with ours, block by block.

**Self-check criteria.**

1. Does every number come from a table in an earlier stage? No addresses “from memory”.
2. On every subinterface, does `encapsulation` come before `ip address`?
3. Is every name you use (ACL, profile, transform set) spelled **identically** where it is defined and where it is applied?
4. Is `ip nat inside` missing on exactly the VLAN that must not reach the Internet?
5. Is every ACL also **applied**?
6. Is the step that could lock you out (`access-class`, AAA) the last one?

<details>
<summary>Solution</summary>

**The order of the work.** The two new devices are prepared **on the bench**, from the console, a few days ahead. At the garage, the ACL lines are added first, and then the tunnel. The other way around, guests and the storeroom would have an open path to the store for a few minutes.

**R-TIRES, part 1: identity, interfaces, tunnel.** The RSA keys for SSH are generated by hand, after `hostname` and `ip domain-name` (`crypto key generate rsa modulus 2048`), and they do not appear in the configuration. All the passwords are **examples**: they must be changed.

```
hostname R-TIRES
service timestamps log datetime msec localtime show-timezone
clock timezone CET 1 0
clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
enable secret Example-Only-Lab-11
username emergency privilege 15 secret Example-Only-Lab-12
ip domain-name rossisgarage.example
ip ssh version 2
no ip http server
no ip http secure-server
ipv6 unicast-routing
ipv6 router ospf 1
 router-id 3.3.3.3
 passive-interface default
!
interface GigabitEthernet0/0/0
 description Internet WAN - static IP from the provider
 ip address 192.0.2.66 255.255.255.252
 ip nat outside
 ip access-group INTERNET-IN in
 no cdp enable
 no shutdown
!
interface GigabitEthernet0/0/1
 description Trunk to SW-TIRES Fa0/24
 no ip address
 no shutdown
interface GigabitEthernet0/0/1.10
 description COUNTER
 encapsulation dot1Q 10
 ip address 192.168.30.161 255.255.255.240
 ip nat inside
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:4f2a:10a1::1/64
 ipv6 ospf 1 area 0
interface GigabitEthernet0/0/1.20
 description STOREROOM
 encapsulation dot1Q 20
 ip address 192.168.30.177 255.255.255.240
 ip nat inside
 ip access-group PRODUCTION-IN in
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:4f2a:10a2::1/64
 ipv6 traffic-filter PRODUCTION-IN-V6 in
 ipv6 ospf 1 area 0
interface GigabitEthernet0/0/1.30
 description FITTING
 encapsulation dot1Q 30
 ip address 192.168.30.193 255.255.255.240
 ip nat inside
 ip access-group PRODUCTION-IN in
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:4f2a:10a3::1/64
 ipv6 traffic-filter PRODUCTION-IN-V6 in
 ipv6 ospf 1 area 0
interface GigabitEthernet0/0/1.40
 description GUEST
 encapsulation dot1Q 40
 ip address 192.168.30.1 255.255.255.128
 ip nat inside
 ip access-group GUEST-IN in
interface GigabitEthernet0/0/1.60
 description CAMERAS - no Internet access
 encapsulation dot1Q 60
 ip address 192.168.30.209 255.255.255.240
 ip access-group CAMERAS-IN in
interface GigabitEthernet0/0/1.99
 description MGMT
 encapsulation dot1Q 99
 ip address 192.168.30.129 255.255.255.224
 ip nat inside
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:4f2a:10a9::1/64
 ipv6 ospf 1 area 0
interface GigabitEthernet0/0/1.999
 encapsulation dot1Q 999 native
interface GigabitEthernet0/0/2
 description FREE
 shutdown
!
crypto ikev2 proposal PROP-AES
 encryption aes-cbc-256
 integrity sha256
 group 14
crypto ikev2 policy POL-AES
 proposal PROP-AES
crypto ikev2 keyring KEYS-VPN
 peer GARAGE
  address 198.51.100.37
  pre-shared-key Example-Only-Lab-13
crypto ikev2 profile PROF-GARAGE
 match identity remote address 198.51.100.37 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KEYS-VPN
crypto ipsec transform-set TS-GRE esp-aes 256 esp-sha256-hmac
 mode transport
crypto ipsec profile IPSEC-GARAGE
 set transform-set TS-GRE
 set ikev2-profile PROF-GARAGE
!
interface Tunnel2
 description Main VPN to R1-GARAGE
 ip address 192.168.10.250 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 ipv6 address fe80::2 link-local
 ipv6 address 2001:db8:4f2a:10f1::2/64
 ipv6 mtu 1400
 ipv6 tcp adjust-mss 1340
 ipv6 traffic-filter INTERNET-IN-V6 in
 ipv6 ospf 1 area 0
 tunnel source GigabitEthernet0/0/0
 tunnel mode gre ip
 tunnel destination 198.51.100.37
 tunnel protection ipsec profile IPSEC-GARAGE
```

The OSPFv3 process is written **before** the interfaces: this way it has the right router ID from the very first moment, and you do not need to restart it.

**R-TIRES, part 2: routing, services, filters, management.**

```
router ospf 1
 router-id 3.3.3.3
 passive-interface default
 no passive-interface Tunnel2
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.10.248 0.0.0.3 area 0
ipv6 router ospf 1
 no passive-interface Tunnel2
!
ip route 0.0.0.0 0.0.0.0 192.0.2.65
ip route 192.168.0.0 255.255.0.0 Null0 250
!
ip dhcp excluded-address 192.168.30.161 192.168.30.162
ip dhcp excluded-address 192.168.30.177 192.168.30.178
ip dhcp excluded-address 192.168.30.193 192.168.30.195
ip dhcp excluded-address 192.168.30.1 192.168.30.9
ip dhcp pool COUNTER
 network 192.168.30.160 255.255.255.240
 default-router 192.168.30.161
 dns-server 192.168.30.161
 domain-name rossisgarage.example
 lease 1
ip dhcp pool STOREROOM
 network 192.168.30.176 255.255.255.240
 default-router 192.168.30.177
 dns-server 192.168.30.177
 domain-name rossisgarage.example
 lease 1
ip dhcp pool FITTING
 network 192.168.30.192 255.255.255.240
 default-router 192.168.30.193
 dns-server 192.168.30.193
 domain-name rossisgarage.example
 lease 1
ip dhcp pool GUEST
 network 192.168.30.0 255.255.255.128
 default-router 192.168.30.1
 dns-server 192.168.30.1
 lease 0 2
!
ip domain-lookup
ip name-server 203.0.113.53
ip host shopapp.rossisgarage.example 192.168.10.170
ip dns server
!
access-list 1 remark Who may reach the Internet
access-list 1 permit 192.168.30.0 0.0.0.127
access-list 1 permit 192.168.30.128 0.0.0.63
access-list 1 permit 192.168.30.192 0.0.0.15
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
!
ip access-list extended GUEST-IN
 10 permit udp any eq bootpc any eq bootps
 20 permit udp 192.168.30.0 0.0.0.127 host 192.168.30.1 eq domain
 30 permit tcp 192.168.30.0 0.0.0.127 host 192.168.30.1 eq domain
 40 deny ip any 10.0.0.0 0.255.255.255
 50 deny ip any 172.16.0.0 0.15.255.255
 60 deny ip any 192.168.0.0 0.0.255.255
 70 permit ip 192.168.30.0 0.0.0.127 any
ip access-list extended PRODUCTION-IN
 10 permit udp any eq bootpc any eq bootps
 20 permit udp any host 192.168.30.177 eq domain
 25 permit tcp any host 192.168.30.177 eq domain
 30 permit udp any host 192.168.30.193 eq domain
 35 permit tcp any host 192.168.30.193 eq domain
 40 permit tcp any host 192.168.10.170 eq 443
 50 permit tcp host 192.168.30.178 host 192.168.10.170 established
 60 deny ip any 192.168.0.0 0.0.255.255
 70 permit ip any any
ip access-list extended CAMERAS-IN
 10 permit tcp host 192.168.30.210 192.168.30.160 0.0.0.15 established
 20 permit tcp host 192.168.30.210 192.168.10.160 0.0.0.31 established
 30 permit udp 192.168.30.208 0.0.0.15 host 192.168.30.209 eq ntp
 40 deny ip any any
ip access-list extended INTERNET-IN
 10 permit tcp any host 192.0.2.66 established
 20 deny tcp any any
 30 deny udp any any eq domain
 40 deny udp any any eq snmp
 50 permit udp any host 192.0.2.66
 60 permit esp host 198.51.100.37 host 192.0.2.66
 70 permit icmp any host 192.0.2.66
ipv6 access-list PRODUCTION-IN-V6
 permit icmp any any nd-ns
 permit icmp any any nd-na
 permit tcp any host 2001:db8:4f2a:1010::10 eq 443
 deny ipv6 any 2001:db8:4f2a::/48
 permit ipv6 any any
ipv6 access-list INTERNET-IN-V6
 permit 89 any any
 permit icmp any any
 permit ipv6 2001:db8:4f2a:1000::/56 any
 permit tcp any any established
 permit udp any any gt 1023
!
ntp server 192.168.10.237 source GigabitEthernet0/0/1.99
logging buffered 64000 informational
logging trap informational
logging source-interface GigabitEthernet0/0/1.99
logging host 192.168.10.234
access-list 10 permit host 192.168.10.234
snmp-server view ALL iso included
snmp-server group MGMT v3 priv read ALL access 10
snmp-server host 192.168.10.234 version 3 priv panel
snmp-server trap-source GigabitEthernet0/0/1.99
snmp-server enable traps
!
aaa new-model
tacacs server SRV-MGMT
 address ipv4 192.168.10.234
 key Example-Key-Lab-7
aaa group server tacacs+ MGMT-TACACS
 server name SRV-MGMT
ip tacacs source-interface GigabitEthernet0/0/1.99
aaa authentication login default group MGMT-TACACS local
aaa authentication login CONSOLE local
aaa authorization exec default group MGMT-TACACS local
aaa accounting exec default start-stop group MGMT-TACACS
aaa accounting commands 15 default start-stop group MGMT-TACACS
!
ip access-list standard MGMT-VTY
 permit 192.168.10.224 0.0.0.15
 permit 192.168.30.128 0.0.0.31
ipv6 access-list MGMT-VTY-V6
 permit ipv6 2001:db8:4f2a:1050::/64 any
 permit ipv6 2001:db8:4f2a:10a9::/64 any
line console 0
 login authentication CONSOLE
 exec-timeout 10 0
line vty 0 15
 access-class MGMT-VTY in
 ipv6 access-class MGMT-VTY-V6 in
 transport input ssh
 exec-timeout 10 0
```

There are two things you will not see in the configuration: the SNMPv3 user `panel`, which is created with `snmp-server user` and which IOS does not show ([47.6](L47_snmp.md#l47_6)), and the RSA keys. Make a note of both: you will need them in the next lesson.

**SW-TIRES.**

```
hostname SW-TIRES
service timestamps log datetime msec localtime show-timezone
clock timezone CET 1 0
clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
enable secret Example-Only-Lab-14
username emergency privilege 15 secret Example-Only-Lab-15
ip domain-name rossisgarage.example
ip ssh version 2
spanning-tree mode rapid-pvst
!
vlan 10
 name COUNTER
vlan 20
 name STOREROOM
vlan 30
 name FITTING
vlan 40
 name GUEST
vlan 60
 name CAMERAS
vlan 99
 name MGMT
vlan 998
 name PARKING
vlan 999
 name NATIVE
!
interface Vlan1
 shutdown
interface Vlan99
 ip address 192.168.30.130 255.255.255.224
 no shutdown
ip default-gateway 192.168.30.129
!
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,40
no ip dhcp snooping information option
arp access-list FIXED-COUNTER
 permit ip host 192.168.30.162 mac host 0200.0030.0162
arp access-list FIXED-STOREROOM
 permit ip host 192.168.30.178 mac host 0200.0030.0178
arp access-list FIXED-FITTING
 permit ip host 192.168.30.194 mac host 0200.0030.0194
 permit ip host 192.168.30.195 mac host 0200.0030.0195
ip arp inspection filter FIXED-COUNTER vlan 10
ip arp inspection filter FIXED-STOREROOM vlan 20
ip arp inspection filter FIXED-FITTING vlan 30
ipv6 nd raguard policy PORTS-HOST
 device-role host
!
interface FastEthernet0/24
 description Trunk to R-TIRES G0/0/1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,60,99,999
 switchport nonegotiate
 ip dhcp snooping trust
 ip arp inspection trust
!
interface range FastEthernet0/1 - 6 , FastEthernet0/9 , FastEthernet0/11 - 12
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 10
 ipv6 nd raguard attach-policy PORTS-HOST
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range FastEthernet0/1 - 5
 description COUNTER
 switchport access vlan 10
interface FastEthernet0/6
 description COUNTER printer 192.168.30.162
 switchport access vlan 10
interface FastEthernet0/9
 description STOREROOM label printer 192.168.30.178
 switchport access vlan 20
interface range FastEthernet0/11 - 12
 description FITTING wheel balancer (11) and alignment (12)
 switchport access vlan 30
!
interface range FastEthernet0/7 - 8
 description AP-TIRES in FlexConnect
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,40,99
 switchport nonegotiate
 ip dhcp snooping limit rate 50
 ip arp inspection trust
 ipv6 nd raguard attach-policy PORTS-HOST
 spanning-tree portfast trunk
 spanning-tree bpduguard enable
!
interface range FastEthernet0/16 - 20
 description CAMERAS - NVR on 16
 switchport mode access
 switchport access vlan 60
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 no cdp enable
 no lldp transmit
 no lldp receive
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/10 , FastEthernet0/13 - 15 , FastEthernet0/21 - 23 , GigabitEthernet0/1 - 2
 description FREE
 switchport mode access
 switchport access vlan 998
 shutdown
interface FastEthernet0/22
 description SERVICE PORT - turn on in VLAN 99 only when needed
!
ip arp inspection vlan 10,20,30
ntp server 192.168.30.129
logging trap informational
logging host 192.168.10.234
```

After this come the same SNMP, AAA, and line blocks as on R-TIRES, with an identical `MGMT-VTY` (its IPv6 counterpart is not needed: the switch has no IPv6 addresses). The source interface is `Vlan99`. DAI is turned on last, when the trusted ports and the ARP ACLs are already in place.

**At the garage, step 1: the ACLs, on R1-GARAGE and, identical, on R2-GARAGE.** Start with `show access-lists`: the new line must land **before** the final `permit`. Today `STOREROOM-IN` contains lines 5, 10, 15 (the printer's, from L63), 20, and 30; `GUEST-IN` contains 10, 15, 16, 20, and 30. In both, 25 is free:

```
ip access-list extended STOREROOM-IN
 25 deny ip 192.168.10.192 0.0.0.15 192.168.30.0 0.0.0.255
ip access-list extended GUEST-IN
 25 deny ip 192.168.10.0 0.0.0.127 192.168.30.0 0.0.0.255
```

On R1 only (R2 has neither IPv6 nor an Internet line), add the same kind of line to the storeroom's IPv6 ACL, plus the DNS filter. To see the sequence numbers, use `show ipv6 access-list`. If the final `permit` is number 30:

```
ipv6 access-list STOREROOM-IN-V6
 sequence 25 deny ipv6 2001:db8:4f2a:1030::/64 2001:db8:4f2a:10a0::/60
ip access-list extended INTERNET-IN
 15 deny udp any any eq domain
 16 deny tcp any any eq domain
```

**At the garage, step 2: the tunnel, on R1-GARAGE only.** The rest of the configuration does not change: `PROP-AES` and `POL-AES` have existed since L59, and the line `network 192.168.10.0 0.0.0.255 area 0` already includes the `Tunnel2` network.

```
crypto ikev2 keyring KEYS-VPN
 peer TIRES
  address 192.0.2.66
  pre-shared-key Example-Only-Lab-13
crypto ikev2 profile PROF-TIRES
 match identity remote address 192.0.2.66 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KEYS-VPN
crypto ipsec transform-set TS-GRE esp-aes 256 esp-sha256-hmac
 mode transport
crypto ipsec profile IPSEC-TIRES
 set transform-set TS-GRE
 set ikev2-profile PROF-TIRES
!
interface Tunnel2
 description Main VPN to R-TIRES
 ip address 192.168.10.249 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:4f2a:10f1::1/64
 ipv6 mtu 1400
 ipv6 tcp adjust-mss 1340
 ipv6 ospf 1 area 0
 tunnel source GigabitEthernet0/0/0
 tunnel mode gre ip
 tunnel destination 192.0.2.66
 tunnel protection ipsec profile IPSEC-TIRES
router ospf 1
 no passive-interface Tunnel2
ipv6 router ospf 1
 no passive-interface Tunnel2
!
ip route 192.168.30.0 255.255.255.0 Null0 250
ipv6 route 2001:db8:4f2a:10a0::/60 Null0 250
```

**On the other systems:** `SRV-MGMT` must know about the two new devices (TACACS+, SNMP, logs); `WLC-GARAGE` needs the two access points, with the store's FlexConnect group; the Ansible inventory (L62) gets two more lines.

</details>

**Four details worth understanding**, not just copying:

1. **`Tunnel2` is not `ip nat inside`.** `Tunnel1` does have that line, because during a fault the body shop reaches the Internet through R1 (L59). The store has its own way out, so the line is not needed here.
2. **`CAMERAS-IN` uses `established`,** which works only for TCP. If the NVR's program also uses UDP, those lines are not enough: you find out during acceptance testing, and you add the exact port.
3. **In the IPv6 ACL, `nd-ns` and `nd-na` are written by hand.** The implicit permits are at the bottom, **after** our `deny`. Without those two lines, a PC could not check its gateway's global address ([56.8](L56_acl_estese.md#l56_8)).
4. **In `INTERNET-IN-V6`, the first line allows protocol 89, which is OSPFv3.** Its messages arrive from the tunnel with a link-local source, outside the `/56`. Without that line, the IPv6 neighbor relationship would go down, as it did with `BODYSHOP-IN` in L65.

> **Common mistake · Remotely cutting the branch you are sitting on.** If you change R-TIRES's tunnel **from the garage**, you are working inside that same tunnel. One mistake, and you cannot get back in. Before you touch `Tunnel2`, the ACLs, or AAA, run `reload in 15`; when everything works, `reload cancel` (L48). And leave a console cable at the store, with a sheet of paper that tells Nadia where to plug it in.

> **End of session 3.** It was the hardest one. When you come back, answer without looking: why do you change the garage's ACLs **before** turning on the tunnel? What does line 60 of `PRODUCTION-IN` drop?

---

<a id="l66_11"></a>
## 66.11 Stage 9: acceptance testing

A network is finished when you have **shown by testing** that it does what it must do, and that it does not do what it must not do.

<a id="ct-l66-09"></a>
**Your turn · CT-L66-09** · Stage 9, acceptance test plan

**Stage requirement.** On Thursday, April 6, two days before the opening, you and the technician are at the store. Marta and Giorgio stay at the garage, on the phone. Write the test sheet **before** you leave.

**Your proposal.** At least six tests that must **succeed**, four that must **fail**, and three **deliberate faults**.

| No. | Requirement | From where | Action | Expected | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | … | … | … | … | |

**Self-check criteria.**

1. Does every requirement from stage 1 have at least one test?
2. Is the expected result written **beforehand**, and is it precise? “It works” is not enough.
3. Do the tests start at the bottom (link, address, gateway) and work their way up?
4. Have you written down what time you stop, and what you do if a critical test does not pass?

<details>
<summary>Solution</summary>

**Must succeed**

| No. | Req. | From where | Action | Expected |
| --- | --- | --- | --- | --- |
| 1 | — | `SW-TIRES` | `show interfaces trunk` | Fa0/24 native 999; Fa0/7–8 native 99 |
| 2 | R1 | counter PC | address | `.163`–`.174`, gateway and DNS `.161` |
| 3 | — | `R-TIRES` | `show ip ospf neighbor` | `1.1.1.1` in **FULL** on `Tunnel2` |
| 4 | — | `R-TIRES` | `show crypto ipsec sa` | *encaps* and *decaps* **both** go up |
| 5 | R1, R3 | counter PC; fitting-area tablet | shop software by name | opens over HTTPS from both |
| 6 | R2 | shop software, garage | print a test label | comes out of the label printer `.178` |
| 7 | R4 | phone, `Rossi-Customers` | any website, then a walk to the other access point | it opens, and browsing keeps working; address between `.10` and `.126` |
| 8 | R6 | Marta's PC, garage | NVR `192.168.30.210` | four cameras are visible |
| 9 | R8 | once back: technician's laptop, the garage's VLAN 99 | SSH to `.129` and `.130`; logs on `SRV-MGMT` | login with the personal user; events present |
| 10 | R1 | counter PC | ping to Luca's PC, `192.168.10.130` | it replies: OSPF has advertised the store to the body shop too, and the reply gets through `BODYSHOP-IN` |

**Must fail**

| No. | Req. | From where | Action | Expected |
| --- | --- | --- | --- | --- |
| 11 | R5 | guest phone | printer `.162`, shop server `192.168.10.170` | fails; the counter on line 60 of `GUEST-IN` goes up |
| 12 | R5 | guest at the **garage** | `192.168.30.162` | fails: this is line 25, added on R1 |
| 13 | R2 | handheld | ping to a counter PC | fails (the shop software, however, does open) |
| 14 | R9 | phone on the mobile network | SSH, and a DNS query, to `192.0.2.66` | both fail |
| 15 | R6 | NVR | any website | unreachable |
| 16 | R8 | counter PC | SSH to `.129` | refused by `MGMT-VTY` |

“Fails” can mean silence, or it can mean a “Destination net unreachable” message: that is the router telling you it has dropped the packet. Both are fine.

**Deliberate faults**

| No. | Fault | Expected |
| --- | --- | --- |
| 17 (R7) | from the console, `shutdown` on `Tunnel2` of **R-TIRES** | the `O` routes disappear; a new PC gets its address, browsing works, and a test payment goes through; `show ip route 192.168.10.170` points to `Null0`. With `no shutdown`, everything comes back by itself |
| 18 | cut the power to `SW-TIRES` and `R-TIRES` for one minute | they restart with the saved configuration; tests 1–5 all pass again |
| 19 | an unknown laptop plugged into the printer's network outlet | port security records the violation, and the laptop cannot get online |

You run test 17 on the router **in front of you**. Shutting down R1's tunnel from the store would cut the path you used to get into R1, and nobody at the garage knows how to turn it back on.

**When you stop.** If tests 1–7, 11, 12, and 14 have not passed by 17:00, on Saturday you open with plan B: you call the garage to look things up in the shop software, and you take payments over the Internet line, which is independent. The other tests can wait until Monday.

**Not acceptable:** only positive tests. A network **without a single ACL** would pass them all.

</details>

Here is the routing table of `R-TIRES` with the tunnel up. It is the quickest way to see the whole design on one page.

```
R-TIRES# show ip route
…
Gateway of last resort is 192.0.2.65 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 192.0.2.65
      192.0.2.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.0.2.64/30 is directly connected, GigabitEthernet0/0/0
L        192.0.2.66/32 is directly connected, GigabitEthernet0/0/0
S     192.168.0.0/16 is directly connected, Null0
      192.168.10.0/24 is variably subnetted, 10 subnets, 5 masks
…
O        192.168.10.128/27 [110/1002] via 192.168.10.249, 00:12:31, Tunnel2
O        192.168.10.160/27 [110/1001] via 192.168.10.249, 00:12:31, Tunnel2
…
```

- **1001** = 1000 for the cost of the tunnel plus 1 for R1's LAN. A GRE tunnel has a very low default bandwidth, and OSPF works out a high cost from it. With only one path, it makes no difference.
- The body shop costs **1002**: there is one more link.
- R1 also advertises its default route, but here **you do not see it**: the static route has distance 1 and beats the `O*E2` route, which has 110.

> **In the real world · The limits that remain.** Two of them must be written in the project document, or a year from now someone will lose a morning over them.
>
> 1. **The body shop.** If its direct link fails, R1 reaches it with the static route to `Tunnel1`, which OSPF does **not** advertise. During those hours, Rossi Tires cannot reach the body shop. No requirement asks for that access.
> 2. **The garage's line.** `Tunnel2` arrives on R1's only Internet line. If that line goes down, the store can still browse and take payments, but it loses the shop software. A second line at the garage is not enough by itself: the tunnel points to the address of the first one. We will come back to this in [70.11](L70_bgp.md#l70_11).

**Saturday, April 8.** At 8:30 Nadia raises the shutter. By 10:00 there are already twenty people in the waiting room, and the guest pool has 31 leases. At 11:00 you get a message from Marta, in her office: a photo of her screen with the four cameras. Underneath she has written only: “I can see the line of customers.”

The technician, who was at your side all day Thursday, corrected only one thing: a label on a cable.

---

<a id="l66_12"></a>
## 66.12 Lab: Rossi Tires from scratch

<a id="t-l66-01"></a>
**Table 66.1 · T-L66-01** · what you can try in Packet Tracer

| Part of the design | In Packet Tracer | What you do |
| --- | --- | --- |
| VLANs, trunks, router-on-a-stick, DHCP, PAT, ACLs, SSH, port security, DHCP snooping | yes | as in the design |
| `Tunnel2` with GRE | yes | **without** encryption: only to study the routing |
| OSPFv2 in the tunnel | depends on the version | only with `network`, not with `ip ospf 1 area 0` on the interface; if the neighbor does not come up, use two static routes |
| Route to `Null0` | depends on the version | if it is rejected, skip the line: the rest works |
| `tunnel protection`, IKEv2 | no | read it and discuss it; you tried the IKEv1 form in [59.8](L59_vpn_ipsec.md#l59_8) |
| `ip mtu`, `adjust-mss`, OSPFv3 in the tunnel | depends on the version | if the command is rejected, skip it and make a note |
| DAI, RA guard | depends / no | only in your notebook |
| `ip dns server` | no | use a Server-PT as the DNS server |
| FlexConnect over the tunnel | not reliable | a wired PC in VLAN 40 plays the guest |
| PoE, cameras | no | placeholder PCs; 2960-24TT switch |

On a real network, GRE without IPsec between two sites is **not acceptable**: here you use it because the simulator offers nothing else.

<a id="a-l66-01"></a>
**Activity · A-L66-01** · Lab: building the site

**Devices:** `R1-GARAGE`, `PROVIDER`, and `R-TIRES` (ISR4331; `PROVIDER` needs a GLC-T module in G0/0/2), `SW-TIRES` (2960-24TT), a Server-PT `SHOPAPP`, a Server-PT `INTERNET`, and five PCs.

| Link | Addresses |
| --- | --- |
| `SHOPAPP` ↔ R1 G0/0/1 | `192.168.10.170/27` ↔ `192.168.10.161/27` |
| R1 G0/0/0 ↔ PROVIDER G0/0/0 | `198.51.100.37/30` ↔ `198.51.100.38/30` |
| R-TIRES G0/0/0 ↔ PROVIDER G0/0/1 | `192.0.2.66/30` ↔ `192.0.2.65/30` |
| `INTERNET` ↔ PROVIDER G0/0/2 | `203.0.113.53/24` ↔ `203.0.113.1/24` |
| R-TIRES G0/0/1 ↔ SW-TIRES Fa0/24 | trunk |

On `SHOPAPP` and `INTERNET`, turn on HTTP and HTTPS; on `INTERNET`, also turn on DNS, with the record `shopapp.rossisgarage.example` → `192.168.10.170`. The PCs: `COUNTER` (Fa0/1), `HANDHELD` (Fa0/9, VLAN 20), `GUEST` (Fa0/10, moved to VLAN 40 only for the lab), `NVR` (Fa0/16, static `192.168.30.210`), `SERVICE` (Fa0/22, turned back on in VLAN 99; static `192.168.30.140/27`, gateway `.129`).

1. **Basics and lines.** Names, addresses, default routes on R1 and R-TIRES to PROVIDER. On PROVIDER, **no** route to `192.168` networks. Test: from R-TIRES, ping `198.51.100.37`.
2. **Switch.** VLANs, ports, trunk. `show vlan brief`, `show interfaces trunk`.
3. **Router-on-a-stick and DHCP.** In the pools, use `203.0.113.53` as the DNS server. Do the PCs get their addresses?
4. **PAT.** `COUNTER` opens `http://203.0.113.53`. `show ip nat translations`.
5. **Before the tunnel.** From `COUNTER`, ping `192.168.10.170`. Predict the result, then try it.
6. **Tunnel and OSPF.** `Tunnel2` with GRE on the two routers, OSPF with the `network` commands from the design, and the route to `Null0` on both. Repeat the ping; read `show ip route`. If the OSPF neighbor is not there after a minute, take `Tunnel2` out of OSPF with `passive-interface Tunnel2` and connect the two sites with two static routes: on R-TIRES `ip route 192.168.10.160 255.255.255.224 192.168.10.249`, on R1 `ip route 192.168.30.0 255.255.255.0 192.168.10.250`.
7. **Filters.** `GUEST-IN`, `PRODUCTION-IN`, `CAMERAS-IN`. `PRODUCTION-IN` stays as it is: here the DNS server is on the Internet, and line 70 lets the traffic through. Then SSH and `MGMT-VTY` (you can get in from `SERVICE`), port security, and snooping.
8. **Acceptance testing.** Tests 2, 3, 5 (from the counter), 11, 13, 15, 16, 17, and 19 on your sheet; for test 19, use the port of the `COUNTER` PC. Write down the result of each one.

<details>
<summary>What to expect</summary>

- **Step 3:** `COUNTER` `.163`, `HANDHELD` `.179`, `GUEST` `.10`, if they are the first to ask.
- **Step 5:** there is **no** reply. R-TIRES, which does not yet have the route to `Null0`, sends the packet to PROVIDER, which does not know `192.168.10.160/27` and drops it: the attempts fail. This shows that private addresses do not cross the Internet by themselves.
- **Step 6:** after a few seconds, `1.1.1.1` is in FULL; `O 192.168.10.160/27` appears on R-TIRES; the ping gets replies. The metric is 1001 on real IOS, but in Packet Tracer the tunnel's cost may be different: with only one path, it makes no difference. With the two backup static routes, you see an `S` instead of the `O`, and the ping works just the same. In both cases `192.168.10.128/27`, which is in the design's table, is missing: there is no body shop in the lab. On R1 you see the six networks of `192.168.30.0/24` (with the static route, just one line). `show interfaces Tunnel2` says `Tunnel protocol/transport GRE/IP`.
- **Step 7:** `INTERNET-IN` is not one of the filters you were asked for. If you add it and the OSPF neighbor **disappears**, that is normal: in the lab the traffic arrives as GRE, not as ESP. Add `55 permit gre host 198.51.100.37 host 192.0.2.66`. In production, that line is not needed.
- **Step 8, tests 3 and 17:** they check OSPF; if you switched to the static routes, mark test 3 as “not applicable”. In test 17, the `S` route to `192.168.10.160/27` may **stay** in the table even with the tunnel shut down, and then `show ip route 192.168.10.170` does not point to `Null0`: the next hop `192.168.10.249` falls within the route `192.168.0.0/16`, so the recursive lookup still finds an answer ([37.6 in L37](L37_statiche_ipv4.md#l37_6)). What matters is that the ping to the shop server fails and that the Internet works.
- **Step 8, test 11:** from `GUEST`, neither `192.168.30.163` nor `192.168.10.170` replies; `203.0.113.53` does. **Test 17:** here you can also try the other version. With `shutdown` on `Tunnel2` of **R1**, the tunnel on R-TIRES stays **up/up**: GRE, without extra checks, does not know that the other end is down. OSPF notices when its 40-second dead timer expires. This is a good reason not to use static routes over a tunnel like this one.
- If something does not work, start from the bottom: port, VLAN, trunk, address, gateway, NAT, tunnel, OSPF, ACLs. Leave the ACLs for last: remove them from one interface at a time and look at the counters.

</details>

<a id="a-l66-02"></a>
**Activity · A-L66-02** · Variation without instructions

Marta calls: “In September we are also opening a **tire depot** across the street from the store, with a fiber cable between the two buildings. Three people, two handhelds, four cameras. No customers.” Add the site to the lab using only your notebook. You decide: do you need a router? Which VLANs? Where do you get the addresses? What changes in OSPF, in the ACLs, and in the acceptance test sheet?

<details>
<summary>What to expect</summary>

The simplest answer is the best one: the depot is **within reach of a cable**, so all you need is one more **switch**, connected to `SW-TIRES` with a trunk (in real life over fiber, on an SFP port; in the lab on Gi0/1 with a copper cable, because the 2960-24TT has no fiber ports). The VLANs are the same ones: 20, 60, 99 and, for the PCs, 10. No router, no new subnet, no changes to OSPF or to the ACLs.

Things to check: the STOREROOM network still has room (12 addresses in the pool today); the cameras become 8 and fit in the `/28`; the new switch takes `.131`, already in the plan; the trunk carries **only** 10, 20, 60, 99, and the native VLAN 999, not 40. Port Gi0/1 must be turned back on and made trusted for snooping and DAI. In the acceptance testing: one test per VLAN and one extra, unplugging the fiber.

A `192.168.40.0/24` network with a new router is not wrong, but you pay for complexity that no requirement asks for.

</details>

> **End of session 4.** The network is designed, written, and tried out in the lab. Leave the review for another day: that way, the quiz measures what has stuck.

---

<a id="l66_13"></a>
## 66.13 Explain it in your own words

<a id="e-l66-01"></a>
**Explain it in your own words · E-L66-01** · *open answer*

Nadia asks you: “Why can't we just open the shop software to the Internet, like Marta's cousin says? It would be quicker.” Answer her in 8–10 lines, with no unexplained acronyms. Say what you did instead, and what will happen to the store when the connection goes down.

<details>
<summary>Criteria and sample answer</summary>

**Criteria.** The answer:

- explains that a port open to the Internet can be reached by **anyone**, not just by the store;
- describes the connection as private between **two** routers that recognize each other, and encrypted;
- says what keeps working without the connection and what does not;
- uses the word “VPN” or “tunnel” only if it explains it.

**Example.** “If we open the shop software to the Internet, the door doesn't open just for you: it opens for the whole world, and every day there are programs going around trying passwords on every door they find. We did something else. The store's router and the garage's router know each other, share a key, and exchange data inside a locked package. It's called a VPN. It travels over the Internet, but anyone watching from outside sees only two routers talking to each other. If that path goes down one day, the shop software won't open, and you'll have to call the garage to ask what's in stock. But card payments, the printer, and the customers' Wi-Fi will keep working, because they don't go that way.”

</details>

---

<a id="l66_r2"></a>
## Summary

- **Requirement** (what), **constraint** (limit), **solution** (how). When someone hands you a solution, ask what it is for.
- The order of the stages: requirements, VLANs and IPv4, IPv6, devices, link and routing, services, security, configurations, acceptance testing. Each stage uses the numbers from the one before.
- **Rossi Tires:** `192.168.30.0/24` and `2001:db8:4f2a:10a0::/60`; guests `/25`, management `/27`, four `/28` networks in use, one reserved, and one free.
- **Link:** GRE over IPsec, `Tunnel2`, `192.168.10.248/30`, with OSPFv2 and OSPFv3. The outside network is **not** advertised in the tunnel.
- **A site that can stand on its own:** DHCP, DNS, and Internet access are local; the shop software and management are at the garage. The route to `Null0`, at both ends, keeps internal traffic from leaving in plaintext.
- **A new site changes the old ones too:** ACLs on R1 and R2 (before the tunnel), AAA server, controller, inventory.
- **Acceptance testing:** tests that must succeed, tests that must fail, deliberate faults, with the expected result written beforehand.
- The **limits** you accept are written down, along with who accepted them.

The project is finished. What remains is to make sure that someone, two years from now, can understand what you built: that is [lesson 67](L67_documentazione.md#l67).

---

<a id="l66_v"></a>
## 66.14 Lesson quiz

Twelve questions; the last four review earlier lessons. The solutions are in section 66.15.

<a id="v-l66-01"></a>
### V-L66-01 · single choice

The manager of a gym tells you: “I want a thousand-euro firewall.” What is the first thing to do?

- **A.** Get three quotes.
- **B.** Add the firewall to the list of constraints.
- **C.** Ask what they want to achieve or avoid.
- **D.** Explain to them that ACLs are enough.

<a id="v-l66-02"></a>
### V-L66-02 · multiple choice (more than one correct answer)

Which of these are well-written **acceptance tests**?

- **A.** “From a phone on `Rossi-Customers`, a ping to `192.168.30.162` gets no reply.”
- **B.** “The Wi-Fi works well.”
- **C.** “With `Tunnel2` shut down, a counter PC gets an address between `.163` and `.174`.”
- **D.** “Check the router.”
- **E.** “`show ip ospf neighbor` on R-TIRES shows `1.1.1.1` in FULL.”

<a id="v-l66-03"></a>
### V-L66-03 · single choice

Why does the store's DHCP run on `R-TIRES` and not, through a relay, on `R1-GARAGE`?

- **A.** Because the PCs must be able to browse even with the tunnel down.
- **B.** Because a relay cannot work across a tunnel.
- **C.** Because R1 cannot have pools for networks that are not directly connected to it.
- **D.** Because DHCP is not allowed in VPNs.

<a id="v-l66-04"></a>
### V-L66-04 · put in order

Put these stages of a project in the right order.

- **A.** Write the configurations.
- **B.** Divide the address block.
- **C.** Run the acceptance tests.
- **D.** Gather requirements and constraints.
- **E.** Choose the link and the routing between the sites.

<a id="v-l66-05"></a>
### V-L66-05 · read an output

On `R-TIRES`, while the people at the counter report that the shop software will not open:

```
R-TIRES# show ip route 192.168.10.170
Routing entry for 192.168.0.0/16, supernet
  Known via "static", distance 250, metric 0 (connected)
  Routing Descriptor Blocks:
  * directly connected, via Null0
      Route metric is 0, traffic share count is 1
```

What does this output tell you about the state of the network? What are the next two commands?

<a id="v-l66-06"></a>
### V-L66-06 · single choice

Which line, placed right before the final `permit` of `GUEST-IN`, also protects sites that will be opened in the future with `192.168.x.0/24` addresses?

- **A.** `deny ip any 192.168.30.0 0.0.0.255`
- **B.** `deny ip any 192.168.10.0 0.0.1.255`
- **C.** `deny tcp any host 192.168.10.170 eq 443`
- **D.** `deny ip any 192.168.0.0 0.0.255.255`

<a id="v-l66-07"></a>
### V-L66-07 · true or false, with reasons

“The garage and the store both have a VLAN 10, with the same number, so their PCs are in the same broadcast domain.”

<a id="v-l66-08"></a>
### V-L66-08 · scenario

After six months, the COUNTER VLAN needs 20 addresses. The `/28` has 14. The free block is `192.168.30.240/28`, and `.224/28` is reserved for voice, which nobody has ever asked for. Propose a solution and say what has to be changed.

<a id="v-l66-09"></a>
### V-L66-09 · review L17 · single choice

Which mask do you assign to a network that must hold 30 hosts, **including** the gateway?

- **A.** `255.255.255.240`
- **B.** `255.255.255.224`
- **C.** `255.255.255.192`
- **D.** `255.255.255.248`

<a id="v-l66-10"></a>
### V-L66-10 · review L58 · single choice

You turn on DAI for VLAN 10, and the printer, which has a static address, stops responding. Why?

- **A.** DAI blocks all printers.
- **B.** The printer has exceeded the port security limit on MAC addresses for the port.
- **C.** Its lease has expired.
- **D.** It is not in the snooping binding table, and it is missing from the ARP ACL.

<a id="v-l66-11"></a>
### V-L66-11 · review L45 · single choice

From COUNTER the Internet works; from FITTING it does not. The addresses are right, and the website's name is resolved to an address. `show ip nat translations` never shows lines with source `192.168.30.19x`. What is the most likely cause?

- **A.** `192.168.30.192 0.0.0.15` is missing from `access-list 1`.
- **B.** `ip nat outside` is missing on G0/0/0.
- **C.** The keyword `overload` was left out of the `ip nat inside source` line.
- **D.** The default route points to the wrong next hop.

<a id="v-l66-12"></a>
### V-L66-12 · review L37 · single choice

The router has `ip route 0.0.0.0 0.0.0.0 192.0.2.65`, `ip route 192.168.0.0 255.255.0.0 Null0 250`, and an OSPF route for `192.168.10.160/27`. Where does a packet for `192.168.10.165` go?

- **A.** To `192.0.2.65`, because the static route has distance 1.
- **B.** To `Null0`, because it is a static route.
- **C.** Along the OSPF route, because it has the longest prefix.
- **D.** Half along the OSPF route and half along the default route.

---

<a id="l66_s"></a>
## 66.15 Explained solutions

<a id="s-v-l66-01"></a>
### Solution V-L66-01

**Correct answer: C.**

- **A.** You are responding to a solution without knowing the problem.
- **B.** It is not a limit imposed from outside: it is a solution the customer already has in mind.
- **C.** Correct: only after you understand the requirement do you know whether you need a firewall, an ACL, or something else.
- **D.** It may be true, but this too is a solution without a requirement.

<a id="s-v-l66-02"></a>
### Solution V-L66-02

**Correct answers: A, C, E.**

- **A.** Correct: it says from where, what, and the expected result (an intended failure).
- **B.** You cannot measure “well”: two people would give different results.
- **C.** Correct: it checks that the site can work on its own, with a precise range.
- **D.** It has no action and no expected result.
- **E.** Correct: command, device, and result.

<a id="s-v-l66-03"></a>
### Solution V-L66-03

**Correct answer: A.**

- **A.** Correct: this is requirement R7, and to browse you first need an address. A basic service must not depend on the link to the other site.
- **B.** The relay sends unicast packets: they would cross the tunnel without any trouble.
- **C.** The server chooses the pool based on *giaddr*: the network can be remote (L43).
- **D.** Nothing forbids it: this is a design choice.

<a id="s-v-l66-04"></a>
### Solution V-L66-04

**Correct order: D, B, E, A, C.**

Requirements, addresses, link, configurations, acceptance testing. You can, however, **write** the test sheet early: it comes from the requirements. Running the tests is the last step.

<a id="s-v-l66-05"></a>
### Solution V-L66-05

The OSPF route to the office **is gone**: the traffic falls back on the `/16` route to `Null0`. The most likely cause is that the neighbor across the tunnel went down; the route to the trash can is not the fault, but its intended consequence. Next steps: `show ip ospf neighbor`, to confirm that `1.1.1.1` is missing, and `ping 198.51.100.37`, to find out whether the problem is the Internet line or the tunnel. If the ping gets replies, look at `show crypto ikev2 sa`. Reread [66.7](#l66_7).

<a id="s-v-l66-06"></a>
### Solution V-L66-06

**Correct answer: D.**

- **A.** It protects only the store.
- **B.** It protects only `192.168.10.0` and `192.168.11.0`: this is the garage's rule, the one that was caught off guard by the third site.
- **C.** It protects a single server, and only over HTTPS.
- **D.** Correct: it covers the whole private block `192.168.0.0/16`, including future sites. After the final `permit`, it would never be read.

<a id="s-v-l66-07"></a>
### Solution V-L66-07

**False.** A VLAN number has meaning only within the switches connected to each other by trunks. Between the two towns there are two routers and a Layer 3 tunnel: broadcasts stop at the first router. In fact, the two VLAN 10s have different IP networks, `192.168.10.160/27` and `192.168.30.160/28`. Using the same number is a convention that helps whoever reads the configuration.

<a id="s-v-l66-08"></a>
### Solution V-L66-08

You need 20 addresses: a `/27` (30 hosts). The block reserved for voice and the free block are **contiguous**, and together they form `192.168.30.224/27`, since 224 is a multiple of 32. Assign that block to the COUNTER VLAN, and the old `.160/28` becomes the reserve. These must change: the `.10` subinterface, the pool and the exclusions, the printer's address, the `CAMERAS-IN` line that names `192.168.30.160 0.0.0.15`, the line in the ARP ACL, `access-list 1` (the new network is not covered by its three lines), and the addressing plan. A different answer, such as a second VLAN for the new PCs in `.240/28`, is acceptable if it lists the changes to the ACLs. Reread [66.4](#l66_4).

<a id="s-v-l66-09"></a>
### Solution V-L66-09

**Correct answer: B.**

- **A.** `/28`: 14 hosts.
- **B.** Correct: `/27`, 32 addresses minus 2, which is exactly 30.
- **C.** `/26`: 62 hosts, twice what you need.
- **D.** `/29`: 6 hosts.

The margin is zero: in a real project, you would ask whether the network will grow. Reread [17.2 in L17](L17_subnetting_3.md#l17_2).

<a id="s-v-l66-10"></a>
### Solution V-L66-10

**Correct answer: D.**

- **A.** DAI does not know what a printer is: it looks at IP–MAC pairs.
- **B.** That is port security, and the message in the log would be different.
- **C.** A static address has no lease.
- **D.** Correct: the printer did not request its address through DHCP, so it is not in the binding table. Static addresses need a line in `arp access-list`, attached with `ip arp inspection filter`.

Reread [58.6 in L58](L58_snooping_dai.md#l58_6).

<a id="s-v-l66-11"></a>
### Solution V-L66-11

**Correct answer: A.**

- **A.** Correct: traffic that the ACL does not select leaves without translation, with a private address, and the reply never comes back.
- **B.** Without `ip nat outside`, the counter would not be able to browse either.
- **C.** There is only one such line, and it applies to all the VLANs: a mistake there would show up at the counter too.
- **D.** The default route is the same for all the VLANs.

Reread [45.5 in L45](L45_nat.md#l45_5).

<a id="s-v-l66-12"></a>
### Solution V-L66-12

**Correct answer: C.**

- **A.** Distance compares routes for the **same** prefix. Here the prefixes are different.
- **B.** The `/16` contains the address, but the `/27` is more specific.
- **C.** Correct: the longest prefix comes first and then, if there is a tie, the distance.
- **D.** Load balancing happens between equal-cost paths to the same network.

Reread [34.4 in L34](L34_router_decide.md#l34_4) and [37.7 in L37](L37_statiche_ipv4.md#l37_7).

---

<a id="l66_k"></a>
## 66.16 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L66-01 | Requirement, constraint, solution? | What must be possible; a limit you did not choose; one way of achieving it |
| K-L66-02 | Why do you design the addresses first? | They are everywhere (gateways, pools, ACLs, routing): changing them later costs a lot |
| K-L66-03 | 50 customers in the waiting room: why not a /26? | About 75 devices, plus the leases of people who have left; a /26 has 62 hosts |
| K-L66-04 | When do you prefer GRE over IPsec to an `ipsec ipv4` VTI? | When the same tunnel must also carry IPv6 (and OSPFv3) |
| K-L66-05 | `%TUN-5-RECURDOWN`: cause? | The path to the other end of the tunnel goes through the tunnel itself |
| K-L66-06 | What is a static route to `Null0` for, at a site with a VPN? | When the tunnel is down, it drops traffic for internal networks instead of sending it to the Internet |
| K-L66-07 | What do you recheck at the old sites when you open a new one? | The ACLs (the final `permit`), AAA, monitoring, controller, inventory |
| K-L66-08 | The three families of acceptance tests? | Must succeed, must fail, deliberate faults |
| K-L66-09 | Why put a remote site's APs in FlexConnect mode? | The data goes out locally; with the link down, clients already connected keep working, at least until their session expires |
| K-L66-10 | A router acting as a DNS server has a port on the Internet: what do you filter? | DNS queries from outside; otherwise it answers anyone |

---

<a id="l66_f"></a>
## Lesson sources

- D. Farinacci et al., *Generic Routing Encapsulation (GRE)*, RFC 2784, 2000.
- S. Kent, *IP Encapsulating Security Payload (ESP)*, RFC 4303, 2005 (padding and fields used to calculate the sizes).
- Y. Rekhter et al., *Address Allocation for Private Internets*, RFC 1918, 1996.
- J. Moy, *OSPF Version 2*, RFC 2328, 1998.
- Cisco, *IP Routing Configuration Guide*, IOS XE 17.x, chapter “Implementing Tunnels” (GRE tunnels); *Security and VPN Configuration Guide*, IOS XE 17.x, chapters “IPsec Virtual Tunnel Interfaces” (`tunnel protection`) and “Configuring Internet Key Exchange Version 2”.
- Cisco Networking Academy, *Packet Tracer* activity 7.2.2.3 *Configuring GRE* (tunnel and static routes to the tunnel's next hop), copy from Sriwijaya University: <https://ccna.ilkom.unsri.ac.id/4/course/files/7.2.2.3%20Packet%20Tracer%20-%20Configuring%20GRE%20Instructions.pdf>.
- Cisco, *Cisco Catalyst 9800 FlexConnect Branch Deployment Guide*.
- Cisco, *Cisco Wireless Controller Configuration Guide*, 8.10, chapter *FlexConnect* (clients already connected and new logins without the controller).
- Cisco Packet Tracer, online help, command list for the 4331 (commands available on tunnel interfaces, `crypto`).

Networks, masks, wildcards, IPv6 prefixes, and packet sizes were checked with Python. The outputs are reconstructed from the configuration shown, not taken from a device. The MAC addresses that begin with `0200` are made up. Check how Packet Tracer behaves in the version you use. The winter tire requirement depends on local rules; in Italy it usually runs from November 15 to April 15.

---

[← Lesson 65 · Troubleshooting method and packet captures](L65_troubleshooting.md) · [Contents](../README.md#contents) · [Lesson 67 · Documentation and the life of a network →](L67_documentazione.md)
