<a id="l65"></a>
# Lesson 65 · Troubleshooting method and packet captures

*Part X · Putting it all together*

| | |
| --- | --- |
| **Time** | About three hours, best split into three sessions: 65.1–65.5 (the method and the first tools), 65.6 (captures), then from 65.7 to the end (the six faults). |
| **You need** | Paper and pencil, the garage's VLAN table, Packet Tracer. Wireshark is recommended for A-L65-03. |
| **Before this lesson** | [L21 ICMP, ping, and traceroute](L21_icmp_ping_traceroute.md), [L26 Interfaces](L26_interfacce.md), and [L46 Syslog and NTP](L46_syslog_ntp.md). The six faults draw on the whole book: each solution tells you where to reread. |
| **CCNA v2.0 exam** | 2.4 (Layer 2 and Layer 3 problems with `show` commands, logs, ping, extended ping, traceroute, and captures), 1.1 (interfaces and cables), 1.6 (client connectivity on Windows, macOS, and Linux). |

**By the end of this lesson, you will be able to:**

1. follow a seven-step **method**, from the symptom to the documentation;
2. choose between **bottom-up**, **top-down**, **divide and conquer**, and **comparison**;
3. match each **layer** to the `show` commands that query it, and read the log alongside the `show` output;
4. use **extended ping** and `traceroute` to tell the outbound path from the return path;
5. get a **packet capture**, filter it, and read it;
6. solve **six complete faults**, with less and less help.

---

<a id="l65_1"></a>
## 65.1 Today's problem: the technician is on vacation

Friday, January 14, 2028, closing time. The technician puts a new notebook on the counter. On the cover is one word: *Faults*.

> “Next week I'll be in the mountains, and there's no phone signal where I'm going. The network is yours.”

Marta looks at the technician, then at you. “And if something stops working?”

> “Something always stops working. Good technicians don't guess: they get organized so that they **don't need to**.”

The technician opens the notebook at the first page. There is an empty table, the same one on every page: symptom, who is affected, evidence, cause, fix, verification, how to prevent it. “One page per fault. I'll read it when I get back.”

In this lesson you learn the method and the last two tools missing from your toolbox: extended ping and packet capture. Then comes the week: six faults, from Monday to Friday. In the first one, I walk you through every step. In the last one, you are on your own.

<a id="l65_p"></a>
### Take a guess

<a id="p-l65-01"></a>
**Take a guess · P-L65-01** · *prediction*

Giorgio calls you: “The shop software isn't working.” What is the first thing to do?

- **A.** Restart the storeroom switch: it solves most problems.
- **B.** Look at the router's configuration, line by line.
- **C.** Replace the cable on his PC.
- **D.** Ask questions: what exactly is not working, for whom, since when, what has changed.

<a id="p-l65-02"></a>
**Take a guess · P-L65-02** · *prediction*

In a capture you see a PC send a SYN to a server, port 443, and immediately receive a segment with **RST**. What do you conclude?

- **A.** A firewall is silently dropping the PC's packets.
- **B.** The server is reachable, but nothing is listening on that port, or something is actively refusing.
- **C.** The PC's cable is faulty.
- **D.** DNS returned an address that does not exist.

The answers will come in sections 65.2 and 65.6.

<a id="l65_r"></a>
### What you need to know already

<a id="r-l65-01"></a>
**Quick check · R-L65-01**

From a Cisco router, `ping` shows `.!!!!`. Is there a fault?

<details>
<summary>Feedback</summary>

