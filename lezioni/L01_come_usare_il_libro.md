<a id="l01"></a>
# Lesson 1 · How to use this book (and how learning really works)

*Part 0 · Before you begin*

| | |
| --- | --- |
| **Time** | About an hour and a quarter, in a single session. |
| **You need** | A pen and a notebook (or a file) that you will use throughout the book. |
| **Before this lesson** | Nothing: this is the starting point. |
| **CCNA v2.0 exam** | No direct objective. This lesson teaches you how to study for all the others. |

**By the end of this lesson, you will be able to:**

1. describe how a lesson in this book is built and what each part is for;
2. explain why the questions here come *before* the explanations, and how to make the most of them;
3. use three study habits that work better than rereading: **recalling**, **spacing**, **mixing**;
4. use feedback, solutions, and review cards without fooling yourself;
5. say where the book will take you, up to the CCNA exam and beyond, and prepare your own study plan.

---

<a id="l01_1"></a>
## 1.1 Today's problem: “just buy a new router”

Meet **Marta Rossi**. She owns a car repair shop on the edge of the city, **Rossi's Garage**: three car lifts, a storeroom for spare parts, and a small office. In the office there are three computers, a printer, and a little box with blinking lights that the provider installed years ago and nobody has touched since.

For a few weeks now, things have been going wrong. Sometimes an estimate won't print, the software that keeps track of the storeroom is slow, and video calls with the supplier freeze. Marta has already heard three different opinions. Her cousin says she just needs to buy a new router. The supplier says the Wi-Fi is to blame. The young man at the computer store says she needs “better cables”.

Marta doesn't know whom to believe, so she asks **you**.

You may be in the same position as Marta: you have never studied networks, you don't know what a switch is, and the word “subnetting” sounds like a foreign language. That is perfectly fine. This book was written for you. Lesson by lesson, you will learn how the garage's network works. Then you will watch it grow: new rooms, a second site, Wi-Fi for customers, security, the cloud. By the end, you will be able to design it, configure it, and repair it. And you will have the skills for the **CCNA** exam and for a real job in networking.

But before we talk about networks, we need to talk about something else: **how people learn**. The way you use this book matters almost as much as what is written in it.

<a id="l01_p"></a>
### Take a guess

Every lesson begins with one or two questions that you cannot answer yet. This is not a trick, and it is not a test: you will soon see why we do it. Go with your instinct, and write the letter in your notebook.

<a id="p-l01-01"></a>
**Take a guess · P-L01-01** · *prediction*

You need to remember a chapter well for an exam a month from now. Which of these ways to spend an hour of study works best?

- **A.** Rereading the chapter twice.
- **B.** Underlining the important sentences.
- **C.** Writing down what you remember with the book closed.
- **D.** Copying the main sentences into your notebook.

<a id="p-l01-02"></a>
**Take a guess · P-L01-02** · *prediction*

You have three hours to review one topic. Which choice will help you remember the most a month later?

- **A.** One hour today, one hour three days from now, one hour a week from now.
- **B.** Three hours in a row the night before.
- **C.** It makes no difference: the total time is what counts.
- **D.** It depends only on how good your memory is.

We will come back to these two answers in sections 1.4 and 1.6.

> **What you need to know already.** In the other lessons, this is where you find three quick questions about earlier lessons. This is the first lesson, so you don't need anything.

---

<a id="l01_2"></a>
## 1.2 Who this book is for (and what you don't need)

This book assumes very little:

- you can use a computer: open a program, save a file, browse the Internet;
- you can add, subtract, multiply, and divide. We will build the math we need, such as the binary system, together from scratch in Part I;
- you are willing to try things with your own hands, even if you make mistakes.

You do **not** need to:

- have studied computer science or electronics;
- know the technical vocabulary. We will explain every technical term you come across. The exam, Cisco devices, and the documentation all use these terms, so learning them is part of the job;
- own any network devices. Your own computer is enough, plus a free simulator that you will install in the next lesson and use every day from Part IV on.

> **In the real world.** It is not unusual for people who work in networking today to have started exactly this way: with no background, and with a real problem to solve in an office or a store. Being curious about “why doesn't it work?” is the best possible starting point.

---

<a id="l01_3"></a>
## 1.3 How a lesson is built

Almost all the lessons have the same structure (the most different one is L68, which is a practice exam). It helps to know it from the start: you will always know where you are and why each piece is there.

<a id="f-l01-01"></a>
**Figure 1.1**

![The stages of a lesson, from the opening problem to the review cards. The first stages teach, the middle ones reinforce, and the last ones test.](../figure/L01/F-L01-01.svg)

