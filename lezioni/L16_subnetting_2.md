<a id="l16"></a>
# Lesson 16 · Subnetting 2: dividing a network

*Part III · Addresses and destinations*

| | |
| --- | --- |
| **Time** | About two hours. Best split into two sessions, with the break after section 16.4. |
| **You need** | Graph paper, a pencil, and the summary sheet from L15 (F-L15-07). For the activity in 16.7, Packet Tracer. |
| **Before this lesson** | [L15 Subnetting 1](L15_subnetting_1.md): blocks, 2ʰ addresses, network and broadcast, the block method. |
| **CCNA v2.0 exam** | 1.3: dividing a block into subnets, and choosing the mask from the number of networks or hosts. |

**By the end of this lesson, you will be able to:**

1. explain what it means to **borrow** bits from the host portion;
2. calculate how many **subnets** and how many **hosts** you get with a given prefix;
3. choose the right prefix, starting from how many networks or how many hosts you need;
4. **list** the subnets, each with its network address, first host, last host, and broadcast address, with no overlaps;
5. do the same when the boundary falls in the third octet.

---

<a id="l16_1"></a>
## 16.1 Today's problem: four networks for the garage

The garage is growing. Today everything is on the network `192.168.10.0/24`: the office PCs, the shop server, the diagnostic station, the storeroom's tablet and label printer, the office printer, and Marta's phone. And now Marta wants to add Wi-Fi for the customers in the waiting room.

The technician is worried:

> “A customer who connects to the waiting room Wi-Fi would be on the same network as the server that holds the accounts. Every broadcast from every phone reaches everyone. And if there is a problem one day, you can't tell where it is coming from. Before we buy the new switch, let's make a plan: we divide the network into four separate networks. Office, workshop floor, storeroom, guests.”

The managed switch will arrive later (Part IV). From then on, step by step, the networks will become real. Today we design them **on paper**: four networks, carved out of `192.168.10.0/24`, that do not overlap.

<a id="l16_p"></a>
### Take a guess

<a id="p-l16-01"></a>
**Take a guess · P-L16-01** · *prediction*

If you divide `192.168.10.0/24` into **four** equal networks, what prefix will they have?

- **A.** `/4`
- **B.** `/25`
- **C.** `/26`
- **D.** `/28`

<a id="p-l16-02"></a>
**Take a guess · P-L16-02** · *prediction*

When you divide a network into smaller pieces, do you **lose** any addresses that devices could use?

- **A.** No: the hosts still add up to 254.
- **B.** Yes: each subnet has its own network and broadcast addresses, so you lose 2 addresses for each extra piece.
- **C.** Yes: you lose half of the addresses.
- **D.** No, you actually gain some.

You will find the answers in sections 16.2 and 16.3.

<a id="l16_r"></a>
### What you need to know already

<a id="r-l16-01"></a>
**Quick check · R-L16-01**

How many addresses does a `/27` block have, and how many can you assign?

<details>
<summary>Feedback</summary>

