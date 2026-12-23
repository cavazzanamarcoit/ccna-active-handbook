<a id="l22"></a>
# Lesson 22 · TCP and UDP

*Part III · Addresses and destinations*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural place for a break is after section 22.4. |
| **You need** | A notebook and the terminal on your computer. For the activity in 22.7, Packet Tracer. |
| **Before this lesson** | [L07 Shared rules: protocols and layers](L07_protocolli_e_livelli.md) (encapsulation, the transport layer) and [L13 IPv4: address, mask, and gateway](L13_ipv4.md). |
| **CCNA v2.0 exam** | Background: comparing TCP and UDP is not an objective of its own in v2.0, but the exam takes it for granted everywhere. The same goes for the ports of the most common services, which come up throughout the exam (ACLs, NAT, network services). |

**By the end of this lesson, you will be able to:**

1. explain what **ports** are for and what an **address-port pair** (a *socket*) is;
2. compare **TCP** and **UDP**: reliability, ordering, flow control, header, speed;
3. describe how a TCP connection opens, with the **three-way handshake**, and how it closes;
4. explain **sequence numbers**, **acknowledgments**, and the **window**;
5. choose between TCP and UDP for an application, and recognize the **well-known ports** of the main services.

---

<a id="l22_1"></a>
## 22.1 Today's problem: the choppy video call

Every morning at 9:30 Marta has a video call with the parts supplier. The backup that used to clog the upload was moved to the evening long ago (L06), and for weeks everything ran smoothly. For the past few days, though, whenever the shop software downloads the updated catalog, the video call has been **choppy** again, in a different way: this time it is Marta who sees and hears the supplier badly, not the other way around. The picture freezes for a moment, the voice drops a word, then everything picks up again. The catalog, on the other hand, always arrives complete.

> “If the network is losing things, why does the catalog arrive in perfect shape and the video call doesn't? And why doesn't the video call stop and wait for the missing piece, like the catalog does?”

The answer lies in a layer that so far we have only mentioned: **transport** (L07). It has two protocols, **TCP** and **UDP**, with two opposite philosophies.

<a id="l22_p"></a>
### Take a guess

<a id="p-l22-01"></a>
**Take a guess · P-L22-01** · *prediction*

A packet from the video call gets lost. What is the best thing for the application to do?

- **A.** Stop and ask for a copy, even if the picture freezes.
- **B.** Carry on without it: a piece of picture that is half a second old is no longer any use.
- **C.** End the call and start again.
- **D.** Resend the whole second of audio and video.

<a id="p-l22-02"></a>
**Take a guess · P-L22-02** · *prediction*

On Marta's PC, the browser is open with three websites, along with the shop software and the video call. A packet arrives, addressed to the PC's IP address. How does the PC know which program to deliver it to?

- **A.** From the destination MAC address.
- **B.** From the **port** number in the transport header.
- **C.** It delivers it to every program, and each one keeps what it needs.
- **D.** From the order of arrival.

The answers will come in sections 22.2 and 22.3.

<a id="l22_r"></a>
### What you need to know already

<a id="r-l22-01"></a>
**Quick check · R-L22-01**

In the TCP/IP model, what are the five layers, from top to bottom? What is the unit of data at the transport layer called?

<details>
<summary>Feedback</summary>

