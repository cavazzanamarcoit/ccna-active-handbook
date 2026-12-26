<a id="l47"></a>
# Lesson 47 · SNMP

*Part VI · Services that make everything work*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural break is after section 47.4. |
| **You need** | A notebook, a calculator, and Packet Tracer for lab 47.8. |
| **Before this lesson** | [L46 Syslog and clocks](L46_syslog_ntp.md) (messages, severity levels, management server), [L22 TCP and UDP](L22_tcp_udp.md) (UDP and ports), and [L45 NAT and PAT](L45_nat.md) (a standard ACL used as a selector). |
| **CCNA v2.0 exam** | 5.4: describe the function of SNMP in network management. |

**By the end of this lesson, you will be able to:**

1. describe the roles of the **manager** and the **agent**, and say what a **MIB** and an **OID** are;
2. tell apart the operations **Get**, **GetNext**, **GetBulk**, **Set**, **Trap**, and **Inform**, and the ports **UDP 161** and **162**;
3. compare **SNMPv1**, **v2c**, and **v3**, with *community strings* and the three security levels of v3 (**noAuthNoPriv**, **authNoPriv**, **authPriv**);
4. configure a Cisco device as an SNMP agent with **v2c** and **v3**, with notifications sent to a manager;
5. recognize the **risks** of SNMP and the good practices that reduce them.

---

<a id="l47_1"></a>
## 47.1 Today's problem: the panel that turns red

On the management server, `SRV-MGMT`, the technician has installed a monitoring program. On the big screen in the office, its panel shows a diagram of the network: a box for each device and a line for each link, all green. Below it is a graph of the traffic on the Internet line, updated every five minutes. The technician set it up like this: every **five minutes**, the program asks each device how it is doing. It does not read the syslog messages from L46: those stay in a separate archive.

On Monday morning, at 10:12:07, the line between `R1-GARAGE` and the body shop turns **red**. Not five minutes later: in the very second that a fault hit the provider's point-to-point link. Marta, who was walking past the screen, called Luca before he had even noticed anything.

> “If the program asks for news every five minutes, how did it know right away? And the traffic graph: how does it know how much data is passing over the line?”

<a id="l47_p"></a>
### Take a guess

<a id="p-l47-01"></a>
**Take a guess · P-L47-01** · *prediction*

How did the panel manage to turn the link red in the same second as the fault?

- **A.** It happened to query `R1-GARAGE` at exactly that moment.
- **B.** `R1-GARAGE` sent it an alert on its own initiative, as soon as the interface went down.
- **C.** It read the syslog message about the interface that went down.
- **D.** It pings the body shop every second.

<a id="p-l47-02"></a>
**Take a guess · P-L47-02** · *prediction*

To draw the traffic graph of the Internet line, what does the panel most likely do?

- **A.** It receives an alert from the router for every packet that passes.
- **B.** It asks the provider for the day's traffic.
- **C.** It captures and counts all the traffic on the line.
- **D.** Every five minutes it asks the router how many bytes have passed in total, and subtracts the previous reading.

The answers will come in section 47.3.

<a id="l47_r"></a>
### What you need to know already

<a id="r-l47-01"></a>
**Quick check · R-L47-01**

Does a syslog message leave by itself when something happens, or does someone have to ask for it? Which transport protocol and port does it use to reach the server?

<details>
<summary>Feedback</summary>

