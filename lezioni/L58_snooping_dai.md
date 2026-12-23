<a id="l58"></a>
# Lesson 58 · DHCP snooping, DAI, and RA guard

*Part VIII · Defending the network*

| | |
| --- | --- |
| **Time** | About two hours, including the lab. The natural place for a break is after section 58.5. |
| **You need** | A notebook, and Packet Tracer for the lab in 58.8. |
| **Before this lesson** | [L43 DHCPv4](L43_dhcpv4.md#l43_3) (the four messages, the lease), [L20 ARP](L20_arp.md) (requests, replies, ARP spoofing), and [L19 IPv6: prefixes and address assignment](L19_ipv6_prefissi.md) (SLAAC and router advertisements). |
| **CCNA v2.0 exam** | 4.7.a, b, d: the Layer 2 defenses against rogue DHCP servers (DHCP snooping), false ARP messages (Dynamic ARP Inspection), and false IPv6 advertisements (RA guard). |

**By the end of this lesson, you will be able to:**

1. explain how a **rogue DHCP server** misleads clients, even when nobody means any harm;
2. tell **trusted** ports from **untrusted** ports and configure **DHCP snooping**, including the limit on messages per second;
3. read the **binding database** and say what it is for;
4. recognize the side effect of **option 82** and fix it;
5. configure **Dynamic ARP Inspection** (DAI) and handle devices with a **static address** by using an ARP ACL;
6. explain what **RA guard** does in IPv6 and read a basic policy.

---

<a id="l58_1"></a>
## 58.1 Today's problem: the rogue DHCP server

This is an invented case. The **Bassi Insurance Agency** has twenty workstations on VLAN 10, network `10.10.10.0/24`, gateway `10.10.10.1`. A DHCP server, `10.10.10.5`, hands out the addresses.

On Thursday afternoon an employee finds the Wi-Fi in the meeting room too weak. They bring an old Wi-Fi router from home and connect it to the wall jack, plugging the cable into one of the router's **LAN** ports. Now the Wi-Fi is very strong. Everyone is happy.

On Friday morning half the agency cannot work: the insurance policy program won't open, and the printer cannot be found. The other half has no problem at all. On one of the PCs that is stuck, you read:

```
   IPv4 Address. . . . . . . . . . . : 192.168.0.104(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.0.1
   DHCP Server . . . . . . . . . . . : 192.168.0.1
   DNS Servers . . . . . . . . . . . : 192.168.0.1
```

Nobody has ever configured a `192.168.0.0/24` network at the agency.

<a id="l58_p"></a>
### Take a guess

<a id="p-l58-01"></a>
**Take a guess · P-L58-01** · *prediction*

Why did only **half** of the PCs receive the wrong address?

- **A.** Because the real DHCP server had run out of addresses.
- **B.** Because each client usually accepts the **first** offer that arrives: in some cases the home router answered first.
- **C.** Because the home router serves only Wi-Fi clients.
- **D.** Because the switch splits the requests evenly between the two servers.

<a id="p-l58-02"></a>
**Take a guess · P-L58-02** · *prediction*

DHCP snooping divides ports into trusted and untrusted, and on the untrusted ones it drops replies from DHCP servers. When you turn it on, all ports start out **untrusted**. What happens if you forget to mark the port of the real server?

- **A.** Nothing: the switch recognizes the real server on its own.
- **B.** The rogue server is blocked, and the real one keeps working.
- **C.** No client receives an address anymore, not even from the real server.
- **D.** The clients receive an address only from the rogue server.

The answers are in sections 58.2 and 58.3.

<a id="l58_r"></a>
### What you need to know already

<a id="r-l58-01"></a>
**Quick check · R-L58-01**

List the four DHCP messages of a new client. Which ones does the **client** send, and which ones does the **server** send?

<details>
<summary>Feedback</summary>

**Discover** (client), **Offer** (server), **Request** (client), **Ack** (server). Reread [43.3 in L43](L43_dhcpv4.md#l43_3).

</details>

<a id="r-l58-02"></a>
**Quick check · R-L58-02**

How does ARP spoofing deceive a PC?

<details>
<summary>Feedback</summary>

A device sends false ARP messages: “the gateway's IP address is at **my** MAC address”. The PC updates its ARP table and delivers to that device the frames meant for the gateway. Reread [20.6 in L20](L20_arp.md#l20_6).

</details>

<a id="r-l58-03"></a>
**Quick check · R-L58-03**

On an IPv6 network with SLAAC, where does a PC learn the prefix and the gateway from?

<details>
<summary>Feedback</summary>

From **Router Advertisements** (RAs), which routers send in multicast to `ff02::1`. The gateway is the link-local address of the device that sent the advertisement. Reread [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

</details>

---

<a id="l58_2"></a>
## 58.2 A protocol that trusts everyone

DHCP was born in a time of trust. The client shouts “can someone give me an address?” in a broadcast, and **anyone** can answer. There is no proof of identity: an Offer is an Offer.

A home Wi-Fi router comes from the factory with a DHCP server turned on for its LAN ports. Connected to the agency's network through one of those ports, it receives everyone's Discovers and answers them with its own network `192.168.0.0/24`, giving itself as the gateway and as the DNS server.

Here is the answer to **P-L58-01**: it is **B**. Both servers answer, and the client usually chooses the offer that arrives **first**. Some PCs had to ask for a new address, for example because they were turned on after their lease had expired. Those that received the wrong offer first ended up on the home router's network. PCs that still had a valid lease renewed it in unicast with the real server, and noticed nothing. The real server had not run out of addresses (**A**): that would not explain a `192.168.0.104`. The home router serves anyone connected to its LAN side, by cable or over Wi-Fi (**C**). And the switch does not know what a “DHCP request” is (**D**): it floods the broadcast out of all the ports of the VLAN (L12). For now.

Here the damage is an outage: the victims have the wrong gateway and cannot reach the agency's services. A **malicious** rogue DHCP server would do worse: it would hand out addresses on the right network, but with **itself** as the gateway or as the DNS server. Everything would seem to work, and the traffic would pass through it: this is a man-in-the-middle attack ([53.5 in L53](L53_sicurezza_concetti.md#l53_5)).

There is also the opposite attack, **address exhaustion** (*DHCP starvation*): a program asks for hundreds of addresses using made-up MAC addresses, until the real server has none left. It is often the first step, to clear the way for the rogue server.

<a id="q-l58-01"></a>
**Stop and try · Q-L58-01** · *single choice*

You are at the PC with the address `192.168.0.104`. Which line of `ipconfig /all` leads you most directly to the culprit?

- **A.** Subnet Mask: `255.255.255.0`.
- **B.** DHCP Server: `192.168.0.1`.
- **C.** Connection-specific DNS Suffix.
- **D.** Physical Address of the PC.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** It is the same mask as on the real network: it tells you nothing.
- **B.** Correct: the server that gave out the address is not `10.10.10.5`. With `arp -a` on the PC you find the MAC address of `192.168.0.1`, and with `show mac address-table address …` on the switch you find the **port** it is connected to.
- **C.** It can give you a clue, but it does not say where the server is.
- **D.** It is the victim's MAC address, not the culprit's.

</details>

---

<a id="l58_3"></a>
## 58.3 DHCP snooping: trusted and untrusted ports

The switch is in the ideal position to fix this: every message passes through it, and it knows **which port** the message came in on. A DHCP server sits in one precise place; on all the other ports, replies from a server should **never** arrive.

This is the idea behind **DHCP snooping** (*to snoop* means to look around in other people's business). The switch examines the DHCP messages of the VLANs you specify and divides the ports into two categories:

- **trusted**: messages from a server may arrive here. These are the ports toward the DHCP server and toward the **other network devices** that lead to it;
- **untrusted**: all the others. Here only messages from **clients** are accepted.

<a id="t-l58-01"></a>
**Table 58.1 · T-L58-01** · what the switch checks on incoming messages

| Message | From a trusted port | From an untrusted port |
| --- | --- | --- |
| Discover, Request (client) | forwarded | checked: the source MAC address of the frame must match the one written in the message; forwarded **only toward the trusted ports** |
| Offer, Ack, NAK (server) | forwarded | **dropped** |
| Release, Decline (client) | forwarded | dropped if they arrive on a port other than the one recorded for that address |

This has a convenient consequence: with snooping on, a home router on an untrusted port does not even **receive** the Discovers of the other clients.

<a id="f-l58-01"></a>
**Figure 58.1**

![A switch with DHCP snooping. The replies of the real DHCP server come in on a trusted port and reach the PC; the replies of a home router connected to an untrusted port are dropped. After the Ack, the switch records the PC's MAC address, IP address, VLAN, and port.](../figure/L58/F-L58-01.svg)

DHCP snooping: the real server's Offer comes in on a trusted port and passes; the home router's Offer comes in on an untrusted port and is dropped.

<a id="es-l58-01"></a>
**Worked example · ES-L58-01** · the agency's switch

On `SW-BASSI`, a Catalyst running IOS XE, the DHCP server is on `Gi1/0/23`.

```
SW-BASSI(config)# ip dhcp snooping
SW-BASSI(config)# ip dhcp snooping vlan 10
SW-BASSI(config)# interface GigabitEthernet1/0/23
SW-BASSI(config-if)# description DHCP server 10.10.10.5
SW-BASSI(config-if)# ip dhcp snooping trust
SW-BASSI(config-if)# exit
SW-BASSI(config)# interface range GigabitEthernet1/0/1 - 22
SW-BASSI(config-if-range)# ip dhcp snooping limit rate 10
```

1. `ip dhcp snooping` turns the feature on for the switch. **On its own, it is not enough.**
2. `ip dhcp snooping vlan 10` says which VLANs to check. You need **both** commands.
3. `ip dhcp snooping trust` goes only on the server's port. There is no “untrust” command to type: untrusted is the starting condition.
4. `limit rate 10`: at most 10 DHCP messages **per second** from the client ports. A normal PC sends only a handful in total; a program attempting *starvation* sends many more. A port that exceeds the limit goes into **err-disabled** (L57), with the cause `dhcp-rate-limit`. Without this command there is no limit.

The port toward the gateway (`Gi1/0/24`) does not need to be trusted: that router does not hand out addresses.

**The reasoning in brief:** first find out **where** the legitimate replies come from, then make those ports trusted, and no others.

Here is the answer to **P-L58-02**: it is **C**. If no port is trusted, the real server's Offers are dropped too: nobody receives an address anymore. The switch cannot know which server is the good one (**A**); you tell it with `trust`. **B** would be true with the right port trusted; **D** is impossible, because the rogue server is on an untrusted port too. This problem is easy to miss: whoever has a valid lease keeps working, and the mistake comes to light hours later.

Let's check:

```
SW-BASSI# show ip dhcp snooping
Switch DHCP snooping is enabled
…
DHCP snooping is configured on following VLANs:
10
DHCP snooping is operational on following VLANs:
10
…
Insertion of option 82 is enabled
…
Verification of hwaddr field is enabled
…
Interface                  Trusted    Allow option    Rate limit (pps)
-----------------------    -------    ------------    ----------------
GigabitEthernet1/0/1       no         no              10
…
GigabitEthernet1/0/23      yes        yes             unlimited
```

And when the home router tries again, the switch's log shows:

```
%DHCP_SNOOPING-5-DHCP_SNOOPING_UNTRUSTED_PORT: DHCP_SNOOPING drop message on untrusted port, message type: DHCPOFFER, MAC sa: 0c80.63a1.77e2
```

> **Common mistake · On, but not for any VLAN.** `show ip dhcp snooping` says *enabled*, but the list of VLANs is empty: `ip dhcp snooping vlan …` is missing. The switch is not checking anything.

<a id="q-l58-02"></a>
**Stop and try · Q-L58-02** · *single choice*

Two switches, `SW-A` and `SW-B`, are connected by a trunk. The DHCP server is connected to `SW-A`. Snooping is on for both. Which port must be trusted **on `SW-B`** so that its PCs receive an address?

- **A.** The ports of the PCs.
- **B.** None: the server is on another switch.
- **C.** The trunk port toward `SW-A`.
- **D.** All the ports.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Only client messages arrive from the PCs: they do not need trust, and in fact these are exactly the ports that must not have it.
- **B.** The Offers enter `SW-B` through the trunk: if it is not trusted, they are dropped there.
- **C.** Correct: the port to trust is the one the replies **arrive on**, even if the server is two switches away.
- **D.** That would be like turning snooping off.

</details>

---

<a id="l58_4"></a>
## 58.4 The binding table

While it checks messages, the switch takes notes. For every Ack it delivers to a client on an untrusted port, it writes an entry in the **binding database** (*DHCP snooping binding database*, often called the *binding table*; a *binding* ties an address to a device):

```
SW-BASSI# show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  --------------------
70:B5:E8:12:4C:01   10.10.10.121     82640       dhcp-snooping   10    GigabitEthernet1/0/3
70:B5:E8:12:4D:9A   10.10.10.122     79115       dhcp-snooping   10    GigabitEthernet1/0/4
…
Total number of bindings: 14
```

An entry says: “the device with **this MAC address** received **this IP address**, in **this VLAN**, on **this port**, for this many more seconds”. The entry disappears when the lease expires or the client sends a Release.

This table is valuable because it holds the **truth** about who has which address. Two sections from now, it will help you expose false ARP messages. A related feature, *IP Source Guard*, uses it to drop packets with a false source IP address (beyond the exam topics).

Watch out for three things:

- a device with a **static address** does not talk to DHCP, so it **does not appear**;
- leases given out **before** you turned snooping on do not appear until the client renews;
- the table is kept in memory: it is lost when the switch restarts. To save it: `ip dhcp snooping database flash:dhcp-snooping.db`.

> **On the exam.** Do not confuse the two lists. You use `show ip dhcp binding` on the DHCP **server** (L43), and it tells you what has been leased. You use `show ip dhcp snooping binding` on the **switch**, and it adds the **VLAN and port**.

<a id="q-l58-03"></a>
**Stop and try · Q-L58-03** · *true or false, with reasons*

“The agency's printer, with the static address `10.10.10.31`, must appear in `show ip dhcp snooping binding`; if it is missing, snooping is misconfigured.”

<details>
<summary>Feedback</summary>

**False.** The table fills up by observing DHCP Acks. A device with a static address does not receive any, so it is normal for it to be missing. This becomes a problem only when you use the table for other checks (58.6).

</details>

---

<a id="l58_5"></a>
## 58.5 At the garage: option 82 and the morning without addresses

This is the third step of Marta's plan (L53): the defenses against fake servers. At the garage the DHCP server is `R1-GARAGE` (L43), connected to `SW1-OFFICE` on Fa0/24. On SW1 you make these ports trusted:

- **Fa0/24**, toward R1;
- **Port-channel1** and **Fa0/23**, toward the other two switches: they will do snooping too, so the messages that arrive from there have already been checked. You type the command on **Port-channel1**, not on the two ports that make it up (L32);
- **Fa0/21**, toward the Wi-Fi controller ([50.6](L50_architetture_wireless.md#l50_6)): some controllers act as a relay between the wireless clients and the DHCP server (the old AireOS ones do so by default, the Catalyst 9800 only if you configure it that way). The switch drops messages that already have a relay written in them if they arrive on an untrusted port: with the port trusted, both cases work.

```
SW1-OFFICE(config)# ip dhcp snooping
SW1-OFFICE(config)# ip dhcp snooping vlan 10,20,30,40,50
SW1-OFFICE(config)# interface Port-channel1
SW1-OFFICE(config-if)# ip dhcp snooping trust
SW1-OFFICE(config-if)# interface FastEthernet0/21
SW1-OFFICE(config-if)# ip dhcp snooping trust
SW1-OFFICE(config-if)# interface range FastEthernet0/23 - 24
SW1-OFFICE(config-if-range)# ip dhcp snooping trust
```

You do the same on the other two switches. On `SW3-GARAGE`, **both** ports toward the network, Gi0/1 and Gi0/2, become trusted: R1's replies normally arrive on the first, but if that cable breaks they arrive on the second (L31). You will decide the ports of `SW2-STOREROOM` yourself in CT-L58-01. Everything is right. And yet the next morning a new laptop, connected by cable in the office, is stuck with a `169.254` address. The trusted ports are the correct ones. What happened?

The culprit is a convenience feature that is on by default: **option 82** (*relay agent information option*). When the switch does snooping, it **adds** to the clients' messages a label that says which switch and which port they come from. In a large network the server can use it to choose the address.

But according to the rules, that label is added by a **relay** (L43), and a relay always writes its own address in the **giaddr** field. The switch adds the label **without** touching giaddr, which stays at `0.0.0.0`. The IOS DHCP server sees a message that contradicts itself, “I came through a relay, but there is no relay”, and **drops** it without answering. Only with debug on R1 (`debug ip dhcp server packet`, to be used with care) would you read the reason:

```
DHCPD: inconsistent relay information.
DHCPD: relay information option exists, but giaddr is zero.
```

<a id="t-l58-02"></a>
**Table 58.2 · T-L58-02** · two fixes for option 82

| Where | Command | When to choose it |
| --- | --- | --- |
| On the **switches** | `no ip dhcp snooping information option` | when nobody uses option 82: the case of the garage and of almost all small networks |
| On the **router** acting as the server | `ip dhcp relay information trust-all` (all interfaces) or, per interface, `ip dhcp relay information trusted` | when you need the option, or you cannot touch the switches |

The technician chooses the first, on all three switches:

```
SW1-OFFICE(config)# no ip dhcp snooping information option
```

One `ipconfig /renew`, and the laptop receives its address. Other DHCP servers ignore the label and answer anyway: that is why the problem did not show up at the Bassi agency, which has a different kind of server.

<a id="cg-l58-01"></a>
**Guided case · CG-L58-01** · three reports, three causes

Fill in the blanks. In all three cases, snooping has just been turned on.

1. No new PC on a switch receives an address. `show ip dhcp snooping` shows `Trusted: no` on **all** the ports. What is missing is **____** on the port **____**.
2. The trusted ports are correct, the DHCP server is on an IOS router **with no relay**, and the Discovers reach the router but no Offer comes back. The probable cause is **____**, because giaddr is **____**.
3. Only one user is stuck: their port is `err-disabled`, cause `dhcp-rate-limit`. They connected a switch with ten PCs that all start up together. The limit was **____** per second. What do you decide? **____**

<details>
<summary>Feedback</summary>

1. What is missing is **`ip dhcp snooping trust`** on the port **where the server's replies arrive** (the server's own port, or the trunk toward it).
2. **Option 82**, inserted by the switch; giaddr is **`0.0.0.0`**. Fix: `no ip dhcp snooping information option` on the switches, or `ip dhcp relay information trust-all` on the router.
3. The limit was the one configured with `limit rate` (for example **10** messages). First question: is that switch **authorized**? If not, you remove it. If so, you raise the limit on that port, then `shutdown` and `no shutdown` (L57).

</details>

> **Break.** If you need to, stop here. When you come back, answer these: which messages are dropped on an untrusted port? What does an entry in the binding table contain? Why did R1 drop the messages with option 82?

---

<a id="l58_6"></a>
## 58.6 DAI: the table exposes false ARP messages

In [20.6](L20_arp.md#l20_6) we made you a promise. Remember **ARP spoofing**? A device in the VLAN sends everyone false ARP replies: “`192.168.10.161`, the gateway, is at my MAC address”. ARP trusts everyone too: the PCs update their tables and send their Internet traffic **to that device**. It reads the traffic and forwards it to the real gateway, and nobody notices a thing.

Now, though, the switch has a table that says who has which address. **Dynamic ARP Inspection** (**DAI**) uses it like this: it stops every ARP message that comes in on an untrusted port and compares the pair “sender's IP address, sender's MAC address” (T-L20-01) with the binding table.

- The pair is there, on the right port: the ARP message passes.
- The pair is not there: the ARP message is **dropped**, and a line appears in the log.

<a id="f-l58-02"></a>
**Figure 58.2**

![The switch compares ARP messages with the binding table. The ARP message from Marta's PC matches an entry and passes; the ARP message from a PC that claims to have the gateway's address matches no entry and is dropped. The router's ARP messages arrive on a trusted port and are not checked.](../figure/L58/F-L58-02.svg)

DAI compares every ARP message that arrives on an untrusted port with the binding table: the genuine one passes, the one pretending to be the gateway is dropped.

**The configuration** has two parts: which ports are trusted, and in which VLANs. It is best to go in this order: if you turned on the VLAN first, for a moment the router's ARP messages would be dropped too.

```
SW1-OFFICE(config)# interface Port-channel1
SW1-OFFICE(config-if)# ip arp inspection trust
SW1-OFFICE(config-if)# interface FastEthernet0/21
SW1-OFFICE(config-if)# ip arp inspection trust
SW1-OFFICE(config-if)# interface range FastEthernet0/23 - 24
SW1-OFFICE(config-if-range)# ip arp inspection trust
SW1-OFFICE(config-if-range)# exit
SW1-OFFICE(config)# ip arp inspection vlan 10,20,30,50
```

Three VLANs are left out on purpose. VLAN 60 (cameras) and VLAN 99 (management) have **only** static addresses: the table would be empty, and to turn DAI on there you would need a complete ARP ACL. Traffic in VLAN 40, the guest VLAN, all arrives from the Wi-Fi controller, that is, on a trusted port that DAI would not check.

DAI trust is **separate** from snooping trust: they are two different commands, and you must enter both. The ports are often the same, but the criterion is different. A port should be trusted for DAI when the devices behind it are **not in the table** and another device already checks them (another switch with DAI, the Wi-Fi controller), or when there is a router with static addresses behind it.

On untrusted ports, DAI automatically applies a limit of **15 ARP messages per second**; above that, the port goes into err-disabled (cause `arp-inspection`). You change it with `ip arp inspection limit rate …`.

**Devices with a static address.** Turn DAI on with only these commands, and after a few minutes the PCs can no longer find the **shop server** `.170` or the **printer** `.171`. They have static addresses: they are not in the table, and their ARP messages, which are **genuine**, are dropped. The solution is an **ARP ACL**: a list, written by hand, of the allowed IP–MAC pairs. (Packet Tracer does not have `arp access-list` or `ip arp inspection filter`: here you work on the text, and in A-L58-03 on paper.)

<a id="es-l58-02"></a>
**Worked example · ES-L58-02** · the office's two static addresses

```
SW1-OFFICE(config)# arp access-list STATIC-OFFICE
SW1-OFFICE(config-arp-nacl)# permit ip host 192.168.10.170 mac host 00d8.61a4.0170
SW1-OFFICE(config-arp-nacl)# permit ip host 192.168.10.171 mac host a45e.600b.3c9f
SW1-OFFICE(config-arp-nacl)# exit
SW1-OFFICE(config)# ip arp inspection filter STATIC-OFFICE vlan 10
```

1. Each entry is a pair: this IP address, with this MAC address. The first MAC address is the server's (an example value); the second is the one on the printer's label.
2. `ip arp inspection filter` attaches the ACL to VLAN 10.
3. DAI looks at the ACL **first**. If an entry matches, that entry decides. If none matches, DAI moves on to the binding table: the PCs that use DHCP keep working. (With the word `static` at the end of the command, on the other hand, the table would not be consulted: anyone not in the ACL is kept out.)

The other static addresses are elsewhere: the label printer `.201` and the network drive for the nightly backups `.173` are on SW2, and the diagnostic station `.210` is on SW3. Their entries go **on those switches**, because an ARP message is checked where it comes in. On SW3, for example:

```
SW3-GARAGE(config)# arp access-list STATIC-GARAGE
SW3-GARAGE(config-arp-nacl)# permit ip host 192.168.10.210 mac host 3c52.826a.19e4
SW3-GARAGE(config-arp-nacl)# exit
SW3-GARAGE(config)# ip arp inspection filter STATIC-GARAGE vlan 30
SW3-GARAGE(config)# interface range GigabitEthernet0/1 - 2
SW3-GARAGE(config-if-range)# ip arp inspection trust
SW3-GARAGE(config-if-range)# exit
SW3-GARAGE(config)# ip arp inspection vlan 10,20,30,50
```

**The reasoning in brief:** DHCP → table, automatic. Static address → entry in the ARP ACL. Network devices → trusted port.

> **Common mistake · Turning on DAI the same day as snooping.** PCs with an old lease are not in the table yet, and their ARP messages would be dropped: the whole office would stop. Turn on snooping, wait for the leases to be renewed (at the garage they last one day: the renewal comes halfway through), check with `show ip dhcp snooping binding` that everyone is there, write the ACL for the static addresses, and **only then** turn on DAI. For the same reason, it is a good idea to save the table to flash (58.4): after a restart, with no table, DAI would block everyone.

**The check.** With Marta's agreement, the technician plays the attacker, using their laptop on Fa0/3:

```
%SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Res) on Fa0/3, vlan 10.([70b5.e899.0c41/192.168.10.161/001a.2b3c.4d5e/192.168.10.175/…])
```

Inside the brackets you find, in order: the sender's MAC address, the IP address it claims, the target's MAC and IP addresses, and the time. You read it as: “from Fa0/3, someone with MAC address `70b5.e899.0c41` told Marta's PC that they **are** `192.168.10.161`”. The culprit and the port, in one line.

```
SW1-OFFICE# show ip arp inspection vlan 10
…
 Vlan     Configuration    Operation   ACL Match          Static ACL
 ----     -------------    ---------   ---------          ----------
   10     Enabled          Active      STATIC-OFFICE      No
…
SW1-OFFICE# show ip arp inspection statistics vlan 10
 Vlan      Forwarded        Dropped     DHCP Drops      ACL Drops
 ----      ---------        -------     ----------      ---------
   10           8412             37             37              0
…
```

*DHCP Drops* counts the ARP messages dropped because they had no entry in the table: here, the technician's 37 attempts.

> **Under the hood · Extra checks.** `ip arp inspection validate src-mac dst-mac ip` adds three checks: the source MAC address of the frame must match the sender's MAC address written in the ARP message; in replies, the destination MAC address must match the target's MAC address; and the IP addresses must make sense (not `0.0.0.0`, broadcast, or multicast). They are off by default, and you must type all the checks you want in the **same** command: a second command replaces the first.

<a id="q-l58-04"></a>
**Stop and try · Q-L58-04** · *single choice*

With DAI turned on for VLAN 10, a new scanner with the static address `192.168.10.172` cannot be reached. The log shows: `DHCP_SNOOPING_DENY … 192.168.10.172 …`. What is the best fix?

- **A.** Make the scanner's port trusted for DAI.
- **B.** Turn off DAI for VLAN 10.
- **C.** Add the scanner's IP–MAC pair to the ARP ACL.
- **D.** Add `ip dhcp snooping trust` on the scanner's port.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** It would work, but anyone who connected a PC to that wall jack could send any false ARP message.
- **B.** It removes the defense from the whole VLAN for the sake of one device.
- **C.** Correct: it allows that one pair only. (Alternatively, a DHCP reservation on the server would get the scanner into the table.)
- **D.** Snooping trust is about DHCP messages from servers, not about ARP, and it would open the port to a rogue server.

</details>

---

<a id="l58_7"></a>
## 58.7 RA guard: the same trick, in IPv6

In IPv6, the gateway does not come from DHCP: the router announces it with **Router Advertisements** (L19). And, as you have guessed by now, here too **anyone** can claim to be a router. A device that sends false RAs (*rogue RAs*) becomes the IPv6 gateway of the whole VLAN; and because modern systems often prefer IPv6, it can attract traffic even on networks where nobody has ever configured IPv6. Here too, the most common cause is not an attack: it is a home router, or a PC sharing its connection.

**RA guard** applies the usual idea: router advertisements are accepted only from the routers' ports. On Catalyst switches with IOS XE you write a **policy** that says what kind of device is behind the port, and you attach it to the interface:

```
SW1-OFFICE(config)# ipv6 nd raguard policy PORTS-HOST
SW1-OFFICE(config-nd-raguard)# device-role host
SW1-OFFICE(config-nd-raguard)# exit
SW1-OFFICE(config)# ipv6 nd raguard policy PORTS-ROUTER
SW1-OFFICE(config-nd-raguard)# device-role router
SW1-OFFICE(config-nd-raguard)# exit
SW1-OFFICE(config)# interface range FastEthernet0/1 - 6
SW1-OFFICE(config-if-range)# ipv6 nd raguard attach-policy PORTS-HOST
SW1-OFFICE(config-if-range)# exit
SW1-OFFICE(config)# interface FastEthernet0/24
SW1-OFFICE(config-if)# ipv6 nd raguard attach-policy PORTS-ROUTER
```

- `device-role host` (the **default** value): behind the port there is a PC, a printer, or a phone. RAs **coming in** here are dropped.
- `device-role router`: behind the port there is a router. RAs pass, and the policy can add other checks, for example on the advertised prefix.

We use Packet Tracer's port names, as in the rest of the book, but watch out: **the 2960 in Packet Tracer does not have RA guard**, and not all Cisco switches have it either. In the simulator it exists only from version 9.2, on the C9200L switch: if you have it, you can try it there, but you do not need it for the labs. On the real switch, the ports are called `GigabitEthernet1/0/x`. You check it with `show ipv6 nd raguard policy PORTS-HOST`, which shows the role and the ports the policy is attached to.

> **In the real world · The other IPv6 defenses.** RA guard belongs to a family called *First Hop Security*, because it protects the first hop, right where the devices connect. *DHCPv6 guard* does for DHCPv6 what snooping does for DHCPv4; Neighbor Discovery inspection does for NS and NA (L21) what DAI does for ARP. Basic RA guard is not perfect: a skilled attacker can try to hide the advertisements from it by splitting them into fragments (RFC 7113).

<a id="t-l58-03"></a>
**Table 58.3 · T-L58-03** · three defenses, one idea

| | DHCP snooping | DAI | RA guard |
| --- | --- | --- | --- |
| Stops | rogue DHCP servers, *starvation* | ARP spoofing | false IPv6 RAs |
| Examines | DHCP messages | ARP messages | Router Advertisements |
| Compares with | the category of the port | the binding table and the ARP ACL | the role written in the policy |
| By default, ports are | untrusted | untrusted | `host`, if you attach a policy without specifying the role |
| Depends on | — | DHCP snooping (or an ARP ACL) | — |

<a id="q-l58-05"></a>
**Stop and try · Q-L58-05** · *matching*

Match each symptom with the defense that would have prevented it.

| Symptom | Defense |
| --- | --- |
| 1. Some PCs have a wrong IPv4 gateway and an unknown “DHCP Server” | a. RA guard |
| 2. The PCs have the right IP address, but in the ARP table the gateway has the MAC address of a laptop | b. DHCP snooping |
| 3. The PCs have a second IPv6 gateway, an `fe80::…` that nobody recognizes | c. DAI |

<details>
<summary>Feedback</summary>

**1–b, 2–c, 3–a.** Wrong address from DHCP: snooping. Wrong MAC address in ARP: DAI. Unknown IPv6 gateway: RA guard.

</details>

---

<a id="l58_8"></a>
## 58.8 Lab: trapping the rogue server

<a id="a-l58-01"></a>
**Activity · A-L58-01** · DHCP snooping in Packet Tracer

Use the file `L58_snooping.pkt`. If you do not have it, build the topology: an **ISR4331** router (`R1-GARAGE`), `G0/0/1` with `192.168.10.161/27`; a **2960-24TT** switch (`SW1-OFFICE`), with the router on Fa0/24; two PCs using DHCP on Fa0/1 and Fa0/2; a **Server-PT** called “Rogue” on Fa0/10. All the ports are access ports in VLAN 10. To keep things simple, there are no trunks, no HSRP, and no other switches.

1. On R1, create the pool:

```
R1-GARAGE(config)# ip dhcp excluded-address 192.168.10.161 192.168.10.174
R1-GARAGE(config)# ip dhcp excluded-address 192.168.10.189 192.168.10.190
R1-GARAGE(config)# ip dhcp pool OFFICE
R1-GARAGE(dhcp-config)# network 192.168.10.160 255.255.255.224
R1-GARAGE(dhcp-config)# default-router 192.168.10.161
```

2. On Rogue, set the address `192.168.0.1/24` and, in *Services → DHCP*, turn on the service with gateway and DNS server `192.168.0.1` and addresses starting from `192.168.0.100`.
3. On the PCs (*Desktop → IP Configuration*), switch from *Static* to *DHCP* several times. Who does the address come from?
4. On SW1, turn on snooping **without** any trusted ports (`ip dhcp snooping`, `ip dhcp snooping vlan 10`, `no ip dhcp snooping information option`) and try again. What happens?
5. Make Fa0/24 trusted and try again several times.
6. Look at `show ip dhcp snooping` and `show ip dhcp snooping binding`.
7. Set `ip dhcp snooping limit rate 10` on ports Fa0/1–Fa0/23.

<details>
<summary>What to expect</summary>

- Step 3: sometimes `192.168.10.175` or higher, sometimes `192.168.0.100` or higher. It depends on who answers first; if the same server always wins, turn the other one off for a moment to see both cases.
- Step 4: **no** address, from either server: this is P-L58-02, live. The PC ends up on `169.254.x.x`.
- Step 5: always `192.168.10.x`, never anything else. Rogue is still on and connected, but its Offers are dropped at Fa0/10.
- Step 6: Fa0/24 shows `yes` in the *Trusted* column; in the table there is one entry per PC, with MAC address, IP address, VLAN 10, and port.
- Option 82: on real devices, forgetting `no ip dhcp snooping information option` leaves the PCs with no address even when the right port is trusted (58.5). Packet Tracer may not reproduce this behavior: type the command anyway.
- If a PC still has no address at step 5 and your configuration is the one from steps 4 and 5, it may be a limitation of the simulator. Type `no ip dhcp snooping`, let the PCs get their addresses, turn snooping back on, and try again. If that is not enough, stop at the check in step 6, including the *Trusted* column: the configuration is right.

</details>

<a id="a-l58-02"></a>
**Activity · A-L58-02** · a variation with no instructions: the second switch

Add `SW2-STOREROOM` (2960-24TT), with its Gi0/1 port connected to Gi0/1 on SW1 (access ports in VLAN 10 at both ends), with a PC using DHCP on Fa0/2, in VLAN 10. Move Rogue to SW2, Fa0/10. Make sure that the PC on SW2 always receives its address from R1 and that Rogue deceives nobody, on SW1 or on SW2.

**Optional.** Configure DAI for VLAN 10 on SW1 and check it with `show ip arp inspection vlan 10` and `show ip arp inspection interfaces`. Here you are checking the **configuration**, not whether messages are dropped: A-L58-03 is for that.

<details>
<summary>What to expect</summary>

On SW2: `ip dhcp snooping`, `ip dhcp snooping vlan 10`, `no ip dhcp snooping information option`, and **Gi0/1 trusted**, because that is where R1's Offers arrive. On SW1 it is a good idea to make Gi0/1 trusted too, as between the garage's switches. If you turn on snooping **only** on SW1 and make its Gi0/1 trusted, Rogue still deceives everyone: its Offers enter SW1 through a trusted port. Trusting another switch makes sense only if **that switch** defends itself too.

For DAI on SW1: `ip arp inspection vlan 10`, with Fa0/24 (R1 has a static address) and Gi0/1 trusted. In the outputs, VLAN 10 is active and only those two ports are trusted. If the PCs cannot reach the gateway after you turn it on, check that Fa0/24 is trusted and that the PCs are in the table.

Do not be surprised if a PC with an address typed in by hand communicates anyway: Packet Tracer accepts the DAI commands, but it may not drop false ARP messages. On a real device they would be dropped, with the log message you saw in 58.6.

</details>

<a id="a-l58-03"></a>
**Activity · A-L58-03** · on paper: you do DAI's job

You are the switch. On `SW1-OFFICE`, DAI is turned on for VLAN 10; only Gi0/1 and Fa0/24, where R1 is, are trusted. You have two lists.

| Binding table | MAC | Port |
| --- | --- | --- |
| `192.168.10.175` | `001a.2b3c.4d5e` | Fa0/1 |
| `192.168.10.176` | `001a.2b3c.7788` | Fa0/2 |

| ARP ACL `STATIC-OFFICE` | MAC |
| --- | --- |
| `192.168.10.170` | `00d8.61a4.0170` |
| `192.168.10.171` | `a45e.600b.3c9f` |

Six ARP messages arrive. For each one, decide: does it **pass**, or is it **dropped**? And which list, or which rule, decided?

| No. | Comes in on | The sender claims to be | With the MAC address |
| --- | --- | --- | --- |
| 1 | Fa0/1 | `192.168.10.175` | `001a.2b3c.4d5e` |
| 2 | Fa0/2 | `192.168.10.161` | `001a.2b3c.7788` |
| 3 | Fa0/5 | `192.168.10.170` | `00d8.61a4.0170` |
| 4 | Fa0/6 | `192.168.10.171` | `70b5.e899.0c41` |
| 5 | Fa0/3 | `192.168.10.180` | `70b5.e899.0c41` |
| 6 | Fa0/24 | `192.168.10.175` | `70b5.e899.0c41` |

<details>
<summary>What to expect</summary>

1. **Passes.** It is not in the ACL, but it is in the binding table: IP address and MAC address match.
2. **Dropped.** The PC on Fa0/2 claims to be the gateway. In the table its MAC address is tied to `.176`, not to `.161`: this is the attack from 58.6.
3. **Passes.** The server has a static address and is missing from the table, but the pair is in the ARP ACL, which is checked first.
4. **Dropped.** The address is the printer's, but the MAC address is not. No entry in the ACL matches, and `.171` is not in the table. This also happens with no bad intentions, when the printer is replaced and nobody updates the ACL.
5. **Dropped.** It is a PC with an address typed in by hand: neither list knows it.
6. **Passes**, and it is false. Fa0/24 is trusted, and DAI checks nothing there. That is why you trust only the ports toward devices that you are responsible for.

</details>

<a id="ct-l58-01"></a>
**Your turn · CT-L58-01** · the ports of SW2-STOREROOM

The real switch in the storeroom, `SW2-STOREROOM`, uses these ports: Fa0/1 label printer (VLAN 20, static address `192.168.10.201`, example MAC address `0080.92c4.2201`); Fa0/2 storeroom PC (VLAN 20, DHCP); Fa0/4 network drive for the nightly backups (VLAN 10, static address `192.168.10.173`, example MAC address `0011.32d0.0173`); Fa0/21 AP2 (VLAN 99); Fa0/23 trunk toward SW3; Fa0/24 trunk toward `R2-GARAGE`, which has static addresses in every VLAN and is **not** a DHCP server; Port-channel1 toward SW1. You want snooping and DAI turned on for VLANs 10 and 20. For each port, decide: trusted for snooping? Trusted for DAI? Then write the ARP ACL.

<details>
<summary>Solution</summary>

| Port | Snooping | DAI | Why |
| --- | --- | --- | --- |
| Port-channel1 | **yes** | **yes** | R1's replies and the ARP messages already checked by SW1 arrive here |
| Fa0/23 | **yes** | **yes** | link between switches: SW3 does the same checks where the messages come in. For DAI, this trust becomes essential when you also turn DAI on for the workshop floor's VLAN (VLAN 30), as on the other two switches: if the cable between SW3 and SW1 breaks, the workshop floor's ARP messages pass through here, and the diagnostic station is not in SW2's table. For snooping it is a matter of consistency: R1's replies arrive on Port-channel1, never here (the root guard from L32 does not allow it) |
| Fa0/24 | no | **yes** | R2 does not hand out addresses, but its static addresses are not in the table: without DAI trust, its ARP messages would be dropped, and on the day R1 fails the backup router would not work |
| Fa0/1 | no | no | it is an end device: the ARP ACL takes care of it |
| Fa0/2 | no | no | it uses DHCP: the binding table takes care of it |
| Fa0/4 | no | no | an end device with a static address, like the label printer: the ARP ACL takes care of it. If you forget it, the nightly backups do not run |
| Fa0/21 | — | — | it is in VLAN 99, where snooping and DAI are not turned on |

```
SW2-STOREROOM(config)# arp access-list STATIC-STOREROOM
SW2-STOREROOM(config-arp-nacl)# permit ip host 192.168.10.201 mac host 0080.92c4.2201
SW2-STOREROOM(config-arp-nacl)# permit ip host 192.168.10.173 mac host 0011.32d0.0173
SW2-STOREROOM(config-arp-nacl)# exit
SW2-STOREROOM(config)# ip arp inspection filter STATIC-STOREROOM vlan 10,20
```

The port to get right is Fa0/24: the two kinds of trust answer different questions. “Can a DHCP server's messages arrive here?” and “do genuine ARP messages that the table does not know arrive here?”.

</details>

---

<a id="l58_9"></a>
## 58.9 Explain it in your own words

<a id="e-l58-01"></a>
**Explain it in your own words · E-L58-01** · *open answer*

Explain to Marta, in 5–7 lines, why a Wi-Fi router brought from home can stop half the office, and how the switch prevents it. Use the words reply, trusted port, and table.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that PCs ask everyone for an address and accept the first **reply**;
- explains that the switch accepts replies only from the **trusted ports**, the ones that lead to the real server;
- says that the switch keeps a **table** of who received which address, which also helps against anyone pretending to be someone else.

**Example:** “When a PC starts up, it asks out loud for an address, and believes the first one who answers. A home router plugged into a wall jack answers too, and sends the PC to a network that does not exist here. So we told the switch: valid replies come only from this port, the trusted port, where our router is. If a reply comes from a wall jack in the office, throw it away. Meanwhile, the switch keeps a table: this PC, this address, this wall jack. If someone says ‘I am the gateway’ tomorrow, the switch looks at the table and does not believe them.”

</details>

---

<a id="l58_r2"></a>
## Summary

- **Rogue DHCP server:** clients usually accept the first Offer. The result is a wrong gateway or, in the worst case, a man-in-the-middle attack.
- **DHCP snooping:** ports are **trusted** (toward the server and the other switches) or **untrusted** (all of them, at the start). Offers, Acks, and NAKs from untrusted ports are dropped. You need `ip dhcp snooping`, `ip dhcp snooping vlan …`, `ip dhcp snooping trust`.
- **`ip dhcp snooping limit rate`**: DHCP messages per second; above the limit, err-disabled.
- **Binding table:** MAC address, IP address, lease, VLAN, port. It does not contain static addresses or leases from before you turned snooping on. `show ip dhcp snooping binding`.
- **Option 82:** the switch adds it with giaddr `0.0.0.0`, and an IOS DHCP server drops the message. Fix: `no ip dhcp snooping information option` on the switches, or `ip dhcp relay information trust-all` on the router.
- **DAI:** compares the sender's IP and MAC addresses in every ARP message with the table. `ip arp inspection vlan …`, `ip arp inspection trust`. Default limit of 15 per second on untrusted ports. Static addresses: **ARP ACL** (`arp access-list`, `ip arp inspection filter`).
- **RA guard:** drops IPv6 advertisements from ports with the `host` role. `ipv6 nd raguard policy`, `device-role`, `ipv6 nd raguard attach-policy`.

---

<a id="l58_v"></a>
## 58.10 Lesson quiz

Twelve questions; the last four review L43, L20, L21, and L57. Write down how sure you are, then check your answers in section 58.11.

<a id="v-l58-01"></a>
### V-L58-01 · single choice

Which DHCP message is dropped if it arrives on an untrusted port?

- **A.** Discover
- **B.** Request
- **C.** Offer
- **D.** Inform

<a id="v-l58-02"></a>
### V-L58-02 · find the mistake

```
ip dhcp snooping
!
interface GigabitEthernet1/0/24
 description to the DHCP server
 ip dhcp snooping trust
```

A rogue server on `Gi1/0/8`, VLAN 20, keeps handing out addresses. What is missing?

<a id="v-l58-03"></a>
### V-L58-03 · multiple choice

What information does an entry in `show ip dhcp snooping binding` contain? Select all the correct answers.

- **A.** The client's MAC address.
- **B.** The client's gateway.
- **C.** The switch port.
- **D.** The VLAN.
- **E.** The computer's name.

<a id="v-l58-04"></a>
### V-L58-04 · single choice

After you turn on snooping, with the correct ports trusted, no client receives addresses anymore from the DHCP server, which is an IOS router in the **same VLAN** as the clients. Which command on the switches solves the problem?

- **A.** `ip dhcp snooping limit rate 100`
- **B.** `no ip dhcp snooping information option`
- **C.** `ip arp inspection trust`
- **D.** `ip helper-address 255.255.255.255`

<a id="v-l58-05"></a>
### V-L58-05 · put in order

Put in order the steps for turning on DAI in a working network without interrupting anyone.

- **A.** You turn on DAI for the VLAN with `ip arp inspection vlan`.
- **B.** You check that all the DHCP clients are in the table.
- **C.** You turn on DHCP snooping and make the right ports trusted.
- **D.** You wait for the clients to renew their leases.
- **E.** You write the ARP ACL for the static addresses and make the ports toward the network devices trusted for DAI.

<a id="v-l58-06"></a>
### V-L58-06 · read an output

```
%SW_DAI-4-DHCP_SNOOPING_DENY: 3 Invalid ARPs (Req) on Fa0/11, vlan 20.([0080.92c4.2201/192.168.10.201/0000.0000.0000/192.168.10.193/…])
```

`0080.92c4.2201` really is the MAC address of the label printer, which has the static address `192.168.10.201`. Is it an attack? What do you do?

<a id="v-l58-07"></a>
### V-L58-07 · true or false, with reasons

“If a port is trusted for DHCP snooping, DAI automatically considers it trusted.”

<a id="v-l58-08"></a>
### V-L58-08 · single choice

An RA guard policy with `device-role host` is attached to a PC's port. What does the switch do?

- **A.** It drops Router Advertisements that **come from** the PC.
- **B.** It drops Router Advertisements **sent to** the PC.
- **C.** It drops the PC's Router Solicitations.
- **D.** It prevents the PC from using IPv6.

<a id="v-l58-09"></a>
### V-L58-09 · review L43 · single choice

A DHCP server is on a different network from the clients. What does the relay put in the giaddr field?

- **A.** The address of the DHCP server.
- **B.** The address of its own interface on the clients' network.
- **C.** `0.0.0.0`.
- **D.** The client's MAC address.

<a id="v-l58-10"></a>
### V-L58-10 · review L20 · single choice

Which field of an ARP reply does an attacker falsify to pretend to be the gateway?

- **A.** The sender's IP address: they write the gateway's, next to their **own** MAC address.
- **B.** The sender's MAC address: they write the gateway's.
- **C.** The target's IP address: they write the gateway's.
- **D.** The type of the frame: they use `0x0800`.

<a id="v-l58-11"></a>
### V-L58-11 · review L21 · single choice

In IPv6, which message does the job of the **ARP reply**?

- **A.** Router Advertisement
- **B.** Neighbor Solicitation
- **C.** Neighbor Advertisement
- **D.** Router Solicitation

<a id="v-l58-12"></a>
### V-L58-12 · review L57 · scenario

A home Wi-Fi router is connected to a wall jack protected by port security: maximum 1 MAC address, sticky, the desktop PC's MAC address already learned, violation mode `restrict`. Can the home router deceive the office PCs with its DHCP server? How are the two defenses different?

---

<a id="l58_s"></a>
## 58.11 Explained solutions

<a id="s-v-l58-01"></a>
### Solution V-L58-01

**Correct answer: C.**

- **A.** The client sends the Discover: it is expected on an untrusted port.
- **B.** The Request comes from the client too.
- **C.** Correct: the Offer is sent by a **server**, which must not be behind an untrusted port. The same goes for Ack and NAK.
- **D.** The Inform comes from a client that asks only for additional settings.

Reread [58.3](#l58_3).

<a id="s-v-l58-02"></a>
### Solution V-L58-02

**`ip dhcp snooping vlan 20`** is missing. The global command turns the feature on, but without a list of VLANs the switch checks nothing. The trusted port is right.

<a id="s-v-l58-03"></a>
### Solution V-L58-03

**Correct answers: A, C, D.**

- **A.** Correct.
- **B.** The gateway is in the Ack, but the switch does not record it.
- **C.** Correct: this is the information that the DHCP server does not have.
- **D.** Correct.
- **E.** The name is not there. The other columns are the IP address, the time left on the lease, and the type.

Reread [58.4](#l58_4).

<a id="s-v-l58-04"></a>
### Solution V-L58-04

**Correct answer: B.**

- **A.** Exceeding a limit would shut down individual ports, not stop all the clients.
- **B.** Correct: the switch adds option 82 with giaddr `0.0.0.0`, and the IOS server drops the message.
- **C.** It is about ARP, not DHCP.
- **D.** This command makes no sense here: the server is on the same network, so no relay is needed.

Reread [58.5](#l58_5).

<a id="s-v-l58-05"></a>
### Solution V-L58-05

**Correct order: C, D, B, E, A.** You turn on DAI last, when the table, the ARP ACL, and the trusted ports are ready. If you turned it on earlier, it would drop the genuine ARP messages of devices that are not in the table yet. Step E could also come earlier, as long as you finish it before A: here we follow the order in 58.6.

<a id="s-v-l58-06"></a>
### Solution V-L58-06

**It does not look like an attack**: the IP and MAC addresses really are those of the label printer, which is asking for the gateway's MAC address (`.193`). It is most likely a false alarm, with two possible explanations: the entry is missing from the ARP ACL, or the entry is there but the ACL is not attached to VLAN 20. Notice the port: **Fa0/11**, while in the network plan the label printer is on Fa0/1 of SW2. Either someone has moved it, or you are on another switch, which does not have that ACL. First check that the device on that port really is the label printer, because a MAC address can be copied. Then add `permit ip host 192.168.10.201 mac host 0080.92c4.2201` and `ip arp inspection filter … vlan 20` on the switch it is connected to. Reread [58.6](#l58_6).

<a id="s-v-l58-07"></a>
### Solution V-L58-07

**False.** They are two independent settings: `ip dhcp snooping trust` and `ip arp inspection trust`. A port can be trusted for one and not for the other, like Fa0/24 in CT-L58-01.

<a id="s-v-l58-08"></a>
### Solution V-L58-08

**Correct answer: A.**

- **A.** Correct: router advertisements must not arrive on a host's port.
- **B.** The real router's advertisements must **reach** the PC: they are what gives it the prefix and the gateway.
- **C.** The Router Solicitation is a host's legitimate question.
- **D.** The PC uses IPv6 normally; it just cannot pretend to be a router.

Reread [58.7](#l58_7).

<a id="s-v-l58-09"></a>
### Solution V-L58-09

**Correct answer: B.**

- **A.** That is the packet's destination, not giaddr.
- **B.** Correct: from giaddr the server works out which pool to use and whom to answer.
- **C.** That is the value **without** a relay. This is why option 82 with a giaddr of zero makes the IOS server suspicious.
- **D.** The client's MAC address is in another field.

Reread [43.7 in L43](L43_dhcpv4.md#l43_7).

<a id="s-v-l58-10"></a>
### Solution V-L58-10

**Correct answer: A.**

- **A.** Correct: the lie is the pair “the gateway's IP address, my MAC address”. That is the pair DAI checks.
- **B.** With the gateway's real IP and MAC addresses, the victims would send their frames to the real gateway.
- **C.** The target is the victim.
- **D.** `0x0800` is IPv4: the frame would no longer be read as ARP.

Reread [20.3](L20_arp.md#l20_3) and [20.6 in L20](L20_arp.md#l20_6).

<a id="s-v-l58-11"></a>
### Solution V-L58-11

**Correct answer: C.**

- **A.** The RA announces a router and the prefix: it is what RA guard checks.
- **B.** The NS is the **question**, like the ARP request.
- **C.** Correct: “that's me, here is my MAC address”.
- **D.** The RS asks whether there are any routers.

Reread [21.6 in L21](L21_icmp_ping_traceroute.md#l21_6).

<a id="s-v-l58-12"></a>
### Solution V-L58-12

**No**, in this case: the home router's MAC address is not the authorized one, so all its frames are dropped, including its Offers, and the violation counter goes up. But this protection is indirect: if that device had the allowed MAC address (or if there were still a free slot), port security would let it through, because it looks at **who** is talking, not at **what** they say. Snooping looks at the **content**: no Offers from an untrusted port, whatever the MAC address. That is why you use them together. Reread [57.4 in L57](L57_port_security.md#l57_4).

---

<a id="l58_k"></a>
## 58.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L58-01 | What does DHCP snooping drop on untrusted ports? | Messages from servers: Offer, Ack, NAK |
| K-L58-02 | Which ports do you make trusted for snooping? | Those toward the DHCP server and toward the network devices that lead to it |
| K-L58-03 | Minimum commands for snooping? | `ip dhcp snooping`, `ip dhcp snooping vlan N`, `ip dhcp snooping trust` on the right port |
| K-L58-04 | What does the binding table contain? | MAC address, IP address, lease, VLAN, port |
| K-L58-05 | Why can option 82 stop DHCP? | It arrives with giaddr `0.0.0.0`, and the IOS server drops the message |
| K-L58-06 | What does DAI compare ARP messages with? | With the ARP ACL, if there is one, then with the binding table |
| K-L58-07 | How do you allow a static address with DAI? | `arp access-list` with `permit ip host … mac host …`, then `ip arp inspection filter … vlan N` |
| K-L58-08 | DAI's default limit on untrusted ports? | 15 ARP messages per second, then err-disabled |
| K-L58-09 | What does RA guard do? | It drops Router Advertisements that arrive on ports with the host role |
| K-L58-10 | Why not turn on DAI together with snooping? | The table is still empty: DAI would drop genuine ARP messages |

---

<a id="l58_f"></a>
## Lesson sources

- Cisco, *IP Addressing Services Configuration Guide*, Catalyst 9300, IOS XE 17.12, chapter *Configuring DHCP* (snooping, option 82, database); *Security Configuration Guide*, same version, chapters *Configuring Dynamic ARP Inspection*, *Configuring IPv6 First Hop Security* (syntax of `ipv6 nd raguard policy`, `device-role`, default `host`).
- Cisco, *DHCP Snooping Interactions with GIADDR and Option 82 on CAT9000*, support document 225929 (option 82 with a giaddr of zero, `DHCPD: inconsistent relay information` messages; accessed December 20, 2026).
- Cisco, *Configuring the Cisco IOS DHCP Server*, IP Addressing Configuration Guide, Cisco IOS XE 17.x (the server drops option 82 with a giaddr of zero if the interface is not trusted): https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_config-dhcp-server-xe.html.
- P. Palúch, *DHCP Snooping and Option 82: Friends or Foes?*, Cisco Live EMEA 2026, CISCOU-2336 (debug messages, `trusted` and `trust-all` on IOS relays and servers): https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2026/pdf/CISCOU-2336.pdf.
- Cisco, *Cisco Catalyst 9800 Series Configuration Best Practices* (by default, the controller forwards DHCP messages without acting as a relay).
- R. Droms, RFC 2131, 1997 (DHCP); M. Patrick, *DHCP Relay Agent Information Option*, RFC 3046, 2001 (option 82).
- D. Plummer, RFC 826, 1982 (ARP).
- E. Levy-Abegnoli and others, *IPv6 Router Advertisement Guard*, RFC 6105, 2011; F. Gont, *Implementation Advice for IPv6 RA-Guard*, RFC 7113, 2014.
- Cisco Networking Academy, Packet Tracer online help, [list of 2960 commands](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): DHCP snooping and `ip arp inspection` commands; no ARP ACLs or RA guard. [What's new in version 9.2](https://tutorials.ptnetacad.net/help/default/whatsNew.htm): RA guard (version 9.2, accessed December 22, 2026).
- Cisco Networking Academy, Packet Tracer activity [11.6.1, *Switch Security Configuration*](https://sites.radford.edu/~hlee3/classes/cs451_spring2026/lab/Cisco/CCNA2_v7_SRWE_spring2024/SRWE%20v7%20Student%20Packet%20Tracer%20Source%20Files/11.6.1%20Packet%20Tracer%20-%20Switch%20Security%20Configuration.docx): trusted ports and the snooping message limit. Student copy hosted by Radford University, accessed December 22, 2026.
- Cisco, official exam topics for 200-301 v2.0, objectives 4.7.a, 4.7.b, 4.7.d.

The Bassi Insurance Agency is invented, and so are the MAC addresses in the examples. The outputs are shortened, and their format varies between models and versions.

---

[← Lesson 57 · Port security and storm control](L57_port_security.md) · [Contents](../README.md#contents) · [Lesson 59 · VPNs and IPsec →](L59_vpn_ipsec.md)
