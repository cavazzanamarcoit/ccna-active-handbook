<a id="l73"></a>
# Lesson 73 · Security beyond ACLs

*Part XI · Beyond the exam*

| | |
| --- | --- |
| **Time** | About two and a quarter hours. The natural break is after section 73.3. |
| **You need** | A notebook and Packet Tracer, for the lab in 73.9. |
| **Before this lesson** | [L56 Extended ACLs](L56_acl_estese.md#l56) and [L58 DHCP snooping, DAI, and RA guard](L58_snooping_dai.md#l58). [L51](L51_sicurezza_wifi.md#l51) (the 802.1X roles) and [L54](L54_aaa.md#l54) (RADIUS) help too. |
| **CCNA v2.0 exam** | Beyond the exam: firewalls, 802.1X on wired ports, and zero trust are not objectives of the v2.0 exam. They do build on two exam topics, though: ACLs (4.6) and Layer 2 security (4.7). |

**By the end of this lesson, you will be able to:**

1. explain the difference between a **stateless** filter and a **stateful** firewall, and read a session table;
2. say what a **next-generation firewall** (NGFW) adds, and what it still cannot see;
3. describe **802.1X** on **wired** ports, and what to do with devices that do not support it;
4. **segment** a network by role, and close off the garage's management network with an ACL that takes every direction of traffic into account;
5. explain the idea of **zero trust** without reducing it to a product;
6. configure a small **zone-based firewall** in the lab.

---

<a id="l73_1"></a>
## 73.1 Today's problem: an attack that failed

Thursday, 11:20. Marta appears at the door:

> “The estimate won't print.”

It is the sentence that started everything, back in L01. This time, though, you have tools. You look at the messages that have arrived on `SRV-MGMT` ([46.4 in L46](L46_syslog_ntp.md#l46_4)). There are two of them; here each one is split over two lines to fit the page:

```
11:07:31 SW1-OFFICE: %PM-4-ERR_DISABLE: psecure-violation error detected on Gi1/0/6,
         putting Gi1/0/6 in err-disable state
11:07:31 SW1-OFFICE: %PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred,
         caused by MAC address 02a1.7c44.9e10 on port GigabitEthernet1/0/6.
```

Port 6 is the printer's port. (On the real switch the ports are called `GigabitEthernet1/0/x`; in Packet Tracer the same port is `Fa0/6`.) After L57 you put port security on the office ports too, and a MAC address never seen before has shut this one down.

You go and look. Behind the printer you find a little black box the size of a pack of cigarettes, with two network jacks. The printer's cable is plugged into one side, the cable from the wall into the other. Marta remembers: at eleven, a man wearing a service company's jacket came by. “Annual printer checkup.” Then he went out “to get a part from the car” and never came back.

You unplug the little black box and seal it in an envelope marked with the date and time; next to it go a photo of the cables and a copy of the logs. Marta calls the company: nobody was supposed to come. She will file the police report herself, this afternoon. The attack failed: port security shut the port down as soon as it saw the unknown MAC address.

Then Marta asks the right question, as usual:

> “And what if that box had copied the printer's address?”

Silence. A MAC address can be copied in a few seconds ([57.2 in L57](L57_port_security.md#l57_2)). The box would have stayed there, invisible. So now there are three questions, and they are the three parts of this lesson:

- **What could it have done toward the Internet?** That is the job of firewalls (73.2 and 73.3).
- **What would have stopped it at the wall outlet?** That is the job of 802.1X (73.4 and 73.5).
- **What could it have reached, once inside?** That is the job of segmentation (73.6 and 73.7).

<a id="l73_p"></a>
### Take a guess

<a id="p-l73-01"></a>
**Take a guess · P-L73-01** · *prediction*

A firewall between the office and the Internet has **only one** rule: “from inside to outside, permit”. No rule mentions the opposite direction. Marta's PC opens a website. Does the website's response get through?

- **A.** No: the rule for the return direction is missing.
- **B.** Yes, because without a rule that denies it, everything is permitted.
- **C.** Yes, if the firewall remembers that it was Marta who opened that connection.
- **D.** Yes, but only if the website uses port 443.

<a id="p-l73-02"></a>
**Take a guess · P-L73-02** · *prediction*

The port at a desk requires 802.1X, and the PC has already authenticated. An intruder unplugs the cable from the PC and plugs it into a laptop that has **the same MAC address** as the PC. What happens?

- **A.** The laptop gets in: to the switch, it is still the same device.
- **B.** The laptop stays out: the link went down, so the port asks for credentials again.
- **C.** The port goes into err-disabled because of a violation.
- **D.** The laptop gets in, but always and only on the guest network.

The answers will come in sections 73.2 and 73.4.

<a id="l73_r"></a>
### What you need to know already

<a id="r-l73-01"></a>
**Quick check · R-L73-01**

Which packets does the entry `permit tcp any any established` let through? Why is it not enough to make a firewall?

<details>
<summary>Feedback</summary>

TCP segments with the **ACK** or **RST** flag set, that is, the ones that *seem* to belong to a connection that is already open. But the flag is written by the sender: an attacker can set it at will. And for UDP and ICMP it does nothing. Reread [56.7 in L56](L56_acl_estese.md#l56_7).

</details>

<a id="r-l73-02"></a>
**Quick check · R-L73-02**

In Enterprise Wi-Fi, who decides whether a tablet can get in: the access point, the controller, or the RADIUS server?

<details>
<summary>Feedback</summary>

The **RADIUS** server (the *authentication server*). The access point and the controller are the **authenticator**: they keep the door closed and pass messages along, but they do not decide. Reread [51.5 in L51](L51_sicurezza_wifi.md#l51_5).

</details>

<a id="r-l73-03"></a>
**Quick check · R-L73-03**

`STOREROOM-IN` is applied inbound on R1's `.20` subinterface. It keeps the storeroom out of the office. Does it also keep it out of VLAN 99, the management VLAN?

<details>
<summary>Feedback</summary>

**No.** Entry 20 names only the office (`192.168.10.160/27`), and entry 25, from L66, only Rossi Tires; entry 30 permits everything else, management included. The devices defend themselves on two services: SSH with `MGMT-VTY` and SNMP with ACL 10 ([L47](L47_snmp.md#l47)). For everything else there is nothing. It is a gap that has been open since L56, and today you close it. Reread [56.5 in L56](L56_acl_estese.md#l56_5) and [55.8 in L55](L55_acl_standard.md#l55_8).

</details>

---

<a id="l73_2"></a>
## 73.2 A filter with a memory

An ACL looks at **one packet at a time** and then forgets about it. We say it is **stateless**. It is like a doorkeeper who checks the ID of everyone who walks by, but does not remember who has just stepped out for coffee.

A **stateful firewall**, by contrast, keeps a **session table**. When a permitted packet opens a conversation, the firewall writes down its details: addresses, ports, protocol, and, for TCP, also what stage the connection has reached. When a packet arrives from the opposite side, the firewall looks in the table first: if the packet belongs to a recorded conversation, it gets through; otherwise, the rules apply.

<a id="t-l73-01"></a>
**Table 73.1 · T-L73-01** · the session table while Marta is working

| Protocol | Inside | Outside | State | Expires in |
| --- | --- | --- | --- | --- |
| TCP | `192.168.10.175:51902` | `203.0.113.80:443` | open | 58 min |
| TCP | `192.168.10.175:51907` | `203.0.113.200:443` | opening (SYN seen) | 25 s |
| UDP | `192.168.10.176:60112` | `203.0.113.90:443` | active | 21 s |

(Sample values; the times vary from product to product.) UDP has no opening and no closing: the firewall records the pair of addresses and ports anyway, and deletes it after a short silence.

Here is the answer to **P-L73-01**: it is **C**. Marta's request goes out thanks to the rule, the firewall records the session, and the response gets through because it **matches** that session. No return rule is needed (**A**): this is exactly what sets a firewall apart from an ACL, where you would have to write a second rule. “Everything is permitted” (**B**) is not the reason: a firewall normally denies whatever no rule allows, and an unexpected packet from outside is dropped. Port 443 (**D**) has nothing to do with it: what counts is the session, not the number.

<a id="f-l73-01"></a>
**Figure 73.1**

![Comparison in two lanes. The stateless filter lets in every TCP segment with the ACK flag, even one built by an attacker, and blocks UDP responses. The stateful firewall records the conversation opened by the PC, lets in the TCP and UDP responses that match it, and drops the attacker's segment.](../figure/L73/F-L73-01.svg)

The same traffic in front of a stateless filter and a stateful firewall. The first rereads the rules every time; the second checks the session table.

> **Common mistake · “I have NAT, so I have a firewall.”** PAT has a translation table, and an unexpected packet from the Internet usually finds no matching entry and stops there. That is a **side effect**, not a policy: NAT does not know what should get through and what should not ([45.2 in L45](L45_nat.md#l45_2)). And with **IPv6** there is no NAT. The office PCs have a global address, reachable from the whole Internet if nobody filters. You have to write an inbound filter on purpose: Rossi Tires has had one since [66.9](L66_progetto_finale.md#l66_9), but `R1-GARAGE` still does not. You will add it in 73.8.

**Where does a stateful firewall live?** It can be a dedicated device, a virtual machine, a cloud service, the program inside Windows or Linux, or a feature of the router. In IOS XE it is called the **Zone-Based Policy Firewall** (ZBF). Every interface goes into a **zone**, and you write the rules between pairs of zones, in one specific direction.

Three rules to remember: between two zones **without** a policy, traffic is **dropped**; between two interfaces in the **same** zone, it normally gets through; an interface **without** a zone cannot talk to interfaces that have one. Traffic addressed **to the router itself** belongs to a special zone, `self`, and is permitted by default. You will configure all this in 73.9.

> **Under the hood · The way out and the way back.** A stateful firewall has to see **both** directions. If the request goes out through one device and the response comes back through another (an *asymmetric path*), the second one does not find the session and drops a legitimate packet. The garage has two routers and two lines (L70): that is why firewalls that work as a pair **synchronize** their tables, and why you design the network so that traffic goes out and comes back through the same point.

<a id="q-l73-01"></a>
**Stop and try · Q-L73-01** · *single choice*

A TCP segment with the ACK flag set arrives from the Internet, addressed to Marta's PC. Nobody in the office has ever talked to that sender. What does a stateful firewall do?

- **A.** It drops the segment, because it does not match any recorded session.
- **B.** It lets the segment through: the ACK proves that the connection is open.
- **C.** It creates a new session and lets the segment through.
- **D.** It asks Marta's PC whether it was expecting the segment.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the proof is the entry in the table, not the flag written by the sender.
- **B.** This is how `established` reasons in an ACL, and it is its limit.
- **C.** A session is created by a packet that **opens** the conversation and that a rule permits. Here both conditions are missing.
- **D.** The firewall decides on its own, using its table and its rules.

</details>

---

<a id="l73_3"></a>
## 73.3 Next-generation firewalls

Back to the little black box. Suppose it had stayed connected. It does not wait for someone to call it: it is **the box** that calls a server on the Internet, over HTTPS, port 443. To a stateful firewall, this is a connection opened from inside, to a perfectly normal port. **It gets through.**

Addresses and ports do not tell you **what** is inside the conversation. A **next-generation firewall** (**NGFW**) starts from the session table and looks at the traffic in other ways too.

<a id="t-l73-02"></a>
**Table 73.2 · T-L73-02** · what an NGFW adds

| Feature | The question it answers | Example at the garage |
| --- | --- | --- |
| **Application recognition** | which program is it, whatever the port? | a remote-control program that uses 443 |
| **Users**, not just addresses | who is using that PC? | accounting can reach the bank, the seasonal workers cannot |
| **IPS** (*Intrusion Prevention System*) | does the content look like a known attack? | an attempt to exploit a flaw in the shop software |
| **Reputation and web address filtering** | is the website known to be dangerous? | the fake provider website from L53 |
| **File analysis** | is the downloaded attachment malware? | an “invoice” that is really a program |

An **IDS** (*Intrusion Detection System*) only **raises an alert**; an **IPS** sits in the path of the traffic and can also **block** it.

**What it cannot see.** Almost all traffic today is encrypted. Without decrypting it, the firewall can see the destination, the name of the website when it is readable, and the shape of the traffic, but not the content. Some companies turn on **TLS inspection**: the firewall decrypts the traffic, checks it, and encrypts it again. It is powerful, and delicate: it needs a certificate on every PC, some applications stop working, and it reads personal data, from email to health information. It is a decision to make with the people who run the company and with a privacy consultant, never something to turn on “because the checkbox is there”.

> **In the real world · Signatures expire.** To recognize applications, websites, and attacks, a firewall needs lists that are always up to date, and the updates are usually a **subscription**. An NGFW with an expired subscription goes back to being, more or less, a stateful firewall. In the estimate, look at the cost of the coming years, not just the cost of the box.

> **Break.** If you need one, stop here. When you come back, answer: what is written in the session table? Why would a stateful firewall not have stopped the little black box?

---

<a id="l73_4"></a>
## 73.4 The bouncer at the wall outlet: 802.1X on wired ports

The firewall watches the border. But the little black box came in through the **wall**. Port security asked it “what MAC address do you have?”, a question you can answer with a lie. **802.1X** asks a better one: “**who are you?** Prove it”.

The mechanism is the one you saw for Wi-Fi in [51.5](L51_sicurezza_wifi.md#l51_5). Only one thing changes: the authenticator is now the **switch**.

<a id="t-l73-03"></a>
**Table 73.3 · T-L73-03** · the three roles, on a wired port

| Role | In Wi-Fi (L51) | On a wired port |
| --- | --- | --- |
| Supplicant | the Wi-Fi software on the tablet | the wired authentication service on the PC |
| Authenticator | `WLC-GARAGE` | **`SW1-OFFICE`**, port by port |
| Authentication server | `SRV-MGMT`, RADIUS | `SRV-MGMT`, RADIUS: the same list of users |

Until the server says yes, the port accepts almost nothing from the PC except authentication messages (EAPOL): no DHCP, no ARP, no network. After the yes, the port opens, and the server can also say **which VLAN** to put it in, or which ACL to apply to it: the rule follows the person, not the outlet.

Here is the answer to **P-L73-02**: it is **B**. When the cable is unplugged, the port goes down, and the authorization goes with it. The intruder's laptop faces the same question the PC faced that morning: “who are you?”. Having the same MAC address (**A**) is no longer enough, because the proof is the credential. There is no violation (**C**): that is port security, which counts MAC addresses. And the guest network (**D**) is something you **can** configure for devices that do not authenticate, not something that always happens.

One detail matters, because at the garage the PC is connected **behind the phone**. There, when the PC is unplugged, the switch port stays up. The phone has to tell the switch that the PC is gone: Cisco phones do it, and so do some phones from other vendors, but you need to try it with your own model. Otherwise the session stays open, and a copied MAC address inherits it.

> **In the real world · An honest limit.** 802.1X checks **entry**. Someone who sits **in the middle**, with a transparent device between the authenticated PC and the outlet, can ride along “under” the session that is already open. A complete answer exists: it is called **MACsec** (IEEE 802.1AE), and it encrypts the cable between the PC and the switch. It needs suitable network cards and switches, and you rarely see it in small networks. This is one more reason why security is built in layers ([53.6 in L53](L53_sicurezza_concetti.md#l53_6)).

<a id="q-l73-02"></a>
**Stop and try · Q-L73-02** · *single choice*

In wired 802.1X, which device speaks **RADIUS** with the server?

- **A.** The user's PC.
- **B.** The DHCP server.
- **C.** The IP phone.
- **D.** The switch.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The PC speaks **EAPOL** with the switch: it does not even know the server's address.
- **B.** DHCP comes later, when the port is already open.
- **C.** The phone is another supplicant, not a go-between.
- **D.** Correct: the switch takes the EAP messages out of EAPOL and puts them inside RADIUS, and vice versa.

</details>

---

<a id="l73_5"></a>
## 73.5 Devices that cannot answer: MAB, and the courage to start slowly

Turning on 802.1X everywhere on a Monday morning is an excellent way to bring a company to a standstill. Printers, cameras, and label printers often have no software that can answer, or nobody has ever configured it. For them there is **MAB** (*MAC Authentication Bypass*): if nobody answers 802.1X, the switch sends the device's **MAC address** to the RADIUS server, and the server checks whether it is on the list. With the default timers, the switch waits about a minute and a half before it gives up and tries MAB: a printer you have just turned on may look broken when it is only waiting.

You will have noticed: we are back to the MAC address, which can be copied. MAB **is not real authentication**; it is an exception that you write down. The remedy lies in **what** you allow: the printer recognized with MAB ends up in a zone where all it can do is print. Anyone who pretends to be the printer gets a printer's permissions.

Here is the trial configuration you prepare with the technician, on **a single** port, the one at Marta's desk. AAA has been on since [54.6](L54_aaa.md#l54_6); the secret is an example, to be replaced. You also have to enter the same secret on the server, where you register `SW1-OFFICE` (`192.168.10.226`) as a RADIUS client: until now, the Wi-Fi controller was the only one. Before you start, remove port security from that port: the Catalyst 9000 guides say that it is not supported together with 802.1X, which does the job better anyway.

```
SW1-OFFICE(config)# radius server SRV-MGMT-R
SW1-OFFICE(config-radius-server)# address ipv4 192.168.10.234 auth-port 1812 acct-port 1813
SW1-OFFICE(config-radius-server)# key Example-Key-Lab-4
SW1-OFFICE(config-radius-server)# exit
SW1-OFFICE(config)# aaa group server radius PORT-ACCESS
SW1-OFFICE(config-sg-radius)# server name SRV-MGMT-R
SW1-OFFICE(config-sg-radius)# exit
SW1-OFFICE(config)# aaa authentication dot1x default group PORT-ACCESS
SW1-OFFICE(config)# aaa authorization network default group PORT-ACCESS
SW1-OFFICE(config)# dot1x system-auth-control
SW1-OFFICE(config)# interface GigabitEthernet1/0/1
SW1-OFFICE(config-if)# switchport mode access
SW1-OFFICE(config-if)# authentication host-mode multi-domain
SW1-OFFICE(config-if)# authentication order dot1x mab
SW1-OFFICE(config-if)# authentication priority dot1x mab
SW1-OFFICE(config-if)# authentication open
SW1-OFFICE(config-if)# mab
SW1-OFFICE(config-if)# dot1x pae authenticator
SW1-OFFICE(config-if)# authentication port-control auto
```

- `aaa authentication dot1x` and `aaa authorization network`: the RADIUS group makes the decisions for the ports. The second line is needed to accept the VLAN or the ACL sent by the server.
- `dot1x system-auth-control` turns on 802.1X for the whole switch; until a port asks for it, nothing changes.
- `switchport mode access`: the port must be explicitly set as an access port. If it is still in a dynamic mode ([L28](L28_trunk.md#l28)), the switch rejects 802.1X with an error.
- `host-mode multi-domain`: a phone (voice VLAN) **and** a PC (data VLAN) on the same outlet, as in [29.4 in L29](L29_bordo_rete.md#l29_4). The server has to tell the switch that the phone is a phone, with a special attribute: for Cisco it is `device-traffic-class=voice`.
- `order dot1x mab`: first the real question; then, if nobody answers, the MAC address.
- `port-control auto` activates the check on the port. It comes last on purpose: first you prepare everything, then you turn on the check.
- **`authentication open`** is the cautious line. The port asks for credentials and records the answer, but **also lets through devices that do not authenticate**. This is called *monitor mode*: for a few weeks you check the logs to see who would have been left out, and you fix things. Only then do you remove the line: this is called “closing” the port (*closed mode*). **Watch out:** the `multi-domain` limit (one phone and one PC) applies even now. One extra device is a violation, and the switch may shut the port down. It can happen even with a single PC behind the phone, if the server does not say that the phone is a phone: the switch counts two PCs. If you want to avoid this during the trial, there is `authentication host-mode multi-auth`, which accepts several devices and authenticates them one by one.

```
SW1-OFFICE# show authentication sessions interface GigabitEthernet1/0/1 details
            Interface:  GigabitEthernet1/0/1
          MAC Address:  001a.2b3c.4d5e
         IPv4 Address:  192.168.10.175
            User-Name:  marta
               Status:  Authorized
               Domain:  DATA
       Oper host mode:  multi-domain
…
Method status list:
      Method           State
      dot1x            Authc Success
```

This tells you that Marta's PC is on the port, recognized as `marta`, with 802.1X and not with MAB.

One question to ask **before** you close the ports: what if `SRV-MGMT` is down? Without the server nobody gets in anymore, and in the morning the office cannot work. Decide in advance: a second server, or a fallback rule that puts the ports in a chosen VLAN when the server does not respond (you will write it in [76.2](L76_mestiere.md#l76_2)).

> **In the real world · Two styles of commands.** Catalyst switches have two families of commands: the one above (`authentication …`, the most common in examples) and a more recent one, with `access-session …` and separate policies (*IBNS 2.0*). They do the same job. Find out which one your switch uses before you copy lines from a guide, and do not mix them. In Packet Tracer, 802.1X is only partly there (some switches, with a few commands), and you cannot count on MAB: treat this configuration as something to read, and to try on a real switch.

<a id="q-l73-03"></a>
**Stop and try · Q-L73-03** · *multiple choice (more than one correct answer)*

You have turned on 802.1X with `authentication open` on twenty ports. Which statements are true? Select all the correct answers.

- **A.** Devices that do not authenticate still stay connected for now.
- **B.** The ports are already protected against intruders.
- **C.** In the logs you can see which devices would be left out.
- **D.** Before you remove `authentication open`, you should sort out the printers and cameras.
- **E.** You do not need a RADIUS server, because everyone gets through.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, D.**

- **A.** Correct: that is the purpose of the line.
- **B.** No: this is an **observation** phase. Protection starts when the line is removed.
- **C.** Correct: the results, both positive and negative, are recorded.
- **D.** Correct: otherwise they stop working the next day.
- **E.** You certainly do need the server: it is what gives you the results you want to observe.

</details>

---

<a id="l73_6"></a>
## 73.6 Segmenting: what an insider can reach

The third question: what if the little black box had gotten in? The answer depends on how well the network is divided.

Traffic that enters and leaves the company is called **north-south**, because of the way it is usually drawn; traffic between internal devices is called **east-west**. The defenses at the border see only the first kind. Ransomware gets in just once, then it moves sideways (*lateral movement*), from one PC to the next. **Segmentation** means making that journey short.

<a id="t-l73-04"></a>
**Table 73.4 · T-L73-04** · three levels of segmentation

| Level | How you do it | What it stops | Limit |
| --- | --- | --- | --- |
| **By network** | VLANs + ACLs on the router (L27, L55, L56) | movement from one network to another | inside the same VLAN nobody checks |
| **By zone** | a firewall between groups of networks | the same, but with memory and content | the firewall has to be in the path |
| **By single device** (*microsegmentation*) | identity-based rules: group tags assigned by 802.1X, a firewall on every PC, isolated ports | even the PC at the next desk | more rules to manage; you need automation |

Let's start with the gap from R-L73-03. **VLAN 99** contains the switches, the access points, the Wi-Fi controller, `HV1`, and `SRV-MGMT`. From [L53](L53_sicurezza_concetti.md#l53_8) you know that the router routes everything between VLANs unless someone forbids it: from the storeroom you can still reach the controller's web page, the hypervisor's interface, and the services on `SRV-MGMT`. SSH and SNMP on the network devices answer only the right people; the rest is open.

<a id="es-l73-01"></a>
**Worked example · ES-L73-01** · closing off the management network

**Where.** There are many sources to stop (the storeroom, the office, the workshop floor, the other sites), but only **one** destination. Instead of changing every inbound ACL, you use a single ACL **outbound on `.99`**: every packet the router is about to deliver to the management network goes through there.

**What must keep getting through.** Before you write a `deny`, you make a list.

1. The **responses** to conversations opened **from** the management network: Ansible's SSH sessions to the body shop, the updates downloaded by `AUTOMATION`, the dashboard's monitoring pings. **DNS** responses are not needed here: `AUTOMATION` and `SRV-MGMT` ask R1 (`.237`) for names, with R2 (`.238`) as a backup; both are in their own network, and an outbound ACL does not check packets that the router itself generates. With an external DNS server you would need one more entry, with port 53 as the **source**, because `established` does not work for UDP.
2. What `R-BODYSHOP` sends to `SRV-MGMT`: syslog, SNMP Traps, SNMP responses, TACACS+ logins, configuration copies. It sends them from `.242` on the point-to-point link, or from `.246` when the tunnel from [59.6](L59_vpn_ipsec.md#l59_6) takes over. (On the point-to-point link these packets have already gotten past `BODYSHOP-IN`, thanks to entry 7 from [L65](L65_troubleshooting.md#ct-l65-03): here they meet a second door.) The Rossi Tires devices send the same things from **their own** management network, `192.168.30.128/27` ([66.10](L66_progetto_finale.md#l66_10)); in addition, the two access points there talk to `WLC-GARAGE` over **CAPWAP**, UDP 5246 and 5247 ([66.8](L66_progetto_finale.md#l66_8)).
3. The traffic that **crosses** VLAN 99 without stopping there. Since [70.11](L70_bgp.md#l70_11), if line A goes down, R1 sends Internet traffic to R2 (`.238`) **right through here**. Its destination is not the management network: it is some website.

The third point is the trap. An ACL that ended with “deny everything” would work for months, and on the day of the failure it would leave the garage without Internet **with** the second line in perfect health. The `deny` must name the management network.

```
R1-GARAGE(config)# ip access-list extended PROTECT-MGMT
R1-GARAGE(config-ext-nacl)# 10 permit tcp any 192.168.10.224 0.0.0.15 established
R1-GARAGE(config-ext-nacl)# 20 permit icmp any 192.168.10.224 0.0.0.15 echo-reply
R1-GARAGE(config-ext-nacl)# 30 permit icmp any 192.168.10.224 0.0.0.15 unreachable
R1-GARAGE(config-ext-nacl)# 40 permit icmp any 192.168.10.224 0.0.0.15 time-exceeded
R1-GARAGE(config-ext-nacl)# 50 permit udp 192.168.10.240 0.0.0.7 host 192.168.10.234 eq syslog
R1-GARAGE(config-ext-nacl)# 60 permit udp 192.168.10.240 0.0.0.7 host 192.168.10.234 eq snmptrap
R1-GARAGE(config-ext-nacl)# 70 permit udp 192.168.10.240 0.0.0.7 eq snmp host 192.168.10.234
R1-GARAGE(config-ext-nacl)# 80 permit tcp 192.168.10.240 0.0.0.7 host 192.168.10.234 eq tacacs
R1-GARAGE(config-ext-nacl)# 90 permit tcp 192.168.10.240 0.0.0.7 host 192.168.10.234 eq 22
R1-GARAGE(config-ext-nacl)# 100 permit udp 192.168.30.128 0.0.0.31 host 192.168.10.234 eq syslog
R1-GARAGE(config-ext-nacl)# 110 permit udp 192.168.30.128 0.0.0.31 host 192.168.10.234 eq snmptrap
R1-GARAGE(config-ext-nacl)# 120 permit udp 192.168.30.128 0.0.0.31 eq snmp host 192.168.10.234
R1-GARAGE(config-ext-nacl)# 130 permit tcp 192.168.30.128 0.0.0.31 host 192.168.10.234 eq tacacs
R1-GARAGE(config-ext-nacl)# 140 permit tcp 192.168.30.128 0.0.0.31 host 192.168.10.234 eq 22
R1-GARAGE(config-ext-nacl)# 150 permit udp 192.168.30.128 0.0.0.31 host 192.168.10.232 range 5246 5247
R1-GARAGE(config-ext-nacl)# 200 deny ip any 192.168.10.224 0.0.0.15 log
R1-GARAGE(config-ext-nacl)# 210 permit ip any any
R1-GARAGE(config-ext-nacl)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/1.99
R1-GARAGE(config-subif)# ip access-group PROTECT-MGMT out
```

`192.168.10.240 0.0.0.7` covers `.240` to `.247`: the two small links between the sites, where only routers live. The rest of the body shop, Luca's PC included, stays out. Entries 100–140 repeat the previous five for Rossi Tires; entry 150 keeps its access points connected. In entries 70 and 120, port 161 is the **source** port: these are the responses to the dashboard's queries.

**The check**, packet by packet:

| Packet | Entry | Result |
| --- | --- | --- |
| tablet `.196` → web page of `HV1` `.233`, TCP 443 | 200 | dropped |
| office PC `.176` → Wi-Fi controller `.232`, TCP 443 | 200 | dropped |
| tablet `.196` → SNMP on `SW1-OFFICE` `.226`, UDP 161 | 200 | dropped |
| Luca's PC `.130` → `SRV-MGMT` `.234`, TCP 443 | 200 | dropped |
| a tablet's reply to a ping from `SRV-MGMT` | 20 | gets through |
| syslog from `R-BODYSHOP`, also through the tunnel | 50 | gets through |
| TACACS+ login from `SW-TIRES` `192.168.30.130` | 130 | gets through |
| `AP-TIRES1` `192.168.30.134` → controller, UDP 5246 | 150 | gets through |
| office → `203.0.113.80` via R2, line A down | 210 | gets through |

**What is still not covered.** Entry 10 is `established`: a fake ACK still gets through (R-L73-01). And an **outbound** ACL does not see packets addressed **to the router**: for those you still have `MGMT-VTY` and ACL 10 for SNMP. It is a locked door, not a safe.

The same block goes on **`R2-GARAGE`**, which can become the gateway at any time. If a fourth site comes along one day, it will need its own entries. In IPv6 the management network is `2001:db8:4f2a:1050::/64`, and R1 needs a matching ACL: TCP responses (`established`) and `echo-reply`; the ICMPv6 errors `destination-unreachable`, `packet-too-big`, and `time-exceeded`; then `deny ipv6 any 2001:db8:4f2a:1050::/64 log` and `permit ipv6 any any`. You apply it with `ipv6 traffic-filter … out` ([56.8 in L56](L56_acl_estese.md#l56_8)).

**The reasoning in brief:** list what has to get through, responses included; use a single ACL where there is a single destination; make the `deny` name what it protects, so it does not touch traffic that is just passing through.

<a id="cg-l73-01"></a>
**Guided case · CG-L73-01** · the printer zone

Imagine moving the printer to a VLAN of its own, **70 PRINTERS**, network `192.168.11.96/29`. *(This is an exercise: at the garage, the move has not been made yet.)* Fill in the blanks.

1. The gateway is the first host, **____**; the printer gets `.98`. The wildcard mask for the /29 is **____**.
2. The office PCs (`192.168.10.160/27`) have to print on TCP port 9100. Outbound toward VLAN 70 you write: `permit tcp 192.168.10.160 ____ host 192.168.11.98 eq ____`.
3. The printer must not **open** any conversation. Inbound from VLAN 70 you write a single entry: `permit tcp host 192.168.11.98 eq 9100 192.168.10.160 0.0.0.31 ____`.
4. If the little black box pretends to be the printer and calls a server on the Internet over HTTPS, what happens? **____**.

<details>
<summary>Feedback</summary>

1. **`192.168.11.97`**; wildcard mask **`0.0.0.7`** (the block from .96 to .103).
2. **`0.0.0.31`**, port **`9100`**.
3. **`established`**: only responses to connections already opened by the office.
4. **It is dropped** by the implicit `deny`: the printer has no permission at all toward the Internet. Copying the MAC address is not much use anymore.

If the printer gets its address from DHCP or is monitored with SNMP, you need more entries: that is why you make the list first.

</details>

---

<a id="l73_7"></a>
## 73.7 Zero trust: do not trust the location

For years, networks were castles: thick walls outside, trust inside. Marta working from home, services in the cloud, the little black box behind the printer: “inside” no longer means “friend”.

**Zero trust** is a way of designing networks that starts from this fact. The reference document, published in 2020 by NIST, the United States standards institute (SP 800-207), can be summed up like this:

- the **place** you connect from gives you no rights: every access is verified, even from the office;
- access is granted to **a resource**, not to a network, with the **minimum** permissions ([53.6](L53_sicurezza_concetti.md#l53_6));
- the decision considers **who** is asking, with **which device**, in what condition (is it up to date?), and when;
- the decision is not made once and for all: trust expires, and you keep **watching**.

The design has two parts. A **policy decision point**, which knows the rules; and many **policy enforcement points**, which open and close. Does it remind you of something? In 802.1X, the RADIUS server decides and the switch enforces the decision: it is the same design, limited to the wall outlet.

<a id="f-l73-02"></a>
**Figure 73.2**

![In the castle model, an unknown device that gets past the wall reaches everything. In the zero trust model, every resource has a checkpoint that asks a decision center who the user is, which device they are using, and what they need; the intruder is stopped at the first one.](../figure/L73/F-L73-02.svg)

On the left, the castle: a single wall, and inside everyone trusts everyone. On the right, zero trust: every resource has its own door, and every door asks the decision point.

> **Common mistake · “Let's buy zero trust.”** It is not a product, or a switch you can flip. It is a direction. MFA on email (L53), personal accounts on the Wi-Fi (L51), and the consultant with an account that expires (L54) are already steps in that direction. Be wary of anyone who sells it to you in a single box.

---

<a id="l73_8"></a>
## 73.8 Marta's decision

With the envelope and the little black box in front of you, you, Marta, and the technician put everything in order of **risk and cost**.

<a id="t-l73-05"></a>
**Table 73.5 · T-L73-05** · the garage's plan

| What | Why | When |
| --- | --- | --- |
| Visitors sign in, and nobody touches the devices without confirmation by phone from their company, at the number that **we** have | a jacket was all it took | from today, at zero cost |
| `PROTECT-MGMT` on R1 and R2, plus the matching IPv6 ACL on R1 | the management network is open | this evening |
| `INTERNET-IN-V6` on R1, inbound from line A | in IPv6, everything gets in today | this evening |
| Zone-based firewall on R1 (IPv4 **and IPv6**) and on R2 (IPv4) | only responses should come in from outside | the first possible Saturday, with a plan |
| 802.1X in *monitor mode* at Marta's desk, then at the others | the wall outlets | the trial right away; closed mode after a few weeks of logs |
| A pair of NGFWs | applications and content | get an estimate, decide with the budget |

**This evening's IPv6 filter.** This is the job left open in [66.9](L66_progetto_finale.md#l66_9). In IPv4, PAT hides the PCs, by accident; in IPv6 nothing hides them, and `INTERNET-IN` looks only at IPv4. While you wait for the firewall, three entries:

```
R1-GARAGE(config)# ipv6 access-list INTERNET-IN-V6
R1-GARAGE(config-ipv6-acl)# permit icmp any any
R1-GARAGE(config-ipv6-acl)# permit tcp any any established
R1-GARAGE(config-ipv6-acl)# permit udp any any gt 1023
R1-GARAGE(config-ipv6-acl)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/0
R1-GARAGE(config-if)# ipv6 traffic-filter INTERNET-IN-V6 in
```

The first entry is needed for Neighbor Discovery with the provider and for *packet too big* messages. The other two let responses in, the way a filter without a memory can: a fake ACK, or a UDP packet to a high port, still gets in. New TCP connections from outside, on the other hand, stop at the implicit `deny`. R2 does not need this ACL: it has no IPv6.

Look at the order of the plan: the first defense is a rule for people, and the last is the one that costs the most. The zone-based firewall needs careful preparation, because **every** interface must have its zone, including the two tunnels and the link to the body shop: any interface you forget stops talking to the others. And moving 802.1X to closed mode is a change that affects everyone: you will see it again in [L76](L76_mestiere.md#l76).

<a id="ct-l73-01"></a>
**Your turn · CT-L73-01** · the Lari Medical Office

*(An invented case.)* A medical office has a single network: the front desk PCs, an ultrasound machine with an old system that nobody can update, the patients' Wi-Fi, and a server with the medical records. Toward the Internet there is a router with nothing but PAT. There is enough money for **two** projects this year. The proposals: (a) a very expensive NGFW, leaving the network undivided; (b) VLANs and rules between patients, front desk, ultrasound machine, and server; (c) 802.1X in closed mode from Monday, on every port; (d) a stateful firewall, for IPv6 too.

1. Which two do you choose, and why?
2. What do you say about (c)?
3. The ultrasound machine cannot be updated. How do you protect it?

<details>
<summary>Solution</summary>

1. **(b) and (d).** Today a patient's phone can try to connect to the medical records server: that is the biggest risk, and you reduce it by dividing the network. The stateful firewall puts a real policy at the border, where now there is only PAT's side effect (and nothing at all for IPv6). The NGFW (a) at the border of an undivided network does not see the traffic between the patients and the server: the money would go where that traffic does not pass.
2. The idea is good, but the **way** of doing it is not: turned on in closed mode on a Monday, it stops the ultrasound machine, the printer, and who knows what else. You start in *monitor mode*, with the list of devices for MAB.
3. With **segmentation**: a VLAN of its own, from which it reaches only the image server, on a single port; no way out to the Internet; nobody can connect to it except those who need to. When you cannot fix a vulnerability, you reduce who can reach it.

</details>

---

<a id="l73_9"></a>
## 73.9 Lab: without memory, with memory

<a id="a-l73-01"></a>
**Activity · A-L73-01** · from `established` to a zone-based firewall

Use `L73_firewall_zone.pkt`, or build the network yourself: a **1941** router called `R-LAB`; on G0/0, a 2960 switch with the PC `192.168.10.175/27` (gateway `.161`); on G0/1, a **Server-PT** `EXTERNAL` `198.51.100.38/30` (gateway `.37`), with HTTP turned on. G0/0 has `192.168.10.161/27`, G0/1 has `198.51.100.37/30`. No NAT: here we care only about the filter.

1. **Open.** From the PC: ping `198.51.100.38` and open its web page. From `EXTERNAL`: ping `192.168.10.175`. Write down the three results.
2. **Without memory.** On `R-LAB`:

```
R-LAB(config)# access-list 120 permit tcp any any established
R-LAB(config)# interface GigabitEthernet0/1
R-LAB(config-if)# ip access-group 120 in
```

   Repeat the three tests. Which one stops working that you did **not** want to stop?
3. **Cleanup and license.** Remove the ACL from the interface (`no ip access-group 120 in`). Activate the security license: `license boot module c1900 technology-package securityk9`, accept, save, `reload`.
4. **With memory.**

```
R-LAB(config)# zone security INSIDE
R-LAB(config-sec-zone)# exit
R-LAB(config)# zone security OUTSIDE
R-LAB(config-sec-zone)# exit
R-LAB(config)# access-list 101 permit ip 192.168.10.160 0.0.0.31 any
R-LAB(config)# class-map type inspect match-all FROM-INSIDE
R-LAB(config-cmap)# match access-group 101
R-LAB(config-cmap)# exit
R-LAB(config)# policy-map type inspect RULES-OUT
R-LAB(config-pmap)# class type inspect FROM-INSIDE
R-LAB(config-pmap-c)# inspect
R-LAB(config-pmap-c)# exit
R-LAB(config-pmap)# exit
R-LAB(config)# zone-pair security INSIDE-OUTSIDE source INSIDE destination OUTSIDE
R-LAB(config-sec-zone-pair)# service-policy type inspect RULES-OUT
R-LAB(config-sec-zone-pair)# exit
R-LAB(config)# interface GigabitEthernet0/0
R-LAB(config-if)# zone-member security INSIDE
R-LAB(config-if)# interface GigabitEthernet0/1
R-LAB(config-if)# zone-member security OUTSIDE
```

5. Repeat the three tests. Then type `show policy-map type inspect zone-pair sessions` on the router, **without** pressing Enter; reload the page on the PC and press Enter right away.

<details>
<summary>What to expect</summary>

- **Step 1:** all three succeed.
- **Step 2:** the web page **opens** (the TCP responses have the ACK). The ping from `EXTERNAL` fails, as you wanted. But the **ping from the PC to the outside** fails too: the request goes out, the reply is ICMP, and no entry permits it. The same would happen to DNS over UDP. A filter without a memory forces you to add entries by hand, one for each type of response.
- **Step 4:** after `inspect` you may see a warning: no specific protocol configured, so all protocols will be inspected. That is fine.
- **Step 5:** ping and web from the PC **work**, the ping from `EXTERNAL` does **not**. Nobody wrote a return rule. The list of sessions shows the addresses and ports of the conversation; if the session is already over when you look, the list is empty: try again, faster.

An extra test: from `EXTERNAL`, ping `198.51.100.37`, the **router's own** address. It replies: that is the `self` zone, permitted by default. If nothing gets through anymore after step 4, check that **both** interfaces have their zone.

</details>

<a id="a-l73-02"></a>
**Activity · A-L73-02** · variation without instructions: a door to the inside

Add a Server-PT `192.168.10.170` with HTTP on the inside. From `EXTERNAL` it must be possible to open its web page, and nothing else: no ping, no access to the PC. Do not touch the existing zone pair.

<details>
<summary>What to expect</summary>

You need a second pair, in the opposite direction, with its own policy:

```
access-list 102 permit tcp any host 192.168.10.170 eq 80
class-map type inspect match-all TO-WEB
 match access-group 102
policy-map type inspect RULES-IN
 class type inspect TO-WEB
  inspect
zone-pair security OUTSIDE-INSIDE source OUTSIDE destination INSIDE
 service-policy type inspect RULES-IN
```

Zone pairs have **one direction**: the first pair says nothing about traffic that starts outside. In a real network, the public server would be in a third zone, the **DMZ** (*demilitarized zone*): if it is compromised, the attacker is not “inside” yet.

</details>

---

<a id="l73_10"></a>
## 73.10 Explain it in your own words

<a id="e-l73-01"></a>
**Explain it in your own words · E-L73-01** · *open answer*

Marta's cousin comments: “With a good firewall, that little box would never have gotten in.” Answer him in 6–8 lines. Use the words outlet, identity, session, and segmentation.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- points out that the little black box came in through the wall **outlet**, not from the Internet;
- explains that, once inside, the box itself would have opened the **session** to the outside, and a stateful firewall would have seen it as normal;
- says what stops it at the outlet: a check of **identity** (802.1X);
- adds **segmentation**, which limits the damage if something gets through.

**Example:** “The firewall sits at the border with the Internet, but that box walked in through the front door and was plugged into the outlet behind the printer. From there, the box would have called out: to the firewall it is a session opened from inside, like when you open a website. A smarter firewall might notice, or it might not. What we need is to ask for the identity of whoever plugs into the outlet, before we give them the network. And since no check is perfect, we divide the network into zones; that is, we use segmentation: anyone pretending to be a printer can do only what a printer does. The firewall is still useful, but it is one layer, not the whole fence.”

</details>

---

<a id="l73_r2"></a>
## Summary

- **Stateless:** an ACL judges each packet on its own. **Stateful:** the firewall records sessions and lets back in whatever matches them: TCP, UDP, and ICMP. It denies what nobody asked for.
- **NAT** is not a firewall, and with IPv6 it is not there.
- **ZBF** on IOS XE: zones, zone pairs with a direction, `inspect`. Between zones without a policy, traffic is dropped; `self` is permitted by default.
- **NGFW:** applications, users, IPS, reputation, files. Without TLS inspection it cannot read encrypted content. It has a yearly cost.
- **Wired 802.1X:** PC (EAPOL) → switch → RADIUS. The port opens after the yes; unplug the cable, and you start over. **MAB** is for devices that cannot answer: it is an exception, and it should come with few permissions.
- `authentication open` (*monitor mode*): first you observe, then you close the port.
- **Segmentation** cuts lateral movement short. The `deny` names what it protects: that way it does not touch traffic that is just passing through.
- **Zero trust:** no rights based on where you are; access to a single resource, minimal, verified, and watched. It is not a product.

---

<a id="l73_v"></a>
## 73.11 Lesson quiz

Ten questions; the last three review L58, L55, and L45. Write down how sure you are, then check your answers in section 73.12.

<a id="v-l73-01"></a>
### V-L73-01 · single choice

What sets a stateful firewall apart from an extended ACL?

- **A.** It checks ports too, not just addresses.
- **B.** It can be applied inbound and outbound.
- **C.** It encrypts the traffic it lets through.
- **D.** It remembers open conversations and uses them to decide.

<a id="v-l73-02"></a>
### V-L73-02 · scenario

A stateful firewall has a single rule: “from inside to outside, permit”. For each packet, write whether it gets through: (a) the DNS response (UDP 53) to a query sent a moment ago by an internal PC; (b) a SYN from the Internet to an internal PC; (c) the reply to a ping sent from inside; (d) a TCP segment with FIN and ACK from an address nobody has ever contacted.

<a id="v-l73-03"></a>
### V-L73-03 · put in order

Put in order what happens when a PC connects to a port with 802.1X.

- **A.** The RADIUS server replies that the user is allowed in.
- **B.** The PC asks for an address with DHCP.
- **C.** The switch asks for the identity, and the PC answers with EAPOL.
- **D.** The link comes up, but the port does not forward normal traffic.
- **E.** The switch opens the port in the VLAN it was given.

<a id="v-l73-04"></a>
### V-L73-04 · single choice

A camera does not support 802.1X. Which solution makes the most sense?

- **A.** Turn off 802.1X on the whole switch.
- **B.** Recognize it with MAB and put it on a network from which it reaches only the video recorder.
- **C.** Recognize it with MAB and leave it in the office VLAN.
- **D.** Give it Marta's username and password.

<a id="v-l73-05"></a>
### V-L73-05 · find the mistake

To protect the management network, a colleague applies this ACL outbound on R1's `.99`. Everything seems fine, until one day provider A's line goes down and the garage is left without Internet, despite the second line on R2. What is the mistake?

```
ip access-list extended MGMT-OUT
 10 permit tcp any 192.168.10.224 0.0.0.15 established
 20 permit icmp any 192.168.10.224 0.0.0.15 echo-reply
 30 deny ip any any log
```

<a id="v-l73-06"></a>
### V-L73-06 · true or false, with reasons

“An NGFW always recognizes the content of an HTTPS connection, because it works all the way up to the application layer.”

<a id="v-l73-07"></a>
### V-L73-07 · open answer

What are the two central ideas of zero trust, and in what sense is 802.1X a small example of them?

<a id="v-l73-08"></a>
### V-L73-08 · review L58 · single choice

The little black box sends fake ARP messages, pretending to be the gateway, from an untrusted port in VLAN 10. Which defense drops them?

- **A.** BPDU Guard
- **B.** RA guard
- **C.** DAI
- **D.** storm control

<a id="v-l73-09"></a>
### V-L73-09 · review L55 · calculation

Which wildcard mask selects exactly the addresses from `192.168.10.240` to `192.168.10.247`? And from `192.168.11.64` to `192.168.11.95`?

<a id="v-l73-10"></a>
### V-L73-10 · review L45 · single choice

A TCP packet arrives from the Internet for R1's public address, port 50123. The NAT table has no entry for that port. Where does the packet end up?

- **A.** At the PC that was the last to browse the web.
- **B.** At all the PCs, and each one decides.
- **C.** At no internal PC: the router does not know which one to translate it to.
- **D.** At the shop server, which is always on.

---

<a id="l73_s"></a>
## 73.12 Explained solutions

<a id="s-v-l73-01"></a>
### Solution V-L73-01

**Correct answer: D.**

- **A.** An extended ACL checks ports too (L56).
- **B.** An ACL can also be applied in both directions.
- **C.** Encrypting is the job of VPNs.
- **D.** Correct: the session table is the difference.

Reread [73.2](#l73_2).

<a id="s-v-l73-02"></a>
### Solution V-L73-02

(a) **Gets through**: the query created a UDP session. (b) **Dropped**: it opens a conversation from outside, and no rule allows it. (c) **Gets through**: pings have their own entry in the table too. (d) **Dropped**: it has the ACK, but no session. With `established` in an ACL, it would have gotten through. Reread [73.2](#l73_2).

<a id="s-v-l73-03"></a>
### Solution V-L73-03

**Correct order: D, C, A, E, B.**

DHCP comes last: before the yes, the PC exchanges only authentication messages with the switch. Reread [73.4](#l73_4).

<a id="s-v-l73-04"></a>
### Solution V-L73-04

**Correct answer: B.**

- **A.** This removes everyone's protection because of one device.
- **B.** Correct: the MAC address can be copied, so whoever copies it must get very little.
- **C.** Anyone who imitates the camera ends up in the office: MAB without segmentation is worth little.
- **D.** The camera does not support 802.1X, so it would not know how to use the credentials; and you do not give a person's credentials to a thing.

Reread [73.5](#l73_5).

<a id="s-v-l73-05"></a>
### Solution V-L73-05

The last entry denies **everything**, not just what is going to the management network. When line A goes down, R1 sends Internet traffic to R2 across VLAN 99: it leaves through `.99`, it is not addressed to the management network, and it ends up in the `deny`. Correction: `30 deny ip any 192.168.10.224 0.0.0.15 log` and `40 permit ip any any`. (The permits for the body shop's logs and logins are missing too.) The more general lesson: test an ACL in the failure scenario **too**. Reread [ES-L73-01](#es-l73-01).

<a id="s-v-l73-06"></a>
### Solution V-L73-06

**False.** HTTPS content is encrypted. Without TLS inspection, the firewall uses clues: the destination, the name of the website when it is readable, the shape of the traffic. TLS inspection does read the content, but it requires a certificate on every PC, breaks some applications, and raises privacy questions. Reread [73.3](#l73_3).

<a id="s-v-l73-07"></a>
### Solution V-L73-07

A good answer says, in your own words: (1) the **place** you are in does not make you trusted, and every access must be verified; (2) you grant the **minimum**, to a single resource, and you keep checking. In 802.1X, being physically inside the office is not enough: the server decides based on identity, and the switch enforces the decision. It is limited, because it checks the outlet, not every application. Reread [73.7](#l73_7).

<a id="s-v-l73-08"></a>
### Solution V-L73-08

**Correct answer: C.**

- **A.** BPDU Guard reacts to unauthorized switches, that is, to Spanning Tree messages.
- **B.** RA guard protects against fake IPv6 routers.
- **C.** Correct: *Dynamic ARP Inspection* compares the ARP messages from untrusted ports with the binding table and with the list of static addresses.
- **D.** Storm control limits the amount of broadcast traffic; it does not check whether an ARP message is genuine.

Reread [58.6 in L58](L58_snooping_dai.md#l58_6).

<a id="s-v-l73-09"></a>
### Solution V-L73-09

From `.240` to `.247` there are 8 addresses: `192.168.10.240` with wildcard mask **`0.0.0.7`**. From `.64` to `.95` there are 32: `192.168.11.64` with wildcard mask **`0.0.0.31`**. The last octet of the wildcard mask is the number of addresses in the block minus one. Reread [55.3 in L55](L55_acl_standard.md#l55_3).

<a id="s-v-l73-10"></a>
### Solution V-L73-10

**Correct answer: C.**

- **A.** The router does not guess: it follows the table.
- **B.** There is no broadcast: the address is the router's.
- **C.** Correct: without a translation, the packet remains a packet for the router, which has no service on that port. This protects you as a side effect, not by design.
- **D.** This would happen only with a static translation to that server, and here there is none.

Reread [45.6 in L45](L45_nat.md#l45_6).

---

<a id="l73_k"></a>
## 73.13 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L73-01 | Stateless and stateful? | Each packet on its own; or a check against the session table |
| K-L73-02 | Why is NAT not a firewall? | It blocks as a side effect, not because of a policy; with IPv6 it is not there |
| K-L73-03 | ZBF: what happens between two zones without a policy? | The traffic is dropped |
| K-L73-04 | What does an NGFW add? | Applications, users, IPS, website reputation, file analysis |
| K-L73-05 | IDS and IPS? | An IDS raises alerts; an IPS sits in the path and can block |
| K-L73-06 | Wired 802.1X: who is the authenticator? | The switch; the RADIUS server decides |
| K-L73-07 | What is MAB, and what is its limit? | Recognizing a device by its MAC address; a MAC address can be copied, so give few permissions |
| K-L73-08 | What is `authentication open` for? | Seeing who would be left out, without blocking devices that do not authenticate |
| K-L73-09 | North-south and east-west traffic? | To and from the Internet; between internal devices |
| K-L73-10 | Zero trust in one sentence? | Location gives no trust: every access is verified, minimal, and for a single resource |

---

<a id="l73_f"></a>
## Lesson sources

- S. Rose et al., *Zero Trust Architecture*, NIST SP 800-207, August 2020 (summary accessed December 20, 2026).
- Cisco, *Security and VPN Configuration Guide, Cisco IOS XE 17.x*, chapter “Zone-Based Policy Firewalls” (zones, zone pairs, the `self` zone, default drop) (summary accessed December 20, 2026).
- Cisco, *Security Configuration Guide, Catalyst 9200, IOS XE 17.9.x*, “Configuring IEEE 802.1x Port-Based Authentication”; document 220919, *Troubleshoot Dot1x on Catalyst 9000 Series Switches* (form of the commands and of `show authentication sessions`). The sentence “Port security is not supported with IEEE 802.1x” is in the guide for the Catalyst 9300, IOS XE 17.10 (accessed December 22, 2026).
- Cisco, *IEEE 802.1X Open Authentication* (the *host mode* limit still applies with `authentication open`): <https://www.cisco.com/en/US/docs/ios-xml/ios/sec_usr_8021x/configuration/15-2mt/sec-ieee-open-auth.html>; Cisco, *MAC Authentication Bypass Deployment Guide* (in *multi-domain*, one extra MAC address is a violation): <https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Security/TrustSec_1-99/MAB/MAB_Dep_Guide.html>.
- Cisco, *IP Telephony for 802.1X Design Guide* (the phone tells the switch when the PC is unplugged): <https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Security/TrustSec_1-99/IP_Tele/IP_Telephony_DIG.html>.
- Cisco, *Zone-Based Firewall Troubleshooting*, document 109479 (warning after `inspect` without protocols): <https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/109479-zbf-vpn-traffic.html>.
- IEEE Std 802.1X-2020 (port-based network access control); IEEE Std 802.1AE-2018 (MACsec).
- Cisco Networking Academy, Packet Tracer activity *Configuring a Zone-Based Policy Firewall (ZPF)*, from the security courses on netacad.com: the same commands as A-L73-01, on the same router model. → source not yet confirmed. Cisco Packet Tracer, online help, https://tutorials.ptnetacad.net/help/default/model_layer3IP.htm (the `self` zone).
- Cisco Networking Academy, Packet Tracer online help, [list of commands for the 2960](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): minimal form of 802.1X, without MAB (version 9.2, accessed December 22, 2026). The configuration in 73.4 and 73.5 has not been tried on a real device.

The outputs are reconstructed from the configuration shown and shortened. The Lari Medical Office, the little black box, the fake technician, and the MAC address `02a1.7c44.9e10` are invented.

---

[← Lesson 72 · SD-WAN and modern sites](L72_sdwan.md) · [Contents](../README.md#contents) · [Lesson 74 · Automation with Python and APIs →](L74_python_api.md)
