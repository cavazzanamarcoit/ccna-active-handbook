<a id="l50"></a>
# Lesson 50 · Wireless architectures

*Part VII · Without wires*

| | |
| --- | --- |
| **Time** | About two hours, lab included. The natural break is after section 50.4. |
| **You need** | A notebook and Packet Tracer. |
| **Before this lesson** | [L27 VLANs and access ports](L27_vlan.md#l27), [L28 802.1Q trunks](L28_trunk.md#l28), [L29 Connecting the network edge](L29_bordo_rete.md#l29) (ports for APs, PoE), and [L49 Radio waves and Wi-Fi](L49_wifi_radio.md) (SSID, BSS, ESS, channels). |
| **CCNA v2.0 exam** | 2.2.b: configure the switch ports toward access points, both autonomous (*standalone*) and managed by a controller. Configuring the controller is not an explicit objective of v2.0: we cover the basics because they help you understand everything else. |

**By the end of this lesson, you will be able to:**

1. tell apart **autonomous APs**, **lightweight APs with a controller (WLC)**, and **cloud-managed APs**, with their advantages and limits;
2. explain what the **CAPWAP** tunnel is, which ports it uses (UDP **5246** and **5247**), and how an AP finds its controller;
3. describe **FlexConnect** mode and the other **modes** of Cisco APs;
4. decide whether the switch port toward an AP must be an **access** port or a **trunk**, and configure it;
5. create a **WLAN** on a controller in Packet Tracer and map it to a VLAN.

---

<a id="l50_1"></a>
## 50.1 Today's problem: Wi-Fi for the customers

The site survey in L49 decided **where** the access points go: AP1 in the office, AP2 in the storeroom, AP3 in the waiting room, each with its place in the channel plan. Now Marta asks the questions that matter to her.

> “I want Wi-Fi for the customers in the waiting room, but they must not see the shop software or our PCs. The employees, on the other hand, have to work just as they do with a cable. And when I change the customers' password, every month, I don't want to call someone to go around to three devices.”

So we need two wireless networks: `Rossi-Staff` for the employees and `Rossi-Customers` for the customers, in **VLAN 40 GUEST** (`192.168.10.0/25`), which you prepared in the addressing plan. Three APs, each broadcasting both networks. And a way to manage everything **from a single place**.

The technician shows you three possible approaches, and asks you to explain them to Marta.

<a id="l50_p"></a>
### Take a guess

<a id="p-l50-01"></a>
**Take a guess · P-L50-01** · *prediction*

AP3 broadcasts two SSIDs: `Rossi-Staff` (VLAN 10) and `Rossi-Customers` (VLAN 40). Between AP3 and the switch there is **only one cable**. How do the two kinds of traffic stay separate?

- **A.** They can't: you need two cables, one per SSID.
- **B.** They travel with a tag that gives the VLAN, or wrapped inside a tunnel to a controller.
- **C.** It is enough for the two networks to have different passwords.
- **D.** The switch separates them by looking at the clients' MAC addresses.

<a id="p-l50-02"></a>
**Take a guess · P-L50-02** · *prediction*

With a controller, a customer in the waiting room opens a website. Where does the customer's traffic “come out” onto the wired network, that is, where is it placed in VLAN 40?

- **A.** At the controller, after traveling in a tunnel from AP3.
- **B.** At the switch port that AP3 is connected to.
- **C.** Directly on the Internet, without passing through the garage's network.
- **D.** At the router, without passing through the switch or the controller.

You will find the answers in sections 50.2 and 50.3.

<a id="l50_r"></a>
### What you need to know already

<a id="r-l50-01"></a>
**Quick check · R-L50-01**

What is the difference between an **access** port and a **trunk** port? What is the **native VLAN**?

<details>
<summary>Feedback</summary>

An access port belongs to **one** VLAN and sends frames **without a tag**. A trunk carries **several** VLANs over the same cable, adding to each frame the **802.1Q** tag with the VLAN number; frames in the **native** VLAN travel without a tag. Reread [27.2 in L27](L27_vlan.md#l27_2) and [28.4 in L28](L28_trunk.md#l28_4).

</details>

<a id="r-l50-02"></a>
**Quick check · R-L50-02**

What is an **ESS**, and what connects the APs that form it to each other?

<details>
<summary>Feedback</summary>

Several APs that broadcast **the same SSID**, so that a client can move from one to another (roaming). They are connected by the **wired network**, the distribution system: switches and cables. Reread [49.6 in L49](L49_wifi_radio.md#l49_6).

</details>

<a id="r-l50-03"></a>
**Quick check · R-L50-03**

Where does an access point get its power when it hangs from the ceiling, far from any power outlet?

<details>
<summary>Feedback</summary>

From the **network cable**, with **PoE** (*Power over Ethernet*): the switch port supplies its power. Reread [29.5 in L29](L29_bordo_rete.md#l29_5).

</details>

---

<a id="l50_2"></a>
## 50.2 First approach: autonomous access points

An **autonomous AP** (also called *standalone*) does everything by itself, like the one inside the provider's box: it has its own configuration (SSID, security, channel, power), its own management address, and its own web interface or command line. With three autonomous APs, the technician configures three devices, one by one.

How do clients end up in the right VLAN? Inside the AP there is a table: **SSID → VLAN**. `Rossi-Staff` goes to VLAN 10, `Rossi-Customers` to VLAN 40. The AP acts as a **bridge** between the Wi-Fi and the cable: it takes the client's frame and sends it onto the cable **with the tag** of the VLAN mapped to its SSID. The switch port must therefore be a **trunk**.

Here is the answer to **P-L50-01**: it is **B**. On the cable, the frames of the two SSIDs travel with the **802.1Q** tag of their VLAN (or, as you will soon see, wrapped inside a tunnel to the controller): it is the same kind of trunk you saw in L28. Two cables (**A**) are not needed. The password (**C**) protects access to the Wi-Fi, but does nothing on the cable. And the switch does not separate traffic by MAC address (**D**): what counts for the switch is the VLAN.

If AP1 were autonomous, its port on `SW1-OFFICE` would look like this (in Packet Tracer the ports are called FastEthernet; on the garage's real switch they are Gigabit, and that is a good thing, because a modern AP exceeds 100 Mbit/s):

```
SW1-OFFICE(config)# interface fastEthernet0/7
SW1-OFFICE(config-if)# description AP1 OFFICE (autonomous)
SW1-OFFICE(config-if)# switchport mode trunk
SW1-OFFICE(config-if)# switchport trunk native vlan 99
SW1-OFFICE(config-if)# switchport trunk allowed vlan 10,40,99
SW1-OFFICE(config-if)# spanning-tree portfast trunk
```

- The **native VLAN is 99**, the management VLAN: the AP sends its own management traffic (its address is `192.168.10.229`) **without a tag**, and the switch places it in VLAN 99. On trunks **between switches**, the native VLAN is still 999, with no hosts (L28): here the trunk goes to a device that needs a native VLAN that is really used.
- Only the VLANs that are needed: **10, 40, 99**. The mechanics' VLAN 30, for example, is not there.
- **PortFast** on the trunk too (L31): at the other end there is an AP, not a switch that could create a loop, so there is no need to wait.

If an autonomous AP broadcast **only one** SSID, an **access** port in that SSID's VLAN would be enough, with management in the same VLAN. This is rare in a company and common at home.

**When are autonomous APs a good choice?** With one or two APs, or in an isolated place. With three you already feel the effort: changing the customers' password means doing it three times, exactly the same way; choosing the channels is manual work; and roaming between APs that do not talk to each other is slower. With thirty APs it becomes impossible.

> **Under the hood · Other roles for an autonomous AP.** Many autonomous APs can also work as a **repeater** (it receives the Wi-Fi signal and retransmits it, but this halves the available airtime), as a **bridge** between two buildings (a point-to-point radio link instead of a cable), or as a **workgroup bridge** (it behaves like a Wi-Fi client and connects to the wired network a device that has only an Ethernet port).

<a id="q-l50-01"></a>
**Stop and try · Q-L50-01** · *find the mistake*

An autonomous AP broadcasts two SSIDs, mapped to VLANs 10 and 40; management is in VLAN 99. The port is configured like this:

```
interface fastEthernet0/22
 switchport mode access
 switchport access vlan 99
```

Clients of both SSIDs associate, but none of them gets an IP address. Why?

- **A.** PortFast is missing.
- **B.** PoE is missing.
- **C.** VLAN 99 cannot be used for management.
- **D.** It is an access port: the AP's frames tagged 10 and 40 are not accepted.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** Without PortFast the port takes longer to become active, but then it works.
- **B.** Without PoE the AP would not turn on at all, and the clients would not associate.
- **C.** VLAN 99 is perfectly fine for management.
- **D.** Correct: the AP sends the clients' frames **tagged** with VLANs 10 and 40, and an access port drops them. The DHCP server never receives the requests, so the clients are left without an address (or with a `169.254` one). You need a trunk with native VLAN 99 and VLANs 10, 40, and 99.

</details>

---

<a id="l50_3"></a>
## 50.3 Second approach: lightweight APs and a controller

In the second approach the “brain” moves to a central device, the **wireless controller** (**WLC**, *Wireless LAN Controller*), which you already saw in L08. The APs become **lightweight**: they can handle the radio part, but they get their configuration and the decisions from the controller. The Wi-Fi functions are said to be **split** between the two (*split-MAC*).

<a id="t-l50-01"></a>
**Table 50.1 · T-L50-01** · who does what, with a controller

| On the lightweight AP (things to do right away) | On the controller (things to decide) |
| --- | --- |
| sending and receiving radio waves | configuration of all the APs (SSID, security, VLAN) |
| sending *beacons* (the periodic announcements of the SSIDs) and answering clients that are looking for networks | client authentication and association |
| acknowledgments (ACKs) and retransmissions (L49) | roaming between APs |
| encrypting and decrypting radio frames | automatic choice of channels and power levels (RRM) |
| | placing client traffic in the right VLAN |

### The CAPWAP tunnel

The lightweight AP and the controller talk using **CAPWAP** (*Control And Provisioning of Wireless Access Points*), an IETF standard (RFC 5415). CAPWAP runs over **UDP** (L22) and opens two channels:

- **control**: UDP port **5246**. Configuration, commands, status. After the initial discovery messages, it is always **encrypted** (with DTLS, a version of TLS adapted to UDP);
- **data**: UDP port **5247**. The clients' frames, encapsulated in CAPWAP packets. Encrypting this channel is optional.

What does “tunnel” mean? The frame from the customer in the waiting room reaches AP3 by radio; AP3 puts it **inside** an IP packet, with its own address as the source and the controller's address as the destination, and sends it off. The packet crosses the network like any other, even through routers. The controller opens it, looks at which WLAN it comes from, and places the customer's frame in **VLAN 40**. It is like an envelope inside another envelope (L07): whoever carries it looks only at the outer address.

Here is the answer to **P-L50-02**: it is **A**. With the APs in normal mode, all client traffic travels in the tunnel to the **controller**, which delivers it to the right VLAN. It does not come out at the AP's switch port (**B**): only the tunnel passes through there. It does not go straight to the Internet (**C**), and it does not skip the switch and the controller to reach the router (**D**): after the controller, VLAN 40 traffic goes to its gateway as usual.

<a id="f-l50-01"></a>
**Figure 50.1**

![A phone in the waiting room sends data to AP3. AP3 wraps the data inside a CAPWAP packet addressed to the controller, which travels in the management VLAN. The controller opens the packet and delivers the frame to VLAN 40, on the trunk toward the switch and the router.](../figure/L50/F-L50-01.svg)

The CAPWAP tunnel: the client's frame travels inside a UDP packet from AP3 to the controller, which places it in VLAN 40.

### How an AP finds its controller

A lightweight AP that has just been turned on knows nothing. First it gets an IP address (through DHCP, or entered by the technician), then it looks for a controller in one of these ways:

1. it sends a discovery message as a **broadcast** on its local network: this works if the controller is in the **same VLAN**;
2. it reads the controller's address in a **DHCP option** (number **43**) received along with its own address;
3. it asks **DNS** for the name `CISCO-CAPWAP-CONTROLLER` in its own domain;
4. it uses a controller that it remembers from an earlier time, or one entered by hand by the technician.

Then it **joins** the controller, downloads its configuration and a software update if there is one, and starts broadcasting the SSIDs.

> **Under the hood · Option 43 on the router.** If the APs got their addresses from the DHCP server on `R1-GARAGE` (L43), you could add the line `option 43 hex f104.c0a8.0ae8` to the pool. Read it like this: `f1` is the type (list of controllers), `04` is the length (4 bytes, one IPv4 address), and `c0a8.0ae8` is `192.168.10.232` in hexadecimal (c0 = 192, a8 = 168, 0a = 10, e8 = 232; L05). With two controllers, the length becomes `08` and two addresses follow.

<a id="q-l50-02"></a>
**Stop and try · Q-L50-02** · *multiple choice (more than one correct answer)*

Which statements about CAPWAP are correct? Select all the correct answers.

- **A.** It uses UDP port 5246 for control and 5247 for data.
- **B.** It uses TCP, because the APs' configuration must arrive complete.
- **C.** The control channel is encrypted.
- **D.** It works only if the AP and the controller are in the same VLAN.
- **E.** It carries the clients' frames from the AP to the controller, encapsulated in IP packets.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct.
- **B.** CAPWAP uses **UDP**; the protocol itself takes care of the reliability of control messages.
- **C.** Correct: control traffic is protected by DTLS.
- **D.** CAPWAP runs over IP and passes through routers: the controller can be on another network, even in another city. The same VLAN is needed only for discovery by broadcast.
- **E.** Correct.

</details>

---

<a id="l50_4"></a>
## 50.4 FlexConnect and the controller in the cloud

### FlexConnect: when the controller is far away

Imagine that one day Marta also wants an AP at the body shop, the second site (L37), with the controller at the garage. In normal mode, every frame from a body shop employee would travel all the way to the garage in the tunnel, and then come back to reach the body shop's printer, two meters from the AP. And if the link between the sites went down, the body shop's Wi-Fi would stop.

**FlexConnect** mode solves both problems. Control stays with the controller, in the CAPWAP tunnel; but the clients' **data** can **come out directly at the AP** onto the local network (*local switching*), in the right VLAN, with the 802.1Q tag. If the connection to the controller goes down, the clients already connected keep working, and with some configurations new ones can join too.

What this means for the switch: with FlexConnect and local switching, the port toward the AP is a **trunk** again, as with autonomous APs, with the AP's management VLAN as the native VLAN.

### The controller in the cloud

In the third approach, the controller is not a device at the garage but a service on the Internet: **cloud-managed** APs (for example, the Cisco Meraki family) connect by themselves to a web portal, where you configure and monitor everything, even from your phone. Usually only the **management** goes to the cloud; the clients' **data** stays on the local network and comes out at the AP, so here too the switch port is usually a **trunk**. You pay for a license that must be renewed periodically; in return, there is no controller to buy, update, and keep running. If the Internet connection goes down, the Wi-Fi keeps working, but you cannot change the settings.

<a id="t-l50-02"></a>
**Table 50.2 · T-L50-02** · the architectures compared

| | Autonomous APs | Controller, normal mode (*local*) | Controller, FlexConnect | Cloud-managed |
| --- | --- | --- | --- | --- |
| Where you configure | on each AP | on the controller | on the controller | on the web portal |
| Where client data comes out | at the AP | **at the controller** | at the AP | at the AP |
| Switch port toward the AP | trunk (several SSIDs) | **access**, AP management VLAN | trunk | usually trunk |
| Port toward the controller | — | trunk | trunk | — |
| Suited to | 1–2 APs | one site, many APs | remote sites with a central controller | several sites, few technical staff |

> **In the real world · The controller inside an AP.** For small sites there are also controllers **built into** an access point: one of the APs also acts as the controller for the others (Cisco called them *Embedded Wireless Controller* and offered them only on some AP models; it stopped selling them at the end of 2024, but you may still find some in use). In that case the APs work much as they do in FlexConnect, and the ports are trunks. Current Cisco controllers belong to the **Catalyst 9800** family, running IOS XE, in hardware, virtual, or cloud versions; the previous family, running the AireOS system (such as the WLC-2504 in Packet Tracer), is no longer sold, but you will still find many of them installed.

**The decision.** You explain the three approaches to Marta. She chooses the **controller**: everything is configured in one place, the customers' password is changed once, channels and power levels adjust by themselves, and the employees will be able to use the centralized authentication you will see in L51. The technician installs a small Cisco controller, `WLC-GARAGE`, with management address **`192.168.10.232`** in VLAN 99; the APs have the static addresses **`.229`** (AP1), **`.230`** (AP2), and **`.231`** (AP3), also in VLAN 99. The APs work in normal mode (*local*). Once the new networks are running, the temporary access point in the office, which puts all the tablets in VLAN 20 (L49), will be retired.

> **Watch out · A VLAN separates, but the router connects.** Putting the customers in VLAN 40 is not enough to hide the shop server: `R1-GARAGE` passes packets from one VLAN to another (L36), and a customer could reach `192.168.10.170` through the gateway. You need a **filter** on the router. The technician sets up a temporary one right away, before opening the network to customers; you will learn to write one yourself in L55 and L56.

<a id="q-l50-03"></a>
**Stop and try · Q-L50-03** · *single choice*

At the garage, the APs and the controller are all in VLAN 99. Which method of finding the controller works without any special configuration?

- **A.** Discovery by broadcast on the local network.
- **B.** DHCP option 43.
- **C.** The name `CISCO-CAPWAP-CONTROLLER` in DNS.
- **D.** None: without DHCP, a lightweight AP cannot find the controller.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the APs and the controller are in the same VLAN, so the broadcast gets there.
- **B.** Option 43 works, but it has to be configured on the DHCP server; and the garage's APs have static addresses.
- **C.** The DNS name has to be created specially.
- **D.** The address can be entered by hand, and the broadcast works all the same.

</details>

> **Break.** If you need one, stop here. When you come back, answer out loud: with a controller in normal mode, is the AP's port access or trunk? And with FlexConnect?

---

<a id="l50_5"></a>
## 50.5 The modes of Cisco APs

A lightweight AP is not only for connecting clients. From the controller you can assign it a **mode** (*AP mode*), that is, a job.

<a id="t-l50-03"></a>
**Table 50.3 · T-L50-03** · the main modes

| Mode | Serves clients? | What it does |
| --- | --- | --- |
| **Local** | yes | the normal mode: all traffic goes through the tunnel to the controller; now and then it listens to the other channels for a moment, to help the controller choose channels and power levels |
| **FlexConnect** | yes | like local, but it can let client data out directly at the AP and keep working if it loses the controller |
| **Monitor** | no | only listens, on all channels: it looks for rogue APs and attacks, and helps locate devices |
| **Sniffer** | no | captures all the frames on one channel and sends them to a PC running an analysis program (such as Wireshark) |
| **Rogue detector** | no | turns its radio off and listens on the **cable**: it looks on the wired network for devices connected to unauthorized (*rogue*) APs |
| **SE-Connect** | no | spectrum analyzer: it also sees interference that is **not Wi-Fi**, such as the microwave oven from L49 |
| **Bridge** (and Flex+Bridge) | yes | radio links between APs (*mesh* networks), for example to cover a yard that the cable does not reach |

> **Note.** This is the full list for AireOS controllers, and many books give it in this form. On the Catalyst 9800 the modes depend on the version and the AP model: *rogue detector* and *SE-Connect* may be missing. Check the guide for your controller.

> **On the exam.** Remember that **local** and **FlexConnect** serve clients, while the special-purpose modes do not, and remember the key difference between the two: in local mode the data goes through the controller, in FlexConnect it can come out at the AP.

<a id="q-l50-04"></a>
**Stop and try · Q-L50-04** · *matching*

Match each need to a mode.

| Need | Mode |
| --- | --- |
| 1. Find out what disturbs the Wi-Fi at noon, even if it is not Wi-Fi | a. FlexConnect |
| 2. An AP at the body shop that must work even if the link to the garage goes down | b. Sniffer |
| 3. Capture the frames on channel 6 to study them with Wireshark | c. SE-Connect |
| 4. Serve the office clients, with all traffic going to the controller | d. Local |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–b, 4–d.**

</details>

---

<a id="l50_6"></a>
## 50.6 The switch ports toward the APs and the controller

Now it is your turn: the technician hands you the keyboard. The garage's APs work in **local** mode: all client traffic goes through the tunnel, and each AP's port carries **only** the AP management VLAN. The controller, on the other hand, must deliver client traffic to **several** VLANs: its port is a **trunk**.

<a id="es-l50-01"></a>
**Worked example · ES-L50-01** · the garage's ports

Connections (Packet Tracer port numbers): AP1 on `SW1-OFFICE` Fa0/7 and AP3 on Fa0/8, the two ports that the technician had prepared and left shut down in L29; `WLC-GARAGE` on `SW1-OFFICE` Fa0/21, parked until now; AP2 on `SW2-STOREROOM` Fa0/21, also parked until now. The APs are powered through PoE (L29).

**1. The controller: trunk.**

```
SW1-OFFICE(config)# interface fastEthernet0/21
SW1-OFFICE(config-if)# description WLC-GARAGE
SW1-OFFICE(config-if)# switchport mode trunk
SW1-OFFICE(config-if)# switchport trunk native vlan 99
SW1-OFFICE(config-if)# switchport trunk allowed vlan 10,20,30,40,99
SW1-OFFICE(config-if)# spanning-tree portfast trunk
SW1-OFFICE(config-if)# no shutdown
```

VLANs 10, 20, and 30 are for `Rossi-Staff` (L51 will decide which VLAN, depending on the user), VLAN 40 is for `Rossi-Customers`, and VLAN 99 is for managing the controller, which sends its own traffic without a tag. This is an exception to the rule from L28, where the native VLAN of the trunks is the empty VLAN 999: here the controller sends untagged frames, so the native VLAN must be the controller's own VLAN. Alternatively, you can configure the controller to tag its management traffic too.

**2. The APs: access in VLAN 99.**

```
SW1-OFFICE(config)# interface range fastEthernet0/7 - 8
SW1-OFFICE(config-if-range)# switchport mode access
SW1-OFFICE(config-if-range)# switchport access vlan 99
SW1-OFFICE(config-if-range)# spanning-tree portfast
SW1-OFFICE(config-if-range)# no shutdown
SW1-OFFICE(config-if-range)# exit
SW1-OFFICE(config)# interface fastEthernet0/7
SW1-OFFICE(config-if)# description AP1 OFFICE
SW1-OFFICE(config-if)# interface fastEthernet0/8
SW1-OFFICE(config-if)# description AP3 WAITING ROOM
```

The mode and the VLAN were already right from L29: entering them again does no harm, and this way you see the complete configuration. The line that matters is `no shutdown`.

On `SW2-STOREROOM`, use the same configuration for Fa0/21 (AP2). VLAN 99 reaches SW2 through the port channel between the two switches (L32).

**3. The check.**

```
SW1-OFFICE# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
…
Fa0/7     AP1 OFFICE         connected    99         a-full  a-100 10/100BaseTX
Fa0/8     AP3 WAITING ROOM   connected    99         a-full  a-100 10/100BaseTX
…
Fa0/21    WLC-GARAGE         connected    trunk      a-full  a-100 10/100BaseTX
…

SW1-OFFICE# show interfaces trunk
Port        Mode             Encapsulation  Status        Native vlan
Fa0/21      on               802.1q         trunking      99
…
Port        Vlans allowed on trunk
Fa0/21      10,20,30,40,99
…
```

And on the controller (IOS XE), here are the columns of `show ap summary` that interest us; the real output has others, which change with the version:

```
WLC-GARAGE# show ap summary
Number of APs: 3

AP Name    AP Model      …   IP Address        State
-------------------------------------------------------
AP1        …             …   192.168.10.229    Registered
AP2        …             …   192.168.10.230    Registered
AP3        …             …   192.168.10.231    Registered
```

**The reasoning in brief:** in local mode the AP carries a single VLAN, its own (for the tunnel), so its port is an **access** port; the controller delivers clients to several VLANs, so its port is a **trunk**. With autonomous, FlexConnect, or cloud-managed APs, it is the APs that deliver clients to the VLANs: in that case the AP's port is a **trunk**.

> **Common mistake · Configuring all AP ports the same way “because they are APs”.** The right port depends on **where client data comes out**, not on the type of device. A FlexConnect AP on an access port joins the controller (the management VLAN is there), but its clients do not find their VLAN and are left without an address: you will see this symptom again in L52.

> **In the real world · More than one cable to the controller.** Controllers have several ports, and they are often connected with two or four cables bundled into an **EtherChannel** (L32), for bandwidth and redundancy. Watch the details: the old AireOS controllers do not support **LACP** and need a static channel (`channel-group … mode on`) on the switch; the Catalyst 9800 supports LACP. Always read the guide for your model.

<a id="cg-l50-01"></a>
**Guided case · CG-L50-01** · the AP at the body shop

A working assumption (Marta has not decided on it yet): an AP4 at the body shop, connected to `R-BODYSHOP` through a small switch, in **FlexConnect** with local switching. The body shop has only one network, `192.168.10.128/27`; the AP's management address is on that same network. Fill in the blanks.

1. Client data comes out **____** (at the AP / at the controller in the garage).
2. If the body shop has a single VLAN and a single SSID, the switch port toward AP4 can be set to **____**, in the body shop's VLAN.
3. If an SSID for the body shop's customers is added in the future, in a separate VLAN, the port must be set to **____**, with native VLAN = the AP's **____** VLAN.
4. The CAPWAP control tunnel between AP4 and `WLC-GARAGE` uses UDP port **____** and crosses the **____** link between the sites.

<details>
<summary>Feedback</summary>

1. **At the AP**: that is the whole point of FlexConnect local switching.
2. **Access**: a single VLAN, which carries both the AP's management traffic and the clients.
3. **Trunk**, with native VLAN = the AP's **management** VLAN.
4. UDP **5246**, over the **point-to-point** link between `R1-GARAGE` and `R-BODYSHOP` (L37): CAPWAP runs over IP and passes through routers.

</details>

<a id="ct-l50-01"></a>
**Your turn · CT-L50-01** · the campground

A campground (an invented case) has a controller in the main office and twelve lightweight APs. The VLANs are: 60 AP management, 61 staff, 62 campers; the two SSIDs correspond to VLANs 61 and 62.

1. Ten APs are in the main building, in **local** mode. Write the configuration of one of their ports.
2. Two APs are at the lake, behind a slow radio link. The lake kiosk has its own Internet access and the same VLANs, and it must work even if the link to the main office goes down. Which mode do you choose, and what does the port become?
3. Which VLANs must the trunk toward the controller allow?

<details>
<summary>Solution</summary>

1. An access port in the AP management VLAN:

```
switchport mode access
switchport access vlan 60
spanning-tree portfast
```

2. **FlexConnect** with local switching: the data comes out at the lake, without crossing the slow link, and clients that are already connected keep working if the controller does not respond. The port becomes a trunk:

```
switchport mode trunk
switchport trunk native vlan 60
switchport trunk allowed vlan 60,61,62
spanning-tree portfast trunk
```

3. **60, 61, and 62**: management, plus the two VLANs where the controller delivers the clients of the APs in local mode.

Common mistake: making the ports of the ten local-mode APs trunks too, “just to be safe”. It would work, but it would carry the client VLANs on cables that do not need them.

</details>

---

<a id="l50_7"></a>
## 50.7 Lab: a WLAN on the controller

<a id="a-l50-01"></a>
**Activity · A-L50-01** · `Rossi-Customers` on a WLC in Packet Tracer

Build the starting network and save it as `L50_wireless.pkt`. It contains: `R1-GARAGE` (ISR4331) with subinterfaces `.40` (`192.168.10.1/25`) and `.99` (`192.168.10.225/28`) and the DHCP pool for VLAN 40 (L43); `SW1-OFFICE` (2960) with VLANs 40 and 99 and the trunk toward the router on Fa0/24; a **WLC-2504** that has already been initialized, `WLC-GARAGE`, with management interface `192.168.10.232/28`, gateway `.225`, user `admin`, and sample password `Example-Only-Lab-1` (for the lab only: on a real device it must be changed); a **3702i** lightweight AP (AP1), not connected yet; `PC-ADMIN` (`192.168.10.235/28`, gateway `.225`) on port Fa0/1 in VLAN 99; a laptop. In Packet Tracer you configure the controller **from the web interface**, not from the command line.

> **Why FlexConnect here.** The real garage works in *local* mode: client data goes through the tunnel and the AP's port is an access port (50.6). In its Packet Tracer activities, however, Cisco uses FlexConnect, so in the lab you follow the approach from [50.4](#l50_4): the data comes out **at the AP**, and its port becomes a **trunk**. The controller is the same: in those activities, two extra checkboxes in the WLAN are enough. On a real controller they are not enough: you must also put the AP in **FlexConnect** mode (*AP Mode*), enable VLANs on it (*VLAN Support*), specify the native VLAN, and check the VLAN of each WLAN. If the AP stays in *local*, the data still goes through the controller, even with the boxes checked. The lab's sequence follows those activities, but it has not yet been run with this topology: if a menu has a different name, look for the item with the same meaning.

1. **The ports.** On `SW1-OFFICE`, both Fa0/21 (toward the controller) and Fa0/7 (toward AP1) are trunks, with native VLAN 99:

   ```
   SW1-OFFICE(config)# interface fastEthernet0/7
   SW1-OFFICE(config-if)# switchport mode trunk
   SW1-OFFICE(config-if)# switchport trunk native vlan 99
   SW1-OFFICE(config-if)# switchport trunk allowed vlan 40,99
   SW1-OFFICE(config-if)# spanning-tree portfast trunk
   SW1-OFFICE(config-if)# no shutdown
   ```

   Enter the same lines on Fa0/21. With straight-through cables, connect the controller (port Gig1) to Fa0/21 and AP1 to Fa0/7. If the AP does not turn on, connect its *power adapter* in the *Physical* tab: the 2960s in Packet Tracer do not provide PoE. Wait for the links to turn green.
2. **The interface for VLAN 40.** From `PC-ADMIN`, *Desktop → Web Browser*, open `https://192.168.10.232` (with the **s**) and log in. *CONTROLLER → Interfaces → New*: name `guest`, VLAN Id `40`. On the next page: port `1`, address `192.168.10.2`, mask `255.255.255.128`, gateway `192.168.10.1`, primary DHCP server `192.168.10.1`. *Apply*. This is the **dynamic interface**: the controller's “foot” in VLAN 40, to which you will map the WLAN.
3. **Addresses for the APs.** In Packet Tracer, lightweight APs get their address through DHCP: the controller itself will provide it. There are two steps. First, in *CONTROLLER → Interfaces*, open `management` and enter **`192.168.10.232`**, that is, the controller, as the primary DHCP server; *Apply*. Then *CONTROLLER → Internal DHCP Server → DHCP Scope → New*: name `ap-mgmt`; on the scope's page: start `192.168.10.229`, end `192.168.10.231`, network `192.168.10.224`, mask `255.255.255.240`, default router `192.168.10.225`, status *Enabled*. *Apply*, then *Save Configuration* at the top right.
4. **The WLAN.** *WLANs → Create New → Go*: profile `Rossi-Customers`, SSID `Rossi-Customers`, ID `2`. *Apply*. In the *General* tab: status *Enabled*, *Interface/Interface Group(G)* `guest`. In the *Security → Layer 2* tab: *WPA+WPA2*, check *WPA2 Policy* and *AES* encryption, *Authentication Key Management*: **PSK**, ASCII format, sample key `Customers-Example-2026`. In the *Advanced* tab, *FlexConnect* section, check **FlexConnect Local Switching** and **FlexConnect Local Auth**. *Apply*, then *Save Configuration*.
5. **The AP joins.** Use *Fast Forward Time*. In *WIRELESS → All APs* the AP should appear, with an address between `.229` and `.231`.
6. **The client.** On the laptop, in the *Physical* tab, turn it off, replace the network card with the **WPC300N**, and turn it back on. In *Desktop → PC Wireless → Connect* choose `Rossi-Customers`, *Connect*, and enter the key. Then *Desktop → IP Configuration* set to DHCP, and `ping 192.168.10.1` from the *Command Prompt*.
7. **Optional: the comparison with local mode.** On a **copy** of the file, uncheck the two FlexConnect boxes, set Fa0/7 back to access in VLAN 99 as in ES-L50-01, and turn the AP off and on again. Before you start, predict what would happen with real devices.

<details>
<summary>What to expect</summary>

- In step 1, `show interfaces trunk` shows Fa0/7 and Fa0/21 as *trunking* with native VLAN 99 (and Fa0/24 toward the router).
- In step 5 the AP appears as registered, usually with `192.168.10.229` (the first free address in the scope). It may take several simulated seconds: the AP gets its address, looks for the controller with a broadcast in VLAN 99, and joins.
- In step 6 the laptop associates and receives an address in VLAN 40, usually `192.168.10.10` (the first in the pool from L43), gateway `192.168.10.1`. The ping to the gateway succeeds.
- In *Simulation* mode, with the filter set to CAPWAP, look for the packets between `.229` and `.232`: that is the **control** traffic. The laptop's ping takes a different path: it leaves from the AP's port with tag 40 and goes to the router without passing through the controller.
- In step 7, on real devices the laptop would have the same address and be on the same network: only the path of the data would change, going through the tunnel to the controller. In the simulator the result may be different: if the laptop associates but is stuck with a `169.254` address, recheck the AP's port (access, VLAN 99), the controller's trunk, and the `guest` interface. If they are all right, the cause may be the simulator: do not change a correct configuration because of it.

**If the laptop is stuck with a `169.254` address in step 6**, check in this order: VLAN 40 allowed on the **AP's** trunk and on the router's trunk; the two FlexConnect boxes, followed by *Apply*; the `guest` interface selected in the WLAN.

**If the AP does not join**, check that it has an address (primary DHCP server of `management`, scope *Enabled*) and that the native VLAN is 99 on both ports.

</details>

<a id="a-l50-02"></a>
**Activity · A-L50-02** · a variation without instructions

Starting from the result of A-L50-01 (steps 1–6):

1. add AP3 on Fa0/8, with the right configuration for **this** lab, and check that it joins the controller **without** touching the WLAN;
2. then break the native VLAN on Fa0/8: set it to 1 and turn AP3 off and on again. Predict what happens, check, and put it right;
3. on paper: which mistake would cause the same symptom in the real garage, where the APs work in local mode?

<details>
<summary>What to expect</summary>

1. Fa0/8 is a trunk with native VLAN 99 and VLANs 40 and 99, like Fa0/7. AP3 gets another address from the scope and joins; it broadcasts `Rossi-Customers` right away, because the WLAN is configured on the controller, not on the AP. This is the advantage of a controller: one more AP does not cost you one more configuration.
2. AP3 sends **untagged** frames when it asks for its address and looks for the controller. With native VLAN 1, those frames do not end up in VLAN 99: the controller's DHCP server does not hear them, and the broadcast does not reach the controller. AP3 is left **without an address** and does not join. No client will be able to use it.
3. An access port in the wrong VLAN, for example 1 instead of 99. The command is different, but the cause is the same: a good answer links the symptom to the **AP management VLAN**.

</details>

---

<a id="l50_8"></a>
## 50.8 Explain it in your own words

<a id="e-l50-01"></a>
**Explain it in your own words · E-L50-01** · *open answer*

Marta looks at the configuration and asks: “Why is the controller's port different from the access points' ports?”. Answer her in 5–7 lines. Use the words tunnel, VLAN, and controller.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the APs send all client traffic to the **controller** inside a **tunnel**;
- explains that only one **VLAN**, the management VLAN, therefore passes through the AP's port;
- explains that the controller must deliver clients to several VLANs (employees and customers), so its port carries them all;
- optional: says that with a different architecture the AP ports would be trunks.

**Example:** “The access points are like post office counters: they take the envelopes from customers and employees, close each one inside another envelope, and send them all to the controller, which is the sorting office. So the access point's cable carries only one network, the one for the network devices, VLAN 99. It is the controller that opens the envelopes and puts the customers' mail on the customers' network and the employees' mail on the employees' network: that is why its cable must carry all the networks together, and it is a trunk.”

</details>

---

<a id="l50_r2"></a>
## Summary

- **Autonomous AP:** configured one by one; it maps SSID → VLAN and sends tagged frames: **trunk** port (native VLAN = the AP's management VLAN, only the VLANs needed, PortFast trunk). A good choice with only a few APs.
- **Lightweight AP + controller (WLC):** split functions (*split-MAC*): radio, beacons, ACKs, and encryption on the AP; configuration, authentication, roaming, RRM, and VLANs on the controller.
- **CAPWAP** (RFC 5415): UDP **5246** for control (encrypted with DTLS) and **5247** for data; it passes through routers. The AP finds the controller by local broadcast, **DHCP option 43**, DNS `CISCO-CAPWAP-CONTROLLER`, or a known address.
- In **local** mode, client data comes out **at the controller**: the AP's port is **access**, in the management VLAN; the controller's port is a **trunk**.
- **FlexConnect:** data can come out at the AP, and the AP survives the loss of the controller: **trunk** port. **Cloud** (e.g., Meraki): management over the Internet, local data, periodic license.
- **Modes:** local and FlexConnect serve clients; monitor, sniffer, rogue detector, and SE-Connect are special-purpose modes; bridge is for radio links between APs.
- The garage: `WLC-GARAGE` `192.168.10.232`, AP1–AP3 `.229`–`.231` in VLAN 99, in local mode; controller on `SW1-OFFICE` Fa0/21 (trunk 10, 20, 30, 40, 99, native 99); APs on access ports in VLAN 99 (Fa0/7 and Fa0/8 on SW1, Fa0/21 on SW2).

---

<a id="l50_v"></a>
## 50.9 Lesson quiz

Twelve questions; the last four review L49, L28, and L22. Write down how sure you are, then check your answers in section 50.10.

<a id="v-l50-01"></a>
### V-L50-01 · single choice

A lightweight AP works in local mode. Which switch port configuration is the most suitable?

- **A.** Trunk port with all the client VLANs.
- **B.** Access port in the AP management VLAN.
- **C.** Access port in the customers' VLAN.
- **D.** Port shut down: the AP communicates only by radio.

<a id="v-l50-02"></a>
### V-L50-02 · single choice

Which ports does CAPWAP use?

- **A.** TCP 5246 and 5247
- **B.** UDP 1812 and 1813
- **C.** UDP 5246 and 5247
- **D.** UDP 67 and 68

<a id="v-l50-03"></a>
### V-L50-03 · true or false, with reasons

“With CAPWAP, the access points and the controller must be in the same VLAN.”

<a id="v-l50-04"></a>
### V-L50-04 · multiple choice (more than one correct answer)

In a controller-based architecture, which functions stay on the lightweight AP? Select all the correct answers.

- **A.** Sending beacons.
- **B.** Deciding the channels of all the APs.
- **C.** Sending ACKs for the frames received.
- **D.** Authenticating clients.
- **E.** Encrypting and decrypting radio frames.

<a id="v-l50-05"></a>
### V-L50-05 · find the mistake

An AP in FlexConnect with local switching serves the SSIDs of VLANs 10 and 40; its management is in VLAN 99. The switch port:

```
interface fastEthernet0/12
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,99
```

It works for the employees, but not for the customers. What is the mistake, and how do you correct it?

<a id="v-l50-06"></a>
### V-L50-06 · matching

Match each architecture to its description.

| Architecture | Description |
| --- | --- |
| 1. Autonomous APs | a. You configure it from a web portal on the Internet; the data stays local |
| 2. Controller, local mode | b. Each AP has its own configuration |
| 3. Cloud-managed | c. Client data comes out at the controller |

<a id="v-l50-07"></a>
### V-L50-07 · scenario

A company has 40 APs in three buildings and only one technician. It wants to change the guest Wi-Fi password every week and have the channels chosen automatically. What do you advise against, and what do you suggest? Give your reasons in three lines.

<a id="v-l50-08"></a>
### V-L50-08 · open answer

What does an AP in **monitor** mode do, and why is it not a good idea to put all the APs in that mode?

<a id="v-l50-09"></a>
### V-L50-09 · review L49 · single choice

Three lightweight APs in the same ESS can hear each other at 2.4 GHz. Which channel plan should the controller choose?

- **A.** 1, 1, 1
- **B.** 1, 3, 5
- **C.** 1, 6, 11
- **D.** 2, 7, 14

<a id="v-l50-10"></a>
### V-L50-10 · review L49 · single choice

A client associates with AP3 on `Rossi-Customers` and sees a BSSID. What does that BSSID identify?

- **A.** The `Rossi-Customers` network on all three APs.
- **B.** VLAN 40.
- **C.** The controller.
- **D.** AP3's radio for that SSID.

<a id="v-l50-11"></a>
### V-L50-11 · review L28 · single choice

On the trunk toward the controller, the native VLAN is 99. The controller sends a frame **without a tag**. In which VLAN does the switch place it?

- **A.** In VLAN 1, always.
- **B.** In VLAN 99.
- **C.** It drops it: on a trunk every frame must have a tag.
- **D.** In VLAN 40.

<a id="v-l50-12"></a>
### V-L50-12 · review L22 · single choice

CAPWAP uses UDP. What does this mean for a client's data packet that is lost in the network between the AP and the controller?

- **A.** CAPWAP does not retransmit it: if needed, the client's protocol inside the tunnel, such as TCP, takes care of it.
- **B.** UDP retransmits it automatically.
- **C.** The controller closes the tunnel and reopens it.
- **D.** The client loses its association.

---

<a id="l50_s"></a>
## 50.10 Explained solutions

<a id="s-v-l50-01"></a>
### Solution V-L50-01

**Correct answer: B.**

- **A.** A trunk would work if the native VLAN were the management VLAN, but it would carry unnecessary VLANs: in local mode, client traffic reaches the controller in the tunnel.
- **B.** Correct: only the tunnel passes over the cable, in the AP management VLAN.
- **C.** The AP must reach the controller: its port belongs in the VLAN where the AP has its management address.
- **D.** A lightweight AP needs the cable for the tunnel and, often, for PoE.

Reread [50.6](#l50_6).

<a id="s-v-l50-02"></a>
### Solution V-L50-02

**Correct answer: C.**

- **A.** CAPWAP does not use TCP.
- **B.** 1812 and 1813 are the RADIUS ports, which you will see in L51.
- **C.** Correct: 5246 control, 5247 data.
- **D.** 67 and 68 are the DHCP ports (L22).

Reread [50.3](#l50_3).

<a id="s-v-l50-03"></a>
### Solution V-L50-03

**False.** CAPWAP runs over **IP** (UDP) and passes through routers: the controller can be on another network or at another site. The same VLAN is needed only if the AP looks for the controller with a **broadcast**; otherwise, you use DHCP option 43, DNS, or a known address. Reread [50.3](#l50_3).

<a id="s-v-l50-04"></a>
### Solution V-L50-04

**Correct answers: A, C, E.**

- **A.** Correct: beacons go out every fraction of a second, and the AP sends them.
- **B.** Choosing the channels is the controller's job (RRM), because it sees all the APs.
- **C.** Correct: the ACK must go out immediately and cannot wait for the controller.
- **D.** The controller handles authentication.
- **E.** Correct.

Reread [50.3](#l50_3).

<a id="s-v-l50-05"></a>
### Solution V-L50-05

VLAN **40 is not allowed** on the trunk: the customers' frames, which the AP sends tagged 40, are dropped. Correction: `switchport trunk allowed vlan add 40` (or enter the whole list again as `10,40,99`). Be careful not to type `allowed vlan 40` alone: it would replace the list and remove 10 and 99. Reread [50.4](#l50_4) and [28.5 in L28](L28_trunk.md#l28_5).

<a id="s-v-l50-06"></a>
### Solution V-L50-06

**1–b, 2–c, 3–a.** Reread [T-L50-02 in 50.4](#l50_4).

<a id="s-v-l50-07"></a>
### Solution V-L50-07

I advise against **autonomous APs**: 40 configurations to change every week, channels chosen by hand, slower roaming. I suggest a **centralized** architecture: a **controller** (on site or virtual) or **cloud** management. In both cases the password is changed once, and channels and power levels adjust automatically. The choice between the two depends on costs (periodic licenses or purchase), staff, and the links between the buildings. Reread [50.4](#l50_4).

<a id="s-v-l50-08"></a>
### Solution V-L50-08

In **monitor** mode the AP **does not serve clients**: it listens to all channels to detect rogue APs, attacks, and interference, and it helps locate devices. It is not a good idea to use it for all of them, because those APs would not provide coverage: you put a few **extra** APs in monitor mode, in addition to the ones that serve clients. Reread [50.5](#l50_5).

<a id="s-v-l50-09"></a>
### Solution V-L50-09

**Correct answer: C.**

- **A.** Three APs on the same channel share the airtime.
- **B.** 1, 3, and 5 overlap: adjacent-channel interference.
- **C.** Correct.
- **D.** Channel 14 does not exist in Europe (only in Japan, for 802.11b), and channel 2 overlaps with the neighbors' channel 1.

Reread [49.5 in L49](L49_wifi_radio.md#l49_5).

<a id="s-v-l50-10"></a>
### Solution V-L50-10

**Correct answer: D.**

- **A.** The network across several APs is the **ESS**, identified by the SSID.
- **B.** The VLAN is a concept of the wired network; the client does not see it.
- **C.** The controller has no BSSID: it does not transmit radio waves.
- **D.** Correct: each radio has its own BSSID for each SSID.

Reread [49.6 in L49](L49_wifi_radio.md#l49_6).

<a id="s-v-l50-11"></a>
### Solution V-L50-11

**Correct answer: B.**

- **A.** VLAN 1 is the native VLAN only until you change it.
- **B.** Correct: untagged frames on a trunk go into the **native** VLAN, here 99. This is how the controller's management traffic reaches VLAN 99.
- **C.** Traveling without a tag is exactly what native VLAN frames do.
- **D.** VLAN 40 travels with tag 40.

Reread [28.4 in L28](L28_trunk.md#l28_4).

<a id="s-v-l50-12"></a>
### Solution V-L50-12

**Correct answer: A.**

- **A.** Correct: the tunnel does not repair losses; if the client was using TCP, TCP will retransmit between the two ends of the connection, as if the tunnel were not there.
- **B.** UDP does not retransmit anything.
- **C.** A single loss does not close the tunnel.
- **D.** The radio association does not depend on one packet lost on the cable.

Reread [22.3 in L22](L22_tcp_udp.md#l22_3).

---

<a id="l50_k"></a>
## 50.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L50-01 | Port toward an autonomous AP with several SSIDs? | Trunk, native VLAN = the AP's management VLAN, only the VLANs needed |
| K-L50-02 | Port toward a lightweight AP in local mode? | Access, in the AP management VLAN |
| K-L50-03 | Port toward the controller? | Trunk with all the client VLANs and the management VLAN |
| K-L50-04 | CAPWAP ports? | UDP 5246 control (encrypted with DTLS), UDP 5247 data |
| K-L50-05 | How does a lightweight AP find the controller? | Local broadcast, DHCP option 43, DNS CISCO-CAPWAP-CONTROLLER, known address |
| K-L50-06 | What stays on the lightweight AP? | Radio, beacons, ACKs and retransmissions, encryption |
| K-L50-07 | What changes with FlexConnect? | Data can come out at the AP; the AP keeps working if it loses the controller; trunk port |
| K-L50-08 | Cloud-managed APs? | Management on an Internet portal, local data, periodic license |
| K-L50-09 | Modes that do not serve clients? | Monitor, sniffer, rogue detector, SE-Connect |
| K-L50-10 | What is a dynamic interface on the WLC? | The controller's interface in a client VLAN, to which a WLAN is mapped |

---

<a id="l50_f"></a>
## Lesson sources

- P. Calhoun, M. Montemurro, D. Stanley (eds.), *Control And Provisioning of Wireless Access Points (CAPWAP) Protocol Specification*, RFC 5415, 2009; RFC 5416 (CAPWAP for IEEE 802.11).
- Cisco, *Cisco Catalyst 9800 Series Wireless Controller Software Configuration Guide*, IOS XE 17.12, and *Command Reference* (AP modes, FlexConnect, `show ap summary`) (the columns of `show ap summary` change between versions).
- Cisco, *Cisco Wireless Controller Configuration Guide* for AireOS 8.10 (dynamic interfaces, static LAG without LACP, controller discovery, DHCP option 43). Same guide, chapter *FlexConnect* (AP mode, VLANs, and local switching), https://www.cisco.com/c/en/us/td/docs/wireless/controller/8-10/config-guide/b_cg810/flexconnect.html.
- Cisco, end-of-sale notice for the *Embedded Wireless Controller* on access points (end of sale November 29, 2024), https://www.cisco.com/c/en/us/products/collateral/wireless/embedded-wireless-controller-catalyst-access-points/wireless-ewc-access-point-eol.html.
- Cisco Networking Academy, Packet Tracer activities from the SRWE course: 13.2.7 *Configure a Basic WLAN on the WLC*, 13.3.12 *Configure a WPA2 Enterprise WLAN on the WLC*, 13.5.1 *WLAN Configuration* (sequence of steps, FlexConnect, trunk ports). You open them from the course, by logging in to netacad.com. → source not yet confirmed.
- Cisco Packet Tracer, online help: *Configuring Wireless LAN Controllers*, https://tutorials.ptnetacad.net/help/default/config_WLCs.htm (the online help describes version 9.2).
- Cisco Meraki, documentation on cloud management.
- Cisco, official exam topics for 200-301 v2.0: objective 2.2.b.

The WLC menus in Packet Tracer change a little between versions: if an item is missing, look for the one with the same meaning. The body shop AP in CG-L50-01 is a working assumption, not a decision in the story.

---

[← Lesson 49 · Radio waves and Wi-Fi](L49_wifi_radio.md) · [Contents](../README.md#contents) · [Lesson 51 · Wi-Fi security →](L51_sicurezza_wifi.md)
