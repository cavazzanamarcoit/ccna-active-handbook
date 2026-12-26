<a id="l17"></a>
# Lesson 17 · Subnetting 3: VLSM and the addressing plan

*Part III · Addresses and destinations*

| | |
| --- | --- |
| **Time** | About two hours. Best split into two sessions, with the break after section 17.4. |
| **You need** | Graph paper, a pencil, and Table 16.1 from L16. A spreadsheet, if you like, for the plan in the activity in section 17.7. |
| **Before this lesson** | [L16 Subnetting 2](L16_subnetting_2.md): choosing prefixes from requirements, listing subnets. |
| **CCNA v2.0 exam** | 1.3: designing and checking an addressing plan with subnets of different sizes (VLSM); recognizing overlaps and invalid addresses. |

**By the end of this lesson, you will be able to:**

1. explain what **VLSM** is and when you need it;
2. assign subnets of different sizes from a single block, **from the largest to the smallest**, with no overlaps;
3. check that a subnet is **aligned** (that it starts at a multiple of its size);
4. find the mistakes in a plan: overlaps, misaligned networks, hosts that do not fit;
5. write and document an **addressing plan** with room to grow, and recognize when several networks can be **summarized** into one.

---

<a id="l17_1"></a>
## 17.1 Today's problem: the plan that doesn't hold up

The technician has shown Marta the plan from L16: four `/26` networks with 62 hosts each. Marta read it carefully and made three comments.

> “On the workshop floor we have the diagnostic station, two tablets, and a couple of network outlets for the mechanics' laptops: ten addresses are more than enough. The customer Wi-Fi, though… On busy service days there are twenty people in the waiting room, each with a phone and maybe a tablet, plus the employees with their own phones. The access point supplier says to plan for **eighty** devices. And another thing: we are thinking about a second location, the body shop on the other side of town. Won't we need addresses for that too?”

All three comments are right, and each one breaks the plan: the guests do not fit in 62 hosts, the workshop floor wastes about fifty, and the second site is missing. Networks that are all the same size (L16, V-L16-05) cannot solve this problem. You need one more idea.

<a id="l17_p"></a>
### Take a guess

<a id="p-l17-01"></a>
**Take a guess · P-L17-01** · *prediction*

You have a single `/24`, and you need one network for 80 hosts, one for 30, and a few for 10. Which strategy do you use?

- **A.** It cannot be done: you have to ask the provider for a `/23`.
- **B.** Use different prefixes, starting with the smallest network, so as not to waste addresses.
- **C.** Use different prefixes for different networks, and assign the largest network first.
- **D.** Put everyone in the network for 80 hosts, which is the largest.

<a id="p-l17-02"></a>
**Take a guess · P-L17-02** · *prediction*

A colleague suggests the subnet `192.168.10.72/28`. Is it a valid subnet?

- **A.** No: a `/28` must start at a multiple of 16, and 72 is not one.
- **B.** Yes: a subnet can start at any number.
- **C.** Yes: a subnet can start at any even number, such as 72.
- **D.** No: a `/28` can start only at .0.

The answers come in sections 17.2 and 17.3.

<a id="l17_r"></a>
### What you need to know already

<a id="r-l17-01"></a>
**Quick check · R-L17-01**

What is the longest prefix that gives you at least 30 hosts?

<details>
<summary>Feedback</summary>

