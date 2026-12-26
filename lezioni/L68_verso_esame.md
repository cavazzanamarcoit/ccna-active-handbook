<a id="l68"></a>
# Lesson 68 · Getting ready for the exam

*Part X · Putting it all together*

| | |
| --- | --- |
| **Time** | About eight hours, spread over at least four different days: one hour for sections 68.1–68.5, two hours for each practice exam, and the rest for going over your answers. Do not do it all in one go. |
| **You need** | Your notebook, a pen, a blank sheet of paper for calculations, a clock, and two quiet half days. No calculator during the practice exams. |
| **Before this lesson** | All the lessons up to [L67](L67_documentazione.md#l67), especially the troubleshooting method in [L65](L65_troubleshooting.md#l65). If one part of the book is still weak for you, review it first: a practice exam measures what you know; it does not teach it from scratch. |
| **CCNA v2.0 exam** | All five domains and all 29 objectives in the official exam topics. |

**By the end of this lesson, you will be able to:**

1. say what is official about the exam, and what you need to check for yourself on Cisco's website;
2. read a question starting from what it asks, and rule out options for a reason;
3. take a 60-question practice exam under time limits and conditions similar to those of a real exam;
4. score your practice exam by domain and turn your mistakes into a review plan.

---

<a id="l68_1"></a>
## 68.1 Today's problem: knowing it, and being able to show it

You have configured VLANs, routed traffic between sites, read logs, and designed a network. If Marta asks you why a PC can't get online, you know where to start, and if you don't remember a command, you look it up.

On the exam, three things change. **Time** is limited. **The book** is not there. And the questions come **mixed together**: one about fiber, one about OSPF, one about a DNS record, with no chapter title to hint at the topic. Coping with this takes three skills that are different from knowing the material, and you train them separately. That is what this lesson is for: two complete practice exams, **A** and **B**, with explained solutions and a method for making good use of your mistakes.

<a id="l68_p"></a>
### Take a guess

<a id="p-l68-01"></a>
**Take a guess · P-L68-01** · *prediction*

You have finished a practice exam and have little time to review. Which questions should you start with?

- **A.** The ones you got wrong and had marked “guessing”.
- **B.** The ones you got wrong and had marked “sure”.
- **C.** The ones you got right and had marked “unsure”.
- **D.** All of them, in numerical order.

The answer comes in section 68.4.

<a id="l68_r"></a>
### What you need to know already

<a id="r-l68-01"></a>
**Quick check · R-L68-01**

Why is answering a question before you look at the solution worth more than rereading the chapter?

<details>
<summary>Feedback</summary>

Because **recalling** a piece of information from memory strengthens it and tells you whether it is really there. When you reread, the text feels familiar even if you could not repeat it. Reread [1.5 in L01](L01_come_usare_il_libro.md#l01_5).

</details>

<a id="r-l68-02"></a>
**Quick check · R-L68-02**

In your study log, what do you write next to each question besides your answer, and when?

<details>
<summary>Feedback</summary>

How **sure** you are: “sure”, “unsure”, or “guessing”. You write it **before** you see the solution: afterward, it will always seem to you that you knew it. Reread [1.7 in L01](L01_come_usare_il_libro.md#l01_7).

</details>

---

<a id="l68_2"></a>
## 68.2 What we know about the exam

You will hear many numbers about the exam: how many questions, what score you need to pass, how many simulation questions. Here you will find only what comes from Cisco sources, read on **December 20, 2026**. Everything else is marked as something to check: the rules change, and you have to go through the official website anyway before you register.

<a id="t-l68-01"></a>
**Table 68.1 · T-L68-01** · the official facts

| Item | What Cisco says | Where |
| --- | --- | --- |
| Name and code | *Implementing and Administering Cisco Solutions*, 200-301 CCNA v2.0 | exam topics |
| Length | **120 minutes** | exam topics |
| Content | five domains, with the weights in Table 68.3. The exam topics are “general guidelines”: related topics may also appear | exam topics |
| AI | you may be asked to **evaluate** output and recommendations from agentic AI and network assistants | exam topics |
| Question types | various formats, including **performance-based** questions (practical tasks), **multiple choice**, and **drag-and-drop** | certification page |
| Dates | last day of v1.1: February 2, 2027; first day of v2.0: **February 3, 2027** | certification page |
| Languages for v2.0 | English and Japanese | certification page |
| Price | 300 US dollars, or *Cisco Learning Credits* | certification page |
| Prerequisites | no earlier exam required | certification page |
| Registration | through the *Cisco Certification Tracker* portal; the exams are delivered by Pearson VUE | certification page |
| Identification | two signed forms of ID, one of them government-issued with a photo | exam policies |
| If you don't pass | you can try again after **five calendar days**, counted from the day after the exam | exam policies |
| Passing score | Cisco **does not publish it**, because it can change from one exam to another | exam policies |

**Check these on the official website before you register:**

- the **number of questions**: it does not appear on the official pages we read;
- whether, during the exam, you can **go back** to a question you have already confirmed;
- how **partly correct** answers are scored in questions with more than one correct option;
- taking the exam from home: whether it is available where you live, and under what rules;
- price, taxes, languages, and possible extra time: these can change.

> **Our practice exams are not the real exam.** They have **60 questions** because we decided so: that length lets us respect the domain weights and stay within two hours. It tells you nothing about the number of questions on the real exam. The questions, too, were written from this handbook, not taken from real exams: you will not find “the same question” on the exam, and you should not trust anyone who promises you that.

Exam questions tend to use the same phrases again and again, and a single word can decide the answer. If English is not your first language, these are worth learning well. Here are the ones you will see most often.

<a id="t-l68-02"></a>
**Table 68.2 · T-L68-02** · the wording of the questions

| Phrase | What it means | What to do |
| --- | --- | --- |
| *Refer to the exhibit* | look at the figure or the output | read the question **first**, then the output |
| *Which **two** …* / *Choose two* | pick exactly two | count your answers before you confirm |
| *most likely* | the most probable cause | more than one option is possible: look for the one that explains **all** the clues |
| *first* | the first thing to do | the order matters, not just whether the action is useful |
| *must* / *requirement* | something you cannot give up | rule out everything that breaks it, even if it works |
| *without* / *least* | something to avoid, or the minimum | a solution that works but does more than it should is wrong |
| *drag and drop* | match, or put in order | start with the pairs you are sure of |

<a id="q-l68-01"></a>
**Stop and try · Q-L68-01** · *single choice*

On a forum you read: “You pass the CCNA with 825 points”. How do you treat this information?

- **A.** It is official: lots of people write it.
- **B.** It is an opinion: Cisco does not publish the passing score.
- **C.** It is false: to pass, you have to answer everything.
- **D.** It is official, but it applies only to v2.0.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The number of people who repeat something does not make it a source.
- **B.** Correct. You cannot prepare “the minimum to pass”, because you don't know what it is: you can prepare the objectives.
- **C.** No official source says so.
- **D.** The policy applies to exams in general: scores can change from one exam to another and are not published.

Reread Table 68.1.

</details>

---

<a id="l68_3"></a>
## 68.3 How to read a question

Many mistakes come not from what you don't know, but from a question you only half read. Here is a five-step method. At first it slows you down; after twenty questions or so, it becomes automatic.

1. **Start from the end.** First read what is being asked (“What is the most likely cause?”, “Which two commands…?”). Then, when you read the scenario, you know what you are looking for.
2. **Underline the constraints.** Words such as *only*, *without*, *the minimum*, *must stay in service*, and *regardless of* are enough to eliminate one or two options.
3. **Read the scenario or the output with a purpose.** In the output of a `show` command, look first at the lines that relate to the question. The others are often there only because they would be there in real life.
4. **Answer on your own before you look at the options.** Half a sentence is enough: “the return path is missing”, “the /26 ends at .63”. Then look for the option that says the same thing.
5. **Rule out options for a reason.** For every option you exclude, you must be able to say **why** it is wrong. If you can't, you haven't ruled it out: you just didn't like it.

**Different types, different techniques:**

- **Multiple choice.** Treat each option as a separate true-or-false question. At the end, count: did they ask for two or three?
- **Matching.** Start with the pairs you are certain of: that leaves fewer choices for the doubtful ones.
- **Put in order.** Find the first and the last, then ask yourself for each step: “What must already have happened?”
- **Calculation.** Write the steps on paper. Then do a quick check of the result: is the network a multiple of the block size? Is the host between the network address and the broadcast address?
- **Output.** Look for the line you did **not** expect. If everything is normal, “it is normal” can be the answer too.
- **Complete the configuration.** Look at the **prompt**: it tells you which mode you are in, and so which commands are possible.

<a id="es-l68-01"></a>
**Worked example · ES-L68-01** · one question, five steps

> A PC has the address `10.9.4.140/26` and the gateway `10.9.4.129`. It reaches the server `10.9.4.190`, but not `10.9.4.200`, which is on, responds to the PCs on **its own** network, and is on another network of the same router. From the PC, the ping to the gateway works. What is the most likely cause?
>
> Options: the PC's gateway is outside its network; the server `.200` does not have a correct gateway; the PC's mask is wrong; the router has no route to the network of `.200`.

1. **What is asked:** the **most likely** cause. I have to explain all the clues.
2. **The constraints:** `.200` is on, it talks to its neighbors, and it is on a network connected to the **same** router.
3. **The data:** /26, so blocks of 64: the PC is in `.128`–`.191`. `.190` is a neighbor; `.200` is in the block `.192`–`.255`, so the PC needs the router to reach it.
4. **My answer:** think of the outbound path and the return path. The PC gets to the gateway. The router knows both networks, because they are connected to it. If `.200` talks to its neighbors but not to the outside, the suspect is its **gateway**.
5. **Ruling out for a reason:** the PC's gateway, `.129`, is in the right block and responds. The mask places all three addresses correctly. A directly connected network does not need a route written by hand. What is left: the server `.200` does not have a correct gateway.

**The reasoning in brief:** first ask **who** can communicate and who can't, then look for the option that explains the whole list.

<a id="q-l68-02"></a>
**Stop and try · Q-L68-02** · *single choice*

A question says: “You must prevent passwords from being intercepted **without** replacing the devices and **without** interrupting the service”. Two options work, but one requires a restart of all the switches. What do you do?

- **A.** Choose the one with the restart, if it protects more.
- **B.** Mark both of them.
- **C.** Choose the one without the restart.
- **D.** Choose the one that contains the longest command.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** “Protects more” is not a criterion in the question. “Without interrupting the service” is.
- **B.** If the question is single choice, one of the two breaks a constraint: find it.
- **C.** Correct: the constraint decides between two solutions that work.
- **D.** The length of an option tells you nothing about whether it is correct.

Reread step 2 in this section.

</details>

---

<a id="l68_4"></a>
## 68.4 Training with a practice exam

A practice exam done in pieces, with your phone next to you and the solutions open, does not measure much. These are the conditions we recommend.

**The time.** Give yourself **120 minutes**, the length of the real exam. With our 60 questions, that is two minutes each on average. Theory questions take less than a minute; calculations, output, and configurations take three or four. Don't look at the clock after every question: three checks are enough.

<a id="t-l68-04"></a>
**Table 68.4 · T-L68-04** · the three clock checks

| After question… | You should be within… | If you are behind |
| --- | --- | --- |
| 15 | 30 minutes | you are reading the output from top to bottom: go back to the method in 68.3 |
| 30 | 60 minutes | set a limit of 4 minutes for the long questions |
| 45 | 90 minutes | answer, note how sure you are, and move on |

**The conditions.** A quiet room, your phone far away, a blank sheet of paper, and a pen. No book, no terminal, no calculator: you do subnetting calculations by hand. One sitting, with no long breaks.

**Don't go back.** We have no official source that says whether you can return to a confirmed question on the exam. Train for the stricter condition: decide, write, move on. If it turns out that you can go back, so much the better.

**Always answer.** In a practice exam like this, an answer you give after ruling out two options out of four is worth more than a blank space, above all to you: it shows you how far you got. But mark it as “unsure” or “guessing”.

**How sure you are.** Next to each answer write **S** (sure), **U** (unsure), or **G** (guessing) before you look at the solutions. When you check your answers, how sure you were and whether you were right, taken together, tell you what to do.

<a id="f-l68-01"></a>
**Figure 68.1**

![Grid with the result of the answer in the rows and how sure you were in the columns. Review starts with the wrong answers you were sure of, then the wrong answers you were unsure of, then the right answers you were unsure of.](../figure/L68/F-L68-01.svg)

Result against how sure you were: four boxes, four different actions.

Here is the answer to **P-L68-01**: it is **B**. A wrong answer you were sure of reveals a **wrong idea**, which will silently go on causing mistakes: no doubt will ever push you to check it. The wrong answers you were “guessing” (**A**) come right after: you already knew that you didn't know. The right answers you were unsure of (**C**) come third. Going in numerical order (**D**) spends your best time on the questions that happen to come first, not on the most useful ones.

**The mistake log.** For every question you got wrong or were unsure of, write one line, not a summary.

<a id="t-l68-05"></a>
**Table 68.5 · T-L68-05** · a page from the mistake log (invented example: the numbers do not match the questions in our practice exams)

| Question | Result and how sure | What I thought | What I missed | Type | Reread | Redone on |
| --- | --- | --- | --- | --- | --- | --- |
| A, 12 | ✗ S | “The static route always wins” | you look at the prefix length first | concept | 34.4 | Mar 3 ✓ |
| A, 27 | ✗ U | I wrote the mask in the ACL | the wildcard mask is the complement | calculation | 55.3 | Mar 3 ✗ → Mar 10 ✓ |
| A, 41 | ✗ S | I marked two answers | they asked for three | reading | 68.3 | — |

The **Type** column is the most useful. Use four words: **concept** (I didn't know it, or I had it wrong), **calculation**, **reading** (I misread the question or the output), **time** (I didn't get to it). You fix concept mistakes by studying; you fix reading and time mistakes only by practicing more.

<a id="cg-l68-01"></a>
**Guided case · CG-L68-01** · halfway through

You are at question 30, and 72 minutes have passed. Fill in the blanks.

1. The check in T-L68-04 said **____** minutes: you are **____** minutes behind.
2. You have **____** minutes left for 30 questions, that is, about **____** minutes each.
3. Question 31 asks for subnetting with four networks. You give it **____** minutes at most, then you write your best answer and move on.

<details>
<summary>Feedback</summary>

1. **60**; **12** minutes behind.
2. 120 − 72 = **48** minutes; 48 ÷ 30 = **1.6** minutes, that is, about a minute and a half.
3. **4**, the limit in the table. You are not losing much: it is one question out of sixty, and another twenty-nine are waiting for you.

</details>

<a id="ct-l68-01"></a>
**Your turn · CT-L68-01** · three sets of mistakes, three remedies

*Invented case.* After a practice exam, three people each have 38 correct answers out of 60. Their mistake logs say:

- **Nadia:** 22 mistakes, almost all of them *concept* mistakes, 10 of them in domain 3;
- **Omar:** 22 mistakes, 14 of them *time* mistakes: the last questions are blank;
- **Livia:** 22 mistakes spread over all the domains, 12 of them *reading* mistakes.

What do you recommend to each of them for the following week?

<details>
<summary>Solution</summary>

- **Nadia** studies **routing**: she rereads the lessons for domain 3 and redoes the exercises before she takes practice exam B. Another practice exam right away would only measure the same gap.
- **Omar** knows more than his score shows. He works on his **pace**: blocks of 15 questions in 30 minutes, with the 4-minute limit for the longest ones.
- **Livia** knows the topics but reads too fast. She goes back to the 12 questions she misread and, for each one, writes down **what is asked** and the **constraints** before she answers.

**The point:** the same score, three different remedies. That is why the total on its own is not much use.

</details>

<a id="a-l68-01"></a>
**Activity · A-L68-01** · plan the two practice exams

1. Choose **two dates** for the practice exams, one or two weeks apart. In between, check your answers to practice exam A and review.
2. In your notebook, prepare a table with six columns (number, answer, how sure, result, type of mistake, domain) and 60 rows for each practice exam.
3. Take **practice exam A** (68.6) in one sitting. Do not open section 68.8.
4. Check your answers the same day or the day after, with 68.8 and then with 68.10.
5. Review for a week or two, then take **practice exam B** (68.7) under the same conditions.

<details>
<summary>What to expect</summary>

The first time, it is normal to reach the last fifteen questions tired, and to discover reading mistakes you would not have made with a fresh mind: that is exactly what the practice exam is meant to show you. Don't take practice exam B the day after A: it would measure how well you remember the solutions, not what you know.

</details>

> **Break.** Stop here. Practice exam A takes two full hours and a rested mind: do it another time, not now.

---

<a id="l68_5"></a>
## 68.5 How the two practice exams are built

The two practice exams have the same structure. The questions are divided among the domains according to the **official weights** in the exam topics, and each practice exam covers all **29 objectives**, each one at least once.

<a id="t-l68-03"></a>
**Table 68.3 · T-L68-03** · how the 60 questions of each practice exam are divided

| Domain | Official weight | Calculation | Questions | Objectives covered |
| --- | --- | --- | --- | --- |
| 1 · Network Infrastructure and Connectivity | 25% | 60 × 0.25 | 15 | 7 out of 7 (1.1–1.7) |
| 2 · Switching and Network Access | 25% | 60 × 0.25 | 15 | 5 out of 5 (2.1–2.5) |
| 3 · IP Routing | 20% | 60 × 0.20 | 12 | 4 out of 4 (3.1–3.4) |
| 4 · Network Services and Security | 20% | 60 × 0.20 | 12 | 7 out of 7 (4.1–4.7) |
| 5 · AI, and Network Operations and Management | 10% | 60 × 0.10 | 6 | 6 out of 6 (5.1–5.6) |
| **Total** | **100%** | | **60** | **29 out of 29** |

The questions from the various domains are **mixed**, as on an exam: the heading tells you only the type of question, not the topic. You will find out which objective each one belongs to in the solutions and in Table 68.8.

<a id="t-l68-06"></a>
**Table 68.6 · T-L68-06** · the question types

| Type | Practice exam A | Practice exam B |
| --- | --- | --- |
| single choice | 41 | 34 |
| multiple choice (“choose two” or “choose three”) | 8 | 10 |
| matching | 3 | 3 |
| put in order | 1 | 2 |
| calculation | 3 | 5 |
| complete the configuration | 4 | 6 |
| *questions of any type with an output, a configuration, or a capture to read* | 35 | 31 |

**The rules:**

- where it says “choose two” or “choose three”, your answer counts only if **all** of it is right. This is our own rule: strict, and easy to apply;
- the same goes for matching and put-in-order questions: one point if everything is in the right place, zero otherwise;
- in the questions where you complete a configuration, the abbreviations IOS accepts are fine, as long as they are not ambiguous;
- output is shortened with `…`. You don't need what is missing to answer.

**The networks in the practice exams.** They are not the garage's: you already know the names and addresses there, and a bit of memory would help you. Here you will find eight new, invented organizations. Practice exam A: *Meridiana Theater*, *Brezza Shipyard*, *Tramontana Brewery*, and *Valdorsa Observatory*. Practice exam B: *Ardesia Museum*, *Collinverde Nurseries*, *Quarzo Print Shop*, and *Altacresta Cable Cars*. Every question stands on its own: even when a name comes back, you don't need the data from an earlier question.

---

<a id="l68_v"></a>
<a id="l68_6"></a>
## 68.6 Practice exam A

**60 questions, 120 minutes.** Before you start: notebook ready, phone far away, clock in view. For each question, write your answer and how sure you are (S, U, G). The solutions are in section 68.8: do not open it until you have finished.

<a id="v-l68-01"></a>
### V-L68-01 · single choice

*Brezza Shipyard.* Four OSPF routers are connected to the same switch, with the default network type. Right now:

| Router | Priority | Router ID | Role |
| --- | --- | --- | --- |
| R1 | 1 | 10.0.0.1 | DROTHER |
| R2 | 1 | 10.0.0.9 | DR |
| R4 | 1 | 10.0.0.5 | BDR |
| R5 | 100 | 10.0.0.2 | DROTHER, turned on last |

R2 goes down. When everything has settled, which routers are the DR and the BDR?

- **A.** DR R5, BDR R4
- **B.** DR R4, BDR R5
- **C.** DR R4, BDR R1
- **D.** DR R5, BDR R1

<a id="v-l68-02"></a>
### V-L68-02 · calculation

*Tramontana Brewery.* A switch has a PoE budget of 370 W and reserves power by class: 7 W for class 2, 15.4 W for class 3, 30 W for class 4. It already has 24 class 2 phones and 5 class 4 access points connected. How many class 3 cameras can you add, at most? How many watts are left?

<a id="v-l68-03"></a>
### V-L68-03 · read an output, single choice

*Brezza Shipyard.* The routing table of `R-BREZZA` contains these lines, among others:

```
S*    0.0.0.0/0 [1/0] via 10.44.255.2
O     10.60.0.0/16 [110/20] via 10.44.255.6, 02:14:08, GigabitEthernet0/0/2
S     10.60.16.0/21 [1/0] via 10.44.255.10
O     10.60.18.0/26 [110/30] via 10.44.255.14, 02:14:08, GigabitEthernet0/1/0
O     10.60.18.64/28 [110/40] via 10.44.255.18, 02:14:08, GigabitEthernet0/1/1
```

Which next hop does a packet for `10.60.18.77` go to?

- **A.** `10.44.255.6`
- **B.** `10.44.255.10`
- **C.** `10.44.255.14`
- **D.** `10.44.255.18`

<a id="v-l68-04"></a>
### V-L68-04 · read an output, single choice

*Tramontana Brewery.* You have just configured router-on-a-stick. No PC can reach its gateway. There is nothing wrong with the switch.

```
R-TRAMONTANA# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.0.2.10      YES manual up                    up
GigabitEthernet0/0/1   unassigned      YES unset  administratively down down
Gi0/0/1.20             172.28.20.1     YES manual administratively down down
Gi0/0/1.30             172.28.30.1     YES manual administratively down down
```

What is the smallest change that fixes the problem?

- **A.** `ip routing` in global configuration mode
- **B.** An IP address on `GigabitEthernet0/0/1`
- **C.** `no shutdown` on each subinterface
- **D.** `no shutdown` on `GigabitEthernet0/0/1`

<a id="v-l68-05"></a>
### V-L68-05 · complete the configuration

*Brezza Shipyard.* Logins to `SW-CRANE` must be checked by the RADIUS server `10.44.99.30`; if the server **does not respond**, the local users, which already exist, must be used. Fill in the blanks.

```
SW-CRANE(config)# aaa new-model
SW-CRANE(config)# [1] RAD-BREZZA
SW-CRANE(config-radius-server)# address ipv4 10.44.99.30 auth-port 1812 acct-port 1813
SW-CRANE(config-radius-server)# key Example-Only-Lab-7
SW-CRANE(config-radius-server)# exit
SW-CRANE(config)# aaa group server radius GR-MGMT
SW-CRANE(config-sg-radius)# server name RAD-BREZZA
SW-CRANE(config-sg-radius)# exit
SW-CRANE(config)# aaa authentication login default group [2] [3]
```

<a id="v-l68-06"></a>
### V-L68-06 · read an output, single choice

*Meridiana Theater.* The web server `10.44.60.15` must be reachable from the Internet at the address `203.0.113.18`, and the provider delivers traffic for that address to the theater's router. From outside, the server does not respond; from the internal network, at its private address, it does.

```
R-MERIDIANA# show running-config
…
interface GigabitEthernet0/0/0
 description to the provider
 ip address 203.0.113.17 255.255.255.248
 ip nat inside
!
interface GigabitEthernet0/0/1
 description to the server
 ip address 10.44.60.1 255.255.255.0
 ip nat inside
!
ip nat inside source static 10.44.60.15 203.0.113.18
```

What do you correct?

- **A.** The static rule: `overload` is missing.
- **B.** The interface to the provider: it must be `ip nat outside`.
- **C.** The static rule: the addresses are in the wrong order.
- **D.** The interface to the server: it must be `ip nat outside`.

<a id="v-l68-07"></a>
### V-L68-07 · read an output, single choice

*Meridiana Theater.* Two routers connected by a cable do not become neighbors. The ping between them works.

```
R-MERIDIANA# show ip ospf interface GigabitEthernet0/0/0
GigabitEthernet0/0/0 is up, line protocol is up
  Internet Address 10.44.255.1/30, Area 0, Attached via Network Statement
  Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 1
  …
  Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5

R-TESTS# show ip ospf interface GigabitEthernet0/0/0
GigabitEthernet0/0/0 is up, line protocol is up
  Internet Address 10.44.255.2/29, Area 0, Attached via Network Statement
  Process ID 7, Router ID 2.2.2.2, Network Type BROADCAST, Cost: 10
  …
  Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5
```

Which difference prevents the adjacency?

- **A.** The mask, /30 and /29
- **B.** The router ID, 1.1.1.1 and 2.2.2.2
- **C.** The cost, 1 and 10
- **D.** The process ID, 1 and 7

<a id="v-l68-08"></a>
### V-L68-08 · read an output, choose three

*Meridiana Theater.* On a switch you read:

```
SW-FOYER# show spanning-tree vlan 20

VLAN0020
  Spanning tree enabled protocol rstp
  Root ID    Priority    24596
             Address     0c75.bd11.4a00
             Cost        4
             Port        1 (GigabitEthernet1/0/1)
             …
  Bridge ID  Priority    32788  (priority 32768 sys-id-ext 20)
             Address     0c75.bd2f.9100
             …
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi1/0/1             Root FWD 4         128.1    P2p
Gi1/0/2             Altn BLK 4         128.2    P2p
Gi1/0/7             Desg FWD 4         128.7    P2p Edge
```

Which three statements are true?

- **A.** Gi1/0/2 can take over from Gi1/0/1 if that port goes down.
- **B.** The switch treats Gi1/0/7 as an edge port.
- **C.** On the root bridge, the priority is set to 24576.
- **D.** Gi1/0/2 is in an error state and must be re-enabled by hand.
- **E.** `SW-FOYER` is the root bridge for VLAN 20.

<a id="v-l68-09"></a>
### V-L68-09 · complete the configuration

*Brezza Shipyard.* The remote access lines of `R-BREZZA` must be reachable only from the management network `10.44.99.0/27`. Fill in the blanks.

```
R-BREZZA(config)# ip access-list [1] MGMT-ONLY
R-BREZZA(config-std-nacl)# permit 10.44.99.0 [2]
R-BREZZA(config-std-nacl)# exit
R-BREZZA(config)# line vty 0 4
R-BREZZA(config-line)# [3] MGMT-ONLY in
```

<a id="v-l68-10"></a>
### V-L68-10 · read an output, single choice

*Brezza Shipyard.* You run a playbook that adds the syslog server to three switches:

```
PLAY RECAP *********************************************************************
SW-DOCK       : ok=1    changed=1    unreachable=0    failed=0    …
SW-CRANE      : ok=1    changed=0    unreachable=0    failed=0    …
SW-HANGAR     : ok=0    changed=0    unreachable=1    failed=0    …
```

The playbook has a single task, which uses `cisco.ios.ios_config`. Which reading is right?

- **A.** The server must be added by hand on `SW-CRANE` and `SW-HANGAR`.
- **B.** `SW-CRANE` already had the line; `SW-HANGAR` could not be reached.
- **C.** `SW-HANGAR` received the line but did not save it.
- **D.** `SW-CRANE` rejected the command.

<a id="v-l68-11"></a>
### V-L68-11 · read an output, single choice

*Brezza Shipyard.* Since this morning, the `Brezza-Offices` Wi-Fi network has accepted only **WPA3-Personal**, with the same password as before. All the laptops are up to date and compatible, and all but one have reconnected. On that one you read:

```
C:\Users\paolo>netsh wlan show profile name="Brezza-Offices"
…
Security settings
-----------------
    Authentication         : WPA2-Personal
    Cipher                 : CCMP
    Security key           : Present
…
```

The laptop sees the network, with an excellent signal, but does not connect. What do you do?

- **A.** You forget the network on the laptop and reconnect.
- **B.** You move the laptop next to the access point.
- **C.** You set the network back to WPA2-Personal.
- **D.** You run `ipconfig /renew`.

<a id="v-l68-12"></a>
### V-L68-12 · read an output, single choice

*Brezza Shipyard.* The dock PCs (`10.44.20.0/24`) cannot reach the server `10.50.1.10` at the mountain site. Their gateway is `R-BREZZA`: `10.44.20.1` on G0/0/1 facing the dock, `10.44.255.9/30` facing the mountain site.

```
R-BREZZA# ping 10.50.1.10
…
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 8/9/12 ms
R-BREZZA# ping 10.50.1.10 source GigabitEthernet0/0/1
…
Packet sent with a source address of 10.44.20.1
.....
Success rate is 0 percent (0/5)
```

There are no ACLs along the path. What is the most likely cause?

- **A.** `R-BREZZA` has no route to `10.50.1.0`.
- **B.** The mountain site has no return route.
- **C.** Interface G0/0/1 is down.
- **D.** The server has the wrong gateway.

<a id="v-l68-13"></a>
### V-L68-13 · read an output, single choice

*Meridiana Theater.* The theater's network documentation says:

| Port on `SW-TOWER` | Neighboring device | Neighbor's port |
| --- | --- | --- |
| Gi1/0/1 | `SW-FOYER` | Gi1/0/24 |
| Gi1/0/2 | `SW-STAGE` | Gi1/0/24 |
| Gi1/0/3 | `R-MERIDIANA` | Gi0/0/1 |

On the switch you read:

```
SW-TOWER# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-STAGE         Gig 1/0/1         141              S I   C9200L-24 Gig 1/0/24
SW-FOYER         Gig 1/0/2         166              S I   C9200L-24 Gig 1/0/24
R-MERIDIANA      Gig 1/0/3         128            R S I   ISR4331/K Gig 0/0/1
```

What do you correct in the documentation?

- **A.** The local ports to `SW-FOYER` and `SW-STAGE`, which are swapped.
- **B.** The router's port: it is `Gig 1/0/3`, not `Gi0/0/1`.
- **C.** Nothing: apart from the order of the lines, everything matches.
- **D.** The `Gi1/0/24` ports of the two neighbors, which cannot be the same.

<a id="v-l68-14"></a>
### V-L68-14 · matching

*Various cases.* Match each description to the management approach.

| Description | Approach |
| --- | --- |
| 1. The technician logs in to one switch at a time over SSH | a. controller-based |
| 2. Every night a script collects the software versions from 200 switches | b. cloud-based |
| 3. The devices in the stores connect on their own to the vendor's web dashboard | c. infrastructure as code |
| 4. The desired state of the network is kept in versioned files, and every change goes through a review | d. device-based |
| 5. A system at the main site applies the same policies to all the switches through APIs | e. automation-based |

<a id="v-l68-15"></a>
### V-L68-15 · multiple choice, choose three

*Meridiana Theater.* A virtualization host with a single cable runs VMs in VLANs 20 and 60; its management interface is in VLAN 99. The vSwitch adds the tags for all three VLANs. Which three commands do you need on the switch port, so that it carries only those VLANs and starts forwarding as soon as the host is turned on?

- **A.** `switchport voice vlan 60`
- **B.** `switchport access vlan 20`
- **C.** `switchport mode trunk`
- **D.** `switchport trunk allowed vlan 20,60,99`
- **E.** `spanning-tree portfast trunk`

<a id="v-l68-16"></a>
### V-L68-16 · complete the configuration

*Brezza Shipyard.* Complete the OSPF configuration of `R-HANGAR`. Requirements: router ID `3.3.3.3`; the `network` command must match **exactly** the LAN's network (G0/0/1 has the address `10.44.16.1/22`); the LAN must be advertised, but the router must not send Hello packets out of G0/0/1.

```
R-HANGAR(config)# router ospf 1
R-HANGAR(config-router)# [1]
R-HANGAR(config-router)# network 10.44.16.0 [2] area 0
R-HANGAR(config-router)# [3]
```

<a id="v-l68-17"></a>
### V-L68-17 · put in order

*Meridiana Theater.* The DHCP server is on another network, and the router acts as a relay. Put in order what happens when a PC at the box office is turned on, up to the first offer.

- **A.** The router delivers the Offer on the box office network.
- **B.** The router writes its own address on the box office network in the *giaddr* field.
- **C.** The server chooses the pool based on the *giaddr*.
- **D.** The server sends the Offer to the router.
- **E.** The PC sends a broadcast Discover.
- **F.** The router sends the message to the server as unicast.

<a id="v-l68-18"></a>
### V-L68-18 · read an output, single choice

*Brezza Shipyard.* The mountain site's LAN goes from `10.61.0.0` to `10.61.3.255`. A colleague tries to write the route to it:

```
R-BREZZA(config)# ip route 10.61.2.0 255.255.252.0 10.44.255.10
%Inconsistent address and mask
```

Which command is right?

- **A.** `ip route 10.61.0.0 0.0.3.255 10.44.255.10`
- **B.** `ip route 10.61.2.0 255.255.255.0 10.44.255.10`
- **C.** `ip route 10.61.0.0 255.255.255.0 10.44.255.10`
- **D.** `ip route 10.61.0.0 255.255.252.0 10.44.255.10`

<a id="v-l68-19"></a>
### V-L68-19 · read an output, single choice

*Brezza Shipyard.* Since today, tablets that connect for the first time to the dock's Wi-Fi, which is a separate network, get `169.254.x.x`; the ones already in use keep working. The DHCP server is the router, and its configuration has not changed.

```
R-BREZZA# show running-config | section dhcp
ip dhcp excluded-address 10.44.24.1 10.44.24.6
ip dhcp pool DOCK
 network 10.44.24.0 255.255.255.224
 default-router 10.44.24.1
 lease 8
R-BREZZA# show ip dhcp pool DOCK
Pool DOCK :
 …
 Total addresses                : 30
 Leased addresses               : 24
 …
```

What is the cause?

- **A.** The pool has run out of addresses.
- **B.** There are still 6 free addresses, but the lease is too long for the router to hand them out.
- **C.** The pool's gateway is among the excluded addresses.
- **D.** `ip helper-address` is missing on the interface.

<a id="v-l68-20"></a>
### V-L68-20 · single choice

*Tramontana Brewery.* The access point in the taproom uses channel 6 at 2.4 GHz, 20 MHz wide. Where the customers sit, you measure the other networks:

| Network | Channel | Signal |
| --- | --- | --- |
| Café next door | 8 | −56 dBm |
| Brewery, storeroom | 11 | −84 dBm |
| Brewery, office | 1 | −85 dBm |

Browsing is slow at busy times. What is the best move, staying at 2.4 GHz?

- **A.** Switch to channel 1.
- **B.** Stay on channel 6 and widen the channel to 40 MHz.
- **C.** Switch to channel 11.
- **D.** Switch to channel 8, like the café.

<a id="v-l68-21"></a>
### V-L68-21 · single choice

*Valdorsa Observatory.* `R-VALDORSA` knows the network `172.28.8.0/22` from three sources: RIP with metric 3; OSPF with metric 30; a static route configured with distance 115. Which line appears in the routing table?

- **A.** `R 172.28.8.0 [120/3]`
- **B.** `S 172.28.8.0 [115/0]`
- **C.** All three, with the traffic shared among them
- **D.** `O 172.28.8.0 [110/30]`

<a id="v-l68-22"></a>
### V-L68-22 · multiple choice, choose three

*Tramontana Brewery.* From an old list, you must keep only the addresses that are **private according to RFC 1918**, to use on the new LAN. Which three do you keep?

- **A.** `172.31.4.9`
- **B.** `192.168.200.3`
- **C.** `172.32.0.5`
- **D.** `10.255.0.1`
- **E.** `100.64.10.2`

<a id="v-l68-23"></a>
### V-L68-23 · read an output, single choice

*Brezza Shipyard.* On the syslog server you find a message, shown here on two lines:

```
Nov 14 2027 03:12:44.871 CET: %SEC_LOGIN-4-LOGIN_FAILED: Login failed [user: admin] [Source: 10.44.30.77]
 [localport: 22] [Reason: Login Authentication Failed] at 03:12:44 CET Sun Nov 14 2027
```

Which reading is correct?

- **A.** Facility `LOGIN_FAILED`, severity 4 (*warnings*): the user `admin` has been deleted.
- **B.** Facility `SEC_LOGIN`, severity 4 (*warnings*): a failed SSH login from `10.44.30.77`.
- **C.** Facility `SEC_LOGIN`, severity 4 (*errors*): the SSH service is not working.
- **D.** Facility `SEC_LOGIN`, severity 22: a login from port 22 of the switch.

<a id="v-l68-24"></a>
### V-L68-24 · read an output, single choice

*Meridiana Theater.* On the Linux laptop in the control room, the internal website does not open. You collect:

```
anna@control:~$ ip route
default via 10.44.8.1 dev wlp3s0 proto dhcp metric 600
10.44.8.0/24 dev wlp3s0 proto kernel scope link src 10.44.8.37 metric 600
anna@control:~$ resolvectl status wlp3s0
  …
  Current DNS Server: 10.44.9.53
anna@control:~$ ping -c 2 10.44.60.15
…
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
anna@control:~$ dig www.meridiana.example @10.44.9.53
;; communications error to 10.44.9.53#53: timed out
…
;; no servers could be reached
```

`10.44.60.15` is the website's server, on another network. Where does the chain break?

- **A.** At DNS: the server `10.44.9.53` does not respond.
- **B.** At the web server: the service is stopped.
- **C.** At the gateway: the laptop cannot get out of its own network.
- **D.** At the address: DHCP did not respond.

<a id="v-l68-25"></a>
### V-L68-25 · read an output, single choice

*Brezza Shipyard.* Two sheds are connected by 6 km of single-mode fiber with two identical 10GBASE-LR modules. The link goes down several times a day. The module at the far end transmits at −2.3 dBm. For receiving, the data sheet gives a minimum of −14.4 dBm and a maximum of +0.5 dBm. On `SW-DOCK` you read:

```
SW-DOCK# show interfaces TenGigabitEthernet1/1/1 transceiver
…
                                 Optical   Optical
           Temperature  Voltage  Tx Power  Rx Power
Port       (Celsius)    (Volts)  (dBm)     (dBm)
---------  -----------  -------  --------  --------
Te1/1/1      34.2       3.29      -2.1     -19.8
```

What do you conclude?

- **A.** Too much light is lost along the fiber run.
- **B.** The laser in `SW-DOCK` is faulty.
- **C.** The two modules use different wavelengths.
- **D.** The received light is too strong and overloads the module.

<a id="v-l68-26"></a>
### V-L68-26 · single choice

*Brezza Shipyard.* When a switch's uplink goes down, the monitoring system must know at once, without waiting for the next poll, and the agent must get a **confirmation** that the alert has arrived. Which SNMP operation do you use?

- **A.** Set
- **B.** GetBulk
- **C.** Inform
- **D.** Trap

<a id="v-l68-27"></a>
### V-L68-27 · read an output, single choice

*Meridiana Theater.* You have enabled DHCP snooping on `SW-FOYER`. The server is beyond the uplink `Gi1/0/24`, and since you enabled snooping, no PC in VLAN 20 has received an address.

```
SW-FOYER# show ip dhcp snooping
Switch DHCP snooping is enabled
…
DHCP snooping is operational on following VLANs:
20
…
Insertion of option 82 is disabled
…
Interface                  Trusted    Allow option    Rate limit (pps)
-----------------------    -------    ------------    ----------------
GigabitEthernet1/0/5       yes        yes             unlimited
```

There is a PC on `Gi1/0/5`. What do you correct?

- **A.** You raise the message limit on `Gi1/0/24`.
- **B.** You turn the insertion of option 82 back on.
- **C.** You move the trust from `Gi1/0/5` to `Gi1/0/24`.
- **D.** You add VLAN 1 to snooping.

<a id="v-l68-28"></a>
### V-L68-28 · calculation

*Meridiana Theater.* A server in the control room has the address `172.20.93.201/21`. Write: (a) the network address; (b) the broadcast address; (c) how many hosts the network can hold.

<a id="v-l68-29"></a>
### V-L68-29 · read an output, choose three

*Tramontana Brewery.* On one of the site's two routers you read:

```
R-TRA2# show vrrp brief
Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
Gi0/0/1            12  100 3609       Y  Backup  172.28.20.2     172.28.20.1
```

Which three statements are true?

- **A.** The PCs' traffic to the Internet now goes through `R-TRA2`.
- **B.** The router `172.28.20.2` is the one that forwards the traffic.
- **C.** If the master comes back after a failure, it stays the backup forever.
- **D.** The group's virtual MAC address is `0000.5e00.010c`.
- **E.** The PCs on the network use `172.28.20.1` as their gateway.

<a id="v-l68-30"></a>
### V-L68-30 · read an output, single choice

*Meridiana Theater.* You want to use a port on the multilayer switch `SW-TOWER` as a direct Layer 3 link to the router. You type:

```
SW-TOWER(config)# interface GigabitEthernet1/0/24
SW-TOWER(config-if)# ip address 10.44.255.1 255.255.255.252
% IP addresses may not be configured on L2 links.
```

Which command was missing before `ip address`?

- **A.** `switchport mode trunk`, on the interface
- **B.** `no switchport`, on the interface
- **C.** `ip routing`, in global configuration
- **D.** `interface vlan 24`, in global configuration

<a id="v-l68-31"></a>
### V-L68-31 · read an output, single choice

*Brezza Shipyard.* From a PC on the dock, an external website does not open:

```
C:\>tracert -d 203.0.113.80
…
  1    <1 ms    <1 ms    <1 ms  10.44.20.1
  2     1 ms     1 ms     1 ms  10.44.255.2
  3     1 ms     1 ms     1 ms  10.44.255.1
  4     2 ms     2 ms     2 ms  10.44.255.2
  5     2 ms     2 ms     2 ms  10.44.255.1
  …
```

`10.44.255.1` and `10.44.255.2` are the two ends of the link between `R-BREZZA` and `R-EDGE`. What has happened?

- **A.** The packet follows two paths with the same cost.
- **B.** The two routers keep sending the packet back to each other.
- **C.** The server `203.0.113.80` filters ICMP.
- **D.** The PC has the wrong gateway.

<a id="v-l68-32"></a>
### V-L68-32 · read an output, choose two

*Valdorsa Observatory.* You read:

```
R-DOME# show ipv6 ospf neighbor

            OSPFv3 Router with ID (3.3.3.3) (Process ID 1)

Neighbor ID     Pri   State           Dead Time   Interface ID    Interface
1.1.1.1           0   FULL/  -        00:00:34    7               GigabitEthernet0/0/0
```

Which two statements are true?

- **A.** `1.1.1.1` is the IPv4 address of the neighbor's interface.
- **B.** The interface is of the point-to-point type.
- **C.** The dash means that the DR election is still in progress.
- **D.** The two routers have synchronized their databases.
- **E.** `R-DOME` is a DROTHER.

<a id="v-l68-33"></a>
### V-L68-33 · single choice

*Meridiana Theater.* At the box office, an IP phone is connected to port `Gi1/0/8`, with a PC plugged in behind it. The PC is in VLAN 20, and the phone is in VLAN 70 with tagged frames. Which configuration is right?

- **A.** `switchport mode access` · `switchport access vlan 20` · `switchport trunk allowed vlan 20,70`
- **B.** `switchport mode access` · `switchport access vlan 20` · `switchport access vlan 70`
- **C.** `switchport mode access` · `switchport access vlan 20` · `switchport voice vlan 70`
- **D.** `switchport mode access` · `switchport access vlan 70` · `switchport voice vlan 20`

<a id="v-l68-34"></a>
### V-L68-34 · single choice

*Meridiana Theater.* An extended ACL is blocking too much traffic. You want help from a **public** AI service. Which prompt do you choose?

- **A.** “Act as an ACL expert. I am sending you only the theater's name, the public addresses, and the enable password, so you can connect and fix it yourself.”
- **B.** “My ACL does not work. Why?”
- **C.** “Act as a network expert. I am pasting the whole running-config of R-MERIDIANA, with users and keys: find the mistake in the ACL and answer with a list.”
- **D.** “Act as a Cisco IOS ACL expert. The addresses in these 6 lines have been replaced. The clients must use only HTTPS and DNS: tell me which line blocks them and why, in a line–effect table. If any information is missing, ask for it.”

<a id="v-l68-35"></a>
### V-L68-35 · complete the configuration

*Meridiana Theater.* You need a Layer 3 EtherChannel between the multilayer switches `SW-TOWER` and `SW-STAGE`. `SW-STAGE` is already configured, with its ports in `passive` mode. Fill in the three blanks on `SW-TOWER`.

```
SW-TOWER(config)# interface range GigabitEthernet1/0/21 - 22
SW-TOWER(config-if-range)# [1]
SW-TOWER(config-if-range)# channel-group 5 mode [2]
SW-TOWER(config-if-range)# exit
SW-TOWER(config)# interface [3]
SW-TOWER(config-if)# ip address 10.44.255.5 255.255.255.252
```

<a id="v-l68-36"></a>
### V-L68-36 · read an output, single choice

*Meridiana Theater.* The guest network `10.44.30.0/24` must not open SSH sessions to the server `10.44.60.15`; everything else is allowed. The ACL is applied inbound on the guest interface, but SSH still gets through:

```
R-MERIDIANA# show access-lists GUEST
Extended IP access list GUEST
    10 permit ip 10.44.30.0 0.0.0.255 any (4817 matches)
    20 deny tcp 10.44.30.0 0.0.0.255 host 10.44.60.15 eq 22
```

What is the right correction?

- **A.** Apply it outbound on the same interface.
- **B.** Add `30 permit ip any any`.
- **C.** Put the deny before the permit.
- **D.** Move `eq 22` after the source network.

<a id="v-l68-37"></a>
### V-L68-37 · matching

*Brezza Shipyard.* Match each link with the right medium. For copper, choose the **lowest** category that is good enough. One item on the right is not used.

| Link | Medium |
| --- | --- |
| 1. PC at 1 Gbit/s, 70 m, inside the offices | a. Cat6a |
| 2. Server at 10 Gbit/s, 90 m, over copper | b. 10GBASE-SR module |
| 3. Two buildings at 1 Gbit/s, 300 m, multimode fiber | c. 10GBASE-LR module |
| 4. Two sites at 10 Gbit/s, 8 km, single-mode fiber | d. UTP Cat5e |
|  | e. 1000BASE-SX module |

<a id="v-l68-38"></a>
### V-L68-38 · read an output, single choice

*Meridiana Theater.* The box office application does not connect to the server. On the PC you capture:

| No. | Time (s) | Source | Destination | Info |
| --- | --- | --- | --- | --- |
| 1 | 0.000 | 10.44.20.51 | 10.44.60.15 | TCP 50210 → 8443 [SYN] |
| 2 | 0.001 | 10.44.60.15 | 10.44.20.51 | TCP 8443 → 50210 [RST, ACK] |
| 3 | 0.512 | 10.44.20.51 | 10.44.60.15 | TCP 50210 → 8443 [SYN] |
| 4 | 0.513 | 10.44.60.15 | 10.44.20.51 | TCP 8443 → 50210 [RST, ACK] |

There are no filters along the path or on the server. Where do you start?

- **A.** With the PC's gateway, which is not forwarding.
- **B.** With the PC's ARP table.
- **C.** With the service on the server's port 8443.
- **D.** With packet loss on the line.

<a id="v-l68-39"></a>
### V-L68-39 · single choice

*Meridiana Theater.* The PC at the box office has the address `10.44.6.70`, the mask `255.255.255.192`, and the gateway `10.44.6.62`. It can talk to the other box office PCs, but it cannot get out of its own network. The router has `10.44.6.65/26` on the interface for the box office. What do you correct?

- **A.** The router's address: the first host on the network is .62.
- **B.** The PC's address: .70 is the network's broadcast address.
- **C.** The PC's mask: it must be `255.255.255.0`.
- **D.** The PC's gateway: it must be `10.44.6.65`.

<a id="v-l68-40"></a>
### V-L68-40 · read an output, single choice

*Brezza Shipyard.* On an internal router you read:

```
R-HANGAR# show ip route
…
Gateway of last resort is not set

      10.0.0.0/8 is variably subnetted, 6 subnets, 5 masks
C        10.44.30.0/24 is directly connected, GigabitEthernet0/0/1
L        10.44.30.1/32 is directly connected, GigabitEthernet0/0/1
…
O        10.60.0.0/19 [110/3] via 10.44.255.21, 00:41:10, GigabitEthernet0/0/0
O        10.60.32.0/21 [110/4] via 10.44.255.21, 00:41:10, GigabitEthernet0/0/0
```

The lines left out are only the connected and local routes of the link `10.44.255.20/30`. What does the router do with a packet for `10.60.40.9`?

- **A.** It drops it, because no line matches.
- **B.** It broadcasts it on the active interfaces.
- **C.** It sends it to `10.44.255.21` using the /19 route.
- **D.** It sends it to `10.44.255.21` using the /21 route.

<a id="v-l68-41"></a>
### V-L68-41 · read an output, single choice

*Meridiana Theater.* Since you tidied up the DNS, nobody has received any mail sent to `info@meridiana.example`. From outside, you query the records:

```
$ dig +noall +answer meridiana.example MX
meridiana.example.   3600   IN   MX   10 mail.meridiana.example.
$ dig mail.meridiana.example A
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 21644
…
```

What is missing?

- **A.** The domain's NS record.
- **B.** The mail server's PTR record.
- **C.** The domain's MX record.
- **D.** The A record of `mail.meridiana.example`.

<a id="v-l68-42"></a>
### V-L68-42 · single choice

*Meridiana Theater.* The box office server is a KVM host with one Windows Server VM. You need twelve copies of a small web service for Linux: they must start in a few seconds, each with its own libraries, and use as little memory as possible. Which solution do you choose?

- **A.** A type 2 hypervisor inside the Windows VM, with twelve guests.
- **B.** Twelve full Linux VMs.
- **C.** One Linux VM with twelve containers.
- **D.** Twelve Linux containers started directly on the kernel of the Windows VM.

<a id="v-l68-43"></a>
### V-L68-43 · read an output, single choice

*Meridiana Theater.* `SW-FOYER` has two paths to the root bridge. On one of them you read:

```
SW-FOYER# show interfaces GigabitEthernet1/0/2 trunk

Port        Mode         Encapsulation  Status        Native vlan
Gi1/0/2     on           802.1q         trunking      999

Port        Vlans allowed on trunk
Gi1/0/2     20,30,70,999

Port        Vlans allowed and active in management domain
Gi1/0/2     20,30,70,999

Port        Vlans in spanning tree forwarding state and not pruned
Gi1/0/2     20,30,999
```

Pruning is not used on this network. Why is VLAN 70 missing from the last list?

- **A.** It is not allowed on the trunk.
- **B.** The native VLAN is different at the two ends.
- **C.** In that VLAN, STP is keeping the port blocked.
- **D.** It has not been created on `SW-FOYER`.

<a id="v-l68-44"></a>
### V-L68-44 · matching

*Meridiana Theater.* Match each incident with the switch feature designed to prevent it.

| Incident | Feature |
| --- | --- |
| 1. A faulty network card floods the VLAN with broadcasts | a. port security |
| 2. A laptop announces itself as an IPv6 router | b. Dynamic ARP Inspection |
| 3. A home router, plugged in by a guest, hands out IPv4 addresses | c. RA guard |
| 4. A PC answers ARP requests claiming to be the gateway | d. DHCP snooping |
| 5. Eight devices are connected to one outlet instead of one | e. storm control |

<a id="v-l68-45"></a>
### V-L68-45 · read an output, single choice

*Meridiana Theater.* `R-MER1` was restarted in the evening. The next morning you read:

```
R-MER1# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0/1.20  20   150   Standby 10.44.20.3      local           10.44.20.1
```

`R-MER2` (`10.44.20.3`) has priority 100. Why is `R-MER1` not active?

- **A.** It is not receiving the hellos from `R-MER2`.
- **B.** Its priority is lower than that of `R-MER2`.
- **C.** It does not know the virtual address.
- **D.** It does not have preempt configured.

<a id="v-l68-46"></a>
### V-L68-46 · single choice

*Valdorsa Observatory.* A sensor with the MAC address `3c:a8:2a:0f:71:5e` configures itself with SLAAC on the network `2001:db8:7c10:25::/64` and uses modified EUI-64. Which global address does it give itself?

- **A.** `2001:db8:7c10:25:3ea8:2a0f:71ff:fe5e`
- **B.** `2001:db8:7c10:25:3ea8:2aff:fe0f:715e`
- **C.** `2001:db8:7c10:25:3ca8:2aff:fe0f:715e`
- **D.** `2001:db8:7c10:25:3da8:2aff:fe0f:715e`

<a id="v-l68-47"></a>
### V-L68-47 · read an output, single choice

*Brezza Shipyard.* Yesterday the link to the mountain site was moved from the old line to the new one. The whole network `10.61.8.0/24` can be reached, except the server `10.61.8.25`, which does reply to a PC on its own network.

```
R-BREZZA# show running-config | include ip route
ip route 0.0.0.0 0.0.0.0 10.44.255.2
ip route 10.61.8.0 255.255.255.0 10.44.255.10
ip route 10.61.8.25 255.255.255.255 10.44.255.6
```

`10.44.255.6` is the other end of the old line. The local interface toward it is still up, but nothing on the other side delivers the traffic any longer. What do you do?

- **A.** You give the `/24` route a lower distance.
- **B.** You remove the default route.
- **C.** You change the server's gateway.
- **D.** You remove the host route to `10.44.255.6`.

<a id="v-l68-48"></a>
### V-L68-48 · single choice

*Meridiana Theater.* You must save the **active** configuration of `R-MERIDIANA` to the server `10.44.99.40`, with authentication and encryption. Which command do you choose?

- **A.** `copy scp://backup@10.44.99.40/r-meridiana.cfg running-config`
- **B.** `copy startup-config scp://backup@10.44.99.40/r-meridiana.cfg`
- **C.** `copy running-config tftp://10.44.99.40/r-meridiana.cfg`
- **D.** `copy running-config scp://backup@10.44.99.40/r-meridiana.cfg`

<a id="v-l68-49"></a>
### V-L68-49 · multiple choice, choose two

*Valdorsa Observatory.* A supplier is offering an **agentic AI** system for network operations. Which two statements describe what makes it different from a simple assistant that answers questions?

- **A.** It can use tools, for example run `show` commands, and decide the next step based on the results.
- **B.** It works only on cloud-managed networks.
- **C.** It pursues a goal over several steps, within the permissions you have given it.
- **D.** Its conclusions do not need checking, because it reads real data.
- **E.** It replaces the devices' control plane, calculating the routes in place of OSPF.

<a id="v-l68-50"></a>
### V-L68-50 · single choice

*Meridiana Theater.* You want `SW-TOWER` to be the root bridge for VLAN 20 and the backup root for VLAN 30. The other switches have the default priority, except `SW-STAGE`, the root for VLAN 30 with priority 24576. Which commands do you enter on `SW-TOWER`?

- **A.** `spanning-tree vlan 20 root secondary` · `spanning-tree vlan 30 root primary`
- **B.** `spanning-tree vlan 20 priority 61440` · `spanning-tree vlan 30 priority 28672`
- **C.** `spanning-tree vlan 20 root primary` · `spanning-tree vlan 30 root secondary`
- **D.** `spanning-tree vlan 20 priority 100` · `spanning-tree vlan 30 priority 200`

<a id="v-l68-51"></a>
### V-L68-51 · single choice

*Valdorsa Observatory.* `R-VALDORSA` learns the IPv6 default route from OSPFv3. You want a backup route to `2001:db8:7c10:ff::2` that enters the table **only** if the OSPFv3 route disappears. Which command do you choose?

- **A.** `ipv6 route ::/0 2001:db8:7c10:ff::2 200`
- **B.** `ipv6 route ::/0 2001:db8:7c10:ff::2 90`
- **C.** `ipv6 route ::/128 2001:db8:7c10:ff::2 200`
- **D.** `ipv6 route ::/0 2001:db8:7c10:ff::2`

<a id="v-l68-52"></a>
### V-L68-52 · single choice

*Tramontana Brewery.* The new SSID for the tablets broadcasts **only at 6 GHz**. The owner wants a shared password and no server. Someone who records the traffic must not be able to try passwords against that recording later, away from the network, for as long as they like. What do you configure?

- **A.** WPA3-Personal (SAE)
- **B.** WPA3-Enterprise
- **C.** WPA2-Personal with AES-CCMP
- **D.** Enhanced Open (OWE)

<a id="v-l68-53"></a>
### V-L68-53 · read an output, single choice

*Brezza Shipyard.* The offices have moved from `10.44.26.0/24` to `10.44.26.0/23`. The `10.44.26.x` PCs can browse the Internet. The `10.44.27.x` PCs cannot, even though they reach the gateway and the other internal networks.

```
R-EDGE# show running-config | include nat|access-list
 ip nat outside
 ip nat inside
ip nat inside source list 10 interface GigabitEthernet0/0/0 overload
access-list 10 permit 10.44.26.0 0.0.0.255
```

What do you correct?

- **A.** `ip nat inside` and `ip nat outside`: swap them.
- **B.** `overload`: remove it.
- **C.** The wildcard mask of ACL 10: `0.0.1.255`.
- **D.** The rule: rewrite it as `ip nat outside source`.

<a id="v-l68-54"></a>
### V-L68-54 · multiple choice, choose three

*Brezza Shipyard.* On the Internet, between the two sites, someone captures this packet:

| Field | Value |
| --- | --- |
| Source IP | 192.0.2.10 (site A router) |
| Destination IP | 198.51.100.20 (site B router) |
| IP protocol | 50 |
| Contents | unreadable |

The VPN is configured in **tunnel** mode. Which three statements are true?

- **A.** The packet is protected with ESP.
- **B.** The packet is protected with AH.
- **C.** The two visible addresses are the ends of the tunnel.
- **D.** The traffic uses TCP port 50.
- **E.** The addresses of the PCs talking to each other are not visible.

<a id="v-l68-55"></a>
### V-L68-55 · read an output, single choice

*Brezza Shipyard.* The dock camera is connected with 92 m of unshielded UTP, which runs alongside the cables of the welding machines. The picture freezes only during working hours. Both ends auto-negotiate speed and duplex. You have already tried another switch port and another camera, and nothing changed. You enter `clear counters`, and after an hour with the shipyard at work you read:

```
SW-DOCK# show interfaces GigabitEthernet1/0/14
GigabitEthernet1/0/14 is up, line protocol is up (connected)
  …
  Full-duplex, 1000Mb/s, media type is 10/100/1000BaseTX
  …
     1843200 packets input, 1290240000 bytes, 0 no buffer
     0 runts, 0 giants, 0 throttles
     9216 input errors, 9216 CRC, 0 frame, 0 overrun, 0 ignored
  …
     0 output errors, 0 collisions, 1 interface resets
     0 babbles, 0 late collision, 0 deferred
```

What is the most likely cause?

- **A.** A full output queue on the port.
- **B.** Electromagnetic interference on the cable.
- **C.** A duplex mismatch between switch and camera.
- **D.** A cable longer than the Ethernet limit.

<a id="v-l68-56"></a>
### V-L68-56 · single choice

*Meridiana Theater.* A visiting theater company connects its own switch to port `Gi1/0/20` of `SW-TOWER`, which is the root bridge. The link **must stay in service**, but the company's switch must never be able to become the root of the theater's network. What do you configure on the port?

- **A.** BPDU guard
- **B.** Loop guard
- **C.** Root guard
- **D.** PortFast

<a id="v-l68-57"></a>
### V-L68-57 · read an output, choose two

*Tramontana Brewery.* On a switch without AAA, the RSA keys and SSH version 2 are already in place, and the user `carla` has been created with `username`. The remote lines look like this:

```
line vty 0 15
 password Example-Only-Lab-5
 login
 transport input all
```

You want people to get in **only** over SSH and **only** with a personal user account. Which two commands do you enter under `line vty 0 15`?

- **A.** `login local`
- **B.** `enable secret Example-Only-Lab-6`
- **C.** `service password-encryption`
- **D.** `login`
- **E.** `transport input ssh`

<a id="v-l68-58"></a>
### V-L68-58 · calculation

*Brezza Shipyard.* All the switches use **long** path costs: 200,000 for 100 Mbit/s, 20,000 for 1 Gbit/s, 2,000 for 10 Gbit/s. `SW-CRANE` has three paths to the root bridge `SW-DOCK`:

| Port on `SW-CRANE` | Path |
| --- | --- |
| Fa1/0/1 | directly to the root, 100 Mbit/s |
| Gi1/0/2 | 1 Gbit/s to `SW-HANGAR`, then 1 Gbit/s to the root |
| Gi1/0/3 | 1 Gbit/s to `SW-OFFICES`, then 10 Gbit/s to the root |

Which port is the root port of `SW-CRANE`, and what is the cost of its path?

<a id="v-l68-59"></a>
### V-L68-59 · read an output, single choice

*Valdorsa Observatory.* The PCs in the dome receive the router's advertisements, but they have only an `fe80::` address. They must get their global address with SLAAC. On the router you read:

```
R-VALDORSA# show ipv6 interface GigabitEthernet0/0/1
GigabitEthernet0/0/1 is up, line protocol is up
  IPv6 is enabled, link-local address is FE80::1
  …
  Global unicast address(es):
    2001:DB8:7C10:A1::1, subnet is 2001:DB8:7C10:A1::/80
  Joined group address(es):
    FF02::1
    FF02::2
    …
```

What do you correct?

- **A.** You change the interface's prefix length to `/64`.
- **B.** You add `ipv6 unicast-routing`.
- **C.** You replace the link-local address `FE80::1` with an EUI-64 address.
- **D.** You configure the gateway by hand on the PCs.

<a id="v-l68-60"></a>
### V-L68-60 · read an output, single choice

*Valdorsa Observatory.* The website has moved to a new server. Only the clients with IPv6 still see the old page, even after clearing the cache and many hours after the change.

```
$ dig +noall +answer www.valdorsa.example A
www.valdorsa.example.   300   IN   A      203.0.113.61
$ dig +noall +answer www.valdorsa.example AAAA
www.valdorsa.example.   300   IN   AAAA   2001:db8:7c10:5::60
```

The new server has `203.0.113.61` and `2001:db8:7c10:5::61`. What do you correct?

- **A.** The TTL of the two records
- **B.** The AAAA record
- **C.** The A record
- **D.** The PTR record of the old server

> **End of practice exam A.** Write down the time and the number of questions you left unanswered. To check your answers, go to [section 68.8](#l68_8), then to [68.10](#l68_10). Practice exam B is for another day.

---

<a id="l68_7"></a>
## 68.7 Practice exam B

**60 questions, 120 minutes.** Start only after you have corrected practice exam A and done your review, one or two weeks after exam A. The conditions are the same: write an answer and how sure you are for every question, with no help. The solutions are in section 68.9.

<a id="v-l68-61"></a>
### V-L68-61 · read an output, single choice

*Collinverde Nurseries.* The channel between two switches does not form. The ports are identical in every way.

```
SW-STORE# show etherchannel summary
…
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
3      Po3(SD)         LACP      Gi1/0/1(I)  Gi1/0/2(I)

SW-STORE# show running-config interface GigabitEthernet1/0/1 | include channel
 channel-group 3 mode passive
SW-GREENHOUSES# show running-config interface GigabitEthernet1/0/1 | include channel
 channel-group 3 mode passive
```

What is the smallest change that fixes the problem?

- **A.** `channel-group 3 mode active` on the ports of `SW-GREENHOUSES`
- **B.** A different group number on `SW-GREENHOUSES`
- **C.** `channel-group 3 mode on` on `SW-STORE`
- **D.** `channel-group 3 mode desirable` on both switches

<a id="v-l68-62"></a>
### V-L68-62 · single choice

*Altacresta Cable Cars.* A **standard** ACL must stop the ski instructors' network, `10.75.40.0/24`, from reaching the accounting network, `10.75.80.0/24`, and **only** that one. The two networks are on different interfaces of the same router: instructors on G0/0/1, accounting on G0/0/2, Internet on G0/0/0. Which choice is right?

- **A.** `deny 10.75.80.0 0.0.0.255` and `permit any`, outbound on G0/0/2
- **B.** `deny 10.75.40.0 0.0.0.255`, by itself, outbound on G0/0/2
- **C.** `deny 10.75.40.0 0.0.0.255` and `permit any`, inbound on G0/0/1
- **D.** `deny 10.75.40.0 0.0.0.255` and `permit any`, outbound on G0/0/2

<a id="v-l68-63"></a>
### V-L68-63 · single choice

*Altacresta Cable Cars.* The desired configuration of 60 switches is kept in YAML files in a version-controlled repository. Every change is reviewed by a colleague; then a tool applies it, and every night the tool brings any switch that has drifted back to the state written in the files. What is this approach called?

- **A.** Management with an SDN controller
- **B.** Infrastructure as code
- **C.** Per-device management
- **D.** Cloud management

<a id="v-l68-64"></a>
### V-L68-64 · multiple choice, choose three

*Altacresta Cable Cars.* A firewall connects to `SW-VALLEY` with **two cables bundled with LACP** and carries VLANs 20 and 60, both tagged. Which three commands do you need on the two switch ports?

- **A.** `switchport access vlan 20`
- **B.** `channel-group 4 mode desirable`
- **C.** `switchport trunk allowed vlan 20,60`
- **D.** `switchport mode trunk`
- **E.** `channel-group 4 mode active`
- **F.** `switchport voice vlan 60`

<a id="v-l68-65"></a>
### V-L68-65 · calculation

*Altacresta Cable Cars.* **All** the routers have `auto-cost reference-bandwidth 10000`. From `R-VALLEY` there are two paths to the LAN of `R-MOUNTAIN` (the speeds are those of the exit interfaces, including the final LAN):

| Path | Exit interfaces |
| --- | --- |
| 1 | 1 Gbit/s, then 1 Gbit/s, then the LAN at 1 Gbit/s |
| 2 | 100 Mbit/s, then the LAN at 1 Gbit/s |

Calculate the cost of the two paths. Which one ends up in the routing table?

<a id="v-l68-66"></a>
### V-L68-66 · read an output, single choice

*Altacresta Cable Cars.* `R-VALLEY` has two exits, both through a provider's switch:

```
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0/0 198.51.100.5
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0/2 198.51.100.9 10
```

The provider's router `198.51.100.5` freezes, but G0/0/0 on `R-VALLEY` stays `up/up`. The Internet does not work. Why does the second route not take over?

- **A.** The second route has a next hop outside the connected networks.
- **B.** The first route stays in the table: the interface is up.
- **C.** A default route cannot have a backup.
- **D.** A distance of 10 is too low for a backup.

<a id="v-l68-67"></a>
### V-L68-67 · calculation

*Altacresta Cable Cars.* The provider assigns `2001:db8:b20e:4c00::/56`. Write: (a) how many /64 networks you can get from it; (b) the first one; (c) the last one.

<a id="v-l68-68"></a>
### V-L68-68 · complete the configuration

*Collinverde Nurseries.* The port for the till must accept **at most two** MAC addresses, learn them, and write them into the configuration. If there is a violation, it must drop the frames, count them, and send a log message, **without shutting down**. Fill in the blanks.

```
SW-STORE(config)# interface GigabitEthernet1/0/6
SW-STORE(config-if)# switchport mode access
SW-STORE(config-if)# switchport port-security maximum [1]
SW-STORE(config-if)# switchport port-security mac-address [2]
SW-STORE(config-if)# switchport port-security violation [3]
SW-STORE(config-if)# switchport port-security
```

<a id="v-l68-69"></a>
### V-L68-69 · matching

*Ardesia Museum.* This ACL is applied **inbound** on the visitors' interface, `10.75.30.0/24`:

```
R-ARDESIA# show access-lists VISITORS
Extended IP access list VISITORS
    10 permit udp 10.75.30.0 0.0.0.255 host 10.75.99.53 eq domain
    20 deny ip 10.75.30.0 0.0.0.255 10.75.0.0 0.0.255.255
    30 permit tcp 10.75.30.0 0.0.0.255 any eq 443
```

Match each packet from `10.75.30.40` with the entry that decides.

| Packet | Entry |
| --- | --- |
| 1. TCP to `203.0.113.80`, port 80 | a. entry 10 |
| 2. TCP to `203.0.113.80`, port 443 | b. implicit `deny` |
| 3. TCP to `10.75.60.15`, port 443 | c. entry 30 |
| 4. UDP to `10.75.99.53`, port 53 | d. entry 20 |

<a id="v-l68-70"></a>
### V-L68-70 · single choice

*Ardesia Museum.* Just two routers are connected with an Ethernet cable. You do not want OSPF to spend time electing a DR and a BDR on that link. Which configuration do you choose?

- **A.** `passive-interface` on both interfaces
- **B.** `ip ospf priority 255` on both interfaces
- **C.** `ip ospf priority 0` on one side only
- **D.** `ip ospf network point-to-point` on both interfaces

<a id="v-l68-71"></a>
### V-L68-71 · single choice

*Quarzo Print Shop.* Two servers, both with a public address, must encrypt the communication **between them**, without going through a VPN gateway and adding as few bytes as possible. It is not a problem if the addresses of the two servers are visible. Which combination do you choose?

- **A.** AH in transport mode
- **B.** ESP in transport mode
- **C.** ESP in tunnel mode
- **D.** AH in tunnel mode

<a id="v-l68-72"></a>
### V-L68-72 · read an output, single choice

*Ardesia Museum.* You connect the third access point to `Gi1/0/7`, but it stays off.

```
SW-LOBBY# show power inline
Module   Available     Used     Remaining
          (Watts)     (Watts)    (Watts)
------   ---------   --------   ---------
1           120.0      106.2        13.8
Interface Admin  Oper       Power   Device              Class Max
                            (Watts)
--------- ------ ---------- ------- ------------------- ----- ----
Gi1/0/1   auto   on         30.0    AP-ROOM1            4     30.0
Gi1/0/2   auto   on         30.0    AP-ROOM2            4     30.0
Gi1/0/3   auto   on         15.4    Ieee PD             3     30.0
Gi1/0/4   auto   on         15.4    Ieee PD             3     30.0
Gi1/0/5   auto   on         15.4    Ieee PD             3     30.0
Gi1/0/7   auto   power-deny 0.0     n/a                 n/a   30.0
```

The third access point is identical to the first two. Why does it not turn on?

- **A.** The remaining budget is not enough.
- **B.** PoE is disabled on the port.
- **C.** The access point is of a class the switch does not know.
- **D.** The port cannot supply more than 15.4 W.

<a id="v-l68-73"></a>
### V-L68-73 · multiple choice, choose two

*Altacresta Cable Cars.* The valley station and the mountain station are 2 km apart, connected by a pair of **single-mode** fibers in good condition. There is a 1000BASE-LX module at the valley station and a 1000BASE-SX module at the mountain station. You also discover that the two fibers connect transmitter to transmitter and receiver to receiver. The port is `notconnect`. Which two actions are needed?

- **A.** Replace the run with multimode fiber.
- **B.** Install a 1000BASE-LX at the mountain station too.
- **C.** Install a 1000BASE-SX at the valley station too.
- **D.** Swap the two fibers at **both** ends.
- **E.** Swap the two fibers at **one** of the ends.

<a id="v-l68-74"></a>
### V-L68-74 · read an output, single choice

*Collinverde Nurseries.* The users in the store report short interruptions. In the log for March 9, 2027 (shown here without the date, milliseconds, and time zone):

```
SW-STORE# show logging
…
10:14:02: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/24, changed state to down
10:14:03: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/24, changed state to down
10:14:07: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/24, changed state to up
10:14:08: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/24, changed state to up
10:16:31: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/24, changed state to down
…
```

The sequence repeats every few minutes, all morning. Where do you start?

- **A.** With the gateway's routing table.
- **B.** With the cable and the device connected to Gi1/0/24.
- **C.** With the port's VLAN.
- **D.** With whoever typed `shutdown` on the port.

<a id="v-l68-75"></a>
### V-L68-75 · read an output, single choice

*Ardesia Museum.* The network has devices from several vendors, so you use LLDP. The diagram says: Gi1/0/1 switch `SW-DEPOT`; Gi1/0/10 access point; Gi1/0/11 front desk phone; Gi1/0/15 caretaker's PC. All the phones and access points advertise themselves with LLDP.

```
SW-LOBBY# show lldp neighbors
Capability codes:
    (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
    (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other

Device ID           Local Intf     Hold-time  Capability      Port ID
SW-DEPOT            Gi1/0/1        120        B               Gi1/0/24
AP-LOBBY            Gi1/0/10       120        B,W             eth0
GS308T-frontdesk    Gi1/0/11       120        B               8

Total entries displayed: 3
```

Which entry in the diagram does this output prove wrong?

- **A.** `SW-DEPOT` on Gi1/0/1: it should have the letter S.
- **B.** The access point on Gi1/0/10: it has the letter B.
- **C.** The caretaker's PC on Gi1/0/15: it is not listed, so it is not there.
- **D.** The front desk phone on Gi1/0/11.

<a id="v-l68-76"></a>
### V-L68-76 · complete the configuration

*Collinverde Nurseries.* The router must hand out the addresses of the network `10.75.30.0/24`. The gateway is `10.75.30.1`; the addresses from `.1` to `.20` must **never** be assigned. Fill in the blanks.

```
R-NURSERY(config)# [1]
R-NURSERY(config)# ip dhcp pool GREENHOUSES
R-NURSERY(dhcp-config)# network [2]
R-NURSERY(dhcp-config)# [3]
R-NURSERY(dhcp-config)# dns-server 10.75.99.53
```

<a id="v-l68-77"></a>
### V-L68-77 · multiple choice, choose three

*Altacresta Cable Cars.* A switch has `logging host 10.75.99.20` and `logging trap warnings`. Which three messages reach the server?

- **A.** `%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Gi1/0/16 with BPDU Guard enabled. Disabling port.`
- **B.** `%SYS-5-CONFIG_I: Configured from console by admin on vty0`
- **C.** `%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/9, changed state to down`
- **D.** `%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet1/0/1 (1), with SW-MOUNTAIN GigabitEthernet1/0/24 (999).`
- **E.** `%LINK-3-UPDOWN: Interface GigabitEthernet1/0/9, changed state to down`

<a id="v-l68-78"></a>
### V-L68-78 · multiple choice, choose three

*Altacresta Cable Cars.* The multilayer switch `SW-VALLEY` has VLANs 20 and 30, already created and with active access ports. It must **route** between the two, without any other router. Which three configurations are needed?

- **A.** `ip default-gateway` with the address of VLAN 20
- **B.** An SVI, `interface vlan 30`, with the address that its PCs will use as their gateway
- **C.** An SVI, `interface vlan 20`, with the address that its PCs will use as their gateway
- **D.** `encapsulation dot1Q 20` on the PCs' port
- **E.** `ip routing` in global configuration

<a id="v-l68-79"></a>
### V-L68-79 · put in order

*Collinverde Nurseries.* A user with a wired PC “can't get on the Internet”. Put the checks in order, from near to far, so that when a step succeeds, you can rule out a problem in the steps before it.

- **A.** Ping the gateway
- **B.** Open the site in the browser
- **C.** Resolve a name with `nslookup`
- **D.** Ping an external IP address
- **E.** Check the port LED and the link status
- **F.** Check the PC's address and mask

<a id="v-l68-80"></a>
### V-L68-80 · complete the configuration

*Ardesia Museum.* The neighboring router, on G0/0/1, has only the link-local address `fe80::2`. The server `2001:db8:b20e:60::15` is reached through it. Complete the **host** route to that server.

```
R-ARDESIA(config)# ipv6 route 2001:db8:b20e:60::15/[1] [2] [3]
```

<a id="v-l68-81"></a>
### V-L68-81 · calculation

*Collinverde Nurseries.* In VLAN 40, the current root bridge shows `Priority 20520`. You want `SW-GREENHOUSES` to become the root **whatever its MAC address is**, with `spanning-tree vlan 40 priority …`. What is the **highest** value you can type?

<a id="v-l68-82"></a>
### V-L68-82 · single choice

*Ardesia Museum.* You use a cable tester to check a cable you found in a drawer. The wires connect these pins:

| End A | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| End B | 3 | 6 | 1 | 4 | 5 | 2 | 7 | 8 |

What kind of cable is it, and what is it traditionally used for?

- **A.** It is a console cable, for the initial configuration.
- **B.** It is a faulty cable: pins 1, 2, 3, and 6 are wired incorrectly.
- **C.** It is a straight-through cable, to connect a PC to a switch.
- **D.** It is a crossover cable, to connect two switches without Auto-MDIX.

<a id="v-l68-83"></a>
### V-L68-83 · read an output, single choice

*Ardesia Museum.* On `SW-LOBBY` you read:

```
SW-LOBBY# show spanning-tree vlan 10 | begin Interface
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi1/0/1             Root FWD 4         128.1    P2p
Gi1/0/3             Desg BKN*4         128.3    P2p *ROOT_Inc
Gi1/0/5             Desg FWD 4         128.5    P2p Edge
```

What has happened to `Gi1/0/3`?

- **A.** Root guard blocked it because of BPDUs better than the root's.
- **B.** Loop guard blocked it: BPDUs are no longer arriving.
- **C.** It is the backup port toward the root.
- **D.** BPDU guard shut it down: it needs `shutdown` and then `no shutdown`.

<a id="v-l68-84"></a>
### V-L68-84 · read an output, single choice

*Collinverde Nurseries.* You read two lines of the routing table of `R-NURSERY`:

```
C     10.75.20.0/24 is directly connected, GigabitEthernet0/0/1
O     10.75.20.128/25 [110/2] via 10.75.255.6, 00:03:51, GigabitEthernet0/0/2
```

Where does a packet for `10.75.20.200` go?

- **A.** Out G0/0/1, because a connected network has distance 0.
- **B.** Out G0/0/2, to `10.75.255.6`.
- **C.** Half one way and half the other.
- **D.** It is dropped, because the two lines contradict each other.

<a id="v-l68-85"></a>
### V-L68-85 · single choice

*Altacresta Cable Cars.* Three outside companies manage the same switches. You need to decide, **command by command**, what each one can do, and to keep a record of the commands. Which solution do you choose?

- **A.** Local users with `privilege 15` for all the companies
- **B.** TACACS+, because it separates authorization and authentication
- **C.** 802.1X on the switch ports
- **D.** RADIUS, because it encrypts the whole message

<a id="v-l68-86"></a>
### V-L68-86 · read an output, single choice

*Ardesia Museum.* Three PCs in the internal library keep losing their Internet access; the others work well. The official DHCP server is `10.75.99.10` and the real gateway is `10.75.20.1`. On one of the three:

```
C:\>ipconfig /all
…
   DHCP Enabled. . . . . . . . . . . : Yes
   IPv4 Address. . . . . . . . . . . : 10.75.20.134(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 10.75.20.66
   DHCP Server . . . . . . . . . . . : 10.75.20.66
   DNS Servers . . . . . . . . . . . : 10.75.20.66
```

What is the most plausible reading?

- **A.** The mask is wrong for the library's network.
- **B.** The PC has a static address that was typed incorrectly.
- **C.** The official server has run out of addresses.
- **D.** An unauthorized device, `10.75.20.66`, is acting as a DHCP server.

<a id="v-l68-87"></a>
### V-L68-87 · complete the configuration

*Quarzo Print Shop.* The inventory group is called `quarzo_switches`. The playbook must **read** the VLAN table from all the switches, without changing anything. Fill in the blanks.

```yaml
- name: Read the VLANs
  hosts: [1]
  gather_facts: false
  tasks:
    - name: Run the command
      cisco.ios.[2]:
        [3]:
          - show vlan brief
      register: result
```

<a id="v-l68-88"></a>
### V-L68-88 · read an output, single choice

*Quarzo Print Shop.* A PC with a static address has just been moved to another office, and it cannot reach anything. On the PC you capture:

| No. | Time (s) | Source | Destination | Info |
| --- | --- | --- | --- | --- |
| 1 | 0.000 | PC | broadcast | ARP: Who has 10.75.40.1? Tell 10.75.40.57 |
| 2 | 1.002 | PC | broadcast | ARP: Who has 10.75.40.1? Tell 10.75.40.57 |
| 3 | 2.005 | PC | broadcast | ARP: Who has 10.75.40.1? Tell 10.75.40.57 |

`10.75.40.1` is the gateway of VLAN 40, and it answers the other PCs in VLAN 40. What do you check first?

- **A.** The router's default route.
- **B.** An ACL that blocks pings to the gateway.
- **C.** The VLAN of the port the PC is now connected to.
- **D.** The DNS server configured on the PC.

<a id="v-l68-89"></a>
### V-L68-89 · matching

*Ardesia Museum.* Match each symptom with the record to check **first**.

| Symptom | Record |
| --- | --- |
| 1. An IPv6-only client cannot open the website; IPv4 clients can | a. AAAA |
| 2. A reverse lookup on one of the museum's addresses returns an old name | b. MX |
| 3. After a change of DNS provider, the whole zone is still served by the old DNS servers | c. CNAME |
| 4. `shop.ardesia.example` is an alias of the online store, which has changed its name | d. NS |
| 5. Mail sent to the domain no longer arrives; the website works | e. PTR |

<a id="v-l68-90"></a>
### V-L68-90 · calculation

*Collinverde Nurseries.* You need to divide `10.75.12.0/24` into three networks: greenhouses (50 hosts), store (25 hosts), and office (10 hosts). For each one, use the smallest network that is big enough, and place them one after another, from the largest to the smallest, starting from `10.75.12.0`. Write the three networks and the first address that remains free.

<a id="v-l68-91"></a>
### V-L68-91 · read an output, single choice

*Ardesia Museum.* On the ticket office PC, which browses without problems over IPv6 too, you read:

```
   IPv6 Address. . . . . . . . . . . : 2001:db8:b20e:14:9d1c:40ff:7a52:e803(Preferred)
   Link-local IPv6 Address . . . . . : fe80::51b3:8e0a:77c4:12d9%12(Preferred)
   …
   Default Gateway . . . . . . . . . : fe80::1%12
                                       10.75.20.1
```

A colleague says: “The IPv6 gateway is wrong: it should start with `2001:db8:b20e:14:`”. What do you answer?

- **A.** They are right: `fe80::1` is used only when there is no global address.
- **B.** They are wrong: a gateway learned from router advertisements is the router's link-local address.
- **C.** They are right: the gateway must be on the same global network as the PC.
- **D.** They are wrong: the IPv6 gateway is not needed, the IPv4 one is enough.

<a id="v-l68-92"></a>
### V-L68-92 · single choice

*Ardesia Museum.* Some PCs in the study room have **two** IPv6 gateways, `fe80::1` (the real router) and `fe80::a4c2:17ff:fe33:5b01`. The second is a visitor's laptop. Which feature, on the ports in that room, would have dropped its advertisements?

- **A.** RA guard, with the *host* role
- **B.** BPDU guard
- **C.** DHCP snooping
- **D.** Dynamic ARP Inspection

<a id="v-l68-93"></a>
### V-L68-93 · multiple choice, choose three

*Ardesia Museum.* The main hall holds up to 200 visitors, almost all with recent dual-band phones. Which three choices help to serve **many** clients at the same time?

- **A.** Use 40 MHz channels at 2.4 GHz, to double the speed.
- **B.** Use more access points, close together and at moderate power, on different channels.
- **C.** Hide the SSID, to reduce traffic.
- **D.** Transmit at maximum power from a single access point.
- **E.** Move clients to 5 GHz, where there are many more non-overlapping channels.
- **F.** Keep 2.4 GHz at 20 MHz, on channels 1, 6, and 11.

<a id="v-l68-94"></a>
### V-L68-94 · read an output, single choice

*Quarzo Print Shop.* The new label printer has the static address `10.75.40.9/24` and the gateway `10.75.40.1`, which are correct for VLAN 40. Nobody can reach it.

```
SW-QUARZO# show interfaces status
Port         Name               Status       Vlan       Duplex  Speed Type
…
Gi1/0/11     Shipping PC        connected    40         a-full a-1000 10/100/1000BaseTX
Gi1/0/12     Labels             connected    1          a-full  a-100 10/100/1000BaseTX
Gi1/0/24     Uplink             connected    trunk      a-full a-1000 10/100/1000BaseTX
```

What do you enter on `Gi1/0/12`?

- **A.** `no shutdown`
- **B.** `speed 1000`
- **C.** `switchport access vlan 40`
- **D.** `switchport mode trunk`

<a id="v-l68-95"></a>
### V-L68-95 · single choice

*Quarzo Print Shop.* The provider assigns you the public network `203.0.113.40/29` and keeps the first host address for itself: that will be your gateway. Which address can you give your router?

- **A.** `203.0.113.46`
- **B.** `203.0.113.48`
- **C.** `203.0.113.47`
- **D.** `203.0.113.41`

<a id="v-l68-96"></a>
### V-L68-96 · read an output, single choice

*Collinverde Nurseries.* An old control unit works only at 100 Mbit/s in half duplex, and both ends are set that way on purpose. Ever since it was moved to the farthest greenhouse, the network has been slow.

```
SW-GREENHOUSES# show interfaces FastEthernet0/11
FastEthernet0/11 is up, line protocol is up (connected)
  …
  Half-duplex, 100Mb/s, media type is 10/100BaseTX
  …
     417 input errors, 396 CRC, 0 frame, 0 overrun, 0 ignored
  …
     812 output errors, 5210 collisions, 1 interface resets
     0 babbles, 812 late collision, 0 deferred
```

What is the most likely cause?

- **A.** The normal collisions of half duplex.
- **B.** A duplex mismatch.
- **C.** Different speeds at the two ends.
- **D.** A cable longer than 100 m.

<a id="v-l68-97"></a>
### V-L68-97 · read an output, single choice

*Altacresta Cable Cars.* An AI network assistant has read the output below and writes: “The port is losing 2% of its incoming frames because of the cable: replace it immediately”.

```
SW-MOUNTAIN# show interfaces GigabitEthernet1/0/9
GigabitEthernet1/0/9 is up, line protocol is up (connected)
  …
  Full-duplex, 1000Mb/s, media type is 10/100/1000BaseTX
  Last clearing of "show interface" counters never
  Input queue: 0/2000/0/0 (size/max/drops/flushes); Total output drops: 20480
  …
     88064000 packets input, 61203480000 bytes, 0 no buffer
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     1024000 packets output, 812441600 bytes, 0 underruns
```

How do you judge the recommendation?

- **A.** It is wrong: there are zero input errors, and the output drops point to congestion.
- **B.** It is right: 20,480 errors out of 1,024,000 frames is 2%.
- **C.** It is basically right: you might as well change the cable, it costs nothing.
- **D.** It is wrong: the counters have never been cleared, so the output tells you nothing.

<a id="v-l68-98"></a>
### V-L68-98 · multiple choice, choose three

*Quarzo Print Shop.* From your PC you want to copy a file **to** the router with an SCP client: the router acts as the server. Which three things are needed on the router?

- **A.** `tftp-server flash:`
- **B.** A user with enough privileges to write files
- **C.** `ip scp server enable`
- **D.** Working SSH
- **E.** UDP port 69 open in the firewall

<a id="v-l68-99"></a>
### V-L68-99 · read an output, single choice

*Ardesia Museum.* After a switch was replaced, this message appears every minute in the log of `SW-LOBBY`. Here it is split over two lines:

```
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet1/0/1 (1),
 with SW-DEPOT GigabitEthernet1/0/24 (999).
```

On `SW-LOBBY`, `show interfaces trunk` shows 1 as the native VLAN of Gi1/0/1. The museum's rule is that the native VLAN of trunks is 999. Which command do you enter, and where?

- **A.** `no cdp enable` on `SW-LOBBY`, Gi1/0/1
- **B.** `switchport trunk native vlan 1` on `SW-DEPOT`, Gi1/0/24
- **C.** `switchport trunk native vlan 999` on `SW-LOBBY`, Gi1/0/1
- **D.** `switchport trunk native vlan 999` on `SW-DEPOT`, Gi1/0/24

<a id="v-l68-100"></a>
### V-L68-100 · calculation

*Collinverde Nurseries.* The monitoring system uses SNMP to read an interface's output byte counter (64-bit): at 10:00:00 it is 1,200,000,000, and at 10:05:00 it is 1,950,000,000. What is the average output speed, in Mbit/s? If the interface runs at 100 Mbit/s, what percentage of it is in use?

<a id="v-l68-101"></a>
### V-L68-101 · complete the configuration

*Ardesia Museum.* The trunk `Gi1/0/2` already carries VLANs 10, 20, and 999. You need to **add** VLAN 40 without touching the others, set the native VLAN to 999, and turn off DTP. Fill in the blanks.

```
SW-LOBBY(config)# interface GigabitEthernet1/0/2
SW-LOBBY(config-if)# switchport mode trunk
SW-LOBBY(config-if)# switchport trunk allowed vlan [1]
SW-LOBBY(config-if)# switchport trunk native vlan [2]
SW-LOBBY(config-if)# switchport [3]
```

<a id="v-l68-102"></a>
### V-L68-102 · single choice

*Altacresta Cable Cars.* An AI agent watches the network and is allowed to **propose** changes. It writes: “On Gi1/0/24 of `SW-VALLEY` I see 41 STP topology changes in one hour. I recommend disabling Spanning Tree on VLAN 20: the problem will go away. Do you confirm?” There are redundant links between the switches. What do you do?

- **A.** You confirm: the agent has read real data from the switches.
- **B.** You confirm, but ask for it to be done at night.
- **C.** You refuse and look for the cause of the topology changes.
- **D.** You refuse and shut down the agent: AI has no place in a network.

<a id="v-l68-103"></a>
### V-L68-103 · read an output, single choice

*Collinverde Nurseries.* On `R-NURSERY` you read:

```
R-NURSERY# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
tcp  198.51.100.30:5063    10.75.20.18:51204     203.0.113.9:443       203.0.113.9:443
tcp  198.51.100.30:5064    10.75.20.41:51204     203.0.113.9:443       203.0.113.9:443
udp  198.51.100.30:5065    10.75.30.22:49977     203.0.113.53:53       203.0.113.53:53
```

A TCP segment arrives from `203.0.113.9:443` for `198.51.100.30:5064`. Where does the router deliver it?

- **A.** To `10.75.20.18`, port 51204
- **B.** To `10.75.30.22`, port 49977
- **C.** To `10.75.20.41`, port 5064
- **D.** To `10.75.20.41`, port 51204

<a id="v-l68-104"></a>
### V-L68-104 · single choice

*Quarzo Print Shop.* In the packing department, the audio on the Wi-Fi phones is choppy. In the measuring app you read: signal −74 dBm, noise −95 dBm. Your guidelines for voice are a signal of at least −67 dBm and an SNR of at least 25 dB. What do you conclude?

- **A.** The signal is fine, but the SNR is not.
- **B.** The SNR is fine, but the signal is not.
- **C.** Both values are fine.
- **D.** Neither value is good enough.

<a id="v-l68-105"></a>
### V-L68-105 · complete the configuration

*Altacresta Cable Cars.* The whole network `10.75.16.0/20` must go out to the Internet with the **single** address of interface G0/0/0. The interfaces are already set as `inside` and `outside`. Fill in the blanks.

```
R-VALLEY(config)# access-list 5 permit 10.75.16.0 [1]
R-VALLEY(config)# ip nat inside source list [2] interface GigabitEthernet0/0/0 [3]
```

<a id="v-l68-106"></a>
### V-L68-106 · put in order

*Altacresta Cable Cars.* Two routers use HSRP. The active one suddenly loses power. Put the events in order.

- **A.** The standby router moves to the *Active* state.
- **B.** On the standby router, the *hold* time expires.
- **C.** The PCs' frames for the gateway reach the new active router.
- **D.** The switches update the port that leads to the virtual MAC.
- **E.** The new active router sends a gratuitous ARP with the virtual MAC.
- **F.** The standby router no longer hears the hellos.

<a id="v-l68-107"></a>
### V-L68-107 · read an output, single choice

*Collinverde Nurseries.* The PCs cannot reach the depot's LAN, `2001:db8:b20e:60::/64`, behind the router `2001:db8:b20e:f0::2`. The link between the routers works, and the depot has the return route.

```
R-NURSERY# show ipv6 route static
…
S   2001:DB8:B20E:6::/64 [1/0]
     via 2001:DB8:B20E:F0::2
```

There are no other static routes and no default route. What do you correct?

- **A.** The next hop: it must be a link-local address.
- **B.** The administrative distance: it must be lower than 1.
- **C.** The prefix of the route: `2001:db8:b20e:60::/64`.
- **D.** Nothing: `6` is the short form of `60`.

<a id="v-l68-108"></a>
### V-L68-108 · single choice

*Altacresta Cable Cars.* Two fiber links connect two switches, and one of them is a backup; both go through copper-to-fiber media converters. **Only one** of the backup link's two fibers fails: because of the converter, the switch port stays up, but it no longer receives BPDUs. After about half a minute STP moves the port to forwarding, and a loop forms. Which feature would have prevented this?

- **A.** PortFast
- **B.** BPDU guard
- **C.** Loop guard
- **D.** Root guard

<a id="v-l68-109"></a>
### V-L68-109 · read an output, choose three

*Ardesia Museum.* You read:

```
R-ARDESIA# show ip route ospf
…
O*E2  0.0.0.0/0 [110/1] via 10.75.255.2, 01:20:07, GigabitEthernet0/0/0
      10.0.0.0/8 is variably subnetted, 9 subnets, 3 masks
O        10.75.64.0/20 [110/12] via 10.75.255.10, 01:20:07, GigabitEthernet0/0/2
                       [110/12] via 10.75.255.6, 01:20:07, GigabitEthernet0/0/1
```

Which three statements are true?

- **A.** Traffic to `10.75.64.0/20` is shared between two paths.
- **B.** For `10.75.64.0/20` the router uses G0/0/1; the other path is a backup.
- **C.** The default route was learned from another OSPF router.
- **D.** The network `10.75.64.0/20` ends at `10.75.64.255`.
- **E.** The OSPF cost to `10.75.64.0/20` is 12.

<a id="v-l68-110"></a>
### V-L68-110 · single choice

*Collinverde Nurseries.* In VLAN 20 the root is `SW-STORE`. `SW-GREENHOUSES` and `SW-OFFICES` are each connected to the root with a 1 Gbit/s cable, and they are also connected **to each other** with a 100 Mbit/s cable. The switches use the short path costs: 4 for 1 Gbit/s, 19 for 100 Mbit/s.

| Switch | Priority in VLAN 20 | MAC |
| --- | --- | --- |
| `SW-GREENHOUSES` | 32788 | 0c75.bd40.2200 |
| `SW-OFFICES` | 32788 | 0c75.bd3e.9900 |

On the cable between `SW-GREENHOUSES` and `SW-OFFICES`, which port is designated?

- **A.** Neither, because the cable is the slowest one.
- **B.** The one on `SW-OFFICES`, because it has the lower bridge ID.
- **C.** The one on `SW-GREENHOUSES`, because it has the higher MAC.
- **D.** Both, because the cost to the root is the same.

<a id="v-l68-111"></a>
### V-L68-111 · read an output, single choice

*Ardesia Museum.* On a switch, this single list applies to **all** the lines:

```
aaa new-model
aaa authentication login default group GR-TACACS
```

The configuration also contains the local user `caretaker`. The TACACS+ server goes down because of a fault. What happens to people who try to log in?

- **A.** Nobody gets in, not even from the console.
- **B.** Only those who use SSH with the server's keys get in.
- **C.** Anyone gets in, without a password.
- **D.** Those who know the `caretaker` login get in.

<a id="v-l68-112"></a>
### V-L68-112 · multiple choice, choose three

*Quarzo Print Shop.* Three VMs run on a virtualization host: `ARCHIVE` and `QUEUES` in VLAN 20, `WEB` in VLAN 60. All three use the same vSwitch, which works only at Layer 2; the VLAN gateways are on an external multilayer switch. Which three communications travel over the host's physical cable?

- **A.** `WEB` to its own gateway
- **B.** `QUEUES` to a VLAN 20 printer connected to a physical switch
- **C.** `ARCHIVE` to `WEB`
- **D.** `ARCHIVE` to `QUEUES`
- **E.** The unicast ARP reply from `QUEUES` to `ARCHIVE`

<a id="v-l68-113"></a>
### V-L68-113 · multiple choice, choose three

*Collinverde Nurseries.* You want to send part of a configuration to a **public** AI service, to understand why NAT is not translating. Which three items do you remove or replace **before** sending it?

- **A.** The `enable secret` hash
- **B.** The company's public addresses
- **C.** The IOS XE version, when it does not identify the company
- **D.** The line `snmp-server community …`
- **E.** The word `overload` in the NAT rule

<a id="v-l68-114"></a>
### V-L68-114 · read an output, single choice

*Ardesia Museum.* On the router, G0/0/1 is already active with `10.75.12.1 255.255.255.128`. You configure the new room on G0/0/2:

```
R-ARDESIA(config-if)# ip address 10.75.12.97 255.255.255.224
% 10.75.12.96 overlaps with GigabitEthernet0/0/1
```

You still want a /27 for the new room. Which address can you use?

- **A.** `10.75.12.96 255.255.255.224`
- **B.** `10.75.12.129 255.255.255.224`
- **C.** `10.75.12.65 255.255.255.224`
- **D.** `10.75.12.97 255.255.255.240`

<a id="v-l68-115"></a>
### V-L68-115 · multiple choice, choose three

*Quarzo Print Shop.* A new router has **only** IPv6 addresses and must take part in OSPFv3 in area 0. Which three pieces of configuration are necessary?

- **A.** `ipv6 unicast-routing` in global configuration
- **B.** A global address on the interface toward the neighbor
- **C.** `router-id 7.7.7.7` in `ipv6 router ospf 1`
- **D.** `ipv6 ospf 1 area 0` on the interfaces to include
- **E.** `network 2001:db8:b20e:70::/64 area 0` in `ipv6 router ospf 1`

<a id="v-l68-116"></a>
### V-L68-116 · read an output, single choice

*Quarzo Print Shop.* Incoming mail works. Outgoing mail is rejected by many recipients, with a message that mentions the reverse DNS name. The server sends from `198.51.100.77` and introduces itself as `mail.quarzo.example`.

```
$ dig +noall +answer mail.quarzo.example A
mail.quarzo.example.            3600  IN  A    198.51.100.77
$ dig +noall +answer -x 198.51.100.77
77.100.51.198.in-addr.arpa.     86400 IN  PTR  host77.provider.example.
```

What needs to be corrected?

- **A.** The MX record of `quarzo.example`
- **B.** A CNAME from `host77.provider.example` to `mail.quarzo.example`
- **C.** The PTR record of the address `198.51.100.77`
- **D.** The A record of `mail.quarzo.example`

<a id="v-l68-117"></a>
### V-L68-117 · read an output, single choice

*Collinverde Nurseries.* `R-NURSERY` does not find its neighbor `R-DEPOT` on G0/0/0. The configuration on the other side is correct, and the two routers can ping each other.

```
R-NURSERY# show ip ospf neighbor
R-NURSERY# show ip protocols
Routing Protocol is "ospf 1"
  …
  Router ID 4.4.4.4
  …
  Routing for Networks:
    10.75.20.0 0.0.0.255 area 0
    10.75.255.4 0.0.0.3 area 0
  Passive Interface(s):
    GigabitEthernet0/0/0
    GigabitEthernet0/0/1
  …
```

G0/0/0 has the address `10.75.255.5/30`; G0/0/1 is the LAN `10.75.20.0/24`. What do you correct?

- **A.** The router ID: it must be an address configured on the router.
- **B.** The wildcard of the second network: it must be `0.0.0.255`.
- **C.** The passive interfaces: G0/0/0 must be removed from the list.
- **D.** The area: it must be different on the two routers.

<a id="v-l68-118"></a>
### V-L68-118 · read an output, single choice

*Quarzo Print Shop.* The PCs on the network `10.75.50.0/24`, connected to G0/0/1, do not receive addresses. The DHCP server `10.75.99.10` is behind G0/0/0 and has the right pool.

```
R-QUARZO# show running-config | section interface
interface GigabitEthernet0/0/0
 ip address 10.75.99.1 255.255.255.0
 ip helper-address 10.75.99.10
interface GigabitEthernet0/0/1
 ip address 10.75.50.1 255.255.255.0
```

What do you correct?

- **A.** The position of the relay: it must be moved to G0/0/1.
- **B.** The address of the relay: it must be `10.75.50.1`.
- **C.** The pool: it must be added on the router too.
- **D.** The server: it must be moved to the PCs' network.

<a id="v-l68-119"></a>
### V-L68-119 · matching

*Altacresta Cable Cars.* The routing table of `R-VALLEY` contains these routes:

```
O*E2  0.0.0.0/0 [110/1] via 10.75.255.2
O     10.80.0.0/14 [110/20] via 10.75.255.6
O     10.80.64.0/18 [110/30] via 10.75.255.10
S     10.80.96.0/20 [1/0] via 10.75.255.14
```

Match each destination with its next hop. Each next hop is used only once.

| Destination | Next hop |
| --- | --- |
| 1. `10.80.100.7` | a. `10.75.255.2` |
| 2. `10.83.4.7` | b. `10.75.255.10` |
| 3. `10.84.4.7` | c. `10.75.255.14` |
| 4. `10.80.120.7` | d. `10.75.255.6` |

<a id="v-l68-120"></a>
### V-L68-120 · read an output, single choice

*Ardesia Museum.* On a PC you read:

```
C:\>arp -a
Interface: 10.75.20.134 --- 0xc
  Internet Address      Physical Address      Type
  10.75.20.1            00-00-0c-9f-f0-14     dynamic
```

What can you tell about the gateway `10.75.20.1`?

- **A.** It is an HSRP version 2 virtual router, group 20.
- **B.** It is an HSRP version 1 router, group 14.
- **C.** It is a VRRP router, group 14.
- **D.** It is the real MAC of a Cisco interface.

> **End of practice exam B.** To check your answers, go to [section 68.9](#l68_9), then compare the two exams with the grid in [68.10](#l68_10).

---

<a id="l68_s"></a>
<a id="l68_8"></a>
## 68.8 Explained solutions for practice exam A

> **Stop here if you have not finished practice exam A.** The answers start below.

If you were unsure, read the solutions even for the questions you got right: the explanation of the wrong options is worth as much as that of the correct answer.

<a id="s-v-l68-01"></a>
### Solution V-L68-01

**Correct answer: B.**

- **A.** R5 has the highest priority, but it does not jump ahead of the BDR: when the DR disappears, the BDR takes its place.
- **B.** Correct. The BDR becomes the DR without a new election from scratch. Then a new BDR is chosen between R1 and R5, and priority 100 wins.
- **C.** For the new BDR, priority counts first: 100 against 1.
- **D.** R4 was the BDR and is still on: it does not lose its place.

*Objective 3.3.* Reread [40.4 in L40](L40_ospf_reti.md#l40_4).

<a id="s-v-l68-02"></a>
### Solution V-L68-02

**Answer: 3 cameras; 5.8 W remain.**

- Phones: 24 × 7 = 168 W. Access points: 5 × 30 = 150 W. Total: **318 W**.
- That leaves 370 − 318 = **52 W**.
- 52 ÷ 15.4 = 3.37…: **3** cameras fit, and they take 46.2 W. That leaves 52 − 46.2 = **5.8 W**.

**Common mistake:** 4 cameras. You get this if you round up (you would need 61.6 W), or if you count the 12.95 W that reach the device instead of the 15.4 W **reserved** by the switch (52 ÷ 12.95 ≈ 4.02).

*Objective 2.2.* Reread [29.5 in L29](L29_bordo_rete.md#l29_5).

<a id="s-v-l68-03"></a>
### Solution V-L68-03

**Correct answer: D.**

- **A.** The /16 contains the address, but it is the shortest prefix after the default route.
- **B.** The /21 contains it (from 10.60.16.0 to 10.60.23.255) and is static, but administrative distance is compared only between routes to the **same** prefix.
- **C.** The /26 runs from .0 to .63: .77 is outside it.
- **D.** Correct. The /28 runs from .64 to .79, contains .77, and is the longest of the prefixes that match. Its higher metric does not matter.

*Objective 3.1.* Reread [34.4 in L34](L34_router_decide.md#l34_4).

<a id="s-v-l68-04"></a>
### Solution V-L68-04

**Correct answer: D.**

- **A.** On a router, IPv4 routing is already on; it is on multilayer switches that you usually have to enable it.
- **B.** The physical port of a router-on-a-stick is fine without an address; the ones that matter are on the subinterfaces.
- **C.** Nobody shut them down by hand: their status depends on the physical port, which would stay down.
- **D.** Correct. The subinterfaces follow the physical port: as long as it is shut down, they are down too. Once you enable it, they all come up.

*Objective 2.1.* Reread [36.3 in L36](L36_inter_vlan.md#l36_3) and [36.7 in L36](L36_inter_vlan.md#l36_7).

<a id="s-v-l68-05"></a>
### Solution V-L68-05

**Answer: [1] `radius server`; [2] `GR-MGMT`; [3] `local`.**

- **[1]** `radius server NAME` defines the server and opens the mode where you enter its address and key. The logic is the same as for `tacacs server`, which you saw in the lesson on AAA.
- **[2]** After `group` comes the name of the server **group**, not the name of the single server.
- **[3]** The next method is tried only if the previous one does not respond: `local` is the backup you were asked for.

**Common mistakes:** using `none` instead of `local`: with the server down, anyone could get in without a password. Putting `local` **before** the group: the server would be consulted only in special cases, and not for the local users.

*Objective 4.1.* Reread [54.6 in L54](L54_aaa.md#l54_6).

<a id="s-v-l68-06"></a>
### Solution V-L68-06

**Correct answer: B.**

- **A.** `overload` is for PAT, when many addresses share one. Here there is a fixed pair.
- **B.** Correct. Without an *outside* side, the router does not recognize the crossing between inside and outside, and it does not translate.
- **C.** The order is right: first the internal address, then the public one.
- **D.** The server is on the **inside**: `inside` is right.

*Objective 4.3.* Reread [45.5 in L45](L45_nat.md#l45_5), [45.7 in L45](L45_nat.md#l45_7), and [45.8 in L45](L45_nat.md#l45_8).

<a id="s-v-l68-07"></a>
### Solution V-L68-07

**Correct answer: A.**

- **A.** Correct. On broadcast networks the mask travels in the Hello and must match. The ping still works, because each router sees the other's address as local.
- **B.** They must be **different**: this is as it should be.
- **C.** Different costs at the two ends are allowed: they change the choice of paths, not the adjacency.
- **D.** The process ID matters only inside each router: it can be different.

*Objective 3.3.* Reread [40.6 in L40](L40_ospf_reti.md#l40_6).

<a id="s-v-l68-08"></a>
### Solution V-L68-08

**Correct answers: A, B, C.**

- **A.** Correct. *Altn* is the backup for the root port: in Rapid STP it takes over almost immediately.
- **B.** Correct. The type `Edge` tells you so: it is the effect of PortFast, which suits a port toward an end device.
- **C.** Correct. 24596 − 20 (the VLAN) = 24576, the value that `root primary` usually sets.
- **D.** `BLK` with the *Altn* role is normal operation: STP is preventing the loop.
- **E.** The root has no root port, and here Gi1/0/1 is one; also, *Root ID* and *Bridge ID* are different.

*Objective 2.5.* Reread [31.2](L31_rapid_pvst.md#l31_2), [31.4](L31_rapid_pvst.md#l31_4), and [31.5 in L31](L31_rapid_pvst.md#l31_5), and [30.4](L30_stp.md#l30_4) and [30.5 in L30](L30_stp.md#l30_5).

<a id="s-v-l68-09"></a>
### Solution V-L68-09

**Answer: [1] `standard`; [2] `0.0.0.31`; [3] `access-class`.**

- **[1]** The next prompt, `config-std-nacl`, is the one for a standard ACL: checking the source is enough.
- **[2]** /27 mask = `255.255.255.224`; 255 − 224 = **31**.
- **[3]** On the VTY lines you use `access-class`; `ip access-group` is for interfaces.

You do not need a deny line: the implicit `deny` keeps everyone else out. **Common mistakes:** writing the mask instead of the wildcard, or `0.0.0.32`, which confuses the block size with the wildcard.

*Objective 4.6.* Reread [55.8 in L55](L55_acl_standard.md#l55_8) and [55.3 in L55](L55_acl_standard.md#l55_3).

<a id="s-v-l68-10"></a>
### Solution V-L68-10

**Correct answer: B.**

- **A.** On `SW-CRANE` the line is already there. `SW-HANGAR` must first be made reachable; then you run the playbook again.
- **B.** Correct. `ok=1 changed=0` means that the state was already correct (idempotency); `unreachable=1` points to a problem with the connection or with SSH access.
- **C.** With `unreachable=1`, Ansible did not even connect.
- **D.** A rejected command would give `failed=1`.

*Objective 5.5.* Reread [62.8](L62_ansible.md#l62_8) and [62.9 in L62](L62_ansible.md#l62_9).

<a id="s-v-l68-11"></a>
### Solution V-L68-11

**Correct answer: A.**

- **A.** Correct. The saved profile is still for WPA2-Personal, while the network accepts only WPA3. You forget the network and reconnect with the password: Windows creates a new profile, with the security the network offers today.
- **B.** The signal is already excellent: distance has nothing to do with it.
- **C.** You would lower everyone's security because of the old profile on a single laptop.
- **D.** DHCP comes **after** authentication: until the client connects, there is nobody to ask for an address.

*Objective 1.6.* Reread [52.3 in L52](L52_client_non_connessi.md#l52_3) and [52.5 in L52](L52_client_non_connessi.md#l52_5).

<a id="s-v-l68-12"></a>
### Solution V-L68-12

**Correct answer: B.**

- **A.** The first ping gets there and back: `R-BREZZA` does know the way.
- **B.** Correct. The mountain site's router does not know how to get back to `10.44.20.0/24`. Only the source changes: the mountain site can reply to the link's network, but not to the dock's LAN.
- **C.** An interface that is down could not be the source of the ping, and the PCs would not reach their gateway.
- **D.** The server answered the first ping, which comes from another network: its gateway works.

*Objective 2.4.* Reread [37.4 in L37](L37_statiche_ipv4.md#l37_4) and [65.5 in L65](L65_troubleshooting.md#l65_5).

<a id="s-v-l68-13"></a>
### Solution V-L68-13

**Correct answer: A.**

- **A.** Correct. CDP shows `SW-STAGE` on Gi1/0/1 and `SW-FOYER` on Gi1/0/2: the opposite of the documentation.
- **B.** `Gig 1/0/3` is in the *Local Intrfce* column: it is the port on `SW-TOWER`. The router's port is in the *Port ID* column and matches the documentation.
- **C.** The order does not matter, but the local ports toward the two switches do, and they are different.
- **D.** They are on two different switches: they can have the same name.

*Objective 2.3.* Reread [33.3 in L33](L33_cdp_lldp.md#l33_3) and [33.4 in L33](L33_cdp_lldp.md#l33_4).

<a id="s-v-l68-14"></a>
### Solution V-L68-14

**1–d, 2–e, 3–b, 4–c, 5–a.**

| | Match |
| --- | --- |
| 1–d | The technician logs in to one switch at a time over SSH → device-based |
| 2–e | Every night a script collects the software versions from 200 switches → automation-based |
| 3–b | The devices in the stores connect on their own to the vendor's web dashboard → cloud-based |
| 4–c | The desired state of the network is kept in versioned files, and every change goes through a review → infrastructure as code |
| 5–a | A system at the main site applies the same policies to all the switches through APIs → controller-based |

**How to tell them apart:** controller and cloud both have a central point; what changes is **where** it is and who maintains it. Automation and infrastructure as code often use the same tools; in the second, the versioned files are the network's **source of truth**, not just a program that does a job.

*Objective 5.3.* Reread [61.2 in L61](L61_gestione_rete.md#l61_2), [61.4 in L61](L61_gestione_rete.md#l61_4), [61.5 in L61](L61_gestione_rete.md#l61_5), [61.6 in L61](L61_gestione_rete.md#l61_6), and [61.7 in L61](L61_gestione_rete.md#l61_7).

<a id="s-v-l68-15"></a>
### Solution V-L68-15

**Correct answers: C, D, E.**

- **A.** This is for phones, on an access port.
- **B.** This is for an access port, with a single untagged VLAN.
- **C.** Correct. Several tagged VLANs on one cable: the port is a trunk.
- **D.** Correct. It limits the trunk to the VLANs that the host really uses.
- **E.** Correct. On the other end there is a host, not a switch: the port can start forwarding immediately. On recent versions you also find it as `spanning-tree portfast edge trunk`.

*Objective 2.2.* Reread [29.7 in L29](L29_bordo_rete.md#l29_7) and [60.5 in L60](L60_virtualizzazione.md#l60_5).

<a id="s-v-l68-16"></a>
### Solution V-L68-16

**Answer: [1] `router-id 3.3.3.3`; [2] `0.0.3.255`; [3] `passive-interface GigabitEthernet0/0/1`.**

- **[1]** When you set it by hand, the router ID does not depend on which interfaces are up.
- **[2]** The /22 mask is `255.255.252.0`; the wildcard is its complement: 255 − 252 = 3, so `0.0.3.255`.
- **[3]** A passive interface does not send Hellos and does not form neighbor relationships, but its network is still advertised.

**Common mistakes:** writing the mask instead of the wildcard; using `0.0.0.255`, which matches only a /24; removing the `network` line to silence the Hellos, which also stops the LAN from being advertised.

*Objective 3.3.* Reread [39.6 in L39](L39_ospf.md#l39_6) and [39.7 in L39](L39_ospf.md#l39_7).

<a id="s-v-l68-17"></a>
### Solution V-L68-17

**Correct order: E, B, F, C, D, A.**

1. The PC sends a broadcast Discover. (**E**)
2. The router writes its own address on the box office network in the *giaddr* field. (**B**)
3. The router sends the message to the server as unicast. (**F**)
4. The server chooses the pool based on the *giaddr*. (**C**)
5. The server sends the Offer to the router. (**D**)
6. The router delivers the Offer on the box office network. (**A**)

The tricky point is the **giaddr**: the relay writes it **before** sending, and the server uses it to understand which network the request comes from. Without it, the server would not know which pool to use. The Offer does not go straight back to the PC, which does not have an address yet: it goes through the router.

*Objective 1.7.* Reread [43.7 in L43](L43_dhcpv4.md#l43_7).

<a id="s-v-l68-18"></a>
### Solution V-L68-18

**Correct answer: D.**

- **A.** `0.0.3.255` is a wildcard, used in OSPF and in ACLs. `ip route` needs the mask.
- **B.** IOS accepts it, but it covers only a quarter of the LAN: from 10.61.2.0 to 10.61.2.255.
- **C.** It covers only from 10.61.0.0 to 10.61.0.255.
- **D.** Correct. With the /22 mask the blocks go up in steps of 4: the network starts at `10.61.0.0`. 10.61.2.0 is an address inside the block, and that is why IOS complains.

*Objective 3.2.* Reread [37.2 in L37](L37_statiche_ipv4.md#l37_2) and [15.7 in L15](L15_subnetting_1.md#l15_7).

<a id="s-v-l68-19"></a>
### Solution V-L68-19

**Correct answer: A.**

- **A.** Correct. 30 hosts minus 6 excluded = 24 addresses to hand out, and 24 are leased. Remedies: a lease shorter than 8 days, or a larger network.
- **B.** The 6 that are missing from the 30 are the **excluded** ones: they are not free. A long lease makes the problem worse, but it does not hold on to addresses that were never leased.
- **C.** This is as it should be: you exclude the gateway precisely so that no client receives it.
- **D.** The server is the router itself, connected to the same network: no relay is needed, and until yesterday it worked.

*Objective 1.7.* Reread [43.5 in L43](L43_dhcpv4.md#l43_5) and [43.6 in L43](L43_dhcpv4.md#l43_6).

<a id="s-v-l68-20"></a>
### Solution V-L68-20

**Correct answer: A.**

- **A.** Correct. The strong interference is on channel 8, which overlaps with 6 and also with 11. Channel 1 is clear of the café and shares the air only with one of your own networks, which is extremely weak there.
- **B.** A wider channel takes up even more spectrum and overlaps with even more neighbors.
- **C.** Channel 11 is only 3 channels away from 8: the two overlap and the interference remains.
- **D.** You would be using the same channel as a very strong network: you would have to share the airtime with it.

*Objective 1.5.* Reread [49.9 in L49](L49_wifi_radio.md#l49_9) and [49.5 in L49](L49_wifi_radio.md#l49_5).

<a id="s-v-l68-21"></a>
### Solution V-L68-21

**Correct answer: D.**

- **A.** It has the lowest metric, but metrics from different protocols are not compared. Distance decides first, and 120 is the highest.
- **B.** A static route wins when it has the default distance, 1. Here the distance was raised to 115, above OSPF.
- **C.** Traffic is shared between paths from the **same** source, with the same distance and the same metric.
- **D.** Correct. For the same prefix, the lowest administrative distance wins: 110, against 115 and 120.

*Objective 3.1.* Reread [34.5 in L34](L34_router_decide.md#l34_5).

<a id="s-v-l68-22"></a>
### Solution V-L68-22

**Correct answers: A, B, D.**

- **A.** Correct. It is in `172.16.0.0/12`, which runs from `172.16.0.0` to `172.31.255.255`.
- **B.** Correct. It is in `192.168.0.0/16`.
- **C.** The private block `172.16.0.0/12` ends at `172.31.255.255`: a second octet of 32 is just one too high.
- **D.** Correct. All of `10.0.0.0/8` is private.
- **E.** This is the providers' shared space for CGNAT (`100.64.0.0/10`): it is not routed on the Internet, but it is not one of the three RFC 1918 blocks.

*Objective 1.3.* Reread [14.3 in L14](L14_indirizzi_speciali.md#l14_3) and [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

<a id="s-v-l68-23"></a>
### Solution V-L68-23

**Correct answer: B.**

- **A.** `LOGIN_FAILED` is the **mnemonic**; the message is about a failed login, not about a user who was removed.
- **B.** Correct. The format is `%FACILITY-SEVERITY-MNEMONIC`; local port 22 is the SSH port.
- **C.** Level 4 is *warnings*; *errors* is 3. SSH works: it received the attempt and rejected it.
- **D.** 22 is the service's TCP port, not the severity, which only goes from 0 to 7.

*Objective 5.6.* Reread [46.2 in L46](L46_syslog_ntp.md#l46_2) and [46.3 in L46](L46_syslog_ntp.md#l46_3).

<a id="s-v-l68-24"></a>
### Solution V-L68-24

**Correct answer: A.**

- **A.** Correct. The web server can be reached by address, but the query for the name times out. You check the DNS service and the path to `10.44.9.53`.
- **B.** The laptop has not got that far yet: it does not know the address behind the name. The output says nothing about the web service.
- **C.** `10.44.60.15` is on another network and it answers: the gateway is doing its job.
- **D.** The `proto dhcp` route and the address `10.44.8.37` tell you that DHCP worked.

*Objective 1.6.* Reread [52.2 in L52](L52_client_non_connessi.md#l52_2) and [23.6 in L23](L23_client.md#l23_6).

<a id="s-v-l68-25"></a>
### Solution V-L68-25

**Correct answer: A.**

- **A.** Correct. The far end transmits at −2.3 dBm and −19.8 arrives: that is below the minimum of −14.4 dBm. Start by cleaning and inspecting the connectors.
- **B.** The *Tx Power* column shows −2.1 dBm, almost the same as the twin module: the local laser is transmitting.
- **C.** The modules are identical, and 10GBASE-LR is made for single-mode fiber, up to about 10 km. The problem is **how much** light arrives.
- **D.** −19.8 dBm is much **weaker** than −14.4. The upper limit, +0.5 dBm, is very far away.

Loss: −2.3 − (−19.8) = **17.5 dB**. The signal is 5.4 dB short of the receiver's minimum.

*Objective 1.1.* Reread [10.6 in L10](L10_fibra_e_moduli.md#l10_6) and [26.7 in L26](L26_interfacce.md#l26_7).

<a id="s-v-l68-26"></a>
### Solution V-L68-26

**Correct answer: C.**

- **A.** The manager uses it to **change** a value on the device.
- **B.** Here the manager asks for many values at once: it is not a notification the device sends on its own.
- **C.** Correct. The agent sends it when the event happens, to UDP port 162 on the manager, and expects a confirmation.
- **D.** The agent sends this one too, but without confirmation: if it gets lost, nobody knows.

*Objective 5.4.* Reread [47.3 in L47](L47_snmp.md#l47_3).

<a id="s-v-l68-27"></a>
### Solution V-L68-27

**Correct answer: C.**

- **A.** The limit counts messages per second; here the replies are dropped because the port is not trusted.
- **B.** On its own, option 82 can create problems, not solve them, and the replies would still be dropped.
- **C.** Correct. The Offer and Ack messages arrive on the uplink, which is not trusted, so the switch drops them. Also, a port with a PC on it must never be trusted.
- **D.** The clients are in VLAN 20, where snooping is already operational.

*Objective 4.7.* Reread [58.3 in L58](L58_snooping_dai.md#l58_3).

<a id="s-v-l68-28"></a>
### Solution V-L68-28

**Answer: (a) `172.20.88.0`; (b) `172.20.95.255`; (c) 2,046 hosts.**

- The `/21` mask is `255.255.248.0`: the boundary falls in the third octet, with a block size of 256 − 248 = **8**.
- Multiples of 8 near 93: 88 and 96. The network starts at `172.20.88.0` and the next one at `172.20.96.0`, so the broadcast address is `172.20.95.255`.
- Host bits: 32 − 21 = 11; 2¹¹ − 2 = **2,046**.

**Common mistakes:** `172.20.93.0`, if you treat the network as a `/24`; `172.20.93.255` as the broadcast address, if you forget that the block covers eight values of the third octet; 2,048, if you do not subtract the network address and the broadcast address.

*Objective 1.3.* Reread [15.6 in L15](L15_subnetting_1.md#l15_6) and [15.7 in L15](L15_subnetting_1.md#l15_7).

<a id="s-v-l68-29"></a>
### Solution V-L68-29

**Correct answers: B, D, E.**

- **A.** `R-TRA2` is *Backup*: the master does the forwarding.
- **B.** Correct. It is the *Master addr*, the master's real address.
- **C.** In VRRP, preemption is on by default: if the router has the highest priority, it takes the role back.
- **D.** Correct. The VRRP prefix is `0000.5e00.01`, followed by the group number in hexadecimal: 12 = `0c`.
- **E.** Correct. It is the *Group addr*, the virtual address.

*Objective 3.4.* Reread [42.7 in L42](L42_hsrp_vrrp.md#l42_7).

<a id="s-v-l68-30"></a>
### Solution V-L68-30

**Correct answer: B.**

- **A.** The port would still be a Layer 2 port, and a Layer 2 port does not accept IP addresses.
- **B.** Correct. It turns the port from Layer 2 into Layer 3: from then on, it behaves like a router interface and accepts the address.
- **C.** The switch needs it to route between networks, but it does not change what kind of port this is: the command would still be rejected.
- **D.** It creates an SVI, the logical interface of VLAN 24. The physical port would still be Layer 2.

*Objective 2.1.* Reread [36.5 in L36](L36_inter_vlan.md#l36_5).

<a id="s-v-l68-31"></a>
### Solution V-L68-31

**Correct answer: B.**

- **A.** Load balancing would show several routers at the **same** hop, not a return to a router the packet has already crossed.
- **B.** Correct. The same two addresses alternate: for that destination, each router has the other one as its next hop. The usual cause is a wrong default route on one of the two.
- **C.** You would see asterisks **after** the last routers on the path, not two addresses that keep repeating.
- **D.** The first hop, `10.44.20.1`, replies and forwards: the gateway is right.

*Objective 2.4.* Reread [21.4 in L21](L21_icmp_ping_traceroute.md#l21_4) and [37.4 in L37](L37_statiche_ipv4.md#l37_4).

<a id="s-v-l68-32"></a>
### Solution V-L68-32

**Correct answers: B, D.**

- **A.** It is the **router ID**: it looks like an IPv4 address, but it does not have to be an address configured on an interface.
- **B.** Correct. Instead of DR, BDR, or DROTHER there is a dash: on a point-to-point network these roles do not exist.
- **C.** During the wait you would see states such as 2WAY. With `FULL` and the dash, there is no election to wait for.
- **D.** Correct. The `FULL` state means the adjacency is complete.
- **E.** The DR, BDR, and DROTHER roles exist on broadcast networks. In any case, the column describes the **neighbor**, not the router where you type the command.

*Objective 3.3.* Reread [41.4 in L41](L41_ospfv3.md#l41_4) and [40.2 in L40](L40_ospf_reti.md#l40_2).

<a id="s-v-l68-33"></a>
### Solution V-L68-33

**Correct answer: C.**

- **A.** The trunk's list of allowed VLANs has no effect on an access port: the phone would have no voice VLAN.
- **B.** The second command **replaces** the first: only VLAN 70 remains.
- **C.** Correct. The PC's untagged frames go into VLAN 20; the phone learns about VLAN 70 from the switch and uses it with a tag.
- **D.** The numbers are swapped: the PC would end up in the voice VLAN and the phone in the data VLAN.

*Objective 2.2.* Reread [29.4 in L29](L29_bordo_rete.md#l29_4) and [27.4 in L27](L27_vlan.md#l27_4).

<a id="s-v-l68-34"></a>
### Solution V-L68-34

**Correct answer: D.**

- **A.** This is the worst case: it hands access credentials and sensitive data to an external service.
- **B.** It exposes nothing, but the context, goal, and format are missing: you will only get generic guesses.
- **C.** It has a persona, a task, and a format, but it sends the device's **secrets** outside.
- **D.** Correct. Persona, minimal and anonymized context, goal, instructions, and format: everything is there, and no secrets.

*Objective 5.2.* Reread [63.3 in L63](L63_prompt_ai.md#l63_3) and [63.4 in L63](L63_prompt_ai.md#l63_4).

<a id="s-v-l68-35"></a>
### Solution V-L68-35

**Answer: [1] `no switchport`; [2] `active`; [3] `port-channel 5`.**

- **[1]** The member ports must be Layer 3 **before** they join the group; otherwise, the channel is created as Layer 2.
- **[2]** The other end is `passive`, which responds but does not start the negotiation, so this end needs `active`. With `passive`, neither side would start; `on` does not use LACP; `desirable` and `auto` belong to PAgP.
- **[3]** The address goes on the logical interface, not on the physical ports, and the number is the one in the `channel-group` command.

*Objective 2.1.* Reread [32.7 in L32](L32_etherchannel.md#l32_7).

<a id="s-v-l68-36"></a>
### Solution V-L68-36

**Correct answer: C.**

- **A.** Outbound, it would see the traffic going **to** the guests, and the entries would still be in the wrong order.
- **B.** The guests' traffic never reaches the entries after entry 10.
- **C.** Correct. For example, with sequence number 5. The **first match** decides: right now entry 10 lets everything through, and entry 20 has zero matches.
- **D.** It would check the **source** port, which on the client is a temporary one. The destination port is already in the right place.

*Objective 4.6.* Reread [55.2](L55_acl_standard.md#l55_2) and [55.7 in L55](L55_acl_standard.md#l55_7), and [56.2 in L56](L56_acl_estese.md#l56_2).

<a id="s-v-l68-37"></a>
### Solution V-L68-37

**1–d, 2–a, 3–e, 4–c.**

| | Match |
| --- | --- |
| 1–d | PC at 1 Gbit/s, 70 m, inside the offices → UTP Cat5e |
| 2–a | Server at 10 Gbit/s, 90 m, over copper → Cat6a |
| 3–e | Two buildings at 1 Gbit/s, 300 m, multimode fiber → 1000BASE-SX module |
| 4–c | Two sites at 10 Gbit/s, 8 km, single-mode fiber → 10GBASE-LR module |

Cat5e supports 1 Gbit/s up to 100 m. For 10 Gbit/s over 90 m of copper, Cat6 is not enough (it reaches about 55 m): you need **Cat6a**. The letter **S** means short-range multimode, and **L** means single-mode. 10GBASE-SR is left over: it runs at 10 Gbit/s, but only over a few hundred meters of multimode, so it suits neither the 1 Gbit/s link nor the 8 km one.

*Objective 1.1.* Reread [9.3 in L09](L09_rame.md#l09_3), [10.4 in L10](L10_fibra_e_moduli.md#l10_4), and [10.6 in L10](L10_fibra_e_moduli.md#l10_6).

<a id="s-v-l68-38"></a>
### Solution V-L68-38

**Correct answer: C.**

- **A.** The SYNs reach the server and the replies come back: the path works in both directions.
- **B.** If the gateway's MAC address were missing, you would not even see the SYN leave, only ARP requests.
- **C.** Correct. Nothing is listening on port 8443: the server replies at once with **RST**. It is alive, but it refuses the connection to that port. Check whether the service is running, and on which port.
- **D.** No segment is lost: every SYN gets its reply within a thousandth of a second.

A **filtered** service usually leaves the SYNs without a reply. Here there is a reply, and it is a refusal.

*Objective 2.4.* Reread [22.4 in L22](L22_tcp_udp.md#l22_4) and [65.6 in L65](L65_troubleshooting.md#l65_6).

<a id="s-v-l68-39"></a>
### Solution V-L68-39

**Correct answer: D.**

- **A.** The first host is `.65`, exactly the one the router already has. .62 is the last host of the `10.44.6.0/26` block.
- **B.** The broadcast address of the `10.44.6.64/26` network is `.127`; .70 is a valid host address.
- **C.** The /26 matches the router's. With a wider mask, the PC would think that addresses behind the router are local too.
- **D.** Correct. With the /26, the PC is on the `10.44.6.64` network, which goes from .64 to .127. The address .62 is in the previous block, so the PC cannot reach it directly.

*Objective 1.3.* Reread [13.5 in L13](L13_ipv4.md#l13_5), [15.6 in L15](L15_subnetting_1.md#l15_6), and [23.6 in L23](L23_client.md#l23_6).

<a id="s-v-l68-40"></a>
### Solution V-L68-40

**Correct answer: A.**

- **A.** Correct. The /21 ends at `10.60.39.255` and there is no default route: the router drops the packet and normally sends an ICMP *Destination Unreachable*.
- **B.** A router never floods: without a route, it drops.
- **C.** The /19 ends at `10.60.31.255`.
- **D.** The /21 covers eight values of the third octet, from 32 to 39: 40 is the first one outside.

*Objective 3.1.* Reread [34.4 in L34](L34_router_decide.md#l34_4) and [34.6 in L34](L34_router_decide.md#l34_6).

<a id="s-v-l68-41"></a>
### Solution V-L68-41

**Correct answer: D.**

- **A.** If the delegation were missing, you would not get authoritative answers for the MX record either.
- **B.** It matters when you **send** mail; here the problem is receiving it.
- **C.** It is there, and it points to `mail.meridiana.example`.
- **D.** Correct. The MX record gives a **name**, not an address. If that name does not exist (`NXDOMAIN`), the sending server does not know which machine to connect to.

*Objective 4.4.* Reread [44.5 in L44](L44_dns.md#l44_5).

<a id="s-v-l68-42"></a>
### Solution V-L68-42

**Correct answer: C.**

- **A.** It adds one more layer and there are still twelve complete systems: the opposite of the minimum.
- **B.** They would work, but with twelve operating systems to boot and keep in memory: this is not the minimum.
- **C.** Correct. A single Linux kernel, shared by twelve isolated processes, each with its own image and its own libraries.
- **D.** A container **shares the kernel** of the system that hosts it: a Linux application needs a Linux kernel.

*Objective 1.2.* Reread [60.6 in L60](L60_virtualizzazione.md#l60_6) and [60.7 in L60](L60_virtualizzazione.md#l60_7).

<a id="s-v-l68-43"></a>
### Solution V-L68-43

**Correct answer: C.**

- **A.** It is in the second list, *allowed on trunk*.
- **B.** With a different native VLAN at each end, Rapid PVST+ would also block the local native VLAN, 999, on this port. Here, instead, 999 is in the last list: it is forwarding.
- **C.** Correct. The VLAN exists and is allowed, but the port is not forwarding it: with Rapid PVST+ every VLAN has its own tree, and for VLAN 70 this is the backup path. This is not a fault in itself.
- **D.** If it did not exist, it would already be missing from the third list, the one with the *active* VLANs.

*Objective 2.1.* Reread [28.7 in L28](L28_trunk.md#l28_7) and [31.2 in L31](L31_rapid_pvst.md#l31_2).

<a id="s-v-l68-44"></a>
### Solution V-L68-44

**1–e, 2–c, 3–d, 4–b, 5–a.**

| | Match |
| --- | --- |
| 1–e | A faulty network card floods the VLAN with broadcasts → storm control |
| 2–c | A laptop announces itself as an IPv6 router → RA guard |
| 3–d | A home router, plugged in by a guest, hands out IPv4 addresses → DHCP snooping |
| 4–b | A PC answers ARP requests claiming to be the gateway → Dynamic ARP Inspection |
| 5–a | Eight devices are connected to one outlet instead of one → port security |

**How to tell them apart:** **snooping** looks at DHCP messages; **DAI** looks at ARP messages and compares them with the table built by snooping; **RA guard** looks at IPv6 router advertisements; **storm control** measures *how much* traffic arrives, not who sends it; **port security** counts the MAC addresses on a port.

*Objective 4.7.* Reread [57.2 in L57](L57_port_security.md#l57_2), [57.7 in L57](L57_port_security.md#l57_7), [58.3 in L58](L58_snooping_dai.md#l58_3), [58.6 in L58](L58_snooping_dai.md#l58_6), and [58.7 in L58](L58_snooping_dai.md#l58_7).

<a id="s-v-l68-45"></a>
### Solution V-L68-45

**Correct answer: D.**

- **A.** If it were not receiving them, it would think it was alone and become *Active*. Instead, it knows that the active router is `10.44.20.3`.
- **B.** In HSRP the **highest** priority wins: 150 beats 100.
- **C.** The *Virtual IP* column shows it: `10.44.20.1`.
- **D.** Correct. The **P** column is empty. When the router came back, it found another router already active and, without preemption, it does not take the role back, even though it has the highest priority.

*Objective 3.4.* Reread [42.5 in L42](L42_hsrp_vrrp.md#l42_5) and [42.3 in L42](L42_hsrp_vrrp.md#l42_3).

<a id="s-v-l68-46"></a>
### Solution V-L68-46

**Correct answer: B.**

- **A.** `fffe` goes in the **middle** of the MAC address, after the first three bytes, not before the last one.
- **B.** Correct. `fffe` in the middle of the MAC address and the U/L bit inverted: `3c` = `00111100` becomes `00111110` = `3e`.
- **C.** The last step is missing: the U/L bit of the first byte must be **inverted**.
- **D.** Here the inverted bit is the one worth 1 (unicast/multicast); the right one is worth **2**.

*Objective 1.4.* Reread [19.3 in L19](L19_ipv6_prefissi.md#l19_3).

<a id="s-v-l68-47"></a>
### Solution V-L68-47

**Correct answer: D.**

- **A.** Administrative distance matters between routes to the **same** prefix. Against a `/32`, the `/24` loses anyway.
- **B.** It has nothing to do with this: for the server, a more specific line wins. You would cut everyone off from the Internet.
- **C.** This would not help: the router sends the packets for the server over the old line, so they never arrive, whatever gateway the server uses.
- **D.** Correct. The `/32` wins over the `/24` because it is more specific, and it sends that single address over the old line. Once you remove it, the server is reached the same way as the others.

*Objective 3.2.* Reread [37.7 in L37](L37_statiche_ipv4.md#l37_7) and [34.4 in L34](L34_router_decide.md#l34_4).

<a id="s-v-l68-48"></a>
### Solution V-L68-48

**Correct answer: D.**

- **A.** This is the opposite direction: it takes the file from the server and **merges** it into the running configuration.
- **B.** The transfer is secure, but it copies the **saved** configuration: the latest changes might be missing.
- **C.** TFTP has no users and encrypts nothing.
- **D.** Correct. Source: the running configuration. Destination: the server, inside SSH, with a username and password and with everything encrypted.

*Objective 4.2.* Reread [48.4 in L48](L48_configurazioni_software.md#l48_4) and [48.3 in L48](L48_configurazioni_software.md#l48_3).

<a id="s-v-l68-49"></a>
### Solution V-L68-49

**Correct answers: A, C.**

- **A.** Correct. This is the agent's cycle: observe, reason, act, observe again.
- **B.** It needs a way to read data and to act (SSH, APIs), not a particular type of management.
- **C.** Correct. It does not stop at one answer: it plans and acts. This is why permissions and limits matter so much.
- **D.** Even with real data, it can misinterpret what it reads. Human checking and approval are still needed.
- **E.** It works on top of the network, as a management tool: the protocols still fill the tables.

*Objective 5.1.* Reread [64.3 in L64](L64_ai_agentica.md#l64_3) and [64.5 in L64](L64_ai_agentica.md#l64_5).

<a id="s-v-l68-50"></a>
### Solution V-L68-50

**Correct answer: C.**

- **A.** The roles are swapped: in VLAN 30 you would take the root role away from `SW-STAGE`.
- **B.** The second command is fine, but 61440 is the **worst** value: the lowest priority wins.
- **C.** Correct. The first command sets the priority to 24576 in VLAN 20; the second sets it to 28672 in VLAN 30, between the root (24576) and the others (32768).
- **D.** The priority accepts only multiples of 4096: both commands are rejected.

*Objective 2.5.* Reread [31.4 in L31](L31_rapid_pvst.md#l31_4).

<a id="s-v-l68-51"></a>
### Solution V-L68-51

**Correct answer: A.**

- **A.** Correct. OSPFv3 has an administrative distance of 110: with 200, the static route stays out of the table as long as the other one is there.
- **B.** 90 is lower than 110: the backup would become the main route.
- **C.** A /128 is a **host** route to the single address `::`. The default route is `::/0`.
- **D.** It has a distance of 1: it would immediately take the place of the OSPFv3 route.

*Objective 3.2.* Reread [38.5 in L38](L38_statiche_ipv6.md#l38_5) and [37.7 in L37](L37_statiche_ipv4.md#l37_7).

<a id="s-v-l68-52"></a>
### Solution V-L68-52

**Correct answer: A.**

- **A.** Correct. A shared password, no server, and SAE prevents offline guessing. It is allowed at 6 GHz.
- **B.** It is strong, but it requires a RADIUS server and an identity for each person.
- **C.** A captured handshake can be attacked offline with a dictionary, and WPA2 is not allowed at 6 GHz.
- **D.** It encrypts, but it does not ask for any password.

*Objective 1.5.* Reread [51.6 in L51](L51_sicurezza_wifi.md#l51_6).

<a id="s-v-l68-53"></a>
### Solution V-L68-53

**Correct answer: C.**

- **A.** If they were swapped, nobody could browse.
- **B.** Without *overload*, the address could no longer be shared: only one PC at a time.
- **C.** Correct. The ACL chooses which addresses to translate, and right now it chooses only `10.44.26.x`. Packets from `10.44.27.x` leave with their private address, and nobody can reply.
- **D.** The addresses to translate are **inside** addresses: `ip nat inside source` is the right form.

*Objective 4.3.* Reread [45.5 in L45](L45_nat.md#l45_5) and [45.8 in L45](L45_nat.md#l45_8).

<a id="s-v-l68-54"></a>
### Solution V-L68-54

**Correct answers: A, C, E.**

- **A.** Correct. IP protocol 50 is ESP.
- **B.** AH is protocol 51, and it does not encrypt.
- **C.** Correct. They are the addresses in the new header, added by the routers.
- **D.** 50 is an **IP protocol** number, like 6 for TCP: it is not a port.
- **E.** Correct. In tunnel mode, the original IP header is inside the encrypted part.

*Objective 4.5.* Reread [59.4 in L59](L59_vpn_ipsec.md#l59_4).

<a id="s-v-l68-55"></a>
### Solution V-L68-55

**Correct answer: B.**

- **A.** Congestion increases `Total output drops`, not input **CRC** errors.
- **B.** Correct. The frames arrive with a bad FCS only when the welding machines are running; the port, the camera, and the duplex setting have already been ruled out. That leaves the place where the cable runs: you need a shielded cable, a different cable path, or fiber.
- **C.** Both ends negotiate and the port is in full duplex; a mismatch would also leave **runts** on the full-duplex side, and late collisions on the half-duplex side.
- **D.** 92 m is within the 100 m limit for copper, and the distance does not change with working hours.

Error rate: 9,216 ÷ 1,843,200 = 0.5%, too much for a healthy port. The CRC errors tell you that bits changed along the way.

*Objective 1.1.* Reread [26.5 in L26](L26_interfacce.md#l26_5) and [26.7 in L26](L26_interfacce.md#l26_7).

<a id="s-v-l68-56"></a>
### Solution V-L68-56

**Correct answer: C.**

- **A.** It would shut down the port at the first BPDU from the visiting switch: no service.
- **B.** It protects root and alternate ports when BPDUs **disappear**. Here the BPDUs do arrive, and the port is designated.
- **C.** Correct. The port works normally and is blocked, in the *root-inconsistent* state, only while it receives BPDUs better than those of the current root.
- **D.** It lets the port start forwarding sooner, but it does not stop anyone from becoming the root.

*Objective 2.5.* Reread [31.7 in L31](L31_rapid_pvst.md#l31_7).

<a id="s-v-l68-57"></a>
### Solution V-L68-57

**Correct answers: A, E.**

- **A.** Correct. It asks for a username and password and checks them against the users created with `username`.
- **B.** It protects the move to privileged mode, it is a global configuration command, and it does not decide who gets in.
- **C.** It obfuscates the passwords in the configuration; this too is a global command, and it does not change who can log in.
- **D.** It is already active, and it asks only for the line password, the same for everyone.
- **E.** Correct. It closes Telnet and lets only SSH in.

*Objective 4.1.* Reread [25.6 in L25](L25_configurazione_base_ssh.md#l25_6) and [25.4 in L25](L25_configurazione_base_ssh.md#l25_4).

<a id="s-v-l68-58"></a>
### Solution V-L68-58

**Answer: the root port is Gi1/0/3, with a cost of 22,000.**

- Fa1/0/1: **200,000**.
- Gi1/0/2: 20,000 + 20,000 = **40,000**.
- Gi1/0/3: 20,000 + 2,000 = **22,000**, the lowest.

**Common mistakes:** choosing Fa1/0/1 because it is direct: STP adds up **costs**, it does not count hops. Writing 20,000, if you look only at the cost of the local port and forget the next link.

*Objective 2.5.* Reread [30.5 in L30](L30_stp.md#l30_5).

<a id="s-v-l68-59"></a>
### Solution V-L68-59

**Correct answer: A.**

- **A.** Correct. With SLAAC, the client adds 64 bits of its own, so the advertised prefix must be **64** bits long. With a `/80`, the PCs read the advertisement but do not build the address.
- **B.** The interface already belongs to `FF02::2`, the all-routers group, and the PCs receive the advertisements: IPv6 routing is on.
- **C.** A link-local address set by hand is valid, and `FE80::1` is a common choice for the gateway.
- **D.** The gateway comes from the advertisements, and it is the router's link-local address; what is missing is the global address.

*Objective 1.4.* Reread [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

<a id="s-v-l68-60"></a>
### Solution V-L68-60

**Correct answer: B.**

- **A.** 300 seconds is five minutes: after many hours, no cache still holds the old values.
- **B.** Correct. It still points to `…::60`, the old server. Clients with IPv6 usually try it first, and the old server answers.
- **C.** It already points to the new IPv4 address.
- **D.** It is used for reverse lookups; the browser does not use it to find the site.

*Objective 4.4.* Reread [44.5 in L44](L44_dns.md#l44_5) and [44.6 in L44](L44_dns.md#l44_6).

---

<a id="l68_9"></a>
## 68.9 Explained solutions for practice exam B

> **Stop here if you have not finished practice exam B.** The answers start below.

<a id="s-v-l68-61"></a>
### Solution V-L68-61

**Correct answer: A.**

- **A.** Correct. `passive` responds but does not start the negotiation. If just **one** side changes to `active`, the negotiation can begin.
- **B.** The number has meaning only inside each switch: changing it solves nothing.
- **C.** `on` does not use LACP: with `passive` at the other end, the channel does not form.
- **D.** `desirable` belongs to PAgP: it would change the protocol on both switches, much more than the smallest fix.

*Objective 2.1.* Reread [32.3 in L32](L32_etherchannel.md#l32_3) and [32.5 in L32](L32_etherchannel.md#l32_5).

<a id="s-v-l68-62"></a>
### Solution V-L68-62

**Correct answer: D.**

- **A.** The packets that leave on that side are going **to** accounting: their source is never `10.75.80.x`, so the entry does not match.
- **B.** The implicit `deny` would also stop everyone else trying to reach accounting.
- **C.** A standard ACL looks only at the source: the instructors would be cut off from **everything**, including the Internet.
- **D.** Correct. A standard ACL goes close to the **destination**: there, it stops only what is going to accounting, and it lets the other sources through.

*Objective 4.6.* Reread [55.5 in L55](L55_acl_standard.md#l55_5) and [55.3 in L55](L55_acl_standard.md#l55_3).

<a id="s-v-l68-63"></a>
### Solution V-L68-63

**Correct answer: B.**

- **A.** There is no controller making the decisions here: the source of truth is the **files**.
- **B.** Correct. Versioned files, review, automatic deployment, and drift correction: these are the four signs of infrastructure as code.
- **C.** Nobody logs in to the 60 switches one by one.
- **D.** No outside provider manages the devices: the files and the tool belong to the company.

*Objective 5.3.* Reread [61.7 in L61](L61_gestione_rete.md#l61_7) and [61.6 in L61](L61_gestione_rete.md#l61_6).

<a id="s-v-l68-64"></a>
### Solution V-L68-64

**Correct answers: C, D, E.**

- **A.** The port would carry only one VLAN, untagged.
- **B.** This is PAgP, a Cisco protocol: the firewall uses LACP.
- **C.** Correct. Only the VLANs the firewall needs.
- **D.** Correct. Two tagged VLANs: you need a trunk.
- **E.** Correct. It joins the two ports into one channel and starts the LACP negotiation.
- **F.** This is for phones on an access port.

*Objective 2.2.* Reread [29.7 in L29](L29_bordo_rete.md#l29_7) and [32.5 in L32](L32_etherchannel.md#l32_5).

<a id="s-v-l68-65"></a>
### Solution V-L68-65

**Answer: path 1, cost 30; path 2, cost 110. Path 1 goes into the table.**

- The reference is in Mbit/s: 10,000. Cost at 1 Gbit/s = 10,000 ÷ 1,000 = **10**; at 100 Mbit/s = 10,000 ÷ 100 = **100**.
- Path 1: 10 + 10 + 10 = **30**.
- Path 2: 100 + 10 = **110**.

**Common mistakes:** choosing path 2 because it has fewer routers: OSPF does not count hops. Using the default reference of 100 Mbit/s: the costs would be 3 and 2, and the slower path would win. This is why you raise the reference bandwidth, and why you do it on every router.

*Objective 3.3.* Reread [39.5 in L39](L39_ospf.md#l39_5).

<a id="s-v-l68-66"></a>
### Solution V-L68-66

**Correct answer: B.**

- **A.** Nothing suggests this: the route also names the interface, and the only reason it is not in the table is that the first route is still there.
- **B.** Correct. A static route disappears if the interface goes down or if the next hop can no longer be resolved, not if the router at the other end stops working.
- **C.** It can have one: this is the most common use of floating static routes.
- **D.** 10 is higher than 1, the default distance: that is enough to keep the route as a backup.

*Objective 3.2.* Reread [37.7 in L37](L37_statiche_ipv4.md#l37_7).

<a id="s-v-l68-67"></a>
### Solution V-L68-67

**Answer: (a) 256; (b) `2001:db8:b20e:4c00::/64`; (c) `2001:db8:b20e:4cff::/64`.**

- Between /56 and /64 there are 64 − 56 = 8 bits: 2⁸ = **256** networks.
- 8 bits are **two hexadecimal digits**: the last two of the fourth group, from `00` to `ff`. The first two, `4c`, are set by the provider.

**Common mistakes:** counting up to `4c99` instead of `4cff`, as if the digits were decimal; changing the whole fourth group, as you would with a /48.

*Objective 1.4.* Reread [19.2 in L19](L19_ipv6_prefissi.md#l19_2).

<a id="s-v-l68-68"></a>
### Solution V-L68-68

**Answer: [1] `2`; [2] `sticky`; [3] `restrict`.**

- **[1]** The default value is 1: for two addresses, you have to set it.
- **[2]** `sticky` learns the addresses and writes them to the running-config. To keep them after a reload, save the configuration.
- **[3]** `restrict` drops, counts, and reports. `protect` would drop silently; `shutdown`, the default, would shut down the port.

The last line is the one that **turns on** port security: without it, the others are in the configuration but do nothing.

*Objective 4.7.* Reread [57.3 in L57](L57_port_security.md#l57_3), [57.4 in L57](L57_port_security.md#l57_4), and [57.6 in L57](L57_port_security.md#l57_6).

<a id="s-v-l68-69"></a>
### Solution V-L68-69

**1–b, 2–c, 3–d, 4–a.**

| | Match |
| --- | --- |
| 1–b | TCP to `203.0.113.80`, port 80 → implicit `deny` |
| 2–c | TCP to `203.0.113.80`, port 443 → entry 30 |
| 3–d | TCP to `10.75.60.15`, port 443 → entry 20 |
| 4–a | UDP to `10.75.99.53`, port 53 → entry 10 |

- Traffic to the internal DNS server is permitted by entry 10, **before** the general deny for the internal network.
- HTTPS to `10.75.60.15` is stopped by entry 20: entry 30 would permit it, but it comes later.
- HTTPS to the Internet matches neither entry 10 nor entry 20, and entry 30 permits it.
- Port 80 matches no entry: the implicit deny at the end stops it.

**Common mistake:** stopping at the entry that seems to be about the service, without reading the ones before it.

*Objective 4.6.* Reread [55.2 in L55](L55_acl_standard.md#l55_2) and [56.4 in L56](L56_acl_estese.md#l56_4).

<a id="s-v-l68-70"></a>
### Solution V-L68-70

**Correct answer: D.**

- **A.** The election would disappear, but so would the neighbor: no Hellos, no adjacency.
- **B.** It affects who wins, but it does not remove the election: with equal priorities, the router ID would decide.
- **C.** The election still takes place: the other router becomes the DR.
- **D.** Correct. On a point-to-point network there is no election. Change the network type on **both** sides so that they match.

*Objective 3.3.* Reread [40.2 in L40](L40_ospf_reti.md#l40_2) and [40.8 in L40](L40_ospf_reti.md#l40_8).

<a id="s-v-l68-71"></a>
### Solution V-L68-71

**Correct answer: B.**

- **A.** AH checks integrity but does not encrypt.
- **B.** Correct. It encrypts the contents and leaves the original IP header in front: the two servers themselves are the endpoints of the protection.
- **C.** It encrypts, but it adds a second IP header that is not needed here: more bytes than necessary.
- **D.** It does not encrypt, and it also adds the new header.

*Objective 4.5.* Reread [59.4 in L59](L59_vpn_ipsec.md#l59_4).

<a id="s-v-l68-72"></a>
### Solution V-L68-72

**Correct answer: A.**

- **A.** Correct. A class 4 access point needs 30 W, and only 13.8 W are left. That is not even enough for the 15.4 W that some switches assign at first, before the device asks for more with CDP or LLDP. The switch denies power (`power-deny`). You need an injector, another switch, or a larger power supply.
- **B.** *Admin* is `auto`: the port would supply power if there were any left.
- **C.** It is the same model as the first two, which are class 4 and work.
- **D.** *Max* is 30 W, as on the ports of the first two.

*Objective 2.2.* Reread [29.5 in L29](L29_bordo_rete.md#l29_5).

<a id="s-v-l68-73"></a>
### Solution V-L68-73

**Correct answers: B, E.**

- **A.** At 2 km and 1 Gbit/s, multimode is not enough: the fiber already in place is the right one.
- **B.** Correct. Both ends must use the same standard, one suited to single-mode fiber: LX.
- **C.** SX is made for multimode and for a few hundred meters: it suits neither this fiber nor a distance of 2 km.
- **D.** Two swaps cancel each other out: you are back to TX facing TX.
- **E.** Correct. The transmitter on one side must reach the receiver on the other.

*Objective 1.1.* Reread [10.3 in L10](L10_fibra_e_moduli.md#l10_3) and [10.6 in L10](L10_fibra_e_moduli.md#l10_6).

<a id="s-v-l68-74"></a>
### Solution V-L68-74

**Correct answer: B.**

- **A.** The log is about an interface losing its **link**: routes belong to a higher layer.
- **B.** Correct. The physical link goes down (`%LINK-3-UPDOWN`) and comes back on its own, several times: it is a loose connection, or a neighbor that keeps restarting or has a faulty port.
- **C.** A wrong VLAN does not bring the link down: the port would stay `up/up`.
- **D.** A `shutdown` would leave `administratively down` and a `%LINK-5-CHANGED` message, and the port would not come back up on its own after a few seconds.

*Objective 2.4.* Reread [46.2 in L46](L46_syslog_ntp.md#l46_2) and [26.7 in L26](L26_interfacce.md#l26_7).

<a id="s-v-l68-75"></a>
### Solution V-L68-75

**Correct answer: D.**

- **A.** In LLDP a switch is **B**; **S** means *Station*. In CDP the letters are different.
- **B.** `B,W` is normal for an access point: the **W** stands for WLAN.
- **C.** A PC often announces nothing with LLDP: its absence proves nothing.
- **D.** Correct. The capability is **B** (*bridge*), not **T**: there is an undocumented switch there. The phone may be behind it, but it is not connected directly.

*Objective 2.3.* Reread [33.3 in L33](L33_cdp_lldp.md#l33_3) and [33.4 in L33](L33_cdp_lldp.md#l33_4).

<a id="s-v-l68-76"></a>
### Solution V-L68-76

**Answer: [1] `ip dhcp excluded-address 10.75.30.1 10.75.30.20`; [2] `10.75.30.0 255.255.255.0` (`10.75.30.0 /24` is fine too); [3] `default-router 10.75.30.1`.**

- **[1]** The exclusion is a **global** command, with the first and last addresses of the range.
- **[2]** The pool needs the **network** address and the mask, not the range to hand out.
- **[3]** `default-router` is the name IOS gives to the clients' gateway.

**Common mistakes:** using the wildcard mask `0.0.0.255` in `network`, as in OSPF; writing `ip default-gateway`, which is for a Layer 2 switch and not for the pool; forgetting the exclusion, so that the router can offer an address already used by a printer.

*Objective 1.7.* Reread [43.5 in L43](L43_dhcpv4.md#l43_5).

<a id="s-v-l68-77"></a>
### Solution V-L68-77

**Correct answers: A, D, E.**

- **A.** Correct. Severity 2 (*critical*): it is sent.
- **B.** Severity 5: it does not reach the server, so from there you could not tell who changed the configuration.
- **C.** Severity 5 (*notifications*): it is past the threshold.
- **D.** Correct. Severity 4 (*warnings*): this is exactly the threshold, and the threshold is included.
- **E.** Correct. Severity 3 (*errors*): more serious than 4, so it is sent.

A threshold lets through its own level and all the more serious ones, that is, those with a **lower** number.

*Objective 5.6.* Reread [46.3 in L46](L46_syslog_ntp.md#l46_3) and [46.4 in L46](L46_syslog_ntp.md#l46_4).

<a id="s-v-l68-78"></a>
### Solution V-L68-78

**Correct answers: B, C, E.**

- **A.** This is for managing a switch that does **not** route.
- **B.** Correct. With both SVIs up and `ip routing`, the two networks are connected routes and the switch routes between them.
- **C.** Correct. Each network needs its own gateway.
- **D.** This is used on a **router's** subinterfaces, not on access ports.
- **E.** Correct. Without it, the switch has the addresses but does not forward packets between the networks.

*Objective 2.1.* Reread [36.5 in L36](L36_inter_vlan.md#l36_5).

<a id="s-v-l68-79"></a>
### Solution V-L68-79

**Correct order: E, F, A, D, C, B.**

1. Port LED and link status (**E**)
2. The PC's address and mask (**F**)
3. Ping the gateway (**A**)
4. Ping an external IP address (**D**)
5. Resolve a name with `nslookup` (**C**)
6. Open the site in the browser (**B**)

Each step relies on the one before it: without a link there is no address, without an address you cannot reach the gateway, and so on up to the application. The **last step that worked** tells you where to look: if the ping to the external IP address works and `nslookup` does not, the problem is DNS. One exception to remember: a ping that fails may also mean that ICMP is being **filtered**.

*Objective 1.6.* Reread [23.6 in L23](L23_client.md#l23_6) and [52.2 in L52](L52_client_non_connessi.md#l52_2).

<a id="s-v-l68-80"></a>
### Solution V-L68-80

**Answer: [1] `128`; [2] `GigabitEthernet0/0/1` (or the abbreviation `g0/0/1`); [3] `fe80::2`.**

- **[1]** A single IPv6 host is a **/128**, like the /32 in IPv4.
- **[2]** The same link-local address can exist on several links: with a link-local next hop, the interface is **mandatory**.
- **[3]** First the interface, then the next hop.

**Common mistakes:** `/64`, which is the whole network; writing only `fe80::2`, which IOS rejects, asking for the interface; swapping the two parameters.

*Objective 3.2.* Reread [38.5 in L38](L38_statiche_ipv6.md#l38_5) and [38.4 in L38](L38_statiche_ipv6.md#l38_4).

<a id="s-v-l68-81"></a>
### Solution V-L68-81

**Answer: 16384.**

- 20520 = priority + VLAN: 20520 − 40 = **20480**, that is, 5 × 4096.
- To win whatever the MAC address is, you need a **lower** priority; the allowed values are multiples of 4096, and the next one down is 4 × 4096 = **16384**.
- The output will show 16384 + 40 = 16424.

**Common mistakes:** 20480, which gives a tie and lets the lowest MAC address decide; 20519 or 20479, which IOS rejects because they are not multiples of 4096; 24576, the value you remember from `root primary`, which here is higher than the root's.

*Objective 2.5.* Reread [31.4 in L31](L31_rapid_pvst.md#l31_4) and [30.4 in L30](L30_stp.md#l30_4).

<a id="s-v-l68-82"></a>
### Solution V-L68-82

**Correct answer: D.**

- **A.** A console cable has a different wire arrangement: swapping 1-2 with 3-6 is not what identifies it.
- **B.** The swap is regular, pair for pair: it is the signature of a crossover cable, not of an assembly mistake.
- **C.** In a straight-through cable, each pin goes to the same number: 1 to 1, 2 to 2.
- **D.** Correct. Pairs 1-2 and 3-6 are swapped: one end is T568A, the other T568B. The transmit side of one device meets the receive side of the other.

*Objective 1.1.* Reread [9.4 in L09](L09_rame.md#l09_4) and [9.5 in L09](L09_rame.md#l09_5).

<a id="s-v-l68-83"></a>
### Solution V-L68-83

**Correct answer: A.**

- **A.** Correct. `*ROOT_Inc` means *root-inconsistent*. The port recovers on its own when the better BPDUs stop: you need to find the switch that is sending them.
- **B.** Its sign is `*LOOP_Inc`, and the problem is the opposite: BPDUs that **disappear**.
- **C.** A backup path has the *Altn* role and the `BLK` state, with no asterisk and no warnings.
- **D.** BPDU guard puts the port in the **err-disabled** state, and you would not see it here with the *Desg* role.

*Objective 2.5.* Reread [31.7 in L31](L31_rapid_pvst.md#l31_7).

<a id="s-v-l68-84"></a>
### Solution V-L68-84

**Correct answer: B.**

- **A.** Administrative distance is compared only between routes to the **same** prefix. Here the prefixes are different.
- **B.** Correct. The /25 goes from .128 to .255 and contains .200: it is longer than the /24 and wins, even against a connected route.
- **C.** Traffic is shared only between routes to the **same** prefix, normally with the same metric (ECMP). Here the prefixes are different.
- **D.** Overlapping networks can be in the table together: the longest prefix match rule decides.

In real life, a table like this almost always points to an addressing mistake: another router is advertising half of a network that is directly connected to your router.

*Objective 3.1.* Reread [34.4 in L34](L34_router_decide.md#l34_4) and [34.5 in L34](L34_router_decide.md#l34_5).

<a id="s-v-l68-85"></a>
### Solution V-L68-85

**Correct answer: B.**

- **A.** They would all have full privileges, and you would have to manage the users switch by switch.
- **B.** Correct. Keeping the three As separate lets you authorize every single command, and accounting records them.
- **C.** It decides who gets **onto the network**, not what an administrator can type in the CLI.
- **D.** RADIUS encrypts only the password; it also combines authentication and authorization, with no control over individual commands.

*Objective 4.1.* Reread [54.4 in L54](L54_aaa.md#l54_4).

<a id="s-v-l68-86"></a>
### Solution V-L68-86

**Correct answer: D.**

- **A.** `255.255.255.0` covers both the PC and the real gateway, `10.75.20.1`.
- **B.** *DHCP Enabled: Yes* says the opposite.
- **C.** The PC did receive an address, but not from the official server.
- **D.** Correct. The *DHCP Server* line does not show `10.75.99.10`, and the gateway and DNS server both point to the same intruder. You can track it down by looking up its MAC address in the switch's MAC address table.

*Objective 1.6.* Reread [23.3 in L23](L23_client.md#l23_3) and [58.2 in L58](L58_snooping_dai.md#l58_2).

<a id="s-v-l68-87"></a>
### Solution V-L68-87

**Answer: [1] `quarzo_switches`; [2] `ios_command`; [3] `commands`.**

- **[1]** `hosts` names the inventory group that the play works on.
- **[2]** `ios_command` runs `show` commands and the like, without entering configuration mode.
- **[3]** The `ios_command` module takes its list in `commands`.

**Common mistakes:** using `ios_config` with `lines`, the pair that **changes** the configuration: `show vlan brief` is not a configuration line. Mixing the two pairs, for example `ios_command` with `lines`.

*Objective 5.5.* Reread [62.7 in L62](L62_ansible.md#l62_7) and [62.6 in L62](L62_ansible.md#l62_6).

<a id="s-v-l68-88"></a>
### Solution V-L68-88

**Correct answer: C.**

- **A.** The router never receives the PC's request, so its routing table does not come into play yet.
- **B.** An IP ACL does not stop ARP requests, and here those are what goes unanswered.
- **C.** Correct. The ARP request is a broadcast, so it stays in the VLAN of the port. If the new wall jack is in another VLAN, the gateway of VLAN 40 does not hear it.
- **D.** The PC has not got as far as asking for a name: it does not even have the gateway's MAC address.

*Objective 2.4.* Reread [20.3 in L20](L20_arp.md#l20_3), [27.5 in L27](L27_vlan.md#l27_5), and [65.6 in L65](L65_troubleshooting.md#l65_6).

<a id="s-v-l68-89"></a>
### Solution V-L68-89

**1–a, 2–e, 3–d, 4–c, 5–b.**

| | Match |
| --- | --- |
| 1–a | An IPv6-only client cannot open the website; IPv4 clients can → AAAA |
| 2–e | A reverse lookup on one of the museum's addresses returns an old name → PTR |
| 3–d | After a change of DNS provider, the whole zone is still served by the old DNS servers → NS |
| 4–c | `shop.ardesia.example` is an alias of the online store, which has changed its name → CNAME |
| 5–b | Mail sent to the domain no longer arrives; the website works → MX |

**How to tell them apart:** **MX** points a domain's mail to a name; **CNAME** points a name to another name; **AAAA** points a name to an IPv6 address; **NS** says which servers answer for the zone; **PTR** goes the other way, from an address to a name.

*Objective 4.4.* Reread [44.5 in L44](L44_dns.md#l44_5).

<a id="s-v-l68-90"></a>
### Solution V-L68-90

**Answer: greenhouses `10.75.12.0/26`; store `10.75.12.64/27`; office `10.75.12.96/28`; first free address `10.75.12.112`.**

- 50 hosts: you need 6 bits (62 usable addresses) → **/26**, from .0 to .63.
- 25 hosts: you need 5 bits (30 usable addresses) → **/27**, from .64 to .95.
- 10 hosts: you need 4 bits (14 usable addresses) → **/28**, from .96 to .111.
- The next block can start at **.112**.

**Common mistakes:** giving the office a /27, thinking that 16 − 2 is too few for 10 hosts: 14 is enough. Starting with the smallest network and ending up with blocks that are not aligned.

*Objective 1.3.* Reread [17.2 in L17](L17_subnetting_3.md#l17_2) and [17.3 in L17](L17_subnetting_3.md#l17_3).

<a id="s-v-l68-91"></a>
### Solution V-L68-91

**Correct answer: B.**

- **A.** The link-local address is **always** there, alongside the global one.
- **B.** Correct. The PC uses the source address of the advertisement, which is `fe80::…`. The `%12` only identifies the PC's own interface.
- **C.** That is the rule you know from IPv4. In IPv6 the gateway is normally a link-local address, valid on that link.
- **D.** The two protocols are independent: without an IPv6 gateway, the PC could not leave its network over IPv6.

*Objective 1.4.* Reread [23.7 in L23](L23_client.md#l23_7) and [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

<a id="s-v-l68-92"></a>
### Solution V-L68-92

**Correct answer: A.**

- **A.** Correct. Router Advertisements that arrive on a port with the *host* role are dropped: only the router can announce itself.
- **B.** It reacts to STP BPDUs, which means to a switch, not to a fake router.
- **C.** It checks DHCP**v4** messages. Here the gateway comes from an IPv6 advertisement.
- **D.** It checks ARP messages, which do not exist in IPv6.

*Objective 4.7.* Reread [58.7 in L58](L58_snooping_dai.md#l58_7).

<a id="s-v-l68-93"></a>
### Solution V-L68-93

**Correct answers: B, E, F.**

- **A.** At 2.4 GHz, such a wide channel takes up much of the band and increases overlap.
- **B.** Correct. Small cells: fewer clients in each one, and less interference between them.
- **C.** It does not lighten the load on the cell: the access points still send their *beacons*, just without the name. And it is no protection: the name appears in plaintext in other frames.
- **D.** The 200 clients would share the airtime of a single cell, and the phones, which transmit with less power, could not make their replies heard from far away.
- **E.** Correct. More free channels mean more conversations at the same time.
- **F.** Correct. It is how you get the largest number of cells without overlap in that band.

*Objective 1.5.* Reread [49.9 in L49](L49_wifi_radio.md#l49_9) and [49.5 in L49](L49_wifi_radio.md#l49_5).

<a id="s-v-l68-94"></a>
### Solution V-L68-94

**Correct answer: C.**

- **A.** The port is already `connected`.
- **B.** Many printers run at 100 Mbit/s: the speed is negotiated and does not prevent communication.
- **C.** Correct. The *Vlan* column shows 1, the default: the printer has an address from VLAN 40 but sits on another network.
- **D.** A printer uses only one VLAN, untagged: it needs an access port.

*Objective 2.2.* Reread [27.5 in L27](L27_vlan.md#l27_5) and [29.3 in L29](L29_bordo_rete.md#l29_3).

<a id="s-v-l68-95"></a>
### Solution V-L68-95

**Correct answer: A.**

- **A.** Correct. The /29 runs from .40 to .47, so the host addresses are .41 to .46. Take away .41, which belongs to the provider, and .46 is free.
- **B.** It is the network address of the next block.
- **C.** It is the broadcast address of the block.
- **D.** It is the first host address: the provider already uses it.

*Objective 1.3.* Reread [15.6 in L15](L15_subnetting_1.md#l15_6) and [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

<a id="s-v-l68-96"></a>
### Solution V-L68-96

**Correct answer: D.**

- **A.** `collisions` are normal in half duplex; **late** collisions, after the first 64 bytes, are not.
- **B.** The two ends are set the same way, to half: there is no difference between them.
- **C.** With different speeds the link would stay down, and here it is `up/up`.
- **D.** Correct. With the same duplex at both ends, late collisions show that the signal takes too long to travel along the cable; the CRC errors and the move of the control unit confirm it.

*Objective 1.1.* Reread [26.5](L26_interfacce.md#l26_5) and [26.7 in L26](L26_interfacce.md#l26_7), and [9.3 in L09](L09_rame.md#l09_3).

<a id="s-v-l68-97"></a>
### Solution V-L68-97

**Correct answer: A.**

- **A.** Correct. `0 input errors, 0 CRC` clears the cable of blame. `Total output drops` counts the frames dropped because the output queue was full. Before you act, clear the counters and see whether they grow.
- **B.** The math is right, but those 20,480 are not input errors: they are **output** drops.
- **C.** Work based on a false diagnosis costs you an outage and leaves the real problem where it is.
- **D.** Old counters call for caution, but “zero errors since the beginning” does tell you something: the cable is not corrupting frames.

*Objective 2.4.* Reread [26.5 in L26](L26_interfacce.md#l26_5) and [64.6 in L64](L64_ai_agentica.md#l64_6).

<a id="s-v-l68-98"></a>
### Solution V-L68-98

**Correct answers: B, C, D.**

- **A.** It offers files over TFTP, with no users and no encryption: it is a different service.
- **B.** Correct. SCP asks for a username and password, and the router accepts only a user with level 15 who is authorized to open the session.
- **C.** Correct. It turns on the router's SCP server. You would not need it for copies started **from** the router.
- **D.** Correct. SCP runs inside SSH, on TCP port 22.
- **E.** It is the TFTP port.

*Objective 4.2.* Reread [48.3 in L48](L48_configurazioni_software.md#l48_3) and [48.4 in L48](L48_configurazioni_software.md#l48_4).

<a id="s-v-l68-99"></a>
### Solution V-L68-99

**Correct answer: C.**

- **A.** It would silence the message, not solve the problem: the two VLANs would keep mixing.
- **B.** The message would disappear, but that would break the museum's rule.
- **C.** Correct. The native VLAN of the local port is 1, the default: `show interfaces trunk` tells you so, and in the message it is the number in parentheses next to the port. This is the side that has to be brought back in line with the rule.
- **D.** That side already has 999: it is the other number in parentheses.

*Objective 2.1.* Reread [28.4 in L28](L28_trunk.md#l28_4) and [28.5 in L28](L28_trunk.md#l28_5).

<a id="s-v-l68-100"></a>
### Solution V-L68-100

**Answer: 20 Mbit/s, which is 20% of the interface speed.**

- Difference: 1,950,000,000 − 1,200,000,000 = **750,000,000 bytes** in 300 seconds.
- In bits: 750,000,000 × 8 = 6,000,000,000 bits; ÷ 300 s = 20,000,000 bit/s = **20 Mbit/s**.
- Utilization: 20 ÷ 100 = **20%**.

**Common mistakes:** 2.5, if you forget to multiply by 8 (those are megabytes per second); using the value of the counter instead of the **difference** between two readings.

*Objective 5.4.* Reread [47.3 in L47](L47_snmp.md#l47_3).

<a id="s-v-l68-101"></a>
### Solution V-L68-101

**Answer: [1] `add 40`; [2] `999`; [3] `nonegotiate`.**

- **[1]** Without `add`, the list is **replaced**: only VLAN 40 would still be allowed. `10,20,40,999` would give the same final list too, but it rewrites everything instead of adding: the task calls for `add 40`.
- **[2]** The native VLAN must be the same at both ends.
- **[3]** `nonegotiate` stops the DTP messages. On its own, `mode trunk` makes the port a trunk, but the port keeps sending them.

*Objective 2.1.* Reread [28.5 in L28](L28_trunk.md#l28_5) and [28.6 in L28](L28_trunk.md#l28_6).

<a id="s-v-l68-102"></a>
### Solution V-L68-102

**Correct answer: C.**

- **A.** The data can be right and the **remedy** wrong: you check the data and the recommendation separately.
- **B.** The time of day does not change the effect: without STP, the redundant links form a loop.
- **C.** Correct. Start from the port they arrive on. Removing STP hides the symptom and opens the door to a broadcast storm. The changes may come from a port that keeps going down and up, or from a port toward a PC without PortFast.
- **D.** The report of the 41 changes is useful. Keep the report and reject the action.

*Objective 5.1.* Reread [64.6 in L64](L64_ai_agentica.md#l64_6) and [30.2 in L30](L30_stp.md#l30_2).

<a id="s-v-l68-103"></a>
### Solution V-L68-103

**Correct answer: D.**

- **A.** The inside port is the same, but the translation for 5063 is a different entry.
- **B.** That is the UDP entry toward the DNS server, with port 5065.
- **C.** The router also restores the PC's original **port**: 51204.
- **D.** Correct. Port 5064 points to the second entry: the router rewrites the destination address and port with the values in the *Inside local* column.

*Objective 4.3.* Reread [45.6 in L45](L45_nat.md#l45_6).

<a id="s-v-l68-104"></a>
### Solution V-L68-104

**Correct answer: D.**

- **A.** The signal is 7 dB below the reference value.
- **B.** −74 − (−95) = 21 dB, less than the 25 required.
- **C.** −74 dBm is **weaker** than −67, and the SNR is 21 dB.
- **D.** Correct. Signal −74 dBm (you need −67) and SNR 21 dB (you need 25): the phones need an access point that is closer, or better placed with respect to the obstacles.

*Objective 1.5.* Reread [49.4 in L49](L49_wifi_radio.md#l49_4) and [49.3 in L49](L49_wifi_radio.md#l49_3).

<a id="s-v-l68-105"></a>
### Solution V-L68-105

**Answer: [1] `0.0.15.255`; [2] `5`; [3] `overload`.**

- **[1]** Mask /20 = `255.255.240.0`; 255 − 240 = 15, so the wildcard is `0.0.15.255`.
- **[2]** It is the number of the ACL that selects what to translate.
- **[3]** `overload` turns on PAT: many devices behind a single address, told apart by their ports.

**Common mistakes:** writing the mask in the ACL; using `0.0.0.255`, which selects only `10.75.16.x`; forgetting `overload`, the word that lets everyone share the address. In this form some versions may add it on their own (L45), but always type it yourself.

*Objective 4.3.* Reread [45.5 in L45](L45_nat.md#l45_5).

<a id="s-v-l68-106"></a>
### Solution V-L68-106

**Correct order: F, B, A, E, D, C.**

1. The standby router no longer hears the hellos. (**F**)
2. On the standby router, the *hold* time expires. (**B**)
3. The standby router moves to the *Active* state. (**A**)
4. The new active router sends a gratuitous ARP with the virtual MAC address. (**E**)
5. The switches update the port that leads to the virtual MAC address. (**D**)
6. The PCs' frames for the gateway reach the new active router. (**C**)

With the default timers (hello 3 s, hold 10 s), the interruption lasts about ten seconds. **Nothing** changes for the PCs: same gateway and same virtual MAC address. The gratuitous ARP is mostly for the switches, which have to learn the new location of that MAC address.

*Objective 3.4.* Reread [42.3 in L42](L42_hsrp_vrrp.md#l42_3) and [42.6 in L42](L42_hsrp_vrrp.md#l42_6).

<a id="s-v-l68-107"></a>
### Solution V-L68-107

**Correct answer: C.**

- **A.** A global next hop is valid, and the router has found it: the route is in the table.
- **B.** The route is already in the table: the problem is that it describes another network.
- **C.** Correct. `6` and `60` are different groups: `0006` and `0060`. You can leave out only the **leading** zeros.
- **D.** You can never leave out the trailing zeros of a group.

*Objective 3.2.* Reread [38.6 in L38](L38_statiche_ipv6.md#l38_6) and [18.3 in L18](L18_ipv6.md#l18_3).

<a id="s-v-l68-108"></a>
### Solution V-L68-108

**Correct answer: C.**

- **A.** It would skip the waiting time and make things worse: it is for ports toward end devices.
- **B.** It reacts when a BPDU **arrives** on an edge port. Here the problem is that BPDUs no longer arrive.
- **C.** Correct. If BPDUs disappear on a root or alternate port, loop guard puts the port in the *loop-inconsistent* state instead of letting it forward.
- **D.** It reacts to BPDUs that are **better** than the root's, on designated ports.

*Objective 2.5.* Reread [31.7 in L31](L31_rapid_pvst.md#l31_7) and [31.6 in L31](L31_rapid_pvst.md#l31_6).

<a id="s-v-l68-109"></a>
### Solution V-L68-109

**Correct answers: A, C, E.**

- **A.** Correct. Two next hops with the same distance and the same cost: the router uses both (ECMP).
- **B.** A backup would not appear in the table: here both are listed because they are equal.
- **C.** Correct. `O*E2` is an external default route brought into OSPF, for example with `default-information originate`.
- **D.** A /20 covers 16 values of the third octet: it ends at `10.75.79.255`.
- **E.** Correct. The brackets show the administrative distance, 110, and the metric, 12.

*Objective 3.1.* Reread [34.3 in L34](L34_router_decide.md#l34_3), [39.5](L39_ospf.md#l39_5), and [39.10 in L39](L39_ospf.md#l39_10).

<a id="s-v-l68-110"></a>
### Solution V-L68-110

**Correct answer: B.**

- **A.** The backup cable has a designated port too; only the other end is blocked.
- **B.** Correct. The two switches advertise the same cost to the root, 4. When the cost is equal, the bridge ID decides: the priorities are the same, and `0c75.bd3e…` is lower than `0c75.bd40…`.
- **C.** In a tie, the **lowest** bridge ID wins.
- **D.** Each link has **only one** designated port: two would bring the loop back.

*Objective 2.5.* Reread [30.6 in L30](L30_stp.md#l30_6) and [30.4 in L30](L30_stp.md#l30_4).

<a id="s-v-l68-111"></a>
### Solution V-L68-111

**Correct answer: A.**

- **A.** Correct. The only method does not respond, and there is no alternative. The list needed `group GR-TACACS local`, ideally with a separate local-only list for the console.
- **B.** All the lines follow the same list, which includes no other methods.
- **C.** That would happen with the `none` method at the end of the list.
- **D.** The user exists, but the list never says to use it: `local` is missing.

*Objective 4.1.* Reread [54.5 in L54](L54_aaa.md#l54_5) and [54.7 in L54](L54_aaa.md#l54_7).

<a id="s-v-l68-112"></a>
### Solution V-L68-112

**Correct answers: A, B, C.**

- **A.** Correct. The gateway is on the multilayer switch, outside the host.
- **B.** Correct. Same VLAN, but the printer is outside the host.
- **C.** Correct. Different VLANs: the packet has to go out to the external gateway and come back in.
- **D.** Same VLAN and same vSwitch: the frame stays inside the host.
- **E.** It is a unicast frame between two VMs in the same VLAN: the vSwitch delivers it inside the host. A broadcast ARP request, on the other hand, would also go out on the cable.

*Objective 1.2.* Reread [60.4 in L60](L60_virtualizzazione.md#l60_4).

<a id="s-v-l68-113"></a>
### Solution V-L68-113

**Correct answers: A, B, D.**

- **A.** Correct. It is a secret, even though it is not the plaintext password: an attacker can take all the time they need to crack it.
- **B.** Correct. They identify the network: replace them consistently, for example with documentation addresses.
- **C.** It helps you get the right commands. A version number is enough, without saying who owns the device.
- **D.** Correct. The community string is a credential: it never leaves the company.
- **E.** It is a public command and is needed for the diagnosis.

*Objective 5.2.* Reread [63.4 in L63](L63_prompt_ai.md#l63_4) and [63.5 in L63](L63_prompt_ai.md#l63_5).

<a id="s-v-l68-114"></a>
### Solution V-L68-114

**Correct answer: B.**

- **A.** It is the **network** address of that block, and the block overlaps anyway.
- **B.** Correct. The /25 on G0/0/1 ends at .127: the block from .128 to .159 is the first free one, and .129 is its first host address.
- **C.** .65 is still on the network of G0/0/1, which runs from .0 to .127.
- **D.** Changing the mask is not enough: .97 is still inside the /25 on G0/0/1.

*Objective 1.3.* Reread [35.3 in L35](L35_primo_router.md#l35_3) and [15.6 in L15](L15_subnetting_1.md#l15_6).

<a id="s-v-l68-115"></a>
### Solution V-L68-115

**Correct answers: A, C, D.**

- **A.** Correct. Without it, the router does not route IPv6 and OSPFv3 does not start.
- **B.** Neighbors talk to each other using **link-local** addresses: a global prefix on the link is not required.
- **C.** Correct. The router ID is 32 bits long: with no IPv4 address at all, the router cannot choose one on its own.
- **D.** Correct. It is the command that turns on OSPFv3 on each interface, LANs included.
- **E.** In this OSPFv3 configuration, the `network` command does not exist: you enable the protocol interface by interface.

*Objective 3.3.* Reread [41.3 in L41](L41_ospfv3.md#l41_3), [41.5 in L41](L41_ospfv3.md#l41_5), and [41.4 in L41](L41_ospfv3.md#l41_4).

<a id="s-v-l68-116"></a>
### Solution V-L68-116

**Correct answer: C.**

- **A.** It directs **incoming** mail, which works.
- **B.** It would be in the provider's zone, and it would not change the reverse answer.
- **C.** Correct. It must return `mail.quarzo.example`, to match the name the server uses to introduce itself. The change is usually made by whoever manages the address block, which is the provider.
- **D.** It already points to the right address.

*Objective 4.4.* Reread [44.5 in L44](L44_dns.md#l44_5).

<a id="s-v-l68-117"></a>
### Solution V-L68-117

**Correct answer: C.**

- **A.** It is a 32-bit number written like an IPv4 address: it can be the address of an interface, but it does not have to be.
- **B.** `0.0.0.3` matches the link's /30, which contains `10.75.255.5`.
- **C.** Correct. You use `no passive-interface GigabitEthernet0/0/0`. A passive interface does not send Hellos and ignores the ones it receives: without Hellos, there is no neighbor. On the LAN, G0/0/1, passive is the right setting.
- **D.** The area must be **the same** at both ends of the link.

*Objective 3.3.* Reread [39.7 in L39](L39_ospf.md#l39_7) and [40.6 in L40](L40_ospf_reti.md#l40_6).

<a id="s-v-l68-118"></a>
### Solution V-L68-118

**Correct answer: A.**

- **A.** Correct. Remove `ip helper-address 10.75.99.10` from G0/0/0 and enter it on G0/0/1: the relay listens for broadcasts from the **clients**, so it belongs on the interface that receives them.
- **B.** `ip helper-address` specifies the **server**, not the router itself.
- **C.** You would create a second server with the same address range. The right pool already exists.
- **D.** It would work, but there is no need: the relay exists precisely to avoid this.

*Objective 1.7.* Reread [43.7 in L43](L43_dhcpv4.md#l43_7).

<a id="s-v-l68-119"></a>
### Solution V-L68-119

**1–c, 2–d, 3–a, 4–b.**

| | Match |
| --- | --- |
| 1–c | `10.80.100.7` → `10.75.255.14` |
| 2–d | `10.83.4.7` → `10.75.255.6` |
| 3–a | `10.84.4.7` → `10.75.255.2` |
| 4–b | `10.80.120.7` → `10.75.255.10` |

- `10.80.96.0/20` runs from 10.80.96.0 to 10.80.111.255: in the third octet it covers 100, not 120.
- `10.80.64.0/18` runs from 10.80.64.0 to 10.80.127.255: in the third octet it covers 120. It also covers 100, but for that destination the /20 is more specific.
- `10.80.0.0/14` runs from 10.80.0.0 to 10.83.255.255: it contains 10.83.4.7, not 10.84.4.7.
- For `10.84.4.7`, only the default route is left.

**Common mistake:** choosing the static route, or the one with the lowest metric, before you compare the prefixes. Between different prefixes, the prefix length decides **first**.

*Objective 3.1.* Reread [34.4 in L34](L34_router_decide.md#l34_4).

<a id="s-v-l68-120"></a>
### Solution V-L68-120

**Correct answer: A.**

- **A.** Correct. `0000.0c9f.f` and then the group in three hexadecimal digits: `014` = 16 + 4 = **20**.
- **B.** Version 1 uses `0000.0c07.ac`, followed by two hexadecimal digits.
- **C.** The VRRP virtual MAC address starts with `0000.5e00.01`.
- **D.** The `0000.0c9f.f` format is reserved for HSRP **virtual** MAC addresses.

*Objective 3.4.* Reread [42.3 in L42](L42_hsrp_vrrp.md#l42_3) and [42.7 in L42](L42_hsrp_vrrp.md#l42_7).

---

<a id="l68_10"></a>
## 68.10 After the practice exam

You have a sheet with 60 results. On its own, the total tells you little. The four steps that follow turn it into a study plan.

<a id="l68_10_1"></a>
### 1. The grid by domain

Copy your correct answers into the grid, one practice exam at a time. The numbers in parentheses are the maximums. To find the domain of each question, use Table 68.8.

<a id="t-l68-07"></a>
**Table 68.7 · T-L68-07** · the scoring grid (copy it into your notebook)

| Domain | Exam A: correct | % | Exam B: correct | % | Wrong and “sure” (A + B) |
| --- | --- | --- | --- | --- | --- |
| 1 · Infrastructure and Connectivity | ___ (15) | | ___ (15) | | |
| 2 · Switching and Network Access | ___ (15) | | ___ (15) | | |
| 3 · IP Routing | ___ (12) | | ___ (12) | | |
| 4 · Network Services and Security | ___ (12) | | ___ (12) | | |
| 5 · AI, Operations, and Management | ___ (6) | | ___ (6) | | |
| **Total** | ___ (60) | | ___ (60) | | |

<a id="t-l68-08"></a>
**Table 68.8 · T-L68-08** · from the objectives to the questions and lessons (the number is the last part of the ID)

| Objective | Exam A | Exam B | Lessons |
| --- | --- | --- | --- |
| **1.1** Interfaces and cables | [25](#v-l68-25), [37](#v-l68-37), [55](#v-l68-55) | [73](#v-l68-73), [82](#v-l68-82), [96](#v-l68-96) | L09, L10, L26 |
| **1.2** Hypervisors, VMs, containers | [42](#v-l68-42) | [112](#v-l68-112) | L60 |
| **1.3** IPv4 and subnetting | [22](#v-l68-22), [28](#v-l68-28), [39](#v-l68-39) | [90](#v-l68-90), [95](#v-l68-95), [114](#v-l68-114) | L13–L17 |
| **1.4** IPv6 and EUI-64 | [46](#v-l68-46), [59](#v-l68-59) | [67](#v-l68-67), [91](#v-l68-91) | L18, L19 |
| **1.5** Wireless principles | [20](#v-l68-20), [52](#v-l68-52) | [93](#v-l68-93), [104](#v-l68-104) | L49, L51 |
| **1.6** Client connectivity | [11](#v-l68-11), [24](#v-l68-24) | [79](#v-l68-79), [86](#v-l68-86) | L23, L52 |
| **1.7** DHCPv4 | [17](#v-l68-17), [19](#v-l68-19) | [76](#v-l68-76), [118](#v-l68-118) | L43 |
| **2.1** L2/L3 interfaces, trunks, port channels, SVIs | [04](#v-l68-04), [30](#v-l68-30), [35](#v-l68-35), [43](#v-l68-43) | [61](#v-l68-61), [78](#v-l68-78), [99](#v-l68-99), [101](#v-l68-101) | L25, L26, L28, L32, L35, L36 |
| **2.2** Ports toward devices, PoE | [02](#v-l68-02), [15](#v-l68-15), [33](#v-l68-33) | [64](#v-l68-64), [72](#v-l68-72), [94](#v-l68-94) | L27, L29, L50 |
| **2.3** CDP and LLDP | [13](#v-l68-13) | [75](#v-l68-75) | L33 |
| **2.4** Diagnosis with `show`, ping, traceroute, captures | [12](#v-l68-12), [31](#v-l68-31), [38](#v-l68-38) | [74](#v-l68-74), [88](#v-l68-88), [97](#v-l68-97) | L20–L22, L26, L65 |
| **2.5** Rapid PVST+ | [08](#v-l68-08), [50](#v-l68-50), [56](#v-l68-56), [58](#v-l68-58) | [81](#v-l68-81), [83](#v-l68-83), [108](#v-l68-108), [110](#v-l68-110) | L30, L31 |
| **3.1** Routing table | [03](#v-l68-03), [21](#v-l68-21), [40](#v-l68-40) | [84](#v-l68-84), [109](#v-l68-109), [119](#v-l68-119) | L34 |
| **3.2** IPv4 and IPv6 static routes | [18](#v-l68-18), [47](#v-l68-47), [51](#v-l68-51) | [66](#v-l68-66), [80](#v-l68-80), [107](#v-l68-107) | L37, L38 |
| **3.3** OSPFv2 and OSPFv3 | [01](#v-l68-01), [07](#v-l68-07), [16](#v-l68-16), [32](#v-l68-32) | [65](#v-l68-65), [70](#v-l68-70), [115](#v-l68-115), [117](#v-l68-117) | L39–L41 |
| **3.4** HSRP and VRRP | [29](#v-l68-29), [45](#v-l68-45) | [106](#v-l68-106), [120](#v-l68-120) | L42 |
| **4.1** Local users and AAA | [05](#v-l68-05), [57](#v-l68-57) | [85](#v-l68-85), [111](#v-l68-111) | L25, L54 |
| **4.2** SCP and SFTP | [48](#v-l68-48) | [98](#v-l68-98) | L48 |
| **4.3** NAT and PAT | [06](#v-l68-06), [53](#v-l68-53) | [103](#v-l68-103), [105](#v-l68-105) | L45 |
| **4.4** DNS records | [41](#v-l68-41), [60](#v-l68-60) | [89](#v-l68-89), [116](#v-l68-116) | L44 |
| **4.5** IPsec VPNs | [54](#v-l68-54) | [71](#v-l68-71) | L59 |
| **4.6** IPv4 ACLs | [09](#v-l68-09), [36](#v-l68-36) | [62](#v-l68-62), [69](#v-l68-69) | L55, L56 |
| **4.7** Layer 2 security | [27](#v-l68-27), [44](#v-l68-44) | [68](#v-l68-68), [92](#v-l68-92) | L57, L58 |
| **5.1** Agentic AI | [49](#v-l68-49) | [102](#v-l68-102) | L64 |
| **5.2** Prompts for generative AI | [34](#v-l68-34) | [113](#v-l68-113) | L63 |
| **5.3** Management approaches | [14](#v-l68-14) | [63](#v-l68-63) | L61 |
| **5.4** SNMP | [26](#v-l68-26) | [100](#v-l68-100) | L47 |
| **5.5** Ansible | [10](#v-l68-10) | [87](#v-l68-87) | L62 |
| **5.6** Syslog | [23](#v-l68-23) | [77](#v-l68-77) | L46 |

<a id="l68_10_2"></a>
### 2. Reading the result

**Look at the domains before the total.** A 70% made up of five domains at 70% and a 70% made up of four good domains and one at 30% are two different situations, and they call for two different plans.

**Use the thresholds to plan your work, not to pass or fail yourself.** We chose the percentages in Table 68.9 to decide **what to study**. They are not the exam score, which Cisco does not publish, and they do not predict the result of the real exam.

<a id="t-l68-09"></a>
**Table 68.9 · T-L68-09** · what to do, domain by domain

| In the domain you have… | It means that… | What you do |
| --- | --- | --- |
| less than 60% | there is a gap, not a careless slip | go back over the lessons of the domain from the start, labs included; then redo their quizzes |
| between 60% and 80% | the basics are there, some topics are not | reread only the sections listed in the solutions; redo one lab per topic |
| more than 80% | the domain is solid | review the cards and check the answers that were correct but unsure |

**Be careful with small numbers.** Domain 5 has six questions: just **one** is worth almost 17 percentage points. In domains 1 and 2, one question is worth almost 7 points. Going from 10 to 11 out of 15 between exam A and exam B may be chance; going from 7 to 12 is a real improvement.

**Look at the last column.** Wrong answers that you were sure about matter more than the percentage: a domain at 80% with three “sure” mistakes deserves another read.

<a id="q-l68-03"></a>
**Stop and try · Q-L68-03** · *single choice*

In domain 5 you got 4 out of 6 on exam A and 5 out of 6 on exam B. In domain 3 you got 6 out of 12 and then 7 out of 12. Where do you spend your next week of study?

- **A.** On domain 5, because 4 out of 6 is the lowest number.
- **B.** On domain 3.
- **C.** Equally on the two domains.
- **D.** On neither: you improved in both.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The percentage is what counts: 4 out of 6 is 67%, 6 out of 12 is 50%.
- **B.** Correct: domain 3 stays below 60% on both exams (50% and 58%), and on the real exam it carries twice the weight of domain 5.
- **C.** Domain 5 is already at 83%: the cards are enough for it.
- **D.** One more correct answer is too small a change to say that the problem is solved.

Reread Table 68.9.

</details>

<a id="l68_10_3"></a>
### 3. The review plan by domain

Start with the domain that has the lowest percentage. If two are equal, choose the one with more weight. In each row, the lessons are in the order in which it is best to go back over them.

<a id="t-l68-10"></a>
**Table 68.10 · T-L68-10** · the lessons to go back to

| Domain | If your mistakes were mostly about… | Go back to |
| --- | --- | --- |
| 1 | cables, fiber, counters | [L09](L09_rame.md#l09), [L10](L10_fibra_e_moduli.md#l10), [L26](L26_interfacce.md#l26) |
| 1 | subnetting | [L15](L15_subnetting_1.md#l15), [L16](L16_subnetting_2.md#l16), [L17](L17_subnetting_3.md#l17); then 10 random networks a day, by hand |
| 1 | IPv6 and EUI-64 | [L18](L18_ipv6.md#l18), [L19](L19_ipv6_prefissi.md#l19) |
| 1 | Wi-Fi | [L49](L49_wifi_radio.md#l49), [L51](L51_sicurezza_wifi.md#l51) |
| 1 | clients and DHCP | [L23](L23_client.md#l23), [L43](L43_dhcpv4.md#l43), [L52](L52_client_non_connessi.md#l52) |
| 1 | virtualization | [L60](L60_virtualizzazione.md#l60) |
| 2 | trunks, port channels, SVIs | [L28](L28_trunk.md#l28), [L32](L32_etherchannel.md#l32), [L36](L36_inter_vlan.md#l36) |
| 2 | ports toward devices | [L27](L27_vlan.md#l27), [L29](L29_bordo_rete.md#l29), [L50](L50_architetture_wireless.md#l50) |
| 2 | network diagram, neighbors | [L33](L33_cdp_lldp.md#l33) |
| 2 | `show`, ping, traceroute, captures | [L20](L20_arp.md#l20), [L21](L21_icmp_ping_traceroute.md#l21), [L22](L22_tcp_udp.md#l22), [L65](L65_troubleshooting.md#l65) |
| 2 | Spanning Tree | [L30](L30_stp.md#l30), [L31](L31_rapid_pvst.md#l31) |
| 3 | reading the routing table | [L34](L34_router_decide.md#l34) |
| 3 | static routes | [L37](L37_statiche_ipv4.md#l37), [L38](L38_statiche_ipv6.md#l38) |
| 3 | OSPF | [L39](L39_ospf.md#l39), [L40](L40_ospf_reti.md#l40), [L41](L41_ospfv3.md#l41) |
| 3 | HSRP and VRRP | [L42](L42_hsrp_vrrp.md#l42) |
| 4 | access to devices, file copies | [L25](L25_configurazione_base_ssh.md#l25), [L54](L54_aaa.md#l54), [L48](L48_configurazioni_software.md#l48) |
| 4 | NAT and DNS | [L45](L45_nat.md#l45), [L44](L44_dns.md#l44) |
| 4 | VPNs | [L59](L59_vpn_ipsec.md#l59) |
| 4 | ACLs | [L55](L55_acl_standard.md#l55), [L56](L56_acl_estese.md#l56) |
| 4 | security on switch ports | [L57](L57_port_security.md#l57), [L58](L58_snooping_dai.md#l58) |
| 5 | AI and prompts | [L63](L63_prompt_ai.md#l63), [L64](L64_ai_agentica.md#l64) |
| 5 | management, Ansible | [L61](L61_gestione_rete.md#l61), [L62](L62_ansible.md#l62) |
| 5 | SNMP and syslog | [L47](L47_snmp.md#l47), [L46](L46_syslog_ntp.md#l46) |

A week of review can look like this:

1. **Day 1:** check all your answers and fill in your mistake log.
2. **Days 2 and 3:** the answers that were wrong and marked “sure”, with the sections listed in the solutions.
3. **Days 4 and 5:** your weakest domain: lessons and **one lab**. You don't learn configuration questions by reading.
4. **Day 6:** redo all the questions you got wrong, with the book closed. The ones you get wrong again go into your cards.
5. **Day 7:** rest, or just the cards.

<a id="l68_10_4"></a>
### 4. When to register

No book can tell you for certain that “you are ready”, and a good result here does not guarantee the exam. But you can look for honest signs:

- two practice exams taken days apart, under the conditions in 68.4, with no domain below 60%;
- few mistakes on answers you were sure about;
- you can **explain** why the wrong options are wrong;
- without notes, you can configure a trunk, a port channel, OSPF, an ACL, and PAT, and check them with `show` commands.

If the signs are there, choose a date: having a day on the calendar helps you study. Before you pay, go to the official website and check again the points that 68.2 tells you to check there. And if the exam does not go well, it is not a judgment on you: the score report shows how you did section by section, your mistake log is already set up, and after the required waiting days you can try again.

---

<a id="l68_11"></a>
## 68.11 Explain it in your own words

<a id="e-l68-01"></a>
**Explain it in your own words · E-L68-01** · *open answer*

A friend took practice exam A, got 45 out of 60, and tells you: “That's 75%: I'm ready, and I don't need exam B”. Write a reply of 5–7 lines.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- asks for the result **by domain**, not just the total;
- asks how many answers were wrong but marked **sure**, and how many were correct but marked “guessing”;
- points out that the passing score is not public and that the practice exam does not predict the real one;
- suggests a concrete step: targeted review, then exam B some days later.

**Example:** “75% is a good start, but tell me what is behind it. If you have 5 out of 12 in routing, you have a gap in a domain that is worth a fifth of the exam. And how many did you guess? You can't know the passing score, because Cisco does not publish it, and this practice exam is not the real one. Use it for what it can tell you: review your two weakest domains for a week, redo the questions you got wrong, then take exam B. If the improvement holds there too, you have a sign you can trust.”

</details>

---

<a id="l68_r2"></a>
## Summary

- **Official:** 200-301 CCNA v2.0 exam, **120 minutes**, five domains (25, 25, 20, 20, 10%), with performance-based, multiple-choice, and drag-and-drop questions. **Not published:** the passing score. **To check:** the number of questions, whether you can go back, partial credit.
- **Reading a question:** first what it asks, then the constraints, then the data; answer it yourself before looking at the options; rule out each option for a reason.
- **The practice exam:** 60 questions (our choice) in 120 minutes, in one sitting, without the book; clock checks at questions 15, 30, and 45; how sure you are, written down **before** you check your answers.
- **Afterward:** a grid by domain; start with the answers that were **wrong and sure**; mistakes divided into concept, calculation, reading, and time.
- **Study thresholds** (ours): below 60% you go back over the lessons, between 60 and 80% the sections, above 80% the cards. No threshold predicts the result of the exam.

---

<a id="l68_k"></a>
## 68.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L68-01 | How long is the 200-301 CCNA v2.0 exam? | 120 minutes |
| K-L68-02 | The five domains and their weights? | Infrastructure and connectivity 25%; switching and access 25%; IP routing 20%; services and security 20%; AI, operations, and management 10% |
| K-L68-03 | What is the passing score? | Cisco does not publish it, and it can change from one exam to another |
| K-L68-04 | Where do you start reading a question? | With what it asks (at the end of the question), then the constraints |
| K-L68-05 | When have you really ruled out an option? | When you can say why it is wrong |
| K-L68-06 | Which mistake do you review first? | The one you were sure about: it reveals a wrong idea |
| K-L68-07 | The four types of mistake in the mistake log? | Concept, calculation, reading, time |
| K-L68-08 | What does *most likely* mean in a question? | The most probable cause: the one that explains all the clues |
| K-L68-09 | In a put-in-order question, what do you ask yourself at each step? | “What must already have happened?” |
| K-L68-10 | Why not take exam B the day after exam A? | It would measure how well you remember the solutions, not what you know |

---

<a id="l68_f"></a>
## Lesson sources

- Cisco, *Implementing and Administering Cisco Solutions (200-301 CCNA) v2.0, Exam Topics*, 2026: length, description, domains, weights, and the 29 objectives.
- Cisco, CCNA certification page, `https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html`, consulted on December 20, 2026: dates of v1.1 and v2.0, question formats, languages, price, requirements, registration.
- Cisco, *Exam, Testing, and Certification Policies*, `https://www.cisco.com/site/us/en/learn/training-certifications/exams/policies.html`, consulted on December 20, 2026: unpublished passing scores, score report by section, five-day waiting period, identification documents.
- Cisco, *Interface and Hardware Component Configuration Guide, Cisco IOS XE Fuji 16.9.x*, “Configuring Virtual Interfaces”: subinterfaces follow the state of the physical port, <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/configuration/xe-16-9/ir-xe-16-9-book/ir-cfg-vir-if-xe.html>.
- Cisco, *Troubleshoot Cisco Catalyst Switches to NIC Compatibility Issues* (document 17053): different speeds set by hand, no link, <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/17053-46.html>.
- Cisco, *FAQ on Cisco Aironet Wireless Security* (document 68583): a hidden SSID can still be read in other frames, <https://www.cisco.com/c/en/us/support/docs/wireless-mobility/wlan-security/68583-FAQ-Wireless-Security.html>.
- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, “Default Passive Interfaces”: OSPF on passive interfaces, <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_iri-default-passive-interface.html>.
- The technical content of the questions comes from the lessons named in each solution; the sources (RFCs, standards, Cisco guides) are listed at the end of each of those lessons.

**Prices, dates, languages, and rules can change:** check them again on the official website before you register.

*Invented cases:* all the organizations, people, addresses, MAC addresses, and outputs in the two practice exams are fictional. The public addresses belong to the blocks reserved for documentation; the passwords are examples and must not be used anywhere else. The `show` outputs and the IOS messages are reconstructed from the format of IOS and IOS XE and shortened: on a real device, the wording of messages, status letters, columns, and spacing can change with the version. The questions are original: none is taken from real exams or from other people's question collections.

---

[← Lesson 67 · Documentation and the life of a network](L67_documentazione.md) · [Contents](../README.md#contents) · [Lesson 69 · Multi-area OSPF →](L69_ospf_multiarea.md)
