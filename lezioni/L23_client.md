<a id="l23"></a>
# Lesson 23 · The client: configuring and checking

*Part III · Addresses and destinations*

| | |
| --- | --- |
| **Time** | About two hours. The natural break is after section 23.4. This lesson pulls things together: you already know many of the pieces. |
| **You need** | A notebook, your computer's terminal and, if you can, a second computer with a different operating system. |
| **Before this lesson** | All of Part III, especially [L13](L13_ipv4.md) (address, mask, gateway), [L19](L19_ipv6_prefissi.md) (SLAAC), [L20](L20_arp.md) (ARP), and [L21](L21_icmp_ping_traceroute.md) (ping). |
| **CCNA v2.0 exam** | 1.6: configure and verify the IP parameters of Windows, macOS, and Linux clients. It also reviews 1.3 and 1.4. |

**By the end of this lesson, you will be able to:**

1. list the **network parameters** of a client and say where they come from (entered by hand, DHCP, SLAAC);
2. read the parameters on **Windows**, **macOS**, and **Linux**, in the graphical interface and from the terminal;
3. configure a **static** address on all three systems, and decide when it is worth doing;
4. follow a **checklist** that starts with the parameters and ends with ping, to find what is wrong with a client;
5. recognize the typical mistakes at a glance: gateway outside the network, wrong mask, wrong DNS server, duplicate address, `169.254` address.

---

<a id="l23_1"></a>
## 23.1 Today's problem: three clients, three mistakes

**Ferri & Co.**, the accounting firm you met in L14, uses the network `192.168.1.0/24`. The modem-router is `192.168.1.1`: it acts as the gateway, the DNS server, and the DHCP server, and it assigns the addresses from `.100` to `.199`. The large multifunction printer in the hallway is at `192.168.1.230`, an address entered by hand.

One Monday, three people complain.

- **The secretary** (Windows PC): “Since this morning I sometimes get a warning about an address conflict, and the printer by the front door doesn't always print.” After the fault in L14, someone had entered the PC's address by hand, “so there won't be any more problems”.
- **The owner** (Mac): “The Internet works, email works, but the hallway printer won't print from my Mac anymore. It prints fine from the other computers.”
- **The intern** (Linux laptop): “The Internet doesn't work. But if I type `ping 1.1.1.1`, I get replies.”

Three clients, three different systems, three different symptoms. By the end of the lesson you will have a checklist that solves all three cases, and you will use it for the rest of your working life.

<a id="l23_p"></a>
### Take a guess

<a id="p-l23-01"></a>
**Take a guess · P-L23-01** · *prediction*

The intern's laptop gets replies to `ping 1.1.1.1` but cannot open any website. Which parameter is most likely to be wrong?

- **A.** The IP address.
- **B.** The mask.
- **C.** The gateway.
- **D.** The DNS server.

<a id="p-l23-02"></a>
**Take a guess · P-L23-02** · *prediction*

On a Mac, the terminal shows `netmask 0xffffff80`. Which mask is it?

- **A.** 255.255.255.0
- **B.** 255.255.255.128
- **C.** 255.255.128.0
- **D.** It is not a mask: it is a MAC address.

The answers are in sections 23.4 and 23.5.

<a id="l23_r"></a>
### What you need to know already

<a id="r-l23-01"></a>
**Quick check · R-L23-01**

A client has `192.168.1.60/25` and the gateway `192.168.1.1`. Is the gateway on its network? What about `192.168.1.230`?

<details>
<summary>Feedback</summary>

