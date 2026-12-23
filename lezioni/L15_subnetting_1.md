<a id="l15"></a>
# Lesson 15 · Subnetting 1: finding the network, broadcast, and hosts

*Part III · Addresses and destinations*

| | |
| --- | --- |
| **Time** | About two and a half hours. Best split into two sessions, with the break after section 15.6. |
| **You need** | Paper, a pencil and, if you like, the calculator on your phone. No lab. |
| **Before this lesson** | [L04 Bits, bytes, and binary numbers](L04_bit_byte_binario.md) and [L13 IPv4: address, mask, and gateway](L13_ipv4.md) |
| **CCNA v2.0 exam** | 1.3: *Troubleshoot IPv4 address configuration, assignment, and subnetting (public and private)* |

**By the end of this lesson, you will be able to:**

1. say how many addresses a network contains from its prefix, for example `/26`;
2. given an address and its prefix, find the **network address**, the **broadcast address**, the **first host**, and the **last host**;
3. do it in two ways, with **bits** and with **blocks**, and use one to check the other;
4. work out whether two addresses belong to the same network;
5. spot a configuration mistake like the one you are about to see at the garage.

---

<a id="l15_1"></a>
## 15.1 Today's problem: the tablet that half works

It is Tuesday, and a new tablet for the storeroom has arrived at Rossi's Garage. Giorgio, who runs the storeroom, needs it for three things: printing labels for spare parts, using the shop software (the program that runs the garage's jobs, parts, and invoices), and ordering parts from the supplier's website.

The technician sent by the tablet's seller (not the one you know) set it up in a hurry, copying the settings from another customer, and left. An hour later Marta calls you:

> “The tablet prints labels, so the network works. But the shop software won't open, and the Internet doesn't work either. The Wi-Fi shows full bars. Can you take a look?”

You open the tablet's settings and find this:

| Setting | Value on the tablet |
| --- | --- |
| IP address | 192.168.10.200 |
| Subnet mask | 255.255.255.192 |
| Gateway | 192.168.10.1 |

You already know (you saw it in [L13](L13_ipv4.md)) that the garage's network is `192.168.10.0/24`, that is, mask 255.255.255.0. The router inside the provider's little box, which acts as the gateway, is `192.168.10.1`. The shop server is `192.168.10.10`. The label printer, installed last month, is `192.168.10.210`.

<a id="f-l15-01"></a>
**Figure 15.1**

![Network diagram: a switch connects the router, the server, the label printer, and the access point. The tablet, connected over Wi-Fi, has mask 255.255.255.192, while all the others have 255.255.255.0.](../figure/L15/F-L15-01.svg)

The garage's network after the tablet arrived. Every device uses the mask 255.255.255.0 except the tablet. For clarity, the router and the access point are drawn separately: at the garage, for now, both live inside the provider's box.

Something is wrong, but what? The tablet's address looks fine: it starts with 192.168.10 like all the others. The gateway is the right one. That leaves the *subnet mask* (we will just say “mask”), which differs from the one on the other devices. But can a different mask really let *one* printer work and nothing else?

By the end of this lesson you will be able to answer with certainty, and you will see why the symptom “it half works” is a valuable clue.

<a id="l15_p"></a>
### Take a guess

Before you read the explanation, try to answer. There is no grade, and getting it wrong is fine: this is for you. In an hour you can compare your answer with what you have learned, and you will notice what has changed in the way you think. Write your answer on a sheet of paper, even just the letter.

<a id="p-l15-01"></a>
**Take a guess · P-L15-01** · *prediction*

According to the tablet (address 192.168.10.200, mask 255.255.255.192), is the router `192.168.10.1` on the same network as the tablet?

- **A.** Yes: the first three octets match.
- **B.** Yes: the gateway is always on the host's network.
- **C.** No: the router should have the address .193.
- **D.** No: the mask rules it out.

<a id="p-l15-02"></a>
**Take a guess · P-L15-02** · *prediction*

How many addresses do you think a network with mask 255.255.255.192 contains? Going by instinct is fine.

- **A.** 192
- **B.** 26
- **C.** 64
- **D.** 256

Keep your answers. We will come back to P-L15-01 in section 15.5 and to P-L15-02 in section 15.3.

<a id="l15_r"></a>
### What you need to know already

Three quick questions to check that your tools are ready. If you cannot answer one, do not push ahead: open the lesson indicated, reread the section, and then come back here. It takes ten minutes and saves you an hour.

<a id="r-l15-01"></a>
**Quick check · R-L15-01**

Write 200 in binary, using 8 bits.

<details>
<summary>Feedback</summary>

**11001000.** The place values, from the left, are 128, 64, 32, 16, 8, 4, 2, 1. You need 128 + 64 + 8 = 200, so you put a 1 under 128, 64, and 8 and a 0 under the others.

