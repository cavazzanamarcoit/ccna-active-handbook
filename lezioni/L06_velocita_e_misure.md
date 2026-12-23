<a id="l06"></a>
# Lesson 6 · Speed and units

*Part I · The language of machines*

| | |
| --- | --- |
| **Time** | About an hour and a half. The natural break is after section 6.4. |
| **You need** | A notebook, a pencil, and any calculator (the one on your phone is fine). For the activity in 6.8, a web browser. |
| **Before this lesson** | [L04 Bits, bytes, and binary numbers](L04_bit_byte_binario.md): what a bit is and what a byte is. It helps to remember the `ping` response time from [L02](L02_il_tuo_laboratorio.md). |
| **CCNA v2.0 exam** | Groundwork for objective 1.1 (interfaces and cables): Ethernet port speeds and how they are written. You will also need it for troubleshooting (objective 2.4), when “the network is slow” (L65). |

**By the end of this lesson, you will be able to:**

1. distinguish between **bits per second** and **bytes per second**, and convert from one to the other;
2. use the prefixes k, M, and G, and recognize the typical speeds of Ethernet ports;
3. distinguish between **bandwidth** and **latency**, and say which one matters more for a given activity;
4. estimate how long it takes to transfer a file;
5. explain why the real speed is lower than the advertised one, and find the **bottleneck** of a path.

---

<a id="l06_1"></a>
## 6.1 Today's problem: “the Internet is slow”

Marta is angry with the provider:

> “The contract says ‘up to 100 megs’. Yesterday I downloaded the update for the shop software, and the computer said 11 MB/s. Eleven! That's nowhere near a hundred. And my morning video call with the supplier always freezes. I want to change providers.”

Before changing providers, it is worth understanding **what** is being measured. Marta's complaint contains two different units of measurement, and two problems that probably have nothing to do with each other.

<a id="l06_p"></a>
### Take a guess

<a id="p-l06-01"></a>
**Take a guess · P-L06-01** · *prediction*

Marta's contract is “up to 100 Mbit/s”. The update downloads at **11 MB/s**. What do you make of it?

- **A.** The provider is cheating her: she gets about one ninth of what she pays for.
- **B.** It is close to what she should get: 11 MB/s is about 88 Mbit/s.
- **C.** It is impossible: one of the two numbers is wrong.
- **D.** It is better than the contract: 11 is more than 10.

<a id="p-l06-02"></a>
**Take a guess · P-L06-02** · *prediction*

Which of these two lines would you choose for a video call?

- **A.** A 1,000 Mbit/s line, where every message takes 600 ms to go there and back.
- **B.** A 50 Mbit/s line, where every message takes 20 ms to go there and back.

You will find the answers in sections 6.2 and 6.5.

<a id="l06_r"></a>
### What you need to know already

<a id="r-l06-01"></a>
**Quick check · R-L06-01**

How many bits are there in a byte?

<details>
<summary>Feedback</summary>