**`/27`**: 2⁵ − 2 = 30. A `/28` gives you only 14. Reread [16.4 in L16](L16_subnetting_2.md#l16_4).

</details>

<a id="r-l17-02"></a>
**Quick check · R-L17-02**

At which numbers do the `/27` subnets of a `/24` start?

<details>
<summary>Feedback</summary>

At multiples of **32**: 0, 32, 64, 96, 128, 160, 192, 224. Reread [16.3 in L16](L16_subnetting_2.md#l16_3).

</details>

---

<a id="l17_2"></a>
## 17.2 VLSM: each network gets its own prefix

**VLSM** (*Variable Length Subnet Masking*) simply means this: **within the same block, different subnets can have different prefixes**. You use a large network where you need many hosts, and small networks where you need only a few.

The method is always the same, in four steps:

1. **List** the networks with the number of hosts each one needs, and for each one find the longest **prefix** that is enough (2ʰ − 2 ≥ hosts). Count the **gateway** too: it takes an address, just like the other devices.
2. **Sort** the networks from the largest to the smallest.
3. **Assign** them in that order: each network starts at the **first free address** that is **aligned** to its size.
4. **Check**: no overlaps, every network inside the starting block, and the free space written down.

Why start with the largest? Because a large block needs a “round” starting point (a multiple of its size). If you place the small networks first, you may leave gaps that the large one no longer fits into. If you place the large ones first, the small ones fill the space that is left.

So the answer to **P-L17-01** is **C**: different prefixes, starting with the largest network. You do not need a `/23` (**A**), as you will see shortly, and in any case you do not ask the provider for private addresses (L14). Starting with the small networks (**B**) looks economical, but it is exactly what creates the gaps. Putting everyone in the large network (**D**) destroys the separation we wanted.

<a id="f-l17-01"></a>
**Figure 17.1**

![A bar of 256 addresses filled in order: one block of 128 for the guests, two of 32, three of 16, and one of 4, one after another with no gaps, and the last part free. If the small blocks are scattered around, there is no aligned space left for the large one.](../figure/L17/F-L17-01.svg)

The `/24` block is filled from the largest network to the smallest: each piece goes into the first free space that is aligned to its size.

---

<a id="l17_3"></a>
## 17.3 Alignment

A subnet of size **D** (2ʰ addresses) can start **only at a multiple of D**. This follows directly from the way the mask works: in a network address all the host bits are 0, and the numbers whose last h bits are 0 are exactly the multiples of 2ʰ.

| Prefix | Size | Possible starting points in the last octet |
| --- | --- | --- |
| `/25` | 128 | 0, 128 |
| `/26` | 64 | 0, 64, 128, 192 |
| `/27` | 32 | 0, 32, 64, … , 224 |
| `/28` | 16 | 0, 16, 32, … , 240 |
| `/29` | 8 | 0, 8, 16, … , 248 |
| `/30` | 4 | 0, 4, 8, … , 252 |

So the answer to **P-L17-02** is **A**. 72 is not a multiple of 16 (16 × 4 = 64, 16 × 5 = 80). `192.168.10.72/28` is **not** a network address: it is a host address in the subnet `192.168.10.64/28`. Being even is not enough (**C**: 72 is even, but you need a multiple of 16), and .0 is not the only possible starting point (**D**). Starting at any number (**B**) works only for a `/32`.

> **Common mistake · Writing “`.72/28`” in the plan.** With a `/28` mask, that address is not a network, and the plan describes a subnet that does not exist. Some systems notice: on Windows, for example, `route add` gives an error and rejects a destination that does not match its mask. You need only one check: **start ÷ size must give a whole number**.

<a id="q-l17-01"></a>
**Stop and try · Q-L17-01** · *multiple choice (more than one correct answer)*

Which of these are **valid** network addresses? Select all the correct answers.

- **A.** `10.0.0.96/27`
- **B.** `10.0.0.100/30`
- **C.** `10.0.0.48/26`
- **D.** `10.0.0.200/29`
- **E.** `10.0.0.24/28`

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D.**

- **A.** Correct: 96 ÷ 32 = 3.
- **B.** Correct: 100 ÷ 4 = 25.
- **C.** 48 ÷ 64 is not a whole number: `.48` is inside `10.0.0.0/26`.
- **D.** Correct: 200 ÷ 8 = 25.
- **E.** 24 ÷ 16 = 1.5: `.24` is inside `10.0.0.16/28`.

</details>

---

<a id="l17_4"></a>
## 17.4 The garage's plan

<a id="es-l17-01"></a>
**Worked example · ES-L17-01** · VLSM inside `192.168.10.0/24`

**Step 1. Requirements and prefixes.** The technician and Marta list the networks, allowing a little extra beyond the hosts they need today.

| Network | Hosts needed | Prefix | Hosts available | Size |
| --- | --- | --- | --- | --- |
| Guests (customer Wi-Fi) | 80 | `/25` | 126 | 128 |
| Second site (future) | 25 | `/27` | 30 | 32 |
| Office | 20 | `/27` | 30 | 32 |
| Storeroom | 12 | `/28` | 14 | 16 |
| Workshop floor | 10 | `/28` | 14 | 16 |
| Device management | 8 | `/28` | 14 | 16 |
| Link between the two sites | 2 | `/30` | 2 | 4 |

(The **management** network is used to reach the network devices themselves, such as the managed switch and the access points, separately from the users: you will see it in L25. The **link** between the sites is the piece of network between the two routers: just two addresses, Part V.)

**Step 2. Order:** the list is already sorted by size. The order of the two `/27` networks, and of the three `/28` networks, does not matter.

**Step 3. Assignment.**

<a id="t-l17-01"></a>
**Table 17.1 · T-L17-01** · the garage's addressing plan (draft)

| Network | Subnet | First host | Last host | Broadcast | Gateway |
| --- | --- | --- | --- | --- | --- |
| Guests | `192.168.10.0/25` | 192.168.10.1 | 192.168.10.126 | 192.168.10.127 | .1 |
| Second site | `192.168.10.128/27` | 192.168.10.129 | 192.168.10.158 | 192.168.10.159 | .129 |
| Office | `192.168.10.160/27` | 192.168.10.161 | 192.168.10.190 | 192.168.10.191 | .161 |
| Storeroom | `192.168.10.192/28` | 192.168.10.193 | 192.168.10.206 | 192.168.10.207 | .193 |
| Workshop floor | `192.168.10.208/28` | 192.168.10.209 | 192.168.10.222 | 192.168.10.223 | .209 |
| Management | `192.168.10.224/28` | 192.168.10.225 | 192.168.10.238 | 192.168.10.239 | .225 |
| Link | `192.168.10.240/30` | 192.168.10.241 | 192.168.10.242 | 192.168.10.243 | — |
| *Free* | `.244` – `.255` | | | | |

Here is how we got each starting point. The guests go at .0 (a multiple of 128). The first free address after them is .128, a multiple of 32 → second site. Then .160 → office. Then .192, a multiple of 16 → storeroom; .208 → workshop floor; .224 → management. Finally .240, a multiple of 4 → link.

**Step 4. Check.** Each broadcast address is one less than the start of the next row, and no row goes outside the `/24`. That leaves **12 free addresses** (from .244 to .255), that is, one `/30` (`.244`) and one `/29` (`.248`) for the future.

**Gateway convention:** the **first host** of each network. You do not have to do it this way, but a fixed rule prevents mistakes like the one on the diagnostic station in L13.

**The reasoning in brief:** prefixes from the requirements → largest to smallest → each network at the first free, aligned starting point → check the boundaries and the free space.

Unlike in the L16 plan, everyone now fits in the `/24`: the guests have 126 hosts instead of 62, the workshop floor 14 instead of 62, and there is also room for the second site, the management network, and the link. That is the power of VLSM.

<a id="cg-l17-01"></a>
**Guided case · CG-L17-01** · the moving company

You have `172.16.40.0/24`, and you need these networks: **Warehouse 50 hosts**, **Offices 25 hosts**, **Drivers (tablets) 12 hosts**, and **two links** between routers with 2 hosts each. Fill in the blanks.

1. Prefixes: Warehouse **____**, Offices **____**, Drivers **____**, Links **____**.
2. Assignment:

| Network | Subnet | Broadcast |
| --- | --- | --- |
| Warehouse | **________** | **________** |
| Offices | **________** | **________** |
| Drivers | **________** | **________** |
| Link 1 | **________** | **________** |
| Link 2 | **________** | **________** |

3. First free address after the plan: **________**.

<details>
<summary>Feedback</summary>

1. Warehouse **`/26`** (62), Offices **`/27`** (30), Drivers **`/28`** (14), Links **`/30`** (2).
2.

| Network | Subnet | Broadcast |
| --- | --- | --- |
| Warehouse | `172.16.40.0/26` | 172.16.40.63 |
| Offices | `172.16.40.64/27` | 172.16.40.95 |
| Drivers | `172.16.40.96/28` | 172.16.40.111 |
| Link 1 | `172.16.40.112/30` | 172.16.40.115 |
| Link 2 | `172.16.40.116/30` | 172.16.40.119 |

3. **`172.16.40.120`**: everything from there to .255 is still free, including the upper half of the block (`172.16.40.128/25`).

</details>

> **Break.** Stop here if you need to. When you come back, repeat the four steps of VLSM and the alignment rule.

---

<a id="l17_5"></a>
## 17.5 Finding the mistakes in a plan

A bad plan causes faults that seem mysterious: two networks that “steal” addresses from each other, a gateway that does not reply, devices that do not fit. Before you configure anything, check four things:

1. **Alignment:** does every network start at a multiple of its size?
2. **Overlaps:** is the range of each network (from network address to broadcast address) separate from all the others?
3. **Capacity:** are there enough usable hosts for the hosts requested, including the gateway?
4. **Boundaries:** is every network inside the starting block?

<a id="es-l17-02"></a>
**Worked example · ES-L17-02** · the plan with mistakes

A travel agency received this plan for `10.50.0.0/24` from a consultant:

| Network | Hosts requested (including the gateway) | Subnet in the plan |
| --- | --- | --- |
| Front desk | 40 | `10.50.0.0/26` |
| Back office | 20 | `10.50.0.32/27` |
| Phones | 10 | `10.50.0.72/28` |
| Guests | 30 | `10.50.0.96/28` |

Let's check it row by row, writing down the ranges.

- **Front desk** `10.50.0.0/26`: from .0 to .63. Aligned, 62 ≥ 40. **OK.**
- **Back office** `10.50.0.32/27`: from .32 to .63. Aligned, but **inside the front desk network**: they overlap.
- **Phones** `10.50.0.72/28`: 72 is not a multiple of 16. **Not aligned** (the real network would be .64/28, from .64 to .79).
- **Guests** `10.50.0.96/28`: aligned (96 ÷ 16 = 6), but 14 hosts < 30 requested. **Not enough capacity.**

**Corrected plan** (VLSM, largest first): Front desk `10.50.0.0/26` (.0–.63); Guests `10.50.0.64/27` (.64–.95); Back office `10.50.0.96/27` (.96–.127); Phones `10.50.0.128/28` (.128–.143). The addresses from .144 to .255 are still free.

**The reasoning in brief:** for each network, write the range from network address to broadcast address; on a number line, the mistakes are easy to see.

<a id="q-l17-02"></a>
**Stop and try · Q-L17-02** · *single choice*

Which pair of subnets **overlaps**?

- **A.** `192.168.5.0/26` and `192.168.5.64/26`
- **B.** `192.168.5.0/27` and `192.168.5.32/28`
- **C.** `192.168.5.240/30` and `192.168.5.244/30`
- **D.** `192.168.5.128/25` and `192.168.5.192/27`

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** .0–.63 and .64–.127: next to each other, but they do not overlap.
- **B.** .0–.31 and .32–.47: separate.
- **C.** .240–.243 and .244–.247: separate.
- **D.** Correct: .128–.255 contains .192–.223.

</details>

---

<a id="l17_6"></a>
## 17.6 Summarizing: several networks in one

A good plan has a hidden advantage. The garage's three small networks, the storeroom (`.192/28`), the workshop floor (`.208/28`), and management (`.224/28`), together with the link and the free space, fill the whole range from .192 to .255. That range is an aligned block: **`192.168.10.192/26`**.

A distant router, for example the one at the second site, does not need to know the networks one by one: it only needs to know that “everything in `192.168.10.192/26` can be reached that way”. That takes a single line instead of three: one for the storeroom, one for the workshop floor, and one for management. (The router already knows the link, because it is connected to it.) This is called **summarization** or **aggregation**, and it is one of the reasons why plans are designed with aligned networks that are contiguous (next to each other, with no gaps).

Here is the rule for recognizing an **exact** summary: several contiguous networks become a single block, with nothing extra, **only if** together they completely fill an aligned block. Four consecutive `/28` networks that start at a multiple of 64 form a `/26`; the two `/25` halves of the same `/24` form the `/24`. In our case, the networks in use do not fill the whole `/26`: the addresses from `.244` to `.255` are free. You can still use the summary, because those addresses belong to our plan and nobody else uses them. But it must not include networks that are **somewhere else**: their traffic could come to us.

You will use summaries in routing tables (L34, L37). For now, you just need to recognize them.

<a id="q-l17-03"></a>
**Stop and try · Q-L17-03** · *single choice*

Which prefix exactly summarizes `10.1.4.0/24`, `10.1.5.0/24`, `10.1.6.0/24`, and `10.1.7.0/24`?

- **A.** `10.1.4.0/22`
- **B.** `10.1.0.0/16`
- **C.** `10.1.4.0/23`
- **D.** `10.1.4.0/21`

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: four `/24` networks = a block of 4 in the third octet (from 4 to 7), aligned because 4 is a multiple of 4. Four networks = 2 fewer bits: `/22`.
- **B.** It also includes a very large number of other networks, so it is not exact.
- **C.** `/23` covers only 4 and 5.
- **D.** `/21` is a block of 8 in the third octet: it would start at 0 (`10.1.0.0/21`, from 0 to 7) and would also include 0–3. Written with `.4`, it is not even aligned.

</details>

---

<a id="l17_7"></a>
## 17.7 Your plan

<a id="a-l17-01"></a>
**Activity · A-L17-01** · design a plan on paper

A small gym has `192.168.30.0/24` and needs room for these devices: **Customer Wi-Fi 100**, **Staff 20**, **Cameras 10**, **Turnstiles and tills 5**, **Management 5**. Add one address for the gateway to each network.

1. On paper, or in a spreadsheet, write the table of requirements with the prefixes.
2. Assign the networks with VLSM and fill in the complete table: subnet, first host, last host, broadcast, gateway (first host).
3. Draw the number line from 0 to 256 and color in the networks.
4. Write down the free space.

<details>
<summary>What to expect</summary>

Prefixes, counting the gateway too: customers `/25` (101 addresses), staff `/27` (21), cameras `/28` (11), turnstiles `/29` (6: the 5 devices and the gateway), management `/29` (6). One solution:

| Network | Subnet | First host | Last host | Broadcast |
| --- | --- | --- | --- | --- |
| Customers | `192.168.30.0/25` | 192.168.30.1 | 192.168.30.126 | 192.168.30.127 |
| Staff | `192.168.30.128/27` | 192.168.30.129 | 192.168.30.158 | 192.168.30.159 |
| Cameras | `192.168.30.160/28` | 192.168.30.161 | 192.168.30.174 | 192.168.30.175 |
| Turnstiles | `192.168.30.176/29` | 192.168.30.177 | 192.168.30.182 | 192.168.30.183 |
| Management | `192.168.30.184/29` | 192.168.30.185 | 192.168.30.190 | 192.168.30.191 |

Free space from .192 to .255: a whole `/26`. If the turnstile or management network grew beyond 5 devices, its `/29` would have to become a `/28`: that is exactly the room to grow that the free `/26` gives you. Other solutions are correct if the networks are aligned, are large enough, and do not overlap.

</details>

<a id="ct-l17-01"></a>
**Your turn · CT-L17-01** · the body shop grows

A year later, the second site (the body shop) needs **45** hosts instead of 25. In the garage's plan (T-L17-01), its network is a `/27`. What do you suggest? Look for a solution inside the `/24`, without moving the other networks; if there isn't one, say so and explain the alternative.

<details>
<summary>Solution</summary>

45 hosts need a `/26` (62 hosts, 64 addresses), aligned to a multiple of 64: 0, 64, 128, 192.

- `.0` and `.64` are taken by the guests (`.0/25` covers .0–.127).
- `.128/26` would cover .128–.191: the office (`.160/27`) is in there.
- `.192/26` would cover .192–.255: the storeroom, workshop floor, management, and link networks are there.

Inside the `/24`, **without moving other networks, there is no room**. The alternatives:

1. **Move the office** somewhere else, which frees `.128/26` for the body shop. But there is no free, aligned space for the office (a `/27`): only .244–.255 is free. That is not enough.
2. **Shrink the guest network** to a `/26` (62 hosts instead of the planned 126): this frees `.64/26` for the body shop. But 62 < 80: it works only if the access point supplier lowers the estimate. As things stand, it does not meet the requirement.
3. **Use a new block for the second site**, for example `192.168.20.0/24`: this is the cleanest solution. Each site has its own `/24`, and summarizing the networks of each site stays simple. In a private network there are plenty of addresses: good order matters more.

A good answer recognizes that there is no free, aligned `/26`, and suggests one of the alternatives with a reason. The third is the one professionals would choose, and the reason is a lesson in itself: **a plan must leave room to grow**.

</details>

---

<a id="l17_8"></a>
## 17.8 Explain it in your own words

<a id="e-l17-01"></a>
**Explain it in your own words · E-L17-01** · *open answer*

Explain to Marta, in 5–7 lines, why the networks in the new plan have different sizes and why the technician assigned them from the largest to the smallest. Compare it to filling a closet or a box.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that each network is the size it needs to be (guests large, workshop floor small);
- explains that large networks have to start at “round” points, and that if you place them first, the small ones fill the space that is left;
- uses a concrete comparison.

**Example:** “Before, we had split everything into four equal parts, like four identical drawers: the guests' drawer was too small for everything, and the workshop floor's drawer was mostly empty. Now each network has a drawer of the right size. It is like packing a suitcase: first you put in the shoes and the toiletry bag, which are bulky and have to go in a certain way, and then you slip the socks and T-shirts into the spaces that are left. If you start with the socks, in the end the shoes won't fit.”

</details>

---

<a id="l17_r2"></a>
## Summary

- **VLSM:** subnets with different prefixes in the same block, each as large as it needs to be.
- Method: **prefixes from the requirements → largest to smallest → first free, aligned starting point → check**. The gateway counts as one of the hosts you need.
- **Alignment:** a subnet of size D starts only at a multiple of D (start ÷ D is a whole number).
- Mistakes in a plan: **not aligned**, **overlapping**, **too small**, **outside the block**. You find them by writing the ranges from network address to broadcast address.
- Useful convention: gateway = first host. Always leave **free space** to grow.
- **Exact summary:** contiguous networks that completely fill an aligned block are advertised as a single prefix (four `/24` networks from `.4` to `.7` = `/22`).
- The garage's plan (draft): guests `.0/25`, second site `.128/27`, office `.160/27`, storeroom `.192/28`, workshop floor `.208/28`, management `.224/28`, link `.240/30`, free `.244`–`.255`.

---

<a id="l17_v"></a>
## 17.9 Lesson quiz

Ten questions; the last three review L16, L14, and L13. Note how sure you are of each answer, then check it in section 17.10.

<a id="v-l17-01"></a>
### V-L17-01 · single choice

Which of these is a valid `/29` network address?

- **A.** `192.168.1.20/29`
- **B.** `192.168.1.36/29`
- **C.** `192.168.1.48/29`
- **D.** `192.168.1.100/29`

<a id="v-l17-02"></a>
### V-L17-02 · calculation

From `10.0.0.0/24`, use VLSM to assign: A 60 hosts, B 28 hosts, C 12 hosts. Write the three subnets with their broadcast addresses.

<a id="v-l17-03"></a>
### V-L17-03 · find the mistake

A plan contains `172.16.1.0/25` for the users and `172.16.1.64/26` for the servers. What is the problem?

<a id="v-l17-04"></a>
### V-L17-04 · scenario

A colleague assigns the small networks first: a `/30` at `.0`, then a `/28` at `.16`. Then they need a `/25`. What is the first possible starting point for the `/25`? What has been wasted?

<a id="v-l17-05"></a>
### V-L17-05 · single choice

Which prefix exactly summarizes `192.168.8.0/24` and `192.168.9.0/24`?

- **A.** `192.168.8.0/22`
- **B.** `192.168.8.0/23`
- **C.** `192.168.9.0/23`
- **D.** `192.168.0.0/16`

<a id="v-l17-06"></a>
### V-L17-06 · true or false, with reasons

“With VLSM, you can fit one network of 120 hosts and one of 130 hosts into a `/24`.”

<a id="v-l17-07"></a>
### V-L17-07 · open answer

Why is it useful to leave free space in an addressing plan, even if you do not need it today?

<a id="v-l17-08"></a>
### V-L17-08 · review L16 · calculation

How many `/28` subnets are there in a `/24`, and how many hosts does each one have?

<a id="v-l17-09"></a>
### V-L17-09 · review L14 · single choice

The plan for the second site uses `192.168.20.0/24`. What type of address is it?

- **A.** Public
- **B.** Documentation
- **C.** APIPA
- **D.** Private

<a id="v-l17-10"></a>
### V-L17-10 · review L13 · find the mistake

In the garage's plan, an office PC is configured with `192.168.10.180/27` and gateway `192.168.10.129`. What will not work, and why?

---

<a id="l17_s"></a>
## 17.10 Explained solutions

<a id="s-v-l17-01"></a>
### Solution V-L17-01

**Correct answer: C.**

- **A.** 20 ÷ 8 = 2.5: not aligned.
- **B.** 36 ÷ 8 = 4.5: not aligned.
- **C.** Correct: 48 ÷ 8 = 6.
- **D.** 100 ÷ 8 = 12.5: not aligned.

<a id="s-v-l17-02"></a>
### Solution V-L17-02

A `/26`, B `/27`, C `/28`, in this order:

| Network | Subnet | Broadcast |
| --- | --- | --- |
| A | `10.0.0.0/26` | 10.0.0.63 |
| B | `10.0.0.64/27` | 10.0.0.95 |
| C | `10.0.0.96/28` | 10.0.0.111 |

<a id="s-v-l17-03"></a>
### Solution V-L17-03

**They overlap.** `172.16.1.0/25` runs from .0 to .127 and contains `172.16.1.64/26` (.64–.127). The whole server network is inside the user network. One way to fix it: move the servers to `172.16.1.128/26`.

<a id="s-v-l17-04"></a>
### Solution V-L17-04

Already taken: .0–.3 (`/30`) and .16–.31 (`/28`). The `/25` has to start at 0 or 128, and 0 is taken, so it goes at **`.128`**. The addresses from .4 to .15 and from .32 to .127 are still free, but they are **fragmented**: a block of 128 no longer fits there, and the lower half of the `/24` is almost wasted for large networks. If your colleague had started with the largest network, the `/25` would have gone at .0 and the small ones right after it, starting at .128.

<a id="s-v-l17-05"></a>
### Solution V-L17-05

**Correct answer: B.**

- **A.** `/22` covers 8 to 11: too much.
- **B.** Correct: two contiguous `/24` networks, and 8 is a multiple of 2.
- **C.** 9 is not an aligned starting point for a `/23`.
- **D.** It includes every `192.168.x.0` network.

<a id="s-v-l17-06"></a>
### Solution V-L17-06

**False.** 130 hosts need a whole `/24` (2⁸ − 2 = 254, while a `/25` has only 126), so nothing is left for the other network. VLSM helps you avoid waste, but it does not create addresses: a `/24` always has 256 addresses in total.

<a id="s-v-l17-07"></a>
### Solution V-L17-07

Because networks grow (new devices, new sites, new services), and **renumbering** a network that is already in use is slow and risky: you have to change addresses, gateways, security rules, and documentation. Free space lets you enlarge or add networks without touching the others, and keep contiguous blocks that can be summarized. A good answer mentions growth and the cost of renumbering.

<a id="s-v-l17-08"></a>
### Solution V-L17-08

4 borrowed bits: **16 subnets**, each with 2⁴ − 2 = **14 hosts**. Reread [16.2 in L16](L16_subnetting_2.md#l16_2).

<a id="s-v-l17-09"></a>
### Solution V-L17-09

**Correct answer: D.**

- **A.** All of `192.168.0.0/16` is private.
- **B.** The documentation blocks are `192.0.2.0/24`, `198.51.100.0/24`, and `203.0.113.0/24`.
- **C.** APIPA is `169.254.0.0/16`.
- **D.** Correct: it is in one of the RFC 1918 blocks.

Reread [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

<a id="s-v-l17-10"></a>
### Solution V-L17-10

The PC is on the office network, `192.168.10.160/27` (.160–.191). The gateway `.129` belongs to the second site's network (`.128/27`): for the PC it is **remote**, and the PC cannot deliver packets directly to a remote gateway. It will reach its neighbors in the office, but not the other networks or the Internet. In some networks a router can hide the mistake (*proxy ARP*, [37.6 in L37](L37_statiche_ipv4.md#l37_6)), but you should still correct the gateway. The right one, according to the plan's convention, is **`192.168.10.161`**. Reread [13.5 in L13](L13_ipv4.md#l13_5).

---

<a id="l17_k"></a>
## 17.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L17-01 | What is VLSM? | Subnets with different prefixes in the same block |
| K-L17-02 | In what order do you assign networks with VLSM? | From the largest to the smallest |
| K-L17-03 | The alignment rule? | A subnet of size D starts at a multiple of D |
| K-L17-04 | The four checks on a plan? | Alignment, overlaps, capacity, boundaries |
| K-L17-05 | How do you find an overlap? | Write the ranges from network address to broadcast address and compare them |
| K-L17-06 | When do several networks have an exact summary? | When together they completely fill an aligned block |
| K-L17-07 | Summary of `10.1.4.0/24`–`10.1.7.0/24`? | `10.1.4.0/22` |
| K-L17-08 | Why leave free space? | To grow without having to renumber |

---

<a id="l17_f"></a>
## Lesson sources

- V. Fuller, T. Li, *Classless Inter-domain Routing (CIDR)*, RFC 4632, 2006: variable-length prefixes and aggregation.
- J. Mogul, J. Postel, *Internet Standard Subnetting Procedure*, RFC 950, 1985.
- Microsoft Learn, *route*: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/route_ws2008>. The mask error is explained in the command's help, `route /?`.
- Cisco, *Understand Proxy ARP*, document 13718, 2026: <https://www.cisco.com/c/en/us/support/docs/ip/dynamic-address-allocation-resolution/13718-5.html>.
- Cisco, official exam topics for 200-301 v2.0: objective 1.3.

The travel agency, the moving company, and the gym are fictional.

---

[← Lesson 16 · Subnetting 2: dividing a network](L16_subnetting_2.md) · [Contents](../README.md#contents) · [Lesson 18 · IPv6: why it exists and how to write it →](L18_ipv6.md)