`/25` → network `192.168.1.0/25`, hosts from `.1` to `.126`. The gateway `.1`: **yes**. `.230`: **no**, it is in the other half (`192.168.1.128/25`). Reread [15.6 in L15](L15_subnetting_1.md#l15_6).

</details>

<a id="r-l23-02"></a>
**Quick check · R-L23-02**

What does a `169.254.x.x` address on a client mean?

<details>
<summary>Feedback</summary>

It means that the client **got no answer from DHCP** and gave itself an IPv4 link-local address: it can talk only to neighbors in the same situation. Reread [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

</details>

---

<a id="l23_2"></a>
## 23.2 A client's parameters in one table

Everything you have learned in Part III, seen from the computer's side, comes down to a handful of parameters.

<a id="t-l23-01"></a>
**Table 23.1 · T-L23-01** · a client's network parameters

| Parameter | What it is for | Where it usually comes from | Lesson |
| --- | --- | --- | --- |
| **IPv4 address** | who I am on the network | DHCP (L43), or entered by hand | L13 |
| **Mask** (prefix) | which destinations are local | together with the address | L13, L15 |
| **Default gateway** | who I hand packets to when they leave the network | DHCP, or entered by hand | L13 |
| **DNS server** | who translates names into addresses | DHCP, or entered by hand | L44 |
| **IPv6 addresses** (global, temporary, link-local) | who I am in IPv6 | SLAAC or DHCPv6; the client creates the link-local itself | L18, L19 |
| **IPv6 gateway** | who I hand packets to in IPv6 | the router advertisement (RA): a link-local address; less often, entered by hand | L19 |
| **MAC address** | who I am on the cable or on the Wi-Fi | the NIC (or random, for privacy) | L11 |

**Dynamic or static?** Almost all clients use **DHCP** (and SLAAC for IPv6): nothing to type, nothing to get wrong, and when the network changes you only have to change the server. Keep **static** addresses for things that must always be in the same place: servers, printers, network devices. Even there, many people prefer a **reservation** on the DHCP server (L43): the address is always the same, but it is written in only one place.

Every parameter entered by hand is a chance to make a mistake. Today's three cases are all incorrect **manual configurations**.

---

<a id="l23_3"></a>
## 23.3 Windows: reading and configuring

**From the terminal.** The main command is `ipconfig /all`. Here is the output, shortened, from Marta's PC at the garage.

```
Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Intel(R) Ethernet Connection
   Physical Address. . . . . . . . . : 00-1A-2B-3C-4D-5E                                  ①
   DHCP Enabled. . . . . . . . . . . : Yes                                                ②
   Autoconfiguration Enabled . . . . : Yes
   IPv6 Address. . . . . . . . . . . : 2001:db8:4f2a:1010:91c4:7e2:3b5a:c08d(Preferred)   ③
   Temporary IPv6 Address. . . . . . : 2001:db8:4f2a:1010:5d1e:a02f:9c33:417b(Preferred)
   Link-local IPv6 Address . . . . . : fe80::91c4:7e2:3b5a:c08d%12(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.10.23(Preferred)                           ④
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Monday, December 14, 2026 8:02:11 AM
   Lease Expires . . . . . . . . . . : Tuesday, December 15, 2026 8:02:11 AM
   Default Gateway . . . . . . . . . : fe80::1%12                                         ⑤
                                       192.168.10.1
   DHCP Server . . . . . . . . . . . : 192.168.10.1                                       ⑥
   DNS Servers . . . . . . . . . . . : 192.168.10.1                                       ⑦
```

How to read it:

- ① the **MAC address**, written with hyphens, the way Windows does it (L11);
- ② **DHCP Enabled: Yes**: the address, mask, and gateway come from the server, and usually the DNS server does too. However, you can enter the DNS server by hand and leave the rest on DHCP, and this line does not tell you that. If it said **No**, they would all have been entered by hand;
- ③ the three IPv6 addresses from L18: stable global, **temporary**, and **link-local** with the zone index `%12`;
- ④ the IPv4 address and mask. “Preferred” means valid and in use; “Duplicate” signals a conflict, and the address is not used; “Tentative” means that Windows is still checking that the address is unique: this is normal for a few moments, and suspicious only if it stays that way;
- ⑤ **two gateways**: the IPv6 one is the **link-local** address of the provider's box (L19), and the IPv4 one is `192.168.10.1`;
- ⑥ who assigned the address, and ⑦ who translates names. Here it is the provider's box in both cases.

Other useful commands: `ipconfig` (without `/all`, just the essentials), `ipconfig /release` and `ipconfig /renew` (give the address back to DHCP and ask for one again), `route print` (the PC's routing table), and `Get-NetIPConfiguration` in PowerShell.

**From the graphical interface** (Windows 11): *Settings → Network & internet → Ethernet* (or *Wi-Fi* and then the network) → the parameters are at the bottom. To configure them by hand: **IP assignment → Edit → Manual**, turn on **IPv4**, and fill in the address, the prefix length (or mask), the gateway, and the preferred DNS. For DNS alone, the steps are similar: **DNS server assignment → Edit**.

> **Watch out.** The exact labels change between Windows versions and between languages. The meaning does not: look for the address, the mask or prefix, the gateway, and DNS.

<a id="q-l23-01"></a>
**Stop and try · Q-L23-01** · *single choice*

In `ipconfig /all` you read “DHCP Enabled: No” and “DNS Servers: 8.8.8.8”. What can you conclude?

- **A.** The PC received the DNS server from DHCP.
- **B.** The address and the other parameters were entered by hand, including DNS.
- **C.** The PC has no address.
- **D.** The DNS server is wrong, because it is not on the local network.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** With DHCP disabled, nothing comes from DHCP.
- **B.** Correct: it is a static configuration.
- **C.** “DHCP Enabled: No” does not say that the address is missing: it says that it was entered by hand.
- **D.** A DNS server can be anywhere, even on the Internet: it does not have to be on the local network.

</details>

---

<a id="l23_4"></a>
## 23.4 Linux: reading and configuring

**From the terminal.** The modern commands are those of the `ip` family. Here is the garage's diagnostic station, which runs Linux.

```
$ ip addr show enp3s0
2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    link/ether 3c:52:82:6a:19:e4 brd ff:ff:ff:ff:ff:ff                    ①
    inet 192.168.10.40/24 brd 192.168.10.255 scope global noprefixroute enp3s0   ②
    inet6 2001:db8:4f2a:1010:7a1d:44c0:2b9e:51f3/64 scope global dynamic mngtmpaddr   ③
    inet6 fe80::e1b7:9a02:3c4d:6f10/64 scope link

$ ip route
default via 192.168.10.1 dev enp3s0 proto static metric 100              ④
192.168.10.0/24 dev enp3s0 proto kernel scope link src 192.168.10.40 metric 100   ⑤

$ resolvectl status enp3s0
Link 2 (enp3s0)
    Current Scopes: DNS
Current DNS Server: 192.168.1.1                                           ⑥
       DNS Servers: 192.168.1.1
```

How to read it:

- ① the **MAC address** (`link/ether`);
- ② the address and **prefix** together, `/24`; `brd` is the broadcast address. The word `dynamic` is missing: the address is **static**;
- ③ a global IPv6 address obtained with SLAAC (`dynamic`) and, on the next line, the link-local address (`scope link`);
- ④ the **`default via`** line is the **gateway**: `192.168.10.1`, entered by hand (`proto static`; with DHCP it would be `proto dhcp`);
- ⑤ the **local** network: everything in `192.168.10.0/24` is delivered directly. It is the decision from L13, written as a line in a table;
- ⑥ the **DNS server**: `192.168.1.1`. But the garage's network is `192.168.10.0/24`!

This is left over from the same wrong configuration you saw in L13: the vendor had entered the gateway **and** the DNS server of another installation by hand. The technician corrected the gateway, but the DNS server stayed as it was. Nobody noticed, because the diagnostic program contacts the update server directly by **IP address**, without using names. The problem comes to light the day someone tries to open a website in the diagnostic station's browser: no name gets translated. You report it to the technician, who changes it to `192.168.10.1`.

**Other commands:** `ip -4 addr` and `ip -6 addr` (IPv4 only or IPv6 only), `ip neigh` (the ARP and neighbor table, L20), `nmcli device show` (a summary from NetworkManager, including the DNS servers), `cat /etc/resolv.conf` (on many systems it shows `127.0.0.53`: this is a local go-between, and you see the real server with `resolvectl`). The old `ifconfig` still exists on some systems, but it is deprecated.

**Configuring.** On distributions with a desktop: *Settings → Network → (the gear next to the connection) → IPv4 → Manual*. From the terminal, with NetworkManager:

```
nmcli connection modify "Wired connection 1" ipv4.method manual \
    ipv4.addresses 192.168.10.40/24 ipv4.gateway 192.168.10.1 ipv4.dns 192.168.10.1
nmcli connection up "Wired connection 1"
```

You can find the name of the connection with `nmcli connection show`. Other systems use different configuration files (Netplan on Ubuntu Server, for example): the principle is the same.

Here is the answer to **P-L23-01**: it is **D**. If `ping 1.1.1.1` gets replies, the address (**A**), the mask (**B**), and the gateway (**C**) work well enough to reach the Internet. What is missing is the translation of **names**: **DNS**. It is the ladder from CG-L21-01: every rung that works rules out one part of the problem.

> **Break.** If you need one, stop here. When you start again, answer out loud: in `ip route`, which line is the gateway? In `ipconfig /all`, how can you tell whether the address is static?

---

<a id="l23_5"></a>
## 23.5 macOS: reading and configuring

**From the graphical interface:** *System Settings → Network → (Wi-Fi or Ethernet) → Details → TCP/IP* shows the address, the mask, and the router (the gateway); the **DNS** tab shows the servers. To configure by hand: under **Configure IPv4**, choose **Manually**.

**From the terminal.** macOS has commands from several different families.

```
$ networksetup -getinfo "Wi-Fi"
Manual Configuration                                                      ①
IP address: 192.168.1.60
Subnet mask: 255.255.255.128                                              ②
Router: 192.168.1.1
IPv6: Automatic
IPv6 IP address: none
IPv6 Router: none
Wi-Fi ID: 8c:85:90:1a:7f:22

$ ifconfig en0
en0: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
	ether 8c:85:90:1a:7f:22
	inet6 fe80::1c3a:5b9e:d204:7a61%en0 prefixlen 64 secured scopeid 0xb
	inet 192.168.1.60 netmask 0xffffff80 broadcast 192.168.1.127            ③
	status: active
```

How to read it:

- ① **Manual Configuration**: the address was entered by hand (with DHCP it would say *DHCP Configuration*);
- ② the mask in decimal form;
- ③ the **same** mask, which `ifconfig` writes in **hexadecimal**: `0xffffff80`.

Here is the answer to **P-L23-02**: it is **B**. `ff` = 255, and hexadecimal `80` is 8 × 16 = **128** (L05): `0xffffff80` = **255.255.255.128**, that is, `/25`. It is not 255.255.255.0 (**A**, which would be `0xffffff00`) or 255.255.128.0 (**C**, `0xffff8000`). It is not a MAC address (**D**): the MAC address is on the `ether` line and has six bytes, not four.

Other commands: `ipconfig getifaddr en0` (just the address, L13), `netstat -rn -f inet` (the `default` line is the gateway), `scutil --dns` (the DNS servers), `arp -a` (L20). To configure from the terminal: `networksetup -setmanual "Wi-Fi" 192.168.1.60 255.255.255.0 192.168.1.1`, and `networksetup -setdhcp "Wi-Fi"` to go back to DHCP.

<a id="t-l23-02"></a>
**Table 23.2 · T-L23-02** · the commands for each system

| What | Windows | macOS | Linux |
| --- | --- | --- | --- |
| The overall picture | `ipconfig /all` (including DNS) | `networksetup -getinfo "Wi-Fi"` (without DNS) | `ip addr` + `ip route` (without DNS) |
| Address and mask | `ipconfig` | `ifconfig en0` (mask in hexadecimal) | `ip -4 addr` (prefix with a slash) |
| Gateway | `ipconfig` | `netstat -rn -f inet` (`default`) | `ip route` (`default via`) |
| DNS | `ipconfig /all` | `scutil --dns` | `resolvectl status` |
| ARP table / neighbors | `arp -a` | `arp -a`, `ndp -a` | `ip neigh` |
| Renewing DHCP | `ipconfig /release`, `/renew` | *Renew DHCP Lease* in the network's details | `nmcli connection up …` |

---

<a id="l23_6"></a>
## 23.6 The checklist

When a client “doesn't work”, you don't guess. You follow a checklist, always the same one, **from the parameters to ping**.

<a id="es-l23-01"></a>
**Worked example · ES-L23-01** · the checklist

1. **Read the parameters** (T-L23-02) and write them down.
2. **Check the address.** Is it `169.254.x.x`? → DHCP did not answer: cable, Wi-Fi, DHCP server (L14). Is it on the right network? Is it unique (no conflict warning)?
3. **Check the mask.** Is it the network's mask? A wrong mask makes local destinations look “remote”, or remote destinations look “local”.
4. **Check the gateway.** Is it on the client's network (AND, L13)? Is it the right address?
5. **Check DNS.** Is it a server that exists and answers?
6. **Test, from near to far** (L21): `ping` the gateway, `ping` an IP address on the Internet, `ping` a name.
7. **Compare** with a client that works: what is different?

**The reasoning in brief:** first you read, then you think about the numbers, then you test. Often you can see the mistake at step 2, 3, or 4, before you send a single ping.

<a id="cg-l23-01"></a>
**Guided case · CG-L23-01** · the owner's Mac

The owner's Mac has the parameters shown in 23.5: `192.168.1.60`, mask 255.255.255.128, router `192.168.1.1`. The multifunction printer is `192.168.1.230`. Follow the checklist and fill in the blanks.

1. Address: is it on the right network? **____** (the firm uses `192.168.1.0/24`).
2. Mask: `/25` instead of **____**. With `/25`, the Mac's network is **____**, from `.1` to **____**.
3. Gateway `.1`: is it on the Mac's network? **____**. That is why the Internet and email **____**.
4. To the Mac, the multifunction printer `.230` is **____**: the Mac sends the packets to the **____** instead of delivering them directly.
5. Fix: **____**.

<details>
<summary>Feedback</summary>

1. **Yes**: `.60` is in `192.168.1.0/24`. (It is outside the DHCP range, `.100`–`.199`, so there is no risk of a conflict: good.)
2. `/25` instead of **`/24`**. The Mac's network: **`192.168.1.0/25`**, from `.1` to **`.126`**.
3. Gateway: **yes**, `.1` is in the Mac's half. That is why the Internet and email **work**.
4. To the Mac, the multifunction printer `.230` is **remote**: the Mac sends the packets to the **gateway**. The modem-router receives a packet for its own network and, depending on the model, either discards it or sends it back out onto the same network, sometimes telling the Mac about it with a Redirect (L21): the print job does not arrive, or barely gets through.
5. Fix: mask **255.255.255.0**. Better still, if the Mac does not need a fixed address: **DHCP**.

Why today of all days? On Friday the multifunction printer was moved from `.90` to `.230` to make room for a new device. With the wrong mask, `.90` was in the Mac's half; `.230` is not. The mistake had been there for years, invisible.

</details>

<a id="ct-l23-01"></a>
**Your turn · CT-L23-01** · the secretary and the intern

Use the checklist for the other two clients at Ferri & Co. For each one: which step finds the mistake, what the mistake is, and what fix you suggest.

**The secretary** (Windows). `ipconfig /all`:

```
   DHCP Enabled. . . . . . . . . . . : No
   IPv4 Address. . . . . . . . . . . : 192.168.1.120(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1
   DNS Servers . . . . . . . . . . . : 192.168.1.1
```

**The intern** (Linux). `ip route` and `resolvectl status`:

```
default via 192.168.1.1 dev wlp2s0 proto dhcp metric 600
192.168.1.0/24 dev wlp2s0 proto kernel scope link src 192.168.1.143 metric 600
...
Current DNS Server: 10.20.0.53
       DNS Servers: 10.20.0.53
```

<details>
<summary>Solution</summary>

**The secretary.** Step **2**: is the address unique? Here `ipconfig` says “Preferred”, but that is not enough to rule out a conflict. It means that the check made **before** using the address found nobody, because at that moment the other device was still off. The useful clue is the warning, which appeared later. The address was entered by hand (`DHCP Enabled: No`) and is **inside** the DHCP range (`.100`–`.199`): this morning the modem-router also assigned `.120` to another device, which answers ARP requests for the same address (L20). **Fix:** put the PC back on **DHCP**; or, if it needs a fixed address, choose one **outside** the DHCP range (for example `.20`, if it is free) or set up a **reservation** on the modem-router.

**The intern.** The address, mask, and gateway come from DHCP and are correct (`proto dhcp`, `.143`, `/24`, `default via 192.168.1.1`). Step **5** finds the mistake: the **DNS** server is `10.20.0.53`, the university's server. It was entered by hand in the settings of the Wi-Fi connection, with automatic DNS turned off, which is why the one from DHCP is not in the list. Outside the university it cannot be reached: `ping 1.1.1.1` works, names do not. **Fix:** remove the manual DNS server and turn automatic DNS back on, so that it comes from DHCP (`192.168.1.1`); or, if the intern needs it at the university, configure it only for the university's connection.

A good answer names the **step** of the checklist, not just the solution: the method is worth more than the single case.

</details>

---

<a id="l23_7"></a>
## 23.7 IPv6 on the client: what to check

For IPv6 the checklist is the same, with three extra points to watch.

1. **Are there any global addresses?** If the client has only the **link-local** address (`fe80::`), it has not received router advertisements with a prefix: either the router is not sending them, or IPv6 is not enabled on the network. It is the IPv6 equivalent of `169.254`.
2. **Is there an IPv6 gateway?** It usually comes from the router advertisement and is the router's **link-local** address (`fe80::…`, L19). If it was entered by hand instead, it can also be the router's global address on the same network. If there is no gateway, the client can use IPv6 only with its neighbors.
3. **Test:** `ping -6` (Windows and Linux) or `ping6` (macOS) to the gateway and to an IPv6 address on the Internet. For a link-local gateway you need the zone index: a number on Windows (`ping -6 fe80::1%12`), the interface name on Linux and macOS (`ping -6 fe80::1%enp3s0`, `ping6 fe80::1%en0`).

Configuring IPv6 by hand on a client is rare: SLAAC is almost always enough. On Windows, you do it in the same windows as IPv4 (turn on **IPv6** under *IP assignment → Manual*); on macOS, *Configure IPv6 → Manually*; on Linux, `ipv6.method manual` with `nmcli`.

---

<a id="l23_8"></a>
## 23.8 Your computer, from start to finish

<a id="a-l23-01"></a>
**Activity · A-L23-01** · your client's fact sheet

In your notebook, fill in this sheet for your own computer, using the commands in T-L23-02. If you can, do it again on a second system (another computer, or a phone, in its Wi-Fi settings).

| Parameter | Value | Static or dynamic? | Correct? Why? |
| --- | --- | --- | --- |
| MAC address | | | |
| IPv4 address and prefix | | | |
| Network (AND) and broadcast address | | | |
| IPv4 gateway (on the network?) | | | |
| DNS server | | | |
| IPv6 addresses (how many, what type) | | | |
| IPv6 gateway | | | |

Then do step 6 of the checklist (ping the gateway, `1.1.1.1`, and a name) and note the results.

<details>
<summary>What to expect</summary>

On a typical home network: a private address (L14), dynamic, `/24`; a gateway ending in `.1` or `.254` on the same network; a DNS server that is the same as the gateway (the modem-router acts as a go-between) or belongs to the provider. If your provider offers IPv6: one or two global addresses (stable and temporary), one link-local address, and a gateway `fe80::…`. If something doesn't look right, don't change it right away: write it down, work through the checklist and, if it is your home network, talk to the person who manages it.

</details>

<a id="a-l23-02"></a>
**Activity · A-L23-02** · the three mistakes in Packet Tracer

1. Open `L02_primo_lab.pkt`. Add a **router** (for example a 2911) connected to the switch. On the interface connected to the switch, in the *Config* tab, set `192.168.1.1/24` and turn it on (*Port Status: On*). For now you only need it to answer pings: configuring routers comes in Part V.
2. On PC0 and PC1, under *Desktop → IP Configuration*, set the gateway to `192.168.1.1` and the DNS server to `192.168.1.1`. From both PCs, try `ping 192.168.1.1`.
3. Introduce three typical mistakes on PC1, **one at a time**, and each time try to ping the router and PC0:
   - mask `255.255.255.128` with address `192.168.1.200`;
   - gateway `192.168.2.1`;
   - the same address as PC0.
4. For each one, predict the result first, then check. If Packet Tracer rejects one of the values, stop at the prediction. Put everything back in order at the end.

<details>
<summary>What to expect</summary>

- Mask `/25` with `.200`: PC1 is on `192.168.1.128/25`. To PC1, the router `.1` and PC0 `.10` are **remote**, and the gateway `.1` is not on its network. With these parameters **there is no valid path** to either of them, and the pings normally fail. If one succeeds, it is because the system looked for the gateway with ARP anyway: the configuration is still wrong. (With an address in the lower half, for example `.100`, the pings would succeed: that is the situation of the Mac at the accounting firm.)
- Gateway `192.168.2.1`: the pings to the router and PC0 **succeed**, because they are **local** and the gateway is not needed. You would see the fault only when you tried to reach another network: it is the diagnostic station from L13.
- Duplicate address: Packet Tracer may report the conflict. The ping to PC0 **proves nothing**: that address now belongs to PC1 too, so PC1 answers itself. The ping to the router can give **unstable** results, because two devices with different MAC addresses present themselves to the router with the same IP address.

</details>

---

<a id="l23_9"></a>
## 23.9 Explain it in your own words

<a id="e-l23-01"></a>
**Explain it in your own words · E-L23-01** · *open answer*

Explain to the owner of Ferri & Co., in 5–7 lines, why the Mac could get on the Internet but could not print on the multifunction printer, and why the mistake showed up only after the printer was moved to a new address. Use the words mask, near, and gateway.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the **mask** decides which addresses are **near**;
- explains that with the wrong mask the Mac considered the multifunction printer “far” and sent the print jobs to the **gateway**, which did not deliver them;
- explains that the printer's old address was in the part the Mac considered near, so the mistake did not show.

**Example:** “The mask tells the Mac which addresses are near, so that it can reach them directly. Years ago, someone set it for a network half the size of the real one. The Internet worked, because to reach the Internet the Mac goes through the gateway, the modem, anyway. The multifunction printer really is near, but since Friday it has had an address in the half that the Mac believes is far: so the Mac was sending the print jobs to the modem, which didn't deliver them. Before that, the printer was in the right half and the mistake stayed hidden. I've set the Mac back to automatic, and now it prints.”

</details>

---

<a id="l23_r2"></a>
## Summary

- A client's parameters: **address and mask**, **gateway**, **DNS**, **IPv6 addresses** and **IPv6 gateway** (usually a link-local address), **MAC address**. They usually come from **DHCP** and **SLAAC**; **static** addresses are for servers, printers, and network devices, preferably outside the DHCP range or with a reservation.
- **Windows:** `ipconfig /all` (DHCP Enabled, addresses, “Preferred” or “Duplicate”, gateway, DNS); `ipconfig /release` and `/renew`; *Settings → Network & internet*.
- **Linux:** `ip addr` (prefix with a slash, `dynamic`), `ip route` (`default via` = gateway), `resolvectl status` (DNS), `nmcli`.
- **macOS:** `networksetup -getinfo`, `ifconfig` (mask in **hexadecimal**: `0xffffff80` = /25), `netstat -rn`, `scutil --dns`; *System Settings → Network*.
- **Checklist:** read the parameters → address (169.254? duplicate?) → mask → gateway on the network? → DNS → ping from near to far → compare.
- Typical symptoms: **local only** = gateway; **ping to an IP address works, names don't** = DNS; **some neighbors unreachable** = mask; **conflict warning** = duplicate address; **169.254** = DHCP not reached; **only `fe80::`** = no router advertisements.

---

<a id="l23_v"></a>
## 23.10 Lesson quiz

Ten questions; the last three review L19, L20, and L22. Note how sure you are of each answer, then check in section 23.11.

<a id="v-l23-01"></a>
### V-L23-01 · single choice

In `ip route` on Linux you read `default via 10.0.0.254 dev eth0 proto dhcp`. What does it tell you?

- **A.** That the PC's address is 10.0.0.254.
- **B.** That the gateway is 10.0.0.254 and came from DHCP.
- **C.** That the DNS server is 10.0.0.254.
- **D.** That the local network is 10.0.0.254/32.

<a id="v-l23-02"></a>
### V-L23-02 · calculation

`ifconfig` on a Mac shows `inet 172.16.40.9 netmask 0xfffff000`. Write the mask in decimal, the prefix, and the network.

<a id="v-l23-03"></a>
### V-L23-03 · scenario

A Windows PC has `169.254.88.14`, mask 255.255.0.0, and no gateway. What has happened, and what are the first two checks to make?

<a id="v-l23-04"></a>
### V-L23-04 · put in order

Put the steps of the checklist in order.

- **A.** Check that the gateway is on the client's network.
- **B.** Ping from near to far.
- **C.** Read the parameters and write them down.
- **D.** Check the DNS server.
- **E.** Check the address and the mask.

<a id="v-l23-05"></a>
### V-L23-05 · true or false, with reasons

“A DNS server configured on a client must always be on the same network as the client.”

<a id="v-l23-06"></a>
### V-L23-06 · matching

Match each symptom to the parameter that is most likely to be wrong.

| Symptom | Parameter |
| --- | --- |
| 1. All the local devices reply, the Internet does not | a. DNS |
| 2. `ping 1.1.1.1` works, `ping www.sample.it` does not | b. Duplicate IP address |
| 3. Conflict warning, unstable connection | c. Gateway |
| 4. Some devices on the same network reply, others do not | d. Mask |

<a id="v-l23-07"></a>
### V-L23-07 · open answer

For a printer with a fixed address, why is it better to choose an address outside the DHCP range or to use a reservation?

<a id="v-l23-08"></a>
### V-L23-08 · review L22 · single choice

`netstat -an` shows a TCP line `192.168.1.143:52011  203.0.113.80:443  ESTABLISHED`. What does it represent?

- **A.** A web server on the PC, listening on port 52011.
- **B.** A connection opened by the PC to an HTTPS server, with ephemeral source port 52011.
- **C.** A UDP datagram to port 443.
- **D.** A closed connection.

<a id="v-l23-09"></a>
### V-L23-09 · review L20 · scenario

After you correct the mask on the owner's Mac, the first print job to the multifunction printer is preceded by an ARP message. Which IP address does it ask about, and why did the Mac not ask about it before?

<a id="v-l23-10"></a>
### V-L23-10 · review L19 · single choice

A client has only the IPv6 address `fe80::5a1:22ff:fe33:4455` and no IPv6 gateway. What is most likely?

- **A.** No router is sending advertisements (RAs) with a prefix.
- **B.** The DHCPv4 server is off.
- **C.** The MAC address is a duplicate.
- **D.** Everything is normal: IPv6 uses only link-local addresses.

---

<a id="l23_s"></a>
## 23.11 Explained solutions

<a id="s-v-l23-01"></a>
### Solution V-L23-01

**Correct answer: B.**

- **A.** You read the PC's address in `ip addr` (or in the local network line, after `src`).
- **B.** Correct: `default via` is the gateway; `proto dhcp` says that it came from DHCP.
- **C.** You read the DNS server with `resolvectl`.
- **D.** `default` means “everything that does not match another line”.

<a id="s-v-l23-02"></a>
### Solution V-L23-02

`ff.ff.f0.00` → 255.255.**240**.0 (`f0` = 15 × 16 = 240), prefix **/20**. Network: 40 AND 240 = **32** → **`172.16.32.0/20`** (the block size is 16 in the third octet: 32, 48…). Reread [16.5 in L16](L16_subnetting_2.md#l16_5).

<a id="s-v-l23-03"></a>
### Solution V-L23-03

The PC **got no answer from DHCP** and gave itself an IPv4 link-local address. First checks: **the connection** (cable plugged in, port lights on, or Wi-Fi connected to the right network) and **the DHCP server** (do the other clients have an address? Is the modem-router on?). Then run `ipconfig /renew`.

<a id="s-v-l23-04"></a>
### Solution V-L23-04

**Correct order: C, E, A, D, B.**

<a id="s-v-l23-05"></a>
### Solution V-L23-05

**False.** The DNS server can be anywhere: on the local network (the modem-router), at the provider, or on the Internet (`1.1.1.1`, `8.8.8.8`). It only has to be **reachable**. What must be on the client's network is the **gateway**.

<a id="s-v-l23-06"></a>
### Solution V-L23-06

**1–c, 2–a, 3–b, 4–d.**

<a id="s-v-l23-07"></a>
### Solution V-L23-07

Because the DHCP server does not know about addresses entered by hand. If the printer's address is in the server's range, sooner or later the server will assign it to another device too, and there will be a **conflict** (the secretary's case). Outside the range, the problem does not arise; with a **reservation**, the server itself keeps that address for that MAC address, and the configuration stays in one place.

<a id="s-v-l23-08"></a>
### Solution V-L23-08

**Correct answer: B.**

- **A.** For a listening server you would see `LISTENING`, and a server's local port is usually a well-known one, not 52011.
- **B.** Correct: ephemeral local port, remote port 443, state `ESTABLISHED`.
- **C.** It is a TCP line: `ESTABLISHED` is the state of a connection, and UDP does not open connections. (On Linux, a UDP line can show `ESTAB`, but it does not mean a real connection.)
- **D.** `ESTABLISHED` means open.

Reread [22.2 in L22](L22_tcp_udp.md#l22_2) and [22.7 in L22](L22_tcp_udp.md#l22_7).

<a id="s-v-l23-09"></a>
### Solution V-L23-09

It asks for the MAC address of the **multifunction printer, `192.168.1.230`**. Before, with the `/25` mask, the Mac considered the printer **remote** and used ARP only for the **gateway** (which it already had in its table). Now the printer is **local**, and the Mac has to find out its MAC address. Reread [20.4 in L20](L20_arp.md#l20_4).

<a id="s-v-l23-10"></a>
### Solution V-L23-10

**Correct answer: A.**

- **A.** Correct: without advertisements that carry a prefix, the client cannot build a global address with SLAAC and does not know an IPv6 gateway.
- **B.** DHCPv4 is about IPv4.
- **C.** A duplicate MAC address does not stop the router's advertisements.
- **D.** A link-local address alone is only enough to talk to neighbors.

Reread [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

---

<a id="l23_k"></a>
## 23.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L23-01 | What are a client's network parameters? | Address and mask, gateway, DNS, IPv6 addresses and gateway, MAC address |
| K-L23-02 | Windows command for all the parameters? | `ipconfig /all` |
| K-L23-03 | Gateway on Linux? | `ip route`, the `default via` line |
| K-L23-04 | DNS on Linux and macOS? | `resolvectl status`; `scutil --dns` |
| K-L23-05 | Mask in `ifconfig` on macOS? | In hexadecimal: `0xffffff00` = /24, `0xffffff80` = /25 |
| K-L23-06 | Ping to an IP address works, but ping to a name doesn't? | DNS |
| K-L23-07 | Local works, Internet doesn't? | Gateway |
| K-L23-08 | Some neighbors reply, others don't? | Mask |
| K-L23-09 | Only `fe80::` and no IPv6 gateway? | No router advertisement with a prefix |
| K-L23-10 | Where should you put a static address? | Outside the DHCP range, or use a reservation |

---

<a id="l23_f"></a>
## Lesson sources

- Microsoft, documentation for `ipconfig`, `route`, and `Get-NetIPConfiguration`; *Essential Network Settings and Tasks in Windows* (Windows 10 and 11).
- Apple, *Change TCP/IP settings on Mac* (macOS User Guide); *Use DHCP or a manual IP address on Mac*. https://support.apple.com/guide/mac-help/mchlp2718/mac; manual pages for `networksetup`, `ifconfig`, `scutil`: → source not yet confirmed.
- Manual pages for `ip` (iproute2), `resolvectl` (systemd-resolved), and `nmcli` (NetworkManager).
- Cisco, official exam topics for 200-301 v2.0: objective 1.6.

The outputs are reconstructed and shortened for teaching purposes; the Windows and macOS labels are those of the US English version and may change between versions. Ferri & Co. is fictional. The diagnostic station runs Linux from this lesson on.

---

[← Lesson 22 · TCP and UDP](L22_tcp_udp.md) · [Contents](../README.md#contents) · [Lesson 24 · First meeting with Cisco IOS →](L24_ios.md)