The path of every lesson: it starts with a problem, alternates explanation and practice, and ends with a quiz and review.

Here are the stages, and the reason for each one.

| Stage | What you find | Why it is there |
| --- | --- | --- |
| **Today's problem** | A scene from Rossi's Garage, or a separate case | It gives you a concrete reason to learn what follows |
| **Take a guess** | One or two questions before the explanation | It prepares your mind to look for the answer (section 1.4) |
| **What you need to know already** | Three quick questions about earlier lessons | If a tool is missing, you notice at once, and you know where to find it |
| **Explanation in blocks** | Text, figures, and examples, divided into short pieces | One concept at a time |
| **Stop and try** | One or two questions at the end of each block, with separate feedback (section 1.7) | You check right away that you have understood, and you make the concept stick (section 1.5) |
| **Worked example → Guided case → Your turn** | The same type of problem, with less and less help | You move from watching to doing it on your own |
| **Recurring boxes** | *Common mistake*, *Under the hood*, *In the real world*, *On the exam* | Mistakes to avoid, optional details, links to the job and to the exam |
| **Lab** | A first taste in L02, then, from Part IV on, hands-on exercises in the simulator | You also learn networking with your hands |
| **Explain it in your own words** | An open question | If you can explain it to someone else, you have really understood it |
| **Quiz** | Questions of different types, some about past lessons | It measures what you know, and it is a review at the same time |
| **Explained solutions** | An explanation for every answer, including the wrong ones | You understand *why* you got it wrong, not just *that* you got it wrong |
| **Review cards** | Question-and-answer pairs | For reviewing over the following days (section 1.6) |

**The boxes, in brief:**

> **Common mistake.** A mistake that almost everyone makes, explained before you make it.

> **Under the hood.** Extra detail for curious readers. You can skip it the first time you read and still follow the lesson.

> **In the real world.** What the topic looks like in everyday work.

> **On the exam.** How the topic appears on the CCNA exam and what to watch out for.

<a id="q-l01-01"></a>
**Stop and try · Q-L01-01** · *single choice*

You are reading a lesson for the first time and you find an “Under the hood” box that you don't fully understand. What is the best thing to do?

- **A.** Stop until you understand it completely.
- **B.** Start the lesson again from the beginning.
- **C.** Move on to the next lesson.
- **D.** Skip it for now and keep going.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** “Under the hood” boxes are optional by definition: if you get stuck there, you lose the main thread.
- **B.** The rest of the lesson does not depend on the box, and rereading everything would not make the box any clearer.
- **C.** The box is only an extra: if you abandon the lesson because of it, you miss the essential part.
- **D.** Correct. The rest of the lesson does not depend on that box. Make a note of it in your notebook and come back to it when you have finished that part of the book.

</details>

---

<a id="l01_4"></a>
## 1.4 Why we ask you questions before we explain

Let's go back to the first page. We asked you to guess when you could not yet know the answer. Why?

Psychologists who study learning have observed something curious in many experiments: **trying to answer a question before studying the topic helps you remember the correct answer better**, *even when your first attempt is wrong*. One likely explanation is that when you have already made a guess, you read the explanation differently. You don't just run your eyes over the lines: you are *looking for* something. And when you find the answer, you compare it with your own: “ah, so that's why it wasn't what I thought”. That comparison leaves a mark.

So, when you make predictions:

- **getting it wrong is not a problem**. In fact, it helps: a mistake you make now, on paper, is a mistake you won't make in front of a customer or on the exam;
- **don't cheat**: if you look up the answer before you choose, you lose the very thing that helps you;
- **the answer always comes**, inside the lesson, with a comment on the most likely choices.

And here is the answer to **P-L01-01**: the best choice is **C**, closing the book and trying to write down what you remember. We will talk about it in the next section. If you chose **A** or **B**, you are in very good company: in surveys of college students, rereading turned out to be the most common method, and research ranks it, together with underlining, among the least effective. **D**, copying the sentences, is a lot like rereading: you keep your eyes on the text and make no effort to remember.

<a id="q-l01-02"></a>
**Stop and try · Q-L01-02** · *true or false, with reasons*

“If I get a prediction wrong, it means I have no talent for this subject.” True or false?

<details>
<summary>Feedback</summary>

**False.** You make predictions *before* you have the information: getting them wrong is normal and useful. They are there to prepare your mind for the explanation, not to measure your talent. What counts is how you answer *after* you have studied, and above all after a few days.

</details>

---

