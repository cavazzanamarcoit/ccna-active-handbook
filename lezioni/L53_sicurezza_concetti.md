<a id="l53"></a>
# Lesson 53 · Thinking about security

*Part VIII · Defending the network*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural break is after section 53.5. |
| **You need** | A notebook. For the lab in section 53.8, Packet Tracer. |
| **Before this lesson** | [L22 TCP and UDP](L22_tcp_udp.md) (ports and services). It also helps to know [L20 ARP](L20_arp.md) (the ARP spoofing in 20.6) and VLANs ([27.2 in L27](L27_vlan.md#l27_2)). |
| **CCNA v2.0 exam** | Foundation: the v2.0 exam topics have no objective dedicated to security vocabulary, but the questions on AAA, ACLs, Layer 2 security, and VPNs (4.1–4.7) assume you know the terms in this lesson: threat, vulnerability, exploit, mitigation. |

**By the end of this lesson, you will be able to:**

1. tell apart **threat**, **vulnerability**, **exploit**, and **risk**, with an example from the garage for each one;
2. explain what it means to protect **confidentiality**, **integrity**, and **availability**;
3. recognize the most common attacks: **phishing** and social engineering, malware and **ransomware**, password attacks, **DoS/DDoS**, **spoofing**, **man-in-the-middle**, reconnaissance;
4. describe the basic defenses: **defense in depth**, **least privilege**, **MFA**, updates, training, **segmentation**, backups;
5. build a **map of attacks and defenses** for a small network and decide where to start.

---

<a id="l53_1"></a>
## 53.1 Today's problem: the suspicious email

Monday, 8:40. Marta calls you over to her desk, coffee cup still in hand.

> “Look at this. It came in last night. I was about to click, and then it struck me as odd that the provider would write to me at three in the morning. What do you think, is it real?”

On the screen there is a message like this:

```text
From:     Provider Support <support@provider-support.example>
To:       marta@rossisgarage.example
Subject:  URGENT: your mailbox will be suspended within 24 hours

Dear customer,
we have detected unusual access to your mailbox.
To avoid suspension, confirm your credentials immediately:

        [ VERIFY MY ACCOUNT ]

If you do not confirm within 24 hours, your mailbox and all
its messages will be permanently deleted.

The Support Team
```

When you move the mouse over the button (without clicking), the real address of the link appears at the bottom left: `https://provider-verify.example/login`. But the garage's email is hosted at `provider.example` (L44).

This is **phishing**, and we will come back to it shortly, with all its warning signs. But the question Marta asks as she closes the message is a bigger one:

> “OK, we dodged that one. But what about the next one? The consultant who will be logging in to the devices, the storeroom tablets that the young seasonal workers use too, the body shop… Are we safe? And where do we even start?”

The technician smiles: “We start with the words. If you can't tell a danger from a weak point, you buy the wrong defenses.” That is today's job: learning to **think** about security before you configure it. The next six lessons (L54–L59) will put the map you build here into practice.

<a id="l53_p"></a>
### Take a guess

<a id="p-l53-01"></a>
**Take a guess · P-L53-01** · *prediction*

The shop server runs an operating system that has not received security updates for two years. In security terms, this fact is…

- **A.** a threat.
- **B.** an attack in progress.
- **C.** an exploit.
- **D.** a vulnerability.

<a id="p-l53-02"></a>
**Take a guess · P-L53-02** · *prediction*

Imagine that Marta had clicked and typed her email password on the fake site. Which defense, if it had been active, would still have kept the attacker out of her mailbox?

- **A.** An up-to-date antivirus program on Marta's PC.
- **B.** A long, complex password.
- **C.** A second factor: a code on Marta's phone at every login from a new device.
- **D.** A firewall between the garage's network and the Internet.

The answers will come in sections 53.2 and 53.6.

<a id="l53_r"></a>
### What you need to know already

<a id="r-l53-01"></a>
**Quick check · R-L53-01**

Telnet and SSH are both used to open a command line on a remote device. Which TCP ports do they listen on, and which of the two sends the password in plaintext?

<details>
<summary>Feedback</summary>

Telnet uses port **23**, SSH uses port **22**. **Telnet** sends everything in plaintext, including the password; SSH encrypts it. Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

</details>

<a id="r-l53-02"></a>
**Quick check · R-L53-02**

In a PC's ARP table, the gateway's IP suddenly appears with the MAC of another PC in the office. What could that mean?

<details>
<summary>Feedback</summary>

Either an address conflict or someone **pretending to be the gateway** so that they can watch the traffic go by (*ARP spoofing*). Reread [20.6 in L20](L20_arp.md#l20_6).

</details>

<a id="r-l53-03"></a>
**Quick check · R-L53-03**

A PC in VLAN 20 (storeroom) and one in VLAN 10 (office) are connected to the same switch. Can they talk to each other directly, without going through a router?

<details>
<summary>Feedback</summary>

**No.** Each VLAN is a separate broadcast domain and a separate IP network: to get from one to the other you need a router (or a Layer 3 switch). This mandatory crossing point is exactly where you will filter the traffic, in L55. Reread [27.2 in L27](L27_vlan.md#l27_2) and [36.2 in L36](L36_inter_vlan.md#l36_2).

</details>

---

<a id="l53_2"></a>
## 53.2 The words of security

Think of something you know well: the safe at the garage, where Marta keeps the week's cash.

- What you want to protect, the cash, is called an **asset**. On a network, the assets are the data (invoices, pay slips, the customer list), the services (the shop software, email), and the devices themselves.
- A **weak point** is a **vulnerability**: the old lock, the combination written on a note under the keyboard. On a network: software that has not been updated, a factory password nobody ever changed, a service that is running but that nobody uses.
- Whoever or whatever could take advantage of it is a **threat**: a thief, but also a fire or a careless employee. On a network: a criminal who sends phishing messages, a malicious program, a fault, a human error.
- The **concrete way** to take advantage of a vulnerability is an **exploit**: the lock pick made specifically for that model of lock. On a network, it is a program, a sequence of commands, or even just a crafted message that takes advantage of that precise flaw.
- **Risk** puts everything together: how **likely** it is that a threat will exploit a vulnerability, and how much **damage** it would do. In simple form: **risk = likelihood × impact**.
- Whatever reduces the risk is a **countermeasure** or **mitigation**: a new lock, an alarm, an insurance policy.

<a id="t-l53-01"></a>
**Table 53.1 · T-L53-01** · the words of security

| Term | The question it answers | With the safe | At the garage |
| --- | --- | --- | --- |
| Asset | What do I want to protect? | the cash | the invoices on the shop server |
| Vulnerability | Where is the weak point? | the old lock | the server's operating system, without updates |
| Threat | Who or what can take advantage of it? | the thief | ransomware that arrives in an attachment |
| Exploit | With what concrete tool? | the lock pick for that lock | the code that takes advantage of that flaw in the system |
| Risk | How likely is it, and how much would it cost? | theft: unlikely, medium damage | shop software down: likely, high damage |
| Countermeasure | What reduces it? | new lock, alarm | updates, backups, separate networks |

Here is the answer to **P-L53-01**: it is **D**. A system without updates is a **weak point**, a vulnerability: it does no damage by itself, but it is waiting for someone to exploit it. The **threat** (**A**) is that someone or something, for example a malicious program spreading on the network. The **exploit** (**C**) is the tool the threat uses to take advantage of the flaw. And there is no **attack in progress** (**B**): a weak point exists even when nobody is using it.

> **Common mistake · Confusing threat and vulnerability.** A quick test: the vulnerability is a **flaw** in what you are protecting, and you can correct it (update, change the password, turn off the service). The threat is **who or what** can take advantage of it: it often comes from outside, but it can also be internal (a careless or dishonest employee, a fault). You usually cannot eliminate it: you can reduce the weak points it needs and limit the damage.

**What do you do with a risk?** There are four options: **reduce it** (with countermeasures), **transfer it** (insurance, a contract with a supplier), **avoid it** (give up the risky activity: for example, do not make the shop software reachable from the Internet), or **accept it** knowingly, when the defense would cost more than the damage. Marta decides; you give her the facts she needs to decide.

<a id="es-l53-01"></a>
**Worked example · ES-L53-01** · the storeroom tablets

Marta mentioned the storeroom tablets. Let's apply the words, one by one.

| Word | On the storeroom tablets |
| --- | --- |
| Asset | above all, the **office** data (invoices, pay slips on the PCs in VLAN 10), which the tablets can reach today |
| Vulnerability | shared tablets, with the same PIN for everyone; apps installed by the young seasonal workers; no filter between VLAN 20 and VLAN 10 |
| Threat | a malicious app downloaded by mistake; a curious person with access to the tablet |
| Exploit | a program that, from the tablet, looks for open file shares on the network and copies their contents |
| Risk | **medium** likelihood (many users, little control) × **high** impact (personal and accounting data) = **high** risk |
| Countermeasures | personal PINs and updates on the tablets; **a filter that keeps the storeroom from reaching the office** (the ACLs in L55 and L56), letting through only the shop software |

**The reasoning in brief:** first the asset to protect, then the weak point, then who can exploit it. The risk decides how urgent it is; the countermeasure targets the vulnerability, because you usually cannot eliminate the threat.

<a id="q-l53-01"></a>
**Stop and try · Q-L53-01** · *matching*

Match each fact at the garage to the right word.

| Fact | Word |
| --- | --- |
| 1. The factory password `admin`, never changed, on the parking lot camera | a. threat |
| 2. A criminal group that searches the Internet for cameras with factory passwords | b. exploit |
| 3. The script that tries `admin/admin` on thousands of cameras in an hour | c. vulnerability |
| 4. “Likely and serious: if they take control of them, they can see the parking lot and use the cameras to attack others” | d. risk |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–b, 4–d.** The factory password is the weak point (vulnerability); the criminal group is the threat; the script is the concrete tool (exploit); the assessment “likely and serious” is the risk.

</details>

---

<a id="l53_3"></a>
## 53.3 What we protect: confidentiality, integrity, availability

Saying “I'm protecting the invoices” is not enough: protecting them from **what**? Experts use three words, often shortened to their initials, **CIA** (nothing to do with the American agency):

- **Confidentiality**: only those who have the right can **read** the data. Pay slips must not end up on the storeroom tablet.
- **Integrity**: nobody can **change** the data without us noticing. The IBAN (the bank account number) on an invoice must not change along the way.
- **Availability**: the service is there **when it is needed**. The shop software has to work on Monday morning, not just once the attack is over.

<a id="f-l53-01"></a>
**Figure 53.1**

![A triangle with confidentiality (only authorized people can read), integrity (nobody makes hidden changes), and availability (the service works when needed) at its corners, and the shop server in the center.](../figure/L53/F-L53-01.svg)

The three properties to protect: confidentiality, integrity, availability. Every attack affects at least one of them.

The three properties sometimes pull in opposite directions. A very long password that changes every week increases confidentiality but, if users forget it or write it on a note, it makes availability worse and, in the end, confidentiality too. Security is always a **trade-off**, and the person who decides the trade-off is the one who knows the business: Marta.

<a id="q-l53-02"></a>
**Stop and try · Q-L53-02** · *single choice*

An attacker intercepts the email in which the garage sends an invoice to a customer and, before it arrives, replaces the IBAN with their own. Which property is violated **by the change of IBAN**?

- **A.** Confidentiality.
- **B.** Integrity.
- **C.** Availability.
- **D.** None: the invoice arrived.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** Reading the invoice violates confidentiality, but the question is about the **change** of IBAN: that is a modification, and because of it the customer pays the attacker.
- **B.** Correct: the content was **modified** without anyone noticing.
- **C.** The invoice arrived on time: the service was available.
- **D.** Arriving is not enough: it has to arrive **intact**.

</details>

---

<a id="l53_4"></a>
## 53.4 Attacks that go through people

Many attacks do not start from a device but from a person. Convincing someone to open the door costs less than forcing the lock.

**Social engineering**. This is the art of manipulating people into doing something they shouldn't: giving away a password, opening an attachment, letting a stranger in. The most common forms:

- **Phishing:** a message (usually an email) that pretends to come from someone you trust and pushes you to click a link or open an attachment. If it is tailored to one specific person, it is called *spear phishing*; if it targets top executives, *whaling*. By SMS it is called *smishing*; by phone, *vishing* (from *voice*).
- **Pretexting**: a made-up story used to gain trust. “Good morning, I'm from the shop software support team. I need your password for an urgent update.”
- **Tailgating**: entering a locked area right behind someone who has a badge, perhaps with your hands full, carrying a big box.
- **Baiting**: a USB stick “forgotten” in the parking lot, labeled “Salaries 2027”.
- **Shoulder surfing**: watching the keyboard while someone types their password.

**Back to Marta's email.** It has nearly all the typical signs of phishing:

<a id="t-l53-02"></a>
**Table 53.2 · T-L53-02** · the warning signs in the suspicious email

| Warning sign | In Marta's email |
| --- | --- |
| Sender's domain similar but different | `provider-support.example` instead of `provider.example` |
| Link that leads somewhere else | the button points to `provider-verify.example` |
| Urgency and threats | “within 24 hours”, “permanently deleted” |
| Generic greeting | “Dear customer”, with no name |
| Request for credentials | “confirm your credentials”: a real provider never asks for your password by email |
| Unusual time and context | it arrived at three in the morning, and nobody was expecting it |

No single sign is proof. Together, they leave no doubt. And the golden rule applies even when the signs are missing: **if a message asks for credentials or money, verify it through another channel**. Marta can call the provider at the number on her contract, not the one in the message.

> **In the real world · What to do about phishing.** Do not click and do not reply. Report it to whoever manages the network (here, you and the technician), and then delete it. If someone has already clicked and typed the password: change it **immediately** from a safe device, check that no automatic forwarding rules have appeared in the mailbox (a classic way to spy on email silently), and notify the provider. Falling for it is nothing to be ashamed of: it is an incident, and the sooner someone reports it, the less damage it does.

**Malware.** This is the general name for *malicious software*. The families to recognize:

- **virus:** it attaches itself to a file or a program and activates when someone opens it;
- **worm:** it spreads **by itself** across the network, exploiting vulnerabilities in other computers, without anyone opening anything;
- **trojan** (Trojan horse): it looks like a useful program and hides a harmful function, for example a hidden way in for the attacker;
- **spyware** and *keyloggers*: they spy on you and record what you type, including passwords;
- **ransomware:** it **encrypts** the files and demands a ransom for the key. Today it is one of the most serious dangers for businesses, even small ones, often with the additional threat of publishing the stolen data.

**Password attacks.** If attackers cannot get someone to give them the password, they try to guess it:

- **brute force**: every combination, one after another; it works against short passwords;
- **dictionary attack:** common words and variations (`Garage2027!`); it works against passwords that seem “clever” but are predictable;
- **credential stuffing**: username and password pairs stolen from another site and tried here; it works because many people use the same password everywhere;
- *password spraying*: **one** common password tried on **many** users, to avoid triggering the lockout that follows too many attempts on the same user.

<a id="q-l53-03"></a>
**Stop and try · Q-L53-03** · *multiple choice (more than one correct answer)*

Giorgio receives an SMS: “Your package is being held at the depot. Pay the €1.99 fee by the end of today: https://fast-delivery.example/p”. Which elements make it suspicious? Select all the correct answers.

- **A.** The urgency: “by the end of today”.
- **B.** The small amount, which encourages you not to think too much.
- **C.** The fact that it arrives by SMS and not by email.
- **D.** The request to pay through a link you received.
- **E.** The fact that Giorgio is not expecting any package.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D, E.**

- **A.** Correct: being in a hurry stops you from thinking.
- **B.** Correct: whoever asks for €1.99 is really after the card details.
- **C.** The channel alone tells you nothing: real couriers send SMS messages too. It is *smishing* for the other reasons, not because it is an SMS.
- **D.** Correct: you enter payment details and credentials only on a site you open yourself, not through a link you received.
- **E.** Correct: a message that matches nothing you were expecting is the first alarm bell.

</details>

---

<a id="l53_5"></a>
## 53.5 Attacks that go through the network

Other attacks use the very mechanisms you studied in the earlier parts: addresses, ARP, ports.

**Reconnaissance**. Before attacking, attackers observe. They collect public information (the website, social media, job ads that mention the software in use: this is called *OSINT*, from *open-source intelligence*). Then, if they are already inside the network, they look for who answers: a **ping sweep** across all the addresses of a network, followed by a **port scan** of the live hosts, to find out which services they offer (an open port 22 says “there is SSH here”, L22). Reconnaissance does not break anything by itself, but it is the first step of almost every attack.

**DoS and DDoS.** A **Denial of Service** (DoS) attack targets **availability**: it floods a server or a line with more requests than it can handle, or sends it crafted messages that make it crash. If the requests come from **thousands** of infected devices acting together (a *botnet*, often made up of cameras and home routers with factory passwords), it is called a **DDoS** (*Distributed* DoS). Against a large DDoS, a small business cannot do much on its own: the real defense is at the provider or in dedicated protection services.

> **Under the hood · SYN flood and amplification.** Two classic techniques. A **SYN flood** opens thousands of TCP connections without ever completing the three-way handshake (L22): the server puts each one in a queue of half-open connections (the *backlog*), which has a limited number of places. When the queue is full, legitimate requests are refused or ignored too. **Amplification** sends small UDP requests to misconfigured public servers (DNS, NTP), with the source IP **forged** to match the victim's: the servers reply with much larger messages, all sent to the victim. UDP allows this because it has no handshake that would verify the sender.

**Spoofing**. This means putting an address that is not your own in the packets, to pretend to be someone else or to hide:

- **IP spoofing:** a false source IP, as in amplification;
- **MAC spoofing:** the network card uses the MAC of another device, for example to get past a check based on the MAC;
- **ARP spoofing:** false ARP replies that say “I am the gateway” (R-L53-02);
- **rogue DHCP server:** a device that answers DHCP requests before the real server does and hands out a false gateway or DNS server.

**Man-in-the-middle** (MITM). The attacker gets **between** two parties, reads (and perhaps modifies) everything that passes, and forwards it so that nobody notices. Spoofing is often the way to get in the middle: with ARP spoofing, the attacker's PC becomes a coworker's “gateway”; with an access point that imitates the garage's SSID (an *evil twin*, L51), the attacker controls the Wi-Fi network that people connect to. The strongest defense is to **encrypt** what travels (HTTPS, SSH, VPN): whoever is in the middle sees only unreadable data go by. On the switches, you will configure the defenses against false ARP and DHCP messages in L58.

<a id="q-l53-04"></a>
**Stop and try · Q-L53-04** · *single choice*

One Friday, the site `www.rossisgarage.example` becomes unreachable: the company that hosts it sees requests arriving from about 40,000 different addresses all over the world, almost all of them belonging to cameras and home routers. What kind of attack is it?

- **A.** Phishing.
- **B.** Reconnaissance.
- **C.** DDoS with a botnet.
- **D.** Man-in-the-middle.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Phishing deceives a person; here nobody was deceived.
- **B.** Reconnaissance observes; it does not make anything unreachable.
- **C.** Correct: thousands of infected devices (the botnet) flood the site, which is no longer **available**.
- **D.** A man-in-the-middle hides between two parties to read the traffic; here nobody is hiding in the middle.

</details>

> **Break.** If you need to, stop here. When you come back, try to list five attacks from memory and, for each one, the property (confidentiality, integrity, availability) it affects first.

---

<a id="l53_6"></a>
## 53.6 The basic defenses

No single defense is enough on its own. What works is putting several of them together.

**Defense in depth**. Think of a castle: moat, walls, gate, guards, and the safe in the tower. If one layer fails, the next one stops the attacker, or at least slows them down, and gives you time to notice. On a network, the layers are: **people** (training), **physical access** (locked doors, a locked network cabinet), the **perimeter** (a firewall facing the Internet), the **internal network** (VLANs, ACLs, security on the switch ports), **devices and computers** (updates, passwords, antivirus), and **data** (encryption and backups).

<a id="f-l53-02"></a>
**Figure 53.2**

![Concentric circles representing the layers of defense, from people on the outside to data in the center. An arrow representing an attack gets past one layer but is stopped by the next ones.](../figure/L53/F-L53-02.svg)

Defense in depth: an attack that gets past one layer runs into the next.

**Least privilege**. Everyone has **only** the access they need for their job, and only for as long as they need it. The storeroom tablet has to reach the shop software, not the PCs in the office. The external consultant has to log in to the devices during the contract, not forever, and with their own username, not the technician's.

**Multi-factor authentication** (**MFA**). To prove who you are, you can use three types of evidence, called **factors**:

- something you **know**: a password, a PIN;
- something you **have**: a phone with an app that generates codes, a physical security key, a badge;
- something you **are**: your fingerprint, your face.

MFA means asking for **at least two of different types**. Two passwords are not MFA: they are two things you know.

Here is the answer to **P-L53-02**: it is **C**. With a second factor, the stolen password is not enough: the attacker would also need Marta's phone. The antivirus (**A**) does not help, because Marta gave the password away herself, with no malicious program involved. A long, complex password (**B**) protects against brute-force attacks, not against someone who gets you to hand it over: once stolen, it is worth no more than a short one. The garage's firewall (**D**) has nothing to do with it: the attacker logs in to the mailbox from **their own** computer, directly on the provider's servers, without passing through the garage's network.

> **Under the hood · Even MFA can be bypassed.** There are phishing sites that act as go-betweens in real time: Marta types her password and code on the fake site, and the site uses them immediately on the real one. The six-digit code makes the attacker's job much harder, but it is not unbeatable. Physical security keys and *passkeys* (the FIDO2 standard) resist this trick too, because they check for themselves the name of the site they are being used on. For a small business, even the code on the phone is a huge step forward.

> **In the real world · Passwords: long, unique, in a manager.** Current guidance (for example, the NIST SP 800-63B-4 guidelines, from 2025) puts **length** ahead of strange symbols and asks you to change a password when there is a reason (a suspected theft), not on a fixed schedule. An equally important rule is **not to reuse** the same password in several places. A **password manager** lets you have long, different passwords without remembering them all. For network devices, never store the password in plaintext in the configuration: in L25 you used `secret`, which stores it as a hash. Against rapid repeated attempts you also need a **lockout**: many services block access after a few failed attempts, and on IOS this is done, for example, by `login block-for 120 attempts 3 within 60` (three failed logins within 60 seconds, logins blocked for 120 seconds).

**Updates** (*patching*). Every security update closes vulnerabilities that are **already known**, and so can already be exploited by anyone. This applies to PCs, phones, and tablets, but also to network devices: the software on switches and routers needs updating too (L48).

**Training and awareness** (*security awareness*). People are the first layer. A serious security program includes **awareness** (everyone knows that phishing exists and how to recognize it), **training** (those who manage the systems know how to configure them well), and clear rules (who to report to, what not to do). An employee who reports a suspicious email, as Marta did, is worth more than many devices.

**Physical access control.** Anyone who can touch a device can do almost anything: connect to the console, restart it, plug in a switch of their own. A locked network cabinet and unused network ports that are shut down are real defenses (L57).

**Segmentation.** Divide the network into zones (the VLANs you already have) and **control** what passes from one zone to another (with **ACLs**, from L55 on). If a tablet gets infected, the damage stays in the storeroom.

**Backups.** Against ransomware they are the last line of defense, and a decisive one: regular copies, **at least one of them not reachable from the network** (disconnected, or in a service that does not allow copies to be deleted), and **tested**, because a backup you cannot restore is not a backup.

**Logging and monitoring**. Know **who** did **what** and **when**: the syslog messages sent to `SRV-MGMT` (L46) and, from L54 on, a record of every login to the devices.

<a id="q-l53-05"></a>
**Stop and try · Q-L53-05** · *single choice*

Which of these combinations is really **multi-factor** authentication?

- **A.** A password and a code generated by an app on your phone.
- **B.** A password and a security question (“the name of your first dog”).
- **C.** Two different passwords, one for the PC and one for the shop software.
- **D.** A fingerprint on the laptop, repeated twice.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: something you know (the password) and something you have (the phone with the app).
- **B.** A password and a security question are **two things you know**: only one type of factor.
- **C.** These are two different logins, each with a single factor.
- **D.** Repeating the same factor does not add a new type.

</details>

---

<a id="l53_7"></a>
## 53.7 The garage's map of attacks and defenses

Now put it all together. A **map of attacks and defenses** is a table that says, for each likely attack, which property it affects, which defense stops it, and who takes care of it. It is the tool for deciding **where to start**: high risks with inexpensive defenses come first.

<a id="t-l53-03"></a>
**Table 53.3 · T-L53-03** · basic map of attacks and defenses

| Attack | Mainly affects | Main defenses | Where in the book |
| --- | --- | --- | --- |
| Phishing, social engineering | confidentiality | training, MFA, verification through another channel | this lesson |
| Ransomware and other malware | availability (and confidentiality) | updates, backups isolated from the network, segmentation, least privilege | this lesson, L55, L56 |
| Password attacks | confidentiality | long, unique passwords, MFA, lockout after too many attempts, no factory passwords | L25, this lesson |
| Unauthorized access to the devices | integrity | personal user accounts, AAA, SSH, access to the VTY lines only from the management network | L25, L54, L55 |
| Internal reconnaissance | confidentiality | segmentation, ACLs, unnecessary services turned off | L55, L56 |
| DoS and DDoS | availability | the provider and protection services; limits on switch ports | L57 |
| ARP and DHCP spoofing, man-in-the-middle | confidentiality and integrity | DHCP snooping, DAI, encryption (HTTPS, SSH, VPN) | L58, L59 |
| Unauthorized physical access | all three | locked cabinet, unused ports shut down, port security | L57 |

<a id="f-l53-03"></a>
**Figure 53.3**

![Two-column diagram: on the left the attacks (phishing, malware and ransomware, password attacks, unauthorized access to the devices, reconnaissance, DoS, spoofing and man-in-the-middle, physical access), on the right the matching defenses, connected by arrows and labeled with the lesson in which they are configured.](../figure/L53/F-L53-03.svg)

The garage's map of attacks and defenses: the attacks on the left, the defenses on the right, and the arrows that connect them in the middle.

<a id="cg-l53-01"></a>
**Guided case · CG-L53-01** · Marta's decisions

You and the technician present the four highest risks to Marta. Complete the missing columns, then put the risks in order of priority.

| Risk | Property affected | Proposed defense |
| --- | --- | --- |
| 1. The external consultant logs in to the devices with the technician's password, and nobody knows what the consultant did | **____** | **____** |
| 2. An infected storeroom tablet reaches the PCs in the office | **____** | **____** |
| 3. Ransomware encrypts the shop server | **____** | **____** |
| 4. Marta (or someone else) gives the email password away to a phishing message | **____** | **____** |

<details>
<summary>Feedback</summary>

1. **Integrity** of the devices (and confidentiality of the configurations). Defense: a **personal user account for the consultant**, managed in one place, with a record of every login and every command: this is **AAA**, which you will configure in L54.
2. **Confidentiality** of the office data. Defense: **segmentation** with an **ACL** that keeps the storeroom from reaching the office while letting the shop software through: L55 and L56.
3. **Availability** (and confidentiality, if the data is stolen too). Defenses: a **backup that is not reachable** from the network and has been tested, updates, segmentation.
4. **Confidentiality** of the email. Defenses: **MFA** on the email (the provider offers it) and **training** for everyone.

A sensible order: first **4** and **3**, because they cost little (turning on MFA, checking the backups) and cover the most likely risks; then **1**, because the consultant arrives next month; then **2**. A different order is fine if you justify it with likelihood, impact, and cost: that is exactly the decision that belongs to Marta.

</details>

Marta listens, takes notes, and decides: MFA on the email starting today, a backup restore test on Saturday, then a three-step plan for the network. **First**, personal, logged access for the consultant (L54). **Second**, the storeroom separated from the office (L55 and L56). **Third**, the switch ports and the defenses against rogue servers (L57 and L58). The VPN with the body shop and for working from home will close this part (L59).

---

<a id="l53_8"></a>
## 53.8 Lab: what the storeroom can see

The activities in this lesson only **observe**. Do not scan networks that are not yours.

> **Common mistake · “I'll just try and see if it's secure.”** Scanning ports or trying to log in to other people's networks or devices, without written authorization, is forbidden, and in many countries it is a crime, even if “nothing gets broken”. The lab, Packet Tracer, and your home network are the right places to try things out.

<a id="a-l53-01"></a>
**Activity · A-L53-01** · the email headers

The technician opens Marta's email and displays the **full header** (in the mail program: “show original” or “view source”). Here are a few of its lines, simplified:

```text
Return-Path: <bounce@provider-support.example>
From: "Provider Support" <support@provider-support.example>
Reply-To: <account.recovery@fast-mail.example>
Received: from mail.provider-support.example (192.0.2.77)
        by mail.provider.example; Mon, 4 Oct 2027 03:12:44 +0200
Authentication-Results: mail.provider.example;
        spf=pass smtp.mailfrom=provider-support.example;
        dkim=none; dmarc=none header.from=provider-support.example
```

1. Which **domain** does the message really come from? Is it the domain of Marta's provider?
2. If Marta replied, who would receive the reply?
3. The **SPF** check says `pass`. Does that mean the message can be trusted?

<details>
<summary>What to expect</summary>

1. From `provider-support.example` (`From`, `Return-Path`, and `Received` all say so). A sender can forge `From` and `Return-Path`, but here the SPF check, made by the provider's server, confirms that the sending server is authorized for that domain. It is **not** `provider.example`: it is a domain registered on purpose to look similar.
2. Someone at `fast-mail.example`, a third domain: the `Reply-To` sends the replies elsewhere. Another warning sign.
3. **No.** SPF (*Sender Policy Framework*) checks only that the server that sent the message was authorized to send **for that domain**. The domain belongs to the attacker, and the attacker authorized their own server: the check passes. SPF, DKIM, and DMARC are there to expose people who **forge** someone else's domain, not people who register a similar one. The decisive sign is still the **domain name**, which you need to read carefully.

</details>

<a id="a-l53-02"></a>
**Activity · A-L53-02** · reconnaissance from the storeroom in Packet Tracer

Build this network and save it as `L53_ricognizione.pkt`. It is a reduced version of the garage's network: `R1-GARAGE` (ISR4331) with the subinterfaces for VLANs 10, 20, and 99 on the link to `SW1-OFFICE` (2960); in VLAN 10, the shop server `192.168.10.170`, the printer `.171`, and Marta's PC `.175`; in VLAN 20, the storeroom tablet `TABLET-STO` (`192.168.10.195`) and the label printer `.201`; in VLAN 99, `SRV-MGMT` (`192.168.10.234`). To keep things simple, there is only one switch and only one router, without HSRP: the gateway of each VLAN is the first host (`.161`, `.193`, `.225`), configured on the router. For the tablet and the label printer, use two **PC-PT** devices connected with a cable: Packet Tracer's “Tablet” has only Wi-Fi, and there is no access point here.

1. Click `TABLET-STO`, *Desktop → Command Prompt*. Do a small “ping sweep” by hand: `ping 192.168.10.170`, `ping 192.168.10.171`, `ping 192.168.10.175`. Who replies?
2. Still on the tablet, *Desktop → Web Browser*: open `http://192.168.10.170`. What do you see?
3. Now `ping 192.168.10.234`. Can the storeroom reach the management server too?
4. On the router, in privileged EXEC mode, type `show ip interface brief`, then `show running-config`, and scroll to the interfaces. Is there any filter on the subinterfaces?

<details>
<summary>What to expect</summary>

1. **All three** reply (the first ping may be lost because of ARP, as in L20). From the storeroom you can “see” the whole office.
2. The sample web page of the Packet Tracer server (if it does not appear, check on the server that the service is set to *On* in *Services → HTTP*): the tablet can also reach the server's **services**, not just get a ping reply.
3. **Yes**: even the management network, home to the network devices and the server that keeps their backups, is reachable from the storeroom.
4. There is no `ip access-group` line: the router routes everything it receives from one VLAN to another. VLANs **separate** the broadcast domains, but the router **reconnects** them with no conditions. This is the weak point behind risk 2 in CG-L53-01, and you will close it in L55.

</details>

<a id="a-l53-03"></a>
**Activity · A-L53-03** · variation without instructions

In the same file, starting from `SRV-MGMT`, find out which devices in VLANs 10 and 20 reply to ping and which ones also offer a web page. Write the result in a table with the columns “address · replies to ping · offers a web page”. Then answer: which of these replies does the garage really need for its work, and which are just “attack surface”?

<details>
<summary>What to expect</summary>

All the devices that are turned on reply to ping (server, printer, PC, tablet, label printer). At least the shop server offers a web page (and, in Packet Tracer files, so does every Server-PT with the HTTP service turned on). A good answer makes these distinctions: the shop software **must** be reachable from the tablets; the office PCs must **not** be reachable from the storeroom; the management network must be reachable only by those who manage it. Everything that replies for no good reason is **attack surface**: the smaller it is, the fewer weak points there are to exploit.

</details>

<a id="ct-l53-01"></a>
**Your turn · CT-L53-01** · the dental office

*(Invented case.)* The Marchetti Dental Office has five PCs, a server with the patients' medical records, and a single Wi-Fi network for employees and for patients in the waiting room. The Wi-Fi password is on the front desk. The server does not get updated “because the records program is old and might stop working”. The backup runs every evening to a USB disk that is **always connected** to the server.

1. List at least three vulnerabilities.
2. For each one, give a realistic threat and the property (CIA) it affects.
3. Propose three defenses in order of priority, and justify the order.

<details>
<summary>Solution</summary>

1. Vulnerabilities: a **single** Wi-Fi network for patients and employees (no segmentation), with its password on display; a server that is **not updated**; a backup on a disk that is **always connected** (ransomware encrypts it along with the server).
2. Threats: a patient (or their infected phone) in the waiting room who reaches the server from the same network → **confidentiality** of the medical records; a worm or ransomware that exploits the server's vulnerabilities → **availability** (and confidentiality, if the data is stolen); the same ransomware encrypting the backup too → **availability**, with no way to restore.
3. A reasonable order: **(1) backup** with a copy that is disconnected or cannot be deleted, tested with a restore: it is inexpensive and saves the office in the worst case; **(2) separate** the patients' Wi-Fi into a guest network that reaches only the Internet; **(3) update** or isolate the server, asking the program's supplier for a compatible version and, in the meantime, allowing only the office PCs to reach it. A good answer justifies the order with likelihood, impact, and cost.

</details>

---

<a id="l53_9"></a>
## 53.9 Explain it in your own words

<a id="e-l53-01"></a>
**Explain it in your own words · E-L53-01** · *open answer*

Marta's cousin, as usual, has the solution: “Buy a good firewall and you're all set.” Explain to Marta, in 5–7 lines, why a firewall alone is not enough. Use the terms defense in depth, phishing, and segmentation.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- recognizes that the firewall is **useful**, but protects only one layer (the boundary with the Internet);
- gives at least one example of an attack the firewall does not see: **phishing**, which goes through people, or the infected tablet that attacks from inside;
- explains **defense in depth**: several layers, each one stopping what got past the others;
- mentions **segmentation** as an internal layer.

**Example:** “The firewall is like the garage's front gate: you need it, but it's not enough. Phishing doesn't force the gate, it convinces someone to open it: for that you need training and a second factor on the email. And if a storeroom tablet gets infected, the attack starts from inside and the gate doesn't even see it: that's why we divide the network into zones and control what passes from one to another, which is called segmentation. This is defense in depth: many layers, each one stopping what got past the others.”

</details>

---

<a id="l53_r2"></a>
## Summary

- **Asset** = what you protect; **vulnerability** = a weak point (a flaw on your side, which you can correct); **threat** = who or what can exploit it (external or internal); **exploit** = the concrete tool that takes advantage of the vulnerability; **risk** = likelihood × impact; **countermeasure** = what reduces the risk. You can reduce, transfer, avoid, or accept a risk.
- The three properties to protect: **confidentiality**, **integrity**, **availability** (CIA).
- Attacks on people: **phishing** (and *spear phishing*, *smishing*, *vishing*), pretexting, *tailgating*, baiting. Signs of phishing: a similar but different domain, a link that leads somewhere else, urgency, a request for credentials. The rule: verify through another channel.
- **Malware:** virus, worm (spreads by itself), trojan, spyware, **ransomware** (encrypts and demands a ransom). Password attacks: brute force, dictionary, credential stuffing, *spraying*.
- Attacks on the network: **reconnaissance** (ping sweep, port scan), **DoS/DDoS** (botnet), **spoofing** (IP, MAC, ARP, DHCP), **man-in-the-middle**.
- Defenses: **defense in depth**, **least privilege**, **MFA** (two factors of different types: know, have, are), updates, training and awareness, physical access, **segmentation** with VLANs and ACLs, backups that are isolated from the network and tested, logging of every access.
- The **map of attacks and defenses** links each likely attack to the defense that stops it and helps you decide the priorities.

---

<a id="l53_v"></a>
## 53.10 Lesson quiz

Eleven questions; the last four review L22, L20, L14, and L21. Note how sure you are of each answer, then check in section 53.11.

<a id="v-l53-01"></a>
### V-L53-01 · single choice

What is an **exploit**?

- **A.** A weak point in a system.
- **B.** A person or group that wants to attack.
- **C.** The tool or technique that takes advantage of a specific weak point.
- **D.** The estimate of how likely and how damaging an attack is.

<a id="v-l53-02"></a>
### V-L53-02 · multiple choice (more than one correct answer)

Which of these are examples of **social engineering**? Select all the correct answers.

- **A.** A phone call from a fake shop software technician who asks for the password.
- **B.** A person who enters the storeroom right behind Giorgio, carrying a big box.
- **C.** A program that tries every eight-character password.
- **D.** A USB stick labeled “Salaries” left in the parking lot.
- **E.** Thousands of requests to the website from a botnet.

<a id="v-l53-03"></a>
### V-L53-03 · matching

Match each attack to the most effective defense.

| Attack | Defense |
| --- | --- |
| 1. Email password given away to a phishing message | a. disconnected, tested backup |
| 2. Ransomware on the server | b. MFA |
| 3. Infected tablet attacking the office PCs | c. DHCP snooping and DAI on the switches |
| 4. Fake gateway using ARP spoofing | d. segmentation with ACLs between the VLANs |

<a id="v-l53-04"></a>
### V-L53-04 · true or false, with reasons

“If the firewall facing the Internet blocks all incoming connections, the garage's internal network is safe.”

<a id="v-l53-05"></a>
### V-L53-05 · scenario

Giorgio gets a phone call: “This is Andrea from shop software support. We're updating the server: just read me the storeroom password and I'll take care of it, it'll only take two minutes.” What type of attack is it? What should Giorgio do?

<a id="v-l53-06"></a>
### V-L53-06 · single choice

A DDoS attack mainly affects…

- **A.** confidentiality.
- **B.** integrity.
- **C.** availability.
- **D.** authentication.

<a id="v-l53-07"></a>
### V-L53-07 · open answer

The external consultant who will arrive in L54 needs to be able to do maintenance on the devices. Apply **least privilege**: write at least three rules for the consultant's access.

<a id="v-l53-08"></a>
### V-L53-08 · review L22 · single choice

During reconnaissance, someone finds a device with TCP port **23** open. Why is this bad news?

- **A.** It is the SSH port, and SSH is slow.
- **B.** It is the HTTPS port, and HTTPS is encrypted, so it cannot be inspected.
- **C.** It is the DNS port, and DNS reveals names.
- **D.** It is the Telnet port, and Telnet sends passwords in plaintext.

<a id="v-l53-09"></a>
### V-L53-09 · review L20 · single choice

An attacker in the storeroom sends unsolicited ARP replies that map the gateway's IP `192.168.10.193` to the MAC of the attacker's laptop. What type of attack is being prepared?

- **A.** A man-in-the-middle, using ARP spoofing.
- **B.** A DDoS.
- **C.** A brute-force attack.
- **D.** None: unsolicited ARP replies are always ignored.

<a id="v-l53-10"></a>
### V-L53-10 · review L14 · true or false, with reasons

“The shop server has a private address, `192.168.10.170`, so no attack can reach it.”

<a id="v-l53-11"></a>
### V-L53-11 · review L21 · scenario

During reconnaissance, a host does not reply to ping. The technician says: “That doesn't mean it's turned off, or that it's protected.” Why is the technician right?

---

<a id="l53_s"></a>
## 53.11 Explained solutions

<a id="s-v-l53-01"></a>
### Solution V-L53-01

**Correct answer: C.**

- **A.** The weak point is the **vulnerability**.
- **B.** Whoever wants to attack is the **threat** (or, more precisely, the threat actor).
- **C.** Correct: the exploit is the lock pick made for that lock.
- **D.** Likelihood and damage together are the **risk**.

Reread [53.2](#l53_2).

<a id="s-v-l53-02"></a>
### Solution V-L53-02

**Correct answers: A, B, D.**

- **A.** Correct: this is **pretexting** (and, by phone, *vishing*).
- **B.** Correct: this is *tailgating*, following someone who is allowed to enter.
- **C.** This is a **brute-force** attack: it targets the password, not a person.
- **D.** Correct: this is **baiting**, which relies on curiosity.
- **E.** This is a **DDoS**: no person is being deceived.

Reread [53.4](#l53_4).

<a id="s-v-l53-03"></a>
### Solution V-L53-03

**1–b, 2–a, 3–d, 4–c.** With MFA, the stolen password is not enough. The disconnected backup lets you restore without paying. Segmentation keeps the tablet in its own zone. DHCP snooping and DAI (L58) drop the false ARP replies. Reread [53.7](#l53_7).

<a id="s-v-l53-04"></a>
### Solution V-L53-04

**False.** The firewall protects only one layer, the boundary. Phishing still arrives, inside the email that the PC itself downloads from the provider; an infected tablet attacks from inside; anyone who has stolen or guessed a password walks in through the front door. You need **defense in depth**. Reread [53.6](#l53_6).

<a id="s-v-l53-05"></a>
### Solution V-L53-05

It is **social engineering** by phone: **pretexting** (*vishing*). Giorgio must **not** give the password: no serious support team asks for it. He should politely end the call, tell you or the technician and, if he wants, call the shop software supplier back at the number **on the contract**, not the one given to him over the phone. Reread [53.4](#l53_4).

<a id="s-v-l53-06"></a>
### Solution V-L53-06

**Correct answer: C.**

- **A.** A DDoS does not read the data: it makes the data unreachable.
- **B.** It does not modify the data.
- **C.** Correct: the service is no longer available to those who have the right to use it.
- **D.** Authentication is not one of the three CIA properties: it is a tool for protecting them.

Reread [53.3](#l53_3) and [53.5](#l53_5).

<a id="s-v-l53-07"></a>
### Solution V-L53-07

Possible rules (three, with good reasons, are enough):

- a **personal username** for the consultant, never the technician's password or a shared user account;
- access **only for the duration of the contract**, which can be turned off in one place;
- only the devices and commands needed for the agreed maintenance;
- access only **from the management network** (VLAN 99), using **SSH**;
- **logging** of every login and every command.

These are exactly the requirements you will meet with AAA in L54. Reread [53.6](#l53_6).

<a id="s-v-l53-08"></a>
### Solution V-L53-08

**Correct answer: D.**

- **A.** SSH uses port 22, and it is the right choice for remote access.
- **B.** HTTPS uses port 443.
- **C.** DNS uses port 53.
- **D.** Correct: anyone who can observe the traffic can read the username and password.

Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l53-09"></a>
### Solution V-L53-09

**Correct answer: A.**

- **A.** Correct: the storeroom PCs update their ARP tables and send the frames meant for the gateway to the laptop. The attacker reads them and forwards them: the attacker is in the middle.
- **B.** A DDoS floods its target with traffic from many sources; here there is a single attacker who wants to **receive** other people's traffic.
- **C.** Brute force tries passwords, not addresses.
- **D.** Many systems accept unsolicited ARP replies (it is the same mechanism as gratuitous ARP): that is why you need defenses such as DAI (L58).

Reread [20.6 in L20](L20_arp.md#l20_6).

<a id="s-v-l53-10"></a>
### Solution V-L53-10

**False.** It is true that a private address (RFC 1918) is not reachable **directly** from the Internet, because Internet routers do not route those addresses. But an attack can start **from inside** (an infected tablet, a PC where someone opened an attachment), or use a connection that the server itself opened to the outside. A private address reduces exposure, but it is not a complete defense. Reread [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

<a id="s-v-l53-11"></a>
### Solution V-L53-11

A host can **filter** ICMP (many PC firewalls do) and still offer services on TCP or UDP ports. A missing ping reply tells you only that the host did not answer ICMP, not that it is turned off or protected: that is why serious reconnaissance continues with a **port scan**. It is the same reasoning as in the case of the cooperative in L21. Reread [21.5 in L21](L21_icmp_ping_traceroute.md#l21_5).

---

<a id="l53_k"></a>
## 53.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L53-01 | Vulnerability and threat: what is the difference? | The vulnerability is the weak point in what you protect; the threat is who or what can exploit it (external or internal) |
| K-L53-02 | What is an exploit? | The concrete tool or technique that takes advantage of a specific vulnerability |
| K-L53-03 | How do you estimate a risk? | Likelihood × impact |
| K-L53-04 | What does CIA stand for? | Confidentiality, integrity, availability |
| K-L53-05 | Three signs of phishing? | A similar but different domain, urgency, a request for credentials (also: a link that leads somewhere else, a generic greeting) |
| K-L53-06 | Worm and virus: what is the difference? | A worm spreads by itself on the network; a virus needs someone to open the infected file |
| K-L53-07 | DoS and DDoS: what is the difference? | A DDoS comes from many coordinated sources (a botnet) |
| K-L53-08 | The three types of factor in MFA? | Something you know, have, are (at least two of different types) |
| K-L53-09 | What is least privilege? | Everyone has only the access they need, only for as long as they need it |
| K-L53-10 | What is defense in depth? | Several layers of defense: if one fails, the next one stops or slows the attack |

---

<a id="l53_f"></a>
## Lesson sources

- NIST, *Guide for Conducting Risk Assessments*, SP 800-30 Rev. 1, 2012 (threat, vulnerability, likelihood, and impact).
- NIST, *Digital Identity Guidelines: Authentication*, SP 800-63B-4, July 2025 (authentication factors, guidance on passwords).
- ISO/IEC 27000:2018, *Information security management systems — Overview and vocabulary* (confidentiality, integrity, availability), replaced in July 2026 by ISO/IEC 27000:2026, *Overview*.
- S. Kitterman, *Sender Policy Framework (SPF)*, RFC 7208, 2014; D. Crocker et al., *DKIM Signatures*, RFC 6376, 2011; M. Kucherawy, E. Zwicky, *DMARC*, RFC 7489, 2015, replaced in May 2026 by RFC 9989 (with the parts on reporting in RFC 9990 and RFC 9991).
- W. Eddy, *TCP SYN Flooding Attacks and Common Mitigations*, RFC 4987, 2007.
- ENISA, *Threat Landscape* (annual report; the 2025 edition names ransomware as the threat with the greatest impact) (2025 edition, version 1.3 of September 22, 2026; the 2026 edition has also been available since September 22, 2026).
- Cisco, *Security and VPN Configuration Guide, Cisco IOS XE 17.x*, chapter *Cisco IOS Login Enhancements-Login Block* (syntax of `login block-for`).
- Cisco Networking Academy, Packet Tracer online help, *Configuring Servers* (the server's HTTP service and included pages), https://tutorials.ptnetacad.net/help/default/config_servers.htm.
- Cisco, official exam topics for 200-301 v2.0: concepts assumed by objectives 4.1–4.7.

Marta's email, the domains `provider-support.example`, `provider-verify.example`, `fast-mail.example`, and `fast-delivery.example`, the address `192.0.2.77`, and the Marchetti Dental Office are invented. The email headers are simplified: a real message has many more.

---

[← Lesson 52 · Clients that won't connect](L52_client_non_connessi.md) · [Contents](../README.md#contents) · [Lesson 54 · AAA with TACACS+ and RADIUS →](L54_aaa.md)
