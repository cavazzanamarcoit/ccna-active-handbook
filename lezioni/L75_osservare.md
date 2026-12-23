<a id="l75"></a>
# Lesson 75 · Observing the network

*Part XI · Beyond the exam*

| | |
| --- | --- |
| **Time** | About two hours. The natural break is after section 75.4. |
| **You need** | A notebook, a calculator, and Packet Tracer for the lab in 75.8. |
| **Before this lesson** | [L47 SNMP](L47_snmp.md#l47). [L46](L46_syslog_ntp.md#l46) (syslog and NTP) and [L71](L71_qos.md#l71) (the upload queue) also help. |
| **CCNA v2.0 exam** | Beyond the exam. It starts from objective 5.4 (SNMP) and takes it further: from “how much” to “who”, and from data to alerts. |

**By the end of this lesson, you will be able to:**

1. say what a **flow** is and read **NetFlow** data;
2. configure flow collection on an IOS XE router, choosing the interfaces and the direction;
3. explain the difference between **polling** (SNMP) and **receiving** data (**telemetry**), and when you need the second;
4. choose the right tool among syslog, SNMP, NetFlow, and telemetry;
5. build a **baseline** and a dashboard that answers questions;
6. write **useful alerts**: few, clear, and each with an action.

---

<a id="l75_1"></a>
## 75.1 Today's problem: who is using the bandwidth?

Wednesday, 10:00. Nadia calls from the tire store:

> “Every morning the shop software crawls. After lunch it's back to normal. I have customers waiting.”

The shop software runs at the garage; Nadia reaches it through the tunnel over the Internet from [66.7](L66_progetto_finale.md#l66_7). You open the panel from L47 and look at the interface of `R1-GARAGE` toward the provider. The upload graph is a plateau: **19 Mbit/s** from 8:00 until almost 13:00. That is all that the shaping from L71 lets through.

Marta already has a culprit: “It's the customers in the waiting room. They watch videos all day long. Tomorrow I'm turning the Wi-Fi off.”

You stop for a moment. The videos that customers **watch** fill the download, not the upload. But that, too, is only reasoning. The panel tells you **how much** traffic goes through; it does not tell you **whose** it is. It is like a water meter: you know that a lot of water is being used, but not which faucet is open.

“Give me a day,” you say. “Let's look first.”

<a id="l75_p"></a>
### Take a guess

<a id="p-l75-01"></a>
**Take a guess · P-L75-01** · *prediction*

You want to know **which device** is filling the line. What information is enough?

- **A.** A complete copy of every packet.
- **B.** The interface counter, read every second instead of every five minutes.
- **C.** For each conversation: who, with whom, on which ports, how many bytes.
- **D.** The router's syslog messages.

<a id="p-l75-02"></a>
**Take a guess · P-L75-02** · *prediction*

The panel sends an email every time a line goes over 80%. About forty arrive every day. What happens after a month?

- **A.** The network works better, because every problem is reported and fixed in time.
- **B.** Nobody reads them anymore, and the important one gets lost among the others.
- **C.** The lines stop going over 80%.
- **D.** The mail server crashes.

You will find the answers in sections 75.2 and 75.7.

<a id="l75_r"></a>
### What you need to know already

<a id="r-l75-01"></a>
**Quick check · R-L75-01**

How does the panel work out the Mbit/s from the SNMP counters of an interface?

<details>
<summary>Feedback</summary>

It reads the byte counter twice, takes the **difference**, multiplies it by 8, and divides it by the number of seconds that have passed. The result is an **average** over that interval. Reread [47.3 in L47](L47_snmp.md#l47_3).

</details>

<a id="r-l75-02"></a>
**Quick check · R-L75-02**

Which values distinguish one TCP conversation from all the others?

<details>
<summary>Feedback</summary>

Source IP address and port, destination IP address and port, plus the protocol (TCP). Reread [22.2 in L22](L22_tcp_udp.md#l22_2).

</details>

<a id="r-l75-03"></a>
**Quick check · R-L75-03**

If you looked at the packets leaving **R1's WAN port** after PAT, could you recognize Marta's PC?

<details>
<summary>Feedback</summary>

No: after the translation, the source is `198.51.100.37` for everyone. To know who it is, you have to look **before** NAT, on the inside interfaces. Reread [45.5 in L45](L45_nat.md#l45_5).

</details>

---

<a id="l75_2"></a>
## 75.2 The flow: an itemized bill for conversations

Think of an itemized phone bill. It does not contain the words that were spoken: it contains who called whom, when, and for how long. To find out who spent so much, that is all you need.

**NetFlow** does the same for the network. The router groups packets into **flows**. A flow is a set of packets that have certain values in common, called the **keys**: usually the source and destination IP addresses, the protocol, the source and destination ports, and the input interface. For each flow, the router keeps one row with the totals: how many bytes, how many packets, when it started, and when it ended.

A flow has **one direction**. So a conversation between two devices produces **two** flows, one in each direction.

Here is the answer to **P-L75-01**: it is **C**. The data on the “bill” is enough. Copying every packet (**A**) would give you the answer, but at a high price: at 19 Mbit/s it comes to about 8.5 GB per hour, with everyone's communications inside. Reading the counter more often (**B**) gives a more detailed graph of the **same** total. Syslog messages (**D**) report events, not amounts of traffic.

<a id="t-l75-01"></a>
**Table 75.1 · T-L75-01** · how NetFlow works, piece by piece

| Piece | Where it is | What it does |
| --- | --- | --- |
| **Flow cache** | in the router | keeps one row for each flow in progress |
| **Exporter** | in the router | when a flow ends, or after a certain time, sends its row |
| **Collector** | on a server | receives the rows and stores them |
| **Analyzer** | usually on the same server | adds them up and turns them into rankings and graphs |

The rows travel in **UDP** packets. There is no required port: 2055 and 9996 are often used, and the router and the collector only have to agree. The formats you will come across are **NetFlow version 9** and **IPFIX**, the IETF standard that grew out of it.

<a id="f-l75-01"></a>
**Figure 75.1**

![The router forwards the packets of three devices to the Internet and, for each conversation, keeps a row with addresses, ports, and bytes. The rows, not the packets, are sent over UDP to the collector on SRV-MGMT, which shows a ranking: the shop server is first.](../figure/L75/F-L75-01.svg)

As the packets go by, the router updates the row for their flow. What reaches the collector is the rows, not the packets.

> **Common mistake · “NetFlow reads what I write”.** No: it records addresses, ports, and amounts, not the content. But it is **not harmless**. The fact that a certain person talks to a certain service every day, and at what time, is personal information. You collect it for a stated purpose, keep it only as long as you need it, and limit who can see it. In companies, monitoring of this kind is subject to precise rules: before turning it on, Marta asks her consultant.

<a id="q-l75-01"></a>
**Stop and try · Q-L75-01** · *single choice*

Marta's PC downloads a file from a website over a single TCP connection. How many flows does a router record if it observes **both** directions?

- **A.** Two, one for each direction.
- **B.** Just one, because there is only one connection.
- **C.** One for each packet.
- **D.** None, until the connection closes.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: requests and acknowledgments in one direction, data in the other. Source and destination are swapped, so the keys are different.
- **B.** There is one connection, but a NetFlow flow has only one direction.
- **C.** The whole point of a flow is to group packets together.
- **D.** The row is created with the first packet. The end of the connection helps decide when to export it.

</details>

---

<a id="l75_3"></a>
## 75.3 Configuring collection on `R1-GARAGE`

On IOS XE the current version is called **Flexible NetFlow**: you choose the keys and the counters. There are three pieces to write, and then you apply them.

```
R1-GARAGE(config)# flow record CONVERSATIONS
R1-GARAGE(config-flow-record)# match ipv4 source address
R1-GARAGE(config-flow-record)# match ipv4 destination address
R1-GARAGE(config-flow-record)# match ipv4 protocol
R1-GARAGE(config-flow-record)# match transport source-port
R1-GARAGE(config-flow-record)# match transport destination-port
R1-GARAGE(config-flow-record)# match interface input
R1-GARAGE(config-flow-record)# collect counter bytes long
R1-GARAGE(config-flow-record)# collect counter packets long
R1-GARAGE(config-flow-record)# collect timestamp absolute first
R1-GARAGE(config-flow-record)# collect timestamp absolute last
R1-GARAGE(config-flow-record)# exit
R1-GARAGE(config)# flow exporter TO-SRV
R1-GARAGE(config-flow-exporter)# destination 192.168.10.234
R1-GARAGE(config-flow-exporter)# source GigabitEthernet0/0/1.99
R1-GARAGE(config-flow-exporter)# transport udp 2055
R1-GARAGE(config-flow-exporter)# exit
R1-GARAGE(config)# flow monitor TOP-USERS
R1-GARAGE(config-flow-monitor)# record CONVERSATIONS
R1-GARAGE(config-flow-monitor)# exporter TO-SRV
R1-GARAGE(config-flow-monitor)# cache timeout active 60
R1-GARAGE(config-flow-monitor)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/1.10
R1-GARAGE(config-subif)# ip flow monitor TOP-USERS input
```

- **`flow record`**: which data. `match` sets the **keys**; `collect` sets what is noted for each flow: the total bytes and packets, and the time of the first and last packets. Without the two `timestamp` lines, some collectors cannot place the flow in time.
- **`flow exporter`**: where to send it. `source` sets the source address, as with syslog; the format, unless you say otherwise, is version 9.
- **`flow monitor`**: joins the two. `cache timeout active 60` makes the router send, every 60 seconds, the row of a flow that is **still in progress**. The default is 30 minutes: with a copy that lasts for hours, the ranking would always be behind.
- **`ip flow monitor … input`** applies it. The same line goes on `.20`, `.30`, `.40`, `.50`, and on `G0/0/2`, where the traffic from the body shop comes in.

**Why inbound on the inside interfaces?** For the reason you gave in R-L75-03: there, the packets still have their real addresses. On the WAN, PAT gets in the way: on the cable, all the packets seem to come from R1, and which address an outbound monitor records may depend on the model. Inbound, on the inside, there is no doubt.

There is one limitation: **everything** the router routes passes through there, including traffic between one VLAN and another. To know who is filling the Internet line, in the collector you keep only the destinations **outside** the private networks. And what about the Rossi Tires traffic? Nadia is at the other end of the tunnel: the replies that the shop server sends her show up here, with destination `192.168.30.x`, and they take up upload bandwidth too.

Two more details: `R2-GARAGE` can become the gateway at any moment, so it needs the same configuration; and IPv6 flows need their own record and monitor, built the same way but with `match ipv6 …`.

<a id="q-l75-02"></a>
**Stop and try · Q-L75-02** · *single choice*

A colleague uses Wireshark to capture the packets **on the cable** between `R1-GARAGE` and the provider. In the ones going to the Internet, there is only one source, `198.51.100.37`. Why?

- **A.** The NetFlow exporter has replaced the addresses with its own.
- **B.** Wireshark hides private addresses.
- **C.** `collect counter bytes long` is missing from the record.
- **D.** On that cable, PAT has already translated the addresses.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The exporter sends the flow rows; it does not touch the packets passing through.
- **B.** It hides nothing: it shows what travels on the cable.
- **C.** That command makes the router count bytes; it does not change the sources.
- **D.** Correct: this is why you apply NetFlow inbound on the inside interfaces, before the translation.

</details>

---

<a id="l75_4"></a>
## 75.4 The culprit

The next day, at 10:30, you look at the router's cache:

```
R1-GARAGE# show flow monitor TOP-USERS cache sort highest counter bytes long top 5
```

(`sort … top 5` sorts the list and cuts it short. If your version does not accept it, use `show flow monitor TOP-USERS cache` and look for the largest numbers yourself.) The real output lists one flow at a time, one field per line. Rewritten as a table, and shortened, it says this:

| Source | Destination | Dest. port | Input | Bytes |
| --- | --- | --- | --- | --- |
| `192.168.10.170` | `203.0.113.140` | 443 | Gi0/0/1.10 | 12,755,000 |
| `192.168.10.170` | `203.0.113.140` | 443 | Gi0/0/1.10 | 12,748,600 |
| `192.168.10.170` | `203.0.113.140` | 443 | Gi0/0/1.10 | 12,741,200 |
| `192.168.10.170` | `203.0.113.140` | 443 | Gi0/0/1.10 | 12,698,400 |
| `192.168.10.130` | `203.0.113.75` | 443 | Gi0/0/2 | 10,902,300 |

Four rows have the same source and the same destination: they are different connections, opened in parallel, each with its own source port (left out here). The cache shows **flows**, one by one, and only those of the last minute. To know how much each **device** has sent in total, you need the sum, and the collector does that.

Here it is: traffic to the outside, from 10:20 to 10:30, added up by source.

<a id="t-l75-02"></a>
**Table 75.2 · T-L75-02** · ten minutes of upload

| Who | Bytes in 10 minutes | Average speed | Share |
| --- | --- | --- | --- |
| `192.168.10.170`, shop server → `203.0.113.140` | 1,020 MB | 13.6 Mbit/s | 71.6% |
| `192.168.10.130`, Luca's PC | 217.5 MB | 2.9 Mbit/s | 15.3% |
| VLAN 40, all the customers | 67.5 MB | 0.9 Mbit/s | 4.7% |
| shop server → tire store (`192.168.30.0/24`) | 60 MB | 0.8 Mbit/s | 4.2% |
| everyone else | 60 MB | 0.8 Mbit/s | 4.2% |
| **Total** | **1,425 MB** | **19.0 Mbit/s** | **100%** |

<a id="es-l75-01"></a>
**Worked example · ES-L75-01** · from bytes to the answer

**Question:** the shop server sent 1,020 MB in ten minutes. At what speed? And how long will it take if it has to send 30 GB?

1. In bits: 1,020 MB × 8 = 8,160 Mbit.
2. Per second: 8,160 ÷ 600 = **13.6 Mbit/s**.
3. 30 GB × 8 = 240,000 Mbit; 240,000 ÷ 13.6 ≈ 17,650 s, or about **4 hours and 54 minutes**.
4. If it starts at 8:00, it finishes at about **12:54**. That is the shape of the graph: a plateau from 8:00 until almost 13:00, and “after lunch it's back to normal”.

**The reasoning in brief:** a hypothesis is good when it **also** explains the timing, not just the amount.

30 GB, at 8 in the morning, to a backup service. Does that sound familiar? Leaf through your notebook back to Lesson 6: it is **the same backup** as in the case in [6.6 in L06](L06_velocita_e_misure.md#l06_6). You had it moved to the evening. You call the company that supplies the backup program: ten days ago, an update restored the factory settings, including the start time. Eight in the morning.

Together you set the time back to 20:00. The next day the morning upload stays between 4 and 6 Mbit/s, and Nadia sends a one-word message: “Flying!”

The customers in the waiting room accounted for 4.7%. The Wi-Fi stays on. Marta laughs: “And I was about to take the customers' videos away!”

> **In the real world · Why QoS was not enough.** In L71, voice has priority, and in fact nobody complained about the phones. Nadia's shop software traffic, on the other hand, is in the default class, along with the backup, which opened many connections in parallel and so took many of the shares in that class. QoS puts traffic in order; it does not tell you whether that traffic **should have been there**.

> **Break.** If you need one, stop here. When you start again, answer these: what does the row for a flow contain? Why do you apply the monitor inbound on the inside interfaces?

---

<a id="l75_5"></a>
## 75.5 Asking or receiving: telemetry

SNMP works by asking questions: every five minutes the panel asks and the router answers ([47.3](L47_snmp.md#l47_3)). For the garage, that is just fine. With three hundred devices and thousands of interfaces, constant asking becomes a burden, so you ask less often, and whatever happens between one question and the next disappears.

Let's do the math. Over five minutes, the line runs at 19 Mbit/s for **one** minute and at 4 for the other four. The average is (19 + 4 × 4) ÷ 5 = **7 Mbit/s**. On the graph, it is a quiet morning. Anyone who was on the phone during that minute would not agree.

**Telemetry** (*streaming telemetry*) turns the relationship around: you subscribe **just once** to the data you are interested in, and from then on it is the device that **pushes** it to the collector. The collector can request the subscription, or you can write it yourself in the device's configuration.

<a id="t-l75-03"></a>
**Table 75.3 · T-L75-03** · polling and receiving

| | SNMP polling | Telemetry |
| --- | --- | --- |
| Who starts | the manager, in every round | the device, after the subscription |
| Typical interval | minutes | seconds, or **at every change** |
| How the data is described | MIB and OID | **YANG** models ([74.8](L74_python_api.md#l74_8)) |
| Transport | UDP | usually TCP connections, often gRPC, and can be encrypted |
| What it takes | almost every device speaks it | recent devices and a suitable collector |

The data can be sent **periodically** (a counter every 10 seconds) or **on change** (the state of an interface, sent only when it changes). The second way does not suit counters, which change with every packet.

On IOS XE, a subscription configured on the device looks like this:

```
R1-GARAGE(config)# netconf-yang
R1-GARAGE(config)# telemetry ietf subscription 101
R1-GARAGE(config-mdt-subs)# encoding encode-kvgpb
R1-GARAGE(config-mdt-subs)# filter xpath /interfaces-ios-xe-oper:interfaces/interface/statistics
R1-GARAGE(config-mdt-subs)# stream yang-push
R1-GARAGE(config-mdt-subs)# update-policy periodic 1000
R1-GARAGE(config-mdt-subs)# receiver ip address 192.168.10.234 57000 protocol grpc-tcp
```

Do not learn it by heart. Read the three lines that matter: **what** (`filter xpath`: the interface statistics), **how often** (`update-policy`), and **to whom** (`receiver`). The interval is in **hundredths of a second**: 1000 means ten seconds. This is the most common trap with this command.

`grpc-tcp` sends the data **in plaintext**. Here the whole path is inside the management VLAN; elsewhere, use the version with TLS.

**Does the garage need it?** Not for now, and saying so is part of the job. Four switches, four routers, and a panel that works. Shortening the SNMP round to one minute on the WAN alone costs nothing and solves almost everything. For Valli Supermarkets, with hundreds of switches, the answer is different.

<a id="q-l75-03"></a>
**Stop and try · Q-L75-03** · *single choice*

You want one sample every 30 seconds. What value do you write in `update-policy periodic`?

- **A.** `30`
- **B.** `3000`
- **C.** `300`
- **D.** `30000`

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** That would be 0.3 seconds: below the minimum allowed, which is 100 (one second).
- **B.** Correct: 30 seconds × 100 hundredths = 3000.
- **C.** That is 3 seconds.
- **D.** That is 300 seconds: five minutes. It would be right if the unit were the millisecond, but it is not.

</details>

---

<a id="l75_6"></a>
## 75.6 Which tool for which question

You now have four sources. None of them replaces the others.

<a id="t-l75-04"></a>
**Table 75.4 · T-L75-04** · the four sources

| Source | Answers | Does not tell you |
| --- | --- | --- |
| **Syslog** (L46) | what happened, and when? | how much traffic there was |
| **SNMP** (L47) | how much? is it healthy? | whose traffic it is |
| **NetFlow** | who, with whom, how much? | whether an interface has errors; the content |
| **Telemetry** | the same things as SNMP and more, more often | anything by itself: someone has to read it |

Together they tell a story, on one condition: the clocks must agree. Without NTP ([46.6](L46_syslog_ntp.md#l46_6)) you cannot connect the 10:20 peak with the 10:21 message.

<a id="cg-l75-01"></a>
**Guided case · CG-L75-01** · the body shop too

You want the flows from `R-BODYSHOP`. You configure a record, an exporter toward `192.168.10.234` on UDP port 2055, and a monitor. On the router, the cache fills up; at the collector, **nothing** arrives. Complete the text.

1. The export packets leave from `192.168.10.242` and enter R1, where entry 7 of `BODYSHOP-IN` permits them ([L65](L65_troubleshooting.md#ct-l65-03)). Then they go out of subinterface **____** toward `SRV-MGMT`.
2. There, since [L73](L73_sicurezza_avanzata.md#es-l73-01), the ACL **____** has been applied outbound. Its entries for the body shop cover syslog, Traps, SNMP responses, TACACS+, and SSH. The entry for port 2055 **____**.
3. They are dropped by entry **____**, which has the `log` option, so the drops have left a trace.
4. The fix, on R1 and R2: `95 permit udp 192.168.10.240 0.0.0.7 host 192.168.10.234 eq ____`.
5. Why did the flows from **R1** arrive anyway? Because an outbound ACL does not check packets **____**.

<details>
<summary>Feedback</summary>

1. **`G0/0/1.99`**. 2. **`PROTECT-MGMT`**; the entry **is missing**. 3. **200**, `deny ip any 192.168.10.224 0.0.0.15 log`. 4. **`2055`**. 5. **generated by the router itself**.

For `R-TIRES` you would need two things: a similar entry, with source `192.168.30.128 0.0.0.31`, and the `output-features` command in its `flow exporter`. This is because its data has to enter an IPsec tunnel that starts on that same router: without the command, the exported data does not go through the tunnel. `R-BODYSHOP` needs the same command when its traffic uses the backup tunnel.

Two lessons. Opening a new service also means reviewing the rules it has to pass through. And UDP does not complain: if the data does not arrive, the sender does not know. An empty panel is not proof that there is no traffic.

</details>

---

<a id="l75_7"></a>
## 75.7 From data to a useful alert

Collecting is easy. The hard part is getting someone to **look** at the right thing at the right time.

**The baseline.** Is “19 Mbit/s of upload” a problem? It depends: at ten in the morning, yes; at nine in the evening, it is the backup. To recognize what is abnormal, you have to know what is normal: a few weeks of data, broken down by hour and by day. It is the question every good technician asks: “**compared with what?**”

**The dashboard.** A good dashboard answers a question; it does not show everything that can be measured. The garage's dashboard has four boxes:

1. are the sites reachable? (garage, body shop, tire store: green or red);
2. the lines: today's upload and download, with the baseline in gray behind them;
3. who is using the bandwidth: the top five of the last hour;
4. what has changed: the latest important syslog messages and the latest changes.

<a id="f-l75-02"></a>
**Figure 75.2**

![Graph of the upload over 24 hours. It is usually between 4 and 6 megabits per second during the day and 19 from 20:00 to 23:30. On the abnormal day it is at 19 from 8:00 to 12:54. The daytime threshold of 15 is exceeded at 8:00 and the alert goes off at 8:15. In the evening, the expected backup traffic is missing.](../figure/L75/F-L75-02.svg)

The garage's upload on one of the days when the backup ran at the wrong time, compared with the baseline. The same value, 19 Mbit/s, is normal in the evening and abnormal in the morning.

Look at the evening in the figure: where the baseline rises, the traffic **is not there**. An **absence** is a signal too. A backup that does not start is more serious than a full line, and no threshold of the “more than this much” kind will notice it. You need a separate check, at a set time: you will find it in Table 75.5.

**The alert.** Here is the answer to **P-L75-02**: it is **B**. Forty messages a day, almost all with no consequences, teach people to **ignore** the messages. This is called *alert fatigue*. Reporting more does not make the network better (**A**), nor does it change the traffic (**C**); the mail server (**D**) survives just fine: it is people's attention that gives out.

Before you turn on an alert, answer four questions:

1. **Who** receives it?
2. **What do they have to do**, right now? If the answer is “nothing”, it is not an alert: it is an entry on the panel.
3. **How long must** the condition last before the alert goes out?
4. What must it **say**, so that the person can start without looking anywhere else?

<a id="t-l75-05"></a>
**Table 75.5 · T-L75-05** · before and after

| Before | After |
| --- | --- |
| “G0/0/0 over 80%”, in every round | “Upload over 15 Mbit/s for 15 minutes, during working hours (8–19). Usually 4–6. Top device: `192.168.10.170`, 72%. Look at box 3.” |
| an email for every interface that changes state | a notification only for the **important** ports: lines, trunks, servers, access points |
| nothing | “The 20:00 backup is not reported as completed by 2:00” |
| thirty messages when the tire store's line goes down | **one**: “Tire store unreachable”; the devices behind it stay quiet |

**Threshold plus duration** is the basic recipe. Nobody cares about a thirty-second peak; fifteen minutes is another matter. And when the condition ends, send a **back to normal** message. If an alert has gone off three times and three times nobody has done anything, fix it or turn it off.

<a id="q-l75-04"></a>
**Stop and try · Q-L75-04** · *multiple choice (more than one correct answer)*

Which of these deserve an **immediate** notification to a person? Select all the correct answers.

- **A.** The garage's second Internet line has gone down; the first one still works.
- **B.** The PC on someone's desk was turned off at 18:05.
- **C.** `SRV-MGMT` has received no logs from any device for 20 minutes.
- **D.** The router's CPU went up to 60% for ten seconds.
- **E.** The tire store has been unreachable for 5 minutes, during opening hours.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct: nobody notices, but the garage now has **no backup line**. Faults hidden by redundancy are exactly the ones an alert must reveal.
- **B.** It is the end of the day.
- **C.** Correct: total silence tells you that the monitoring itself is broken. Until it is repaired, you are in the dark.
- **D.** Short and with no consequences: the graph is enough.
- **E.** Correct: people cannot work, and there is something to do right away.

</details>

<a id="ct-l75-01"></a>
**Your turn · CT-L75-01** · the public swimming pool

*(An invented case.)* A swimming pool has a 50/10 Mbit/s line, an SNMP panel with a five-minute round, and 60 alerts a day, all ignored. Every Saturday at 15:00 the turnstiles, which query a server on the Internet, freeze for a few minutes. The upload graph shows 6 Mbit/s at 15:00: “the line is free”, says the manager.

1. Why can the graph be misleading?
2. Which tool do you add, and what question do you ask it?
3. You discover that at exactly 15:00 the cameras send their recordings to an external service, for two minutes. Write **one** useful alert, with the four answers.

<details>
<summary>Solution</summary>

1. It is an **average** over five minutes. Two minutes at 10 Mbit/s and three at 3.3 give an average of about 6: (20 + 10) ÷ 5. During those two minutes the line is full.
2. **NetFlow**: who sent the most to the outside between 15:00 and 15:05 on Saturday? And a more frequent SNMP round, at least on the Internet line.
3. First you remove the cause: move the upload to the night, or limit its speed. Then, for example: “Upload over 8 Mbit/s for 1 minute, during opening hours” (with measurements every 20–30 seconds, otherwise you cannot see one minute). It goes to the person who runs the facility; they have to open the ranking and stop the device at the top of the list; the message contains the usual value and the top device. And the 60 old alerts become fewer: the ones without an action turn into boxes on the panel.

</details>

---

<a id="l75_8"></a>
## 75.8 Lab: flows in Packet Tracer

In Packet Tracer, not all models support Flexible NetFlow, and none supports telemetry. On some routers, however, it offers the **classic** form of NetFlow and a small collector. The concepts are the same; the commands are not.

<a id="a-l75-01"></a>
**Activity · A-L75-01** · the ranking of who talks the most

Use `L75_netflow.pkt`, or build this: a **2811** router `R-LAB`; on Fa0/0 (`192.168.10.161/27`) a switch with `PC-OFFICE` `.175`, `SHOPAPP` (Server-PT) `.170`, and `SRV-MGMT` (Server-PT) `.180` *(only for the lab: this way one network is enough)*; on Fa0/1 (`203.0.113.1/24`) a Server-PT `BACKUP` `203.0.113.140`, with HTTP and FTP turned on. Set the gateway on every host.

1. Configure the router:

```
R-LAB(config)# interface FastEthernet0/0
R-LAB(config-if)# ip flow ingress
R-LAB(config-if)# exit
R-LAB(config)# ip flow-export destination 192.168.10.180 9996
R-LAB(config)# ip flow-export version 9
```

2. On `SRV-MGMT`, in the *Desktop* tab, open **Netflow Collector** and turn the service on.
3. From `PC-OFFICE`, open the web page of `203.0.113.140`; from `SHOPAPP`, ping the same address and do an FTP transfer from the *Command Prompt* (`ftp 203.0.113.140`, username `cisco`, password `cisco`, then `put` with a file listed by `dir`).
4. Look at `show ip cache flow` on the router, then at the collector.

<details>
<summary>What to expect</summary>

`show ip cache flow` lists the interface, addresses, protocol, and ports of the flows. In the classic form, the protocol and ports are in **hexadecimal** (L05): `06` is TCP, `11` is UDP (17), and `01` is ICMP; port `0050` is 80, and `0015` is 21. In the collector, after a few minutes, the same conversations appear as a list or a graph: they appear when the flows expire, not right away.

You see **only** one direction, the one from the inside: `ip flow ingress` is on Fa0/0. For the replies, you would have to put it on Fa0/1 too.

The menus, models, and commands available change between versions of Packet Tracer. If your router rejects `ip flow ingress`, try another model from the 2800 or 2900 series.

</details>

<a id="a-l75-02"></a>
**Activity · A-L75-02** · a version without instructions: your own baseline

On **your** home network, without installing anything: for three days, at three set times, measure the upload and download speed and the time of a ping to the router and to a website. Write down the values. Then write **one** alert that would make sense for your home, with the four answers from 75.7.

<details>
<summary>What to expect</summary>

With nine measurements you start to see a pattern: often, in the evening, the line is slower or the ping to the website goes up, while the ping to the router stays low (in that case, the slowdown is somewhere beyond your home). If Wi-Fi is involved, repeat one measurement with a cable.

A reasonable alert: “The router has had no Internet connection for 10 minutes; I check the lights, restart it **once**, then call the provider”. A useless one: “the ping went over 40 ms”. Who would you tell, and what would they do about it?

</details>

---

<a id="l75_9"></a>
## 75.9 Explain it in your own words

<a id="e-l75-01"></a>
**Explain it in your own words · E-L75-01** · *open answer*

Nadia asks: “You already had the panel. Why couldn't you see that it was the backup?” Answer in 6–8 lines. Use: how much, who, baseline, alert.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that the panel measured **how much**, not **who**;
- explains in simple words what flows add;
- admits that the comparison with the **baseline** was missing, and so was an **alert**;
- says what has changed, so that next time you find out before she does.

**Example:** “The panel was like a water meter: it told us how much was going through, not which faucet was open. Now the router also keeps a list of who talks to whom and how much they send, without reading what they say. In ten minutes we saw that it was the backup. But it's our fault too: the line had been full every morning for ten days and nobody was comparing the graph with the usual one. Now we have the baseline, and if the line stays full for a quarter of an hour in the morning, we get an alert with the name of the device at the top of the list. Next time, we'll call you.”

</details>

---

<a id="l75_r2"></a>
## Summary

- **Flow:** packets with the same keys (addresses, protocol, ports, interface). It has **one** direction. No content, but the data is still sensitive.
- **NetFlow:** cache in the router → exporter (UDP) → collector. Flexible NetFlow: `record`, `exporter`, `monitor`, then the interface.
- You observe **before NAT**, on the inside interfaces. Watch the timeout for long flows.
- **Telemetry:** the device pushes the data, described with YANG, periodically or on change. Useful when you need frequent data from many devices.
- **Averages:** a short peak disappears in a long interval.
- **Syslog** what happened, **SNMP** how much, **NetFlow** who. With clocks that agree.
- **Baseline:** “compared with what?” An **absence** is a signal too.
- **Useful alert:** who receives it, what they have to do, threshold **plus duration**, and text that is enough to get started.

---

<a id="l75_v"></a>
## 75.10 Lesson quiz

Eleven questions; the last four review L47, L46, L06, and L71. Note how sure you are, then check in section 75.11.

<a id="v-l75-01"></a>
### V-L75-01 · single choice

Which question can NetFlow answer, but the SNMP counters of an interface cannot?

- **A.** How many Mbit/s are going through right now?
- **B.** Does the interface have errors?
- **C.** Who sent the most data?
- **D.** How long has the router been on?

<a id="v-l75-02"></a>
### V-L75-02 · calculation

A device is reported to have sent 450 MB in 5 minutes. What is its average speed? What share of a 20 Mbit/s upload does it take up?

<a id="v-l75-03"></a>
### V-L75-03 · matching

| Command | What it defines |
| --- | --- |
| 1. `flow record` | a. where to send, and from which address |
| 2. `flow exporter` | b. the pieces joined together, to be applied to an interface |
| 3. `flow monitor` | c. keys and counters |

<a id="v-l75-04"></a>
### V-L75-04 · single choice

A file copy lasts two hours. With the active timeout left at 30 minutes, what does the collector see?

- **A.** Nothing until the copy ends.
- **B.** One partial row every 30 minutes.
- **C.** One row for each packet.
- **D.** Only the first 30 minutes, then nothing more.

<a id="v-l75-05"></a>
### V-L75-05 · true or false, with reasons

“NetFlow does not record content, so you can turn it on without worrying about privacy.”

<a id="v-l75-06"></a>
### V-L75-06 · find the mistake

A company has this alert: “Internet interface over 50%: email to the whole office, every five minutes, for as long as it lasts”. Find three flaws and rewrite it.

<a id="v-l75-07"></a>
### V-L75-07 · single choice

Which situation best justifies telemetry instead of SNMP polling?

- **A.** An office with one switch and one router.
- **B.** A printer whose toner level you want to know once a day.
- **C.** A router that can speak only SNMP.
- **D.** Hundreds of recent devices that must provide data every few seconds.

<a id="v-l75-08"></a>
### V-L75-08 · review L47 · single choice

An interface goes down. Which message lets the manager know at once, with a **confirmation** of receipt?

- **A.** Inform
- **B.** Trap
- **C.** GetBulk
- **D.** Set

<a id="v-l75-09"></a>
### V-L75-09 · review L46 · single choice

The peak on the graph is at 10:20. The syslog message that might explain it is from 8:47, on a switch that does not use NTP. What do you conclude?

- **A.** The message is unrelated: the times are different.
- **B.** The message is the cause: it took an hour and a half to arrive.
- **C.** The graph is wrong.
- **D.** Nothing yet: first you check the switch's clock.

<a id="v-l75-10"></a>
### V-L75-10 · review L06 · calculation

With the whole evening upload free, at 19 Mbit/s, how long does the 30 GB backup take? If it starts at 20:00, does it finish before midnight?

<a id="v-l75-11"></a>
### V-L75-11 · review L71 · single choice

During the morning backup, phone calls were perfect and Nadia's shop software was extremely slow. Why?

- **A.** Phone calls use the second line, the one from provider B.
- **B.** The shop software uses UDP and voice uses TCP.
- **C.** Voice had priority; the shop software did not.
- **D.** Shaping slows down only the tire store's traffic.

---

<a id="l75_s"></a>
## 75.11 Explained solutions

<a id="s-v-l75-01"></a>
### Solution V-L75-01

**Correct answer: C.**

- **A.** That is exactly what SNMP counters are for.
- **B.** Errors are interface counters too.
- **C.** Correct: you need the addresses, and only the flow has them.
- **D.** That is a classic SNMP variable.

Reread [75.6](#l75_6).

<a id="s-v-l75-02"></a>
### Solution V-L75-02

450 MB × 8 = 3,600 Mbit; 3,600 ÷ 300 s = **12 Mbit/s**. Out of 20 Mbit/s, that is **60%**. Reread [75.4](#l75_4).

<a id="s-v-l75-03"></a>
### Solution V-L75-03

**1–c, 2–a, 3–b.** Reread [75.3](#l75_3).

<a id="s-v-l75-04"></a>
### Solution V-L75-04

**Correct answer: B.**

- **A.** The whole purpose of the active timeout is not to wait for the end.
- **B.** Correct, so the data arrives late: to see it almost live, you lower the timeout, for example to 60 seconds.
- **C.** A flow groups packets together.
- **D.** After each partial row, the count starts again.

Reread [75.3](#l75_3).

<a id="s-v-l75-05"></a>
### Solution V-L75-05

**False.** Who talks to whom, when, and how much is already information about people. You need a stated purpose, a time limit for keeping the data, few people who can read it, and the opinion of whoever looks after the company's legal obligations. Reread [75.2](#l75_2).

<a id="s-v-l75-06"></a>
### Solution V-L75-06

Flaws: the **threshold** is low and is not compared with the usual value; there is no **duration**; it repeats every five minutes; it goes to people who **cannot do anything about it**; it does not say what to do. (Three are enough.) One way to rewrite it: “Internet line over 90% for 15 minutes during working hours (usually 35%). Top device: … Open the ranking and check whether this traffic is expected”. To **one** person, only once, with a back to normal message. Reread [75.7](#l75_7).

<a id="s-v-l75-07"></a>
### Solution V-L75-07

**Correct answer: D.**

- **A.** A few SNMP queries are enough.
- **B.** A value that changes over weeks does not need readings every few seconds.
- **C.** If the router does not support telemetry, the question is closed.
- **D.** Correct: many devices, frequent data, suitable models.

Reread [75.5](#l75_5).

<a id="s-v-l75-08"></a>
### Solution V-L75-08

**Correct answer: A.**

- **A.** Correct: the manager confirms, and without a confirmation the agent sends it again.
- **B.** It is sent at once, but nobody confirms it.
- **C.** It is a question from the manager, not an alert.
- **D.** It writes a value.

Reread [47.3 in L47](L47_snmp.md#l47_3).

<a id="s-v-l75-09"></a>
### Solution V-L75-09

**Correct answer: D.**

- **A.** This is true only if the clocks are right.
- **B.** A syslog message does not travel for an hour and a half.
- **C.** You have no evidence against the graph.
- **D.** Correct: without NTP, the clock can be wrong by a lot. Compare the switch's time with the real time and correct the timestamps accordingly. Then configure NTP.

Reread [46.5 in L46](L46_syslog_ntp.md#l46_5).

<a id="s-v-l75-10"></a>
### Solution V-L75-10

30 GB × 8 = 240,000 Mbit; 240,000 ÷ 19 ≈ 12,632 s ≈ **3 hours and 31 minutes**. Starting at 20:00, it finishes at about **23:31**: yes, if nothing else is using the line. The alert “not completed by 2:00” leaves a good margin. Reread [6.6 in L06](L06_velocita_e_misure.md#l06_6).

<a id="s-v-l75-11"></a>
### Solution V-L75-11

**Correct answer: C.**

- **A.** The second line is a backup.
- **B.** It is the other way around: voice travels over UDP, the shop software over TCP.
- **C.** Correct: voice has a priority queue, while the shop software was sharing the default class with the backup. QoS protected what you had told it to protect, and nothing else.
- **D.** Shaping affects all the traffic going out to the Internet.

Reread [71.8 in L71](L71_qos.md#l71_8).

---

<a id="l75_k"></a>
## 75.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L75-01 | What is a flow? | Packets with the same keys (addresses, protocol, ports, interface), in one direction |
| K-L75-02 | What does a NetFlow record not contain? | The content of the communication |
| K-L75-03 | The three building blocks of Flexible NetFlow? | `record` (what), `exporter` (where), `monitor` (joins them) |
| K-L75-04 | Where do you observe, if there is NAT? | Inbound on the inside interfaces, before the translation |
| K-L75-05 | SNMP and telemetry: who starts? | With SNMP, the manager asks; with telemetry, the device pushes |
| K-L75-06 | `update-policy periodic 1000`: how often? | Every 10 seconds: the unit is a hundredth of a second |
| K-L75-07 | Why is an average over a long interval misleading? | It hides short peaks |
| K-L75-08 | What is the baseline? | Normal behavior, by hour and by day, to compare with |
| K-L75-09 | The four questions before you create an alert? | Who receives it, what they have to do, how long the condition must last, what it says |

---

<a id="l75_f"></a>
## Lesson sources

- B. Claise (ed.), *Cisco Systems NetFlow Services Export Version 9*, RFC 3954, 2004; B. Claise, B. Trammell, P. Aitken, *IPFIX Protocol*, RFC 7011, 2013.
- Cisco, *Network Services Configuration Guide, Cisco IOS XE 17.x*, “Flexible Netflow Overview”, and *Flexible NetFlow Configuration Guide*, IOS XE 3SE, “Top N Talkers Support” (record, exporter, monitor, default active timeout of 1800 seconds, `output-features` to export into an IPsec tunnel, sorting the cache); document 226065, *Troubleshoot Netflow on IOS XE* (form of the record with `collect timestamp absolute`) (consulted in summary on December 20 and 22, 2026; the form of `sort … top` depends on the version).
- Cisco, *Programmability Configuration Guide, IOS XE 17.12*, “Model-Driven Telemetry” (subscriptions, interval in hundredths of a second, receivers) (consulted in summary on December 20, 2026).
- Cisco, *Configuring and Troubleshooting NetFlow for Cisco Stealthwatch* (a collector that requires the start and end times of the flow): <https://www.cisco.com/c/dam/en/us/td/docs/security/stealthwatch/netflow/config-trouble-netflow-stealth.pdf>.
- A. Clemm, E. Voit, *Subscription to YANG Notifications for Datastore Updates*, RFC 8641, 2019, section 3.10 (counters and *on-change* updates): <https://www.rfc-editor.org/rfc/rfc8641>.
- Cisco Networking Academy, Packet Tracer 9.2 online help, list of commands for the 2800 series (`ip flow ingress`, `ip flow-export`, `show ip cache flow`): <https://tutorials.ptnetacad.net/help/default/commandReference/2800_12.4.html>. In other versions, the commands and the *Netflow Collector* application need to be checked.

The outputs and traffic volumes are reconstructed; the calculations were checked with Python. The public swimming pool and the backup service at `203.0.113.140` are invented.

---

[← Lesson 74 · Automation with Python and APIs](L74_python_api.md) · [Contents](../README.md#contents) · [Lesson 76 · The job →](L76_mestiere.md)
