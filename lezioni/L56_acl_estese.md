<a id="l56"></a>
# Lesson 56 · Extended ACLs

*Part VIII · Defending the network*

| | |
| --- | --- |
| **Time** | About two hours, including the lab. The natural place for a break is after section 56.5. |
| **You need** | A notebook, and Packet Tracer for the lab in 56.9. |
| **Before this lesson** | [L22 TCP and UDP](L22_tcp_udp.md) (ports, SYN and ACK flags) and [L55 Standard ACLs](L55_acl_standard.md#l55) (wildcards, order of the entries, implicit `deny`). |
| **CCNA v2.0 exam** | 4.6: configure and verify IPv4 access control lists (ACLs), including extended, numbered, and named ones. |

**By the end of this lesson, you will be able to:**

1. read and write an entry in an **extended ACL**: protocol, source, destination, and ports;
2. use the port operators `eq`, `neq`, `gt`, `lt`, and `range`, and the keyword `established`;
3. configure **numbered** (100–199, 2000–2699) and **named** extended ACLs, and edit them with **sequence numbers**;
4. choose **where** to apply an extended ACL (close to the source) and in which **direction**;
5. diagnose an ACL that **blocks too much**: forgotten DNS, DHCP, or ICMP, and return traffic;
6. recognize the main differences of an **IPv6** ACL.

---

<a id="l56_1"></a>
## 56.1 Today's problem: the shop software and nothing else

In L55 you used a standard ACL to keep the storeroom out of the office network. It works, but Marta forgot to tell Giorgio, and on Monday morning he turns up in the office, tablet in hand.

> “Since Friday the tablet hasn't been able to open the shop software. Do I have to keep a handwritten list of the parts that leave the storeroom?”

The shop software runs on the server `192.168.10.170`, in the office's VLAN 10. The office PCs use its client program; the storeroom tablets use its **web interface** instead, over HTTPS (port 443). Marta is clear: the storeroom must be able to use the shop software **from the browser**, but nothing else in the office. No shared folders, no office printer, no PCs.

The technician looks at you: “You won't get there with what you wrote in L55. You need an ACL that also looks at *where* the packet is going and *which service* it wants.”

<a id="l56_p"></a>
### Take a guess

<a id="p-l56-01"></a>
**Take a guess · P-L56-01** · *prediction*

With a **standard** ACL, can you let the storeroom tablets reach the shop server **only** on port 443, and block everything else toward the office?

- **A.** Yes: one `permit` entry with `host 192.168.10.170` is enough.
- **B.** No: a standard ACL looks only at the **source** address.
- **C.** Yes, if you choose the wildcard well.
- **D.** No: ACLs cannot filter traffic between two internal VLANs.

<a id="p-l56-02"></a>
**Take a guess · P-L56-02** · *prediction*

The new ACL will check source, destination, and port. Where is the best place to apply it on the router?

- **A.** Close to the destination: outbound on the office subinterface.
- **B.** On the interface toward the Internet.
- **C.** It makes no difference: the result is the same.
- **D.** Close to the source: inbound on the storeroom subinterface.

The answers are in sections 56.2 and 56.5.

<a id="l56_r"></a>
### What you need to know already

<a id="r-l56-01"></a>
**Quick check · R-L56-01**

What is the wildcard of the storeroom network, `192.168.10.192/28`? And of the office network, `192.168.10.160/27`?

<details>
<summary>Feedback</summary>

`/28` has the mask `255.255.255.240`, so the wildcard is **`0.0.0.15`**; `/27` has the mask `255.255.255.224`, so the wildcard is **`0.0.0.31`**. For each octet, the wildcard is 255 minus the octet of the subnet mask. Reread [55.3 in L55](L55_acl_standard.md#l55_3).

</details>

<a id="r-l56-02"></a>
**Quick check · R-L56-02**

Which transport protocol and port do HTTPS, DNS, and DHCP toward the server use?

<details>
<summary>Feedback</summary>

HTTPS: **TCP 443**. DNS: **UDP 53** (and TCP 53 for large responses). DHCP toward the server: **UDP 67** (the client receives on 68). Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

</details>

<a id="r-l56-03"></a>
**Quick check · R-L56-03**

A router compares a packet with the entries of an ACL. What happens at the first entry that matches? And if no entry matches?

<details>
<summary>Feedback</summary>

At the first match, the router applies `permit` or `deny` and **stops reading**. If no entry matches, the packet is dropped by the **implicit `deny`** at the end of every ACL. Reread [55.2 in L55](L55_acl_standard.md#l55_2).

</details>

---

<a id="l56_2"></a>
## 56.2 Anatomy of an extended entry

A standard ACL asks a single question: “where do you come from?”. An **extended ACL** asks many more, all in the same entry:

1. **which protocol** the packet carries (IP in general, TCP, UDP, ICMP, OSPF…);
2. **where it comes from** (source address and wildcard);
3. **where it is going** (destination address and wildcard);
4. for TCP and UDP, **which ports** (source, destination, or both);
5. a few extra options: ICMP message types, `established`, `log`.

Here is the entry that solves Giorgio's problem:

```
permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443
```

Read it from left to right: “**permit** the **TCP** segments that come from the **storeroom** network and go **to the shop server**, on **destination port 443**”.

So the answer to **P-L56-01** is **B**. A standard ACL sees only the source address: it can say “the storeroom, yes” or “the storeroom, no”, but never “the storeroom, yes, but only toward the shop server and only over HTTPS”. Writing `host 192.168.10.170` in a standard ACL (**A**) would describe the server as the **source**, not as the destination. No wildcard (**C**) can add a field that the entry does not have. And ACLs are perfectly able to filter traffic between VLANs (**D**): it passes through the router, which checks it like any other traffic.

<a id="f-l56-01"></a>
**Figure 56.1**

![An entry in an extended ACL divided into five parts: the action permit, the protocol tcp, the source 192.168.10.192 with wildcard 0.0.0.15, the destination host 192.168.10.170, and the port condition eq 443. Below, the fields of the IP and TCP headers that each part checks.](../figure/L56/F-L56-01.svg)

An entry in an extended ACL read from left to right: action, protocol, source, destination, port. Each field narrows down the traffic that the entry describes.

<a id="t-l56-01"></a>
**Table 56.1 · T-L56-01** · the fields of an extended entry

| Field | Examples | Notes |
| --- | --- | --- |
| Action | `permit`, `deny` | as in standard ACLs |
| Protocol | `ip`, `tcp`, `udp`, `icmp`, `ospf`, `esp`, or a number (0–255) | `ip` means “any IPv4 packet”, whatever it carries inside |
| Source | `192.168.10.192 0.0.0.15`, `host 192.168.10.175`, `any` | **always required**: there is no default wildcard, unlike in standard ACLs |
| Source port | `eq 53`, `gt 1023` | optional, only for `tcp` and `udp`, **right after the source** |
| Destination | `host 192.168.10.170`, `192.168.10.160 0.0.0.31`, `any` | **always required** |
| Destination port | `eq 443`, `range 20 21` | optional, only for `tcp` and `udp`, **right after the destination** |
| Options | `established`, ICMP type (`echo`, `echo-reply`…), `log` | at the end of the entry |

Two shortcuts you already know from L55: `host 192.168.10.170` means `192.168.10.170 0.0.0.0` (a single address), and `any` means `0.0.0.0 255.255.255.255` (all addresses).

> **Common mistake · `ip` and `tcp` entries in the wrong order.** `permit ip …` permits **everything**: TCP, UDP, ICMP, and the rest. If you write `deny tcp A B eq 23` first and then `permit ip A B`, you are saying “no Telnet, everything else is fine”. If you write the same entries the other way around, the `permit ip` entry catches Telnet too, and the `deny` entry never gets a match.

<a id="q-l56-01"></a>
**Stop and try · Q-L56-01** · *single choice*

Which entry describes “the office PCs pinging any destination”?

- **A.** `permit icmp 192.168.10.160 0.0.0.31 any echo`
- **B.** `permit icmp any 192.168.10.160 0.0.0.31 echo`
- **C.** `permit ip 192.168.10.160 0.0.0.31 any echo`
- **D.** `permit icmp 192.168.10.160 0.0.0.31 any echo-reply`

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the protocol is ICMP, the source is the office network, the destination is anything, and the type is `echo` (the ping request, L21).
- **B.** Source and destination are swapped: this entry describes pings **toward** the office.
- **C.** You cannot specify an ICMP type with `ip`: the router rejects the entry.
- **D.** `echo-reply` is the **reply** to a ping: this describes the office PCs answering, not asking.

</details>

---

<a id="l56_3"></a>
## 56.3 Ports: `eq`, `gt`, `lt`, `range`

With `tcp` and `udp` you can add a condition on the port. There are five operators.

<a id="t-l56-02"></a>
**Table 56.2 · T-L56-02** · the port operators

| Operator | Meaning | Example | Ports that match |
| --- | --- | --- | --- |
| `eq` | equal to | `eq 443` | 443 |
| `neq` | not equal to | `neq 23` | all except 23 |
| `gt` | greater than | `gt 1023` | 1024–65535 |
| `lt` | less than | `lt 1024` | 0–1023 |
| `range` | a range, both ends included | `range 20 21` | 20 and 21 |

Watch out: `gt` and `lt` **exclude** the number you write. `gt 1023` starts at 1024.

You can also write many well-known ports with a **name**, and IOS itself displays them that way: `www` (80), `domain` (53), `telnet` (23), `smtp` (25), `ftp` (21), `bootps` (67), `bootpc` (68), `tftp` (69), `ntp` (123). Other ports, such as 22 and 443, usually appear as numbers. You can always write the number: it is clearer and does not depend on the version.

**Where does the port go?** Right after the address it refers to. This is the most important point in this section.

```
permit tcp any eq 443 host 192.168.10.175
permit tcp host 192.168.10.175 any eq 443
```

The first entry describes segments with **source port** 443 going to Marta's PC: these are the **responses** from a web server. The second describes segments from Marta's PC with **destination port** 443: these are the **requests** to a web server. Same number, opposite meaning. Remember ES-L22-01? The browser uses a high, temporary port as its source port, and the server responds from source port 443.

> **Common mistake · The port next to the wrong address.** `permit tcp 192.168.10.192 0.0.0.15 eq 443 host 192.168.10.170` looks almost the same as Giorgio's entry, but it requires the tablet's **source** port to be 443. The tablet's browser uses a temporary port (for example 51734), so the entry never matches and the tablet stays locked out. IOS accepts the entry without complaint, because its syntax is correct.

<a id="q-l56-02"></a>
**Stop and try · Q-L56-02** · *multiple choice (more than one correct answer)*

The PC `192.168.10.176` (temporary port 50112) opens a TCP connection to `203.0.113.200`, port 443. Which entries match the **first segment** (the SYN)? Select all the correct answers.

- **A.** `permit tcp 192.168.10.160 0.0.0.31 any eq 443`
- **B.** `permit tcp any eq 443 192.168.10.160 0.0.0.31`
- **C.** `permit tcp host 192.168.10.176 host 203.0.113.200 gt 1023`
- **D.** `permit tcp 192.168.10.160 0.0.0.31 gt 1023 any range 440 450`
- **E.** `permit udp 192.168.10.160 0.0.0.31 any eq 443`

<details>
<summary>Feedback</summary>

**Correct answers: A, D.**

- **A.** Correct: the source is on the office network, the destination is anything, and the destination port is 443.
- **B.** This describes the **return** traffic: source port 443, destination the office.
- **C.** This requires a **destination** port greater than 1023, and 443 is not.
- **D.** Correct: the source port is 50112 (> 1023) and the destination port is 443, inside the range 440–450.
- **E.** The segment is TCP; a `udp` entry does not describe it (it would describe HTTP/3 over QUIC, L22).

</details>

---

<a id="l56_4"></a>
## 56.4 Numbered and named

Like standard ACLs, extended ACLs come in two forms.

**Numbered.** The number tells you the type: **100–199** and, for the range added later, **2000–2699**. Each entry is a global configuration command:

```
R1-GARAGE(config)# access-list 110 remark Storeroom: only the shop software via web
R1-GARAGE(config)# access-list 110 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443
R1-GARAGE(config)# access-list 110 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31
R1-GARAGE(config)# access-list 110 permit ip any any
```

**Named.** You enter a dedicated mode, using a name that explains the purpose, and write the entries without repeating the name. This is the form you will use at the garage:

```
R1-GARAGE(config)# ip access-list extended STOREROOM-IN
R1-GARAGE(config-ext-nacl)# remark Storeroom: only the shop software via web
R1-GARAGE(config-ext-nacl)# permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443
R1-GARAGE(config-ext-nacl)# deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31
R1-GARAGE(config-ext-nacl)# permit ip any any
R1-GARAGE(config-ext-nacl)# exit
```

<a id="es-l56-01"></a>
**Worked example · ES-L56-01** · the storeroom ACL, entry by entry

Marta's request, turned into ACL entries:

| Requirement | Entry | Why here |
| --- | --- | --- |
| The tablets open the shop software in the browser | `10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443` | it is the exception: it must come **before** the ban |
| Nothing else toward the office | `20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31` | `ip`: any protocol toward the office's `/27` network |
| Everything else as before (Internet; the DNS on R1, `192.168.10.205`; DHCP) | `30 permit ip any any` | without this entry, the implicit `deny` would block the Internet too |

Try the table with three packets from a tablet, `192.168.10.196`:

1. to `192.168.10.170`, TCP 443: it matches entry 10, **permitted**;
2. to `192.168.10.170`, TCP 445 (shared folders): it does not match entry 10 (different port), it matches entry 20, **dropped**;
3. to `203.0.113.200`, TCP 443 (the garage's website): this is not the office, so neither entry 10 nor entry 20 matches; it matches entry 30, **permitted**.

**The reasoning in brief:** first the precise exceptions, then the general ban, and finally (if needed) the permission for everything else. Each requirement becomes an entry, and the order matters.

**Sequence numbers.** In named ACLs each entry gets a number: 10, 20, 30… You use these numbers to edit the ACL without rewriting it.

```
R1-GARAGE(config)# ip access-list extended STOREROOM-IN
R1-GARAGE(config-ext-nacl)# 15 permit icmp 192.168.10.192 0.0.0.15 host 192.168.10.170 echo
R1-GARAGE(config-ext-nacl)# no 30
R1-GARAGE(config-ext-nacl)# 30 permit ip any any
```

Entry 15 ends up **between** 10 and 20; `no 30` deletes only entry 30. (This is just an example: before you apply the ACL, remove entry 15 with `no 15`, because Marta did not ask for ping.) If you run out of room (for example, entries 10, 11, and 12 leave no free number between them), `ip access-list resequence STOREROOM-IN 10 10` renumbers everything, starting at 10 and going up in steps of 10. Numbered ACLs have sequence numbers too: you can edit them in the same way with `ip access-list extended 110`. If you use only the `access-list 110 …` form, however, every new entry goes **to the end**, and `no access-list 110` deletes the **whole** ACL.

> **Under the hood · Why named ACLs.** Two years from now, a name like `STOREROOM-IN` will tell whoever reads the configuration what the ACL is for and in which direction it is applied. A number will not. The two forms are equivalent for the router; named ACLs are easier for people, and `remark` adds a comment line that the router ignores.

<a id="q-l56-03"></a>
**Stop and try · Q-L56-03** · *single choice*

In the ACL `STOREROOM-IN` (entries 10, 20, 30), you also want the tablets to be able to print on the office printer `192.168.10.171`, TCP port 9100. What do you write?

- **A.** `40 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 9100`
- **B.** `access-list STOREROOM-IN permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 9100`
- **C.** `15 permit tcp host 192.168.10.171 eq 9100 192.168.10.192 0.0.0.15`
- **D.** `15 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 9100`

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** At the end, after entry 20, it would never get a match: entry 20 has already dropped those packets.
- **B.** `access-list` needs a number; for a named ACL, you use `ip access-list extended STOREROOM-IN`.
- **C.** Here the printer is the source and 9100 is the source port: this describes the printer's responses, not the tablets' print jobs.
- **D.** Correct: it is an exception placed before the ban in entry 20.

</details>

---

<a id="l56_5"></a>
## 56.5 Where and in which direction

**In which direction.** You apply an ACL to an interface with `ip access-group`, stating the **direction** from the router's point of view: `in` for packets that **enter** the router through that interface, `out` for packets that **leave** through it.

```
R1-GARAGE(config)# interface GigabitEthernet0/0/1.20
R1-GARAGE(config-subif)# ip access-group STOREROOM-IN in
```

Each interface has room for **one** inbound and **one** outbound IPv4 ACL (plus one IPv6 ACL per direction). If you apply a second ACL in the same direction, it replaces the first.

**Where.** The classic rule:

- **extended** ACL → close to the **source** of the traffic you want to filter;
- **standard** ACL → close to the **destination** (L55).

The reason is the same, seen from two sides. An extended ACL describes the traffic precisely (source, destination, port): applied close to the source, it drops unwanted packets **right away**, before they cross the network, and touches nothing else. A standard ACL sees only the source: placed close to the source, it would block that sender toward **all** destinations.

So the answer to **P-L56-02** is **D**. At the garage, storeroom traffic enters the router through the subinterface `G0/0/1.20`: there, **inbound**, the ACL drops the forbidden packets as soon as they arrive. Applied outbound on the office subinterface (**A**), it would still work for this traffic, but the router would do all the routing work before throwing the packet away. It does make a difference (**C**): it changes how much traffic crosses the network and, as you will see shortly, which traffic gets checked. And traffic between the storeroom and the office never passes through the interface toward the Internet (**B**).

<a id="f-l56-02"></a>
**Figure 56.2**

![The router R1-GARAGE has an inbound ACL on the storeroom subinterface. An HTTPS request from the tablet to the shop server gets through thanks to entry 10; a request for the shared folders on the same server is dropped by entry 20; a request to the Internet gets through thanks to entry 30.](../figure/L56/F-L56-02.svg)

An extended ACL applied inbound on the storeroom subinterface: web requests to the shop software get through, everything else toward the office stops as soon as it enters the router, and the Internet stays open.

Three details about how ACLs work that make a difference on the exam and in real life:

- an **inbound** ACL also checks packets addressed **to the router itself** (DHCP, DNS if the router acts as a DNS server, SSH to the router, HSRP and OSPF messages);
- an **outbound** ACL does not check packets **generated by the router** (a ping started from the router gets through anyway);
- if you apply an ACL that **does not exist** to an interface (a mistyped name), IOS filters nothing: all traffic gets through, with no warning.

**Before you apply it at the garage, there are two loose ends from L55.**

*First: the old ACL.* `PROTECT-OFFICE` is still applied, outbound on `.10`, and its `deny` for the storeroom also covers the tablets' HTTPS traffic. With the two ACLs in place together, a packet has to get past **both**: the tablet would stay locked out. The standard ACL has to go.

*Second: the label printer.* The shop server `.170` opens a connection to `.201`, and the label printer's **responses** enter the router through `.20`. They are not going to port 443, so entry 20 would drop them. You need an exception, ahead of the others:

```
R1-GARAGE(config)# ip access-list extended STOREROOM-IN
R1-GARAGE(config-ext-nacl)# 5 permit tcp host 192.168.10.201 host 192.168.10.170
R1-GARAGE(config-ext-nacl)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/1.20
R1-GARAGE(config-subif)# ip access-group STOREROOM-IN in
R1-GARAGE(config-subif)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/1.10
R1-GARAGE(config-subif)# no ip access-group PROTECT-OFFICE out
R1-GARAGE(config-subif)# exit
R1-GARAGE(config)# no ip access-list standard PROTECT-OFFICE
```

This is also stricter than in L55: the label printer can now reach only the shop server, not the whole office. And the order of the commands is deliberate: first you turn on the new protection, then you remove the old one, so the office is not left exposed even for a minute.

**Now `R2-GARAGE`.** In L55 the old ACL went onto both routers: if you remove it only from R1, then on the day R2 takes over, the tablets lose the shop software again. Repeat everything on R2, in the same order:

```
R2-GARAGE(config)# ip access-list extended STOREROOM-IN
R2-GARAGE(config-ext-nacl)# 5 permit tcp host 192.168.10.201 host 192.168.10.170
R2-GARAGE(config-ext-nacl)# 10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443
R2-GARAGE(config-ext-nacl)# 20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31
R2-GARAGE(config-ext-nacl)# 30 permit ip any any
R2-GARAGE(config-ext-nacl)# exit
R2-GARAGE(config)# interface GigabitEthernet0/0/1.20
R2-GARAGE(config-subif)# ip access-group STOREROOM-IN in
R2-GARAGE(config-subif)# exit
R2-GARAGE(config)# interface GigabitEthernet0/0/1.10
R2-GARAGE(config-subif)# no ip access-group PROTECT-OFFICE out
R2-GARAGE(config-subif)# exit
R2-GARAGE(config)# no ip access-list standard PROTECT-OFFICE
```

`MGMT-VTY`, on the other hand, stays where it is, on all the devices. One effect you know from L55 also stays: if Marta's PC pings a tablet, the request arrives, but the reply enters through `.20`, heads for the office, and is dropped by entry 20. That is fine for the garage.

> **In the real world · What entry 30 lets through.** Some packets that enter through `.20` have nothing to do with the tablets and the office: the hellos that the other router sends for HSRP ([42.4 in L42](L42_hsrp_vrrp.md#l42_4)), DHCP requests, DNS queries to R1. `permit ip any any` lets them through. An ACL that ended with only the implicit `deny` would drop them, and each router, no longer hearing the other, would think it was the only one: two active gateways at the same time. OSPF is not at risk here, because it runs only on the link to the body shop (L39).

<a id="q-l56-04"></a>
**Stop and try · Q-L56-04** · *single choice*

A colleague applies `STOREROOM-IN` with `ip access-group STOREROOM-IN out` on the subinterface `G0/0/1.20`. What happens?

- **A.** It works as before: direction does not matter for extended ACLs.
- **B.** The storeroom is cut off from everything, including the Internet.
- **C.** It checks the packets going out to the storeroom: almost none of them have a source in the storeroom, so entries 10 and 20 almost never match and everything gets through.
- **D.** IOS rejects the command, because extended ACLs can only be applied inbound.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Direction always matters: it decides which packets the ACL sees.
- **B.** Entry 30 permits everything that does not match the first two.
- **C.** Correct: the packets going out to the storeroom are mostly packets addressed **to** the storeroom, with a source somewhere else. Entries 10 and 20 require a source in the storeroom: they do not match, and entry 30 permits everything. The ACL no longer filters anything useful.
- **D.** Both standard and extended ACLs can be applied in either direction.

</details>

> **Break.** If you need to, stop here. When you come back, answer these: in what order do the fields of an extended entry go? Where do you apply an extended ACL, and why?

---

<a id="l56_6"></a>
## 56.6 Checking: counters and interfaces

Three commands are almost always enough.

**What is in the ACL, and how many times each entry has done its job:**

```
R1-GARAGE# show access-lists STOREROOM-IN
Extended IP access list STOREROOM-IN
    5 permit tcp host 192.168.10.201 host 192.168.10.170 (388 matches)
    10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443 (1873 matches)
    20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31 (41 matches)
    30 permit ip any any (25210 matches)
```

The number in parentheses is the match **counter**. Look for the `remark` lines in `show running-config`: here you see only the entries that filter. The implicit `deny` does not appear at all, and it has no counter: if you need to count the packets that reach the end, add an explicit `deny ip any any` as the last entry. To reset the counters before a test: `clear access-list counters STOREROOM-IN`.

**Where it is applied, and in which direction:**

```
R1-GARAGE# show ip interface GigabitEthernet0/0/1.20
GigabitEthernet0/0/1.20 is up, line protocol is up
  Internet address is 192.168.10.205/28
  …
  Outgoing Common access list is not set
  Outgoing access list is not set
  Inbound Common access list is not set
  Inbound  access list is STOREROOM-IN
  …
```

The address `.205` is R1's real address in VLAN 20 (`.193` is the HSRP virtual address, L42). The “Common” lines are about a feature we do not use: the two that matter are “Outgoing access list” and “Inbound access list”.

**What is being dropped:** add `log` at the end of an entry, and the router writes a syslog message ([46.2 in L46](L46_syslog_ntp.md#l46_2)) when the entry matches.

```
R1-GARAGE(config-ext-nacl)# no 20
R1-GARAGE(config-ext-nacl)# 20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31 log
```

```
%SEC-6-IPACCESSLOGP: list STOREROOM-IN denied tcp 192.168.10.196(51734) -> 192.168.10.170(445), 1 packet
```

(On IOS XE routers the message may start with `%FMANFP-6-IPACCESSLOGP` and, from version 17.9.1a, it also shows the source MAC address before the IP address; you read the list, action, addresses, and ports in the same way.) Between `no 20` and the new entry, the ban is missing for a moment: do this at a quiet time.

The router does not write a message for every packet: it collects them and writes summaries at intervals, so that it does not get overwhelmed. Use `log` for troubleshooting, then remove it.

<a id="cg-l56-01"></a>
**Guided case · CG-L56-01** · reading the counters

Giorgio tries three things from the tablet; you reset the counters first. After the tests you read:

```
R1-GARAGE# show access-lists STOREROOM-IN
Extended IP access list STOREROOM-IN
    5 permit tcp host 192.168.10.201 host 192.168.10.170
    10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443 (36 matches)
    20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31 (4 matches)
    30 permit ip any any (212 matches)
```

1. Does the shop software work in the browser? You can tell from entry **____**, which has **____** matches.
2. Giorgio also tried to ping the server `.170`: did he get a reply? Which entry stopped the ping? **____**
3. Which entry lets a ping to `203.0.113.200` through? **____**

<details>
<summary>Feedback</summary>

1. Entry **10**, with **36** matches: the HTTPS segments to the shop server are getting through.
2. **No**: a ping is ICMP, not TCP 443. It does not match entry 10; it matches entry **20** (`ip` toward the office). Four ping requests, four matches: the default ping in Windows and in Packet Tracer sends four requests.
3. Entry **30**: the destination is not on the office network.

</details>

---

<a id="l56_7"></a>
## 56.7 The case: the ACL that blocks too much

Let's leave the garage for a moment. The **Valenti Law Firm** (an invented case) has a LAN, `10.1.1.0/24`, and a router, `R-FIRM`: `G0/0/1` toward the LAN (`10.1.1.1`, which is also the DHCP server for the PCs) and `G0/0/0` toward the provider, with PAT. The DNS server is the provider's, `198.51.100.53`.

The owner wants people at the firm to be able to **browse the web and nothing else**. A friend who is “an expert” writes this ACL and applies it inbound on `G0/0/1`, close to the source, by the book:

```
ip access-list extended BROWSING
 permit tcp 10.1.1.0 0.0.0.255 any eq www
 permit tcp 10.1.1.0 0.0.0.255 any eq 443
```

The next day the complaints start, three in all.

1. “If I type the name of a website, nothing opens, but if the technician types the numbers, it does.”
2. “Ping has stopped working, even to the router.”
3. Three days later: “The new PC can't get on the network, and this morning an old PC has a `169.254` address too.”

<a id="es-l56-02"></a>
**Worked example · ES-L56-02** · three symptoms, one cause

There is only one cause: the **implicit `deny`**. Anything from the LAN that is not TCP 80 or TCP 443 is dropped as soon as it enters the router.

| Symptom | What is missing | Why |
| --- | --- | --- |
| Names do not resolve, but addresses work | **DNS**, UDP 53 to `198.51.100.53` | before opening `www.sample.example`, the PC asks the DNS server: the query is UDP, and no entry permits it |
| Ping fails, even to the router | **ICMP** | ping is ICMP `echo`; and the inbound ACL also checks traffic addressed to the router |
| New PCs and renewals get no address | **DHCP**, UDP 67 to the router | the Discover goes from `0.0.0.0` to `255.255.255.255`; the renewal goes as unicast to `10.1.1.1`. Both enter through `G0/0/1` and end up in the implicit `deny`. PCs that are already on keep their address until the lease, three days here, expires (L43): that is why the problem shows up **days later** |

The corrected ACL:

```
ip access-list extended BROWSING
 5 permit udp any any eq bootps
 10 permit tcp 10.1.1.0 0.0.0.255 any eq www
 20 permit tcp 10.1.1.0 0.0.0.255 any eq 443
 30 permit udp 10.1.1.0 0.0.0.255 host 198.51.100.53 eq domain
 40 permit tcp 10.1.1.0 0.0.0.255 host 198.51.100.53 eq domain
 50 permit icmp 10.1.1.0 0.0.0.255 any echo
```

Entry 5 uses `any` as the source because the Discover comes from `0.0.0.0`, which is not in `10.1.1.0/24`. Entry 40 covers large DNS responses, which travel over TCP. The **return** traffic (web pages, DNS responses, ping replies) enters through `G0/0/0` and leaves through `G0/0/1` **toward** the LAN: this ACL, inbound on `G0/0/1`, does not even see it.

**The reasoning in brief:** before you apply an ACL that ends with the implicit `deny`, list **everything** that has to get through, including the “invisible” services: DNS, DHCP, ICMP, NTP, and traffic to the router itself.

**And the return traffic?** The owner is happy and asks for one last thing: “Nothing must get in from the Internet.” The friend adds this, inbound on `G0/0/0`:

```
ip access-list extended FROM-INTERNET
 deny ip any any
```

And web browsing stops dead. The responses from web servers, of course, **come from the Internet**. An ACL like this is *stateless*: it does not remember the connections opened from inside, and it judges each packet on its own. To recognize TCP responses there is the keyword **`established`**: it matches TCP segments with the **ACK** or **RST** flag set. The first segment of a connection, the SYN, does not have the ACK flag (L22): anyone opening a connection from outside is dropped, while responses to connections opened from inside get through.

```
ip access-list extended FROM-INTERNET
 10 permit tcp any any established
 20 permit udp host 198.51.100.53 eq domain any
 30 permit icmp any any echo-reply
 40 permit icmp any any unreachable
 50 permit icmp any any time-exceeded
```

Look at entry 20: port 53 comes after the **source**, because this is the DNS server's response. `established` works only for TCP: for UDP, you have to describe the responses by hand. The destination is `any` because, inbound on the outside interface, the packet still has the router's public address as its destination: NAT translates it afterward ([45.2 in L45](L45_nat.md#l45_2)).

> **In the real world · `established` is not a firewall.** Anyone can build a segment with the ACK flag set: `established` drops “normal” connection attempts, not a determined attacker. A true **stateful firewall** remembers every connection opened from inside and lets in only the responses to that connection, including UDP. You will see this in [L73](L73_sicurezza_avanzata.md#l73). ACLs are still the right tool for separating internal networks and protecting devices.

> **In the real world · A promise from L47.** The technician wanted an explicit filter on SNMP queries (UDP 161) coming from the Internet. Now you know how to write it. On `R1-GARAGE` two entries are enough, inbound on `G0/0/0`: `10 deny udp any any eq snmp` and `20 permit ip any any`, in an extended ACL called `INTERNET-IN`. It blocks only what it names: port 161 is the **destination** port, so responses to the garage's connections are not affected. A complete filter toward the Internet is a job for a firewall.

<a id="q-l56-05"></a>
**Stop and try · Q-L56-05** · *single choice*

Which entry lets in from the Internet the **responses** of HTTPS web servers to connections opened from the firm, but **not** connection attempts from outside?

- **A.** `permit tcp any eq 443 any`
- **B.** `permit tcp any any eq 443 established`
- **C.** `permit tcp any eq 443 any established`
- **D.** `permit udp any eq 443 any established`

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** This lets in any segment with source port 443, even a SYN crafted by an attacker who uses 443 as the source port.
- **B.** This requires **destination** port 443: the responses arrive on high, temporary ports.
- **C.** Correct: source port 443 (the web server) and only segments with ACK or RST, that is, responses.
- **D.** `established` exists only for TCP; IOS does not accept this entry.

</details>

<a id="ct-l56-01"></a>
**Your turn · CT-L56-01** · the servers that stopped responding

A company (invented) has a server VLAN, `10.20.30.0/24`, and a PC VLAN, `10.20.10.0/24`. The technician applies this ACL **outbound** on the servers' interface:

```
ip access-list extended TO-SERVER
 10 permit tcp 10.20.10.0 0.0.0.255 host 10.20.30.10 eq 443
 20 permit tcp 10.20.10.0 0.0.0.255 host 10.20.30.11 eq 3389
```

From that moment, the PCs can reach the portal on `.10` and the remote desktop on `.11`; but the monitoring system (a server, `10.20.99.5`) reports all the servers as “down”, and the servers no longer synchronize their clocks (NTP, to `10.20.99.5`). Explain what is happening and correct the ACL. Then answer: is this the right place for it, according to the rule in 56.5?

<details>
<summary>Solution</summary>

- **Monitoring:** it probably pings the servers. The pings from `10.20.99.5` go out to the servers through this interface and end up in the implicit `deny`. You need an entry such as `30 permit icmp host 10.20.99.5 10.20.30.0 0.0.0.255 echo`.
- **NTP:** it is the **servers** that ask for the time; their requests travel in the other direction and do not touch the ACL. But the NTP server's **responses** (UDP with **source port 123**) go out to the servers through this interface and are dropped. You need `40 permit udp host 10.20.99.5 eq ntp 10.20.30.0 0.0.0.255`.
- **The position:** an extended ACL close to the destination works, but it goes against the rule: the forbidden traffic crosses the router before it is dropped. Here, though, there is a good argument in favor: a single ACL protects the servers from **all** the VLANs, including future ones. In real life the rule is a starting point, not a dogma; on the exam, follow the rule.

A good answer identifies at least: the implicit `deny`, the NTP port as the **source** port in the responses, and the forgotten ICMP.

</details>

---

<a id="l56_8"></a>
## 56.8 A quick look at IPv6 ACLs

IPv6 has its own ACLs too, with a few differences to remember:

- they are **always named**, and extended by nature: `ipv6 access-list NAME`;
- you write them with **prefixes**, not with wildcards: `2001:db8:4f2a:1030::/64`;
- you apply them with **`ipv6 traffic-filter NAME in`** (not `ip access-group`);
- at the end, before the implicit `deny ipv6 any any`, there are **two implicit permits** for Neighbor Discovery: `permit icmp any any nd-na` and `permit icmp any any nd-ns` ([21.6 in L21](L21_icmp_ping_traceroute.md#l21_6)). If you write an explicit `deny ipv6 any any` at the end yourself, it comes before those permits too, and you break Neighbor Discovery. Not all platforms have them: on the ASR 1000, for example, they are missing. That is why many technicians always write the two entries by hand, before the `deny` entries.

```
R1-GARAGE(config)# ipv6 access-list STOREROOM-IN-V6
R1-GARAGE(config-ipv6-acl)# permit tcp 2001:db8:4f2a:1030::/64 host 2001:db8:4f2a:1010::10 eq 443
R1-GARAGE(config-ipv6-acl)# deny ipv6 2001:db8:4f2a:1030::/64 2001:db8:4f2a:1010::/64
R1-GARAGE(config-ipv6-acl)# permit ipv6 any any
R1-GARAGE(config-ipv6-acl)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/1.20
R1-GARAGE(config-subif)# ipv6 traffic-filter STOREROOM-IN-V6 in
```

This is the same storeroom policy, in IPv6: the storeroom is `…:1030::/64`, the office is `…:1010::/64`, and the shop server has the address proposed in CT-L19-01. The garage has used IPv6 since L36: the IPv4 ACL alone would leave another path open. You do not need this on R2, because R2 has no IPv6 (L42).

In the same way, you complete `MGMT-VTY` from L55, which controls SSH only over IPv4. On the VTY lines the command is `ipv6 access-class`, on `R1-GARAGE` and on `R-BODYSHOP`, the routers with IPv6 addresses:

```
R1-GARAGE(config)# ipv6 access-list MGMT-VTY-V6
R1-GARAGE(config-ipv6-acl)# permit ipv6 2001:db8:4f2a:1050::/64 any
R1-GARAGE(config-ipv6-acl)# exit
R1-GARAGE(config)# line vty 0 15
R1-GARAGE(config-line)# ipv6 access-class MGMT-VTY-V6 in
```

<a id="q-l56-06"></a>
**Stop and try · Q-L56-06** · *true or false, with reasons*

“An IPv6 ACL that ends with the implicit `deny` also blocks Neighbor Solicitations, so the PCs can no longer find the gateway.”

<details>
<summary>Feedback</summary>

**False.** On most platforms, the implicit permits for `nd-ns` and `nd-na` come before the implicit `deny ipv6 any any`: Neighbor Discovery works. The statement becomes true if **you** add an explicit `deny ipv6 any any` at the end, because it is read before the implicit permits.

</details>

---

<a id="l56_9"></a>
## 56.9 Lab: the storeroom ACL

<a id="a-l56-01"></a>
**Activity · A-L56-01** · configure and check `STOREROOM-IN` in Packet Tracer

Use the file `L56_acl_estese.pkt`. If you do not have it, build the topology: an **ISR4331** router (`R1-GARAGE`) connected from `G0/0/1` to port Fa0/24 of a **2960-24TT** switch (`SW1-OFFICE`, trunk); on Fa0/1 a **Server-PT** (shop server, VLAN 10, `192.168.10.170/27`, gateway `.161`), on Fa0/2 a PC (office, VLAN 10, `192.168.10.175/27`), and on Fa0/3 a PC that plays the part of the tablet (VLAN 20, `192.168.10.196/28`, gateway `.193`). There is no R2 or HSRP in the lab: R1's subinterfaces have the gateway addresses directly, `.161` and `.193`, as they did before L42.

1. On the server, *Services* tab: check that **HTTPS** and **HTTP** are on.
2. **Before the ACL**, from the tablet: `ping 192.168.10.175`, `ping 192.168.10.170`, and in the *Web Browser* `https://192.168.10.170`. Everything must work: if it does not, fix the VLANs, trunk, and subinterfaces first (L36).
3. On R1, create the named ACL `STOREROOM-IN` with the three entries from ES-L56-01 (there is no label printer in the lab, so you do not need entry 5) and apply it **inbound** on `G0/0/1.20`.
4. Repeat the tests from step 2, and also try `http://192.168.10.170`.
5. `show access-lists STOREROOM-IN` and `show ip interface g0/0/1.20`: read the counters and the direction.
6. Add entry **15**, which permits ping from the storeroom to the server `.170` only, and repeat the ping.

<details>
<summary>What to expect</summary>

- Step 4: over **HTTPS** the browser opens the page; over **HTTP** (port 80) it does not; the pings to `.175` and `.170` fail. Instead of *Request timed out* you may see a reply from the gateway saying that the destination is unreachable: when the router drops a packet because of an ACL, it can notify the sender with an ICMP message (L21).
- Step 5: entry 10 counts the HTTPS segments, and entry 20 counts the pings and the HTTP attempt. Packet Tracer writes the counters as `(12 match(es))` instead of `(12 matches)`. In `show ip interface` you will find `Inbound  access list is STOREROOM-IN`.
- Step 6: `15 permit icmp 192.168.10.192 0.0.0.15 host 192.168.10.170 echo`. The ping to the server now gets a reply; the one to the PC `.175` does not. The server's replies do not go back through the ACL: they go out toward the storeroom, and the ACL is inbound.

If step 6 does not work, use `show access-lists` to check that entry 15 comes **before** entry 20.

</details>

<a id="a-l56-02"></a>
**Activity · A-L56-02** · variation without instructions: the guests

Add these to the lab: VLAN 40 GUEST (`192.168.10.0/25`, gateway `.1` on `G0/0/1.40`), a guest PC on Fa0/4 and, in place of the provider, a **Server-PT** on `G0/0/0` with `198.51.100.38/30` and gateway `198.51.100.37`, which is R1's address on `G0/0/0` (`/30`). This server plays the part of a “website on the Internet”, with HTTP on. Write and apply the ACL `GUEST-IN` with these requirements: guests can reach “the Internet”; they can reach **no** internal network in `192.168.10.0`–`192.168.11.255`; the router's DHCP (if you configure it, L43) must work.

<details>
<summary>What to expect</summary>

One possible solution, inbound on `G0/0/1.40`:

```
ip access-list extended GUEST-IN
 10 permit udp any any eq bootps
 20 deny ip 192.168.10.0 0.0.0.127 192.168.10.0 0.0.1.255
 30 permit ip 192.168.10.0 0.0.0.127 any
```

`192.168.10.0 0.0.1.255` covers `192.168.10.0`–`192.168.11.255` in a single entry (it is a `/23`). The guest can open the page on `198.51.100.38`, but cannot ping the server `.170`, the office PC, or their **own gateway** `.1`, which is also in the `/23`. If you want to allow ping to the gateway, add an entry before 20: `permit icmp 192.168.10.0 0.0.0.127 host 192.168.10.1 echo`. At the real garage, the DNS server that guests receive is R1's address in their VLAN, `192.168.10.125` (L44), which is also in the `/23`: so you also need, before entry 20, `permit udp 192.168.10.0 0.0.0.127 host 192.168.10.125 eq domain` and the same entry with `tcp`, for large responses. Forgetting them is exactly the “blocks too much” problem from 56.7.

</details>

**At the garage: goodbye to the temporary filter.** Before opening the Wi-Fi to customers, the technician had put a temporary filter for VLAN 40 on the router ([50.4 in L50](L50_architetture_wireless.md#l50_4)): an ACL called `GUEST-TEMP`, inbound on `G0/0/1.40`. Now you replace it with your own, which adds the DNS on R1:

```
R1-GARAGE(config)# ip access-list extended GUEST-IN
R1-GARAGE(config-ext-nacl)# 10 permit udp any any eq bootps
R1-GARAGE(config-ext-nacl)# 15 permit udp 192.168.10.0 0.0.0.127 host 192.168.10.125 eq domain
R1-GARAGE(config-ext-nacl)# 16 permit tcp 192.168.10.0 0.0.0.127 host 192.168.10.125 eq domain
R1-GARAGE(config-ext-nacl)# 20 deny ip 192.168.10.0 0.0.0.127 192.168.10.0 0.0.1.255
R1-GARAGE(config-ext-nacl)# 30 permit ip 192.168.10.0 0.0.0.127 any
R1-GARAGE(config-ext-nacl)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/1.40
R1-GARAGE(config-subif)# ip access-group GUEST-IN in
R1-GARAGE(config-subif)# exit
R1-GARAGE(config)# no ip access-list extended GUEST-TEMP
```

You do not need to remove the old `ip access-group` first: there is room for only one ACL per direction, and the new one takes the place of the old one without leaving the network exposed. The last command deletes the list that nothing uses anymore. Do the same on `R2-GARAGE`. The HSRP hellos get through thanks to entry 30: they come from `.126`, R2's address in this VLAN, and go to a multicast address that is not in the `/23`. Here too you need the IPv6 twin, applied with `ipv6 traffic-filter` on R1's `.40`: call it `GUEST-IN-V6`. It contains four entries: `permit icmp any any nd-na` and `permit icmp any any nd-ns`, then `deny ipv6 2001:db8:4f2a:1040::/64 2001:db8:4f2a:1000::/56`, and finally `permit ipv6 any any`. You need the first two because R1's global address in this VLAN, `2001:db8:4f2a:1040::1`, is also in the forbidden prefix: without them, some of the Neighbor Discovery messages sent to that address would end up in the `deny`, which is read before the implicit permits. The gateway that guests actually use is R1's link-local address, `fe80::1`, which is outside the prefix ([L19](L19_ipv6_prefissi.md)).

---

<a id="l56_10"></a>
## 56.10 Explain it in your own words

<a id="e-l56-01"></a>
**Explain it in your own words · E-L56-01** · *open answer*

Explain to Marta, in 5–7 lines, why the ACL from L55 was not enough for Giorgio's tablet and what the new one does. Use the words source, destination, and port.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the standard ACL looks only at the **source**, and so treats all storeroom traffic the same way;
- explains that the extended ACL also looks at the **destination** (the server) and the **port** (the web service);
- says that the order matters: first the exception, then the ban.

**Example:** “The first rule was a bouncer who only looked at where you came from: ‘Storeroom? You're not coming in.’ That bouncer could not make exceptions. The new one reads the whole ticket: your source, your destination, and which counter you want. So Giorgio's tablet can go to the shop server, but only to the website counter, port 443. The storeroom stays out of the rest of the office, and the Internet works as before. The rules are read in order: first the exception for the shop software, then the ban.”

</details>

---

<a id="l56_r2"></a>
## Summary

- An **extended** ACL checks **protocol, source, destination** and, for TCP and UDP, **ports**. Order of the fields: action, protocol, source [port], destination [port], options.
- **Operators:** `eq`, `neq`, `gt`, `lt` (the number itself is excluded), `range` (both ends included). You write the port **after** the address it refers to: after the source = source port.
- **Numbered** 100–199 and 2000–2699; **named** with `ip access-list extended NAME`. **Sequence numbers** let you insert (`15 …`) and delete (`no 20`) entries; `resequence` renumbers them.
- You apply it with `ip access-group NAME in|out`; one ACL per interface, per direction, per protocol (IPv4 or IPv6). Extended **close to the source**, standard close to the destination.
- Inbound, it also checks traffic **to the router**; outbound, it does not check traffic **generated by the router**. Applying an ACL that does not exist filters nothing.
- Checking: `show access-lists` (counters), `show ip interface` (direction), `log` for messages.
- **Blocks too much:** implicit `deny` on DNS, DHCP, ICMP, NTP, and router protocols. **Return traffic:** `established` (ACK or RST, TCP only); for UDP, the service's port as the **source** port.
- **IPv6:** always named, prefixes, `ipv6 traffic-filter` on interfaces and `ipv6 access-class` on VTY lines, implicit permits for `nd-ns` and `nd-na` (not on all platforms).

---

<a id="l56_v"></a>
## 56.11 Lesson quiz

Twelve questions; the last four review L22, L55, L21, and L43. Write down how sure you are, then check your answers in section 56.12.

<a id="v-l56-01"></a>
### V-L56-01 · single choice

Which of these numbers identifies an **extended** IPv4 ACL?

- **A.** 99
- **B.** 1300
- **C.** 2050
- **D.** 2800

<a id="v-l56-02"></a>
### V-L56-02 · read an output

```
Extended IP access list 120
    10 deny tcp any host 192.168.10.170 eq telnet (3 matches)
    20 permit tcp 192.168.10.160 0.0.0.31 host 192.168.10.170 (912 matches)
    30 deny ip any host 192.168.10.170 (57 matches)
    40 permit ip any any (8820 matches)
```

The PC `192.168.10.176` opens an SSH connection (TCP 22) to `192.168.10.170`. Which entry decides, and with what result? And what about a storeroom PC, `192.168.10.196`, that does the same thing?

<a id="v-l56-03"></a>
### V-L56-03 · find the mistake

A colleague wants to let the server `192.168.10.170` receive HTTPS connections from any PC, and writes this entry, inbound on the PCs' interface:

```
permit tcp host 192.168.10.170 eq 443 any
```

Why can't the PCs reach the server? Write the correct entry.

<a id="v-l56-04"></a>
### V-L56-04 · single choice

Which entry matches **all, and only,** the TCP destination ports from 1024 up?

- **A.** `permit tcp any any gt 1023`
- **B.** `permit tcp any any gt 1024`
- **C.** `permit tcp any any lt 1024`
- **D.** `permit tcp any gt 1023 any`

<a id="v-l56-05"></a>
### V-L56-05 · put in order

Put in order the steps for editing a named ACL that is already applied, adding an exception before a `deny` entry that has the number 20.

- **A.** You check the position of the new entry with `show access-lists`.
- **B.** You write the entry with the number 15.
- **C.** You enter the ACL's mode with `ip access-list extended NAME`.
- **D.** You test the traffic and check that the counter of entry 15 goes up.

<a id="v-l56-06"></a>
### V-L56-06 · true or false, with reasons

“An ACL applied outbound on an interface also filters a ping started from the router itself through that interface.”

<a id="v-l56-07"></a>
### V-L56-07 · multiple choice

An inbound ACL on a router's LAN interface contains only `permit tcp 10.1.1.0 0.0.0.255 any eq 443`. The router is also the DHCP server, and the PCs use the DNS server `198.51.100.53`. Which problems appear? Select all the correct answers.

- **A.** Website names do not resolve.
- **B.** HTTPS sites reached by address do not open.
- **C.** New PCs do not receive an address.
- **D.** Ping to the Internet does not work.
- **E.** The responses from HTTPS servers are dropped by this ACL.

<a id="v-l56-08"></a>
### V-L56-08 · scenario

In the Valenti Law Firm's ACL `FROM-INTERNET`, you want to let in the NTP responses from the public server `203.0.113.123` to the router (the router asks for the time over UDP, port 123). Write the entry.

<a id="v-l56-09"></a>
### V-L56-09 · review L22 · single choice

A TCP segment has the SYN and ACK flags set. Does it match an entry with `established`?

- **A.** No: it has the SYN flag, so it is an opening segment.
- **B.** Only if the source port is less than 1024.
- **C.** Yes: it has the ACK flag set.
- **D.** No: `established` works only for connections that are already closed.

<a id="v-l56-10"></a>
### V-L56-10 · review L55 · single choice

Which address and wildcard pair describes exactly `192.168.10.208/28`, the workshop floor network?

- **A.** `192.168.10.208 0.0.0.15`
- **B.** `192.168.10.208 255.255.255.240`
- **C.** `192.168.10.208 0.0.0.16`
- **D.** `192.168.10.200 0.0.0.15`

<a id="v-l56-11"></a>
### V-L56-11 · review L21 · single choice

A PC is behind a router that has two ACLs on its interface toward the Internet: the outbound one permits only `icmp … echo`, the inbound one only `icmp … echo-reply`. A Windows traceroute (`tracert`) from the PC shows the first hop (that router), then only asterisks until the last hop, which does reply. Why?

- **A.** The ACL drops `echo` requests with a low TTL.
- **B.** `tracert` uses UDP, which the ACL does not permit.
- **C.** Intermediate routers never respond to traceroutes.
- **D.** The routers after the first respond with ICMP Time Exceeded, which the inbound ACL drops.

<a id="v-l56-12"></a>
### V-L56-12 · review L43 · single choice

The router is the DHCP server, and the PCs have an 8-day lease. At 10 in the morning a colleague applies an inbound ACL on the LAN interface that drops DHCP. When do the PCs that are already on notice it?

- **A.** Right away: they lose their address.
- **B.** At the first renewal attempt, about halfway through the lease: the renewal fails, but the address stays valid until the lease expires.
- **C.** Never: DHCP is needed only the first time.
- **D.** The next time they ping the gateway.

---

<a id="l56_s"></a>
## 56.12 Explained solutions

<a id="s-v-l56-01"></a>
### Solution V-L56-01

**Correct answer: C.**

- **A.** 99 is standard (1–99).
- **B.** 1300 is standard, in the added range 1300–1999.
- **C.** Correct: 2050 is in 2000–2699, the second range for extended ACLs.
- **D.** 2800 is outside all the IP ACL ranges, both standard and extended.

Reread [56.4](#l56_4).

<a id="s-v-l56-02"></a>
### Solution V-L56-02

For `192.168.10.176`, **entry 20** decides: it is TCP, the source is on the office network (`.160`–`.191`), and the destination is the server; the entry does not specify a port, so it applies to any port. Result: **permitted**. Entry 10 does not match, because the port is 22 and not 23.

For `192.168.10.196` (storeroom), entry 20 does not match: the source is not in the office's `/27`. **Entry 30** decides: **dropped**. Reread [56.2](#l56_2).

<a id="s-v-l56-03"></a>
### Solution V-L56-03

The entry describes packets with the server as the **source** and 443 as the **source port**: these are the server's responses, not the PCs' requests. The requests have the PCs as the source, the server as the destination, and 443 as the **destination port**:

```
permit tcp any host 192.168.10.170 eq 443
```

Reread [56.3](#l56_3).

<a id="s-v-l56-04"></a>
### Solution V-L56-04

**Correct answer: A.**

- **A.** Correct: `gt 1023` means from 1024 up.
- **B.** `gt 1024` excludes 1024 and starts at 1025.
- **C.** `lt 1024` means ports 0 to 1023, the opposite.
- **D.** The condition comes after the source: it is the **source** port.

Reread [56.3](#l56_3).

<a id="s-v-l56-05"></a>
### Solution V-L56-05

**Correct order: C, B, A, D.** First you enter the ACL, then you write the entry with a number between 10 and 20, then you check where it ended up, and finally you test the traffic. Reread [56.4](#l56_4) and [56.6](#l56_6).

<a id="s-v-l56-06"></a>
### Solution V-L56-06

**False.** An outbound ACL does not check traffic **generated by the router**: a ping started from the router goes out anyway. This is why, to test an ACL, you use a PC behind the router, not the router itself. Reread [56.5](#l56_5).

<a id="s-v-l56-07"></a>
### Solution V-L56-07

**Correct answers: A, C, D.**

- **A.** Correct: DNS queries (UDP 53) end up in the implicit `deny`.
- **B.** By address, HTTPS (TCP 443) is permitted: the sites open.
- **C.** Correct: DHCP (UDP 67) to the router is dropped.
- **D.** Correct: ping (ICMP) is not permitted.
- **E.** The responses leave the router **toward** the LAN: an inbound ACL on the LAN interface does not see them.

Reread [56.7](#l56_7).

<a id="s-v-l56-08"></a>
### Solution V-L56-08

```
permit udp host 203.0.113.123 eq ntp any
```

Port 123 is the **source** port of the response, so it goes after the source. `eq 123` is fine too. The destination can be `any` or, more precisely, the router's public address. Remember that this inbound ACL also checks traffic addressed **to the router**: without this entry, the router does not synchronize its clock. Reread [56.7](#l56_7).

<a id="s-v-l56-09"></a>
### Solution V-L56-09

**Correct answer: C.**

- **A.** This is the **second** step of the opening, the server's response: it has the ACK flag, and `established` looks precisely at the ACK flag (or the RST flag).
- **B.** `established` says nothing about ports.
- **C.** Correct: this is why `established` lets through the server's response to the client's SYN.
- **D.** It works for the segments of open connections, not closed ones.

Reread [22.4 in L22](L22_tcp_udp.md#l22_4).

<a id="s-v-l56-10"></a>
### Solution V-L56-10

**Correct answer: A.**

- **A.** Correct: `/28` = mask `255.255.255.240`, wildcard `0.0.0.15`; the network starts at `.208`.
- **B.** This is the subnet mask, not the wildcard: in an ACL, IOS would read it as a wildcard, with a completely different meaning.
- **C.** You used the block size (16) instead of 16 − 1.
- **D.** `.200` is not the start of a block of 16: the blocks are `.192`, `.208`…

Reread [55.3 in L55](L55_acl_standard.md#l55_3).

<a id="s-v-l56-11"></a>
### Solution V-L56-11

**Correct answer: D.**

- **A.** The ACLs in this lesson do not look at the TTL.
- **B.** Windows `tracert` uses ICMP `echo`; it is the Linux traceroute that uses UDP.
- **C.** They usually do respond, and here the first one does; the responses from the others are dropped.
- **D.** Correct: each intermediate router responds with a **Time Exceeded**, not with an `echo-reply`. The responses from the routers after the first come in from the Internet, and the ACL drops them. You see the first hop because the router itself is responding, from its LAN side: its response does not pass through the inbound ACL. The final destination responds with an `echo-reply`, which gets through. This is the reason for the `time-exceeded` entry in `FROM-INTERNET`.

Reread [21.4 in L21](L21_icmp_ping_traceroute.md#l21_4).

<a id="s-v-l56-12"></a>
### Solution V-L56-12

**Correct answer: B.**

- **A.** The address stays valid until the end of the lease.
- **B.** Correct: renewal starts halfway through the lease (after 4 days); it fails, the PC tries again, and when the lease expires it loses the address. This is why a wrong ACL can “blow up” days later.
- **C.** Renewal is part of DHCP.
- **D.** Ping has nothing to do with the lease.

Reread [43.4 in L43](L43_dhcpv4.md#l43_4).

---

<a id="l56_k"></a>
## 56.13 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L56-01 | Number ranges for numbered extended ACLs? | 100–199 and 2000–2699 |
| K-L56-02 | Order of the fields in an extended entry? | Action, protocol, source [port], destination [port], options |
| K-L56-03 | Where does the destination port go? | Right after the destination address |
| K-L56-04 | Does `gt 1023` include 1023? | No: from 1024 up |
| K-L56-05 | Where do you apply an extended ACL? And a standard one? | Extended close to the source; standard close to the destination |
| K-L56-06 | What does `established` recognize? | TCP segments with ACK or RST set (responses) |
| K-L56-07 | How do you insert an entry between 10 and 20 in a named ACL? | In the ACL's mode, `15 permit …` |
| K-L56-08 | Commands for checking an ACL? | `show access-lists`, `show ip interface` |
| K-L56-09 | Three “invisible” services that an ACL often forgets? | DNS (UDP 53, and TCP 53 for large responses), DHCP (UDP 67), ICMP |
| K-L56-10 | IPv6 ACL: how do you apply it? What does it permit implicitly? | `ipv6 traffic-filter NAME in/out`; `nd-ns` and `nd-na`, but not on all platforms |

---

<a id="l56_f"></a>
## Lesson sources

- Cisco, *Security and VPN Configuration Guide*, Cisco IOS XE 17.x (sections on IPv4 extended ACLs, named ACLs, sequence numbers, `established`, logging).
- Cisco, *IPv6 Access Control Lists*, Security and VPN Configuration Guide, Cisco IOS XE 17.x, and *Command Reference* for the Catalyst 9600, IOS XE 17.16 (implicit permits for Neighbor Discovery, `ipv6 traffic-filter`) (on the ASR 1000 the implicit permits are not there).
- Cisco, *Cisco IOS IPv6 Command Reference*, command `ipv6 access-list` (text of the implicit permits `nd-na` and `nd-ns`): https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/command/ipv6-cr-book/ipv6-i1.html.
- Cisco, *ACL Syslog Correlation*, Security and VPN Configuration Guide, Cisco IOS XE 17.x (message `%FMANFP-6-IPACCESSLOGP` with the source MAC address): https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-acl-syslog-0.html.
- J. Postel, *Transmission Control Protocol*, RFC 793, 1981, made obsolete by RFC 9293, 2022 (ACK and RST flags).
- R. Droms, *Dynamic Host Configuration Protocol*, RFC 2131, 1997 (Discover from `0.0.0.0`, renewal halfway through the lease).
- T. Narten et al., *Neighbor Discovery for IP version 6 (IPv6)*, RFC 4861, 2007 (router advertisements are sent from the router's link-local address).
- Cisco, official exam topics for 200-301 v2.0: objective 4.6.

The port names shown by IOS (`www`, `domain`…) and the exact form of the counters may vary between versions; Packet Tracer writes `match(es)`. The Valenti Law Firm and the company in CT-L56-01 are invented.

---

[← Lesson 55 · Standard ACLs](L55_acl_standard.md) · [Contents](../README.md#contents) · [Lesson 57 · Port security and storm control →](L57_port_security.md)
