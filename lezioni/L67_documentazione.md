<a id="l67"></a>
# Lesson 67 · Documentation and the life of a network

*Part X · Putting it all together*

| | |
| --- | --- |
| **Time** | About two and a half hours, lab included. The natural place for a break is after section 67.6. |
| **You need** | A notebook, any text editor for the templates in the lab in 67.10, and Packet Tracer for the second activity. |
| **Before this lesson** | [L66 Final project](L66_progetto_finale.md), [L33 CDP and LLDP](L33_cdp_lldp.md) (the diagram that lies), [L48 Configurations and software](L48_configurazioni_software.md), and [L62 Ansible](L62_ansible.md). |
| **CCNA v2.0 exam** | Reinforces 2.4 (troubleshooting with `show` commands, `ping`, and `traceroute`: here they become written procedures) and 5.5 (Ansible, used to collect the backups). Documentation and change management, in themselves, go **beyond** the exam. |

**By the end of this lesson, you will be able to:**

1. decide **what** to document and where to keep each piece of information, once only;
2. tell a **logical** diagram from a **physical** one, and check that they tell the truth;
3. keep the addressing plan, the inventory, and the labels in order;
4. write a **procedure** that someone else can follow under pressure;
5. prepare a **change**: request, risk, window, rollback plan, verification;
6. organize backups and versions of your configurations, and notice when the network moves away from the documents.

---

<a id="l67_1"></a>
## 67.1 Today's problem: two weeks without the technician

Thursday, June 15, 2028. Rossi Tires has been open for almost ten weeks, and the long line of cars waiting for a tire change is gone.

“My vacation starts on Monday,” says the technician. “Two weeks, back on July 3. In January you managed on your own for a week (L65). But now there are three sites.”

The technician hands you a bunch of keys and a graph-paper notebook. It is not the *Faults* one: it is older, with a bent cover. Inside is the history of the garage, written in a hurry: addresses crossed out and rewritten, arrows, an “ask Giorgio” from 2026. You leaf through it and find the page for `SW1-OFFICE`:

```
Fa0/20  wifi controller
Gi0/2   free
SRV log and ntp: .233
```

