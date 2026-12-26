<a id="l04"></a>
# Lesson 4 · Bits, bytes, and binary numbers

*Part I · The language of machines*

| | |
| --- | --- |
| **Time** | About two hours. This is a lesson to do with a pencil in your hand: you learn calculations by doing them. The natural place for a break is after section 4.3. |
| **You need** | A notebook, a pencil, and an eraser. For activity 4.8, the calculator on your computer. |
| **Before this lesson** | [L03 What a network is](L03_che_cos_e_una_rete.md). For the calculations, elementary school math is enough: adding, subtracting, and doubling. |
| **CCNA v2.0 exam** | Groundwork for objective 1.3 (IPv4 addresses and subnetting): without binary, subnetting makes no sense. You will use it again in L05, L13, L15, and many other lessons. |

**By the end of this lesson, you will be able to:**

1. explain what a **bit** is and why machines use only 0 and 1;
2. say how many different values you can represent with a given number of bits;
3. convert an 8-bit binary number to decimal, using the table of place values **128 64 32 16 8 4 2 1**;
4. convert a decimal number between 0 and 255 to 8-bit binary;
5. write an IPv4 address in binary and explain why none of its four numbers is greater than 255.

---

<a id="l04_1"></a>
## 4.1 Today's problem: why 255, of all numbers?

Marta took your advice: in the evening, at home, she tried `ipconfig` on her laptop. She sends you a photo of the screen with a question:

> “Address 192.168.1.23, subnet mask 255.255.255.0. But who chose these numbers? Why 255 and not 100, or 1000? They look random.”

They are not random. They are “neat” numbers, but they are neat in the computer's language, not in ours. Computers count in **binary**, with only two digits, 0 and 1. In that language, 255 is as neat as 999 is for us. Today you will learn to read it.

<a id="l04_p"></a>
### Take a guess

<a id="p-l04-01"></a>
**Take a guess · P-L04-01** · *prediction*

You have a row of 8 switches, and each one can be on or off. How many different combinations can you get?

- **A.** 8
- **B.** 16
- **C.** 255
- **D.** 256

<a id="p-l04-02"></a>
**Take a guess · P-L04-02** · *prediction*

In addresses like `192.168.1.23`, none of the four numbers is ever greater than 255. Why do you think that is?

- **A.** It is a convention chosen for convenience; 999 would have worked too.
- **B.** Each number takes up 8 bits, and with 8 bits you cannot go past 255.
- **C.** Because the oldest routers could not count past 255.
- **D.** Because no network has more than 255 devices.

You will find the answers in sections 4.5 and 4.6.

<a id="l04_r"></a>
### What you need to know already

<a id="r-l04-01"></a>
**Quick check · R-L04-01**

In the number 345, how much is the digit 3 “worth”? And the digit 4?

<details>
<summary>Feedback</summary>

The 3 is worth **300** and the 4 is worth **40**: the further left a digit is in a number, the more it is worth. This idea is called **place value**, and you will use exactly the same idea for binary. If it seems strange, don't worry: we go through it step by step in section 4.3.

</details>

<a id="r-l04-02"></a>
**Quick check · R-L04-02**

Start from 1 and double it seven times. Write down all the numbers you get.

<details>
<summary>Feedback</summary>

**1, 2, 4, 8, 16, 32, 64, 128.** These are the **place values** of binary: you will use them throughout the lesson, reading them from right to left. If you got one of the doublings wrong, redo it slowly: 16 + 16 = 32, 32 + 32 = 64, 64 + 64 = 128.

</details>

<a id="r-l04-03"></a>
**Quick check · R-L04-03**

In L03 we said that every packet carries two pieces of information with it. Which ones?

<details>
<summary>Feedback</summary>