Usually **no**. The first packet was lost while the router was doing **ARP**; the others got through. If you repeat the ping, you get `!!!!!`. If you got stuck, reread [21.3 in L21](L21_icmp_ping_traceroute.md#l21_3).

</details>

<a id="r-l65-02"></a>
**Quick check · R-L65-02**

On a port, the CRC errors are growing, with full duplex and no *late collisions*. Do you suspect the duplex or the cable first?

<details>
<summary>Feedback</summary>

The **cable** (or the wall jack, the connector, or interference). With a duplex mismatch, one of the two ends works in half duplex and counts *late collisions*: if you can, check the other end too. If you got stuck, reread [26.5](L26_interfacce.md#l26_5) and [26.6 in L26](L26_interfacce.md#l26_6).

</details>

---

<a id="l65_2"></a>
## 65.2 The method, in seven steps

*Troubleshooting* means finding faults and fixing them. It is a job for a detective, not for a fortune-teller, and it always follows the same order.

<a id="t-l65-01"></a>
**Table 65.1 · T-L65-01** · the seven steps

| Step | Question | At the end you have |
| --- | --- | --- |
| 1. **Define the problem** | What is not working, for whom, since when, all the time or on and off? What **does work**? | one precise sentence |
| 2. **Gather information** | What do devices, clients, and logs say? | facts, not opinions |
| 3. **Form hypotheses** | Which causes explain **all** the facts? | a short list, in order of probability |
| 4. **Test** | Which check tells one hypothesis from another? | a confirmed cause |
| 5. **Fix** | What is the smallest change that removes the cause? | **one** change that can be undone |
| 6. **Verify** | Is the symptom gone? Does everything else still work? | confirmation from the person who had the problem |
| 7. **Document** | What do I write so that it does not happen again? | one page in the notebook |

Here is the answer to **P-L65-01**: it is **D**. “The shop software isn't working” can mean three things: the page does not open, the password is rejected, the printout comes out crooked. Restarting the switch (**A**) wipes the logs and the counters from its memory, that is, the evidence, and also stops the people who were working. Reading the router's configuration (**B**) might help, but you do not know yet whether the router has anything to do with it. Replacing the cable (**C**) is a fix without a diagnosis: if it happens to work, you will never know why.

**Step 1 is half the job.** Two questions do almost everything:

- **Who is affected?** One PC: look at the PC, the cable, the port. A whole VLAN: look at the trunk, the gateway, DHCP. Everyone: look at the router, the server, the Internet line.
- **What has changed?** Many faults follow a change: an installation, a move, an update, a command you typed on a Friday evening.

**One change at a time.** If you make three changes and the problem disappears, you do not know which one solved it, and the other two stay there. If a change does not help, **undo it** before you try the next one.

> **Common mistake · Falling in love with the first hypothesis.** You saw a crushed cable last month, and today you see crushed cables everywhere. The cure is a single question: *what result would make me change my mind?* If there is none, you are not testing a hypothesis: you are looking for confirmation.

> **In the real world · Service first or cause first?** If the company is at a standstill, sometimes you restore the service right away with a temporary fix and look for the cause later. It is a legitimate choice, and it belongs to the person in charge: here, Marta. But **before** you do it, save the evidence: copy the log, the counters, and the output of the `show` commands. It takes a minute, and you do not lose everything.

<a id="q-l65-01"></a>
**Stop and try · Q-L65-01** · *put in order*

Put these actions, taken from a real fault, in order.

- **A.** You change the VLAN of the port, and nothing else.
- **B.** You write in the notebook that the port had been moved without telling anyone.
- **C.** You ask: “Is it only you? Since when?”
- **D.** You think: cable, VLAN, or DHCP. The VLAN you have read confirms the second hypothesis.
- **E.** You read `show interfaces status` and the PC's address.
- **F.** You ask the user to try working again.

<details>
<summary>Feedback</summary>

**Correct order: C, E, D, A, F, B.**

Define (C), gather information (E), form hypotheses and test (D): here the test is already in the data you gathered. Then fix (A), verify **with the user** (F), document (B).

</details>

---

<a id="l65_3"></a>
## 65.3 Where do I start? Four approaches

In [7.7 in L07](L07_protocolli_e_livelli.md#l07_7) an experienced technician reasoned layer by layer, from the bottom to the top. That is one approach. There are four, and experienced people switch from one to another.

**Bottom-up.** You start at Layer 1 and climb: cable, port, VLAN, address, gateway, service. It is safe, because it skips nothing. It is slow if the problem is near the top. *When:* a new device, recent building work, a light that is off.

**Top-down.** You start at the application and go down. *When:* a single program does not work and everything else does.

**Divide and conquer.** You start **in the middle**, usually with a `ping`. If the ping succeeds, Layers 1, 2, and 3 are working, at least along that path, and you go up. If it fails, you go down. A single test rules out about half of the causes. It is the approach you will use most often.

**Comparison** (also called *spot the differences*). You put what works next to what does not work, and look for the difference. *When:* you have a healthy twin, such as the desk next to it, the camera beside it, or yesterday's configuration.

<a id="f-l65-01"></a>
**Figure 65.1**

![A staircase with the network layers from physical to application, with one question and one command per step. You can climb from the bottom, go down from the top, start at Layer 3 with a ping to rule out half of the staircase, or compare the staircase with that of a device that works.](../figure/L65/F-L65-01.svg)

The layered method. Bottom-up, you climb one step at a time; with divide and conquer, you start at Layer 3 and a single test decides whether you go up or down.

> **Common mistake · Ping as the supreme judge.** The ping succeeds: Layers 1–3 work **for ICMP, from that source, with small packets**. The ping fails: maybe a firewall is dropping ICMP. Before you draw a conclusion, ask yourself what you have really tested.

<a id="q-l65-02"></a>
**Stop and try · Q-L65-02** · *short answer*

Four identical phones, on the same row of desks. Three work, one does not. Which of the four approaches is the fastest, and what do you look at?

<details>
<summary>Feedback</summary>

**Comparison**: you have three healthy twins. Put the port of a healthy phone next to the port of the faulty one (status, VLAN, voice VLAN, PoE) and look for the difference. The phone system and the Internet line also serve the other three, so you leave them alone.

</details>

---

<a id="l65_4"></a>
## 65.4 The `show` commands, layer by layer

You already know the commands. What changes is the way you use them: not “I run them all”, but “which question do I need to answer?”

<a id="t-l65-02"></a>
**Table 65.2 · T-L65-02** · the question, the command, the warning sign

| Layer | Question | Command | Warning signs |
| --- | --- | --- | --- |
| 1 | Is the port up? | `show interfaces status` | `notconnect`, `disabled`, `err-disabled`, unexpected duplex or speed |
| 1 | Is the signal clean? | `show interfaces Fa0/18` | CRC errors, runts, *late collisions* that are **growing** |
| 1 | Is light coming through the fiber? | `show interfaces transceiver` | received power below the module's threshold |
| 1 | Is power arriving? | `show power inline` | `off`, `faulty`, budget used up |
| 2 | Is it in the right VLAN? | `show vlan brief`, `show interfaces trunk` | port in another VLAN, VLAN missing from the trunk |
| 2 | Does the switch see it? | `show mac address-table` | no MAC address, MAC address on the wrong port |
| 2 | Is forwarding blocked? | `show spanning-tree vlan N` | unexpected root, port blocked where it should not be |
| 2 | Who is at the other end? | `show cdp neighbors`, `show lldp neighbors` | neighbor missing or different from the diagram |
| 3 | Are the addresses right? | `show ip interface brief` | interface `down`, wrong address |
| 3 | Do I know how to get there? | `show ip route` | route missing, or learned from an unexpected source |
| 3 | Do I know whom to deliver to? | `show ip arp` | `Incomplete` |
| 3 | Are the neighbors talking? | `show ip ospf neighbor`, `show standby brief` | neighbor missing, unexpected state |
| 4 and up | Is something filtering or translating? | `show access-lists`, `show ip nat translations` | the counter of a `deny` that is growing, translation missing |
| services | Does DHCP have addresses? | `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict` | pool exhausted, conflicts |

**Counters are a story, not a photo.** `103 CRC` can mean 103 errors in a year or in the last minute. Clear them (`clear counters FastEthernet0/18`), wait, read them again: what matters is the **growth**. Before you clear them, though, copy the values: they are evidence.

**The log alongside the `show` commands.** A `show` command tells you **how** things are now. The log tells you **since when**. Look for messages close to the time of the symptom, and above all for `%SYS-5-CONFIG_I` lines: they say that someone has just finished configuring.

```
R1-GARAGE# show logging | include CONFIG_I|UPDOWN|ADJCHG
```

The vertical bars inside the filter mean “or”: you get the lines that contain any of the three words. With the logs collected on `SRV-MGMT` ([46.4 in L46](L46_syslog_ntp.md#l46_4)), you can compare **all** the devices together, even those that have restarted in the meantime.

<a id="q-l65-03"></a>
**Stop and try · Q-L65-03** · *true or false, with reasons*

“On R1, `show ip arp` shows `Incomplete` for the printer `192.168.10.171`: R1 is missing the route to it.”

<details>
<summary>Feedback</summary>

**False.** If R1 sends an ARP request for `.171`, it considers that network directly connected: the route is there. `Incomplete` means that it asked “who has `.171`?” and **nobody answered**. Look at Layers 1 and 2: the printer is off, disconnected, in the wrong VLAN, or has a different address.

</details>

---

<a id="l65_5"></a>
## 65.5 Extended ping and traceroute

When you run `ping` from a router, the router chooses the **source** address by itself: the address of the interface the packet leaves from. This is convenient, but misleading. In [37.4](L37_statiche_ipv4.md#l37_4) you saw that the same ping can succeed with one source and fail with another, because the destination must know how to **get back** to that exact address.

**Extended ping** lets you choose. Type `ping` and press Enter: IOS asks you the questions, and the default value is shown in square brackets.

```
R1-GARAGE# ping
Protocol [ip]:
Target IP address: 192.168.10.130
Repeat count [5]: 20
Datagram size [100]: 1500
Timeout in seconds [2]:
Extended commands [n]: y
Source address or interface: 192.168.10.189
Type of service [0]:
Set DF bit in IP header? [no]: yes
Validate reply data? [no]:
Data pattern [0x0000ABCD]:
Loose, Strict, Record, Timestamp, Verbose[none]:
Sweep range of sizes [n]:
Type escape sequence to abort.
Sending 20, 1500-byte ICMP Echos to 192.168.10.130, timeout is 2 seconds:
Packet sent with a source address of 192.168.10.189
Packet sent with the DF bit set
!!!!!!!!!!!!!!!!!!!!
Success rate is 100 percent (20/20), round-trip min/avg/max = 2/3/6 ms
```

(Some versions of IOS XE add one or two questions, for example about DSCP.) These are the four answers that matter:

<a id="t-l65-03"></a>
**Table 65.3 · T-L65-03** · what you discover by changing one answer

| IOS question | Why you change it | Short form |
| --- | --- | --- |
| *Source address or interface* | to test as if you were **on another network**: it checks the return path | `ping 192.168.10.130 source 192.168.10.189` |
| *Repeat count* | to discover **intermittent** losses: with 5 packets you often do not see them | `ping 192.168.10.130 repeat 500` |
| *Datagram size* | to find problems that affect only **large** packets | `ping 192.168.10.130 size 1500 df-bit` |
| *Set DF bit* | to forbid fragmentation: if one part of the path accepts fewer bytes, you find out (symbol `M`) | as above |

The version with the questions works from privileged EXEC mode (`#`). To stop a long ping, press **Ctrl+Shift+6**. On a client, the equivalents are `ping -n 20 -l 1472 -f` on Windows, `ping -c 20 -s 1472 -M do` on Linux, and `ping -c 20 -s 1472 -D` on macOS, each followed by the address. The number is 1472 and not 1500 because there you specify only the data: 8 bytes of ICMP and 20 of IP are added, for a total of **1500**.

**Traceroute** answers a different question: *how far do they get?* In [21.4](L21_icmp_ping_traceroute.md#l21_4) you saw it from a PC. On IOS it is `traceroute 192.168.10.130`, and it accepts `source` too. Three rules for reading it:

1. each line is a router that responded, usually with the address of the interface **the packet came in on**: this is how you recognize **which path** was taken;
2. if after a certain line there are only asterisks, the responses stop there: the problem may be **after** that router or on the **return path**, or the destination may not respond to traceroute. A ping with a source you choose helps you tell these cases apart;
3. a single asterisk, followed by good lines, is not a fault.

<a id="q-l65-04"></a>
**Stop and try · Q-L65-04** · *single choice*

From R1, `ping 192.168.10.130` succeeds. With `source 192.168.10.189` it fails. The office PCs cannot reach `.130`. What is the most likely explanation?

- **A.** R1 has no route to `192.168.10.130`.
- **B.** The PC `.130` is turned off.
- **C.** The return path to the office network is missing, or a filter is dropping that source.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** If the route were missing, both pings would fail.
- **B.** It answered the first ping.
- **C.** Correct: same outbound path, different source, so what changes is the return path, or a rule that looks at the source.

</details>

> **Break.** End of the first session. When you come back, answer these: what are the seven steps? What do you discover by changing the source of a ping, and what by changing the size?

---

<a id="l65_6"></a>
## 65.6 The capture: looking at packets one by one

Sometimes every `show` command looks healthy and the program still does not work. At that point you stop asking the devices what they **believe** and look at what is really **passing through**.

A **packet capture** is a copy of the frames that cross one point of the network, with the time of each one. The best-known program for making and reading captures is **Wireshark**, which is free and runs on Windows, macOS, and Linux. The file format is `.pcapng` (formerly `.pcap`).

### Where to capture

The point where you capture decides what you see. A switch sends each port only the traffic that concerns it ([12.3 in L12](L12_switch.md#l12_3)): if you just plug your laptop into a free port, you see **your own** packets and the broadcasts.

1. **On the client or the server.** This is the simplest way: you install Wireshark there, or use `tcpdump` on Linux and macOS.
2. **On the switch, with SPAN** (*Switched Port Analyzer*, also called *port mirroring*). The switch **copies** the traffic of one port to another, where the laptop with Wireshark is.
3. **On the device itself**, when the platform allows it: IOS XE has a built-in capture feature (*Embedded Packet Capture*, `monitor capture` commands).

Here is SPAN, used to watch the printer (Fa0/6) from a free port, Fa0/12:

```
SW1-OFFICE(config)# interface FastEthernet0/12
SW1-OFFICE(config-if)# no shutdown
SW1-OFFICE(config-if)# exit
SW1-OFFICE(config)# monitor session 1 source interface FastEthernet0/6 both
SW1-OFFICE(config)# monitor session 1 destination interface FastEthernet0/12
SW1-OFFICE(config)# end
SW1-OFFICE# show monitor session 1
Session 1
---------
Type                   : Local Session
Source Ports           :
    Both               : Fa0/6
Destination Ports      : Fa0/12
    Encapsulation      : Native
          Ingress      : Disabled
```

- `both` copies both directions; `rx` copies only what the switch receives from the port, `tx` only what it sends to it.
- The **destination** port stops being a normal port: it sends out the copies and does not carry the laptop's own traffic. `show interfaces` reports it as `down (monitoring)`: this is intended, not a fault.
- If the source carries more traffic than the destination can handle, the extra copies are lost. A capture with gaps does not prove that the network is losing packets.
- When you finish, **remove everything**: `no monitor session 1`, and shut the port down again. A forgotten session is a spy inside your own house.

> **In the real world · A capture contains people.** Inside are the sites they visited, names, sometimes passwords in plaintext. You capture only on networks you are responsible for, with the agreement of the person who decides, for as long as you need, and you store the file as confidential data. Pasting it into an AI service is like pasting in a configuration ([63.4](L63_prompt_ai.md#l63_4)).

### Finding the needle: filters

Even on a small network, one minute of capture can contain thousands of lines. Wireshark has **two** types of filter, with two different syntaxes.

- The **capture filter** decides what to **record**. You set it beforehand, for example `host 192.168.10.171 and tcp port 9100`. Whatever it discards is lost.
- The **display filter** decides what to **show**. You can change it whenever you like, and it loses nothing. When in doubt, use this one.

<a id="t-l65-04"></a>
**Table 65.4 · T-L65-04** · the display filters you will use most

| Filter | Shows |
| --- | --- |
| `arp` | ARP requests and replies |
| `icmp` | ping, *Time Exceeded*, destination unreachable |
| `dns` | questions and answers about names |
| `dhcp` | Discover, Offer, Request, Ack (`bootp` in old versions) |
| `ospf` | OSPF Hellos and updates |
| `ip.addr == 192.168.10.171` | everything going to that address **or** coming from it |
| `tcp.port == 443` | TCP with that port, on either side |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | only the initial SYNs: who is trying to open a connection |
| `tcp.flags.reset == 1` | refusals and abrupt closes |
| `tcp.analysis.retransmission` | segments that Wireshark recognizes as repeated |

You combine filters with `&&` (and), `||` (or), and `!` (not): `dns && ip.addr == 192.168.10.37`.

### Reading a healthy capture

Before you look for what is sick, learn what healthy looks like. Marta opens the shop software from her PC, `192.168.10.175`. Wireshark, on the PC, shows this (fewer columns, *Info* field abbreviated):

```
No. Time     Source            Destination       Prot.  Length Info
1   0.000000 192.168.10.175    192.168.10.189    DNS        88 Standard query A shopapp.rossisgarage…
2   0.000811 192.168.10.189    192.168.10.175    DNS       104 Standard query response A 192.168.10.170
3   0.001120 00:1a:2b:3c:4d:5e ff:ff:ff:ff:ff:ff ARP        42 Who has 192.168.10.170? Tell 192.168.10.175
4   0.001498 52:54:00:12:a1:70 00:1a:2b:3c:4d:5e ARP        60 192.168.10.170 is at 52:54:00:12:a1:70
5   0.001530 192.168.10.175    192.168.10.170    TCP        66 51846 > 443 [SYN] Seq=0 Len=0
6   0.002021 192.168.10.170    192.168.10.175    TCP        66 443 > 51846 [SYN, ACK] Seq=0 Ack=1 Len=0
7   0.002079 192.168.10.175    192.168.10.170    TCP        54 51846 > 443 [ACK] Seq=1 Ack=1 Len=0
8   0.002640 192.168.10.175    192.168.10.170    TLSv1.3   571 Client Hello
9   0.003155 192.168.10.170    192.168.10.175    TCP        60 443 > 51846 [ACK] Seq=1 Ack=518 Len=0
```

<a id="f-l65-02"></a>
**Figure 65.2**

![A capture of nine packets in four blocks: DNS question and answer for the name of the shop software; ARP request and reply for the address 192.168.10.170; the three segments that open TCP to port 443; the start of the encrypted TLS session with the server's acknowledgment.](../figure/L65/F-L65-02.svg)

Nine lines, four conversations: first the name, then the MAC address, then the TCP opening, and finally the start of the encrypted session, with the *Client Hello* still in plaintext. Each step can start only if the previous one succeeded.

Read in blocks, and ask the same question about each block: **was there an answer?**

- **1–2, DNS.** Yes, in 0.8 milliseconds.
- **3–4, ARP.** The PC looks directly for the MAC address of the **server**, because `.170` is on the same `/27` as the PC. If the server were on another network, the PC would need the gateway's MAC address ([20.4 in L20](L20_arp.md#l20_4)).
- **5–7, TCP.** SYN, SYN-ACK, ACK: port 443 is open. Wireshark shows **relative** sequence numbers, which start from 0.
- **8–9, TLS.** The client sends 517 bytes, and the server acknowledges with `Ack=518`: the next byte it expects is number 518. The *Client Hello* still travels in plaintext: the two sides use it to agree on how to encrypt. Encryption starts right after the server's greeting (*Server Hello*); from then on you see **that** they are talking, not **what** they are saying.

The time between line 5 and line 6, about half a millisecond, is the round trip to the server. If four seconds passed between line 9 and the first encrypted response, the network would be fast and the **program** slow: a distinction that ends many arguments.

### Three ways to fail

<a id="t-l65-05"></a>
**Table 65.5 · T-L65-05** · when opening the TCP connection does not go to plan

| What you see | What it means | Where to look |
| --- | --- | --- |
| `[SYN]` then `[RST, ACK]` right away | something **said no**: closed port, or a firewall that refuses | the service on the server |
| `[SYN]`, then `[TCP Retransmission] [SYN]` seconds apart | **silence**: dropped along the way, or no return path | ACLs, routes, the server's gateway |
| SYN, SYN-ACK, ACK, then an error or a wait | the network has opened the way: look **higher up** first | the application, the certificate, the credentials |

Here is the answer to **P-L65-02**: it is **B**. An RST is an answer: the packet arrived and something refused it. A firewall that drops packets **silently** (**A**) sends nothing, and you would see only retransmissions. With a faulty cable (**C**) you would have losses on all the traffic, not a clean and immediate refusal. If DNS had returned a nonexistent address (**D**), nobody would answer.

<a id="q-l65-05"></a>
**Stop and try · Q-L65-05** · *read an output*

A storeroom tablet (`192.168.10.196`) tries to open a shared folder on the server. Capture on the tablet, TCP lines only:

```
No. Time      Source          Destination     Prot.  Info
1   0.000000  192.168.10.196  192.168.10.170  TCP    50122 > 445 [SYN] Seq=0
2   1.004113  192.168.10.196  192.168.10.170  TCP    [TCP Retransmission] 50122 > 445 [SYN] Seq=0
3   3.011870  192.168.10.196  192.168.10.170  TCP    [TCP Retransmission] 50122 > 445 [SYN] Seq=0
```

The shop software, on the same server, works. What do you check first?

- **A.** The strength of the Wi-Fi signal in the storeroom.
- **B.** The counters of the `STOREROOM-IN` ACL.
- **C.** The server's DNS record.
- **D.** The shared folder service, which is refusing the connection.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** With a poor signal, the shop software would suffer too.
- **B.** Correct: to the same server, port 443 gets through and port 445 gets only silence. That is how a filter behaves, and entry 20 of the ACL does exactly this. It is not a fault: it is the rule from [L56](L56_acl_estese.md#l56_5).
- **C.** The tablet is already using the right address.
- **D.** A refusal from the server would be an `RST`, not silence.

TCP gets only silence, but a Cisco router that drops a packet because of an ACL usually sends back an ICMP “destination unreachable” message, unless the interface has `no ip unreachables`. Look at the `icmp` filter too: it can tell you **who** is dropping the packets.

</details>

> **Break.** End of the second session. When you come back, answer these: in a capture, what is the difference between an RST and three SYNs with no answer? Why do you need SPAN to see the traffic of another port?

---

<a id="l65_7"></a>
## 65.7 The week, first half: faults 1, 2, and 3

Keep the address table beside you. For each fault, copy the seven rows of the technician's page into your notebook and fill them in **before** you go to the solution.

<a id="t-l65-06"></a>
**Table 65.6 · T-L65-06** · the six faults of the week

| When | Who calls | What they say | Help |
| --- | --- | --- | --- |
| 1 · Monday | Marta | “One camera shows a blocky picture” | solved together |
| 2 · Tuesday | Paola, just hired | “My computer has no Internet” | steps to complete |
| 3 · Wednesday | Luca | “The shop software won't open from the body shop” | guiding questions |
| 4 · Thursday morning | the outside accountant | “The Wi-Fi is connected but nothing works” | two hints |
| 5 · Thursday afternoon | a mechanic | “The new tablet can't get on the network” | one hint |
| 6 · Friday | Luca | “Everything works, but it's slow” | none |

### Fault 1 · Monday: the blocky camera picture

<a id="es-l65-01"></a>
**Worked example · ES-L65-01** · a picture that breaks up

**1. Define.** Marta: “The second parking lot camera goes blocky and freezes every now and then.” Only that one? Yes, the other three are clear. Since when? Since Saturday. What has changed? On Saturday the new rail for the gate was installed, she says, but “that has nothing to do with computers”. You write it down anyway.

**2. Gather information.** One faulty camera and three healthy ones of the same model: it is the perfect case for **comparison**. Camera 2 is on Fa0/18 of `SW1-OFFICE`, camera 1 on Fa0/17. A camera mostly **transmits**, and the switch **receives**: you look at the input counters. You copy the old values, clear them with `clear counters`, and wait ten minutes.

```
SW1-OFFICE# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/17    CAMERA 1           connected    60         a-full  a-100 10/100BaseTX
Fa0/18    CAMERA 2           connected    60         a-full  a-100 10/100BaseTX
…
SW1-OFFICE# show interfaces FastEthernet0/17 | include packets input|CRC
     213904 packets input, 291763210 bytes, 0 no buffer
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
SW1-OFFICE# show interfaces FastEthernet0/18 | include packets input|CRC|collision
     214300 packets input, 290112876 bytes, 0 no buffer
     2572 input errors, 2566 CRC, 0 frame, 0 overrun, 0 ignored
     0 output errors, 0 collisions, 1 interface resets
     0 babbles, 0 late collision, 0 deferred
```

**3. Form hypotheses.** Camera 2 has 2,572 errors out of 214,300 packets: 2,572 ÷ 214,300 = **1.2%**. A healthy copper link stays close to zero. There are four possible causes of many CRC errors. A duplex mismatch is unlikely: the port autonegotiated full duplex, so the other end negotiated too. That leaves the patch cable in the cabinet, the fixed cable out to the parking lot, and one of the two devices (the switch port or the camera's network card).

**4. Test, one thing at a time.** Start with the cheapest test. You replace the patch cable, clear the counters, and wait: the errors are still growing. You put the old patch cable back. Then you test the port: in the cabinet, you swap the cables of cameras 1 and 2. The two ports have the same configuration, so the swap is safe. You clear the counters on both. Now the errors are on Fa0/**17**. They **followed the cable**, not the port: Fa0/18 is innocent. That leaves the long cable and the camera.

You go outside to look. Where the gate's new rail runs, the cable's jacket is crushed under a bracket. So that is what the gate had to do with it ([9.6 in L09](L09_rame.md#l09_6)).

**5. Fix.** The electrician runs a new cable inside a protective conduit. You put the two cameras back on their own ports.

**6. Verify.** You clear the counters: after ten minutes, 0 CRC errors in more than 210,000 packets. Marta looks at the monitor: a clear picture. Camera 1, which you had moved, works too.

**7. Document.**

| | |
| --- | --- |
| Symptom | blocky picture, camera 2 (Fa0/18), since Saturday, January 15 |
| Who is affected | only that camera |
| Evidence | 1.2% input errors, almost all CRC, full duplex negotiated; the errors follow the cable |
| Cause | cable crushed by a bracket of the gate rail |
| Fix | new cable in a protective conduit |
| Verification | 0 CRC errors in ten minutes, clear picture |
| How to prevent it | tell whoever manages the network before any building work; monthly check of the CRC counters |

**The reasoning in brief:** compare twins, use numbers instead of impressions, run one test at a time. The swap is a very powerful test: you move **one** thing and see whether the fault follows it.

> **Under the hood · The switch that measures the cable.** Many Catalyst switches have a built-in tester: `test cable-diagnostics tdr interface …`, then `show cable-diagnostics tdr interface …`. It sends a pulse and measures the echo: it estimates how many meters away a break is, pair by pair. The test may interrupt the link for a moment. Not all ports support it. In Packet Tracer it exists only from version 9.2, and only on the Catalyst 9200L.

### Fault 2 · Tuesday: Paola's first day

<a id="cg-l65-01"></a>
**Guided case · CG-L65-01** · the fourth desk

Paola is the new bookkeeper. On Friday evening, in a hurry, you turned on Fa0/4 for her: it had been parked and shut down. This morning: “My computer has no Internet.” At the desk next to hers (Fa0/3) everything works. From her PC:

```
C:\> ipconfig
   Autoconfiguration IPv4 Address. . : 169.254.77.12
   Subnet Mask . . . . . . . . . . . : 255.255.0.0
   Default Gateway . . . . . . . . . :
```

From the switch:

```
SW1-OFFICE# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/3     DESK TEL+PC        connected    10         a-full  a-100 10/100BaseTX
Fa0/4     DESK TEL+PC        connected    11         a-full  a-100 10/100BaseTX
…
SW1-OFFICE# show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
10   OFFICE                           active    Fa0/1, Fa0/2, Fa0/3, Fa0/6
11   VLAN0011                         active    Fa0/4
…
```

Fill in the blanks.

1. The address `169.254.77.12` says that the PC **____**. Is Layer 1 fine? **____**, because **____**.
2. When you compare Fa0/3 and Fa0/4, the difference is **____**.
3. VLAN 11 was not in the plan. It exists because **____**. Its name, `VLAN0011`, is the clue that **____**.
4. The PC's Discover does not reach R1 because on the trunk **____**.
5. Fix: **____**. Cleanup: **____**.
6. Verification: **____**.

<details>
<summary>Feedback</summary>

1. The PC **asked DHCP for an address and nobody answered** ([14.4 in L14](L14_indirizzi_speciali.md#l14_4)). Layer 1: **yes**, the port is `connected`, at 100 Mbit/s full duplex.
2. The **VLAN**: 10 versus **11**.
3. On Friday you typed `switchport access vlan 11` instead of `10`. If the VLAN does not exist, the switch **creates it by itself** and tells you with a single line: `% Access VLAN does not exist. Creating vlan 11`. The automatic name says that **nobody gave it a name**, so probably nobody wanted it.
4. On the trunk to R1, VLAN 11 **is not among the allowed VLANs**, and R1 has no subinterface for it. The broadcast goes around alone in a VLAN with a single inhabitant.
5. Fix and cleanup:

```
SW1-OFFICE(config)# interface FastEthernet0/4
SW1-OFFICE(config-if)# switchport access vlan 10
SW1-OFFICE(config-if)# exit
SW1-OFFICE(config)# no vlan 11
```

   First the port, **then** the VLAN: if you delete the VLAN first, the port stays assigned to a VLAN that does not exist and stops working ([27.6 in L27](L27_vlan.md#l27_6)).

6. On the PC, `ipconfig /renew`: it receives `192.168.10.180`, gateway `.161`. Paola opens the shop software **and** a website. Then you save the configuration.

**In the notebook, on the “how to prevent it” row:** after you turn on a port, run `show interfaces status` and try a test PC, **before** you go home. Write it down even if the mistake was yours. Especially if it was yours.

</details>

### Fault 3 · Wednesday: the shop software seen from the body shop

<a id="cg-l65-02"></a>
**Guided case · CG-L65-02** · works inside, not outside

On Tuesday evening the software supplier updated the VM of the shop software. On Wednesday at 8:00, Luca phones: “The shop software won't open from the body shop. The Internet works, and I can even print on the office printer.” In the office and the storeroom, the shop software works perfectly.

From Luca's PC (`192.168.10.130`):

```
C:\> ping 192.168.10.171
Reply from 192.168.10.171: bytes=32 time=3ms TTL=62
…
C:\> tracert -d 192.168.10.170
  1     1 ms     1 ms     1 ms  192.168.10.129
  2     2 ms     2 ms     3 ms  192.168.10.241
  3     *        *        *     Request timed out.
  4     *        *        *     Request timed out.
```

From R1:

```
R1-GARAGE# ping 192.168.10.170
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/2 ms
R1-GARAGE# ping 192.168.10.170 source GigabitEthernet0/0/2
Packet sent with a source address of 192.168.10.241
.....
Success rate is 0 percent (0/5)
```

From the VM's console:

```
C:\> ipconfig
   IPv4 Address. . . . . . . . . . . : 192.168.10.170
   Subnet Mask . . . . . . . . . . . : 255.255.255.224
   Default Gateway . . . . . . . . . : 192.168.10.190
```

Answer in order.

1. The printer `.171` is on the same network as the server and responds to Luca. What do you rule out? **____**
2. Why does the first ping from R1 succeed and the second one fail? Which address does R1 use in the first? **____**
3. What is wrong in the VM's configuration? Whose address is `.190`? **____**
4. Why do the office and the storeroom not notice, while the body shop does? **____**
5. Fix and verification: **____**

<details>
<summary>Feedback</summary>

1. You rule out the line between the sites, the routes to VLAN 10 on R1 and R-BODYSHOP, and the return path **in general**: the printer knows how to answer Luca. The problem is almost certainly **in the server**.
2. In the first ping the source is `.189`, R1's address in VLAN 10: the server sees it as a host on its own network and answers directly, without a gateway. In the second, the source is `.241`, on another network: to answer, the server has to use its **gateway**. Extended ping put you in Luca's shoes.
3. The gateway is `192.168.10.190`, the **real** address of `R2-GARAGE`. It should have been **`.161`**, the virtual one. The supplier copied the settings from the wrong sheet.
4. The office PCs are on the same network as the server: no gateway is needed. The tablets are on another network, but R2 also has an interface in VLAN 20 and delivers the response itself. R2, however, **does not know the body shop** and has no default route ([42.6 in L42](L42_hsrp_vrrp.md#l42_6)): the responses for Luca end up there and are dropped. The outbound path goes through R1; the return path dies on R2.
5. On the VM, set the gateway back to `192.168.10.161`. Verification: the extended ping from `.241` gives `!!!!!`; Luca opens the shop software; the office and the storeroom still work.

**One more thought.** Even if R2 had had all the routes, the real gateway address would have been a mistake: the day R2 shuts down, the server is left with no way out, and HSRP cannot help it. **How to prevent it:** keep the server settings written in a single document, and put a test **from the body shop** on the list of checks to run after every update. Reread [37.4](L37_statiche_ipv4.md#l37_4).

</details>

> **Break.** You are halfway through the week. If you need to, stop here. When you come back, explain aloud why the plain ping from R1 was misleading in fault 3.

---

<a id="l65_8"></a>
## 65.8 The week, second half: faults 4, 5, and 6

### Fault 4 · Thursday morning: the accountant's Mac

<a id="ct-l65-01"></a>
**Your turn · CT-L65-01** · connected, but nothing works

The outside accountant has a Mac, connected to `Rossi-Customers`. “The Wi-Fi is connected, full bars, but not a single page opens.” Marta, on the same network with her phone, can browse. From the Mac:

```
$ ipconfig getifaddr en0
192.168.10.37
$ netstat -rn -f inet | grep default
default            192.168.10.1       UGScg                 en0
$ ping -c 2 203.0.113.80
2 packets transmitted, 2 packets received, 0.0% packet loss
$ ping -c 2 www.rossisgarage.example
ping: cannot resolve www.rossisgarage.example: Unknown host
```

A capture on the Mac, with the `dns` filter:

```
No.  Time      Source         Destination   Prot.  Info
12   0.000000  192.168.10.37  192.168.1.1   DNS    Standard query A www.rossisgarage.example
19   1.001250  192.168.10.37  192.168.1.1   DNS    Standard query A www.rossisgarage.example
33   4.004871  192.168.10.37  192.168.1.1   DNS    Standard query A www.rossisgarage.example
```

*Hint 1:* use divide and conquer on the two pings. Which layers can you rule out? *Hint 2:* in the capture, do not look at the question; look at **whom** it is addressed to.

Find the cause, the fix, and the verification. Then write down why Marta's phone works.

<details>
<summary>Solution</summary>

**Evidence.** The first ping succeeds, and it reaches an address on the Internet: the signal, authentication, address, and Internet line all work, and so does the gateway `.1`, because the packet went through it. (A ping **to** `.1`, on the other hand, would fail even on a healthy network: entry 20 of `GUEST-IN` drops it, [56.9 in L56](L56_acl_estese.md#l56_9). On that network it is not a useful test.) Only the **name** fails. The capture tells you why: the DNS queries go to `192.168.1.1` and **no answer** comes back. In the guest VLAN, DHCP gives `192.168.10.125`, that is, R1, as the DNS server.

**Cause.** On the Mac, the DNS server was entered **by hand**: `192.168.1.1`, probably the modem at the accountant's home or at another customer's office. A manual DNS server overrides the one from DHCP. At the garage, `192.168.1.1` belongs to nobody: R1 sends the query toward the Internet, where a private address cannot be reached.

**Confirmation and fix**, with the owner's permission:

```
$ networksetup -getdnsservers Wi-Fi
192.168.1.1
$ networksetup -setdnsservers Wi-Fi empty
```

`empty` removes the manual list, and the Mac goes back to using the DNS server from DHCP. In the graphical interface: *System Settings → Wi-Fi → Details → DNS*.

**Verification.** `networksetup -getdnsservers Wi-Fi` answers that no servers are set; `nslookup www.rossisgarage.example` gets an answer from `192.168.10.125`; the page opens. In a new capture, every query is followed by its answer. **Why the phone works:** it gets **everything** from DHCP, including DNS. This proves that the network is healthy and that the fault is in the client.

**How to prevent it:** the Mac is not yours, so you explain to the accountant what you changed. If that manual DNS server is needed somewhere else, the best solution is to create a separate network *location* on macOS.

Reread [23.5 in L23](L23_client.md#l23_5) and [44.6 in L44](L44_dns.md#l44_6).

</details>

### Fault 5 · Thursday afternoon: the mechanics' new tablet

<a id="ct-l65-02"></a>
**Your turn · CT-L65-02** · the newcomer is left out

The mechanics have a new diagnostic tablet that runs Windows. It joins `Rossi-Staff` with the right credentials and lands in VLAN 30, but then: “No internet access”. Address: `169.254.30.8`. The other workshop devices work, and the same tablet, with Marta's credentials, works perfectly in VLAN 10.

Capture on the tablet, `dhcp` filter:

```
No.  Time       Source   Destination      Prot.  Info
4    0.000000   0.0.0.0  255.255.255.255  DHCP   DHCP Discover
9    4.012633   0.0.0.0  255.255.255.255  DHCP   DHCP Discover
17   12.040918  0.0.0.0  255.255.255.255  DHCP   DHCP Discover
31   28.077102  0.0.0.0  255.255.255.255  DHCP   DHCP Discover
```

On R1 (the *Type*, *State*, and *Interface* columns and the rows for the other VLANs have been removed from the leases):

```
R1-GARAGE# show ip dhcp pool GARAGE
Pool GARAGE :
 …
 Total addresses                : 14
 Leased addresses               : 10
 Excluded addresses             : 4
 …
R1-GARAGE# show ip dhcp binding
192.168.10.211  013c.5282.7b04.11       Jan 21 2028 08:02 AM
192.168.10.212  013c.5282.7b04.2e       Jan 21 2028 08:03 AM
192.168.10.213  01da.3f11.90c2.07       Jan 21 2028 08:05 AM
192.168.10.214  0182.a4e0.517b.c9       Jan 21 2028 08:06 AM
192.168.10.215  01f6.0b72.3d18.aa       Jan 21 2028 08:11 AM
192.168.10.216  013c.5282.7b04.35       Jan 21 2028 08:14 AM
192.168.10.217  014e.c8d5.0217.63       Jan 21 2028 01:07 PM
192.168.10.218  01ae.19f7.6c40.5d       Jan 21 2028 01:09 PM
192.168.10.219  0166.2b8e.d1f3.90       Jan 21 2028 01:10 PM
192.168.10.220  01c2.7750.ee09.1b       Jan 21 2028 01:12 PM
```

*Hint:* count the addresses. Then remove the `01` at the start of each Client-ID and look at the **second digit** of the MAC address.

Find the immediate cause and the root cause. Suggest a remedy for today and one that lasts.

<details>
<summary>Solution</summary>

**Evidence.** The tablet asks (Discover) and nobody makes an offer. Authentication succeeded, and the DHCP server is alive: other devices received an address today. The pool has 14 addresses in the `/28`, 4 excluded (`.209` virtual gateway, `.210` diagnostic station, `.221` and `.222` routers), and **10 leased**. 14 − 4 − 10 = **0**.

**Immediate cause:** the **pool is exhausted**.

**Root cause.** Who took ten addresses? Three MAC addresses start with `3c52.82`: they are the workshop's devices. The other seven start with `da`, `82`, `f6`, `4e`, `ae`, `66`, `c2`. The second digit is always **2, 6, a, or e**: these are **locally administered** addresses, almost certainly the **randomized** MAC addresses of modern phones ([11.6 in L11](L11_ethernet_frame_mac.md#l11_6)). You ask, and they confirm it: the mechanics have entered the `Rossi-Staff` credentials on their **personal phones** too. Four of the leases date from just after 13:00, the lunch break.

**Remedy for today.** Two mechanics move their phones to `Rossi-Customers`. You find their two leases by comparing the MAC address shown on the phone, and release them by hand:

```
R1-GARAGE# clear ip dhcp binding 192.168.10.219
R1-GARAGE# clear ip dhcp binding 192.168.10.220
```

Deleting a lease **without** disconnecting the phone is risky: the phone believes it still has the address, and R1 could give it to another device. Then the tablet tries again, receives one of the two addresses, and the diagnosis starts.

**Remedy that lasts.** Personal phones must not be on the diagnostic network: this is a matter of security before it is a matter of addresses. Marta tells everyone, and the technician, once back, will make sure that only company devices can join that group. Enlarging the `/28` would mean redoing the addressing plan to make room for devices that should not be there. Shortening the lease helps, but it hides the problem.

**Verification:** `show ip dhcp pool GARAGE` with fewer than 10 leases, the tablet with an address and DNS, the phones in `192.168.10.0/25`. **How to prevent it:** a monthly check for pools that are almost full.

Reread [43.6 in L43](L43_dhcpv4.md#l43_6) and [51.5 in L51](L51_sicurezza_wifi.md#l51_5).

</details>

### Fault 6 · Friday: everything works, but it is slow

<a id="ct-l65-03"></a>
**Your turn · CT-L65-03** · the line nobody is using

Friday, January 21, 9:00. Luca: “Nothing is actually broken. But since last night the shop software has been slow, and the car photos take forever.” In the office, everything is normal.

From Luca's PC:

```
C:\> tracert -d 192.168.10.170
  1     1 ms     1 ms     1 ms  192.168.10.129
  2    24 ms    23 ms    27 ms  192.168.10.245
  3    25 ms    24 ms    26 ms  192.168.10.170
```

From R1:

```
R1-GARAGE# show ip interface brief
GigabitEthernet0/0/2   192.168.10.241  YES NVRAM  up                    up
Tunnel1                192.168.10.245  YES NVRAM  up                    up
…
R1-GARAGE# show ip route 192.168.10.128
Routing entry for 192.168.10.128/27
  Known via "static", distance 250, metric 0 (connected)
  Routing Descriptor Blocks:
  * directly connected, via Tunnel1
…
R1-GARAGE# show ip ospf neighbor

R1-GARAGE# show logging | include CONFIG_I|ADJCHG
Jan 20 18:41:33.412 CET: %SYS-5-CONFIG_I: Configured from console by student on vty0 (192.168.10.234)
Jan 20 18:42:09.087 CET: %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/0/2
 from FULL to DOWN, Neighbor Down: Dead timer expired
R1-GARAGE# show access-lists BODYSHOP-IN
Extended IP access list BODYSHOP-IN
    10 permit ip 192.168.10.128 0.0.0.31 any (412 matches)
R1-GARAGE# show ip interface GigabitEthernet0/0/2 | include access list
  Outgoing access list is not set
  Inbound  access list is BODYSHOP-IN
```

From R-BODYSHOP:

```
R-BODYSHOP# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           0   INIT/  -        00:00:34    192.168.10.241  GigabitEthernet0/0/0
```

No hints. Fill in the page of the notebook: symptom, who is affected, evidence, cause, fix, verification, how to prevent it. Explain **every** piece of data you use.

<details>
<summary>Solution</summary>

**Symptom.** Slowness, not an outage, since Thursday evening. Only the body shop is affected.

**Evidence.**

- The `tracert` has an unexpected second hop: `.245`. It is the address of `Tunnel1` on R1, the **backup VPN** over the Internet ([59.6 in L59](L59_vpn_ipsec.md#l59_6)). Normally you see `.241` there, on the point-to-point line: on Wednesday it was like that. The time has gone from 2–3 ms to about 25.
- `show ip route` confirms it: the route in use to Luca's LAN is the static one with distance 250. It can win only if the OSPF route has **disappeared**.
- On R1 the list of OSPF neighbors is empty, yet G0/0/2 is `up/up`: it does not look like a cable.
- R-BODYSHOP sees R1 in **INIT**: it receives R1's Hellos, but does not find its own router ID inside them. So **R1 does not hear** R-BODYSHOP. Communication works in one direction only: something is dropping what **enters** R1.
- The log: at 18:41:33 a configuration session ends, and it is yours. After 36 seconds the neighbor goes down with *Dead timer expired*. The numbers add up: the 40 seconds start from the last Hello that was accepted, which arrived shortly before the ACL took effect.
- The `BODYSHOP-IN` ACL: on Thursday evening you wanted only the body shop's PCs to be able to come in from the point-to-point link. The only entry permits sources from `.128` to `.159`. The Hellos leave from **`192.168.10.242`**, which is not in that range. They are dropped by the **implicit `deny`**, which is not shown and has no counter.

**Cause.** An inbound ACL on G0/0/2 that does not permit **OSPF**. The backup worked so well that it **hid** the fault: nobody was stopped, and for a whole night the body shop worked without a safety net.

**Fix.**

```
R1-GARAGE(config)# ip access-list extended BODYSHOP-IN
R1-GARAGE(config-ext-nacl)# 5 permit ospf host 192.168.10.242 any
R1-GARAGE(config-ext-nacl)# 6 permit icmp host 192.168.10.242 any
R1-GARAGE(config-ext-nacl)# 7 permit ip host 192.168.10.242 192.168.10.224 0.0.0.15
```

Entry 5 has the destination `any` because, on an OSPF point-to-point link like this one, the packets go to the multicast address `224.0.0.5`, not to R1's address: with `host 192.168.10.241` the Hellos would still be blocked. With `any`, an OSPF packet sent directly to R1 would get through too. Entry 6 lets the test pings between the two routers through. Entry 7 is for R-BODYSHOP's **own** traffic to VLAN 99: it is one of the devices that send login requests to `SRV-MGMT` with TACACS+ ([54.6 in L54](L54_aaa.md#l54_6)), it sends its logs there, and it gets the time from R1. Those packets leave from `.242` too. Without entry 7, the OSPF neighbor would come back, and so would the path, but logins to the body shop router would be left without their server: a second hidden fault.

**Verification.**

```
Jan 21 09:38:14.655 CET: %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/0/2
 from LOADING to FULL, Loading Done
```

`show ip ospf neighbor` shows `FULL/  -` on both routers; the route to `192.168.10.128/27` is `O` again, distance 110; Luca's `tracert` goes through `.241`; the photos load. And the rule you wanted still holds: an unknown source on the point-to-point link is dropped.

**One last discovery.** All night long, the traffic came in through `Tunnel1`, where `BODYSHOP-IN` is **not** applied. A rule placed on only one of two doors is not a rule: decide with the technician whether it is needed there too.

**How to prevent it.** Before you apply an ACL on a link between routers, list the **control protocols** that cross it. After the change, look at `show ip ospf neighbor` and wait **longer** than the dead timer: here the damage came when you had already closed the session. And make sure that switching to the backup **alerts** someone: the `%OSPF-5-ADJCHG` message had been on `SRV-MGMT` for more than fourteen hours.

Reread [40.5 in L40](L40_ospf_reti.md#l40_5) and [56.7 in L56](L56_acl_estese.md#l56_7).

</details>

On Monday the technician comes back with a tan, and reads the notebook standing up, next to the coffee machine, without a word, all the way to the last page: the one where the mistake was yours, and you wrote it down.

“Fault number six is my favorite”, says the technician. “Not because it's hard. Because **it wasn't showing itself**, and you went looking for it anyway.”

Marta, from the doorway: “In that case, the next vacation is mine.”

---

<a id="l65_9"></a>
## 65.9 Lab: break it and fix it

<a id="a-l65-01"></a>
**Activity · A-L65-01** · five faults to plant in Packet Tracer

Suggested file: `L65_officina_guasti.pkt`. It is a reduced version of the network: `R1-GARAGE` and `R-BODYSHOP` (**ISR4331**), `SW1-OFFICE` (**2960-24TT**), `PC-MARTA` on Fa0/1, `PC-PAOLA` on Fa0/4, a **Server-PT** called `SHOPAPP` on Fa0/5, and `PC-LUCA` at the body shop. There is no R2, no HSRP, and no VPN. The link between the routers uses G0/0/2 on R1, which is an SFP slot: with the router turned off, insert a **GLC-T** module, as in [37.8 in L37](L37_statiche_ipv4.md#l37_8).

1. **The base configuration.** `SW1-OFFICE`: VLAN 10, ports Fa0/1, Fa0/4, and Fa0/5 as access ports in VLAN 10; Fa0/24 as a trunk to R1 G0/0/1, with only VLAN 10 allowed.
2. **R1:** `G0/0/1.10` with `encapsulation dot1Q 10` and `192.168.10.161 255.255.255.224`; G0/0/2 `192.168.10.241 255.255.255.252`; turn on G0/0/1 and G0/0/2. DHCP pool `OFFICE`: network `192.168.10.160 255.255.255.224`, `default-router 192.168.10.161`, excluded `.161`–`.174` and `.189`–`.190`.
3. **R-BODYSHOP:** G0/0/0 `192.168.10.242 255.255.255.252` to R1; G0/0/1 `192.168.10.129 255.255.255.224` to `PC-LUCA` (`192.168.10.130/27`, gateway `.129`).
4. **OSPF** on both routers: process 1, area 0, on all networks, with `ip ospf network point-to-point` on the link between them. In Packet Tracer, if the neighbor does not come back up, save the configuration on both routers and restart them with `reload` (L40). `SHOPAPP` `192.168.10.170/27`, gateway `.161`; `PC-MARTA` and `PC-PAOLA` use DHCP.
5. **Check** that Luca, Marta, and Paola can reach `.170`. Save the file as “healthy”.
6. **Fault A:** on Fa0/4, `switchport access vlan 11`. From `PC-PAOLA`, select *DHCP* again. Observe the symptom and the evidence, then fix it.
7. **Fault B:** on the server, change the gateway to `192.168.10.190`. Test from Marta's PC and from Luca's. On R1, run the **extended ping** with the questions, choosing `192.168.10.241` as the source. Fix it.
8. **Fault C:** on R1, create `ip access-list extended BODYSHOP-IN` with `permit ip 192.168.10.128 0.0.0.31 any` and apply it `in` on G0/0/2. Wait a minute (*Fast Forward Time*). Look at `show ip ospf neighbor` on both routers and test from Luca's PC. Fix it.
9. **Fault D:** on `SHOPAPP`, turn on the **DNS** service with an A record `shopapp.rossisgarage.example` → `192.168.10.170`; in R1's pool, add `dns-server 192.168.10.170` and renew DHCP on the PCs. Ping by name works. Then on `PC-PAOLA` switch to *Static*: same address, mask, and gateway, but DNS `192.168.1.1`. Ping by address, then by name. Fix it.
10. **Fault E:** on R1, look at `show ip dhcp binding`: `PC-MARTA` and `PC-PAOLA` have their two addresses, usually `.175` and `.176`. Use up the rest of the pool with `ip dhcp excluded-address 192.168.10.177 192.168.10.188`. Now a third PC arrives, `PC-NEW`: connect it to Fa0/6, as an access port in VLAN 10, and set it to *DHCP*. What does it receive? Look at `show ip dhcp binding` again. Fix it by entering the same command again with `no` in front of it, and try again.

<details>
<summary>What to expect</summary>

- **Fault A:** `PC-PAOLA` receives a `169.254.x.x` address (or “DHCP request failed”); `show vlan brief` shows `VLAN0011`. After the fix, an address from `.175` up.
- **Fault B:** Marta reaches the server, Luca does not. The plain ping from R1 succeeds, the one with source `.241` fails. Here `.190` does not exist at all, so it is worse than at the garage: the server cannot reach **any** other network.
- **Fault C:** within about 40 seconds the neighbor disappears on R1. There is no backup VPN here, so Luca **loses** the shop software: the fault that was hidden at the garage is visible at once without a backup. You fix it with `5 permit ospf host 192.168.10.242 any`.
- **Fault D** (it is fault 4 at the garage): by address it works, by name it does not. It is fixed when you set the PC back to *DHCP*.
- **Fault E** (it is fault 5): the two free addresses are already leased, and the others are excluded. `PC-NEW` ends up with a `169.254.x.x` address, while Marta and Paola work as usual: “the others yes, the new one no” is the signature of an exhausted pool. After the fix it receives `.177`. If the two leases had addresses other than `.175` and `.176`, adapt the range to exclude.
- **Fault 1** cannot be reproduced in this lab. From version 9.2, Packet Tracer lets the author of an activity insert a faulty cable, but here the cables are healthy. To see CRC errors grow as in the example, you need real hardware.
- The extended ping dialog in Packet Tracer may have a few questions fewer. You read the string of results in the same way.
- To see the packets, use **Simulation** mode: the details of each envelope are Packet Tracer's “capture”. On the 2960 you can also try the SPAN from 65.6: `monitor session 1 source interface` and `monitor session 1 destination interface`, with a *Sniffer* device on the destination port. If the word `both` is rejected, leave it out: both directions are already the default.

</details>

<a id="a-l65-02"></a>
**Activity · A-L65-02** · variation without instructions: the blind fault

Start from the “healthy” file. Ask someone to pick **one** of these changes at random, make it, and not tell you which one. If you work alone, prepare a copy of the file for each fault, shuffle the names, and open one the next day.

The changes: `shutdown` on an access port; a wrong mask on a PC; `encapsulation dot1Q` with a wrong number on R1; `passive-interface` on the OSPF link; a wrong `default-router` in the DHCP pool; Paola's cable moved to another port.

You have fifteen minutes. Write down every command you run and **why**. At the end, count how many you really needed.

<details>
<summary>What to expect</summary>

With the method, a few commands are often enough: the client's address, a ping to the gateway, `show interfaces status`, `show vlan brief`, `show ip interface brief`, `show ip route`. If you ran twenty, reread the list and find the point where you stopped reasoning.

The signature of each fault: port shut down → `disabled`; wrong mask → the PC may reach some destinations and not others; wrong tag → the **whole** VLAN without a gateway; passive interface → no OSPF neighbor, yet `up/up`; wrong `default-router` → the VLAN talks internally and cannot get out; cable moved → MAC address on another port, or port in another VLAN.

</details>

<a id="a-l65-03"></a>
**Activity · A-L65-03** · your first real capture

On **your own** computer and **your own** network, with Wireshark (download it from the official site, `wireshark.org`).

1. Start the capture on the adapter in use (Wi-Fi or Ethernet). Open a site you have not visited for a while. Stop the capture.
2. Filter `dns`: find the query with the name of the site and the answer. Who is the server?
3. Filter `tcp.flags.syn == 1`: find the SYN and the SYN-ACK for the address you found. How much time passes between the two?
4. Filter `arp`: who is looking for whom?
5. Pick three lines at random and say aloud at which layer the protocol shown works.

<details>
<summary>What to expect</summary>

The DNS server is often your home router. If you do not see any DNS, the browser may be using encrypted DNS (*DNS over HTTPS*): try `nslookup`, which sends its queries in plaintext. Instead of TCP you may find **QUIC**, which travels over UDP 443: it is the transport of HTTP/3. Times to a website range from a few milliseconds to more than a hundred, and are similar to ping times.

The capture contains your private traffic: when you finish, delete the file, and do not send it to anyone.

</details>

---

<a id="l65_10"></a>
## 65.10 Explain it in your own words

<a id="e-l65-01"></a>
**Explain it in your own words · E-L65-01** · *open answer*

Marta asks you a question, and you answer in 6–8 lines: “When something breaks, why don't you just try restarting everything?” Use the words symptom, evidence, hypothesis, and verify.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- distinguishes **symptom** from **cause**;
- says that a restart wipes the **evidence** and also stops people who are working;
- describes the cycle hypothesis → test → one change → verification;
- admits that sometimes the service is restored first, by choice and after saving the data.

**Example:** “The symptom is what you see; the cause can be somewhere else. If I restart everything, I lose the logs and the counters, that is, the evidence, and I also stop the people who were working. Maybe it starts again, but I don't know why, and in a week we're back where we started. So I ask who has the problem and since when, I form a hypothesis, and I look for the test that confirms it or rules it out. Then I change one thing only, and I verify it with the person who called me. If the garage is at a standstill and you tell me to get it running right away, I'll do it: but I save the data first, so we can look for the cause later.”

</details>

---

<a id="l65_r2"></a>
## Summary

- **Seven steps:** define, gather information, form hypotheses, test, fix, verify, document. One change at a time.
- **Four approaches:** bottom-up, top-down, divide and conquer (start with a ping), comparison (look for the difference from a healthy twin).
- Each layer has its own `show` commands. What counts about **counters** is how much they **grow**; the **log** tells you when, and `CONFIG_I` tells you who was configuring.
- **Extended ping:** the source tests the **return path**; the count reveals intermittent losses; size and DF reveal MTU problems. **Traceroute** shows which path was taken.
- **Capture:** on the client, or with **SPAN** on the switch. Capture filter before, display filter after. Read it in blocks: name, MAC address, opening, data.
- `SYN` → `RST`: refused. `SYN` → silence: dropped, or no return path. Connection opened and then an error: look in the application.
- The six faults: damaged cable, VLAN created by mistake, wrong gateway on the server, DNS server entered by hand, exhausted pool, ACL that drops OSPF.
- A backup that works can **hide** a fault: it must alert someone.

In the next lesson you change jobs: instead of repairing a network, you design one.

---

<a id="l65_v"></a>
## 65.11 Lesson quiz

<a id="v-l65-01"></a>
### V-L65-01 · scenario

None of the PCs in a VLAN can get out of their own network; they can communicate with each other. The other VLANs work. Where do you start, and what do you rule out right away?

<a id="v-l65-02"></a>
### V-L65-02 · matching

| What you see in the capture | Explanation |
| --- | --- |
| 1. SYN, then RST right away | a. The DHCP server is not responding, or has no addresses |
| 2. SYN repeated three times, no answer | b. The port is closed on the server |
| 3. Four Discovers, no Offer | c. A filter is dropping silently, or there is no return path |
| 4. “Who has 192.168.10.161?” repeated, no answer | d. The gateway is not reachable at Layer 2 |

<a id="v-l65-03"></a>
### V-L65-03 · read an output

```
SW1-OFFICE# ping 192.168.10.130 size 1500 df-bit
Sending 5, 1500-byte ICMP Echos to 192.168.10.130, timeout is 2 seconds:
Packet sent with the DF bit set
M.M.M
Success rate is 0 percent (0/5)
SW1-OFFICE# ping 192.168.10.130 size 1400 df-bit
Sending 5, 1400-byte ICMP Echos to 192.168.10.130, timeout is 2 seconds:
Packet sent with the DF bit set
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 23/25/29 ms
```

What do you conclude?

- **A.** The PC `.130` is off half of the time.
- **B.** The route to `192.168.10.128/27` is missing.
- **C.** An ACL is blocking ICMP.
- **D.** Part of the path accepts only packets smaller than 1500 bytes: the tunnel is probably in use.

<a id="v-l65-04"></a>
### V-L65-04 · find the mistake

A colleague writes in the notebook: “Shop software slow. I replaced the server's cable, restarted R1, updated the browser, and extended the DHCP lease. Works now. Cause: solved.” Point out at least three mistakes in the method.

<a id="v-l65-05"></a>
### V-L65-05 · short answer

Write the Wireshark display filter that shows only the TCP traffic to or from `192.168.10.171` on port 9100.

<a id="v-l65-06"></a>
### V-L65-06 · review L26 · true or false, with reasons

After a cable replacement, a fiber port stays `notconnect` and `show interfaces transceiver` reports −40 dBm received. “The power is too high and is blinding the receiver.”

<a id="v-l65-07"></a>
### V-L65-07 · review L46 · true or false, with reasons

“`%SYS-5-CONFIG_I: Configured from console by student on vty0` proves that `student` was in front of the device with the console cable and saved the configuration.”

<a id="v-l65-08"></a>
### V-L65-08 · review L42 · short answer

Which gateway should you configure on a server in the garage's VLAN 10: `.161`, `.189`, or `.190`? Why not the other two?

<a id="v-l65-09"></a>
### V-L65-09 · review L52 · scenario

A customer says: “I'm trying to connect to `Rossi-Customers`. My phone has the password saved, but it won't connect anymore.” It connected last month. The other customers connect without problems. What is the simplest hypothesis, and how do you test it?

<a id="v-l65-10"></a>
### V-L65-10 · review L64 · single choice

In fault 5, an AI assistant has read that the pool is exhausted and suggests: “Reduce the DHCP exclusions to free up four addresses.” What is the best judgment?

- **A.** Right: more addresses in the pool, problem solved.
- **B.** Wrong on the facts: the pool is not exhausted.
- **C.** Right on the facts, wrong on the remedy: the exclusions protect the gateway, routers, and station, and conflicts would follow.
- **D.** Worth applying, but only after turning off DHCP snooping.

---

<a id="l65_s"></a>
## 65.12 Explained solutions

<a id="s-v-l65-01"></a>
### Solution V-L65-01

Start with **that VLAN's gateway**: the router's interface or subinterface, and the trunk that leads to it. Rule out the PCs' cables, because the PCs can communicate with each other, and the Internet line, because the other VLANs use it. DNS does not explain the symptom either: without names, the PCs could still get out by address. Reread [65.2](#l65_2) and [36.7 in L36](L36_inter_vlan.md#l36_7).

<a id="s-v-l65-02"></a>
### Solution V-L65-02

**1–b, 2–c, 3–a, 4–d.**

An RST is an answer; silence is not. Discover with no Offer: the server is not there, cannot be reached, or has no addresses. ARP with no reply: the problem is at Layer 2 or Layer 1. Reread [65.6](#l65_6).

<a id="s-v-l65-03"></a>
### Solution V-L65-03

**Correct answer: D.**

- **A.** With 1400 bytes it always responds.
- **B.** Without a route, the small packets would fail too.
- **C.** An ACL on ICMP would drop them all, whatever their size.
- **D.** Correct: `M` means that the packet would need to be fragmented and the DF bit forbids it. The one that tells the switch is R1, which would have to send the packet into `Tunnel1`, where `ip mtu 1400` is set; the 25 ms are those of the path over the Internet in fault 6.

Reread [65.5](#l65_5) and [59.6 in L59](L59_vpn_ipsec.md#l59_6).

<a id="s-v-l65-04"></a>
### Solution V-L65-04

Among the mistakes: **four changes at once**, so nobody knows which one helped; the **restart** wiped the evidence; the problem is not defined (for whom, since when, how slow); “cause: solved” **is not a cause**; there is no verification with the users; the DHCP lease has nothing to do with slowness, and it has been left changed. Reread [65.2](#l65_2).

<a id="s-v-l65-05"></a>
### Solution V-L65-05

`ip.addr == 192.168.10.171 && tcp.port == 9100`. With `ip.dst` you would see only one direction. `host 192.168.10.171 and tcp port 9100` would be a **capture** filter: it has a different syntax and goes in a different place. Reread [65.6](#l65_6).

<a id="s-v-l65-06"></a>
### Solution V-L65-06

**False**, it is the opposite: the more negative the number, the **lower** the power, and −40 dBm is practically darkness. After a cable replacement, the first suspect is that the two fibers are swapped (TX to TX); then a faulty patch cord, or the other end being off. Reread [26.7 in L26](L26_interfacce.md#l26_7).

<a id="s-v-l65-07"></a>
### Solution V-L65-07

**False**, twice. “from console” is a fixed phrase: `vty0` says that the session was **remote**. And the message reports leaving configuration mode, not saving. It does not even say that `student` did any damage: it gives you a time and a name to compare with the other events. Reread [46.2 in L46](L46_syslog_ntp.md#l46_2).

<a id="s-v-l65-08"></a>
### Solution V-L65-08

**`192.168.10.161`**, the HSRP **virtual** address: the active router always answers for it, whichever router that is. `.189` is R1: if R1 stops, the server is left with no way out. `.190` is R2, which knows neither the body shop nor the Internet: that is fault 3. Reread [42.3 in L42](L42_hsrp_vrrp.md#l42_3).

<a id="s-v-l65-09"></a>
### Solution V-L65-09

The `Rossi-Customers` password **changes every month**, and the phone is still using the old one. Test: have the customer **forget** the network and enter the password from today's sign. If the phone connects, the hypothesis is confirmed. If it does not, look at which type of security the device supports. Reread [52.5 in L52](L52_client_non_connessi.md#l52_5).

<a id="s-v-l65-10"></a>
### Solution V-L65-10

**Correct answer: C.**

- **A.** It would give phones the address of the gateway or of the station.
- **B.** The fact is true: 10 leases out of 10 available.
- **C.** Correct: right diagnosis, harmful remedy. It is the pattern you saw in L64.
- **D.** Snooping has nothing to do with it, and turning it off would remove a protection.

Reread [64.6 in L64](L64_ai_agentica.md#l64_6).

---

<a id="l65_k"></a>
## 65.13 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L65-01 | The seven steps of troubleshooting? | Define, gather information, form hypotheses, test, fix, verify, document |
| K-L65-02 | The first two questions? | Who is affected? What has changed? |
| K-L65-03 | What is divide and conquer? | Starting in the middle, usually with a ping, and ruling out about half of the causes |
| K-L65-04 | When is comparison the best approach? | When you have a twin that works |
| K-L65-05 | Why choose the source of a ping? | To test the return path to another network |
| K-L65-06 | What does `M` mean in a Cisco ping? | Packet too large and DF set: fragmentation forbidden |
| K-L65-07 | What does SPAN do? | Copies the traffic of one port to another, so you can capture it |
| K-L65-08 | Capture filter and display filter? | The first decides what to record, the second what to show |
| K-L65-09 | SYN followed by RST? | Something said no: closed port or active refusal |
| K-L65-10 | Repeated SYNs with no answer? | Dropped along the way, or no return path |

---

<a id="l65_f"></a>
## Lesson sources

- Cisco, official exam topics for 200-301 v2.0, objectives 1.1, 1.6, 2.4.
- Cisco, *Understand Ping and Traceroute Commands*, document 12778, and *Understand the Extended Ping and Extended Traceroute Commands*, document 13730 (extended ping, symbols `!`, `.`, `U`, `M`). Cisco, Catalyst 2960 guide, IOS 15.0(2)SE, and *Network Management Configuration Guide*, Catalyst 9300, IOS XE 17.12, chapter on SPAN (`monitor session`, destination port, *ingress* option).
- Cisco, *Configure Catalyst Switched Port Analyzer (SPAN): Example*, document 10570 (destination port in the `down (monitoring)` state), https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/10570-41.html.
- Cisco, *TDR for cable status*, IOS XE 17 (the test may affect the state of the link), https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/infra/tdr/tdr-for-cable-status.html.
- Wireshark Foundation, *Wireshark User's Guide* and *Display Filter Reference* (filter syntax, relative sequence numbers, `tcp.analysis.retransmission`) (version 5.1.0 of the guide). Relative sequence numbers → source not yet confirmed.
- Cisco Packet Tracer, online help: switch commands, https://tutorials.ptnetacad.net/help/default/CLI_switchIOS.htm; what is new in 9.2, https://tutorials.ptnetacad.net/help/default/whatsNew.htm.
- IETF, RFC 9293, 2022 (TCP: opening, RST); RFC 2131, 1997 (DHCP); RFC 2328, 1998 (OSPFv2: neighbor states, dead timer, destination address on point-to-point networks).
- Cisco Networking Academy, Packet Tracer online help, [command list for the 2960](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): `monitor session` (version 9.2, consulted on December 22, 2026).
- The seven steps and the four approaches are a teaching summary of very common models: other texts count more or fewer of them, with similar names.

The six faults, the counters, the times, the MAC addresses, and the captures were made up for this lesson; the outputs are shortened, and their format varies between models and versions.

---

[← Lesson 64 · Agentic AI and network assistants](L64_ai_agentica.md) · [Contents](../README.md#contents) · [Lesson 66 · Final project: the third site →](L66_progetto_finale.md)
