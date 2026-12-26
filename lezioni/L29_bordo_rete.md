<a id="l29"></a>
# Lesson 29 · Connecting the network edge

*Part IV · Hands on the devices*

| | |
| --- | --- |
| **Time** | About two and a quarter hours. The natural break is after section 29.4. |
| **You need** | A notebook, a calculator, and Packet Tracer, with the file `L28_trunk.pkt`. |
| **Before this lesson** | [L27 VLANs and access ports](L27_vlan.md) and [L28 802.1Q trunks](L28_trunk.md). For PoE, [9.6 in L09](L09_rame.md#l09_6) (copper cables). |
| **CCNA v2.0 exam** | 2.2.a–e: configure the ports toward PCs, printers, and IoT devices (a), autonomous and controller-based access points (b), IP phones (c), virtualized hosts (d), and network appliances (e), with VLANs and PoE. You will see port channels and LACP toward hosts in L32. |

**By the end of this lesson, you will be able to:**

1. choose, for each type of device, **access port or trunk** and the right VLAN;
2. configure one port for **a phone and a PC together** with the **voice VLAN**;
3. explain **PoE**: who gives power and who receives it, the 802.3af/at/bt standards, the **classes**, and the switch's power **budget**;
4. use `power inline` and read `show power inline`;
5. say how **access points**, **virtualized hosts**, and **appliances** are connected;
6. secure the **unused ports**: VLAN 998 and `shutdown`.

---

<a id="l29_1"></a>
## 29.1 Today's problem: phones, cameras, and access points

Marta has decided to do things properly, and within a week three big boxes arrive:

- **three IP phones** for the office desks, because the provider is moving the phone system to the Internet;
- **four cameras** for the parking lot, the ones she has wanted since L08, with a **network video recorder** (NVR) that records them and shows them on a monitor;
- **three access points**, which the technician will configure in Part VII.

`SW1-OFFICE` is still on the test bench, next to the office cabinet, and it is **not** connected to the old network. But you can already get everything ready: you try out the phones on the bench, the camera cables already end there, and on migration day (L37) you will only have to move the desk cables over to the switch. Each desk has a single network outlet; the parking lot has no power outlets.

> “Where do I plug in the phone and the PC, if there's only one outlet? And the cameras outside, who powers them? I was told the network cable is enough. So is the switch a power strip too?”

It is time to decide, port by port, what gets connected and how. The switch that arrived in L24 was chosen with **PoE** for exactly this reason ([9.6 in L09](L09_rame.md#l09_6) promised you this).

> In the story, `SW1-OFFICE` is a Catalyst PoE switch running IOS XE, and its ports are called `GigabitEthernet1/0/1`…`1/0/24`; the 2960-24TT in Packet Tracer has `Fa0/1`…`Fa0/24` and **has no PoE**. The configurations use the Packet Tracer names (with the same port number); the PoE outputs come from the real switch.

<a id="l29_p"></a>
### Take a guess

<a id="p-l29-01"></a>
**Take a guess · P-L29-01** · *prediction*

The desk has only one outlet. The phone must be in VLAN 50 VOICE, the PC in VLAN 10 OFFICE. How do you do it?

- **A.** You need a second cable: a port can be in only one VLAN.
- **B.** The port becomes a trunk that allows all the VLANs, and the phone and the PC each choose their own.
- **C.** The PC connects to the phone, and the phone to the switch; the port remains an access port in VLAN 10, with an additional VLAN for voice.
- **D.** You put the phone and the PC in the same VLAN 10: the voice VLAN is not needed.

<a id="p-l29-02"></a>
**Take a guess · P-L29-02** · *prediction*

A PoE camera states that it draws at most **12.95 W**. How much power does the switch reserve on its port?

- **A.** 12.95 W, exactly what it draws.
- **B.** 15.4 W, a little more.
- **C.** 30 W, the maximum for any port.
- **D.** None: the switch supplies power as long as there is some left.

The answers will come in sections 29.4 and 29.5.

<a id="l29_r"></a>
### What you need to know already

<a id="r-l29-01"></a>
**Quick check · R-L29-01**

How many VLANs does an access port carry? And a trunk? On which of the two do frames travel with the 802.1Q tag?

<details>
<summary>Feedback</summary>

An access port carries **one**, untagged; a trunk carries **many**, tagged (except the native VLAN). Reread [28.2 in L28](L28_trunk.md#l28_2).

</details>

<a id="r-l29-02"></a>
**Quick check · R-L29-02**

Which field of the 802.1Q tag carries the frame's **priority**, and how many bits does it have?

<details>
<summary>Feedback</summary>

The **PCP** (*Priority Code Point*), 3 bits: values from 0 to 7. Reread [28.3 in L28](L28_trunk.md#l28_3).

</details>

<a id="r-l29-03"></a>
**Quick check · R-L29-03**

What is the maximum length of an Ethernet link over copper (1000BASE-T)? How many pairs does it use?

<details>
<summary>Feedback</summary>

**100 meters**, using all **four** pairs. Reread [9.3](L09_rame.md#l09_3) (the distance) and [9.6 in L09](L09_rame.md#l09_6) (the pairs).

</details>

---

<a id="l29_2"></a>
## 29.2 One port, one job

So far you have configured “generic” ports: access ports in a VLAN, or trunks. At the network *edge*, where the devices connect, each type of device has its own needs. It helps to think in terms of **port profiles**: for each type, which mode, which VLAN, whether it needs PoE, and what to add for security.

<a id="t-l29-01"></a>
**Table 29.1 · T-L29-01** · the port profiles at a glance (the new abbreviations are explained in the sections listed in the last column)

| Device | Port mode | VLAN | PoE | Where you study it |
| --- | --- | --- | --- | --- |
| PC, printer | access | its group's VLAN (10, 20, 30) | usually no | 29.3 |
| IoT device (camera, sensor) | access | a VLAN **of its own** (60) | often yes | 29.3, 29.5 |
| IP phone (with a PC behind it) | access + **voice VLAN** | data 10, voice 50 | yes | 29.4, 29.5 |
| Access point with a controller | usually access | AP VLAN (99) | yes | 29.6, L50 |
| Autonomous or cloud-managed access point | usually trunk | SSID VLANs + management | yes | 29.6, L50 |
| Virtualization host | trunk (often two ports bundled with LACP) | VM VLANs + management | no | 29.7, L60 |
| Appliance (firewall, NVR, NAS) | access or trunk, depending on its role | it depends | usually no | 29.7 |
| Unused port | access, **shut down** | 998 PARKING | — | 29.8 |

Two additions apply to **all** ports facing end devices, and you will see them later: **PortFast**, which brings the port up right away without the Spanning Tree delays (L31), and **port security**, which limits who can connect (L57).

<a id="f-l29-01"></a>
**Figure 29.1**

![Eight cards, one for each type of device. PC, printer, and camera on access ports in their own VLANs; a phone with a PC behind it on an access port with a voice VLAN; an access point on an access port or a trunk, depending on the architecture; a virtualization host on a trunk; firewall, NAS, and NVR on an access port or a trunk depending on their role, with the NVR in VLAN 60; an unused port shut down in VLAN 998. A lightning bolt marks the ports with PoE.](../figure/L29/F-L29-01.svg)

One card for each type of device: port mode, VLAN, PoE, and key commands.

---

<a id="l29_3"></a>
## 29.3 PCs, printers, and IoT devices

**PCs and printers** are the case from L27: an access port in the group's VLAN, with a `description` that says what is at the other end. For the **printer** there is one more good habit: it has a **fixed address** (at the garage `192.168.10.171`, in the addressing plan), because that is where all the PCs look for it. Today you prepare its port, Fa0/6; on migration day (L37) the printer will move from Wi-Fi to a cable, so you can rule out at least one suspect for the estimates that sometimes don't print (L01).

**IoT devices** (*Internet of Things*): cameras, sensors, badge readers, connected air conditioners. They work like a PC (access port, one VLAN), but with two differences that matter:

- their software is rarely updated and is often the weak point of the network: it is better to keep them in **their own VLAN**, separate from PCs and servers, where a router will be able to decide what they can reach (ACLs, L55);
- many are powered with **PoE** (29.5).

At the garage, the IoT devices are the parking lot **cameras**, in a new VLAN: **60 CAMERAS**. The NVR goes there too, because it has to talk to them (you will see this in 29.7).

**Two new VLANs, two new networks.** Cameras and phones were not in the L17 plan, and in `192.168.10.0/24` only twelve addresses are left, from `.244` to `.255`. So the technician opens a second private block, `192.168.11.0/24`, and uses two pieces of it: **`192.168.11.0/26`** for VLAN 50 VOICE (62 hosts) and **`192.168.11.64/27`** for VLAN 60 CAMERAS (30 hosts). The gateway will be the first host, as always: `192.168.11.1` and `192.168.11.65`.

For the cameras, the technician sets aside the range `.70`–`.80` for fixed addresses: NVR `192.168.11.70`, cameras from `.71` to `.74`. With the cameras and the NVR in the same VLAN, they already work today, without a router: they form an “island”, and they are the first devices to do real work on the new network.

Here are the commands. Fa0/5 and Fa0/6 have been access ports in VLAN 10 since L27: here you only change the description.

```
SW1-OFFICE(config)# vlan 60
SW1-OFFICE(config-vlan)# name CAMERAS
SW1-OFFICE(config-vlan)# exit
SW1-OFFICE(config)# interface range fastEthernet 0/16 - 20
SW1-OFFICE(config-if-range)# switchport mode access
SW1-OFFICE(config-if-range)# switchport access vlan 60
SW1-OFFICE(config-if-range)# interface fastEthernet 0/16
SW1-OFFICE(config-if)# description NVR CAMERAS
SW1-OFFICE(config-if)# interface fastEthernet 0/17
SW1-OFFICE(config-if)# description CAMERA 1
SW1-OFFICE(config-if)# interface fastEthernet 0/5
SW1-OFFICE(config-if)# description SERVER SHOPAPP
SW1-OFFICE(config-if)# interface fastEthernet 0/6
SW1-OFFICE(config-if)# description PRINTER
SW1-OFFICE(config-if)# end
```

Ports Fa0/18–Fa0/20 get the descriptions `CAMERA 2`, `3`, and `4` in the same way.

> **Common mistake · IoT together with the PCs.** “It's only a camera,” someone says, and puts it in the office VLAN. But if someone exploits a flaw in it, they end up in the same VLAN as the PCs and the shop server, with no router in between. A VLAN for IoT costs one command.

<a id="q-l29-01"></a>
**Stop and try · Q-L29-01** · *single choice*

A temperature sensor with a network cable arrives for the storeroom. What is the best choice for its port?

- **A.** An access port in a VLAN separate from the PCs, for example a VLAN for IoT devices.
- **B.** A trunk, so that the sensor can reach all the VLANs.
- **C.** An access port in VLAN 1, which is made for simple devices.
- **D.** An access port in VLAN 99, together with the network devices.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: access, in a VLAN separate from PCs and servers. At the garage it could go with the cameras, or in a new IoT VLAN if more such devices arrive.
- **B.** A sensor does not understand tags and must not see all the VLANs.
- **C.** VLAN 1 is not meant for any device: it is the one to avoid (L27).
- **D.** The management VLAN is reserved for network devices: putting an IoT device there would give it access to the switches.

</details>

---

<a id="l29_4"></a>
## 29.4 Phone and PC on the same outlet: the voice VLAN

An **IP phone** has a small three-port switch inside: one port toward the wall outlet (the switch), one toward the PC, and an internal one for the phone itself. This way, **one outlet** is enough for two devices: the PC connects to the phone, and the phone to the switch.

But voice and data must be in different VLANs (voice 50, office 10): voice needs priority (a phone call suffers from delay more than an email does, L22) and a different IP network (the `192.168.11.0/26` from 29.3). The solution is called the **voice VLAN**:

- the switch port remains an **access port** in VLAN 10: the **PC**'s frames travel **untagged**, as always;
- in addition, the port has a **voice VLAN**, 50: the **phone** sends its frames **with the 802.1Q tag** of VLAN 50, and in the **PCP** field (R-L29-02) it puts a high priority, usually **5**;
- the phone learns the voice VLAN number from the switch itself, through **CDP** (Cisco phones) or **LLDP-MED** (the others): these are the protocols neighbors use to introduce themselves, and you will see them in L33.

So the answer to **P-L29-01** is **C**. A PC behind the phone, an access port in VLAN 10 with voice VLAN 50: two VLANs on the same outlet, one untagged (data) and one tagged (voice). You do not need a second cable (**A**): the rule “one port, one VLAN” has this deliberate exception. A trunk with all the VLANs (**B**) would technically work, but it would bring the PC and the phone VLANs they must not see, and the PC cannot choose anything: it is a risk, not a solution. Putting the phone and the PC in the same VLAN (**D**) mixes voice and data: no separate priority, no separate network for the phones.

<a id="f-l29-02"></a>
**Figure 29.2**

![A PC is connected to an IP phone, which is connected to the switch. The switch tells the phone that the voice VLAN is 50. The PC's frames reach the switch untagged and end up in VLAN 10; the phone's frames carry the VLAN 50 tag with priority 5 and end up in VLAN 50.](../figure/L29/F-L29-02.svg)

Phone and PC on the same outlet: the PC's frames travel untagged in VLAN 10, the phone's frames with the VLAN 50 tag and priority 5.

<a id="es-l29-01"></a>
**Worked example · ES-L29-01** · the three office desks

VLAN 50 does not exist yet: you create it, then configure ports Fa0/1–Fa0/3.

```
SW1-OFFICE(config)# vlan 50
SW1-OFFICE(config-vlan)# name VOICE
SW1-OFFICE(config-vlan)# exit
SW1-OFFICE(config)# interface range fastEthernet 0/1 - 3
SW1-OFFICE(config-if-range)# description DESK TEL+PC
SW1-OFFICE(config-if-range)# switchport mode access
SW1-OFFICE(config-if-range)# switchport access vlan 10
SW1-OFFICE(config-if-range)# switchport voice vlan 50
SW1-OFFICE(config-if-range)# end
```

Now check, port by port:

```
SW1-OFFICE# show interfaces fastEthernet 0/1 switchport
Name: Fa0/1
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
…
Access Mode VLAN: 10 (OFFICE)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: 50 (VOICE)
…
```

The port is still `static access`, not a trunk: it will not appear in `show interfaces trunk`. In `show vlan brief`, on the other hand, Fa0/1 appears **twice**: in the VLAN 10 line and in the VLAN 50 line.

Last step: the trunk. One day the storeroom will have a phone too, on `SW2-STOREROOM`, and later a second router will connect to that very switch (L42) and will need to see all the VLANs. So 50 and 60 must also be **created** on SW2 and **added** to the allowed VLANs at both ends of the trunk, with **`add`**, as you learned in [28.5](L28_trunk.md#l28_5):

```
SW1-OFFICE(config)# interface gigabitEthernet 0/1
SW1-OFFICE(config-if)# switchport trunk allowed vlan add 50,60
```

(Do the same on SW2's `Gi0/1`.)

**The reasoning in brief:** voice VLAN = an access port with a second VLAN, tagged, just for the phone.

> **In the real world · Voice priority.** Marking frames with PCP 5 only helps if the devices **respect** the marking. On Cisco switches you use QoS commands such as `mls qos trust` or `auto qos voip` (they vary between models, and Packet Tracer simulates only a few). This is **quality of service**, which you will see in L71, beyond the exam.

<a id="q-l29-02"></a>
**Stop and try · Q-L29-02** · *multiple choice (more than one correct answer)*

On port Fa0/2, configured as in ES-L29-01, which statements are true? Select all the correct answers.

- **A.** The PC's frames reach the switch untagged and end up in VLAN 10.
- **B.** The phone's frames carry the 802.1Q tag of VLAN 50.
- **C.** The port appears in `show interfaces trunk`.
- **D.** The phone can learn the voice VLAN number through CDP or LLDP-MED.
- **E.** The PC must be configured with VLAN number 10.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D.**

- **A.** Correct.
- **B.** Correct: and with the priority in the PCP field.
- **C.** It is an access port with a voice VLAN, not a trunk.
- **D.** Correct.
- **E.** The PC knows nothing about VLANs: it is the port that assigns it to VLAN 10.

</details>

> **Break.** If you need one, stop here. When you start again, answer these: why doesn't a desk port become a trunk? Which of the two frames, the PC's or the phone's, carries the tag?

---

<a id="l29_5"></a>
## 29.5 PoE: power over the same cable

Here is what L09 promised you. **PoE** (*Power over Ethernet*) carries data and **power** on the same cable. The two roles have names:

- **PSE** (*Power Sourcing Equipment*): the device that **gives** power. Usually it is the switch; for a single port you can use a PoE **injector**, a small box between a normal switch and the device;
- **PD** (*Powered Device*): the device that **receives** it: phones, cameras, access points.

The switch does not send power blindly. Before it powers a port, it follows three steps:

1. **detection**: it applies a low, harmless voltage and looks for the electrical “signature” of a PD (a resistance of about 25 kΩ). A normal PC does not have one, and receives nothing;
2. **classification**: the PD declares a **class**, that is, the maximum power it needs;
3. **power-up**: if the switch still has enough power to hand out (the *budget*, coming up shortly), it supplies the working voltage (about 50 V DC) and from then on monitors how much the device draws.

This is why connecting a PC to a PoE port is not dangerous, which is what Marta always asks.

<a id="t-l29-02"></a>
**Table 29.2 · T-L29-02** · the PoE standards

| Standard (year) | Common name | Type | Power at the switch port (PSE) | Power guaranteed at the device (PD) | Pairs used |
| --- | --- | --- | --- | --- | --- |
| IEEE 802.3af (2003) | PoE | 1 | 15.4 W | 12.95 W | 2 |
| IEEE 802.3at (2009) | PoE+ | 2 | 30 W | 25.5 W | 2 |
| IEEE 802.3bt (2018) | PoE++, 4PPoE | 3 | 60 W | 51 W | 2 or 4 (4 above 30 W) |
| IEEE 802.3bt (2018) | PoE++, 4PPoE | 4 | 90 W | 71.3 W | 4 |

Today all these standards have been merged into the IEEE 802.3 Ethernet standard. Cisco also uses two names of its own: **UPOE** (60 W), a proprietary solution that came before 802.3bt, and **UPOE+** (90 W), which is instead based on 802.3bt.

Why is the power at the device lower? Because some of it is **lost** in the cable, which according to the standard can be up to **100 m** long (the same limit as in L09: PoE does not extend it). The PSE must guarantee the PD its power even with the longest and worst cable allowed.

<a id="t-l29-03"></a>
**Table 29.3 · T-L29-03** · the PoE classes

| Class | Reserved by the switch (PSE) | Maximum at the device (PD) | Examples | Standard |
| --- | --- | --- | --- | --- |
| 0 | 15.4 W | 12.95 W | devices that do not declare a class | 802.3af |
| 1 | 4.0 W | 3.84 W | sensors, small phones | 802.3af |
| 2 | 7.0 W | 6.49 W | IP phones | 802.3af |
| 3 | 15.4 W | 12.95 W | cameras, phones with a screen | 802.3af |
| 4 | 30 W | 25.5 W | access points, motorized cameras | 802.3at |
| 5 | 45 W | 40 W | high-end access points | 802.3bt |
| 6 | 60 W | 51 W | displays, small computers | 802.3bt |
| 7 | 75 W | 62 W | lighting, large devices | 802.3bt |
| 8 | 90 W | 71.3 W | large displays, camera heaters | 802.3bt |

The examples are only a guide: what counts is the class given in the device's data sheet. For class 4, some switches assign only 15.4 W at first and go up to 30 W when the device asks for it through CDP or LLDP. In the budget calculation, always count 30 W.

So the answer to **P-L29-02** is **B**. A 12.95 W camera is **class 3**, and the switch **reserves 15.4 W** for it: the extra 2.45 W are the margin for losses in the cable. Reserving exactly what the camera draws (**A**) would not be enough with a long cable. 30 W (**C**) is the maximum for a PoE+ port, not what every device gets. And the switch does not supply power “as long as there is some left” (**D**): it keeps track, port by port, of how much it has promised.

**The PoE budget.** Every PoE switch has a **budget**: the total power it can hand out, which depends on the power supply and is usually **less** than “all ports at maximum”. The switch adds up what it reserves for each port; when the budget runs out, a new PD gets **no power**, even if its port is configured correctly. The budget is one of the first things to look at in the data sheet of a PoE switch.

<a id="es-l29-02"></a>
**Worked example · ES-L29-02** · is the budget of `SW1-OFFICE` enough?

Let's suppose that the model chosen for `SW1-OFFICE` has a PoE budget of **370 W** (a typical value for a 24-port PoE+ switch; read the real one in the data sheet). The planned PoE devices:

| Devices | Class | Reserved per port | Total |
| --- | --- | --- | --- |
| 3 IP phones | 2 | 7.0 W | 21.0 W |
| 4 cameras | 3 | 15.4 W | 61.6 W |
| 2 access points (AP1, AP3) | 4 | 30.0 W | 60.0 W |
| **Total** | | | **142.6 W** |

That leaves 370 − 142.6 = **227.4 W**: plenty of room, even for more access points or for cameras that need more power. AP2, the one in the storeroom, will connect to `SW2-STOREROOM` (L50).

**The reasoning in brief:** you add up what the switch **reserves** for each class, not the average power the devices draw.

**The commands.** On a PoE switch every port is, by default, in `power inline auto`: it detects, classifies, and powers on its own. The commands to know, in interface configuration mode:

| Command | Effect |
| --- | --- |
| `power inline auto` | default: supplies power if it detects a PD, according to the class |
| `power inline auto max 15400` | same as above, but with a cap of 15.4 W (the value is in **milliwatts**): if the PD declares a class that asks for more, for example class 4, the port does **not** power it |
| `power inline static` | reserves the power in advance, even before the PD is connected |
| `power inline never` | no PoE on this port |

And here is the check, from the real switch, with the phones and cameras connected:

```
SW1-OFFICE# show power inline

Module   Available     Used     Remaining
          (Watts)     (Watts)    (Watts)
------   ---------   --------   ---------
1           370.0       82.6       287.4
Interface Admin  Oper       Power   Device              Class Max
                            (Watts)
--------- ------ ---------- ------- ------------------- ----- ----
Gi1/0/1   auto   on         7.0     Ieee PD             2     30.0
Gi1/0/2   auto   on         7.0     Ieee PD             2     30.0
Gi1/0/3   auto   on         7.0     Ieee PD             2     30.0
Gi1/0/4   auto   off        0.0     n/a                 n/a   30.0
Gi1/0/5   auto   off        0.0     n/a                 n/a   30.0
…
Gi1/0/16  auto   off        0.0     n/a                 n/a   30.0
Gi1/0/17  auto   on         15.4    Ieee PD             3     30.0
Gi1/0/18  auto   on         15.4    Ieee PD             3     30.0
Gi1/0/19  auto   on         15.4    Ieee PD             3     30.0
Gi1/0/20  auto   on         15.4    Ieee PD             3     30.0
…
```

How to read it:

- at the top is the **budget**: 370 W available, 82.6 used (3 × 7.0 + 4 × 15.4), 287.4 remaining. The access points are not powered yet;
- **Admin** is the configuration (`auto`, or `off` with `power inline never`, `static` with `power inline static`); **Oper** is the actual state: `on` if it is supplying power, `off` if there is nothing to power, `power-deny` if it has recognized a PD but the budget is not enough, `faulty` if there is a fault;
- **Power** is the power assigned to the port (here, based on the class; some models and versions show the value negotiated through CDP or LLDP, which is more precise);
- **Device** says what the switch has recognized: `Ieee PD` is a standard device; a Cisco phone, thanks to CDP, appears with its model name;
- **Class** is the declared class; **Max** is the most the port can supply (30 W on a PoE+ switch).

Gi1/0/16 is the NVR: it gets its power from a wall outlet, it is not a PD, and the port correctly stays `off`. For the details of a single port, use `show power inline gigabitEthernet 1/0/17 detail`.

> **On the exam · Packet Tracer and PoE.** In Packet Tracer, the 2960-24TT has no PoE and does not accept the `power inline` commands; the simulator's IP phones are powered with a power adapter (you will see this in the lab). The simulator's 3560 does have `show power inline`, but don't expect it to behave like a real switch in every way. For the exam, it is enough to know what the commands do, read `show power inline`, and work out the budget.

<a id="q-l29-03"></a>
**Stop and try · Q-L29-03** · *calculation*

A fifth camera arrives at the garage. It is motorized and **class 4**. How much does the switch reserve for it, and how much is left of the budget in ES-L29-02 (access points included)?

<details>
<summary>Feedback</summary>

Class 4: **30 W**. The total goes from 142.6 to 172.6 W; that leaves 370 − 172.6 = **197.4 W**.

</details>

<a id="cg-l29-01"></a>
**Guided case · CG-L29-01** · the camera that stays off

The technician connects the fourth camera to Gi1/0/20, but the camera stays off. Read the line and fill in the blanks.

```
Interface Admin  Oper       Power   Device              Class Max
--------- ------ ---------- ------- ------------------- ----- ----
Gi1/0/20  off    off        0.0     n/a                 n/a   30.0
```

1. The **Admin** column says **____**: the command configured on the port is **____**.
2. So the switch **____** detection, and the camera receives no power.
3. The fix, in interface configuration mode: **____**.
4. If instead the line had said `auto` and `off`, with the camera connected, which two causes would you check? **____** and **____**.

<details>
<summary>Feedback</summary>

1. `off`: the port is configured with `power inline never` (perhaps copied from another port).
2. The switch **does not even perform** detection.
3. `power inline auto` (or `no power inline never`, which restores the default).
4. The port is **shut down** with `shutdown` (an administratively down port does not supply power): `show interfaces status` shows it as `disabled`. Or the problem is the **cable or the camera**: if the switch does not sense the signature of a PD, as far as it knows there is nothing to power. You can recognize an exhausted budget, on the other hand, because *Oper* shows `power-deny`, not `off`.

</details>

> **In the real world · Cameras in winter.** Many outdoor cameras have a small heater for the glass, which makes them draw more power in winter: they may need class 4 or 802.3bt. Always check the class in the data sheet, not just the “typical” power consumption.

---

<a id="l29_6"></a>
## 29.6 Access points

An access point (L08) brings Wi-Fi devices onto the network. How it connects to the switch depends on the **architecture**, which you will see in L50:

- **Autonomous AP** (*standalone*): it does everything by itself. Each Wi-Fi network (**SSID**) it broadcasts corresponds to a VLAN: for example, the staff network to VLAN 10, the customer network to VLAN 40. The AP must receive and send frames from several VLANs: the switch port is a **trunk**, with the VLANs of the SSIDs and the AP's management VLAN. The AP's management traffic can travel tagged or untagged, that is, in the native VLAN: the trunk's native VLAN must match the way the AP is configured;
- **Controller-based AP** (the *lightweight* APs from L08): the AP wraps the Wi-Fi traffic in a **tunnel** (CAPWAP) to the **controller** (WLC), which delivers it to the right VLANs. The AP sends the switch only tunnel frames, in **one** VLAN: the port is an **access** port, in the AP VLAN. The exception is *FlexConnect* mode, in which the AP delivers the traffic of some VLANs locally: in that case you need a trunk;
- **Cloud-managed AP**: it delivers traffic the way an autonomous AP does, so it usually has a **trunk**.

In all cases, APs are powered with **PoE**: Wi-Fi 6 APs usually need class 4 (PoE+), and the most recent ones may even need 802.3bt.

At the garage, you and the others will choose the architecture in L50. For now, the technician prepares the ports for AP1 (Fa0/7) and AP3 (Fa0/8) in the most common way with a controller, **access ports in VLAN 99**, where the plan puts the AP addresses (`.229`–`.231`), and leaves them **shut down** until the APs are installed:

```
SW1-OFFICE(config)# interface fastEthernet 0/7
SW1-OFFICE(config-if)# description AP1 OFFICE (L50)
SW1-OFFICE(config-if)# switchport mode access
SW1-OFFICE(config-if)# switchport access vlan 99
SW1-OFFICE(config-if)# shutdown
```

Do the same for Fa0/8, with `description AP3 WAITING ROOM (L50)`. If you choose autonomous APs in L50, the two ports will become trunks.

<a id="q-l29-04"></a>
**Stop and try · Q-L29-04** · *single choice*

An access point works with a controller in local mode: all the Wi-Fi traffic travels in the CAPWAP tunnel. How do you configure the switch port?

- **A.** Trunk port with all the SSID VLANs.
- **B.** Access port in the guest VLAN.
- **C.** Access port in the AP VLAN, with PoE.
- **D.** Access port with a voice VLAN.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The trunk is for APs that deliver the traffic to the VLANs themselves (autonomous, FlexConnect, cloud); here the controller takes care of it.
- **B.** The guest VLAN belongs to an SSID, which the controller manages; the AP itself does not sit there.
- **C.** Correct: the AP talks only to the controller, from its own VLAN.
- **D.** The voice VLAN is for phones.

</details>

---

<a id="l29_7"></a>
## 29.7 Virtualized hosts and appliances

**Virtualization hosts.** A single physical server can run many **virtual machines** (VMs), thanks to a program called a **hypervisor** (L60). Inside the server there is a **virtual switch** (*vSwitch*) that connects the VMs to the physical network card. If the VMs are in different VLANs (for example, the shop software in 10 and a test server in 30), the switch port toward the server must be a **trunk**: the virtual switch reads the tags and delivers each frame to the right VM. The rules are the ones from L28: allow only the VLANs you need, agree on the native VLAN, turn DTP off. Often the server has **two** cards connected to two ports, joined into a single channel with **LACP** for more bandwidth and a backup: you will see this in L32. At the garage it will happen in L60, when the shop server becomes a VM.

**Appliances.** An appliance is a device dedicated to a single job: a firewall (L08), a NAS (*Network Attached Storage*, a network disk) for backups, a wireless controller, an NVR. How you connect it depends on its role:

- if it works in **one** VLAN, an **access** port (the garage's NVR in VLAN 60);
- if it must be in **several** VLANs, for example a firewall that acts as the gateway for the office and for the guests, a **trunk** toward its logical interfaces, like the router in L36;
- if you need bandwidth or redundancy, two ports bundled with **LACP** (L32).

<a id="q-l29-05"></a>
**Stop and try · Q-L29-05** · *matching*

Match each device with its port configuration.

| Device | Port |
| --- | --- |
| 1. Server with a hypervisor and VMs in VLANs 10 and 30 | a. Access port in VLAN 60 |
| 2. NVR for the cameras | b. Trunk port with VLANs 10 and 30 (and the host's management VLAN) |
| 3. IP phone with a PC behind it | c. Access port in VLAN 998, shut down |
| 4. Unused outlet in the meeting room | d. Access port in VLAN 10 with voice VLAN 50 |

<details>
<summary>Feedback</summary>

**1–b, 2–a, 3–d, 4–c.**

</details>

---

<a id="l29_8"></a>
## 29.8 The ports nobody uses

Every port that is enabled but not configured is an invitation: anyone who plugs in a laptop ends up in VLAN 1 or, worse (L28), can negotiate a trunk. The garage's rule for **unused** ports:

1. **VLAN 998 PARKING**: a VLAN with no IP network, no router, and **not allowed** on the trunks. Even if someone turned the port back on, it would lead nowhere;
2. `switchport mode access`, so that it never becomes a trunk;
3. `shutdown`;
4. a `description` that says so.

This also applies to ports **reserved** for future links: until the cable is there, they stay parked and shut down.

<a id="t-l29-04"></a>
**Table 29.4 · T-L29-04** · the port map of `SW1-OFFICE`

| Ports | Device | Mode | VLAN | PoE | Status |
| --- | --- | --- | --- | --- | --- |
| Fa0/1–Fa0/3 | desks: IP phone + PC (PCs from the migration on, L37) | access | 10, voice 50 | yes (class 2) | active |
| Fa0/4 | spare | access | 998 | — | shut down |
| Fa0/5 | shop server (from the migration on, L37) | access | 10 | — | active |
| Fa0/6 | printer (from the migration on, L37) | access | 10 | — | active |
| Fa0/7, Fa0/8 | AP1 office, AP3 waiting room | access (provisional, L50) | 99 | yes (class 4) | shut down until L50 |
| Fa0/9–Fa0/15 | unused (including the test ports from L27) | access | 998 | — | shut down |
| Fa0/16 | NVR | access | 60 | — | active |
| Fa0/17–Fa0/20 | parking lot cameras | access | 60 | yes (class 3) | active |
| Fa0/21 | unused | access | 998 | — | shut down |
| Fa0/22 | unused: the technician's laptop, here since L25, is being disconnected | access | 998 (was 99) | — | shut down |
| Fa0/23 | reserved: trunk to `SW3-GARAGE` (L30) | access | 998 | — | shut down |
| Fa0/24 | reserved: trunk to `R1-GARAGE` (L36) | access | 998 | — | shut down |
| Gi0/1 | trunk to `SW2-STOREROOM` | trunk | native 999 | — | active |
| Gi0/2 | reserved: second cable to SW2 (L32) | access | 998 | — | shut down |

<a id="es-l29-03"></a>
**Worked example · ES-L29-03** · parking the ports

```
SW1-OFFICE(config)# vlan 998
SW1-OFFICE(config-vlan)# name PARKING
SW1-OFFICE(config-vlan)# exit
SW1-OFFICE(config)# interface range fa0/4 , fa0/9 - 15 , fa0/21 - 24 , gi0/2
SW1-OFFICE(config-if-range)# description UNUSED
SW1-OFFICE(config-if-range)# switchport mode access
SW1-OFFICE(config-if-range)# switchport access vlan 998
SW1-OFFICE(config-if-range)# shutdown
SW1-OFFICE(config-if-range)# exit
SW1-OFFICE(config)# interface fastEthernet 0/23
SW1-OFFICE(config-if)# description RESERVED trunk SW3-GARAGE (L30)
SW1-OFFICE(config-if)# interface fastEthernet 0/24
SW1-OFFICE(config-if)# description RESERVED trunk R1-GARAGE (L36)
SW1-OFFICE(config-if)# interface gigabitEthernet 0/2
SW1-OFFICE(config-if)# description RESERVED second cable SW2 (L32)
SW1-OFFICE(config-if)# end
SW1-OFFICE# copy running-config startup-config
```

With `interface range` you can list several ranges separated by commas (with a space before and after the comma, which some versions of IOS require); `fa` and `gi` are short for the full names (L24). Ports Fa0/23, Fa0/24, and Gi0/2 then get a more precise description, which replaces “UNUSED”.

**What about the laptop's port?** One of the parked ports is Fa0/22, which had been in VLAN 99 since L25: the technician used it to connect a laptop (`192.168.10.233`) to manage the switch. The tests are over, the laptop is disconnected, and an open outlet on the management network is exactly the kind you must not leave around. You can still reach the switch in three ways:

- from the **console**, always (L24);
- through **SSH**, as long as there is no router, by reopening Fa0/22 only for the time you need: from the console, on the interface, `switchport access vlan 99` and `no shutdown`; when you finish, you park it again;
- through **SSH via the router**, from L36 on, with no need for a dedicated outlet. In L55 you will all decide which networks are allowed in.

The address `192.168.10.226` does not go down: `Vlan99` stays `up` / `up` because the trunk `Gi0/1` carries VLAN 99 ([28.5](L28_trunk.md#l28_5)).

> **Common mistake · Sawing off the branch you are sitting on.** If you type the commands in ES-L29-03 over SSH from the laptop on Fa0/22, the session drops as soon as you change that port's VLAN, with the job half done and nothing saved. Before you touch a port, ask yourself whether it is the one you are coming in through. Here you work from the console.

To check everything at once, use `show interfaces status`, with one line per port (excerpt):

```
SW1-OFFICE# show interfaces status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     DESK TEL+PC        connected    10         a-full  a-100 10/100BaseTX
Fa0/4     UNUSED             disabled     998          auto   auto 10/100BaseTX
Fa0/5     SERVER SHOPAPP     notconnect   10           auto   auto 10/100BaseTX
Fa0/7     AP1 OFFICE (L50)   disabled     99           auto   auto 10/100BaseTX
Fa0/16    NVR CAMERAS        connected    60         a-full  a-100 10/100BaseTX
Fa0/17    CAMERA 1           connected    60         a-full  a-100 10/100BaseTX
Gi0/1     Trunk to SW2-STORE connected    trunk      a-full a-1000 10/100/1000BaseTX
…
```

**Status** is `connected` (connected and active), `notconnect` (enabled, but with nothing at the other end: the server will arrive with the migration), or `disabled` (turned off with `shutdown`). **Vlan** is the access VLAN, or `trunk`. The **Name** column is the `description`, cut off when it is too long: here that happens to `Gi0/1`. You studied duplex and speed in L26.

And `show vlan brief` no longer has any port in VLAN 1:

```
SW1-OFFICE# show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
10   OFFICE                           active    Fa0/1, Fa0/2, Fa0/3, Fa0/5
                                                Fa0/6
20   STOREROOM                        active
30   GARAGE                           active
40   GUEST                            active
50   VOICE                            active    Fa0/1, Fa0/2, Fa0/3
60   CAMERAS                          active    Fa0/16, Fa0/17, Fa0/18, Fa0/19
                                                Fa0/20
99   MGMT                             active    Fa0/7, Fa0/8
998  PARKING                          active    Fa0/4, Fa0/9, Fa0/10, Fa0/11
                                                Fa0/12, Fa0/13, Fa0/14, Fa0/15
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gi0/2
999  NATIVE                           active
1002 fddi-default                     act/unsup
…
```

Notice that Fa0/1–Fa0/3 are in both 10 and 50 (the voice VLAN), and that Gi0/1 is missing (it is a trunk). Fa0/22 has moved from VLAN 99 to 998.

**The reasoning in brief:** a port you do not need never stays enabled in VLAN 1: VLAN 998, access, `shutdown`, description.

> **Common mistake · Shutting down without parking (or the other way around).** If a port is only shut down, but still in VLAN 1, one careless `no shutdown` is enough to open it to the network again. If a port is only parked, but enabled, whoever plugs in still gets into VLAN 998 (where, fortunately, there is nothing). You need **both**; port security in L57 will add a third layer.

<a id="q-l29-06"></a>
**Stop and try · Q-L29-06** · *true or false*

“VLAN 998 PARKING must be added to the VLANs allowed on the trunk, so that the parked ports of SW1 and SW2 are in the same VLAN.”

<details>
<summary>Feedback</summary>

**False.** The parking VLAN must stay **isolated**: not allowed on the trunks, with no IP network and no router. Its purpose is that a parked port, even if it is turned back on by mistake, reaches nothing.

</details>

---

<a id="l29_9"></a>
## 29.9 Lab: the ports of `SW1-OFFICE`

<a id="a-l29-01"></a>
**Activity · A-L29-01** · phone, PC, and parked ports

Start from `L28_trunk.pkt` and save it right away as `L29_bordo_rete.pkt`. Type the commands in the **CLI** tab of the switches, which is the console.

1. **Cleanup.** Remove `PC-STO1` and `PC-STO2` from SW1: the storeroom now has its own switch. Also remove the two PCs in VLAN 30, if you did A-L27-02, and the technician's laptop from Fa0/22: those ports are about to be parked.
2. **The new VLANs.** On SW1 and SW2, create 50 VOICE, 60 CAMERAS, and 998 PARKING. On the `Gi0/1` trunks of both switches, add VLANs 50 and 60 (with `add`!).
3. **The phone.** Among the end devices, choose an **IP Phone** (model 7960). In the *Physical* tab, drag the *power adapter* onto the phone's power socket: the Packet Tracer 2960 does not provide PoE. Connect the phone's *Switch* port to Fa0/1 on SW1, and `PC-OFF1` to the phone's *PC* port (move PC-OFF1's cable from Fa0/1 to the phone).
4. **The port.** Configure Fa0/1–Fa0/3 as in ES-L29-01.
5. **The cameras, simulated.** In place of the NVR and one camera, use two PCs as stand-ins, `NVR` on Fa0/16 (`192.168.11.70/27`) and `CAM1` on Fa0/17 (`192.168.11.71/27`), with the ports configured as in 29.3.
6. **Parking.** Configure the unused and reserved ports as in ES-L29-03.
7. **Checks.** `show interfaces fastEthernet 0/1 switchport`; `show vlan brief`; `show interfaces status`; `show interfaces trunk` (are VLANs 50 and 60 there?). Ping from `PC-OFF1` to `PC-OFF2` and from `CAM1` to `NVR`. Then, from SW1, `show ip interface brief` and `ping 192.168.10.227`: does management still work, without the laptop?
8. **Testing the parking VLAN.** Connect a PC with an office address, `192.168.10.167/27`, to Fa0/10: what color is the link? Then, as a test, enter `no shutdown` on Fa0/10, wait for green, and ping `PC-OFF1` (`192.168.10.165`). Finally, remove the PC and shut the port down again.
9. **Save** the switches and the file `L29_bordo_rete.pkt`.

<details>
<summary>What to expect</summary>

3. Without the power adapter, the phone's screen stays off. With it, the phone turns on and looks for its configuration: it learns the voice VLAN from the switch through CDP, but it does not get an address, because there is no DHCP server in VLAN 50 yet (L43). This is not an error.
7. `Voice VLAN: 50 (VOICE)` on Fa0/1; Fa0/1 in the VLAN 10 and VLAN 50 lines of `show vlan brief`. In `show interfaces status`, the parked ports are `disabled` in VLAN 998. The trunk now allows 10,20,30,40,50,60,99,999. The ping between the office PCs works even with PC-OFF1 behind the phone: the phone acts as a small switch. The ping between `CAM1` and `NVR` works: same VLAN 60, no router needed. `Vlan99` is still `up` / `up` and the ping to SW2 succeeds: the trunk keeps it up.
8. The link stays **red**: the port is shut down. After `no shutdown` it turns green, but the ping fails, even though the two PCs are on the same IP network: the port is in VLAN 998, where there is nobody, and 998 does not cross the trunk. This is the double protection from 29.8.

In Packet Tracer, `show interfaces status` may show slightly different columns; the Status and Vlan fields are there.

</details>

<a id="a-l29-02"></a>
**Activity · A-L29-02** · a variation without instructions

In the same file, `L29_bordo_rete.pkt`, put the ports of `SW2-STOREROOM` in order. Fa0/1 is for the label printer, Fa0/2 for the storeroom PC, Fa0/3 for a future phone with a PC behind it; Fa0/23 is reserved for the trunk to `SW3-GARAGE` (L30), Fa0/24 for `R2-GARAGE` (L42), Gi0/2 for the second cable to SW1 (L32). Nothing else is needed, and that includes the test port Fa0/10 from L28. First write the port table, then the configuration, and then check that no access port is left in VLAN 1. Save: the L30 lab starts from here.

<details>
<summary>What to expect</summary>

Fa0/1 and Fa0/2 access in VLAN 20; Fa0/3 access in VLAN 20 with `switchport voice vlan 50`; Fa0/4–Fa0/22, Fa0/23, Fa0/24, and Gi0/2 in VLAN 998, access, shut down, with the right descriptions for the reserved ones; Gi0/1 remains the trunk. `PC-STO3` on Fa0/2 plays the part of the storeroom PC; remove `PC-OFF3` from Fa0/10. In `show vlan brief` the VLAN 1 line is empty; VLAN 20 lists Fa0/1–Fa0/3, and VLAN 50 lists Fa0/3.

If you left Fa0/4–Fa0/8 in VLAN 20, as in L28, ask yourself: is there a device there? If not, they should be parked.

</details>

<a id="ct-l29-01"></a>
**Your turn · CT-L29-01** · the dental office (invented case)

Fabbri Dental Office buys a 24-port PoE+ switch with a budget of **240 W**. To connect: 4 PCs, each behind an IP phone (class 2 phones), 2 PCs without a phone, one printer, one NAS for the X-rays, one autonomous access point with two SSIDs (staff in VLAN 10, waiting room in VLAN 40), 3 class 3 cameras, and the router. The VLANs: 10 OFFICE, 40 GUEST, 50 VOICE, 60 CAMERAS, 90 MGMT, 998 PARKING, 999 NATIVE.

1. Write the port map (device, mode, VLAN, PoE).
2. Calculate the PoE budget, given that the access point is class 4.
3. Write the configuration of the phone port and of the access point port.

<details>
<summary>Solution</summary>

1. One possible map: Fa0/1–4 PC + phone (access 10, voice 50, PoE); Fa0/5–6 PCs (access 10); Fa0/7 printer (access 10); Fa0/8 NAS (access 10, or in a server VLAN if the dental office wants one); Fa0/9 access point (**trunk** with 10, 40, and 90, PoE); Fa0/10–12 cameras (access 60, PoE); Fa0/24 router (trunk, as you will see in L36); all the others in 998, shut down.
2. 4 × 7.0 + 1 × 30.0 + 3 × 15.4 = 28.0 + 30.0 + 46.2 = **104.2 W**; that leaves 240 − 104.2 = **135.8 W**.
3. Phone: `switchport mode access`, `switchport access vlan 10`, `switchport voice vlan 50` (and `power inline auto`, which is the default). Autonomous access point: `switchport mode trunk`, `switchport trunk allowed vlan 10,40,90,999`, `switchport trunk native vlan 999` (if the AP also tags its management traffic in VLAN 90; if it sends it untagged, the native VLAN will be 90, agreed with the AP), `switchport nonegotiate`.

A good answer leaves no ports in VLAN 1, puts the NAS and the cameras on access ports, and justifies the AP's trunk by its two SSIDs.

</details>

---

<a id="l29_10"></a>
## 29.10 Explain it in your own words

<a id="e-l29-01"></a>
**Explain it in your own words · E-L29-01** · *open answer*

Answer Marta in 5–7 lines: “Is the switch a power strip too? And if I plug in my laptop, will I fry it?” Use the words PoE, class, and budget.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that **PoE** carries power over the same cable as the data, to phones, cameras, and access points;
- explains that the switch first **checks** that the device is made for PoE, then reads its **class**;
- explains the **budget**: the switch has a total amount of power to hand out and keeps track of it.

**Example:** “In a way, yes: the switch powers the phones, the cameras, and the access points through the same cable as the data. But before it does, it ‘knocks’ with a very low voltage: if there is a laptop at the other end, which doesn't answer the right way, it sends nothing. If there is a camera, the camera says which class it is, meaning how much power it needs, and the switch reserves that much for it. Overall, the switch has a power budget, like the limit on how much power your house can draw at one time: we use less than half of it.”

</details>

---

<a id="l29_r2"></a>
## Summary

- At the network edge, each device has its own **port profile** (T-L29-01). PCs, printers, single-VLAN appliances: **access**. IoT: access in a **VLAN of its own** (at the garage, 60 CAMERAS).
- **Voice VLAN**: `switchport access vlan 10` + `switchport voice vlan 50`. PC untagged (VLAN 10), phone with the 802.1Q tag (VLAN 50, PCP 5); the phone learns the VLAN through CDP or LLDP-MED. It is still an access port, listed in `show vlan brief` in both VLANs.
- **PoE**: PSE (switch or injector) and PD; detection, classification, power-up. **802.3af** 15.4/12.95 W; **802.3at** (PoE+) 30/25.5 W; **802.3bt** type 3 60/51 W and type 4 90/71.3 W. Classes 0–8 (2 = 7.0 W, 3 = 15.4 W, 4 = 30 W reserved). You calculate the **budget** from the power reserved for each class. 100 m, as always.
- PoE commands: `power inline auto` (default), `auto max` in milliwatts, `static`, `never`. To check: `show power inline` (budget, Admin/Oper, Power, Device, Class).
- **APs**: with a controller → usually access in the AP VLAN; autonomous, FlexConnect, and cloud → trunk with the SSID VLANs (L50). **Hypervisor** → trunk, often two ports bundled with LACP (L32, L60). **Appliance** → access or trunk, depending on its role.
- **Unused ports**: VLAN 998 (not allowed on the trunks), `switchport mode access`, `shutdown`, `description`. Check with `show interfaces status`. At the garage this includes Fa0/22, the technician's laptop port: you can still reach the management address from the console and, from L36 on, over SSH through the router.

---

<a id="l29_v"></a>
## 29.11 Lesson quiz

Twelve questions; the last four review L27, L28, L09, and L17. Note how sure you are of each answer, then check in section 29.12.

<a id="v-l29-01"></a>
### V-L29-01 · single choice

A port has `switchport access vlan 10` and `switchport voice vlan 50`. Which frames cross it with the 802.1Q tag?

- **A.** The PC's and the phone's.
- **B.** None: it is an access port.
- **C.** Only the PC's, in VLAN 10.
- **D.** Only the phone's, in VLAN 50.

<a id="v-l29-02"></a>
### V-L29-02 · single choice

An access point needs 25 W at the device. Which standard must the switch port support, as a minimum?

- **A.** IEEE 802.3af
- **B.** IEEE 802.3at
- **C.** IEEE 802.3bt type 4
- **D.** IEEE 802.1Q

<a id="v-l29-03"></a>
### V-L29-03 · calculation

A switch has a PoE budget of 240 W. You want to connect 10 class 2 phones and 8 class 4 access points. Is the budget enough? If not, how many access points at most can you power after the phones?

<a id="v-l29-04"></a>
### V-L29-04 · read an output

```
Interface Admin  Oper       Power   Device              Class Max
--------- ------ ---------- ------- ------------------- ----- ----
Gi1/0/7   auto   on         30.0    Ieee PD             4     30.0
Gi1/0/8   auto   off        0.0     n/a                 n/a   30.0
Gi1/0/17  static on         30.0    Ieee PD             3     30.0
Gi1/0/18  off    off        0.0     n/a                 n/a   30.0
```

Which port will **not** supply power even if you connect a working PoE device to it, because of its PoE settings?

- **A.** Gi1/0/7
- **B.** Gi1/0/8
- **C.** Gi1/0/17
- **D.** Gi1/0/18

<a id="v-l29-05"></a>
### V-L29-05 · find the mistake

For the unused ports, a colleague types:

```
SW1-OFFICE(config)# interface range fastEthernet 0/9 - 15
SW1-OFFICE(config-if-range)# description UNUSED
SW1-OFFICE(config-if-range)# shutdown
```

What is missing, compared with the garage's rule, and why does it matter?

<a id="v-l29-06"></a>
### V-L29-06 · true or false, with reasons

“A port with a voice VLAN is a trunk with two allowed VLANs.”

<a id="v-l29-07"></a>
### V-L29-07 · multiple choice

Which devices **usually** connect to a trunk port? Select all the correct answers.

- **A.** A virtualization host with VMs in three VLANs.
- **B.** A network printer.
- **C.** An autonomous access point with two SSIDs on two VLANs.
- **D.** An IP camera.
- **E.** A lightweight access point in local mode with a controller.

<a id="v-l29-08"></a>
### V-L29-08 · put in order

Put in order what happens when you connect a PoE camera to a port in `power inline auto`.

- **A.** The switch powers the port with the working voltage.
- **B.** The camera declares its class.
- **C.** The switch checks that the budget has enough power for that class.
- **D.** The switch applies a low voltage and detects the signature of a PD.

<a id="v-l29-09"></a>
### V-L29-09 · review L27 · single choice

A port is enabled and has never been configured. Which VLAN is it in?

- **A.** In VLAN 1.
- **B.** In VLAN 998.
- **C.** In none, until you configure it.
- **D.** In the trunk's native VLAN, 999.

<a id="v-l29-10"></a>
### V-L29-10 · review L28 · single choice

The `Gi0/1` trunk on SW1 allows 10,20,30,40,99,999. Which command is the right one to let voice and cameras through?

- **A.** `switchport trunk allowed vlan 50,60`
- **B.** `switchport trunk native vlan 50`
- **C.** `switchport voice vlan 50`
- **D.** `switchport trunk allowed vlan add 50,60`

<a id="v-l29-11"></a>
### V-L29-11 · review L09 · single choice

A parking lot camera is 115 m of cable away from the switch. What do you do?

- **A.** Nothing: with PoE, the 100 m limit does not apply.
- **B.** You use a Cat6 cable instead of Cat5e: it reaches 150 m.
- **C.** You put a device halfway that regenerates the signal and provides PoE (for example, a small PoE switch with its own power), or you use fiber up to a point nearby.
- **D.** You set `power inline static` to supply more power.

<a id="v-l29-12"></a>
### V-L29-12 · review L17 · calculation

VLAN 60 CAMERAS has the network `192.168.11.64/27`. How many hosts does it allow? Does the block of fixed addresses `192.168.11.70`–`.80` fit in it? What is the broadcast address?

---

<a id="l29_s"></a>
## 29.12 Explained solutions

<a id="s-v-l29-01"></a>
### Solution V-L29-01

**Correct answer: D.**

- **A.** The PC knows nothing about VLANs: it sends untagged frames.
- **B.** It is an access port, but the voice VLAN is precisely the tagged exception.
- **C.** It is the other way around: the PC's data travels untagged.
- **D.** Correct: the phone tags its frames with VLAN 50.

Reread [29.4](#l29_4).

<a id="s-v-l29-02"></a>
### Solution V-L29-02

**Correct answer: B.**

- **A.** 802.3af guarantees at most 12.95 W at the device.
- **B.** Correct: 802.3at (PoE+) guarantees 25.5 W at the device.
- **C.** It would work, but it is much more than the minimum needed.
- **D.** 802.1Q is the standard for VLAN tags, not for PoE.

Reread [29.5](#l29_5).

<a id="s-v-l29-03"></a>
### Solution V-L29-03

Phones: 10 × 7.0 = 70 W. Access points: 8 × 30 = 240 W. Total **310 W**: **not enough** (240 W). After the phones, 240 − 70 = 170 W are left; 170 / 30 = 5.67, so **5 access points** (150 W), with 20 W to spare. To power all eight you need a larger power supply, a second switch, or injectors. Reread [29.5](#l29_5).

<a id="s-v-l29-04"></a>
### Solution V-L29-04

**Correct answer: D.**

- **A.** Gi1/0/7 is already powering a class 4 device.
- **B.** Gi1/0/8 is in `auto`: detection is on. It is usually `off` because no PD is connected, but the cause can also be a port in `shutdown`, the cable, or the device. Once these obstacles are gone, it will power a PD.
- **C.** Gi1/0/17 is in `static`: it has the maximum power reserved in advance, 30 W even though the device is class 3, and it is supplying power.
- **D.** Correct: Admin `off` means `power inline never`. No detection, no power.

Reread CG-L29-01 in [29.5](#l29_5).

<a id="s-v-l29-05"></a>
### Solution V-L29-05

`switchport mode access` and `switchport access vlan 998` are missing. The ports are shut down, but they stay in **VLAN 1** and in the default mode: one careless `no shutdown` is enough to open them again in VLAN 1, and in a dynamic mode they could even negotiate a trunk (L28). The rule requires both protections: parking **and** shutdown. Reread [29.8](#l29_8).

<a id="s-v-l29-06"></a>
### Solution V-L29-06

**False.** It remains an **access** port (`Operational Mode: static access`) and does not appear in `show interfaces trunk`. It has an untagged access VLAN for the PC and a tagged voice VLAN for the phone: it is a special case of an access port, not a trunk. Reread [29.4](#l29_4).

<a id="s-v-l29-07"></a>
### Solution V-L29-07

**Correct answers: A, C.**

- **A.** Correct: the virtual switch has to tell the VMs' VLANs apart.
- **B.** The printer is in one VLAN: access.
- **C.** Correct: two SSIDs on two VLANs, which the AP delivers by itself.
- **D.** The camera is in one VLAN: access (with PoE).
- **E.** With a controller, in local mode, everything goes through the tunnel: an access port is usually enough.

Reread [29.6](#l29_6) and [29.7](#l29_7).

<a id="s-v-l29-08"></a>
### Solution V-L29-08

**Correct order: D, B, C, A.**

First comes detection with a harmless voltage, then the class declared by the camera, then the budget check, and finally the actual power. Reread [29.5](#l29_5).

<a id="s-v-l29-09"></a>
### Solution V-L29-09

**Correct answer: A.**

- **A.** Correct: all ports start out in VLAN 1.
- **B.** 998 is a choice made by the garage: a port goes there only if you configure it.
- **C.** A switch port is always in a VLAN.
- **D.** The native VLAN concerns trunks, not access ports.

Reread [27.3 in L27](L27_vlan.md#l27_3).

<a id="s-v-l29-10"></a>
### Solution V-L29-10

**Correct answer: D.**

- **A.** It replaces the list: only 50 and 60 would be left.
- **B.** It would change the native VLAN, causing a mismatch with SW2.
- **C.** It is a command for phone ports, not for trunks.
- **D.** Correct: it adds them to the VLANs already allowed.

Reread [28.5 in L28](L28_trunk.md#l28_5).

<a id="s-v-l29-11"></a>
### Solution V-L29-11

**Correct answer: C.**

- **A.** PoE travels on the same cable and has the same 100 m limit.
- **B.** Cat6 too is guaranteed up to 100 m for 1000BASE-T.
- **C.** Correct: beyond 100 m you need a device in between (which must itself have a power supply or receive PoE) or a stretch of fiber (L10), which, however, does not carry PoE.
- **D.** More power does not make the cable reach farther; and the problem is the data too, not just the power.

Reread [9.3 in L09](L09_rame.md#l09_3).

<a id="s-v-l29-12"></a>
### Solution V-L29-12

A `/27` leaves 5 host bits: 2^5 − 2 = **30 hosts**, from `192.168.11.65` (the gateway) to `192.168.11.94`. The block `.70`–`.80` (11 addresses) fits completely. The broadcast address is **`192.168.11.95`**. Reread [17.4 in L17](L17_subnetting_3.md#l17_4).

---

<a id="l29_k"></a>
## 29.13 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L29-01 | Commands for a phone + PC port? | `switchport mode access`, `switchport access vlan 10`, `switchport voice vlan 50` |
| K-L29-02 | On a port with a voice VLAN, who uses the tag? | The phone (voice VLAN, with PCP priority); the PC does not |
| K-L29-03 | How does the phone learn the voice VLAN? | Through CDP (Cisco) or LLDP-MED |
| K-L29-04 | PSE and PD? | The device that gives power (switch, injector) and the one that receives it (phone, camera, AP) |
| K-L29-05 | Power values for 802.3af, 802.3at, 802.3bt? | 15.4/12.95 W; 30/25.5 W; type 3 60/51 W, type 4 90/71.3 W (PSE/PD) |
| K-L29-06 | How much does the switch reserve for classes 2, 3, and 4? | 7.0 W; 15.4 W; 30 W |
| K-L29-07 | PoE commands to know? | `power inline auto` (default), `auto max` (mW), `static`, `never`; `show power inline` |
| K-L29-08 | Controller-based AP and autonomous AP: which port? | With a controller, usually access; autonomous (or cloud, FlexConnect), trunk |
| K-L29-09 | Port toward a hypervisor with VMs in several VLANs? | Trunk, often two ports bundled with LACP |
| K-L29-10 | Rule for unused ports? | Parking VLAN (998) not allowed on the trunks, `switchport mode access`, `shutdown`, `description` |

---

<a id="l29_f"></a>
## Lesson sources

- IEEE Std 802.3-2022, clause 33 (PoE over two pairs, formerly 802.3af and 802.3at) and clause 145 (PoE over four pairs, formerly 802.3bt): types, classes, power at the PSE and at the PD, detection and classification.
- Ethernet Alliance, *Overview of 802.3bt — Power over Ethernet Standard* (2018): classes 1–8 with the power at the PSE and at the PD; Cisco, document 215636: class 0 as well.
- Cisco, *Interface and Hardware Components Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* (PoE, `power inline`, `show power inline`) and the technical note *Troubleshoot Power over Ethernet on Catalyst 9000 Switches* (document 215636, September 5, 2024).
- Cisco, *VLAN Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*: voice VLAN and CDP; *Interface and Hardware Components Configuration Guide*, same version: LLDP-MED for phones.
- Cisco, *Cisco Catalyst 9800 Series Configuration Best Practices* (September 4, 2026) and *Cisco Wireless Controller Configuration Guide, Release 8.5*, FlexConnect (local mode, FlexConnect, connecting APs to the switch).
- Cisco, *Verify Differences Between PoE 802.3at and 802.3bt on Catalyst 9300*: initial and maximum power for class 4. <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9300-series-switches/220318-verify-differences-between-poe-802-3at-8.html>.
- Cisco, *Cisco Access Point Power Requirements Quick Reference*: power required by access points. <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9100-access-points/215467-cisco-access-point-power-requirements-qu.html>.
- Cisco Networking Academy, Packet Tracer: IP Phone 7960 with power adapter, no PoE on the 2960-24TT.
- Cisco, official exam topics for 200-301 v2.0: objective 2.2.a–e.

The 370 W budget is an example value for a 24-port PoE+ switch: read the real one in the model's data sheet. The meaning of the *Power* column in `show power inline` (reserved or negotiated power) and the classes of real devices vary with models and versions. Fabbri Dental Office in CT-L29-01 is an invented case.

---

[← Lesson 28 · 802.1Q trunks](L28_trunk.md) · [Contents](../README.md#contents) · [Lesson 30 · Why we need STP and the root bridge →](L30_stp.md)