Application, **transport**, network, data link, physical. The unit at the transport layer is the **segment** (with UDP, it is often called a **datagram**). Reread [7.4 in L07](L07_protocolli_e_livelli.md#l07_4) and [7.6](L07_protocolli_e_livelli.md#l07_6).

</details>

<a id="r-l22-02"></a>
**Quick check · R-L22-02**

What exactly does an IP address identify?

<details>
<summary>Feedback</summary>

An **interface** of a device on a network: it tells you **which computer** the packet goes to, not which program. Reread [13.2 in L13](L13_ipv4.md#l13_2).

</details>

---

<a id="l22_2"></a>
## 22.2 Ports: from the computer to the program

The IP address takes the packet to the right **computer**. But dozens of programs on that computer use the network. We need a second, smaller address that says **which program** to deliver to: the **port**.

A port is a number from **0 to 65535** (16 bits), written in the transport layer header. Every segment has a **source port** and a **destination port**.

- **Services** (a web server, a mail server) listen on **well-known, fixed** ports: anyone who wants a website knows to knock on port **443** (HTTPS) or **80** (HTTP).
- **Clients** (Marta's browser) use a **temporary** (*ephemeral*) port as the source. The operating system chooses it for each connection and frees it at the end.

<a id="t-l22-01"></a>
**Table 22.1 · T-L22-01** · the port ranges

| Range | Name | Use |
| --- | --- | --- |
| 0–1023 | well-known ports | standard services: web, mail, DNS… |
| 1024–49151 | registered ports | services of specific applications, registered with IANA |
| 49152–65535 | dynamic or private ports | temporary client ports (Windows uses exactly this range; Linux, by default, uses 32768–60999) |

The combination **IP address + protocol + port** is called a *socket*. A **connection** is identified by **five** values: source IP, source port, destination IP, destination port, and protocol (TCP or UDP).

Here is the answer to **P-L22-02**: it is **B**. The PC reads the **destination port** and delivers the segment to the program that is using it. The MAC address (**A**) gets the frame to the network interface card, not to the program. Delivering it to everyone (**C**) would be a waste and a risk. The order of arrival (**D**) says nothing about who is waiting for what.

<a id="es-l22-01"></a>
**Worked example · ES-L22-01** · three browser tabs, one server

Marta opens three tabs on the same site, the supplier's, at `203.0.113.80`. To keep things simple, suppose the browser opens one connection per tab. (In reality several tabs can share a single connection, and one tab can open more than one.) Here are the three connections:

| Connection | Source IP | Source port | Destination IP | Destination port | Protocol |
| --- | --- | --- | --- | --- | --- |
| 1 | `192.168.10.23` | 51734 | `203.0.113.80` | 443 | TCP |
| 2 | `192.168.10.23` | 51735 | `203.0.113.80` | 443 | TCP |
| 3 | `192.168.10.23` | 51736 | `203.0.113.80` | 443 | TCP |

Four of the five values are the same; only the **source port** changes. That is what lets the PC, and the server, keep the three conversations apart. The server's replies arrive with the ports **swapped**: source 443, destination 51734 (or 51735, or 51736).

**The reasoning in brief:** the well-known destination port finds the service; the temporary source port tells the conversations apart.

---

<a id="l22_3"></a>
## 22.3 Two philosophies: TCP and UDP

**TCP** (*Transmission Control Protocol*) is the courier who gets a signature for every delivery. Before sending anything, it makes an arrangement with the recipient (it opens a **connection**). It numbers every piece, waits for acknowledgments, **resends** whatever gets lost, puts the pieces back **in order**, and slows down if the recipient or the network cannot keep up. The price: some waiting and a larger header.

**UDP** (*User Datagram Protocol*) is the postcard. No arrangement, no numbering, no acknowledgments: it writes the source port, the destination port, the length, and an error check, and off it goes. If something gets lost, UDP does not know. If the application needs reliability, it has to take care of it itself.

<a id="t-l22-02"></a>
**Table 22.2 · T-L22-02** · TCP and UDP compared

| Feature | TCP | UDP |
| --- | --- | --- |
| Connection | **yes**: three-way handshake first, closing at the end | **no**: it just sends |
| Reliability | acknowledgments and **retransmission** of lost segments | none |
| Ordering | puts the data back **in order** | delivers the data as it arrives |
| Flow control | **window**: the receiver says how much it can take | none |
| Congestion control | slows down if the network loses packets | none (the application can handle it if it wants to) |
| Header | **20 bytes** (minimum) | **8 bytes** |
| Delay | higher: waiting for acknowledgments and retransmissions | minimal |
| Used for | web, mail, file transfer, remote access (SSH) | real-time voice and video, DNS (short queries), DHCP, NTP, SNMP, syslog, TFTP |

Here is the answer to **P-L22-01**: it is **B**. For voice and video, what counts is **time**: a piece of picture that arrives half a second late is no longer any use, because the scene has already moved on. A moment of blurry picture is better than a freeze while you wait for the copy (**A**). Ending the call (**C**) or resending a whole second (**D**) would make everything worse. That is why video calls use **UDP**, and the application hides small losses (it repeats the last frame of video, or fills the gap in the voice with its best guess).

And the catalog? It travels over **TCP**: every byte counts, and a file with a hole in it is useless. If a segment gets lost, TCP resends it: the catalog arrives a second later, but **complete**.

<a id="f-l22-01"></a>
**Figure 22.1**

![The UDP header has four fields in 8 bytes: source and destination ports, length, and checksum. The TCP header has at least 20 bytes: ports, sequence number, acknowledgment number, flags, window, checksum, and urgent pointer.](../figure/L22/F-L22-01.svg)

The TCP header (20 bytes) and the UDP header (8 bytes) compared: TCP has the fields for numbering, acknowledging, and controlling the flow.

<a id="q-l22-01"></a>
**Stop and try · Q-L22-01** · *multiple choice (more than one correct answer)*

Which features belong to TCP and **not** to UDP? Select all the correct answers.

- **A.** Source and destination port numbers.
- **B.** Retransmission of lost segments.
- **C.** Opening a connection before sending data.
- **D.** An error-checking field (checksum).
- **E.** Flow control with a window.

<details>
<summary>Feedback</summary>

**Correct answers: B, C, E.**

- **A.** **Both** of them have ports.
- **B.** Correct.
- **C.** Correct.
- **D.** UDP has a checksum too: it detects errors but repairs nothing (the damaged segment is discarded).
- **E.** Correct.

</details>

---

<a id="l22_4"></a>
## 22.4 TCP up close: opening, sequence numbers, window, closing

**The three-way handshake.** Before sending data, the client and the server come to an agreement:

1. the client sends a segment with the **SYN** flag (*synchronize*; a flag is a single bit in the header, used as a signal): “I want to talk; my starting number is x”;
2. the server replies with **SYN + ACK**: “fine (I acknowledge with x + 1); my starting number is y”;
3. the client replies with **ACK**: “I acknowledge with y + 1”.

From here on, the connection is open and data travels in both directions.

<a id="f-l22-02"></a>
**Figure 22.2**

![The client sends a SYN segment with its initial sequence number; the server replies with SYN and ACK, acknowledging and giving its own initial number; the client acknowledges with ACK. Now the connection is open.](../figure/L22/F-L22-02.svg)

A TCP connection opens in three steps: SYN, SYN-ACK, ACK.

**Sequence numbers and acknowledgments.** TCP numbers the **bytes** it sends. The receiver acknowledges with an **ACK** that says “I have received everything up to here; the next byte I expect is number n”. If a segment gets lost, the acknowledgments stop at that point. The sender notices (because the acknowledgment does not arrive in time, or because the same acknowledgment keeps arriving) and **resends** the missing piece. Thanks to the numbers, the receiver puts everything back **in order**, even if the segments arrive mixed up.

**The window.** Waiting for the acknowledgment of every single segment before sending the next one would be extremely slow. So the receiver announces a **window**: “you can send me up to this many bytes without waiting for my acknowledgments”. If the receiver is overwhelmed, it reduces the window; if all is well, the window grows. This is **flow control**. In addition, if the network loses packets, TCP itself slows down: this is **congestion control**, and it is exactly what happens when the catalog and the video call compete for the line.

**Closing.** Each side, when it has finished, sends a **FIN** and receives an **ACK**: usually four segments (FIN, ACK, FIN, ACK), sometimes three if two of them are combined. The **RST** (*reset*) flag is different. It is used in two cases: to **cut off** a connection that is already open, without exchanging FINs, and to **refuse** a new connection, for example when a client contacts a port where nobody is listening.

<a id="cg-l22-01"></a>
**Guided case · CG-L22-01** · the numbers in the handshake

The client sends a SYN with seq = **300**. The server replies with SYN + ACK and seq = **8000**. Fill in the blanks.

1. In the SYN + ACK, the acknowledgment number (ack) is **____**.
2. In the client's final ACK, the acknowledgment number is **____**.
3. The client then sends 500 bytes of data, starting from number **____**. Once the server has received them all, it acknowledges with ack = **____**.

<details>
<summary>Feedback</summary>

1. **301**: the SYN “uses up” one number, and the server expects the next one.
2. **8001**, for the same reason.
3. The data starts from number **301**; having received 500 bytes (from 301 to 800), the server acknowledges with **801**: “the next one I expect is 801”.

</details>

> **Break.** If you need one, stop here. When you come back, say the three steps of the handshake out loud and explain in one sentence what the window is for.

---

<a id="l22_5"></a>
## 22.5 The ports you need to know

These ports come up throughout the handbook and on the exam: in ACLs (Part VIII), in NAT (L45), in network services (Part VI, from L43 to L48). Don't try to memorize them all at once: you will see them again, and the review cards will do the rest.

<a id="t-l22-03"></a>
**Table 22.3 · T-L22-03** · the ports of the main services

| Service | Port | Transport | Lesson where it returns |
| --- | --- | --- | --- |
| FTP (data / control) | 20 / 21 | TCP | — |
| SSH (secure remote access) | 22 | TCP | L25 |
| Telnet (remote access in clear text) | 23 | TCP | L25 |
| SMTP (sending mail) | 25 | TCP | — |
| DNS | 53 | **UDP** (and TCP for large responses) | L44 |
| DHCP (server / client) | 67 / 68 | UDP | L43 |
| TFTP | 69 | UDP | L48 |
| HTTP | 80 | TCP | — |
| POP3 | 110 | TCP | — |
| NTP (time) | 123 | UDP | L46 |
| IMAP | 143 | TCP | — |
| SNMP (queries / notifications) | 161 / 162 | UDP | L47 |
| HTTPS | 443 | TCP (and UDP with HTTP/3) | — |
| Syslog | 514 | UDP | L46 |
| Windows Remote Desktop (RDP) | 3389 | TCP (and UDP) | — |

> **In the real world · QUIC and HTTP/3.** Many modern websites use **HTTP/3**, which runs over **QUIC**, a protocol built **on top of UDP**, port 443. It does for itself what TCP used to do (acknowledgments, retransmissions, ordering) and also encrypts almost everything, but it avoids some of TCP's delays. It is a good example of the idea behind UDP: “if you need reliability, build it yourself, the way you need it”.

<a id="q-l22-02"></a>
**Stop and try · Q-L22-02** · *matching*

Match each service to its port.

| Service | Port |
| --- | --- |
| 1. SSH | a. 53 |
| 2. DNS | b. 443 |
| 3. HTTPS | c. 22 |
| 4. DHCP server | d. 67 |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–b, 4–d.**

</details>

---

<a id="l22_6"></a>
## 22.6 Back to the video call

<a id="es-l22-02"></a>
**Worked example · ES-L22-02** · why it is choppy

1. **The video call** uses UDP: every lost packet is a missing piece of picture or voice. There are no retransmissions.
2. **The catalog** uses TCP: when the download starts, TCP speeds up until the line is full. This time it is the **incoming** direction that fills up, the **download**: the provider's devices, upstream of the garage's line, put the packets in a **queue** and, when the queue is full, **drop** some of them (L06). That is why it is Marta who sees the supplier badly: the incoming video is what suffers.
3. The video call's packets are caught up in this too: some arrive late and some never arrive, so the call gets **choppy**. TCP, on the other hand, notices its losses, resends, and slows down a little: the catalog arrives **complete**, a bit later.
4. **What can be done?** There are two ways. One is to move the catalog download outside the time of the call (the shop software allows this: the technician schedules it for 7:00). The other, once there is a router with this feature, is to give **priority** to voice and video. For the download, however, the full queue is on the provider's side: a router at the garage can only limit the incoming traffic to a little below the speed of the line, or you can ask the provider for help. This is **quality of service** (QoS), which you will see in L71, beyond the exam topics.

**The reasoning in brief:** TCP repairs losses at the price of delay; UDP repairs nothing, but it does not wait. When the line is full, real-time traffic suffers the most.

---

<a id="l22_7"></a>
## 22.7 Ports and connections live

<a id="a-l22-01"></a>
**Activity · A-L22-01** · the open connections on your computer

These commands only **observe**: they change nothing.

| System | Command |
| --- | --- |
| Windows | `netstat -an` (add `-b` in an administrator terminal to see the programs) |
| macOS | `netstat -an` (TCP only: `-p tcp`; UDP only: `-p udp`) |
| Linux | `ss -tun` (add `-l` for listening ports) |

1. Open a website in your browser, then run the command.
2. Find some lines with remote port **443**. Which local ports do they use? Which range are they in?
3. Find lines with the state `LISTENING` (Windows) or `LISTEN` (Linux, macOS): these are services on your computer that are **listening**. On which ports?
4. Are there any **UDP** lines? Do they have a state?

<details>
<summary>What to expect</summary>

2. High local ports, typically between **49152 and 65535** on Windows and macOS, and between 32768 and 60999 on Linux: these are the temporary ports.
3. Some system services (on Windows, for example, 445 for file sharing and 135 for an internal Windows service). Don't worry: this does not mean they can be reached from the Internet.
4. On Windows, UDP lines **have no state** (neither `ESTABLISHED` nor anything else). For UDP, Linux writes `ESTAB` if the program has fixed who it talks to, and `UNCONN` if it has not. Even `ESTAB` does not mean a real connection here: there is no three-way handshake. This is the difference described in 22.3, seen live.

The state `ESTABLISHED` means an open TCP connection; `TIME_WAIT` means a recently closed connection, which the system keeps a little longer to be safe.

</details>

<a id="a-l22-02"></a>
**Activity · A-L22-02** · the handshake in Packet Tracer

1. In the file `L02_primo_lab.pkt`, replace PC2 with a **Server** (*End Devices → Server-PT*), connected to the switch, with the address `192.168.1.12/24`. In the *Services* tab, check that **HTTP** is on.
2. Switch to **Simulation**; in *Edit Filters*, leave **TCP** and **HTTP** (and ARP) visible.
3. On PC0, *Desktop → Web Browser*, type `http://192.168.1.12` and press *Go*.
4. Move forward one step at a time. Can you recognize the three segments of the handshake? Click each one: in the tab with the Layer 4 details, you will find the SYN and ACK flags and the ports.

<details>
<summary>What to expect</summary>

First ARP, if it is needed, then three TCP envelopes: PC0 → server (SYN), server → PC0 (SYN + ACK), PC0 → server (ACK). Then comes the HTTP envelope with the request for the page, and the replies. In the details: destination port **80** toward the server, and a source port chosen by PC0, higher than 1023 (it may be much lower than the ones you saw on your computer: Packet Tracer picks numbers in its own way). At the end, the envelopes with FIN close the connection. The simulator simplifies some of the numbers, but the order is the real one.

</details>

<a id="ct-l22-01"></a>
**Your turn · CT-L22-01** · TCP or UDP?

For each application, choose the more suitable transport and give your reason in one line.

1. The shop software saving an invoice on the server.
2. The parking lot cameras sending live video to a monitor.
3. A sensor that sends the storeroom temperature to a server every minute (a single number).
4. The operating system update on the PCs.

<details>
<summary>Solution</summary>

1. **TCP**: an invoice with a missing piece is useless, and a few milliseconds of waiting do not matter.
2. **UDP** (often with protocols such as RTP on top): for live video, losing one frame of video is better than freezing. Some camera systems use TCP anyway and accept a small delay.
3. **UDP** is fine: the message is small, and if one gets lost, the next one arrives a minute later. Opening a connection for every number would be a waste.
4. **TCP**: the files must arrive identical. The extra time does not matter.

A good answer always gives its reasons with the key question: **does it matter more that everything arrives, or that it arrives right away?**

</details>

---

<a id="l22_8"></a>
## 22.8 Explain it in your own words

<a id="e-l22-01"></a>
**Explain it in your own words · E-L22-01** · *open answer*

Explain to Marta, in 5–7 lines, why the catalog arrives complete and the video call is choppy. Use the words acknowledgment, delay, and loss.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the catalog travels with a protocol that asks for an **acknowledgment** of every piece and resends whatever gets lost;
- explains that the video call does not wait, because a piece that arrives after a **delay** is no longer any use;
- links the **loss** to the line being full while the catalog downloads.

**Example:** “The catalog travels like registered mail: every piece needs its acknowledgment, and if a piece gets lost, it is sent again. It arrives with a small delay, but complete. The video call is more like a live broadcast: if a piece gets lost, there is no point in sending it again, because the conversation has already moved on. When the catalog downloads, the line fills up and there is some packet loss: the catalog recovers what is missing, the video call can't, so it gets choppy. All we need to do is download the catalog before we open.”

</details>

---

<a id="l22_r2"></a>
## Summary

- The **port** (0–65535) says **which program** to deliver to. Services use **well-known** ports (0–1023), clients use **temporary** ports (49152–65535 according to IANA). A connection = source IP and port, destination IP and port, protocol.
- **TCP:** connection-oriented, reliable, ordered, with flow control (window) and congestion control; **20-byte** header. Web, mail, files, SSH.
- **UDP:** connectionless, no acknowledgments or ordering; **8-byte** header; minimal delay. Voice and video, DNS, DHCP, NTP, SNMP, syslog, TFTP.
- **Opening a TCP connection:** SYN → SYN + ACK → ACK. **Closing:** FIN and ACK from each side; **RST** to close abruptly or to refuse a new connection.
- **Sequence numbers and acknowledgments:** TCP numbers the bytes; the ACK gives the next byte expected; lost segments are resent.
- Ports to know: 20/21 FTP, 22 SSH, 23 Telnet, 25 SMTP, 53 DNS, 67/68 DHCP, 69 TFTP, 80 HTTP, 110 POP3, 123 NTP, 143 IMAP, 161/162 SNMP, 443 HTTPS, 514 syslog.

---

<a id="l22_v"></a>
## 22.9 Lesson quiz

Ten questions; the last three review L07, L13, and L21. Write down how sure you are, then check in section 22.10.

<a id="v-l22-01"></a>
### V-L22-01 · single choice

What is the minimum size, in bytes, of the TCP header? And of the UDP header?

- **A.** 8 and 20
- **B.** 20 and 8
- **C.** 20 and 20
- **D.** 40 and 8

<a id="v-l22-02"></a>
### V-L22-02 · put in order

Put the segments of a TCP connection in order, from the opening to the first data.

- **A.** The client sends ACK.
- **B.** The server sends SYN + ACK.
- **C.** The client sends the request for the page.
- **D.** The client sends SYN.

<a id="v-l22-03"></a>
### V-L22-03 · scenario

A reply from the web server arrives at Marta's PC with source port 443 and destination port 51735. Which program receives it, and how does the PC know?

<a id="v-l22-04"></a>
### V-L22-04 · true or false, with reasons

“UDP is not reliable, so the applications that use it always lose some data.”

<a id="v-l22-05"></a>
### V-L22-05 · matching

Match each service to its most typical transport.

| Service | Transport |
| --- | --- |
| 1. SSH | a. UDP |
| 2. TFTP | b. TCP |
| 3. Syslog | |
| 4. HTTP | |

<a id="v-l22-06"></a>
### V-L22-06 · calculation

A client has sent data starting from byte 1001; the server acknowledges with ack = 2461. How many bytes has the server received in order, and which byte does it expect now?

<a id="v-l22-07"></a>
### V-L22-07 · open answer

What is the TCP window for? What happens if the receiver reduces it?

<a id="v-l22-08"></a>
### V-L22-08 · review L21 · single choice

By default, traceroute on Linux sends UDP datagrams to high ports, where usually nobody is listening. What does the destination reply when it finally receives them?

- **A.** A SYN + ACK.
- **B.** An ICMP Destination Unreachable message, “port unreachable”.
- **C.** An ICMP Time Exceeded message.
- **D.** Nothing: UDP has no replies.

<a id="v-l22-09"></a>
### V-L22-09 · review L13 · scenario

Marta's PC (`192.168.10.23/24`) opens a TCP connection to `192.168.10.10`, port 5432 (the database of the shop software). Does the packet go to the gateway or directly to the server? Why?

<a id="v-l22-10"></a>
### V-L22-10 · review L07 · single choice

With encapsulation, what is the order of the headers in a frame that carries a web page, from the outside in?

- **A.** TCP, IP, Ethernet, HTTP
- **B.** Ethernet, IP, TCP, HTTP
- **C.** IP, Ethernet, TCP, HTTP
- **D.** HTTP, TCP, IP, Ethernet

---

<a id="l22_s"></a>
## 22.10 Explained solutions

<a id="s-v-l22-01"></a>
### Solution V-L22-01

**Correct answer: B.**

- **A.** They are the wrong way around.
- **B.** Correct: TCP 20 bytes (plus any options), UDP 8.
- **C.** The UDP header is much smaller.
- **D.** 40 bytes is the size of an IPv6 header, or of IPv4 + TCP together.

<a id="s-v-l22-02"></a>
### Solution V-L22-02

**Correct order: D, B, A, C.**

<a id="s-v-l22-03"></a>
### Solution V-L22-03

The **browser** receives it, more precisely the tab that opened the connection with source port 51735 (connection 2 in ES-L22-01). The PC knows from the **destination port, 51735**, which the system had assigned to that connection.

<a id="s-v-l22-04"></a>
### Solution V-L22-04

**False.** UDP **does not guarantee** delivery, but on a healthy network almost all packets arrive. And if reliability is needed, the application can build it itself: DNS repeats the query if no answer arrives, and QUIC does acknowledgments and retransmissions on top of UDP.

<a id="s-v-l22-05"></a>
### Solution V-L22-05

**1–b, 2–a, 3–a, 4–b.** SSH and HTTP over TCP; TFTP and syslog over UDP.

<a id="s-v-l22-06"></a>
### Solution V-L22-06

It has received in order the bytes from **1001 to 2460**: 2460 − 1001 + 1 = **1460** bytes (a full segment on Ethernet). Now it expects byte **2461**.

<a id="s-v-l22-07"></a>
### Solution V-L22-07

The **window** tells the sender how many bytes it can send without waiting for acknowledgments. This avoids two problems: waiting for an acknowledgment after every segment, and overwhelming a slow receiver. If the receiver **reduces** it (even down to zero), the sender slows down (or even stops) until the window opens up again. This is **flow control**.

<a id="s-v-l22-08"></a>
### Solution V-L22-08

**Correct answer: B.**

- **A.** SYN + ACK belongs to TCP.
- **B.** Correct: no program is listening on that port, and the destination reports it with an ICMP “port unreachable” message. This is how traceroute knows it has arrived.
- **C.** Time Exceeded is sent by the routers along the way.
- **D.** UDP has no replies of its own, but ICMP does.

Reread [21.4 in L21](L21_icmp_ping_traceroute.md#l21_4).

<a id="s-v-l22-09"></a>
### Solution V-L22-09

**Directly to the server.** `192.168.10.10` is on the same network, `192.168.10.0/24`: the destination is **local**. The port (5432) has nothing to do with this decision: the PC decides based on the **IP address**. The port matters only to the server, which uses it to deliver the data to the database. Reread [13.5 in L13](L13_ipv4.md#l13_5).

<a id="s-v-l22-10"></a>
### Solution V-L22-10

**Correct answer: B.**

- **A.** Ethernet is the outermost wrapper.
- **B.** Correct: Ethernet wraps IP, which wraps TCP, which wraps HTTP.
- **C.** IP is inside Ethernet, not outside it.
- **D.** This is the order from the inside out.

Reread [7.6 in L07](L07_protocolli_e_livelli.md#l07_6).

---

<a id="l22_k"></a>
## 22.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L22-01 | What is a port for? | Delivering the segment to the right program |
| K-L22-02 | The port ranges? | 0–1023 well-known, 1024–49151 registered, 49152–65535 dynamic |
| K-L22-03 | What identifies a connection? | Source IP and port, destination IP and port, protocol |
| K-L22-04 | The TCP three-way handshake? | SYN, SYN + ACK, ACK |
| K-L22-05 | TCP and UDP header sizes? | 20 bytes (minimum) and 8 bytes |
| K-L22-06 | What does a TCP ACK say? | The number of the next byte expected |
| K-L22-07 | What is the window for? | Flow control: how many bytes can be sent without waiting for an acknowledgment |
| K-L22-08 | When should you choose UDP? | When arriving right away matters more than everything arriving (voice, video), or for short messages |
| K-L22-09 | Ports for SSH, DNS, DHCP, HTTP, HTTPS? | 22, 53, 67/68, 80, 443 |
| K-L22-10 | Ports for FTP, Telnet, SMTP, TFTP, NTP, SNMP, syslog? | 20/21, 23, 25, 69, 123, 161/162, 514 |

---

<a id="l22_f"></a>
## Lesson sources

- W. Eddy (ed.), *Transmission Control Protocol (TCP)*, RFC 9293, 2022.
- J. Postel, *User Datagram Protocol*, RFC 768, 1980.
- M. Cotton et al., *IANA Procedures for the Management of the Service Name and Transport Protocol Port Number Registry*, RFC 6335, 2011 (port ranges); IANA port number registry.
- J. Iyengar, M. Thomson (eds.), *QUIC*, RFC 9000, 2021; RFC 9114 (HTTP/3).
- Documentation from Microsoft (dynamic port range) and for the Linux kernel (`ip_local_port_range`).
- Cisco, official exam topics for 200-301 v2.0: a background topic, taken for granted by several objectives.

The sequence numbers in the examples are small to make them easy to read: in reality the initial number is random and is usually very large.

---

[← Lesson 21 · ICMP, ping, traceroute, and Neighbor Discovery](L21_icmp_ping_traceroute.md) · [Contents](../README.md#contents) · [Lesson 23 · The client: configuring and checking →](L23_client.md)