<a id="l01_5"></a>
## 1.5 Recall instead of rereading

Imagine you have carefully read a page about the ports on a switch. You reread it: everything seems clear and familiar, “I know this”. The next day a colleague asks you a question about that page and... your mind goes blank.

We all fall into this trap. When you reread a text, you **recognize** it, and recognizing it makes you feel confident. But on the exam, or in front of the garage's network, the text isn't there: you have to **recall** the information from memory, on your own. These are two different skills, and you only train the one you practice.

The research on this point is very solid: **making an effort to remember** something, that is, answering a question without looking, helps you remember more **days later** than rereading it for the same amount of time. Right after studying, however, rereading can seem just as effective, or even more so: and that is exactly the trap. Recall works even when the attempt is hard and incomplete. Researchers call this *retrieval practice*.

This is why the book is full of questions: every “Stop and try” is a small recall exercise. For the same reason:

- **always answer before you look at the feedback**, even if only in your head or with a letter in your notebook;
- at the end of a study session, close the book and take two minutes to write down the three main ideas you remember. Then check.

> **Common mistake · Looking at the feedback “just to see if I was right” without having answered.** It seems harmless, but it turns a question into rereading: you recognize the correct answer and convince yourself that you knew it. Write the letter first, then go to the feedback. If you catch yourself doing this, don't worry: mark the question and do it again the next day.

<a id="f-l01-02"></a>
**Figure 1.2**

![A comparison between rereading with the book open, which makes you feel that you know the material, and writing what you remember with the book closed, which creates a longer-lasting memory.](../figure/L01/F-L01-02.svg)

Recognizing and recalling. Rereading trains the first; questions train the second, which is the one you really need.

<a id="q-l01-03"></a>
**Stop and try · Q-L01-03** · *single choice*

You have finished studying a section. Which of these activities is a **recall** exercise?

- **A.** Rereading the section and highlighting the keywords and definitions.
- **B.** Looking at the figure in the section again.
- **C.** Covering the section and explaining out loud what it says.
- **D.** Copying the table from the section into your notebook.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Highlighting while you reread keeps your eyes on the text: you are recognizing, not recalling.
- **B.** Looking at the figure is still recognition: the information is right in front of you.
- **C.** Correct: the text is covered, so you have to retrieve the ideas from memory.
- **D.** Copying is useful if you want tidy notes, but it does not force you to remember. It becomes recall if you *rebuild* the table with the book closed and then check it.

</details>

---

<a id="l01_6"></a>
## 1.6 Spacing and mixing

Now the answer to **P-L01-02**: it is **A**. Weeks later, you will remember much more from three hours spread over several days than from three hours packed into one evening. This is one of the best-confirmed results in memory research, and it is called the **spacing effect**. If you answered **B**, you described *cramming*, that is, studying everything the night before: it gives good results the next day, but the knowledge fades quickly. **C** sounds logical, but memory does not work like a piggy bank: *when* you review matters as much as *how much*. **D** underestimates the method: spacing helps everyone, not just people with “a good memory”.

Why does it work? Here is an intuitive explanation: when you return to a topic after a few days, you have forgotten some of it, and the effort of getting it back is exactly the recall we described in the previous section. Reviewing while you still remember everything perfectly helps much less.

<a id="f-l01-03"></a>
**Figure 1.3**

![Illustrative graph: without review, memory drops quickly; with reviews at 1, 3, 7, and 14 days, memory rises again each time and drops more and more slowly.](../figure/L01/F-L01-03.svg)

Without review, memory drops quickly. Each spaced review brings it back up, and after each review it drops more slowly. These curves are illustrative, not data from an experiment.

There is a second habit, closely related to the first: **mixing** (researchers call it *interleaving*). When you practice, don't do twenty exercises of the same type in a row. Alternate different types: a little addressing, a little switching, a little routing. At first it is harder, and you may feel that you are doing worse, but you learn something valuable: **recognizing which tool you need**. That is exactly what you will have to do on the exam and at work. Nobody will ever tell you “this is a subnetting problem”: you will have to work that out yourself.

Here is how the book puts these two habits into practice:

- **the quizzes at the end of each lesson mix** questions about the lesson with questions about earlier lessons (roughly one question in three);
- **the review cards** are made to be used again after some time: the next day, after three days, after a week, after two weeks;
- **the final lessons** (Part X) mix everything, just as in real life.

<a id="es-l01-01"></a>
**Worked example · ES-L01-01** · using the cards

Suppose you finish Lesson 15 on a Monday. Here is how Marco, another reader of this book, uses his cards for that lesson:

