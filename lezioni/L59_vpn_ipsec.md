<a id="l59"></a>
# Lesson 59 · VPNs and IPsec

*Part VIII · Defending the network*

| | |
| --- | --- |
| **Time** | About two hours, including the lab. The natural place for a break is after section 59.5. |
| **You need** | A notebook, and Packet Tracer for the lab in 59.8. |
| **Before this lesson** | [L53 Thinking about security](L53_sicurezza_concetti.md) (confidentiality, integrity, man-in-the-middle). For the example configuration, [L37 IPv4 static routes](L37_statiche_ipv4.md) (floating routes) and [L45 NAT and PAT](L45_nat.md) will help. |
| **CCNA v2.0 exam** | 4.5: describe site-to-site and remote access IPsec VPNs, with their protocols and modes. You are asked to **describe**, not to configure. The configurations in this lesson are here so that you can see the concepts at work. |

**By the end of this lesson, you will be able to:**

1. explain what a **VPN** is and which properties it adds to a network you do not trust;
2. tell **site-to-site** VPNs from **remote access** VPNs and choose the right one;
3. match each **IPsec** guarantee (encryption, integrity, authentication, key exchange) with the mechanism that provides it;
4. tell **ESP** from **AH**, and **tunnel** mode from **transport** mode;
5. describe the two phases of **IKE** and what they produce;
6. say what **GRE over IPsec** and **SSL/TLS** VPNs are for.

---

<a id="l59_1"></a>
## 59.1 Today's problem: two requests from Marta

The VPN is the last item in Marta's security plan. There are two requests on the table.

