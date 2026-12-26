<a id="l42"></a>
# Lesson 42 · HSRP and VRRP

*Part V · Finding the way*

| | |
| --- | --- |
| **Time** | About an hour and three quarters, lab included. The natural place for a break is after section 42.4. |
| **You need** | Your notebook and Packet Tracer. |
| **Before this lesson** | [L36 Inter-VLAN routing](L36_inter_vlan.md#l36) (subinterfaces and router-on-a-stick) and [L37 IPv4 static routes](L37_statiche_ipv4.md#l37). [L20 ARP](L20_arp.md) is also useful (gratuitous ARP). |
| **CCNA v2.0 exam** | 3.4: interpreting the operational status of first hop redundancy protocols (FHRPs), that is, HSRP and VRRP. The exam asks you to read and understand, not to configure from memory. Here you configure them anyway, because it is the best way to understand them. |

**By the end of this lesson, you will be able to:**

1. explain why a network's **gateway** is a **single point of failure** and what an **FHRP** solves;
2. describe **HSRP**: group, **virtual IP address**, **virtual MAC address**, **active** and **standby** routers, **priority**, **preempt**, hello and hold;
3. configure HSRP on two routers and read `show standby brief` and `show standby`;
4. predict what happens when the active router fails and when it comes back;
5. compare HSRP with **VRRP** (and know what **GLBP** is), and read `show vrrp brief`.

---

<a id="l42_1"></a>
## 42.1 Today's problem: the router that fails on a Friday

Ever since the new network went into production (L37), `R1-GARAGE` has done everything: it is the gateway of every VLAN, and it carries the traffic to the provider's box and to the body shop. It works so well that nobody thinks about it anymore.

Until one Friday afternoon in late February. At 16:40 R1's power supply burns out, with a faint smell of plastic. In an instant:

- Giorgio, in the storeroom, can no longer open the shop software on his tablet;
- the mechanics cannot see their job sheets: for now their tablets, like Giorgio's, go through the temporary access point (L37), which is in VLAN 20;
- Marta, in the office, can still open the shop software (she and the server are in the same VLAN, VLAN 10), but email and the Internet are gone;
- the cameras keep recording, but the monitor in the office (VLAN 10) no longer shows them (they are in VLAN 60).

The technician arrives on Saturday morning with a spare power supply. On Monday Marta calls you.

> “A hundred-euro part stopped the whole garage for an afternoon. If I buy a second router just like it, will things keep going by themselves next time? Or does someone have to run around changing something on every computer?”

That is the right question. A second router is not enough on its own: the computers have to **use it** when the first one stops, without anyone touching anything. This is the job of **first hop redundancy protocols**.

<a id="l42_p"></a>
### Take a guess

<a id="p-l42-01"></a>
**Take a guess · P-L42-01** · *prediction*

Marta buys `R2-GARAGE`. The technician connects it to the network and gives it the address `192.168.10.190` in VLAN 10. The PCs still have `192.168.10.161`, R1's address, as their gateway. R1 fails. What happens to the PCs in the office?

- **A.** They notice the failure and switch to `192.168.10.190` by themselves.
- **B.** The switch sends the traffic to the router that works.
- **C.** ARP finds the other router by itself and uses it.
- **D.** They are cut off: they keep sending everything to `192.168.10.161`.

<a id="p-l42-02"></a>
**Take a guess · P-L42-02** · *prediction*

With the protocol you will see today, the PCs use a “virtual” address as their gateway, and the router on duty takes it over. When R1 fails and R2 takes its place, does the gateway entry in the PCs' ARP table have to change?

- **A.** Yes: the PC must use ARP again to find R2's MAC address.
- **B.** Yes: the ARP table on every PC must be cleared.
- **C.** No: the MAC address is virtual too, and R2 uses it in place of R1.
- **D.** There is no need, because PCs do not use ARP for the gateway.

The answers come in sections 42.2 and 42.3.

<a id="l42_r"></a>
### What you need to know already

<a id="r-l42-01"></a>
**Quick check · R-L42-01**

A PC has to send a packet to an address on another network. Who does it deliver the frame to, and how does it find the destination MAC address?

<details>
<summary>Feedback</summary>

To the **default gateway**. It finds the MAC address with an **ARP** request for the gateway's IP address (if it does not already have it in its table). Reread [13.5 in L13](L13_ipv4.md#l13_5) and [20.4 in L20](L20_arp.md#l20_4).

</details>

<a id="r-l42-02"></a>
**Quick check · R-L42-02**

All the garage's VLANs reach R1's port G0/0/1 over a trunk. How can R1 have an address in each VLAN?

<details>
<summary>Feedback</summary>

With one **subinterface** per VLAN (`GigabitEthernet0/0/1.10`, `.20`…), each with `encapsulation dot1Q` and the VLAN number, and with its own IP address. This is router-on-a-stick. Reread [36.3 in L36](L36_inter_vlan.md#l36_3).

</details>

<a id="r-l42-03"></a>
**Quick check · R-L42-03**

What is a gratuitous ARP, and what is it for?

<details>
<summary>Feedback</summary>

An ARP message that a device sends **for its own address**, without anyone having asked for it. It announces to everyone “this IP is now at this MAC”, so that switches and hosts update their tables. Reread [20.6 in L20](L20_arp.md#l20_6).

</details>

---

<a id="l42_2"></a>
## 42.2 The gateway is a single point of failure

A PC knows **only one** gateway: the address it received from DHCP or that someone typed in by hand. It does not check whether the gateway is alive, and it does not look for another one. If the gateway disappears, the PC keeps sending ARP requests for `192.168.10.161` and nobody replies: everything outside its VLAN becomes unreachable.

So the answer to **P-L42-01** is **D**. The PC does not know that a second router exists (**A**): its gateway is written in its configuration, and there it stays. ARP (**C**) answers one precise question, “who has `192.168.10.161`?”, and R2 does not have that address. The switch (**B**) delivers frames based on the destination MAC address, and that MAC address belongs to a router that is off: the switch has no way to “correct” the recipient.

You might think of changing the gateway on all the PCs by hand, or of giving the PCs two gateways. The first idea is slow and error-prone. The second works badly, because most systems still use one gateway at a time and are slow to notice that it has failed.

The real solution is to turn the problem around: **do not change the PCs' gateway; make sure the gateway never dies**. Two (or more) routers cooperate and present the PCs with a **virtual router**: an IP address and a MAC address that do not belong to either router in particular. At any moment, **one** of the routers answers for that address; if it fails, another router detects this and takes its place. The PCs notice nothing, or almost nothing.

The protocols that do this job are called **FHRPs** (*First Hop Redundancy Protocols*). The “first hop” is the gateway itself, the first router a packet reaches. These are the three you need to know:

- **HSRP** (*Hot Standby Router Protocol*), from Cisco;
- **VRRP** (*Virtual Router Redundancy Protocol*), an open IETF standard;
- **GLBP** (*Gateway Load Balancing Protocol*), from Cisco, which also shares the load.

<a id="f-l42-01"></a>
**Figure 42.1**

![Two routers, with addresses 192.168.10.189 and 192.168.10.190, form a virtual router with address 192.168.10.161 and MAC address 0000.0c9f.f00a. The PCs use the virtual address as their gateway. The first router is active and answers for the virtual router; the second is the standby.](../figure/L42/F-L42-01.svg)

Two real routers present the PCs with a single virtual router, which has its own IP address and MAC address. The active router answers for it.

<a id="q-l42-01"></a>
**Stop and try · Q-L42-01** · *single choice*

What problem does an FHRP solve?

- **A.** The gateway is a single device: if it fails, the PCs are cut off.
- **B.** PCs cannot choose the best path to the Internet.
- **C.** Two routers on the same network exchange routes too slowly.
- **D.** DHCP cannot give PCs more than one gateway.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the “first hop” is a single point of failure, and an FHRP makes it redundant without touching the PCs.
- **B.** The router chooses the best path, using its routing table (L34): the PCs do not choose anything.
- **C.** Exchanging routes is the job of routing protocols such as OSPF (L39), not of FHRPs.
- **D.** DHCP can in fact give out more than one gateway, but most clients still use one at a time: that is not the point here.

</details>

---

<a id="l42_3"></a>
## 42.3 HSRP: how it works

Let's take HSRP, the most widely used of these protocols on Cisco devices and the one you will use at the garage. Almost all of these concepts apply to VRRP too.

**The group.** The routers that back each other up on a network form an HSRP **group**, identified by a number (the *group number*). A network with several VLANs has several groups, one per VLAN. A handy habit, which you will follow too, is to give the group the same number as the VLAN: group 10 for VLAN 10, group 20 for VLAN 20, and so on.

**The virtual IP address** (*virtual IP*, VIP). This is the address the PCs use as their gateway. It is not configured as the address of any interface: each router has **its own** real address on the network, and it also knows the group's VIP.

**The virtual MAC address.** When a PC asks with ARP “who has `192.168.10.161`?”, the router on duty replies, but **not with its own MAC address**: it uses a virtual MAC address, calculated from the group number. The format depends on the HSRP version:

- **HSRP version 1:** `0000.0c07.acXX`, where `XX` is the group number in **hexadecimal** (one byte: groups 0 to 255);
- **HSRP version 2:** `0000.0c9f.fXXX`, where `XXX` is the group number in three hexadecimal digits (groups 0 to 4095).

**Active and standby.** In the group, one router is **active**: it answers ARP for the VIP and forwards the packets that the PCs send to the virtual MAC address. Another is **standby**: it forwards nothing for the group, but it listens and is ready to take over. If there are more than two routers, the others stay in the *listen* state.

**Hello and hold.** The active and standby routers regularly send each other a **hello** message: “I'm still here”. By default, they send a hello every **3 seconds**. If the standby router does not hear the active one for **10 seconds** (the *hold* time), it considers it dead and becomes active itself. Hellos travel over **UDP, port 1985**, to a multicast address: `224.0.0.2` in version 1, `224.0.0.102` in version 2.

**Priority.** Which router becomes active? The one with the highest **priority**, a number from 1 to 255; the default is **100**. If the priorities are equal, the router with the **highest real IP address** on the network wins.

**Preempt.** Suppose R1 has priority 110 and R2 has 100, but R2 powers on first and becomes active. When R1 arrives, does it take the role back? With HSRP, **by default it does not**: the active router stays active until it fails. If you want the router with the highest priority to take the role back as soon as it can, you must enable **preempt** (to *preempt* means to take over a role that another router already holds).

So the answer to **P-L42-02** is **C**. The PC knows the gateway as `192.168.10.161` → `0000.0c9f.f00a`. When R2 becomes active, it starts answering **for the same IP address with the same MAC address**: the entry in the PC's ARP table is still valid, and the PC does not have to do anything (**A** and **B** are wrong). The device that must notice the change is the **switch**, because that MAC address now arrives on a different port. That is why the new active router immediately sends a **gratuitous ARP** with the virtual MAC address, and the switch's MAC address table is updated. PCs do use ARP for the gateway too (**D**): that is exactly what makes the trick possible.

<a id="t-l42-01"></a>
**Table 42.1 · T-L42-01** · HSRP states

| State | What it means |
| --- | --- |
| *Initial* | HSRP has just started, or the interface has just come back up |
| *Learn* | the router does not know the VIP yet (it has not been configured with it) and is waiting to learn it from the active router's hellos |
| *Listen* | it knows the VIP but is neither active nor standby: it listens to the hellos |
| *Speak* | it sends its own hellos and takes part in the election of the active and standby routers |
| *Standby* | it is the **standby** router: next in line to become active |
| *Active* | it is the **active** router: it answers for the VIP and forwards the PCs' traffic |

In a group that is working, you will almost always see only the last two: one *Active* router and one *Standby* router. The states in between last a few seconds, at startup or after a failure.

<a id="t-l42-02"></a>
**Table 42.2 · T-L42-02** · HSRP version 1 and version 2

| | Version 1 | Version 2 |
| --- | --- | --- |
| Group numbers | 0–255 | 0–4095 |
| Virtual MAC address | `0000.0c07.acXX` | `0000.0c9f.fXXX` |
| Destination address of the hellos | `224.0.0.2` | `224.0.0.102` |
| Transport | UDP 1985 | UDP 1985 |
| IPv6 | no | yes (hellos to `ff02::66`, UDP 2029) |
| Default on IOS | **yes** | you enable it with `standby version 2` |

<a id="es-l42-01"></a>
**Worked example · ES-L42-01** · the garage's virtual MAC addresses

The technician suggests groups with the same number as the VLAN. Let's calculate the virtual MAC address of group 10 and of group 99, in both versions.

1. **Group 10.** 10 in hexadecimal is `a` (L05). With two digits: `0a`; with three: `00a`.
   - Version 1: `0000.0c07.ac` + `0a` = **`0000.0c07.ac0a`**.
   - Version 2: `0000.0c9f.f` + `00a` = **`0000.0c9f.f00a`**.
2. **Group 99.** 99 = 6 × 16 + 3, that is, `63` in hexadecimal; with three digits, `063`.
   - Version 1: **`0000.0c07.ac63`**.
   - Version 2: **`0000.0c9f.f063`**.

**The reasoning in brief:** take the version's fixed prefix and add the group number in hexadecimal at the end, with as many leading zeros as you need to fill the digits. If you see a gateway in an ARP table with a MAC address that starts with `0000.0c07.ac` or `0000.0c9f.f`, HSRP is behind it.

<a id="q-l42-02"></a>
**Stop and try · Q-L42-02** · *single choice*

In an ARP table you see the gateway with the MAC address `0000.0c07.ac14`. What does this tell you?

- **A.** HSRP version 2, group 14.
- **B.** HSRP version 1, group 20.
- **C.** HSRP version 1, group 14.
- **D.** VRRP, group 20.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The prefix `0000.0c07.ac` belongs to version 1; version 2 starts with `0000.0c9f.f`.
- **B.** Correct: `14` in hexadecimal is 1 × 16 + 4 = **20**.
- **C.** You read `14` as a decimal number: the digits in a MAC address are always hexadecimal.
- **D.** The VRRP virtual MAC address starts with `0000.5e00.01` (you will see it in 42.7).

</details>

<a id="q-l42-03"></a>
**Stop and try · Q-L42-03** · *multiple choice (more than one correct answer)*

Which statements about HSRP are true with the default settings? Select all the correct answers.

- **A.** The priority is 100.
- **B.** The router with the highest priority always takes back the active role as soon as it powers on.
- **C.** Hellos are sent every 3 seconds, and the hold time is 10 seconds.
- **D.** If two routers with the same priority power on together, the one with the highest real IP address becomes active.
- **E.** The PCs must know the real addresses of both routers.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, D.**

- **A.** Correct.
- **B.** This happens only with **preempt**, which is **disabled** by default in HSRP.
- **C.** Correct.
- **D.** Correct.
- **E.** The PCs know only the **VIP**: that is the point of the whole mechanism.

</details>

---

<a id="l42_4"></a>
## 42.4 Configuring HSRP at the garage

The second router arrives. `R2-GARAGE` is identical to R1. Its port G0/0/1 connects to port Fa0/24 of `SW2-STOREROOM`, which has been waiting for it since L29, shut down in the parking VLAN. The port becomes a trunk with the same lines as R1's port (L36), plus `no shutdown`:

```
SW2-STOREROOM(config)# interface FastEthernet0/24
SW2-STOREROOM(config-if)# description Trunk to R2-GARAGE G0/0/1
SW2-STOREROOM(config-if)# switchport mode trunk
SW2-STOREROOM(config-if)# switchport trunk native vlan 999
SW2-STOREROOM(config-if)# switchport trunk allowed vlan 10,20,30,40,50,60,99,999
SW2-STOREROOM(config-if)# switchport nonegotiate
SW2-STOREROOM(config-if)# no shutdown
```

This way the two routers are on two different switches: if one switch fails, the router connected to the healthy switch can still be reached from the VLANs that go through that switch.

> **In Packet Tracer.** In the labs the routers are ISR4331s and the switches are 2960s: the port names are the ones you read here. On the garage's real devices (ISR 1000 Series) the names may differ slightly.

<a id="f-l42-02"></a>
**Figure 42.2**

![Diagram of the garage's network: three switches in a triangle. R1 is connected to SW1, to the provider's box, and to the link to the body shop. R2 is connected only to SW2. In VLAN 10, R1 has the address .189, R2 has .190, and the virtual gateway is .161.](../figure/L42/F-L42-02.svg)

The garage's network with the second router: R1 on SW1's trunk, R2 on SW2's trunk, the provider's box and the body shop behind R1 only.

**The addressing plan.** The gateway of each VLAN is still the **first host**, as in the L17 plan: nothing has to change for the PCs or for DHCP. That address, however, becomes the **VIP**. The two routers take the **last two hosts** of the network: R1 the second-to-last, R2 the last.

<a id="t-l42-03"></a>
**Table 42.3 · T-L42-03** · the garage's HSRP addresses (group = VLAN number)

| VLAN | Network | VIP (the PCs' gateway) | R1 (real) | R2 (real) | Virtual MAC address (v2) |
| --- | --- | --- | --- | --- | --- |
| 10 OFFICE | 192.168.10.160/27 | .161 | .189 | .190 | `0000.0c9f.f00a` |
| 20 STOREROOM | 192.168.10.192/28 | .193 | .205 | .206 | `0000.0c9f.f014` |
| 30 GARAGE | 192.168.10.208/28 | .209 | .221 | .222 | `0000.0c9f.f01e` |
| 40 GUEST | 192.168.10.0/25 | .1 | .125 | .126 | `0000.0c9f.f028` |
| 50 VOICE | 192.168.11.0/26 | 192.168.11.1 | .61 | .62 | `0000.0c9f.f032` |
| 60 CAMERAS | 192.168.11.64/27 | 192.168.11.65 | .93 | .94 | `0000.0c9f.f03c` |
| 99 MGMT | 192.168.10.224/28 | .225 | .237 | .238 | `0000.0c9f.f063` |

You will use **version 2**: it is the one you also need for IPv6, and with groups numbered like the VLANs it is the tidiest choice. R1 will be the active router, with **priority 110** and **preempt**; R2 keeps the default priority.

<a id="es-l42-02"></a>
**Worked example · ES-L42-02** · HSRP for VLAN 10

The work is done on Saturday afternoon, with the garage closed: changing R1's address interrupts the VLAN's traffic for a few seconds. Work from the **console**: if you were connected to R1 over SSH, changing its address would cut off your own session.

**On R1.** The subinterface had `192.168.10.161`: you move it to the real address and hand `.161` over to the group.

```
R1-GARAGE# configure terminal
R1-GARAGE(config)# interface GigabitEthernet0/0/1.10
R1-GARAGE(config-subif)# ip address 192.168.10.189 255.255.255.224
R1-GARAGE(config-subif)# standby version 2
R1-GARAGE(config-subif)# standby 10 ip 192.168.10.161
R1-GARAGE(config-subif)# standby 10 priority 110
R1-GARAGE(config-subif)# standby 10 preempt
R1-GARAGE(config-subif)# end
```

**On R2.** The physical port G0/0/1 must be turned on (`no shutdown`) and stays without an address. You create the subinterfaces as you did on R1 in L36 (`encapsulation dot1Q` with the VLAN number, including native VLAN 999). Then come the real address and the same group, with the same VIP.

```
R2-GARAGE(config)# interface GigabitEthernet0/0/1.10
R2-GARAGE(config-subif)# encapsulation dot1Q 10
R2-GARAGE(config-subif)# ip address 192.168.10.190 255.255.255.224
R2-GARAGE(config-subif)# standby version 2
R2-GARAGE(config-subif)# standby 10 ip 192.168.10.161
R2-GARAGE(config-subif)# end
```

Line by line:

- `standby version 2`: you choose the version **per interface**, and it must be the same on both routers;
- `standby 10 ip 192.168.10.161`: join group 10, with this VIP. On R2 you could even leave out the address (`standby 10 ip`): it would learn it from R1's hellos (this is the *Learn* state). Writing it is clearer;
- `standby 10 priority 110`: R1 beats R2, which has 100;
- `standby 10 preempt`: if R1 comes back after a failure, it takes back the active role.

For the other VLANs, repeat the same lines with the values in T-L42-03. R2 needs neither the priority line nor the preempt line: it stays standby as long as R1 is alive.

The technician also has you copy to R2 a line that is already on R1's subinterfaces `.10`, `.20`, `.30`, and `.50`: `ip helper-address 192.168.10.233`. It gets the clients' DHCP requests to the mini PC that has been handing out addresses since the day of the migration. You will see how it works in L43. For today, the idea is enough: whatever R1 does for the VLANs, R2 must be able to do too, or it will stop when R1 stops.

From now on, to connect to a specific router over SSH, use its **real** address (`192.168.10.237` for R1, `.238` for R2): the VIP is answered by whichever router is active at that moment.

**The reasoning in brief:** the address the PCs know becomes the VIP; each router has its own real address; the group number, version, and VIP must match on the two routers; the priority decides who is active, and preempt decides whether it becomes active again.

> **Common mistake.** Configuring HSRP on R1 **without** changing the subinterface's address, that is, leaving `192.168.10.161` as R1's real address and also using it as the VIP. In HSRP the VIP must be **different** from the routers' real addresses: this configuration is wrong. And as long as `.161` is R1's own address, it disappears with R1. The right order: first the new real address, then the group.

> **Under the hood · What about IPv6?** Here you are making the **IPv4** gateway redundant. IPv6 needs a separate HSRP version 2 group, with a virtual link-local address as the gateway. For now you do not configure it at the garage: the IPv6 gateway is still R1 (`fe80::1`, L36), and R2 has no IPv6. If R1 stops, work inside the garage continues over IPv4.

> **Common mistake.** Different group numbers or versions on the two routers. If R1 uses group 10 and R2 uses group 11, the two do not see each other as members of the same group: **each one** thinks it is alone and becomes active in its own group, with the same VIP. The typical sign in `show standby brief` is two *Active* routers with `Standby unknown`; duplicate address warnings may appear in the log.

> **Break.** If you need to, stop here. When you come back, try writing R1's lines for VLAN 20 from memory, with the addresses from T-L42-03.

---

<a id="l42_5"></a>
## 42.5 Reading the status

The command you will use most is `show standby brief`: one line per group.

```
R1-GARAGE# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0/1.10  10   110 P Active  local           192.168.10.190  192.168.10.161
Gi0/0/1.20  20   110 P Active  local           192.168.10.206  192.168.10.193
Gi0/0/1.30  30   110 P Active  local           192.168.10.222  192.168.10.209
Gi0/0/1.40  40   110 P Active  local           192.168.10.126  192.168.10.1
Gi0/0/1.50  50   110 P Active  local           192.168.11.62   192.168.11.1
Gi0/0/1.60  60   110 P Active  local           192.168.11.94   192.168.11.65
Gi0/0/1.99  99   110 P Active  local           192.168.10.238  192.168.10.225
```

How to read it, column by column:

- **Grp:** the group number;
- **Pri:** the priority of **this** router;
- **P:** there is a `P` if preempt is enabled on **this** router;
- **State:** this router's state in the group;
- **Active** and **Standby:** which routers hold those two roles. `local` means “me”; an address is the **real** address of the other router; `unknown` means that nobody holds that role;
- **Virtual IP:** the group's VIP.

The same command on R2 shows the group from the other side:

```
R2-GARAGE# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0/1.10  10   100   Standby 192.168.10.189  local           192.168.10.161
Gi0/0/1.20  20   100   Standby 192.168.10.205  local           192.168.10.193
…
```

For the details of a group, there is `show standby` (limited here to VLAN 10):

```
R1-GARAGE# show standby GigabitEthernet0/0/1.10
GigabitEthernet0/0/1.10 - Group 10 (version 2)
  State is Active
    2 state changes, last state change 00:41:07
  Virtual IP address is 192.168.10.161
  Active virtual MAC address is 0000.0c9f.f00a (MAC In Use)
    Local virtual MAC address is 0000.0c9f.f00a (v2 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 0.912 secs
  Preemption enabled
  Active router is local
  Standby router is 192.168.10.190, priority 100 (expires in 9.344 sec)
  Priority 110 (configured 110)
  Group name is "hsrp-Gi0/0/1.10-10" (default)
```

Here you find everything you saw in 42.3: the version, the VIP, the virtual MAC address, the 3- and 10-second timers, preempt, and the two priorities. The text “expires in 9.344 sec” is the hold time countdown for the standby router: every hello that arrives sets it back to about 10.

What about the PCs' side? On Marta's PC, after the first packet to the Internet:

```
C:\> arp -a

Interface: 192.168.10.175 --- 0xc
  Internet Address      Physical Address      Type
  192.168.10.161        00-00-0c-9f-f0-0a     dynamic
  192.168.10.170        00-d8-61-a4-01-70     dynamic
  …
```

The gateway has the **virtual MAC address**. The PC knows nothing about R1 and R2.

<a id="cg-l42-01"></a>
**Guided case · CG-L42-01** · reading output from another network

On a router at another company you read:

```
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/1       5    90    Standby 10.20.5.3       local           10.20.5.1
```

Fill in the blanks.

1. This router has priority **____** and is in the **____** state.
2. The active router has the real address **____**; the PCs use **____** as their gateway.
3. Preempt on this router is **____** (you can tell from the **____** column).
4. If the group uses version 1, the virtual MAC address is **____**.
5. The active router's priority does not appear in this line, but it must be **____** than 90; or it is equal and the active router has a higher real address; or the active router got there first and this router, which does not have preempt, cannot take the role from it.

<details>
<summary>Feedback</summary>

1. Priority **90**, state **Standby** (it is the standby router).
2. Active: **10.20.5.3**; the PCs' gateway: **10.20.5.1**, the VIP.
3. **Disabled**: the **P** column is empty.
4. Group 5 = `05` in hexadecimal: **`0000.0c07.ac05`**.
5. **Higher**. The last possibility is important: without preempt, the active router stays active even if another one has a higher priority. To find out the active router's priority, use `show standby`, which shows it in the line “Active router is…” when another router is active.

</details>

<a id="q-l42-04"></a>
**Stop and try · Q-L42-04** · *read an output*

On R2 you read `Gi0/0/1.30  30  100    Active  local  unknown  192.168.10.209`. What has most likely happened?

- **A.** Everything is normal: R2 is the standby router for VLAN 30.
- **B.** The VIP of VLAN 30 is wrong.
- **C.** R2 has preempt and has taken the role from R1, which is still on.
- **D.** R2 is active and no longer hears R1 in VLAN 30.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The state is *Active*, not *Standby*.
- **B.** `192.168.10.209` is exactly the first host of VLAN 30, the planned gateway.
- **C.** The `P` is missing: R2 does not have preempt. And even with preempt it would not take the role from R1, which has priority 110.
- **D.** Correct: `local` as active and `unknown` as standby mean that R2 is alone in the group. Either R1 is off, or it cannot reach VLAN 30 (port, trunk, subinterface), or it has a different group or version.

</details>

---

<a id="l42_6"></a>
## 42.6 The Friday test

Three weeks later, another Friday, at 18:00, with the garage closed. The technician suggests doing on purpose what happened by accident in February: turning off R1 and watching.

From the technician's laptop, connected to a port in the storeroom (VLAN 20), you start a continuous ping to the shop server, in VLAN 10. The packet has to go through VLAN 20's gateway, `.193`: this is the traffic that stopped in February.

```
C:\> ping -t 192.168.10.170

Pinging 192.168.10.170 with 32 bytes of data:
Reply from 192.168.10.170: bytes=32 time<1ms TTL=127
Reply from 192.168.10.170: bytes=32 time<1ms TTL=127
Request timed out.
Request timed out.
Reply from 192.168.10.170: bytes=32 time=1ms TTL=127
Reply from 192.168.10.170: bytes=32 time<1ms TTL=127
…
```

Between the second reply and the first timeout, the technician cuts the power to R1. Two lost requests, about ten seconds, then everything starts working again. What happened behind the scenes?

<a id="f-l42-03"></a>
**Figure 42.3**

![R1 and R2 exchange hello messages. R1 powers off; R2 waits for the 10-second hold time, then becomes active and sends a gratuitous ARP with the virtual MAC address. The switch updates its table and the laptop's traffic goes through R2. When R1 powers back on, with a higher priority and preempt, it becomes active again.](../figure/L42/F-L42-03.svg)

HSRP failover: R2 no longer hears R1's hellos, waits for the hold time, becomes active, and announces the virtual MAC address with a gratuitous ARP.

1. R1 powers off: it stops sending hellos and forwarding. The laptop's packets keep going to the virtual MAC address, which the switch still believes is behind the port to R1: they are lost.
2. R2 no longer hears any hellos. Its hold time expires (at most 10 seconds after the last hello it received, so between 7 and 10 seconds after the failure).
3. R2 becomes **active** in all the groups and writes this in the log:

```
%HSRP-5-STATECHANGE: GigabitEthernet0/0/1.20 Grp 20 state Standby -> Active
```

4. R2 sends a **gratuitous ARP** for the VIP with the virtual MAC address. The switches see that MAC address arrive on a different port and update their MAC address tables (L12). Nothing changes for the laptop: its gateway is still `.193` with the same MAC address.
5. The traffic starts flowing again through R2.

Now the technician asks you to open a website on the laptop. It does not work. And the body shop does not respond either. Did the test go wrong? No: it is the **way the network is built**. The provider's box and the link to the body shop are connected **only to R1** (F-L42-02). HSRP protected the **first hop**, the VLANs' gateway; it cannot invent an Internet exit that R2 does not have. Before you talk to Marta about it, make an honest list of what works and what does not.

<a id="t-l42-04"></a>
**Table 42.4 · T-L42-04** · the garage with R1 off

| Service | With R1 off | Why |
| --- | --- | --- |
| Shop software, printer, label printer, cameras on the monitor | **working**, from all VLANs | they are inside the garage, and R2 acts as the gateway |
| Addresses for the clients (DHCP) | **working** | the mini PC is in VLAN 99, and R2 passes the requests to it. If DHCP were **on R1**, it would stop along with it: keep this in mind for L43 |
| Names (DNS) | **down** | the DNS server is the provider's box, behind R1. The shop software still opens, because the programs use its address, not a name |
| Internet and email | **down** | the only exit is on R1 |
| Body shop | **cut off**: no shop software and no Internet for Luca | the link between the sites reaches only R1 |

Much more keeps working than on that Friday in February, but not “everything”. A second Internet exit, with a second provider, is another project: you will see it in [70.11](L70_bgp.md#l70_11).

The technician reconnects R1's power. After it boots (a few minutes), R1 joins the groups and hears R2 active with priority 100. Since it has priority 110 and **preempt**, it takes the role back. Meanwhile the ping usually loses very few packets, or none: this handover is planned, and the two routers arrange it with a dedicated message instead of waiting for the hold time. `show standby brief` on R1 looks as it did in 42.5 again.

> **In the real world · What if only the exit fails?** If the link between R1 and the provider's box breaks, R1 is alive and stays active: the gateway works, but it carries the traffic to a dead exit. HSRP can **track** the state of an interface or a route and lower the router's priority when the exit goes down. Two things are needed for the other router to take its place: the priority must drop **below** the other router's, and the other router must have **preempt**. Without preempt it would stay on standby, because the first router is still alive and sending its hellos. It would not help at the garage, because R2 does not have an exit of its own; in a network with two exits it is standard practice. Another common precaution is `standby 10 preempt delay minimum 60`: R1 waits one minute after booting before it takes the role back, to give everything else (routing, trunks) time to be ready.

<a id="q-l42-05"></a>
**Stop and try · Q-L42-05** · *single choice*

During the test, why does the laptop not have to use ARP again for its gateway when R2 becomes active?

- **A.** Because R2 uses the same virtual IP address and the same virtual MAC address.
- **B.** Because the laptop cleared its ARP table during the failure.
- **C.** Because R2 replies with its real MAC address, which the laptop already knows.
- **D.** Because the switch translates R1's MAC address into R2's.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the gateway's IP and MAC addresses do not change, so the laptop's entry is still right; only the router using them changes.
- **B.** The laptop does not clear anything: the gateway entry stays, and it stays valid.
- **C.** R2's real MAC address never appears in the PCs' ARP tables for the VIP.
- **D.** The switch does not translate MAC addresses: thanks to the gratuitous ARP, it updates its table with the new port on which the same MAC address arrives.

</details>

---

<a id="l42_7"></a>
## 42.7 VRRP and GLBP

**VRRP** does the same job as HSRP, but it is an IETF **standard**: you will also find it on routers and firewalls from other vendors, and on Cisco devices it is available alongside HSRP. The ideas are the same, with a few different names and values.

- The router on duty is called the **master** (not *active*), and the others are **backups**.
- The virtual MAC address is **`0000.5e00.01XX`**, with `XX` the group number in hexadecimal (in VRRP it is called the *VRID*, virtual router identifier). Group 10: `0000.5e00.010a`.
- The master sends an *advertisement* every **second**; the backups declare it dead after about **3 and a half seconds**.
- Advertisements use neither TCP nor UDP: they travel directly over IP (protocol number **112**) to the multicast address `224.0.0.18`.
- The default priority is **100**, as in HSRP. But **preempt is enabled by default**: the router with the highest priority becomes master again as soon as it can.
- The VIP can also be the **real** address of one of the routers: that router is called the address *owner*, automatically has priority 255, and is always the master when it is alive. HSRP does not allow this.

If you had chosen VRRP at the garage, VLAN 10 on R1 would have looked like this:

```
R1-GARAGE(config)# interface GigabitEthernet0/0/1.10
R1-GARAGE(config-subif)# ip address 192.168.10.189 255.255.255.224
R1-GARAGE(config-subif)# vrrp 10 ip 192.168.10.161
R1-GARAGE(config-subif)# vrrp 10 priority 110
```

There is no `preempt` line: it is already on. And the check:

```
R1-GARAGE# show vrrp brief
Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
Gi0/0/1.10         10  110 3570       Y  Master  192.168.10.189  192.168.10.161
```

- **Pri** 110 and **State** *Master*: R1 is the router answering for the VIP;
- **Time** 3570 is the time, in milliseconds, after which a backup considers the master dead: three missed advertisements plus a small margin that depends on the priority (the higher the priority, the shorter the margin). On R2, with priority 100, you would read 3609;
- **Own** is empty: R1 is not the owner of the VIP (its real address is `.189`);
- **Pre** `Y`: preempt is enabled;
- **Master addr** is the master's real address, **Group addr** the VIP.

> **Under the hood · Two syntaxes for VRRP.** The `vrrp 10 ip …` lines are the classic syntax (VRRP version 2). Recent versions of IOS XE also offer **VRRPv3** (which supports IPv6), with a different syntax: you enable it with `fhrp version vrrp v3` and then configure the group with `vrrp 10 address-family ipv4`. The output of `show vrrp brief` changes a little too: there is one more column, `A-F` (the address family, `IPv4` or `IPv6`), and the state is written in capital letters (`MASTER`, `BACKUP`). The meaning is the same; on the exam, the concept is what counts. The names are changing too: the latest standard (RFC 9568, 2024) uses *active router* for what the IOS commands and the books call the *master*.

<a id="q-l42-06"></a>
**Stop and try · Q-L42-06** · *read an output*

On a router at another company you read:

```
Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
Gi0/1              20  120 3531       Y  Backup  10.30.20.2      10.30.20.1
```

Which conclusion is right?

- **A.** This router is acting as the gateway for the PCs.
- **B.** Preempt is off, so this router stays a backup.
- **C.** The master is `10.30.20.2` and has a priority of at least 120.
- **D.** The VIP `10.30.20.1` is this router's real address.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The state is *Backup*: the master acts as the gateway.
- **B.** The **Pre** column says `Y`: preempt is enabled, which is the default in VRRP.
- **C.** Correct: with preempt enabled, this router (priority 120) would take the role if the master had a lower priority. If it stays *Backup*, the master has a higher or equal priority: when the priorities are equal, a backup does not take the role from the master.
- **D.** The **Own** column is empty: this router is not the owner of the VIP.

</details>

**GLBP**, just so that you recognize it. HSRP and VRRP leave the backup router watching: only one router per group does the work. **GLBP**, from Cisco, puts them all to work. One router in the group, the **AVG** (*Active Virtual Gateway*), replies to ARP requests for the VIP by giving different virtual MAC addresses to different PCs, each belonging to a different router (the **AVFs**, *Active Virtual Forwarders*, up to four). This way the traffic is **shared** among the routers. GLBP's virtual MAC addresses start with `0007.b400`. With HSRP and VRRP you can get a similar but rougher effect: several groups, each with a different active router (for example, R1 active for VLANs 10 and 30, R2 for VLAN 20).

<a id="t-l42-05"></a>
**Table 42.5 · T-L42-05** · the three FHRPs compared

| | HSRP | VRRP | GLBP |
| --- | --- | --- | --- |
| Origin | Cisco | IETF standard | Cisco |
| Roles | *active* / *standby* | *master* / *backup* | AVG and up to 4 AVFs |
| Virtual MAC address | `0000.0c07.acXX` (v1), `0000.0c9f.fXXX` (v2) | `0000.5e00.01XX` | `0007.b400.XXYY` |
| Messages | hello every 3 s, hold 10 s; UDP 1985 | advertisement every 1 s; IP protocol 112 | hello every 3 s, hold 10 s |
| Multicast | `224.0.0.2` (v1), `224.0.0.102` (v2) | `224.0.0.18` | `224.0.0.102` |
| Default priority | 100 | 100 | 100 |
| Default preempt | **disabled** | **enabled** | disabled (for the AVG) |
| VIP the same as a real address | no | yes (owner, priority 255) | uses a different address |
| Load sharing within a group | no | no | **yes** |

> **On the exam.** Typical questions: which protocol is a standard (VRRP), which one shares the load within a single group (GLBP), the names of the roles, recognizing the virtual MAC addresses, the default priority of 100, and which one has preempt enabled by default (VRRP). Do not mix up the names: *active/standby* belong to HSRP, *master/backup* to VRRP.

---

<a id="l42_8"></a>
## 42.8 Lab: HSRP in Packet Tracer

<a id="a-l42-01"></a>
**Activity · A-L42-01** · two routers, one gateway

Build a smaller version of the garage's network: a single VLAN, without subinterfaces, so that you can focus on HSRP. Suggested file: `L42_hsrp.pkt`.

1. **The devices.** Two **ISR4331** routers (`R1-GARAGE`, `R2-GARAGE`), two **2960** switches (`SW-LAN` and `SW-SERVER`), two PCs (`PC-MARTA` and `PC-STOREROOM`), and one **Server-PT** (`SERVER`).
2. **The cables.** PC side: R1 G0/0/1 → SW-LAN Fa0/24; R2 G0/0/1 → SW-LAN Fa0/23; the two PCs on Fa0/1 and Fa0/2. Server side: R1 G0/0/2 → SW-SERVER Fa0/24; R2 G0/0/2 → SW-SERVER Fa0/23; the server on Fa0/1. G0/0/2 on the ISR4331 is an SFP slot: before you connect the cable, install a **GLC-T** module in each router, with the router powered off, as in [A-L35-02](L35_primo_router.md#a-l35-02). Leave the switch ports in VLAN 1: VLANs do not matter today.
3. **The hosts' addresses.** `PC-MARTA` `192.168.10.175/27`, `PC-STOREROOM` `192.168.10.176/27`, gateway `192.168.10.161`. `SERVER` `172.16.1.10/24`, gateway `172.16.1.1`. The server needs a gateway that never dies too: you will protect it with a second group.
4. **R1.** In the CLI, `interface GigabitEthernet0/0/1`: `ip address 192.168.10.189 255.255.255.224`, `standby version 2`, `standby 10 ip 192.168.10.161`, `standby 10 priority 110`, `standby 10 preempt`, `no shutdown`. Then `interface GigabitEthernet0/0/2`: `ip address 172.16.1.2 255.255.255.0`, `standby version 2`, `standby 1 ip 172.16.1.1`, `standby 1 priority 110`, `standby 1 preempt`, `no shutdown`.
5. **R2.** `interface GigabitEthernet0/0/1`: `ip address 192.168.10.190 255.255.255.224`, `standby version 2`, `standby 10 ip 192.168.10.161`, `no shutdown`. `interface GigabitEthernet0/0/2`: `ip address 172.16.1.3 255.255.255.0`, `standby version 2`, `standby 1 ip 172.16.1.1`, `no shutdown`.
6. **Check.** Wait for the links to turn green (use *Fast Forward Time*), then run `show standby brief` on both routers. From `PC-MARTA`: `ping 172.16.1.10`, then `arp -a`.
7. **The failure.** First save on both routers with `copy running-config startup-config`: in Packet Tracer, when you power off a router, the unsaved configuration is lost. Then start `ping -t 172.16.1.10` from `PC-MARTA`. Power off R1 from the *Physical* tab (power switch). Watch the ping and `show standby brief` on R2. Then power R1 back on and look again after it boots.

<details>
<summary>What to expect</summary>

- In step 6: on R1, two *Active* lines with `P` and priority 110, with standby `192.168.10.190` for group 10 and `172.16.1.3` for group 1; on R2, two *Standby* lines. The ping succeeds; in `arp -a` the gateway `192.168.10.161` has the MAC address `0000.0c9f.f00a`.
- In step 7: a few lost replies (time in Packet Tracer is approximate, so there may be more or fewer than two), then the ping starts working again. On R2: *Active* in both groups, standby `unknown`. After R1 boots, R1 becomes *Active* again (preempt) and R2 *Standby*. If the ping does not recover, check group 1: without it, the server's replies would go to a gateway that is off.
- Alternatively, you can simulate the failure with `shutdown` on G0/0/1 **and** G0/0/2 of R1: R2 becomes active this way too. There is one difference, though: a router whose interface is disabled with `shutdown` can announce that it is giving up the role (the **Resign** message), and then R2 takes over immediately, without waiting for the hold time. To see the wait, cut the power.
- In Packet Tracer the lab is done with HSRP. Packet Tracer's ISR4331 has neither the **VRRP** nor the **GLBP** commands. VRRP is one of the new features in version 9.2, but only on some devices, such as the C9200L switch: you can try it there, but you do not need it for this activity. One detail: `standby version 2` may appear in `show running-config` even if you did not type it. On a real device, by contrast, without that line you stay on version 1. The format of the outputs may differ a little from the IOS XE format shown in the lesson.

</details>

<a id="a-l42-02"></a>
**Activity · A-L42-02** · variation without instructions

Go back to the file from A-L42-01. Without looking at the steps:

1. make **R2** the active router and R1 the standby in group 10, **without** powering anything off and without removing preempt from R1;
2. then change your mind: you want the active role to move from one router to the other **only** when there is a failure. The active router must stay active even when the other one comes back, whatever its priority. Find the combination of priority and preempt that gives this behavior, and show that it works.

<details>
<summary>What to expect</summary>

1. You only need to give R2 a priority **higher** than 110 **and** preempt (for example, `standby 10 priority 120` and `standby 10 preempt` on R2): R2 takes the role immediately. Without preempt on R2, the high priority alone is not enough, because R1 is already active.
2. The goal is: “the active router stays active”. Remove preempt **from both routers** (`no standby 10 preempt`). Then the role changes only when there is a failure: if R2 is active and fails, R1 becomes active and stays active even when R2 comes back, despite its lower priority. This is HSRP's default behavior. You can check it with `shutdown` and `no shutdown` on G0/0/1 **and** G0/0/2 of the same router, one router at a time. If you shut down only G0/0/1 on the router that is active in group 1 (at first, R1), the ping to the server stops: in group 1 that router stays active and receives the replies, but it no longer has a path to the PCs. This is the case that *track*, from 42.6, exists for.

</details>

<a id="ct-l42-01"></a>
**Your turn · CT-L42-01** · the library's gateway

The **Montefiore Public Library** (an invented case) has two Cisco routers and two VLANs: **10** (reading room, `10.8.10.0/24`) and **20** (offices, `10.8.20.0/24`). The manager wants:

- the first host of each network as the gateway;
- the real routers on the **last two hosts**;
- router A active for VLAN 10 and router B active for VLAN 20, so that both routers do some work; each one must take its own role back when it returns;
- HSRP version 1, with the group number equal to the VLAN number.

For each VLAN, write the VIP, the real addresses, the virtual MAC address, and the `standby` lines for router A and router B.

<details>
<summary>Solution</summary>

| VLAN | VIP | Router A | Router B | Virtual MAC address (v1) |
| --- | --- | --- | --- | --- |
| 10 | `10.8.10.1` | `10.8.10.253` | `10.8.10.254` | `0000.0c07.ac0a` |
| 20 | `10.8.20.1` | `10.8.20.253` | `10.8.20.254` | `0000.0c07.ac14` |

**Router A**, VLAN 10 interface: `standby 10 ip 10.8.10.1`, `standby 10 priority 110`, `standby 10 preempt`. VLAN 20 interface: `standby 20 ip 10.8.20.1` (default priority 100), `standby 20 preempt`.

**Router B**, VLAN 10: `standby 10 ip 10.8.10.1`, `standby 10 preempt`. VLAN 20: `standby 20 ip 10.8.20.1`, `standby 20 priority 110`, `standby 20 preempt`.

You do not need `standby version`: version 1 is the default. Preempt goes on **both** routers, but it matters only for the one with the higher priority in that group: “each one must take its own role back”. A good answer also explains the limitation: if one router fails, the other carries **both** VLANs on its own, so each router must be sized for all the traffic.

</details>

---

<a id="l42_9"></a>
## 42.9 Explain it in your own words

<a id="e-l42-01"></a>
**Explain it in your own words · E-L42-01** · *open answer*

Explain to Marta, in 5–7 lines, what happened during the Friday test: why the shop software kept working from the storeroom, why the Internet did not, and why the computers did not notice anything. Use the words gateway, virtual address, and exit.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the computers use as their **gateway** an address that does not belong to one specific router (a **virtual address**), and that R2 took it over when R1 powered off;
- explains that this is why the computers did not have to change anything;
- explains that the **exit** to the Internet and to the body shop is connected only to R1, so with R1 off it stays closed.

**Example:** “The computers do not talk to one specific router: they talk to a ‘service address’ that the two routers pass to each other, like a switchboard number that rings on the phone of whoever is on duty. On Friday R1 powered off; R2 noticed within seconds and took over the number. The storeroom could still open the shop software, and nobody had to touch the computers. The Internet, on the other hand, stopped, because the cable to the provider reaches only R1: R2 can run the switchboard, but it does not have an outside line of its own.”

</details>

---

<a id="l42_r2"></a>
## Summary

- The PCs' **gateway** is a single point of failure: PCs know only one and do not change it by themselves. An **FHRP** lets several routers present a **virtual router** (virtual IP and MAC addresses), served by one of them at a time.
- **HSRP** (Cisco): group, **VIP**, **virtual MAC address** `0000.0c07.acXX` (v1, groups 0–255) or `0000.0c9f.fXXX` (v2, groups 0–4095); **active** and **standby** routers; states Initial, Learn, Listen, Speak, Standby, Active.
- HSRP defaults: **priority 100** (the highest wins, then the highest real IP address); **preempt disabled**; **hello 3 s, hold 10 s**; UDP 1985, multicast `224.0.0.2` (v1) or `224.0.0.102` (v2).
- Configuration: real address on the interface, then `standby version 2`, `standby N ip VIP`, `standby N priority`, `standby N preempt`. Same version, group, and VIP on both routers.
- Checking: `show standby brief` (Grp, Pri, P, State, Active, Standby, Virtual IP), `show standby` for the details.
- **Failover:** the standby router hears no hellos for the hold time, becomes active, and sends a **gratuitous ARP**; nothing changes for the PCs. With **preempt**, the router with the higher priority takes the role back. An FHRP protects the **first hop**, not what exists on only one router: an exit, a link, a service.
- **VRRP** (standard): **master/backup**, MAC `0000.5e00.01XX`, advertisements every 1 s, IP protocol 112 to `224.0.0.18`, priority 100, **preempt enabled** by default, the VIP can be a real address (owner, 255). `show vrrp brief`.
- **GLBP** (Cisco): shares a group's load among several routers (AVG and AVFs), MAC `0007.b400.XXYY`.

---

<a id="l42_v"></a>
## 42.10 Lesson quiz

Eleven questions; the last four review L20, L36, L37, and L14. Write down how sure you are, then check your answers in section 42.11.

<a id="v-l42-01"></a>
### V-L42-01 · single choice

With HSRP's default settings, what are the priority and the state of preempt?

- **A.** Priority 100, preempt enabled.
- **B.** Priority 255, preempt disabled.
- **C.** Priority 100, preempt disabled.
- **D.** Priority 0, preempt enabled.

<a id="v-l42-02"></a>
### V-L42-02 · read an output

On R2 you read:

```
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0/1.99  99   100   Standby 192.168.10.237  local           192.168.10.225
```

Which address do the switches use as their gateway in VLAN 99, which router is serving it right now, and with which MAC address, if the group uses version 2?

<a id="v-l42-03"></a>
### V-L42-03 · calculation

Calculate the virtual MAC address of group 30 in HSRP version 1, in HSRP version 2, and in VRRP.

<a id="v-l42-04"></a>
### V-L42-04 · multiple choice (more than one correct answer)

Which statements are true for **VRRP**? Select all the correct answers.

- **A.** It shares a group's traffic among all the routers.
- **B.** In the output of `show vrrp brief`, the router that forwards the traffic appears as *Active*.
- **C.** Preempt is enabled by default.
- **D.** The VIP can be the same as the real address of one of the routers.
- **E.** It is an open standard, not a Cisco-only protocol.

<a id="v-l42-05"></a>
### V-L42-05 · put in order

R1 (active, priority 110, preempt) powers off and then powers back on. Put the events in order.

- **A.** R2 sends a gratuitous ARP with the virtual MAC address.
- **B.** R1 becomes active again thanks to preempt.
- **C.** R2 stops receiving hellos from R1.
- **D.** The hold time expires and R2 becomes active.
- **E.** R1 powers back on and rejoins the group with priority 110.

<a id="v-l42-06"></a>
### V-L42-06 · find the mistake

After the configuration, `show standby brief` shows *Active* on both R1 and R2 for VLAN 20, and the log reports a duplicate address. These are the lines:

```
R1: interface GigabitEthernet0/0/1.20
     ip address 192.168.10.205 255.255.255.240
     standby version 2
     standby 20 ip 192.168.10.193
     standby 20 priority 110
     standby 20 preempt
R2: interface GigabitEthernet0/0/1.20
     ip address 192.168.10.206 255.255.255.240
     standby version 2
     standby 2 ip 192.168.10.193
```

Find the mistake and correct it.

<a id="v-l42-07"></a>
### V-L42-07 · true or false, with reasons

“At the garage, with HSRP configured, if the link between R1 and the provider's box fails, the Internet traffic automatically goes through R2.”

<a id="v-l42-08"></a>
### V-L42-08 · review L20 · single choice

A gratuitous ARP is…

- **A.** an ARP request for the sender's own address, sent to everyone.
- **B.** an ARP reply sent free of charge by one of the provider's routers.
- **C.** an ARP request for the address of the gateway.
- **D.** an ARP reply sent to a multicast address.

<a id="v-l42-09"></a>
### V-L42-09 · review L36 · single choice

On R2, subinterface `GigabitEthernet0/0/1.20` is missing the line `encapsulation dot1Q 20`. What happens to HSRP group 20?

- **A.** Nothing: HSRP works without it too.
- **B.** VLAN 20's frames reach R2 without a tag, and HSRP works anyway.
- **C.** R2 becomes active in VLAN 1.
- **D.** R2 is left out of VLAN 20, and R1 has no standby router.

<a id="v-l42-10"></a>
### V-L42-10 · review L37 · single choice

A *floating* static route is used to…

- **A.** share traffic equally between two exits.
- **B.** provide a backup path, which enters the table only if the main one goes down.
- **C.** replace HSRP on the PCs' gateway.
- **D.** reach one specific host with a /32 prefix.

<a id="v-l42-11"></a>
### V-L42-11 · review L14 · single choice

HSRP version 2 hellos go to `224.0.0.102`. What type of address is it?

- **A.** A private address.
- **B.** A broadcast address.
- **C.** A multicast address.
- **D.** An APIPA address, which a device gives itself.

---

<a id="l42_s"></a>
## 42.11 Explained solutions

<a id="s-v-l42-01"></a>
### Solution V-L42-01

**Correct answer: C.**

- **A.** Preempt enabled by default belongs to VRRP, not HSRP.
- **B.** 255 is the maximum, and in VRRP it is the priority of the VIP's owner.
- **C.** Correct.
- **D.** The default priority is 100, and preempt has to be enabled by hand.

Reread [42.3](#l42_3).

<a id="s-v-l42-02"></a>
### Solution V-L42-02

VLAN 99's gateway is the VIP **`192.168.10.225`**. Right now it is served by the active router, with the real address **`192.168.10.237`**, that is, **R1** (R2 is *Standby*). The MAC address, for group 99 in version 2: 99 = `063` in hexadecimal, so **`0000.0c9f.f063`**. Reread [42.5](#l42_5).

<a id="s-v-l42-03"></a>
### Solution V-L42-03

30 = 1 × 16 + 14 = `1e` in hexadecimal.

- HSRP v1: **`0000.0c07.ac1e`**;
- HSRP v2: **`0000.0c9f.f01e`**;
- VRRP: **`0000.5e00.011e`**.

Reread [42.3](#l42_3) and [L05](L05_esadecimale.md).

<a id="s-v-l42-04"></a>
### Solution V-L42-04

**Correct answers: C, D, E.**

- **A.** GLBP does this. With VRRP, only the group's master does the work.
- **B.** In the IOS commands it appears as *Master*; *Active* is the HSRP state. (The latest standard, RFC 9568, uses *active router*, but the commands in this lesson do not.)
- **C.** Correct.
- **D.** Correct: that router is the owner, with priority 255.
- **E.** Correct: it comes from the IETF.

Reread [42.7](#l42_7).

<a id="s-v-l42-05"></a>
### Solution V-L42-05

**Correct order: C, D, A, E, B.**

R2 stops hearing R1, waits for the hold time, becomes active, and announces the virtual MAC address; then R1 comes back and, with a higher priority and preempt, takes the role back. Reread [42.6](#l42_6).

<a id="s-v-l42-06"></a>
### Solution V-L42-06

On R2 the group is **`2`** instead of **`20`**. The two routers are in different groups, ignore each other, and each becomes active for the same VIP: that is where the duplicate comes from. The fix on R2: `no standby 2 ip 192.168.10.193` and `standby 20 ip 192.168.10.193`. The version and the VIP already match. Reread the common mistake in [42.4](#l42_4).

<a id="s-v-l42-07"></a>
### Solution V-L42-07

**False.** R1 is still alive in the VLANs, so it stays **active**: the PCs keep delivering their traffic to it, and that traffic no longer has an exit. And even if R2 became active, at the garage R2 **does not have** a link to the provider's box. Networks with two exits use interface **tracking** to lower the active router's priority below the other router's when the exit goes down; the other router must have **preempt**, otherwise it stays on standby. Reread [42.6](#l42_6).

<a id="s-v-l42-08"></a>
### Solution V-L42-08

**Correct answer: A.**

- **A.** Correct: it announces the IP–MAC mapping to everyone. It is the mechanism that the new active router uses to update the switches' tables.
- **B.** Here “gratuitous” means “not requested”, not “free of charge”.
- **C.** A request for the gateway is a normal ARP request.
- **D.** ARP does not use multicast addresses: a gratuitous ARP is sent as a broadcast.

Reread [20.6 in L20](L20_arp.md#l20_6).

<a id="s-v-l42-09"></a>
### Solution V-L42-09

**Correct answer: D.**

- **A.** Without encapsulation, the subinterface does not belong to any VLAN.
- **B.** VLAN 20's frames carry tag 20 on the trunk: without `encapsulation dot1Q 20`, no subinterface accepts them.
- **C.** A subinterface without encapsulation does not automatically end up in VLAN 1.
- **D.** Correct: `encapsulation dot1Q 20` is what ties the subinterface to VLAN 20, and you must type it before the IP address. Without it, the two routers' hellos never reach each other, and group 20 contains only R1 (standby `unknown`).

Reread [36.3 in L36](L36_inter_vlan.md#l36_3).

<a id="s-v-l42-10"></a>
### Solution V-L42-10

**Correct answer: B.**

- **A.** A floating route does not share the load: it stays out of the table as long as the main route is there.
- **B.** Correct: it has a higher administrative distance than the main route, and that is why it normally stays out of the table.
- **C.** A floating route protects a **path** of the router, while HSRP protects the PCs' **gateway**: they are two different levels of redundancy.
- **D.** That is a host route.

Reread [37.7 in L37](L37_statiche_ipv4.md#l37_7).

<a id="s-v-l42-11"></a>
### Solution V-L42-11

**Correct answer: C.**

- **A.** The private addresses are 10/8, 172.16/12, and 192.168/16.
- **B.** The limited broadcast address is `255.255.255.255`.
- **C.** Correct: 224 to 239 in the first octet is multicast; `224.0.0.x` is reserved for local network protocols and does not cross routers.
- **D.** APIPA addresses are in `169.254.0.0/16`.

Reread [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

---

<a id="l42_k"></a>
## 42.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L42-01 | What problem does an FHRP solve? | The gateway as a single point of failure: several routers present one virtual router |
| K-L42-02 | HSRP v1 and v2 virtual MAC addresses? | `0000.0c07.acXX` (v1, groups 0–255); `0000.0c9f.fXXX` (v2, groups 0–4095) |
| K-L42-03 | VRRP virtual MAC address? | `0000.5e00.01XX` |
| K-L42-04 | Default priority and preempt in HSRP? | 100; preempt disabled |
| K-L42-05 | Default HSRP timers? | Hello 3 s, hold 10 s |
| K-L42-06 | HSRP states? | Initial, Learn, Listen, Speak, Standby, Active |
| K-L42-07 | Who wins the HSRP election if the priorities are equal? | The highest real IP address |
| K-L42-08 | VRRP roles and default preempt? | Master and backup; preempt enabled |
| K-L42-09 | Which FHRP shares the load within a single group? | GLBP (AVG and up to 4 AVFs) |
| K-L42-10 | Commands for checking? | `show standby brief`, `show standby`; `show vrrp brief` |

---

<a id="l42_f"></a>
## Lesson sources

- T. Li et al., *Cisco Hot Standby Router Protocol (HSRP)*, RFC 2281, 1998 (informational: it describes version 1; VIP different from the real addresses, Resign message).
- S. Nadas (ed.), *Virtual Router Redundancy Protocol (VRRP) Version 3 for IPv4 and IPv6*, RFC 5798, 2010, replaced by RFC 9568, 2024; R. Hinden (ed.), *VRRP*, RFC 3768, 2004 (version 2).
- Cisco, *Network Services Configuration Guide, Cisco IOS XE 17.x*, and *Cisco IOS First Hop Redundancy Protocols Command Reference* (HSRP version 2, virtual MAC addresses, timers, preempt, `show standby`; VRRP and VRRPv3; GLBP).
- Cisco Packet Tracer, online help for version 9.2: supported protocols (HSRP; VRRP among the new features; GLBP not mentioned), <https://tutorials.ptnetacad.net/help/default/whatsNew.htm>, and frequently asked questions on `standby version 2`, <https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm>.
- Cisco Packet Tracer, online help for version 9.2, command lists: ISR4331, <https://tutorials.ptnetacad.net/help/default/commandReference/4331_universal_security_16.6.4.html>.
- Cisco Packet Tracer, online help for version 9.2, command list for the C9200L (`vrrp`): <https://tutorials.ptnetacad.net/help/default/commandReference/9200l_cat9k_lite_17_12_5.html>.
- Cisco, official exam topics for 200-301 v2.0: objective 3.4.

The IOS XE outputs are reconstructed for this network and shortened; column alignment and some fields may vary between versions. The numbers for the laptop and the server (TTL, times) are examples. The Montefiore Public Library is an invented case.

---

[← Lesson 41 · OSPFv3 for IPv6](L41_ospfv3.md) · [Contents](../README.md#contents) · [Lesson 43 · DHCPv4 →](L43_dhcpv4.md)
