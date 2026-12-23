<a id="l05"></a>
# Lesson 5 · Hexadecimal

*Part I · The language of machines*

| | |
| --- | --- |
| **Time** | About an hour and a half, including the calculations. The best place for a break is after section 5.5. |
| **You need** | A notebook and a pencil; the table of place values from L04 (128 … 1). For the activity in 5.7, the terminal. |
| **Before this lesson** | [L04 Bits, bytes, and binary numbers](L04_bit_byte_binario.md): converting between decimal and 8-bit binary. |
| **CCNA v2.0 exam** | Groundwork for objective 1.4 (IPv6 addresses), because those addresses are written in hexadecimal; and for reading MAC addresses, which you will see in the objectives of domains 1 and 2. |

**By the end of this lesson, you will be able to:**

1. explain why networking uses a third way of writing numbers, **hexadecimal**;
2. recognize the sixteen hexadecimal digits, from 0 to F, and their values;
3. convert between binary and hexadecimal, in groups of 4 bits;
4. convert between two-digit hexadecimal and decimal;
5. read a **MAC address** and one group of an **IPv6** address.

---

<a id="l05_1"></a>
## 5.1 Today's problem: the label under the printer

The garage's printer has stopped working over Wi-Fi again, and the supplier's technician asks Marta on the phone: “Can you read me the MAC address? It's on the label under the printer.”

Marta turns the printer over and, among barcodes and serial numbers, finds this line:

`MAC: A4:5E:60:0B:3C:9F`

> “It's a mix of numbers and letters. Is A4 the paper size? And why these letters, and never a G or a Z?”

An excellent question. Those letters are **digits**: they belong to a third way of writing numbers, after decimal and binary. In networking you will see it everywhere.

*(The address on the label is an example: real ones have the same form. Its first half might match that of a real manufacturer, but here it does not refer to anyone.)*

<a id="l05_p"></a>
### Take a guess

<a id="p-l05-01"></a>
**Take a guess · P-L05-01** · *prediction*

The label contains `A4`. What does it represent?

- **A.** The code for a model or a size, like A4 paper.
- **B.** A number, written with digits that include some letters.
- **C.** A secret code that only the manufacturer can decipher.
- **D.** Two separate pieces of information: the letter indicates the network, the number the device.

<a id="p-l05-02"></a>
**Take a guess · P-L05-02** · *prediction*

In the system you will use today, a single digit represents a certain number of bits. How many?

- **A.** 1
- **B.** 2
- **C.** 4
- **D.** 8

You will find the answers in sections 5.2 and 5.3.

<a id="l05_r"></a>
### What you need to know already

<a id="r-l05-01"></a>
**Quick check · R-L05-01**

Convert `00001111` to decimal.

<details>
<summary>Feedback</summary>