h = 32 − 27 = 5 host bits: 2⁵ = **32** addresses, **30** of them assignable (you take away the network and broadcast addresses). Reread [15.3 in L15](L15_subnetting_1.md#l15_3).

</details>

<a id="r-l16-02"></a>
**Quick check · R-L16-02**

With the mask 255.255.255.224, what is the block size?

<details>
<summary>Feedback</summary>

256 − 224 = **32**. Reread [15.6 in L15](L15_subnetting_1.md#l15_6).

</details>

---

<a id="l16_2"></a>
## 16.2 Borrowing bits

In `192.168.10.0/24` there are 24 network bits and 8 host bits. To divide the network into several subnets, the trick is to **make the prefix longer**: some of the host bits become network bits. We say that you **borrow** them.

Each bit you borrow **doubles** the number of subnets and **halves** the size of each one:

<a id="t-l16-01"></a>
**Table 16.1 · T-L16-01** · dividing a `/24`

| Borrowed bits | New prefix | Subnets | Addresses per subnet | Hosts per subnet | Mask |
| --- | --- | --- | --- | --- | --- |
| 0 | `/24` | 1 | 256 | 254 | 255.255.255.0 |
| 1 | `/25` | 2 | 128 | 126 | 255.255.255.128 |
| 2 | `/26` | 4 | 64 | 62 | 255.255.255.192 |
| 3 | `/27` | 8 | 32 | 30 | 255.255.255.224 |
| 4 | `/28` | 16 | 16 | 14 | 255.255.255.240 |
| 5 | `/29` | 32 | 8 | 6 | 255.255.255.248 |
| 6 | `/30` | 64 | 4 | 2 | 255.255.255.252 |

These are the two formulas to remember, where **n** is the number of borrowed bits and **h** the number of host bits left:

- **subnets = 2ⁿ**
- **hosts per subnet = 2ʰ − 2**

Here is the answer to **P-L16-01**: it is **C**, **`/26`**. Four subnets = 2², so you borrow 2 bits: 24 + 2 = 26. The `/4` (**A**) mistakes the number of networks for a prefix. The `/25` (**B**) gives only two networks. The `/28` (**D**) gives sixteen: that is fine if you need more networks, but each one would have only 14 hosts.

<a id="f-l16-01"></a>
**Figure 16.1**

![The line from 0 to 255 divided first into two blocks of 128, then into four of 64, then into eight of 32: each borrowed bit halves the size of the blocks and doubles their number.](../figure/L16/F-L16-01.svg)

Each borrowed bit splits every block in two: a `/24` becomes two `/25`s, then four `/26`s, then eight `/27`s.

<a id="q-l16-01"></a>
**Stop and try · Q-L16-01** · *calculation*

Divide `192.168.10.0/24` by borrowing **3** bits. How many subnets do you get, with what prefix, and how many hosts does each one have?

<details>
<summary>Feedback</summary>

2³ = **8 subnets**, prefix **`/27`**, each with 2⁵ − 2 = **30 hosts**. If you answered 6 hosts, you used the 3 borrowed bits (2³ − 2) instead of the 5 host bits that are left; if you answered 32, you forgot the network and broadcast addresses.

</details>

---

<a id="l16_3"></a>
## 16.3 Listing the subnets

Once you have chosen the prefix, you list the subnets with the block method from L15: the first one starts at the network address of the original block, and each of the others starts **one block size** further on.

<a id="es-l16-01"></a>
**Worked example · ES-L16-01** · the garage's four networks

`192.168.10.0/24` divided into `/26`s. Block size: 256 − 192 = **64**. Starting points: 0, 64, 128, 192.

<a id="t-l16-02"></a>
**Table 16.2 · T-L16-02** · the garage's four networks, on paper

| Network | Subnet | First host | Last host | Broadcast |
| --- | --- | --- | --- | --- |
| Office | `192.168.10.0/26` | 192.168.10.1 | 192.168.10.62 | 192.168.10.63 |
| Workshop floor | `192.168.10.64/26` | 192.168.10.65 | 192.168.10.126 | 192.168.10.127 |
| Storeroom | `192.168.10.128/26` | 192.168.10.129 | 192.168.10.190 | 192.168.10.191 |
| Guests | `192.168.10.192/26` | 192.168.10.193 | 192.168.10.254 | 192.168.10.255 |

**The reasoning in brief:** each row starts one address after the previous row ends; the broadcast address of each row is one less than the start of the next row. If this is true for every row, and the last broadcast address is the same as the broadcast address of the original network (`.255`), you have left no gaps and created no overlaps.

Here is the answer to **P-L16-02**: it is **B**. Before, there were 254 hosts. Now each `/26` has 62, and 4 × 62 = **248**: you have lost **6**, that is, one extra network address and one extra broadcast address for each of the three added subnets. The total does not stay the same (**A**), you do not lose half (**C**: that would leave 127), and you do not gain anything (**D**). This is the price of separation, and it is a small one.

> **In the real world · What about today's addresses?** With this plan, the tablet (`.200`) and the label printer (`.210`) would end up on the guest network, and the diagnostic station (`.40`) on the office network. When the networks become real, many devices will change address. You do it once, without rushing, following the plan: this is exactly why you write the plan first.

<a id="cg-l16-01"></a>
**Guided case · CG-L16-01** · eight networks

Divide `172.16.5.0/24` into **8** equal subnets. Fill in the blanks.

1. Borrowed bits: **____**; prefix: **____**; mask: **____**.
2. Block size: **____**.
3. Complete the table (the first three subnets and the last one).

| No. | Subnet | First host | Last host | Broadcast |
| --- | --- | --- | --- | --- |
| 1 | **________** | **________** | **________** | **________** |
| 2 | **________** | **________** | **________** | **________** |
| 3 | **________** | **________** | **________** | **________** |
| 8 | **________** | **________** | **________** | **________** |

<details>
<summary>Feedback</summary>

1. **3** bits (2³ = 8); **`/27`**; **255.255.255.224**.
2. 256 − 224 = **32**.
3.

| No. | Subnet | First host | Last host | Broadcast |
| --- | --- | --- | --- | --- |
| 1 | `172.16.5.0/27` | 172.16.5.1 | 172.16.5.30 | 172.16.5.31 |
| 2 | `172.16.5.32/27` | 172.16.5.33 | 172.16.5.62 | 172.16.5.63 |
| 3 | `172.16.5.64/27` | 172.16.5.65 | 172.16.5.94 | 172.16.5.95 |
| 8 | `172.16.5.224/27` | 172.16.5.225 | 172.16.5.254 | 172.16.5.255 |

Check: the eighth subnet starts at 7 × 32 = 224 and ends at 255, the broadcast address of the original `/24`.

</details>

---

<a id="l16_4"></a>
## 16.4 Choosing the prefix: how many networks, how many hosts

In practice, nobody tells you “borrow 3 bits”. They tell you “we need **this many networks**” or “each network must have **this many hosts**”. You choose the prefix from the requirements.

**If you know the number of networks (R):** find the smallest n such that **2ⁿ ≥ R**.

**If you know the number of hosts per network (H):** find the smallest h such that **2ʰ − 2 ≥ H**; the prefix is 32 − h.

Often **both** requirements apply, and you have to check that you can meet them at the same time.

<a id="es-l16-02"></a>
**Worked example · ES-L16-02** · six networks with at least 25 hosts

You have `192.168.50.0/24` and need to get **6 networks** out of it, each with **at least 25 hosts**.

1. **Networks:** 2² = 4 is not enough, 2³ = 8 ≥ 6. You need **3 bits** → `/27`.
2. **Hosts:** with `/27`, 5 bits are left: 2⁵ − 2 = **30** ≥ 25. That works.
3. **Overall check:** 8 networks of 30 hosts. You use 6 of them, and **2 stay in reserve**: great for future growth.
4. **First subnet:** `192.168.50.0/27`; the last of the six, the sixth, starts at 5 × 32 = 160: `192.168.50.160/27`.

What if you needed 6 networks with at least **40** hosts? With `/27` you get 30 hosts: too few. With `/26` you get 62 hosts, but only 4 networks: too few. It **cannot be done** with a single `/24`: each network needs at least a `/26`, and 6 × 64 = 384 addresses do not fit into 256. The only way is to start from a larger block (for example a `/23`). **VLSM**, which you will see in L17, helps in a different case: when the networks have different sizes, for example one with 40 hosts and five with 20.

**The reasoning in brief:** from the requirements you work out n (networks) and h (hosts); n + h cannot be larger than the number of host bits in the original block. If it is, the block is too small.

<a id="q-l16-02"></a>
**Stop and try · Q-L16-02** · *single choice*

You have `10.1.1.0/24` and need networks with at least **100 hosts** each. What is the longest prefix (that is, the smallest networks) that works, and how many networks do you get?

- **A.** `/25`, 2 networks
- **B.** `/26`, 4 networks
- **C.** `/24`, 1 network
- **D.** `/27`, 8 networks

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: with `/25` you get 2⁷ − 2 = 126 hosts ≥ 100, and there are 2 networks.
- **B.** With `/26` you get 62 hosts: too few.
- **C.** The number of hosts is fine, but this is not the **longest** prefix: you would waste half of the block.
- **D.** 30 hosts: too few.

</details>

> **Break.** If you need one, stop here. When you start again, try to answer: how many bits do you need for 5 networks? How many hosts does a `/28` have?

---

<a id="l16_5"></a>
## 16.5 When the boundary falls in the third octet

With larger blocks, like the ones that companies use in the `10.` range, subnets can be larger than 256 addresses. In that case the interesting octet is the **third**, and inside each subnet the fourth runs through all its possible values.

<a id="es-l16-03"></a>
**Worked example · ES-L16-03** · `10.20.0.0/16` into sixteen networks

1. **Networks:** 16 = 2⁴ → **4 borrowed bits** → `/20`.
2. **Mask:** 20 bits set to 1 = 255.255.**240**.0. The interesting octet is the **third**.
3. **Block size in the third octet:** 256 − 240 = **16**.
4. **Hosts:** h = 32 − 20 = 12 bits: 2¹² − 2 = **4,094** hosts per network.
5. **List:**

| No. | Subnet | First host | Last host | Broadcast |
| --- | --- | --- | --- | --- |
| 1 | `10.20.0.0/20` | 10.20.0.1 | 10.20.15.254 | 10.20.15.255 |
| 2 | `10.20.16.0/20` | 10.20.16.1 | 10.20.31.254 | 10.20.31.255 |
| 3 | `10.20.32.0/20` | 10.20.32.1 | 10.20.47.254 | 10.20.47.255 |
| 16 | `10.20.240.0/20` | 10.20.240.1 | 10.20.255.254 | 10.20.255.255 |

Notice the pattern: the third octet goes up in steps of 16; in the broadcast address, the third octet is “the start of the next subnet minus one” and the fourth is **255**; the first host has **1** in the fourth octet, and the last host has **254**.

> **Common mistake · “The last host of `10.20.0.0/20` is `10.20.0.254`.”** No: in that subnet the third octet does not stop at 0. It goes up to 15. The subnet contains `10.20.1.x`, `10.20.2.x`… all the way to `10.20.15.x`. When the interesting octet is the third, the fourth octet runs through all its values, from 0 to 255, several times inside each subnet: as many times as the block size in the third octet. Here, with `/20`, that is sixteen times.

<a id="q-l16-03"></a>
**Stop and try · Q-L16-03** · *calculation*

The host `10.20.37.200` belongs to one of the `/20` subnets in ES-L16-03. Which one? What is its broadcast address?

<details>
<summary>Feedback</summary>

In the third octet, the largest multiple of 16 that does not exceed 37 is **32**. Subnet **`10.20.32.0/20`**, broadcast address **`10.20.47.255`**. It is the third row of the table.

</details>

---

<a id="l16_6"></a>
## 16.6 Two notes for the exam

**Subnet zero and the “all-ones” subnet.** In some old books you will read that the **first** subnet (the one where the borrowed bits are all 0, like `192.168.10.0/26`) and the **last** (where they are all 1, like `192.168.10.192/26`) “are not used”, so the number of subnets is 2ⁿ − 2. That was a rule from the 1980s. Both have been in use for decades, and Cisco devices accept them with no special configuration. On the exam and in this book: **subnets = 2ⁿ**.

**Links between two routers.** A link with only two ends (two routers) does not need 62 addresses: a **`/30`** gives exactly 2 hosts. There is also the **`/31`**, which has only 2 addresses in total and assigns both of them, with no network address or broadcast address: it is an exception reserved for point-to-point links (RFC 3021). You will use them in L17 and in Part V.

---

<a id="l16_7"></a>
## 16.7 Two subnets on one switch

<a id="a-l16-01"></a>
**Activity · A-L16-01** · same switch, different networks

1. Open `L02_primo_lab.pkt`. Change the addresses like this (mask 255.255.255.128 for all of them):
   - PC0: `192.168.1.10`
   - PC1: `192.168.1.100`
   - PC2: `192.168.1.200`
2. Before you try it, **predict** the result in your notebook: from PC0, does the ping to PC1 work? And the ping to PC2?
3. Try the two pings.
4. Set PC1 back to `192.168.1.11` and PC2 to `192.168.1.12`, with mask 255.255.255.0 on all of them, and repeat. Save the file: the next lessons start from these addresses.

<details>
<summary>What to expect</summary>

With `/25` the block size is 128: PC0 and PC1 are on `192.168.1.0/25` (from .0 to .127), PC2 is on `192.168.1.128/25`. The ping **PC0 → PC1 works**, and **PC0 → PC2 does not**: for PC0, PC2 is remote, and reaching it takes a gateway that is not there. There is one switch, but there are two networks. Watch out: PC0's **broadcasts** still reach PC2 as well, because a switch without VLANs does not separate them (L12). VLANs will do that (L27). With 255.255.255.0 all the PCs are back on a single network and the pings work.

The same goes for the garage: when the four networks are real, they will need a router to talk to each other (Part V, L36).

</details>

<a id="ct-l16-01"></a>
**Your turn · CT-L16-01** · the school

A school has been given `172.20.64.0/18` and wants one network for each classroom: **40 classrooms**, with at least **200 devices** per classroom (students' laptops, tablets, phones on the Wi-Fi). Propose a prefix, check both requirements, and write the first, second, and last subnets.

<details>
<summary>Solution</summary>

1. **Hosts:** 2⁸ − 2 = 254 ≥ 200, while 2⁷ − 2 = 126 is not enough: h = **8** → `/24`.
2. **Networks:** from `/18` to `/24` you borrow 6 bits: 2⁶ = **64** networks ≥ 40. That works, with 24 networks in reserve.
3. **List:** with `/24` each network takes up one value of the third octet. The `/18` block goes from `172.20.64.0` to `172.20.127.255`.
   - first: **`172.20.64.0/24`** (hosts from .64.1 to .64.254, broadcast `172.20.64.255`);
   - second: **`172.20.65.0/24`**;
   - last (the 64th): **`172.20.127.0/24`**, broadcast `172.20.127.255`.

If you chose `/23` (510 hosts), you met the requirement for hosts but not the one for networks: you get only 32, and you need 40. A good answer checks **both** requirements.

</details>

---

<a id="l16_8"></a>
## 16.8 Explain it in your own words

<a id="e-l16-01"></a>
**Explain it in your own words · E-L16-01** · *open answer*

Explain to Marta, in 5–7 lines, why the technician wants to divide the network into four and what “price” you pay for dividing it. Use the words broadcast, security, and addresses.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that separate networks, each with its own VLAN (L27), split up the **broadcasts** (L12) and let you control who talks to whom, with rules on the router (**security**: guests stay away from the server; the rules are the ACLs in L55);
- says that each network gets a share of the 256 **addresses**, and that you lose a few of them to the network and broadcast addresses of each one;
- mentions that a router will be needed for the networks to talk to each other, and that some devices will change address.

**Example:** “Right now customers, PCs, the server, and the workshop machines are all in the same room: everyone hears every announcement the others make, and anyone who connects to the Wi-Fi is right next door to the shop software. If we divide it into four networks, guests will have their own: to get to the server they will have to go through the router, and there we can put a rule that stops them. Each network will have 62 usable addresses, more than enough: in total we lose six, the price of the boundaries. When the new switch arrives, we will change the addresses by following the plan.”

</details>

---

<a id="l16_r2"></a>
## Summary

- Dividing a network = **borrowing** host bits: the prefix gets longer.
- With **n** borrowed bits and **h** host bits left: **subnets = 2ⁿ**, **hosts = 2ʰ − 2**. Each extra borrowed bit doubles the networks and halves the number of addresses in each one.
- You list the subnets in steps of **one block size** (256 − the mask in the interesting octet). Each row starts at the previous broadcast address plus one, and the last broadcast address is the same as that of the original block.
- From the requirements: networks → 2ⁿ ≥ R; hosts → 2ʰ − 2 ≥ H; check that n + h fits in the bits available.
- If the interesting octet is the **third**, the fourth runs through all its values: first host `x.y.z.1`, broadcast `x.y.(z+block−1).255`.
- The first and last subnets **are used** (subnets = 2ⁿ). Links between two routers: `/30`, or `/31`.
- The garage's plan (on paper): `192.168.10.0/26` office, `.64/26` workshop floor, `.128/26` storeroom, `.192/26` guests.

---

<a id="l16_v"></a>
## 16.9 Lesson quiz

Ten questions; the last three review L12, L13, and L15. Note how sure you are of each answer, then check it in section 16.10.

<a id="v-l16-01"></a>
### V-L16-01 · calculation

How many subnets, and how many hosts per subnet, do you get when you divide a `/24` into `/29`s?

<a id="v-l16-02"></a>
### V-L16-02 · single choice

You need **12 networks** from a `/24`. Which prefix gives you enough networks and the most hosts per network?

- **A.** `/26`
- **B.** `/27`
- **C.** `/28`
- **D.** `/29`

<a id="v-l16-03"></a>
### V-L16-03 · calculation

List all the `/26` subnets of `10.8.3.0/24`, with their broadcast addresses.

<a id="v-l16-04"></a>
### V-L16-04 · find the mistake

A colleague divides `192.168.7.0/24` into `/27`s and writes: “Second subnet: `192.168.7.32/27`, first host .33, last host .63, broadcast .64”. Correct it.

<a id="v-l16-05"></a>
### V-L16-05 · scenario

You have `192.168.100.0/24` and need to get 3 networks out of it: one with **100 hosts** and two with **50 hosts**. Can you do it with subnets that are all the same size? Give your reasons.

<a id="v-l16-06"></a>
### V-L16-06 · calculation

`172.16.0.0/16` is divided into `/22`s. How many subnets are there? What is the fifth subnet, and what is its broadcast address?

<a id="v-l16-07"></a>
### V-L16-07 · true or false, with reasons

“When you divide a `/24` into four `/26`s, you cannot use the first subnet (`.0/26`).”

<a id="v-l16-08"></a>
### V-L16-08 · review L15 · calculation

Find the network address, broadcast address, first host, and last host for `192.168.10.140/27`.

<a id="v-l16-09"></a>
### V-L16-09 · review L13 · scenario

The PC `192.168.10.20/26` (office, in the garage's plan) wants to reach the diagnostic station, which has been moved to `192.168.10.70/26`. Is it local or remote? What is needed?

<a id="v-l16-10"></a>
### V-L16-10 · review L12 · single choice

Why does dividing a large network into several networks reduce the broadcast “noise”?

- **A.** Because smaller networks have shorter broadcasts.
- **B.** Because each broadcast reaches only the devices on its own network: the router does not forward it.
- **C.** Because switches filter the broadcasts of small networks.
- **D.** Because small networks do not use broadcasts.

---

<a id="l16_s"></a>
## 16.10 Explained solutions

<a id="s-v-l16-01"></a>
### Solution V-L16-01

From `/24` to `/29`: 5 borrowed bits → 2⁵ = **32 subnets**; 3 host bits are left → 2³ − 2 = **6 hosts**.

<a id="s-v-l16-02"></a>
### Solution V-L16-02

**Correct answer: C.**

- **A.** `/26` gives 4 networks: too few.
- **B.** `/27` gives 8 networks: too few.
- **C.** Correct: 2⁴ = 16 ≥ 12, with 14 hosts each.
- **D.** `/29` gives 32 networks, but only 6 hosts: the number of networks is fine, but it is not the prefix with the most hosts.

<a id="s-v-l16-03"></a>
### Solution V-L16-03

Block size 64.

| Subnet | Broadcast |
| --- | --- |
| `10.8.3.0/26` | 10.8.3.63 |
| `10.8.3.64/26` | 10.8.3.127 |
| `10.8.3.128/26` | 10.8.3.191 |
| `10.8.3.192/26` | 10.8.3.255 |

<a id="s-v-l16-04"></a>
### Solution V-L16-04

The block size is 32: the second subnet goes from .32 to .63. **Broadcast .63**, **last host .62**. The address .64 is the network address of the **third** subnet. A common mistake is to count 32 addresses starting from .33 instead of from .32.

<a id="s-v-l16-05"></a>
### Solution V-L16-05

**No.** The largest network needs 100 hosts → `/25` (126 hosts); but with `/25` you get only **2** equal networks. With `/26` you get 4 networks, but with 62 hosts each: the network with 100 does not fit. With networks of different sizes (one `/25` and two `/26`s), however, everything fits: that is VLSM, in L17.

<a id="s-v-l16-06"></a>
### Solution V-L16-06

From `/16` to `/22`: 6 bits → **64 subnets**. Mask 255.255.**252**.0: block size 4 in the third octet. The fifth subnet starts at 4 × 4 = 16: **`172.16.16.0/22`**, broadcast **`172.16.19.255`**.

<a id="s-v-l16-07"></a>
### Solution V-L16-07

**False.** The “subnet zero” rule is history: today the first and last subnets are used normally, and all four `/26`s are usable.

<a id="s-v-l16-08"></a>
### Solution V-L16-08

Block size 32; the largest multiple that does not exceed 140 is 128. Network **`192.168.10.128`**, broadcast **`192.168.10.159`**, hosts from **.129** to **.158**. Reread [15.6 in L15](L15_subnetting_1.md#l15_6).

<a id="s-v-l16-09"></a>
### Solution V-L16-09

`192.168.10.20/26` is on the network `.0/26` (0–63); `.70` is on the network `.64/26` (64–127). **Remote**: you need a **gateway**, that is, a router that connects the two networks, and each network will have its own gateway address (for example `.1` and `.65`). You will build this in Part V. Reread [13.5 in L13](L13_ipv4.md#l13_5).

<a id="s-v-l16-10"></a>
### Solution V-L16-10

**Correct answer: B.**

- **A.** The length of a broadcast has nothing to do with it.
- **B.** Correct: the router does not forward broadcasts from one network to another. This is true when each network has its own switch or its own VLAN (L27): changing only the addresses and the mask is not enough, because two subnets on the same switch without VLANs still receive the same broadcasts.
- **C.** Switches flood broadcasts, whatever the size of the network.
- **D.** Small networks use broadcasts too, just like large ones.

Reread [12.6 in L12](L12_switch.md#l12_6).

---

<a id="l16_k"></a>
## 16.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L16-01 | Formula for the number of subnets with n borrowed bits? | 2ⁿ |
| K-L16-02 | Formula for the number of hosts with h host bits? | 2ʰ − 2 |
| K-L16-03 | A `/24` divided into `/26`s: how many networks, how many hosts? | 4 networks with 62 hosts each |
| K-L16-04 | How do you choose the prefix for R networks? | The smallest n with 2ⁿ ≥ R; borrow n bits |
| K-L16-05 | How do you choose the prefix for H hosts? | The smallest h with 2ʰ − 2 ≥ H; prefix 32 − h |
| K-L16-06 | How do you check that your list is right? | Each row starts at the previous broadcast address plus one, and the last broadcast address is the same as that of the original block |
| K-L16-07 | Subnet zero: can you use it? | Yes: subnets = 2ⁿ |
| K-L16-08 | Typical prefix between two routers? | `/30` (2 hosts), or `/31` |

---

<a id="l16_f"></a>
## Lesson sources

- J. Mogul, J. Postel, *Internet Standard Subnetting Procedure*, RFC 950, 1985 (also the historical rule about subnet zero).
- Cisco, *Configure Subnet Zero and All-Ones Subnet*, document 13711, 2023: using the first and last subnets. <https://www.cisco.com/c/en/us/support/docs/ip/dynamic-address-allocation-resolution/13711-40.html>.
- V. Fuller, T. Li, *CIDR*, RFC 4632, 2006.
- A. Retana et al., *Using 31-Bit Prefixes on IPv4 Point-to-Point Links*, RFC 3021, 2000.
- Cisco, official exam topics for 200-301 v2.0: objective 1.3.

The school in the case is fictional.

---

[← Lesson 15 · Subnetting 1: finding the network, broadcast, and hosts](L15_subnetting_1.md) · [Contents](../README.md#contents) · [Lesson 17 · Subnetting 3: VLSM and the addressing plan →](L17_subnetting_3.md)
