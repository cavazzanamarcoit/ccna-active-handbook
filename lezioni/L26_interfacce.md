<a id="l26"></a>
# Lesson 26 · Interfaces: status, speed, duplex, and errors

*Part IV · Hands on the devices*

| | |
| --- | --- |
| **Time** | About two hours. The natural place for a break is after section 26.4. |
| **You need** | A notebook, a calculator, Packet Tracer, and the file `L25_ssh.pkt` from activity A-L25-01. |
| **Before this lesson** | [L09 Copper: signals, cables, and connectors](L09_rame.md) (pairs, 100BASE-TX and 1000BASE-T), [L10 Fiber and transceivers](L10_fibra_e_moduli.md) (modules that must match), [L25 Basic configuration and SSH access](L25_configurazione_base_ssh.md) (`show ip interface brief`, SVI). You also need the FCS from [11.5 in L11](L11_ethernet_frame_mac.md#l11_5) and duplex from [12.5 in L12](L12_switch.md#l12_5). |
| **CCNA v2.0 exam** | 1.1: troubleshoot interface and cable problems, on copper and fiber (collisions, errors, mismatched duplex and speed, distance, signal levels, pinouts, cable types). 2.1.a: configure physical interfaces. 2.4: troubleshoot with `show` commands. |

**By the end of this lesson, you will be able to:**

1. read the **status** of an interface (`up/up`, `down/down`, `administratively down`, `err-disabled`) and say at which layer to look for the fault;
2. configure the **description**, **speed**, and **duplex**, and explain what **auto-negotiation** does and when it fails;
3. read `show interfaces status` and `show interfaces` line by line;
4. interpret the **error counters** (CRC, runts, giants, input errors, collisions, late collisions) and calculate an **error rate**;
5. recognize a **duplex mismatch**, and **cable** and **fiber** problems, from their symptoms.

---

<a id="l26_1"></a>
## 26.1 Today's problem: the PC that is slow only in office 3

*A separate case, with made-up names.* **Moretti & Co.** is an architecture firm with three offices, a printer, and a server for its projects, all connected to an old Catalyst 2960 switch called `SW-STUDIO`. For months the architect who works in office 3 has been complaining: opening a project from the server takes forever, while in offices 1 and 2 the same files open in a few seconds.

They have already tried everything: a new PC, then a new, certified cable. Nothing changed. Pings to the server almost always get a reply, with a few losses now and then. A friend of the architect, who “knows a bit about networks”, connects to the switch and sends you a photo of the screen:

```
SW-STUDIO#show interfaces status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     PC office 1        connected    1          a-full  a-100 10/100BaseTX
Fa0/2     PC office 2        connected    1          a-full  a-100 10/100BaseTX
Fa0/3     PC office 3        connected    1            full    100 10/100BaseTX
Fa0/4     Printer            connected    1          a-full  a-100 10/100BaseTX
…
```

> “The three ports look the same: all connected, all at 100. And yet one of them is different, I can feel it. But which line should I look at?”

By the end of the lesson you will be able to read that photo, and also the other output you will ask her to send. And on the test bench at Rossi's Garage, you will see again the crushed cable from L09, along with the CRC errors that L11 promised you.

<a id="l26_p"></a>
### Take a guess

<a id="p-l26-01"></a>
**Take a guess · P-L26-01** · *prediction*

A switch port is configured by hand with speed 100 and full duplex. The PC connected to it has its network card set to automatic, as all network cards are by default. What happens?

- **A.** The link does not come up.
- **B.** The link comes up at 100 Mbit/s, but the PC works in half duplex: errors and slowness when there is traffic.
- **C.** The link comes up at 100 Mbit/s in full duplex on both sides: all is well.
- **D.** The PC realizes that the switch is fast and connects at 1 Gbit/s.

<a id="p-l26-02"></a>
**Take a guess · P-L26-02** · *prediction*

The CRC error counter of a port reads **4,817**. Is that a problem?

- **A.** Yes, always: any number other than zero means there is a fault right now.
- **B.** No: CRC errors are normal, and Ethernet corrects them.
- **C.** You cannot say without knowing how long the counter has been counting, out of how many frames, and whether it is still growing.
- **D.** Yes, but only if it goes above 10,000.

The answers will come in sections 26.4 and 26.5.

<a id="l26_r"></a>
### What you need to know already

<a id="r-l26-01"></a>
**Quick check · R-L26-01**

How many pairs of wires do 100BASE-TX and 1000BASE-T use? What can happen to a Gigabit link if one pair is damaged?

<details>
<summary>Feedback</summary>

100BASE-TX uses **2**, 1000BASE-T uses **all 4**. With a damaged pair, many network cards **fall back** to 100 Mbit/s, which can do without it. Reread [9.6 in L09](L09_rame.md#l09_6).

</details>

<a id="r-l26-02"></a>
**Quick check · R-L26-02**

What does a network card do when the FCS check of a frame fails?

<details>
<summary>Feedback</summary>

It **discards** the frame, silently: the CRC detects the error but does not correct it, and Ethernet does not ask for the frame to be sent again. If necessary, TCP will take care of that. Reread [11.5 in L11](L11_ethernet_frame_mac.md#l11_5).

</details>

<a id="r-l26-03"></a>
**Quick check · R-L26-03**

What is the difference between half duplex and full duplex? In which of the two can there be collisions?

<details>
<summary>Feedback</summary>

In **half duplex**, a device either transmits or receives, taking turns, and if two devices transmit at the same time there is a **collision**. In **full duplex**, a device transmits and receives at the same time, and collisions do not exist. Reread [12.5 in L12](L12_switch.md#l12_5).

</details>

---

<a id="l26_2"></a>
## 26.2 Interfaces: names, descriptions, turning them on

In IOS every physical port is an **interface**, with a name made of a type and some numbers (L24). On the 2960: `FastEthernet0/3` (shortened to `Fa0/3`) or `GigabitEthernet0/1` (`Gi0/1`). On IOS XE switches, which can be stacked in groups, there is one more number: `GigabitEthernet1/0/3` means switch 1, module 0, port 3. Ports that run at 10 Gbit/s are called `TenGigabitEthernet`.

**The description.** Every interface can have a label for human beings:

```
SW-STUDIO(config)#interface FastEthernet0/3
SW-STUDIO(config-if)#description PC office 3
```

This is the *Name* column of `show interfaces status`. It looks like a detail, but it is the difference between “port 3” and “the PC in office 3” when you are hunting for a fault at eight in the evening. Documenting your ports is a good habit from day one.

**Several ports at once.** To configure many ports with the same commands, there is `interface range`:

```
SW-STUDIO(config)#interface range FastEthernet0/9 - 12
SW-STUDIO(config-if-range)#description Free
```

**Turning ports on and off.** `shutdown` turns a port off, `no shutdown` turns it back on. On Cisco switches, ports are **on** by default: you just plug in a cable. On routers it is the opposite: interfaces start out turned off, and you have to turn them on by hand (L35). For security, the unused ports of a switch are turned off and parked in a separate VLAN: you will do this in L29 and L57.

---

<a id="l26_3"></a>
## 26.3 The status of an interface, in two words

The first line of `show interfaces`, and the *Status* and *Protocol* columns of `show ip interface brief` that you saw in L25, describe an interface with **two** words.

- The first (*line status*) is about **Layer 1**: is there a signal, is the physical link up?
- The second (*line protocol*) is about **Layer 2**: does the link really work, do frames get through?

<a id="t-l26-01"></a>
**Table 26.1 · T-L26-01** · the states of an interface

| Status (`show interfaces`) | In `show interfaces status` | What it means | Where to look |
| --- | --- | --- | --- |
| `up`, line protocol `up` | `connected` | everything is fine, at least at Layers 1 and 2 | if there is a problem, in the counters (26.5) or at a higher layer |
| `down`, line protocol `down` | `notconnect` | no link: cable unplugged or broken, device turned off, different speeds set by hand at the two ends, wrong modules or fibers | Layer 1 |
| `administratively down`, line protocol `down` | `disabled` | someone typed `shutdown` | the configuration: `no shutdown` |
| `down`, line protocol `down` (`err-disabled`) | `err-disabled` | the switch turned the port off to protect itself (L31, L57) | the cause, then `shutdown` and `no shutdown` |
| `up`, line protocol `down` | — | the signal is there, but Layer 2 is not working | rare on switch ports; you saw it on the SVI in L25 |

Here is the first line of `show interfaces` in the three most common cases:

```
FastEthernet0/3 is up, line protocol is up (connected)
FastEthernet0/5 is down, line protocol is down (notconnect)
FastEthernet0/6 is administratively down, line protocol is down (disabled)
```

**All the ports at a glance.** `show interfaces status` shows one line per port, and on a switch it is often the first command to run:

```
SW-STUDIO#show interfaces status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     PC office 1        connected    1          a-full  a-100 10/100BaseTX
Fa0/2     PC office 2        connected    1          a-full  a-100 10/100BaseTX
Fa0/3     PC office 3        connected    1            full    100 10/100BaseTX
Fa0/4     Printer            connected    1          a-full  a-100 10/100BaseTX
Fa0/5                        notconnect   1            auto   auto 10/100BaseTX
Fa0/6     Meeting room       disabled     1            auto   auto 10/100BaseTX
…
Gi0/1     Server             connected    1          a-full a-1000 10/100/1000BaseTX
Gi0/2                        notconnect   1            auto   auto 10/100/1000BaseTX
```

The columns: *Port*, *Name* (the description), *Status* (from table 26.1), *Vlan* (the VLAN of the port, or `trunk`, L28), *Duplex* and *Speed*, *Type* (what the port can do: `10/100BaseTX` goes up to 100 Mbit/s, `10/100/1000BaseTX` up to 1 Gbit/s). On a port with nothing connected, *Duplex* and *Speed* show only the setting, `auto`.

The detail that the architect's friend did not notice is the prefix **`a-`**, which means “**negotiated** automatically”. Ports 1, 2, and 4 have `a-full a-100`: speed and duplex agreed with the PC. Port 3 has `full 100`, without `a-`: these values were **typed by hand** in the configuration. You are about to see what that leads to.

(In Packet Tracer the prefix may be missing: on a negotiated port you may simply find `auto auto`. You can still see the difference from a port set by hand, `full 100`.)

<a id="q-l26-01"></a>
**Stop and try · Q-L26-01** · *read an output*

In the line `Fa0/6     Meeting room       disabled     1            auto   auto 10/100BaseTX`, what does `disabled` mean, and what would make the port work again?

- **A.** The port was turned off with `shutdown`; you turn it back on with `no shutdown`.
- **B.** The cable is unplugged; you have to plug it back in.
- **C.** The switch turned it off to protect itself; it comes back on by itself after 5 minutes.
- **D.** The port is faulty and must be replaced.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: `disabled` corresponds to `administratively down`. On the interface: `no shutdown`.
- **B.** An unplugged cable gives `notconnect`.
- **C.** This describes `err-disabled`, and automatic recovery is off by default.
- **D.** A hardware fault does not show up as `disabled`: this status tells you that it was a choice made in the configuration.

</details>

---

<a id="l26_4"></a>
## 26.4 Speed, duplex, and auto-negotiation

A `10/100/1000BaseTX` port can work at three speeds, in half or full duplex. So can the PC on the other side, usually. Who decides? By default, they decide **together**: as the link comes up, the two sides exchange a short message listing what they can do, and they choose the best combination they have in common. This is **auto-negotiation**, defined in the Ethernet standard. On the switch it corresponds to `speed auto` and `duplex auto`, the default values.

You can also set them by hand:

```
SW-STUDIO(config)#interface FastEthernet0/3
SW-STUDIO(config-if)#speed 100
SW-STUDIO(config-if)#duplex full
```

With speed and duplex fixed, that is, set by hand, the port **stops negotiating**: it no longer sends its list. And this is where the trouble starts.

**When one side negotiates and the other does not.** The side still set to automatic listens, receives no list, and has to manage on its own.

- It can work out the **speed**: from the shape of the signal, it can tell whether it is arriving at 10 or 100 Mbit/s (this is called *parallel detection*).
- It cannot work out the **duplex**: nothing in the signal shows it. So the standard tells it to make the cautious choice, **half duplex**, the one that suited the days of hubs.

Here is the answer to **P-L26-01**: it is **B**. The PC works out the speed, 100 Mbit/s, and the link comes up; but since it does not receive the switch's list, it settles on **half duplex**. The switch, set by hand, works in **full**. This is a **duplex mismatch**, a disagreement about duplex: the link works, and with little traffic it even looks normal, but under load it produces errors and slowness. The link does not stay down (**A**): it would stay down if **the speeds** had been set by hand to different values at the two ends. All is not well (**C**): the PC has no way of knowing that the switch is in full. And the PC cannot run at 1 Gbit/s (**D**) on a port that only goes up to 100.

This is exactly the situation at Moretti & Co.: years ago someone set `Fa0/3` by hand to `speed 100` and `duplex full` (perhaps for an old printer that did not negotiate well), and that configuration stayed there when a PC took the printer's place.

<a id="t-l26-02"></a>
**Table 26.2 · T-L26-02** · what happens at the two ends of a cable (10/100 ports)

| Side A | Side B | Result |
| --- | --- | --- |
| auto | auto | the best combination in common, usually 100 full: **ok** |
| 100 full, fixed | 100 full, fixed | 100 full: **ok**, but it has to be maintained by hand on both sides |
| 100 full, fixed | auto | B detects 100 and chooses **half**: **duplex mismatch** |
| 100 half, fixed | auto | B detects 100 and chooses half: they agree, but in half (collisions are normal, performance is lower) |
| 100, fixed | 10, fixed | different speeds: the link **does not come up** (`notconnect`) |

The practical rule: **auto on both sides**, with rare exceptions; if an old device really will not negotiate, **set both sides by hand** to the same values. Never one side fixed and the other automatic.

> **Under the hood · What about 1 Gbit/s?** On copper, 1000BASE-T **requires** auto-negotiation: the two sides also use it to agree on which one provides the timing reference for the signal. This is why duplex mismatch is a problem almost only on 10 and 100 Mbit/s links, and at 1 Gbit/s half duplex is not used in practice. According to the standard, a device that wants only Gigabit keeps negotiating and offers just that speed. What exactly a copper port does when you type `speed 1000` varies between models: check the guide for your device.

<a id="q-l26-02"></a>
**Stop and try · Q-L26-02** · *single choice*

Which of these pairs of settings produces a duplex mismatch?

- **A.** Switch `auto`, PC `auto`.
- **B.** Switch `speed 100`, PC set by hand to 10.
- **C.** Switch `speed 100` + `duplex full`, PC set by hand to 100 full.
- **D.** Switch `speed 100` + `duplex full`, PC `auto`.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** Both negotiate: they come to an agreement.
- **B.** Different speeds: the link does not come up at all. It is a fault, but not a duplex mismatch.
- **C.** Both set by hand to the same values: it works.
- **D.** Correct: the switch does not negotiate, the PC detects 100 and chooses half.

</details>

> **Break.** If you need one, stop here. When you come back, answer these: what does `a-` mean in `show interfaces status`? Why does the automatic side, facing a fixed side, choose half duplex?

---

<a id="l26_5"></a>
## 26.5 The counters in `show interfaces`

`show interfaces status` tells you **how** a port is connected. To find out **how well it is working**, you need `show interfaces` followed by the name of the port: a whole page of information. This is the output you asked the architect's friend for.

```
SW-STUDIO#show interfaces FastEthernet0/3
FastEthernet0/3 is up, line protocol is up (connected)
  Hardware is Fast Ethernet, address is 0019.e8a2.7c03 (bia 0019.e8a2.7c03)
  Description: PC office 3
  MTU 1500 bytes, BW 100000 Kbit/sec, DLY 100 usec,
     reliability 252/255, txload 9/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s, media type is 10/100BaseTX
  input flow-control is off, output flow-control is unsupported
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input never, output 00:00:01, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 62000 bits/sec, 97 packets/sec
  5 minute output rate 3517000 bits/sec, 305 packets/sec
     9184522 packets input, 1873409121 bytes, 0 no buffer
     Received 41236 broadcasts (12877 multicasts)
     27419 runts, 0 giants, 0 throttles
     103562 input errors, 76143 CRC, 0 frame, 0 overrun, 0 ignored
     0 watchdog, 12877 multicast, 0 pause input
     0 input packets with dribble condition detected
     21843310 packets output, 29870533112 bytes, 0 underruns
     0 output errors, 0 collisions, 2 interface resets
     0 unknown protocol drops
     0 babbles, 0 late collision, 0 deferred
     0 lost carrier, 0 no carrier, 0 PAUSE output
     0 output buffer failures, 0 output buffers swapped out
```

You do not have to understand every line. You have to know how to find the **six things** that matter.

<a id="f-l26-01"></a>
**Figure 26.1**

![The output of the show interfaces command for port FastEthernet0/3, with six highlighted areas: the up/up status in the first line; the MAC address and the description; full duplex at 100 Mbit/s; the line saying that the counters have never been cleared; the traffic over the last five minutes; and the error counters, with 27,419 runts, 103,562 input errors, and 76,143 CRC.](../figure/L26/F-L26-01.svg)

The six areas of `show interfaces` you should always read: status, identity, duplex and speed, how long the counters have been counting, current load, errors.

The first areas are quick to read.

1. **Status:** `up`, `up`. Layers 1 and 2 are working.
2. **Identity:** the MAC address of the port and the description.
3. **Duplex and speed** decided by this port: `Full-duplex, 100Mb/s`.
4. **How long the counters have been counting:** `never` (they have never been cleared), so they started when the switch was turned on. The switch has been on for six weeks: every counter is a six-week total.
5. **The current load:** the average over the last five minutes. Right now the port is sending about 3.5 Mbit/s to the PC (the architect is opening a project). `txload 9/255` says the same thing in another way: about 3.5% of the capacity.

Area 6 is the one you are interested in.

<a id="t-l26-03"></a>
**Table 26.3 · T-L26-03** · the counters you need to know

| Counter | What it counts | Typical causes |
| --- | --- | --- |
| `packets input` / `packets output` | frames received / transmitted | — (you need them to calculate proportions; here Cisco counts the frames that arrived without errors, but when errors are few the difference is negligible) |
| **`runts`** | frames received that are **shorter than 64 bytes**, the Ethernet minimum (L11) | collisions, duplex mismatch (on the full side), faulty network cards |
| **`giants`** | frames received that are **longer than the maximum** (1518 bytes, or 1522 with the VLAN tag from L28) | different maximum sizes at the two ends (*jumbo* frames), faulty network cards |
| **`CRC`** | frames whose **FCS does not match** (L11), discarded | damaged cable or cable that is too long, badly fitted or dirty connector, electrical interference (L09, L10); duplex mismatch (full side) |
| `frame` | frames with a CRC error and a number of bits that is not a multiple of 8 | same as CRC |
| **`input errors`** | **total** of the incoming errors: runts, giants, CRC, frame, overrun, ignored, and others | — (it is the sum; look at the individual items) |
| `output errors` | errors that prevented a frame from being transmitted | late collisions, port problems |
| **`collisions`** | collisions during transmission | **normal in half duplex**, if there are few; in **full duplex** they must stay at **zero** |
| **`late collision`** | collisions that happened **after the first 64 bytes** of the frame | **duplex mismatch** (on the half side), cable longer than 100 m |
| `interface resets` | number of times the port has reset itself | unstable link, faulty cable or connector |
| `Total output drops`, full queues | frames discarded because the port was too busy | congestion (L06): this is not a cable fault |

In our output: `27419 runts` + `76143 CRC` = `103562 input errors`. Here the sum works out exactly; in general it does not always, because a frame can have more than one defect and some errors do not have an item of their own.

**A number on its own is not enough.** Here is the answer to **P-L26-02**: it is **C**. A counter has been counting since the switch was turned on, or since someone cleared it (area 4). 4,817 errors in one day out of a few thousand frames are a disaster; 4,817 errors built up over a year, perhaps all of them during a thunderstorm six months ago, out of billions of frames, are ancient history. It is not true that any number other than zero means there is a fault right now (**A**). The errors are not “normal” (**B**): a healthy full-duplex link has CRC at zero or close to it, and Ethernet does not correct anything, it discards (L11). And there is no magic threshold such as 10,000 (**D**): what matters is the **proportion**, and whether the number **is growing**.

This is why the method has two steps.

1. **The proportion.** Divide the errors by the frames received.
2. **The growth.** Clear the counters of the port and look again after a few minutes of normal work:

```
SW-STUDIO#clear counters FastEthernet0/3
Clear "show interface" counters on this interface [confirm]
SW-STUDIO#
```

From then on, area 4 will tell you how long they have been counting, for example `Last clearing of "show interface" counters 00:10:04`. Clearing the counters does not repair anything: it lets you see what is happening **now**.

<a id="es-l26-01"></a>
**Worked example · ES-L26-01** · the error rate of port 3 (the calculation promised in L11)

In L11 you learned that a damaged frame is discarded and **counted**. Here is how to use that count.

1. **CRC errors out of frames received:** 76,143 / 9,184,522 = 0.0083, that is, about **0.83%**.
2. **All incoming errors:** 103,562 / 9,184,522 ≈ **1.13%**.
3. **In words:** counting only the CRC errors, about **one frame in 120** that the PC sends to the switch arrives damaged and is thrown away (9,184,522 / 76,143 ≈ 120.6).
4. **Is that a lot?** On a healthy copper link, in full duplex, the right number is **zero**, or a handful in months. One in 120 is huge. And since the session with the server runs over TCP (L22), every frame thrown away causes a wait and a retransmission, and TCP slows down because it thinks the network is congested: this is why opening a project “takes forever”.
5. **Is it still happening?** These are six weeks of data: you need to clear the counters and watch (CG-L26-01).

**The reasoning in brief:** errors ÷ frames received, then clear the counters and see whether they grow. An absolute number, on its own, tells you nothing.

> **Common mistake · Looking for the fault at the wrong end of the cable.** The **input** counters of a port tell you about the frames that **arrive** at that port, in other words, what **the other end transmitted**. If `Fa0/3` receives damaged frames, the problem is somewhere between the PC's network card and the port: the cable, the connectors, the PC's network card, or a disagreement between the two. It does not mean that the switch is faulty.

---

<a id="l26_6"></a>
## 26.6 The duplex mismatch, and the case solved

Why does a disagreement about duplex produce runts and CRC errors in particular? Follow the two sides.

- The **PC, in half duplex**, behaves as if it were on a hub (L12): it listens before transmitting, and if it hears something arriving while it is transmitting, it assumes there is a **collision**, **cuts off** the frame partway through, and tries again later.
- The **switch, in full duplex**, transmits whenever it wants, even while the PC is transmitting: in full duplex, this is allowed.

When the switch sends the PC part of a file while the PC is also transmitting, the PC sees a “collision”, cuts its frame short, and sends it again. The switch receives a piece of a frame: if it is shorter than 64 bytes, the switch counts it as a **runt**; if it is longer but cut short, its FCS does not match and the switch counts it as a **CRC** error. And when the PC hears the “collision” after it has already transmitted more than 64 bytes, the collision is **late**: the PC counts **late collisions**, which should never occur in a properly built half-duplex network. After a late collision, many network cards do **not** send the frame again: it is lost, and TCP has to make up for it, more slowly.

<a id="f-l26-02"></a>
**Figure 26.2**

![In half duplex two devices take turns transmitting, and collisions are detected within the first 64 bytes. In full duplex they transmit at the same time with no collisions. In a duplex mismatch the PC in half duplex cuts off its frames when the switch transmits: the PC counts late collisions, the switch receives truncated frames and counts runts and CRC errors.](../figure/L26/F-L26-02.svg)

In a duplex mismatch, the half-duplex side cuts off its frames when the other side transmits: one side counts late collisions, the other counts runts and CRC errors.

**The case solved.** Now the photo from Moretti & Co. explains itself:

- in `show interfaces status`, `Fa0/3` has `full 100` **without `a-`**: speed and duplex set by hand, while the PC negotiates, as it does by default;
- in `show interfaces`, the port is `Full-duplex` and receives **runts** and **CRC** errors, about 1% of the frames: it is the full side of a duplex mismatch;
- the new cable and the new PC changed nothing, because the problem was in the **port configuration**. Occasional ping losses (L21) and slowness only under load are the typical symptoms.

The fix is to set the port back to automatic, like the others:

```
SW-STUDIO(config)#interface FastEthernet0/3
SW-STUDIO(config-if)#speed auto
SW-STUDIO(config-if)#duplex auto
SW-STUDIO(config-if)#end
SW-STUDIO#copy running-config startup-config
```

The link goes down and comes back up in a moment, just long enough to negotiate. Afterward, `show interfaces status` shows `a-full a-100` on `Fa0/3` too. Then you clear the counters and check again after some normal work: the errors must stay at zero.

> **In the real world · The message that warns you, between Cisco devices.** When there is another Cisco device at the other end of the cable, the two introduce themselves to each other with the **CDP** protocol (you will see it in L33), which, among other things, states the duplex of each one. If they do not match, a message like this appears: `%CDP-4-DUPLEX_MISMATCH: duplex mismatch discovered on FastEthernet0/1 (not full duplex), with SW-B FastEthernet0/1 (full duplex).` With a PC or a printer, which do not speak CDP, nobody warns you: you have to notice it yourself, from the counters.

<a id="cg-l26-01"></a>
**Guided case · CG-L26-01** · before and after the fix

Before fixing the port, the architect's friend clears the counters of `Fa0/3` and, after ten minutes of work, runs `show interfaces FastEthernet0/3` again. Here are the useful lines:

```
  Last clearing of "show interface" counters 00:10:04
…
     58212 packets input, 11873040 bytes, 0 no buffer
…
     187 runts, 0 giants, 0 throttles
     690 input errors, 503 CRC, 0 frame, 0 overrun, 0 ignored
```

Fill in the blanks.

1. CRC errors out of frames received: 503 / 58,212 ≈ **____** %.
2. All incoming errors: **____** / 58,212 ≈ **____** %.
3. Compared with the six weeks (0.83% CRC), the proportion is **____** (much lower / similar / much higher): the problem is **____** (in the past / still going on).
4. After `speed auto` and `duplex auto`, the *Duplex* column for `Fa0/3` in `show interfaces status` should show **____**.
5. Ten minutes after the fix and another clearing, the `runts` and `CRC` counters should read **____**.

<details>
<summary>Feedback</summary>

1. 503 / 58,212 ≈ **0.86%**.
2. 187 + 503 = **690**; 690 / 58,212 ≈ **1.19%**.
3. **Similar**: the problem is **still going on**; it is not something left over from the past.
4. **`a-full`** (and `a-100` in the *Speed* column).
5. **Zero**, or at most a handful from the moment when the link came back up. If they kept growing, duplex would not be the only cause, and you would move on to the cable and the PC's network card (26.7).

</details>

> **On the exam.** Three rules to know by heart. Different **speeds** set by hand at the two ends → link **down**. Different **duplex** → link **up**, but with errors: the **half** side counts **late collisions**, the **full** side counts **runts** and **CRC** errors. One side fixed and the other automatic → the automatic side chooses **half** (at 10 and 100 Mbit/s).

<a id="q-l26-03"></a>
**Stop and try · Q-L26-03** · *single choice*

On a switch port you see the **late collisions** growing, while runts and CRC stay at zero. What do you conclude?

- **A.** The switch port is in full duplex, the connected device in half.
- **B.** The switch port is in half duplex, the connected device probably in full.
- **C.** It is a normal sign of heavy traffic in full duplex.
- **D.** The cable is too short.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** It is the other way around: the side that counts late collisions is the one in **half**. The side in full would count runts and CRC.
- **B.** Correct: the switch is in half, and the other side transmits over it without waiting its turn. The other possible cause is a cable longer than 100 m.
- **C.** In full duplex, collisions do not exist, late or not.
- **D.** A cable that is too **long** can cause late collisions; a short one cannot.

</details>

---

<a id="l26_7"></a>
## 26.7 Cables and fibers, as the switch sees them

In L09 and L10 you looked at cables up close. The switch sees them from a different angle: it does not see the crushed jacket, it sees its effects.

<a id="t-l26-04"></a>
**Table 26.4 · T-L26-04** · from symptom to cause

| What you see on the switch | Likely causes | Lesson |
| --- | --- | --- |
| `notconnect` (LED off) | cable unplugged or broken; device turned off; different speeds set by hand; wrong choice of crossover or straight-through cable between devices without Auto-MDIX; on fiber: different modules at the two ends (SR with LR), transmit and receive fibers not crossed, wrong type of fiber | L09, L10 |
| `connected` but `a-100` on a `10/100/1000` port with a Gigabit PC | damaged pair, cable with only two pairs connected, badly fitted connector (wrong pinout) | L09 |
| CRC and input errors growing, duplex correct | damaged cable or cable of an unsuitable category, faulty connector, electrical interference, cable longer than 100 m; on fiber: dirty connector, too many splices, signal too weak | L09, L10 |
| runts and CRC on the full side, late collisions on the half side | duplex mismatch | 26.6 |
| late collisions with matching duplex (half on both sides) | cable longer than 100 m | L09 |
| `interface resets` and messages about the port going up and down | loose connector, faulty cable, device that keeps restarting | — |
| giants | different maximum frame sizes at the two ends | L28 |

**On the garage's test bench.** The technician has kept the crushed cable from L09, the one from the shop server, “to show you something”. The crushed cable now connects a laptop to port 5 of the garage's switch and, for comparison, a new cable goes into port 6. Here I use the **real** names of the switch ports, `GigabitEthernet1/0/x`: all its ports are Gigabit, and with the FastEthernet ports of the 2960 in Packet Tracer you could not see the difference between 100 and 1000.

```
SW1-OFFICE#show interfaces status
Port         Name               Status       Vlan       Duplex  Speed Type
…
Gi1/0/5      TEST CABLE L09     connected    1          a-full  a-100 10/100/1000BaseTX
Gi1/0/6      TEST NEW CABLE     connected    1          a-full a-1000 10/100/1000BaseTX
…
```

The old cable stopped at **`a-100`**: the network card and the switch agreed on the speed that does not use the damaged pair, just as you found out from the PC's side in L09. The CRC counter of `Gi1/0/5` stays at zero: at 100 Mbit/s two pairs are enough, and those two are healthy.

Then the technician runs the test that L11 promised you: `speed 1000`, which forces the port to try only Gigabit. With this cable the link comes back up at 1 Gbit/s, now using the damaged pair too; after five minutes of test traffic:

```
SW1-OFFICE#show interfaces GigabitEthernet1/0/5
GigabitEthernet1/0/5 is up, line protocol is up (connected)
…
  Full-duplex, 1000Mb/s, media type is 10/100/1000BaseTX
…
  Last clearing of "show interface" counters 00:05:02
…
     412350 packets input, 98271650 bytes, 0 no buffer
…
     0 runts, 0 giants, 0 throttles
     2915 input errors, 2915 CRC, 0 frame, 0 overrun, 0 ignored
```

2,915 / 412,350 ≈ **0.71%** of frames discarded: about one in 141. CRC errors with the correct duplex and no runts: this is the signature of a damaged **cable**. With a cable in worse condition, the link would not have come up at 1 Gbit/s at all. The technician removes the `speed 1000` (`no speed`, which goes back to `auto`), throws the cable away, and tells you: “Now you know why a switch sometimes prefers to go slowly.”

**Fiber and signal levels.** Fiber ports give you one more piece of information. Many SFP modules measure the **power of the light** they transmit and receive (it is expressed in dBm), and switches show it with `show interfaces transceiver` (this command does not exist in Packet Tracer). If the received power is too low compared with the values in the module's datasheet, it points to a fiber that is too long for that module, a dirty connector, a bend that is too tight, or a faulty splice (L10): first come the CRC errors, then, if it gets worse, the link goes down.

<a id="q-l26-04"></a>
**Stop and try · Q-L26-04** · *multiple choice (more than one correct answer)*

On a port in full duplex, with speed and duplex negotiated correctly, the CRC errors are growing. Which causes are plausible? Select all the correct answers.

- **A.** The port is in `shutdown`.
- **B.** A cable that runs next to a large electric motor.
- **C.** A badly fitted RJ-45 connector.
- **D.** A dirty fiber connector.
- **E.** Too much broadcast traffic.

<details>
<summary>Feedback</summary>

**Correct answers: B, C, D.**

- **A.** A port that is turned off receives nothing, so it does not count errors.
- **B.** Correct: electrical interference (L09).
- **C.** Correct: the signal arrives distorted.
- **D.** Correct: the light is weakened or scattered, so some bits are wrong (L10).
- **E.** Traffic, even a lot of it, does not change the bits: it can fill the queues, but it does not damage the FCS.

</details>

---

<a id="l26_8"></a>
## 26.8 Lab: status, speed, and duplex

<a id="a-l26-01"></a>
**Activity · A-L26-01** · interfaces in Packet Tracer

1. **The file.** Open `L25_ssh.pkt` and save it as `L26_interfacce.pkt`. Add a second **2960** switch and call it `SW-TEST` (`hostname SW-TEST`). Connect `Fa0/1` of `SW1-OFFICE` to `Fa0/1` of `SW-TEST` with a copper **crossover** cable (*Copper Cross-Over*): between two switches, in Packet Tracer, it is the safe choice (L09). To type the commands, use the **CLI** tab of each switch; on `SW1-OFFICE`, log in with the user `student` and the passwords from L25. Wait until the cable's indicators turn green.
2. **The overview.** On `SW1-OFFICE`: `show interfaces status`. What do `Fa0/1`, `Fa0/22`, and `Fa0/2` show?
3. **The details.** `show interfaces FastEthernet0/1`. Find the six areas from F-L26-01.
4. **The description.** On `Fa0/1` of SW1: `description Test link to SW-TEST`. Repeat `show interfaces status`.
5. **Turning it off.** On `Fa0/1` of SW1: `shutdown`. Read the messages, then run `show interfaces status` on **both** switches. Then `no shutdown`.
6. **Different speeds.** On `Fa0/1` of SW1: `speed 10`. On `Fa0/1` of SW-TEST: `speed 100`. What happens to the link? Then set both back to `speed auto`.
7. **The duplex mismatch.** On `Fa0/1` of SW1: `speed 100` and `duplex full`. Do not touch anything on SW-TEST. Wait a minute (or use *Fast Forward Time*) and look at `show interfaces status` on SW-TEST and at the messages that appear on the two consoles.
8. **Putting things back.** On `Fa0/1` of SW1: `speed auto` and `duplex auto`. Then look at the counters of the laptop's port, `Fa0/22`: from privileged EXEC mode run `show interfaces FastEthernet0/22`, then send a few pings from the laptop to `192.168.10.226`, then run `show interfaces FastEthernet0/22` again. Work out the **difference** between the two readings. On a real switch you would first clear the counters with `clear counters FastEthernet0/22`; in Packet Tracer that command may be missing, and comparing two readings gives you the same information. Save the configuration of the two switches and the file.

<details>
<summary>What to expect</summary>

2. `Fa0/1` and `Fa0/22` are `connected`, with `auto auto` or `a-full a-100` depending on the version of Packet Tracer; `Fa0/22` has the description from L25 and VLAN **99**. `Fa0/2` is `notconnect`, with `auto auto`.
3. The first line is `FastEthernet0/1 is up, line protocol is up (connected)`; then come the MAC address of the port, `Full-duplex, 100Mb/s`, `Last clearing … never`, and error counters at zero.
4. The *Name* column shows `Test link to SW-TEST` (cut off if it is too long).
5. On SW1, messages such as `%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to administratively down`; `Fa0/1` is `disabled`. On SW-TEST, its own `Fa0/1` is `notconnect`: from its point of view, it is as if the cable were unplugged. After `no shutdown`, both go back to `connected`.
6. The link goes **down** on both sides (`notconnect`, red indicators): two ports set to different speeds cannot understand each other. With `speed auto` on both, it comes back up.
7. Here Packet Tracer and reality part ways. On a real device the link stays **up**: `Fa0/1` of SW-TEST would show `a-half a-100`, and after about a minute the `%CDP-4-DUPLEX_MISMATCH` messages would appear (CDP sends its announcements every 60 seconds). **Packet Tracer does not simulate CRC, runts, or late collisions**, and it signals the problem in its own way: according to its help pages, with one side fixed at full and the other automatic, the link **does not come up**. If it stays up in your version, you have not done anything wrong. For the exam, what counts is the real behavior: link up, but with errors and slowness.
8. Between the two readings, the frame counters grow with the pings, and the error counters stay at zero. If you use `clear counters` on a real device, the numbers start again from zero, and `Last clearing of "show interface" counters` shows how long ago that was. Packet Tracer may update these numbers only in part, depending on the version. Why `Fa0/22` in particular? Because the laptop's pings come in there and stop at the switch: they do not pass through `Fa0/1`.

</details>

<a id="a-l26-02"></a>
**Activity · A-L26-02** · variation without instructions: Moretti & Co. in the lab

In a new file, recreate a small version of Moretti & Co.: a 2960 called `SW-STUDIO` and three PCs on ports `Fa0/1`, `Fa0/2`, and `Fa0/3`, with sensible descriptions. Then, without looking at the steps:

1. reproduce the wrong configuration of port 3, and show with **one** command that port 3 is different from the others;
2. fix it, and show that with the same command;
3. save, so that the fix is still there after a restart.

<details>
<summary>What to expect</summary>

1. On `Fa0/3`: `speed 100` and `duplex full`. In `show interfaces status`, ports 1 and 2 show `a-full a-100` (or `auto auto`, depending on the version of Packet Tracer), and port 3 shows `full 100`. Port 3 may even show `notconnect`: this is how Packet Tracer treats a duplex mismatch, while on a real switch it would stay `connected` (point 7 of A-L26-01). (In Packet Tracer you can also set the PC's network card by hand: in the PC's *Config* tab, under the *FastEthernet0* interface, there are the *Bandwidth* and *Duplex* settings. Leave them on *Auto*, the default on a new PC.)
2. `speed auto` and `duplex auto` on `Fa0/3` (or `no speed` and `no duplex`); in `show interfaces status`, port 3 looks like the other two again.
3. `copy running-config startup-config`.

</details>

<a id="ct-l26-01"></a>
**Your turn · CT-L26-01** · the till that freezes

*A separate case, with made-up names.* At **Gatti Hardware** the till freezes for a few seconds, several times a day, when it prints receipts and updates the stock on the server. The till's PC is connected to port `Fa0/8` of the store's switch. Months ago, someone set the PC's network card by hand to “100 Mbit full duplex”. Here are the useful lines of `show interfaces FastEthernet0/8`, twenty minutes after the counters were cleared:

```
FastEthernet0/8 is up, line protocol is up (connected)
…
  Half-duplex, 100Mb/s, media type is 10/100BaseTX
…
  Last clearing of "show interface" counters 00:20:00
…
     48211 packets input, 9532118 bytes, 0 no buffer
…
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
…
     51347 packets output, 41208733 bytes, 0 underruns
     1276 output errors, 3412 collisions, 0 interface resets
…
     0 babbles, 1276 late collision, 0 deferred
```

Diagnose the problem: which duplex each side is working in, which side counts what, what you will probably find in the configuration of the switch port, and how you would fix it. If you could read the counters of the PC's network card, what would you expect to find?

<details>
<summary>Solution</summary>

- **The switch is in half duplex** (`Half-duplex, 100Mb/s`), and the PC is **fixed at full**. The PC does not negotiate. Most likely the port is still set to automatic, the default: since it did not receive the PC's list, it chose half (table 26.2), and in the configuration you will find neither `speed` nor `duplex`. It is possible, but less common, that someone set it by hand with `speed 100` and `duplex half`. The *Duplex* column of `show interfaces status` will tell you: with the `a-` prefix the port is automatic; without it, the port was set by hand.
- **The switch, the half side**, counts **collisions** (3,412) and **late collisions** (1,276): the PC transmits whenever it wants, and the switch cuts off its own frames even after the first 64 bytes. The `output errors` grow together with the late collisions: they are frames that the switch could not deliver. The **incoming** errors are at zero, because the PC never cuts off its transmissions.
- **The PC's network card, the full side**, would count **runts** and **CRC** errors (or *alignment errors*): it receives the pieces of frames cut short by the switch.
- **The best fix**: set the PC's network card back **to automatic** and, if it is not already, the port too (`speed auto`, `duplex auto`). If you really wanted to set everything by hand, set both sides to 100 full. Then `clear counters` and check: collisions at zero.

A good answer identifies the half side from the late collisions, suggests using **the same setting at both ends** (if the port is already automatic, you only need to change the PC), and predicts what you would see from the other side.

</details>

---

<a id="l26_9"></a>
## 26.9 Explain it in your own words

<a id="e-l26-01"></a>
**Explain it in your own words · E-L26-01** · *open answer*

The architect in office 3 asks you: “But if the cable was new and so was the PC, what was wrong?” Answer her in 5–7 lines, using the words setting, agreement, take turns, and errors.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that the problem was a **setting** on the switch port, not a faulty part;
- explains that a switch and a PC normally come to an **agreement** by themselves, and that this port had been locked by hand;
- explains with a simple picture that the PC was trying to **take turns** while the switch talked over it, and that the interrupted pieces became **errors** that had to be sent again;
- says how the solution was checked (errors at zero).

**Example:** “The cable and the PC were perfectly fine. The trouble was a setting on the switch port, locked by hand years ago for an old printer. Normally the switch and the PC reach an agreement by themselves on how to talk to each other; that port did not, so your PC played it safe and chose to take turns. But the switch talked whenever it wanted, even over your PC: the PC stopped partway through, and the interrupted pieces of messages arrived as errors and had to be sent again. I set the port back to automatic and checked that the errors stay at zero.”

</details>

---

<a id="l26_r2"></a>
## Summary

- Names: `FastEthernet0/3` (`Fa0/3`), `GigabitEthernet1/0/3` (switch/module/port). `description` labels a port; `interface range` configures several ports; `shutdown` / `no shutdown`. By default, switch ports are on and router interfaces are off.
- Status in two words (Layer 1 / Layer 2): `up/up` = **connected**; `down/down` = **notconnect** (Layer 1); `administratively down` = **disabled** (`shutdown`); `err-disabled` (turned off by a protection feature, L31, L57).
- `show interfaces status`: one line per port; **`a-`** = negotiated. `show interfaces`: status, MAC, duplex and speed, `Last clearing`, load, counters.
- **Auto-negotiation** (`speed auto`, `duplex auto`): the two sides choose together. Side fixed at full + automatic side → the automatic one detects the speed but chooses **half** → **duplex mismatch**. Different speeds set by hand → link **down**. Rule: auto/auto, or the same values set by hand at both ends. 1000BASE-T requires auto-negotiation.
- Counters: **runts** (< 64 bytes), **giants** (> 1518), **CRC** (wrong FCS), **input errors** (total), **collisions** (half only; zero in full), **late collision** (after 64 bytes: duplex mismatch or cable longer than 100 m).
- **Duplex mismatch:** **half** side → late collisions; **full** side → runts and CRC. It works, but it is slow under load.
- Method: errors **÷** frames received, then **`clear counters`** and see whether they grow. An absolute number on its own tells you nothing.
- Cables (L09): `a-100` on a Gigabit port → damaged pair; CRC with correct duplex → cable, connector, interference, distance. Fiber (L10): `notconnect` → wrong modules or fibers; CRC and low received power (`show interfaces transceiver`) → dirty connector, distance, bends.

---

<a id="l26_v"></a>
## 26.10 Lesson quiz

Twelve questions; the last four review L10, L11, L24, and L25. Note how sure you are of each answer, then check in section 26.11.

<a id="v-l26-01"></a>
### V-L26-01 · single choice

`show interfaces` shows `FastEthernet0/9 is administratively down, line protocol is down (disabled)`. What is the cause?

- **A.** The cable is unplugged.
- **B.** There is a duplex mismatch.
- **C.** The switch turned the port off because of a violation.
- **D.** The port was turned off with `shutdown`.

<a id="v-l26-02"></a>
### V-L26-02 · read an output

A new PC has a Gigabit network card and is connected with a 20 m cable to a `10/100/1000BaseTX` port. In `show interfaces status` its port shows `connected  1  a-full  a-100`. What is the most likely cause, and what do you do?

<a id="v-l26-03"></a>
### V-L26-03 · matching

Match each counter to its meaning.

| Counter | Meaning |
| --- | --- |
| 1. runts | a. frames longer than the maximum allowed |
| 2. giants | b. frames shorter than 64 bytes |
| 3. CRC | c. collisions after the first 64 bytes of the frame |
| 4. late collision | d. frames whose FCS does not match the contents |

<a id="v-l26-04"></a>
### V-L26-04 · calculation

After its counters were cleared, a port received 1,200,000 frames and counted 3,000 CRC errors. What proportion of the frames was discarded? On average, one received frame in how many is damaged?

<a id="v-l26-05"></a>
### V-L26-05 · single choice

On a link between two switches, side A has `speed 100` and side B has `speed 10`, both with `duplex full`. What happens?

- **A.** The link comes up at 10 Mbit/s, the lower speed.
- **B.** The link comes up at 100 Mbit/s with many errors.
- **C.** The link does not come up.
- **D.** The link comes up, but in half duplex.

<a id="v-l26-06"></a>
### V-L26-06 · true or false, with reasons

“On a port working in full duplex, the `collisions` counter should stay at zero.”

<a id="v-l26-07"></a>
### V-L26-07 · scenario

A switch port shows `a-half a-100` in `show interfaces status`. The PC connected to it was set by hand to 100 Mbit full duplex. Which side counts the late collisions, and which side counts the runts? What is the best fix?

<a id="v-l26-08"></a>
### V-L26-08 · multiple choice (more than one correct answer)

Which situations put a copper port in the `notconnect` state? Select all the correct answers.

- **A.** A slightly faulty connector that produces a few CRC errors.
- **B.** Different speeds set by hand at the two ends.
- **C.** A duplex mismatch.
- **D.** The connected device has no power.
- **E.** The cable is unplugged from the PC.

<a id="v-l26-09"></a>
### V-L26-09 · review L25 · single choice

`show ip interface brief` shows `Vlan99  192.168.10.226  YES manual up  down`. What is the most likely cause?

- **A.** No active port in VLAN 99.
- **B.** `ip default-gateway` is missing.
- **C.** The SVI is in `shutdown`.
- **D.** `ip domain-name` is missing.

<a id="v-l26-10"></a>
### V-L26-10 · review L10 · scenario

The technician connects two switches with multimode fiber, using a 1000BASE-SX SFP module at one end and a 1000BASE-LX SFP module at the other. The two ports stay `notconnect`. Why? How do you solve it?

<a id="v-l26-11"></a>
### V-L26-11 · review L11 · single choice

A runt is a frame shorter than the Ethernet minimum. How many bytes is that minimum, from the destination MAC to the FCS?

- **A.** 46
- **B.** 64
- **C.** 1500
- **D.** 1518

<a id="v-l26-12"></a>
### V-L26-12 · review L24 · single choice

You want to set `Fa0/3` back to automatic. In which mode do you type `duplex auto`?

- **A.** `SW-STUDIO#`
- **B.** `SW-STUDIO(config)#`
- **C.** `SW-STUDIO(config-if)#`, after `interface FastEthernet0/3`
- **D.** `SW-STUDIO(config-line)#`

---

<a id="l26_s"></a>
## 26.11 Explained solutions

<a id="s-v-l26-01"></a>
### Solution V-L26-01

**Correct answer: D.**

- **A.** An unplugged cable gives `down`, `down (notconnect)`.
- **B.** With a duplex mismatch the port is `up/up`, with errors.
- **C.** That would be `err-disabled`.
- **D.** Correct: `administratively down` means turned off by the configuration.

Reread table 26.1.

<a id="s-v-l26-02"></a>
### Solution V-L26-02

The port and the PC can both run at 1 Gbit/s, and the distance is well under 100 m, yet they **negotiated 100**: the most likely cause is the **cable**, with a damaged pair, a badly fitted connector, or an old cable with only two pairs (L09). Replace the cable (or refit the connector) and check that it now shows `a-1000`. Reread [26.7](#l26_7) and [9.6 in L09](L09_rame.md#l09_6).

<a id="s-v-l26-03"></a>
### Solution V-L26-03

**1–b, 2–a, 3–d, 4–c.**

<a id="s-v-l26-04"></a>
### Solution V-L26-04

3,000 / 1,200,000 = 0.0025 = **0.25%**; 1,200,000 / 3,000 = **400**: on average, one damaged frame in every **400**. On a healthy copper link it should be zero: you need to look for the cause. Reread ES-L26-01.

<a id="s-v-l26-05"></a>
### Solution V-L26-05

**Correct answer: C.**

- **A.** With speeds set by hand, neither side negotiates, so they do not “settle for the lower speed”.
- **B.** Two signals at different speeds cannot understand each other: no link.
- **C.** Correct: `notconnect` on both sides.
- **D.** Falling back to half is about duplex, when one side negotiates and the other does not.

<a id="s-v-l26-06"></a>
### Solution V-L26-06

**True.** In full duplex, a device transmits and receives at the same time, on separate channels: collisions do not exist. Collisions on a port in full are the sign of a problem (or of a count left over from a period in half). Reread [12.5 in L12](L12_switch.md#l12_5) and table 26.3.

<a id="s-v-l26-07"></a>
### Solution V-L26-07

The **switch** is in half (`a-half`: it negotiated without getting an answer from the PC, and chose half), the **PC** is in full. The switch, the half side, counts **collisions and late collisions**; the PC, the full side, counts **runts** and **CRC** errors. Best fix: set the PC's network card back **to automatic**: the switch is already on `auto`, and the two will agree on `a-full a-100`. It is the same situation as CT-L26-01, but here the `a-` prefix removes one doubt: the switch port was not set by hand.

<a id="s-v-l26-08"></a>
### Solution V-L26-08

**Correct answers: B, D, E.**

- **A.** A slight defect produces errors, but the link stays up; if it gets worse, the port may start going down and up.
- **B.** Correct: two ports set to different speeds cannot understand each other.
- **C.** With a duplex mismatch the link is up (`connected`), with errors.
- **D.** Correct: a network card without power sends no signal. (A PC that is only shut down, but still plugged in, sometimes keeps its network card powered, and the link stays up.)
- **E.** Correct: no signal.

<a id="s-v-l26-09"></a>
### Solution V-L26-09

**Correct answer: A.**

- **A.** Correct: the SVI is turned on, but no port in its VLAN is active.
- **B.** The gateway does not affect the status of the SVI.
- **C.** In that case you would see `administratively down`.
- **D.** The domain name is needed for the SSH keys, not for the SVI.

Reread [25.5 in L25](L25_configurazione_base_ssh.md#l25_5).

<a id="s-v-l26-10"></a>
### Solution V-L26-10

The modules **must match**: SX and LX use light of different wavelengths and are designed for different fibers (SX for multimode, LX mainly for single-mode). The receiver at one end does not understand the transmitter at the other, and the link does not come up. The solution is to use two **identical** modules that suit the installed fiber: with multimode and distances up to about 550 m, two **1000BASE-SX** modules. Reread [10.6 in L10](L10_fibra_e_moduli.md#l10_6).

<a id="s-v-l26-11"></a>
### Solution V-L26-11

**Correct answer: B.**

- **A.** 46 bytes is the minimum for the **data**, not for the frame.
- **B.** Correct: 46 of data + 18 of header and FCS = 64.
- **C.** 1500 is the maximum for the data (MTU).
- **D.** 1518 is the **maximum** frame: anything larger is a giant.

Reread [11.2 in L11](L11_ethernet_frame_mac.md#l11_2).

<a id="s-v-l26-12"></a>
### Solution V-L26-12

**Correct answer: C.**

- **A.** In privileged EXEC mode you look at things and save; you do not configure.
- **B.** Speed and duplex are settings of a port: you need interface configuration mode.
- **C.** Correct.
- **D.** Line configuration mode is for the console and remote access.

Reread [24.4 in L24](L24_ios.md#l24_4).

---

<a id="l26_k"></a>
## 26.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L26-01 | What do the two words of an interface's status tell you? | The first, Layer 1 (signal); the second, Layer 2 (protocol) |
| K-L26-02 | `notconnect`, `disabled`, `err-disabled`? | No physical link; turned off with `shutdown`; turned off by a protection feature |
| K-L26-03 | What does `a-full a-100` mean? | Duplex and speed negotiated automatically |
| K-L26-04 | One side fixed at full, one side automatic: what happens? | The automatic side detects the speed but chooses half duplex (at 10/100): duplex mismatch |
| K-L26-05 | Different speeds set by hand at the two ends? | The link does not come up |
| K-L26-06 | Duplex mismatch: which side counts what? | Half side: late collisions. Full side: runts and CRC errors |
| K-L26-07 | Runt and giant? | Runt: a frame under 64 bytes. Giant: a frame over the maximum (1518 bytes) |
| K-L26-08 | What is a late collision? | A collision after the first 64 bytes: duplex mismatch or cable longer than 100 m |
| K-L26-09 | How do you judge an error counter? | Errors ÷ frames received, then `clear counters` and see whether it grows |
| K-L26-10 | `a-100` on a Gigabit port with a Gigabit PC? | Probably a damaged pair or a cable with only two pairs (L09) |

---

<a id="l26_f"></a>
## Lesson sources

- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*: clause 28 (auto-negotiation and parallel detection), clause 40 (1000BASE-T, mandatory auto-negotiation), clause 4 (CSMA/CD, collision window of 512 bits).
- Cisco, *Troubleshoot Switch Port and Interface Problems* (document 12027, November 3, 2023; meaning of the `show interfaces` counters and typical causes).
- Cisco, *Configure and Verify Ethernet 10/100/1000Mb Half/Full Duplex Auto-Negotiation* (document 10561, November 6, 2025; behavior with one side fixed and one automatic).
- Cisco, *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)* and *Interface and Hardware Components Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* (`speed`, `duplex`, `show interfaces status`, `show interfaces transceiver`).
- Cisco IOS, *Interface and Hardware Component Command Reference*, `show interfaces` command.
- Cisco, *Troubleshoot Catalyst Switches to NIC Compatibility Issues* (document 17053, October 27, 2009; table 1: different speeds set by hand, no link; 100 full against auto, duplex mismatch). <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/17053-46.html>.
- IEEE, *802.3 Interpretation 2-07/05* (1000BASE-T requires auto-negotiation even when you want only Gigabit). <https://grouper.ieee.org/groups/802/3/interp/interp-2-0705.pdf>.
- Cisco Press, *Routing Concepts*, January 1, 2018 (router interfaces are off by default). <https://www.ciscopress.com/articles/article.asp?p=2756479&seqNum=4>.
- Cisco Networking Academy, Packet Tracer online help, [frequently asked questions](https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm) (with a duplex mismatch the link does not come up; no port statistics).
- QNX, *User's Guide* 6.6, [*Late collision* entry](https://www.qnx.com/developers/docs/6.6.0.update/com.qnx.doc.neutrino.user_guide/topic/hardware_Late_collision.html) (network cards normally do not retransmit frames lost to a late collision).
- Cisco Networking Academy, Packet Tracer: limits of the simulation of error counters and duplex.
- Cisco, official exam topics for 200-301 v2.0: objectives 1.1, 2.1.a, and 2.4.

The counter values were made up for the example and double-checked (sums and proportions). Moretti & Co. and Gatti Hardware are fictional. The behavior of `speed 1000` on copper ports and the format of `show interfaces transceiver` vary between models and IOS versions.

---

[← Lesson 25 · Basic configuration and SSH access](L25_configurazione_base_ssh.md) · [Contents](../README.md#contents) · [Lesson 27 · VLANs and access ports →](L27_vlan.md)