1. **Monday**: he copies the 9 cards from the lesson onto index cards (or into a flashcard app). He writes the answer on the back.
2. **Tuesday** (1 day later): he takes the cards, reads the question, answers *out loud or in writing*, and then turns the card over. The ones he gets right go into the “in 3 days” box; the ones he gets wrong stay in “tomorrow”.
3. **Friday** (3 days after Tuesday): he does the same with the “in 3 days” box. The cards he gets right move to “in 1 week”, and the ones he gets wrong go back to “tomorrow”.
4. **And so on**: each card he gets right moves up one box, with a longer interval; each card he gets wrong goes back to the start.

To know what to do each day, write the date of the next review on each box (or on each card): every day, take only the cards that are due. This way you rarely see the cards you know well, and you often see the hard ones. Ten minutes a day is usually enough. This is a simplified version of the system made popular in the 1970s by the journalist and science writer Sebastian Leitner.

<a id="f-l01-04"></a>
**Figure 1.4**

![Four boxes with increasing intervals. A card answered correctly moves to the next box; a card answered incorrectly goes back to the first.](../figure/L01/F-L01-04.svg)

The card boxes. A correct answer moves the card to the next box, with a longer interval; a wrong one sends it back to the first.

<a id="cg-l01-01"></a>
**Guided case · CG-L01-01** · where does the card go?

Fill in the blanks: a card is in the “in 1 week” box. Today you review it and get it **wrong**. It goes into the **____** box. Tomorrow you review it and get it **right**: it goes into the **____** box.

<details>
<summary>Feedback</summary>

After the mistake, it goes back to **“tomorrow”**. Tomorrow, with the correct answer, it moves to **“in 3 days”**. Every card you get wrong starts over from the beginning, even if it had already moved ahead.

</details>

<a id="q-l01-04"></a>
**Stop and try · Q-L01-04** · *single choice*

Which of these practice sessions best applies the principle of **mixing**?

- **A.** Twenty exercises on subnetting, switching, and routing, in random order.
- **B.** Twenty subnetting exercises in a row.
- **C.** Rereading three different lessons.
- **D.** One very long exercise.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: alternating different types forces you to recognize the problem each time.
- **B.** Twenty exercises of the same type train the procedure, but not the ability to work out *which* procedure you need.
- **C.** Rereading is not practicing, and it does not force you to recall.
- **D.** A long exercise can be excellent, but on its own it does not alternate different types of problems.

</details>

---

<a id="l01_7"></a>
## 1.7 Using feedback and solutions without fooling yourself

Every “Stop and try” has its own **feedback**, kept apart from the question so that you don't see it too soon. On screen, it is hidden under the question, and you decide when to open it. In the printed book and in the PDF, it is at the end of the lesson: next to the question you will find the number of the page to go to. The end of the lesson also always has the **explained solutions** to the quiz. Here is how to use them well.

**1. Always answer first.** Write down the letter or the result. We have already said this, but it is the most important rule.

**2. Write down how sure you are.** Next to each answer, write one of these labels: *sure*, *unsure*, *guessing*. A correct answer you got by “guessing” is **not** something you know: treat it as a wrong answer and add it to your review.

**3. Read the comments on the wrong answers too.** In this book every option has its own explanation. Read it even if you answered correctly: you will often discover a mistake you were about to make, or a detail you had not considered.

