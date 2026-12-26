<a id="l51"></a>
# Lesson 51 · Wi-Fi security

*Part VII · Without wires*

| | |
| --- | --- |
| **Time** | About two hours, including the lab. The natural break is after section 51.4. |
| **You need** | A notebook and Packet Tracer, with the final file from the L50 lab. |
| **Before this lesson** | [L49 Radio waves and Wi-Fi](L49_wifi_radio.md) (SSID, association) and [L50 Wireless architectures](L50_architetture_wireless.md) (controllers, WLANs, and VLANs). |
| **CCNA v2.0 exam** | 1.5.c: describe Wi-Fi security protocols. Also useful for 1.6 (security settings on clients, L52). |

**By the end of this lesson, you will be able to:**

1. explain why Wi-Fi needs **authentication**, **encryption**, and **integrity**;
2. recognize **WEP**, **WPA**, **WPA2**, and **WPA3**, with their algorithms (**RC4**, **TKIP**, **AES-CCMP**, **SAE**), and say which ones are no longer used;
3. choose between **Personal** (one password for everyone) and **Enterprise** (one identity per person);
4. describe the three roles in **802.1X**, what **EAP** does, and what the **RADIUS** server does;
5. explain what **WPA3** adds: SAE, mandatory **PMF**, and **Enhanced Open** for networks without a password;
6. configure a **WPA2-Enterprise** WLAN with a RADIUS server in Packet Tracer.

---

<a id="l51_1"></a>
## 51.1 Today's problem: the Wi-Fi password on the sign

The access points are in place, and both networks work. Marta arrives with a sign, already printed, to hang in the waiting room.

> **Wi-Fi for our customers**
> Network: `Rossi-Customers` · Password: …

“This way I don't have to spell it out to everyone. That's fine, isn't it?” Then she adds: “And the same for us: one password for all the employees. I'll write it on the notice board in the changing room.”

These are **two different questions**. In the first case, the password is public on purpose: what matters is what someone who knows it can do. In the second, the shop software is behind the password. And there is a detail Marta has not thought of: a young seasonal worker has just finished their contract, and their phone still has the password for the tablets' temporary Wi-Fi, the one from the access point in the office.

<a id="l51_p"></a>
### Take a guess

<a id="p-l51-01"></a>
**Take a guess · P-L51-01** · *prediction*

The customer network uses **WPA2-Personal**, with the password on the sign. A curious customer, sitting in the waiting room, uses a laptop to record everything that travels through the air. What is the most they can do with the other customers' traffic?

- **A.** Nothing: the network has a password, so it is encrypted.
- **B.** They can decrypt another customer's frames, if they also recorded the moment that customer connected.
- **C.** They can get into the employee network.
- **D.** They can change the network's password.

<a id="p-l51-02"></a>
**Take a guess · P-L51-02** · *prediction*

All the employees use the same Wi-Fi password. The seasonal worker's contract has ended. What do you have to do so that they can no longer connect?

- **A.** Delete their account.
- **B.** Hide the name of the network.
- **C.** Nothing: the password only works on the phone where it was typed.
- **D.** Change the password and enter the new one on everyone's devices.

Both answers are in section 51.4.

<a id="l51_r"></a>
### What you need to know already

<a id="r-l51-01"></a>
**Quick check · R-L51-01**

When a customer's phone transmits, who can receive those radio waves?

<details>
<summary>Feedback</summary>