You check on the switch. The Wi-Fi controller is on Fa0/**21**: on Fa0/20 there is a camera. `Gi0/2` has not been free since you doubled the cable to the storeroom (L32): it is part of `Port-channel1`. And `.233` is the host `HV1`; the management server is `.234`.

The technician looks over your shoulder. “Ah, yes. That page is old. The right information is in my head.”

And from Monday, that head will be in the mountains.

<a id="l67_p"></a>
### Take a guess

<a id="p-l67-01"></a>
**Take a guess · P-L67-01** · *prediction*

Something stops working at night, and you have the documentation in your hands. Which situation is the **worst**?

- **A.** There is no diagram.
- **B.** There is a diagram, but it is drawn in pencil.
- **C.** There is a diagram, it is neat, and it contains a mistake that nobody has reported.
- **D.** There is a diagram, with a note: “port Fa0/20 to be checked”.

<a id="p-l67-02"></a>
**Take a guess · P-L67-02** · *prediction*

You have to change the configuration of a router in production. What must be ready **before** you type the first command?

- **A.** The way to go back.
- **B.** The message announcing that everything went well.
- **C.** The new diagram, already corrected with the change.
- **D.** The reload of the router.

The answers will come in sections 67.3 and 67.6.

<a id="l67_r"></a>
### What you need to know already

<a id="r-l67-01"></a>
**Quick check · R-L67-01**

You have a network diagram and want to know whether the links between the switches are still the same. Which two commands do you use, and what is their limit?

<details>
<summary>Feedback</summary>

`show cdp neighbors` and `show lldp neighbors`. The limit: they see only devices that **advertise themselves**. A PC or an unmanaged switch says nothing, and you discover it through the port status and the MAC address table. Reread [33.5 in L33](L33_cdp_lldp.md#l33_5).

</details>

<a id="r-l67-02"></a>
**Quick check · R-L67-02**

You want to take a running router back to yesterday's configuration. Why is it not enough to copy that file to the running-config, and what do you use instead?

<details>
<summary>Feedback</summary>

Copying to the running-config **adds** and overwrites lines, but does not remove the extra ones. `configure replace` makes the running-config the same as the file. Reread [48.5 in L48](L48_configurazioni_software.md#l48_5).

</details>

<a id="r-l67-03"></a>
**Quick check · R-L67-03**

In a playbook, what is the difference between `cisco.ios.ios_command` and `cisco.ios.ios_config`?

<details>
<summary>Feedback</summary>

The first **runs commands** in privileged mode and reads their output; the second **changes the configuration**, sending only the lines that are missing. Reread [62.7](L62_ansible.md#l62_7) and [62.8 in L62](L62_ansible.md#l62_8).

</details>

---

<a id="l67_2"></a>
## 67.2 What to write, and where

Documenting everything is impossible, and nobody would read it. The useful question is: **who** will open this page, and **at what moment**?

<a id="t-l67-01"></a>
**Table 67.1 · T-L67-01** · six documents, six questions

| Document | The question it answers | You open it when |
| --- | --- | --- |
| Logical diagram | where does the traffic go? which networks, which gateways? | a service cannot be reached |
| Physical diagram and port map | where does this cable go? | you are standing at the cabinet |
| Addressing plan | whose address is this? which one is free? | you add a device or read a log |
| Inventory | what device is this? version, warranty, location? | it breaks, or an update comes out |
| Procedures | what do I do, in what order? | there is a fault and you are in a hurry |
| Change log | what changed, when, why? | “it worked yesterday” |

Four rules apply to all of them.

1. **One fact, one place.** The address of the management server is in the addressing plan. The diagram can show it, but if the two disagree, the plan is right. When the same piece of data is copied in several places, each copy goes out of date on its own.
2. **Date and author** on every page. “Checked on June 15, 2028” tells you how much to trust it.
3. **Write down why, not only what.** You can read in the configuration that the cameras do not go out to the Internet. You cannot read there that this is **Marta's choice**, and not something someone forgot. Without that note, sooner or later somebody will “fix” it.
4. **If the network can tell you something by itself, ask the network.** Lists of VLANs and versions can be collected with a command. Reasons, contracts, and phone numbers cannot: that is where nothing can replace your pen.

The first rule has a name you saw in [61.7 in L61](L61_gestione_rete.md#l61_7): the **source of truth**.

<a id="q-l67-01"></a>
**Stop and try · Q-L67-01** · *single choice*

Which of these pieces of information can **not** be obtained from the devices, and so must be written down with more care?

- **A.** The IOS XE version of `R1-GARAGE`.
- **B.** The VLANs allowed on the `SW1-OFFICE` trunk Fa0/24.
- **C.** The VLAN 99 address of `SW-TIRES`.
- **D.** The reason why the store has only one router, and who accepted the risk.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** `show version` tells you.
- **B.** `show interfaces trunk` tells you.
- **C.** `show ip interface brief` tells you.
- **D.** Correct: no command shows a decision. If it is not written down, a year from now it will look like a design mistake.

</details>

---

<a id="l67_3"></a>
## 67.3 Logical diagram and physical diagram

These are two different drawings of the same network, and mixing them up gives you a page nobody can read.

- The **logical diagram** shows networks, VLANs, gateways, routing, and tunnels. It does not care which port the cable plugs into.
- The **physical diagram** shows devices, ports, cables, and cabinets. It does not care which subnet travels over the cable.

An example. `R1-GARAGE` and `SW1-OFFICE` are joined by **one** cable: on the physical diagram there is a single line, from G0/0/1 to Fa0/24. On the logical diagram there are **seven** lines, one for each VLAN for which R1 is the gateway. The opposite also happens: `SW1-OFFICE` and `SW2-STOREROOM` are joined by two **fiber** links on the physical drawing, which form just one for the network, `Port-channel1`. The type of cable is another thing that only the physical diagram tells you: if you bring a spare copper cable to that link, it is no help at all.

<a id="f-l67-01"></a>
**Figure 67.1**

![Two diagrams of the same network. The physical one shows the three switches, the router, and the individual cables with their ports. The logical one shows the router with seven networks, one per VLAN, and does not draw the switches.](../figure/L67/F-L67-01.svg)

The same network, two drawings: cables and ports on the left, networks and gateways on the right.

**A diagram must be put to the test.** Here is the answer to **P-L67-01**: it is **C**. Without a diagram (A) you lose time, but you know that you do not know, so you go and look. Pencil (B) does not make a drawing any less true. A “to be checked” note (D) is honest: it warns you. A neat but wrong diagram, on the other hand, confidently sends you to the wrong place, as at the Hotel Belvedere in L33.

The method is the one in [33.5](L33_cdp_lldp.md#l33_5): one line at a time, compared with the output, with a result. For the notebook page:

```
SW1-OFFICE# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW2-STOREROOM    Gig 0/1           151             S I    …         Gig 0/1
SW2-STOREROOM    Gig 0/2           151             S I    …         Gig 0/2
SW3-GARAGE       Fas 0/23          138             S I    …         Gig 0/1
R1-GARAGE        Fas 0/24          165             R S I  …         Gig 0/0/1
WLC-GARAGE       Fas 0/21          127             H      …         Gig 0/0/1
…
```

<a id="cg-l67-01"></a>
**Guided case · CG-L67-01** · the notebook against the switch

Complete the table with the output above and with what you know about the network.

| Line in the notebook | What the network says | Result | Correction |
| --- | --- | --- | --- |
| `Fa0/20 wifi controller` | the neighbor `WLC-GARAGE` is on **____** | **____** | **____** |
| `Gi0/2 free` | on `Gi0/2` there is the neighbor **____** | **____** | **____** |
| `SRV log and ntp: .233` | CDP does **not** help: the servers do not advertise themselves. You check with **____** | **____** | **____** |

<details>
<summary>Feedback</summary>

| Line in the notebook | What the network says | Result | Correction |
| --- | --- | --- | --- |
| `Fa0/20 wifi controller` | **Fa0/21** | wrong | controller on Fa0/21; a camera on Fa0/20 |
| `Gi0/2 free` | **`SW2-STOREROOM`**, port Gi0/2 | out of date | member of `Port-channel1` (L32) |
| `SRV log and ntp: .233` | `show ip arp` on R1 to get the MAC address, then `show mac address-table` on SW1 for the port; or the `logging host` and `ntp server` lines of the devices | wrong | `SRV-MGMT` is `.234`, Fa0/9; `.233` is `HV1`, Fa0/5. Also, it is not the server that gives the **time**: it is `R1-GARAGE`, `192.168.10.237` (L46) |

</details>

> **Common mistake · The drawing that says everything.** A diagram with every port, every address, and every ACL can no longer be read. If you have to follow a line with your finger to find a piece of information, move it to a **table** and leave only the shape in the drawing.

---

<a id="l67_4"></a>
## 67.4 The addressing plan

The addressing plan is often called **IPAM** (*IP Address Management*). This is also the name of the programs that keep it in a database; for three sites a table is enough, as long as there is only **one**.

<a id="t-l67-02"></a>
**Table 67.2 · T-L67-02** · the networks of the three sites on June 15, 2028

| Site | VLAN | Name | IPv4 network | Gateway | IPv6 prefix (`2001:db8:4f2a:…::/64`) |
| --- | --- | --- | --- | --- | --- |
| Garage | 10 | OFFICE | `192.168.10.160/27` | .161 | `1010` |
| Garage | 20 | STOREROOM | `192.168.10.192/28` | .193 | `1030` |
| Garage | 30 | GARAGE | `192.168.10.208/28` | .209 | `1020` |
| Garage | 40 | GUEST | `192.168.10.0/25` | .1 | `1040` |
| Garage | 50 | VOICE | `192.168.11.0/26` | 192.168.11.1 | `1070` |
| Garage | 60 | CAMERAS | `192.168.11.64/27` | 192.168.11.65 | — |
| Garage | 99 | MGMT | `192.168.10.224/28` | .225 | `1050` |
| Body shop | — | LAN | `192.168.10.128/27` | .129 | `1060` |
| Link | — | garage–body shop | `192.168.10.240/30` | — | `10f0` |
| Link | — | `Tunnel1`, backup for the body shop | `192.168.10.244/30` | — | — |
| Link | — | `Tunnel2`, Rossi Tires | `192.168.10.248/30` | — | `10f1` |
| WAN | — | garage, provider | `198.51.100.36/30` | .38 (provider) | `2001:db8:4f2a::/64` |
| WAN | — | body shop, second line | `192.0.2.128/30` | .129 (provider) | — |
| WAN | — | Rossi Tires, provider | `192.0.2.64/30` | .65 (provider) | — |
| — | — | **free** | `192.168.10.252/30` | — | — |
| — | — | **free** | `192.168.11.96/27`, `192.168.11.128/25` | — | — |
| Rossi Tires | 10 | COUNTER | `192.168.30.160/28` | .161 | `10a1` |
| Rossi Tires | 20 | STOREROOM | `192.168.30.176/28` | .177 | `10a2` |
| Rossi Tires | 30 | FITTING | `192.168.30.192/28` | .193 | `10a3` |
| Rossi Tires | 40 | GUEST | `192.168.30.0/25` | .1 | `10a4` (reserved) |
| Rossi Tires | 60 | CAMERAS | `192.168.30.208/28` | .209 | — |
| Rossi Tires | 99 | MGMT | `192.168.30.128/27` | .129 | `10a9` |
| Rossi Tires | 50 | VOICE, **reserved** | `192.168.30.224/28` | — | — |
| Rossi Tires | — | **free** | `192.168.30.240/28` | — | — |

At the garage, the gateway is the HSRP **virtual** address; the real addresses of R1 and R2 are the last two hosts of each network (L42). The addresses of the WAN lines are assigned by the provider: they belong in the plan, but you do not decide them.

The **free** rows matter as much as the others: without them, anyone looking for space has to redo the calculation, and can get it wrong. A second level lists, for each network, the individual **static** addresses. For VLAN 10 at the garage:

| Address | Assigned to | Where |
| --- | --- | --- |
| `192.168.10.161` | virtual gateway | R1 and R2 |
| `.170` | shop software (VM) | `HV1`, SW1 Fa0/5 |
| `.171` | printer | SW1 Fa0/6 |
| `.173` | network drive for the evening backups | **SW2** Fa0/4 |
| `.175`–`.188` | DHCP pool | R1 |
| `.189`, `.190` | R1, R2 | – |
| `.162`–`.169`, `.172`, `.174` | **free** | – |

The drive is a good example of what people forget: it is on the office network, but it is in the storeroom. You do not copy down the DHCP leases: they change by themselves, and `show ip dhcp binding` tells you what they are.

<a id="es-l67-01"></a>
**Worked example · ES-L67-01** · an address for the new sensor

During the vacation, a temperature sensor arrives for the garage's cabinet. It is supposed to go in VLAN 99, with a static address.

1. **The network.** `192.168.10.224/28`: hosts from `.225` to `.238`, 14 in all.
2. **Who is there.** `.225` virtual gateway; `.226`–`.228` switches; `.229`–`.231` access points; `.232` controller; `.233` `HV1`; `.234` `SRV-MGMT`; `.235` laptop of whoever is using the service port (the consultant or the technician); `.236` `AUTOMATION`; `.237` and `.238` the two routers.
3. **The count.** 1 + 3 + 3 + 1 + 1 + 1 + 1 + 1 + 2 = **14**. Full.
4. **The temptation.** The service port has been shut down for weeks: “I'll use `.235`, it doesn't answer ping anyway”. The day someone reopens that port, two devices will have the same address, in the middle of an emergency.
5. **The choice.** The sensor is not a device you administer: all it needs is a network where `SRV-MGMT` can reach it, for example one of the free addresses in VLAN 10. Or you design a larger management network in `192.168.11.96/27`, which is free. That is a real change, which touches ACLs and devices: you do **not** do it during the vacation. You write the request, and it waits until July.

**The reasoning in brief:** “it does not answer ping” does not mean “free”. An address is free when the **plan** says it is free.

<a id="q-l67-02"></a>
**Stop and try · Q-L67-02** · *single choice*

The garage needs a new `/30` point-to-point link. Reading T-L67-02, which network do you suggest?

- **A.** `192.168.10.244/30`
- **B.** `192.168.10.252/30`
- **C.** `192.168.10.250/30`
- **D.** `192.168.30.224/30`

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** This is the `Tunnel1` network. It is rarely needed, and that is exactly why someone might think it is free.
- **B.** Correct: it is marked as free, and 252 is a multiple of 4.
- **C.** This is not a network address: 250 is not a multiple of 4. It is the address of `R-TIRES` on `Tunnel2`.
- **D.** This is a slice of the block reserved for voice at Rossi Tires: reserved does not mean free.

</details>

---

<a id="l67_5"></a>
## 67.5 Inventory and labels

The **inventory** (*asset inventory*) lists the equipment. You need it at two moments: when something breaks, and when the vendor publishes a security advisory and you have to know within a minute whether it affects you.

<a id="t-l67-03"></a>
**Table 67.3 · T-L67-03** · an extract from the inventory (serial numbers, contracts, and expiration dates are invented)

| Name | Model | Serial number | Software | Location | Management | Support until |
| --- | --- | --- | --- | --- | --- | --- |
| `R1-GARAGE` | Cisco ISR 1000 Series | EXAMPLE-0001 | IOS XE 17.12.04 | office cabinet, U4 | 192.168.10.237 | February 28, 2030 |
| `R2-GARAGE` | Cisco ISR 1000 Series | EXAMPLE-0002 | IOS XE 17.12.04 | storeroom cabinet | 192.168.10.238 | March 31, 2030 |
| `R-BODYSHOP` | Cisco ISR 1000 Series | EXAMPLE-0003 | to be recorded | body shop, office | 192.168.10.129 | January 31, 2030 |
| `SW1-OFFICE` | Cisco Catalyst 24-port PoE | EXAMPLE-0011 | IOS XE 17.12.04 | office cabinet, U5 | 192.168.10.226 | October 31, 2029 |
| `R-TIRES` | Cisco ISR 1000 Series | EXAMPLE-0021 | IOS XE 17.12.04 | Rossi Tires, back room | 192.168.30.129 | March 31, 2031 |
| `SW-TIRES` | Cisco Catalyst 24-port PoE | EXAMPLE-0022 | IOS XE 17.12.04 | Rossi Tires, back room | 192.168.30.130 | March 31, 2031 |

You can read the serial number and the model with `show version` and `show inventory`, without unscrewing anything. The “**to be recorded**” cell is intentional: a gap you admit is better than data you made up.

**Labels.** A label connects the object in your hand to a row in a table. Three habits:

- **On the cable, at both ends**, write **both** endpoints: `SW1 Fa0/24 <> R1 G0/0/1`. If you are left holding just one end, you know where the other one goes.
- **On the device**, its name, the same as the hostname. Never the password, and not the address either if the cabinet is somewhere customers walk past.
- **In the configuration**, the `description`: it is the label you can read remotely, without going to the cabinet. Write what is there and where, not “PC port”.

<a id="f-l67-02"></a>
**Figure 67.2**

![A cable with a label at each end, the port description in the configuration, and the row in the port map all show the same link, from SW1 Fa0/24 to R1 G0/0/1.](../figure/L67/F-L67-02.svg)

The same information in three places that must agree: the label on the cable, the `description` on the port, the row in the table.

<a id="q-l67-03"></a>
**Stop and try · Q-L67-03** · *single choice*

An advisory comes out: a security flaw affects IOS XE releases earlier than 17.12.04. Which document tells you which devices to check?

- **A.** The inventory.
- **B.** The logical diagram.
- **C.** The addressing plan.
- **D.** The label on the cable.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: it has the model and version of every device. And the “to be recorded” cell for `R-BODYSHOP` tells you where to start.
- **B.** It shows networks and gateways, not versions.
- **C.** It tells you where to connect, but not what is running there.
- **D.** It tells you where the cable goes.

</details>

---

<a id="l67_6"></a>
## 67.6 Changing without breaking

Most faults in a healthy network come after a **change**. The purpose of *change management* is not to prevent changes: it is to make them in such a way that you notice a mistake at once and can go back.

The sheet in [48.7 in L48](L48_configurazioni_software.md#l48_7) already did this, for a software upgrade. Now you extend it to any change, in five parts.

1. **Request.** Who is asking, what they want to achieve, and by when. It is the requirement from L66, on a small scale.
2. **Risk.** What can break, and for whom? Two questions: *how likely is it* and *how much does it hurt*.
3. **Window.** When, for how long, who has been told, and **at what time you stop**.
4. **Rollback plan.** The exact steps for returning to the previous state, already written and, if possible, already tried.
5. **Verification.** The tests, with the expected result written beforehand. Those for the new thing, and those for the **old** things that must still work. Then you save, make a backup, and update the documents.

<a id="t-l67-04"></a>
**Table 67.4 · T-L67-04** · how much to prepare

| | Affects a single workstation | Affects a VLAN or a service | Affects a whole site or remote management |
| --- | --- | --- | --- |
| **Done many times before** | standard procedure, one line in the change log | short sheet, outside working hours | full sheet, window |
| **New** | short sheet | full sheet, lab test | full sheet, lab test, someone **on site** |

<a id="es-l67-02"></a>
**Worked example · ES-L67-02** · one more PC at the counter

On Friday morning Nadia writes: “From Monday we have one more person at the counter. The PC is here, I need a network outlet.” The sheet:

| Item | Content |
| --- | --- |
| **Request** | Nadia, June 16, 2028. A sixth PC in VLAN COUNTER, ready on Monday, June 19, at 8:30 |
| **Change** | `SW-TIRES` **Fa0/10**: from PARKING (998, shut down) to COUNTER (10), with the same protections as ports 1–5 |
| **Addresses** | the COUNTER pool has 12 places, 5 in use: enough |
| **Risk** | low. It touches a port that is shut down; the possible mistake is typing on the wrong port. Mitigation: copy the number from the table and read `show interfaces status` **first** |
| **Window** | Friday, June 16, 13:00–13:30, lunch break. Nadia has been told. If it is not working by 13:20, we go back |
| **Rollback** | Fa0/10: first `shutdown`, then `switchport access vlan 998` and `description FREE`; finally, remove with `no` the protections that were added (port security, snooping limit, RA guard, PortFast, BPDU guard). Do not touch the other ports |
| **Verification** | the PC gets an address in `.163`–`.174`; it opens the shop software; it prints. A PC that was already there still works |
| **Closing** | `copy running-config startup-config`; backup on the server; port map; label on the outlet |

The commands, prepared beforehand:

```
SW-TIRES# show interfaces FastEthernet0/10 status
SW-TIRES# configure terminal
SW-TIRES(config)# interface FastEthernet0/10
SW-TIRES(config-if)# description COUNTER
SW-TIRES(config-if)# switchport access vlan 10
SW-TIRES(config-if)# switchport port-security
SW-TIRES(config-if)# switchport port-security maximum 1
SW-TIRES(config-if)# switchport port-security mac-address sticky
SW-TIRES(config-if)# switchport port-security violation restrict
SW-TIRES(config-if)# ip dhcp snooping limit rate 10
SW-TIRES(config-if)# ipv6 nd raguard attach-policy PORTS-HOST
SW-TIRES(config-if)# spanning-tree portfast
SW-TIRES(config-if)# spanning-tree bpduguard enable
SW-TIRES(config-if)# no shutdown
```

`switchport mode access` is not there because the port has had it since the project (L66).

**The reasoning in brief:** ten minutes of paperwork for five minutes of work. It seems like too much, until you get the port number wrong and shut down the label printer, which is on Fa0/9.

Here is the answer to **P-L67-02**: it is **A**. The final message (B) is written after the tests. The diagram (C) is corrected once the change has succeeded: if you go back, a diagram corrected in advance would lie. The reload (D) is not part of most changes. The way back, on the other hand, must be prepared while you are calm, not while the phone is ringing.

> **Common mistake · “While I'm at it.”** While you are working on Fa0/10 you notice a wrong `description` on another port, and an ACL that could be tidied up. Don't do it. Every extra thing changes the risk, and if something then goes wrong you no longer know which one caused it. Make a note: it is a **new request**.

<a id="q-l67-04"></a>
**Stop and try · Q-L67-04** · *single choice*

From the garage, you have to change the ACL `MGMT-VTY` on `R-TIRES`, the one that decides who gets in over SSH. At the store there is nobody who knows networks. Which rollback plan is best?

- **A.** If something goes wrong, I go back in over SSH, from the same session or a new one, and correct the line.
- **B.** I ask Marta to send the technician on Monday.
- **C.** I save, enter `reload in 15`, change the ACL, and test from a **second** session; if I get in, I cancel the reload.
- **D.** I make the change in the evening, with the store closed, when nobody is using the network.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** This is exactly the path that a mistake would close.
- **B.** It leaves the router unmanageable for days.
- **C.** Correct: if you lock yourself out, after 15 minutes the router restarts with the saved configuration, that is, the old one. If you get in, you enter `reload cancel`, and only then do you save. You test from a new session, keeping the first one open. (On IOS XE, if you have configured `archive`, there is also `configure terminal revert timer 15`, which goes back without a reload: [48.5](L48_configurazioni_software.md#l48_5).)
- **D.** The time of day reduces the disruption, not the risk. And in the evening there is nobody there to connect a console cable.

</details>

**The vacation is a closed window.** You agree on a simple rule with Marta: from June 19 to July 3 you make only **standard** changes, such as a port, and urgent repairs. Everything else gets written down and waits. Companies call this a **change freeze**.

Urgent repairs have their sheet too: you fill it in **afterward**, but you do fill it in. Otherwise the temporary solution of a Sunday night becomes a permanent mystery.

> **Break.** Stop here if you like. When you start again, without looking: what are the five parts of a change? What is the difference between “reserved” and “free” in the addressing plan? What do you write on a cable label?

---

<a id="l67_7"></a>
## 67.7 Procedures: instructions for people in a hurry

An **operating procedure** (*runbook*) tells you what to do when you see a symptom. You write it with a cool head for someone who will read it under stress: maybe you, six months from now.

A good procedure has:

- a title that is a **symptom**, not a cause: “Rossi Tires cannot open the shop software”, not “IKE failure”;
- steps that contain **one** command, **one** expected result, and **what to do** if the result is different;
- the point at which to **stop** and call someone, with the number;
- the date it was last tried out.

<a id="t-l67-05"></a>
**Table 67.5 · T-L67-05** · procedure “Rossi Tires cannot open the shop software”

| Step | Do this | If it goes as expected | Otherwise |
| --- | --- | --- | --- |
| 1 | Ask Nadia: does an Internet site open? And the shop software on **another** PC? | the Internet works, the shop software does not on any PC: step 2 | no Internet: procedure “Rossi Tires line”. Only one PC: the problem is that PC |
| 2 | From the garage's office, open the shop software | it opens: the problem is the path, step 3 | it does not open: server problem, on `HV1` |
| 3 | R1: `show ip ospf neighbor` | `3.3.3.3` is **missing**: step 4 | it is there, in FULL: the tunnel works. Look at the ACLs, step 6 |
| 4 | R1: `ping 192.0.2.66` | it replies: the line is there, the tunnel is not. Step 5 | no reply: the line or the store's router. Ask Nadia whether `R-TIRES` is on, then call the provider |
| 5 | R1: `show crypto ikev2 sa` and `show interfaces Tunnel2` | SA in `READY` and interface `up`: look at the logs on both sides | no SA: compare with the last recorded change |
| 6 | `R-TIRES`: `show access-lists PRODUCTION-IN` (applies to the STOREROOM and FITTING VLANs: the COUNTER VLAN has no ACL) | the matches on line 40 (HTTPS) go up: the traffic gets through | the matches on line 60 (`deny`) go up: who has changed their address? |

**A limit you should know:** with the tunnel down, you can **not** get into `R-TIRES` from the garage. SSH from the Internet is closed on purpose. Someone has to be there with a laptop and the console cable, which is kept in the store's cabinet.

You recognize the method: these are the commands you already use for troubleshooting, put in order, from the symptom to the cause. The procedure does not make you more skilled; it keeps you from skipping step 1 at seven in the morning.

<a id="q-l67-05"></a>
**Stop and try · Q-L67-05** · *find the mistake*

This is a step from a procedure written in a hurry: “4. Check the router and, if something is wrong, fix it.” Find at least three flaws and rewrite it.

<details>
<summary>Feedback</summary>

Flaws: it does not say **which** router; “check” is not a command; there is no **expected** result; “something is wrong” leaves everything to luck; “fix it” authorizes a change without a sheet; it does not say when to stop.

One way to rewrite it: “4. On `R1-GARAGE`, enter `show ip route 0.0.0.0`. Expected: via `198.51.100.38`. If the route is missing, check G0/0/0 with `show interfaces GigabitEthernet0/0/0`; if it is `down`, call the provider (number and contract code in the inventory). Do not change the configuration.”

</details>

---

<a id="l67_8"></a>
## 67.8 Backups, versions, and drift

In L48 you learned to make a backup. Now the problem is different: eight devices at three sites, and nobody who remembers to do it every week.

**What you need to keep:**

| What | Where it is today | Watch out for |
| --- | --- | --- |
| Router and switch configurations | `SRV-MGMT`, plus `archive` in flash on R1 and R2 | they do not contain RSA keys or, normally, SNMPv3 users with authentication (L47, L48) |
| IOS XE images in use | `SRV-MGMT` | with their hash, so that you can verify them |
| Configuration of `WLC-GARAGE` | exported to the server | without it, the access points have nobody to manage them |
| VMs `shopapp` and `AUTOMATION` | backups of the VMs on the network drive in the storeroom, `192.168.10.173` | a snapshot on the same host is **not** a backup |
| The documents from this lesson | the same folder, **plus** a printed copy | if the network is down, the server with the instructions cannot be reached |

An encrypted copy of everything leaves the building every week. If the cabinet floods, `SRV-MGMT` floods with it.

### Collecting the backups with Ansible

The `AUTOMATION` VM already connects to the switches (L62). You add to the inventory the groups `site_routers` (the four routers) and `tires_switches` (`SW-TIRES`), with the same connection variables, and you write `backups.yml`:

```yaml
- name: Back up the configurations
  hosts: garage_switches:tires_switches:site_routers
  gather_facts: false

  tasks:
    - name: Save the running-config to one file per device
      cisco.ios.ios_config:
        backup: true
        backup_options:
          dir_path: ./backups
          filename: "{{ inventory_hostname }}.cfg"
```

- `hosts` names three groups, separated by colons.
- `backup: true` downloads the running-config to the **control node**. Without `lines`, the module changes nothing on the device.
- The file name is **always the same**. It looks like a mistake: the new backup overwrites the old one. Another tool keeps the history.

That tool is **Git**, which you saw in L61: it keeps every version of a group of files with its date, author, and reason.

**The first time**, in the `backups` folder, you create the repository and hand all the files over to it: `git init`, then the name and email as in the [activity in L61](L61_gestione_rete.md#a-l61-02), `git add .`, and `git commit -m "First backup"`. **When you add a device**, after the first collection you hand its file over to Git too: `git add SW-TIRES.cfg` and `git commit -m "Added SW-TIRES"`. If you skip this step, `git diff` and `git commit -am` ignore the new file: they look only at the ones Git already knows.

Then, **after every collection**:

```
user@automation:~/ansible-garage/backups$ git diff
…
--- a/SW2-STOREROOM.cfg
+++ b/SW2-STOREROOM.cfg
@@ -71,10 +71,9 @@ interface FastEthernet0/9
  shutdown
 !
 interface FastEthernet0/10
- description FREE
- switchport access vlan 998
+ description temporary
+ switchport access vlan 20
  switchport mode access
- shutdown
 !
…
user@automation:~/ansible-garage/backups$ git commit -am "Weekly backup of June 16, 2028"
```

The line with `@@` says where in the file we are (after port 9); the lines with no sign have not changed. The lines with `-` were there before, those with `+` are there now: the same language as `show archive config differences`.

### Drift

Read the output again. On `SW2-STOREROOM`, port Fa0/10 was shut down and parked; now it is on, in the storeroom's VLAN, “temporary”. In the change log there is nothing.

It is the **drift** that L61 talked about: the network moves away from what is written, one “temporary” fix at a time. When you find a difference, ask three questions:

1. **Is it recorded?** If so, all is well: the backup confirms the change.
2. **If not, who did it and why?** TACACS+ accounting ([54.6 in L54](L54_aaa.md#l54_6)) tells you which user entered the command and when. Here it is the consultant, on Tuesday, June 13, to try out a handheld.
3. **Do we make it official or remove it?** Either it becomes a real change, with its own sheet, or you go back to what is written. The third way, “let's leave it and see”, is drift.

Giorgio confirms: the handheld is already back in its place. The port is shut down and parked again, and a line goes into the change log.

<a id="f-l67-03"></a>
**Figure 67.3**

![A cycle in five steps: request, change, verification, backup, comparison. If the comparison shows a difference that was not recorded, you find out who made it, then make it official or undo it.](../figure/L67/F-L67-03.svg)

The cycle that keeps the network and the documents together: request and sheet, change, verification, backup, comparison; at the exit, the change log.

> **Under the hood · Noise in the differences.** The first lines of a running-config contain the date of the last change, and they change even when the rest is the same. Collection tools let you ignore lines like those. It is worth doing: if every file turns out to be “different” every week, after a month nobody looks anymore.

> **Common mistake · The backup nobody has tried.** A backup that nobody has ever restored is just a hope. Once every six months, take one, load it onto a spare device or in the lab, and see what is missing. You will discover, for example, that the SNMPv3 user is not there.

---

<a id="l67_9"></a>
## 67.9 Secrets and the handover

Good documentation is also a perfect map for a thief. Two rules.

**Secrets are kept somewhere else.** In the documents you write **where** a password is, never the password. “User `emergency` on R1: envelope 3, Marta's safe; last checked June 15, 2028.” Everyday passwords are kept in a shared **password manager**, with a personal login for each person. And remember that **configurations** are confidential material too: they contain hashes, TACACS+ keys, and the pre-shared key of the VPN. The backups folder does not go into a public Git repository, or into an email.

**Access is personal and has an end.** You have your user, the consultant has another. When people leave, their account is disabled the same day, like that of the seasonal worker in L51. If there was a shared password, it is changed that day.

### The handover

Passing the network on to someone is called a **handover**. It is not “I sent you the folder”. It is a test: the person taking over **does** the work, the person handing over **watches**.

<a id="t-l67-06"></a>
**Table 67.6 · T-L67-06** · the handover on Friday, June 16

| No. | The person taking over shows that they can… | Done |
| --- | --- | --- |
| 1 | log in to every device with their **own** user | yes, 8 out of 8 |
| 2 | find a randomly chosen cable on the diagram and then in the cabinet | yes |
| 3 | open the envelope of the `emergency` user, use it from the console, and seal another one with a new password | yes, on `SW3-GARAGE` |
| 4 | restore a configuration on a spare switch | yes; the SNMPv3 user was missing, added to the procedure |
| 5 | say who to call for each line, with the contract number | yes |
| 6 | read the open tasks and the accepted risks | yes |
| 7 | say what they must **not** touch until July 3 | yes |

Row 6 is the one that is almost always missing. At the garage, on June 16, this is the list:

- the garage's VLAN 99 is **full**: it needs a redesign, in July;
- `R2-GARAGE` has no exit to the Internet: if R1 stops, the Internet and the links to the other sites stop too (a choice, L42);
- Rossi Tires has only one router and one switch (risk accepted by Marta, February 28, 2028);
- if the garage's Internet line goes down, Rossi Tires loses the shop software (known limit, L66);
- R1's line has no inbound filter for IPv6 (open task, L66);
- when the body shop is on its backup line, Rossi Tires cannot reach it (known limit, L66);
- software version of `R-BODYSHOP` to be recorded.

The eight devices in row 1 are four routers (R1, R2, R-BODYSHOP, R-TIRES) and four switches (SW1, SW2, SW3, SW-TIRES).

> **In the real world · “It's in my head.”** People who keep everything in their head are usually not trying to hide it: they are just behind with their work. But the effect is the same, and it has a joking name, the *bus factor*: how many people have to be missing before the work stops. At the garage, until yesterday, it was one. From today it is two, and there is a document.

On Friday evening the technician gives you back the graph-paper notebook. On the cover are the words: “SUPERSEDED — see documentation folder, June 16, 2028”. It does not get thrown away: it gets closed.

---

<a id="l67_10"></a>
## 67.10 Lab: the garage's documentation

### The templates

Copy these templates into a text file. They are in **Markdown**, the same simple format this book is written in: they are easy to read even without any special program, and Git keeps their versions. The title of each page is in bold.

```markdown
**DEVICE SHEET · <name>**
Checked on: <date>   by: <name>

| Item | Value |
| --- | --- |
| Model / serial number | |
| Software | |
| Location | |
| Management address | |
| Role (one sentence) | |
| Secrets: where | |
| Not obvious (choices, exceptions) | |
```

```markdown
**PORT MAP · <name>**
Checked on: <date>   by: <name>   with: <commands>

| Port | Connected to | Type | VLAN | Notes |
| --- | --- | --- | --- | --- |
| | | | | |
```

```markdown
**CHANGE no. <year-number> · <title>**

| Item | Content |
| --- | --- |
| Request (who, why, by when) | |
| Change (devices, lines) | |
| Risk (likely? how much does it hurt? how do I reduce it?) | |
| Window and stop time | |
| Rollback plan | |
| Verification: new thing / old things | |
| Closing: saved, backup, documents, labels | |
| Result and date | |
```

<a id="a-l67-01"></a>
**Activity · A-L67-01** · Lab: the page for `SW1-OFFICE`

Write the **device sheet** and the **port map** for `SW1-OFFICE`, using the templates. You have three sources: these notes, the output in 67.3, and the lessons in the book (above all [29.8 in L29](L29_bordo_rete.md#l29_8)). You work on paper, or on your own lab if you have one. The *Name* column is the `description`, and IOS cuts it off when it does not fit in the column: that is why the ones for Fa0/5 and Fa0/24 are incomplete, even if the second one looks complete: it has lost the port name at the end.

```
SW1-OFFICE# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     DESK TEL+PC        connected    10         a-full  a-100 …
Fa0/2     DESK TEL+PC        connected    10         a-full  a-100 …
Fa0/3     DESK TEL+PC        connected    10         a-full  a-100 …
Fa0/4     DESK TEL+PC        connected    10         a-full  a-100 …
Fa0/5     HV1 trunk VLAN 10  connected    trunk      a-full  a-100 …
Fa0/6     PRINTER            connected    10         a-full  a-100 …
Fa0/7     AP1 OFFICE         connected    99         a-full  a-100 …
Fa0/8     AP3 WAITING ROOM   connected    99         a-full  a-100 …
Fa0/9     SRV-MGMT           connected    99         a-full  a-100 …
Fa0/10    FREE               disabled     998        auto    auto  …
…
Fa0/16    NVR CAMERAS        connected    60         a-full  a-100 …
Fa0/17    CAMERA 1           connected    60         a-full  a-100 …
Fa0/18    CAMERA 2           connected    60         a-full  a-100 …
Fa0/19    CAMERA 3           connected    60         a-full  a-100 …
Fa0/20    CAMERA 4           connected    60         a-full  a-100 …
Fa0/21    WLC-GARAGE         connected    trunk      a-full  a-100 …
Fa0/22    Service port       disabled     998        auto    auto  …
Fa0/23    SW3-GARAGE         connected    trunk      a-full  a-100 …
Fa0/24    Trunk to R1-GARAGE connected    trunk      a-full  a-100 …
Gi0/1     Po1 to SW2         connected    trunk      a-full  a-1000 1000BaseSX SFP
Gi0/2     Po1 to SW2         connected    trunk      a-full  a-1000 1000BaseSX SFP
```

1. Fill in the device sheet. In the “not obvious” row, put **at least four** things that an outsider would not understand from the configuration alone.
2. Fill in the port map, grouping identical ports together.
3. Write the “checked with” line: which commands give you each column?
4. Mark the information that you can **not** verify from these outputs.
5. Only at the end, compare with the solution.

<details>
<summary>What to expect</summary>

**DEVICE SHEET · SW1-OFFICE**
Checked on: June 16, 2028, by: you

| Item | Value |
| --- | --- |
| Model / serial number | Cisco Catalyst 24-port PoE / EXAMPLE-0011 |
| Software | IOS XE 17.12.04 |
| Location | office cabinet, U5 |
| Management address | 192.168.10.226/28, VLAN 99, gateway .225 |
| Role | the garage's main switch: primary spanning tree root, connects R1, the shop software, and the Wi-Fi controller |
| Secrets: where | user `emergency`: envelope in Marta's safe; personal users: TACACS+ on `SRV-MGMT` |
| Not obvious | see below |

**Not obvious:**

1. The native VLAN of the trunks is **999**, but on **Fa0/21** it is **99**: the controller sends its own management traffic untagged (L50). Do not “correct” it.
2. On **Fa0/23** there is **root guard**: if SW3 claims to be the root, the port blocks on purpose (L31, L32).
3. **Fa0/22** is shut down, but it is not just any port: it is the service port. It is reopened in VLAN 99 for as long as it is needed, then parked again.
4. The cameras' ports have CDP and LLDP **turned off**: if the cameras do not appear among the neighbors, that is normal.
5. VLAN 99 has no free addresses.
6. You configure `Gi0/1` and `Gi0/2` **on** `Port-channel1`, never one at a time (L32). They use multimode **fiber** (L37): the spare part is a 1000BASE-SX SFP module, and both ends need the same type.
7. Every evening, the backups to the network drive `192.168.10.173`, which is on **SW2** Fa0/4, travel over that channel: the drive is not on a port of this switch, but if the channel stops, the backups stop too.

**PORT MAP · SW1-OFFICE**

| Port | Connected to | Type | VLAN | Notes |
| --- | --- | --- | --- | --- |
| Fa0/1–4 | desks: a phone, and a PC behind the phone | access | 10, voice 50 | PoE; Fa0/4 has been Paola's since January 2028 (L65) |
| Fa0/5 | `HV1` | trunk | native 999; 10, 99 | shop software VM `.170` and `AUTOMATION` `.236` |
| Fa0/6 | printer `.171` | access | 10 | entry in the ARP ACL |
| Fa0/7, Fa0/8 | AP1 `.229`, AP3 `.231` | access | 99 | PoE, local mode |
| Fa0/9 | `SRV-MGMT` `.234` | access | 99 | |
| Fa0/10–15 | nothing | access | 998 | shut down |
| Fa0/16 | NVR `192.168.11.70` | access | 60 | |
| Fa0/17–20 | cameras `.71`–`.74` | access | 60 | PoE |
| Fa0/21 | `WLC-GARAGE` `.232` | trunk | native **99**; 10, 20, 30, 40, 99 | exception; trusted for snooping and DAI |
| Fa0/22 | service port | access | 998 | shut down |
| Fa0/23 | `SW3-GARAGE` Gi0/1 | trunk | native 999 | root guard; trusted for snooping and DAI |
| Fa0/24 | `R1-GARAGE` G0/0/1 | trunk | native 999 | trusted for snooping and DAI |
| Gi0/1–2 | `SW2-STOREROOM` Gi0/1–2 | trunk | native 999 | `Port-channel1`, LACP; multimode fiber; `Po1` trusted for snooping and DAI |

**Checked with:** `show interfaces status` (ports, status, VLANs), `show interfaces trunk` (native and allowed VLANs), `show cdp neighbors` (neighbors), `show etherchannel summary`, `show mac address-table` (servers and printer).

**Cannot be verified from these outputs:** the native and allowed VLANs (the output says only “trunk”); the voice VLAN (you need `show interfaces switchport`); ports Fa0/11–15, left out with “…”; the model, the serial number, and the location. If you took them from the book, write “from the design, to be checked”.

**Check your work:** the content can be arranged differently. It is good if an outsider can answer these questions without asking you anything: “which port does the shop software go through?”, “can I use Fa0/10?”, “why does Fa0/21 have a different native VLAN?”.

</details>

<a id="a-l67-02"></a>
**Activity · A-L67-02** · Drift, in Packet Tracer

Packet Tracer does not have `archive`, `configure replace`, or Ansible. You make the backups with a TFTP server and compare by eye: that is enough to understand the mechanism. TFTP is not used in production, because it transmits in plaintext (L48).

1. Reopen the lab from L66 and add a Server-PT (`192.168.30.140/27`, gateway `.129`) on `SW-TIRES` Fa0/22, in place of the PC `SERVICE`. TFTP service on.
2. `SW-TIRES# copy running-config tftp:`, name `sw-tires-before.cfg`.
3. Ask someone (or do it yourself, and let a day go by) to change **three** lines on `SW-TIRES` without telling you which ones.
4. Find the three differences **only** with `show` commands and your port map.
5. For each one, write the line for the change log: what changed, whether you make it official or undo it, and why.
6. Take the switch back to the backup: `copy tftp: startup-config`, then `reload` **without** saving. Check SSH.

<details>
<summary>What to expect</summary>

- In step 4, the useful commands are `show interfaces status`, `show interfaces trunk`, `show vlan brief`, and `show running-config`. Without a port map you could not say which state is the right one: that is the point of the exercise.
- In step 6, if you answer `yes` to the question about saving, the wrong running-config overwrites the startup-config you have just restored.
- After the reload, the VLAN assignments and the ports are those of the backup. The VLANs created on 2960 switches are stored in `vlan.dat`, not in the text file: if one had been deleted, you have to create it again by hand. The RSA keys should still be there, because the device is the same; on a **new** switch, SSH would not start until you generate them.

</details>

<a id="ct-l67-01"></a>
**Your turn · CT-L67-01** · Nadia's phones

On June 27 Nadia writes: “I've changed my mind about the phones. Two are arriving on July 10, one for the counter and one for the back room. Can you get everything ready today?” Fill in the change sheet and decide **when** to do it. Voice already has a place in the Rossi Tires plan.

<details>
<summary>Solution</summary>

| Item | Content |
| --- | --- |
| **Request** | Nadia, June 27, 2028. Two IP phones, in service from July 10, 2028 |
| **Change** | `SW-TIRES`: VLAN 50 VOICE; `switchport voice vlan 50` on two ports, one at the counter and one in the back room; 50 in the VLANs allowed on Fa0/24; snooping and DAI extended to VLAN 50; the port security maximum raised to **2** MAC addresses (3 if the phone appears in two VLANs). `R-TIRES`: subinterface `.50` with `192.168.30.225/28`, VOICE pool, inbound ACL; if the phone system is on the Internet, also `ip nat inside` on `.50` and a line in `access-list 1` |
| **Addresses** | `192.168.30.224/28`, already reserved: gateway .225, pool from .226 to .238. In the plan it goes from “reserved” to “active” |
| **Risk** | medium: it touches the **trunk** of the whole site. The classic mistake is typing `switchport trunk allowed vlan 50` without **`add`**: only 50 would still be allowed, and the store would stop |
| **Window** | **not today**: there is a freeze until July 3, and the change is not urgent. Proposal: Wednesday, July 5, from 13:00 to 14:00, stop at 13:45 |
| **Rollback** | backup of the configuration before starting; `reload in 30` on the switch; reverse commands already written |
| **Verification** | new: a test phone gets an address in `.226`–`.238` and makes a call. Old: a PC at the counter, a handheld, the guest Wi-Fi, the cameras, the tunnel |
| **Closing** | saving, backup, addressing plan, port map, labels, logical diagram |

PoE is enough: to the 121.6 W from L66 you add two phones, for example class 2, with 7 W reserved for each: 135.6 W.

**Also correct:** preparing the commands on the 27th and trying them out in Packet Tracer. Preparing is not changing.

</details>

---

<a id="l67_11"></a>
## 67.11 Explain it in your own words

<a id="e-l67-01"></a>
**Explain it in your own words · E-L67-01** · *open answer*

Marta's cousin sees the sheet for Fa0/10 and laughs: “A form with eight rows to turn on a network outlet? I can do it in thirty seconds.” Reply in 6–8 lines. Admit the part that is true.

<details>
<summary>Criteria and sample answer</summary>

**Criteria.** The answer:

- admits that for one port the sheet must be short, and that useless bureaucracy exists;
- separates the time the change takes from the time it takes to find and repair a mistake;
- mentions the rollback plan or the verification of the old things;
- says who needs the sheet **afterward**.

**Example.** “You're right, the outlet takes thirty seconds to turn on, and in fact the sheet is only a few rows. But if I get the number wrong, I shut down the label printer, and the people at the store don't know why. The sheet forces me to look at what is on that port before I touch it, and to write down how to go back. And then it stays: six months from now, when someone asks why port 10 is on, the answer will be there, even if I'm on vacation. If I were changing the trunk for the whole site, the sheet would be longer, because a mistake would hurt more.”

</details>

---

<a id="l67_r2"></a>
## Summary

- Document for the **people who will read**, and for the moment when they will read. One fact in one place only, with date and author; write down the **reasons**.
- **Logical diagram**: networks, gateways, tunnels. **Physical diagram**: devices, ports, cables. You check them with CDP, LLDP, port status, and the MAC address table.
- **Addressing plan**: networks in use, **reserved**, and **free**. “It does not answer ping” does not mean free.
- **Inventory**: model, serial number, version, location, support. **Labels** at both ends of every cable.
- **Change**: request, risk, window with a stop time, rollback plan, verification. One thing at a time.
- **Procedures**: they start from a symptom; every step has a command, an expected result, and an “otherwise”.
- **Backups**: collected by Ansible, versioned with Git, kept off site too, **tried out**. Comparing them reveals **drift**.
- **Secrets** stay out of the documents. The **handover** is a practical test, and it includes open tasks and accepted risks.

On July 3 the technician will be back. Until then you have two quiet weeks, or almost: it is the right moment to test yourself with a complete practice exam.

---

<a id="l67_v"></a>
## 67.12 Lesson quiz

Twelve questions; the last four review earlier lessons. The solutions are in section 67.13.

<a id="v-l67-01"></a>
### V-L67-01 · single choice

Which piece of information belongs in a **logical** diagram?

- **A.** The blue cable goes into port Fa0/23.
- **B.** VLAN 30 has the gateway `192.168.10.209`.
- **C.** The switch is in position U5 of the cabinet.
- **D.** The router has the serial number EXAMPLE-0001.

<a id="v-l67-02"></a>
### V-L67-02 · multiple choice (more than one correct answer)

You restore a router's saved running-config file on a new router. What do you **not** get back?

- **A.** The static routes.
- **B.** The RSA keys for SSH.
- **C.** The named ACLs.
- **D.** SNMPv3 users with authentication, such as `panel`.
- **E.** The IOS XE image.

<a id="v-l67-03"></a>
### V-L67-03 · single choice

`show archive config differences` and the change log do not agree: on the switch there is an open port that nobody has recorded. What is the first step?

- **A.** Shut it down again immediately.
- **B.** Update the diagram, so that everything matches.
- **C.** Ignore it if the users do not complain.
- **D.** Find out who opened it and why, for example with TACACS+ accounting.

<a id="v-l67-04"></a>
### V-L67-04 · put in order

Put the steps of a change in the right order.

- **A.** Update the port map and the change log.
- **B.** Run the tests, old and new.
- **C.** Write the request, the risk, and the rollback plan.
- **D.** Save the configuration and make a backup of it.
- **E.** Make a backup of the current configuration and apply the change in the window.

<a id="v-l67-05"></a>
### V-L67-05 · read an output

The weekly backup of `R-TIRES`, compared with the previous one, shows:

```
 ip access-list extended GUEST-IN
- 60 deny ip any 192.168.0.0 0.0.255.255
  70 permit ip 192.168.30.0 0.0.0.127 any
```

What has changed, what effect does it have, and how urgent is it?

<a id="v-l67-06"></a>
### V-L67-06 · single choice

Where do you write the password of the `emergency` user?

- **A.** In an envelope in a safe; the documents say where it is.
- **B.** In the device sheet, at the bottom.
- **C.** In the `description` of a free port.
- **D.** On a label inside the cabinet, which is always locked.

<a id="v-l67-07"></a>
### V-L67-07 · true or false, with reasons

“If there is a rollback plan and it is a good one, you can make three independent changes in the same window to save time.”

<a id="v-l67-08"></a>
### V-L67-08 · scenario

On Sunday evening the power supply of `SW1-OFFICE` fails. You have a spare switch of the same model, empty. List, in order, the documents you open and what you need each one for.

<a id="v-l67-09"></a>
### V-L67-09 · review L33 · single choice

`show cdp neighbors` shows no neighbor on the port of a camera at Rossi Tires, yet the camera works. Why?

- **A.** The camera is faulty.
- **B.** The port is a trunk.
- **C.** CDP has been turned off on that port on purpose.
- **D.** CDP works only between routers.

<a id="v-l67-10"></a>
### V-L67-10 · review L48 · single choice

`R-TIRES` works, but its configuration contains extra lines added yesterday. You have the good file in flash. Which command takes the router back to **exactly** how it was, without a reload?

- **A.** `configure replace flash:good.cfg`
- **B.** `copy flash:good.cfg running-config`
- **C.** `copy running-config flash:good.cfg`
- **D.** `copy startup-config running-config`

<a id="v-l67-11"></a>
### V-L67-11 · review L62 · single choice

You want to know what a playbook would change on the switches, without changing anything. How do you run it?

- **A.** With `--ask-pass`.
- **B.** With `--limit SW1-OFFICE`.
- **C.** With `save_when: modified`.
- **D.** With `--check`.

<a id="v-l67-12"></a>
### V-L67-12 · review L66 · single choice

With `Tunnel2` down, SSH from the garage to `192.0.2.66` fails, even though the store's Internet line works. Is it a fault?

- **A.** Yes: the default route is missing on R1.
- **B.** No: `INTERNET-IN` drops new TCP connections from outside.
- **C.** Yes: the router's RSA keys have expired and must be generated again.
- **D.** No: SSH works only with IPv6.

---

<a id="l67_s"></a>
## 67.13 Explained solutions

<a id="s-v-l67-01"></a>
### Solution V-L67-01

**Correct answer: B.**

- **A.** Port and cable: physical diagram.
- **B.** Correct: network and gateway, whatever the cable is.
- **C.** Location: physical diagram or inventory.
- **D.** Inventory.

Reread [67.3](#l67_3).

<a id="s-v-l67-02"></a>
### Solution V-L67-02

**Correct answers: B, D, E.**

- **A.** They are lines in the configuration: they come back.
- **B.** Correct: you generate them again with `crypto key generate rsa`.
- **C.** These are in the configuration too.
- **D.** Correct: IOS does not show users with authentication, such as our `panel`, in the running-config; they have to be created again.
- **E.** Correct: it is a separate file, to be kept on its own with its hash.

Reread [67.8](#l67_8) and [48.4 in L48](L48_configurazioni_software.md#l48_4).

<a id="s-v-l67-03"></a>
### Solution V-L67-03

**Correct answer: D.**

- **A.** You could interrupt legitimate work. If you suspect an intrusion you do shut it down immediately, but even then you should know what you are shutting down.
- **B.** You turn an unknown change into an approved one.
- **C.** A port left open for no reason bothers nobody: that is exactly the problem.
- **D.** Correct: then you decide whether to make it official or undo it.

Reread [67.8](#l67_8).

<a id="s-v-l67-04"></a>
### Solution V-L67-04

**Correct order: C, E, B, D, A.**

First the sheet, then the backup and the change, then the tests. You save **after** the tests: until you save, the startup-config is still the good one. You update the documents once the result is certain.

<a id="s-v-l67-05"></a>
### Solution V-L67-05

Line 60 of `GUEST-IN` has disappeared: the one that denied traffic to all the `192.168` networks. Line 70 now lets the guests through to the counter, the shop software, and the garage. A security requirement is violated (R5 in L66): it is **urgent**, even during the freeze. You put the line back (`60 deny ip any 192.168.0.0 0.0.255.255` in the ACL's configuration mode), test from a guest phone, fill in the sheet, and use accounting to find out who removed it and why.

<a id="s-v-l67-06"></a>
### Solution V-L67-06

**Correct answer: A.**

- **A.** Correct: the documentation gives the place, not the secret. After the password has been used, it is changed.
- **B.** The sheet gets printed, copied, and read by several people.
- **C.** The `description` appears in every backup of the configuration and in SNMP queries.
- **D.** The electrician and the cleaners open the cabinet too.

<a id="s-v-l67-07"></a>
### Solution V-L67-07

**False.** If something is wrong after the three changes, you do not know which one caused it, and going back means undoing all of them, including the two good ones. It is better to make one, verify it, then decide whether there is time for the second. Reread [48.7 in L48](L48_configurazioni_software.md#l48_7).

<a id="s-v-l67-08"></a>
### Solution V-L67-08

A good sequence: the **procedure** “replacing a switch”, if there is one; the **inventory**, for the model, version, and support; the **backup of the configuration**, to load onto the spare switch (from the console: `SRV-MGMT` is connected to the very switch that failed, so you need the copy kept off the server); the **port map** and the **labels**, to put each cable back in its place; the note on **secrets**, for the `emergency` user; the list of what the backup does not contain (VLANs, RSA keys, SNMPv3 users); at the end, the **acceptance testing** sheet and the **change log**. The detail that matters: if your only backup is on a server you can reach only through the broken device, you do not have a backup.

<a id="s-v-l67-09"></a>
### Solution V-L67-09

**Correct answer: C.**

- **A.** It works, as the question says.
- **B.** It is an access port, in VLAN 60; and CDP works on trunks too.
- **C.** Correct: `no cdp enable`, and LLDP turned off, toward a device that does not need to know anything about the network. This should be written in the device sheet.
- **D.** CDP works on switches, routers, phones, and other Cisco devices.

Reread [33.6 in L33](L33_cdp_lldp.md#l33_6).

<a id="s-v-l67-10"></a>
### Solution V-L67-10

**Correct answer: A.**

- **A.** Correct: it adds what is missing **and removes** what is extra.
- **B.** It merges: the extra lines stay.
- **C.** It goes in the opposite direction and destroys the good file.
- **D.** This merges too; and the startup-config might already contain the wrong lines.

Reread [48.5 in L48](L48_configurazioni_software.md#l48_5).

<a id="s-v-l67-11"></a>
### Solution V-L67-11

**Correct answer: D.**

- **A.** It only asks for the password.
- **B.** It limits the devices, but on that one the change really happens.
- **C.** It concerns saving, and it is an option of the module, not of the command.
- **D.** Correct: a dry run.

Reread [62.8 in L62](L62_ansible.md#l62_8).

<a id="s-v-l67-12"></a>
### Solution V-L67-12

**Correct answer: B.**

- **A.** Without a default route R1 could not reach anything on the Internet, and the question says nothing like that.
- **B.** Correct: it is a security choice, with a known price: with the tunnel down, you can get in only from the console, on site. That is why the console cable is in the store's cabinet.
- **C.** RSA keys for SSH do not expire by themselves.
- **D.** SSH works with both versions of IP.

Reread [66.9 in L66](L66_progetto_finale.md#l66_9).

---

<a id="l67_k"></a>
## 67.14 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L67-01 | Logical diagram and physical diagram? | Logical: networks, gateways, routing. Physical: devices, ports, cables |
| K-L67-02 | What should you write down that the devices cannot tell you? | The reasons: decisions, accepted risks, contracts, contacts |
| K-L67-03 | IPAM: the three states of a network? | In use, reserved, free |
| K-L67-04 | What do you write on a cable label? | Both endpoints, at both ends |
| K-L67-05 | The five parts of a change? | Request, risk, window, rollback plan, verification |
| K-L67-06 | What does a step in a good procedure look like? | One command, one expected result, what to do otherwise |
| K-L67-07 | What is drift, and how do you discover it? | The network differs from what is written; by comparing successive backups |
| K-L67-08 | How do you download the running-config with Ansible? | `cisco.ios.ios_config` with `backup: true` |
| K-L67-09 | What is missing from a backup of the configuration? | RSA keys, the software image, and, normally, SNMPv3 users with authentication |
| K-L67-10 | Why save only after the tests? | Until you save, a reload brings back the good configuration |

---

<a id="l67_f"></a>
## Lesson sources

- NIST, *SP 800-128, Guide for Security-Focused Configuration Management of Information Systems*, 2011, updated October 10, 2019 (baseline configuration, change control, drift).
- ISO/IEC 20000-1:2018, with Amendment 1 of 2024, service management: control of changes and of configuration items (full text not consulted).
- ANSI/TIA-606-D, 2021, standard on the labeling and administration of cabling.
- Ansible, documentation of the `cisco.ios.ios_config` module, options `backup` and `backup_options` (cisco.ios 11.7.1).
- Cisco, *System Management Configuration Guide*, IOS XE 17.x (`archive`, `configure replace`), and *Configuration Fundamentals Command Reference* (`reload in`).

The networks in Table 67.2 were checked with Python: no overlaps and no forgotten blocks in `192.168.10.0/24`, `192.168.11.0/24`, and `192.168.30.0/24`. The difference shown by `git diff` is the result of a real command on two test files. Outputs, serial numbers, expiration dates, and contracts are reconstructed or invented.

---

[← Lesson 66 · Final project: the third site](L66_progetto_finale.md) · [Contents](../README.md#contents) · [Lesson 68 · Getting ready for the exam →](L68_verso_esame.md)
