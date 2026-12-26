<a id="l27"></a>
# Lesson 27 · VLANs and access ports

*Part IV · Hands on the devices*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural place for a break is after section 27.4. |
| **You need** | A notebook, and Packet Tracer with the file `L25_ssh.pkt` for the lab in 27.7. |
| **Before this lesson** | [L12 How a switch learns and forwards](L12_switch.md) (MAC address table, broadcast domain) and [L25 Basic configuration and SSH access](L25_configurazione_base_ssh.md#l25) (configuration modes, hostname, saving, management SVI in VLAN 99). |
| **CCNA v2.0 exam** | 2.2: configuring the ports that connect to end devices, starting with the VLAN of an access port. It is the foundation for 2.1.b (trunks, L28) and for all of Part IV. |

**By the end of this lesson, you will be able to:**

1. explain what a **VLAN** is and why it divides a switch into several **broadcast domains**;
2. know the VLAN **numbers**: the usable ones, the reserved ones, and VLAN 1;
3. **create** VLANs and name them on a Cisco switch;
4. configure an **access port** and assign it to a VLAN;
5. check the result with `show vlan brief`, `show interfaces … switchport`, and the MAC address table, and recognize the most common mistakes.

---

<a id="l27_1"></a>
## 27.1 Today's problem: the labels printed in the office

On Monday morning the office printer spits out thirty pages of labels meant for the storeroom. Nobody in the office has printed anything: it was Giorgio, on the storeroom tablet, who picked the wrong printer from the list. The tablet sees **all** of them, because on the garage's flat network (`192.168.10.0/24`, L13) every device hears the announcements of all the others.

> “I don't want the storeroom to see the office printers, let alone the accounting folders. But I don't want to put in a second set of cables either. Can it be done?”

The technician smiles and points to the managed switch that has just arrived. Since L24 it has been sitting on the test bench next to the old network: `SW1-OFFICE`. “It can, with this one switch. They're called **VLANs**. We'll prepare them here on the bench: the users stay on the old network until everything is ready.” Then the technician hands you the keyboard.

Today you create the garage's VLANs and assign the first ports. Giorgio's tablet will not change yet: the new network goes into service on “migration Saturday” (L37).

> On the real switch, a Catalyst running IOS XE, the ports are called `GigabitEthernet1/0/1`, `GigabitEthernet1/0/2`… In the lab we use Packet Tracer's 2960-24TT, with ports `Fa0/1` to `Fa0/24` plus `Gi0/1` and `Gi0/2`. In the text we use the Packet Tracer names; the commands are the same.

<a id="l27_p"></a>
### Take a guess

<a id="p-l27-01"></a>
**Take a guess · P-L27-01** · *prediction*

On the switch, port Fa0/1 is in VLAN 10 and port Fa0/11 is in VLAN 20. You give the PC on Fa0/1 the address `192.168.10.165/27` and the PC on Fa0/11 `192.168.10.167/27`: same IP network, no gateway. Does a ping between the two work?

- **A.** Yes: the same switch and the same IP network are enough.
- **B.** Yes, because the switch forwards unicast frames between all its ports.
- **C.** Yes, but only after you configure a gateway on both PCs.
- **D.** No: the two PCs are in two different VLANs.

<a id="p-l27-02"></a>
**Take a guess · P-L27-02** · *prediction*

On a 24-port switch, six ports are in VLAN 10, two are in VLAN 20, and all the others are in VLAN 1. How many broadcast domains are there?

- **A.** One: it is a single switch.
- **B.** Two: VLAN 10 and VLAN 20.
- **C.** Three: one for each VLAN.
- **D.** Twenty-four: one per port.

You will find the answers in sections 27.2 and 27.5.

<a id="l27_r"></a>
### What you need to know already

<a id="r-l27-01"></a>
**Quick check · R-L27-01**

What is a broadcast domain? Without VLANs, what stops a broadcast?

<details>
<summary>Feedback</summary>

It is the set of devices that a broadcast reaches. Switches **extend** it, the **router** stops it: each router interface marks the edge of a domain. Reread [12.6 in L12](L12_switch.md#l12_6).

</details>

<a id="r-l27-02"></a>
**Quick check · R-L27-02**

In the addressing plan from L17, the storeroom has the network `192.168.10.192/28`. What are its first host and its last host?

<details>
<summary>Feedback</summary>

The first host is `192.168.10.193` (the future gateway), the last is `192.168.10.206`; the broadcast is `.207`. Reread [17.4 in L17](L17_subnetting_3.md#l17_4).

</details>

<a id="r-l27-03"></a>
**Quick check · R-L27-03**

What prompt does the switch show when you are in global configuration mode? And how do you save the configuration so that it survives a reload?

<details>
<summary>Feedback</summary>

`SW1-OFFICE(config)#`; you save from privileged EXEC mode with `copy running-config startup-config` (or `write memory`). Reread [24.4](L24_ios.md#l24_4) and [24.6 in L24](L24_ios.md#l24_6).

</details>

---

<a id="l27_2"></a>
## 27.2 One switch, many switches: what a VLAN is

Remember L12? A switch floods broadcasts out **all** its other ports, and all the connected devices form a single **broadcast domain**. To divide that domain, you needed a router.

A **VLAN** (*Virtual LAN*) is a group of switch ports that behaves **like a switch of its own**. If you configure two VLANs, it is as if the same box contained two separate switches, with no cable between them:

- a broadcast that enters through a port in VLAN 10 is flooded **only** out the ports in VLAN 10;
- the switch keeps its MAC address table **separate for each VLAN**: a MAC address learned in VLAN 10 is not used to forward frames in VLAN 20;
- a frame **never crosses** from one VLAN to another inside the switch. For two VLANs to talk to each other you need a Layer 3 device, either a router or a Layer 3 switch: you will do this in L36.

Think of an apartment building. The building is the switch; the VLANs are the apartments. If you speak loudly in one apartment, everyone who lives there hears you, but the neighbors do not. To get from one apartment to another, you have to go out into the hallway and knock: the “hallway” is the router. The analogy breaks down at one point: in a building the walls are fixed, while you can move VLANs with a command. Port 5 is in the office “apartment” today, and tomorrow it can be in the storeroom, without touching a cable.

<a id="f-l27-01"></a>
**Figure 27.1**

![A switch with ports in two colors: blue for VLAN 10, orange for VLAN 20. A broadcast sent by an orange PC reaches only the other orange PC; it does not reach the blue PCs. The switch behaves like two separate switches.](../figure/L27/F-L27-01.svg)

The broadcast stays in its own VLAN: the switch floods it only out the ports in the same VLAN.

**Why is it worth it?** Four reasons, and all of them apply at the garage:

- **Separation and security.** The storeroom does not see the office printers and folders: to reach them, its traffic would have to go through a router, where you can set rules (ACLs, L55).
- **Less noise.** Each broadcast disturbs only its own VLAN, not the whole network.
- **Organized by function, not by location.** An office PC that physically sits in the storeroom can be in the office VLAN: the port decides, not the room.
- **Different rules for different groups.** Wi-Fi guests in a VLAN that can only reach the Internet; phones in a VLAN where voice gets priority (L29).

Here is the answer to **P-L27-02**: it is **C**. Each VLAN is a broadcast domain, including VLAN 1, which holds all the ports you have not touched: three VLANs with ports, three domains. Just one (**A**) was true before VLANs, as in L12. Counting two (**B**) forgets VLAN 1, which always exists. Twenty-four (**D**) confuses the broadcast domain with the **collision domain**: on a switch, there is one collision domain per port (L12).

> **On the exam · One VLAN, one IP network.** The rule you will always use: **one VLAN = one broadcast domain = one IP subnet**. If a question shows two VLANs with addresses from the same network, or one VLAN with two networks, there is a design mistake.

<a id="q-l27-01"></a>
**Stop and try · Q-L27-01** · *multiple choice (more than one correct answer)*

Which statements about VLANs are true? Select all the correct answers.

- **A.** A broadcast that enters through a port in VLAN 10 leaves only through ports in VLAN 10.
- **B.** The switch forwards a frame from VLAN 10 to VLAN 20 if it knows the destination MAC address.
- **C.** For two VLANs to communicate, you need a Layer 3 device.
- **D.** Two ports in the same VLAN behave like two ports on the same simple switch.
- **E.** Each VLAN requires a separate cable between the PC and the switch.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, D.**

- **A.** Correct: flooding stays inside the VLAN.
- **B.** The switch never passes a frame from one VLAN to another, even if it knows the MAC address: the MAC address table is separate for each VLAN.
- **C.** Correct: a router or a Layer 3 switch (L36).
- **D.** Correct: inside a VLAN the rules from L12 apply: learning, forwarding, and flooding.
- **E.** The PC uses its usual cable: it is the switch **port** that is assigned to a VLAN.

</details>

---

<a id="l27_3"></a>
## 27.3 VLAN numbers and the garage's plan

Every VLAN has a **number**, the *VLAN ID* (VID), and optionally a **name**. The number is what counts: the name is there for you and your colleagues. The VID takes up **12 bits** (you will see where in L28): there are 2^12 = 4,096 possible values, from 0 to 4095, but **0 and 4095 are reserved**. So the usable VLANs go from **1 to 4094**.

<a id="t-l27-01"></a>
**Table 27.1 · T-L27-01** · VLAN numbers on a Cisco switch

| Numbers | Name | What they are |
| --- | --- | --- |
| 0 and 4095 | reserved | not VLANs: you cannot create them or assign them to a port |
| **1** | *default* VLAN | always exists and **cannot be deleted**. All ports start out here |
| 2–1001 | normal range | the VLANs you use every day |
| 1002–1005 | reserved | legacy VLANs for FDDI and Token Ring, technologies that have disappeared: they exist, cannot be deleted, and are not used |
| 1006–4094 | *extended* range | VLANs for large networks; on some switches they require special settings (see “Under the hood” in this section) |

In Cisco documents, the “normal” range is 1–1005; the extended range is 1006–4094.

**Why not leave everything in VLAN 1?** Because it is the VLAN that everyone knows about: every unconfigured port ends up in it, and so does anyone who plugs into a free wall jack. Cisco switches also use it for some of their own control messages. The best practice, which you will follow throughout this book, is **not to put users in VLAN 1**: every port goes into a VLAN that you choose, and the ports you do not need go into a “parking” VLAN, shut down (L29).

You and the technician already wrote the garage's VLAN plan when you made the addressing plan (L17). Today we give the VLANs their numbers:

<a id="t-l27-02"></a>
**Table 27.2 · T-L27-02** · the VLANs of Rossi's Garage

| VLAN | Name | IPv4 network | What goes in it | When |
| --- | --- | --- | --- | --- |
| 10 | OFFICE | `192.168.10.160/27` | office PCs, shop server, printer | today |
| 20 | STOREROOM | `192.168.10.192/28` | label printer, storeroom tablet | today |
| 30 | GARAGE | `192.168.10.208/28` | diagnostic station, mechanics' tablets | today |
| 40 | GUEST | `192.168.10.0/25` | customer Wi-Fi | today (in use from Part VII) |
| 99 | MGMT | `192.168.10.224/28` | management addresses of switches and access points | today (the SVI has been there since L25) |
| 999 | NATIVE | — | no hosts | L28 |
| 50, 60 | VOICE, CAMERAS | you will choose them in L29 | phones, cameras | L29 |
| 998 | PARKING | — | unused ports | L29 |

Notice the rule from 27.2 at work: every VLAN that contains devices has its **own** IP network. VLANs 998 and 999 have none, because no devices live there.

> **Under the hood · Where VLANs are stored, and what VTP is.** On many Cisco switches, normal-range VLANs are not saved in the configuration but in a separate file in flash memory, `vlan.dat`. This is why `show running-config` sometimes does **not** show the lines `vlan 10` / `name OFFICE`, and why erasing the saved configuration does not erase the VLANs: `vlan.dat` is still there. The reason is an old Cisco protocol, **VTP** (*VLAN Trunking Protocol*), designed to copy the list of VLANs from one switch to another. In VTP *transparent* or *off* mode, the VLANs also appear in the running-config, and these are the modes in which extended VLANs are available (with VTP versions 1 and 2). VTP is not in the v2.0 exam objectives, and many networks turn it off, because one mistake can delete the VLANs on every switch. The exact behavior depends on the model and the version: check it on your own device with `show vtp status`.

<a id="q-l27-02"></a>
**Stop and try · Q-L27-02** · *single choice*

Which of these VLANs can you create and use for your users on a Cisco switch?

- **A.** VLAN 0
- **B.** VLAN 1003
- **C.** VLAN 4095
- **D.** VLAN 999

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** 0 is reserved: it does not identify any VLAN.
- **B.** 1002–1005 are the reserved legacy VLANs: they already exist and are not used.
- **C.** 4095 is reserved too. The last usable VLAN is 4094.
- **D.** Correct: 999 is in the normal range. At the garage it will be the native VLAN of the trunks (L28).

</details>

---

<a id="l27_4"></a>
## 27.4 Creating VLANs and access ports

An **access port** is a port that belongs to **only one** VLAN. It is the typical port for connecting a PC, a printer, or a server. The device knows nothing about VLANs: it sends and receives normal Ethernet frames, as in L11. It is the switch that knows the port is in VLAN 10.

You configure this in two stages: first you **create** the VLANs, then you **assign** the ports.

**Creating a VLAN.** In global configuration mode, `vlan` followed by the number takes you into VLAN configuration mode, where you set the name:

```
SW1-OFFICE(config)# vlan 10
SW1-OFFICE(config-vlan)# name OFFICE
SW1-OFFICE(config-vlan)# exit
```

The name is optional (up to 32 characters); if you do not set one, the switch uses `VLAN0010`. If the VLAN already exists, `vlan 10` does not give an error: it takes you into the VLAN, where you can change the name.

**Assigning a port.** In interface configuration mode you need two commands:

```
SW1-OFFICE(config)# interface fastEthernet 0/1
SW1-OFFICE(config-if)# switchport mode access
SW1-OFFICE(config-if)# switchport access vlan 10
```

- `switchport mode access` says: “this port is **always** an access port”. Without it, the port stays in its default mode, which on many switches is *dynamic auto*: it could turn into a trunk if there is a switch at the other end that asks for one. You will see in L28 what a trunk is and why this is a risk.
- `switchport access vlan 10` chooses the VLAN.

To configure many ports at once there is `interface range`, which opens the `(config-if-range)#` mode:

```
SW1-OFFICE(config)# interface range fastEthernet 0/1 - 6
SW1-OFFICE(config-if-range)# switchport mode access
SW1-OFFICE(config-if-range)# switchport access vlan 10
```

If you assign a port to a VLAN that **does not exist**, the switch creates it for you and tells you so:

```
SW1-OFFICE(config-if)# switchport access vlan 20
% Access VLAN does not exist. Creating vlan 20
```

This is convenient, but the new VLAN gets the name `VLAN0020`: it is better to create it first, with the right name.

<a id="es-l27-01"></a>
**Worked example · ES-L27-01** · the VLANs of `SW1-OFFICE` on the test bench

On the bench, the technician has connected four test PCs: two to ports Fa0/1 and Fa0/2 (office), and two to ports Fa0/11 and Fa0/12 (storeroom). Ports Fa0/1–Fa0/6 are intended for the office. Fa0/11 and Fa0/12 are only for this test: when the storeroom switch arrives (L28), the storeroom devices will go there.

```
SW1-OFFICE> enable
SW1-OFFICE# configure terminal
SW1-OFFICE(config)# vlan 10
SW1-OFFICE(config-vlan)# name OFFICE
SW1-OFFICE(config-vlan)# vlan 20
SW1-OFFICE(config-vlan)# name STOREROOM
SW1-OFFICE(config-vlan)# vlan 30
SW1-OFFICE(config-vlan)# name GARAGE
SW1-OFFICE(config-vlan)# vlan 40
SW1-OFFICE(config-vlan)# name GUEST
SW1-OFFICE(config-vlan)# vlan 99
SW1-OFFICE(config-vlan)# name MGMT
SW1-OFFICE(config-vlan)# exit
SW1-OFFICE(config)# interface range fastEthernet 0/1 - 6
SW1-OFFICE(config-if-range)# description OFFICE
SW1-OFFICE(config-if-range)# switchport mode access
SW1-OFFICE(config-if-range)# switchport access vlan 10
SW1-OFFICE(config-if-range)# exit
SW1-OFFICE(config)# interface range fastEthernet 0/11 - 12
SW1-OFFICE(config-if-range)# description STOREROOM TEST
SW1-OFFICE(config-if-range)# switchport mode access
SW1-OFFICE(config-if-range)# switchport access vlan 20
SW1-OFFICE(config-if-range)# end
SW1-OFFICE# copy running-config startup-config
```

Three things to notice:

- from one VLAN's configuration mode you can go straight to the next VLAN with another `vlan` command, without `exit`;
- VLAN 99 is already there: you created it in L25, together with the management SVI. Repeating `vlan 99` and `name MGMT` changes nothing and does not give an error;
- `description` does not change how the port works: it is a label for whoever reads the configuration, and you will see it in `show interfaces status` and in `show running-config`.

**The reasoning in brief:** first the VLANs with their names, then the ports with `switchport mode access` and `switchport access vlan`, and finally the save command.

> **Common mistake · Forgetting `switchport mode access`.** The port works anyway, which is why this mistake goes unnoticed: with a PC connected, it behaves like an access port. But if one day someone connects a switch that asks for a trunk, the port can become a trunk and carry **all** the VLANs to someone who should not see them. Always write the two commands together.

<a id="q-l27-03"></a>
**Stop and try · Q-L27-03** · *put in order*

Port Fa0/7 is already an access port (`switchport mode access`) in VLAN 10. Put the commands in order to move it to VLAN 30, which already exists, and save. Start from privileged EXEC mode.

- **A.** `copy running-config startup-config`
- **B.** `configure terminal`
- **C.** `switchport access vlan 30`
- **D.** `interface fastEthernet 0/7`
- **E.** `end`

<details>
<summary>Feedback</summary>

**Correct order: B, D, C, E, A.**

First global configuration mode, then the interface, where a new `switchport access vlan` replaces the old one; `end` takes you back to privileged EXEC mode, where you save. If you had entered `copy running-config startup-config` in interface configuration mode, the switch would have rejected it: you save from privileged EXEC mode (or, from a configuration mode, with `do copy running-config startup-config`).

</details>

> **Break.** If you need one, stop here. When you come back, answer these: how many broadcast domains does one VLAN create? Which two commands does an access port need?

---

<a id="l27_5"></a>
## 27.5 Checking: who is in which VLAN

Configuring is half the job; the other half is **checking**. You need three commands, all from privileged EXEC mode.

**`show vlan brief`: the list of VLANs and their ports.**

```
SW1-OFFICE# show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/7, Fa0/8, Fa0/9, Fa0/10
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/23, Fa0/24, Gi0/1
                                                Gi0/2
10   OFFICE                           active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6
20   STOREROOM                        active    Fa0/11, Fa0/12
30   GARAGE                           active
40   GUEST                            active
99   MGMT                             active    Fa0/22
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
```

How to read it:

- each entry is a VLAN, with its **number**, **name**, **status**, and the **access ports** that belong to it, whether they are up or down;
- VLANs 30 and 40 exist but have no ports: that is fine, you will use them later. VLAN 99 has Fa0/22, the port for the technician's laptop that you configured in L25;
- the ports you have not touched are all in VLAN 1. You will take care of them in L29;
- the entries for 1002–1005 are always there (in Packet Tracer their status may appear as `active`).

One detail that will be useful in L28: `show vlan brief` lists only **access** ports. A port that is working as a trunk disappears from this list.

**`show interfaces … switchport`: a port's ID card.**

```
SW1-OFFICE# show interfaces fastEthernet 0/1 switchport
Name: Fa0/1
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 10 (OFFICE)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
…
```

The lines to look at for now:

- **Administrative Mode**: the mode **you configured** (`static access` = `switchport mode access`);
- **Operational Mode**: the mode the port is **working in right now**. If the port is shut down or has no cable, you see `down` here;
- **Access Mode VLAN**: the port's VLAN, with its name in parentheses;
- **Voice VLAN**: the VLAN for phones, which you will configure in L29.

The lines about *trunking* and the *native VLAN* will make sense in L28.

**`show mac address-table`: the MAC address table, VLAN by VLAN.** After a few pings between the test PCs:

```
SW1-OFFICE# show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

  10    0001.4290.1a3b    DYNAMIC     Fa0/1
  10    0060.2f84.7c11    DYNAMIC     Fa0/2
  20    00d0.97a1.5e02    DYNAMIC     Fa0/11
  20    0090.0c3b.88d4    DYNAMIC     Fa0/12
```

The **Vlan** column, which always said 1 in L12, now means something: each MAC address is learned **inside** a VLAN. If the technician's laptop has sent traffic recently, you will also find an entry with VLAN 99 and Fa0/22. A real switch adds some `STATIC` entries at the top: the addresses it uses for itself. With `show mac address-table vlan 10` you see only the entries for VLAN 10.

<a id="f-l27-02"></a>
**Figure 27.2**

![Front panel of the switch SW1-OFFICE: ports 1 to 6 are blue, in the office VLAN 10; ports 11 and 12 are orange, in the storeroom VLAN 20; port 22 is dark gray, in the management VLAN 99; all the others are light gray, in the default VLAN 1.](../figure/L27/F-L27-02.svg)

The ports of `SW1-OFFICE` after ES-L27-01: six ports for the office, two test ports for the storeroom, one for the technician's laptop, and all the others still in VLAN 1.

Now the answer to **P-L27-01**: it is **D**. The PC on Fa0/1 wants to reach `192.168.10.167`, which it considers **local** (same `/27` network, L13), so it sends an ARP request as a broadcast (L20). But the broadcast enters VLAN 10 and stays there; the PC on Fa0/11, in VLAN 20, never receives it, and nobody replies. The ping fails. Having addresses on the same network (**A**) is not enough if the switch keeps the PCs in two VLANs. A gateway (**C**) would not help: the PC considers the destination local and would not even use it; besides, going from one VLAN to another takes a router, and there isn't one. The switch does not forward anything between ports in different VLANs, unicast frames included (**B**). This is the experiment you will do in the lab, and it shows the key point: **VLANs really do separate devices**, whatever their IP addresses are.

> **In the real world · The management SVI lives in a VLAN.** In L25 you gave `SW1-OFFICE` the address `192.168.10.226/28` on the `Vlan99` interface. Now you know what that means: the switch has a virtual “port” **inside VLAN 99**. You can reach it from a device in VLAN 99 or, from Part V on, through a router. And the `Vlan99` interface is `up` only if VLAN 99 exists and at least one active port carries it: right now Fa0/22, with the technician's laptop, is what keeps it up. If you unplug the laptop, there is no active port left in VLAN 99, and `show ip interface brief` shows `up` / `down` (or `down` / `down`). From L28 on, a trunk will also do this job.

<a id="q-l27-04"></a>
**Stop and try · Q-L27-04** · *read an output*

Read this excerpt and answer: which VLAN is the port in, and what state is it in now?

```
SW1-OFFICE# show interfaces fastEthernet 0/5 switchport
Name: Fa0/5
Switchport: Enabled
Administrative Mode: static access
Operational Mode: down
…
Access Mode VLAN: 10 (OFFICE)
```

- **A.** VLAN 10; the port is configured as an access port, but right now it is shut down or has no cable.
- **B.** VLAN 1; the port is a trunk that is down.
- **C.** VLAN 10; the port is an active trunk.
- **D.** No VLAN: a port that is `down` does not belong to any VLAN.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: `Administrative Mode: static access` and `Access Mode VLAN: 10`; `Operational Mode: down` says that the port is not working at the moment (at the garage this port is intended for the server, which is not on the bench yet).
- **B.** The VLAN is clearly shown: 10, not 1. And the configured mode is access.
- **C.** `static access` is not a trunk.
- **D.** The port stays assigned to VLAN 10 even when it is down: `show vlan brief` lists it anyway.

</details>

---

<a id="l27_6"></a>
## 27.6 Moving, removing, deleting

**Moving a port** from one VLAN to another takes a single command: a new `switchport access vlan` replaces the previous one. **To put it back in VLAN 1**, use `no switchport access vlan`.

**To delete a VLAN**, use `no vlan 20`. This is where you find the best-known VLAN trap: the ports that were in VLAN 20 do **not go back** to VLAN 1. They stay assigned to VLAN 20, which no longer exists, and become **inactive**: no traffic gets through. They disappear from every entry in `show vlan brief`, as if they did not exist; `show interfaces … switchport` shows `Access Mode VLAN: 20 (Inactive)`, and `show interfaces status` reports the port as `inactive`. As soon as you create VLAN 20 again, they start working again.

VLAN 1 and VLANs 1002–1005, on the other hand, cannot be deleted: the switch answers with a message such as `% Default VLAN 1 may not be deleted.`

> **Common mistake · “I deleted the VLAN and the ports went dead”.** Before you delete a VLAN, move its ports. And if a colleague complains about a port that “doesn't let anything through”, although the cable is good and the port is not shut down, use `show interfaces … switchport` to check that its VLAN still exists.

<a id="cg-l27-01"></a>
**Guided case · CG-L27-01** · the port that does not show up

On Friday the technician tidies up the bench and deletes VLAN 20: “the storeroom will have its own switch anyway”. On Monday you connect a test PC to Fa0/11: the cable is good and the port is not shut down, but the PC cannot ping PC-STO2 on Fa0/12. Fill in the blanks.

1. You look for Fa0/11 in `show vlan brief`: do you find it in the entry for VLAN **____**? In fact, **____**.
2. `show interfaces fastEthernet 0/11 switchport` shows `Access Mode VLAN:` **____**.
3. The ports of a deleted VLAN **____** to VLAN 1: they stay **____**.
4. The quickest solution, if you still need the VLAN: **____**. If you no longer need it: **____**.

<details>
<summary>Feedback</summary>

1. It is not in **any** entry: the ports of a deleted VLAN disappear from `show vlan brief`.
2. `20 (Inactive)`.
3. They **do not go back** to VLAN 1; they stay **inactive**, assigned to a VLAN that does not exist.
4. Create the VLAN again with `vlan 20` and `name STOREROOM`, and the two ports start working again. If you no longer need it: move the ports to another VLAN, or to the “parking” VLAN you will create in L29.

</details>

<a id="q-l27-05"></a>
**Stop and try · Q-L27-05** · *true or false*

“After `no vlan 30`, the ports that were in VLAN 30 automatically go back to VLAN 1 and keep working.”

<details>
<summary>Feedback</summary>

**False.** They stay assigned to VLAN 30, which no longer exists: they become **inactive** and do not forward traffic until you create the VLAN again or move them.

</details>

---

<a id="l27_7"></a>
## 27.7 Lab: your first VLANs

<a id="a-l27-01"></a>
**Activity · A-L27-01** · two VLANs on `SW1-OFFICE`

Build the test bench from ES-L27-01 in Packet Tracer, starting from the switch you have already configured.

1. **The topology.** Open `L25_ssh.pkt` and save it right away as `L27_vlan.pkt`: it already contains `SW1-OFFICE`, with management in VLAN 99 and the technician's laptop on Fa0/22. (Do not start from `L26_interfacce.pkt`: there, Fa0/1 is taken by `SW-TEST`.) Add four **PCs** and name them `PC-OFF1`, `PC-OFF2`, `PC-STO1`, and `PC-STO2`. Use copper **straight-through** cables (*Copper Straight-Through*) to connect PC-OFF1 to Fa0/1, PC-OFF2 to Fa0/2, PC-STO1 to Fa0/11, and PC-STO2 to Fa0/12. When you click the switch with the cable selected, the list of ports appears; with the automatic cable, Packet Tracer would choose the port for you. Wait for the green lights.
2. **The addresses** (*Desktop* tab → *IP Configuration*): PC-OFF1 `192.168.10.165`, PC-OFF2 `192.168.10.166`, mask `255.255.255.224`; PC-STO1 `192.168.10.194`, PC-STO2 `192.168.10.195`, mask `255.255.255.240`. No gateway. These are test addresses, taken from the networks in the plan: you will remove them before the migration.
3. **Before the VLANs.** Ping PC-OFF2 from PC-OFF1, then PC-STO2 from PC-STO1. Write down the results.
4. **The VLANs.** In the switch's CLI tab, log in as the user `student` with the passwords from L25, then enter the configuration from ES-L27-01 (you can skip the `description` commands).
5. **The check.** `show vlan brief`; `show interfaces fastEthernet 0/11 switchport`. Do they match 27.5?
6. **The pings** from step 3 again. Then `show mac address-table`.
7. **The experiment from P-L27-01.** Change the address of PC-STO1 to `192.168.10.167`, mask `255.255.255.224`: now PC-STO1 and PC-OFF1 are on the **same IP network**. From PC-OFF1, ping `192.168.10.167`.
8. **The proof.** On the switch, put Fa0/11 in VLAN 10 and repeat the ping from step 7. Then put Fa0/11 back in VLAN 20 and give PC-STO1 its address `192.168.10.194/28` again.
9. **Save** the switch configuration (`copy running-config startup-config`) and the file `L27_vlan.pkt`.

<details>
<summary>What to expect</summary>

3. Both pings work: the ports of all four PCs are still in VLAN 1. (A ping between PC-OFF1 and PC-STO1 would not work even now: they are on different **IP networks** and there is no router.)
5. The outputs match the ones in 27.5. In Packet Tracer, the entries for 1002–1005 may show `active`.
6. The pings inside each VLAN work as before. In the MAC address table you find the PCs' MAC addresses with their VLAN, 10 or 20. If an entry is missing, that PC has not sent any frames recently: run the ping again.
7. **The ping fails** (*Request timed out*): same IP network, different VLANs. In *Simulation* mode you would see PC-OFF1's ARP request reach only PC-OFF2.
8. With Fa0/11 in VLAN 10 the ping **works**: the VLAN is the only thing you changed. This proves that the port decides, not the address.

If a ping fails right after you change a port's VLAN, wait about thirty seconds and try again: the port may need a little time before it lets frames through, just as when you plug in the cable.

If a ping keeps failing when it should work, check in this order: green lights, the right port (hover over the cable to see the names), the port's VLAN (`show vlan brief`), and the PC's address and mask.

</details>

<a id="a-l27-02"></a>
**Activity · A-L27-02** · a variation without instructions

In the file `L27_vlan.pkt`, add two test PCs for the workshop floor (VLAN 30, network `192.168.10.208/28`) on ports Fa0/13 and Fa0/14, with addresses of your choice on the right network. Avoid the first host, which will be the gateway, and `.210`, which the plan reserves for the diagnostic station. Use a command to check that the ports are in VLAN 30, and a ping to check that the two PCs can talk to each other. Then use a ping to show that they **cannot** reach the office PCs.

<details>
<summary>What to expect</summary>

One solution: `interface range fastEthernet 0/13 - 14`, `switchport mode access`, `switchport access vlan 30`; PCs with `192.168.10.211/28` and `192.168.10.212/28` (mask `255.255.255.240`). `show vlan brief` shows Fa0/13 and Fa0/14 in the entry for VLAN 30. The ping between them works; the ping to `192.168.10.165` fails, for two reasons at once: a different IP network with no gateway, and a different VLAN with no router. In L36 you will add the router that lets traffic pass between VLANs, only where you want it to.

The technician's laptop, in VLAN 99, is also separated from everyone else, for the same reason.

</details>

<a id="ct-l27-01"></a>
**Your turn · CT-L27-01** · the gym (fictional case)

The “Corpo Libero” gym has a single 24-port switch and wants three groups: the reception desk (4 PCs, one printer), the cameras (6), and the entrance turnstiles (2). Choose three VLAN numbers and three names, assign the port ranges, and write the complete commands, starting from privileged EXEC mode, plus the command you would use to check the result. What would you do with the ports that are left over?

<details>
<summary>Solution</summary>

One solution (the numbers are a choice: what matters is being consistent and not using VLAN 1):

```
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name RECEPTION
Switch(config-vlan)# vlan 20
Switch(config-vlan)# name CAMERAS
Switch(config-vlan)# vlan 30
Switch(config-vlan)# name TURNSTILES
Switch(config-vlan)# exit
Switch(config)# interface range fastEthernet 0/1 - 5
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
Switch(config-if-range)# interface range fastEthernet 0/6 - 11
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20
Switch(config-if-range)# interface range fastEthernet 0/12 - 13
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 30
Switch(config-if-range)# end
Switch# copy running-config startup-config
Switch# show vlan brief
```

Five ports for the reception desk (4 PCs and the printer), six for the cameras, two for the turnstiles: 13 ports. The other 11 should not be left in VLAN 1 and enabled: anyone could plug in. In L29 you will learn to put them in a “parking” VLAN and shut them down. Each VLAN will then have its own IP network (L17 tells you how to size them).

</details>

---

<a id="l27_8"></a>
## 27.8 Explain it in your own words

<a id="e-l27-01"></a>
**Explain it in your own words · E-L27-01** · *open answer*

Explain to Marta, in 5–7 lines, why Giorgio's tablet will no longer see the office printer after the migration, even though both will be connected to the same switch. Use the words VLAN, port, and router.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the switch is divided into **VLANs**, groups of ports that behave like separate switches;
- says that the VLAN depends on the **port** (or, for Wi-Fi, on the network you connect to), not on the room;
- explains that the only way from one VLAN to another is through a **router**, where you decide what can pass.

**Example:** “The new switch is like a building divided into apartments: each group of ports is an apartment, and what is said in one cannot be heard in the others. The office printer will be in the ‘office’ apartment, and the storeroom will have its own. Giorgio's tablet will no longer hear the printer's announcements, so it won't see the printer in the list. If one day something needs to go from one apartment to another, the router will take care of it, and only for what we decide.”

</details>

---

<a id="l27_r2"></a>
## Summary

- A **VLAN** is a group of ports that behaves like a separate switch: it has its own **broadcast domain** and its own MAC address table. The only way from one VLAN to another is through a **Layer 3** device (L36).
- Design rule: **one VLAN = one broadcast domain = one IP subnet**.
- 12-bit **VID**: usable values **1–4094** (0 and 4095 are reserved). **VLAN 1** is the default and cannot be deleted; **1002–1005** are reserved; normal range 1–1005, extended range 1006–4094.
- To create: `vlan 10`, `name OFFICE`. To assign: `switchport mode access` and `switchport access vlan 10` (also with `interface range`). If the VLAN does not exist, `switchport access vlan` creates it, with the name `VLAN00xx`.
- To check: `show vlan brief` (access ports by VLAN), `show interfaces … switchport` (configured and operational mode, access VLAN), `show mac address-table` (Vlan column).
- `no vlan 20` leaves the ports **inactive** in VLAN 20; it does not put them back in VLAN 1.
- Do not put users in VLAN 1; unused ports will go into a parking VLAN, shut down (L29).

---

<a id="l27_v"></a>
## 27.9 Lesson quiz

Twelve questions; the last four review L12, L20, L17, and L11. Write down how sure you are of each answer, then check them in section 27.10.

<a id="v-l27-01"></a>
### V-L27-01 · single choice

What does a switch do with a broadcast that enters through an access port in VLAN 20?

- **A.** It floods it out all ports except the ingress port.
- **B.** It sends it to the router, which decides.
- **C.** It floods it only out the ports that carry VLAN 20, except the ingress port.
- **D.** It drops it: broadcasts do not cross VLANs.

<a id="v-l27-02"></a>
### V-L27-02 · single choice

In theory, how many VLANs can you use with a 12-bit VID?

- **A.** 4096
- **B.** 4094
- **C.** 1005
- **D.** 1024

<a id="v-l27-03"></a>
### V-L27-03 · find the mistake

A colleague wants to put port Fa0/8 in VLAN 40 and types:

```
SW1-OFFICE(config)# vlan 40
SW1-OFFICE(config-vlan)# switchport access vlan 40
```

What is wrong? Write the correct sequence.

<a id="v-l27-04"></a>
### V-L27-04 · read an output

In `show vlan brief`, the entry for VLAN 20 is `20   STOREROOM   active   Fa0/11`. You typed the commands to put Fa0/12 in VLAN 20 too, and its cable is unplugged. What can you conclude from the fact that Fa0/12 is missing?

- **A.** That this is normal: ports without a cable are not listed.
- **B.** That Fa0/12 is in VLAN 20 but disabled with `shutdown`.
- **C.** That VLAN 20 is full.
- **D.** That Fa0/12 is not assigned to VLAN 20: perhaps the command was applied to another port.

<a id="v-l27-05"></a>
### V-L27-05 · true or false, with reasons

“If two PCs have addresses on the same IP network and are connected to the same switch, they can definitely talk to each other.”

<a id="v-l27-06"></a>
### V-L27-06 · multiple choice

Which of these are good reasons to use VLANs? Select all the correct answers.

- **A.** To reduce the number of devices that each broadcast reaches.
- **B.** To separate groups of users without new cables or new switches.
- **C.** To increase the speed of the ports.
- **D.** To apply different rules to different groups, for example to guests.
- **E.** To eliminate the need for a router.

<a id="v-l27-07"></a>
### V-L27-07 · scenario

After `no vlan 10` on the switch, the office PCs can no longer communicate, not even with each other. Explain why, and give two ways to fix it.

<a id="v-l27-08"></a>
### V-L27-08 · matching

Match each command to what it shows.

| Command | What it shows |
| --- | --- |
| 1. `show vlan brief` | a. The configured and operational mode of a port, and its access VLAN |
| 2. `show interfaces fa0/3 switchport` | b. The learned MAC addresses, with their VLAN and port |
| 3. `show mac address-table` | c. The existing VLANs with their name, status, and access ports |

<a id="v-l27-09"></a>
### V-L27-09 · review L12 · single choice

Two switches without VLANs are connected to each other and to a single port on a router. How many broadcast domains do they form?

- **A.** One
- **B.** Two
- **C.** Three
- **D.** One for each switch port

<a id="v-l27-10"></a>
### V-L27-10 · review L20 · single choice

In the experiment from P-L27-01, which message from the PC on Fa0/1 does not reach the PC on Fa0/11, so that the ping fails from the very start?

- **A.** The DNS request.
- **B.** The unicast ARP reply.
- **C.** The broadcast ARP request.
- **D.** The ping itself, because PCs on the same network do not need ARP.

<a id="v-l27-11"></a>
### V-L27-11 · review L17 · calculation

VLAN 30 GARAGE has the network `192.168.10.208/28`. How many hosts can it have, which address is the broadcast address, and does `192.168.10.224` belong to this network?

<a id="v-l27-12"></a>
### V-L27-12 · review L11 · single choice

A PC connected to an access port in VLAN 10 sends a frame. What is in the Type field of the frame that leaves the PC, if it carries an IPv4 packet?

- **A.** `0x8100`, because the port is in a VLAN.
- **B.** `0x0800`: the PC sends a normal frame and knows nothing about the VLAN.
- **C.** `0x0806`.
- **D.** The VLAN number, 10.

---

<a id="l27_s"></a>
## 27.10 Explained solutions

<a id="s-v-l27-01"></a>
### Solution V-L27-01

**Correct answer: C.**

- **A.** This was the behavior without VLANs (L12): now flooding stays inside the VLAN.
- **B.** The switch does not send broadcasts to the router for a decision, and the router does not forward them anyway.
- **C.** Correct: the access ports in VLAN 20 and, if there are any, the links between switches that carry it (trunks, L28).
- **D.** It does not drop them: it floods them, but only inside their own VLAN.

Reread [27.2](#l27_2).

<a id="s-v-l27-02"></a>
### Solution V-L27-02

**Correct answer: B.**

- **A.** 4096 is the number of possible values with 12 bits (2^12), but 0 and 4095 are reserved.
- **B.** Correct: from 1 to 4094.
- **C.** 1005 is the upper limit of the normal range.
- **D.** 1024 would be 2^10: the VID has 12 bits.

Reread [27.3](#l27_3).

<a id="s-v-l27-03"></a>
### Solution V-L27-03

`switchport access vlan` is an **interface** command, not a command for VLAN configuration mode (the switch rejects it with an invalid command error). The step into the interface is missing, and so is `switchport mode access`:

```
SW1-OFFICE(config)# vlan 40
SW1-OFFICE(config-vlan)# name GUEST
SW1-OFFICE(config-vlan)# exit
SW1-OFFICE(config)# interface fastEthernet 0/8
SW1-OFFICE(config-if)# switchport mode access
SW1-OFFICE(config-if)# switchport access vlan 40
```

Reread [27.4](#l27_4).

<a id="s-v-l27-04"></a>
### Solution V-L27-04

**Correct answer: D.**

- **A.** `show vlan brief` lists access ports even if they are down or have no cable.
- **B.** A port disabled with `shutdown` also stays listed in its VLAN.
- **C.** A VLAN does not “fill up”: there is no maximum number of ports.
- **D.** Correct: if it is missing from the entry, it is not assigned to VLAN 20. The typical cause: the command was applied to another port, or was never entered. (With the cable plugged in there would be one more possibility: a port working as a trunk does not appear in `show vlan brief`, L28.) Check with `show interfaces fastEthernet 0/12 switchport`.

Reread [27.5](#l27_5).

<a id="s-v-l27-05"></a>
### Solution V-L27-05

**False.** If their ports are in **different VLANs**, the switch keeps them separate: the ARP request does not cross into the other VLAN, and the ping fails. The same IP network and the same switch are not enough: they also need to be in the same VLAN. This is the experiment in A-L27-01.

<a id="s-v-l27-06"></a>
### Solution V-L27-06

**Correct answers: A, B, D.**

- **A.** Correct: each broadcast stays in its own VLAN.
- **B.** Correct: you change VLANs with a command, on the same ports.
- **C.** The speed of a port does not depend on its VLAN.
- **D.** Correct: for example, guests can only reach the Internet.
- **E.** It is the opposite: for VLANs to talk to each other, you **need** a router (or a Layer 3 switch).

Reread [27.2](#l27_2).

<a id="s-v-l27-07"></a>
### Solution V-L27-07

The ports were in VLAN 10; when you delete the VLAN, they stay **assigned** to VLAN 10, which no longer exists, and become **inactive**: nothing gets through, not even between PCs in the same room. Ways to fix it: **create** VLAN 10 again (`vlan 10`, `name OFFICE`), and the ports start working again; or **move** the ports to another existing VLAN with `switchport access vlan`. Reread [27.6](#l27_6).

<a id="s-v-l27-08"></a>
### Solution V-L27-08

**1–c, 2–a, 3–b.** Reread [27.5](#l27_5).

<a id="s-v-l27-09"></a>
### Solution V-L27-09

**Correct answer: A.**

- **A.** Correct: without VLANs, switches extend the domain; the router creates one domain per interface in use, and here only one is in use.
- **B.** Two switches do not make two domains.
- **C.** There are no three boundaries here.
- **D.** One per port is the **collision** domain.

Reread [12.6 in L12](L12_switch.md#l12_6).

<a id="s-v-l27-10"></a>
### Solution V-L27-10

**Correct answer: C.**

- **A.** A ping to an IP address does not use DNS.
- **B.** The reply is never sent, because the request never arrived.
- **C.** Correct: the PC must first find the MAC address with a broadcast ARP request, and the broadcast stays in VLAN 10.
- **D.** Devices on the same network are exactly the ones that need ARP to reach each other.

Reread [20.3 in L20](L20_arp.md#l20_3).

<a id="s-v-l27-11"></a>
### Solution V-L27-11

A `/28` leaves 4 bits for hosts: 2^4 − 2 = **14 hosts** (from `.209` to `.222`). The broadcast address is **`192.168.10.223`**. `192.168.10.224` does **not** belong to this network: it is the start of the next block, the management network `192.168.10.224/28` (VLAN 99). Reread [17.4 in L17](L17_subnetting_3.md#l17_4).

<a id="s-v-l27-12"></a>
### Solution V-L27-12

**Correct answer: B.**

- **A.** `0x8100` indicates a VLAN tag, which is **not** present here: the PC knows nothing about VLANs. You will see the tag on trunks (L28).
- **B.** Correct: a normal frame with an IPv4 packet, Type `0x0800`.
- **C.** `0x0806` is ARP.
- **D.** The Type field does not contain VLAN numbers.

Reread [11.3 in L11](L11_ethernet_frame_mac.md#l11_3).

---

<a id="l27_k"></a>
## 27.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L27-01 | What is a VLAN? | A group of ports that behaves like a separate switch, with its own broadcast domain |
| K-L27-02 | VLAN, broadcast domain, and IP network: how are they related? | One VLAN = one broadcast domain = one IP subnet |
| K-L27-03 | What do you need for two VLANs to communicate? | A Layer 3 device: a router or a Layer 3 switch |
| K-L27-04 | Usable and reserved VLANs? | Usable 1–4094; 0 and 4095 reserved; 1002–1005 legacy; VLAN 1 cannot be deleted |
| K-L27-05 | Commands to create and name a VLAN? | `vlan 10` and `name OFFICE` |
| K-L27-06 | Commands for an access port? | `switchport mode access` and `switchport access vlan 10` |
| K-L27-07 | What does `show vlan brief` show? | The VLANs with their name, status, and access ports (not active trunks) |
| K-L27-08 | What happens to the ports after `no vlan 20`? | They stay in the nonexistent VLAN 20, inactive |
| K-L27-09 | Why should you always write `switchport mode access`? | To prevent the port from becoming a negotiated trunk (L28) |
| K-L27-10 | Where do many Cisco switches store their VLANs? | In the file `vlan.dat` in flash (because of VTP) |

---

<a id="l27_f"></a>
## Lesson sources

- IEEE Std 802.1Q-2022, *Bridges and Bridged Networks*: VLANs, 12-bit VID, reserved values 0 and 4095 (FFF).
- Cisco, *VLAN Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* (normal and extended VLANs, VLANs 1002–1005, `vlan.dat`, VTP).
- Cisco, *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)* (access ports, `switchport mode access`, default mode *dynamic auto*), and the *Layer 2 Configuration Guide* for IE3x00 (the “Access VLAN does not exist” message).
- Cisco Networking Academy, *Lab – Configure VLANs and Trunking* (SRWE 3.4.6): `show vlan brief` also lists access ports without a cable, but not trunk ports. <https://www.netacad.com/content/srwe/1.0/courses/content/m3/en-US/assets/3.4.6-lab---configure-vlans-and-trunking.pdf>.
- Cisco, *Troubleshooting WS-X6348 Module Port Connectivity* (document 29423, September 1, 2005): `inactive` status in `show interfaces status` when the VLAN no longer exists. <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/29423-162.pdf>.
- Cisco Networking Academy, Packet Tracer: ports of the 2960-24TT, behavior of `show vlan brief`.
- Cisco, official exam topics for 200-301 v2.0: objective 2.2.

The MAC addresses in the outputs are examples. The default port mode (*dynamic auto* or *dynamic desirable*), whether the VLANs appear in the running-config, and the exact messages vary between IOS models and versions: check them on your own device. The “Corpo Libero” gym in CT-L27-01 is a fictional case.

---

[← Lesson 26 · Interfaces: status, speed, duplex, and errors](L26_interfacce.md) · [Contents](../README.md#contents) · [Lesson 28 · 802.1Q trunks →](L28_trunk.md)