It leaves **by itself**, when the event happens. It travels over **UDP**, port **514**. Reread [46.4 in L46](L46_syslog_ntp.md#l46_4).

</details>

<a id="r-l47-02"></a>
**Quick check · R-L47-02**

What does the line `access-list 10 permit 192.168.10.234 0.0.0.0` select?

<details>
<summary>Feedback</summary>

Only the address `192.168.10.234`: with a wildcard mask of all zeros, every bit must match. You can also write `access-list 10 permit host 192.168.10.234`, where the word `host` replaces the wildcard `0.0.0.0`. In `show running-config`, IOS usually shows the line with just the address, without `host`. Reread [45.5 in L45](L45_nat.md#l45_5).

</details>

<a id="r-l47-03"></a>
**Quick check · R-L47-03**

A counter counts the bytes that have entered through an interface. At 10:00 it reads 1,000,000; at 10:01 it reads 7,000,000. How many bits per second came in, on average?

<details>
<summary>Feedback</summary>

6,000,000 bytes in 60 seconds = 100,000 bytes/s = **800,000 bit/s**, or 800 kbit/s. Remember the factor of 8 between bytes and bits. Reread [6.2 in L06](L06_velocita_e_misure.md#l06_2).

</details>

---

<a id="l47_2"></a>
## 47.2 Manager, agent, and MIB

**SNMP** (*Simple Network Management Protocol*) lets a central program **read** the state of the devices, **receive** alerts from them and, if you allow it, **change** some settings. There are two roles.

- The **manager** (or **NMS**, *Network Management System*) is the central program: at the garage, the panel on `SRV-MGMT`. It asks the questions and collects the alerts.
- The **agent** is a small program inside each managed device: routers, switches, access points, and even printers and UPSs (the battery units that keep devices running during a power outage). It answers the questions and sends the alerts.

**The MIB.** What can you ask an agent? Anything in its **MIB** (*Management Information Base*): a catalog of variables, organized as a tree, that describes the device. It contains the name, how long the device has been running, the interfaces, the state of each one, the bytes in and out, the errors, the temperature, the free memory… One part of the MIB is **standard** and the same for all vendors; each vendor then adds its own branches.

**The OID.** Each variable has an address in the tree, the **OID** (*Object Identifier*): a sequence of numbers separated by dots, which you read as a path from the root. For example, `1.3.6.1.2.1.1.5.0` is the **name** of the device. The names of the branches help you read it: `iso(1).org(3).dod(6).internet(1).mgmt(2).mib-2(1).system(1).sysName(5)`, plus the final `.0`, which means the one and only instance of that variable.

<a id="t-l47-01"></a>
**Table 47.1 · T-L47-01** · some variables in the standard MIB

| Name | OID | What it contains |
| --- | --- | --- |
| `sysDescr` | `1.3.6.1.2.1.1.1.0` | description of the device and its software |
| `sysUpTime` | `1.3.6.1.2.1.1.3.0` | how long the agent has been running, in hundredths of a second |
| `sysContact` | `1.3.6.1.2.1.1.4.0` | whom to contact |
| `sysName` | `1.3.6.1.2.1.1.5.0` | the name (the hostname) |
| `sysLocation` | `1.3.6.1.2.1.1.6.0` | where it is |
| `ifDescr` | `1.3.6.1.2.1.2.2.1.2.`*n* | name of interface number *n* |
| `ifAdminStatus` | `1.3.6.1.2.1.2.2.1.7.`*n* | state requested by the configuration: 1 = up, 2 = down (turned off with `shutdown`) |
| `ifOperStatus` | `1.3.6.1.2.1.2.2.1.8.`*n* | actual state of the interface: 1 = up, 2 = down |
| `ifInOctets` | `1.3.6.1.2.1.2.2.1.10.`*n* | bytes in, 32-bit counter |
| `ifHCInOctets` | `1.3.6.1.2.1.31.1.1.1.6.`*n* | bytes in, 64-bit counter (*HC*, *high capacity*) |

For interfaces, the last number, *n*, is the **index** of the interface (*ifIndex*), a number that the agent assigns to each one: it is like a row number in a table. It is not the same as the port number: in this lesson's examples, on `R1-GARAGE`, index **3** belongs to `G0/0/0`, the interface toward the provider. So `ifHCInOctets.3` is the number of bytes that have come in through `G0/0/0`. The manager finds out which index each interface has by reading `ifDescr`.

<a id="f-l47-01"></a>
**Figure 47.1**

![Tree of the MIB: from the root you go down through iso 1, org 3, dod 6, internet 1, mgmt 2, mib-2 1; from here come the system branch with sysName, OID 1.3.6.1.2.1.1.5.0, and the interfaces branch with the state and counters of each interface. A separate branch, private.enterprises, contains the vendors' variables, such as Cisco's, under number 9.](../figure/L47/F-L47-01.svg)

Part of the MIB tree: the numeric path from the root to `sysName` and to the interface variables.

<a id="q-l47-01"></a>
**Stop and try · Q-L47-01** · *single choice*

Where does a switch's MIB “live”?

- **A.** On the manager: it is the monitoring program's database.
- **B.** In the switch's configuration file.
- **C.** On the Internet, in a public Cisco archive.
- **D.** In the switch: it is the catalog of variables that its agent can provide.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The manager knows the **description** of the MIBs (so that it can turn numbers into names), but the values are in the device.
- **B.** The configuration says how the switch behaves; the MIB also describes state and counters, which are not in the configuration.
- **C.** You can download the MIB **definitions** from Cisco and from the standards, but the values of a switch are in the switch.
- **D.** Correct: the agent exposes the variables in its MIB, with their values at that moment.

</details>

---

<a id="l47_3"></a>
## 47.3 Questions and alerts: the SNMP operations

SNMP works in two ways.

**Queries** (*polling*). The manager asks, the agent answers. The manager decides when and how often: at the garage, every five minutes.

- **Get**: “give me the value of this OID”.
- **GetNext**: “give me the variable that comes **after** this OID in the tree”. By repeating it, you can go through a whole branch, such as all the interfaces, without knowing in advance what it contains. This is what the tools known as *walk* programs do.
- **GetBulk** (from v2c on): “give me many of the following variables in one go”. It does with one question what would take dozens of questions with GetNext.
- **Set**: “put this value in this OID”. For example, to shut down an interface. It works only if the agent allows it.
- The agent answers all of them with a **Response**.

**Notifications.** Here the agent speaks first, without being asked, when something happens: an interface that goes down or comes back up, a restart, a value that goes over a set threshold.

- **Trap**: a “fire and forget” alert. The agent sends it and does not know whether it arrived.
- **Inform** (from v2c on): an alert with a **receipt**. The manager replies with a confirmation (an *acknowledgment*); if the confirmation does not arrive, the agent sends the alert again, up to a limited number of times. It costs a little more, but it is much less likely to get lost.

Here is the answer to **P-L47-01**: it is **B**. When interface `G0/0/2` went down, `R1-GARAGE` immediately sent a **Trap** (*linkDown*) to the panel, which turned the line red without waiting for the next round of questions. The round of questions could have fallen in that very second (**A**), but it would be a coincidence: with one round every five minutes, the delay would usually have been minutes. The panel does not read syslog messages (**C**), because the technician did not set it up to do so; and it does not send a ping every second (**D**).

Here is the answer to **P-L47-02**: it is **D**. Each interface has **counters** of the bytes in and out, which go up with every byte (`ifHCInOctets`, `ifHCOutOctets`). They normally go back to zero only if the device restarts or if they reach their maximum. The panel reads the counter every five minutes with a Get and divides the difference by the time: this gives the average speed. An alert for every packet (**A**) would flood the network; capturing everything (**C**) would be a different and much heavier job; and the provider (**B**) has nothing to do with the garage's panel.

<a id="t-l47-02"></a>
**Table 47.2 · T-L47-02** · who speaks, and to which port

| Message | From → to | Destination UDP port |
| --- | --- | --- |
| Get, GetNext, GetBulk, Set | manager → agent | **161** |
| Response | agent → manager | the port the question came from |
| Trap, Inform | agent → manager | **162** |
| confirmation of an Inform | manager → agent | the port the Inform came from |

SNMP uses **UDP**: the questions are small, and if an answer gets lost, the manager asks again in the next round. A simple way to remember the ports: the **agent listens** on **161**, the **manager listens** on **162**.

<a id="f-l47-02"></a>
**Figure 47.2**

![The manager regularly queries the router's agent on UDP port 161 and receives answers with the counters. When an interface goes down, the router sends a trap on its own initiative to the manager's UDP port 162, and the manager updates the diagram at once.](../figure/L47/F-L47-02.svg)

Queries and notifications: the manager asks every five minutes on port 161; the agent sends an alert at once to port 162.

<a id="es-l47-01"></a>
**Worked example · ES-L47-01** · from the counter to the graph

The panel reads `ifHCInOctets.3`, the counter of the interface toward the provider, `G0/0/0` (index 3), twice, five minutes apart.

| Time | Value read |
| --- | --- |
| 10:00:00 | 815,204,337,912 |
| 10:05:00 | 816,929,337,912 |

1. **Difference:** 816,929,337,912 − 815,204,337,912 = **1,725,000,000** bytes.
2. **In bits:** × 8 = 13,800,000,000 bits.
3. **Per second:** five minutes are 300 seconds; 13,800,000,000 ÷ 300 = **46,000,000** bit/s = **46 Mbit/s**.

This is the 10:05 point on the graph: on average, a little less than half of the line, which is 100 Mbit/s inbound (L06), was in use.

**The reasoning in brief:** a counter does not tell you the speed, it tells you the total; the speed is the difference between two readings, divided by the time, times 8. And the graph shows an **average** over five minutes: a ten-second peak at 100 Mbit/s gets “spread out” and you do not see it.

<a id="q-l47-02"></a>
**Stop and try · Q-L47-02** · *matching*

Match each operation with its description.

| Operation | Description |
| --- | --- |
| 1. Get | a. alert with a receipt, repeated if not confirmed |
| 2. Set | b. alert without a receipt, sent by the agent |
| 3. Trap | c. reads the value of an OID |
| 4. Inform | d. writes a value to an OID |

<details>
<summary>Feedback</summary>

**1–c, 2–d, 3–b, 4–a.**

</details>

---

<a id="l47_4"></a>
## 47.4 Three versions, two ways to protect yourself

Three versions of SNMP are still in use. The difference that matters most is **how the agent decides whom to trust**.

**SNMPv1 and SNMPv2c: the community.** The manager attaches a word to every question, the **community string** (often just called the *community*), and the agent answers only if it matches one of those configured. You usually configure up to two types: a **read-only** one (RO: it allows Get and similar operations) and, only if you really need it, a **read-write** one (RW: it also allows Set). The community is a password in every respect, but it travels **in plaintext**: anyone who captures an SNMP packet can read it.

**v2c** (the “c” stands for *community*) has the same security as v1, but it adds **GetBulk**, **Informs**, and **64-bit** counters. It is the more widely used of the two old versions.

**SNMPv3: users, authentication, and encryption.** Instead of the community there are **users**, each with a security level.

<a id="t-l47-03"></a>
**Table 47.3 · T-L47-03** · the three security levels of SNMPv3

| Level | IOS keyword | Authentication | Encryption | In practice |
| --- | --- | --- | --- | --- |
| **noAuthNoPriv** | `noauth` | no (the username is enough) | no | hardly better than a community |
| **authNoPriv** | `auth` | **yes** (with a code calculated with SHA or MD5) | no | you know who is speaking and that the message has not been altered, but anyone who captures it can read it |
| **authPriv** | `priv` | **yes** | **yes** (AES or DES) | the level to use |

*Auth* stands for authentication: each message carries a code calculated with the user's password, so the agent knows that the message really comes from that user and that no one changed it on the way. *Priv* stands for *privacy*: the content is encrypted, and anyone who captures the packet cannot read the values.

<a id="t-l47-04"></a>
**Table 47.4 · T-L47-04** · the three versions compared

| | v1 | v2c | v3 |
| --- | --- | --- | --- |
| Who is allowed in | community string | community string | users |
| Real authentication | no | no | yes (`auth`, `priv`) |
| Encryption | no | no | yes (`priv`) |
| GetBulk and Inform | no | yes | yes |
| 64-bit counters | no | yes | yes |

<a id="q-l47-03"></a>
**Stop and try · Q-L47-03** · *single choice*

Which version and level guarantee that someone who captures the SNMP traffic **cannot** read the values?

- **A.** v2c with a long, complicated community string.
- **B.** v3 with the authNoPriv level.
- **C.** v3 with the authPriv level.
- **D.** v1 with a read-only community string.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** In v2c everything travels in plaintext, including the community: its length makes no difference to someone capturing traffic.
- **B.** authNoPriv authenticates but does not encrypt: the values can be read.
- **C.** Correct: *priv* means encryption.
- **D.** Read-only limits what someone can do, not who can read the traffic.

</details>

> **Common mistake · “The read-only community is harmless”.** With the RO community you cannot change anything, but you can **read** everything: names, addresses, routing tables, sometimes information about users. It is a map of the network, handed to anyone who finds out the community. And in the past many devices left the factory with the communities `public` (RO) and `private` (RW): they are the first ones an attacker tries.

> **Break.** If you need one, stop here. When you start again, answer out loud: which port does the agent listen on? What is the difference between a Trap and an Inform? Which v3 level encrypts?

---

<a id="l47_5"></a>
## 47.5 Configuring SNMPv2c on IOS

The technician wants to try the panel in a simple way first, with v2c, and move to v3 only afterward. On a Cisco device, the SNMP agent is off until you type the first `snmp-server` command; to answer questions, it then needs at least one community or one user.

```
R1-GARAGE(config)# access-list 10 remark Who can query with SNMP
R1-GARAGE(config)# access-list 10 permit host 192.168.10.234
R1-GARAGE(config)# snmp-server community Example-Only-Lab-7 RO 10
R1-GARAGE(config)# snmp-server location Rossi's Garage, office cabinet
R1-GARAGE(config)# snmp-server contact tech@rossisgarage.example
R1-GARAGE(config)# snmp-server enable traps snmp linkdown linkup
R1-GARAGE(config)# snmp-server host 192.168.10.234 version 2c Example-Only-Lab-7
```

- ACL 10, a standard ACL like the one for NAT (L45), selects only the management server. Because it is referenced at the end of `snmp-server community`, the agent answers **only** `SRV-MGMT`, even if someone else knows the community.
- `snmp-server community Example-Only-Lab-7 RO 10`: the community, read-only, limited by ACL 10. It is an example word, not to be reused: in a real network it is a password, and you must choose it and protect it like one.
- `snmp-server location` and `snmp-server contact` fill in `sysLocation` and `sysContact`: the panel shows them next to the device.
- `snmp-server enable traps snmp linkdown linkup`: the agent will send notifications when an interface goes down or comes back up. With just `snmp-server enable traps` you turn on **all** the available notifications: there are many of them, so it is better to choose.
- `snmp-server host 192.168.10.234 version 2c Example-Only-Lab-7`: the notifications go to `SRV-MGMT`, in v2c, with that community. With no other keywords they are Traps; with `informs` after the address they become Informs.

The check:

```
R1-GARAGE# show snmp host
Notification host: 192.168.10.234       udp-port: 162   type: trap
user: Example-Only-Lab-7        security model: v2c

R1-GARAGE# show snmp location
Rossi's Garage, office cabinet
```

In `show snmp host` the destination port is **162**, and the community appears as “user”: in v2c it takes the user's place. The `show snmp` command, on the other hand, shows the counters of SNMP packets in and out, which help you see whether the manager is really polling.

<a id="q-l47-04"></a>
**Stop and try · Q-L47-04** · *find the mistake*

On `SW3-GARAGE` someone typed:

```
snmp-server community public RW
```

List three problems with this line.

<details>
<summary>Feedback</summary>

1. **`public`** is the best-known community in the world: it is the first one people try.
2. **`RW`**: anyone who knows it can also **change** values with Set, for example to shut down interfaces. For monitoring, RO is enough.
3. **No ACL**: the agent answers anyone who can reach it, not just `SRV-MGMT`.

On top of this, since it is v2c, the community travels in plaintext. The minimum fix: remove the line (`no snmp-server community public RW`) and write an RO one, with a strong community and an ACL; better still, move to v3.

</details>

---

<a id="l47_6"></a>
## 47.6 Configuring SNMPv3

The panel works, and the technician moves to v3 with the **authPriv** level. In IOS you configure v3 in three pieces: a **view** (what can be read), a **group** (with which security level and which view), and a **user** (with its passwords, inside the group).

```
R1-GARAGE(config)# snmp-server view ALL iso included
R1-GARAGE(config)# snmp-server group MGMT v3 priv read ALL access 10
R1-GARAGE(config)# snmp-server user panel MGMT v3 auth sha Example-Only-Lab-8 priv aes 128 Example-Only-Lab-9
R1-GARAGE(config)# snmp-server host 192.168.10.234 version 3 priv panel
R1-GARAGE(config)# no snmp-server host 192.168.10.234 version 2c Example-Only-Lab-7
R1-GARAGE(config)# no snmp-server community Example-Only-Lab-7
```

- `snmp-server view ALL iso included`: a view called `ALL` that includes the whole tree, starting from `iso`. You could limit it to certain branches.
- `snmp-server group MGMT v3 priv read ALL access 10`: the group `MGMT` requires the **priv** level (authPriv) and can read the view `ALL`, but only from the addresses selected by ACL 10. It has no write view: no one can use Set.
- `snmp-server user panel MGMT v3 auth sha … priv aes 128 …`: the user `panel`, in the group `MGMT`, with one password for authentication (SHA) and one for encryption (128-bit AES). Replace the two example passwords with real ones; you enter the same ones in the monitoring program.
- `snmp-server host … version 3 priv panel`: the notifications go to `SRV-MGMT` in v3, authenticated and encrypted, with the user `panel`.
- The last two lines remove v2c: leaving it on would mean leaving open the very door that v3 was meant to close.

```
R1-GARAGE# show snmp user

User name: panel
Engine ID: 80000009030000A3D1F25B60
storage-type: nonvolatile        active
Authentication Protocol: SHA
Privacy Protocol: AES128
Group-name: MGMT
```

This tells you that the user exists, is active, and uses SHA for authentication and 128-bit AES for encryption, so it is an **authPriv** user. The *Engine ID* is the agent's identity in v3; IOS works it out by itself, usually from the device's MAC address.

> **Under the hood · The user you cannot see.** Look for `snmp-server user` in `show running-config`: it is not there. In the configuration, IOS does not show SNMPv3 users with authentication, such as `panel`: it stores them separately and shows them only with `show snmp user`. (The most recent versions, starting with 17.15.3 and 17.17.1, do show them, but only if type 6 password encryption was already active on the device when you created them; users created earlier stay hidden until you configure them again.) The practical consequence: if you copy a router's configuration to another router (L48), you have to create the v3 users again by hand. Their keys, after all, are also calculated from the Engine ID, which is different on every device. Write this down in your documentation.

> **In the real world · After SNMP.** SNMP is more than thirty years old and is still everywhere, because everything speaks it, from the printer to the UPS. But the “I ask every five minutes” model shows its limits in large networks: too many devices, averages over too long a time. Modern devices can also **push** their data by themselves, continuously, to a collector: this is **telemetry**, which you will see in L75 together with NetFlow.

<a id="cg-l47-01"></a>
**Guided case · CG-L47-01** · the same on `SW1-OFFICE`

Configure `SW1-OFFICE` like `R1-GARAGE`: v3 authPriv, only `SRV-MGMT` can query it, and interface traps go to that server. Use the same ACL, the same group, and the same user (with the same example passwords).

```
SW1-OFFICE(config)# access-list 10 permit host ________
SW1-OFFICE(config)# snmp-server view ALL ________ included
SW1-OFFICE(config)# snmp-server group MGMT v3 ________ read ALL access ________
SW1-OFFICE(config)# snmp-server user panel ________ v3 auth sha Example-Only-Lab-8 priv aes 128 Example-Only-Lab-9
SW1-OFFICE(config)# snmp-server enable traps snmp ________ ________
SW1-OFFICE(config)# snmp-server host 192.168.10.234 version 3 ________ panel
```

<details>
<summary>Feedback</summary>

```
SW1-OFFICE(config)# access-list 10 permit host 192.168.10.234
SW1-OFFICE(config)# snmp-server view ALL iso included
SW1-OFFICE(config)# snmp-server group MGMT v3 priv read ALL access 10
SW1-OFFICE(config)# snmp-server user panel MGMT v3 auth sha Example-Only-Lab-8 priv aes 128 Example-Only-Lab-9
SW1-OFFICE(config)# snmp-server enable traps snmp linkdown linkup
SW1-OFFICE(config)# snmp-server host 192.168.10.234 version 3 priv panel
```

Checks: write `priv` both in the group and in the `snmp-server host` line, because the group's level is the **minimum** required and a lower one is not enough; the group name in the user line must match the one you created. The passwords are the same as on `R1-GARAGE`, but each switch will have its own Engine ID: the panel discovers it by itself on first contact.

</details>

---

<a id="l47_7"></a>
## 47.7 Risks and good practices

SNMP was born when networks were small and trusted. Used badly, it becomes one of the easiest ways in for an attacker.

<a id="t-l47-05"></a>
**Table 47.5 · T-L47-05** · the risks of SNMP and the defenses

| Risk | Why | Defense |
| --- | --- | --- |
| Community intercepted | v1 and v2c send it in plaintext | v3 with authPriv |
| Community guessed | `public`, `private`, company names | long, random communities; v3 is better |
| Unwanted changes | an RW community allows Set: shutting down interfaces and, on many devices, even copying or replacing the configuration | no RW; in v3, no write view |
| Queries from anyone | the agent answers everyone who can reach it | ACLs on communities and groups; filters on UDP port 161 (L56) |
| Use as an “amplifier” in an attack | a small GetBulk produces a large answer, and over UDP the source address can be faked | never make SNMP reachable from the Internet |
| Lost notifications | Traps are not confirmed | Informs for important events; polling as a safety net |

At the garage the technician applies all the defenses: only v3 authPriv, only read access, only from `SRV-MGMT`, and no answer to anyone who asks from the Internet. This last point needs care. The switches have private addresses and cannot be reached from outside. `R1-GARAGE`, however, has a public address **of its own**, `198.51.100.37`: a question sent to its port 161 does reach it, and the PAT from L45 does not stop it. Today the router ignores it thanks to ACL 10, which allows only `SRV-MGMT`; the technician also wants an explicit filter on the outside interface, which you will write in L56.

<a id="ct-l47-01"></a>
**Your turn · CT-L47-01** · the gray box

After the move to v3, the box for `SW3-GARAGE` on the panel is **gray** (“no SNMP response”), while a ping to it works. The other devices are green. On `SW3-GARAGE` you find:

```
SW3-GARAGE# show access-lists 10
Standard IP access list 10
    10 permit 192.168.10.243
SW3-GARAGE# show running-config | include snmp-server
snmp-server group MGMT v3 priv read ALL access 10
snmp-server view ALL iso included
snmp-server enable traps snmp linkdown linkup
snmp-server host 192.168.10.234 version 3 priv panel
SW3-GARAGE# show snmp user

User name: panel
Engine ID: 8000000903000062EC71A2C1
storage-type: nonvolatile        active
Authentication Protocol: SHA
Privacy Protocol: AES128
Group-name: MGMT
```

Find the cause and write the fix. A colleague says: “The ping gets a reply, so SNMP is fine”. Where is the mistake in that reasoning?

<details>
<summary>Solution</summary>

The user and the group are right, but **ACL 10** selects `192.168.10.243` instead of `192.168.10.234`: two digits are swapped. The group accepts questions only from the addresses selected by the ACL, so the agent ignores the panel's Gets, and the panel receives no answer.

```
SW3-GARAGE(config)# no access-list 10
SW3-GARAGE(config)# access-list 10 permit host 192.168.10.234
```

The colleague is wrong because **ping** uses ICMP: it tells you that the switch is on and reachable, not that the agent accepts questions from that manager. ACL 10 is used only in the SNMP group, so it does not affect ping. Even receiving a **Trap** would not prove that polling works: the agent sends it on its own initiative, to UDP port 162, without the panel asking for anything. The right test, after the fix, is a Get from the panel.

</details>

---

<a id="l47_8"></a>
## 47.8 Lab: querying a router

<a id="a-l47-01"></a>
**Activity · A-L47-01** · SNMPv2c and the Packet Tracer MIB Browser

Reopen `L46_syslog_ntp.pkt`, saved at the end of A-L46-01 (or the starting file: you do not need NTP and syslog for this activity). In Packet Tracer, PCs and servers have a small manager in the *Desktop* tab: the **MIB Browser**.

1. On `R1-GARAGE`: `snmp-server community Example-Only-Lab-7 RO`. The simulated router does not accept the ACL number at the end of the line, so here the community is **without** the filter from 47.5. Keep this in mind for step 6.
2. On `SRV-MGMT`, *Desktop* → **MIB Browser**. In *Advanced*: address `192.168.10.237`, port 161, read community `Example-Only-Lab-7`, version v2 (or v2c). Confirm.
3. In the tree on the left, go down to `system` and do a **Get** on `sysName` and `sysUpTime`. Write down the OIDs and the values.
4. Go down to the interface table and do a **Get** on `ifOperStatus` for `GigabitEthernet0/0/0`; then shut down that interface on the router (`shutdown`) and repeat. Do not shut down `G0/0/1`: it is the path between the router and `SRV-MGMT`. When you have finished, enable the interface again.
5. Change the community in the MIB Browser to a wrong word and repeat a Get.
6. From `PC-TEST`, *Desktop* → **MIB Browser**, repeat a Get with the **right** community. First predict: does the router answer? And what about the real `R1-GARAGE`, configured as in 47.5?

<details>
<summary>What to expect</summary>

3. `sysName` (`.1.3.6.1.2.1.1.5.0`) = `R1-GARAGE`; `sysUpTime` in hundredths of a second (or already converted to days and hours, depending on the version).
4. `ifOperStatus` is **1** (up), then **2** (down) after the `shutdown`. Packet Tracer may show the name of the value instead of the number.
5. No answer: the agent ignores wrong communities without saying anything. The MIB Browser waits and then reports a timeout.
6. The router **answers `PC-TEST` too**: anyone who knows the word can read everything, from anywhere. On a real router, with `access-list 10 permit host 192.168.10.234` and `RO 10`, the same question would get no answer. This is why you never configure a community without an ACL.

Packet Tracer supports SNMP in a simplified way. GetBulk is there, and you can try it from the MIB Browser with version v2. SNMPv3 and Trap configuration were added in version 9.2, but no simulated server **receives** Traps: for those you only have the theory in 47.3.

</details>

<a id="a-l47-02"></a>
**Activity · A-L47-02** · variation without instructions

In the same file, with no guided steps:

1. make `SW1-OFFICE` answer the MIB Browser on `SRV-MGMT` with a read-only community different from the router's; then write in your notebook how you would limit it to the server alone on a real switch;
2. with the MIB Browser, find the **ifIndex** of the port that `SRV-MGMT` is connected to, and read how many bytes have come in through that port;
3. from `SRV-MGMT`, run `ping -n 100 192.168.10.237`, repeat the reading one minute after the first one, and calculate the average speed in bit/s.

<details>
<summary>What to expect</summary>

1. On the simulated switch: `snmp-server community <another-word> RO`; in the MIB Browser, the switch's address, `192.168.10.226`, and the new community. On a real switch: an ACL with `permit host 192.168.10.234` and `snmp-server community <another-word> RO <ACL number>`.
2. By going through `ifDescr` (in the MIB Browser choose version v2 and the *Get Bulk* operation) you find the row with the port name, for example `FastEthernet0/3`: the last number of the OID is the ifIndex. With that number, read `ifInOctets`.
3. The difference between the two values, times 8, divided by the seconds that have passed. A ping sends small packets, one per second: expect just a few hundred bit/s (about 600–1000, counting any other traffic the server sends, such as the MIB Browser's own questions). The calculation is the one from ES-L47-01. If the agent does not answer for `ifInOctets` in your MIB Browser, do the calculation with `packets input, … bytes` from `show interfaces`: it is the same counter.

</details>

---

<a id="l47_9"></a>
## 47.9 Explain it in your own words

<a id="e-l47-01"></a>
**Explain it in your own words · E-L47-01** · *open answer*

Marta asks: “The technician told me the panel has two ways of finding things out. What are they, and why do we need both?” Answer in 5–7 lines, using the words question, alert, counter, and port.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- describes the **questions** the panel regularly asks the devices (polling), useful for the **counters** and the graphs;
- describes the **alert** that a device sends by itself when something happens (trap);
- explains that both are needed: the questions give the continuous picture and make up for lost alerts, the alerts give speed;
- optional: mentions the two **ports**, 161 for the questions and 162 for the alerts.

**Example:** “The panel asks questions: every five minutes it asks each device how it is doing and how much data has passed, and it uses the counters to draw the graphs. But five minutes is a long time if something breaks. So when there is trouble, the device itself sends an alert to the panel, without waiting for the question: that is what turned the body shop's line red within a second. Alerts can get lost, though, and then the next question acts as a safety net. The questions reach the devices on port 161, the alerts reach the panel on port 162.”

</details>

---

<a id="l47_r2"></a>
## Summary

- **Manager** (NMS): the central program that asks and collects. **Agent**: inside each device, it answers and sends alerts. **MIB**: the tree-shaped catalog of the device's variables. **OID**: the numeric address of a variable (`1.3.6.1.2.1.1.5.0` = `sysName`).
- **Queries** (manager → agent, **UDP 161**): Get, GetNext, GetBulk (v2c+), Set; the answer is a Response. **Notifications** (agent → manager, **UDP 162**): Trap (no confirmation), Inform (with confirmation, v2c+).
- You get the speed of an interface from two readings of a byte **counter**: difference × 8 ÷ seconds. On fast lines, use the 64-bit counters (`ifHC…`): a smaller counter soon reaches its maximum and wraps around (it starts again from zero).
- **v1/v2c:** **community** in plaintext, RO or RW. **v2c** adds GetBulk, Inform, and 64-bit counters. **v3:** users and the levels **noAuthNoPriv**, **authNoPriv**, **authPriv** (authentication and encryption).
- IOS v2c: `snmp-server community <c> RO <acl>`, `snmp-server host <ip> version 2c <c>`, `snmp-server enable traps …`. IOS v3: `snmp-server view`, `snmp-server group … v3 priv`, `snmp-server user … auth sha … priv aes 128 …`, `snmp-server host … version 3 priv <user>`. You see v3 users with `show snmp user`; normally they do not appear in the configuration.
- Risks: communities in plaintext or easy to guess, RW, an agent open to everyone, SNMP exposed to the Internet. Defenses: v3 authPriv, read-only access, ACLs, filters.

---

<a id="l47_v"></a>
## 47.10 Lesson quiz

Twelve questions; the last four review L46, L22, L45, and L26. Write down how sure you are, then check in section 47.11.

<a id="v-l47-01"></a>
### V-L47-01 · single choice

On which UDP port does the manager receive Traps and Informs?

- **A.** 161
- **B.** 514
- **C.** 162
- **D.** 123

<a id="v-l47-02"></a>
### V-L47-02 · true or false, with reasons

“A Trap is confirmed by the manager; if the confirmation does not arrive, the agent sends the Trap again.”

<a id="v-l47-03"></a>
### V-L47-03 · multiple choice (more than one correct answer)

What does SNMPv2c add compared with SNMPv1? Select all the correct answers.

- **A.** The GetBulk operation.
- **B.** Informs.
- **C.** Encryption of the community string.
- **D.** 64-bit counters.
- **E.** Users with passwords.

<a id="v-l47-04"></a>
### V-L47-04 · read an output

```
User name: monitor
Engine ID: 80000009030000B0C1D2E3F4
storage-type: nonvolatile        active
Authentication Protocol: SHA
Privacy Protocol: None
Group-name: READ-ONLY
```

What is this user's security level? What does someone see if they capture the SNMP traffic between this user and the device?

<a id="v-l47-05"></a>
### V-L47-05 · calculation

On a 100 Mbit/s interface, a 32-bit counter of outgoing bytes goes from 4,100,000,000 to 250,000,000 in five minutes. The counter was not cleared. How many bytes went out, and what is the average speed in Mbit/s (round to one decimal place)?

<a id="v-l47-06"></a>
### V-L47-06 · single choice

Which operation does a program use to list **all** the interfaces of a switch, without knowing in advance how many there are?

- **A.** Set
- **B.** Trap
- **C.** GetNext (or GetBulk)
- **D.** Inform

<a id="v-l47-07"></a>
### V-L47-07 · scenario

At a company, the read-write community string is `private`, with no ACL, and UDP port 161 on the border router can be reached from the Internet. Describe two things an attacker could do and three fixes.

<a id="v-l47-08"></a>
### V-L47-08 · matching

Match each SNMPv3 level with its description.

| Level | Description |
| --- | --- |
| 1. noAuthNoPriv | a. authentication and encryption |
| 2. authNoPriv | b. only the username, no authentication or encryption |
| 3. authPriv | c. authentication without encryption |

<a id="v-l47-09"></a>
### V-L47-09 · review L46 · single choice

Both syslog and SNMP Traps tell you when an interface goes down. Which statement is correct?

- **A.** Syslog uses UDP port 162, like Traps.
- **B.** Traps have severity levels from 0 to 7, like syslog.
- **C.** Syslog messages can be read only with an SNMP manager.
- **D.** Both are sent by the device without anyone asking for them.

<a id="v-l47-10"></a>
### V-L47-10 · review L22 · single choice

Why is UDP a good fit for SNMP?

- **A.** Because questions and answers are small, and if one gets lost you can just ask again.
- **B.** Because UDP encrypts the messages.
- **C.** Because UDP guarantees that Traps arrive.
- **D.** Because TCP cannot use ports 161 and 162.

<a id="v-l47-11"></a>
### V-L47-11 · review L45 · calculation

You want the SNMP community string to accept questions from the whole management network, `192.168.10.224/28`, instead of just the server. Write the line for standard ACL 11 and give the first and last addresses it selects.

<a id="v-l47-12"></a>
### V-L47-12 · review L26 · single choice

For a switch interface, the panel reads `ifAdminStatus` = 1 (up) and `ifOperStatus` = 2 (down). What would you see with `show interfaces` on that port?

- **A.** `administratively down, line protocol is down`
- **B.** `down, line protocol is down`
- **C.** `up, line protocol is up`
- **D.** Nothing: ports without a link do not appear

---

<a id="l47_s"></a>
## 47.11 Explained solutions

<a id="s-v-l47-01"></a>
### Solution V-L47-01

**Correct answer: C.**

- **A.** 161 is the port the **agent** listens on, for questions.
- **B.** 514 belongs to syslog.
- **C.** Correct: the manager listens on 162.
- **D.** 123 belongs to NTP.

Reread [47.3](#l47_3).

<a id="s-v-l47-02"></a>
### Solution V-L47-02

**False.** This describes an **Inform**. A Trap is sent and that is all: the agent does not know whether it arrived. Reread [47.3](#l47_3).

<a id="s-v-l47-03"></a>
### Solution V-L47-03

**Correct answers: A, B, D.**

- **A.** Correct.
- **B.** Correct.
- **C.** In v2c the community travels in plaintext, as in v1.
- **D.** Correct.
- **E.** Users were introduced with v3.

Reread [47.4](#l47_4).

<a id="s-v-l47-04"></a>
### Solution V-L47-04

**authNoPriv**: there is an authentication protocol (SHA) but no encryption (`Privacy Protocol: None`). Anyone who captures the traffic can **read the values** (names, counters, states), but cannot pretend to be `monitor` or change the messages without the agent noticing. Reread [47.4](#l47_4) and [47.6](#l47_6).

<a id="s-v-l47-05"></a>
### Solution V-L47-05

The value went down even though the counter was not cleared: the counter **wrapped around** (after 4,294,967,295 it starts again from 0), and only once: at 100 Mbit/s, at most 3,750,000,000 bytes can go out in five minutes, less than one full wrap. Bytes sent: (4,294,967,296 − 4,100,000,000) + 250,000,000 = 194,967,296 + 250,000,000 = **444,967,296** bytes. Speed: 444,967,296 × 8 ÷ 300 ≈ 11,865,795 bit/s ≈ **11.9 Mbit/s**. With a 64-bit counter the problem would not come up. Reread [ES-L47-01](#es-l47-01).

<a id="s-v-l47-06"></a>
### Solution V-L47-06

**Correct answer: C.**

- **A.** Set writes; it does not read.
- **B.** The agent sends a Trap, and the agent decides when.
- **C.** Correct: GetNext goes through the tree one variable at a time; GetBulk asks for many in one go.
- **D.** An Inform is also a notification from the agent.

Reread [47.3](#l47_3).

<a id="s-v-l47-07"></a>
### Solution V-L47-07

**What an attacker can do:** read everything the MIB exposes (interfaces, addresses, routing: a map of the network); **change** values with Set, for example to shut down interfaces or, on many devices, to copy or replace the configuration; use the router as an amplifier in an attack on others.

**Fixes** (three are enough): remove the RW community or replace it with an RO one; use SNMPv3 authPriv; limit the allowed addresses with an ACL; block UDP port 161 from outside; change communities that are easy to guess. Reread [47.7](#l47_7).

<a id="s-v-l47-08"></a>
### Solution V-L47-08

**1–b, 2–c, 3–a.**

<a id="s-v-l47-09"></a>
### Solution V-L47-09

**Correct answer: D.**

- **A.** Syslog uses 514; 162 is for SNMP notifications.
- **B.** The severity levels from 0 to 7 belong to syslog.
- **C.** You read syslog messages with a syslog server, or on the device with `show logging`.
- **D.** Correct: the device sends both kinds of message on its own initiative.

Reread [46.4 in L46](L46_syslog_ntp.md#l46_4).

<a id="s-v-l47-10"></a>
### Solution V-L47-10

**Correct answer: A.**

- **A.** Correct.
- **B.** UDP does not encrypt anything; in SNMP, encryption comes from v3, if configured.
- **C.** It is the opposite: UDP guarantees nothing, and that is why Informs exist.
- **D.** TCP has its own ports 161 and 162 too: using UDP was a choice by the designers of SNMP, not a requirement.

Reread [22.3 in L22](L22_tcp_udp.md#l22_3).

<a id="s-v-l47-11"></a>
### Solution V-L47-11

`access-list 11 permit 192.168.10.224 0.0.0.15`. A /28 has the mask `255.255.255.240`; wildcard 255 − 240 = **15**. It selects from **`192.168.10.224`** to **`192.168.10.239`**. Reread [45.5 in L45](L45_nat.md#l45_5).

<a id="s-v-l47-12"></a>
### Solution V-L47-12

**Correct answer: B.**

- **A.** *Administratively down* would match `ifAdminStatus` = 2 (down), that is, a port turned off with `shutdown`.
- **B.** Correct: the port is enabled (administrative state up) but has no link (operational state down), for example because the cable is unplugged.
- **C.** With `ifOperStatus` = 2 the port is not operational.
- **D.** `show interfaces` lists all the ports, even those without a cable.

Reread [26.3 in L26](L26_interfacce.md#l26_3).

---

<a id="l47_k"></a>
## 47.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L47-01 | Manager and agent? | The central program that asks and collects; the program in the device that answers and sends alerts |
| K-L47-02 | MIB and OID? | Tree-shaped catalog of the device's variables; numeric address of a variable |
| K-L47-03 | OID of `sysName`? | `1.3.6.1.2.1.1.5.0` |
| K-L47-04 | SNMP ports? | UDP 161 to the agent (questions); UDP 162 to the manager (Traps and Informs) |
| K-L47-05 | Trap or Inform: which one is confirmed? | The Inform |
| K-L47-06 | What does v2c add to v1? | GetBulk, Inform, 64-bit counters (the community string stays in plaintext) |
| K-L47-07 | SNMPv3 levels? | noAuthNoPriv, authNoPriv, authPriv |
| K-L47-08 | How do you limit who can query? | An ACL at the end of `snmp-server community`, or with `access` in the v3 group |
| K-L47-09 | Where do you see SNMPv3 users? | With `show snmp user`; normally not in the running-config |
| K-L47-10 | Speed from a counter? | (value 2 − value 1) × 8 ÷ seconds |

---

<a id="l47_f"></a>
## Lesson sources

- J. Case et al., *A Simple Network Management Protocol (SNMP)*, RFC 1157, 1990 (v1).
- J. Case et al., *Introduction to Community-based SNMPv2*, RFC 1901, 1996; R. Presuhn (ed.), *Version 2 of the Protocol Operations for SNMP*, RFC 3416, 2002 (GetBulk, Inform).
- D. Harrington et al., *An Architecture for Describing SNMP Management Frameworks*, RFC 3411, 2002; U. Blumenthal, B. Wijnen, *User-based Security Model (USM) for SNMPv3*, RFC 3414, 2002 (security levels, keys tied to the Engine ID); RFC 3826 (AES for USM).
- B. Wijnen, R. Presuhn, K. McCloghrie, *View-based Access Control Model (VACM) for SNMP*, RFC 3415, 2002 (the group's level is the minimum required), https://www.rfc-editor.org/rfc/rfc3415.
- K. McCloghrie, M. Rose, *MIB-II*, RFC 1213, 1991; K. McCloghrie, F. Kastenholz, *The Interfaces Group MIB*, RFC 2863, 2000 (64-bit counters).
- R. Presuhn (ed.), *Transport Mappings for SNMP*, RFC 3417, 2002 (UDP ports 161 and 162).
- Cisco, *SNMP Configuration Guide, Cisco IOS XE 17*, and *Network Management Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*: `snmp-server community`, `view`, `group`, `user`, `host`, `enable traps`; v3 users not shown in the running-config.
- Cisco Packet Tracer, online help: MIB Browser, https://tutorials.ptnetacad.net/help/default/config_PCs.htm; `snmp-server` commands, https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm; new features in 9.2, https://tutorials.ptnetacad.net/help/default/whatsNew.htm.
- Cisco, official exam topics for 200-301 v2.0: objective 5.4.

The outputs are reconstructed and shortened. Engine IDs, counters, communities, and passwords are examples.

---

[← Lesson 46 · Syslog and clocks](L46_syslog_ntp.md) · [Contents](../README.md#contents) · [Lesson 48 · Managing configurations and software →](L48_configurazioni_software.md)
