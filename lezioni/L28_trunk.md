<a id="l28"></a>
# Lesson 28 · 802.1Q trunks

*Part IV · Hands on the devices*

| | |
| --- | --- |
| **Time** | About two hours. The natural break is after section 28.5. |
| **You need** | A notebook and Packet Tracer, with the file `L27_vlan.pkt` from the previous lab. |
| **Before this lesson** | [L27 VLANs and access ports](L27_vlan.md) (creating VLANs, access ports, `show vlan brief`). Also useful: [11.2 in L11](L11_ethernet_frame_mac.md#l11_2) (the fields of the frame) and [25.7 in L25](L25_configurazione_base_ssh.md#l25_7) (basic configuration of a switch). |
| **CCNA v2.0 exam** | 2.1.b: configuring and verifying 802.1Q trunks between switches: native VLAN, allowed VLANs, DTP. You will use the same trunks again to connect routers (L36), access points, and hypervisors (L29). |

**By the end of this lesson, you will be able to:**

1. explain what a **trunk** is and why a single cable can carry many VLANs;
2. describe the **802.1Q tag**: where it is inserted, how long it is, and what it contains;
3. explain the **native VLAN** and why at the garage it will be 999;
4. configure a trunk with its **allowed VLANs** and without negotiation (**DTP**);
5. verify it with `show interfaces trunk` and recognize the typical faults: a **native VLAN mismatch**, a VLAN that is not allowed or not created, incompatible modes.

---

<a id="l28_1"></a>
## 28.1 Today's problem: the second switch

The second switch, `SW2-STOREROOM`, has arrived. It is a compact Catalyst. The technician put it on the test bench next to `SW1-OFFICE`, gave it a name and a management address the way you did in L25 (`192.168.10.227/28` on the `Vlan99` interface), created the same VLANs as in L27, and put ports Fa0/1–Fa0/8 in VLAN 20, the storeroom VLAN. Then they connected the two switches with a cable, from `Gi0/1` on SW1 to `Gi0/1` on SW2.

The test PCs from L27 are still on the bench. The technician adds one on SW2, `PC-STO3` (`192.168.10.196/28`, port Fa0/2, VLAN 20), and tries to ping `PC-STO1` (`192.168.10.194/28`), which is on SW1, also in VLAN 20.

> “Same VLAN, same network, cable connected and link lights green. Yet the ping fails. And Marta has already asked me: with just one cable between the office and the storeroom, how do the office, storeroom, workshop, and management networks all get through it?”

Both questions have the same answer: the cable between two switches has to become a **trunk**.

> In the story, `SW2-STOREROOM` is a compact Catalyst with different port names; in the lab it is a Packet Tracer 2960 like SW1, connected `Gi0/1` ↔ `Gi0/1`. In the text we use the Packet Tracer names.

<a id="l28_p"></a>
### Take a guess

<a id="p-l28-01"></a>
**Take a guess · P-L28-01** · *prediction*

The two `Gi0/1` ports have not been configured: they are in their default mode, which on these switches is called *dynamic auto*. What does the link become?

- **A.** A trunk: two connected switches always form a trunk.
- **B.** A trunk, but only for the VLANs created on both switches.
- **C.** A link that stays down until you configure it.
- **D.** An access link in VLAN 1: neither side asks for a trunk.

<a id="p-l28-02"></a>
**Take a guess · P-L28-02** · *prediction*

On a trunk, each frame carries a note of the VLAN it belongs to. Where do you think this information is written?

- **A.** In a field added before the destination MAC.
- **B.** In a 4-byte field inserted between the source MAC and the Type field.
- **C.** In a field added after the FCS, at the end of the frame.
- **D.** In the packet's IP header, in place of a rarely used field.

The answers will come in sections 28.3 and 28.6.

<a id="l28_r"></a>
### What you need to know already

<a id="r-l28-01"></a>
**Quick check · R-L28-01**

What is an access port? Does the connected PC know which VLAN it is in?

<details>
<summary>Feedback</summary>

A port that belongs to **a single** VLAN. The PC does **not** know: it sends normal frames; it is the switch that knows the port's VLAN. Reread [27.4 in L27](L27_vlan.md#l27_4).

</details>

<a id="r-l28-02"></a>
**Quick check · R-L28-02**

In what order do the fields of an Ethernet frame come, from the destination MAC to the FCS? What is the maximum length of a frame?

<details>
<summary>Feedback</summary>

Destination MAC (6 bytes), source MAC (6), Type (2), data (46–1,500), FCS (4): at most **1,518 bytes**. Reread [11.2 in L11](L11_ethernet_frame_mac.md#l11_2).

</details>

<a id="r-l28-03"></a>
**Quick check · R-L28-03**

A switch's `Vlan99` interface is `up` / `down`. What is it usually missing?

<details>
<summary>Feedback</summary>

An active port that belongs to VLAN 99 or carries it: until some port that is up carries VLAN 99, the SVI stays down. Reread [27.5 in L27](L27_vlan.md#l27_5).

</details>

---

<a id="l28_2"></a>
## 28.2 One cable, many VLANs

At least four VLANs have to pass between `SW1-OFFICE` and `SW2-STOREROOM`: office (10), storeroom (20), workshop floor (30), and management (99), and soon guests (40) too. What could we do?

**The naive solution: one cable per VLAN.** On each switch, one access port in VLAN 10, one in 20, one in 30, one in 99, and four cables between the two switches. It works, but it uses up four ports on each side, and every new VLAN means another cable to run between the office and the storeroom.

**The real solution: a trunk.** A **trunk** is a link that carries the frames of **many** VLANs over the same cable. So that the receiving switch knows which VLAN each frame belongs to, the sending switch attaches a **label** to it, called a *tag*, with the VLAN number. The receiving switch reads the tag, removes it, and delivers the frame only to the ports in that VLAN.

Let's go back to the apartment building analogy from L27: the trunk is the service passage between two twin buildings. Every package that goes through it carries a tag with the apartment number; at the other end the doorman reads the tag, takes it off, and delivers the package only to the right apartment.

<a id="t-l28-01"></a>
**Table 28.1 · T-L28-01** · access port and trunk port

| | Access port | Trunk port |
| --- | --- | --- |
| VLANs carried | **one** | **many** (the allowed ones) |
| Tag on the frames | **no**: normal frames | **yes**, 802.1Q, except for the native VLAN |
| What you connect to it | PCs, printers, servers, cameras | other switches, routers (L36), sometimes access points and hypervisors (L29) |
| Command | `switchport mode access` | `switchport mode trunk` |
| Where you see it | `show vlan brief` | `show interfaces trunk` |

<a id="f-l28-01"></a>
**Figure 28.1**

![Two switches connected by a trunk. A storeroom frame enters SW1 untagged, receives the VLAN 20 tag, crosses the trunk, and loses the tag in SW2, reaching only the storeroom PC. The same happens to an office frame with the VLAN 10 tag.](../figure/L28/F-L28-01.svg)

The tag at both ends of the trunk: SW1 adds the VLAN tag; SW2 reads it, removes it, and delivers the frame only in the right VLAN.

<a id="q-l28-01"></a>
**Stop and try · Q-L28-01** · *single choice*

Which link needs a trunk?

- **A.** Between the switch and the office printer.
- **B.** Between the switch and a PC that must be in a VLAN other than 1.
- **C.** Between two PCs in the same VLAN.
- **D.** Between two switches that have ports in VLANs 10, 20, and 99, when each VLAN must work across both switches.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The printer is in a single VLAN and does not understand tags: use an access port.
- **B.** An access port in the chosen VLAN is enough (L27).
- **C.** You do not connect two PCs with a trunk, and if they are in the same VLAN, one access port each is enough.
- **D.** Correct: several VLANs on the same cable.

</details>

---

<a id="l28_3"></a>
## 28.3 The 802.1Q tag

The standard for VLAN tags is **IEEE 802.1Q** (*dot1q* for short, which is what IOS calls it). The tag is **4 bytes** long and is **inserted** into the frame between the **source MAC** and the **Type** field.

This is the answer to **P-L28-02**: it is **B**. The MAC addresses stay where they were, at the front of the frame, so every switch can read them right away as always (L11); the 4 bytes of the tag come right after them, followed by the original Type, the data, and the FCS. Before the destination MAC (**A**), the tag would push back the very fields the switch needs to read first. At the end, after the FCS (**C**), the switch would read it only when the frame was over. And the IP header (**D**) belongs to Layer 3: VLANs are a Layer 2 matter, and a frame does not even have to carry IP (ARP, for example).

<a id="t-l28-02"></a>
**Table 28.2 · T-L28-02** · the fields of the 802.1Q tag

| Field | Bits | What it contains |
| --- | --- | --- |
| **TPID** (*Tag Protocol Identifier*) | 16 | Always **`0x8100`**: it sits where the Type field normally is, and it says “watch out, there is a VLAN tag here” |
| **PCP** (*Priority Code Point*) | 3 | The **priority** of the frame, from 0 to 7 (also called CoS or 802.1p). You will use it for voice (L29) |
| **DEI** (*Drop Eligible Indicator*) | 1 | Marks the frames to drop first when there is congestion (it used to be called CFI) |
| **VID** (*VLAN Identifier*) | 12 | The **VLAN number**: 2^12 = 4,096 values, of which 1–4094 are usable |

The last three fields together (3 + 1 + 12 = 16 bits) are called the **TCI** (*Tag Control Information*). With the TPID they make 32 bits, that is, the 4 bytes.

The TPID explains the trick. Do you remember from L11 that `0x8100` in the Type field meant “a frame with a VLAN tag”? A network card that receives the frame reads `0x8100` where it expects the Type, understands that the other 2 bytes of the tag follow, and finds the **real** Type (for example `0x0800`, IPv4) right after them.

**What changes in the size.** The largest frame goes from 1,518 to **1,522 bytes** (1,518 + 4). The data is still 1,500 bytes at most: the MTU does not change. And because the content of the frame changes, the switch that adds or removes the tag **recalculates the FCS**.

<a id="f-l28-02"></a>
**Figure 28.2**

![Comparison between a normal Ethernet frame and one with the 802.1Q tag. The 4-byte tag is inserted between the source MAC and the Type field and contains the 16-bit TPID 0x8100, the 3-bit priority, the DEI bit, and the 12-bit VLAN number. The FCS is recalculated and the maximum frame goes from 1,518 to 1,522 bytes.](../figure/L28/F-L28-02.svg)

The 802.1Q tag, 4 bytes long, is inserted between the source MAC and the Type; inside it are the TPID `0x8100`, the priority, the DEI, and the VLAN number.

> **Under the hood · ISL, the old rival.** Before 802.1Q won, Cisco used a method of its own, **ISL** (*Inter-Switch Link*). Instead of inserting a tag, it **encapsulated** the whole frame in a new 26-byte header plus a 4-byte FCS. It is obsolete: today's switches know only 802.1Q. Some older switches that know both want you to choose the encapsulation first (you will see this in 28.5).

<a id="q-l28-02"></a>
**Stop and try · Q-L28-02** · *calculation*

A frame carries 1,000 bytes of data and crosses a trunk in VLAN 20, with the tag. How long is it on the trunk, from the destination MAC to the FCS? And how long is it when it leaves the access port toward the PC?

<details>
<summary>Feedback</summary>

On the trunk: 1,000 + 18 + 4 = **1,022 bytes**. Toward the PC the tag is removed: **1,018 bytes**, as in L11.

</details>

<a id="q-l28-03"></a>
**Stop and try · Q-L28-03** · *single choice*

In an 802.1Q tag, which field says which VLAN the frame belongs to?

- **A.** The TPID, whose value is `0x8100`.
- **B.** The PCP, 3 bits long.
- **C.** The VID, 12 bits long.
- **D.** The original Type field, which moves to after the tag.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The TPID is the same for all VLANs: it says only that there is a tag.
- **B.** The PCP is the priority, not the VLAN.
- **C.** Correct: the VID, 12 bits, usable values 1–4094.
- **D.** The original Type says what is in the data (IPv4, ARP…), not the VLAN.

</details>

---

<a id="l28_4"></a>
## 28.4 The native VLAN: frames without a tag

On a trunk, almost all frames have a tag. **Almost**: the standard lets one VLAN travel **without** a tag. It is called the **native VLAN**. There are two rules:

- a frame in the native VLAN goes out on the trunk **without a tag**;
- a frame that arrives from a trunk **without a tag** is placed in the native VLAN.

By default the native VLAN is **1**. The original idea was compatibility with devices that do not understand tags: their frames still end up in some VLAN.

Why must it be **the same** at both ends? Imagine SW1 with native VLAN 999 and SW2 with native VLAN 1. A VLAN 999 frame leaves SW1 without a tag; SW2 receives it without a tag and puts it in **its own** native VLAN, VLAN 1. The frame has gone from one VLAN to another without any router: the two VLANs have “merged” across the trunk. It is a configuration mistake, and a risk too.

**Why the garage's native VLAN will be 999.** For three reasons:

- VLAN 1 is where unconfigured ports end up: it is better not to tie the trunks to it;
- in a native VLAN **with no hosts at all**, there is no user traffic that could travel untagged, and therefore unchecked;
- a well-known attack, **VLAN hopping with a double tag** (*double tagging*), exploits the native VLAN itself: an attacker on an access port in that same native VLAN sends a frame with two tags; the first switch removes the first one, the second switch reads the second one and delivers the frame to a VLAN it should never reach. If no access port is in the native VLAN, the attack has nowhere to start from. You will see the other Layer 2 security defenses in Part VIII.

This is why, in the plan, **VLAN 999 NATIVE** has a name and no IP network: it exists only to be the native VLAN of the trunks.

> **In the real world · Tagging the native VLAN too.** Many Cisco switches let you tag the native VLAN as well, with the global command `vlan dot1q tag native`: then nothing travels untagged on the trunk any longer. It is one more defense against double tagging, but you must use it on all the switches in the network, and not every model supports it (nor does Packet Tracer). At the garage, VLAN 999 with no hosts is enough.

<a id="q-l28-04"></a>
**Stop and try · Q-L28-04** · *single choice*

A frame arrives **without a tag** on a trunk whose native VLAN is 999. Which VLAN does the switch put it in?

- **A.** VLAN 999.
- **B.** VLAN 1, the default.
- **C.** None: an untagged frame on a trunk is dropped.
- **D.** The VLAN of the access port it will leave from.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: no tag means native VLAN, whichever it is.
- **B.** VLAN 1 is the native VLAN only until you change it.
- **C.** It is not dropped: this is exactly the case the native VLAN is for.
- **D.** The switch decides the VLAN when the frame **enters**, not when it leaves.

</details>

---

<a id="l28_5"></a>
## 28.5 Configuring the trunk

On a 2960 (and on current Catalyst switches, which know only 802.1Q), a few commands on the interface are enough:

| Command | What it does |
| --- | --- |
| `switchport mode trunk` | the port is **always** a trunk |
| `switchport trunk native vlan 999` | chooses the native VLAN |
| `switchport trunk allowed vlan 10,20,30,40,99,999` | lists the VLANs **allowed** on the trunk |
| `switchport nonegotiate` | turns off automatic negotiation (DTP, in 28.6) |

**The allowed VLANs.** By default a trunk carries **all** VLANs (1–4094). With `switchport trunk allowed vlan` you choose a list: all the others are dropped on that trunk. It is good practice: only what is needed goes over a trunk. At the garage the list is 10, 20, 30, 40, 99 plus the native VLAN 999, which is commonly left among the allowed ones.

<a id="es-l28-01"></a>
**Worked example · ES-L28-01** · the trunk between `SW1-OFFICE` and `SW2-STOREROOM`

On **SW1**, first the native VLAN, then the interface:

```
SW1-OFFICE(config)# vlan 999
SW1-OFFICE(config-vlan)# name NATIVE
SW1-OFFICE(config-vlan)# exit
SW1-OFFICE(config)# interface gigabitEthernet 0/1
SW1-OFFICE(config-if)# description Trunk to SW2-STOREROOM Gi0/1
SW1-OFFICE(config-if)# switchport mode trunk
SW1-OFFICE(config-if)# switchport trunk native vlan 999
SW1-OFFICE(config-if)# switchport trunk allowed vlan 10,20,30,40,99,999
SW1-OFFICE(config-if)# end
```

On **SW2**, use the same commands with the description reversed (`Trunk to SW1-OFFICE Gi0/1`). VLAN 999 must be created on SW2 too: VLANs do not copy themselves from one switch to another.

Between configuring SW1 and configuring SW2, you may see a message like this appear on SW1's console:

```
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/1 (999),
 with SW2-STOREROOM GigabitEthernet0/1 (1).
```

This is **CDP** (L33), a protocol that Cisco devices use to introduce themselves to their neighbors, and it is warning you: “the native VLAN is 999 here and 1 over there”. While you are configuring one side at a time, this is normal; once SW2 also has native VLAN 999, the message stops repeating.

**The main check: `show interfaces trunk`.**

```
SW1-OFFICE# show interfaces trunk

Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       on           802.1q         trunking      999

Port        Vlans allowed on trunk
Gi0/1       10,20,30,40,99,999

Port        Vlans allowed and active in management domain
Gi0/1       10,20,30,40,99,999

Port        Vlans in spanning tree forwarding state and not pruned
Gi0/1       10,20,30,40,99,999
```

There are four blocks, to be read in order:

1. **Mode** `on` = configured with `switchport mode trunk` (you will see `auto` or `desirable` for negotiated trunks); **Status** `trunking` = the trunk is active; **Native vlan** 999.
2. **Vlans allowed on trunk**: the list you wrote with `allowed vlan`.
3. **Vlans allowed and active in management domain**: the allowed VLANs **that exist** on this switch. If a VLAN is allowed but you have not created it, it is missing here.
4. **Vlans in spanning tree forwarding state and not pruned**: the VLANs the trunk is actually forwarding. This involves *Spanning Tree*, which you will see in L30 and L31. For now, if the VLANs here match those in block 3, the trunk is carrying them all.

**The other view: `show interfaces … switchport`.**

```
SW1-OFFICE# show interfaces gigabitEthernet 0/1 switchport
Name: Gi0/1
Switchport: Enabled
Administrative Mode: trunk
Operational Mode: trunk
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: dot1q
Negotiation of Trunking: On
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 999 (NATIVE)
…
Trunking VLANs Enabled: 10,20,30,40,99,999
…
```

Now the lines that L27 left for this lesson make sense: mode `trunk`, encapsulation `dot1q`, native VLAN 999. The line `Negotiation of Trunking: On` says that the port still speaks DTP: you will turn it off in 28.6.

**The final proof.** From SW1, ping SW2's management address, which is in VLAN 99 on the other side of the trunk:

```
SW1-OFFICE# ping 192.168.10.227
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.10.227, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/3 ms
```

The first dot is the ping lost during the ARP request (L20); after that, every ping gets a reply. SW2's `Vlan99` interface, which was `up` / `down` before the trunk, is now `up` / `up`: the trunk carries VLAN 99 (R-L28-03). For the same reason, the one on SW1 stays up even if the technician unplugs the laptop from Fa0/22; and while the laptop is connected there, it can reach **both** switches. The ping between PC-STO3 and PC-STO1, the one from today's problem, now works too.

> **Common mistake · `switchport trunk allowed vlan` without `add`.** The command **replaces** the list. If tomorrow, to add VLAN 50, you type `switchport trunk allowed vlan 50`, the trunk will carry **only** VLAN 50: the office, the storeroom, and even management VLAN 99 disappear, and if you were connected over SSH through that trunk, you lose the session. To add a VLAN, type `switchport trunk allowed vlan add 50`; to take one away, use `remove`. There are also `all`, `none`, and `except`.

> **On the exam · `switchport trunk encapsulation dot1q`.** Some switches (for example the Catalyst 3560 and 3750, in Packet Tracer too) know both ISL and 802.1Q. On these, `switchport mode trunk` is rejected with a message such as `Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.` You must choose first: `switchport trunk encapsulation dot1q`. On the 2960 and on today's Catalysts with IOS XE the command is not needed (often it does not even exist).

<a id="q-l28-05"></a>
**Stop and try · Q-L28-05** · *single choice*

The trunk on SW1 allows VLANs 10,20,30,40,99,999. The technician has to add VLAN 50. Which command should they use?

- **A.** `switchport trunk allowed vlan 50`
- **B.** `switchport trunk native vlan 50`
- **C.** `switchport trunk allowed vlan add 50`
- **D.** `switchport access vlan 50`

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** It replaces the list: only VLAN 50 would be left.
- **B.** It changes the native VLAN, and would create a mismatch with SW2.
- **C.** Correct: it adds VLAN 50 to the VLANs already allowed.
- **D.** It is an access port command: on a trunk it has no effect on the traffic.

</details>

> **Break.** If you need one, stop here. When you come back, answer these: where is the 802.1Q tag inserted, and how long is it? What happens to an untagged frame that arrives from a trunk?

---

<a id="l28_6"></a>
## 28.6 DTP: when switches work it out by themselves

Cisco switches can **negotiate** on their own whether a link should become a trunk, using a proprietary protocol: **DTP** (*Dynamic Trunking Protocol*). A port can be in one of four modes:

| Mode | Command | Behavior |
| --- | --- | --- |
| **access** | `switchport mode access` | always access |
| **trunk** | `switchport mode trunk` | always trunk; by default it also sends DTP messages |
| **dynamic desirable** | `switchport mode dynamic desirable` | actively **asks** for a trunk: it becomes a trunk if the other side is trunk, desirable, or auto |
| **dynamic auto** | `switchport mode dynamic auto` | **waits**: it becomes a trunk only if the other side asks (trunk or desirable) |

The default mode depends on the model: on the 2960 and on many current Catalysts it is *dynamic auto*; on others, for example the Catalyst 6500, it is *dynamic desirable*. Check it with `show interfaces … switchport` (the `Administrative Mode` line).

<a id="t-l28-03"></a>
**Table 28.3 · T-L28-03** · what the link becomes

| Side A ↓ · Side B → | access | dynamic auto | dynamic desirable | trunk |
| --- | --- | --- | --- | --- |
| **access** | access | access | access | **does not work** |
| **dynamic auto** | access | **access** | trunk | trunk |
| **dynamic desirable** | access | trunk | trunk | trunk |
| **trunk** | **does not work** | trunk | trunk | trunk |

“Does not work” means that one side sends tagged frames and the other does not understand them: the link is up, but VLAN traffic does not get through correctly.

This is the answer to **P-L28-01**: it is **D**. Two ports in *dynamic auto* both **wait** for the other one to ask for a trunk, and neither asks: the link stays an **access** link, in each port's VLAN 1. That is why the ping from PC-STO3 failed: VLAN 20 was not crossing the cable. Two connected switches do **not** always form a trunk (**A**). The link is not down (**C**): it is up and carries VLAN 1. And an access port does not carry a subset of the VLANs (**B**): it carries just one.

**Why turn DTP off.** Leaving ports in a dynamic mode means letting **another device decide** what they become. A laptop with the right software can pretend to be a switch, ask a *dynamic auto* port for a trunk, and receive traffic from **all** the VLANs (*switch spoofing*). The rule at the garage, and on almost every network:

- ports toward end devices: `switchport mode access` (L27);
- trunks: `switchport mode trunk` **and** `switchport nonegotiate`, which stops the port from sending DTP messages.

```
SW1-OFFICE(config)# interface gigabitEthernet 0/1
SW1-OFFICE(config-if)# switchport nonegotiate
```

Afterward, `show interfaces gigabitEthernet 0/1 switchport` shows `Negotiation of Trunking: Off`. Do the same on SW2.

> **Common mistake · `nonegotiate` on one side only, with the other in a dynamic mode.** If SW1 is `trunk` with `nonegotiate` and SW2 is still `dynamic auto`, SW2 no longer receives any request and stays in **access** mode: this is the “does not work” cell of the table. With `nonegotiate`, the other side must be explicitly configured as `trunk`. Configure `switchport mode trunk` on both switches first, then `nonegotiate`.

<a id="q-l28-06"></a>
**Stop and try · Q-L28-06** · *single choice*

SW-A has its port in *dynamic desirable*, SW-B in *dynamic auto*. What does the link become?

- **A.** Access.
- **B.** Trunk.
- **C.** It does not work.
- **D.** It depends on which switch is turned on first.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** It would be access with auto + auto, because neither side asks.
- **B.** Correct: desirable asks, auto accepts.
- **C.** “Does not work” happens between trunk and access, not between two dynamic modes.
- **D.** The negotiation does not depend on which switch starts first.

</details>

---

<a id="l28_7"></a>
## 28.7 When the trunk does not carry what it should

A trunk has four typical faults. You can see all of them by comparing `show interfaces trunk` **at both ends**.

1. **Native VLAN mismatch.** The CDP message from 28.5 keeps repeating; the *Native vlan* column is different on the two sides. Traffic from one side's native VLAN ends up in the other side's native VLAN, and Rapid PVST+ (L31) may block the VLANs involved. Fix: the same native VLAN at both ends.
2. **VLAN not allowed** on one side. The VLAN is missing from the *Vlans allowed on trunk* line of one of the two switches: its frames are dropped there. Fix: `switchport trunk allowed vlan add …`.
3. **VLAN not created** on one switch. It is allowed, but it is missing from the *allowed and active in management domain* line of that switch: the switch drops the frames of a VLAN that, as far as it knows, does not exist. Fix: create it (`vlan 30`, `name GARAGE`).
4. **Incompatible modes.** One side is trunk, the other access (or *dynamic auto* with `nonegotiate` on the opposite side): on one side `show interfaces trunk` does not show the port. Fix: `switchport mode trunk` on both.

<a id="cg-l28-01"></a>
**Guided case · CG-L28-01** · two switches, two versions

After a change, PC-OFF1 (VLAN 10, on SW1) and PC-OFF3 (VLAN 10, on SW2) can talk to each other, but the storeroom PCs cannot, and CDP messages appear on the console. Here are the extracts.

```
SW1-OFFICE# show interfaces trunk

Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       on           802.1q         trunking      999

Port        Vlans allowed on trunk
Gi0/1       10,20,30,40,99,999
…
```

```
SW2-STOREROOM# show interfaces trunk

Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gi0/1       10,30,40,99,999
…
```

Fill in the blanks.

1. The native VLANs are **____** on SW1 and **____** on SW2: this is a **____**, and it is the cause of the **____** messages.
2. VLAN **____** is missing from SW2's list of allowed VLANs: this is why **____** cannot communicate.
3. On SW2 you need two commands under interface `Gi0/1`: **____** and **____**.

<details>
<summary>Feedback</summary>

1. **999** on SW1 and **1** on SW2: this is a **native VLAN mismatch**, which generates the **CDP** `NATIVE_VLAN_MISMATCH` messages.
2. VLAN **20** is missing: the storeroom frames reach SW2 with tag 20 and are dropped. This is why the **storeroom PCs** on one switch cannot communicate with those on the other. VLAN 10 is there, and that is why the office works.
3. `switchport trunk native vlan 999` and `switchport trunk allowed vlan add 20`.

Before you touch anything, check that VLAN 20 exists on SW2 (`show vlan brief`): if it were missing there too, then even after allowing it you would not see it in the *allowed and active* line.

</details>

<a id="q-l28-07"></a>
**Stop and try · Q-L28-07** · *read an output*

On SW2 you read:

```
Port        Vlans allowed on trunk
Gi0/1       10,20,30,40,99,999

Port        Vlans allowed and active in management domain
Gi0/1       10,20,40,99,999
```

What is wrong?

- **A.** VLAN 30 is allowed but does not exist on SW2.
- **B.** VLAN 30 is not allowed on the trunk.
- **C.** VLAN 30 is blocked by Spanning Tree.
- **D.** Nothing: the two lines say the same thing.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: “active in management domain” lists only the allowed VLANs that exist on the switch. You just need to create VLAN 30 on SW2.
- **B.** VLAN 30 is in the first line: it is allowed.
- **C.** Spanning Tree is about the fourth block, which you do not see here.
- **D.** The lines differ precisely in VLAN 30.

</details>

---

<a id="l28_8"></a>
## 28.8 Lab: the test bench trunk

<a id="a-l28-01"></a>
**Activity · A-L28-01** · connecting `SW2-STOREROOM`

1. **The second switch.** Start from `L27_vlan.pkt` and save it right away as `L28_trunk.pkt`. Add a 2960 and name it `SW2-STOREROOM`. Give it the basic configuration from ES-L25-01, but without port Fa0/22, which you do not need here, and with a different address on the management interface: `interface vlan 99`, `ip address 192.168.10.227 255.255.255.240`, `no shutdown`.
2. **The VLANs on SW2.** Create 10 OFFICE, 20 STOREROOM, 30 GARAGE, 40 GUEST, 99 MGMT, 999 NATIVE. Put Fa0/1–Fa0/8 in VLAN 20 (`description STOREROOM`) and Fa0/10 in VLAN 10 (`description TEST OFFICE`). On SW1, create VLAN 999.
3. **The PCs.** `PC-STO3` on Fa0/2 of SW2, `192.168.10.196/28`; `PC-OFF3` on Fa0/10 of SW2, `192.168.10.168/27`.
4. **The cable.** With a copper **crossover** cable (*Copper Cross-Over*, as in L26), connect `Gi0/1` on SW1 to `Gi0/1` on SW2. Wait for the green lights.
5. **Before the trunk.** On both: `show interfaces gigabitEthernet 0/1 switchport`. What *Administrative Mode* and what *Operational Mode* do you read? Try the ping from PC-STO3 to PC-STO1 (`192.168.10.194`) and from PC-OFF3 to PC-OFF1 (`192.168.10.165`).
6. **The trunk.** On SW1, configure `Gi0/1` as in ES-L28-01. **Before** you configure SW2, look at SW1's console: does the CDP message appear? Then configure SW2.
7. **The check.** `show interfaces trunk` on both; `show vlan brief` on SW1: where has `Gi0/1` gone? `show ip interface brief` on SW2: `Vlan99` was `up` / `down` before; what is it now? Repeat the pings from step 5 and run `ping 192.168.10.227` from SW1.
8. **No DTP.** `switchport nonegotiate` on `Gi0/1` of both switches; check `Negotiation of Trunking`.
9. **Save** the switch configurations and the file `L28_trunk.pkt`.

<details>
<summary>What to expect</summary>

5. *Administrative Mode: dynamic auto*, *Operational Mode: static access*: this is P-L28-01. Both pings fail: the link carries only VLAN 1.
6. Yes: Packet Tracer shows the `%CDP-4-NATIVE_VLAN_MISMATCH` message on SW1's console (it may take a minute: CDP sends its messages at intervals). As soon as you configure SW2, it stops.
7. `show interfaces trunk` as in 28.5, with native VLAN 999 on both. In `show vlan brief`, `Gi0/1` **no longer appears**: it is a trunk. SW2's `Vlan99` is `up` / `up` and the ping to `.227` succeeds (the first ping may be lost during the ARP request). The pings between the PCs now work, VLAN 10 with VLAN 10 and VLAN 20 with VLAN 20. A PC in VLAN 10 still cannot reach one in VLAN 20: for that you need the router (L36).
8. `Negotiation of Trunking: Off`. The trunk stays up, because both sides are `trunk`.

If the trunk does not come up, go through the four faults in 28.7, comparing the two `show interfaces trunk` outputs. In some versions of Packet Tracer, `show interfaces trunk` shows slightly different blocks: the main fields are the same.

</details>

<a id="a-l28-02"></a>
**Activity · A-L28-02** · a variation without instructions: faults on demand

In the file `L28_trunk.pkt`, cause one fault at a time, predict the effect **before** you try it, then check it and repair it:

1. on SW2, remove VLAN 20 from the allowed VLANs;
2. on SW2, set the native VLAN back to 1;
3. on SW2, delete VLAN 30 (then create it again);
4. on SW2, put `Gi0/1` in `switchport mode access`.

For each one, write down which line of which `show` command revealed the problem.

<details>
<summary>What to expect</summary>

1. The VLAN 20 PCs on one switch can no longer talk to those on the other; on SW2, VLAN 20 disappears from *Vlans allowed on trunk*. Repair: `switchport trunk allowed vlan add 20`.
2. CDP mismatch messages on both switches; *Native vlan* 999 on one side and 1 on the other. The tagged VLANs keep getting through; the problem affects untagged traffic. Repair: native VLAN 999.
3. On SW2, VLAN 30 stays in *Vlans allowed on trunk* but disappears from *allowed and active*. Repair: `vlan 30`, `name GARAGE`.
4. On SW2 the port disappears from `show interfaces trunk` and reappears in `show vlan brief` (in VLAN 1); SW1 still shows it as a trunk, but VLAN traffic does not get through. This is the “does not work” cell of T-L28-03. Repair: `switchport mode trunk` (and `nonegotiate` again).

</details>

<a id="ct-l28-01"></a>
**Your turn · CT-L28-01** · the hardware store on two floors (fictional case)

Bassi Hardware has one switch on the ground floor (the store, VLAN 10 TILLS and VLAN 20 STOREROOM) and one on the floor above (VLAN 30 OFFICES). Switch management is in VLAN 90. The two switches are connected through port `Gi0/1` on each. Write the complete trunk configuration for **one** of the two switches, following the good practices from this lesson, and the two commands you use to verify it. Which native VLAN do you choose, and why?

<details>
<summary>Solution</summary>

One solution (the native VLAN is your choice: it must have no hosts and be the same at both ends):

```
Switch(config)# vlan 999
Switch(config-vlan)# name NATIVE
Switch(config-vlan)# exit
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk native vlan 999
Switch(config-if)# switchport trunk allowed vlan 10,20,30,90,999
Switch(config-if)# switchport nonegotiate
Switch(config-if)# end
Switch# show interfaces trunk
Switch# show interfaces gigabitEthernet 0/1 switchport
```

A good answer: it allows all four VLANs in use (including VLAN 30, which has no ports on the ground floor but is needed to reach the offices if the router is on the ground floor, and management VLAN 90); it chooses a native VLAN **with no hosts** and other than 1; it remembers that the same must be done on the other switch, with the same native VLAN, and that all the VLANs must be **created** on both.

</details>

---

<a id="l28_9"></a>
## 28.9 Explain it in your own words

<a id="e-l28-01"></a>
**Explain it in your own words · E-L28-01** · *open answer*

Answer Marta in 5–7 lines: “With just one cable between the office and the storeroom, how do the office, storeroom, workshop, and management networks all get through it without mixing?” Use the words tag, trunk, and native VLAN.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the cable between the switches is a **trunk**, which carries many VLANs;
- explains the **tag** with the VLAN number, added by one switch and removed by the other;
- mentions the **native VLAN** as the untagged exception, and why at the garage it has no devices.

**Example:** “The cable between the two switches is a trunk: messages from all the groups go through it, but each one has a tag that says which group it belongs to. The office switch puts the tag on; the storeroom switch reads it, takes it off, and delivers the message only to that group's wall jacks. This way the office, the storeroom, the workshop, and management all travel on the same wire without mixing. Only one group travels without a tag, the native VLAN: to be safe, we gave it a number of its own, 999, and we don't connect anything to it.”

</details>

---

<a id="l28_r2"></a>
## Summary

- A **trunk** carries many VLANs over a single link and tells them apart with a **tag**; an access port carries just one, without a tag.
- **802.1Q**: 4 bytes inserted between the **source MAC** and the **Type**: TPID **`0x8100`** (16 bits), PCP priority (3), DEI (1), **VID** (12 bits, VLANs 1–4094). Maximum frame **1,522 bytes**; FCS recalculated. ISL is obsolete.
- **Native VLAN**: it travels **without a tag**; untagged frames end up there. The default is 1; it must be **the same** at both ends (otherwise you get CDP `NATIVE_VLAN_MISMATCH` messages and VLANs that mix). At the garage it is **999**, with no hosts.
- Configuration: `switchport mode trunk`, `switchport trunk native vlan 999`, `switchport trunk allowed vlan …` (**`add`** to add one!), `switchport nonegotiate`. On some switches, `switchport trunk encapsulation dot1q` comes first.
- **DTP**: the modes are access, trunk, dynamic desirable (asks), and dynamic auto (waits). auto + auto = access; trunk + access = does not work. Good practice: explicit modes and DTP off.
- Verification: `show interfaces trunk` (mode, status, native VLAN, VLANs allowed, active, and forwarded) and `show interfaces … switchport`. Look for an active trunk there, not in `show vlan brief`.

---

<a id="l28_v"></a>
## 28.10 Lesson quiz

Twelve questions; the last four review L27, L11, L05, and L12. Write down how sure you are, then check in section 28.11.

<a id="v-l28-01"></a>
### V-L28-01 · single choice

How long is the 802.1Q tag, and how many bits does the VLAN field have?

- **A.** 4 bytes; 12 bits
- **B.** 2 bytes; 12 bits
- **C.** 4 bytes; 16 bits
- **D.** 26 bytes; 15 bits

<a id="v-l28-02"></a>
### V-L28-02 · single choice

Two switches: SW-A has its port in `switchport mode trunk`, SW-B has its port in `switchport mode access`. What happens?

- **A.** The link becomes a trunk, because SW-A imposes it.
- **B.** The link becomes an access link, because the more restrictive mode wins.
- **C.** The link does not work correctly: one side tags, the other does not.
- **D.** The two switches use DTP to choose the best mode.

<a id="v-l28-03"></a>
### V-L28-03 · find the mistake

To add VLANs 50 and 60 to the `Gi0/1` trunk, which today carries 10,20,30,40,99,999, a colleague types `switchport trunk allowed vlan 50,60`. What happens, and what should they have typed?

<a id="v-l28-04"></a>
### V-L28-04 · multiple choice

An 802.1Q trunk has native VLAN 999 and default settings for everything else. Which statements are true? Select all the correct answers.

- **A.** VLAN 999 frames travel without a tag.
- **B.** VLAN 1 frames travel without a tag.
- **C.** VLAN 10 frames travel with tag 10.
- **D.** A frame that arrives without a tag is placed in VLAN 999.
- **E.** A frame that arrives without a tag is dropped.

<a id="v-l28-05"></a>
### V-L28-05 · read an output

```
Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       auto         802.1q         trunking      1
```

What does this line tell you, and what would you change to follow the garage's good practices?

<a id="v-l28-06"></a>
### V-L28-06 · put in order

Put in order the steps to create the trunk between SW1 and SW2 without ever passing through the “does not work” cell of the DTP table.

- **A.** `switchport nonegotiate` on SW1 and on SW2.
- **B.** Create VLAN 999 on both switches.
- **C.** `switchport mode trunk` and `switchport trunk native vlan 999` on SW2.
- **D.** `switchport mode trunk` and `switchport trunk native vlan 999` on SW1.
- **E.** Verify with `show interfaces trunk` on both.

<a id="v-l28-07"></a>
### V-L28-07 · true or false, with reasons

“If the native VLAN is different at the two ends, the trunk goes down.”

<a id="v-l28-08"></a>
### V-L28-08 · scenario

A laptop connected to a wall jack in the office manages to receive traffic from all the VLANs. The port had been left in its default configuration. What has probably happened, and which commands would have prevented it?

<a id="v-l28-09"></a>
### V-L28-09 · review L27 · single choice

`Gi0/1` on SW1 is an active trunk. Which command shows you which VLANs are **allowed** on that trunk?

- **A.** `show mac address-table`
- **B.** `show vlan brief`
- **C.** `show interfaces trunk`
- **D.** `show ip interface brief`

<a id="v-l28-10"></a>
### V-L28-10 · review L11 · calculation

A frame carries the maximum amount of data (1,500 bytes) on a trunk, with the tag. How long is it from the destination MAC to the FCS? And if you also count the preamble and SFD?

<a id="v-l28-11"></a>
### V-L28-11 · review L05 · calculation

The value of the TPID is `0x8100`. Write it in binary (16 bits) and in decimal.

<a id="v-l28-12"></a>
### V-L28-12 · review L12 · single choice

A VLAN 20 frame with an **unknown** destination reaches SW2 from the trunk. Which ports does SW2 flood it out of?

- **A.** The VLAN 20 access ports and the other trunks that allow VLAN 20, except the port it came in on.
- **B.** All the ports except the trunk.
- **C.** Only the trunk, to send it back.
- **D.** None: unknown frames are dropped.

---

<a id="l28_s"></a>
## 28.11 Explained solutions

<a id="s-v-l28-01"></a>
### Solution V-L28-01

**Correct answer: A.**

- **A.** Correct: 4 bytes in all; a 12-bit VID.
- **B.** 2 bytes is only the TPID (or only the TCI).
- **C.** 16 bits is the TPID, or the whole TCI; the VLAN uses 12 of them.
- **D.** 26 bytes is the ISL header, not 802.1Q.

Reread [28.3](#l28_3).

<a id="s-v-l28-02"></a>
### Solution V-L28-02

**Correct answer: C.**

- **A.** SW-B, in access mode, does not agree to become a trunk.
- **B.** No mode “wins”: SW-A stays a trunk anyway.
- **C.** Correct: SW-A sends tagged frames that SW-B does not expect. This is the “does not work” cell of T-L28-03.
- **D.** The modes are fixed on both sides: there is nothing to negotiate.

Reread [28.6](#l28_6).

<a id="s-v-l28-03"></a>
### Solution V-L28-03

The command **replaces** the list: the trunk will carry only VLANs 50 and 60, and the office, storeroom, workshop, guest, management, and native VLANs stop getting through (and any SSH session through the trunk drops). The right command: `switchport trunk allowed vlan add 50,60`. Reread [28.5](#l28_5).

<a id="s-v-l28-04"></a>
### Solution V-L28-04

**Correct answers: A, C, D.**

- **A.** Correct: only the native VLAN travels without a tag.
- **B.** With the native VLAN changed to 999, VLAN 1 also travels with a tag.
- **C.** Correct: every VLAN other than the native one carries its own number.
- **D.** Correct: no tag means native VLAN, on arrival too.
- **E.** It is not dropped: the native VLAN exists precisely for these frames.

Reread [28.4](#l28_4).

<a id="s-v-l28-05"></a>
### Solution V-L28-05

Port `Gi0/1` is an active trunk (`trunking`) that came up through **negotiation**: its mode is *dynamic auto* and the other side asked for the trunk. The native VLAN is the default, **1**. Following the good practices: `switchport mode trunk`, `switchport trunk native vlan 999` (the same as at the other end), `switchport trunk allowed vlan` with the list you need, `switchport nonegotiate`. Reread [28.6](#l28_6).

<a id="s-v-l28-06"></a>
### Solution V-L28-06

**Correct order: B, D, C, A, E.** (B, C, D, A, E is also valid: you can start from either switch.)

The native VLAN must exist first. With SW1 in `trunk` and SW2 still in *dynamic auto*, DTP brings the trunk up (trunk + auto = trunk): you never pass through “does not work”. The `nonegotiate` command comes **later**, when both sides are `trunk`; if you put it on SW1 earlier, it would leave SW2 in access mode. Last comes the check. Between steps D and C you will briefly see the CDP message about different native VLANs: this is expected.

<a id="s-v-l28-07"></a>
### Solution V-L28-07

**False.** The trunk stays up and the tagged VLANs keep getting through. The problem affects **untagged** traffic, which ends up in the wrong native VLAN on the other side; CDP reports it with `NATIVE_VLAN_MISMATCH`, and Spanning Tree may block the VLANs involved (L31). Reread [28.4](#l28_4) and [28.7](#l28_7).

<a id="s-v-l28-08"></a>
### Solution V-L28-08

The port was in a dynamic mode (*dynamic auto* or *desirable*): the laptop, using special software, pretended to be a switch, asked for a trunk with **DTP**, and got it (*switch spoofing*). The command `switchport mode access` (with the right VLAN) on the port would have prevented it. As a general rule, also use `switchport nonegotiate` on the trunks. Unused ports should also be shut down (L29). Reread [28.6](#l28_6).

<a id="s-v-l28-09"></a>
### Solution V-L28-09

**Correct answer: C.**

- **A.** It shows which MACs the switch has learned, on which port, and in which VLAN: not the allowed VLANs.
- **B.** It shows the switch's VLANs and the ports assigned to each one: it does not say what a trunk allows.
- **C.** Correct: the second block, *Vlans allowed on trunk*, is the list of allowed VLANs.
- **D.** It shows the IP address and status of the interfaces: it says nothing about allowed VLANs.

Reread [27.5 in L27](L27_vlan.md#l27_5) and [28.5](#l28_5).

<a id="s-v-l28-10"></a>
### Solution V-L28-10

1,500 + 18 + 4 = **1,522 bytes**. With the preamble (7) and SFD (1): 1,522 + 8 = **1,530 bytes**. Reread [11.2 in L11](L11_ethernet_frame_mac.md#l11_2).

<a id="s-v-l28-11"></a>
### Solution V-L28-11

Each hexadecimal digit stands for 4 bits: 8 = `1000`, 1 = `0001`, 0 = `0000`, 0 = `0000`. So: **`1000 0001 0000 0000`**. In decimal: 8 × 4096 + 1 × 256 = 32,768 + 256 = **33,024**. Reread [5.4 in L05](L05_esadecimale.md#l05_4) and [5.6](L05_esadecimale.md#l05_6).

<a id="s-v-l28-12"></a>
### Solution V-L28-12

**Correct answer: A.**

- **A.** Correct: the VLAN 20 access ports and the trunks that allow it, except the one the frame came in on.
- **B.** Flooding stays inside VLAN 20: the ports in other VLANs do not receive the frame.
- **C.** A switch never sends a frame back out of the port it came in on.
- **D.** Frames with an unknown destination are flooded (L12), not dropped.

Reread [12.3 in L12](L12_switch.md#l12_3).

---

<a id="l28_k"></a>
## 28.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L28-01 | What is a trunk? | A link that carries several VLANs, told apart by a tag |
| K-L28-02 | Where is the 802.1Q tag inserted, and how long is it? | Between the source MAC and the Type; 4 bytes |
| K-L28-03 | Fields of the 802.1Q tag? | TPID `0x8100` (16 bits), PCP (3), DEI (1), VID (12) |
| K-L28-04 | Maximum frame with a tag? | 1,522 bytes (1,518 + 4) |
| K-L28-05 | What is the native VLAN? | The VLAN that travels without a tag on the trunk; default 1 |
| K-L28-06 | Symptom of a different native VLAN at the two ends? | CDP message `NATIVE_VLAN_MISMATCH`; untagged traffic in the wrong VLAN |
| K-L28-07 | How do you add a VLAN to the allowed ones? | `switchport trunk allowed vlan add N` |
| K-L28-08 | dynamic auto + dynamic auto? | Access: neither side asks for a trunk |
| K-L28-09 | How do you turn off DTP on a trunk? | `switchport nonegotiate` (with `switchport mode trunk`) |
| K-L28-10 | Main command for verifying trunks? | `show interfaces trunk` |

---

<a id="l28_f"></a>
## Lesson sources

- IEEE Std 802.1Q-2022, *Bridges and Bridged Networks*: tag format (TPID `0x8100`, PCP, DEI, VID), native VLAN (PVID).
- IEEE Std 802.3-2022, clause 3: tagged frames, maximum length 1,522 bytes.
- Cisco, *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)* and *VLAN Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*: trunks, `allowed vlan`, `native vlan`, DTP and default modes, `switchport nonegotiate`; *Command Reference, Cisco IOS XE Dublin 17.12.x*: `vlan dot1q tag native`.
- Cisco, *Cisco IOS Cisco Discovery Protocol Command Reference*: CDP version 2 advertises the native VLAN; text of the `%CDP-4-NATIVE_VLAN_MISMATCH` message: → source not yet confirmed.
- Cisco, *Layer 2 LAN Port Configuration* (Catalyst 6500, IOS 15.4SY): default mode *dynamic desirable*. <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst6500/ios/15-4SY/config_guide/sup6T/15_3_sy_swcg_6T/layer2.html>.
- Cisco, E. Vyncke, presentation SEC-206 on Layer 2 security (2006): VLAN hopping with double tagging, and defenses. <https://www.cisco.com/c/dam/global/da_dk/assets/docs/security2006/Security2006_Eric_Vyncke_2.pdf>.
- Cisco, *Configure Inter-VLAN Routing with Catalyst Switches* (document 41260): the four blocks of `show interfaces trunk`.
- Cisco Networking Academy, Packet Tracer online help, list of 2960 commands: `vlan dot1q tag native` is not there.
- Cisco Networking Academy, Packet Tracer: commands and output on the 2960; the need for `switchport trunk encapsulation dot1q` on the 3560.
- Cisco, official exam topics for 200-301 v2.0: objective 2.1.b.

The outputs are shortened; the ping times and counters are examples. The default DTP mode, support for ISL and for `vlan dot1q tag native`, and the exact form of the messages vary between models and versions. Bassi Hardware in CT-L28-01 is a fictional case.

---

[← Lesson 27 · VLANs and access ports](L27_vlan.md) · [Contents](../README.md#contents) · [Lesson 29 · Connecting the network edge →](L29_bordo_rete.md)
