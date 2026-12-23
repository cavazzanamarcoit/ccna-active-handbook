<a id="l21"></a>
# Lesson 21 · ICMP, ping, traceroute, and Neighbor Discovery

*Part III · Addresses and destinations*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural break is after section 21.4. |
| **You need** | A notebook and the terminal on your computer, with an Internet connection. |
| **Before this lesson** | [L19 IPv6: prefixes and address assignment](L19_ipv6_prefissi.md) (SLAAC, Router Advertisements) and [L20 ARP](L20_arp.md) (from IP to MAC, MAC and IP at each hop). |
| **CCNA v2.0 exam** | 2.4 and troubleshooting in general: interpreting `ping` and `traceroute` (including the Cisco IOS symbols), the TTL, and ICMP messages; the role of Neighbor Discovery in IPv6. |

**By the end of this lesson, you will be able to:**

1. explain what **ICMP** is and recognize its main messages;
2. read the result of a **ping**: reply, timeout, unreachable destination, TTL, times, and Cisco's `!`, `.`, and `U` symbols;
3. explain how **traceroute** uses the **TTL**, and read its lines, including the ones with asterisks;
4. tell the difference between “it doesn't answer ping” and “it's off”;
5. describe **Neighbor Discovery** in IPv6: RS, RA, NS, NA, the solicited-node multicast address, and the check for duplicates.

---

<a id="l21_1"></a>
## 21.1 Today's problem: “ping gets no answer, so it's down, right?”

The **Valle Verde Farm Cooperative** runs its business on an online application hosted by a supplier. One Monday, the office staff cannot open it. The manager, who has read a thing or two online, opens the terminal:

```
C:\> ping shopapp.valleverde.example
Pinging shopapp.valleverde.example [203.0.113.120] with 32 bytes of data:
Request timed out.
Request timed out.
Request timed out.
Request timed out.
```

Then comes an angry call to the supplier: “Your server is off!” The supplier answers calmly: “The server is on and working: two hundred customers are using it right now. And it hasn't answered ping for years. That's our choice.”

Who is right? And if the server is working, why can't the staff open the application? By the end of the lesson, you will know how to use ping and traceroute as tools, not as oracles.

<a id="l21_p"></a>
### Take a guess

<a id="p-l21-01"></a>
**Take a guess · P-L21-01** · *prediction*

A server does not answer ping. What can you conclude with certainty?

- **A.** That it is off.
- **B.** That the cable plugged into your network card is broken.
- **C.** Nothing certain: it may be off, unreachable, or configured not to answer.
- **D.** That DNS is not working.

<a id="p-l21-02"></a>
**Take a guess · P-L21-02** · *prediction*

Traceroute can discover, one by one, the routers that a packet passes through. How does it do it?

- **A.** It asks each router for the list of the routers that come next.
- **B.** It reads the path written in the destination's reply packet.
- **C.** It looks up a public list of the routers on the Internet.
- **D.** It sends packets with longer and longer “lifetimes”: each router that sees one expire reports it.

The answers will come in sections 21.3 and 21.4.

<a id="l21_r"></a>
### What you need to know already

<a id="r-l21-01"></a>
**Quick check · R-L21-01**

As a packet travels through several routers, what stays the same: the MAC addresses or the IP addresses?

<details>
<summary>Feedback</summary>