The **sender** and the **recipient**. They are written as addresses, and today you will discover that, to a computer, an address is just a row of 0s and 1s. Reread [3.4 in L03](L03_che_cos_e_una_rete.md#l03_4).

</details>

---

<a id="l04_2"></a>
## 4.2 The bit: on or off

Inside a computer, and along a network cable, there are no letters or numbers. There are signals: a higher or lower voltage, a flash of light in a fiber or darkness, a radio wave in one shape or another. In the simplest case, at any given moment the machine only has to tell **two** states apart.

We call these two states **0** and **1**. A single piece of information of this kind is called a **bit**, short for *binary digit*. It is the smallest possible piece of information: yes or no, on or off.

Why only two states and not ten, like our digits? Because telling “on” from “off” is easy and reliable even when the signal arrives distorted, after a hundred meters of cable or a thousand kilometers of fiber. Telling ten different levels apart would be much more delicate: a little interference would be enough to turn a 6 into a 7.

One bit alone does not say much. But by putting many of them in a row we can represent anything: numbers, letters, images, Marta's repair estimate. That is what all digital machines do.

<a id="f-l04-01"></a>
**Figure 4.1**

![A switch that is off represents 0, and one that is on represents 1. The sequence 1 0 1 1 is shown as an electrical signal on a cable, as pulses of light in a fiber, and as radio waves.](../figure/L04/F-L04-01.svg)

A bit is a switch: off means 0, on means 1. The same bit can travel as a voltage on a cable, as light in a fiber, or as a radio wave.

---

<a id="l04_3"></a>
## 4.3 Place value: from binary to decimal

Let's start with what you already know. Our everyday system, **decimal**, has ten digits (from 0 to 9), and each position is worth **ten times** the one to its right: ones, tens, hundreds, thousands.

| Position | hundreds | tens | ones |
| --- | --- | --- | --- |
| Place value | 100 | 10 | 1 |
| Digit of 345 | 3 | 4 | 5 |
| Worth | 300 | 40 | 5 |

345 = 300 + 40 + 5. Nothing new.

**Binary** has only two digits, 0 and 1, and each position is worth **twice** the one to its right. So the place values, from right to left, are 1, 2, 4, 8, 16, 32, 64, 128: exactly the numbers from quick check R-L04-02.

<a id="t-l04-01"></a>
**Table 4.1 · T-L04-01** · the place values of 8 bits

| Position (from the left) | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Place value** | **128** | **64** | **32** | **16** | **8** | **4** | **2** | **1** |

This row of eight numbers is the tool you will use most in the first half of the book. **Learn it by heart**: write it at the top of the page every time you do a calculation, until it comes to you without thinking.

**To convert from binary to decimal**, do what we did with 345: add up the place values of the positions that contain a 1. Where there is a 0, that position does not count.

<a id="es-l04-01"></a>
**Worked example · ES-L04-01** · `11000000` in decimal

Write the number under the place values, digit by digit.

| Place value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bit | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| Counts? | 128 | 64 | – | – | – | – | – | – |

Add the place values that have a 1: 128 + 64 = **192**.

Does it look familiar? It is the first number in Marta's address, `192.168.1.23`.

A second example, `10101000`:

| Place value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bit | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 |
| Counts? | 128 | – | 32 | – | 8 | – | – | – |

128 + 32 + 8 = **168**. That is the second number in the address.

**The reasoning in brief:** write the place values, put the bits underneath, and add up the place values above the 1s.

<a id="f-l04-02"></a>
**Figure 4.2**

![Eight switches labeled with the place values from 128 to 1. With 128 and 64 switched on, the counter shows 192; with 128, 32, and 8 switched on, it shows 168.](../figure/L04/F-L04-02.svg)

Eight switches, each with its place value: you add up the values of the switches that are on. Here 128 and 64 are on, and the total is 192.

<a id="q-l04-01"></a>
**Stop and try · Q-L04-01** · *calculation*

Convert to decimal: `00001010`.

<details>
<summary>Feedback</summary>

**10.** The 1s are under the place values 8 and 2: 8 + 2 = 10.

If you got 80, you put the 128 on the right: remember that **128 goes on the left**. If you got 160, you skipped the leading zeros and put `1010` under 128, 64, 32, 16: each bit goes under **its own** place value. Leading zeros do not change the value, just as 0045 is worth 45, but they keep the bits in the right places.

</details>

<a id="q-l04-02"></a>
**Stop and try · Q-L04-02** · *calculation*

Convert to decimal: `11111111` and `10000001`.

<details>
<summary>Feedback</summary>

- `11111111` = 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = **255**. All switched on: it is the largest number you can write with 8 bits.
- `10000001` = 128 + 1 = **129**.

A trick for checking the first one: if you add up all the place values up to 128, you get the next place value minus 1, that is, 256 − 1 = 255.

</details>

> **Break.** Stop here if you need to. Before you start again, try to write the row of place values from memory and to convert `01000000`. (Result: 64.)

---

<a id="l04_4"></a>
## 4.4 From decimal to binary

Now the other direction: you have a number such as 200 and you want to write it with 8 bits. The easiest method is **subtraction**: go along the table of place values from left to right and, for each one, ask yourself: **does it fit?**

- If the place value **fits** into the number that is left, write **1** and subtract it.
- If it **does not fit**, write **0** and move on without subtracting.

It is like paying a bill with banknotes of 128, 64, 32, and so on: you start with the largest and use at most one of each.

<a id="es-l04-02"></a>
**Worked example · ES-L04-02** · 200 in binary

| Place value | Does it fit into what is left? | Bit | Left |
| --- | --- | --- | --- |
| 128 | 128 fits into 200: yes | **1** | 200 − 128 = 72 |
| 64 | 64 fits into 72: yes | **1** | 72 − 64 = 8 |
| 32 | 32 into 8: no | **0** | 8 |
| 16 | 16 into 8: no | **0** | 8 |
| 8 | 8 into 8: yes | **1** | 8 − 8 = 0 |
| 4 | 0 left: no | **0** | 0 |
| 2 | no | **0** | 0 |
| 1 | no | **0** | 0 |

Read the Bit column from top to bottom: **200 = `11001000`**.

**Check:** go back the other way with the method from 4.3: 128 + 64 + 8 = 200. Always do this check: it takes ten seconds and catches almost every mistake.

**The reasoning in brief:** one place value at a time, from the left: if it fits, write 1 and subtract; if it does not fit, write 0. Once 0 is left, all the remaining bits are 0. At the end there must **always be eight** bits.

<a id="f-l04-03"></a>
**Figure 4.3**

![To write 200 in binary, you use the banknotes of 128, 64, and 8, which add up to 200: the result is 11001000.](../figure/L04/F-L04-03.svg)

The subtraction method as a payment: to pay 200, you use the “banknotes” of 128, 64, and 8.

<a id="q-l04-03"></a>
**Stop and try · Q-L04-03** · *calculation*

Convert to 8-bit binary: **100**.

<details>
<summary>Feedback</summary>

**`01100100`.**

128 does not fit (0). 64 does (1, 36 left). 32 does (1, 4 left). 16 does not (0). 8 does not (0). 4 does (1, 0 left). 2 does not (0). 1 does not (0).

Check: 64 + 32 + 4 = 100.

If you wrote `1100100`, the calculation is right but you have only **seven** digits: add the leading 0 for the 128. In addresses there are **always eight** bits per number, and one missing bit shifts everything.

</details>

<a id="cg-l04-01"></a>
**Guided case · CG-L04-01** · 23 in binary

Complete the table to convert 23, the last number in Marta's address.

| Place value | Does it fit? | Bit | Left |
| --- | --- | --- | --- |
| 128 | no | 0 | 23 |
| 64 | no | 0 | 23 |
| 32 | **____** | **____** | 23 |
| 16 | yes | 1 | **____** |
| 8 | **____** | **____** | 7 |
| 4 | yes | **____** | **____** |
| 2 | **____** | **____** | **____** |
| 1 | **____** | **____** | **____** |

Result: 23 = **________**. Check: **____** + **____** + **____** + **____** = 23.

<details>
<summary>Feedback</summary>

| Place value | Does it fit? | Bit | Left |
| --- | --- | --- | --- |
| 128 | no | 0 | 23 |
| 64 | no | 0 | 23 |
| 32 | **no** | **0** | 23 |
| 16 | yes | 1 | **7** |
| 8 | **no** | **0** | 7 |
| 4 | yes | **1** | **3** |
| 2 | **yes** | **1** | **1** |
| 1 | **yes** | **1** | **0** |

Result: 23 = **`00010111`**. Check: 16 + 4 + 2 + 1 = 23.

The most common mistake here is in the row for 8: “does 8 fit into 7?” No, 8 is larger than 7.

</details>

<a id="ct-l04-01"></a>
**Your turn · CT-L04-01** · three more numbers

Convert to binary, without a table to guide you, and then do the backward check: **172**, **63**, **1**.

<details>
<summary>Solution</summary>

- **172 = `10101100`.** 128 yes (44 left), 64 no, 32 yes (12 left), 16 no, 8 yes (4 left), 4 yes (0 left), 2 no, 1 no. Check: 128 + 32 + 8 + 4 = 172.
- **63 = `00111111`.** 128 no, 64 no (64 is more than 63, by just one!), then yes to all the others: 32 + 16 + 8 + 4 + 2 + 1 = 63.
- **1 = `00000001`.** Seven zeros and a 1 at the end. Don't forget the zeros: they are what tells you that this 1 is worth exactly 1.

</details>

> **Common mistake · Skipping a place value.** People in a hurry go from “64 yes” straight to “8 yes” and forget to write the zeros for 32 and 16. The result has fewer than eight bits, and when you put it back under the table the bits slide into the wrong columns. The remedy: **always** write the complete row of place values and put a bit under **every** one, even when it is 0.

> **Under the hood · The division method.** There is another method, which you may see in other books: divide the number by 2 repeatedly, write down the remainders, and then read them **from bottom to top**. For 23: 23 ÷ 2 = 11 remainder **1**; 11 ÷ 2 = 5 remainder **1**; 5 ÷ 2 = 2 remainder **1**; 2 ÷ 2 = 1 remainder **0**; 1 ÷ 2 = 0 remainder **1**. From the bottom: 10111, that is, `00010111`. It always works, but for numbers up to 255 the subtraction method is faster and, above all, it gets you used to the place values, which you will use all the time in subnetting.

---

<a id="l04_5"></a>
## 4.5 How many combinations?

Back to the switches in **P-L04-01**. With **1** bit you have 2 possibilities: 0 and 1. Add a second bit: for each possibility of the first, the second can be either 0 or 1, so the number of combinations **doubles**: 00, 01, 10, 11, which makes 4. Every extra bit doubles it again.

<a id="t-l04-02"></a>
**Table 4.2 · T-L04-02** · bits and combinations

| Bits | Combinations | Possible values |
| --- | --- | --- |
| 1 | 2 | from 0 to 1 |
| 2 | 4 | from 0 to 3 |
| 3 | 8 | from 0 to 7 |
| 4 | 16 | from 0 to 15 |
| 5 | 32 | from 0 to 31 |
| 6 | 64 | from 0 to 63 |
| 7 | 128 | from 0 to 127 |
| **8** | **256** | **from 0 to 255** |
| 10 | 1,024 | from 0 to 1,023 |
| 16 | 65,536 | from 0 to 65,535 |
| 32 | 4,294,967,296 | about 4.3 billion |

As a formula: with *n* bits there are **2ⁿ** combinations (the product of *n* factors of 2). The largest value is **2ⁿ − 1**, because we start counting from 0.

So here is the answer to **P-L04-01**: it is **D**, **256**. If you answered **A** (8), you counted the switches, not the combinations. If you answered **B** (16), you probably calculated 8 × 2 instead of doubling once for each bit. If you answered **C** (255), you confused the number of combinations with the largest value: 256 combinations, from 0 to 255. This distinction comes up often in subnetting, so it is worth fixing in your memory: **256 combinations, and the largest value is 255**.

<a id="q-l04-04"></a>
**Stop and try · Q-L04-04** · *single choice*

With 5 bits, what is the largest value you can write?

- **A.** 5
- **B.** 10
- **C.** 31
- **D.** 32

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** This is the number of bits, not the value.
- **B.** This is 5 × 2: each extra bit doubles the number of combinations; it does not just add two.
- **C.** Correct: with 5 bits there are 32 combinations, from 0 to 31. In binary, 31 is `11111` = 16 + 8 + 4 + 2 + 1.
- **D.** 32 is the number of combinations; the largest value is one less, because we start from 0.

</details>

> **In the real world.** IPv4 addresses are 32 bits long: that is why there are “only” about 4.3 billion of them, fewer than the people on Earth. It is one of the reasons why IPv6 was created, with 128-bit addresses: a number of combinations so large that it has no everyday name. You will see it in L18.

---

<a id="l04_6"></a>
## 4.6 Bytes, octets, and Marta's address

A group of **8 bits** is called a **byte**. It is the unit used to measure files and memory: a 300-kilobyte document contains about 300,000 bytes, that is, about 2.4 million bits. You will study these units properly in L06.

In networking, a group of 8 bits is often called an **octet** as well. It means the same thing but leaves no room for doubt: on some old systems, a “byte” was not 8 bits. In this book we will use “octet” mostly when we talk about addresses.

Now we can answer **P-L04-02**: it is **B**. An IPv4 address is made of 32 bits, divided into **four octets**. To make life easier for us humans, each octet is written in decimal, and the octets are separated by dots: this is called **dotted decimal notation**. Since each octet has 8 bits, each number goes from 0 to 255. It is not an arbitrary convention (**A**) or a limit of old routers (**C**). And it has nothing to do with the number of devices (**D**): that depends on the mask, as you will see in L13 and L15.

Here is Marta's address, octet by octet. You have already seen two of these conversions in ES-L04-01 and done one in CG-L04-01.

| | 1st octet | 2nd octet | 3rd octet | 4th octet |
| --- | --- | --- | --- | --- |
| Decimal | 192 | 168 | 1 | 23 |
| Binary | `11000000` | `10101000` | `00000001` | `00010111` |

To the computer, the address is this single row of 32 bits:

`11000000101010000000000100010111`

We could never read that comfortably, which is why we write it in dotted decimal.

<a id="f-l04-04"></a>
**Figure 4.4**

![The address 192.168.1.23 is divided into four octets: 11000000, 10101000, 00000001, 00010111. In a row, they make 32 bits.](../figure/L04/F-L04-04.svg)

The same address as we read it (four decimal numbers) and as the computer handles it (32 bits, four octets).

And what about the mask `255.255.255.0` that made Marta curious? Each 255 is `11111111`, and the 0 is `00000000`. In binary, the mask is **24 ones followed by 8 zeros**:

`11111111.11111111.11111111.00000000`

You will find out what those ones and zeros mean in L13. For now, just notice that 255 is not a strange number at all: it is “all switched on”.

<a id="q-l04-05"></a>
**Stop and try · Q-L04-05** · *calculation*

Write the address `10.0.0.1` in binary, octet by octet.

<details>
<summary>Feedback</summary>

**`00001010.00000000.00000000.00000001`.**

- 10 = 8 + 2 → `00001010` (you already saw it in Q-L04-01).
- 0 → `00000000`: eight zeros, not just one.
- 1 → `00000001`.

If you wrote just `1010.0.0.1`, the value is right but the format is not: each octet **always** has 8 bits.

</details>

---

<a id="l04_7"></a>
## 4.7 Eight numbers to recognize at a glance

In subnetting (L15) you will keep running into a small group of numbers. They are the octets made of **ones on the left, one after another, followed by zeros**. It pays to recognize them at a glance.

<a id="t-l04-03"></a>
**Table 4.3 · T-L04-03** · ones from the left

| Ones from the left | Binary | Decimal | How you get it |
| --- | --- | --- | --- |
| 1 | `10000000` | 128 | 128 |
| 2 | `11000000` | 192 | 128 + 64 |
| 3 | `11100000` | 224 | 192 + 32 |
| 4 | `11110000` | 240 | 224 + 16 |
| 5 | `11111000` | 248 | 240 + 8 |
| 6 | `11111100` | 252 | 248 + 4 |
| 7 | `11111110` | 254 | 252 + 2 |
| 8 | `11111111` | 255 | 254 + 1 |

You do not have to learn it like a poem: you only need to be able to **rebuild** it. Start from 128 and add the next place value each time: 64, 32, 16, 8, 4, 2, 1.

<a id="q-l04-06"></a>
**Stop and try · Q-L04-06** · *single choice*

Which of these numbers, written in 8-bit binary, has **four ones on the left followed by four zeros**?

- **A.** 15
- **B.** 128
- **C.** 240
- **D.** 255

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** 15 is `00001111`: four ones, but on the **right**.
- **B.** 128 is `10000000`: just a single one.
- **C.** Correct: `11110000` = 128 + 64 + 32 + 16 = 240.
- **D.** 255 is `11111111`: eight ones.

</details>

---

<a id="l04_8"></a>
## 4.8 Check with your computer

Your computer can do these conversions in an instant. Use it to **check** your calculations, not to replace them: you cannot bring your own calculator to the exam. A 2024 Cisco article says that the exam software includes one, but don't count on it: with a little practice, you are faster by hand. In everyday work, too, people do binary in their heads.

<a id="a-l04-01"></a>
**Activity · A-L04-01** · the calculator in programmer mode

1. Open your system's calculator and switch to the mode for programmers:
   - **Windows:** *Calculator* app, menu at the top left, *Programmer*.
   - **macOS:** *Calculator* app, *View* menu → *Programmer*.
   - **Linux:** it depends on your desktop environment; in the most common one (GNOME), open the *Calculator* app's menu → *Programming* mode. If you can't find it, type `python3 -c "print(format(200, '08b'))"` in the terminal.
2. Enter 200 in decimal and read the binary line (BIN). It should show `11001000` (on Windows with a space in the middle: `1100 1000`).
3. Now convert the four octets of **your own** IP address (the one from A-L02-01), **first by hand**, and then check with the calculator. Write down in your notebook how many you got right the first time.

<details>
<summary>What to expect</summary>

The calculator **does not always show all eight bits**. The Windows one writes the digits in groups of four and adds zeros only to complete a group: 23 appears as `0001 0111`, but 10 appears only as `1010`. Other calculators remove all the leading zeros, and for 23 they show `10111`. This is not an error: fill it out to 8 bits yourself by adding zeros on the left.

If your results by hand do not match the calculator's, redo the backward check with the place values: usually the mistake is a skipped place value.

</details>

---

<a id="l04_9"></a>
## 4.9 Explain it in your own words

<a id="e-l04-01"></a>
**Explain it in your own words · E-L04-01** · *open answer*

Answer Marta in 4–6 lines: why does the mask contain 255, of all numbers, and why is no number in the address greater than 255? Use the words bit, octet, and combinations.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that each number in the address is an **octet**, that is, 8 **bits**;
- explains that 8 bits give 256 **combinations**, from 0 to 255;
- explains that 255 is the case where “all the bits are 1”, so it is a neat number for the computer.

**Example:** “Computers don't count in decimal; they count with bits, which can be 0 or 1. Each number in the address is an octet, a group of 8 bits. With 8 bits you can make 256 combinations, from 0 to 255: that's why it never goes higher. And 255 is the number with all eight bits set to 1, so for the computer it's a neat number, like 999 for us.”

</details>

---

<a id="l04_r2"></a>
## Summary

- A **bit** is the smallest piece of information: 0 or 1, off or on. Machines use two states because they are easy to tell apart even when the signal is distorted.
- In binary, each position is worth **twice** the one to its right. The place values of 8 bits are **128 64 32 16 8 4 2 1**.
- **From binary to decimal:** add up the place values above the 1s.
- **From decimal to binary:** one place value at a time, from the left: if it fits, write 1 and subtract; if it does not fit, write 0. Then check backward.
- An octet **always has eight** bits: the zeros on the left matter.
- With *n* bits there are **2ⁿ** combinations; the largest value is **2ⁿ − 1**. With 8 bits: 256 combinations, from 0 to 255.
- **Byte** and **octet** = 8 bits. An IPv4 address is **32 bits** long, written as four octets in dotted decimal.
- Ones from the left: **128, 192, 224, 240, 248, 252, 254, 255**.

---

<a id="l04_v"></a>
## 4.10 Lesson quiz

Twelve questions; the last three review L02 and L03. Do the calculations by hand. Note how sure you are of each answer, then check in section 4.11.

<a id="v-l04-01"></a>
### V-L04-01 · calculation

Convert to decimal: `01010101`.

<a id="v-l04-02"></a>
### V-L04-02 · calculation

Convert to 8-bit binary: **129** and **254**.

<a id="v-l04-03"></a>
### V-L04-03 · single choice

How many different combinations can you get with 4 bits?

- **A.** 4
- **B.** 8
- **C.** 15
- **D.** 16

<a id="v-l04-04"></a>
### V-L04-04 · find the mistake

A student converts 96 to binary and writes: “128 no, 64 yes (32 left), 32 yes (0 left). Result: `011`”. Where is the mistake, and what is the correct result?

<a id="v-l04-05"></a>
### V-L04-05 · true or false, with reasons

“`11100000` is greater than `00011111`.” True or false? Give your reasons without converting the two numbers, then check by converting them.

<a id="v-l04-06"></a>
### V-L04-06 · calculation

Write the address `10101100.00010000.00000101.11111110` in dotted decimal.

<a id="v-l04-07"></a>
### V-L04-07 · multiple choice (more than one correct answer)

Which of these numbers, in 8-bit binary, have **all their ones on the left**, one after another, followed only by zeros? Select all the correct answers.

- **A.** 192
- **B.** 200
- **C.** 248
- **D.** 252
- **E.** 127

<a id="v-l04-08"></a>
### V-L04-08 · scenario

A technician tells you: “This old piece of equipment identifies devices with a 7-bit number”. What is the maximum number of different devices it can tell apart, and what is the highest number it can use?

<a id="v-l04-09"></a>
### V-L04-09 · open answer

Explain why `192.168.300.1` cannot be a valid IPv4 address.

<a id="v-l04-10"></a>
### V-L04-10 · review L03 · single choice

Which device connects **different networks** and chooses the path toward a distant network?

- **A.** The router.
- **B.** The access point.
- **C.** The switch.
- **D.** The server.

<a id="v-l04-11"></a>
### V-L04-11 · review L03 · scenario

The computer that runs the garage's shop software also shares a folder of photos with the mechanics, and in the evening it downloads updates from the Internet. In each of these two activities, is it acting as a client or as a server?

<a id="v-l04-12"></a>
### V-L04-12 · review L02 · single choice

On Linux, the `ping` command does not stop by itself. How do you stop it, or tell it to send only 4 messages?

- **A.** With Esc, or with `ping -n 4`.
- **B.** With Ctrl + C, or with `ping -c 4`.
- **C.** By turning off Wi-Fi, or with `ping -4`.
- **D.** You can't stop it: you have to close the terminal.

---

<a id="l04_s"></a>
## 4.11 Explained solutions

<a id="s-v-l04-01"></a>
### Solution V-L04-01

**85.** The 1s are under 64, 16, 4, and 1: 64 + 16 + 4 + 1 = 85.

<a id="s-v-l04-02"></a>
### Solution V-L04-02

- **129 = `10000001`.** 128 yes (1 left), then no until the last one: 1 yes.
- **254 = `11111110`.** Yes to all except the last: 128 + 64 + 32 + 16 + 8 + 4 + 2 = 254. Shortcut: 254 = 255 − 1, that is, “all switched on” except the bit worth 1.

<a id="s-v-l04-03"></a>
### Solution V-L04-03

**Correct answer: D.**

- **A.** This is the number of bits.
- **B.** This is 4 × 2: the combinations double with each bit, 2 × 2 × 2 × 2.
- **C.** This is the largest value, not the number of combinations.
- **D.** Correct: 2⁴ = 16, from 0 to 15. This group of 4 bits has a name, *nibble*, and it will be the star of L05.

<a id="s-v-l04-04"></a>
### Solution V-L04-04

The mistake is that the student **stopped** when 0 was left, without writing the zeros for the remaining place values (16, 8, 4, 2, 1). The calculation was right, but the format was not: you need eight bits. The correct result is **`01100000`** (64 + 32 = 96). Written as `011`, it would be read as 3.

<a id="s-v-l04-05"></a>
### Solution V-L04-05

**True.** The first number has a 1 in the 128 position, and the second does not. On its own, 128 is worth more than all the smaller place values put together (64 + 32 + 16 + 8 + 4 + 2 + 1 = 127). Check: `11100000` = 224, `00011111` = 31. Notice that the second number has **more** ones (five against three): what matters is not how many ones there are, but **where** they are.

<a id="s-v-l04-06"></a>
### Solution V-L04-06

**172.16.5.254.**

- `10101100` = 128 + 32 + 8 + 4 = 172
- `00010000` = 16
- `00000101` = 4 + 1 = 5
- `11111110` = 254

<a id="s-v-l04-07"></a>
### Solution V-L04-07

**Correct answers: A, C, D.**

- **A.** Correct: 192 = `11000000`.
- **B.** 200 = `11001000`: the first two ones are followed by a 0, and there is another 1 further along, so the ones are not all on the left.
- **C.** Correct: 248 = `11111000`.
- **D.** Correct: 252 = `11111100`.
- **E.** 127 = `01111111`: the ones are on the **right**, with a zero in front.

<a id="s-v-l04-08"></a>
### Solution V-L04-08

With 7 bits there are 2⁷ = **128** combinations, so at most **128** different devices. The highest number is **127** (`1111111`), because we start from 0.

<a id="s-v-l04-09"></a>
### Solution V-L04-09

Each number in an IPv4 address is an **octet**, that is, 8 bits, and with 8 bits the largest value is **255**. The number 300 would need 9 bits (300 = 256 + 32 + 8 + 4), so it does not fit in an octet. A good answer mentions both things: the 8 bits and the maximum of 255.

<a id="s-v-l04-10"></a>
### Solution V-L04-10

**Correct answer: A.**

- **A.** Correct.
- **B.** The access point brings Wi-Fi to the local network.
- **C.** The switch works inside a local network.
- **D.** The server is a host: it answers requests; it does not forward traffic.

If you got stuck, reread [3.5 in L03](L03_che_cos_e_una_rete.md#l03_5).

<a id="s-v-l04-11"></a>
### Solution V-L04-11

- When the mechanics open the photo folder, the computer **answers**: it acts as a **server**.
- When it downloads updates, it **asks** a server on the Internet: it acts as a **client**.

One machine, two roles: client and server are roles, not types of computer. Reread [3.3.1 in L03](L03_che_cos_e_una_rete.md#l03_3_1).

<a id="s-v-l04-12"></a>
### Solution V-L04-12

**Correct answer: B.**

- **A.** Esc does not stop ping, and `-n 4` is the **Windows** option; on Windows, though, ping already stops by itself after four messages.
- **B.** Correct.
- **C.** `-4` makes ping use IPv4; it does not limit the number of messages. Turning off Wi-Fi does not stop the command.
- **D.** You can certainly stop it, with Ctrl + C.

Reread [2.5 in L02](L02_il_tuo_laboratorio.md#l02_5).

---

<a id="l04_k"></a>
## 4.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L04-01 | What is a bit? | The smallest piece of information: 0 or 1 (binary digit) |
| K-L04-02 | The place values of 8 bits, from the left? | 128 64 32 16 8 4 2 1 |
| K-L04-03 | How do you convert from binary to decimal? | Add up the place values of the positions that contain a 1 |
| K-L04-04 | How do you convert from decimal to binary? | One place value at a time from the left: it fits → 1 and subtract; it does not fit → 0. Then check |
| K-L04-05 | How many combinations with n bits? Largest value? | 2ⁿ combinations; largest value 2ⁿ − 1 |
| K-L04-06 | How many bits are in a byte, or octet? | 8 |
| K-L04-07 | How many bits are in an IPv4 address? | 32, that is, four octets |
| K-L04-08 | Ones from the left in an octet: the eight values? | 128, 192, 224, 240, 248, 252, 254, 255 |
| K-L04-09 | 200, 168, and 23 in binary? | 11001000, 10101000, 00010111 |

---

<a id="l04_f"></a>
## Lesson sources

- J. Postel (ed.), *Internet Protocol*, RFC 791, 1981: 32-bit addresses.
- S. Deering, R. Hinden, *Internet Protocol, Version 6 (IPv6) Specification*, RFC 8200, 2017: 128-bit addresses.
- Cisco, official exam topics for 200-301 v2.0: objective 1.3, for which binary is a prerequisite.
- Cisco Blogs, *Planning for Cisco Certification Exam Success*, <https://blogs.cisco.com/learning/planning-for-cisco-certification-exam-success>, 2024: you cannot bring your own calculator to the exam (accessed December 22, 2026).

---

[← Lesson 3 · What a network is](L03_che_cos_e_una_rete.md) · [Contents](../README.md#contents) · [Lesson 5 · Hexadecimal →](L05_esadecimale.md)
