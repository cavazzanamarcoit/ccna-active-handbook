<a id="l33"></a>
# Lesson 33 · CDP and LLDP

*Part IV · Hands on the devices*

| | |
| --- | --- |
| **Time** | About an hour and a half, including the lab. The natural place for a break is after section 33.4. |
| **You need** | Notebook and pencil: you will draw a diagram. For section 33.7, Packet Tracer and the file `L32_etherchannel.pkt`. |
| **Before this lesson** | [L29 Connecting the network edge](L29_bordo_rete.md) (port types, phones, parked ports). [L32](L32_etherchannel.md) is also useful for the port channel. |
| **CCNA v2.0 exam** | 2.3: verify that the network documentation is correct using CDP and LLDP. |

**By the end of this lesson, you will be able to:**

1. explain how two neighboring devices **introduce themselves** with **CDP** (Cisco) and **LLDP** (the standard), and compare their timers and default settings;
2. read `show cdp neighbors`, `show cdp neighbors detail`, and `show lldp neighbors` without mixing up the **local** port and the **neighbor's** port;
3. turn on LLDP, and turn off both protocols where needed, for the whole device or for a single port;
4. **compare a diagram with reality**, find the differences, and correct the document;
5. say what CDP and LLDP reveal to anyone listening, and where it is best to turn them off.

---

<a id="l33_1"></a>
## 33.1 Today's problem: the diagram that lies

*Fictional case.* The Hotel Belvedere has three Cisco switches: `SW-CENTRAL` on the ground floor, and `SW-FLOOR1` and `SW-FLOOR2` on the first and second floors. (In Italy, the first floor is the one above the ground floor.) A diagram hangs in the network cabinet, signed by a technician who no longer works there. It says this:

<a id="t-l33-01"></a>
**Table 33.1 · T-L33-01** · the links according to the diagram in the cabinet

| From | Port | To | Port |
| --- | --- | --- | --- |
| SW-CENTRAL | Gi0/1 | SW-FLOOR1 | Gi0/1 |
| SW-CENTRAL | Gi0/2 | SW-FLOOR2 | Gi0/1 |
| SW-CENTRAL | Fa0/24 | router `R-HOTEL` | Gi0/0/1 |
| SW-CENTRAL | Fa0/10 | lobby access point | — |

A neat star: each floor has its own cable to the ground floor. At three in the morning, the technician on duty restarts `SW-FLOOR1` for an update, after warning the guests on the first floor. The network on the **second** floor goes down too.

> “According to the diagram, that's impossible”, says the manager.

If the facts contradict the diagram, the diagram is wrong. The cabinets are locked, the cables disappear into the walls, and nobody feels like tracing them by hand. Luckily, there is no need: the devices already know who is next to them, and you only have to ask.

<a id="l33_p"></a>
### Take a guess

<a id="p-l33-01"></a>
**Take a guess · P-L33-01** · *prediction*

On `SW-CENTRAL` you ask for the list of neighbors. Who do you expect to see?

- **A.** All the devices in the hotel, even the ones behind other switches.
- **B.** Only the devices connected directly to one of its cables.
- **C.** Only the ones the switch can ping.
- **D.** All the guests' PCs.

<a id="p-l33-02"></a>
**Take a guess · P-L33-02** · *prediction*

A switch from another brand is connected to a port, powered on, and working. `show cdp neighbors` does not show it. What is the most likely explanation?

- **A.** The switch is in a different VLAN.
- **B.** It has no management IP address.
- **C.** It does not speak CDP, which is a Cisco protocol.
- **D.** The port is in the *discarding* state because of Spanning Tree.

The answers will come in sections 33.2 and 33.4.

<a id="l33_r"></a>
### What you need to know already

<a id="r-l33-01"></a>
**Quick check · R-L33-01**

How does an IP phone know which VLAN is the voice VLAN, if nobody has configured it on the phone?

<details>
<summary>Feedback</summary>