If you got stuck, reread [converting decimal to binary in L04](L04_bit_byte_binario.md#l04_4).

</details>

<a id="r-l15-02"></a>
**Quick check · R-L15-02**

What does it mean to write `192.168.10.0/24`? Which mask corresponds to `/24`?

<details>
<summary>Feedback</summary>

The number after the slash is the **prefix** (its full name is *prefix length*): it tells you how many bits, counting from the left, are set to 1 in the mask. `/24` means 24 bits set to 1, so the first three octets are all 1s: **255.255.255.0**.

If you got stuck, reread [prefix notation in L13](L13_ipv4.md#l13_3).

</details>

<a id="r-l15-03"></a>
**Quick check · R-L15-03**

What is the result of the AND operation between 1 and 0? And between 1 and 1?

<details>
<summary>Feedback</summary>

1 AND 0 = **0**; 1 AND 1 = **1**. AND gives 1 only when both bits are 1. In L13 you used it to find a host's network: the mask “lets through” the bits where it has a 1 and zeroes out those where it has a 0.

If you got stuck, reread [the bitwise AND in L13](L13_ipv4.md#l13_4).

</details>

---

<a id="l15_2"></a>
## 15.2 A network is a block of addresses

Let's start with a picture. Think of a street with house numbers. All the houses on Rome Street share the name of the street. What tells them apart is the house number.

An IPv4 address works the same way: one part says **which network** the device is in (the “street”), the other says **which device** it is inside that network (the “house number”). The prefix, the number after the slash, shows where the first part ends and the second begins.

An IPv4 address is made of 32 bits. With `/24`:

- the first **24 bits** are the **network portion**: they are the same for every device in the network;
- the last **8 bits** are the **host portion**: they change from one device to another.

The word **host** means any device that has an IP address: a PC, a printer, a tablet, a router interface.

So far, nothing new compared with L13. The new point is this: **the boundary does not have to fall at the end of an octet.** It can sit after 26 bits, after 20, after 29: at any position from 0 to 32. And that is exactly what is happening on the tablet: 255.255.255.192 corresponds to `/26`. A network like this, carved out of a larger one, is also called a *subnet*: on the exam you will see both words.

> **Where the analogy stops working.** On a street, house numbers can be scattered, with gaps and numbers with a letter added. Not in an IP network: the addresses of a network are **all consecutive**, with no gaps, and they form a **block**. The block starts and ends at precise points, which we will soon learn to calculate.

<a id="f-l15-02"></a>
**Figure 15.2**

![The 32 bits of the address 192.168.10.200 divided into 26 network bits and 6 host bits](../figure/L15/F-L15-02.svg)

With `/26` the boundary falls inside the fourth octet: the first 26 bits identify the network, the last 6 the device.

<a id="l15_2_1"></a>
### 15.2.1 From prefix to mask, and back

In L13 you mostly worked with the mask 255.255.255.0, where each octet is either all 1s (255) or all 0s. Now the boundary can fall in the middle of an octet, and that octet of the mask will have some 1s on the left and some 0s on the right. What decimal number does that give?

You only need the place values you know from L04: 128, 64, 32, 16, 8, 4, 2, 1. The 1s in a mask always sit **on the left**, one after another, with no gaps. So:

- a single bit set to 1 is worth 128;
- two bits set to 1 are worth 128 + 64 = **192**;
- three bits set to 1 are worth 192 + 32 = **224**;
- and so on: each additional bit set to 1 **adds the next place value**.

<a id="t-l15-02"></a>
*Table 15.1 · The nine possible values of an octet in a mask*

| Bits set to 1 in the octet | Binary | Decimal | How you get it |
| --- | --- | --- | --- |
| 0 | `00000000` | 0 | — |
| 1 | `10000000` | 128 | 128 |
| 2 | `11000000` | 192 | 128 + 64 |
| 3 | `11100000` | 224 | 192 + 32 |
| 4 | `11110000` | 240 | 224 + 16 |
| 5 | `11111000` | 248 | 240 + 8 |
| 6 | `11111100` | 252 | 248 + 4 |
| 7 | `11111110` | 254 | 252 + 2 |
| 8 | `11111111` | 255 | 254 + 1 |

An octet in a mask can **only** be one of these nine numbers. If you see a mask such as 255.255.255.200, you know at once that it is wrong: 200 = `11001000` has 0s in between the 1s.

**From prefix to mask.** Example: `/26`. Fill the octets from the left, 8 bits at a time: 8 + 8 + 8 = 24, which leaves 2 for the fourth octet. Two bits set to 1 are worth 192. Mask: **255.255.255.192**.

**From mask to prefix.** Example: 255.255.240.0. Two octets of 255 make 16 bits; 240 is four bits set to 1 (you can read it in the table, or remember that 128 + 64 + 32 + 16 = 240); the last octet, 0, adds none. Prefix: 16 + 4 = **/20**.

<a id="q-l15-11"></a>
**Stop and try · Q-L15-11** · *single choice*

Which mask corresponds to `/27`?

- **A.** 255.255.255.27
- **B.** 255.255.255.192
- **C.** 255.255.255.224
- **D.** 255.255.255.240

<details>
<summary>Feedback</summary>

**Correct answer: C.** 27 − 24 = 3 bits set to 1 in the fourth octet: 128 + 64 + 32 = 224.

- **A.** The prefix counts the bits set to 1; it is not the value of an octet. And 27 is not even one of the nine possible values in the table.
- **B.** 192 is **two** bits set to 1: it is the mask of a `/26`.
- **C.** Correct.
- **D.** 240 is **four** bits set to 1: it is the mask of a `/28`.

</details>

Throughout this lesson, we will use:

- **p** for the prefix length (the number after the slash);
- **h** for the number of host bits, that is, the ones left over: **h = 32 − p**.

With `/26`, h = 32 − 26 = 6. With `/24`, h = 8. With `/30`, h = 2.

<a id="q-l15-01"></a>
**Stop and try · Q-L15-01** · *single choice*

An address has the prefix `/27`. How many host bits does it have?

- **A.** 27
- **B.** 8
- **C.** 3
- **D.** 5

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** 27 is the number of **network** bits, that is, the prefix itself. The host bits are the ones left over.
- **B.** 8 is the number of host bits in a `/24`. Here the boundary has moved three bits to the right, so there are three fewer host bits.
- **C.** 3 is how far the prefix goes past 24, that is, how many network bits have “moved into” the fourth octet. It is a useful number, but not the one the question asks for.
- **D.** Correct: 32 − 27 = 5.

</details>

<a id="q-l15-02"></a>
**Stop and try · Q-L15-02** · *single choice*

The network `192.168.10.0/24` contains the server `192.168.10.10` and the label printer `192.168.10.210`. Which part of their addresses **must** be the same?

- **A.** All four octets.
- **B.** The first three octets.
- **C.** Only the first octet.
- **D.** None: they only need to be connected to the same switch.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** If all four were the same, the two devices would have the same address: that would be a conflict.
- **B.** Correct: with `/24` the first 24 bits, that is, three octets, are the network portion and must match. The fourth octet is the host portion.
- **C.** The prefix is 24, not 8. Looking only at the first octet is a habit left over from the old address “classes”, a long-abandoned system that we discuss in [L14](L14_indirizzi_speciali.md): today only the prefix matters.
- **D.** The switch connects them physically, but two hosts consider themselves to be on the same IP network only if they have the same network portion. That is exactly the tablet's problem.

</details>

---

<a id="l15_3"></a>
## 15.3 How many addresses are in a block

If the host portion has h bits, how many different addresses can we form? Let's think one bit at a time.

- With **1** host bit we have two possibilities: 0 and 1.
- With **2** bits: 00, 01, 10, 11. That makes four.
- With **3** bits: eight possibilities. Each time we add a bit, the number of combinations **doubles**, because every previous combination can continue with a 0 or with a 1.

So a block with h host bits contains **2ʰ addresses** (2 to the power of h: the product of h factors of 2, for example 2⁶ = 2×2×2×2×2×2 = 64).

<a id="f-l15-03"></a>
**Figure 15.3**

![With one host bit there are 2 combinations, with two bits 4, with three bits 8: each extra bit doubles the number of addresses.](../figure/L15/F-L15-03.svg)

Each extra host bit doubles the number of addresses in the block.

Now the answer to **P-L15-02**. With mask 255.255.255.192, that is, `/26`, h = 6 and there are 2⁶ = **64** addresses. If you answered 192 or 26, you picked a number that appears in the mask or in the prefix: it is a very easy mistake to make, and we asked precisely so that you could discover it. The number in the mask does not tell you *how many* addresses there are: it tells you *where* the boundary is. And if you answered 256, you counted the addresses of a `/24`: that is the garage's whole network, not the one the tablet has built for itself.

<a id="l15_3_1"></a>
### 15.3.1 Two addresses you cannot give to anyone

In every ordinary block, two addresses have a special role and are not assigned to devices:

- the **network address**, with all host bits set to **0**. It is the “name” of the block: the one you write when you talk about the network as a whole, for example in the routing tables you will see in L34;
- the **broadcast address**, with all host bits set to **1**. It is the “everyone” address: a packet sent there is meant for all the hosts in the block. Remember the broadcast MAC `ff:ff:ff:ff:ff:ff` from L11? This is its equivalent at the IP layer.

The addresses you can assign to devices (also called **valid hosts** or **usable hosts**) are therefore:

**usable hosts = 2ʰ − 2**

The **first host** is the address right after the network address; the **last host** is the one right before the broadcast.

<a id="t-l15-01"></a>
*Table 15.2 · Prefixes from /24 to /30*

| Prefix | Mask | Host bits (h) | Addresses (2ʰ) | Usable hosts (2ʰ − 2) |
| --- | --- | --- | --- | --- |
| /24 | 255.255.255.0 | 8 | 256 | 254 |
| /25 | 255.255.255.128 | 7 | 128 | 126 |
| /26 | 255.255.255.192 | 6 | 64 | 62 |
| /27 | 255.255.255.224 | 5 | 32 | 30 |
| /28 | 255.255.255.240 | 4 | 16 | 14 |
| /29 | 255.255.255.248 | 3 | 8 | 6 |
| /30 | 255.255.255.252 | 2 | 4 | 2 |

You do not have to memorize it today. Instead, try to rebuild one row by yourself starting from h: if you can, you will only need the table to check your work.

> **Common mistake · Forgetting the “− 2” (or using it where it does not belong).**
> Two mirror-image mistakes. The first: saying that a `/27` has 32 hosts. It has 32 *addresses*, but two are reserved, so there are 30 hosts. The second: subtracting 2 when the question asks how many **addresses** the block contains. Before you answer, reread the question and ask yourself: *addresses* or *hosts*?

<a id="q-l15-03"></a>
**Stop and try · Q-L15-03** · *calculation*

A network has the prefix `/28`. How many addresses does it contain? How many usable hosts?

<details>
<summary>Feedback</summary>

**16 addresses, 14 usable hosts.** h = 32 − 28 = 4; 2⁴ = 16; 16 − 2 = 14.

If you answered 28 or 240, you used the prefix or the mask as if it were a count: go back to the beginning of section 15.3. If you answered 4, you calculated h but did not work out the power.

</details>

<a id="q-l15-04"></a>
**Stop and try · Q-L15-04** · *single choice*

A block has 3 host bits. How many devices can you assign addresses to?

- **A.** 6
- **B.** 8
- **C.** 3
- **D.** 5

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: 2³ − 2 = 6. It is a `/29`.
- **B.** 8 is the number of **addresses** (2³). Two are reserved: network and broadcast.
- **C.** 3 is the number of bits, not of combinations. With 3 bits you can form 2 × 2 × 2 = 8 combinations.
- **D.** You probably subtracted 3 from 8 (the bits instead of the 2 reserved addresses), or you did 2 + 3. You get the combinations by multiplying together as many 2s as there are bits (2 × 2 × 2 = 8), and then you subtract exactly 2 addresses.

</details>

<a id="q-l15-05"></a>
**Stop and try · Q-L15-05** · *true or false, with reasons*

“The address `192.168.10.192` with prefix `/26` is a good address to give to a printer.” True or false? Try to give a reason for your answer, even if you have not done the calculations yet: think about which host bits it has.

<details>
<summary>Feedback</summary>

**False.** 192 in binary is `11000000`. With `/26` the last 6 bits are the host portion, and here they are all 0: it is the **network address** of the block, which is not assigned to any device.

If you did not know where to start, don't worry: that is exactly what we are going to learn in the next section.

</details>

---

<a id="l15_4"></a>
## 15.4 The bit method: seeing the network with your own eyes

Now let's put everything together and solve the tablet case. The first method is slow but **never fails**, because it shows exactly what happens to the bits. The second, which we will see in 15.6, is much faster. Learn both: the first to understand, the second to work quickly. When you are in doubt, you will use the first to check the second.

<a id="es-l15-01"></a>
**Worked example · ES-L15-01** · 192.168.10.200/26

**Step 1. How many host bits?** h = 32 − 26 = 6. The boundary falls in the **fourth octet**, because 24 < 26 < 32. The first three octets (192.168.10) are entirely network portion and will stay the same. We can concentrate on the fourth, the one that contains the boundary: we will call it the **interesting octet**.

**Step 2. Write the interesting octet of the address and of the mask in binary.**

| | Decimal | Binary |
| --- | --- | --- |
| Address (4th octet) | 200 | `11 001000` |
| Mask (4th octet) | 192 | `11 000000` |

We have left a space between the first 2 bits and the other 6: on the left is the network portion (the two bits that, added to the 24 in the first octets, make 26), on the right are the 6 host bits.

**Step 3. Network address: all host bits set to 0.** This is the same result as the AND with the mask that you know from L13: where the mask has a 1 the bit stays, where it has a 0 it becomes 0.

`11 001000` AND `11 000000` = `11 000000` = **192**

Network address: **192.168.10.192**

**Step 4. Broadcast: all host bits set to 1.** Keep the network bits as they are and set the six host bits to 1.

`11 111111` = **255**

Broadcast: **192.168.10.255**

**Step 5. First and last host.** The first is right after the network address: **192.168.10.193**. The last is right before the broadcast: **192.168.10.254**.

**Step 6. Check.** From 192 to 255 inclusive there are 255 − 192 + 1 = 64 addresses: that matches 2⁶. The starting address, 200, is between 193 and 254. Everything adds up.

> **Why the “+ 1”?** If you count the addresses from 192 to 255 with just the subtraction, you get 63 and lose one: the first. It is like counting the days from the 1st to the 5th of the month: there are 5, not 4.

<a id="f-l15-04"></a>
**Figure 15.4**

![Binary calculation of the fourth octet of 192.168.10.200/26: network 192 and broadcast 255](../figure/L15/F-L15-04.svg)

From the address to the network and the broadcast. The network bits stay identical; only the 6 host bits change, all 0 for the network and all 1 for the broadcast.

You have just seen the whole method. Now it is your turn, but with training wheels: some steps are already done, and you complete the others. Try to fill in every blank before you go to the matching feedback.

<a id="cg-l15-01"></a>
**Guided case · CG-L15-01** · 192.168.10.77/27

1. h = 32 − 27 = **____**. The interesting octet is the **fourth**.
2. 77 in binary: `010 01101`. The `/27` mask in the fourth octet is 224: `111 00000`. (The space separates 3 network bits from 5 host bits.)
3. Network: set the host bits to 0 → `010 00000` = **____** → network address 192.168.10.____
4. Broadcast: set the host bits to 1 → `010 11111` = **____** → 192.168.10.____
5. First host: 192.168.10.____; last host: 192.168.10.____
6. Check: how many addresses are there from network to broadcast inclusive? Does it match 2ʰ?

<details>
<summary>Feedback</summary>

1. h = **5**.
2. (Already done: `010 01101` and `111 00000`.)
3. `01000000` = **64** → network **192.168.10.64**.
4. `01011111` = 64 + 31 = **95** → broadcast **192.168.10.95**.
5. First host **192.168.10.65**, last **192.168.10.94**.
6. 95 − 64 + 1 = 32 = 2⁵. ✔ And 77 is between 65 and 94. ✔

If you wrote 255 in step 4, you set **all** 8 bits of the octet to 1, including the 3 network bits. Remember: the network bits are never touched.

</details>

<a id="q-l15-06"></a>
**Stop and try · Q-L15-06** · *put in order*

Put the steps of the bit method in order.

- **A.** Set all the host bits to 1 to get the broadcast.
- **B.** Calculate h = 32 − p and identify the interesting octet.
- **C.** Check that the starting address falls inside the block you found.
- **D.** Write the interesting octet of the address and of the mask in binary.
- **E.** Set all the host bits to 0 to get the network address.

<details>
<summary>Feedback</summary>

**Correct order: B, D, E, A, C.**

Network and broadcast (E and A) can also be swapped: they are two independent operations on the same bits. The check (C) always goes last, because it verifies everything you did before. If you skip it, a conversion mistake goes unnoticed.

</details>

---

<a id="l15_5"></a>
## 15.5 Back to the tablet

Now you have everything you need to understand the garage's problem.

The tablet has `192.168.10.200` with mask 255.255.255.192, that is, `/26`. You have just calculated that, **from its point of view**, its network goes from **192.168.10.192** to **192.168.10.255**, and its “neighbors” are the hosts from .193 to .254.

So let's ask the question from L13 again for each destination: *is it in my network or not?*

| Destination | Address | Is it between .192 and .255? | What the tablet concludes |
| --- | --- | --- | --- |
| Label printer | 192.168.10.210 | Yes | It is local: I contact it directly. ✔ It works |
| Shop server | 192.168.10.10 | No | It is remote: I have to go through the gateway |
| Supplier's website | on the Internet | No | It is remote: I have to go through the gateway |
| Gateway (router) | 192.168.10.1 | **No** | My gateway is *outside* my network: I don't know how to reach it |

Here is the answer to **P-L15-01**: it is **D**. The gateway must be on the same network as the host, because the host reaches it directly, with no go-between. With the wrong mask, the tablet built itself a small network of 64 addresses, and the router was left outside. Faced with a configuration like this, operating systems react in different ways: some reject it, some show a warning, and some try to use that gateway anyway. Giorgio's tablet does not manage to reach it, so everything that is not a “neighbor” is unreachable. The rule to remember, on the exam too, does not change: a gateway outside the host's network is a configuration error.

If you chose **A** (“the first three octets match”), you applied the `/24` rule to a network that is not a `/24`. It is a very useful mistake to have made *now*, on paper, rather than in front of a customer. **B** describes how a correct configuration *should* be, but the tablet does not check good intentions: it applies the mask it has. **C** identifies the right block but puts the blame on the router: the router serves the whole garage, and it is the tablet that is misconfigured.

Now the symptom “it half works” makes sense. The label printer has an address that happens to fall inside the tablet's small block, so it works; everything else does not. And the label printer answers without any trouble, because it has the right mask (`/24`) and from *its* point of view the tablet is a neighbor. Remember this: each host decides for itself, with its own mask. When one part of the network works and another does not, **check the mask**: it is a mistake that is easy to make and hard to notice.

<a id="f-l15-05"></a>
**Figure 15.5**

![The 256 addresses from 192.168.10.0 to 192.168.10.255 divided into four blocks of 64; the tablet and the label printer fall in the last one, the router and the server in the first](../figure/L15/F-L15-05.svg)

With the `/26` mask the tablet “sees” only the last block of 64. The router and the server are in the first block: for the tablet, they are outside the network.

**The fix.** The problem is not the address, it is the mask. All you need to do is set **255.255.255.0** (`/24`) on the tablet, as on all the other devices. The tablet's network now runs from 192.168.10.0 to 192.168.10.255, the gateway is a “neighbor”, and everything works.

> **In the real world.** “Copying the settings from another customer” is an easy way to create faults like this one. That technician copied a mask that was right *for another network*. When you configure a device, **always** take the address, mask, and gateway from the addressing plan of the network you are installing it in. For the garage, you will write that plan together with Marta in lesson [L17](L17_subnetting_3.md).

---

<a id="l15_6"></a>
## 15.6 The block method: the shortcut

The bit method always works, but writing the numbers in binary every time is slow. Look at the results in Figure 15.5, though: with `/26` the blocks start at 0, 64, 128, 192. They are **multiples of 64**, that is, of the block size. This is no coincidence.

A block always starts where the host bits are all 0. In the interesting octet, this happens exactly at the multiples of the block size. That is where the shortcut comes from.

**Step 1. Find the interesting octet:** it is the one where the mask is neither 255 nor 0. If there isn't one, as with `/24` or `/16`, the boundary falls exactly between two octets: take the first octet where the mask is 0. There the block is 256 − 0 = 256, that is, the octet runs through its whole range, from 0 to 255.

**Step 2. Calculate the block size in that octet:**

**block size = 256 − value of the mask in the interesting octet**

With 192: 256 − 192 = **64**.

**Step 3. Find the right multiple.** List the multiples of the block size (0, 64, 128, 192…) and take **the largest one that does not exceed** the value of the address in the interesting octet. That is the interesting octet of the network address.

**Step 4. Find the broadcast:** it is the next multiple **minus 1**.

**Step 5. Complete the address.** The octets *before* the interesting one stay the same as in the starting address. Those *after* it are 0 in the network address and 255 in the broadcast.

> **Why 256 minus the mask?** In the interesting octet the mask has some 1s on the left and some 0s on the right. The 0s are the host bits of that octet. 192 = `11000000` has six 0s, and 2⁶ = 64. Doing 256 − 192 is just a quick way of counting: 256 is the total number of possible values of an octet, 192 is the sum of the place values of the network bits, and what is left is the block size. If in doubt, you can always count the 0s again.

<a id="es-l15-02"></a>
**Worked example · ES-L15-02** · 192.168.10.200/26 with the block method

1. Mask 255.255.255.**192**: the interesting octet is the fourth.
2. Block size: 256 − 192 = **64**.
3. Multiples of 64: 0, 64, 128, **192**, 256. The largest that does not exceed 200 is **192**. Network: **192.168.10.192**.
4. Next multiple: 256; minus 1 = **255**. Broadcast: **192.168.10.255**.
5. First host .193, last host .254.

It is the same result as the bit method, in a third of the time. When two different methods give the same result, you can trust it: this is a **cross-check**.

<a id="es-l15-03"></a>
**Worked example · ES-L15-03** · 10.0.0.150/28

1. `/28` → mask 255.255.255.**240**. Interesting octet: the fourth.
2. Block size: 256 − 240 = **16**.
3. The largest multiple of 16 that does not exceed 150. Instead of listing them all, divide: 150 ÷ 16 = 9 remainder 6. The multiple is 9 × 16 = **144**. Network: **10.0.0.144**.
4. Next multiple 160; minus 1 = **159**. Broadcast: **10.0.0.159**.
5. First host **10.0.0.145**, last **10.0.0.158**. There are 16 − 2 = 14 hosts.

> **Common mistake · Rounding up.** 150 ÷ 16 = 9.375. It is tempting to round up to 10 and write network = 160, but 160 is **larger** than 150: the address cannot be in a block that starts after it. Always round **down**: keep only the whole-number part of the division (9), then multiply it by the block size (9 × 16 = 144).

<a id="q-l15-07"></a>
**Stop and try · Q-L15-07** · *single choice*

The mask is 255.255.255.240. What is the block size?

- **A.** 240
- **B.** 16
- **C.** 15
- **D.** 4

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** 240 is the value of the mask, not the block size: subtract it from 256.
- **B.** Correct: 256 − 240 = 16.
- **C.** You did 255 − 240. An octet has 256 values in total (0 to 255 inclusive), not 255. It is the “+ 1” problem again.
- **D.** 4 is the number of host bits in the octet (240 = `11110000`). The block size is 2⁴ = 16.

</details>

<a id="q-l15-08"></a>
**Stop and try · Q-L15-08** · *single choice*

What is the network address of `192.168.1.100/27`?

- **A.** 192.168.1.96
- **B.** 192.168.1.64
- **C.** 192.168.1.100
- **D.** 192.168.1.128

<details>
<summary>Feedback</summary>

**Correct answer: A.**

`/27` → mask 224 → block 256 − 224 = 32. Multiples of 32: 0, 32, 64, **96**, 128. The largest that does not exceed 100 is 96.

- **A.** Correct.
- **B.** 64 is a multiple of 32, but not the largest one below 100: the block that starts at 64 ends at 95, and 100 is outside it.
- **C.** An address is a network address only if its host bits are all 0. 100 = `01100100` has some host bits set to 1.
- **D.** 128 is larger than 100: this is the rounding-up mistake.

</details>

<a id="ct-l15-01"></a>
**Your turn · CT-L15-01** · 192.168.50.130/25

No help this time: find the network, broadcast, first and last host, and number of usable hosts. Use the block method, then check with the bit method.

<details>
<summary>Solution</summary>

`/25` → mask 255.255.255.128 → block 256 − 128 = 128. Multiples: 0, **128**. 130 is in the block that starts at 128.

| Network | Broadcast | First host | Last host | Hosts |
| --- | --- | --- | --- | --- |
| 192.168.50.128 | 192.168.50.255 | 192.168.50.129 | 192.168.50.254 | 126 |

Check with bits: 130 = `1 0000010`. With the 7 host bits set to 0 you get `1 0000000` = 128; with the host bits set to 1, `1 1111111` = 255. ✔

</details>

> **Suggested break.** If you are doing the lesson in two sessions, stop here. Before you start again, try to redo from memory, on paper, example ES-L15-01 with the bit method and ES-L15-03 with the block method: it is the best review you can do.

---

<a id="l15_7"></a>
## 15.7 When the boundary falls in another octet

So far the interesting octet has always been the fourth. Large networks, however, have prefixes shorter than /24, and then the boundary falls in the **third** octet (or even in the second). The good news is that the method does not change: the only thing that changes is **where** you look.

Let's take a company network larger than the garage's: a spare-parts supplier uses the address `172.16.45.10/20`.

<a id="es-l15-04"></a>
**Worked example · ES-L15-04** · 172.16.45.10/20

1. `/20`: 20 network bits. The first two octets hold 16 of them; the other 4 are in the **third** octet: `11110000` = 128 + 64 + 32 + 16 = 240. The mask is **255.255.240.0** and the interesting octet is the **third**.

   Before we use the shortcut, let's look at the bits, as in ES-L15-01. The host bits are h = 32 − 20 = **12**: 4 in the third octet and all 8 of the fourth.

   | | 3rd octet | 4th octet |
   | --- | --- | --- |
   | Address (45 . 10) | `0010 1101` | `00001010` |
   | Network: host bits all 0 | `0010 0000` = 32 | `00000000` = 0 |
   | Broadcast: host bits all 1 | `0010 1111` = 47 | `11111111` = 255 |

   This is why, in the shortcut, the octets *after* the interesting one are 0 in the network and 255 in the broadcast: they are made **only** of host bits, so they become all 0s or all 1s.
2. Block size in the third octet: 256 − 240 = **16**.
3. Value of the address in the third octet: 45. The largest multiple of 16 that does not exceed 45 is **32** (45 ÷ 16 = 2 remainder 13; 2 × 16 = 32).
4. Next multiple 48; minus 1 = **47**.
5. Now complete the address. The octets **before** the third (172.16) stay the same. The octet **after** it (the fourth) is **0** in the network and **255** in the broadcast.

| | Address |
| --- | --- |
| Network | **172.16.32.0** |
| Broadcast | **172.16.47.255** |
| First host | **172.16.32.1** |
| Last host | **172.16.47.254** |

The block has 2¹² = **4096** addresses. You can also get there this way: the third octet takes 16 values (from 32 to 47), and for each of them the fourth takes 256; 16 × 256 = 4096. There are 4096 − 2 = **4094** hosts.

Pause for a moment on this result, because it holds a surprise. The first host is `172.16.32.1` and the last is `172.16.47.254`: **the third octet changes too** from one host to another. In this network `172.16.33.0`, which at first glance looks like “a network address” because it ends in .0, is a perfectly valid host address. The same goes for `172.16.40.255`, even though it ends in .255. It is not the final number that tells you whether an address is a network or a broadcast address: it is the **host bits**, all of them.

<a id="f-l15-06"></a>
**Figure 15.6**

![The third octet from 0 to 255 divided into blocks of 16. The address 172.16.45.10 falls in the block from 32 to 47, so the network is 172.16.32.0 and the broadcast 172.16.47.255. Each value of the third octet contains all 256 values of the fourth.](../figure/L15/F-L15-06.svg)

With `/20` the block is measured in the third octet: each “step” of 16 in the third octet contains 16 × 256 = 4096 addresses.

<a id="q-l15-09"></a>
**Stop and try · Q-L15-09** · *single choice*

In an address with the prefix `/20`, which is the interesting octet?

- **A.** The second
- **B.** The third
- **C.** The fourth
- **D.** It depends on the class of the address

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The second octet ends at bit 16. With 20 network bits, the second octet is already all network (255).
- **B.** Correct: bits 17 to 24 form the third octet, and the boundary falls at bit 20, right in the middle.
- **C.** The fourth octet, with `/20`, is entirely host (mask 0).
- **D.** Classes are an abandoned system (L14). Only the prefix sets the boundary: /20 puts it after the 20th bit, whatever the address.

</details>

<a id="cg-l15-02"></a>
**Guided case · CG-L15-02** · 10.20.130.5/18

1. `/18` → 16 bits in the first two octets + **____** bits in the third. Mask: 255.255.**____**.0
2. Block size in the third octet: 256 − ____ = **____**
3. The largest multiple that does not exceed 130: **____**
4. Network: 10.20.____.____ · Broadcast: 10.20.____.____
5. First host: ____ · Last host: ____

<details>
<summary>Feedback</summary>

1. 2 bits in the third octet → `11000000` = 192. Mask **255.255.192.0**.
2. 256 − 192 = **64**.
3. Multiples: 0, 64, **128**, 192. The largest that does not exceed 130 is **128**.
4. Network **10.20.128.0** · Broadcast **10.20.191.255** (next multiple 192, minus 1 = 191; the fourth octet goes to 255).
5. First host **10.20.128.1** · Last host **10.20.191.254**. There are 2¹⁴ − 2 = 16,382 hosts.

If you wrote 10.20.191.0 or 10.20.128.255 as the broadcast, you got only one of the two octets right. In the broadcast **all** the host bits are 1: those in the third octet *and* all of those in the fourth.

</details>

<a id="q-l15-10"></a>
**Stop and try · Q-L15-10** · *multiple choice (more than one correct answer)*

The network is `172.16.32.0/20`. Which of these addresses can you assign to a device in **that** network? Select all the correct answers.

- **A.** 172.16.40.1
- **B.** 172.16.33.0
- **C.** 172.16.47.255
- **D.** 172.16.48.1
- **E.** 172.16.31.254

<details>
<summary>Feedback</summary>

**Correct answers: A and B.** The network goes from 172.16.32.0 (network) to 172.16.47.255 (broadcast).

- **A.** Correct: 40 is between 32 and 47, and the address is neither network nor broadcast.
- **B.** Correct, even though it ends in .0: the network address is only 172.16.**32**.0. Here the third octet is 33, so not all the host bits are 0.
- **C.** It is the **broadcast** of the block: all host bits set to 1. It belongs to the block but is not assigned.
- **D.** 48 is the start of the **next** block (48–63).
- **E.** 31 belongs to the **previous** block (16–31).

</details>

<a id="ct-l15-02"></a>
**Your turn · CT-L15-02** · 172.30.77.200/21

No help this time: mask, network, broadcast, first and last host, number of hosts.

<details>
<summary>Solution</summary>

`/21` → 5 bits in the third octet → `11111000` = 248. Mask **255.255.248.0**. Block 256 − 248 = **8**. The largest multiple of 8 that does not exceed 77 is 72 (77 ÷ 8 = 9 remainder 5; 9 × 8 = 72).

| Network | Broadcast | First host | Last host | Hosts |
| --- | --- | --- | --- | --- |
| 172.30.72.0 | 172.30.79.255 | 172.30.72.1 | 172.30.79.254 | 2046 |

The .200 in the fourth octet does not matter: with `/21` the fourth octet is entirely host and varies freely from 0 to 255.

</details>

> **On the exam.** Subnetting questions have to be solved quickly, without a calculator. Practice the block method until you can do it in under a minute. If you are not sure about an answer, check it with bits on the interesting octet only: that is 8 bits, not 32. And watch out for answer choices that end in .0 or .255: they are not necessarily network or broadcast addresses, as you saw in Q-L15-10.

> **Under the hood · The /31 and /32 exceptions.** The “2ʰ − 2” rule applies to ordinary networks, the ones where you connect several devices. Two cases do not follow it.
> - A **/31** has only two addresses. On a point-to-point link between two routers (RFC 3021) **both** are used, with no network or broadcast address: otherwise there would be no addresses left for the routers.
> - A **/32** indicates **a single address**. It is not a LAN: it is used to point to one specific host, for example a route to a single address (L37) or, very often, a router's loopback interface.
>
> For now, just remember that they exist and that they are special cases. You will meet them again at the right time.

---

<a id="l15_8"></a>
## 15.8 Try it on your computer

One last step: let's apply what you have learned to a real network, the one in your home.

<a id="a-l15-01"></a>
**Activity · A-L15-01** · your network

1. Open a terminal. On Windows: `ipconfig`. On macOS: `ipconfig getifaddr en0` for the address and `ipconfig getoption en0 subnet_mask` for the mask (if neither returns anything, try `en1` instead of `en0`; if only the mask is missing, the address may have been set manually: use `ifconfig en0`, which writes it in hexadecimal after `netmask`, and `0xffffff00` is 255.255.255.0). On Linux: `ip -4 addr` (here the mask already appears as a prefix, for example `/24`, and after `brd` you will usually find the broadcast: an excellent check on your calculation).
2. Write down your IPv4 address and the mask (or the prefix).
3. Calculate the network address, broadcast, first and last host, and number of hosts.
4. Compare: is your gateway (Windows: “Default Gateway”; macOS: `netstat -rn`; Linux: `ip route`, on the *default* line) inside the host range? It must be.

<details>
<summary>What to expect</summary>

In most homes you will find a mask of 255.255.255.0 (`/24`) and an address that starts with 192.168 or 10. In that case the calculation is simple: network “x.x.x.0”, broadcast “x.x.x.255”. If you find a different mask, for example 255.255.254.0 or 255.255.255.128, even better: you have a real exercise. If your address starts with 169.254, the PC has not received a configuration: we talk about this in [L14](L14_indirizzi_speciali.md) and in [L43](L43_dhcpv4.md).

</details>

---

<a id="l15_9"></a>
## 15.9 Explain it in your own words

<a id="e-l15-01"></a>
**Explain it in your own words · E-L15-01** · *open answer*

Marta asks you: “But if the address was right, why did changing just that strange number fix everything?” Write a 4–6 line answer that Marta, who knows nothing about networks, can understand.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that the mask sets the **size** of the network that the device considers “its own”;
- explains that with the wrong mask the tablet's network was too **small**, and the router was left outside it;
- connects the symptom to the cause: the label printer was “inside”; the server and the Internet were “outside”, and for the tablet the router needed to reach them was “outside” too;
- does not use technical terms without explaining them.

**Example:** “The mask tells the tablet which addresses are its next-door neighbors. The seller's technician had put in one that made the neighborhood tiny: just 64 addresses, from .192 to .255. The label printer, which is at .210, happened to fall inside, so it worked. The shop software, at .10, and the Internet were left outside. To leave the neighborhood you go through the router, but the router, at .1, had been left outside too, and the tablet did not know how to reach it. With the right mask, the neighborhood now includes the whole garage: the shop software is a neighbor too, and the router opens the way to the Internet.”

</details>

---

<a id="l15_10"></a>
## 15.10 Summary

- An IPv4 address has 32 bits. The **prefix** `/p` separates the first **p network bits** from the last **h = 32 − p host bits**. The boundary can fall inside any octet.
- The addresses of a network form a **block** of **2ʰ** consecutive addresses. The ones you can assign are **2ʰ − 2**: you take away the **network** (host bits all 0) and the **broadcast** (host bits all 1).
- **Bit method:** write the interesting octet in binary, set the host bits to 0 for the network and to 1 for the broadcast. It is slow but safe.
- **Block method:** block size = 256 − mask in the interesting octet. In that octet, the network address has the largest multiple of the block size that does not exceed the address's value; the broadcast address has the next multiple minus 1. The octets before stay the same; those after are 0 in the network and 255 in the broadcast.
- Use one method to **check** the other. Always check that the starting address falls inside the block, from the network address to the broadcast address. If it is exactly one of those two, it is not a usable host address.
- An address that ends in .0 or .255 is **not** necessarily a network or broadcast address: it depends on all the host bits.
- The **gateway** must be on the same network as the host. A wrong mask can leave it outside: the typical symptom is that “it half works”.

<a id="f-l15-07"></a>
**Figure 15.7**

![Diagram of the five-step procedure with a worked example beside it and a final check box.](../figure/L15/F-L15-07.svg)

The complete procedure on one page, to keep nearby while you practice.

---

<a id="l15_v"></a>
## 15.11 Lesson quiz

Fourteen questions. Some go back to earlier lessons, because returning to what you studied days ago is the most effective way to make it stick. Answer them all on paper **before** you look at the solutions, which are in section 15.12. For each answer, also note how sure you are: *sure*, *unsure*, *guessing*. Correct answers you got by “guessing” need reviewing just like the wrong ones.

<a id="v-l15-01"></a>
### V-L15-01 · calculation

You already found the results for `192.168.50.130/25` in case CT-L15-01. Now do the same, without looking, for **192.168.50.60/26**: network, broadcast, first and last host.

<a id="v-l15-02"></a>
### V-L15-02 · calculation

For **10.1.1.45/29**: network, broadcast, first and last host, number of usable hosts.

<a id="v-l15-03"></a>
### V-L15-03 · single choice

What is the broadcast address of the network that `192.168.7.66/28` belongs to?

- **A.** 192.168.7.80
- **B.** 192.168.7.255
- **C.** 192.168.7.78
- **D.** 192.168.7.79

<a id="v-l15-04"></a>
### V-L15-04 · multiple choice (more than one correct answer)

Which addresses are usable hosts in the network `192.168.20.64/26`?

- **A.** 192.168.20.64
- **B.** 192.168.20.65
- **C.** 192.168.20.100
- **D.** 192.168.20.127
- **E.** 192.168.20.128
- **F.** 192.168.20.126

<a id="v-l15-05"></a>
### V-L15-05 · true or false, with reasons

“The PCs `192.168.5.20/28` and `192.168.5.40/28` are on the same network and can communicate without going through the gateway.”

<a id="v-l15-06"></a>
### V-L15-06 · find the mistake

A colleague did this calculation. Find the mistake and correct the result.

> “10.0.0.150/28. Block: 256 − 240 = 16. 150 ÷ 16 = 9.375, I round up to 10. 10 × 16 = 160. Network 10.0.0.160, broadcast 10.0.0.175.”

<a id="v-l15-07"></a>
### V-L15-07 · calculation

For **172.20.100.9/22**: mask in decimal, network, broadcast, first and last host, number of hosts.

<a id="v-l15-08"></a>
### V-L15-08 · scenario

A PC in another office (not the garage) is configured like this: address `192.168.30.70`, mask `255.255.255.224`, gateway `192.168.30.95`. The PC can reach the nearby printers but not the Internet. What is the mistake, and how would you correct it? (Assume that the router has a valid address in the PC's network.)

<a id="v-l15-09"></a>
### V-L15-09 · review L04 · calculation

Write 248 in 8-bit binary. How many bits set to 1 does it contain?

<a id="v-l15-10"></a>
### V-L15-10 · review L13 · single choice

The host `192.168.10.200` has to send a packet to `192.168.10.5`. With mask 255.255.255.0 and with mask 255.255.255.192, is the destination local or remote?

- **A.** Local in both cases
- **B.** Remote with /24, local with /26
- **C.** Local with /24, remote with /26
- **D.** Remote in both cases

<a id="v-l15-11"></a>
### V-L15-11 · review L11 · single choice

A host sends a packet to the broadcast address of its network, `192.168.10.255`. Which destination MAC address will the Ethernet frame use?

- **A.** ff:ff:ff:ff:ff:ff
- **B.** The router's MAC
- **C.** 00:00:00:00:00:00
- **D.** The switch's MAC

<a id="v-l15-12"></a>
### V-L15-12 · put in order

Put the steps of the block method in order.

- **A.** Take the largest multiple that does not exceed the value of the address in that octet.
- **B.** Identify the interesting octet.
- **C.** Complete the address: earlier octets the same, later ones 0 (network) or 255 (broadcast).
- **D.** Calculate 256 − mask in the interesting octet.
- **E.** Broadcast = next multiple − 1.

<a id="v-l15-13"></a>
### V-L15-13 · matching

Match each prefix with its number of usable hosts.

| Prefix | | Hosts |
| --- | --- | --- |
| 1. /25 | | a. 2 |
| 2. /27 | | b. 126 |
| 3. /29 | | c. 30 |
| 4. /30 | | d. 6 |

<a id="v-l15-14"></a>
### V-L15-14 · open answer

Explain why `172.16.33.0` can be a valid host address. Give one prefix that makes it a valid host address and one that does not.

---

<a id="l15_s"></a>
## 15.12 Explained solutions

<a id="s-v-l15-01"></a>
### Solution V-L15-01

`/26` → block 64. Multiples: 0, **64**… The largest that does not exceed 60 is **0**.
Network **192.168.50.0** · broadcast **192.168.50.63** · first host **.1** · last host **.62**.
If you wrote network .64, you took the *next* multiple: 64 is larger than 60. Zero is a valid multiple, and it is the starting point of the first block. Reread [15.6](#l15_6).

<a id="s-v-l15-02"></a>
### Solution V-L15-02

`/29` → mask 248 → block 8. 45 ÷ 8 = 5 remainder 5; 5 × 8 = **40**.
Network **10.1.1.40** · broadcast **10.1.1.47** · first **10.1.1.41** · last **10.1.1.46** · **6** hosts (2³ − 2).

<a id="s-v-l15-03"></a>
### Solution V-L15-03

**Correct answer: D.** `/28` → block 16; 66 is in the block 64–79.

- **A.** 80 is the start of the **next** block, that is, a network address. You forgot the “− 1”.
- **B.** .255 would be the broadcast of a `/24`. With `/28` the broadcast falls at the end of the block of 16.
- **C.** .78 is the **last host**, not the broadcast.
- **D.** Correct: next multiple 80, minus 1 = 79.

<a id="s-v-l15-04"></a>
### Solution V-L15-04

**Correct answers: B, C, F.** The network goes from .64 (network) to .127 (broadcast); the hosts go from .65 to .126.

- **A.** .64 is the **network** address.
- **B.** Correct: it is the first host.
- **C.** Correct: 100 is between 65 and 126.
- **D.** .127 is the **broadcast**.
- **E.** .128 belongs to the **next** block.
- **F.** Correct: it is the last host.

<a id="s-v-l15-05"></a>
### Solution V-L15-05

**False.** With `/28` each block has 16 addresses: .20 is in the block 16–31, .40 in the block 32–47. They are in two different networks: to talk to each other they need a router. The fact that the first three octets are the same is not enough (it is the mistake behind answer A in P-L15-01).

<a id="s-v-l15-06"></a>
### Solution V-L15-06

The mistake is **rounding up**. The block that starts at 160 cannot contain 150, which is smaller. Take the whole-number part: 9 × 16 = **144**.
Correct result: network **10.0.0.144**, broadcast **10.0.0.159**. It is example ES-L15-03: if you missed it, reread the “Common mistake” box in section [15.6](#l15_6).

<a id="s-v-l15-07"></a>
### Solution V-L15-07

`/22` → 6 bits in the third octet → `11111100` = 252. Mask **255.255.252.0**. Block 256 − 252 = **4**. Multiple of 4 that does not exceed 100: **100** itself (100 ÷ 4 = 25 exactly).
Network **172.20.100.0** · broadcast **172.20.103.255** · first **172.20.100.1** · last **172.20.103.254** · hosts 2¹⁰ − 2 = **1022**.
Note: when the value is already a multiple, the block starts right there. “Does not exceed” includes being equal.

<a id="s-v-l15-08"></a>
### Solution V-L15-08

255.255.255.224 = `/27` → block 32. 70 is in the block 64–95: network .64, broadcast **.95**, hosts from .65 to .94.
The configured gateway, **.95**, is the **broadcast** address of the PC's network: it cannot be a router's address. The “nearby” printers, that is, the ones in the same block, can be reached directly, so they work. Everything that goes through the gateway does not.
**Fix:** set the gateway to the router's real address in that network, one between .65 and .94, but not .70, which the PC is using (by convention often the first, .65). It has to be read from the addressing plan, not made up.

<a id="s-v-l15-09"></a>
### Solution V-L15-09

**11111000**: 128 + 64 + 32 + 16 + 8 = 248. It contains **5** bits set to 1. That is why 248, in the interesting octet, means 5 network bits in that octet: it is the mask of a `/29` (in the fourth octet) or of a `/21` (in the third).

<a id="s-v-l15-10"></a>
### Solution V-L15-10

**Correct answer: C.**

- **A.** With `/26` the host's network is .192–.255, and .5 is outside it.
- **B.** It is the other way around: a longer mask makes the network **smaller**, not larger.
- **C.** Correct: with `/24` everything in 192.168.10.x is local; with `/26`, .5 is in the block 0–63, which is not the host's block.
- **D.** With `/24` the first three octets match, so the destination is local.

If you got stuck, reread the [local/remote decision in L13](L13_ipv4.md#l13_5).

<a id="s-v-l15-11"></a>
### Solution V-L15-11

**Correct answer: A.**

- **A.** Correct: a packet meant for all the hosts in the network travels in a frame meant for every network interface card (NIC) on the local network, that is, to the Ethernet broadcast address.
- **B.** The router's MAC is used for remote destinations. The broadcast of your own network is local by definition.
- **C.** 00:00:00:00:00:00 is not the broadcast. It is not used as the destination of an ordinary frame.
- **D.** A switch is not the recipient of the frames it forwards: it just sends them out the right ports. Reread [L12](L12_switch.md).

<a id="s-v-l15-12"></a>
### Solution V-L15-12

**Correct order: B, D, A, E, C.** First you find *where* to look (B), then *how large* the block is (D), then *where* it starts (A) and *where* it ends (E); finally you put the whole address back together (C).

<a id="s-v-l15-13"></a>
### Solution V-L15-13

**1-b, 2-c, 3-d, 4-a.** /25: 2⁷ − 2 = 126; /27: 2⁵ − 2 = 30; /29: 2³ − 2 = 6; /30: 2² − 2 = 2.

<a id="s-v-l15-14"></a>
### Solution V-L15-14

An address is a network address only if **all** its host bits are 0, and which bits are host bits depends on the prefix.

- **It is a valid host** with `/20` (network 172.16.32.0, hosts from 172.16.32.1 to 172.16.47.254): the third octet, 33, contains host bits set to 1. It also works with `/22` (network 172.16.32.0, broadcast 172.16.35.255) or with `/23` (network 172.16.32.0, broadcast 172.16.33.255).
- **It is not a host** with `/24`: there it is the network address of 172.16.33.0/24.

A good answer names the prefix and shows at least one check with blocks or with bits.

---

<a id="l15_k"></a>
## 15.13 Review cards

Review these cards tomorrow, in three days, and in a week. Cover the right-hand column and try to answer.

| ID | Question | Answer |
| --- | --- | --- |
| K-L15-01 | With prefix /p, how many host bits are there? | h = 32 − p |
| K-L15-02 | How many addresses does a block with h host bits have? And how many hosts? | 2ʰ addresses, 2ʰ − 2 hosts |
| K-L15-03 | How do you recognize the network address? | All host bits are 0 |
| K-L15-04 | How do you recognize the broadcast? | All host bits are 1 |
| K-L15-05 | Block size in the interesting octet? | 256 − value of the mask in that octet |
| K-L15-06 | In the block method, how do you find the network? | The largest multiple of the block size that does not exceed the value of the address in the interesting octet |
| K-L15-07 | Is an address that ends in .0 always a network address? | No: it depends on all the host bits. With /20, 172.16.33.0 is a host |
| K-L15-08 | Typical symptom of a wrong mask? | “It half works”: you can reach some neighbors, but not the gateway or anything beyond it |
| K-L15-09 | Usable hosts in /26, /27, /28? | 62, 30, 14 |

---

<a id="l15_f"></a>
## Lesson sources

- J. Mogul, J. Postel, *Internet Standard Subnetting Procedure*, RFC 950, 1985: dividing networks into subnets, and the reserved network and broadcast addresses.
- V. Fuller, T. Li, *Classless Inter-domain Routing (CIDR)*, RFC 4632, 2006: prefix notation, moving beyond classes.
- A. Retana et al., *Using 31-Bit Prefixes on IPv4 Point-to-Point Links*, RFC 3021, 2000: the /31 case.
- Cisco, *200-301 CCNA v2.0 Exam Topics*, objective 1.3.

The addresses in the examples are private (RFC 1918) or chosen for the exercise. Rossi's Garage and its configurations are fictional.

---

[← Lesson 14 · Public, private, and special addresses](L14_indirizzi_speciali.md) · [Contents](../README.md#contents) · [Lesson 16 · Subnetting 2: dividing a network →](L16_subnetting_2.md)