The **IP addresses** (unless there is NAT). The MAC addresses change on every hop. Reread [20.5 in L20](L20_arp.md#l20_5).

</details>

<a id="r-l21-02"></a>
**Quick check · R-L21-02**

In IPv6, what replaces broadcast? And who gives a PC its prefix when it uses SLAAC?

<details>
<summary>Feedback</summary>

**Multicast** (for example `ff02::1`). The prefix comes from the **Router Advertisement** (RA). Reread [18.5 in L18](L18_ipv6.md#l18_5) and [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

</details>

---

<a id="l21_2"></a>
## 21.2 ICMP: IP's service messages

IP delivers packets, but it has no way of saying “something went wrong”. That is why **ICMP** (*Internet Control Message Protocol*) exists: a small protocol that travels **inside** IP packets and is used to report errors and to troubleshoot. It does not carry user data: it carries **news about the network**.

<a id="t-l21-01"></a>
**Table 21.1 · T-L21-01** · the ICMP messages (IPv4) you need to know

| Type | Name | Who sends it and when |
| --- | --- | --- |
| 8 | **Echo Request** | whoever runs `ping`: “are you there?” |
| 0 | **Echo Reply** | the destination: “I'm here” |
| 3 | **Destination Unreachable** | a router or the host itself: “I can't deliver this”. It has codes: network unreachable, host unreachable, port unreachable, prohibited by the administrator… |
| 11 | **Time Exceeded** | a router: “the packet expired (TTL reached zero) before it arrived” |
| 5 | **Redirect** | a router: “there is a better path to that destination, use this other router” |

IPv6 has **ICMPv6**, with the same jobs and different numbers (Echo Request 128, Echo Reply 129, …), plus one extra job: **Neighbor Discovery** (section 21.6).

**The TTL.** Every IPv4 packet has a **TTL** field (*Time To Live*); in IPv6 it is called *Hop Limit*. The sender sets it to an initial value, and **every router** that forwards the packet **lowers it by 1**. If it reaches **0**, the router **discards** the packet and sends a **Time Exceeded** back to the sender. This keeps a packet from going around forever if a routing mistake creates a loop.

The typical initial values: **128** for Windows, **64** for Linux and macOS; many network devices, usually including Cisco's, start from **255**, the highest value possible.

---

<a id="l21_3"></a>
## 21.3 Reading a ping

`ping` sends a few **Echo Requests** and waits for the **Echo Replies**. What can happen?

<a id="t-l21-02"></a>
**Table 21.2 · T-L21-02** · the possible results of a ping

| Result (Windows) | What it means | Where to look |
| --- | --- | --- |
| `Reply from 203.0.113.50: bytes=32 time=18ms TTL=54` | the destination answered | nothing to fix: ICMP works all the way to the destination |
| `Request timed out.` | no reply within the waiting time | destination off, path broken, **or ICMP blocked** by a firewall |
| `Reply from 192.168.10.23: Destination host unreachable.` | it is **your own PC** (or your router) saying that it cannot deliver the packet | if the reply comes from your PC: usually nobody answered its ARP request. Check the destination if it is on your network, or the **gateway** if the destination is outside. If the reply comes from a router: that router cannot reach the destination |
| `Ping request could not find host …` | the name was not translated into an IP address | name translation, that is, **DNS** (L44). First ping an IP address: if that gets no answer either, the network itself may be the problem |

**The TTL in the reply tells you something more.** If you receive `TTL=54`, the server probably started from 64 (Linux), and the reply passed through 64 − 54 = **10** routers. With `TTL=118`, it is probably a Windows machine 10 routers away. It is an estimate, but a useful one.

**On Cisco devices**, ping shows one symbol for each packet:

| Symbol | Meaning |
| --- | --- |
| `!` | reply received |
| `.` | no reply within the waiting time |
| `U` | a “destination unreachable” message was received |

```
Router# ping 192.168.10.10
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.10.10, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/2 ms
```

A dot at the start followed by four `!` is a classic: the first packet was lost while the router was doing ARP (L20), and the others arrived.

Here is the answer to **P-L21-01**: it is **C**. A ping with no reply does **not** prove that the server is off (**A**): many servers and firewalls **discard** Echo Requests by choice, to avoid being discovered or to cut down on noise. It does not tell you where the problem is either (**B**): it could be anywhere along the path. And DNS (**D**) has nothing to do with the missing reply: the name was translated into `203.0.113.120`, so the problem, if there is one, is somewhere else.

<a id="q-l21-01"></a>
**Stop and try · Q-L21-01** · *single choice*

You run a ping from a Cisco router and get `U.U.U`. What does it mean?

- **A.** All is well: `U` stands for “up”.
- **B.** The destination answered three packets out of five.
- **C.** Some packets got a “destination unreachable” message; the others got no reply.
- **D.** The ping was interrupted by the user.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** `U` stands for *unreachable*.
- **B.** Replies are shown as `!`.
- **C.** Correct: a router (often one along the path) is reporting that it cannot deliver the packet. The dots in between are typical: many routers limit how many error messages they send per second.
- **D.** Interrupting a ping does not produce these symbols.

</details>

---

<a id="l21_4"></a>
## 21.4 Traceroute: the path, router by router

Traceroute uses the TTL in a clever way.

1. It sends a packet with **TTL = 1**. The first router receives it, lowers the TTL to 0, discards the packet, and answers with a **Time Exceeded**. The sender now knows the address of the **first** router.
2. It sends a packet with **TTL = 2**. The first router forwards it (TTL 1); the second discards it and answers. Now the sender knows the **second** one.
3. And so on, raising the TTL by 1 each time, until the **destination** answers.

At each step it usually sends **three** packets, and shows the three times.

Here is the answer to **P-L21-02**: it is **D**. The packets have a longer and longer “lifetime” (the TTL), and each router that sees one expire reports it with a Time Exceeded. Routers do not hand out lists of the routers that come next (**A**), the path is not written in the reply packet (**B**), and there is no public list of routers (**C**).

<a id="f-l21-01"></a>
**Figure 21.1**

![The PC sends packets with an increasing TTL. The first expires at the first router, which answers with a Time Exceeded message; the second expires at the second router; and so on, until a packet reaches the destination, which answers. The list of answers is the path.](../figure/L21/F-L21-01.svg)

Traceroute sends packets with TTL 1, 2, 3…: each one expires one router further along, and that router reports it.

The figure shows a simplified case: there are three routers, they all answer, and the server is at the fourth step. A real path can be longer and have silent stretches. Here is the traceroute from Marta's PC to the cooperative's server:

```
C:\> tracert 203.0.113.120

Tracing route to 203.0.113.120 over a maximum of 30 hops

  1     1 ms     1 ms     1 ms  192.168.10.1
  2     8 ms     7 ms     8 ms  198.51.100.38
  3     9 ms     9 ms    10 ms  198.51.100.9
  4     *        *        *     Request timed out.
  5    18 ms    17 ms    18 ms  203.0.113.1
  6     *        *        *     Request timed out.
  7     *        *        *     Request timed out.
  …
```

How to read it:

- line 1: the office gateway. Very low times: it is one step away;
- line 2: the provider's first router, at the other end of the garage's line;
- line 4: a router that, by choice, **does not answer** with Time Exceeded messages. The asterisks are **not** a fault: line 5 answers, so the packets are getting through;
- from line 6 on: asterisks **all the way to the end**. Either the path is broken after `203.0.113.1`, or the destination (like the server in today's problem) does not answer traceroute packets. Without other evidence, you cannot tell.

**The commands:** `tracert` on Windows, `traceroute` on macOS, Linux, and Cisco IOS (on Linux, if it is missing, `tracepath`). Watch out for one difference: Windows `tracert` uses ICMP Echo Requests, while `traceroute` on Linux, macOS, and Cisco IOS uses UDP packets by default. A firewall can let one kind through and block the other, so two systems can show different results for the same destination.

> **Break.** If you need one, stop here. When you come back, explain out loud: what does a router do when the TTL reaches zero? What does a line of asterisks mean when the lines after it show replies?

---

<a id="l21_5"></a>
## 21.5 Back to the cooperative

<a id="es-l21-01"></a>
**Worked example · ES-L21-01** · using the tools the right way

1. **Does the name work?** Ping translated `shopapp.valleverde.example` into `203.0.113.120`. Be careful, though: the PC and the modem remember recent translations for a while (the DNS **cache**, L44). The staff had been using the application until shortly before, so the translation may come from memory and does not prove that DNS can reach the Internet.
2. **Ping gets no answer.** On its own this proves nothing: the supplier says that the server does not answer ping by choice. You need to check with other tools.
3. **Traceroute** from the cooperative's PC: the replies stop right after the gateway: `192.168.1.1` answers, then asterisks all the way down. From a phone on the mobile network, instead, traceroute gets as far as `203.0.113.1` (the supplier's router), and the application opens in the browser.
4. **Conclusion:** the server works (it opens from the phone); the problem is between the cooperative and the Internet. One more check: does the gateway answer ping? Yes. Does a well-known address on the Internet, for example `1.1.1.1`, answer? **No**, and other sites do not answer either. The **cooperative's Internet line** is down.
5. **The culprit:** since the mid-morning thunderstorm, the line light on the fiber modem has been red. The call to make is to the cooperative's Internet provider, not to the application's supplier.

**The reasoning in brief:** try **several tools** and **several destinations**. A missing reply is not proof; a comparison (yes from the phone, no from the office; yes to the gateway, no to the Internet) is.

<a id="cg-l21-01"></a>
**Guided case · CG-L21-01** · four pings, one hypothesis

Marta's PC cannot open any website. From that PC, the technician tries four pings. Complete the reasoning.

| Ping to | Result | What you can conclude |
| --- | --- | --- |
| `127.0.0.1` | reply | **________** |
| `192.168.10.1` (gateway) | reply | **________** |
| `1.1.1.1` (Internet) | reply | **________** |
| `www.supplier.example` | “could not find host” | **________** |

What is the most likely problem? **________**

<details>
<summary>Feedback</summary>

| Ping to | Result | What you can conclude |
| --- | --- | --- |
| `127.0.0.1` | reply | the PC's network software works |
| `192.168.10.1` | reply | cable, network card, address, and local network work |
| `1.1.1.1` | reply | the gateway and the Internet line work |
| `www.supplier.example` | “could not find host” | the name is not being translated |

Most likely problem: **DNS**. The name server configured on the PC is wrong or is not answering (L44). This is the “from near to far” troubleshooting ladder: every step that works rules out one part of the problem.

</details>

---

<a id="l21_6"></a>
## 21.6 Neighbor Discovery: ARP and much more, in IPv6

In IPv6, ICMPv6 has a job that in IPv4 was split between ARP and various other mechanisms: **Neighbor Discovery** (NDP). It uses five messages.

<a id="t-l21-03"></a>
**Table 21.3 · T-L21-03** · the Neighbor Discovery messages

| Message | ICMPv6 type | What it is for | IPv4 equivalent |
| --- | --- | --- | --- |
| **Router Solicitation** (RS) | 133 | “are there any routers?” (to `ff02::2`) | — |
| **Router Advertisement** (RA) | 134 | “I'm a router: here is the prefix, here are the M and O flags” (to `ff02::1`, L19) | part of DHCP |
| **Neighbor Solicitation** (NS) | 135 | “who has this IPv6 address? Tell me your MAC” | ARP request |
| **Neighbor Advertisement** (NA) | 136 | “that's me, here is my MAC” | ARP reply |
| **Redirect** | 137 | “for that destination, use another router” | ICMP Redirect |

**No broadcast: the solicited-node multicast address.** An ARP request disturbs **everyone**. An NS, instead, goes to a very specific multicast address, the **solicited-node multicast** address: `ff02::1:ff` followed by the **last 6 hex digits** (24 bits) of the address you are looking for. Every device joins the groups that match its own addresses, so in practice only the intended device opens the message.

<a id="es-l21-02"></a>
**Worked example · ES-L21-02** · which group does the NS go to?

Marta's PC is looking for the MAC address of the shop server, whose IPv6 address is `2001:db8:4f2a:1010::10`.

1. Last 6 hex digits (24 bits) of the address: written in full, the last group is `0010` and the one before it is `0000`. The last 6 digits are therefore `00` `0010` → `00:0010`.
2. Solicited-node multicast: `ff02::1:ff` + `00:0010` → **`ff02::1:ff00:10`**.

And for the printer, with the EUI-64 address `2001:db8:4f2a:1010:a65e:60ff:fe0b:3c9f` (L19)? Last 6 hex digits: `0b` `3c9f` → **`ff02::1:ff0b:3c9f`**.

**The reasoning in brief:** `ff02::1:ff` + the last 24 bits of the address you are looking for.

**Duplicate Address Detection (DAD).** Before using a unicast IPv6 address, for example one built with SLAAC (L19), the device sends an NS **for its own address**, with source `::` (the address being checked cannot be used yet). If someone answers with an NA, the address is already in use, and the device does not adopt it. The matching check in IPv4 is the **ARP Probe**: an ARP request for the address the device would like to use, with sender IP `0.0.0.0`. The gratuitous ARP from L20, instead, announces an address that the device is already using: it can reveal a conflict, but only after the fact.

**The neighbor table.** It is like the ARP table: `netsh interface ipv6 show neighbors` on Windows, `ndp -a` on macOS, `ip -6 neigh` on Linux; on Cisco IOS, `show ipv6 neighbors`.

<a id="q-l21-02"></a>
**Stop and try · Q-L21-02** · *matching*

Match each message with its purpose.

| Message | Purpose |
| --- | --- |
| 1. RS | a. Announce a prefix and the presence of a router |
| 2. RA | b. Ask for the MAC address of an IPv6 neighbor |
| 3. NS | c. Answer with its own MAC address |
| 4. NA | d. Ask whether there are any routers |

<details>
<summary>Feedback</summary>

**1–d, 2–a, 3–b, 4–c.**

</details>

---

<a id="l21_7"></a>
## 21.7 Ping and traceroute from your computer

<a id="a-l21-01"></a>
**Activity · A-L21-01** · from near to far

Run these in order, and note the results and times. On macOS and Linux, add `-c 4` to ping.

1. `ping 127.0.0.1`
2. `ping` your gateway (A-L13-01)
3. `ping 1.1.1.1`
4. `ping` a site you use often, by name
5. `tracert 1.1.1.1` (Windows) or `traceroute 1.1.1.1` (macOS, Linux)

For step 4, use the TTL to estimate how many routers the reply passed through. For step 5, count the hops and look for lines with asterisks.

<details>
<summary>What to expect</summary>

Times that grow from step 1 to step 4: less than a millisecond, a few milliseconds, then ten milliseconds or more. The TTL of replies from the Internet is often between 50 and 60 (started from 64) or between 110 and 120 (started from 128). Traceroute to `1.1.1.1` usually takes only a few hops, because that service has servers close to almost everyone (it is an **anycast** address, L18). Lines of asterisks in the middle are normal; if step 3 gets a reply and step 4 says “could not find host”, the problem is DNS.

Some sites do not answer ping: that is not a fault.

</details>

<a id="ct-l21-01"></a>
**Your turn · CT-L21-01** · the office where the Internet keeps stalling

A customer complains that the Internet keeps freezing and starting again. A ping to the gateway shows:

```
Reply from 192.168.1.1: bytes=32 time=1ms TTL=64
Reply from 192.168.1.1: bytes=32 time=245ms TTL=64
Request timed out.
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=310ms TTL=64
Request timed out.
```

What can you conclude, and where do you look?

<details>
<summary>Solution</summary>

The problem is **nearby**: even to the **gateway**, just one step away, the times vary widely (from 1 to 310 ms) and packets are lost. On a healthy wired local network, times to the gateway stay steady, under a few milliseconds. The typical causes are between the PC and the gateway:

- weak **Wi-Fi** or interference (the most common cause: Part VII);
- a faulty **cable** or port (CRC errors, L11; duplex mismatch, L26);
- an overloaded gateway, or a **queue** filled by a heavy transfer (L06).

First step: repeat the ping from a **wired** PC. If the result is clean, the culprit is the first PC's Wi-Fi; if not, look at the gateway and the load on the network. A good answer recognizes that the problem is **local**, before you even get to the Internet.

</details>

---

<a id="l21_8"></a>
## 21.8 Explain it in your own words

<a id="e-l21-01"></a>
**Explain it in your own words · E-L21-01** · *open answer*

Explain to the cooperative's manager, in 5–7 lines, why “it doesn't answer ping” did not mean “the server is off”, and how the real fault was found. Use the words ping, firewall, and comparison.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that many servers and **firewalls** discard **pings** by choice;
- says that a missing reply, on its own, does not tell you whether the server is off, unreachable, or just silent;
- explains that the fault was found with a **comparison** (from the phone the server worked; from the office nothing answered beyond the gateway).

**Example:** “A ping is like ringing a doorbell: if nobody opens, you don't know whether the house is empty or they just don't open to strangers. Many firewalls discard pings by choice, and many servers, like the application's, are set up not to answer them. To find out, we made a comparison: the application opened from the phone, so the server was on; from the office not even 1.1.1.1 answered, while our own router did. The fault was our Internet line, not the supplier.”

</details>

---

<a id="l21_r2"></a>
## Summary

- **ICMP** carries news about the network inside IP packets: Echo Request (8) / Reply (0), Destination Unreachable (3), Time Exceeded (11), Redirect (5). In IPv6: **ICMPv6**.
- **TTL** (IPv6: Hop Limit): every router lowers it by 1; at 0 the packet is discarded and a Time Exceeded goes back. Typical initial values: Windows 128, Linux and macOS 64.
- **Ping:** reply, “request timed out” (ICMP may be blocked!), “destination host unreachable” (who says so?), “could not find host” (DNS). Cisco: `!` reply, `.` no reply in time, `U` unreachable.
- **No reply to ping does not prove that a host is off.** Compare tools and destinations.
- **Traceroute:** increasing TTL; each router that sees the packet expire answers. Asterisks in the middle with replies after them = a silent router, not a fault. `tracert` (Windows, ICMP), `traceroute` (macOS, Linux, and Cisco IOS, UDP).
- **Neighbor Discovery** (ICMPv6): RS 133, RA 134, **NS 135**, **NA 136**, Redirect 137. An NS goes to the **solicited-node multicast** address `ff02::1:ff` + last 24 bits. **DAD:** an NS for the device's own address, from `::`.

---

<a id="l21_v"></a>
## 21.9 Lesson quiz

Ten questions; the last three review L14, L19, and L20. Note how sure you are of each answer, then check in section 21.10.

<a id="v-l21-01"></a>
### V-L21-01 · single choice

A router receives a packet with TTL = 1 that has to be forwarded to another network. What does it do?

- **A.** It forwards it with TTL = 0.
- **B.** It forwards it with TTL = 1, because the value is still valid.
- **C.** It sends the packet back to the sender.
- **D.** It discards it and sends a Time Exceeded to the sender.

<a id="v-l21-02"></a>
### V-L21-02 · scenario

A ping reply arrives with `TTL=113`. What value did it probably start from, and how many routers did it pass through?

<a id="v-l21-03"></a>
### V-L21-03 · single choice

On a Cisco router, ping shows `!!!!!`. What does it mean?

- **A.** Five replies received
- **B.** Five errors
- **C.** Five packets with no reply within the waiting time
- **D.** Five unreachable destinations

<a id="v-l21-04"></a>
### V-L21-04 · read an output

```
  1    <1 ms   <1 ms   <1 ms  192.168.10.1
  2     9 ms    8 ms    9 ms  198.51.100.38
  3     *       *       *     Request timed out.
  4    15 ms   14 ms   15 ms  198.51.100.77
  5    16 ms   16 ms   15 ms  203.0.113.80
```

Is there a fault at hop 3? Give your reasons.

<a id="v-l21-05"></a>
### V-L21-05 · true or false, with reasons

“The ping message ‘could not find host’ means that the network cable is unplugged.”

<a id="v-l21-06"></a>
### V-L21-06 · calculation

Write the solicited-node multicast address for the address `fe80::91c4:7e2:3b5a:c08d`.

<a id="v-l21-07"></a>
### V-L21-07 · open answer

Why does Neighbor Discovery use the solicited-node multicast address instead of a message to everyone, as ARP does?

<a id="v-l21-08"></a>
### V-L21-08 · review L20 · single choice

A Cisco router has just restarted. A ping to a host that is on the directly connected network, and has been running for hours, shows `.!!!!`. What is the most likely cause of the first dot?

- **A.** The host was off when the first packet was sent.
- **B.** The router was still looking for the host's MAC address with ARP.
- **C.** The first ping is always a test.
- **D.** The TTL of the first packet was 0.

<a id="v-l21-09"></a>
### V-L21-09 · review L19 · single choice

Which ICMPv6 message carries the prefix used by SLAAC?

- **A.** Neighbor Solicitation
- **B.** Neighbor Advertisement
- **C.** Router Advertisement
- **D.** Echo Reply

<a id="v-l21-10"></a>
### V-L21-10 · review L14 · scenario

In a customer's traceroute, the second hop has the address `100.72.5.1`. What does this address tell you about their provider?

---

<a id="l21_s"></a>
## 21.10 Explained solutions

<a id="s-v-l21-01"></a>
### Solution V-L21-01

**Correct answer: D.**

- **A.** A packet with TTL 0 is never forwarded.
- **B.** A router always lowers the TTL before forwarding.
- **C.** The packet is not sent back: an ICMP message is sent instead.
- **D.** Correct: the TTL drops to 0, the packet is discarded, and the sender receives a Time Exceeded. This is what traceroute is built on.

<a id="s-v-l21-02"></a>
### Solution V-L21-02

Probably from **128** (a Windows system): 128 − 113 = **15** routers. It is an estimate: the initial value does not travel in the packet; you work it out from the typical values.

<a id="s-v-l21-03"></a>
### Solution V-L21-03

**Correct answer: A.**

- **A.** Correct.
- **B.** Errors show up as `U` or `.`.
- **C.** Those would be dots.
- **D.** Those would be `U`.

<a id="s-v-l21-04"></a>
### Solution V-L21-04

**No.** The router at hop 3 does not answer traceroute packets (by choice or because it limits its replies), but hops 4 and 5 do answer: the packets **pass through** it. The destination `203.0.113.80` was reached.

<a id="s-v-l21-05"></a>
### Solution V-L21-05

**False.** “Could not find host” means that the **name** was not translated into an IP address: name translation (**DNS**) did not work. With the cable unplugged DNS would not work either, of course, but the message alone does not prove that the cable is the cause: you need to try pinging an **IP address**, for example the gateway.

<a id="s-v-l21-06"></a>
### Solution V-L21-06

Last 6 hex digits: from the second-to-last group, `3b5a`, take the last two, `5a`; then add the whole last group, `c08d` → `5a:c08d`. Multicast address: **`ff02::1:ff5a:c08d`**.

<a id="s-v-l21-07"></a>
### Solution V-L21-07

Because a message to everyone forces **every** device to open it and discard it, which wastes work. A message to the solicited-node multicast address, instead, is opened in practice only by a device whose address ends with the same 24 bits as the address being looked for: usually just one. Modern network cards discard multicasts for groups they have not joined without disturbing the system.

<a id="s-v-l21-08"></a>
### Solution V-L21-08

**Correct answer: B.**

- **A.** The host had been on for hours.
- **B.** Correct: after the restart, the router's ARP table is empty. While it was waiting for the ARP reply, the router could not deliver the first Echo Request, which was lost.
- **C.** There is no such thing as a “test ping”.
- **D.** The TTL has nothing to do with it: the host is on the directly connected network.

Reread [20.4 in L20](L20_arp.md#l20_4).

<a id="s-v-l21-09"></a>
### Solution V-L21-09

**Correct answer: C.**

- **A.** An NS asks for a neighbor's MAC address.
- **B.** An NA answers with the MAC address.
- **C.** Correct.
- **D.** An Echo Reply is the answer to a ping.

Reread [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

<a id="s-v-l21-10"></a>
### Solution V-L21-10

`100.72.5.1` is in `100.64.0.0/10` (from 100.64 to 100.127), the **providers' shared address space**: it is a **clue** that the provider uses **CGNAT**, which puts many customers behind one public address. To be sure, check the WAN address of the customer's modem-router: if it is also in `100.64.0.0/10` (or private), the customer does not have a public address of their own. Reread [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

---

<a id="l21_k"></a>
## 21.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L21-01 | ICMP types of Echo Request, Echo Reply, Unreachable, Time Exceeded? | 8, 0, 3, 11 |
| K-L21-02 | What does a router do when the TTL reaches 0? | It discards the packet and sends a Time Exceeded |
| K-L21-03 | Typical initial TTLs of computers? | Windows 128, Linux/macOS 64 |
| K-L21-04 | Cisco ping symbols? | `!` reply, `.` no reply in time, `U` unreachable |
| K-L21-05 | Does a ping with no reply prove that the host is off? | No: it may be unreachable, or ICMP may be filtered |
| K-L21-06 | How does traceroute work? | Increasing TTL; each router that sees it expire answers with a Time Exceeded |
| K-L21-07 | The five NDP messages and their types? | RS 133, RA 134, NS 135, NA 136, Redirect 137 |
| K-L21-08 | Solicited-node multicast address? | `ff02::1:ff` + last 24 bits of the address |
| K-L21-09 | What is DAD? | An NS for the device's own address (source `::`) to detect duplicates |

---

<a id="l21_f"></a>
## Lesson sources

- J. Postel, *Internet Control Message Protocol*, RFC 792, 1981.
- A. Conta et al., *ICMPv6*, RFC 4443, 2006.
- T. Narten et al., *Neighbor Discovery for IPv6*, RFC 4861, 2007; RFC 4862 (DAD).
- S. Cheshire, *IPv4 Address Conflict Detection*, RFC 5227, 2008 (ARP Probe and gratuitous ARP).
- R. Braden, *Requirements for Internet Hosts*, RFC 1122, 1989 (§ 2.3.2.2: the first packet lost during ARP).
- Cisco, *Troubleshooting Incomplete Adjacencies with CEF* (document 17812, June 7, 2006): the first ping packet and the ARP request. https://www.cisco.com/c/en/us/support/docs/ip/express-forwarding-cef/17812-cef-incomp.html.
- Cisco, *Understand Ping and Traceroute Commands* (document 12778, September 3, 2026): meaning of the symbols.
- Microsoft, documentation for `ping` and `tracert`.
- Cisco, official exam topics for 200-301 v2.0: objective 2.4.

The Valle Verde Farm Cooperative is fictional. The Windows messages are those of the English version and may vary slightly between versions.

---

[← Lesson 20 · ARP: from IP to MAC](L20_arp.md) · [Contents](../README.md#contents) · [Lesson 22 · TCP and UDP →](L22_tcp_udp.md)