The **switch** tells it, using CDP (Cisco phones) or LLDP-MED (the others). Today you will take a close look at those two protocols. Reread [29.4 in L29](L29_bordo_rete.md#l29_4).

</details>

<a id="r-l33-02"></a>
**Quick check · R-L33-02**

Where does a switch with no special features send a multicast frame?

<details>
<summary>Feedback</summary>

It is **flooded** like a broadcast, out of every port in the VLAN except the one it came in on. Some multicast addresses, however, are reserved for protocols that run between devices, and a switch that knows them **reads** those frames and does not forward them: this is what happens with the BPDUs from L30, and today with CDP and LLDP. Reread [11.4 in L11](L11_ethernet_frame_mac.md#l11_4).

</details>

---

<a id="l33_2"></a>
## 33.2 Neighbors that introduce themselves

**CDP** (*Cisco Discovery Protocol*) is a Layer 2 protocol that is **proprietary to Cisco**. Think of a very polite apartment building: every so often, each resident rings the next-door neighbor's bell and introduces themselves. A device with CDP turned on sends a small advertisement out of every port that is up, every **60 seconds**: my name, my model, the port I am talking to you from, my address. The device that receives it writes it in a table and keeps it for **180 seconds** (the *holdtime*). If no other advertisement arrives within that time, the entry disappears.

This has three consequences, all of them useful:

- **You see only direct neighbors.** The advertisement goes to a reserved multicast address, `0100.0ccc.cccc`; a Cisco device with CDP turned on reads it and **does not forward it**. To find out who comes after the neighbor, you have to go to the neighbor and ask there.
- **No IP is needed.** CDP travels directly in frames, below Layer 3. It works even if the IP addresses are wrong or missing: the link just has to be up.
- **It also works on ports blocked by STP.** A port in `Altn BLK` discards users' frames, but it keeps processing BPDUs and CDP advertisements.

This gives us the answer to **P-L33-01**: it is **B**. CDP does not pass through Cisco devices, so it cannot list the whole hotel (**A**). Ping has nothing to do with it (**C**): a neighbor appears even without an IP address. And PCs (**D**) do not usually speak CDP.

**LLDP** (*Link Layer Discovery Protocol*) does the same job, but it is a **standard**, IEEE 802.1AB: switches, access points, phones, and servers from almost every brand speak it. It advertises every **30 seconds**, with a holdtime of **120 seconds**, to the multicast address `0180.c200.000e`. The information travels in small “type, length, value” blocks called **TLVs** (*Type, Length, Value*). An extension, **LLDP-MED** (*Media Endpoint Discovery*), adds what phones need: the voice VLAN and the PoE details.

<a id="t-l33-02"></a>
**Table 33.2 · T-L33-02** · CDP and LLDP compared

| | CDP | LLDP |
| --- | --- | --- |
| Who defines it | Cisco | IEEE 802.1AB |
| Works with | Cisco devices (and a few others) | devices from every brand |
| Advertises every | 60 s | 30 s |
| Holdtime | 180 s | 120 s |
| Destination multicast | `0100.0ccc.cccc` | `0180.c200.000e` |
| On Cisco switches, usually | **on** | **off** |
| Turn on and off, whole device | `cdp run` · `no cdp run` | `lldp run` · `no lldp run` |
| For one port | `cdp enable` · `no cdp enable` | `lldp transmit` and `lldp receive` (with `no` to turn them off) |

These are the default values on Catalyst switches; on other models and versions, check with `show cdp` and `show lldp`. Both protocols can be on at the same time. There is one exception: on PoE ports where power is negotiated with CDP, Cisco asks you to turn off LLDP, or at least the part of it that deals with power (`no lldp tlv-select power-management`).

<a id="f-l33-01"></a>
**Figure 33.1**

![Three switches connected in a row exchange CDP advertisements. Each advertisement stops at the first device that receives it. So the central switch knows only the one on the first floor, while the one on the first floor knows both the central switch and the one on the second floor. If a neighbor goes silent, its entry is deleted after 180 seconds without advertisements.](../figure/L33/F-L33-01.svg)

Each switch introduces itself only to the device at the other end of the cable: the advertisement goes no further.

<a id="q-l33-01"></a>
**Stop and try · Q-L33-01** · *multiple choice (more than one correct answer)*

Which statements are true? Select all the correct answers.

- **A.** LLDP is suitable for a network with switches from different brands.
- **B.** CDP shows a neighbor only if the IP addresses of the two devices are on the same network.
- **C.** A neighbor that has stopped advertising can stay in the CDP table for a few more minutes.
- **D.** CDP and LLDP cannot be on at the same time.
- **E.** With the default values, LLDP advertises more often than CDP.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct: it is a standard.
- **B.** CDP works at Layer 2: it does not need IP addresses.
- **C.** Correct: if the neighbor stops advertising while the port stays up, the entry lasts until the holdtime expires, at most 180 seconds.
- **D.** They can work side by side, and it is common to keep both on.
- **E.** Correct: every 30 seconds instead of every 60.

</details>

---

<a id="l33_3"></a>
## 33.3 Reading the neighbors

Before we tackle the hotel, let's practice where we know the answer: the test bench at Rossi's Garage. On `SW1-OFFICE` (extract: phones and other devices are left out):

```
SW1-OFFICE# show cdp neighbors
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone,
                  D - Remote, C - CVTA, M - Two-port Mac Relay

Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW2-STOREROOM    Gig 0/1           163              S I   WS-C2960- Gig 0/1
SW2-STOREROOM    Gig 0/2           163              S I   WS-C2960- Gig 0/2
SW3-GARAGE       Fas 0/23          137              S I   WS-C2960- Gig 0/1
```

<a id="t-l33-03"></a>
**Table 33.3 · T-L33-03** · the columns of `show cdp neighbors`

| Column | Meaning |
| --- | --- |
| **Device ID** | the name of the **neighbor** (its `hostname`) |
| **Local Intrfce** | the port on **this** device, the one you are typing on |
| **Holdtme** | how many seconds are left before the entry expires |
| **Capability** | what kind of device it is: `S` switch, `R` router, `P` phone, `I` supports IGMP, a multicast protocol |
| **Platform** | the model, often cut short |
| **Port ID** | the **neighbor's** port, at the other end of the cable |

You read the third entry like this: “from **my** `Fa0/23`, a cable runs to `Gi0/1` on `SW3-GARAGE`”. That is exactly the link you made in L30.

Look at the first two entries as well: SW2 appears **twice**, once per cable, and there is no sign of `Port-channel1`. CDP speaks on each **physical port**. That is an advantage: the channel from L32 tells you that the logical link is healthy, while CDP tells you where each individual cable goes.

> **Common mistake · Swapping the two ports.** *Local Intrfce* is yours, *Port ID* is theirs. In the output they are far apart, on either side of the model name, and on the exam a wrong option will almost always swap them. Read the entry as a sentence: “from **my** port… to **their** port…”.

**The details.** With `detail` you get one block for each neighbor; you can also ask for a single port:

```
SW1-OFFICE# show cdp neighbors gigabitEthernet 0/1 detail
-------------------------
Device ID: SW2-STOREROOM
Entry address(es):
  IP address: 192.168.10.227
Platform: cisco WS-C2960-24TT-L,  Capabilities: Switch IGMP
Interface: GigabitEthernet0/1,  Port ID (outgoing port): GigabitEthernet0/1
Holdtime : 148 sec

Version :
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
…
Native VLAN: 999
Duplex: full
…
```

The new details are valuable: the neighbor's management **IP address** (you can use it to log in over SSH and keep exploring), the full **model**, the software **version**, the **native VLAN**, and the **duplex**. The last two explain two messages you already know: `NATIVE_VLAN_MISMATCH` (L28) and `DUPLEX_MISMATCH` (L26) come from right here, because each switch compares the values it receives with its own.

> **Under the hood · First name and last name.** On some devices the *Device ID* also includes a domain name, like the one you needed for SSH in L25: for example, `SW2-STOREROOM.rossisgarage.example`. It is long, and the rest of the entry may wrap onto the next line. It is not another device: it is the same one, with its last name added.

<a id="q-l33-02"></a>
**Stop and try · Q-L33-02** · *read an output*

You are on `SW3-GARAGE`:

```
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW1-OFFICE       Gig 0/1           155              S I   WS-C2960- Fas 0/23
SW2-STOREROOM    Gig 0/2           121              S I   WS-C2960- Fas 0/23
```

1. Which port on SW3 does the cable to SW2 start from? Which port on SW2 does it reach?
2. `Gi0/2` on SW3 is `Altn BLK` (L31). Is it strange that SW2 appears?

<details>
<summary>Feedback</summary>

1. It starts from **`Gi0/2`** on SW3 (*Local Intrfce*) and reaches **`Fa0/23`** on SW2 (*Port ID*).
2. No. The port discards users' frames, but it keeps receiving CDP advertisements. This is handy: you can check where a backup cable goes **without** waiting for the day you need it.

</details>

---

<a id="l33_4"></a>
## 33.4 Putting the hotel's diagram to the test

Back to the Belvedere. The method is always the same: **one device at a time, one link at a time**, with the diagram in one hand and the output in the other.

<a id="es-l33-01"></a>
**Worked example · ES-L33-01** · first check, from `SW-CENTRAL`

```
SW-CENTRAL# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-FLOOR1        Gig 0/1           149              S I   WS-C2960- Gig 0/1
R-HOTEL          Fas 0/24          172             R S I  ISR4331/K Gig 0/0/1
```

| Line in the diagram | What CDP says | Result |
| --- | --- | --- |
| `Gi0/1` → SW-FLOOR1 `Gi0/1` | the same | **confirmed** |
| `Gi0/2` → SW-FLOOR2 `Gi0/1` | no CDP neighbor on `Gi0/2` | **not confirmed**, to be checked |
| `Fa0/24` → R-HOTEL `Gi0/0/1` | the same | **confirmed** |
| `Fa0/10` → access point | no neighbor | to be checked: the access point is from another brand |

`SW-FLOOR2` does not appear. Maybe it is not connected to the central switch, maybe its CDP is off: from here we cannot tell. We have to move to the neighbor.

**The reasoning in brief:** a confirmed line gets a check mark; a line that is not confirmed is a question, not yet an answer.

<a id="cg-l33-01"></a>
**Guided case · CG-L33-01** · second check, from `SW-FLOOR1`

`show cdp neighbors detail` gave you the address of `SW-FLOOR1`. You log in over SSH:

```
SW-FLOOR1# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-CENTRAL       Gig 0/1           158              S I   WS-C2960- Gig 0/1
SW-FLOOR2        Gig 0/2           133              S I   WS-C2960- Gig 0/1
```

Fill in the blanks.

1. `SW-FLOOR2` is connected to port **____** on **____**, using its own port **____**.
2. The three switches do not form a star, but a **____**.
3. When `SW-FLOOR1` restarts, the second floor **____**, because **____**.

<details>
<summary>Feedback</summary>

1. Port **`Gi0/2`** on **`SW-FLOOR1`**; `SW-FLOOR2` uses its own **`Gi0/1`**.
2. A **row** (a chain): central → first floor → second floor.
3. It **is cut off**, because its only path to the rest of the network goes through `SW-FLOOR1`. That explains the night of the restart.

Now the line `Gi0/2` → SW-FLOOR2 `Gi0/1` in the diagram is **disproved**: `Gi0/1` on SW-FLOOR2 is connected to SW-FLOOR1, not to the central switch.

</details>

**What about `Gi0/2` on the central switch?** `show interfaces status` (L26) lists it as `connected`: there is a cable, and there is something powered on at the other end. But what? Here is the answer to **P-L33-02**: it is **C**. If a neighbor is on and CDP does not see it, the first thing to suspect is that it **does not speak CDP**. The VLAN (**A**) and the IP address (**B**) do not matter, because CDP works at Layer 2 and between direct neighbors. Spanning Tree (**D**) does not stop these advertisements. The other possibility is that the device at the other end does support CDP, but someone has turned it off.

We need the common language: **LLDP**. On Cisco switches it is usually off, and the switch tells you so:

```
SW-CENTRAL# show lldp neighbors
% LLDP is not enabled

SW-CENTRAL# configure terminal
SW-CENTRAL(config)# lldp run
SW-CENTRAL(config)# end
```

Half a minute later, enough time to receive an advertisement:

```
SW-CENTRAL# show lldp neighbors
Capability codes:
    (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
    (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other

Device ID           Local Intf     Hold-time  Capability      Port ID
SW-BAR              Gi0/2          120        B               24
AP-HALL             Fa0/10         120        B,W             eth0

Total entries displayed: 2
```

The columns are almost the same: *Local Intf* is **your** port, and *Port ID* is **the neighbor's**, written the way the neighbor writes it (here `24` and `eth0`, because these are not Cisco devices). *Capability* uses different letters: a switch is **`B`**, *bridge*, not `S`, which in LLDP means *station*, an end device.

The access point is there, where the diagram said it was. And on `Gi0/2` there is a switch that **nobody ever drew**: `SW-BAR`. The manager remembers: two years earlier, a company had set up the till at the bar, and “they needed a cable”. They took the one from the second floor, which was then reconnected to the first floor without telling anyone.

The hotel's other switches do not appear in LLDP because `lldp run` has not been entered on them yet: **each device advertises only with the protocols it has turned on**.

<a id="f-l33-02"></a>
**Figure 33.2**

![Comparison between the diagram and reality. In the diagram, the central switch is connected directly to the switches on the first and second floors. In reality, the second floor is connected to the first, and on port Gi0/2 of the central switch there is a bar switch from another brand that is missing from the diagram. The router, the access point, and the link to the first floor are confirmed.](../figure/L33/F-L33-02.svg)

The diagram in the cabinet and the real network: a link that does not exist, a switch nobody ever drew, and a row instead of a star.

<a id="q-l33-03"></a>
**Stop and try · Q-L33-03** · *single choice*

You entered `lldp run` on `SW-CENTRAL` and you see `SW-BAR`, but not `SW-FLOOR1`, which does appear in CDP. Why?

- **A.** LLDP does not work between two Cisco devices.
- **B.** The CDP entry takes the place of the LLDP one.
- **C.** The trunk to `SW-FLOOR1` does not allow the LLDP VLAN.
- **D.** On `SW-FLOOR1`, LLDP is still off.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** It is a standard: it works between any two devices that have it turned on.
- **B.** The two tables are separate.
- **C.** LLDP does not travel in a user VLAN: it runs directly on the link.
- **D.** Correct: to appear, the neighbor has to **send** advertisements. Entering `lldp run` there too is enough.

</details>

> **Break.** If you need one, stop here. When you come back, answer these: what is the difference between *Local Intrfce* and *Port ID*? Why could you see `SW-BAR` only with LLDP?

---

<a id="l33_5"></a>
## 33.5 From suspicion to a corrected diagram

Validating a diagram does not mean glancing at an output. It means going through **every line** and writing down a result.

<a id="t-l33-04"></a>
**Table 33.4 · T-L33-04** · the method, in five steps

| Step | What you do | What you use |
| --- | --- | --- |
| 1 | Start from a device you know and turn on whatever is missing | `show cdp`, `show lldp`, `lldp run` |
| 2 | List the neighbors and compare them with the diagram **port by port** | `show cdp neighbors`, `show lldp neighbors` |
| 3 | Look for ports that are up **without** any neighbor introducing itself | `show interfaces status`, `show mac address-table` |
| 4 | Move to the neighbor and repeat, until there are no new devices | address from `detail`, then SSH |
| 5 | Correct the document: date, who checked it, what changed | the diagram, the link table, the `description` lines |

Step 3 is the one people forget. A neighbor that does not appear does **not** prove that nothing is there: a PC, an unmanaged switch, or a device with CDP and LLDP turned off says nothing. But the MAC address table (L12) gives them away: many addresses on a port that should have a single PC mean that there is a switch behind it.

> **In the real world · Two neighbors on a single port.** Sometimes `show cdp neighbors` shows **two** devices on the same *Local Intrfce*. A cable has two ends, so there is something in between: usually a small switch from another brand, which does not recognize the CDP multicast address and floods it like any other frame. It is another way to discover a device that is not in the diagram.

What about Rossi's Garage? After L32, the technician asks you for the link table, and this time you fill it in **from the outputs**, not from memory:

| From | Port | To | Port | Notes |
| --- | --- | --- | --- | --- |
| SW1-OFFICE | Gi0/1 | SW2-STOREROOM | Gi0/1 | Po1, LACP |
| SW1-OFFICE | Gi0/2 | SW2-STOREROOM | Gi0/2 | Po1, LACP |
| SW1-OFFICE | Fa0/23 | SW3-GARAGE | Gi0/1 | trunk |
| SW2-STOREROOM | Fa0/23 | SW3-GARAGE | Gi0/2 | trunk, backup (STP) |

Marta hangs it in the cabinet. The date is at the bottom.

<a id="q-l33-04"></a>
**Stop and try · Q-L33-04** · *single choice*

In the diagram, port `Fa0/8` is “reception PC”. Neither CDP nor LLDP shows any neighbors, but the MAC address table has **nine** addresses on that port. What do you write?

- **A.** “Confirmed”: no neighbor means a PC.
- **B.** “To be checked on site”: there is probably an unmanaged switch behind it.
- **C.** “Faulty port”: a PC has only one MAC address.
- **D.** “Loop”: nine addresses are a sign of a storm.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** A silent neighbor can be many things, and here the MAC address table contradicts the “PC” label.
- **B.** Correct: an unmanaged switch does not advertise itself, but it lets through the MAC addresses of everything behind it.
- **C.** The port works: it has learned nine senders.
- **D.** In a loop, the same MAC address **jumps** between different ports (L30); here nine MAC addresses stay put on one.

</details>

---

<a id="l33_6"></a>
## 33.6 How much should you reveal?

Reread the `detail` output through the eyes of a stranger: name, model, exact software version, management address, native VLAN. It all travels **in clear text**, without authentication, out of every port that is up. Anyone who plugs a laptop into a wall jack and listens for a minute already knows which device they are facing, and can look up the known vulnerabilities of that version (L53).

There is also the opposite risk: anyone can **send** fake advertisements. A diagram built from CDP is only as trustworthy as the connected devices.

The rule is common sense: **on between your own devices, off toward anything you do not control**.

| Port | CDP and LLDP | Why |
| --- | --- | --- |
| Between your own switches, routers, and access points | on | you need them, for your work and for the documentation |
| IP phones | on (CDP or LLDP, depending on the brand) | the phone needs them for the voice VLAN (L29) |
| PoE devices that negotiate power | on, if the negotiation needs them | some access points require it (L29, L50) |
| Toward the Internet or another organization | **off** | internal information given to a stranger |
| Public wall jacks, guests, cables that leave the building | **off** | anyone can plug in |

At the garage, the clear case is the parking lot cameras: their cables come out of the wall, and anyone who unplugs a camera finds a network connection. The technician has you turn off the advertisements on their ports:

```
SW1-OFFICE(config)# interface range fastEthernet 0/17 - 20
SW1-OFFICE(config-if-range)# no cdp enable
SW1-OFFICE(config-if-range)# no lldp transmit
SW1-OFFICE(config-if-range)# no lldp receive
SW1-OFFICE(config-if-range)# end
```

LLDP has **two** on/off settings per port, transmit and receive: you can listen without being heard. CDP has only one. The cameras are Class 3 and get their power based on that class, without negotiating it: turning off the advertisements does not affect them. The phone ports, on the other hand, stay as they are.

> **Common mistake · Turning everything off to be safe.** `no cdp run` and `no lldp run` on the whole switch look like the cautious choice. The next day the phones cannot find the voice VLAN, the most power-hungry access points do not get all the power they need, and whoever has to track down a fault is working blind. Turn them off **per port**, where needed.

> **On the exam.** Objective 2.3 asks you to verify documentation. Expect a diagram and an output, with the question “which link is wrong?”. Compare four things for each entry: neighbor name, local port, remote port, device type.

<a id="q-l33-05"></a>
**Stop and try · Q-L33-05** · *matching*

Match each goal with its command.

| Goal | Command |
| --- | --- |
| 1. Turn on LLDP on the whole switch | a. `no cdp enable` |
| 2. Turn off CDP on a single port | b. `show cdp neighbors detail` |
| 3. Turn off CDP on the whole switch | c. `lldp run` |
| 4. Find the IP address of a Cisco neighbor | d. `no cdp run` |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–d, 4–b.** The trick: `run` is global, `enable` belongs to the port.

</details>

---

<a id="l33_7"></a>
## 33.7 CDP and LLDP in the lab

<a id="a-l33-01"></a>
**Activity · A-L33-01** · the link table of the test bench

Open `L32_etherchannel.pkt`.

1. **The timers.** On SW1: `show cdp`. How often, in seconds, does it advertise? How long are the advertisements valid?
2. **The neighbors.** `show cdp neighbors` on SW1, SW2, and SW3. For each entry, write the sentence “from my… to their…”.
3. **The table.** Fill in the link table **only** from the outputs, and compare it with the one in 33.5. Each link must appear twice, seen from both ends.
4. **The details.** On SW1: `show cdp neighbors detail`. Find the management addresses of SW2 and SW3.
5. **LLDP.** `show lldp neighbors` on SW1; then enter `lldp run` on SW1 only and, after a minute, repeat. Now enter `lldp run` on SW2 and SW3 too, and repeat once more.
6. **A silent port.** On SW1, `interface fastEthernet0/23`, `no cdp enable`. Wait three minutes (or use *Fast Forward Time*): what does SW3 see? And SW1? At the end, restore `cdp enable`.
7. **Save** as `L33_vicini.pkt`.

<details>
<summary>What to expect</summary>

1. Advertisements every 60 seconds, valid for 180.
2. SW1 sees SW2 twice (`Gi0/1` and `Gi0/2`) and SW3 once; SW3 sees SW1 and SW2, even though its `Gi0/2` is blocked by STP. On SW1, the phone from L29 may appear too. In Packet Tracer the *Platform* column may be shorter than on a real device, for example just `2960`.
3. Four links, eight output entries in all.
4. `192.168.10.227` for SW2 and `192.168.10.228` for SW3, if you have configured `Vlan99` with its addresses.
5. The first time: LLDP is not enabled. With LLDP turned on only on SW1, you see no switches: the others are not advertising yet. Once all three have it turned on, the neighboring switches appear too. In Packet Tracer some fields of `show lldp neighbors detail` may be missing, such as the management address.
6. When the holdtime expires, the SW1 entry disappears from SW3. The SW3 entry disappears from SW1 too: `no cdp enable` makes the port stop both sending and receiving. The link itself, meanwhile, works as before.

</details>

<a id="a-l33-02"></a>
**Activity · A-L33-02** · version without instructions: someone else's diagram

This one works best with two people. One of you prepares a copy of the file (`L33_bugia.pkt`), moving **one** cable between switches to another port (configured as a trunk) and adding a fourth switch somewhere. The other gets the table from 33.5 and has to find all the differences **without looking at the cables in the workspace**, only from the command line. If you are on your own, make the changes today and go hunting in a week.

<details>
<summary>What to expect</summary>

The moved cable shows up right away: the *Local Intrfce* or the *Port ID* of an entry changes. The fourth switch appears as a neighbor of one of the three, with the default name `Switch` if nobody has changed it. If it does not appear, the port it is connected to is parked and shut down (L29), or it is err-disabled because of BPDU Guard (L31): `show interfaces status` will tell you. A good result is the corrected table, with the date and, for each difference, the output that proves it.

</details>

<a id="ct-l33-01"></a>
**Your turn · CT-L33-01** · rebuild the diagram

*Fictional case.* A small cooperative has no network diagram at all. You have access to only two switches:

```
SW-A# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-B             Gig 0/1           140              S I   WS-C2960- Gig 0/2
SW-C             Gig 0/2           166              S I   WS-C2960- Gig 0/1
R-COOP           Fas 0/24          129             R S I  ISR4331/K Gig 0/0/1
```

```
SW-B# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-A             Gig 0/2           151              S I   WS-C2960- Gig 0/1
SW-D             Fas 0/20          174              S I   WS-C2960- Gig 0/1
```

1. Draw the diagram, with the ports.
2. How many links have you found? Which one have you seen from both ends?
3. Which devices do you still have to log in to before you can say the diagram is complete? Why?
4. Can you already rule out a loop?

<details>
<summary>Solution</summary>

1. `SW-A` `Gi0/1` – `SW-B` `Gi0/2`; `SW-A` `Gi0/2` – `SW-C` `Gi0/1`; `SW-A` `Fa0/24` – `R-COOP` `Gi0/0/1`; `SW-B` `Fa0/20` – `SW-D` `Gi0/1`.
2. **Four** links. Only **SW-A–SW-B** is seen from both ends: the other three, for now, have just one witness.
3. **SW-C**, **SW-D**, and **R-COOP**: each one may have other neighbors that SW-A and SW-B do not see, because CDP shows only direct links. And on all of them you also need to check with LLDP and with `show interfaces status`, for neighbors that do not speak CDP.
4. **No.** A cable between SW-C and SW-D would close a loop, and you would not see it from SW-A or SW-B. You find out only by logging in to one of those two.

A good answer separates what you have **seen** from what you **assume**.

</details>

---

<a id="l33_8"></a>
## 33.8 Explain it in your own words

<a id="e-l33-01"></a>
**Explain it in your own words · E-L33-01** · *open answer*

Write to the hotel manager, in 5–7 lines: why the second floor went down too, how you found out without opening up the walls, and what you suggest. Use the words diagram, neighbor, and link.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that the **diagram** does not match reality, and where;
- explains that each device knows its own **neighbor** and the port it is attached to;
- suggests an action: a corrected, dated diagram, and a direct **link** for the second floor.

**Example:** “The diagram in the cabinet says that the second floor is connected to the ground floor, but that is no longer true: its cable was used for the bar, and the second floor now goes through the first. That is why restarting the first floor took them both down. We found out by asking the devices themselves: each one knows who its neighbor is and on which port. I am sending you the updated diagram, with the date. I suggest giving the second floor its own link to the ground floor again, and marking every cable that gets moved on the diagram, the same day.”

</details>

---

<a id="l33_r2"></a>
## Summary

- **CDP** (Cisco) and **LLDP** (IEEE 802.1AB) are Layer 2 protocols that devices use to introduce themselves to their **direct neighbors**. They do not need IP; CDP shows the neighbor even behind a port blocked by STP.
- **CDP:** advertisement every 60 s, valid for 180 s; usually on by default on Cisco switches. **LLDP:** every 30 s, valid for 120 s; usually off: `lldp run`.
- `show cdp neighbors`: *Device ID* (neighbor), *Local Intrfce* (**my** port), *Port ID* (**their** port), *Capability*, *Platform*. With `detail`: IP address, version, native VLAN, duplex. `show lldp neighbors` is similar: there, a switch is `B`.
- You see the **physical ports**: the members of a port channel appear one by one.
- **Validating a diagram:** compare every line port by port; investigate ports that are up but show no neighbor (status, MAC address table); move from one neighbor to the next; correct the diagram and date it.
- **Missing neighbor ≠ nothing connected:** it may be from another brand, silent, or have the protocol turned off.
- **Security:** advertisements are sent in clear text and are not authenticated. Keep them on between your own devices and toward phones; turn them off toward the outside: `no cdp enable`, `no lldp transmit`, `no lldp receive` on the port.

---

<a id="l33_v"></a>
## 33.9 Lesson quiz

Twelve questions; the last four review L28, L29, L31, and L32. Note how sure you are, then check in section 33.10.

<a id="v-l33-01"></a>
### V-L33-01 · single choice

In `show cdp neighbors`, what does the *Port ID* column show?

- **A.** The neighbor's port that the cable reaches.
- **B.** The local port that the cable starts from.
- **C.** The number of the TCP port used by CDP.
- **D.** The Spanning Tree port ID.

<a id="v-l33-02"></a>
### V-L33-02 · single choice

What are the default LLDP timers on Cisco switches?

- **A.** Advertisement every 60 s, valid for 180 s
- **B.** Advertisement every 2 s, valid for 20 s
- **C.** Advertisement every 30 s, valid for 120 s
- **D.** Advertisement every 30 s, valid for 180 s

<a id="v-l33-03"></a>
### V-L33-03 · read an output

The diagram says: “`SW-NORTH` `Gi0/1` – `SW-SOUTH` `Gi0/1`”. On `SW-NORTH` you read:

```
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-SOUTH         Gig 0/2           147              S I   WS-C2960- Gig 0/1
```

What is right in the diagram, and what needs correcting?

<a id="v-l33-04"></a>
### V-L33-04 · true or false, with reasons

“If `show cdp neighbors` shows nothing on `Fa0/7`, nothing is connected to that port.”

<a id="v-l33-05"></a>
### V-L33-05 · find the mistake

A colleague wants the switch to stop advertising itself with CDP **only** on the port toward the provider, and types:

```
SW-OFFICES(config)# interface gigabitEthernet0/2
SW-OFFICES(config-if)# exit
SW-OFFICES(config)# no cdp run
```

What did they really do? Write the right commands.

<a id="v-l33-06"></a>
### V-L33-06 · put in order

Put in order the steps for checking the diagram of a network you do not know, starting from a switch you have access to.

- **A.** Log in to the neighbor over SSH and repeat the check from there.
- **B.** Compare each entry in the output with the diagram, port by port.
- **C.** Correct the diagram and write the date on it.
- **D.** Find the neighbor's address with `show cdp neighbors detail`.
- **E.** List the neighbors with `show cdp neighbors` and `show lldp neighbors`.

<a id="v-l33-07"></a>
### V-L33-07 · single choice

Which piece of information will you **not** find in `show cdp neighbors detail`?

- **A.** The neighbor's software version
- **B.** The neighbor's `enable` password
- **C.** The neighbor's native VLAN
- **D.** The neighbor's management IP address

<a id="v-l33-08"></a>
### V-L33-08 · scenario

A network has Cisco switches and switches from another brand. You want a single command, the same on all the Cisco switches, that shows **all** the neighboring switches. What do you turn on, where, and why is CDP not enough?

<a id="v-l33-09"></a>
### V-L33-09 · review L29 · single choice

An IP phone from a brand other than Cisco does not get the voice VLAN. The port is configured correctly, and LLDP is off on the switch. What is the first fix to try?

- **A.** Turn the port into a trunk.
- **B.** Set the voice VLAN as the port's access VLAN.
- **C.** Turn off PoE on the port.
- **D.** Turn on LLDP on the switch.

<a id="v-l33-10"></a>
### V-L33-10 · review L28 · scenario

This message appears on the console: `%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/1 (999), with SW-SOUTH GigabitEthernet0/1 (1).` Which of the two sides has the wrong native VLAN, if the design calls for 999? How do you fix it? And why is turning off CDP not a solution?

<a id="v-l33-11"></a>
### V-L33-11 · review L31 · single choice

You connect a Cisco switch to a port with PortFast and BPDU Guard. Why, after a few seconds, does `show cdp neighbors` not show it?

- **A.** PortFast turns off CDP on the port.
- **B.** The port is err-disabled, so it is down.
- **C.** BPDU Guard discards the CDP advertisements and leaves the port up.
- **D.** CDP requires the port to be a trunk.

<a id="v-l33-12"></a>
### V-L33-12 · review L32 · read an output

`show etherchannel summary` on `SW-EAST` shows `Po1(SU)` with `Gi0/1(P)` and `Gi0/2(I)`. Then:

```
SW-EAST# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-WEST          Gig 0/1           142              S I   WS-C2960- Gig 0/1
SW-CANTEEN       Gig 0/2           160              S I   WS-C2960- Gig 0/1
```

Why does `Gi0/2` not join the channel?

---

<a id="l33_s"></a>
## 33.10 Explained solutions

<a id="s-v-l33-01"></a>
### Solution V-L33-01

**Correct answer: A.**

- **A.** Correct: it is the other end of the cable.
- **B.** That is *Local Intrfce*.
- **C.** CDP does not use TCP: it travels in frames, at Layer 2.
- **D.** The STP port ID is something else (`128.25`, L30), and it does not appear here.

Reread [33.3](#l33_3).

<a id="s-v-l33-02"></a>
### Solution V-L33-02

**Correct answer: C.**

- **A.** These are the CDP timers.
- **B.** These are the Spanning Tree *hello* and *max age* timers.
- **C.** Correct.
- **D.** This mixes the LLDP advertisement interval with the CDP holdtime.

<a id="s-v-l33-03"></a>
### Solution V-L33-03

Right: the neighbor (`SW-SOUTH`) and **its** port, `Gi0/1` (*Port ID*). To be corrected: the port on `SW-NORTH`, which is **`Gi0/2`** (*Local Intrfce*), not `Gi0/1`. The correct line is “`SW-NORTH` `Gi0/2` – `SW-SOUTH` `Gi0/1`”. Reread [33.3](#l33_3).

<a id="s-v-l33-04"></a>
### Solution V-L33-04

**False.** The device may not speak CDP (a PC, a switch from another brand), or may have it turned off. Check `show lldp neighbors`, `show interfaces status`, and the MAC address table. Reread [33.5](#l33_5).

<a id="s-v-l33-05"></a>
### Solution V-L33-05

`no cdp run` is a **global** command: it turned off CDP on the **whole** switch. First turn it back on, then turn it off on the port:

```
SW-OFFICES(config)# cdp run
SW-OFFICES(config)# interface gigabitEthernet0/2
SW-OFFICES(config-if)# no cdp enable
```

If LLDP is on too, the same port needs `no lldp transmit` and `no lldp receive`. Reread [33.6](#l33_6).

<a id="s-v-l33-06"></a>
### Solution V-L33-06

**Correct order: E, B, D, A, C.** First the neighbors, then the comparison, then you move on; you close the document at the end, when no new devices appear.

<a id="s-v-l33-07"></a>
### Solution V-L33-07

**Correct answer: B.**

- **A.** It is there, in full: this is one of the reasons not to advertise yourself to strangers.
- **B.** Correct: CDP does not send passwords.
- **C.** It is there, and it helps you discover trunks with different native VLANs.
- **D.** It is there, if the neighbor has an address configured.

<a id="s-v-l33-08"></a>
### Solution V-L33-08

Turn on **LLDP** (`lldp run`) on all the Cisco switches and check that it is also active on the others; then use `show lldp neighbors`. CDP is not enough because it is proprietary: switches from other brands do not usually speak it. CDP can stay on alongside LLDP.

<a id="s-v-l33-09"></a>
### Solution V-L33-09

**Correct answer: D.**

- **A.** The phone's port stays an access port, with the voice VLAN.
- **B.** The PC behind the phone would end up in the voice VLAN.
- **C.** You would cut the phone's power.
- **D.** Correct: a phone that does not speak CDP learns the VLAN from the switch through **LLDP-MED**, and the switch must have LLDP on. (On some models the VLAN can also be set by hand or received through DHCP, but this is the first fix to try.)

Reread [29.4 in L29](L29_bordo_rete.md#l29_4).

<a id="s-v-l33-10"></a>
### Solution V-L33-10

The wrong side is **SW-SOUTH**, which has native VLAN 1. Fix it on its `Gi0/1` with `switchport trunk native vlan 999`. Turning off CDP would make the **message** disappear, not the problem: untagged traffic would keep ending up in the wrong VLAN. Reread [28.4 in L28](L28_trunk.md#l28_4).

<a id="s-v-l33-11"></a>
### Solution V-L33-11

**Correct answer: B.**

- **A.** PortFast affects only Spanning Tree.
- **B.** Correct: the first BPDU caused the port to shut down, and nothing passes through a port that is down, including CDP.
- **C.** BPDU Guard does not filter: it shuts the port down.
- **D.** CDP works on access ports too.

Reread [31.6 in L31](L31_rapid_pvst.md#l31_6).

<a id="s-v-l33-12"></a>
### Solution V-L33-12

The cable on `Gi0/2` does not go to `SW-WEST`: it goes to **`SW-CANTEEN`**. All the cables in a channel must connect the **same two** devices, so the port stays on its own, `(I)`. The configuration may be perfect: it is the **cabling** that is wrong, and without CDP you would have been searching for a long time. Reread [32.5 in L32](L32_etherchannel.md#l32_5).

---

<a id="l33_k"></a>
## 33.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L33-01 | CDP and LLDP: who defines them? | CDP belongs to Cisco; LLDP is the IEEE 802.1AB standard |
| K-L33-02 | Default CDP timers? | Advertisement every 60 s, valid for 180 s |
| K-L33-03 | Default LLDP timers? | Advertisement every 30 s, valid for 120 s |
| K-L33-04 | Which neighbors do you see? | Only the ones connected directly |
| K-L33-05 | *Local Intrfce* and *Port ID*? | My port; the neighbor's port |
| K-L33-06 | What does `detail` add? | IP address, version, native VLAN, duplex |
| K-L33-07 | How do you turn on LLDP on a Cisco switch? | `lldp run`, in global configuration mode |
| K-L33-08 | Turning off CDP: globally and per port? | `no cdp run`; `no cdp enable` on the interface |
| K-L33-09 | Where is it best to turn off CDP and LLDP? | Toward the Internet, other organizations, guests, and wall jacks that strangers can reach |
| K-L33-10 | Port up, no neighbor: what do you think? | Another brand, a silent device, or the protocol turned off: check LLDP and the MAC address table |

---

<a id="l33_f"></a>
## Lesson sources

- IEEE Std 802.1AB-2016, *Station and Media Access Control Connectivity Discovery* (LLDP: TLVs, multicast address, timers), replaced in November 2026 by IEEE Std 802.1AB-2026.
- ANSI/TIA-1057, *LLDP for Media Endpoint Devices* (LLDP-MED), 2006.
- Cisco, guides for the Catalyst 2960-X (IOS 15.2(6)E) and the Catalyst 9300 (IOS XE 17.12.x): CDP and LLDP commands and default values; *Cisco IOS Cisco Discovery Protocol Command Reference* and *Application Services Configuration Guide*, IOS XE: output format.
- Cisco, [*Troubleshoot Layer 2 Loops* (document 221191, Catalyst 9000)](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9200-series-switches/221191-troubleshoot-layer-2-loops.html): CDP neighbors seen from `Altn BLK` ports.
- Cisco, [*Best Practices for Catalyst 6500/6000 Series and Catalyst 4500/4000 Series Switches Running Cisco IOS Software* (document 24330)](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/24330-185.html): devices that do not recognize CDP frames flood them.
- Cisco Networking Academy, Packet Tracer online help, [list of 2960 commands](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): `lldp run`, `lldp transmit`, `lldp receive`, `cdp enable` (version 9.2, accessed December 22, 2026).
- Cisco Networking Academy, Packet Tracer activity [10.8.1, *Configure CDP, LLDP, and NTP*](https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/10.8.1%20Packet%20Tracer%20-%20Configure%20CDP,%20LLDP,%20and%20NTP.docx): LLDP and CDP per port on switches. Student copy hosted by Radford University, accessed December 22, 2026.
- Cisco, official exam topics for 200-301 v2.0: objective 2.3.

The Hotel Belvedere and the other cases are fictional. The outputs are reconstructed from the format of the 2960 with IOS 15 and shortened: spacing, codes, and closing lines change with the version. Still to be confirmed: how the *Device ID* behaves with the domain name.

---

[← Lesson 32 · EtherChannel and LACP](L32_etherchannel.md) · [Contents](../README.md#contents) · [Lesson 34 · How a router decides →](L34_router_decide.md)
