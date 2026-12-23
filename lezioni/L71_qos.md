<a id="l71"></a>
# Lesson 71 · QoS: setting priorities

*Part XI · Beyond the exam*

| | |
| --- | --- |
| **Time** | About two hours. The natural break is after section 71.5. |
| **You need** | A notebook, your computer's terminal, and Packet Tracer (file `L71_qos_wan.pkt`). |
| **Before this lesson** | [L22 TCP and UDP](L22_tcp_udp.md#l22) (who suffers when the line is full) and [L29 Connecting the network edge](L29_bordo_rete.md#l29) (voice VLAN and PCP). [L06](L06_velocita_e_misure.md#l06) and [L56](L56_acl_estese.md#l56) are also useful. |
| **CCNA v2.0 exam** | **Beyond the exam.** QoS is not one of the exam objectives; at work, you will find it wherever there are phones. |

**By the end of this lesson, you will be able to:**

1. tell **delay**, **jitter**, and **loss** apart, and say what values a phone call needs;
2. explain what QoS **does** and what it **cannot** do;
3. classify and **mark** traffic with **CoS** and **DSCP**, and decide whom to **trust**;
4. explain the priority queue (**LLQ**), queues with guaranteed bandwidth (**CBWFQ**), and the difference between **policing** and **shaping**;
5. read and write a policy with `class-map`, `policy-map`, and `service-policy`;
6. say why priority is not enough for **downloads**, and what you can do about it.

---

<a id="l71_1"></a>
## 71.1 Today's problem: “you're breaking up”

Ever since the phone system moved to the Internet, the garage's phones have worked well. Almost always. But for the past couple of weeks, in the morning, the occasional customer has been interrupting Marta:

> “Sorry, you're breaking up. Could you say that again?”

Marta, at the other end, hears **perfectly**. And it always happens between nine and eleven.

You already have a suspicion, because the symptom is the mirror image of the one in [22.6](L22_tcp_udp.md#l22_6): there, what was **coming in** suffered; here, it is what is **going out**. You look at the graphs for the `R1-GARAGE` interface toward the provider (L47) and find the confirmation: at that time of day the upload is stuck at **20 Mbit/s**, the most the line can carry.

Who is filling it? Luca. Every morning the body shop uploads videos of the cars to be repaired to the insurance company's portal, and the body shop reaches the Internet through R1. Luca is doing nothing wrong: it is his job.

“Can we move the videos to the evening?” “No: the claims adjuster watches them at eleven.” And the second line from L70 is a backup: on the day it was needed, the jam would simply move there. This time you have to decide **who goes first**.

<a id="l71_p"></a>
### Take a guess

<a id="p-l71-01"></a>
**Take a guess · P-L71-01** · *prediction*

On R1 you turn on a policy that gives priority to voice. What happens to Luca's videos while Marta is on the phone?

- **A.** They stop until the phone call is over.
- **B.** They all arrive, just slightly more slowly.
- **C.** They go at the same speed as before: QoS increases the available bandwidth.
- **D.** They arrive with a few pieces missing.

<a id="p-l71-02"></a>
**Take a guess · P-L71-02** · *prediction*

On another day it is the **download** that is full, and the customer's voice reaches Marta choppy. Where is the queue in which the voice packets get stuck?

- **A.** In `R1-GARAGE`, on the port toward the provider.
- **B.** In the office switch.
- **C.** In the provider's devices, before the line.
- **D.** In Marta's phone.

The answers will come in sections 71.6 and 71.9.

<a id="l71_r"></a>
### What you need to know already

<a id="r-l71-01"></a>
**Quick check · R-L71-01**

The line is full and some packets are dropped. How does TCP react? And what about a UDP stream such as voice?

<details>
<summary>Feedback</summary>

TCP **resends** what is missing and **slows down**. UDP does neither: the lost piece stays lost, and the stream carries on at the same speed. Reread [22.6 in L22](L22_tcp_udp.md#l22_6).

</details>

<a id="r-l71-02"></a>
**Quick check · R-L71-02**

On the switch port for a desk, what does the phone use to tell the switch that its frames are important?

<details>
<summary>Feedback</summary>

The **PCP** field of the 802.1Q tag, usually set to **5**. The phone tags its frames with the voice VLAN; the PC does not tag its own. Reread [29.4 in L29](L29_bordo_rete.md#l29_4).

</details>

<a id="r-l71-03"></a>
**Quick check · R-L71-03**

What is the difference between bandwidth and latency? What happens to latency when the pipe is full?

<details>
<summary>Feedback</summary>

Bandwidth is how many bits get through per second; latency is how long a message takes to arrive. When the link is full, packets wait in a **queue**, and the time spent in the queue is added to the latency. Reread [6.5 in L06](L06_velocita_e_misure.md#l06_5).

</details>

---

<a id="l71_2"></a>
## 71.2 What hurts a phone call

An IP phone cuts the voice into slices of **20 milliseconds** and sends one slice per packet: 50 packets per second, over UDP (the protocol is called **RTP**). At the other end, the phone stitches them back together. Three things can spoil the result.

- **Delay**: how long a slice takes to arrive. If it is too long, the two people talk over each other, as they do on satellite links.
- **Jitter**: how much the delay **varies** from one packet to the next. If the slices leave every 20 ms but arrive in waves, the phone no longer knows when to play them. To protect itself it keeps a small reserve (the *jitter buffer*), but that adds delay.
- **Loss**: the slices that never arrive, or that arrive too late to be played. One now and then can be hidden; many of them make the voice sound choppy.

<a id="t-l71-01"></a>
**Table 71.1 · T-L71-01** · targets for voice, in **one** direction

| Quantity | Target | Where it comes from |
| --- | --- | --- |
| Delay | up to **150 ms** | the classic target, from the early editions of ITU-T G.114: below this threshold, most conversations are not affected; the current edition sets **400 ms** as the limit for designing a network |
| Jitter | up to about **30 ms** | Cisco design guides |
| Loss | up to about **1%** | Cisco design guides |

Watch out: ping measures the **round trip**. A ping of 200 ms corresponds, roughly, to 100 ms in one direction.

**How much bandwidth does it take?** Very little. With the G.711 codec, the simplest one, each slice contains 160 bytes of voice. Add 12 bytes of RTP, 8 of UDP, and 20 of IP: 200 bytes. With Ethernet's 18 bytes (L11), that makes **218 bytes**, 50 times per second:

> 218 × 8 × 50 = 87,200 bit/s, about **87 kbit/s** per direction.

On a 20 Mbit/s line, that is less than **0.5%**. Voice does not ask for space: it asks **not to wait**.

<a id="es-l71-01"></a>
**Worked example · ES-L71-01** · how long a slice of voice waits

At 9:30 there are already 500 packets from Luca's videos in the outbound queue, 1500 bytes each. A slice of Marta's voice arrives and goes to the back. The line runs at 20 Mbit/s.

1. Bits ahead of it: 500 × 1500 × 8 = 6,000,000 bits.
2. Time to clear them: 6,000,000 ÷ 20,000,000 = 0.3 s = **300 ms**.
3. That is twice the target, and the slice has not even left yet.

Now let it go **ahead** of everyone else. At most, it waits for the packet already being sent to finish: 1500 × 8 ÷ 20,000,000 = **0.6 ms**.

From 300 to 0.6 milliseconds, on the **same** line.

**The reasoning in brief:** queuing delay = bits ahead of you ÷ line speed. For voice, you do not widen the road: you change its place in the queue.

<a id="q-l71-01"></a>
**Stop and try · Q-L71-01** · *single choice*

The slices leave every 20 ms. They reach the destination phone 20, 21, 70, 3, and 6 ms apart; none is missing. What is this phone call's main problem?

- **A.** Loss
- **B.** Constant delay
- **C.** Too little bandwidth
- **D.** Jitter

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** They all arrive; some of them, though, might arrive too late to be played.
- **B.** A constant delay would leave all the gaps equal.
- **C.** With too little bandwidth the queue would keep growing; here, after the jam, the slices arrive close together.
- **D.** Correct: the gaps should all be close to 20 ms, but they swing between 3 and 70.

</details>

---

<a id="l71_3"></a>
## 71.3 What QoS does, and what it does not do

**Quality of Service** (**QoS**) is the set of techniques a device uses to treat different kinds of traffic **differently**. It comes into play only when there is a **queue**: if the line is free, every packet leaves at once and there is nothing to decide.

> QoS **does not create bandwidth**. It decides who waits and who gets dropped **when there is not enough bandwidth**. If someone gains, someone else gives something up.

Think of a hospital emergency room. Triage does not add doctors: it decides the order. Someone having a heart attack goes straight in; someone with a swollen ankle waits a little longer. But if there are too few doctors **all day long**, triage is not enough: you need more of them.

The work is done in four moves, which are also the outline of the next few pages:

1. **classify**: recognize what kind of traffic it is;
2. **mark**: write it on the packet, so that the next devices do not have to repeat the examination;
3. **queue**: put each class in its own queue, and serve the queues according to the rules;
4. **limit**: set a cap, by dropping (*policing*) or by slowing down (*shaping*).

> **In the real world · Three possible choices.** Doing nothing is called **best effort**: that is the Internet, where everyone is equal. Reserving bandwidth in advance for every phone call is called **IntServ**, and it is rarely used, because every router would have to remember every call. Marking packets with a small number of **classes** and treating each class differently at every hop is **DiffServ**: it is what almost all company networks do, and what you will do today.

---

<a id="l71_4"></a>
## 71.4 Classifying and marking

**Classifying** means looking at the packet and answering the question “what is this?”. You can decide from the VLAN, the addresses, the TCP and UDP ports, an ACL, or the content, recognized by a dedicated feature (Cisco calls it **NBAR**). This work has a cost, so you do it **only once**, as close as possible to the sender. Then you **mark**.

The marking can go in two places.

- **In the frame**, Layer 2: the 3 **PCP** bits of the 802.1Q tag, which you know from [28.3](L28_trunk.md#l28_3). In QoS they are called **CoS** (*Class of Service*), from 0 to 7. Their limit: they exist only where there is a tag, and they disappear when a router removes the frame.
- **In the IP packet**, Layer 3: the 6 **DSCP** bits (*Differentiated Services Code Point*), from 0 to 63, in the header. They travel with the packet **through the routers**. This is the marking that matters.

<a id="f-l71-01"></a>
**Figure 71.1**

![Ethernet frame with an 802.1Q tag. In the tag, three bits, the CoS, have the value 5. In the IP header, six bits, the DSCP, have the value 46. After the packet passes through a router, the tag is gone but the DSCP is still there.](../figure/L71/F-L71-01.svg)

Two markings in two places: the CoS in the frame's tag, the DSCP in the IP header.

### The names of the DSCP values

Nobody uses the bare numbers: the values have names, which say how to treat the packet.

<a id="t-l71-02"></a>
**Table 71.2 · T-L71-02** · the DSCP values to know

| Name | DSCP | Bits | Typical use |
| --- | --- | --- | --- |
| **EF** (*Expedited Forwarding*) | **46** | `101110` | voice |
| **AF41** | 34 | `100010` | video calls |
| **AF31** | 26 | `011010` | important applications |
| **AF21** | 18 | `010010` | transactional data |
| **AF11** | 10 | `001010` | large transfers |
| **CS3** | 24 | `011000` | call signaling |
| **CS6** | 48 | `110000` | routing protocols, such as OSPF |
| **CS1** | 8 | `001000` | scavenger traffic, which matters least of all |
| **BE** (*best effort*), or CS0 | **0** | `000000` | everything else: the default value |

Two rules let you work them out:

- **CSn** (*Class Selector*): DSCP = **8 × n**. CS3 = 24. These values also provide compatibility with the old 3-bit systems.
- **AFxy** (*Assured Forwarding*): DSCP = **8 × x + 2 × y**. The `x`, from 1 to 4, is the **class** (which queue); the `y`, from 1 to 3, is the **drop precedence**. Within the same class, if the queue is managed in a way that takes it into account, AF43 is dropped before AF41.

Voice is marked in two matching ways: **CoS 5** in the frame, **DSCP EF** in the packet.

<a id="cg-l71-01"></a>
**Guided case · CG-L71-01** · from name to number

Fill in the blanks, using the two rules.

1. CS5 = 8 × ____ = ____.
2. AF33 = 8 × ____ + 2 × ____ = ____.
3. A packet has DSCP 20. 20 = 8 × ____ + 2 × ____: it is called AF____.
4. EF is 46. In a capture you read the whole byte, the DSCP plus the two ECN bits set to zero: the value is 46 × ____ = ____, in hexadecimal `0x____`.

<details>
<summary>Feedback</summary>

1. 8 × **5** = **40**.
2. 8 × **3** + 2 × **3** = **30**.
3. 8 × **2** + 2 × **2** = 20: **AF22**.
4. Two extra bits on the right mean multiplying by **4**: 46 × 4 = **184**, which is `0xB8`. You will often find this value in captures, in the field that used to be called ToS.

</details>

<a id="q-l71-02"></a>
**Stop and try · Q-L71-02** · *single choice*

Imagine that the body shop has an IP phone, and that an office phone calls it. The packet crosses `R1-GARAGE` and `R-BODYSHOP`. Which marking can R-BODYSHOP still read?

- **A.** The CoS 5 set by the phone.
- **B.** The DSCP 46.
- **C.** Both.
- **D.** Neither: the first router resets everything to zero.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The CoS is in the 802.1Q tag, which R1 removes; on the point-to-point link the frames have no tag.
- **B.** Correct: the DSCP is in the IP header and travels from end to end.
- **C.** The CoS stopped at the first router.
- **D.** A Cisco router leaves the DSCP as it is, unless you tell it otherwise.

</details>

---

<a id="l71_5"></a>
## 71.5 Whom do you trust?

If writing 46 were enough to go ahead of everyone else, everybody would write it. A program on a PC can mark its own downloads as voice. That is why you decide where the **trust boundary** is: the point beyond which markings are believed, and before which they are **rewritten**.

The right place is as close as possible to the edge. At the garage, it is the **switch port**:

- the **phone** was bought and configured by the garage: you trust it;
- the **PC** behind the phone was not: its markings are reset to zero;
- a **guest's** port or a camera's port: never.

On a Cisco switch with the old system (*MLS QoS*, the one on Packet Tracer's 2960), you write it like this:

```
SW1-OFFICE(config)# mls qos
SW1-OFFICE(config)# interface range fastEthernet 0/1 - 3
SW1-OFFICE(config-if-range)# mls qos trust device cisco-phone
SW1-OFFICE(config-if-range)# mls qos trust cos
SW1-OFFICE(config-if-range)# exit
SW1-OFFICE(config)# mls qos map cos-dscp 0 8 16 24 32 46 48 56
```

The first line turns on QoS for the whole switch. The two lines on the ports say: “believe the CoS, **but only if** there really is a Cisco phone at the other end”. The switch finds out through **CDP** (L33). If someone unplugs the phone and plugs in a PC, the trust is withdrawn automatically. With phones from other brands this automatic check is not available: you classify by the voice VLAN.

The last line is less obvious. When the switch trusts the CoS, it also **rewrites** the DSCP, taking the value from a table: by default, CoS *n* becomes DSCP 8 × *n*, so voice's CoS 5 would become DSCP 40, not 46. The line corrects the table: it lists, in order, the DSCP values for CoS 0 to 7, with 46 in sixth place, the one for CoS 5. Without it, voice would reach R1 with a marking that the `VOICE` class in 71.8 does not recognize.

> **Common mistake · Turning on `mls qos` and stopping there.** On these switches, as long as QoS is off, markings pass through untouched. As soon as you type `mls qos`, all the ports become **untrusted** and incoming markings are **reset to zero**, on trunks too. After that one command, voice calls that used to work well no longer do. Right after `mls qos` you configure trust, on trunks too (`mls qos trust dscp`), and you correct the CoS-to-DSCP table.

On recent Catalyst switches, running IOS XE, the behavior is **the other way around**: markings are trusted by default, and you restrict the trust with the policies you will see in 71.8. The command `auto qos voip cisco-phone` on the port writes a complete configuration recommended by Cisco. Before you touch a real switch, always check which of the two families it belongs to: `SW1-OFFICE` belongs to the second in the story, and to the first in the simulator.

<a id="q-l71-03"></a>
**Stop and try · Q-L71-03** · *scenario*

On a switch from the 2960 family, a colleague types `mls qos` in global configuration mode and nothing else. The next day, phone calls that used to be fine are choppy at peak times. Why? What is missing?

<details>
<summary>Feedback</summary>

With `mls qos` on, every port is **untrusted**: the phones' CoS 5 and DSCP 46 are rewritten to 0, and voice travels together with everything else. The trust commands are missing: `mls qos trust device cisco-phone` and `mls qos trust cos` on the phone ports, the `mls qos map cos-dscp` table that turns CoS 5 into DSCP 46, and trust on the trunks to the other devices.

</details>

> **Break.** If you need one, stop here. When you come back, answer without looking: what are voice's three enemies? What number is EF? Why don't you trust a marking written by a PC?

---

<a id="l71_6"></a>
## 71.6 The queues: LLQ and CBWFQ

A port that has more packets than it can send puts them in a queue. With a **single queue** (**FIFO**, *first in, first out*), whoever arrives first leaves first: that is the queue in ES-L71-01, where voice waits 300 ms.

You can do better with **several queues**, one per class, and a traffic officer who chooses which queue the next packet comes from. On IOS you combine two types.

**CBWFQ** (*Class-Based Weighted Fair Queueing*). Each class is guaranteed a **minimum share** of the bandwidth. “Video calls get at least 30%.” If the class does not use its share, the others can: nothing is wasted.

**LLQ** (*Low Latency Queueing*). This adds a **priority** queue: whenever there is something in it, it is served **first**. It is for voice, and only for voice. But absolute priority is dangerous: if a flood of traffic entered the priority queue, the others would never get through again (*starvation*). That is why the LLQ queue has a **cap**: beyond that share, when the line is congested, the excess is **dropped**.

Here is the answer to **P-L71-01**: it is **B**. During a phone call, voice uses 87 kbit/s out of 20 Mbit/s: the videos still have more than 99% of the line, so they slow down very slightly and arrive complete, because they travel over TCP. They do not stop (**A**): the voice queue is almost always empty, and as soon as it is, the others are served. The bandwidth does not increase (**C**): QoS shares it out. And TCP repairs losses, so no video arrives with holes in it (**D**).

<a id="f-l71-02"></a>
**Figure 71.2**

![Comparison between a single queue and three queues, one per class, on the same 20 Mbit/s line. In the single queue, voice waits 300 milliseconds behind the videos. With a priority queue, it leaves after at most 0.6 milliseconds. The priority queue has a cap, beyond which packets are dropped.](../figure/L71/F-L71-02.svg)

The same line with a single queue and with one queue per class: voice no longer waits behind the videos.

**How high should the cap for voice be?** Count the simultaneous phone calls and leave a margin; the rule of thumb is that all priority traffic together should not exceed **one third** of the line. A priority queue that is too wide is no longer an express lane.

<a id="q-l71-04"></a>
**Stop and try · Q-L71-04** · *single choice*

An administrator puts voice, video calls, the shop software, and the backup in the LLQ queue, “because they are all important”. What is the result?

- **A.** Voice is back to waiting, along with the other priority traffic.
- **B.** Everything goes faster.
- **C.** The router rejects the configuration.
- **D.** The backup slows down, and the rest improves.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: if everyone has priority, no one does. And the excess over the cap is dropped, voice included.
- **B.** The bandwidth is still the same.
- **C.** The configuration is valid: it is the idea that is wrong.
- **D.** The backup, in the priority queue, would go ahead of everything outside it: it is the traffic that gains the most.

</details>

---

<a id="l71_7"></a>
## 71.7 Two ways to set a cap: policing and shaping

<a id="t-l71-03"></a>
**Table 71.3 · T-L71-03** · policing and shaping

| | **Policing** | **Shaping** |
| --- | --- | --- |
| What it does with the excess | **drops** it (or re-marks it) | **holds** it in a queue and sends it shortly afterward |
| Effect on the traffic | cuts off the peaks | smooths them out |
| Does it add delay? | no | yes, in the queue |
| Where you apply it | **inbound** or outbound | **outbound** only |
| Picture | the bouncer: the club is full, you don't get in | the traffic light on a highway on-ramp |

Shaping is done only outbound for a simple reason: to hold a packet back, you must have it **before** you send it.

And it is shaping that solves a hidden problem at the garage. R1's port toward the provider's box is a **gigabit** port; the line after it runs at 20 Mbit/s. As far as R1 is concerned, the port is never full: it sends everything at once, so the queue **does not form in R1** but inside the box, which belongs to the provider and knows nothing about priorities. You can write the best policy in the world on R1: without a queue, it has nothing to put in order.

The trick is to **move the jam onto your own device**: you tell R1 not to exceed 19 Mbit/s, just below the real speed. Now the queue forms in R1, where you are in charge, and the one in the box stays empty. You lose 5% of the line and gain control.

> **Common mistake · LLQ without shaping.** This is one of the most common reasons why a QoS configuration “does nothing”: perfect queues on a gigabit port, in front of a slow line. If `show policy-map interface` shows a queue that is always empty while users are complaining, the jam is **somewhere else**.

<a id="q-l71-05"></a>
**Stop and try · Q-L71-05** · *true or false, with reasons*

“On R1, to limit the traffic that **arrives** from the provider, you use inbound shaping on G0/0/0.”

<details>
<summary>Feedback</summary>

**False.** Shaping works only outbound. Inbound, you can use **policing**, which drops the excess. (Or you can shape outbound on the port toward the internal network: you will see this in 71.9.)

</details>

---

<a id="l71_8"></a>
## 71.8 The garage's policy: three commands

On IOS, you always write QoS following the same pattern, the **MQC** (*Modular QoS CLI*), in three steps:

1. **`class-map`**: *who?* It describes a class of traffic.
2. **`policy-map`**: *what do I do with it?* One action for each class.
3. **`service-policy`**: *where?* It applies the policy to an interface, in one direction.

It is the same way of thinking as with ACLs: first you write the rules, then you apply them. Until you take the third step, nothing happens.

**Who.** The phones mark voice as EF, and signaling (the messages that make phones ring and end calls) as CS3 or, on some models, AF31. Video calls come from the PCs, which you do not trust: you recognize them yourself, with an extended ACL, and mark them **as they enter** R1.

```
R1-GARAGE(config)# ip access-list extended VIDEOCALLS
R1-GARAGE(config-ext-nacl)# permit udp 192.168.10.160 0.0.0.31 any range 3478 3481
R1-GARAGE(config-ext-nacl)# exit
R1-GARAGE(config)# class-map match-any TO-MARK-VIDEO
R1-GARAGE(config-cmap)# match access-group name VIDEOCALLS
R1-GARAGE(config-cmap)# exit
R1-GARAGE(config)# policy-map MARK-OFFICE
R1-GARAGE(config-pmap)# class TO-MARK-VIDEO
R1-GARAGE(config-pmap-c)# set dscp af41
R1-GARAGE(config-pmap-c)# class class-default
R1-GARAGE(config-pmap-c)# set dscp default
R1-GARAGE(config-pmap-c)# exit
R1-GARAGE(config-pmap)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/1.10
R1-GARAGE(config-subif)# service-policy input MARK-OFFICE
R1-GARAGE(config-subif)# exit
```

`set dscp default` resets everything else to zero: it is a second check, after the one on the switch. Subinterface `.10` is the one for the PCs; voice arrives on `.50`, where you leave the marking alone.

What about the other networks? The storeroom, the workshop floor, the guests, and the body shop (which arrives on G0/0/2) have no phones, but one of their programs could mark its traffic 46 and slip into the voice queue. All you need to do is apply the **same** policy there too: the ACL finds no office PCs, so everything ends up in `class-default` and the marking is reset to zero.

```
R1-GARAGE(config)# interface GigabitEthernet0/0/1.20
R1-GARAGE(config-subif)# service-policy input MARK-OFFICE
R1-GARAGE(config-subif)# interface GigabitEthernet0/0/1.30
R1-GARAGE(config-subif)# service-policy input MARK-OFFICE
R1-GARAGE(config-subif)# interface GigabitEthernet0/0/1.40
R1-GARAGE(config-subif)# service-policy input MARK-OFFICE
R1-GARAGE(config-subif)# interface GigabitEthernet0/0/2
R1-GARAGE(config-if)# service-policy input MARK-OFFICE
```

When R1 goes down, R2 acts as the gateway. To have the same check there too, R2 would need the same ACL, the same `class-map`, and the same `policy-map`, applied to subinterfaces `.10`, `.20`, `.30`, and `.40`; not to G0/0/2, because the body shop is connected only to R1. Marking alone, however, does not give anyone priority: R2 would also need the outbound queues you will see below, with the shaping set to match the speed of R2's line. Here we configure only R1.

(UDP ports 3478–3481 are used by several video call services; you will find the ones for **your** service in its documentation.)

> **Under the hood · Why not recognize the PCs on the way out?** On the WAN port, R1 performs PAT (L45), and packets are queued **after** the translation, when they all have the same source, `198.51.100.37`. So, on the way out, do not rely on an ACL that looks for `192.168.10.160`. The DSCP, on the other hand, passes through PAT unchanged. This is another good reason to mark early and, after that, to look only at the marking.

**The outbound classes and their actions.**

```
R1-GARAGE(config)# class-map match-any VOICE
R1-GARAGE(config-cmap)# match dscp ef
R1-GARAGE(config-cmap)# class-map match-any SIGNALING
R1-GARAGE(config-cmap)# match dscp cs3 af31
R1-GARAGE(config-cmap)# class-map match-any VIDEO
R1-GARAGE(config-cmap)# match dscp af41
R1-GARAGE(config-cmap)# exit
R1-GARAGE(config)# policy-map QUEUES-WAN
R1-GARAGE(config-pmap)# class VOICE
R1-GARAGE(config-pmap-c)# priority percent 10
R1-GARAGE(config-pmap-c)# class SIGNALING
R1-GARAGE(config-pmap-c)# bandwidth percent 5
R1-GARAGE(config-pmap-c)# class VIDEO
R1-GARAGE(config-pmap-c)# bandwidth percent 30
R1-GARAGE(config-pmap-c)# class class-default
R1-GARAGE(config-pmap-c)# fair-queue
R1-GARAGE(config-pmap-c)# exit
R1-GARAGE(config-pmap)# exit
```

- `priority percent 10` creates the **LLQ** queue: 10% of 19 Mbit/s is 1.9 Mbit/s, about twenty G.711 phone calls. That is more than enough.
- `bandwidth percent` is the minimum guarantee of **CBWFQ**.
- `class-default` always exists: it collects whatever does not match any other class, so it also gets Luca's videos. `fair-queue` makes sure that, within that group, a single huge flow does not crush the small ones.

**The traffic light.** A second policy, which contains the first, limits the total:

```
R1-GARAGE(config)# policy-map WAN-OUT
R1-GARAGE(config-pmap)# class class-default
R1-GARAGE(config-pmap-c)# shape average 19000000
R1-GARAGE(config-pmap-c)# service-policy QUEUES-WAN
R1-GARAGE(config-pmap-c)# exit
R1-GARAGE(config-pmap)# exit
R1-GARAGE(config)# interface GigabitEthernet0/0/0
R1-GARAGE(config-if)# service-policy output WAN-OUT
```

This is called a **hierarchical** policy: the parent does the shaping, and the child puts the queues in order. The value of `shape average` is in **bits per second**.

**The check**, at 9:40, with two phone calls in progress and Luca uploading:

```
R1-GARAGE# show policy-map interface GigabitEthernet0/0/0 output
 GigabitEthernet0/0/0

  Service-policy output: WAN-OUT

    Class-map: class-default (match-any)
      632532 packets, 862599680 bytes
      5 minute offered rate 19397000 bps, drop rate 397000 bps
      Match: any
      Queueing
      …
      (queue depth/total drops/no-buffer drops) 48/12300/0
      (pkts output/bytes output) 620232/844961480
      shape (average) cir 19000000, bc 76000, be 76000
      target shape rate 19000000

      Service-policy : QUEUES-WAN

        queue stats for all priority classes:
          Queueing
          …
          (queue depth/total drops/no-buffer drops) 0/0/0
          (pkts output/bytes output) 36120/7729680

        Class-map: VOICE (match-any)
          36120 packets, 7729680 bytes
          5 minute offered rate 171000 bps, drop rate 0000 bps
          Match: dscp ef (46)
          Priority: 10% (1900 kbps), burst bytes 47500, b/w exceed drops: 0
        …
        Class-map: class-default (match-any)
          596000 packets, 854664000 bytes
          5 minute offered rate 19221000 bps, drop rate 397000 bps
          Match: any
          …
          (queue depth/total drops/no-buffer drops) 48/12300/0
```

What to read, in order:

1. in the **VOICE** class, the packet count is **growing**: the marking arrives and is recognized. If it stayed at zero, voice would be ending up in `class-default`, and you would go back and check the trust settings on the switch;
2. `b/w exceed drops: 0`: the cap has never caused any voice to be dropped;
3. about 171,000 bit/s: two phone calls (87 kbit/s each; the router does not count the 4 bytes of the FCS);
4. the drops, 12,300 of them, are **all** in `class-default`. This is not a fault: it is the videos giving way, and TCP resends them.

Marta calls the customer back: “Can you hear me?” “Perfectly.” The claims adjuster has the videos at eleven.

<a id="q-l71-06"></a>
**Stop and try · Q-L71-06** · *read an output*

A week later you find this in the VOICE class: `0 packets, 0 bytes`, even though the phones are busy all day. The `class-default` class has millions of packets. Where is the problem, and where is the voice traffic?

<details>
<summary>Feedback</summary>

Voice reaches R1 **without** the EF marking, so it ends up in `class-default` with everything else: no priority. R1's policy is right; the fault is **earlier**, at the trust boundary. Things to check: the trust settings on the phone ports and on the trunks between the switches (what counts is the port where the marking **enters**), the CoS-to-DSCP table, and whether the phones really mark their packets (a capture would show DSCP 46, byte `0xB8`).

</details>

---

<a id="l71_9"></a>
## 71.9 What about downloads? The promise from L22

So far you have put order into what **goes out**. In [22.6](L22_tcp_udp.md#l22_6) we promised you the other half.

Here is the answer to **P-L71-02**: it is **C**. When the download is full, the queue is in the **provider's** device, upstream of the line: that is where a huge flow has to squeeze into 100 Mbit/s. R1 (**A**) and the switch (**B**) receive the packets **after** the bottleneck, and send them out of ports that are faster than the line: they have no queue. The phone (**D**) is the victim, not the jam.

The consequence is inconvenient: **you cannot set priorities in a queue that is not yours**. By the time voice reaches R1, it has already been delayed. Markings do not usually help: on the Internet you have no guarantee that anyone respects them, and many networks reset them to zero. That leaves three options.

**1. Ask the provider.** This is the clean solution: the policy is applied where the queue is. Many providers offer it with voice lines or with links between sites, and they tell you which DSCP values to use. On an ordinary Internet line it is usually not possible.

**2. Limit the heavy flows as they arrive, to a little below the speed of the line.** At first sight this makes no sense: why drop a packet that has **already arrived**? Because at the other end there is **TCP**. Follow the chain:

1. the supplier's catalog downloads at full speed and fills the provider's queue;
2. R1, inbound, lets the catalog through at up to 60 Mbit/s and drops the rest;
3. the supplier's server does not get the acknowledgments for those segments: it concludes that the network is congested and **slows down** (L22);
4. before long, it settles at around 60 Mbit/s. The line can carry 100: the provider's queue **empties**, and voice no longer waits.

You have not put the provider's queue in order: you have **made it disappear**, by getting whoever was filling it to send less.

```
R1-GARAGE(config)# ip access-list extended FROM-SUPPLIER
R1-GARAGE(config-ext-nacl)# permit tcp host 203.0.113.80 any
R1-GARAGE(config-ext-nacl)# exit
R1-GARAGE(config)# class-map match-all CATALOG
R1-GARAGE(config-cmap)# match access-group name FROM-SUPPLIER
R1-GARAGE(config-cmap)# exit
R1-GARAGE(config)# policy-map WAN-IN
R1-GARAGE(config-pmap)# class CATALOG
R1-GARAGE(config-pmap-c)# police 60000000 conform-action transmit exceed-action drop
R1-GARAGE(config-pmap-c-police)# interface GigabitEthernet0/0/0
R1-GARAGE(config-if)# service-policy input WAN-IN
```

After `police`, the prompt depends on the version: it may stay `config-pmap-c`. The `interface` command works from both.

Here the ACL `FROM-SUPPLIER` **classifies** and does not block anything: do not confuse it with `INTERNET-IN`, the ACL that has been filtering the same port since Part VIII. The two coexist.

```
R1-GARAGE# show policy-map interface GigabitEthernet0/0/0 input
…
    Class-map: CATALOG (match-all)
      48211 packets, 71834390 bytes
      …
      police:
          cir 60000000 bps, bc 1875000 bytes
        conformed 47702 packets, 71075980 bytes; actions:
          transmit
        exceeded 509 packets, 758410 bytes; actions:
          drop
        …
```

Dropping about 1% is enough to keep the server under the cap.

**3. Slow traffic down toward the inside, outbound.** For the customers in the waiting room, who watch videos over the Wi-Fi, R1 can shape traffic **outbound** toward their VLAN: subinterface `G0/0/1.40`, with `shape average 30000000`. The principle is the same as before, slowing TCP down, but with a queue instead of drops: it is gentler. You can do this because only Internet traffic goes to the guest VLAN. You cannot do it on the whole port: the traffic between the garage's VLANs goes through it too, and you would slow it down for nothing.

You also need to know the limits. The remedy works with traffic that **adapts**, such as TCP. A UDP flow that listens to nobody, or an attack, fills the line anyway: dropping it in R1 frees nothing, and it is a job for the provider again.

<a id="q-l71-07"></a>
**Stop and try · Q-L71-07** · *put in order*

Put in order the effects of inbound policing on a TCP download that is filling the line.

- **A.** The sender slows down.
- **B.** The provider's queue empties and voice no longer waits.
- **C.** R1 drops the packets over the cap.
- **D.** The sender does not get the acknowledgments for some segments.

<details>
<summary>Feedback</summary>

**Correct order: C, D, A, B.**

Drop, missing acknowledgments, slowdown, empty queue. Without the third step, the one that depends on TCP, inbound policing would achieve nothing.

</details>

---

<a id="l71_10"></a>
## 71.10 Live

<a id="a-l71-01"></a>
**Activity · A-L71-01** · the queue in your own home

All you need is your computer. Choose a time when you will not disturb anyone.

1. Open a terminal and start a continuous ping to an address on the Internet: `ping -t 1.1.1.1` on Windows, `ping 1.1.1.1` on macOS and Linux. Let it run for half a minute, and write down the typical value and how much it swings.
2. Without stopping it, start a heavy **upload**: a video to your cloud storage. Write down the values again.
3. Repeat with a heavy **download**.
4. Stop everything (`Ctrl+C`) and compare with T-L71-01, remembering that ping measures the trip there **and** back.

<details>
<summary>What to expect</summary>

When the line is free, the values are stable, often between 5 and 30 ms. With the upload full, many home lines climb to 100, 200, or even more than 500 ms, with big swings: delay and jitter, both created in the modem's queue. This has a name, *bufferbloat*: queues that are too long and have no order. If your ping hardly moves, either your router manages its queues well or the upload did not fill the line.

</details>

<a id="a-l71-02"></a>
**Activity · A-L71-02** · the policy in Packet Tracer

Build `L71_qos_wan.pkt`: an IP phone and a PC on a 2960, an ISR4331 router (`R1-GARAGE`: G0/0/1 toward the switch, G0/0/0 toward the outside), a second router that plays the provider, and a server behind it. Choose your own addresses, as in L35.

1. On the switch, configure the phone's port with `switchport voice vlan 50` (L29) and the trust commands from 71.5. Skip the last line of that block, `mls qos map cos-dscp`: Packet Tracer does not have it. Check with `show mls qos interface fastEthernet 0/1`.
2. On R1, write the three class maps (`class-map`) and the two policy maps (`policy-map`), `QUEUES-WAN` and `WAN-OUT`, and apply the second policy outbound toward the provider. There are two differences from 71.8: in Packet Tracer the command is `match ip dscp`, with **only one** value per line; and the `VOICE` class must also recognize `cs5`, the DSCP 40 that the switch derives from CoS 5 without the corrected table.

```
R1-GARAGE(config)# class-map match-any VOICE
R1-GARAGE(config-cmap)# match ip dscp ef
R1-GARAGE(config-cmap)# match ip dscp cs5
R1-GARAGE(config-cmap)# class-map match-any SIGNALING
R1-GARAGE(config-cmap)# match ip dscp cs3
R1-GARAGE(config-cmap)# match ip dscp af31
R1-GARAGE(config-cmap)# class-map match-any VIDEO
R1-GARAGE(config-cmap)# match ip dscp af41
```

3. Check with `show class-map`, `show policy-map`, and `show policy-map interface`.
4. To generate marked traffic without a real phone call, use *Add Complex PDU*, from the PC to the server. If your version lets you choose the DSCP, or the *ToS* field, use 46 (byte 184); otherwise just send pings.
5. Repeat `show policy-map interface`: which class is counting the packets?

**Variation without instructions.** Make the **pings** to the server end up in a class called `TEST` with 5% guaranteed, recognizing them with an ACL. Verify with the counters.

<details>
<summary>What to expect</summary>

1. The trust state is `trusted` when there is a phone, `not trusted` when the port is disconnected or has a PC on it; the exact words vary with the version. If the simulator rewrites the marking as a real switch does, voice reaches R1 with DSCP 40: that is why the `VOICE` class also recognizes `cs5`. This is a workaround for the lab: on a real device you correct the table on the switch, and the class keeps only `ef`.
5. The packets marked 46 increase in `VOICE`, the ordinary pings in `class-default`. The queues stay empty: it is hard to create real congestion in the simulator, so here you are checking the **classification**, not the benefit. If the marked packet leaves the PC and ends up in `class-default`, the switch's trust setting is doing its job: it has reset the marking to zero. If `shape` or the nested policy is not accepted, apply `QUEUES-WAN` directly.

Variation: `ip access-list extended TEST-PING`, `permit icmp any any`; `class-map match-all TEST` with `match access-group name TEST-PING`; inside `QUEUES-WAN`, `class TEST` and `bandwidth percent 5`. The counters for `TEST` increase with every ping. Classes are checked **from top to bottom**, like the entries of an ACL, and `class-default` is always last.

</details>

<a id="ct-l71-01"></a>
**Your turn · CT-L71-01** · the law firm

Morandi Law Firm (invented) has a 50/10 Mbit/s line, eight IP phones that use a phone system on the Internet, and a program that copies the documents to the cloud every evening from 18:00. At 18:30 the lawyers are often on the phone, and the people listening to them hear choppy voices.

1. Which direction of the line is full? How can you tell?
2. How much bandwidth, at most, does outbound voice need (G.711)?
3. Describe the policy in words: shaping, classes, shares.
4. The owner suggests: “Let's move to 50/20 and the problem is solved.” What do you answer?

<details>
<summary>Solution</summary>

1. The **upload**: the copy goes to the cloud, and the people who hear badly are the ones **outside**.
2. 8 × 87.2 = **697.6 kbit/s**, about 0.7 Mbit/s.
3. Outbound shaping at 9.5 Mbit/s (a little below 10); voice (EF) in the LLQ at 10%, that is, 950 kbit/s: enough for eight phone calls, with a margin; signaling at 5%; everything else, including the copy, in `class-default`. On the switch, trust the phones.
4. That the copy will happily use the 20 Mbit/s too: TCP speeds up as long as it finds room, the queue forms again, and the choppy calls return with it; the only difference is that the copy will finish sooner. More bandwidth is useful, but it does not create order. First the policy, or, as an alternative, moving the copy to a later time; then, if the line is full **all day long**, more bandwidth as well.

</details>

---

<a id="l71_11"></a>
## 71.11 Explain it in your own words

<a id="e-l71-01"></a>
**Explain it in your own words · E-L71-01** · *open answer*

Luca is worried: “Did you slow down my videos so that Marta can make phone calls?” Answer him in 5–7 lines, honestly. Use the words queue, priority, and bandwidth.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- admits that, when the line is full, voice has **priority**;
- says **how much** it costs: less than 1% of the **bandwidth** per phone call;
- explains that voice used to wait in the same **queue** as the videos;
- reassures him: the videos arrive complete.

**Example:** “A tiny bit, yes, but you won't notice. Your videos and Marta's voice used to leave through the same port, in a single queue: her voice waited behind your files, and the people listening heard it in pieces. Now voice has its own lane, and it has priority. But it's very light: one phone call takes up less than a hundredth of the line. All the bandwidth that's left is yours, and your videos arrive complete, just as before. If they ever become really slow, it means the line is too small for all of us, and then we'll talk to Marta about it.”

</details>

---

<a id="l71_r2"></a>
## Summary

- Voice suffers from **delay** (target ≤ 150 ms in one direction, ITU-T G.114), **jitter** (≤ 30 ms or so), and **loss** (≤ 1% or so). It needs very little bandwidth: about 87 kbit/s per phone call with G.711.
- QoS **does not create bandwidth**: it decides who waits when there is a queue. Four moves: classify, mark, queue, limit.
- **CoS** (3 bits, in the 802.1Q tag) stops at the first router; **DSCP** (6 bits, in the IP header) travels with the packet. **EF = 46** for voice; **CSn = 8n**; **AFxy = 8x + 2y**; 0 = best effort.
- **Trust boundary** at the switch port: you trust the phone, not the PC. On older switches, `mls qos` on its own resets all markings to zero.
- **LLQ**: a priority queue with a cap, for voice. **CBWFQ**: guaranteed minimum shares for the other classes.
- **Policing** drops the excess, inbound or outbound; **shaping** holds it back, outbound only. If the port is faster than the line you need shaping, otherwise the queue forms somewhere else.
- **MQC**: `class-map` (who), `policy-map` (what), `service-policy` (where). To verify: `show policy-map interface`.
- For **downloads**, the queue is at the provider's end: you ask the provider, or you limit the heavy TCP flows as they arrive, so that they slow down and the queue empties.

---

<a id="l71_v"></a>
## 71.12 Lesson quiz

Eleven questions; the last four review L29, L56, L22, and L06. Write down how sure you are, then check in section 71.13.

<a id="v-l71-01"></a>
### V-L71-01 · calculation

In the queue, ahead of a voice packet, there are 100 packets of 1500 bytes. The line runs at 10 Mbit/s. How long does the voice packet wait? Does this delay, on its own, exceed the 150 ms target?

<a id="v-l71-02"></a>
### V-L71-02 · single choice

What is the numeric value of DSCP AF31?

- **A.** 31
- **B.** 24
- **C.** 46
- **D.** 26

<a id="v-l71-03"></a>
### V-L71-03 · find the mistake

```
policy-map OUT
 class VOICE
  bandwidth percent 10
 class class-default
  fair-queue
!
interface GigabitEthernet0/0/0
 service-policy output OUT
```

The line after the router runs at 20 Mbit/s. Voice is marked and recognized, but it is still choppy. Find **two** flaws.

<a id="v-l71-04"></a>
### V-L71-04 · single choice

A company wants to limit the **outbound** traffic to one of its sites to 30 Mbit/s, **without** dropping packets unless the queue is full. What does it use?

- **A.** Inbound policing
- **B.** Outbound policing
- **C.** Outbound shaping
- **D.** A floating route

<a id="v-l71-05"></a>
### V-L71-05 · matching

Match each command to the question it answers.

| Command | Question |
| --- | --- |
| 1. `class-map` | a. On which interface, and in which direction? |
| 2. `policy-map` | b. What kind of traffic is it? |
| 3. `service-policy` | c. Did it work? How many packets per class? |
| 4. `show policy-map interface` | d. How do I treat it? |

<a id="v-l71-06"></a>
### V-L71-06 · multiple choice (more than one correct answer)

Which statements about the LLQ queue are true? Select all the correct answers.

- **A.** It is served before the other queues.
- **B.** It has a bandwidth cap, so that it does not starve the others.
- **C.** It is a good choice for the nightly backup, because it makes it finish sooner.
- **D.** If it is empty, the line is available to the other classes.
- **E.** It works even if the congestion forms in a device further downstream.

<a id="v-l71-07"></a>
### V-L71-07 · open answer

Explain in three lines why inbound policing helps against a big TCP download but not against a UDP flow that ignores losses.

<a id="v-l71-08"></a>
### V-L71-08 · review L29 · single choice

Why is voice in its own VLAN, in addition to having a marking?

- **A.** To have a separate IP network, with its own rules and addresses.
- **B.** Because without a dedicated VLAN, no frame has a PCP field.
- **C.** Because phones do not know how to use DSCP.
- **D.** Because a VLAN increases the bandwidth of the port.

<a id="v-l71-09"></a>
### V-L71-09 · review L56 · find the mistake

To classify the **office's** video calls (`192.168.10.160/27`), a colleague writes: `permit tcp 192.168.10.160 255.255.255.224 any range 3478 3481`. Find two mistakes and correct them.

<a id="v-l71-10"></a>
### V-L71-10 · review L22 · true or false, with reasons

“If voice traveled over TCP, lost packets would be resent and the phone call would be perfect.”

<a id="v-l71-11"></a>
### V-L71-11 · review L06 · calculation

Luca uploads a 1.2 GB (1200 MB) video over a 20 Mbit/s line. How long does it take, in the ideal case? And if shaping limits the line to 19 Mbit/s?

---

<a id="l71_s"></a>
## 71.13 Explained solutions

<a id="s-v-l71-01"></a>
### Solution V-L71-01

100 × 1500 × 8 = 1,200,000 bits; ÷ 10,000,000 = 0.12 s = **120 ms**. On its own it does not exceed 150 ms, but it leaves only 30 ms for the whole rest of the trip: in practice, you will hardly be able to meet the target. Reread [ES-L71-01](#es-l71-01).

<a id="s-v-l71-02"></a>
### Solution V-L71-02

**Correct answer: D.**

- **A.** “31” is the name (class 3, drop precedence 1), not the value.
- **B.** 24 is CS3: you forgot 2 × 1.
- **C.** 46 is EF.
- **D.** Correct: 8 × 3 + 2 × 1 = 26.

Reread [71.4](#l71_4).

<a id="s-v-l71-03"></a>
### Solution V-L71-03

(1) `bandwidth` guarantees a share, but it does **not** give priority: voice needs `priority percent 10`. (2) There is no **shaping**: the port is gigabit and the line runs at 20 Mbit/s, so the queue forms after the router and the policy has nothing to put in order. You need a parent policy with `shape average 19000000` that contains `OUT`. Reread [71.6](#l71_6) and [71.7](#l71_7).

<a id="s-v-l71-04"></a>
### Solution V-L71-04

**Correct answer: C.**

- **A.** It acts in the opposite direction, and it drops.
- **B.** The direction is right, but policing drops the excess instead of holding it back.
- **C.** Correct: shaping puts the excess in a queue and sends it shortly afterward.
- **D.** It chooses a path; it does not limit the speed.

Reread [71.7](#l71_7).

<a id="s-v-l71-05"></a>
### Solution V-L71-05

**1–b, 2–d, 3–a, 4–c.** Reread [71.8](#l71_8).

<a id="s-v-l71-06"></a>
### Solution V-L71-06

**Correct answers: A, B, D.**

- **A.** Correct: that is its purpose.
- **B.** Correct: beyond the cap, during congestion, it drops.
- **C.** The backup does not suffer from delay, and it would fill the priority queue and ruin the voice calls.
- **D.** Correct: the unused share is not wasted.
- **E.** It puts in order only the queues of its **own** device: if the jam is somewhere else, you need shaping.

Reread [71.6](#l71_6).

<a id="s-v-l71-07"></a>
### Solution V-L71-07

Policing drops packets that have **already arrived**, so on its own it does not free the line. TCP, however, interprets the losses as congestion and **slows down**: the sender sends less, and the provider's queue empties. A UDP flow that does not react keeps sending at the same speed and filling the line: the provider has to stop it. Reread [71.9](#l71_9).

<a id="s-v-l71-08"></a>
### Solution V-L71-08

**Correct answer: A.**

- **A.** Correct: separate network, DHCP, ACLs, and controls; and the phone is easier to recognize.
- **B.** The PCP field is in every 802.1Q tag, whatever the VLAN.
- **C.** They have no trouble marking both CoS and DSCP.
- **D.** The bandwidth of the port stays the same.

Reread [29.4 in L29](L29_bordo_rete.md#l29_4).

<a id="s-v-l71-09"></a>
### Solution V-L71-09

(1) `255.255.255.224` is the subnet mask: the ACL needs the **wildcard mask**, `0.0.0.31`. (2) Video calls use **UDP**, not TCP. Corrected: `permit udp 192.168.10.160 0.0.0.31 any range 3478 3481`. Reread [56.2 in L56](L56_acl_estese.md#l56_2) and [56.3](L56_acl_estese.md#l56_3).

<a id="s-v-l71-10"></a>
### Solution V-L71-10

**False.** The resent slice would arrive after at least one more round trip, when it should already have been played. Meanwhile, TCP would hold back the packets that follow, so as to deliver them in order: pauses instead of small glitches. Reread [22.3 in L22](L22_tcp_udp.md#l22_3).

<a id="s-v-l71-11"></a>
### Solution V-L71-11

1200 MB × 8 = 9600 Mbit. At 20 Mbit/s: 9600 ÷ 20 = **480 s**, 8 minutes. At 19 Mbit/s: 9600 ÷ 19 ≈ **505 s**, about 25 seconds more. That is the price of clear voice calls. Reread [6.6 in L06](L06_velocita_e_misure.md#l06_6).

---

<a id="l71_k"></a>
## 71.14 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L71-01 | Targets for voice in one direction? | Delay ≤ 150 ms, jitter ≤ 30 ms or so, loss ≤ 1% or so |
| K-L71-02 | Bandwidth of a G.711 phone call over Ethernet? | About 87 kbit/s per direction |
| K-L71-03 | What does QoS not do? | It does not create bandwidth: it decides who goes first and who gives way when there is a queue |
| K-L71-04 | CoS and DSCP: where are they, and how many bits? | CoS: 802.1Q tag, 3 bits. DSCP: IP header, 6 bits |
| K-L71-05 | DSCP of EF? Rules for CSn and AFxy? | 46; 8n; 8x + 2y |
| K-L71-06 | What is the trust boundary? | The point from which markings are believed; before it, they are rewritten |
| K-L71-07 | LLQ and CBWFQ? | LLQ: priority queue with a cap (`priority`). CBWFQ: minimum share (`bandwidth`) |
| K-L71-08 | Policing and shaping? | One drops the excess; the other holds it in a queue (outbound only) |
| K-L71-09 | Why do you need shaping in front of a slow line? | To make the queue form in your own router, where the priorities work |
| K-L71-10 | The three steps of the MQC? | `class-map`, `policy-map`, `service-policy` |
| K-L71-11 | Why does inbound policing help with downloads? | TCP sees the losses, slows down, and the provider's queue empties |

---

<a id="l71_f"></a>
## Lesson sources

- ITU-T, Recommendation G.114, *One-way transmission time*, 05/2003: 400 ms limit for planning; the 150 ms threshold comes from the earlier editions, which the text refers to.
- K. Nichols and others, RFC 2474, 1998 (DS field and *Class Selector*); J. Heinanen and others, RFC 2597, 1999 (AF); B. Davie and others, RFC 3246, 2002 (EF).
- J. Babiarz, K. Chan, F. Baker, *Configuration Guidelines for DiffServ Service Classes*, RFC 4594, 2006.
- H. Schulzrinne and others, *RTP*, RFC 3550, 2003. ITU-T G.711 (64 kbit/s codec).
- Cisco, *Streamlined Small Branch Network System Assurance Guide*, chapter “Features and Services”: jitter below 30 ms and loss of no more than 1% for voice.
- Cisco, *Quality of Service Configuration Guide*, IOS XE 17.x, chapter on the MQC, and *QoS: Congestion Management Configuration Guide*, IOS XE 17; *Catalyst 2960 Configuration Guide*, 12.2(55)SE, QoS chapter (`mls qos`, untrusted ports).
- Cisco, *QoS Hierarchical Queueing Framework* (IOS 15.0M): in the child policy, percentages are calculated from the parent's shaping rate, if that is the lowest limit: <https://www.cisco.com/en/US/docs/ios-xml/ios/qos_hrhqf/configuration/15-0m/qos-hrhqf.html>.
- Cisco, *NAT Order of Operation*, document 6209 (outbound, translation comes before queuing): <https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/6209-5.html>.
- Cisco Networking Academy, Packet Tracer online help, [command list for the 2960](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html) (`mls qos trust`; no entry for `mls qos map`) and [for the 4331](https://tutorials.ptnetacad.net/help/default/commandReference/4331_universal_security_16.6.4.html) (`match ip dscp`, `priority percent`, `shape average`) (version 9.2, consulted on December 22, 2026).
- Cisco Networking Academy, Packet Tracer activity [3.3.12, *VLAN Configuration*](https://sites.radford.edu/~hlee3/classes/cs451_spring2026/lab/Cisco/CCNA2_v7_SRWE_spring2024/SRWE%20v7%20Student%20Packet%20Tracer%20Source%20Files/3.3.12%20Packet%20Tracer%20-%20VLAN%20Configuration.docx): `mls qos trust cos` and voice VLAN. Student copy hosted by Radford University, consulted on December 22, 2026.

The outputs are reconstructed and shortened with `…`; the totals and speeds are consistent with one another and were rechecked with Python. The format of `show policy-map interface` varies with the platform. Whether AF31 or CS3 is used for signaling depends on the model and version of the phones. Morandi Law Firm is invented.

---

[← Lesson 70 · BGP: talking to the Internet](L70_bgp.md) · [Contents](../README.md#contents) · [Lesson 72 · SD-WAN and modern sites →](L72_sdwan.md)