**15** = 8 + 4 + 2 + 1. Keep it in mind: it is the largest number you can write with **4 bits**, and today you will see it again in the form of a letter. If you got stuck, reread [4.3 in L04](L04_bit_byte_binario.md#l04_3).

</details>

<a id="r-l05-02"></a>
**Quick check · R-L05-02**

How many different combinations can you make with 4 bits?

<details>
<summary>Feedback</summary>

**16**, from 0 to 15: 2 × 2 × 2 × 2. If you answered 8 or 15, reread [4.5 in L04](L04_bit_byte_binario.md#l04_5): the number of combinations doubles with every bit, and the largest value is the number of combinations minus one.

</details>

<a id="r-l05-03"></a>
**Quick check · R-L05-03**

Convert to 8-bit binary: **200**.

<details>
<summary>Feedback</summary>

**`11001000`** = 128 + 64 + 8. If you got stuck, reread the [subtraction method in L04](L04_bit_byte_binario.md#l04_4).

</details>

---

<a id="l05_2"></a>
## 5.2 Why another way of writing numbers

Computers work in binary, and binary helps us understand how they reason. But it is **very long**. The MAC address on the printer's label is 48 bits long: in binary it would be a row of 48 zeros and ones, impossible to read out over the phone without a mistake.

Decimal is shorter, but it has a flaw: its digits do not line up with the bits. To find out which bits are inside 168, you have to do a calculation, as you did in L04.

We need a notation that is **as short as decimal** and **as transparent as binary**. That notation is **hexadecimal** (from the Greek *hex*, six, and the Latin *decem*, ten), often shortened to “hex”: a system with **sixteen** digits. So here is the answer to **P-L05-01**: it is **B**. `A4` is a number, written with hexadecimal digits. It is not a paper size (**A**) or a secret code (**C**): the rule is public, and you are learning it today. Nor is it two separate pieces of information (**D**): `A` and `4` are two digits of the same number, like the 4 and the 5 in 45.

---

<a id="l05_3"></a>
## 5.3 Sixteen digits

We already have the digits from 0 to 9. We need six more, for the values from 10 to 15, so we use the first six letters of the alphabet.

| Hexadecimal digit | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- |
| **Value** | 10 | 11 | 12 | 13 | 14 | 15 |

And here is the key point. With 4 bits there are exactly 16 combinations (R-L05-02). So **each hexadecimal digit corresponds to a group of 4 bits**, no more and no fewer. That is the answer to **P-L05-02**: **C**. If you answered **D**, you were thinking of the byte: a byte, 8 bits, is written with **two** hexadecimal digits.

A group of 4 bits also has a fun name: **nibble**. It is a pun: *byte* sounds like *bite*, and a nibble is a small bite. Here it is half a byte.

<a id="t-l05-01"></a>
**Table 5.1 · T-L05-01** · the sixteen digits

| Decimal | Binary (4 bits) | Hexadecimal | | Decimal | Binary (4 bits) | Hexadecimal |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | `0000` | 0 | | 8 | `1000` | 8 |
| 1 | `0001` | 1 | | 9 | `1001` | 9 |
| 2 | `0010` | 2 | | 10 | `1010` | A |
| 3 | `0011` | 3 | | 11 | `1011` | B |
| 4 | `0100` | 4 | | 12 | `1100` | C |
| 5 | `0101` | 5 | | 13 | `1101` | D |
| 6 | `0110` | 6 | | 14 | `1110` | E |
| 7 | `0111` | 7 | | 15 | `1111` | F |

You do not need to memorize it: you can rebuild it from the place values of a nibble, **8 4 2 1**, the last four in the row from L04. For example, C = 12 = 8 + 4 → `1100`.

<a id="f-l05-01"></a>
**Figure 5.1**

![Four switches with place values 8, 4, 2, and 1 produce one hexadecimal digit from 0 to F. A byte divided into two nibbles, 1010 and 0100, is written A4.](../figure/L05/F-L05-01.svg)

Four switches with the place values 8, 4, 2, 1 are enough for one hexadecimal digit: each combination, from 0000 to 1111, has its own digit, from 0 to F.

<a id="q-l05-01"></a>
**Stop and try · Q-L05-01** · *single choice*

What is the decimal value of the hexadecimal digit **D**?

- **A.** 4
- **B.** 12
- **C.** 13
- **D.** 14

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** D is the fourth **letter**, but the letters start from the value 10, not from 1.
- **B.** 12 is C.
- **C.** Correct: A = 10, B = 11, C = 12, **D = 13**.
- **D.** 14 is E.

One way to remember them: “A is 10”, then count up.

</details>

---

<a id="l05_4"></a>
## 5.4 From binary to hexadecimal: in groups of four

Now for the easiest conversion in the whole lesson. To convert a binary number to hexadecimal:

1. divide the bits into groups of **four**, starting from the **right**;
2. convert each group to its digit (8 4 2 1, or Table 5.1);
3. write the digits side by side, in the same order.

<a id="es-l05-01"></a>
**Worked example · ES-L05-01** · two octets from L04

In L04 you wrote 192 as `11000000` and 168 as `10101000`. Let's convert them to hexadecimal.

| Octet | Groups of 4 | Each group | Hexadecimal |
| --- | --- | --- | --- |
| `11000000` | `1100` `0000` | 8 + 4 = 12 → C; 0 → 0 | **C0** |
| `10101000` | `1010` `1000` | 8 + 2 = 10 → A; 8 → 8 | **A8** |

Notice that **there is no calculation on the whole number**: each group is converted on its own. That is why people who work with bits like hexadecimal so much.

**The reasoning in brief:** cut into fours from the right, convert each piece with 8 4 2 1, write the digits side by side.

<a id="f-l05-02"></a>
**Figure 5.2**

![The octet 10101000 is divided into 1010 and 1000. With the place values 8, 4, 2, 1, the first is worth 10, that is, A, and the second 8. The result is A8.](../figure/L05/F-L05-02.svg)

An octet is cut into two nibbles, and each nibble becomes one digit. From `10101000` to `A8`.

<a id="q-l05-02"></a>
**Stop and try · Q-L05-02** · *calculation*

Convert these two octets to hexadecimal: `11010110` and `00111111`.

<details>
<summary>Feedback</summary>

- `1101` `0110` → D 6 → **D6** (8 + 4 + 1 = 13 = D; 4 + 2 = 6).
- `0011` `1111` → 3 F → **3F**.

If you wrote only “F” for the second one, you skipped the group `0011`, which is worth 2 + 1 = 3: groups that start with zeros become a digit too.

</details>

> **Common mistake · Grouping from the left when the number of bits is not a multiple of 4.** If you are given a 6-bit binary number such as `101101` and you cut it from the left into `1011` `01`, you get the wrong result. Always cut **from the right**: `10` `1101`, then fill the group on the left with zeros: `0010` `1101` → **2D**. With octets the problem does not arise: 8 bits are exactly two groups.

---

<a id="l05_5"></a>
## 5.5 From hexadecimal to binary

The other direction is just as simple: **each digit becomes four bits**, always four, even when the group starts with zeros.

<a id="es-l05-02"></a>
**Worked example · ES-L05-02** · `A4` and `3C` in binary

| Hexadecimal | Each digit in 4 bits | Binary |
| --- | --- | --- |
| A4 | A = 10 = 8 + 2 → `1010`; 4 → `0100` | `10100100` |
| 3C | 3 = 2 + 1 → `0011`; C = 12 = 8 + 4 → `1100` | `00111100` |

Be careful with `4 → 0100`: if you write only `100`, the byte has seven bits instead of eight and everything shifts.

<a id="q-l05-03"></a>
**Stop and try · Q-L05-03** · *calculation*

Convert to 8-bit binary: **5E** and **9F**.

<details>
<summary>Feedback</summary>

- **5E** → `0101` `1110` → **`01011110`** (5 = 4 + 1; E = 14 = 8 + 4 + 2).
- **9F** → `1001` `1111` → **`10011111`** (9 = 8 + 1; F = 15, all four bits set to 1).

</details>

> **Break.** If you need one, stop here. When you start again, check that you can work out the binary for the digits A–F without looking at the table.

---

<a id="l05_6"></a>
## 5.6 Between hexadecimal and decimal

Sometimes you need to know the decimal value of a hexadecimal number, or the other way around. For **two-digit** numbers, that is, one byte, the reasoning is the same as in decimal, with different place values.

In decimal the two positions are worth 10 and 1. In hexadecimal they are worth **16** and **1**. So:

**value = (first digit × 16) + second digit**

<a id="es-l05-03"></a>
**Worked example · ES-L05-03** · from hexadecimal to decimal, and back

**From hexadecimal to decimal.**

- **C0** = 12 × 16 + 0 = 192 + 0 = **192**. It matches! In ES-L05-01 it was the first octet of Marta's address.
- **A8** = 10 × 16 + 8 = 160 + 8 = **168**.
- **FF** = 15 × 16 + 15 = 240 + 15 = **255**: the byte whose bits are all ones.

**From decimal to hexadecimal.** Divide by 16: the **quotient** is the first digit, the **remainder** is the second.

- **200**: 200 ÷ 16 = 12 with remainder 8 (because 12 × 16 = 192, and 200 − 192 = 8). First digit 12 = **C**, second digit **8** → **C8**.

**Checking through binary:** 200 = `11001000` (L04) → `1100` `1000` → C8. Both routes give the same result.

**Which route should you choose?** If you already have the binary, go through binary: it is faster and you make fewer mistakes. If you only have the decimal, you can divide by 16 or go through binary: pick the one that feels more natural and use the other as a check.

> **Common mistake · Reading hexadecimal “10” as ten.** In hexadecimal, `10` is worth 1 × 16 + 0 = **16**, and `20` is worth 32. To avoid confusion, programmers often write `0x` in front of hexadecimal numbers: `0x10` = 16. In MAC addresses and in the groups of an IPv6 address, the `0x` is not used, because the context is enough: those digits are always read as hexadecimal. On the other hand, the number that can follow an IPv6 address after `%` or `/` is decimal: you will see it in L18.

<a id="q-l05-04"></a>
**Stop and try · Q-L05-04** · *calculation*

What is the decimal value of `A4`, the first pair on Marta's label? Work it out in two ways.

<details>
<summary>Feedback</summary>

**164.**

- With the place values 16 and 1: 10 × 16 + 4 = 160 + 4 = **164**.
- Through binary: A4 = `10100100` (ES-L05-02) = 128 + 32 + 4 = **164**.

If your two results do not match, there is a mistake in one of the two routes: that is exactly what the double calculation is for.

</details>

<a id="cg-l05-01"></a>
**Guided case · CG-L05-01** · 250 in hexadecimal

1. 250 ÷ 16. How many times does 16 go into 250? **____** times, because **____** × 16 = 240.
2. Remainder: 250 − 240 = **____**.
3. First digit: 15 → **____**. Second digit: 10 → **____**.
4. Result: **____**.
5. Check through binary: 250 = 128 + 64 + 32 + 16 + 8 + 2 = `________` → `____` `____` → **____**.

<details>
<summary>Feedback</summary>

1. **15** times, because **15** × 16 = 240.
2. Remainder **10**.
3. 15 → **F**; 10 → **A**.
4. **FA**.
5. 250 = `11111010` → `1111` `1010` → **FA**. The two routes agree.

</details>

<a id="ct-l05-01"></a>
**Your turn · CT-L05-01** · an address in hexadecimal

In L04 (V-L04-06) you found the address `172.16.5.254`. Write each of the four octets in hexadecimal, choosing the route yourself, and check with the other one.

<details>
<summary>Solution</summary>

| Decimal | Binary | Hexadecimal | Check |
| --- | --- | --- | --- |
| 172 | `10101100` | **AC** | 10 × 16 + 12 = 172 |
| 16 | `00010000` | **10** | 1 × 16 + 0 = 16 |
| 5 | `00000101` | **05** | 0 × 16 + 5 = 5 |
| 254 | `11111110` | **FE** | 15 × 16 + 14 = 254 |

The second one is a real trap: **16 in hexadecimal is written `10`**. The third is written `05`, with the zero, if you want two digits per byte, as in MAC addresses.

</details>

---

<a id="l05_7"></a>
## 5.7 Reading a MAC address

Now you can read Marta's label. A **MAC address** is the number that identifies a network interface card (NIC), whether it uses a cable or Wi-Fi. It is **48 bits** long, which makes **6 bytes**, or **12 hexadecimal digits**. You will find it written in three different forms, all equivalent:

| Where | Form | Example |
| --- | --- | --- |
| Labels, Windows | six pairs separated by hyphens | `A4-5E-60-0B-3C-9F` |
| Linux, macOS, many labels | six pairs separated by colons | `a4:5e:60:0b:3c:9f` |
| Cisco devices | three groups of four digits separated by periods | `a45e.600b.3c9f` |

Uppercase or lowercase makes no difference: `A4` and `a4` are the same number.

A MAC address has two halves. The first three pairs usually identify the **manufacturer** of the card: they are called the **OUI** (*Organizationally Unique Identifier*) and are assigned by the IEEE, the organization that looks after the Ethernet and Wi-Fi standards. The manufacturer chooses the last three, so that every card has a different address. You will see what the MAC address is for, and how switches use it, in L11 and L12.

<a id="f-l05-03"></a>
**Figure 5.3**

![The MAC address A4:5E:60:0B:3C:9F: the first three pairs identify the manufacturer, the last three the card. Below, the same address written with hyphens, with colons, and in the Cisco format in groups of four.](../figure/L05/F-L05-03.svg)

A MAC address is 48 bits long: 12 hexadecimal digits. The first half usually indicates the manufacturer (OUI), the second identifies the individual card.

> **In the real world · The MAC address that changes.** To protect your privacy, recent smartphones and computers often use a **randomized MAC address** on Wi-Fi, different for each network. In that case the first half does not indicate the manufacturer. If the MAC address your phone is using does not match the one shown in the “About” settings, this is why.

<a id="a-l05-01"></a>
**Activity · A-L05-01** · your MAC address

1. Open the terminal and type the command for your system. These commands **observe** and do not change anything.

   | System | Command | Where to look |
   | --- | --- | --- |
   | Windows | `ipconfig /all` | the “Physical Address” line of the adapter that has the *Default Gateway* |
   | macOS | `ifconfig en0` (or `en1`) | the line that starts with `ether` |
   | Linux | `ip link` | the `link/ether` line of your network card (skip `lo`) |

2. Copy your MAC address into your notebook. Rewrite it in the other two forms (with colons or hyphens, and in the Cisco format).
3. Convert the **first pair** to binary.

<details>
<summary>What to expect</summary>

You will find 12 hexadecimal digits in six pairs. On Windows they are uppercase and separated by hyphens; on macOS and Linux they are lowercase and separated by colons.

If you have more than one card (cable and Wi-Fi), each has its **own** MAC address: this is normal. If the Wi-Fi MAC address looks “made up” and changes from one network to another, it is the randomized MAC address described in the box “The MAC address that changes”.

</details>

<a id="q-l05-05"></a>
**Stop and try · Q-L05-05** · *single choice*

Which of these **cannot** be a valid MAC address?

- **A.** `00-1A-2B-3C-4D-5E`
- **B.** `00:1a:2b:3c:4d:5e`
- **C.** `001a.2b3c.4d5e`
- **D.** `00:1A:2B:3C:4D`

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** Valid: the form with hyphens.
- **B.** Valid: it is the same address as A, in lowercase and with colons.
- **C.** Valid: the same address again, in the Cisco format.
- **D.** It has only **five** pairs: 10 digits, that is, 40 bits. A MAC address always has 48, that is, six pairs. Count the pairs: it is the quickest check.

</details>

---

<a id="l05_8"></a>
## 5.8 A taste of IPv6

In L02 the `ipconfig` command showed you a strange line, “Link-local IPv6 Address”, with something like `fe80::1c2b:9a4f:6d3e:21a7`. Now you can recognize what it is made of: hexadecimal digits.

An **IPv6** address is **128 bits** long. It is written as **8 groups** of **4 hexadecimal digits**, separated by colons. Each group is therefore 4 × 4 = **16 bits** long. Here is an example, from the block of addresses that is reserved for examples in books and manuals:

`2001:0db8:0000:0000:0000:ff00:0042:8329`

Digit by digit, the group `0db8` becomes:

| Digit | 0 | d | b | 8 |
| --- | --- | --- | --- | --- |
| Bits | `0000` | `1101` | `1011` | `1000` |

All those zeros can be shortened, and IPv6 has precise rules for doing so: you will see them in L18, along with the rest of IPv6. For today, it is enough to know how to **read** a group.

<a id="q-l05-06"></a>
**Stop and try · Q-L05-06** · *calculation*

Write the IPv6 group `ff00` in binary.

<details>
<summary>Feedback</summary>

**`1111111100000000`**, that is, `1111` `1111` `0000` `0000`: sixteen bits, like every IPv6 group. The zeros at the end count: without them, the group would have a completely different value.

</details>

---

<a id="l05_9"></a>
## 5.9 Explain it in your own words

<a id="e-l05-01"></a>
**Explain it in your own words · E-L05-01** · *open answer*

The technician on the phone told Marta: “We write MAC addresses in hexadecimal because it keeps them short and you can see right away which bits are in there.” Explain to Marta, in 4–6 lines, what they meant. Use the words nibble, bit, and digit.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that **each hexadecimal digit corresponds to exactly 4 bits** (a nibble);
- explains that this turns 48 bits into 12 digits, which are easier to read and to dictate;
- explains that you get to the bits digit by digit, with no calculation on the whole number (unlike in decimal).

**Example:** “A MAC address is made of 48 bits. Written as zeros and ones, it would be a very long row. In hexadecimal, each digit stands for exactly four bits, a nibble, so the 48 bits become 12 digits. And to find out which bits are there, you just turn each digit into its four bits, one digit at a time. With decimal, you would have to do a calculation on the whole number.”

</details>

---

<a id="l05_r2"></a>
## Summary

- **Hexadecimal** has sixteen digits: 0–9 and **A–F** (A = 10, B = 11, C = 12, D = 13, E = 14, F = 15).
- **One hexadecimal digit = 4 bits = one nibble.** A byte is written with two hexadecimal digits.
- **From binary to hexadecimal:** cut into groups of 4 **from the right**, convert each group with 8 4 2 1, write the digits side by side.
- **From hexadecimal to binary:** each digit **always** becomes 4 bits, including any zeros at the start.
- **From hexadecimal (two digits) to decimal:** first digit × 16 + second digit. **From decimal to hexadecimal:** divide by 16, quotient and remainder. Check by going through binary.
- Hexadecimal `10` is worth **16**. In programming it is often written `0x10`.
- A **MAC address** is 48 bits long: 12 hexadecimal digits, written with hyphens, with colons or, on Cisco devices, in groups of four with periods. The first half (OUI) usually indicates the manufacturer.
- An **IPv6 address** is 128 bits long: 8 groups of 4 hexadecimal digits, each group 16 bits.

---

<a id="l05_v"></a>
## 5.10 Lesson quiz

Twelve questions; the last three review L03 and L04. Do the calculations by hand, then check your answers in section 5.11.

<a id="v-l05-01"></a>
### V-L05-01 · calculation

Convert to hexadecimal: `01111010`.

<a id="v-l05-02"></a>
### V-L05-02 · calculation

Convert `6C` to 8-bit binary and to decimal.

<a id="v-l05-03"></a>
### V-L05-03 · single choice

How many hexadecimal digits do you need to write a complete MAC address?

- **A.** 6
- **B.** 12
- **C.** 24
- **D.** 48

<a id="v-l05-04"></a>
### V-L05-04 · find the mistake

A student writes: “`4B` in decimal is 4 × 10 + 11 = 51”. Where is the mistake, and what is the correct value?

<a id="v-l05-05"></a>
### V-L05-05 · true or false, with reasons

“`aa:bb:cc:00:11:22` and `AA-BB-CC-00-11-22` are two different MAC addresses.”

<a id="v-l05-06"></a>
### V-L05-06 · calculation

Convert the decimal number **220** to hexadecimal, then the decimal number **32**.

<a id="v-l05-07"></a>
### V-L05-07 · multiple choice (more than one correct answer)

Which of these are valid hexadecimal numbers? Select all the correct answers.

- **A.** `1F`
- **B.** `G4`
- **C.** `00`
- **D.** `BE`
- **E.** `2H`

<a id="v-l05-08"></a>
### V-L05-08 · scenario

On a Cisco switch you read the MAC address `a45e.600b.3c9f`. The label on Marta's printer says `A4:5E:60:0B:3C:9F`. Is it the same device? Give your reasons.

<a id="v-l05-09"></a>
### V-L05-09 · open answer

Explain why one group of an IPv6 address, such as `0db8`, is 16 bits long.

<a id="v-l05-10"></a>
### V-L05-10 · review L04 · calculation

Convert to 8-bit binary: **224**.

<a id="v-l05-11"></a>
### V-L05-11 · review L04 · single choice

A sensor in the storeroom measures the temperature and sends it as a whole number, using 6 bits. What is the highest number it can send?

- **A.** 6
- **B.** 12
- **C.** 63
- **D.** 64

<a id="v-l05-12"></a>
### V-L05-12 · review L03 · single choice

Marta's printer receives documents from the office PCs and prints them. What is it, in the vocabulary of L03?

- **A.** A network device acting as a client.
- **B.** A host acting as a server.
- **C.** A host acting as a client.
- **D.** A network device acting as a server.

---

<a id="l05_s"></a>
## 5.11 Explained solutions

<a id="s-v-l05-01"></a>
### Solution V-L05-01

**7A.** `0111` = 4 + 2 + 1 = 7; `1010` = 8 + 2 = 10 = A.

<a id="s-v-l05-02"></a>
### Solution V-L05-02

**`01101100`**, that is, **108**. 6 → `0110`, C → `1100`. In decimal: 6 × 16 + 12 = 96 + 12 = 108. Check from the binary: 64 + 32 + 8 + 4 = 108.

<a id="s-v-l05-03"></a>
### Solution V-L05-03

**Correct answer: B.**

- **A.** 6 is the number of **bytes** (or pairs), not of digits.
- **B.** Correct: 48 bits ÷ 4 bits per digit = 12 digits.
- **C.** You counted 2 bits per digit: a hexadecimal digit stands for 4.
- **D.** 48 is the number of **bits**.

<a id="s-v-l05-04"></a>
### Solution V-L05-04

The student gave the first digit a place value of **10**, as in decimal. In hexadecimal, the first digit of a pair has a place value of **16**: 4B = 4 × 16 + 11 = 64 + 11 = **75**. Check from the binary: `0100` `1011` = `01001011` = 64 + 8 + 2 + 1 = 75.

<a id="s-v-l05-05"></a>
### Solution V-L05-05

**False.** It is the same address: uppercase or lowercase makes no difference, and hyphens and colons are only separators.

<a id="s-v-l05-06"></a>
### Solution V-L05-06

- **220 = DC.** 220 ÷ 16 = 13 remainder 12 (13 × 16 = 208; 220 − 208 = 12) → D, C. Check: 220 = `11011100` → `1101` `1100` → DC.
- **32 = 20.** 32 ÷ 16 = 2 remainder 0 → 2, 0. It is like the 16 in CT-L05-01: in hexadecimal, “20” is worth thirty-two.

<a id="s-v-l05-07"></a>
### Solution V-L05-07

**Correct answers: A, C, D.**

- **A.** Correct: 1 and F are hexadecimal digits.
- **B.** G is not a hexadecimal digit.
- **C.** Correct: zero.
- **D.** Correct: B and E are digits (the value is 190).
- **E.** H is not a hexadecimal digit.

<a id="s-v-l05-08"></a>
### Solution V-L05-08

**Yes, it is the same device** (or, more precisely, the same network interface card). The 12 digits are identical: a4 5e 60 0b 3c 9f. The only differences are the format (groups of four with periods, in the Cisco style, instead of pairs with colons) and the uppercase letters, which make no difference.

<a id="s-v-l05-09"></a>
### Solution V-L05-09

The group has **4 hexadecimal digits**, and each hexadecimal digit corresponds to **4 bits**: 4 × 4 = 16 bits. A good answer mentions the link “one digit = 4 bits”; it is even better if it adds that 8 groups of 16 bits make the 128 bits of an IPv6 address.

<a id="s-v-l05-10"></a>
### Solution V-L05-10

**`11100000`** = 128 + 64 + 32. It is one of the “ones from the left” values in [Table 4.3 in L04](L04_bit_byte_binario.md#l04_7). In hexadecimal, by the way, it is **E0**.

<a id="s-v-l05-11"></a>
### Solution V-L05-11

**Correct answer: C.**

- **A.** That is the number of bits.
- **B.** That is 6 × 2: but each extra bit doubles the combinations, it does not just add two.
- **C.** Correct: 2⁶ = 64 combinations, from 0 to 63.
- **D.** 64 is the number of combinations, not the highest value.

If you got stuck, reread [4.5 in L04](L04_bit_byte_binario.md#l04_5).

<a id="s-v-l05-12"></a>
### Solution V-L05-12

**Correct answer: B.**

- **A.** The printer does not forward messages, and it does not make requests: it answers them.
- **B.** Correct: it is a host (it uses the network: messages are addressed to it) and it acts as a server (it offers the printing service).
- **C.** The client is the PC that asks to print.
- **D.** It is not a network device: it does not forward other devices' messages.

Reread [3.3 in L03](L03_che_cos_e_una_rete.md#l03_3).

---

<a id="l05_k"></a>
## 5.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L05-01 | Which hexadecimal digits stand for the values 10 to 15? | A = 10, B = 11, C = 12, D = 13, E = 14, F = 15 |
| K-L05-02 | How many bits in one hexadecimal digit? What is the group called? | 4 bits, a nibble |
| K-L05-03 | How do you convert from binary to hexadecimal? | Groups of 4 from the right, each group with 8 4 2 1, digits side by side |
| K-L05-04 | How do you calculate the decimal value of a hexadecimal pair? | First digit × 16 + second digit |
| K-L05-05 | What is hexadecimal `10` worth? | 16 |
| K-L05-06 | Length of a MAC address in bits, bytes, and hexadecimal digits? | 48 bits, 6 bytes, 12 digits |
| K-L05-07 | Three ways of writing a MAC address? | `A4-5E-…` (hyphens), `a4:5e:…` (colons), `a45e.600b.3c9f` (Cisco) |
| K-L05-08 | What does the first half of a MAC address usually indicate? | The manufacturer (OUI, assigned by the IEEE) |
| K-L05-09 | Structure of an IPv6 address? | 128 bits, 8 groups of 4 hexadecimal digits, 16 bits per group |

---

<a id="l05_f"></a>
## Lesson sources

- IEEE Std 802-2024, *IEEE Standard for Local and Metropolitan Area Networks: Overview and Architecture*, § 8, “MAC addresses” (replaces the 2014 edition).
- D. Eastlake 3rd, J. Abley, Y. Li, *IANA Considerations and IETF Protocol and Documentation Usage for IEEE 802 Parameters*, RFC 9542, 2024, § 2.1: 48-bit MAC addresses, the prefix assigned by the IEEE, and the OUI. <https://www.rfc-editor.org/rfc/rfc9542>.
- R. Hinden, S. Deering, *IP Version 6 Addressing Architecture*, RFC 4291, 2006: 128-bit addresses, written as 8 groups of 16 bits.
- G. Huston, A. Lord, P. Smith, *IPv6 Address Prefix Reserved for Documentation*, RFC 3849, 2004: the block 2001:db8::/32 used in the examples.
- Cisco, official exam topics for 200-301 v2.0: objective 1.4.

The MAC address on the label is an example.

---

[← Lesson 4 · Bits, bytes, and binary numbers](L04_bit_byte_binario.md) · [Contents](../README.md#contents) · [Lesson 6 · Speed and units →](L06_velocita_e_misure.md)