**8.** Today this number will be the bridge between two units that people often confuse. If you did not remember it, reread [4.6 in L04](L04_bit_byte_binario.md#l04_6).

</details>

<a id="r-l06-02"></a>
**Quick check · R-L06-02**

In the result of a ping, what does `time=12ms` tell you?

<details>
<summary>Feedback</summary>

The **time the message takes to go there and back**: 12 thousandths of a second. Today we will give it a precise name. If you did not remember it, reread [2.5 in L02](L02_il_tuo_laboratorio.md#l02_5).

</details>

---

<a id="l06_2"></a>
## 6.2 Bits per second and bytes per second

The **speed** of a link is measured in **bits per second**: how many bits pass in one second. This is the unit used by the people who build networks: providers, network cards, switches, and routers all state their speeds in bits per second.

File **sizes**, however, are measured in **bytes**: a 300 kB document, a 500 MB update. And when many programs download a file, they show the speed in **bytes per second**.

The two units differ by a factor of **8**, because a byte is made of 8 bits. And they look almost the same in writing: the only difference is one letter, **lowercase** or **uppercase**.

| Written | Read as | What it measures |
| --- | --- | --- |
| **b**, **bit** | bit | a single 0/1 digit |
| **B** | byte | 8 bits |
| **Mbit/s**, **Mb/s**, **Mbps** | megabits per second | the speed of a line |
| **MB/s** | megabytes per second | the speed shown by many download programs |

To go from one to the other:

- **from bytes/s to bits/s:** multiply by 8;
- **from bits/s to bytes/s:** divide by 8.

Now we can answer **P-L06-01**: it is **B**. 11 MB/s × 8 = **88 Mbit/s**. On a line sold as “up to 100 Mbit/s”, that is an excellent result. If you answered **A**, you compared 11 directly with 100 and did not notice the uppercase B. There is no reason to choose **C**: the two numbers are compatible. And **D** makes the same mistake as A, in the opposite direction. As far as the download goes, Marta has nothing to complain about.

<a id="f-l06-01"></a>
**Figure 6.1**

![A lowercase b means a bit, an uppercase B means a byte, that is, eight bits. A download at 11 megabytes per second corresponds to 88 megabits per second, close to the maximum of 100.](../figure/L06/F-L06-01.svg)

“Mb” and “MB” differ by only one letter, but the second is worth eight times the first: 11 MB/s is 88 Mbit/s.

<a id="q-l06-01"></a>
**Stop and try · Q-L06-01** · *calculation*

A program shows a download at **40 MB/s**. How many Mbit/s is that? And how many MB/s can a **100 Mbit/s** line give you at most?

<details>
<summary>Feedback</summary>

- 40 MB/s × 8 = **320 Mbit/s**.
- 100 Mbit/s ÷ 8 = **12.5 MB/s**.

If you went in the wrong direction (multiplied instead of dividing), think of it this way: bytes are “bigger” than bits, so the same flow of data, counted in bytes, gives a **smaller** number.

</details>

---

<a id="l06_3"></a>
## 6.3 Kilo, mega, giga

As with meters and grams, we use prefixes for large numbers.

| Prefix | Symbol | Value | Example |
| --- | --- | --- | --- |
| kilo | k | 1,000 | 64 kbit/s, an old digital telephone line |
| mega | M | 1,000,000 | 100 Mbit/s, a good home line |
| giga | G | 1,000,000,000 | 1 Gbit/s, the network port of a modern PC |
| tera | T | 1,000,000,000,000 | 1 Tbit/s, the links between large data centers |

So 1 Gbit/s = 1,000 Mbit/s, and 1 Mbit/s = 1,000 kbit/s. For the speeds of **lines and ports**, each prefix is **always** 1,000 times the one before it. (When some programs show MB/s, they use the 1,024-based prefixes described in the box below instead: a difference of about 5%, which we ignore here.)

> **Under the hood · The 1,024-based prefixes.** For the **sizes** of files and memory, some systems count in multiples of 1,024 instead of 1,000, because 1,024 = 2¹⁰ is a “round” number for a computer (L04). The correct names of these units are kibibyte (1,024 bytes), mebibyte (1,024 × 1,024 = 1,048,576 bytes), and gibibyte (KiB, MiB, GiB), but Windows, for example, shows them as “KB”, “MB”, and “GB”. Some download programs do the same when they show “MB/s”. The difference is small, about 5% for mega and 7% for giga: for the estimates in this book we ignore it and always use 1,000.

<a id="l06_4"></a>
## 6.4 Ethernet speeds

Wired network ports follow a standard called **Ethernet**, which you will study in depth in lessons L09 to L11. Over the years its speeds have grown, at first by ten times at each step, and each generation has a name.

<a id="t-l06-01"></a>
**Table 6.1 · T-L06-01** · Ethernet speeds

| Speed | Common name | Where you find it today |
| --- | --- | --- |
| 10 Mbit/s | Ethernet | very old devices |
| 100 Mbit/s | Fast Ethernet | printers, cameras, low-cost devices |
| 1 Gbit/s (1,000 Mbit/s) | Gigabit Ethernet | PCs, laptops, office switches |
| 10 Gbit/s | 10 Gigabit Ethernet | servers, links between switches |
| 25, 40, 100 Gbit/s and above | | data centers, provider networks |

You will often see **10/100/1000** written on network devices: it means that the port can work at all three speeds, and that it agrees on one with the device at the other end of the cable. On Cisco devices, the port names reflect the speed: *FastEthernet* for 100 Mbit/s ports, *GigabitEthernet* for 1 Gbit/s ports. The name gives the **maximum** speed of the port: a GigabitEthernet port connected to a 100 Mbit/s printer works at 100. You will see these names in the very first lab of L24.

<a id="q-l06-02"></a>
**Stop and try · Q-L06-02** · *single choice*

The port of a PC is described as Gigabit Ethernet. What is its maximum speed?

- **A.** 1 Mbit/s
- **B.** 100 Mbit/s
- **C.** 1,000 Mbit/s
- **D.** 1,000 MB/s

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** “Giga” is a thousand times “mega”, not the same as “mega”.
- **B.** 100 Mbit/s is Fast Ethernet.
- **C.** Correct: 1 Gbit/s = 1,000 Mbit/s.
- **D.** The uppercase B changes everything: 1,000 MB/s would be 8,000 Mbit/s. Ports are measured in **bits** per second.

</details>

> **Break.** Stop here if you need to. When you start again, try to answer out loud: how many Mbit/s is 5 MB/s? (Answer: 40.)

---

<a id="l06_5"></a>
## 6.5 Bandwidth and latency: how much and how soon

Let's go back to Marta's second problem, the video call. To understand it you need **two** different measurements, which in everyday language are both called “speed”.

- **Bandwidth** is **how many bits per second** a link can carry. It is the number you see in contracts: 100 Mbit/s.
- **Latency** is **how long** a single message takes to arrive. It is measured in milliseconds (ms). Ping measures one precise form of it: the time to go **there and back**, called the *round-trip time* (RTT).

The most useful picture is a **water pipe**. Bandwidth is the **width** of the pipe: how much water passes every second. Latency is the **length** of the pipe: how long the first drop takes to reach the other end. A pipe can be very wide and very long: a huge amount of water passes through it, but the first drop arrives late.

<a id="f-l06-02"></a>
**Figure 6.2**

![Two pipes: one wide and long, with high bandwidth and high latency; one narrow and short, with low bandwidth and low latency. The first fills a large bucket sooner, the second answers each single message sooner.](../figure/L06/F-L06-02.svg)

Bandwidth is the width of the pipe, latency is its length. A wide, long pipe carries a lot but answers late; a narrow, short one carries less but answers right away.

**When the pipe is full: the queue.** Bandwidth and latency are two different measurements, but there is one case where they affect each other. If a link is already **full**, new packets cannot enter right away: they wait in a **queue**, like cars at a toll booth at rush hour. The time spent in the queue is added to the latency. This is why the ping time also goes up on a saturated line: the pipe has not become longer, but there is a queue at the entrance.

Which of the two matters more? **It depends on what you are doing.**

| Activity | What matters more | Why |
| --- | --- | --- |
| Downloading an update, running a backup | **Bandwidth** | What counts is how soon *all of it* arrives; a few extra tenths of a second at the start go unnoticed |
| Video call, phone call over the Internet | **Latency** (and how steady it is) | It is a conversation: every delay feels like an unnatural pause |
| Online games | **Latency** | Every action must arrive right away |
| Streaming a movie | **Bandwidth**, with a steady minimum | The program stores some of the movie in advance, so it can absorb a few delays |

So here is the answer to **P-L06-02**: it is **B**. A video call needs only a few Mbit/s, so 50 is more than enough; but with 600 ms to go there and back, every sentence would arrive late and the conversation would become tiring. If you chose **A**, you looked only at the bigger number: that is the mistake that sells so many contracts. (The 600 ms is not an invented example: it is typical of geostationary satellites, which are about 36,000 km up. In one round trip the signal covers that distance four times: up, down, then up and down again.)

> **In the real world · Download and upload.** Many contracts have two speeds: for example “100/20”, that is, 100 Mbit/s to **receive** (*download*) and 20 Mbit/s to **send** (*upload*). A video call **sends** your image and your voice: if something is already using up the upload bandwidth, for example a backup to the cloud, the video call suffers even when the download is perfect. Keep this in mind: it will help us with Marta's problem in a moment.

<a id="q-l06-03"></a>
**Stop and try · Q-L06-03** · *single choice*

A ping to a server answers in **250 ms** instead of the usual **15 ms**. Which activity suffers most?

- **A.** Downloading a large backup overnight.
- **B.** A phone call over the Internet.
- **C.** Streaming a movie.
- **D.** Sending an email with an attachment.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** A large download depends mainly on bandwidth. High latency can slow it down too, but at night nobody is waiting for an immediate answer.
- **B.** Correct: in a conversation you notice latency right away.
- **C.** Streaming stores some of the movie in advance: you barely notice a longer delay, and only when it starts.
- **D.** The email leaves and arrives a few moments later: nobody notices.

</details>

---

<a id="l06_6"></a>
## 6.6 How long will it take? Estimating a transfer time

Technicians hear one question all the time: “How long will it take?” With the right units, the answer is a division.

**time (seconds) = size in bits ÷ speed in bits per second**

The step people usually get wrong is the first one: the file size is in **bytes**, the speed is in **bits**. You have to bring them to the same unit by multiplying the bytes by 8.

<a id="es-l06-01"></a>
**Worked example · ES-L06-01** · the shop software update

The update is **500 MB**. The line is **100 Mbit/s**. How long will it take, at best?

1. **Same unit.** 500 MB × 8 = **4,000 Mbit**.
2. **Division.** 4,000 Mbit ÷ 100 Mbit/s = **40 seconds**.
3. **Common sense.** This is the ideal time, with the whole line to ourselves and running at its maximum. In reality it will take a little longer (see 6.7): let's say just under a minute.

A second, larger example: Marta wants to know how long the garage's daily backup to a cloud service takes. It is about **20 GB**. The upload speed of her line is **20 Mbit/s**.

1. 20 GB × 8 = **160 Gbit** = **160,000 Mbit**.
2. 160,000 Mbit ÷ 20 Mbit/s = **8,000 seconds**.
3. 8,000 s ÷ 3,600 s per hour ≈ **2.2 hours**, that is, about **2 hours and 13 minutes**.

**The reasoning in brief:** bytes × 8 → bits; bits ÷ speed → seconds; then convert to minutes or hours and add a margin.

<a id="cg-l06-01"></a>
**Guided case · CG-L06-01** · a video to upload

You have to upload a **2 GB** video on a line with an upload speed of **50 Mbit/s**.

1. 2 GB in Gbit: 2 × 8 = **____** Gbit = **____** Mbit.
2. Time: **____** Mbit ÷ 50 Mbit/s = **____** seconds.
3. In minutes: about **____** minutes and **____** seconds.

<details>
<summary>Feedback</summary>

1. **16** Gbit = **16,000** Mbit.
2. 16,000 ÷ 50 = **320** seconds.
3. 320 s = **5** minutes and **20** seconds (5 × 60 = 300, plus 20).

</details>

<a id="ct-l06-01"></a>
**Your turn · CT-L06-01** · the morning video call

Marta checks more carefully: the garage's backup is actually **30 GB**. The backup service was set to start **at 8:00**, when Marta turns on her computer. The upload speed of the line is **20 Mbit/s**, and the video call with the supplier is usually at 9:30.

Work out how long the backup takes, and explain what it has to do with the video call that freezes. Suggest a solution.

<details>
<summary>Solution</summary>

**Duration:** 30 GB × 8 = 240 Gbit = 240,000 Mbit; 240,000 ÷ 20 = **12,000 seconds** = **3 hours and 20 minutes** (12,000 ÷ 3,600 = 3.33 hours). If it starts at 8:00, the backup finishes at about **11:20**, and maybe later.

**The connection:** at 9:30 the backup is still using **all the upload bandwidth**. The video call has to send image and voice, but it finds the road jammed: its messages wait in the **queue** behind those of the backup (the toll booth in 6.5), latency grows, and the call freezes.

**One solution:** move the backup to the evening, for example to 20:00, when the garage is closed and nobody is using the line. A more advanced solution is to give priority to the call traffic: this is called QoS, and you will see it in L71.

If you found the connection between the backup and the video call on your own, you were thinking like a real technician: two things that seemed unrelated, a backup and a video call, were getting in each other's way on the same line. And the new router that Marta's cousin suggested would not have solved it.

</details>

---

<a id="l06_7"></a>
## 6.7 Why the real speed is lower

The advertised speed, whether it is in the contract or on the network port, is the **nominal speed**: the theoretical maximum. The speed you actually measure is called **throughput** (the first part sounds like *through*), and it is almost always lower. The main reasons:

- **The “envelopes” take up space.** Every packet carries its sender, its recipient, and other control information (L03). These bits travel too, but they are not part of the file: usually a few percent of the total.
- **The line is shared.** If someone in the office is watching a video while you download, you share the bandwidth.
- **Wi-Fi delivers less than a cable.** Distance, walls, interference, and other devices make the real speed much lower than the one printed on the box (Part VII).
- **The bottleneck.** A path is made of many segments, and **the slowest segment sets the speed of the whole path**. It is like a highway: you can drive as fast as you like, but at a toll booth with only one lane open, everybody slows down.

<a id="f-l06-03"></a>
**Figure 6.3**

![A path made of five segments with speeds of 1 Gbit/s, 1 Gbit/s, 100 Mbit/s, 10 Gbit/s, and 200 Mbit/s. The slowest segment, the provider's line at 100 Mbit/s, limits the whole path.](../figure/L06/F-L06-03.svg)

The path from the PC to the server is a chain of segments; its maximum speed is that of the slowest segment, here the provider's line.

<a id="q-l06-04"></a>
**Stop and try · Q-L06-04** · *single choice*

Marta buys a 10 Gbit/s network card for her PC, which can also work at 1 Gbit/s, hoping to download faster from the Internet. Nothing else changes: a 1 Gbit/s switch, a 100 Mbit/s line. How much do downloads from the Internet improve?

- **A.** They become ten times faster.
- **B.** They become ten times faster, but uploads do not.
- **C.** Practically not at all.
- **D.** They get worse, because the card is too fast for the switch.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The card was not the bottleneck: the 100 Mbit/s line is.
- **B.** The same reasoning as for A applies, to downloads and uploads.
- **C.** Correct: the slowest segment is still the provider's line. Even the switch, at 1 Gbit/s, is already ten times faster than the line.
- **D.** They do not get worse: the card agrees on a speed with the switch and works at 1 Gbit/s, just like the 10/100/1000 ports in 6.4.

</details>

---

<a id="l06_8"></a>
## 6.8 Measure your own line

<a id="a-l06-01"></a>
**Activity · A-L06-01** · your speed test

1. Open a speed test website, for example your provider's or another widely used one. If you can, connect your computer with a cable; otherwise, sit close to your home router.
2. Start the test and write down the three numbers you see: **download**, **upload**, and **ping** (or *latency*).
3. Convert the download speed to MB/s and work out how long it would take you to download a 1 GB file.
4. If you can, repeat the test over Wi-Fi from another room and compare.

<details>
<summary>What to expect</summary>

It is normal to get a download speed a little lower than the one in your contract, and an upload speed much lower than the download speed. On a fixed line, the ping to the test server is usually a few tens of milliseconds or less.

Over Wi-Fi, far from the router, the download speed can drop a lot: the bottleneck is the Wi-Fi, not the line.

Sample calculation: download 80 Mbit/s → 10 MB/s; 1 GB = 8,000 Mbit; 8,000 ÷ 80 = 100 seconds, that is, 1 minute and 40 seconds.

</details>

---

<a id="l06_9"></a>
## 6.9 Explain it in your own words

<a id="e-l06-01"></a>
**Explain it in your own words · E-L06-01** · *open answer*

Write Marta a message of 5–7 lines that answers what she said in 6.1: why 11 MB/s does not mean the provider is cheating her, and what is probably making the video call freeze. Use the words bit, byte, bandwidth, latency, and upload.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- correctly converts 11 MB/s to 88 Mbit/s and explains the factor of 8 between **bytes** and **bits**;
- separates **bandwidth** (the fast download) from **latency** (what ruins a conversation);
- links the frozen video call to the backup that uses up the **upload** in the morning;
- suggests a practical fix (moving the backup).

**Example:** “Marta, the line is fine: 11 MB/s means megabytes, and every byte is 8 bits, so that is 88 Mbit/s out of 100. You have the bandwidth. The video call suffers for a different reason: the backup starts at 8 in the morning and for more than three hours it uses all the upload bandwidth, the same road that has to carry your voice and your image. The messages of the call get stuck in the queue, the latency goes up, and the call freezes. Let's move the backup to the evening before you change providers.”

</details>

---

<a id="l06_r2"></a>
## Summary

- **Speeds** are measured in **bits per second** (Mbit/s, Mb/s, Mbps); file **sizes** in **bytes** (MB). **Lowercase b = bit, uppercase B = byte = 8 bits.**
- From bytes/s to bits/s: **× 8**. From bits/s to bytes/s: **÷ 8**. 11 MB/s = 88 Mbit/s; 100 Mbit/s = 12.5 MB/s.
- For speeds, **k = 1,000, M = 1,000,000, G = 1,000,000,000**.
- Ethernet: **10 Mbit/s**, **Fast Ethernet 100 Mbit/s**, **Gigabit 1 Gbit/s**, **10 Gigabit**. “10/100/1000” = the port agrees on a speed with the other end.
- **Bandwidth** = how many bits per second (the width of the pipe). **Latency** = how long a message takes (the length of the pipe); ping measures the round trip (RTT).
- Downloads and backups: bandwidth matters. Video calls and games: latency matters.
- **Time = size in bits ÷ speed in bits/s.** Before you divide, multiply the bytes by 8.
- The real speed (**throughput**) is lower than the nominal speed. The **slowest segment** sets the speed of the whole path.
- Download and **upload** are separate: a congested upload ruins video calls.

---

<a id="l06_v"></a>
## 6.10 Lesson quiz

Twelve questions; the last three review L04, L05, and L03. Note how sure you are of each answer, then check in section 6.11.

<a id="v-l06-01"></a>
### V-L06-01 · calculation

How many **MB/s** can a **1 Gbit/s** port transfer at most?

<a id="v-l06-02"></a>
### V-L06-02 · calculation

Ideally, how long does it take to download a **5 GB** file on a **200 Mbit/s** line? Give the result in minutes and seconds.

<a id="v-l06-03"></a>
### V-L06-03 · single choice

What does the time shown by a `ping` measure?

- **A.** The bandwidth of the link.
- **B.** The round-trip time of a message.
- **C.** The time needed to download a file.
- **D.** The maximum speed of the network port.

<a id="v-l06-04"></a>
### V-L06-04 · find the mistake

A colleague calculates: “An 800 MB file on a 100 Mbit/s line: 800 ÷ 100 = 8 seconds”. Where is the mistake, and what is the correct time?

<a id="v-l06-05"></a>
### V-L06-05 · true or false, with reasons

“If I move from a 100 Mbit/s line to a 1 Gbit/s line, the ping time becomes ten times shorter.”

<a id="v-l06-06"></a>
### V-L06-06 · scenario

Your PC is connected by cable to a 1 Gbit/s switch; the office router has a 300 Mbit/s line; the server you are downloading from allows each user no more than 50 Mbit/s. What is the maximum download speed, and which segment sets it?

<a id="v-l06-07"></a>
### V-L06-07 · multiple choice (more than one correct answer)

For which of these activities does **latency** matter more than bandwidth? Select all the correct answers.

- **A.** A video call.
- **B.** A 50 GB backup overnight.
- **C.** A match in an online game.
- **D.** A phone call over the Internet.
- **E.** Downloading a movie to watch tomorrow.

<a id="v-l06-08"></a>
### V-L06-08 · calculation

An office has a “200/20” contract. What is the maximum upload speed in **MB/s**?

<a id="v-l06-09"></a>
### V-L06-09 · open answer

Explain why the **upload** speed also matters for a video call, and not only the download speed.

<a id="v-l06-10"></a>
### V-L06-10 · review L04 · calculation

An old system numbered its messages using 10 bits. How many different messages could it number before it had to start over?

<a id="v-l06-11"></a>
### V-L06-11 · review L05 · calculation

What is the hexadecimal number **7F** in decimal?

<a id="v-l06-12"></a>
### V-L06-12 · review L03 · scenario

The estimate always prints, but the video call freezes. In which part of the path (the LAN or beyond it) do you look first for the cause of the video call problem, and why?

---

<a id="l06_s"></a>
## 6.11 Explained solutions

<a id="s-v-l06-01"></a>
### Solution V-L06-01

**125 MB/s.** 1 Gbit/s = 1,000 Mbit/s; 1,000 ÷ 8 = 125.

<a id="s-v-l06-02"></a>
### Solution V-L06-02

**200 seconds = 3 minutes and 20 seconds.** 5 GB × 8 = 40 Gbit = 40,000 Mbit; 40,000 ÷ 200 = 200 s. In reality, a little longer.

<a id="s-v-l06-03"></a>
### Solution V-L06-03

**Correct answer: B.**

- **A.** Bandwidth is measured with a transfer test, not with a single ping.
- **B.** Correct: it is the *round-trip time*, a measure of latency.
- **C.** That depends mainly on the bandwidth and the size of the file.
- **D.** The port speed is a characteristic of the device; you do not measure it with ping.

<a id="s-v-l06-04"></a>
### Solution V-L06-04

The colleague divided **megabytes** by **megabits per second** without converting. You have to multiply by 8 first: 800 MB × 8 = 6,400 Mbit; 6,400 ÷ 100 = **64 seconds**, just over a minute. The colleague's estimate was eight times too short.

<a id="s-v-l06-05"></a>
### Solution V-L06-05

**False.** Bandwidth does not set the basic latency: ten times more bandwidth does not shorten the “pipe”, and the ping stays more or less the same. A satellite line can have high bandwidth and very high latency; a modest fiber line close to the server can have low bandwidth and very low latency. There is one case where more bandwidth helps the ping: if the old line was **saturated**, the queue disappears and the ping time drops. Reread [6.5](#l06_5).

<a id="s-v-l06-06"></a>
### Solution V-L06-06

**50 Mbit/s** (about 6.25 MB/s). The **server** sets it, because it is the slowest segment of the path: 1 Gbit/s, 300 Mbit/s, 50 Mbit/s. The bottleneck is not always in your own network.

<a id="s-v-l06-07"></a>
### Solution V-L06-07

**Correct answers: A, C, D.**

- **A.** Correct: it is a conversation in real time.
- **B.** Bandwidth matters: the job is to move a lot of data, not to answer quickly.
- **C.** Correct: every action must arrive right away.
- **D.** Correct: the same as the video call.
- **E.** Bandwidth matters: you will not watch the movie until tomorrow.

<a id="s-v-l06-08"></a>
### Solution V-L06-08

**2.5 MB/s.** “200/20” means 200 Mbit/s download and **20 Mbit/s upload**; 20 ÷ 8 = 2.5 MB/s.

<a id="s-v-l06-09"></a>
### Solution V-L06-09

In a video call you do not only receive: you also **send** your voice and your image all the time. That flow uses the **upload**. If the upload is slow, or already used by something else such as a backup, the outgoing messages get stuck in the queue, latency grows, and the others see your image freeze and hear your voice cut out. A good answer mentions both the continuous sending and the effect of the queue.

<a id="s-v-l06-10"></a>
### Solution V-L06-10

**1,024** messages (from 0 to 1,023), because 10 bits give 2¹⁰ = 1,024 combinations. This is also the number behind the 1,024-based “kilo” (KiB) in the box in 6.3. If you got stuck, reread [4.5 in L04](L04_bit_byte_binario.md#l04_5).

<a id="s-v-l06-11"></a>
### Solution V-L06-11

**127.** 7 × 16 + 15 = 112 + 15 = 127. From binary: 7F = `0111` `1111` = `01111111` = 64 + 32 + 16 + 8 + 4 + 2 + 1 = 127. Reread [5.6 in L05](L05_esadecimale.md#l05_6).

<a id="s-v-l06-12"></a>
### Solution V-L06-12

**Beyond the LAN**, or at least on the segment that leads to the Internet. Printing, which stays inside the LAN, always works: the local network seems healthy. The video call, on the other hand, crosses the router, the provider's line, and the Internet. In this lesson you also saw a real example: a congested upload. Reread [3.7 in L03](L03_che_cos_e_una_rete.md#l03_7).

---

<a id="l06_k"></a>
## 6.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L06-01 | Mb and MB: what is the difference? | Mb = megabit; MB = megabyte = 8 megabits |
| K-L06-02 | How do you go from MB/s to Mbit/s? | Multiply by 8 |
| K-L06-03 | How much is 1 Gbit/s in Mbit/s? And in MB/s? | 1,000 Mbit/s; 125 MB/s |
| K-L06-04 | Speeds of Fast Ethernet and Gigabit Ethernet? | 100 Mbit/s; 1 Gbit/s |
| K-L06-05 | Bandwidth and latency: a one-line definition | Bandwidth: how many bits per second. Latency: how long a message takes |
| K-L06-06 | What does ping measure? | The round-trip time (RTT), a measure of latency |
| K-L06-07 | Formula for the transfer time? | Size in bits ÷ speed in bits/s (bytes × 8 first) |
| K-L06-08 | What sets the speed of a path? | The slowest segment (the bottleneck) |
| K-L06-09 | What does a “100/20” contract mean? | 100 Mbit/s download, 20 Mbit/s upload |

---

<a id="l06_f"></a>
## Lesson sources

- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*: Ethernet speeds and autonegotiation.
- *The International System of Units (SI)*, BIPM, 9th ed., 2019: decimal prefixes k, M, G, T. IEC 80000-13:2025: binary prefixes Ki, Mi, Gi.
- J. F. Kurose, K. W. Ross, *Computer Networking: A Top-Down Approach*, Pearson, 8th ed., 2021, section 1.4: delays, throughput, and bottlenecks.
- D. Borman et al., *TCP Extensions for High Performance*, RFC 7323, 2014.
- Cisco, official exam topics for 200-301 v2.0: objective 1.1.

The speeds and latencies in the examples are only indicative.

---

[← Lesson 5 · Hexadecimal](L05_esadecimale.md) · [Contents](../README.md#contents) · [Lesson 7 · Shared rules: protocols and layers →](L07_protocolli_e_livelli.md)