**Anyone who is close enough** and listening on the same channel: the air is a shared medium, like a hub. Reread [49.7 in L49](L49_wifi_radio.md#l49_7).

</details>

<a id="r-l51-02"></a>
**Quick check · R-L51-02**

In an architecture with a controller, which device handles client authentication: the lightweight AP or the controller?

<details>
<summary>Feedback</summary>

The **controller**. The AP takes care of the radio side, including encrypting the frames. Reread [50.3 in L50](L50_architetture_wireless.md#l50_3).

</details>

<a id="r-l51-03"></a>
**Quick check · R-L51-03**

What does a UDP destination port identify?

<details>
<summary>Feedback</summary>

The **service** (the program) that should receive the message on the destination computer. Reread [22.2 in L22](L22_tcp_udp.md#l22_2). Today you will see ports 1812 and 1813.

</details>

---

<a id="l51_2"></a>
## 51.2 What a secure wireless network must do

On a wired network, anyone who wants to listen to the traffic must at least get into the building. Radio waves, on the other hand, go through walls: in the garage's parking lot, you can pick up AP3's signal very well. A wireless network therefore has to solve three problems.

- **Authentication**: **who are you?** Let in only those who have the right to enter. It also works in the other direction: the client must be able to tell whether the access point is the real one, because anyone can turn on an AP called `Rossi-Staff`. A fake AP that imitates a real network is called an **evil twin**.
- **Encryption**: anyone who listens without permission must hear only meaningless noise. This gives you **confidentiality**.
- **Integrity**: nobody must be able to **modify** a frame along the way without the receiver noticing. Every frame carries a check code calculated with a secret key, the **MIC** (*Message Integrity Check*). Do not confuse it with the FCS from L11: the FCS finds accidental errors, not deliberate changes.

Keep an important limit in mind: Wi-Fi security protects the stretch **between the client and the access point**. From there on, the frame travels over the cable like any other. To protect the data all the way to the destination website, you need another kind of protection, such as **HTTPS**.

<a id="q-l51-01"></a>
**Stop and try · Q-L51-01** · *matching*

Match each fact with the need it meets.

| Fact | Need |
| --- | --- |
| 1. Someone listening from the parking lot understands nothing | a. Integrity |
| 2. Only people with valid credentials get in | b. Encryption |
| 3. A frame altered along the way is discarded | c. Authentication |

<details>
<summary>Feedback</summary>

**1–b, 2–c, 3–a.**

</details>

---

<a id="l51_3"></a>
## 51.3 From WEP to WPA2: a story of fixes

The first Wi-Fi came with a protection called **WEP** (*Wired Equivalent Privacy*). The name promised too much. It used the **RC4** algorithm with a fixed key, the same for everyone, and added to it a small number that was different for each frame: the **initialization vector** (IV), only **24 bits** long. Do the math: 2²⁴ is about 16.8 million values. At 1,000 frames per second, they run out in less than **5 hours**, and then they repeat. The repetitions, together with a flaw in the way RC4 was used, reveal the key: since 2001, free programs have been able to break WEP, and today it takes just a few minutes.

What was needed was a fix that worked on devices already sold. In 2003 came **WPA** (*Wi-Fi Protected Access*) with **TKIP**: still RC4, but with a different key for each frame and a real integrity check. It was a patch, and openly a temporary one.

The solid solution arrived in 2004 with the IEEE **802.11i** standard, certified as **WPA2**: the **AES** algorithm, used with a method called **CCMP**, which provides both encryption and integrity. AES is still strong today. In 2018 came **WPA3**, which we will look at in 51.6.

<a id="t-l51-01"></a>
**Table 51.1 · T-L51-01** · Wi-Fi security protocols

| Protocol | Year | Encryption | Personal authentication | Used today? |
| --- | --- | --- | --- | --- |
| **WEP** | 1997 | RC4, 24-bit IV | fixed shared key | **No, never**: it can be broken in minutes |
| **WPA** | 2003 | **TKIP** (based on RC4) | PSK | **No**: outdated |
| **WPA2** | 2004 | **AES-CCMP** | PSK | Yes, with a strong password |
| **WPA3** | 2018 | AES-CCMP or AES-**GCMP** | **SAE** | Yes, it is the preferred choice |

> **On the exam.** The pairs you must not get wrong: WEP → RC4; WPA → **TKIP**; WPA2 → **AES-CCMP**; WPA3 → **SAE**. If a configuration offers “WPA2 with TKIP” and “WPA2 with AES”, the right choice is **AES**.

> **Common mistake · “I hide the network name and filter MAC addresses, so I'm safe.”** A hidden SSID still appears in the frames of the clients that connect. And anyone can get around a list of allowed MAC addresses by copying the MAC address of an authorized device, which travels in clear text in every frame. On top of that, randomized MAC addresses (L11) are a nightmare for whoever maintains the list. These are not protections: they are complications.

<a id="q-l51-02"></a>
**Stop and try · Q-L51-02** · *single choice*

An old access point offers these options. Which one do you choose?

- **A.** 128-bit WEP.
- **B.** WPA with TKIP.
- **C.** WPA2 with TKIP.
- **D.** WPA2 with AES.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The extra key bits do not save WEP: the flaw is in the method, not in the length.
- **B.** WPA with TKIP was a temporary fix.
- **C.** The name is the right one, but the encryption is still the old one. Also, with TKIP you cannot use the speeds of Wi-Fi 4 and later.
- **D.** Correct: AES (CCMP) is the encryption that belongs to WPA2.

</details>

---

<a id="l51_4"></a>
## 51.4 Personal: one password for everyone

Every version of WPA comes in two forms. The first is **Personal**, the one you use at home: a single password, the same for everyone. It is also called **PSK** (*Pre-Shared Key*), because everyone receives the key in advance.

The WPA2-Personal password is **8 to 63 characters** long. It never travels through the air. This is how it works:

1. from the password and the SSID, the client and the access point each derive the same **master key** (**PMK**);
2. when the client connects, they exchange four messages, the **4-way handshake**. Each one sends the other a random number, and each one proves that it knows the master key **without revealing it**;
3. the master key, the two random numbers, and the two MAC addresses produce the **session keys**, different for each client and for each connection. These are the keys that encrypt the frames.

So two customers use the same password but different session keys. It sounds perfect. The problem is that the two random numbers travel **in clear text**. This leads to the two weak points of WPA2-Personal.

**First: anyone who knows the password can rebuild other people's keys.** If they have recorded another client's four messages, they have all the ingredients.

Here is the answer to **P-L51-01**: it is **B**. The curious customer knows the password from the sign; if they recorded another customer's connection, they can calculate that customer's keys and decrypt their frames. The encryption is there (**A**), but the key it starts from is public. They do not get into the employee network (**C**): it is another SSID, with other credentials and another VLAN. And the password can be changed (**D**) only from the controller. One consolation: today almost all websites use HTTPS, so the curious customer would mostly see **where** the others go, not what they write.

**Second: someone who does not know the password can take their time guessing it at home.** They record a 4-way handshake from the parking lot and then have a computer try millions of passwords, without ever touching the network again: this is an **offline dictionary attack**.

<a id="es-l51-01"></a>
**Worked example · ES-L51-01** · how long does a password hold out?

A computer tries one million passwords per second (a modest figure: with powerful graphics cards it can try many more).

1. **8 random lowercase letters.** Each position has 26 possibilities: 26⁸ = 208,827,064,576 combinations. Divided by 1,000,000 per second, that is 208,827 seconds: trying them all takes about **58 hours**.
2. **12 random lowercase letters.** 26¹² is about 95 million billion. At the same speed, trying them all takes about **3,000 years**. (These are the maximum times: on average, the password is found halfway through.)
3. **`workshop2026`**: this one also has 12 characters, but it is not random. It is a word followed by a year, one of the first things a dictionary attack tries: **a few seconds**.

**The reasoning in brief:** length matters, but only if the characters are unpredictable. Four or five words chosen at random work well and are easy to remember.

And here is the answer to **P-L51-02**: it is **D**. With a single password there is no “account” to delete (**A**): the network cannot tell the seasonal worker from Giorgio. To shut one person out, you have to change the password for **everyone**. The password works on any device (**C**), and hiding the SSID (**B**) does not stop someone who already knows the network. This is the real limit of Personal in a company: even before being a cryptography problem, it is a **people management** problem.

<a id="q-l51-03"></a>
**Stop and try · Q-L51-03** · *single choice*

With WPA2-Personal, why do two customers with the same password have different session keys?

- **A.** Because random numbers and MAC addresses also go into the keys.
- **B.** Because the access point changes the password at every connection.
- **C.** Because the RADIUS server assigns a key to each one.
- **D.** Because they use different channels.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the 4-way handshake adds two random numbers and the two MAC addresses to the shared master key.
- **B.** The password stays the same until someone changes it.
- **C.** RADIUS belongs to Enterprise (51.5): Personal does not use it.
- **D.** The channel is not part of the calculation: two customers on the same channel still have different keys.

</details>

> **Break.** If you need one, stop here. When you come back, answer out loud: what are the two weak points of WPA2-Personal? What happens when an employee leaves?

---

<a id="l51_5"></a>
## 51.5 Enterprise: one identity per person

The second form is **Enterprise**. Each person gets in with their **own** credentials: a username and password, or a digital certificate. There is nothing to write on the notice board. When someone leaves, you disable **that person's** account, and the others do not notice a thing.

The mechanism is the IEEE **802.1X** standard, which checks you “at the door”. It has three roles.

<a id="t-l51-02"></a>
**Table 51.2 · T-L51-02** · the three roles in 802.1X

| Role | Who it is at the garage | What it does | Like a club with a bouncer |
| --- | --- | --- | --- |
| **Supplicant** | the Wi-Fi software on Giorgio's tablet | presents the credentials | the guest at the door |
| **Authenticator** | `WLC-GARAGE`, through the AP | keeps the door closed and passes messages along; **does not decide** | the bouncer with the radio |
| **Authentication server** | `SRV-MGMT`, with the RADIUS service | knows the users and **decides** | the office with the guest list |

Until the answer arrives, the authenticator lets **only** authentication messages through: no DHCP, no gateway, no Internet.

The credentials travel with **EAP** (*Extensible Authentication Protocol*), a container that can carry different methods. Between the client and the access point, EAP travels directly inside the frames (this is called **EAPOL**, *EAP over LAN*). Between the controller and the server, it travels inside **RADIUS** (*Remote Authentication Dial-In User Service*), on **UDP 1812** for authentication and **UDP 1813** for accounting, the record of who connected and when. The controller and the server recognize each other thanks to a secret they both know, the **shared secret**, which has nothing to do with the users' passwords.

The most common EAP methods:

- **PEAP**: the server shows its **certificate**, an encrypted channel opens (as in HTTPS), and inside it the user sends a username and password. You need a certificate **only on the server**;
- **EAP-TLS**: certificates **on both** sides, no password. It is the strongest, but you have to distribute a certificate to every device;
- **EAP-TTLS**, similar to PEAP, and **EAP-FAST**, created by Cisco: you may come across them.

<a id="f-l51-01"></a>
**Figure 51.1**

![The tablet associates with the access point and sends its credentials with EAP. The controller forwards them to the RADIUS server on UDP 1812. The server replies with an Access-Accept that contains the key and the VLAN. After the 4-way handshake, the controller opens the gate and the tablet asks for an address with DHCP.](../figure/L51/F-L51-01.svg)

Enterprise authentication: the tablet presents the credentials, the controller passes them along, the RADIUS server decides.

The flow, step by step:

1. the tablet **associates** with the AP (for now, only authentication is allowed through);
2. the controller asks for its identity with **EAP**;
3. it forwards the answer to the RADIUS server in an **Access-Request** message;
4. the tablet and the server exchange the messages of the chosen method, for example PEAP (in the RADIUS messages, the server replies with **Access-Challenge** until it has decided); the controller carries them back and forth and cannot read the password;
5. the server replies **Access-Accept** (or **Access-Reject**). With the Accept, it also delivers the material for the master key, which is different for each user and each login;
6. **4-way handshake**, as in Personal, but starting from that key;
7. the gate opens: the tablet runs **DHCP** and starts working.

> **Under the hood · The server decides the VLAN.** In the Access-Accept, the server can also include the user's **VLAN** (three RADIUS attributes: tunnel type “VLAN”, medium “802”, and the VLAN number). So, with a single SSID, `Rossi-Staff`, Marta ends up in VLAN 10, Giorgio in VLAN 20, and the mechanics in VLAN 30. On the controller, you have to allow the server's answer to take priority over the WLAN setting (*AAA override*).

> **Common mistake · Clicking “Accept” on an unknown certificate.** With PEAP, the server's certificate is what separates the real network from an evil twin. If the user accepts any certificate, a fake AP with a fake RADIUS server can collect their credentials. Company devices are configured to trust **only** the right certificate.

<a id="cg-l51-01"></a>
**Guided case · CG-L51-01** · who does what

One of the mechanics connects to `Rossi-Staff` with a tablet. Fill in the blanks.

1. The tablet is the **____**; it presents a username and password with the **____** method, inside an encrypted channel.
2. `WLC-GARAGE` is the **____**: it forwards the messages to the server on UDP port **____**.
3. `SRV-MGMT` finds the user in the “garage” group and replies with an **____**, specifying VLAN **____**.
4. If the mechanic changes jobs, the technician **____**; the other employees have to change **____**.

<details>
<summary>Feedback</summary>

1. **Supplicant**; **PEAP**.
2. **Authenticator**; port **1812**.
3. **Access-Accept**, VLAN **30**.
4. **Disables the mechanic's account**; the others have to change **nothing**. This is the difference from P-L51-02.

</details>

<a id="q-l51-04"></a>
**Stop and try · Q-L51-04** · *single choice*

In 802.1X, who decides whether the user can get in?

- **A.** The supplicant.
- **B.** The lightweight access point.
- **C.** The authentication server.
- **D.** The DHCP server.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The supplicant is the client: it asks, it does not decide.
- **B.** The access point and the controller pass messages along and apply the decision.
- **C.** Correct: the server, usually RADIUS, checks the credentials and replies.
- **D.** DHCP comes into play only after authentication.

</details>

---

<a id="l51_6"></a>
## 51.6 WPA3: what changes

WPA3 keeps the two forms, Personal and Enterprise, and closes the weak points you have seen.

**WPA3-Personal uses SAE** (*Simultaneous Authentication of Equals*) instead of simple PSK. For the user nothing changes: they type a password. Underneath, the client and the AP first have an exchange in which they prove that they know it and agree on a master key that is **new at every connection**. The 4-way handshake comes afterward. This has two consequences:

- **no offline dictionary attack**: what an attacker records from the air is not enough to try passwords at home; every attempt means talking to the network, which can slow the attempts down or block them;
- **forward secrecy**: someone who discovers the password tomorrow cannot decrypt the traffic they recorded yesterday. And someone who reads it on the sign cannot decrypt other customers' frames just by listening.

**Mandatory PMF** (*Protected Management Frames*, 802.11w). In classic Wi-Fi, management messages such as “I'm disconnecting you” were not signed: an attacker could pretend to be the AP and disconnect anyone (*deauthentication*), either to cause trouble or to force them to repeat the handshake and record it. With PMF, these messages are protected. PMF is optional in WPA2 and **mandatory** in WPA3.

**WPA3-Enterprise** is still 802.1X with RADIUS, with mandatory PMF. It adds an optional **192-bit** profile (with 256-bit AES-GCMP) for very sensitive environments, such as banks and government offices.

**Enhanced Open** is the new option for networks **without a password**, like the one in a café. It uses **OWE** (*Opportunistic Wireless Encryption*, RFC 8110): no credentials, but each client agrees on its own key and the frames are **encrypted**. It protects you from people who listen; it does **not** authenticate anyone, so it cannot tell the real AP from an evil twin.

**Transition mode.** An old device that does not support SAE cannot join a WPA3-only network. For this reason, you can turn on **WPA2/WPA3 transition mode**: the same SSID accepts both, with optional PMF. It is convenient, but anyone who joins with WPA2 has the limits of WPA2. In the **6 GHz** band there is no such choice: only WPA3 and Enhanced Open are allowed (L49).

<a id="t-l51-03"></a>
**Table 51.3 · T-L51-03** · which security for which network

| Mode | What the user needs | Best for | Limit |
| --- | --- | --- | --- |
| Open, without encryption | nothing | no case at all | everything can be read from the air |
| **Enhanced Open** (OWE) | nothing | guests, public places | no authentication; needs a recent client |
| **WPA2-Personal** (PSK, AES) | the shared password | home, old devices | offline dictionary attack; shared password |
| **WPA3-Personal** (SAE) | the shared password | home, small offices, guests | shared password: you cannot remove **one** person |
| **WPA2/WPA3-Enterprise** (802.1X) | personal credentials or a certificate | employees | needs a RADIUS server and someone to manage it |

> **In the real world · No protocol is perfect.** In 2017, the research known as KRACK found a flaw in the **standard** itself, in the WPA2 handshake: almost all devices were affected. In 2019, Dragonblood found other flaws in the first versions of WPA3. In both cases, updates followed. The lesson: choose the right protocol **and** update your access points, controllers, and clients.

<a id="q-l51-05"></a>
**Stop and try · Q-L51-05** · *multiple choice (more than one correct answer)*

Which statements about WPA3 and Enhanced Open are correct? Select all the correct answers.

- **A.** WPA3-Personal uses SAE instead of PSK.
- **B.** PMF is mandatory.
- **C.** WPA3-Enterprise removes the need for a RADIUS server.
- **D.** Enhanced Open encrypts the frames even if the user does not enter a password.
- **E.** Any device that supports WPA2 can join a WPA3-only network.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D.**

- **A.** Correct.
- **B.** Correct: it protects management frames.
- **C.** Enterprise is still 802.1X with an authentication server.
- **D.** Correct: it encrypts with OWE, but it does not authenticate.
- **E.** The device must support WPA3; for old devices there is transition mode.

</details>

---

<a id="l51_7"></a>
## 51.7 Back to the sign

<a id="es-l51-02"></a>
**Worked example · ES-L51-02** · the garage's two networks

**`Rossi-Customers`.** What needs protecting? The garage's network **from** the customers, and the customers **from each other**.

1. **The password on the sign is fine**, because here it is not a secret: its job is to keep out passersby and neighbors. Marta changes it **every month**, in one place, on the controller. The technician adds a QR code to the sign, so nobody has to type it in by hand.
2. **WPA3-Personal in transition mode with WPA2**: people with a recent phone get the protection of SAE, and people with an old phone can still connect.
3. **Client isolation** (*peer-to-peer blocking* on Cisco controllers): two customers cannot talk to each other directly, even though they are on the same network.
4. **VLAN 40**, with the filter on the router toward the other networks (L50): the shop software cannot be reached.

Enhanced Open would be a sensible alternative, without a password. Marta prefers the password: the café next door is always full, and she is the one paying for the Internet line.

**`Rossi-Staff`.** Here the notice board in the changing room is not acceptable. The shop software is behind this network, and people come and go.

1. **WPA3-Enterprise**, with WPA2-Enterprise as a fallback for devices that do not support WPA3.
2. One **account per person** on `SRV-MGMT`, where the technician turns on the RADIUS service. The seasonal worker's account is disabled: the others do not notice.
3. The **VLAN depends on the person**: office 10, storeroom 20, workshop floor 30. Until now, the temporary access point put all the tablets in VLAN 20; now the mechanics' tablets move to their own, VLAN 30, and the temporary access point is turned off.
4. The **PEAP** method to begin with; the tablets, configured by the technician, trust only the certificate of `SRV-MGMT`.

**The reasoning in brief:** first ask yourself **what is behind** the network and **who you must be able to shut out**. If the answer is “nobody in particular”, Personal is enough; if it is “individual people”, you need Enterprise.

<a id="ct-l51-01"></a>
**Your turn · CT-L51-01** · the gym

A gym (a fictional case) has a single Wi-Fi network, WPA2-Personal, with the password written at the front desk. It is used by the customers, by the six trainers with their workout-plan tablets, by the checkout PC, and by eight old “smart” turnstiles that support only WPA2-Personal at 2.4 GHz. Propose how many networks to have and with which security, and give a one-line reason for each choice.

<details>
<summary>Solution</summary>

A good solution has **three** networks, each in its own VLAN:

1. **Customers:** WPA3-Personal in transition mode (or Enhanced Open), client isolation, Internet only. The password at the front desk is fine, because it does not protect any secrets.
2. **Trainers:** WPA2/WPA3-**Enterprise**, one account per person, so you can shut out someone who leaves without touching the others. The **checkout PC**, which does not move, is better off on a **cable**.
3. **Turnstiles:** WPA2-Personal with AES, at 2.4 GHz, with a long random password, different from all the others, in a VLAN that reaches only their server. You **isolate** old devices: you do not lower everyone's security for them.

Mistake to avoid: keeping a single network “because the turnstiles don't support anything else”. With six trainers, WPA3-Personal is also acceptable, as long as you say that every time someone leaves, the password must be changed for everyone.

</details>

---

<a id="l51_8"></a>
## 51.8 Lab: `Rossi-Staff` with RADIUS

<a id="a-l51-01"></a>
**Activity · A-L51-01** · a WPA2-Enterprise WLAN in Packet Tracer

Start from the result of A-L50-01 and save it as `L51_wifi_enterprise.pkt`. Add VLAN 10 on `SW1-OFFICE` and on `R1-GARAGE` (subinterface `.10`, `192.168.10.161/27`, with the DHCP pool `.175`–`.188`), and the server `SRV-MGMT` (`192.168.10.234/28`, gateway `.225`) on an access port in VLAN 99. Cisco's activity for Packet Tracer uses **WPA2**: we use it here too, knowing that 802.1X plays the same role in WPA3-Enterprise.

> **As in L50, FlexConnect.** Here too, the clients' data leaves from the AP, for the reason explained in [A-L50-01](L50_architetture_wireless.md#a-l50-01): so VLAN 10 must reach all the way to the **AP's port**. In the simulator, the WLAN's interface is always in VLAN 10: you cannot try a different VLAN for each user (*AAA override*) here. The sequence follows Cisco's activity, but it has not yet been run with this topology. The *FlexConnect Local Auth* checkbox is also there for the simulator's sequence: on real devices it hands authentication to the **AP**, which talks to the RADIUS server itself, so on the server you have to register the AP's address. In the real garage, in *local* mode, the authenticator is the controller (Table 51.2).

1. **The trunks.** On `SW1-OFFICE`, on Fa0/7 (AP1) **and** on Fa0/21 (controller): `switchport trunk allowed vlan add 10`. Check with `show interfaces trunk` that VLAN 10 is also on Fa0/24, toward the router.
2. **The RADIUS server.** Click `SRV-MGMT` → *Services* → **AAA** and set the service to *On*. In *Network Configuration*: *Client Name* `WLC-GARAGE`, *Client IP* `192.168.10.232`, *Secret* `Example-Key-Lab-5`, *ServerType* **Radius**, *Add*. In *User Setup*, create `marta` with the password `Example-Only-Lab-5` and `giorgio` with `Example-Only-Lab-6`. Write down the **RADIUS port** shown at the top.
3. **The controller learns about the server.** From `PC-ADMIN`, open `https://192.168.10.232`. In *SECURITY → AAA → RADIUS → Authentication → New*: *Server IP Address* `192.168.10.234`, *Shared Secret* identical to the one in step 2. The port number must be **the same** one you wrote down in step 2 (it can be 1812 or the old 1645). *Apply*.
4. **The interface for VLAN 10.** *CONTROLLER → Interfaces → New*: name `office`, VLAN Id `10`; port `1`, address `192.168.10.172`, mask `255.255.255.224`, gateway and primary DHCP server `192.168.10.161`. *Apply*.
5. **The WLAN.** *WLANs → Create New*: profile and SSID `Rossi-Staff`, ID `5`. *General*: *Enabled*, interface `office`. *Security → Layer 2*: *WPA+WPA2*, *WPA2 Policy* with *AES*, *Authentication Key Management*: **802.1X**. *Security → AAA Servers*: *Authentication Server 1* = `192.168.10.234`. *Advanced*: **FlexConnect Local Switching** and **FlexConnect Local Auth**. *Apply*, then *Save Configuration*.
6. **The client.** On the laptop: *Desktop → PC Wireless → Profiles → New*, name `Staff`; choose `Rossi-Staff`, *Advanced Setup*, network settings from DHCP, security **WPA2-Enterprise**, *Login Name* `marta` and her password. Save and press *Connect to Network*.

<details>
<summary>What to expect</summary>

- The laptop connects and receives an address in VLAN 10, usually `192.168.10.175`, with gateway `.161`. The ping to the gateway succeeds.
- With a wrong password, the connection is not completed and the address does not arrive: first you authenticate, then you run DHCP.
- If **no** user can get in, suspect the controller-server pair: a different secret, a wrong *Client IP* (in this lab it must be the controller's, not the laptop's), a different port, or the service set to *Off*.
- If the user gets in but has no address, look for one of these causes: VLAN 10 not allowed on the AP's port or on the trunk toward the router, FlexConnect checkboxes not selected, or a mistake in the `office` interface.

Menu names may change a little between versions of Packet Tracer.

</details>

<a id="a-l51-02"></a>
**Activity · A-L51-02** · a variation without instructions

1. The seasonal worker had the account `seasonal`: create it, check that it can get in, then shut it out **without** touching the WLAN. Can Marta still get in?
2. Change the *shared secret* only on the controller. First predict: who is shut out? Then check and repair it.

<details>
<summary>What to expect</summary>

1. You only need to remove the user from the server's list. `marta` gets in as before. A laptop already connected as `seasonal` may stay on the network until it reconnects: on real devices you can force a new authentication.
2. **All** the users of `Rossi-Staff` are shut out, because the controller and the server no longer understand each other; `Rossi-Customers` keeps working, because it does not use RADIUS. A fault that affects all the Enterprise users, and only them, points to the server or to its link with the controller.

</details>

---

<a id="l51_9"></a>
## 51.9 Explain it in your own words

<a id="e-l51-01"></a>
**Explain it in your own words · E-L51-01** · *open answer*

Explain to Marta, in 5–7 lines, why the password can go on the customers' sign but not on the employees' notice board. Use the words account, VLAN, and encryption.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that the two networks protect different things, because they are in different **VLANs**;
- says that with one **account** per person, you can shut out just one person;
- says that **encryption** is there in both cases, but it does not answer the question “who are you?”.

**Example:** “The customer network is like the waiting room: there is a door, but whoever comes in finds only chairs and the Internet, because it is in a separate VLAN. Anyone sitting there can see that password. The employee network, on the other hand, leads to the shop software. Both have encryption, but a password on the notice board does not tell us who is coming in, and when someone leaves we would have to change it for everyone. With one account each, the technician turns off just that one, and tomorrow morning nobody else notices.”

</details>

---

<a id="l51_r2"></a>
## Summary

- The air is shared: you need **authentication**, **encryption**, and **integrity**. The protection covers the stretch between the client and the AP; beyond that, something else must do the job, such as HTTPS.
- **WEP** (RC4, 24-bit IV) and **WPA** (TKIP) are no longer used. **WPA2** = **AES-CCMP**. **WPA3** = **SAE**, mandatory PMF.
- **Personal:** one password for everyone (8–63 characters). In WPA2 (PSK), a recorded handshake can be attacked offline, and anyone who knows the password can derive other people's keys. To shut out one person, you change the password for everyone.
- **Enterprise (802.1X):** **supplicant** (client), **authenticator** (AP or controller), **authentication server** (RADIUS, UDP **1812** and **1813**). EAP methods: **PEAP** (certificate on the server), **EAP-TLS** (certificates on both sides). Authentication first, then DHCP.
- **WPA3-Personal:** no offline dictionary attack, new keys at every connection. **Enhanced Open** (OWE): encrypts without a password, does not authenticate. WPA2/WPA3 **transition mode** for old devices; at 6 GHz, only WPA3 or Enhanced Open.
- A hidden SSID and a MAC filter are **not** protections.
- Garage: `Rossi-Customers` = WPA3/WPA2-Personal, monthly password, isolation, VLAN 40; `Rossi-Staff` = WPA3-Enterprise (WPA2-Enterprise as a fallback), RADIUS on `SRV-MGMT`, VLAN depending on the user.

---

<a id="l51_v"></a>
## 51.10 Lesson quiz

Twelve questions; the last four review L50, L49, L43, and L11. Note how sure you are of each answer, then check it in section 51.11.

<a id="v-l51-01"></a>
### V-L51-01 · matching

Match each protocol with its keyword.

| Protocol | Keyword |
| --- | --- |
| 1. WEP | a. SAE |
| 2. WPA | b. AES-CCMP |
| 3. WPA2 | c. RC4 with a 24-bit IV |
| 4. WPA3-Personal | d. TKIP |

<a id="v-l51-02"></a>
### V-L51-02 · single choice

A company wants every employee to join the Wi-Fi with their own username. What does it choose?

- **A.** WPA2-Enterprise
- **B.** WPA3-Personal
- **C.** Enhanced Open
- **D.** WPA2-Personal with MAC filtering

<a id="v-l51-03"></a>
### V-L51-03 · put in order

Put the events of an Enterprise connection in order.

- **A.** The client receives an IP address from DHCP.
- **B.** The RADIUS server replies Access-Accept.
- **C.** The client associates with the access point.
- **D.** The client and the network perform the 4-way handshake.
- **E.** The client presents its credentials with EAP.

<a id="v-l51-04"></a>
### V-L51-04 · true or false, with reasons

“With WPA3-Personal, you no longer need to choose a strong password.”

<a id="v-l51-05"></a>
### V-L51-05 · single choice

Which defense prevents an attacker from disconnecting clients with fake deauthentication messages?

- **A.** TKIP
- **B.** A hidden SSID
- **C.** PMF
- **D.** A different channel

<a id="v-l51-06"></a>
### V-L51-06 · find the mistake

On Monday morning, no employee can get into `Rossi-Staff`; `Rossi-Customers` works. A colleague suggests: “Let's reset all the users' passwords.” Why is this the wrong direction, and what do you check first?

<a id="v-l51-07"></a>
### V-L51-07 · multiple choice (more than one correct answer)

Which statements about Enhanced Open (OWE) are true? Select all the correct answers.

- **A.** The user does not enter any password.
- **B.** The frames between the client and the AP are encrypted.
- **C.** It guarantees that the access point is the real one.
- **D.** It requires a RADIUS server.
- **E.** It is allowed in the 6 GHz band.

<a id="v-l51-08"></a>
### V-L51-08 · open answer

With PEAP, why is it important for the client to check the server's certificate?

<a id="v-l51-09"></a>
### V-L51-09 · review L50 · single choice

The garage's APs work in local mode. To add the `Rossi-Staff` WLAN on VLAN 10, on which switch port must VLAN 10 be allowed?

- **A.** On the port of every access point.
- **B.** On the port of the RADIUS server.
- **C.** On the port of the controller.
- **D.** On none of them: CAPWAP does not use VLANs.

<a id="v-l51-10"></a>
### V-L51-10 · review L49 · single choice

An evil twin copies the name of the network. What exactly has it copied?

- **A.** The BSSID, which is the name of the network.
- **B.** The SSID.
- **C.** The ESS.
- **D.** The session key.

<a id="v-l51-11"></a>
### V-L51-11 · review L43 · scenario

A laptop joins `Rossi-Customers` with the right password, but it is left with a `169.254.x.x` address. Did authentication succeed? Which of the four DORA messages most likely got no reply?

<a id="v-l51-12"></a>
### V-L51-12 · review L11 · single choice

An administrator allows only the MAC addresses on a list to use the Wi-Fi. After an update, a phone can no longer get in and shows up as `a6:3c:10:5b:72:e4`. What is the most likely explanation?

- **A.** It is using a randomized, locally administered MAC address.
- **B.** It is a multicast address.
- **C.** The Wi-Fi card is faulty.
- **D.** The manufacturer has changed the factory MAC address.

---

<a id="l51_s"></a>
## 51.11 Explained solutions

<a id="s-v-l51-01"></a>
### Solution V-L51-01

**1–c, 2–d, 3–b, 4–a.** Reread [51.3](#l51_3) and [51.6](#l51_6).

<a id="s-v-l51-02"></a>
### Solution V-L51-02

**Correct answer: A.**

- **A.** Correct: 802.1X gives each user an identity.
- **B.** It is stronger than WPA2-Personal, but there is still a single password for everyone.
- **C.** It does not ask for any credentials.
- **D.** A MAC address identifies a device (and not reliably), not a person, and it is easy to copy.

Reread [51.5](#l51_5).

<a id="s-v-l51-03"></a>
### Solution V-L51-03

**Correct order: C, E, B, D, A.** Association, credentials, the server's decision, session keys, and only at the end DHCP. If a client has received an IP address, authentication has already succeeded. Reread [51.5](#l51_5).

<a id="s-v-l51-04"></a>
### Solution V-L51-04

**False.** SAE prevents an attacker from trying passwords **offline**, but they can still try them **by talking to the network**, one attempt at a time: a password like `12345678` will still be guessed. And in transition mode, anyone who uses WPA2 is still exposed to the offline attack. Reread [51.6](#l51_6).

<a id="s-v-l51-05"></a>
### Solution V-L51-05

**Correct answer: C.**

- **A.** TKIP is about encrypting data, and it is outdated.
- **B.** The network name can be discovered anyway, and the fake message still works.
- **C.** Correct: PMF protects management frames, and the fake ones are discarded.
- **D.** The attacker simply changes channel too.

Reread [51.6](#l51_6).

<a id="s-v-l51-06"></a>
### Solution V-L51-06

If **nobody** can get in, the problem is not in the individual passwords: it is in what the users have **in common**. `Rossi-Customers` works, so the APs, the controller, and the radio side are fine. That leaves the part used only by Enterprise: the **RADIUS server** (is `SRV-MGMT` on? is the service running? can the controller reach it?), the **shared secret**, and the server's **certificate**, which may have expired over the weekend. Reread [51.8](#l51_8).

<a id="s-v-l51-07"></a>
### Solution V-L51-07

**Correct answers: A, B, E.**

- **A.** Correct.
- **B.** Correct: each client agrees on its own key.
- **C.** OWE does not authenticate: an evil twin can offer Enhanced Open too.
- **D.** RADIUS is for Enterprise.
- **E.** Correct: at 6 GHz, WPA3 and Enhanced Open are allowed.

Reread [51.6](#l51_6).

<a id="s-v-l51-08"></a>
### Solution V-L51-08

Because the certificate is the proof that the **real server** is on the other side. Inside PEAP's encrypted channel, the client sends its credentials: if it opens the channel with a fake server, behind an **evil twin**, it hands them to the attacker. Encryption alone is not enough: you need to know **who** is at the other end of the encrypted channel. Reread [51.5](#l51_5).

<a id="s-v-l51-09"></a>
### Solution V-L51-09

**Correct answer: C.**

- **A.** In local mode, the APs' ports are access ports in VLAN 99: the clients' traffic travels in the tunnel.
- **B.** The RADIUS server is in VLAN 99 and talks only to the controller.
- **C.** Correct: it is the controller that places the clients in their VLAN, so its trunk must allow that VLAN.
- **D.** The tunnel carries the frames to the controller; from there on, VLANs matter.

Reread [50.6 in L50](L50_architetture_wireless.md#l50_6).

<a id="s-v-l51-10"></a>
### Solution V-L51-10

**Correct answer: B.**

- **A.** The BSSID is a MAC address, not the name (although it can be faked too).
- **B.** Correct: the SSID is just a name, and anyone can transmit it. This is why the network must be authenticated too.
- **C.** The ESS is a set of access points, not something you copy.
- **D.** The session key is created during the handshake and is never transmitted.

Reread [49.6 in L49](L49_wifi_radio.md#l49_6).

<a id="s-v-l51-11"></a>
### Solution V-L51-11

**Yes**, authentication succeeded: otherwise the client would not even get as far as trying DHCP on the network. Most likely it is the **Discover** that gets no reply (no Offer comes back): either the request does not reach the server, or the server has no free addresses left. First suspect: VLAN 40 between the controller, the switch, and the router. Reread [43.3 in L43](L43_dhcpv4.md#l43_3).

<a id="s-v-l51-12"></a>
### Solution V-L51-12

**Correct answer: A.**

- **A.** Correct: `a6` = `10100110`, and the second-to-last bit is 1, which means a local address. The phone has turned on its randomized MAC address and no longer matches the list.
- **B.** The last bit of the first byte is 0: it is unicast.
- **C.** A faulty card would not show up at all.
- **D.** The factory MAC address does not change with an update, and it would be universal.

Reread [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

---

<a id="l51_k"></a>
## 51.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L51-01 | Encryption in WEP, WPA, and WPA2? | RC4; TKIP; AES-CCMP |
| K-L51-02 | What does WPA3-Personal use instead of PSK? | SAE: no offline dictionary attack, new keys at every connection |
| K-L51-03 | Personal or Enterprise? | Personal: one password for everyone. Enterprise: personal credentials with 802.1X |
| K-L51-04 | The three roles in 802.1X? | Supplicant (client), authenticator (AP or controller), authentication server (RADIUS) |
| K-L51-05 | RADIUS ports? | UDP 1812 authentication, UDP 1813 accounting (old ones: 1645 and 1646) |
| K-L51-06 | How do PEAP and EAP-TLS differ? | PEAP: certificate only on the server; EAP-TLS: certificates on both sides |
| K-L51-07 | What does PMF protect? | Management frames, for example against fake deauthentication; mandatory in WPA3 |
| K-L51-08 | What does Enhanced Open offer? | Encryption without a password (OWE), but no authentication |
| K-L51-09 | Which comes first, DHCP or authentication? | Authentication; DHCP only afterward |
| K-L51-10 | Do a hidden SSID and a MAC filter protect you? | No: the name can be discovered, the MAC address can be copied |

---

<a id="l51_f"></a>
## Lesson sources

- IEEE, *IEEE Std 802.11-2024* (replaces 802.11-2020): RSN security (802.11i), CCMP, GCMP, SAE, protection of management frames (802.11w).
- IEEE, *IEEE Std 802.1X-2020*, Port-Based Network Access Control.
- Wi-Fi Alliance, *WPA3 Specification*, v4.0, 2026, and *Wi-Fi Enhanced Open Specification*, v1.2 (the OWE specification): transition mode, PMF requirements, 6 GHz requirements.
- The hostap project (`wpa_supplicant`), source code of `wpa_passphrase.c` and `wpa_common.c`: the PMK from the password and the SSID, the session keys from the PMK, the two random numbers, and the two MAC addresses. https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_passphrase.c and https://w1.fi/cgit/hostap/plain/src/common/wpa_common.c.
- D. Harkins, W. Kumari, *Opportunistic Wireless Encryption*, RFC 8110, 2017.
- B. Aboba and others, *Extensible Authentication Protocol (EAP)*, RFC 3748, 2004; D. Simon and others, *EAP-TLS*, RFC 5216, 2008 (updated by RFC 9190, 2022).
- C. Rigney and others, *RADIUS*, RFC 2865, and *RADIUS Accounting*, RFC 2866, 2000; RFC 3580 (using RADIUS with 802.1X, including VLANs).
- S. Fluhrer, I. Mantin, A. Shamir, *Weaknesses in the Key Scheduling Algorithm of RC4*, 2001 (WEP); M. Vanhoef, F. Piessens, *Key Reinstallation Attacks* (KRACK), 2017; M. Vanhoef, E. Ronen, *Dragonblood*, 2019 (published in 2020).
- Cisco Networking Academy, Packet Tracer activity 13.3.12 *Configure a WPA2 Enterprise WLAN on the WLC* (SRWE course). It opens from the course, with a netacad.com login. → source not yet confirmed. Cisco Packet Tracer, online help, https://tutorials.ptnetacad.net/help/default/config_WLCs.htm.
- Cisco, *Configure FlexConnect with Authentication on Catalyst 9800 WLC*, document 213921, updated April 4, 2023 (with local authentication, you register the AP on the RADIUS server). https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213921-flexconnect-configuration-with-central-a.html.
- Cisco, official exam topics for 200-301 v2.0: objective 1.5.c.

The times in ES-L51-01 depend on the speed we assumed. The years in T-L51-01 are those of the certifications or standards; for WEP, the year of the first 802.11. All the passwords and keys are lab examples. The gym in CT-L51-01 is fictional.

---

[← Lesson 50 · Wireless architectures](L50_architetture_wireless.md) · [Contents](../README.md#contents) · [Lesson 52 · Clients that won't connect →](L52_client_non_connessi.md)
