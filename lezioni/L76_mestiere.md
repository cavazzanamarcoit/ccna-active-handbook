<a id="l76"></a>
# Lesson 76 · The job

*Part XI · Beyond the exam*

| | |
| --- | --- |
| **Time** | About two hours. The natural break comes after section 76.4. |
| **You need** | Your study log, **from the first page**. Packet Tracer only for the activity in 76.7. |
| **Before this lesson** | The whole book. In particular [L67](L67_documentazione.md#l67) (documentation and change management) and [L73](L73_sicurezza_avanzata.md#l73) (802.1X in monitor mode). |
| **CCNA v2.0 exam** | Beyond the exam. This lesson is about how you work on a network that people depend on, and about what comes after the CCNA. |

**By the end of this lesson, you will be able to:**

1. take a risky change from idea to completion: phases, **stop criteria**, rollback, verification;
2. lead a **review after** a problem, looking for causes, not for someone to blame;
3. keep a **decision log**, alongside the documents that describe the state of the network;
4. read the map of certifications after the CCNA and the rules for keeping them, knowing which facts you need to check again;
5. choose your next step using your own criteria;
6. measure how far you have come since the first page of your study log.

---

<a id="l76_1"></a>
## 76.1 Today's problem: Marta hires a systems administrator

Monday, September 4, 2028, 8:30. There is an extra desk in Marta's office.

> “Three sites, four routers, four switches, phones, cameras, a controller, a management server. The technician comes two days a month. We can't go on like this.”

She has hired **Sara Galli**, a systems administrator. Sara has worked for a few years at a transport company and passed the CCNA last year. She knows Linux servers well, and small-business networks less well. Marta introduces her, then turns to you: “She'll spend her first few weeks with you.”

Sara has already read the documentation folder (L67). She has a question ready: “I saw that Marta's desk has had 802.1X in monitor mode for almost three months. Shall we finish the job?”

This is the job left open in [73.8](L73_sicurezza_avanzata.md#l73_8): a trial on one port, then the others, then closing them (*closed mode*), so that only recognized devices get in. It is also the best way to show Sara **how** you work here.

<a id="l76_p"></a>
### Take a guess

<a id="p-l76-01"></a>
**Take a guess · P-L76-01** · *prediction*

An experienced person arrives at a network they don't know. What should they do in the first week?

- **A.** Redo the configurations in their own style right away, with fresh eyes.
- **B.** Wait a month without touching anything.
- **C.** Replace the devices with ones they know better.
- **D.** Check the documents against the devices, then make a small change.

<a id="p-l76-02"></a>
**Take a guess · P-L76-02** · *prediction*

A change went almost well: one phone was dead for twenty minutes, then you fixed it. What do you write in the review?

- **A.** Nothing: the problem is solved.
- **B.** The name of whoever made the mistake, so it won't happen again.
- **C.** The facts, the causes, what changes.
- **D.** That next time the change will be made at night.

The answers will come in sections 76.2 and 76.3.

<a id="l76_r"></a>
### What you need to know already

<a id="r-l76-01"></a>
**Quick check · R-L76-01**

What are the five parts of a change sheet?

<details>
<summary>Feedback</summary>

Request, risk, window, rollback plan, verification. Reread [67.6 in L67](L67_documentazione.md#l67_6).

</details>

<a id="r-l76-02"></a>
**Quick check · R-L76-02**

What does `authentication open` do on a port with 802.1X? And what happens when you remove it?

<details>
<summary>Feedback</summary>

With this line, the port asks for credentials and records the result, but it also lets through devices that do not authenticate: this is **monitor mode**. When you remove it, any device that does not authenticate (with either 802.1X or MAB) is kept out. Reread [73.5 in L73](L73_sicurezza_avanzata.md#l73_5).

</details>

<a id="r-l76-03"></a>
**Quick check · R-L76-03**

Why do you write a rollback plan **before** the change?

<details>
<summary>Feedback</summary>

Because when you need it, you are under pressure: the phone is ringing and people are waiting. You should think the rollback through while you are calm and, if possible, try it out. Reread [67.6 in L67](L67_documentazione.md#l67_6) and [48.7 in L48](L48_configurazioni_software.md#l48_7).

</details>

---

<a id="l76_2"></a>
## 76.2 A change from start to finish

Here is the answer to **P-L76-01**: it is **D**. Reading the documentation and **checking** it is the fastest way to get to know the network, and along the way you find the mistakes in the documents. A small change, made by the house rules, teaches how people work here. Redoing everything in your own style (**A**) mixes different changes together and makes it impossible to tell what broke what. Waiting a month (**B**) wastes the new person's time. Replacing the devices (**C**) is a decision to make with data and quotes, not out of habit.

Together with Sara, you take on closing 802.1X on the first three desks in the office, the ones that have been monitored the longest. Paola's desk (Gi1/0/4, from [L65](L65_troubleshooting.md#l65)) and Sara's (Gi1/0/10, one of the ports that used to be in the parking VLAN) have been in monitor mode for only a few days: you will close them later, with their own sheet. In the table in [67.6](L67_documentazione.md#l67_6), this change is **new** and affects more than one workstation: it belongs at least in the middle box, with a full sheet and a lab test. You also add someone on site, as in the most serious box: if something goes wrong, three desks are left without a network.

Before writing the sheet, you look at the data collected in monitor mode.

<a id="es-l76-01"></a>
**Worked example · ES-L76-01** · what three months of monitoring tell you

On the RADIUS server, Sara filters last week's results for ports `Gi1/0/1`–`Gi1/0/3` and `Gi1/0/6`. Here is the summary (made up, but typical):

| Port | Device | Method | Result | With the port closed |
| --- | --- | --- | --- | --- |
| Gi1/0/1 | Marta's PC | 802.1X | successful | gets in |
| Gi1/0/1 | phone | MAB | successful, VOICE domain | gets in |
| Gi1/0/2 | PC 2 | 802.1X | **no response**, then MAB **failed** | **kept out** |
| Gi1/0/2 | phone | MAB | successful | gets in |
| Gi1/0/3 | PC 3 | 802.1X | successful | gets in |
| Gi1/0/3 | phone | MAB | **failed**: unknown MAC | **kept out** |
| Gi1/0/6 | printer | MAB | successful | gets in |

**Question:** can you close the ports on Saturday?

1. **PC 2.** It does not respond to 802.1X: the PC's wired authentication service is not running. You turn it on and test a login before Saturday.
2. **The phone on Gi1/0/3.** Unknown MAC: it is not on the server's list. You look at the inventory: the phone was **replaced** in July by the phone system supplier, and nobody registered it. You add the new MAC.
3. **The printer.** It gets in with MAB. It stays in the office VLAN until it has a zone of its own ([CG-L73-01](L73_sicurezza_avanzata.md#cg-l73-01)): one more reason to close its port after the desks.

Two devices out of seven would have been kept out. Without the weeks of monitoring, you would have found out on Monday morning, one phone call at a time.

**The reasoning in brief:** you decide to close the ports based on data about what **would happen**, not on the hope that it will be fine.

Once the two cases are fixed, Sara writes the sheet. Compared with L67, three rows are new: the **phases**, the **stop criteria**, and the **communication**.

<a id="t-l76-01"></a>
**Table 76.1 · T-L76-01** · the sheet for closing 802.1X

| Item | Content |
| --- | --- |
| **Request** | Marta, September 4, 2028: the office network outlets accept only recognized devices (the plan in 73.8) |
| **Change** | `SW1-OFFICE`, ports Gi1/0/1–3: `no authentication open`. The fallback for when the server is down (below) has already been running since the previous Saturday, with its own sheet. No other lines |
| **Risk** | medium. Any device that is not recognized is left without a network; if the RADIUS server does not respond, **nobody** gets in. Mitigations: the cases in ES-L76-01 are fixed; a rule for when the server is down (below); console cable within reach |
| **Phases** | 1) Gi1/0/1, Marta's desk; 2) only when every test on the first port has passed, Gi1/0/2 and Gi1/0/3. The printer, Gi1/0/6, at a later time |
| **Window** | Saturday, September 23, 9:00–11:00, office closed. You and Sara are both on site |
| **Stop criteria** | you roll back **all** the ports if: a PC or phone that was recognized in monitor mode does not get in and the cause is not clear within 15 minutes; or the tests are not finished by 10:45 |
| **Rollback** | `authentication open` on the ports you changed: one line, ready in a file. Copy of the configuration taken at 9:00 |
| **Verification** | for each port: `show authentication sessions` with `Authorized` (shortened to `Auth` in the summary table); the PC opens the shop software and prints; a test phone call. Then: an **unregistered** laptop is kept out (the test that must **fail**) |
| **Communication** | on Friday, to the people who use the desks: “From Monday, if your PC can't get on the network, call Sara; don't move the cables.” On Monday at 8:00, Sara is in the office |
| **Closing** | save, copy to the repository, port map updated, entry in the change log |

**The server that doesn't respond.** This is the question from [73.5](L73_sicurezza_avanzata.md#l73_5): with `SRV-MGMT` turned off, a closed port no longer lets anyone in. There are two ways to handle it: a second RADIUS server, or a rule that puts the port in a preset VLAN when the server is unreachable (*critical VLAN*). In the command style used in L73, you enter three lines on the port:

```
SW1-OFFICE(config-if)# authentication event server dead action authorize vlan 10
SW1-OFFICE(config-if)# authentication event server dead action authorize voice
SW1-OFFICE(config-if)# authentication event server alive action reinitialize
```

The first line admits the PC to VLAN 10. The second does the same for the **phone**, in its voice VLAN: if you forget it, the phones go dead right in the middle of an outage. The third repeats the authentications when the server comes back. Before you rely on these lines, check them against the model and software version of your switch, and try them in the lab by stopping the RADIUS service. Marta chooses the fallback VLAN: for a few desks, a second server is not worth the money today. The accepted risk goes in the decision log (76.4).

> **Common mistake · Deciding the stop criterion on the spot.** At 10:40 one test is still missing, the solution is “almost there”, and going back feels like a defeat. This is exactly when people make their worst decisions. That is why you write the criterion **beforehand**, with a time, and stick to it. Rolling back according to the plan is not a failure: it is the plan working.

<a id="q-l76-01"></a>
**Stop and try · Q-L76-01** · *single choice*

At 9:40, after the first phase, Marta's PC gets in, but the phone doesn't: the server sees it through MAB and answers yes, but the phone still has no line. The criterion says 15 minutes. At 9:55 the cause is not clear. What do you do?

- **A.** Roll back Gi1/0/1, as planned.
- **B.** Go on with the other ports: the PC works.
- **C.** Turn off 802.1X on the whole switch with `no dot1x system-auth-control`.
- **D.** Keep trying for another hour: the window lasts until 11:00.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: you apply the rollback you wrote, one line, and look for the cause calmly, in the lab. One clue to check: the server must tell the switch that the device is a **phone**, with the attribute from [73.5](L73_sicurezza_avanzata.md#l73_5); that phone's profile on the server may not have it.
- **B.** You would spread the fault to two more phones.
- **C.** This rollback was **not** in the plan, and it affects much more than necessary.
- **D.** This is deciding the criterion on the spot, exactly what the common mistake describes.

</details>

In our story, the phone gets in on the first try. The first phase ends at 9:35, the second at 10:20. The test laptop is kept out, as it should be. Sara saves, copies, and updates the documents.

---

<a id="l76_3"></a>
## 76.3 Monday morning: the review afterward

Monday, September 25, 8:10. Sara's cell phone rings: the phone on the third desk is dead. On the switch:

```
SW1-OFFICE# show authentication sessions interface GigabitEthernet1/0/3
Interface    MAC Address    Method  Domain  Status  Fg  Session ID
--------------------------------------------------------------------------------
Gi1/0/3      001a.2b3c.77e1 dot1x   DATA    Auth        C0A80AE2000000…
Gi1/0/3      6c41.0e88.12a4 mab     UNKNOWN Unauth      C0A80AE2000000…
```

(Reconstructed output.) The PC is there; the second device, with a MAC nobody has seen before, is not recognized. It is a phone. On Saturday afternoon, after the change was finished, the phone system supplier came by to replace a “faulty” phone: a visit scheduled weeks earlier, which nobody had told you about.

Sara does not roll everything back: the stop criterion applied to Saturday's window. Now there is only **one** fault, the cause is clear, and the fix is small. She adds the new MAC to the server, restarts the authentication with `clear authentication sessions interface GigabitEthernet1/0/3`, and at 8:30 the phone rings.

Finished? Almost. The fault is repaired; the **cause** is still there. The next phone that gets replaced will do the same thing.

<a id="t-l76-02"></a>
**Table 76.2 · T-L76-02** · the September 25 review, on one page

| Question | Answer |
| --- | --- |
| **What happened** | the phone on desk 3 was dead from Saturday afternoon, when it was replaced; during working hours, from 8:00 to 8:30 on Monday |
| **Impact** | one line for half an hour; no missed calls (forwarded to Marta's cell phone) |
| **How we noticed** | a phone call from the user. No alert |
| **Direct cause** | the new phone's MAC was not registered on the RADIUS server |
| **Why our safeguards didn't stop it** | the phone was replaced without notice, and the MAB list is updated by hand |
| **What changes** | 1) for the phone system supplier: every replacement is reported to Sara **beforehand** (owner: Marta, by Friday); 2) the MAB list is generated from the inventory instead of being written separately (Sara, October); 3) an alert when a desk port has an unauthorized device for more than 10 minutes (Sara, October) |

Here is the answer to **P-L76-02**: it is **C**. “Solved” (**A**) means that the symptom is gone: in a month it will be back. There is nobody to blame (**B**), and looking for someone teaches only one thing: to hide mistakes, so the next review will have less information. Companies call this a **blameless** review. The time of day (**D**) has nothing to do with it: the phone would have been replaced anyway.

Notice the third action: it connects the review to what you learned in [75.7](L75_osservare.md#l75_7). The first report came from a person, and a good alert can get there before they do.

> **In the real world · How big should a review be?** In proportion to the problem. For a phone that was dead for half an hour, one page written in twenty minutes is enough. For a site that was down for a day, you need a meeting and a precise timeline (L46, the clocks). The format stays the same: what happened, impact, cause, why the safeguards didn't work, what changes, who and by when.

<a id="q-l76-02"></a>
**Stop and try · Q-L76-02** · *multiple choice (more than one correct answer)*

Which of these are good **actions** for a review? Select all the correct answers.

- **A.** “Be more careful.”
- **B.** “The MAB list is generated from the inventory, every night.”
- **C.** “The supplier reports replacements to Sara before making them. Owner: Marta, by Friday.”
- **D.** “Suspend the phone system supplier.”
- **E.** “Alert if a desk port has an unauthorized device for more than 10 minutes.”

<details>
<summary>Feedback</summary>

**Correct answers: B, C, E.**

- **A.** You can neither check it nor assign it to anyone: it is just a wish.
- **B.** Correct: it removes the manual step that was forgotten.
- **C.** Correct: concrete, with an owner and a date.
- **D.** It punishes without changing the way you work: the next supplier would do the same, if nobody has asked them for anything different.
- **E.** Correct: next time you will know before the user does.

</details>

---

<a id="l76_4"></a>
## 76.4 Documenting the why

By Wednesday the 27th, Sara has already checked half of the documentation against the devices, just as you did with the graph-paper notebook ([67.1](L67_documentazione.md#l67_1)). She found two old descriptions, and corrected them with one request each. Then comes a question that no document can answer:

> “Why doesn't `R2-GARAGE` have IPv6? Why is the management network a /28, if it's already full? I'm not saying it's wrong. I'd like to know if I can change it.”

The documentation from L67 describes the network **as it is**. It does not say **why** it is that way, or which alternatives you rejected. The answer is in the heads of the people who were there, and one day those people will be somewhere else.

<a id="t-l76-03"></a>
**Table 76.3 · T-L76-03** · three types of documents

| Type | Question it answers | Examples at the garage | When it is updated |
| --- | --- | --- | --- |
| **State** | what is it like now? | diagrams, addressing plan, inventory, configurations (L67) | at every change |
| **Procedures** | how do you do it? | adding a PC, restoring a switch, opening the service port | when the way of doing it changes, or when a procedure didn't work |
| **Decisions** | why is it like this? | every choice that someone, one day, will want to question | when you decide, and never again: you add a new decision that replaces the old one |

The **decision log** is the cheapest of the three. Each entry takes just a few lines.

<a id="t-l76-04"></a>
**Table 76.4 · T-L76-04** · two entries in the log (reconstructed by Sara with you)

| Field | Entry 7 | Entry 19 |
| --- | --- | --- |
| **Date and who** | 2027 (L42), Marta and the technician | September 23, 2028, Marta, Sara, you |
| **Decision** | `R2-GARAGE` protects internal traffic; the Internet, the body shop, and IPv6 stay on R1 | when the RADIUS server is unreachable, on the desk ports the PCs go into VLAN 10 and the phones into the voice VLAN |
| **Rejected alternatives** | two equal routers with two exits | a second RADIUS server; closed ports with no exceptions |
| **Reason** | cost and simplicity; only one Internet line at the time | few desks: the second server costs more than the risk |
| **Accepted consequences** | if R1 goes down, the Internet and the other sites go down too (partly out of date since L70) | with the server down, anyone at an outlet gets in unchecked |
| **Review if** | a second line arrives (it has: see entry 15) | there are more than ten desks, or a second server arrives |

The “review if” row answers Sara's question: yes, you can change it, and the log says **when** it makes sense to do so. For entry 7, the condition has already come true with the second line in L70, and entry 15 tells that story: this shows that a log must be reread, not just written.

And the full management VLAN? It was already on the list of open tasks in [67.9](L67_documentazione.md#l67_9). Sara takes it as her first project, and the first line of the request she writes is: “Before changing the /28, list all the rules that mention it.” There are quite a few: `MGMT-VTY` on every device, the `PROTECT-MGMT` ACL from [73.6](L73_sicurezza_avanzata.md#l73_6), and ACL 10 for SNMP. She has understood how you work here.

> **Break.** Stop here if you need to. When you start again, answer these: what does a stop criterion add to a rollback plan? What are the fields of an entry in the decision log?

<a id="ct-l76-01"></a>
**Your turn · CT-L76-01** · Sara's first day, if it had gone badly

*(An invented variation on the story.)* Imagine that on her first day Sara had done this: removed `authentication open` from all the ports at 11:00 that Monday, with no sheet, “because the monitoring says it's fine anyway”. At 11:05, two PCs and a phone are shut out. She puts the line back, but on only two ports, and goes to lunch.

1. List **four** mistakes in method, using the parts of the sheet.
2. What was left in a dangerous state at 11:10?
3. Write the review in six lines, without blaming anyone. Which actions do you propose?

<details>
<summary>Solution</summary>

1. No **risk** assessed (the monitoring showed two devices that would be shut out); a **window** during working hours, with nobody told; no **stop criterion** or **rollback** written, so the rollback was only partial; no final **verification** and no **closing** (documents, log). The **phases** are missing too: all the ports at once.
2. A closed port with a device shut out, and nobody who knows about it. In addition, the running configuration does not match any document: this is the drift from [67.8](L67_documentazione.md#l67_8).
3. An outline: “Monday, 11:00–11:40, two PCs and a phone without a network. Direct cause: 802.1X was closed without fixing the cases already known from the monitoring. Why it happened: the procedure in 67.6 existed for new changes, but people were not in the habit of using it, and nobody asked for the sheet. Actions: changes to ports are made from a sheet reviewed by a second person; in a new person's first week, every change is made by two people.” The action is about the way of working, not about Sara.

</details>

---

<a id="l76_5"></a>
## 76.5 After the CCNA: the map

On Thursday, at lunch, Sara asks: “What are you going to do next? I was thinking about a CCNP, but I don't know which one.”

First, a warning that applies to this whole section. Certifications, exams, prices, and rules **change**, sometimes from one year to the next. The facts below were checked on the official websites on **December 22, 2026**. If you are reading this later, treat them as a starting point to verify: “check the official website” applies to every line.

<a id="f-l76-01"></a>
**Figure 76.1**

![Four-level map of Cisco certifications: entry, associate, professional, expert. From the CCNA, the professional paths go up by area, each with a core exam and a concentration exam. From every area except Cybersecurity you can continue to the CCIE; the CCDE is a separate path. All associate and professional certifications last three years and are renewed with continuing education credits or with an exam.](../figure/L76/F-L76-01.svg)

The levels of Cisco certifications and the main paths after the CCNA, as of December 22, 2026. The arrows show recommended paths, not requirements.

<a id="t-l76-05"></a>
**Table 76.5 · T-L76-05** · the main paths (checked on December 22, 2026)

| Certification | Exams | Notes |
| --- | --- | --- |
| **CCNA** | 200-301 | 120 minutes, 300 USD plus tax; no prerequisites; version 1.1 until February 2, 2027, version 2.0 from February 3, 2027 |
| **CCNA Automation** | 200-901 CCNAAUTO | called DevNet Associate until February 3, 2026; 120 minutes, 300 USD |
| **CCNA Cybersecurity** | 200-201 CCNACBR | formerly CyberOps Associate; 120 minutes, 300 USD |
| **CCNP Enterprise** | 350-401 ENCOR plus **one** of 300-410 ENARSI, 300-415 ENSDWI, 300-420 ENSLD, 300-435 ENAUTO, 300-440 ENCC, 300-445 ENNA | the core exam takes 120 minutes and costs 400 USD; the concentration exams take 90 minutes and cost 300 USD. ENAUTO also appears in the Automation path |
| **CCNP Security** | 350-701 SCOR plus one concentration exam | SCOR has been at version 2.0 since August 27, 2026 |
| **CCNP Automation** | 350-901 AUTOCOR plus one | formerly DevNet Professional |
| **CCNP Cybersecurity** | 350-201 CBRCOR plus one | formerly CyberOps Professional |
| **Other CCNPs** | Data Center 350-601, Service Provider 350-501, Collaboration 350-801, Wireless 350-101 WLCOR | you also need one concentration exam from the same area |
| **CCIE** | the core exam of your area, plus a one-day hands-on **lab** | lab 1600 USD, 1900 at some mobile locations; locations and booking on the website. Available for all the CCNP areas except Cybersecurity |
| **CCDE** (network design) | 400-007, written, plus an eight-hour **practical** exam | expert level like the CCIE, but it does not go through the core exam of an area. Written exam 120 minutes, 450 USD; practical 1600 USD |
| **CCST** (entry) | for example 100-150 Networking | 125 USD; designed for beginners. Those earned on or after July 15, 2025, last **five** years and are renewed only with an exam |

Prices are in US dollars, before tax; what you pay in your country may be different.

**Staying certified.** These rules apply to the CCNA and the CCNP:

- the certification lasts **three years**;
- you renew it **before** it expires in one of two ways: by passing the same exam again or a higher-level one (for the CCNP: one core exam, or two concentration exams), or by collecting **Continuing Education** (CE) credits: 30 for the CCNA, 80 for the CCNP. Exams are worth credits too: 30 for an associate-level exam, 40 for a concentration exam, 80 for a core exam;
- if the expiration date passes, there is no extension: you have to earn the certification again by exam;
- a new three-year period starts on the day you meet the requirement.

Two rules about exams: if you do not pass an exam, you can retake it after **5 days** (30 for the CCIE lab); you cannot retake an exam you have already passed for **180 days**.

**Outside Cisco.** CompTIA **Network+** (exam N10-009, valid for three years, renewable with credits) covers the basics without tying you to one vendor. Certifications from the big cloud providers and those on Linux are useful if you work close to the servers: for their exams and rules, check the website of each organization.

<a id="cg-l76-01"></a>
**Guided case · CG-L76-01** · Sara's expiration date

Sara passed the CCNA on June 15, 2027. Complete the sentences.

1. If she does nothing, the certification expires on **____**.
2. To renew it with credits, she needs **____** of them. If she has 22 in June 2030, she still needs **____**, which she must earn before the expiration date.
3. If she passes the CCNP Enterprise core exam in May 2030, is her CCNA renewed? **____**. Until when? **____**.
4. If she notices the expiration date on June 20, 2030, what does she have to do? **____**.

<details>
<summary>Feedback</summary>

1. **June 15, 2030**: three years after she passed.
2. **30**; she still needs **8**.
3. **Yes**: a higher-level exam renews the CCNA too. For **three years from the date of the exam**, that is, until May 2033.
4. **Take the CCNA exam again**: after the expiration date there are no extensions.

</details>

**Jobs and salaries.** Here the book promises nothing, and you should be wary of anyone who does. A certification says that you passed an exam; it does not guarantee a job or a salary. What companies offer depends on the country, the city, the industry, the job market at the time, and you. What you can do is look at **real job ads** in your area: which roles they are looking for (help desk technician, network technician, systems administrator, network operations center operator), what they ask for, and how often they mention a certification or hands-on experience.

<a id="q-l76-03"></a>
**Stop and try · Q-L76-03** · *single choice*

Sara has to choose between CCNP Enterprise and CCNP Security. Which criterion makes the most sense?

- **A.** The one with more exams, because it is worth more.
- **B.** The one she needs for the job she wants to do.
- **C.** The one with the cheapest exam.
- **D.** The one a colleague chose, so they can study together.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** They have the same structure: one core exam and one concentration exam.
- **B.** Correct: she should look at the job ads in her area and at the work she does today, and first try a few labs from both. That will also tell her whether she likes the topic enough to study it for months.
- **C.** Cost matters, but the prices are the same, and the exam is not the biggest expense: time is.
- **D.** The colleague has a different job and different interests.

</details>

<a id="q-l76-04"></a>
**Stop and try · Q-L76-04** · *true or false, with reasons*

“If the certification expired a week ago, you just need to collect the missing credits and ask for an extension.”

<details>
<summary>Feedback</summary>

**False.** According to the rules checked on December 22, 2026, you must complete the renewal **before** the certification expires, and there are no extensions: after that, you have to earn the certification again by exam. Credits also have a period of validity, and you have to register them by following the program's procedures.

</details>

---

<a id="l76_6"></a>
## 76.6 Ask the person who built it

Friday, six in the evening. Sara closes her laptop and asks Marta her last question of the week:

> “When I find something I don't understand, and it's not in the documents, who do I ask?”

Marta doesn't even need to think about it. She points at you.

> “The person who built it.”

That evening, at home, you open your study log to the **first page**. There is a date, and one or two sentences you wrote on the day of [L01](L01_come_usare_il_libro.md#l01_1): why you had started. Reread them. There is no need to comment on them: you know what they said, and what has changed.

Then reread Marta's first problem. Three symptoms and three opinions.

<a id="t-l76-06"></a>
**Table 76.6 · T-L76-06** · the three problems from the first day

| Symptom | What it was | Where you understood it |
| --- | --- | --- |
| Sometimes an estimate won't print | a printer on the Wi-Fi of the provider's box, very probably on a channel crowded by the neighbors; moved to a cable during the migration | [37.1](L37_statiche_ipv4.md#l37_1), [49.9](L49_wifi_radio.md#l49_9) |
| The shop software is slow | among other things, a cable crushed by the wheels of a chair, connected at 100 Mbit/s instead of 1 Gbit/s | [L09](L09_rame.md#l09_1) |
| The video call freezes | a 30 GB backup that started at 8:00 and filled the upload; later on, the queue on the download side and priority for voice | [6.6](L06_velocita_e_misure.md#l06_6), [22.6](L22_tcp_udp.md#l22_6), [71.8](L71_qos.md#l71_8) |

And the opinions? The cousin wanted a new router: a router really did arrive, but to divide and connect the networks, not to make the printer work. The supplier said “it's the Wi-Fi”: about the printer, they were partly right. The young man at the computer store wanted better cables: about the shop software, he was partly right too. Each of them had a piece of the answer. None of them had a method for finding out **which** piece, and where.

Now you have the method. The eight o'clock backup came back in [L75](L75_osservare.md#l75_4) too, many lessons later: the first time you found it with a calculator, the second time with the router's flow data.

<a id="f-l76-02"></a>
**Figure 76.2**

![On the left, the network on the first day: three computers, a wireless printer, and the provider's modem. On the right, today's network: three connected sites, with routers, switches, Wi-Fi, phones, cameras, servers, and the garage's two Internet lines.](../figure/L76/F-L76-02.svg)

The garage's network on the first day and today, at the same scale. The two lines to the Internet are the garage's; the body shop and the tire store also have a line of their own, not drawn here: it carries the tunnels, shown in green.

One more thing before you close the study log. The book ends; the network doesn't. Next week Sara will change the management /28, and something won't go as planned. The phone system supplier will forget to tell you something. Marta's cousin will have a new idea. That's fine: now you know where to start.

---

<a id="l76_7"></a>
## 76.7 Lab: coming full circle

<a id="a-l76-01"></a>
**Activity · A-L76-01** · the second page of your study log

1. Without looking at the solutions, retake the quiz in [L01](L01_come_usare_il_libro.md#l01) and one quiz of your choice from Part III. Write down how sure you are of each answer, as you did on the first day.
2. Reread the pages of your study log from that first week: the answers you gave then, the “I don't know” entries, the cards you kept getting wrong.
3. Write the **second page** of your study log, in five lines: today's date; what you can do now that you couldn't do then; a topic that is still not clear to you; your next step, with a date.
4. Choose one of your lab networks (for example, the one from L66) and prepare the handover from [67.9](L67_documentazione.md#l67_9) for someone who has never seen it: state, one procedure, two entries in the decision log.

<details>
<summary>What to expect</summary>

The L01 questions are about studying, not about networks, and you will probably get through them in a few minutes: look instead at the column showing how **sure** you were. The quiz from Part III, which was hard work back then, should now seem almost obvious. If something is not right, it is not a failure: it is the first item in your next plan, the same advice as in 1.9.

For the second page, there is no right answer. A good page is precise: “I can read a routing table and find out why a packet isn't arriving” is better than “I know networks”. And the next step has a date, like the plan from the first day.

</details>

<a id="a-l76-02"></a>
**Activity · A-L76-02** · version without instructions: a real change, on a small scale

Choose a change on **your own** home or lab network, for example changing the Wi-Fi password or moving a device to a different network. Write the full sheet (with stop criteria and a message to the people who use the network), carry out the change, and write the review even if everything went well.

<details>
<summary>What to expect</summary>

It seems excessive, and that is the point: you will find that the hard part is not the command, but the **communication** (who needs to know that the Wi-Fi will have a different password tomorrow? the TV? the printer?) and the **verification** (how do you know that all the devices have reconnected?). Even the review of a successful change usually contains a line such as “next time I would tell people earlier”. That line is the reason you write it.

</details>

---

<a id="l76_8"></a>
## 76.8 Explain it in your own words

<a id="e-l76-01"></a>
**Explain it in your own words · E-L76-01** · *open answer*

Sara asks you: “How did you learn all this, if you had never done it before?” Answer in 6–8 lines, honestly. Use: questions before answers, spaced review, mistakes, lab.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- describes a method, not a talent;
- mentions the questions asked **before** knowing the answer and the **review** spaced out over several days;
- treats **mistakes** as information to write down;
- explains the role of the **lab**: trying things and breaking them where it does no harm;
- does not exaggerate: it also says what you don't know yet.

**Example:** “One piece at a time, with a boring method. Every topic started with questions I couldn't answer, and I often got them wrong; I wrote those mistakes in a notebook and went back to them after a few days, then after a week. I understood many things by breaking them in the lab, where it cost nothing. And I learned them on a real network that grew along with me: every problem Marta had was a lesson. I don't know everything: I've seen BGP, but I've never really used it. But when I don't know something, I know where to start.”

</details>

---

<a id="l76_r2"></a>
## Summary

- A risky change: the sheet from [67.6](L67_documentazione.md#l67_6), plus **phases**, **stop criteria** written beforehand, and **communication** to the people it affects.
- You decide based on **data** (the monitoring), not on hope. Rolling back according to the plan is the plan working.
- After a problem, a **blameless review**: what happened, impact, cause, why the safeguards didn't work, actions with who and by when.
- Three types of documents: **state**, **procedures**, **decisions**. The decision log tells you why, which alternatives there were, and when to review the choice.
- The CCNA and the CCNPs last three years and are renewed **before** they expire, with an exam or with credits; CCSTs earned since July 15, 2025 last five years and are renewed only with an exam. The facts change: check them on the official website.
- No certification guarantees a job. Look at real job ads, try labs, choose the work you want to do.
- The network does not end with the book: now you know where to start.

---

<a id="l76_v"></a>
## 76.9 Lesson quiz

Eleven questions; the last four review L67, L73, L48, and L01. Write down how sure you are of each answer, then check in section 76.10.

<a id="v-l76-01"></a>
### V-L76-01 · single choice

What is the difference between a **stop criterion** and a rollback plan?

- **A.** They are the same thing with two names.
- **B.** The criterion says **when** to go back; the rollback plan says **how**.
- **C.** The criterion is written after the change, the rollback plan before you start.
- **D.** The rollback plan is needed only if the router restarts.

<a id="v-l76-02"></a>
### V-L76-02 · put in order

Put the steps for closing 802.1X in order.

- **A.** Remove `authentication open` on the first port and verify.
- **B.** Read the monitoring results and fix the cases that would be kept out.
- **C.** Update the documents and the log.
- **D.** Extend the change to the other ports and also test an unregistered device.
- **E.** Write the sheet and tell the people who use the desks.

<a id="v-l76-03"></a>
### V-L76-03 · single choice

During the window, a stop criterion is met. What do you do?

- **A.** Apply the planned rollback.
- **B.** Keep trying for another half an hour.
- **C.** Ask the people who use the desks if they can wait.
- **D.** Leave the configuration as it is and come back on Monday.

<a id="v-l76-04"></a>
### V-L76-04 · find the mistake

In a review you read: “Cause: human error by Sara. Action: Sara will be more careful.” What is wrong with it? Rewrite the cause and the action.

<a id="v-l76-05"></a>
### V-L76-05 · matching

| Document | Type |
| --- | --- |
| 1. “Why the management network is a /28: decision made in 2027, to be reviewed if we need more than 14 addresses” | a. state |
| 2. The updated addressing plan | b. procedure |
| 3. “How to add a phone: register the MAC, then connect it” | c. decision |

<a id="v-l76-06"></a>
### V-L76-06 · calculation

A CCNA certification was earned on March 10, 2028. When does it expire? If on February 1, 2031, the holder has 18 CE credits, how many more do they need, and by when?

<a id="v-l76-07"></a>
### V-L76-07 · open answer

A friend tells you: “I'm getting the CCNA, so in six months I'll be earning twice as much.” What do you answer, in three or four lines, without discouraging them and without promising anything?

<a id="v-l76-08"></a>
### V-L76-08 · review L67 · single choice

While you are activating a port on `SW-TIRES`, you notice a wrong description on another port. What do you do?

- **A.** Correct it right away, while you are at it.
- **B.** Correct all the descriptions on the switch.
- **C.** Make a note and open a separate request.
- **D.** Ignore it: it is not part of your job.

<a id="v-l76-09"></a>
### V-L76-09 · review L73 · single choice

Why should MAB go together with limited permissions?

- **A.** Because it is slow.
- **B.** Because it relies on the MAC, which can be copied.
- **C.** Because it does not use RADIUS.
- **D.** Because it works only with phones and not with PCs.

<a id="v-l76-10"></a>
### V-L76-10 · review L48 · single choice

Before a change on a remote router, you want a safety net in case you lock yourself out. What do you use?

- **A.** `copy running-config startup-config` right after the change.
- **B.** A backup Telnet session.
- **C.** A restart of the router before you begin.
- **D.** A timed rollback, such as `reload in`.

<a id="v-l76-11"></a>
### V-L76-11 · review L01 · single choice

You want to remember the topics in this book for years. Which habit works best?

- **A.** Rereading the lessons from the beginning every now and then.
- **B.** Underlining the important parts.
- **C.** Questions and cards, at longer and longer intervals.
- **D.** Studying everything again the week before each renewal.

---

<a id="l76_s"></a>
## 76.10 Explained solutions

<a id="s-v-l76-01"></a>
### Solution V-L76-01

**Correct answer: B.**

- **A.** They are two different decisions, and you make both of them beforehand.
- **B.** Correct: without a criterion, the rollback comes too late; without a plan, it goes badly.
- **C.** If you write it afterward, you are deciding the criterion on the spot.
- **D.** You need one for every change.

Reread [76.2](#l76_2).

<a id="s-v-l76-02"></a>
### Solution V-L76-02

**Correct order: B, E, A, D, C.**

First the data, then the sheet and the message, then the phases, and finally the closing steps. Reread [76.2](#l76_2).

<a id="s-v-l76-03"></a>
### Solution V-L76-03

**Correct answer: A.**

- **A.** Correct, even if the solution seems close: the criterion exists so that you don't have to decide under pressure.
- **B.** This is deciding the criterion on the spot.
- **C.** The criterion is already the answer to this question, asked earlier and with a clear head.
- **D.** This leaves a half-finished configuration that does not match any document.

Reread [76.2](#l76_2).

<a id="s-v-l76-04"></a>
### Solution V-L76-04

“Human error” is not a cause: it is the point where people stop looking. And “be more careful” cannot be checked. Questions to ask: why was the mistake possible? Why did no safeguard stop it? One way to rewrite it: “Cause: the port number was copied by hand; no second person reviewed the sheet. Actions: the commands are generated from the port table; for new changes, the sheet is reviewed by another person. Owner: …, by …”. Reread [76.3](#l76_3).

<a id="s-v-l76-05"></a>
### Solution V-L76-05

**1–c, 2–a, 3–b.** Reread [76.4](#l76_4).

<a id="s-v-l76-06"></a>
### Solution V-L76-06

It expires on **March 10, 2031**. The holder needs 30 credits, so **12** more, to be earned and registered **before** March 10, 2031. The alternative is an exam that counts for renewal, again before that date. Reread [76.5](#l76_5).

<a id="s-v-l76-07"></a>
### Solution V-L76-07

A good answer: the CCNA is a good starting point and shows real knowledge, but no certification guarantees a job or a salary; it depends on the area, the industry, and experience. Practical advice: look at real job ads in your area, do a lot of labs, look for a chance to work on a real network, even a small one. Reread [76.5](#l76_5).

<a id="s-v-l76-08"></a>
### Solution V-L76-08

**Correct answer: C.**

- **A.** “While I'm at it” changes the risk of the change and makes the causes harder to tell apart.
- **B.** Even worse: an unplanned change, and a big one.
- **C.** Correct: it is a new request.
- **D.** Wrong documentation is everyone's problem; making a note of it takes a minute.

Reread [67.6 in L67](L67_documentazione.md#l67_6).

<a id="s-v-l76-09"></a>
### Solution V-L76-09

**Correct answer: B.**

- **A.** Speed has nothing to do with it.
- **B.** Correct: anyone who copies the MAC should get only what the imitated device needs.
- **C.** MAB does use RADIUS: the switch sends the MAC to the server.
- **D.** It is used for printers, cameras, and any device without 802.1X.

Reread [73.5 in L73](L73_sicurezza_avanzata.md#l73_5).

<a id="s-v-l76-10"></a>
### Solution V-L76-10

**Correct answer: D.**

- **A.** Saving right away makes a mistake permanent too.
- **B.** Telnet is in plaintext, and it goes through the same ACL that you might get wrong.
- **C.** A restart protects you from nothing and interrupts the service.
- **D.** Correct: if you lock yourself out, the router goes back to the good configuration by itself; if all goes well, you cancel the reload. The other form is `configure terminal revert timer`, which requires `archive`.

Reread [48.5 in L48](L48_configurazioni_software.md#l48_5).

<a id="s-v-l76-11"></a>
### Solution V-L76-11

**Correct answer: C.**

- **A.** Rereading gives you a feeling of familiarity, not the ability to remember.
- **B.** Underlining is rereading with a pen in your hand.
- **C.** Correct: answering without looking, some time later. Recalling and spacing are the habits from the first day.
- **D.** This is last-week studying: it works for a few days.

Reread [1.6 in L01](L01_come_usare_il_libro.md#l01_6).

---

<a id="l76_k"></a>
## 76.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L76-01 | What does a stop criterion add to a rollback plan? | **When** to go back, decided beforehand and with a time |
| K-L76-02 | Why are risky changes made in phases? | A mistake affects fewer people, and you find it sooner |
| K-L76-03 | What are the questions in a review? | What happened, impact, cause, why the safeguards didn't work, actions with who and by when |
| K-L76-04 | Why a blameless review? | People who get punished hide mistakes, and the review loses information |
| K-L76-05 | What are the three types of documents? | State, procedures, decisions |
| K-L76-06 | What does an entry in the decision log say? | Decision, rejected alternatives, reason, accepted consequences, when to review it |
| K-L76-07 | How long does a CCNA last, and how do you renew it? | Three years; before it expires, with an exam or with 30 CE credits |
| K-L76-08 | What does a CCNP consist of? | One core exam for the area plus one concentration exam |
| K-L76-09 | Where do you check exams, prices, and rules? | On the official website, always: they change over time |

---

<a id="l76_f"></a>
## Lesson sources

- Cisco, official page of the CCNA certification (exam 200-301, duration, price, versions, validity) (checked on December 22, 2026).
- Cisco, *Recertifying your Cisco certification*, *Continuing Education Policies*, and *CCST FAQ* (three years, credits required per level, no extensions, credits for each exam, CCST rules) (checked on December 22, 2026).
- Cisco, *Continuing Education Portal Guide* (credits awarded for each type of exam): <https://www.cisco.com/c/dam/en_us/training-events/certifications/continuing-education-portal-guide.pdf>.
- Cisco, *Exams List* (list of exams and numbers) and *Exam, Testing, and Certification Policies* (waiting times between attempts) (checked on December 22, 2026). Price of the CCST (125 USD) → source not yet confirmed.
- Cisco, pages of the CCNP Enterprise and CCNA Automation certifications; Cisco Learning Network blog, announcement of the DevNet and CyberOps name change (February 2026) and announcement of CCNA version 2.0 (2026) (checked on December 20 and 22, 2026).
- Cisco, page of the CCDE certification and page of the expert-level exams (CCDE 400-007 and practical, prices, CCIE areas) (checked on December 22, 2026).
- CompTIA, official Network+ page (N10-009, validity and renewal) (checked on December 20 and 22, 2026).
- Cisco, 802.1X guide for Catalyst 9200 (IOS XE 17.9.x), and *Security Command Reference*: behavior when the RADIUS server is unreachable.

The reviews, the log, and the RADIUS server results are reconstructed; the output in 76.3 is reconstructed. The case in CT-L76-01 is invented. All the facts about certifications, prices, and rules may have changed after December 22, 2026: check them on the official website.

---

[← Lesson 75 · Observing the network](L75_osservare.md) · [Contents](../README.md#contents) · [Appendix A · Glossary →](../appendici/A_glossario.md)
