<a id="l43"></a>
# Lesson 43 · DHCPv4

*Part VI · Services that make everything work*

| | |
| --- | --- |
| **Time** | About an hour and three quarters, including the lab. The natural break is after section 43.5. |
| **You need** | A notebook, Packet Tracer, and the terminal on your computer. |
| **Before this lesson** | [L20 ARP](L20_arp.md) (broadcast and unicast), [L36 Inter-VLAN routing](L36_inter_vlan.md#l36) (subinterfaces), and [L42 HSRP and VRRP](L42_hsrp_vrrp.md) (the virtual gateway). |
| **CCNA v2.0 exam** | 1.7: troubleshoot DHCPv4 on IOS devices acting as client, server, and relay. To find the fault, you first need to know how it is configured: here you do both. |

**By the end of this lesson, you will be able to:**

1. describe the four **DHCP** messages (*Discover, Offer, Request, Ack*), with their addresses and ports;
2. explain the **lease** and how it is renewed;
3. configure a Cisco router as a **DHCP server**: excluded addresses, pool, gateway, DNS, domain, lease time;
4. configure and explain the **relay** with `ip helper-address`;
5. configure a router interface as a **DHCP client**, and check everything with `show ip dhcp binding` and the related commands.

---

<a id="l43_1"></a>
## 43.1 Today's problem: the new laptops

Marta has ordered three laptops for the office, and they arrive on Thursday. But before they get here, something instructive happens. On Wednesday morning, the tablets used by Giorgio and the mechanics and the office PCs start up and find nothing: address `169.254.x.x`, no shop software. The technician goes straight to the network cabinet, looks down, and sighs: next to the switches there is an old mini PC, turned off. On Tuesday evening someone unplugged it to plug in the vacuum cleaner.

It was the **technician's own** mini PC. Until the migration, the provider's box handed out the addresses, but since the Saturday of L37 the box has been on its own, on a small link to `R1-GARAGE`: it no longer sees the VLANs and cannot hand out addresses on their networks. There was already too much to do that day, so the technician improvised and lent the garage the mini PC, running a program that hands out addresses and lends them for twelve hours. Yesterday's leases expired overnight. “It was only supposed to stay there for a week,” the technician admits.

> “Tomorrow I'm turning on three new laptops, and I don't want to type anything in by hand. But the addresses of the whole garage can't depend on one plug. Who will hand them out from now on? And a computer fresh out of the box, which knows nothing about the network: who does it ask?”

The technician plugs it back in for today, but has no doubts: the job moves to `R1-GARAGE`, which is already in all the VLANs, is always on, and is under your own control, including its saved configuration. Before you configure it, though, you need to understand how a computer that has “nothing” manages to get everything it needs.

<a id="l43_p"></a>
### Take a guess

<a id="p-l43-01"></a>
**Take a guess · P-L43-01** · *prediction*

A laptop that has just been turned on has no IP address and does not know where the server that hands them out is. Which IP addresses does it use to send its first request?

- **A.** Source `0.0.0.0`, destination `255.255.255.255`.
- **B.** Source `169.254.x.x`, destination the gateway.
- **C.** Source `0.0.0.0`, destination the DHCP server's address.
- **D.** Source the last address it had, destination `192.168.10.255`.

<a id="p-l43-02"></a>
**Take a guess · P-L43-02** · *prediction*

In a network with many VLANs, the DHCP server is on **another** network, beyond the router. What happens to the laptop's request when it reaches the router?

- **A.** The router forwards it to the server, because it recognizes that it is DHCP.
- **B.** The router answers in place of the server.
- **C.** The router discards it, unless it has been specially configured.
- **D.** The request never reaches the router, because the switch sends it straight to the server.

The answers will come in sections 43.3 and 43.7.

<a id="l43_r"></a>
### What you need to know already

<a id="r-l43-01"></a>
**Quick check · R-L43-01**

What do the addresses `0.0.0.0` (as a source) and `255.255.255.255` (as a destination) mean? Does a router forward a packet sent to `255.255.255.255`?

<details>
<summary>Feedback</summary>

`0.0.0.0` as a source means “I don't have an address yet”; `255.255.255.255` is the **limited broadcast**, “everyone on my local network”. A router does **not** forward it. Reread [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

</details>

<a id="r-l43-02"></a>
**Quick check · R-L43-02**

Does DHCP use TCP or UDP? On which ports?

<details>
<summary>Feedback</summary>

**UDP**: port **67** for the server, **68** for the client. Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

</details>

<a id="r-l43-03"></a>
**Quick check · R-L43-03**

In the garage's VLAN 10, what is the PCs' gateway after lesson 42, and who does it belong to?

<details>
<summary>Feedback</summary>

`192.168.10.161`, the **virtual address** of HSRP group 10: the active router serves it (R1, with the real address `.189`), and R2 (`.190`) takes over if R1 fails. Reread [42.4 in L42](L42_hsrp_vrrp.md#l42_4).

</details>

---

<a id="l43_2"></a>
## 43.2 What a computer asks the network for

In L23 you saw the settings a client must have: address and mask, gateway, DNS server. Typing them in by hand on every computer is slow, and sooner or later someone gets a digit wrong or uses an address that is already taken (Ferri & Co. learned this the hard way). With **DHCP** (*Dynamic Host Configuration Protocol*), a **server** hands them out, and it keeps the list of free addresses and assigned ones.

The server does not give an address away forever: it **lends** it for a certain time, the **lease** (the same word used for renting an apartment). If the computer stays on the network, it renews the loan; if it disappears, sooner or later the address becomes free again for someone else. This is how a network with ten places can serve, over the months, fifty different laptops.

Each piece of information the server sends travels in a field of the message called an **option**, identified by a number. You do not have to learn them by heart, but recognizing them helps you read a capture.

<a id="t-l43-01"></a>
**Table 43.1 · T-L43-01** · the most common DHCP options

| Option | Content | On the Cisco server |
| --- | --- | --- |
| 1 | mask | from `network` |
| 3 | gateway (*router*) | `default-router` |
| 6 | DNS server | `dns-server` |
| 15 | domain name | `domain-name` |
| 51 | lease time | `lease` |
| 53 | message type (Discover, Offer…) | automatic |
| 54 | server identifier (its address) | automatic |

The **address** being offered is not an option: it has its own field in the message (*your IP address*, `yiaddr`).

---

<a id="l43_3"></a>
## 43.3 The four messages: DORA

A client with no address gets its configuration with four messages. Their initials give them a short name: **DORA**.

1. **Discover**. The client shouts to everyone: “is there a DHCP server?”. It has no address, so it uses **`0.0.0.0`** as the source; it does not know where the server is, so it sends to **`255.255.255.255`**, in a frame with destination `ff:ff:ff:ff:ff:ff`. Inside the message is its MAC address.
2. **Offer**. Every server that hears it proposes a free address, with mask, gateway, DNS, and lease time.
3. **Request**. The client chooses one offer (usually the first) and formally asks for it. This message is still a **broadcast**: that way the other servers, if there are any, also know that their offer was turned down, and they free the address. Inside is the identifier of the chosen server.
4. **Ack** (*acknowledgement*). The server confirms: from this moment the address belongs to the client for the length of the lease.

All four travel over **UDP**: to port **67** when they go to the server, to port **68** when they go to the client.

Here is the answer to **P-L43-01**: it is **A**. The client has no address (source `0.0.0.0`) and does not know any server (destination: the limited broadcast). `169.254` (**B**) is what the client gives itself **later**, if nobody answers (L14); and it does not know a gateway yet. The server's address (**C**) is exactly what it does not know. And an old address (**D**) is not its own until the server confirms it: a client that comes back to a network can **ask for it** again, but inside the message, not by using it as the source.

<a id="f-l43-01"></a>
**Figure 43.1**

![The laptop broadcasts a Discover from 0.0.0.0. The router answers with an Offer that proposes 192.168.10.177 with mask and gateway. The laptop broadcasts a Request to accept the offer, and the router confirms with an Ack: the address belongs to the laptop for one day. Now the laptop has its configuration.](../figure/L43/F-L43-01.svg)

DORA: the client asks everyone, the server offers, the client chooses out loud, the server confirms.

<a id="es-l43-01"></a>
**Worked example · ES-L43-01** · the first laptop's DORA

The first laptop (MAC `58:6c:2e:91:a0:3b`) starts up in VLAN 10. The server is R1, which has the real address `192.168.10.189` in that VLAN. Here are the four messages, in the most common case, where the server's replies are unicast.

<a id="t-l43-02"></a>
**Table 43.2 · T-L43-02** · the addresses in DORA

| Message | Source → destination MAC | Source → destination IP | UDP ports |
| --- | --- | --- | --- |
| Discover | laptop → `ff:ff:ff:ff:ff:ff` | `0.0.0.0` → `255.255.255.255` | 68 → 67 |
| Offer | R1 → laptop | `192.168.10.189` → `192.168.10.177` | 67 → 68 |
| Request | laptop → `ff:ff:ff:ff:ff:ff` | `0.0.0.0` → `255.255.255.255` | 68 → 67 |
| Ack | R1 → laptop | `192.168.10.189` → `192.168.10.177` | 67 → 68 |

Two details to notice:

- the **Request** is still a broadcast with source `0.0.0.0`: the client does not use the address until the Ack arrives;
- the Offer and the Ack go to the laptop's **MAC** address, read from the Discover, and to the offered IP address. The laptop accepts the frame because it is addressed to its MAC, even though it has not configured the IP yet.

**The reasoning in brief:** the client speaks in broadcast because it has nothing; the server answers it directly because it knows its MAC address.

> **On the exam · broadcast or unicast?** The client's Discover and Request are **broadcast**. The Offer and Ack are normally **unicast** to the client's MAC. However, a client can set a flag in the message (the *broadcast flag*) to ask for the replies to come as broadcasts; some systems do this, and in a real capture you may see a broadcast Offer and Ack. For the exam, use the rule: Discover and Request broadcast, Offer and Ack unicast.

<a id="q-l43-01"></a>
**Stop and try · Q-L43-01** · *single choice*

Why does the client broadcast the **Request**, even though by now it knows who the server is?

- **A.** Because it does not yet know the MAC of the server it has to reply to.
- **B.** Because the server accepts only broadcast messages.
- **C.** Because broadcast is faster than unicast.
- **D.** Because the other servers need to know which offer it has chosen.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** It has the server's MAC: it was in the frame that carried the Offer. That is not the reason.
- **B.** The server also receives unicast messages: renewals, for example (43.4).
- **C.** It is not faster, and it disturbs every device on the network.
- **D.** Correct: when there are several servers, the Request is also a “no, thank you” to the others, which free the address they proposed.

</details>

---

<a id="l43_4"></a>
## 43.4 The lease: borrowing, renewing, giving back

By default, the Cisco server lends addresses for **one day**. The client does not wait until the last minute:

- **halfway** through the lease (time **T1**, 50%), it sends a **Request** directly to the server, in **unicast**: “may I keep it?”. Usually the server answers with an Ack and the lease starts over;
- if the server does not answer, at **87.5%** of the lease (time **T2**) the client tries again in **broadcast**, addressing any server;
- if the lease expires with no answer, the client must give up the address and start from the beginning with a Discover.

There are other, less famous messages too: **Release** (the client gives the address back, for example with `ipconfig /release`), **Decline** (the client refuses the address because it discovers, with an ARP request, that someone else is already using it: L20), **NAK** (the server refuses a request, for example for an address that does not belong to that network), **Inform** (a client with a static address asks only for the other settings).

<a id="q-l43-02"></a>
**Stop and try · Q-L43-02** · *calculation*

A laptop receives a **one-day** lease at 8:00 on Monday. At what time does it try the first unicast renewal? And, if the server never answers, at what time does it try in broadcast?

<details>
<summary>Feedback</summary>

T1 = 50% of 24 hours = 12 hours → **Monday at 20:00** (if the laptop is on). T2 = 87.5% of 24 hours = 21 hours → **Tuesday at 5:00**. If the laptop is off, it will try when it is turned on again: if the lease is still valid, it asks for the same address back; otherwise it starts again with a Discover.

</details>

---

<a id="l43_5"></a>
## 43.5 Configuring R1 as a DHCP server

The addressing plan (L17) already says what to hand out and what not to. In each VLAN there are **static** addresses (virtual gateway, real addresses of the routers, servers, printers, network devices) and a **range** to lend.

<a id="t-l43-03"></a>
**Table 43.3 · T-L43-03** · the garage's DHCP pools

| VLAN | Network | Gateway (VIP) | To exclude | The pool hands out |
| --- | --- | --- | --- | --- |
| 10 OFFICE | 192.168.10.160/27 | .161 | .161–.174, .189–.190 | .175–.188 |
| 20 STOREROOM | 192.168.10.192/28 | .193 | .193–.194, .201, .205–.206 | .195–.200 and .202–.204 |
| 30 GARAGE | 192.168.10.208/28 | .209 | .209–.210, .221–.222 | .211–.220 |
| 40 GUEST | 192.168.10.0/25 | .1 | .1–.9, .125–.126 | .10–.124 |
| 50 VOICE | 192.168.11.0/26 | 192.168.11.1 | .1–.9, .61–.62 | .10–.60 |

There is no pool for VLAN 60 (the cameras have static addresses, from `192.168.11.70` to `.80`) or for VLAN 99 (the management addresses of the network devices are configured by hand). The guest pool stays ready for the Wi-Fi in Part VII.

The IOS DHCP server is enabled by default: all you have to do is create the pools. The configuration takes three moves: **exclude**, **create the pool**, **describe it**.

<a id="es-l43-02"></a>
**Worked example · ES-L43-02** · the office pool

It is Thursday, during the lunch break. This can be done while the garage is open: moving the DHCP server interrupts nobody, because the computers that are on already have their lease and keep using it. Until today, R1 has been passing the VLANs' DHCP requests to the technician's mini PC, `192.168.10.233`, in the management VLAN (you will understand how in 43.7). First move: R1 stops forwarding, and the technician turns off the mini PC and takes it back.

```
R1-GARAGE(config)# interface GigabitEthernet0/0/1.10
R1-GARAGE(config-subif)# no ip helper-address 192.168.10.233
R1-GARAGE(config-subif)# exit
```

(The same line must be removed from `.20`, `.30`, and `.50`, and from all four subinterfaces of `R2-GARAGE`, where you copied it in L42.) The mini PC was on Fa0/10 of `SW1-OFFICE`, in VLAN 99: the port goes back to the parking VLAN, like all the unused ones (L29).

```
SW1-OFFICE(config)# interface FastEthernet0/10
SW1-OFFICE(config-if)# description UNUSED
SW1-OFFICE(config-if)# switchport access vlan 998
SW1-OFFICE(config-if)# shutdown
```

Then, on R1, the addresses that must never be handed out, in **global configuration**:

```
R1-GARAGE(config)# ip dhcp excluded-address 192.168.10.161 192.168.10.174
R1-GARAGE(config)# ip dhcp excluded-address 192.168.10.189 192.168.10.190
```

Finally, the pool:

```
R1-GARAGE(config)# ip dhcp pool OFFICE
R1-GARAGE(dhcp-config)# network 192.168.10.160 255.255.255.224
R1-GARAGE(dhcp-config)# default-router 192.168.10.161
R1-GARAGE(dhcp-config)# dns-server 192.168.10.246
R1-GARAGE(dhcp-config)# domain-name rossisgarage.example
R1-GARAGE(dhcp-config)# lease 1
R1-GARAGE(dhcp-config)# end
```

Line by line:

- `ip dhcp excluded-address first [last]`: a single address or a range that the server will **never hand out**. You type it **outside** the pool, and it applies to all pools;
- `ip dhcp pool OFFICE`: creates the pool and takes you to `(dhcp-config)#` mode. You are free to choose the name; a meaningful one helps;
- `network`: the pool's network, with the mask (or with the prefix length: `network 192.168.10.160 /27`). From this line the server works out the possible addresses, `.161`–`.190` minus the excluded ones, and the mask to give the clients;
- `default-router`: the gateway, meaning the HSRP **VIP**, not R1's real address;
- `dns-server`: for now it is still the provider's box, `192.168.10.246`, which the clients were already using. You will sort out DNS in L44;
- `domain-name`: the **DNS suffix** that clients add to short names; in `ipconfig /all` you find it as “Connection-specific DNS Suffix” (L02, L23);
- `lease 1`: one day, which is already the default; you type it to make it clear. The full form is `lease days [hours [minutes]]` (for example `lease 0 8` for eight hours), or `lease infinite`.

How does R1 know that the `OFFICE` pool serves VLAN 10? From the **interface** where the Discover arrives: subinterface `.10` has the address `192.168.10.189/27`, which is on the network of the `OFFICE` pool. For the other pools, repeat with the values in T-L43-03.

**The reasoning in brief:** first remove what must not be lent, then describe the network, the (virtual) gateway, the DNS server, the domain, and the lease time. The address of the interface that receives the request determines the right pool.

> **Common mistake.** Creating the pool **before** the exclusions, on a network that is already running. In the seconds in between, a client that asks for an address could receive `.161` itself, the gateway. Before R1 offers an address, it tries pinging it and usually notices (you will see this in 43.6), but do not count on it: exclusions first, then the pool.

> **Common mistake.** Typing `default-router 192.168.10.189`, R1's real address. Everything works as long as R1 is alive; when it fails, the PCs have a dead gateway and HSRP is useless. The gateway to hand out is the **VIP**.

> **Common mistake.** Copying the `network` line from one pool to another and forgetting to change the **mask**. The garage's networks are not all the same size (/27, /28, /25, /26): the pool's mask is the one the clients receive, and if it is wrong, the clients get the “local or remote” decision wrong (L13).

> **In the real world · and if R1 fails?** With HSRP, if R1 stops, R2 carries the traffic between the VLANs, but the DHCP server is only on R1 and stops with it. Clients already on the network keep their address **as long as the lease lasts**: those that renewed it halfway, as the rule says, have at least half a day ahead of them. A **new** laptop, on the other hand, gets nothing, and if the failure lasts more than a day, the others lose their addresses too. It is a step back from L42, where the mini PC answered even with R1 off, and Marta needs to be told: in exchange, the service no longer depends on a borrowed machine. For the Internet, DNS, and the body shop, nothing changes: with R1 off they were down before, and they still are. Larger networks use two servers that split the addresses of each network between them (half each, for example), or a redundant central server. For the garage, this is enough for now.

<a id="q-l43-03"></a>
**Stop and try · Q-L43-03** · *find the mistake*

A colleague has written the storeroom pool like this:

```
R1-GARAGE(config)# ip dhcp pool STOREROOM
R1-GARAGE(dhcp-config)# network 192.168.10.192 255.255.255.224
R1-GARAGE(dhcp-config)# default-router 192.168.10.193
R1-GARAGE(dhcp-config)# dns-server 192.168.10.246
```

The first tablets work, and nobody notices anything. Find the mistake, and say which wrong addresses R1 could lend when there are more tablets. (The excluded addresses are the ones in T-L43-03.)

<details>
<summary>Feedback</summary>

The pool's mask is **`255.255.255.224`** (/27), while VLAN 20 is a **/28** (`255.255.255.240`). For the pool, the network goes from `.192` to `.223`: once the nine good addresses run out, R1 could lend `.207`, which is the **broadcast** address in VLAN 20, or the addresses from `.208` up, which belong to VLAN **30** and do not work in the storeroom. In the meantime, all the tablets receive the wrong mask and believe that the workshop floor's addresses are **local**: they look for them with ARP instead of going through the gateway (L13, L20). The shop server (`.170`) and the Internet are outside the /27 as well, and that is why the mistake stays hidden. Fix: `network 192.168.10.192 255.255.255.240`, then a renewal on the tablets.

</details>

> **Break.** If you need one, stop here. When you start again, recite the four DORA messages, saying broadcast or unicast for each one, and write the lines of the `OFFICE` pool from memory.

---

<a id="l43_6"></a>
## 43.6 Thursday afternoon: checking

At 15:05 the courier delivers the laptops, and Marta, who can't wait, turns them on right away, while you are in the storeroom. They work. But in R1's log you find two lines:

```
%DHCPD-4-PING_CONFLICT: DHCP address conflict:  server pinged 192.168.10.175.
%DHCPD-4-PING_CONFLICT: DHCP address conflict:  server pinged 192.168.10.176.
```

Before it offers an address, the Cisco server sends a **ping** to that address (by default two Echo Requests, with a short wait). If someone answers, the address is taken: the server marks it as a **conflict**, stops handing it out, and tries the next one. Who answered? Marta's PC and the other office PC, which still have `.175` and `.176`, received this morning from the mini PC, with a lease valid until tonight. R1 had no way of knowing: the list of leases was on the mini PC, and as far as the router knew, those addresses were free. (A PC with a firewall that blocks pings would not have answered, and R1 would have offered `.175`. There is a second check: before the laptop uses an address, it looks for it with ARP; if someone answers, it sends a **Decline**, and the server records the conflict at that point.)

```
R1-GARAGE# show ip dhcp conflict
IP address        Detection method   Detection time          VRF
192.168.10.175    Ping               Apr 15 2027 03:05 PM
192.168.10.176    Ping               Apr 15 2027 03:05 PM
```

Nothing serious: the ping did its job. To tidy up, run `ipconfig /release` on the two old PCs: they give up their addresses. Now `.175` and `.176` really are free, and you can empty the conflict list:

```
R1-GARAGE# clear ip dhcp conflict *
```

Then, on Marta's PC and right after that on the other one, run `ipconfig /renew`: R1 lends them `.175` and `.176`, the same ones as before, but this time they are on its list. For the tablets and phones there is no hurry: they also have a lease from the mini PC, and when it expires, by tonight, they will start over and ask R1. If in the meantime R1 finds that one of their addresses is taken, it skips it, as it did with `.175`. Here is the office list:

```
R1-GARAGE# show ip dhcp binding
Bindings from all pools not associated with VRF:
IP address      Client-ID/          Lease expiration        Type       State      Interface
                Hardware address/
                User name
192.168.10.175  0100.1a2b.3c4d.5e   Apr 16 2027 03:31 PM    Automatic  Active     GigabitEthernet0/0/1.10
192.168.10.176  01f4.8e38.2c66.d1   Apr 16 2027 03:33 PM    Automatic  Active     GigabitEthernet0/0/1.10
192.168.10.177  0158.6c2e.91a0.3b   Apr 16 2027 03:05 PM    Automatic  Active     GigabitEthernet0/0/1.10
192.168.10.178  0158.6c2e.91a0.7f   Apr 16 2027 03:06 PM    Automatic  Active     GigabitEthernet0/0/1.10
192.168.10.179  0158.6c2e.91b2.14   Apr 16 2027 03:06 PM    Automatic  Active     GigabitEthernet0/0/1.10
…
```

How to read it:

- **IP address:** the address on loan;
- **Client-ID:** for an Ethernet client it is `01` (the type, “Ethernet”) followed by the **MAC**. `0100.1a2b.3c4d.5e` is `01` + `00:1a:2b:3c:4d:5e`: Marta's PC, with `.175`;
- **Lease expiration:** when it expires, if the client does not renew it (one day after it was granted);
- **Type:** *Automatic* for normal leases, *Manual* for reservations (coming up shortly);
- **Interface:** the subinterface where the request arrived, which tells you the VLAN.

And on the laptop's side, `ipconfig /all` (shortened) confirms everything:

```
   Connection-specific DNS Suffix  . : rossisgarage.example
   DHCP Enabled. . . . . . . . . . . : Yes
   IPv4 Address. . . . . . . . . . . : 192.168.10.177(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.224
   Lease Obtained. . . . . . . . . . : Thursday, April 15, 2027 3:05:14 PM
   Lease Expires . . . . . . . . . . : Friday, April 16, 2027 3:05:14 PM
   Default Gateway . . . . . . . . . : 192.168.10.161
   DHCP Server . . . . . . . . . . . : 192.168.10.189
   DNS Servers . . . . . . . . . . . : 192.168.10.246
```

Notice that **DHCP Server** and **Default Gateway** are different: the server is R1 with its real address in the VLAN, the gateway is the VIP.

Two more useful commands: `show ip dhcp pool` (how many addresses each pool has, how many are leased, how many are excluded) and `show ip dhcp server statistics` (how many messages of each type the server has received and sent).

> **Under the hood · reservations.** In L23 you saw that a device that must always have the same address can receive it from DHCP with a **reservation**. On IOS you do this with a pool dedicated to a single client: instead of `network` you type `host` with the address and mask, and `client-identifier` with `01` followed by the MAC (for Marta's PC, `0100.1a2b.3c4d.5e`), plus the gateway and DNS. In the list of leases it will appear with type *Manual*. At the garage, the printer and the network devices keep the address typed in by hand, outside the pool ranges: this choice is just as valid.

<a id="cg-l43-01"></a>
**Guided case · CG-L43-01** · a laptop in the storeroom

Giorgio connects one of the new laptops in the storeroom, the one with MAC `58:6c:2e:91:a0:3b`, after giving back its office address. In `show ip dhcp binding` you find:

```
192.168.10.198  0158.6c2e.91a0.3b   Apr 17 2027 10:12 AM    Automatic  Active     GigabitEthernet0/0/1.20
```

Fill in the blanks.

1. The laptop is in VLAN **____**; you can tell from the **____** column.
2. The address comes from the pool **____**, which starts at `.195`: `.193` is **____** and `.194` is **____**. Addresses `.195` to `.197` are already on loan to other devices, so the first free one is `.198`.
3. As its gateway, it received **____**.
4. The lease expires on **____**, so it was granted on **____** at about 10:12.
5. If Giorgio does not turn it off, the laptop tries to renew it in unicast at about **____** on the same day it was granted.

<details>
<summary>Feedback</summary>

1. VLAN **20**: **Interface** column, subinterface `.20`.
2. The **STOREROOM** pool; `.193` is the **virtual gateway**, `.194` is **excluded** by the plan (T-L43-03).
3. **`192.168.10.193`**.
4. It expires on **April 17** at 10:12, so it was granted on **April 16** at 10:12 (one-day lease).
5. At about **22:12** (T1, halfway through the lease).

</details>

---

<a id="l43_7"></a>
## 43.7 The relay: when the server is on another network

The Discover is a broadcast, and broadcasts **do not cross routers** (L14, L20). If the DHCP server is in the same VLAN as the clients, or is the router itself, as at the garage, there is no problem. But many networks have **only one** DHCP server, perhaps in a server VLAN, serving all the others. How do the Discovers reach it?

The router takes care of it with the **relay** function (*DHCP relay agent*). On the interface facing the clients you type:

```
Router(config-if)# ip helper-address 10.50.99.10
```

From then on, when the interface receives a DHCP broadcast, the router:

1. turns it into a **unicast** message to the server `10.50.99.10`, with one of its **own** addresses as the source (usually that interface's address);
2. also writes that address in a field of the message, the **giaddr** (*gateway IP address*, the relay's address). The giaddr is what tells the server **which network** the request comes from, and therefore which pool (or *scope*, as Windows servers call it) to choose the address from;
3. receives the server's reply, which comes back in unicast to the giaddr, and delivers it to the client on its network.

The messages are still the four of DORA, in the same order; each one just makes one extra stop:

<a id="t-l43-04"></a>
**Table 43.4 · T-L43-04** · DORA through the relay

| Message | On the client's network | Between relay and server |
| --- | --- | --- |
| 1. Discover | client → everyone, broadcast | relay → server, unicast, with the giaddr |
| 2. Offer | relay → client | server → giaddr, unicast |
| 3. Request | client → everyone, broadcast | relay → server, unicast, with the giaddr |
| 4. Ack | relay → client | server → giaddr, unicast |

Between relay and server, the destination port is **67** in both directions, because the relay also listens on the server port. The client, however, always receives on 68. After the Ack, the client has an address and a gateway: the renewal halfway through the lease (T1) is sent in unicast **directly** to the server, like any other packet, with no work for the relay.

Here is the answer to **P-L43-02**: it is **C**. Without configuration, the router **discards** the broadcast like any other (**A** is wrong: being DHCP is not enough). The router answers in place of the server (**B**) only if **it** is the server, with a pool for that network, like R1 at the garage. And the switch (**D**) is not involved: it floods the broadcast only within the VLAN, and the server is in another one.

<a id="f-l43-02"></a>
**Figure 43.2**

![The laptop broadcasts a Discover. The router, configured with ip helper-address, forwards it in unicast to the DHCP server on another network, writing the address of its own interface in the giaddr field. The server chooses the pool based on the giaddr and replies to the router, which delivers the reply to the laptop.](../figure/L43/F-L43-02.svg)

The relay: the router receives the broadcast Discover and forwards it in unicast to the server, writing the address of the client-facing interface in the giaddr.

> **Under the hood · the technician's temporary solution.** From the Saturday of the migration (L37) until this Thursday, this is exactly how the garage worked: the DHCP server was the mini PC `192.168.10.233`, in VLAN 99, and the technician had typed `ip helper-address 192.168.10.233` on the subinterfaces of the VLANs with clients; since L42 the line had been on R2 too. Each router writes its **real** address in the giaddr, not the VIP: the server receives two copies of the same Discover, one from R1 and one from R2, and the client accepts only one Offer. That is why, in ES-L43-02, the first move was to remove that line. The relay was configured correctly: the weak point was the server, a borrowed machine that nobody was looking after. A central server that is **well maintained**, on the other hand, is a normal choice. Note that `ip helper-address` also forwards other UDP broadcasts in unicast besides DHCP (TFTP and DNS, for example): it usually causes no trouble, but it is good to know.

<a id="es-l43-03"></a>
**Worked example · ES-L43-03** · the forgotten relay

The **Le Querce Farm Stay** (an invented case) has a router with one subinterface per VLAN and a Windows server running DHCP for all the VLANs, `10.50.99.10`, in VLAN 99, the server VLAN. On Friday the farm stay's technician adds VLAN 30 for the new conference room: the technician creates the VLAN on the switches, subinterface `.30` with `10.50.30.1/24` and, on the server, the pool for `10.50.30.0/24`. On Monday the laptops of the people attending the conference show `169.254.x.x`.

1. **The symptom.** `169.254` means “I asked and nobody answered” (L14). The problem is between the laptop and the server.
2. **The comparison.** A VLAN that works against the one that does not:

```
RT-QUERCE# show ip interface GigabitEthernet0/0/1.10 | include Helper
  Helper address is 10.50.99.10
RT-QUERCE# show ip interface GigabitEthernet0/0/1.30 | include Helper
  Helper address is not set
```

3. **The diagnosis.** The relay is missing on the new subinterface: the Discovers reach the router and stop there.
4. **The fix.**

```
RT-QUERCE(config)# interface GigabitEthernet0/0/1.30
RT-QUERCE(config-subif)# ip helper-address 10.50.99.10
```

5. **The test.** On a laptop, `ipconfig /renew`: it receives `10.50.30.x`. On the server, the pool for VLAN 30 shows its first lease.

**The reasoning in brief:** `169.254` in a single VLAN, with the server on another network, should make you think of the relay right away. You compare the configuration of the new VLAN with one that works. The pool on the server is not enough on its own: something has to bring it the requests.

<a id="q-l43-04"></a>
**Stop and try · Q-L43-04** · *single choice*

How does the farm stay's server know that it must give out an address from the network `10.50.30.0/24` and not from `10.50.10.0/24`?

- **A.** From the giaddr field, which the router filled in with `10.50.30.1`.
- **B.** From the laptop's MAC address.
- **C.** From the VLAN written in the message's 802.1Q tag.
- **D.** It picks at random among all the pools that still have free addresses.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the giaddr is the address of the relay's interface facing the clients, and it belongs to the right network.
- **B.** The MAC identifies the client, not its network: the same laptop can move from one VLAN to another.
- **C.** The 802.1Q tag exists only on the trunk between switch and router; the message forwarded to the server is a unicast IP packet, without the tag of the VLAN it came from.
- **D.** It would hand out addresses from the wrong networks: the laptop would not be able to communicate.

</details>

---

<a id="l43_8"></a>
## 43.8 The router as a DHCP client

A router interface can also **receive** its address from a DHCP server. This happens mostly on the side facing the provider, when the provider assigns the address dynamically, or in a lab. The garage does not need it: from L45 on, R1 will have a static public address. But try it, for example with a test router connected to your home modem:

```
R-TEST(config)# interface GigabitEthernet0/0/0
R-TEST(config-if)# ip address dhcp
R-TEST(config-if)# no shutdown
```

After a few seconds, the log shows:

```
%DHCP-6-ADDRESS_ASSIGN: Interface GigabitEthernet0/0/0 assigned DHCP address 192.168.1.57, mask 255.255.255.0, hostname R-TEST
```

And here is the check:

```
R-TEST# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.168.1.57    YES DHCP   up                    up
…
R-TEST# show ip route static
…
S*    0.0.0.0/0 [254/0] via 192.168.1.1
```

Two things to notice. The **Method** column says `DHCP` instead of `manual`. And the router used the gateway it received (option 3) to install a **default route** with administrative distance **254**: very high, so that any route configured by hand (L37) takes priority. `show dhcp lease` shows the details of the lease.

<a id="q-l43-05"></a>
**Stop and try · Q-L43-05** · *single choice*

After `ip address dhcp`, the line `S* 0.0.0.0/0 [254/0] via 192.168.1.1` appears in R-TEST's routing table. Where does this route come from?

- **A.** The technician typed it by hand with `ip route`.
- **B.** From OSPF.
- **C.** From the gateway supplied by the DHCP server.
- **D.** It is the route for the connected network.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** A route typed by hand would have distance 1, unless told otherwise.
- **B.** An OSPF route would be marked `O` (or `O*E2` for the default route), with distance 110.
- **C.** Correct: IOS installs it with administrative distance 254.
- **D.** The connected network is `192.168.1.0/24`, marked `C`, not `0.0.0.0/0`.

</details>

---

<a id="l43_9"></a>
## 43.9 Lab: server and relay in Packet Tracer

<a id="a-l43-01"></a>
**Activity · A-L43-01** · R1 hands out the addresses

A smaller version of the garage, without VLANs and without HSRP: two networks on two ports of one router. Suggested file: `L43_dhcp.pkt`.

1. **The devices.** One **ISR4331** router (`R1-GARAGE`), two **2960** switches (`SW-OFFICE`, `SW-STOREROOM`), three PCs: `PC1` and `PC2` on the office switch, `PC3` on the storeroom one.
2. **R1's interfaces.** G0/0/1 to `SW-OFFICE`: `192.168.10.161 255.255.255.224`. G0/0/2 to `SW-STOREROOM`: `192.168.10.193 255.255.255.240`. `no shutdown` on both. G0/0/2 needs the **GLC-T** module, to be installed with the router turned off ([A-L35-02](L35_primo_router.md#a-l35-02)). (Here, without HSRP, the gateway is the interface's address.)
3. **The exclusions.** `ip dhcp excluded-address 192.168.10.161 192.168.10.174`, `ip dhcp excluded-address 192.168.10.189 192.168.10.190`, `ip dhcp excluded-address 192.168.10.193 192.168.10.194`, `ip dhcp excluded-address 192.168.10.201`, `ip dhcp excluded-address 192.168.10.205 192.168.10.206`.
4. **The pools.** `OFFICE`: `network 192.168.10.160 255.255.255.224`, `default-router 192.168.10.161`, `dns-server 192.168.10.246`. `STOREROOM`: `network 192.168.10.192 255.255.255.240`, `default-router 192.168.10.193`, `dns-server 192.168.10.246`. In Packet Tracer, `domain-name` and `lease` may be missing from the pool commands in versions before 9.2: here these three lines are enough. (Optional, from 9.2 on: add `domain-name rossisgarage.example` and `lease 1`, then look for the expiration time in `show ip dhcp binding`.)
5. **The clients.** Wait until the links are green; otherwise the request gets lost. On each PC, *Desktop → IP Configuration* → **DHCP**. After a moment, “DHCP request successful” appears and the fields fill in.
6. **The check.** On R1: `show ip dhcp binding` and `show ip dhcp pool`. On a PC: `ipconfig /all` in the *Command Prompt*.
7. **DORA in slow motion.** Switch to **Simulation**, with the filter on **DHCP**. On `PC3`, go back from *Static* to *DHCP* and move forward one step at a time: count the messages and click each one to look at the IP addresses and UDP ports.

<details>
<summary>What to expect</summary>

- `PC1` and `PC2` receive `.175` and `.176` (starting from the first address that is not excluded), mask `255.255.255.224`, gateway `.161`. `PC3` receives `.195`, gateway `.193`.
- `show ip dhcp binding` lists the three leases; in Packet Tracer the column may show the PC's **MAC** directly, without the `01` prefix, and some IOS XE columns (*State*, *Interface*) may be missing.
- In simulation mode you see four messages: Discover and Request from `0.0.0.0` to `255.255.255.255`, Offer and Ack from the router. Packet Tracer might show the Offer and Ack as broadcasts: this is the *broadcast flag* case from 43.3. Ports: 68 for the client, 67 for the server.
- The DNS server `192.168.10.246` does not exist here: it is there only so that you can see the setting arrive. The DNS suffix, however, stays empty, because you did not type `domain-name` in the pool: with that line, on a real router, you would see it in `ipconfig /all`.

</details>

<a id="a-l43-02"></a>
**Activity · A-L43-02** · variation without instructions: the central server

Go back to the file from A-L43-01. Now the addresses must come from a **Server-PT** connected to a third port of R1 (G0/0/0), on the network `172.16.99.0/24`, with address `172.16.99.10` and gateway `172.16.99.1`. R1 must no longer have any pools. Make all three PCs receive an address on their **own** network again. Hint: the Server-PT's DHCP service is in the *Services* tab and accepts several pools.

<details>
<summary>What to expect</summary>

You need four things: (1) R1's G0/0/0 with `172.16.99.1/24`; (2) on the server, the DHCP service set to *On* and two pools with the same starting addresses as before: network `192.168.10.160`, mask `255.255.255.224`, gateway `.161`, first address `.175`; network `192.168.10.192`, mask `255.255.255.240`, gateway `.193`, first address `.195`; (3) R1's pools removed (`no ip dhcp pool OFFICE`, `no ip dhcp pool STOREROOM`); (4) **`ip helper-address 172.16.99.10`** on G0/0/1 **and** on G0/0/2. If you forget the relay on one of the two ports, the PCs on that network are left without an address (Packet Tracer reports that the request failed; the PC may show a `169.254` address): it is the forgotten relay from ES-L43-03. If the server gives an office PC a storeroom address, check the server's pools. With a relay, the choice is based on the giaddr, so the pool's network must be the PC's network, and the gateway written in each pool must be exactly the address of the R1 interface that acts as the relay for that network. The pool that is already there, `serverPool`, is for the server's own network (`172.16.99.0/24`): leave it as it is and create two new ones.

</details>

<a id="ct-l43-01"></a>
**Your turn · CT-L43-01** · the body shop's DHCP

`R-BODYSHOP` has to hand out the addresses on its LAN, `192.168.10.128/27`, gateway `192.168.10.129` (its own G0/0/1). Luca, who runs the body shop, wants to keep the first ten host addresses after the gateway available for static use (his reception PC, `.130`, the paint booth, and whatever comes next). For DNS, for now, the provider's box `192.168.10.246`; domain `rossisgarage.example`; an 8-hour lease, because many laptops belonging to insurance adjusters and customers pass through the body shop.

Write the complete configuration, in the right order, and say how many addresses the pool will be able to lend.

<details>
<summary>Solution</summary>

```
R-BODYSHOP(config)# ip dhcp excluded-address 192.168.10.129 192.168.10.139
R-BODYSHOP(config)# ip dhcp pool BODYSHOP
R-BODYSHOP(dhcp-config)# network 192.168.10.128 255.255.255.224
R-BODYSHOP(dhcp-config)# default-router 192.168.10.129
R-BODYSHOP(dhcp-config)# dns-server 192.168.10.246
R-BODYSHOP(dhcp-config)# domain-name rossisgarage.example
R-BODYSHOP(dhcp-config)# lease 0 8
```

The network's host addresses go from `.129` to `.158` (30 addresses). Excluded: `.129` (the gateway) and the ten that follow, `.130`–`.139`: 11 in all. The pool lends **`.140`–`.158`, that is, 19 addresses**. A good answer puts the exclusions **before** the pool, uses `lease 0 8` (zero days, eight hours), and types `ip dhcp excluded-address` in global configuration, not among the pool's lines. The DNS server in the provider's box can be reached from the body shop through R1, like every other destination at the garage.

</details>

---

<a id="l43_10"></a>
## 43.10 Explain it in your own words

<a id="e-l43-01"></a>
**Explain it in your own words · E-L43-01** · *open answer*

Explain to Marta, in 5–7 lines, how a laptop fresh out of the box managed to receive everything it needs, and why R1 reported two conflicts on Thursday afternoon. Use the words loan, everyone, and confirm.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the laptop asks **everyone**, because it knows nobody, and that only the router answers;
- explains the offer and how the router **confirms** it, and that the address is a **loan** for a limited time that gets renewed;
- links the conflicts to the addresses still in use by the old PCs, which the router discovered with a check before offering them.

**Example:** “When the new laptop is first turned on, it knows nothing: it shouts to everyone on the network, ‘can anyone give me an address?’. The router answers with a proposal: an address, who to go through to get out, who to ask about names. The laptop says ‘I'll take it’, and the router confirms. It is a one-day loan, which the laptop renews by itself as long as it stays on the network. On Thursday, before lending the first two addresses, the router checked whether they were free. Somebody answered: your PC and the one next to it, which still had the addresses the old mini PC gave them that morning. The router skipped them, and afterwards we sorted it out.”

</details>

---

<a id="l43_r2"></a>
## Summary

- **DHCP** hands out address, mask, gateway (option 3), DNS (6), domain (15), and lease time (51), on **loan** (*lease*). UDP: server **67**, client **68**.
- **DORA:** **Discover** (broadcast, from `0.0.0.0` to `255.255.255.255`), **Offer** (normally unicast to the client's MAC), **Request** (broadcast, announces the choice), **Ack** (normally unicast). The *broadcast flag* can make the Offer and Ack arrive as broadcasts.
- **Lease:** renewal in unicast at **50%** (T1), in broadcast at **87.5%** (T2); when it expires, the client starts from the beginning. Other messages: Release, Decline, NAK, Inform. Default on IOS: **1 day**.
- **IOS server:** `ip dhcp excluded-address` (global, before the pool); `ip dhcp pool NAME` → `network`, `default-router` (the **VIP** if there is an FHRP), `dns-server`, `domain-name`, `lease days [hours [minutes]]`. The pool is chosen from the address of the receiving interface.
- **Checking:** `show ip dhcp binding` (Client-ID = `01` + MAC), `show ip dhcp pool`, `show ip dhcp conflict`, `clear ip dhcp conflict *`. The server sends a **ping** before it offers an address and records the **conflicts**.
- **Relay:** `ip helper-address server-IP` on the clients' interface: the broadcast becomes unicast, with the **giaddr** showing the network. There are still four messages, in the same order. `169.254` in a single VLAN with a remote server → check the relay.
- **Client:** `ip address dhcp`; in `show ip interface brief`, Method `DHCP`; the default route received has distance **254**.

---

<a id="l43_v"></a>
## 43.11 Lesson quiz

Twelve questions; the last four review L14, L42, L22, and L23. Note how sure you are, then check in section 43.12.

<a id="v-l43-01"></a>
### V-L43-01 · put in order

Put in order the messages a client uses to get its first address.

- **A.** Request
- **B.** Offer
- **C.** Ack
- **D.** Discover

<a id="v-l43-02"></a>
### V-L43-02 · single choice

What is the UDP destination port of a Discover, and what is the destination port of the Offer?

- **A.** 68 and 67
- **B.** 67 and 68
- **C.** 53 and 67
- **D.** 67 and 67

<a id="v-l43-03"></a>
### V-L43-03 · read an output

Near the car lifts, the technician connects a laptop with a cable. On R1 you read:

```
IP address      Client-ID/          Lease expiration        Type       State      Interface
192.168.10.212  01c8.d9d2.4e10.77   Apr 20 2027 07:58 AM    Automatic  Active     GigabitEthernet0/0/1.30
```

What is the device's MAC, which VLAN is it in, and which pool does the address come from? Which gateway did it receive?

<a id="v-l43-04"></a>
### V-L43-04 · find the mistake

A colleague configures the storeroom pool like this:

```
ip dhcp excluded-address 192.168.10.193 192.168.10.194
ip dhcp excluded-address 192.168.10.201
ip dhcp excluded-address 192.168.10.205 192.168.10.206
ip dhcp pool STOREROOM
 network 192.168.10.192 255.255.255.240
 default-router 192.168.10.205
 dns-server 192.168.10.246
```

Everything works. Then, during a test, R1 is turned off and the tablets can no longer reach the shop software, even though R2 has become active. Find the mistake.

<a id="v-l43-05"></a>
### V-L43-05 · scenario

In a company, the DHCP server is `10.1.99.20`. The router has `ip helper-address 10.1.99.20` on the subinterfaces of VLANs 10 and 20. VLAN 40 is added, with its subinterface and a pool on the server. The clients in VLAN 40 get `169.254.x.x`; those in VLANs 10 and 20 work. What is the most likely cause, and what is the fix?

<a id="v-l43-06"></a>
### V-L43-06 · true or false, with reasons

“The addresses excluded with `ip dhcp excluded-address` apply only to the pool you create right afterwards.”

<a id="v-l43-07"></a>
### V-L43-07 · calculation

The body shop's pool has `lease 0 8`. A laptop receives its address at 9:00. At what time does it try to renew in unicast, and at what time, if the server does not answer, in broadcast?

<a id="v-l43-08"></a>
### V-L43-08 · multiple choice (more than one correct answer)

Which messages does the client send **in broadcast** when it joins a network for the first time? Select all the correct answers.

- **A.** Discover
- **B.** Offer
- **C.** Request
- **D.** Ack
- **E.** The renewal halfway through the lease

<a id="v-l43-09"></a>
### V-L43-09 · review L14 · single choice

A PC shows `169.254.80.12`. What does this tell you?

- **A.** It received a public address from the provider.
- **B.** It is an address typed in by hand.
- **C.** The DHCP server has run out of addresses and gave it a spare one.
- **D.** It asked for an address with DHCP and no server answered.

<a id="v-l43-10"></a>
### V-L43-10 · review L42 · single choice

A PC in VLAN 10 sends an ARP request for its gateway `192.168.10.161`. Who answers, and with which MAC?

- **A.** R1, with the real MAC of its G0/0/1 interface.
- **B.** The active router of HSRP group 10, with the virtual MAC `0000.0c9f.f00a`.
- **C.** R1 and R2 together, each with its own MAC.
- **D.** The DHCP server, with the MAC it wrote in the lease.

<a id="v-l43-11"></a>
### V-L43-11 · review L22 · single choice

Why does DHCP use UDP and not TCP?

- **A.** Because a client with no address cannot open a TCP connection.
- **B.** Because TCP does not have ports.
- **C.** Because UDP is reliable and guarantees message delivery on its own.
- **D.** Because TCP does not work inside a LAN.

<a id="v-l43-12"></a>
### V-L43-12 · review L23 · scenario

In `ipconfig /all` on an office laptop you read “Default Gateway: 192.168.10.161” and “DHCP Server: 192.168.10.189”. A colleague says it is a mistake: “the DHCP server should be the gateway”. Is the colleague right?

---

<a id="l43_s"></a>
## 43.12 Explained solutions

<a id="s-v-l43-01"></a>
### Solution V-L43-01

**Correct order: D, B, A, C.** Discover, Offer, Request, Ack. Reread [43.3](#l43_3).

<a id="s-v-l43-02"></a>
### Solution V-L43-02

**Correct answer: B.**

- **A.** They are swapped: 67 is the server's port, 68 the client's.
- **B.** Correct: the Discover goes to the server (67), the Offer to the client (68).
- **C.** 53 is DNS.
- **D.** 67→67 is the case of a message forwarded by a relay to the server, not of the Offer to the client.

Reread [43.3](#l43_3).

<a id="s-v-l43-03"></a>
### Solution V-L43-03

Client-ID `01c8.d9d2.4e10.77` = `01` + MAC **`c8:d9:d2:4e:10:77`**. Interface `.30`: **VLAN 30**, pool **GARAGE**. Gateway received: the VIP **`192.168.10.209`**. Reread [43.6](#l43_6).

<a id="s-v-l43-04"></a>
### Solution V-L43-04

`default-router 192.168.10.205` is R1's **real** address in VLAN 20, not the VIP. As long as R1 is running, all is well; when it is turned off, the tablets send their traffic to an address that no longer answers, and R2, although active, serves `.193`. Fix: `default-router 192.168.10.193`; the clients will then receive it at the next renewal (or right away, with a forced renewal). Reread [43.5](#l43_5).

<a id="s-v-l43-05"></a>
### Solution V-L43-05

**`ip helper-address 10.1.99.20`** is missing on the VLAN 40 subinterface: the Discovers reach the router and are discarded. The pool on the server is not enough. You check with `show ip interface … | include Helper` and fix it by adding the line. Reread [43.7](#l43_7).

<a id="s-v-l43-06"></a>
### Solution V-L43-06

**False.** It is a **global configuration** command, not tied to a pool: it excludes those addresses from **any** pool that contains them. You type it in `(config)#` mode, usually before you create the pools; the order in which you type it does not tie it to a particular pool. Reread [43.5](#l43_5).

<a id="s-v-l43-07"></a>
### Solution V-L43-07

8-hour lease. T1 = 50% = 4 hours → **13:00**. T2 = 87.5% = 7 hours → **16:00**. Reread [43.4](#l43_4).

<a id="s-v-l43-08"></a>
### Solution V-L43-08

**Correct answers: A, C.**

- **A.** Correct.
- **B.** The **server** sends the Offer, not the client.
- **C.** Correct: the initial Request is a broadcast.
- **D.** The server sends the Ack too.
- **E.** The renewal at T1 is **unicast**, sent directly to the server that lent the address. For a renewal, the client uses broadcast only at T2.

Reread [43.3](#l43_3) and [43.4](#l43_4).

<a id="s-v-l43-09"></a>
### Solution V-L43-09

**Correct answer: D.**

- **A.** `169.254.0.0/16` is a reserved block, not a public one.
- **B.** Nobody types in a `169.254` address by hand, except in very unusual cases.
- **C.** A server with no free addresses does not make one up: it simply offers nothing, and the client ends up with a `169.254` address anyway. The cause is “no offer”, not a “spare” address.
- **D.** Correct: the client gave itself a link-local address.

Reread [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

<a id="s-v-l43-10"></a>
### Solution V-L43-10

**Correct answer: B.**

- **A.** R1's real MAC is never given for the VIP: if R1 failed, the ARP entry on the PCs would be wrong.
- **B.** Correct: group 10, version 2.
- **C.** Only the active router answers.
- **D.** The DHCP server does not answer ARP requests for the gateway, and the lease does not contain the gateway's MAC.

Reread [42.3 in L42](L42_hsrp_vrrp.md#l42_3).

<a id="s-v-l43-11"></a>
### Solution V-L43-11

**Correct answer: A.**

- **A.** Correct: TCP needs a connection between two addresses, and the client does not have its own yet; besides, TCP does not work in broadcast.
- **B.** TCP has ports, just like UDP.
- **C.** UDP is **not** reliable: DHCP itself repeats the messages that get no answer.
- **D.** TCP works perfectly well in a LAN.

Reread [22.3 in L22](L22_tcp_udp.md#l22_3).

<a id="s-v-l43-12"></a>
### Solution V-L43-12

**No.** They are two different roles: the **DHCP server** is R1, which identifies itself in its messages with its real address in the VLAN (`.189`); the **gateway** is the HSRP virtual address (`.161`), served by R1 or by R2. In small networks they are often the same (as with the provider's box, `192.168.10.1`, in L23), but this is not a rule. Reread [23.3 in L23](L23_client.md#l23_3) and [43.6](#l43_6).

---

<a id="l43_k"></a>
## 43.13 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L43-01 | The four DHCP messages? | Discover, Offer, Request, Ack (DORA) |
| K-L43-02 | Broadcast or unicast in DORA? | Discover and Request broadcast; Offer and Ack normally unicast |
| K-L43-03 | DHCP ports? | UDP 67 server, 68 client |
| K-L43-04 | When is the lease renewed? | 50% (T1) in unicast; 87.5% (T2) in broadcast |
| K-L43-05 | Default lease on the IOS server? | 1 day |
| K-L43-06 | Where do you type `ip dhcp excluded-address`? | In global configuration, before the pool |
| K-L43-07 | Commands in an IOS pool? | `network`, `default-router`, `dns-server`, `domain-name`, `lease` |
| K-L43-08 | What is `ip helper-address` for? | Forwarding DHCP broadcasts in unicast to a server on another network (relay) |
| K-L43-09 | What is the giaddr? | The relay's address facing the clients: it tells the server which network the request comes from |
| K-L43-10 | Commands to check the server? | `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict` |

---

<a id="l43_f"></a>
## Lesson sources

- R. Droms, *Dynamic Host Configuration Protocol*, RFC 2131, 1997 (messages, T1 and T2, broadcast flag, giaddr).
- S. Alexander, R. Droms, *DHCP Options and BOOTP Vendor Extensions*, RFC 2132, 1997 (options 1, 3, 6, 15, 51, 53, 54).
- Cisco, *IP Addressing Configuration Guide, Cisco IOS XE 17.x*; *IP Addressing: DHCP Configuration Guide, Cisco IOS XE Gibraltar 16.12.x* (relay); *Cisco IOS IP Addressing Services Command Reference* (server, relay, client; ping before the offer; conflicts; distance 254 of the default route received).
- Cisco, *Configuring UDP Forwarding Support for IP Redundancy Virtual Router Groups*, IOS 15M&T: in an HSRP group, all the routers forward UDP broadcasts. <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp/configuration/15-mt/iap-15-mt-book/iap-udp-vrg.html>.
- Cisco Packet Tracer, online help for version 9.2: *Configuring Servers*, https://tutorials.ptnetacad.net/help/default/config_servers.htm, and the list of router commands, https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm; for the ISR4331 (`domain-name`, `lease`, `show ip dhcp pool`), https://tutorials.ptnetacad.net/help/default/commandReference/4331_universal_security_16.6.4.html.
- Cisco Networking Academy, Packet Tracer activity 10.1.3.3 *Configuring DHCPv4 Using Cisco IOS*, copy hosted by the Technical University of Sofia: <https://cisco.tu-sofia.bg/wp-content/uploads/courses/CCNA2/course/files/10.1.3.3%20Packet%20Tracer%20-%20Configuring%20DHCPv4%20Using%20Cisco%20IOS%20Instructions.pdf> (pools, exclusions, relay).
- Cisco, official exam topics for 200-301 v2.0: objective 1.7.

The outputs are reconstructed for this network and shortened; columns and log messages may vary between IOS XE versions. The laptops' MAC addresses are examples. The Le Querce Farm Stay is an invented case.

---

[← Lesson 42 · HSRP and VRRP](L42_hsrp_vrrp.md) · [Contents](../README.md#contents) · [Lesson 44 · DNS →](L44_dns.md)