**4. When you get stuck, keep a record.** If you can't solve a case, don't copy the solution. Write in your notebook:
- *where* you got stuck (the first step you didn't know how to do);
- *what help* you used (the feedback, a cross-reference, a section you reread);
- *your new attempt*, the next day, on a similar case with different numbers.

<a id="f-l01-05"></a>
**Figure 1.5**

![A table from the study log with the question ID, the answer given, the confidence level, the result, where the reader got stuck and the help used, and the date of the new attempt.](../figure/L01/F-L01-05.svg)

A page from the study log: the answer, the confidence level, the result and, when needed, where you got stuck and the new attempt.

> **On the exam.** Books, notes, and phones stay outside: all you have is what is in your head. Every time you practice answering with the book closed and write down how sure you are, you are already preparing for that situation. The practice exams in Lesson [L68](L68_verso_esame.md) work exactly this way.

<a id="q-l01-05"></a>
**Stop and try · Q-L01-05** · *single choice*

You answer a question correctly, but in your notebook you had written “guessing”. What do you do?

- **A.** Nothing: the answer is correct.
- **B.** You mark it for review, as if it were wrong.
- **C.** You cross out “guessing” and write “sure”, since it was correct.
- **D.** You skip similar questions, because you know them.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** A lucky guess does not show that you know the topic: next time it could go differently.
- **B.** Correct: keep reviewing it until your answer is both “sure” and correct.
- **C.** If you change your confidence level after seeing the solution, your notes are no longer of any use.
- **D.** Those are exactly the questions you need to practice more.

</details>

---

<a id="l01_8"></a>
## 1.8 Where the book takes you

The book is divided into twelve parts and follows the growth of the network at Rossi's Garage. At the beginning we guide you step by step, with lots of examples and help. Part by part, we give you more room, until you are working on your own, like a professional.

<a id="f-l01-06"></a>
**Figure 1.6**

![Six diagrams in sequence show the garage's network growing: from an office with three PCs to several sites with Wi-Fi, security, virtualized servers, cloud, and automation.](../figure/L01/F-L01-06.svg)

The network at Rossi's Garage grows with you: from the three PCs in the office to several sites, with Wi-Fi, security, cloud, and automation.

| Part | Title | What you will learn |
| --- | --- | --- |
| 0 | Before you begin | How to study and how to prepare your lab |
| I | The language of machines | What a network is; bits, binary and hexadecimal numbers; units and speed |
| II | How messages travel | Protocols and layers; cables, fiber, and Ethernet; how a switch works |
| III | Addresses and destinations | IPv4, subnetting, IPv6, ARP, ping, TCP and UDP |
| IV | Hands on the devices | Configuring Cisco switches: VLANs, trunks, Spanning Tree, EtherChannel |
| V | Finding the way | Routers, static routing, OSPF, redundant gateways |
| VI | Services that make everything work | DHCP, DNS, NAT, logs, monitoring, configuration backups |
| VII | Without wires | Wi-Fi: radio, architectures, security, client problems |
| VIII | Defending the network | Security: access, ACLs, switch protections, VPNs |
| IX | The modern network | Virtualization, cloud, automation with Ansible, artificial intelligence |
| X | Putting it all together | Troubleshooting method, a complete project, labs, practice exams |
| XI | Beyond the exam | BGP, QoS, SD-WAN, advanced security, Python, the job |

Many of these abbreviations mean nothing to you today, and that is as it should be: each one will come at the right time, explained from scratch.

**The CCNA exam.** CCNA (*Cisco Certified Network Associate*) is an associate-level certification that covers the foundations of networking. It comes from Cisco, one of the largest makers of network devices for businesses. You earn it by passing one exam: **200-301**. This book follows **version 2.0** of the official exam topics, which applies to anyone taking the exam **from February 3, 2027**. Up to and including February 2, 2027, the exam is still version 1.1, which has a different list of topics: keep this in mind when you book. The exam lasts 120 minutes, and its topics are divided into five domains. Cisco publishes how much each one counts toward the total:

| Exam domain | Weight |
| --- | --- |
| Network Infrastructure and Connectivity | 25% |
| Switching and Network Access | 25% |
| IP Routing | 20% |
| Network Services and Security | 20% |
| AI, and Network Operations and Management | 10% |

At the start of each lesson you will find the exam objectives it covers, and there is a complete map in the appendix, objective by objective.

> **In the real world.** The certification opens doors, but employers mostly look at whether you can think your way through a real problem. That is why the book does more than prepare you for exam questions: you will design networks, make mistakes in the lab, and repair what is broken, and the last part takes you beyond the exam topics.

<a id="q-l01-06"></a>
**Stop and try · Q-L01-06** · *single choice*

In which part of the book will you learn to configure a Cisco switch for the first time?

- **A.** Part I
- **B.** Part III
- **C.** Part IV
- **D.** Part IX

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Part I builds the basic language (bits, numbers, units): no devices yet.
- **B.** Part III is about addresses. You do the exercises on paper and on your own PC.
- **C.** Correct: “Hands on the devices”.
- **D.** In Part IX you manage switches with automation, but your first configuration comes much earlier.

</details>

---

<a id="l01_9"></a>
## 1.9 Your study plan

You can't read a book like this in a weekend. It has 76 lessons: almost all of them take one to three hours, and three take longer. The time is given at the start of each lesson, and it often includes the lab. On top of that, you need time for review. It is better to know this now and plan for it.

Here is a pace that works for many people who have a job or are in school:

- **4–5 sessions a week, 45–60 minutes each**, instead of a weekend marathon: this is the spacing from section 1.6, applied to your calendar;
- **10 minutes of cards a day**, even on days without a lesson;
- **one session in five just for review**: redo the quizzes from past lessons (with the book closed!) and the cases where you got stuck;
- **a break at the end of each part**, to redo the questions you marked “unsure” or “guessing”.

At this pace it takes several months to reach the end, and that is normal. If you have more time, you can go faster; if you have less, slow down, but **don't skip the review**: it is the part that makes your learning last.

<a id="a-l01-01"></a>
**Activity · A-L01-01** · prepare your study kit

1. Take a notebook or create a document: it will be your **study log** for the whole book. On the first page, write today's date and why you started this book, in one or two sentences.
2. Decide how you will keep your **cards**: index cards and four boxes (or envelopes), or a flashcard app with spaced repetition.
3. Write your **plan**: which days you will study, at what time, and for how long. Be realistic: 4 sessions you actually do are better than 7 you skip.
4. Take the quiz for this lesson (section 1.11), and write down how sure you are of each answer. This is the first real page of your study log.

<details>
<summary>What to expect</summary>

No single plan is right for everyone. A good plan has specific days and times (“Tuesday and Thursday at 21:00, Saturday at 10:00”), not vague intentions (“I'll study when I can”). It also includes review and some extra room for difficult weeks. Look at it again after a month: if you are not keeping to it, that is not a failure, it is information. Adjust the plan.

</details>

---

<a id="l01_10"></a>
## 1.10 Explain it in your own words

<a id="e-l01-01"></a>
**Explain it in your own words · E-L01-01** · *open answer*

A friend tells you: “I study by rereading the book three times the night before, and I feel like I know everything.” In 4–6 lines, explain why your friend might get an unpleasant surprise, and what you would suggest doing instead.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- separates **recognizing** (rereading, “I feel like I know it”) from **recalling** (answering without the book);
- mentions **spacing**: what you study all in one night fades quickly;
- suggests at least one concrete alternative: questions with the book closed, cards, reviews spread over several days.

**Example:** “When you reread, the text feels familiar and you think you know it. But on the exam the book isn't there, and you have to come up with the answers on your own, which is a different skill. Also, you soon forget what you study all in one night. Instead, try closing the book and answering questions, making cards, and reviewing them after a day, three days, a week. It feels harder at first, but you will remember much more.”

</details>

---

<a id="l01_r"></a>
## Summary

- Every lesson follows the same path: problem, prediction, prerequisites, explanation with “Stop and try” questions, examples with less and less help, quiz, solutions, cards.
- **Predicting before you study** prepares your mind: even wrong predictions help.
- **Recall beats rereading.** Always answer before you look at the feedback.
- **Spacing** your reviews (1 day, 3 days, 1 week, 2 weeks) and **mixing** types of exercises help you remember more and recognize what kind of problem you are facing.
- Write down **how sure you are** of each answer: review the correct ones you got by “guessing”.
- When you get stuck, record **where**, **what help** you used, and **your new attempt**.
- The book takes you from zero to the CCNA v2.0 exam and beyond, following the network at Rossi's Garage.

---

<a id="l01_v"></a>
## 1.11 Lesson quiz

Ten questions. In this first lesson there are no questions about earlier lessons, because there aren't any: from the next lesson on, about one question in three will be about past lessons. Answer them all before you look at the solutions, and write down how sure you are.

<a id="v-l01-01"></a>
### V-L01-01 · single choice

What is the main purpose of the “Take a guess” stage?

- **A.** To measure how well prepared you are before the lesson.
- **B.** To decide whether you can skip the lesson.
- **C.** To review the previous lesson.
- **D.** To prepare your mind to look for the answer during the explanation.

<a id="v-l01-02"></a>
### V-L01-02 · true or false, with reasons

“If everything seems clear after I reread a section, I can consider it learned.”

<a id="v-l01-03"></a>
### V-L01-03 · multiple choice (more than one correct answer)

Which of these activities are **recall** exercises? Select all the correct answers.

- **A.** Answering a “Stop and try” question before looking at the feedback.
- **B.** Highlighting the important definitions.
- **C.** Writing the three main ideas of the lesson with the book closed.
- **D.** Reviewing the cards by reading the question and answering before you turn them over.
- **E.** Reading the explained solutions to a quiz you have not taken.

<a id="v-l01-04"></a>
### V-L01-04 · put in order

Put the intervals of the card boxes in order, from shortest to longest.

- **A.** In 1 week
- **B.** Tomorrow
- **C.** In 2 weeks
- **D.** In 3 days

<a id="v-l01-05"></a>
### V-L01-05 · scenario

Giulia studied subnetting for two hours straight and did 30 exercises of the same type, all correct. A week later, on a mixed quiz, she doesn't realize that one question requires subnetting, and she gets it wrong. Which principle was missing from her study? What would you suggest to her?

<a id="v-l01-06"></a>
### V-L01-06 · single choice

Which box can you skip on a first reading and still follow the lesson?

- **A.** Common mistake
- **B.** Under the hood
- **C.** On the exam
- **D.** Stop and try

<a id="v-l01-07"></a>
### V-L01-07 · matching

Match each stage of the lesson with its main purpose.

| Stage | | Purpose |
| --- | --- | --- |
| 1. Take a guess | | a. Checking that you have the tools from earlier lessons |
| 2. What you need to know already | | b. Reviewing after some days have passed |
| 3. Guided case | | c. Preparing your mind before the explanation |
| 4. Review cards | | d. Moving from the example to doing it yourself, with some help |

<a id="v-l01-08"></a>
### V-L01-08 · find the mistake

Here is Paolo's study plan. Find the two weakest points and correct them.

> “I study all day Saturday, from 9:00 to 18:00. I read a whole part, then I reread it on Sunday morning. I don't do the cards, because they're a waste of time.”

<a id="v-l01-09"></a>
### V-L01-09 · single choice

What does the number “200-301” stand for?

- **A.** The code of the CCNA exam.
- **B.** The number of questions on the CCNA exam.
- **C.** The minimum score to pass the exam.
- **D.** The number of minutes you have for the exam.

<a id="v-l01-10"></a>
### V-L01-10 · open answer

You got stuck on the third step of a guided case. Describe what you write in your study log and what you do the next day.

---

<a id="l01_s"></a>
## 1.12 Explained solutions

<a id="s-v-l01-01"></a>
### Solution V-L01-01

**Correct answer: D.**

- **A.** A prediction does not measure how prepared you are: you make it *before* you have the information, on purpose.
- **B.** No prediction is a reason to skip a lesson: even if you guess correctly, the explanation teaches you the *why*.
- **C.** You review earlier lessons with “What you need to know already” and with the mixed quizzes.
- **D.** Correct: when you have a guess in mind, you read the explanation looking for the answer, and comparing the two helps you remember.

<a id="s-v-l01-02"></a>
### Solution V-L01-02

**False.** When you reread, you **recognize** the text, and this gives you a feeling of confidence that can be misleading. To find out whether you have learned it, close the book and try to **recall** it: answer a question or explain the section out loud. If you can do it, and you can still do it a few days later, then you have learned it. Reread [1.5](#l01_5).

<a id="s-v-l01-03"></a>
### Solution V-L01-03

**Correct answers: A, C, D.**

- **A.** Correct: you answer without seeing the solution.
- **B.** When you highlight, you work with the text open in front of you: that is recognition.
- **C.** Correct: this is the simplest and most powerful recall exercise.
- **D.** Correct: you answer before you see the back.
- **E.** Reading solutions to questions you have not answered is rereading, not recall.

<a id="s-v-l01-04"></a>
### Solution V-L01-04

**Correct order: B, D, A, C** (tomorrow, in 3 days, in 1 week, in 2 weeks). The intervals grow because, each time you remember a card, the memory becomes more stable and can wait longer before the next review.

<a id="s-v-l01-05"></a>
### Solution V-L01-05

The main thing missing was **mixing**. Thirty exercises of the same type taught her the *procedure*, but not how to *recognize when she needs it*: during the session she already knew that every exercise was about subnetting. The lack of **spacing** also played a part: two hours straight, and no review in the following days.
**Suggestion:** alternate different types of exercises and spread them over several days, for example ten minutes of subnetting inside each session on other topics.

<a id="s-v-l01-06"></a>
### Solution V-L01-06

**Correct answer: B.**

- **A.** Common mistakes are part of the explanation: they help you avoid going wrong exactly where everyone else does.
- **B.** Correct: “Under the hood” is optional by definition.
- **C.** You can read “On the exam” later, but it contains practical advice that you don't want to miss.
- **D.** “Stop and try” is the heart of the method: if you skip it, you give up recall.

<a id="s-v-l01-07"></a>
### Solution V-L01-07

**1-c, 2-a, 3-d, 4-b.**

<a id="s-v-l01-08"></a>
### Solution V-L01-08

There are two main weak points.

1. **Everything packed into one day**: nine hours on Saturday, with no spacing. It is better to divide the same time into 4–5 sessions during the week.
2. **Rereading instead of recall, and no cards**: on Sunday he rereads, so he only recognizes the text, and he gives up spaced review. It is better to take the quizzes with the book closed and review the cards for ten minutes a day.

If you also mentioned “he reads a whole part in one go”, you noticed something else: with shorter sessions, you can spread your study over several days and practice recall between one session and the next.

<a id="s-v-l01-09"></a>
### Solution V-L01-09

**Correct answer: A.**

- **A.** Correct: 200-301 is the exam code. Passing this exam gives you the CCNA certification.
- **B.** The number has nothing to do with how many questions there are: Cisco does not use it for that.
- **C.** The score is not part of the code.
- **D.** According to the official exam topics, the exam lasts 120 minutes; this has nothing to do with the code.

<a id="s-v-l01-10"></a>
### Solution V-L01-10

A good answer contains:

- **in the study log:** the ID of the case, the exact **step** where you got stuck (the third, with a sentence about what you didn't know how to do), and the **help** you used (the feedback for that step, a section you reread, a cross-reference to an earlier lesson);
- **the next day:** a **new attempt** on a similar case with different data (for example the “Your turn” case in the lesson, or a quiz question), without help, and a note of the result.

Copying the solution is not enough: the goal is to solve a new case *on your own*.

---

<a id="l01_k"></a>
## 1.13 Review cards

These are your first cards. Copy them, and review them tomorrow.

| ID | Question | Answer |
| --- | --- | --- |
| K-L01-01 | Why do you answer a question before the explanation in every lesson? | Predicting prepares your mind to look for the answer and helps you remember it, even if the prediction was wrong |
| K-L01-02 | What is the difference between recognizing and recalling? | Recognizing: the text is in front of you and seems familiar. Recalling: you bring the information back from memory, without the text |
| K-L01-03 | What is the spacing effect? | The same study time helps you remember for longer when it is spread over several days than when it is all in one session |
| K-L01-04 | Why should you mix different types of exercises? | To learn to recognize which procedure you need, as on the exam and at work |
| K-L01-05 | What do you do with a correct answer you got by “guessing”? | You treat it as wrong and review it |
| K-L01-06 | When you get stuck on a case, what do you write down? | Where you got stuck, what help you used, your new attempt on a similar case |
| K-L01-07 | What are the intervals of the four card boxes? | Tomorrow, in 3 days, in 1 week, in 2 weeks |

---

<a id="l01_f"></a>
## Lesson sources

- J. Dunlosky, K. A. Rawson, E. J. Marsh, M. J. Nathan, D. T. Willingham, *Improving Students' Learning With Effective Learning Techniques*, Psychological Science in the Public Interest 14(1), 2013: high utility of retrieval practice and distributed practice, low utility of rereading and underlining.
- H. L. Roediger III, J. D. Karpicke, *Test-Enhanced Learning*, Psychological Science 17(3), 2006: the effect of recall compared with rereading.
- N. J. Cepeda et al., *Distributed Practice in Verbal Recall Tasks: A Review and Quantitative Synthesis*, Psychological Bulletin 132(3), 2006: the spacing effect.
- D. Rohrer, K. Taylor, *The shuffling of mathematics problems improves learning*, Instructional Science 35, 2007: mixed practice (*interleaving*).
- N. Kornell, M. J. Hays, R. A. Bjork, *Unsuccessful Retrieval Attempts Enhance Subsequent Learning*, Journal of Experimental Psychology: Learning, Memory, and Cognition 35(4), 2009: wrong attempts before studying (word pairs).
- L. E. Richland, N. Kornell, L. S. Kao, *The Pretesting Effect: Do Unsuccessful Retrieval Attempts Enhance Learning?*, Journal of Experimental Psychology: Applied 15(3), 2009: questions before reading a text.
- J. D. Karpicke, A. C. Butler, H. L. Roediger III, *Metacognitive strategies in student learning: Do students practise retrieval when they study on their own?*, Memory 17(4), 2009: rereading as the strategy students use most.
- S. Leitner, *So lernt man lernen*, 1972: the box system, simplified here with fixed intervals.
- Cisco, *200-301 CCNA v2.0 Exam Topics*: exam length, domains, and weights.
- Cisco, *CCNA*, certification page: dates of versions 1.1 and 2.0.
- Cisco, *Exam, Testing, and Certification Policies*, <https://www.cisco.com/site/us/en/learn/training-certifications/exams/policies.html>: you may not bring notes, documents, or a phone into the exam.

Marta, Marco, Giulia, Paolo, and Rossi's Garage are fictional.

---

[Contents](../README.md#contents) · [Lesson 2 · Your lab →](L02_il_tuo_laboratorio.md)