**The first** comes from Luca. Remember the Monday when the line to the body shop turned red on the panel ([47.1](L47_snmp.md#l47_1))? Until the provider repaired the point-to-point link, the body shop had no shop software and no Internet. Luca says: “One fault on that cable and I have to close.”

**The second** is Marta's own. “On Friday afternoons I'd like to work from home. I need the shop software, just as if I were at my desk.”

For Luca, the technician has an idea: a second line for the body shop, an ordinary, inexpensive Internet connection. If the point-to-point link fails, traffic goes that way. Marta stops right there: “You mean our invoices would travel **over the Internet**? Through all those routers that belong to strangers?”

That is the right question.

<a id="l59_p"></a>
### Take a guess

<a id="p-l59-01"></a>
**Take a guess · P-L59-01** · *prediction*

A packet goes from Luca's PC (`192.168.10.130`) to the shop server (`192.168.10.170`) through a VPN between the routers of the two sites. Someone snooping on the Internet intercepts it halfway. Which IP addresses can they read?

- **A.** `192.168.10.130` and `192.168.10.170`.
- **B.** The **public** addresses of the two routers.
- **C.** None: the outer addresses are encrypted too.
- **D.** Luca's address and the garage's public address.

<a id="p-l59-02"></a>
**Take a guess · P-L59-02** · *prediction*

The two routers must encrypt with the same secret key. They have never talked to each other before, and the only path between them is the Internet, where someone is listening. How do they end up with the same key?

- **A.** One makes it up and sends it to the other in plaintext.
- **B.** They both ask the provider for it.
- **C.** They both **calculate** it, by exchanging numbers that, on their own, are not enough for whoever is listening.
- **D.** It is impossible: you need a courier.

You will find the answers in sections 59.4 and 59.5.

<a id="l59_r"></a>
### What you need to know already

<a id="r-l59-01"></a>
**Quick check · R-L59-01**

What is the difference between confidentiality and integrity?

<details>
<summary>Feedback</summary>

**Confidentiality:** people who are not entitled to the data cannot **read** it. **Integrity:** nobody can **modify** the data without being noticed. Reread [53.3 in L53](L53_sicurezza_concetti.md#l53_3).

</details>

<a id="r-l59-02"></a>
**Quick check · R-L59-02**

Why can't a packet with destination `192.168.10.170` travel across the Internet as it is?

<details>
<summary>Feedback</summary>

It is a **private** address (RFC 1918): the routers on the Internet have no route to it. Reread [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

</details>

<a id="r-l59-03"></a>
**Quick check · R-L59-03**

When does a **floating** route enter the routing table?

<details>
<summary>Feedback</summary>

When the main route, which has a lower administrative distance, **leaves** the table. Reread [37.7 in L37](L37_statiche_ipv4.md#l37_7).

</details>

---

<a id="l59_2"></a>
## 59.2 What a VPN is

Imagine you have to send a confidential letter with a courier you do not know. You put it in a metal box, lock the box, and write only the address of the destination site on the outside. The courier carries the box but cannot see the letter and does not know who inside the site it is for. If someone forces the box open, it shows. Only the two sites have the key.

A **VPN** (*Virtual Private Network*) does this with packets. It is **private** because the content is protected. It is **virtual** because there is no dedicated cable: the “cable” is an agreement between two endpoints, on top of a network that belongs to others. The protected path is called a **tunnel**: the original packet travels **inside** another packet.

The analogy has a limit: the letter needs only one box, while in a VPN **every** packet is locked at one end and unlocked at the other, and this happens thousands of times per second.

> **Common mistake · “Tunnel” does not mean “encrypted”.** Putting one packet inside another is only **encapsulation**. Some tunnels have no protection at all, such as GRE (59.6). Encryption is what makes a VPN private.

There are two kinds of VPN, and they match the two requests on Marta's table.

<a id="t-l59-01"></a>
**Table 59.1 · T-L59-01** · site-to-site and remote access

| | **Site-to-site** | **Remote access** |
| --- | --- | --- |
| Connects | two whole **networks** | one **device** to a network |
| Who builds the tunnel | the routers (or firewalls) of the two sites | a program on the laptop (the VPN *client*) and the company's router or firewall |
| Do users notice it? | no: the PCs do not know it exists | yes: you start the client and authenticate |
| When it is up | usually always (with the old *crypto maps*, it comes up with the first traffic to protect) | when needed |
| Typical authentication | pre-shared key or certificates, between devices | username, password, and MFA, often with RADIUS (L54) |
| Typical protocols | IPsec | IPsec with IKEv2, or SSL/TLS |
| At the garage | garage ↔ body shop | Marta from home |

<a id="f-l59-01"></a>
**Figure 59.1**

![Diagram with the Internet in the center. One VPN tunnel joins the garage's router and the body shop's router; a second tunnel joins Marta's laptop, at home, to the garage's router. Between the two sites there is also the point-to-point link, which is still the main path.](../figure/L59/F-L59-01.svg)

The garage's two VPNs: a tunnel between the routers of the two sites, always up, and a tunnel from Marta's laptop to the garage's router, up when needed.

<a id="q-l59-01"></a>
**Stop and try · Q-L59-01** · *single choice*

A sales representative works from a different hotel every day and has to open the price lists on the company server. Which solution fits?

- **A.** A remote access VPN with a client on their laptop.
- **B.** A site-to-site VPN with the router of each hotel.
- **C.** A point-to-point link from the provider.
- **D.** A GRE tunnel from the laptop.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: one end of the tunnel is the representative's own device, wherever it is.
- **B.** The hotels' routers do not belong to the company, and they change every day.
- **C.** A dedicated link joins two fixed places.
- **D.** GRE does not encrypt anything and does not authenticate the user.

</details>

---

<a id="l59_3"></a>
## 59.3 IPsec: four guarantees

**IPsec** (*IP Security*) is the set of standard protocols that protects IP packets at **Layer 3**. Because it works below TCP and UDP, it protects any application without the application knowing: the shop software, printing, a ping.

IPsec is not an algorithm, it is a **framework**: it says which guarantees are needed and lets you choose what to provide them with. When an algorithm gets old, you replace the algorithm and the framework stays.

<a id="t-l59-02"></a>
**Table 59.2 · T-L59-02** · the IPsec guarantees and their building blocks

| Guarantee | Question it answers | Provided by |
| --- | --- | --- |
| **Confidentiality** | can anyone read it? | **encryption**: **AES** (128 or 256 bits). DES and 3DES are obsolete |
| **Integrity** | has anyone modified the packet? | **HMAC** with a *hash* function: **SHA-256** or higher. MD5 and SHA-1 are obsolete |
| **Authentication** of the other end | am I talking to who I think I am? | **pre-shared key** (PSK) or digital **certificates** |
| **Key exchange** | how do we get a common key? | **Diffie-Hellman** (DH), in “groups”: 14, 19, 20… Groups 1, 2, and 5 are obsolete |

There is also a fifth benefit, **anti-replay** protection: every packet is numbered, and a copy that someone records and sends again later is dropped.

Two ideas need explaining.

**Hash and HMAC.** A *hash* function reduces a message of any length to a fingerprint of fixed length: change one comma, and the fingerprint is completely different. On its own this is not enough, because whoever modifies the message can recalculate the fingerprint. **HMAC** also mixes a **secret key** into the calculation: without the key, nobody can produce the right fingerprint.

**Symmetric and asymmetric encryption.** AES is **symmetric**: the same key locks and unlocks. It is very fast, so it is used for the data. **Asymmetric** algorithms, such as RSA, use a pair of keys, one public and one private. They are slow, and here they are used for **authentication** with certificates.

<a id="q-l59-02"></a>
**Stop and try · Q-L59-02** · *matching*

Match each building block with its guarantee.

| Building block | Guarantee |
| --- | --- |
| 1. AES-256 | a. Authentication of the other end |
| 2. HMAC with SHA-256 | b. Confidentiality |
| 3. Pre-shared key (PSK) | c. Key exchange |
| 4. Diffie-Hellman group 14 | d. Integrity |

<details>
<summary>Feedback</summary>

**1–b, 2–d, 3–a, 4–c.** The most common mistake is confusing 3 and 4. The PSK is a secret word entered **by hand** on both routers, and they use it to recognize each other. Diffie-Hellman is used to **calculate** the keys that encrypt the data.

</details>

---

<a id="l59_4"></a>
## 59.4 ESP and AH, tunnel and transport

**What is protected.** IPsec has two protocols for protecting data.

<a id="t-l59-03"></a>
**Table 59.3 · T-L59-03** · ESP and AH

| | **ESP** (*Encapsulating Security Payload*) | **AH** (*Authentication Header*) |
| --- | --- | --- |
| IP protocol number | **50** | **51** |
| Does it encrypt? | **yes** | **no** |
| Integrity and origin authentication | yes (but not for the outer IP header) | yes, including the outer IP header (the fields that do not change along the way) |
| Does it get through NAT? | yes, with a workaround (59.5) | **no**: NAT changes the address, and the fingerprint no longer matches |
| Use today | almost always | rare |

Note: 50 and 51 are **IP protocol** numbers, like 6 for TCP and 17 for UDP. They are not ports.

**How much is protected.** ESP and AH can work in two **modes**:

- **tunnel**: the **entire** original packet is protected, including its IP header, and a **new** IP header is placed in front. This is the typical mode for site-to-site VPNs: the new header carries the public addresses of the two routers;
- **transport**: only the **content** of the packet is protected (from TCP or UDP onward); the original IP header stays in front, where anyone can read it. It is used when the two ends of the protection are also the two ends of the communication, for example between two servers, or on top of a tunnel that already exists (59.6).

<a id="f-l59-02"></a>
**Figure 59.2**

![In tunnel mode, the original packet from 192.168.10.130 to 192.168.10.170 is entirely encrypted inside a new packet between the public addresses of the two routers. In transport mode, only the content is encrypted, and the original IP addresses can still be read.](../figure/L59/F-L59-02.svg)

The packet inside the tunnel: in tunnel mode, ESP encrypts the whole original packet and adds a new IP header; in transport mode, the original header stays visible.

Here is the answer to **P-L59-01**: it is **B**. In tunnel mode, the snooper sees a packet from `192.0.2.130` to `198.51.100.37`, protocol 50, with unreadable content. The private addresses (**A**, **D**) are **inside**, encrypted: the snooper does not even know which PC is talking to which server. The outer header, however, has to stay in plaintext (**C**), or the Internet routers would not know where to take the packet. So the snooper knows **that** the two sites are talking, when, and how much, but not what they are saying.

This also solves the problem in R-L59-02: the private addresses can cross the Internet because nobody needs to read them along the way.

<a id="es-l59-01"></a>
**Worked example · ES-L59-01** · the journey of one of Luca's packets

| Step | Where | What happens |
| --- | --- | --- |
| 1 | Luca's PC | creates a normal packet `192.168.10.130` → `192.168.10.170` and hands it to the gateway, `.129`. It knows nothing about the VPN |
| 2 | R-BODYSHOP | the routing table sends the packet into the tunnel: the router encrypts it and adds ESP and a new header, `192.0.2.130` → `198.51.100.37` |
| 3 | Internet | the routers forward it based on the **outer** header |
| 4 | R1-GARAGE | recognizes the tunnel, checks the integrity, decrypts, and removes the wrapping |
| 5 | R1-GARAGE | routes the original packet to VLAN 10 |
| 6 | server | receives `192.168.10.130` → `192.168.10.170`, as if a cable joined the two sites |

**The reasoning in brief:** the two routers do all the work. Between step 2 and step 4 there are **two** IP headers: the inner one, with the private addresses, encrypted, and the outer one, with the public addresses, in plaintext.

> **In the real world · The packet that puts on weight.** The extra headers take up dozens of bytes, and the packet still has to fit in the usual 1500 (L11). If it is already full, it has to be fragmented, or it does not get through. The symptom is strange: ping works, small pages work too, but large files get stuck. This is why the maximum size is lowered on tunnels, as you will see in 59.6.

<a id="q-l59-03"></a>
**Stop and try · Q-L59-03** · *single choice*

You need protection that **encrypts** the data between two sites and **hides** the internal addresses. Which combination do you choose?

- **A.** AH in tunnel mode
- **B.** AH in transport mode
- **C.** ESP in transport mode
- **D.** ESP in tunnel mode

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** AH does not encrypt: the original packet would be inside another one, but still readable.
- **B.** No encryption and no hidden addresses.
- **C.** It encrypts the content, but the original IP header stays in plaintext.
- **D.** Correct: ESP encrypts, and tunnel mode covers the original header too.

</details>

---

<a id="l59_5"></a>
## 59.5 IKE: agreeing before talking

Before they encrypt the first packet, the two routers have to recognize each other, choose the algorithms, and obtain the keys. This is the job of **IKE** (*Internet Key Exchange*), which uses **UDP 500**.

The agreement they reach is called a **security association** (**SA**): “with you I use these algorithms and these keys, for this long”. IKE works in two stages.

**Phase 1: a secure channel for the two routers.** The routers negotiate how to protect their **own** conversation, exchange the Diffie-Hellman numbers, and **authenticate** each other (with the PSK or certificates). The result is the **IKE SA**: just one, valid in both directions. No user data passes through it yet.

You can remember the parameters with the word **HAGLE**: *Hash*, *Authentication*, *Group* (DH), *Lifetime*, *Encryption*. They must match at both ends, with one exception: the **lifetime**. If it differs, the negotiation can still succeed (in IKEv1 the shorter one applies, in IKEv2 each end keeps its own), but it is good practice to set the same value. IKEv2 also allows a different authentication method at each end (one with the PSK, the other with a certificate), but usually both use the same one.

**Phase 2: the tunnels for the data.** Inside the phase 1 channel, which is already protected, the routers negotiate how to protect the **data**: ESP or AH, which algorithms, which traffic. The result is the **IPsec SAs**. Each one is valid in **one direction only**: to talk to each other, the routers need **at least two**, one per direction.

<a id="t-l59-04"></a>
**Table 59.4 · T-L59-04** · the two phases

| | Phase 1 | Phase 2 |
| --- | --- | --- |
| Protects | the conversation between the two routers | the users' packets |
| Produces | the IKE SA (one, for both directions) | the IPsec SAs (one per direction) |
| Do the ends authenticate? | **yes**: PSK or certificates | no, they rely on phase 1 |
| What is chosen | hash, authentication, DH group, lifetime, encryption | ESP or AH, encryption, integrity, tunnel or transport mode |

**Two versions.** In **IKEv1**, phase 1 uses *main* mode (6 messages) or *aggressive* mode (3 messages, less protected), and phase 2 uses *quick* mode (3 messages). **IKEv2** does the same job with fewer messages: four in all to get the IKE SA **and** the first pair of IPsec SAs, which it calls *child SAs*. It is more robust, and it is the one to choose for new configurations. On the exam and in manuals, people still say “phase 1” and “phase 2”.

<a id="f-l59-03"></a>
**Figure 59.3**

![In phase 1, the two routers negotiate the algorithms, exchange Diffie-Hellman values, and authenticate each other, creating a bidirectional IKE SA. Inside this channel, phase 2 creates two IPsec SAs, one per direction, which carry the data protected with ESP.](../figure/L59/F-L59-03.svg)

IKE in two stages: phase 1 builds a protected channel between the routers, and inside it phase 2 negotiates the tunnels for the data.

Here is the answer to **P-L59-02**: it is **C**, and it is the little magic trick of **Diffie-Hellman**. Each router chooses a secret number, uses it in a calculation, and sends the other only the **result**. By combining its own secret with the result it receives, each router arrives at **the same number**. Anyone listening sees the two results, but working back to the secrets would take an enormous amount of time. Sending the key in plaintext (**A**) would hand it to whoever is listening. The provider (**B**) has no part in this, and is in fact one of the strangers. And the courier (**D**) has not been needed since 1976.

> **Under the hood · Diffie-Hellman with small numbers.** Public agreement: 23 and 5. Luca secretly chooses 6 and calculates 5⁶ mod 23 = **8** (*mod* is the remainder of the division). Marta chooses 15 and calculates 5¹⁵ mod 23 = **19**. They exchange 8 and 19. Luca calculates 19⁶ mod 23 = **2**; Marta calculates 8¹⁵ mod 23 = **2**. The same number, never transmitted. In real life the numbers have more than six hundred digits (group 14: 2048 bits).

Diffie-Hellman on its own does not tell you **who** you calculated the key with: a man-in-the-middle could set up one key with each side. This is why phase 1 ends with **authentication**.

**What about NAT?** ESP has no ports, and PAT needs ports to tell conversations apart (L45). IKE detects whether there is a NAT along the way and switches to **NAT-T** (*NAT Traversal*): ESP travels inside **UDP 4500**. This is the typical case for people who connect from home or from a hotel.

<a id="cg-l59-01"></a>
**Guided case · CG-L59-01** · the VPN that won't come up

Two routers at an (invented) company do not form the tunnel. Their settings:

| | Main site | Branch |
| --- | --- | --- |
| Phase 1 | AES-256, SHA-256, PSK, group **14** | AES-256, SHA-256, PSK, group **19** |
| Phase 2 | ESP, AES-256, SHA-256, tunnel | ESP, AES-256, SHA-256, tunnel |

1. Phase **____** stops, because the **____** does not match.
2. Has any IPsec SA formed? **____**, because **____**.
3. Once the group is corrected, phase 1 completes, but the data tunnel does not come up: now the branch uses AES-**128** in phase 2. Where do you look? **____**
4. There is a firewall between the two sites. Which ports and protocols must it let through? **____**

<details>
<summary>Feedback</summary>

1. Phase **1**: the **Diffie-Hellman group** does not match.
2. **No**: phase 2 is negotiated **inside** the phase 1 channel, which does not exist.
3. In the **phase 2** parameters: the encryption for the data must be the same at both ends.
4. **UDP 500** (IKE), **UDP 4500** (NAT-T), and **IP protocol 50** (ESP).

</details>

> **Break.** If you need one, stop here. When you come back, answer these: what is the difference between ESP and AH? What do phase 1 and phase 2 produce? In tunnel mode, which addresses can be read on the Internet?

---

<a id="l59_6"></a>
## 59.6 The body shop's backup

Marta approves the second line. At the body shop, the provider activates an Internet connection with a static public address, connected to the free port `G0/0/2` on `R-BODYSHOP`: `192.0.2.130/30`, gateway `192.0.2.129`. The technician shows you the finished configuration. You will not be asked to write it on the exam, but every line is a concept you have just studied.

**On R1-GARAGE**, in IOS XE with IKEv2:

```
crypto ikev2 proposal PROP-AES
 encryption aes-cbc-256
 integrity sha256
 group 14
crypto ikev2 policy POL-AES
 proposal PROP-AES
crypto ikev2 keyring KEYS-VPN
 peer BODYSHOP
  address 192.0.2.130
  pre-shared-key Example-Only-Lab-1
crypto ikev2 profile PROF-BODYSHOP
 match identity remote address 192.0.2.130 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KEYS-VPN
!
crypto ipsec transform-set TS-AES esp-aes 256 esp-sha256-hmac
 mode tunnel
crypto ipsec profile IPSEC-BODYSHOP
 set transform-set TS-AES
 set ikev2-profile PROF-BODYSHOP
!
interface Tunnel1
 description Backup VPN to R-BODYSHOP
 ip address 192.168.10.245 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 ip nat inside
 tunnel source GigabitEthernet0/0/0
 tunnel mode ipsec ipv4
 tunnel destination 192.0.2.130
 tunnel protection ipsec profile IPSEC-BODYSHOP
!
ip route 192.168.10.128 255.255.255.224 Tunnel1 250
```

(The key is an example: on a real network, you use a long random one, different for each site.)

<a id="t-l59-05"></a>
**Table 59.5 · T-L59-05** · from the concept to the line

| Block | Concept | What it says |
| --- | --- | --- |
| `ikev2 proposal`, `policy` | phase 1 | AES-256, SHA-256, DH group 14 |
| `ikev2 keyring`, `profile` | authentication | who the other end is and which PSK I use to recognize it |
| `ipsec transform-set` | phase 2 | ESP with AES-256 and HMAC SHA-256, tunnel mode |
| `ipsec profile` | the link between the two | this transform set with that IKEv2 profile |
| `interface Tunnel1` | the tunnel | a virtual “port”: whatever routing sends here leaves encrypted |
| `ip mtu`, `ip tcp adjust-mss` | room for the headers | smaller packets, so that they fit in 1500 bytes |
| `ip route … Tunnel1 250` | backup | **floating** route |

The tunnel uses the small network `192.168.10.244/30`, which became free when the provider's box was switched to bridge mode ([45.5](L45_nat.md#l45_5)).

**The path.** OSPF runs between the two sites (L39), and its routes have distance **110**. The static route to `Tunnel1` has distance **250**: it stays in reserve, outside the routing table, as long as OSPF works. OSPF does not form neighbors on `Tunnel1`: R1 keeps every interface passive except the point-to-point one ([39.10](L39_ospf.md#l39_10)). When the point-to-point link goes down, the OSPF neighbor disappears, its route leaves the table, and the static route takes its place. This works even if the fault is **in the middle** of the provider's network and the ports stay up: the Hello messages stop arriving, and when the 40 seconds run out, OSPF declares the neighbor dead. A static route in place of OSPF would not notice (L37).

**On R-BODYSHOP**, the proposal, policy, and transform set are **identical**. What changes is who is on the other side, and there is the new interface to add:

```
interface GigabitEthernet0/0/2
 description Second line, Internet
 ip address 192.0.2.130 255.255.255.252
 no shutdown
!
crypto ikev2 keyring KEYS-VPN
 peer GARAGE
  address 198.51.100.37
  pre-shared-key Example-Only-Lab-1
crypto ikev2 profile PROF-GARAGE
 match identity remote address 198.51.100.37 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KEYS-VPN
crypto ipsec profile IPSEC-GARAGE
 set transform-set TS-AES
 set ikev2-profile PROF-GARAGE
!
interface Tunnel1
 description Backup VPN to R1-GARAGE
 ip address 192.168.10.246 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/0/2
 tunnel mode ipsec ipv4
 tunnel destination 198.51.100.37
 tunnel protection ipsec profile IPSEC-GARAGE
!
ip route 198.51.100.37 255.255.255.255 192.0.2.129
ip route 0.0.0.0 0.0.0.0 Tunnel1 250
```

There are two routes. The first is a **host** route: it says that the **garage's router** is always reached over the new Internet line. The second is the backup default route. Without the first one, when the default points to `Tunnel1`, even the ESP packets addressed to `198.51.100.37` would be sent **into the tunnel itself**, like a dog chasing its own tail.

So during the outage, the body shop's Internet traffic also goes through R1, with the same rules as the garage. This is why R1 has `ip nat inside` on `Tunnel1`.

**Who is still using the failed line?** It is the question from L45, and here it uncovers a problem: the body shop's DNS server is `192.168.10.241` ([44.7](L44_dns.md#l44_7)), R1's address **on the point-to-point link**. When the point-to-point link goes down, that address goes down too: Luca could reach the shop software by address, but no name would work. The fix is an address of R1 that does not depend on that line, `.189` on VLAN 10, which can be reached over both paths:

```
R-BODYSHOP(config)# ip dhcp pool BODYSHOP
R-BODYSHOP(dhcp-config)# dns-server 192.168.10.189
```

On Luca's PC, which has a static address, you change the DNS server by hand.

There are two more limits to know about. This backup carries only **IPv4** (`tunnel mode ipsec ipv4`): during the outage, the body shop has no IPv6. And the new interface faces the Internet: it has to be protected with an inbound ACL that lets in only IKE and ESP from the garage. You will write lines like those, for the garage's side, in V-L59-11.

**What about the filter that is already on R1?** Since [56.7](L56_acl_estese.md#l56_7), interface `G0/0/0` has had the ACL `INTERNET-IN` applied inbound: it denies SNMP queries (UDP 161) and permits everything else. IKE (UDP 500 and 4500) and ESP are part of “everything else”, so the VPN gets through and there is nothing to add. If someone makes the ACL stricter one day, they will have to permit these three explicitly, or the VPN will go down.

**Is the tunnel up?**

```
R1-GARAGE# show crypto ikev2 sa
 IPv4 Crypto IKEv2  SA

Tunnel-id Local                 Remote                fvrf/ivrf            Status
1         198.51.100.37/500     192.0.2.130/500       none/none            READY
      Encr: AES-CBC, keysize: 256, PRF: SHA256, Hash: SHA256, DH Grp:14, Auth sign: PSK, Auth verify: PSK
      Life/Active Time: 86400/5127 sec
…
R1-GARAGE# show crypto ipsec sa
interface: Tunnel1
    Crypto map tag: Tunnel1-head-0, local addr 198.51.100.37
…
   current_peer 192.0.2.130 port 500
…
    #pkts encaps: 1520, #pkts encrypt: 1520, #pkts digest: 1520
    #pkts decaps: 1498, #pkts decrypt: 1498, #pkts verify: 1498
…
     inbound esp sas:
      spi: 0x5C1A77E2(1545238498)
        transform: esp-256-aes esp-sha256-hmac ,
        in use settings ={Tunnel, }
…
     outbound esp sas:
      spi: 0x9B40D3F6(2604717046)
…
```

`READY` means that phase 1 is complete. The second command shows phase 2: **two** SAs, one inbound and one outbound, each with a number that identifies it (the *SPI*), and the counters. *encaps* counts the packets encrypted and sent, *decaps* the packets received and decrypted. If only *encaps* goes up, your packets are leaving but nothing is coming back: look for the fault on the other side or on the return path.

**The test.** At 18:30, with the body shop closed, the technician tests the trickiest failure, the one **in the middle** of the path: they put a small switch between R1 and the provider's device, then unplug the cable on the provider's side. The ports on both routers stay up. After about forty seconds, the time OSPF needs to declare the neighbor dead, the ping from Luca's PC to the server starts working again, by name too, and on R1 `show ip route 192.168.10.128` shows `Tunnel1`. (If a router's port goes down instead, for example because its cable is unplugged, that router switches over at once. The other one, if its port stays up, still waits the 40 seconds. The switchover is almost immediate only if the ports on both routers go down.) Luca has his backup.

> **Under the hood · GRE over IPsec.** **GRE** (*Generic Routing Encapsulation*, IP protocol 47) is a simple tunnel: it wraps almost anything, including **multicast** and therefore the messages of routing protocols, but it **does not encrypt**. Classic IPsec, configured with *crypto maps*, is the opposite: it encrypts, but it carries only **unicast** IP traffic. Together they complete each other: first GRE wraps the packet, then IPsec protects it. This is **GRE over IPsec**. Because GRE has already created the outer header, IPsec can be used in **transport** mode, which saves bytes. The `Tunnel1` interface above, a *VTI* (*Virtual Tunnel Interface*), is a more modern alternative: it also carries multicast, with no need for GRE.

<a id="q-l59-04"></a>
**Stop and try · Q-L59-04** · *single choice*

A company wants to run OSPF between two sites through a protected tunnel, with devices that use IPsec with *crypto maps*. Why does it add GRE?

- **A.** Because GRE encrypts better than ESP.
- **B.** Because IPsec does not work with private addresses.
- **C.** Because OSPF sends multicast messages, which IPsec with *crypto maps* does not carry.
- **D.** Because GRE replaces IKE.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** GRE does not encrypt at all.
- **B.** In tunnel mode, private addresses travel without any problem.
- **C.** Correct: GRE turns the multicast into a unicast packet between the two routers, which IPsec can protect.
- **D.** IKE still negotiates the keys.

</details>

---

<a id="l59_7"></a>
## 59.7 Marta from home

Marta needs a **remote access** VPN. On her home laptop (`192.168.1.23`, L04), the technician installs a **VPN client**, a program such as *Cisco Secure Client* (until a few years ago it was called AnyConnect). On the other side is the device that accepts the clients: the router at small sites, more often a firewall.

This is what happens when she clicks “Connect”:

1. the client reaches the garage's public address and checks the device's **certificate**: is this really the garage?
2. Marta authenticates with her username, password, and **second factor** (MFA, L53); the device asks the RADIUS server for confirmation (L54);
3. the laptop receives an additional **internal address**, reserved for the VPN;
4. from that moment on, traffic for the garage goes into the tunnel, and Marta opens the shop software just as she does at her desk.

**Two technologies.**

<a id="t-l59-06"></a>
**Table 59.6 · T-L59-06** · IPsec and SSL/TLS for remote access

| | IPsec (IKEv2) | SSL/TLS |
| --- | --- | --- |
| Ports | UDP 500 and 4500, ESP | **TCP 443** (and UDP 443 with DTLS, the version for UDP) |
| Does it get through hotel and customer networks? | it is sometimes blocked | almost always: it looks like normal HTTPS traffic |
| Typical use | site-to-site, remote access | **remote access** |
| Does it need a client? | yes | yes for full access; with some products, a **browser** is enough for individual applications (*clientless*) |

“SSL” is the historical name: today the protocol is **TLS**, the same one that protects HTTPS websites. The name “SSL VPN” has stuck.

**Everything in the tunnel, or only part of it?** With a **full tunnel**, all the laptop's traffic goes through the garage, even a video on the Internet: more control, more load on the line. With *split tunneling*, only the traffic for the garage's networks goes into the tunnel, and the rest goes straight out from home: this is lighter, but the laptop is connected to two networks at the same time. There is no right answer for everyone; the company has to **choose** and write the choice in its rules.

> **In the real world · A VPN is not a magic wand.** It protects the **path**, not the endpoints. An infected laptop connected over the VPN brings malware into the garage through a perfectly encrypted tunnel. You still need updates, MFA, and rules about what remote users can reach: Marta needs the shop software, not the switches. And a VPN device exposed to the Internet has to be updated first, because it is one of the attackers' favorite targets.

<a id="q-l59-05"></a>
**Stop and try · Q-L59-05** · *true or false, with reasons*

“With split tunneling, when Marta watches a video on the Internet from home, the garage's VPN protects the video traffic.”

<details>
<summary>Feedback</summary>

**False.** With split tunneling, only the traffic addressed to the garage's networks goes into the tunnel. The video goes straight out over the home line (usually protected by its own HTTPS, but not by the VPN). With a full tunnel, it would go through the garage.

</details>

<a id="ct-l59-01"></a>
**Your turn · CT-L59-01** · four needs, four choices

An (invented) engineering firm has two offices and ten employees. For each need, choose the solution and give the reason in one line.

1. The two offices have to share the same server, all day long, without anyone having to start a program.
2. The engineers visit building sites and customers, often behind networks that let through only web traffic.
3. The firm wants to run OSPF between the two offices, and the routers use IPsec with *crypto maps*.
4. A colleague suggests AH “because it's more secure: it checks the IP header too”. The two offices are behind a NAT.

<details>
<summary>Solution</summary>

1. **Site-to-site IPsec** (ESP, tunnel mode): it connects the networks, is usually always up, and is transparent to users.
2. **SSL/TLS remote access** with a client: it uses TCP 443, which is hardly ever blocked. IPsec with UDP 500 and 4500 might not get through.
3. **GRE over IPsec**: GRE carries OSPF's multicast, and IPsec protects it.
4. **No**: AH **does not encrypt**, and it does not work with NAT, because changing the address breaks the integrity check. Use **ESP** with NAT-T.

</details>

---

<a id="l59_8"></a>
## 59.8 Lab: a tunnel between two sites

Packet Tracer has neither VTI interfaces nor IKEv2: to try the configuration in 59.6, you need real devices or CML. But it does have the **classic** form, IKEv1 with a ***crypto map***: an ACL selects the traffic to protect, and the map is applied to the interface toward the Internet. The concepts are the same.

<a id="a-l59-01"></a>
**Activity · A-L59-01** · site-to-site IPsec in Packet Tracer

Use the file `L59_vpn.pkt`. If you do not have it, build the network with three **1941** routers (their security license can be activated in Packet Tracer):

| Device | Interface | Address |
| --- | --- | --- |
| `R-OFFICE` | G0/1 (LAN) | `192.168.10.161/27` |
| | G0/0 (Internet) | `198.51.100.37/30` |
| `INTERNET` | G0/0 | `198.51.100.38/30` |
| | G0/1 | `192.0.2.129/30` |
| `R-BODYSHOP` | G0/0 (Internet) | `192.0.2.130/30` |
| | G0/1 (LAN) | `192.168.10.129/27` |
| Server | — | `192.168.10.170/27`, gateway `.161` |
| Luca's PC | — | `192.168.10.130/27`, gateway `.129` |

Both sites have a default route to `INTERNET`: `ip route 0.0.0.0 0.0.0.0 198.51.100.38` on `R-OFFICE`, `ip route 0.0.0.0 0.0.0.0 192.0.2.129` on `R-BODYSHOP`. Enable all the interfaces with `no shutdown`. On `INTERNET`, configure **no** routes to the LANs, just as in real life.

1. From Luca's PC, run `ping 192.168.10.170`. Does it work? Why?
2. On `R-OFFICE` and `R-BODYSHOP`, activate the license: `license boot module c1900 technology-package securityk9`, accept, save with `copy running-config startup-config`, and restart with `reload`. Check with `show version`.
3. On `R-OFFICE`:

```
R-OFFICE(config)# access-list 110 permit ip 192.168.10.160 0.0.0.31 192.168.10.128 0.0.0.31
R-OFFICE(config)# crypto isakmp policy 10
R-OFFICE(config-isakmp)# encryption aes 256
R-OFFICE(config-isakmp)# hash sha
R-OFFICE(config-isakmp)# authentication pre-share
R-OFFICE(config-isakmp)# group 5
R-OFFICE(config-isakmp)# exit
R-OFFICE(config)# crypto isakmp key Example-Only-Lab-1 address 192.0.2.130
R-OFFICE(config)# crypto ipsec transform-set TS-LAB esp-aes 256 esp-sha-hmac
R-OFFICE(config)# crypto map MAP-VPN 10 ipsec-isakmp
R-OFFICE(config-crypto-map)# set peer 192.0.2.130
R-OFFICE(config-crypto-map)# set transform-set TS-LAB
R-OFFICE(config-crypto-map)# match address 110
R-OFFICE(config-crypto-map)# exit
R-OFFICE(config)# interface GigabitEthernet0/0
R-OFFICE(config-if)# crypto map MAP-VPN
```

4. On `R-BODYSHOP`, write the **mirror-image** configuration. What changes in the ACL, in the key, and in the *peer*?
5. Before you send any traffic, run `show crypto isakmp sa`. Then repeat the ping (twice) and run the command again. Finally, run `show crypto ipsec sa`.
6. In *Simulation* mode, follow a ping as far as the `INTERNET` router and open the envelope: which IP addresses do you see?

<details>
<summary>What to expect</summary>

- Step 1: **no**. `INTERNET` does not know the private networks.
- Step 4: in the ACL, the source and destination swap places, `access-list 110 permit ip 192.168.10.128 0.0.0.31 192.168.10.160 0.0.0.31`; the key is the same, but with `address 198.51.100.37`; `set peer 198.51.100.37`. Everything else is **identical**.
- Step 5: at first the list is empty. With *crypto maps*, the tunnel comes up when the first “interesting” traffic passes, that is, the traffic selected by the ACL; this is why the first pings are lost. After that, phase 1 is in the `QM_IDLE` state (complete, waiting), and in `show crypto ipsec sa` both *encaps* and *decaps* go up. In the simulator the two numbers may not be equal: what matters is that both grow.
- Step 6: between the routers you see only `192.0.2.130` and `198.51.100.37`: this is P-L59-01, live.

`hash sha` (SHA-1) and group 5 are **obsolete**: you use them here only because Packet Tracer offers few choices, and group 5 is among the highest it has. On a real network: SHA-256 or higher, group 14 or higher, and preferably IKEv2. If the counters stay at zero, check these in order: mirror-image ACLs, key, *peer*, phase 1 parameters, map applied to the right interface.

</details>

<a id="a-l59-02"></a>
**Activity · A-L59-02** · a variation without instructions: break it and fix it

With the tunnel working, introduce **one** mistake at a time on `R-BODYSHOP`, predict which phase will stop, and then check: (a) a different pre-shared key; (b) `esp-aes 128` instead of `esp-aes 256`; (c) ACL 110 with the wrong office network. After each change, restart the negotiation by saving and reloading the router. On a real router, `clear crypto isakmp` and `clear crypto sa` are enough, but they do not appear in Packet Tracer's list of commands.

<details>
<summary>What to expect</summary>

- (a) **Phase 1** stops: authentication fails, and `QM_IDLE` does not appear.
- (b) Phase 1 reaches `QM_IDLE`, but **phase 2** stops: the transform sets do not match, and the counters stay at zero.
- (c) The ACLs no longer mirror each other: the traffic does not match, the ping fails, and the data SAs do not form as they should. If an ACL does not describe the traffic at all, the packet leaves **in plaintext** and is dropped at the `INTERNET` router.

The method works in real life too: first ask yourself **which phase** has stopped, then compare the parameters of that phase.

</details>

---

<a id="l59_9"></a>
## 59.9 Explain it in your own words

<a id="e-l59-01"></a>
**Explain it in your own words · E-L59-01** · *open answer*

Answer Marta's question in 5–7 lines: if the invoices travel over the Internet, who can read them? Use the words tunnel, encryption, and key.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that the packets really do pass through other people's routers, inside a **tunnel**;
- explains that **encryption** makes them unreadable and that any changes are detected;
- says that only the two routers have the **key**, and is honest about what remains visible.

**Example:** “Yes, the invoices cross routers that are not ours, but locked in a safe. The body shop's router takes each packet, locks it with encryption, and sends it to the garage's router: that is the tunnel. The two routers calculate the key between them, and nobody else has it. Anyone who intercepts the safe sees only that it is going from one site to the other; if they try to tamper with it, our router notices and throws it away. They know that we are talking, not what we are saying.”

</details>

---

<a id="l59_r2"></a>
## Summary

- A **VPN** carries private traffic across an untrusted network, in a protected **tunnel**. Encapsulation is not enough: you need **encryption**.
- **Site-to-site:** joins two networks; the routers build it, and users do not notice it. **Remote access:** a client on the device, with user authentication.
- **IPsec** is a framework: **AES** for confidentiality, **HMAC-SHA** for integrity, **PSK or certificates** for authentication, **Diffie-Hellman** for the keys.
- **ESP** (protocol 50): encrypts, and checks integrity and origin. **AH** (51): does not encrypt and does not get through NAT.
- **Tunnel:** protects the whole packet and adds a new IP header. **Transport:** protects only the content.
- **IKE** (UDP 500; NAT-T on UDP 4500): **phase 1** = IKE SA, with authentication; **phase 2** = IPsec SAs, one per direction. IKEv2 is the current version.
- **GRE over IPsec:** GRE carries multicast and routing protocols but does not encrypt; IPsec protects it.
- **SSL/TLS VPN:** remote access over TCP 443. *Split tunneling*: only company traffic goes into the tunnel.

---

<a id="l59_v"></a>
## 59.10 Lesson quiz

Twelve questions; the last four review L53, L45, L56, and L37. Write down how sure you are, then check your answers in section 59.11.

<a id="v-l59-01"></a>
### V-L59-01 · single choice

Which statement describes a site-to-site VPN?

- **A.** Each user starts a client and authenticates.
- **B.** It requires a dedicated cable between the sites.
- **C.** It works only from a browser.
- **D.** The sites' routers build the tunnel; the PCs know nothing about it.

<a id="v-l59-02"></a>
### V-L59-02 · multiple choice

Which statements about **ESP** are true? Select all the correct answers.

- **A.** It encrypts the data.
- **B.** It uses IP protocol 51.
- **C.** It can guarantee the integrity of the data.
- **D.** It works in both tunnel mode and transport mode.
- **E.** It uses TCP port 50.

<a id="v-l59-03"></a>
### V-L59-03 · single choice

In which IPsec mode is the original IP header encrypted?

- **A.** Tunnel
- **B.** Transport
- **C.** Aggressive
- **D.** Main

<a id="v-l59-04"></a>
### V-L59-04 · put in order

Put in order what happens from the first traffic to the protected data.

- **A.** The IPsec SAs are created, one per direction.
- **B.** The routers authenticate each other, and the IKE SA is ready.
- **C.** The users' packets travel in ESP.
- **D.** The routers negotiate the phase 1 algorithms and exchange the Diffie-Hellman values.

<a id="v-l59-05"></a>
### V-L59-05 · read an output

On a router, after you run a few pings to the other site:

```
    #pkts encaps: 240, #pkts encrypt: 240, #pkts digest: 240
    #pkts decaps: 0, #pkts decrypt: 0, #pkts verify: 0
```

What is working and what is not? Where would you look?

<a id="v-l59-06"></a>
### V-L59-06 · single choice

What is Diffie-Hellman for in IKE?

- **A.** Encrypting the users' data.
- **B.** Checking the username and password.
- **C.** Calculating a shared secret without transmitting it.
- **D.** Compressing the packets.

<a id="v-l59-07"></a>
### V-L59-07 · true or false, with reasons

“A GRE tunnel between two sites is enough to stop anyone on the Internet from reading the invoices.”

<a id="v-l59-08"></a>
### V-L59-08 · scenario

An employee on a business trip can browse the web on a laptop, but the laptop's VPN client, which uses IPsec with IKEv2, does not connect from a hotel network. If the employee connects the same laptop to a phone's hotspot, and therefore to the mobile network, the VPN connects. What is the most likely explanation, and which type of VPN would avoid the problem?

<a id="v-l59-09"></a>
### V-L59-09 · review L53 · single choice

An attacker changes the bank account number (IBAN) on an invoice while it is in transit. Which property has been violated?

- **A.** Availability
- **B.** Confidentiality
- **C.** Multi-factor authentication
- **D.** Integrity

<a id="v-l59-10"></a>
### V-L59-10 · review L45 · single choice

Why does PAT have trouble with “bare” ESP, without NAT-T?

- **A.** Because ESP is encrypted and PAT translates only web traffic.
- **B.** Because PAT tells conversations apart by their ports, and ESP has none.
- **C.** Because ESP uses IPv6 addresses.
- **D.** Because PAT works only for traffic leaving the LAN.

<a id="v-l59-11"></a>
### V-L59-11 · review L56 · find the mistake

A colleague wants to make R1's filter toward the Internet stricter: inbound on `G0/0/0`, in place of `INTERNET-IN` (59.6), they apply this ACL. The VPN goes down. Why? Write the missing lines (the other end is `192.0.2.130`).

```
ip access-list extended FROM-INTERNET
 10 permit tcp any any established
 20 permit icmp any any echo-reply
```

<a id="v-l59-12"></a>
### V-L59-12 · review L37 · single choice

On R1, the OSPF route to the body shop has distance 110. Which line keeps the VPN as a **backup**?

- **A.** `ip route 192.168.10.128 255.255.255.224 Tunnel1`
- **B.** `ip route 192.168.10.128 255.255.255.224 Tunnel1 100`
- **C.** `ip route 192.168.10.128 255.255.255.224 Tunnel1 250`
- **D.** `ip route 0.0.0.0 0.0.0.0 Tunnel1`

---

<a id="l59_s"></a>
## 59.11 Explained solutions

<a id="s-v-l59-01"></a>
### Solution V-L59-01

**Correct answer: D.**

- **A.** This is remote access.
- **B.** The whole point of a VPN is not needing one.
- **C.** This is the *clientless* variant of SSL/TLS VPNs.
- **D.** Correct: the tunnel is between the routers and transparent to the PCs.

Reread [59.2](#l59_2).

<a id="s-v-l59-02"></a>
### Solution V-L59-02

**Correct answers: A, C, D.**

- **A.** Correct.
- **B.** 51 is AH; ESP is **50**.
- **C.** Correct, with an HMAC such as SHA-256.
- **D.** Correct.
- **E.** 50 is an **IP protocol** number, not a TCP port.

Reread [59.4](#l59_4).

<a id="s-v-l59-03"></a>
### Solution V-L59-03

**Correct answer: A.**

- **A.** Correct: the whole packet goes inside, behind a new header.
- **B.** In transport mode, the original header stays in plaintext, in front of ESP.
- **C.** This is a mode of phase 1 in IKEv1.
- **D.** This is also a mode of phase 1 in IKEv1.

<a id="s-v-l59-04"></a>
### Solution V-L59-04

**Correct order: D, B, A, C.** Phase 1 (algorithms and Diffie-Hellman, then authentication), phase 2 (IPsec SAs), and finally the data. Reread [59.5](#l59_5).

<a id="s-v-l59-05"></a>
### Solution V-L59-05

The SAs exist, and this router **encrypts and sends** (*encaps* 240), but it receives nothing protected (*decaps* 0). The cause is on the other side or on the return path: the remote router is not sending the replies into the tunnel (missing return route or an ACL that does not mirror this one), the destination host is not answering or has the wrong gateway, or something along the way is blocking ESP in that direction. The next step is the same command **on the other router**: if *decaps* goes up there, the packets are arriving and the problem is on the way back. Reread [59.6](#l59_6).

<a id="s-v-l59-06"></a>
### Solution V-L59-06

**Correct answer: C.**

- **A.** AES encrypts the data, with keys derived from the shared secret.
- **B.** Devices authenticate with a PSK or certificates; users with a password and MFA.
- **C.** Correct.
- **D.** It does not compress anything.

Reread [59.5](#l59_5).

<a id="s-v-l59-07"></a>
### Solution V-L59-07

**False.** GRE **encapsulates** but does not encrypt: whoever intercepts the packet can read the content. You need IPsec, on its own or with GRE. Reread [59.6](#l59_6).

<a id="s-v-l59-08"></a>
### Solution V-L59-08

The hotel network probably lets through only web traffic (TCP 80 and 443) and blocks **UDP 500 and 4500**, which IKE and NAT-T use. The test with the mobile network rules out the laptop, the credentials, and the company's device. An **SSL/TLS** VPN on TCP 443 would almost always get through. Reread [59.7](#l59_7).

<a id="s-v-l59-09"></a>
### Solution V-L59-09

**Correct answer: D.**

- **A.** The invoice arrived: the service is there.
- **B.** The attacker may have read it too, but the damage described is the **change**.
- **C.** This is a method of defense, not a property of the data.
- **D.** Correct: the content was modified. IPsec's HMAC would detect it.

Reread [53.3 in L53](L53_sicurezza_concetti.md#l53_3).

<a id="s-v-l59-10"></a>
### Solution V-L59-10

**Correct answer: B.**

- **A.** PAT translates any traffic that has ports (and pings, using their identifier), not only web traffic.
- **B.** Correct: NAT-T solves this by putting ESP inside UDP 4500, which does have ports.
- **C.** ESP works with both IPv4 and IPv6.
- **D.** The replies get back in thanks to the translation table.

Reread [45.4 in L45](L45_nat.md#l45_4).

<a id="s-v-l59-11"></a>
### Solution V-L59-11

The implicit `deny` drops IKE and ESP, which are neither TCP nor ICMP; and an inbound ACL also checks traffic **addressed to the router**. These lines are missing:

```
 30 permit udp host 192.0.2.130 any eq 500
 40 permit udp host 192.0.2.130 any eq 4500
 50 permit esp host 192.0.2.130 any
```

IOS may show the ports by the names `isakmp` and `non500-isakmp`. Line 40 is needed only if there is a NAT along the way. As the destination, the router's public address is even better than `any`. Reread [56.7 in L56](L56_acl_estese.md#l56_7).

<a id="s-v-l59-12"></a>
### Solution V-L59-12

**Correct answer: C.**

- **A.** With no number, the distance is 1: the VPN would become the main path.
- **B.** 100 is lower than 110: the VPN would still win.
- **C.** Correct: 250 is higher than 110. The route enters the table only if the OSPF route disappears.
- **D.** This is a default route, with distance 1: it is not a backup for the body shop alone. It would enter the table right away, next to the default route to the provider, and part of the Internet traffic would end up in the tunnel, perhaps even the ESP packets addressed to `192.0.2.130`.

Reread [37.7 in L37](L37_statiche_ipv4.md#l37_7).

---

<a id="l59_k"></a>
## 59.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L59-01 | Site-to-site or remote access: what is at each end of the tunnel? | Two routers (or firewalls); a device and a router or firewall |
| K-L59-02 | ESP and AH: protocol numbers and difference? | ESP 50, encrypts; AH 51, does not encrypt |
| K-L59-03 | Tunnel mode and transport mode? | Tunnel: the whole packet, new IP header; transport: only the content |
| K-L59-04 | What provides confidentiality, integrity, and authentication? | AES; HMAC-SHA; PSK or certificates |
| K-L59-05 | What is Diffie-Hellman for? | Calculating a shared secret without transmitting it |
| K-L59-06 | What does IKE phase 1 produce? And phase 2? | One IKE SA for both directions; the IPsec SAs, one per direction |
| K-L59-07 | Which ports and protocols do you permit for IPsec? | UDP 500, UDP 4500 (NAT-T), IP protocol 50 |
| K-L59-08 | Why GRE over IPsec? | GRE carries multicast and routing protocols but does not encrypt; IPsec protects it |
| K-L59-09 | Why do SSL/TLS VPNs get through almost everywhere? | They use TCP 443, like HTTPS |
| K-L59-10 | What is split tunneling? | Only traffic for the company goes into the tunnel; the rest goes straight out |

---

<a id="l59_f"></a>
## Lesson sources

- S. Kent, K. Seo, *Security Architecture for the Internet Protocol*, RFC 4301, 2005; RFC 4302 (AH); RFC 4303 (ESP).
- C. Kaufman et al., *Internet Key Exchange Protocol Version 2 (IKEv2)*, RFC 7296, 2014; D. Harkins, D. Carrel, *IKE*, RFC 2409, 1998 (IKEv1, replaced by IKEv2 back in 2005; RFC 9395, from 2023, declares it deprecated and historic).
- A. Huttunen et al., RFC 3948, 2005 (ESP in UDP, NAT-T); D. Farinacci et al., *GRE*, RFC 2784, 2000.
- W. Diffie, M. Hellman, *New Directions in Cryptography*, 1976.
- Cisco, *Security and VPN Configuration Guide*, IOS XE 17.x, chapters “IPsec Virtual Tunnel Interfaces” and “Configuring Internet Key Exchange Version 2” (VTI, proposal, policy, keyring, profile); support document 214938 (IKEv2 example with a static VTI and VRF, in transport mode, accessed December 20, 2026).
- Cisco Networking Academy, *Packet Tracer* activity 7.1.2.4 *Configuring VPNs* (license, IKEv1 policies, *crypto map*, counters), copy at Sriwijaya University: <https://ccna.ilkom.unsri.ac.id/4/course/files/7.1.2.4%20Packet%20Tracer%20-%20Configuring%20VPNs%20(Optional)%20Instructions.pdf>.
- Cisco Packet Tracer, online help, router commands: *Cisco IOS 15 Supported Commands: Routers*, <https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm>; list of commands for the 1941 with the security license, <https://tutorials.ptnetacad.net/help/default/commandReference/1900_universal_security_15.1.html> (the *crypto map* is there; IKEv2, VTIs, and `clear crypto` are missing).
- Cisco, official exam topics for 200-301 v2.0, objective 4.5.

The “obsolete” and “recommended” algorithms reflect the recommendations of Cisco and NIST at the time of writing and change over time. The outputs are reconstructed from the IOS XE format and shortened. The addresses of the body shop's second line are documentation addresses.

---

[← Lesson 58 · DHCP snooping, DAI, and RA guard](L58_snooping_dai.md) · [Contents](../README.md#contents) · [Lesson 60 · Hypervisors, VMs, and containers →](L60_virtualizzazione.md)
