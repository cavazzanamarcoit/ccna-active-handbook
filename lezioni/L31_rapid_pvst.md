<a id="l31"></a>
# Lesson 31 · Rapid PVST+ in practice

*Part IV · Hands on the devices*

| | |
| --- | --- |
| **Time** | About two hours, including the lab. The natural place for a break is after section 31.4. |
| **You need** | A notebook. For section 31.8, Packet Tracer and the file `L30_triangolo.pkt`. |
| **Before this lesson** | [L30 Why we need STP and the root bridge](L30_stp.md) (bridge ID, election, costs, roles, states). |
| **CCNA v2.0 exam** | 2.5: configuring Rapid PVST+ operation. a. root port, primary and secondary root, port names; b. states and roles; c. PortFast; d. root guard, loop guard, and BPDU guard. |

**By the end of this lesson, you will be able to:**

1. tell apart the **roles** (root, designated, alternate, backup) and the **states** (discarding, learning, forwarding) of Rapid STP;
2. explain why Rapid STP converges in less than a second: alternate ports, **proposal and agreement**, edge ports;
3. choose the root with `root primary` and `root secondary` or with `priority`, and check it with `show spanning-tree`;
4. configure **PortFast** and **BPDU Guard** on the ports that connect to end devices, and recover a port in **err-disabled**;
5. decide where to put **root guard** and **loop guard**, and recognize their effects in the outputs.

---

<a id="l31_1"></a>
## 31.1 Today's problem: the err-disabled port

*Fictional case.* The Mancini Veterinary Clinic has a small network managed by an outside company: one Cisco switch in the cabinet, one wall outlet for each workstation. On Monday morning the reception PC cannot get on the network. It worked on Friday.

The clinic's assistant explains that over the weekend they wanted to connect the new label printer too. So they brought a small switch from home, “one of the good ones, a managed one, bought used”, and put it between the wall outlet and the PC. The small switch is on, but the light for the port that goes to the wall outlet is off. The PC, which is connected to the small switch, does not get an address. The company's technician connects remotely to the clinic's switch and finds this in the log:

```
%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Fa0/5 with BPDU Guard enabled. Disabling port.
%PM-4-ERR_DISABLE: bpduguard error detected on Fa0/5, putting Fa0/5 in err-disable state
%LINK-3-UPDOWN: Interface FastEthernet0/5, changed state to down
```

`Fa0/5` is the port that serves the reception outlet. The switch **shut it down on its own**, and it will not bring it back up until someone steps in.

Meanwhile, on the test bench at Rossi's Garage, the job you left unfinished in L30 is waiting for you: SW3 is the root by accident, and the 1 Gbit/s link between the office and the storeroom is standing idle. Today you will put both networks in order, with the tool that Cisco uses in place of the original STP: **Rapid PVST+**.

<a id="l31_p"></a>
### Take a guess

<a id="p-l31-01"></a>
**Take a guess · P-L31-01** · *prediction*

Why did the clinic's switch shut down `Fa0/5`?

- **A.** The cable between the wall outlet and the small switch is faulty.
- **B.** The port was meant for a single PC, and it received STP messages, which a PC never sends.
- **C.** The small switch became the root, and the clinic's switch gave up.
- **D.** The reception PC asked for too many addresses.

<a id="p-l31-02"></a>
**Take a guess · P-L31-02** · *prediction*

On the test bench, SW3 is the root with the default priority (32768). On SW1 you type `spanning-tree vlan 10 root primary`. Which priority does the command set on SW1?

- **A.** 0, the lowest possible value.
- **B.** 4096.
- **C.** 24576.
- **D.** 32767, just below SW3's.

The answers will come in sections 31.6 and 31.4.

<a id="l31_r"></a>
### What you need to know already

<a id="r-l31-01"></a>
**Quick check · R-L31-01**

Who wins the root election? What is compared first?

<details>
<summary>Feedback</summary>

The **lowest bridge ID**: first the **priority** (with the VLAN number added), then the MAC address. Reread [30.4 in L30](L30_stp.md#l30_4).

</details>

<a id="r-l31-02"></a>
**Quick check · R-L31-02**

How many root ports does a switch that is not the root have? And how many designated ports are there on a link?

<details>
<summary>Feedback</summary>

**One** root port for each switch that is not the root; **one** designated port per link. Ports that are neither of these are blocked. Reread [30.6 in L30](L30_stp.md#l30_6).

</details>

<a id="r-l31-03"></a>
**Quick check · R-L31-03**

In the original STP, how long does a port that has just come up wait before it forwards, and why?

<details>
<summary>Feedback</summary>

**30 seconds**: 15 in *listening* and 15 in *learning*, so that it does not close a loop and has time to fill the MAC address table. Reread [30.7 in L30](L30_stp.md#l30_7).

</details>

---

<a id="l31_2"></a>
## 31.2 From STP to Rapid STP: same idea, new names

The original STP has one flaw: it is **slow**. Thirty seconds for a new port, up to fifty after a failure. In 2001 the IEEE published the **Rapid Spanning Tree Protocol** (RSTP, 802.1w, now part of the 802.1Q standard). Cisco runs it **per VLAN**, as it did with PVST+: the result is called **Rapid PVST+**, and it is the one on the exam.

Here is some good news: **everything you calculated in L30 still applies**. The bridge ID, the root election, the costs, the rules for root ports and designated ports, and the tiebreakers are all the same. Three things change: the names of the ports that do not forward, the states and, above all, the way a port moves to forwarding.

<a id="t-l31-01"></a>
**Table 31.1 · T-L31-01** · port roles in Rapid STP

| Role | In the outputs | What it does |
| --- | --- | --- |
| **root port** | `Root` | the best port toward the root; one for each switch that is not the root |
| **designated port** | `Desg` | the port that forwards onto a link; one per link |
| **alternate port** | `Altn` | a **different** path to the root, kept as a backup for the root port; it does not forward |
| **backup port** | `Back` | a second port of the **same** switch on the **same** link as its designated port; this happens only if a cable joins two ports of the same switch or if both go to the same hub: it is rare today |
| **disabled** | — | a port that is down |

So the blocked port on the test bench, `Altn BLK`, is an **alternate** port: it receives another switch's BPDUs and already knows that, if the root port goes down, it will take over.

<a id="t-l31-02"></a>
**Table 31.2 · T-L31-02** · the states: from five to three

| Old STP (802.1D) | Rapid STP | Does it forward? | Does it learn MAC addresses? |
| --- | --- | --- | --- |
| *disabled* | *discarding* | no | no |
| *blocking* | *discarding* | no | no |
| *listening* | *discarding* | no | no |
| *learning* | *learning* | no | yes |
| *forwarding* | *forwarding* | yes | yes |

The *discarding* state combines the three states in which the port does nothing for users. In Cisco outputs, however, you will still see it abbreviated as **`BLK`**: `Altn BLK` means “alternate, discarding”.

**The link type** (the *Type* column) matters a lot in RSTP:

- **`P2p`**, point-to-point: a full-duplex link between two switches. Here RSTP can use the fast mechanism described in 31.3.
- **`Shr`**, shared: half duplex, so there may be a hub in between. RSTP becomes cautious again and uses the timers of the original STP.
- **`Edge`**, edge port: it leads to an end device and is configured with PortFast (31.5). It forwards immediately.

<a id="q-l31-01"></a>
**Stop and try · Q-L31-01** · *single choice*

In a Rapid PVST+ output you read `Gi0/2  Altn BLK 4  128.26  P2p`. What does it mean?

- **A.** It is a backup path to the root: for now it discards frames, but it is ready to take over from the root port.
- **B.** The port is faulty and must be replaced.
- **C.** It is the port that forwards onto that link.
- **D.** It is an edge port toward a PC.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: *alternate*, in the *discarding* state.
- **B.** `BLK` is a state that STP chose on purpose, not a fault: the port is up and receives BPDUs.
- **C.** That would be `Desg FWD`.
- **D.** An edge port would show `Edge` in the type column, and it would forward.

</details>

---

<a id="l31_3"></a>
## 31.3 Why it is fast

RSTP does not wait for timers: **the switches come to an agreement**. There are four mechanisms.

**1. The alternate port takes over at once.** If a switch's root port goes down, the alternate port becomes the root port and moves to forwarding **immediately**, with no listening or learning: the switch has already worked out that this path does not create loops. Take the test bench with the links as they were in L30, but with Rapid STP turned on. If you unplug the cable from `Fa0/23` on SW2 (its root port), `Gi0/1` takes its place in a fraction of a second.

**2. Proposal and agreement** (*proposal/agreement*). When a point-to-point link between two switches comes up, the port that should become designated does not wait 30 seconds: it sends a BPDU with a **proposal**, “I want to forward toward you”. Before it says yes, the downstream switch puts **its own** designated ports into *discarding*, except the edge ports. So it stops the ports toward other switches, and also those toward PCs if nobody has declared them *edge* ports with PortFast (31.5). This step is called **synchronization** (*sync*), and it means that no loop can form downstream. Then the switch replies with an **agreement**. The upstream port moves to forwarding right away. The downstream switch repeats the same exchange with its own neighbors, and the wave travels down the tree in a few milliseconds per link.

**3. Everyone speaks.** In RSTP, **every** switch, not only the root, sends its own BPDUs every 2 seconds from its designated ports. If a port that expects them misses **three** in a row (6 seconds), the neighbor is considered lost: there is no more waiting for the 20 seconds of *max age*.

**4. Edge ports do not wait.** A port toward a PC cannot close a loop: with PortFast it forwards as soon as it comes up, and when it comes up it does not trigger recalculations or flush the MAC address tables.

<a id="f-l31-01"></a>
**Figure 31.1**

![When a link between two switches comes up, the upstream designated port sends a proposal. The downstream switch temporarily puts its ports toward other switches into the discarding state, leaves the edge ports toward PCs active, and replies with an agreement. The upstream port starts forwarding right away, and the exchange repeats downstream. Everything happens in a few milliseconds instead of the 30 seconds of the original STP.](../figure/L31/F-L31-01.svg)

Proposal and agreement: the upstream port proposes, the downstream switch synchronizes its ports and agrees, and the upstream port forwards right away.

> **Under the hood · When the other side speaks the old language.** If BPDUs of the old 802.1D arrive on a port, RSTP recognizes them, and on that port it goes back to the behavior and timers of the original STP. It works, but it is slow: this is why **all** the switches in the network should use Rapid PVST+.

<a id="q-l31-02"></a>
**Stop and try · Q-L31-02** · *multiple choice (more than one correct answer)*

Which of these are reasons why Rapid STP converges faster? Select all the correct answers.

- **A.** The alternate port becomes the root port without going through listening and learning.
- **B.** On point-to-point links, the designated port waits for its neighbor's agreement instead of for the timers.
- **C.** The forward delay is reduced to 1 second.
- **D.** A neighbor is considered lost after three missed hellos.
- **E.** Edge ports forward as soon as they come up.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D, E.**

- **A.** Correct.
- **B.** Correct: it is the proposal and agreement mechanism.
- **C.** The default timers are the same (hello 2, max age 20, forward delay 15). RSTP waits for the forward delay only in special cases, for example with an 802.1D neighbor or on a shared link.
- **D.** Correct: 6 seconds instead of 20.
- **E.** Correct.

</details>

---

<a id="l31_4"></a>
## 31.4 Choosing the root

Let's go back to the test bench. First of all, move the three switches to Rapid PVST+. On **each** of them:

```
SW1-OFFICE(config)# spanning-tree mode rapid-pvst
```

The starting mode depends on the model and the version: many recent Catalyst switches with IOS XE already start in `rapid-pvst`, while others may start with the old PVST+ (`pvst`). So type the command in any case, in Packet Tracer too, and check with `show spanning-tree summary`: its first line says `Switch is in rapid-pvst mode` (or `pvst mode`).

**Primary and secondary root.** The plan (L30, CG-L30-01) is: **SW1-OFFICE as the primary root**, **SW2-STOREROOM as the secondary**, that is, the backup root if SW1 fails. IOS has two handy commands:

```
SW1-OFFICE(config)# spanning-tree vlan 1-4094 root primary
SW2-STOREROOM(config)# spanning-tree vlan 1-4094 root secondary
```

The range `1-4094` applies the command to **all** the VLANs, including the ones you will create later. You can also give a single VLAN (`vlan 10`) or a list (`vlan 10,20,30`).

What do they really do? They are not “magic” settings: they are **macros** that calculate a priority and write it into the configuration.

- **`root primary`** looks at the priority of the current root. If it is higher than 24576, it sets **24576**; otherwise, it sets **4096 less** than the current root, so as to beat it.
- **`root secondary`** sets **28672**: lower than the default value 32768 of the other switches, but higher than the primary's value.

Here is the answer to **P-L31-02**: it is **C**, **24576**. SW3 has the default priority 32768, and 24576 is enough to beat it. The command does not go down to the minimum (**A**, **B**): it leaves room below for any later choices. And 32767 (**D**) is not even an allowed value: the priority goes in multiples of 4096 (L30).

The word `primary` does not stay in the saved configuration. The number does:

```
SW1-OFFICE# show running-config | include spanning-tree
spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 1-4094 priority 24576
```

This has a consequence: the root's priority is checked **when you enter the command**. If someone connects a switch with priority 4096 tomorrow, don't count on SW1 to adjust by itself: check which switch is the root and, if necessary, enter the command again.

**Setting the priority by hand.** Instead of using the two commands, you can write the value yourself (this is an example: on the test bench we keep the values set by the macros):

```
SW1-OFFICE(config)# spanning-tree vlan 10 priority 8192
```

If you enter a wrong value, IOS rejects it with a message like this:

```
SW1-OFFICE(config)# spanning-tree vlan 10 priority 10000
% Bridge Priority must be in increments of 4096.
% Allowed values are:
  0     4096  8192  12288 16384 20480 24576 28672
  32768 36864 40960 45056 49152 53248 57344 61440
```

<a id="es-l31-01"></a>
**Worked example · ES-L31-01** · the new tree on the test bench

After the commands, in VLAN 10: SW1 has 24576 + 10 = **24586**, SW2 has 28672 + 10 = **28682**, SW3 stays at **32778**. Root: **SW1**. The calculations are the ones in CG-L30-01: SW2 chooses `Gi0/1` (cost 4), SW3 chooses `Gi0/1` (cost 19); on the SW2–SW3 link SW2 wins (it advertises 4 against 19), and **`Gi0/2` on SW3** is blocked. Here is SW3:

```
SW3-GARAGE# show spanning-tree vlan 10

VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    24586
             Address     5c5a.c7d1.8a00
             Cost        19
             Port        25 (GigabitEthernet0/1)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0026.0b5e.4300
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  300 sec

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi0/1               Root FWD 19        128.25   P2p
Gi0/2               Altn BLK 19        128.26   P2p
```

And SW2:

```
SW2-STOREROOM# show spanning-tree vlan 10 | begin Interface
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Fa0/23              Desg FWD 19        128.23   P2p
Gi0/1               Root FWD 4         128.25   P2p
```

The line `protocol rstp` confirms Rapid PVST+. The 1 Gbit/s link forwards; the safety cable is held in reserve, just as the technician wanted.

**The reasoning in brief:** choose the root with the priority, then redo the L30 calculations to predict what you will see in the outputs.

> **Common mistake · The root of just one VLAN.** `spanning-tree vlan 10 root primary` makes SW1 the root **of VLAN 10 only**. In VLAN 20 the root is still SW3, and the storeroom's traffic still takes the long way around through the workshop floor. With PVST+ every VLAN has its own tree: list all the VLANs, or use a range.

> **In the real world · Two roots to share the load.** Larger networks take advantage of having one tree per VLAN: one switch is the primary root for the even VLANs and the secondary for the odd ones, and the other switch does the opposite. This way each redundant link works for half of the VLANs instead of standing idle. At the garage, with only one fast link, there is no need for it.

<a id="cg-l31-01"></a>
**Guided case · CG-L31-01** · if SW1 fails

One night SW1 goes down. Fill in the blanks for VLAN 10.

1. SW2 (priority **____**) and SW3 (priority **____**) are left. The new root is **____**.
2. SW3 no longer receives BPDUs on `Gi0/1`. Its alternate port `Gi0/2` becomes the **____** port and moves to **____** right away, without timers.
3. SW3's cost to the new root is **____**.
4. When SW1 comes back up with priority 24586, what happens? **____**

<details>
<summary>Feedback</summary>

1. SW2 **28682**, SW3 **32778**. New root: **SW2**. This is what the secondary is for: if the primary is missing, the root becomes a switch that you chose, not SW3 by accident.
2. The **root** port; it moves to **forwarding** right away.
3. **19**: a single hop, `Gi0/2` on SW3 at 100 Mbit/s.
4. SW1 has the lowest bridge ID again and **becomes the root again**: the tree goes back to the one in ES-L31-01, within moments, thanks to proposal and agreement.

</details>

> **Break.** If you need one, stop here. When you start again, answer these: which priority does `root secondary` set? What is written in the configuration after `root primary`?

---

<a id="l31_5"></a>
## 31.5 PortFast: edge ports

A port toward a PC, a printer, or a phone cannot create a loop: on the other end there is a single device, and it does not forward other devices' frames. Making it wait is just a nuisance, and sometimes it causes a fault: a PC that starts up and asks for its address with DHCP (L43) before the port forwards may get no reply.

**PortFast** declares a port to be an **edge port**: it moves to *forwarding* as soon as it comes up. You configure it on the individual access port:

```
SW1-OFFICE(config)# interface fastEthernet0/1
SW1-OFFICE(config-if)# switchport mode access
SW1-OFFICE(config-if)# switchport access vlan 10
SW1-OFFICE(config-if)# spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single
 host. Connecting hubs, concentrators, switches, bridges, etc... to this
 interface  when portfast is enabled, can cause temporary bridging loops.
 Use with CAUTION
…
```

This is exactly what the warning says: PortFast on a port toward another switch is a risk. In the outputs, the port appears with the type **`P2p Edge`**:

```
SW1-OFFICE# show spanning-tree vlan 10 | include Fa0/1
Fa0/1               Desg FWD 19        128.1    P2p Edge
```

Other ways to write it:

- `spanning-tree portfast default`, in global configuration: PortFast on **all the access ports** of the switch. Convenient, but remember that it also applies to the ports you will configure in the future.
- `spanning-tree portfast trunk`, on a trunk port: for the rare cases where the other end is a **host** with several VLANs, for example a virtualization server (L29, L60). Never toward a switch.
- On many recent versions of IOS and IOS XE, you can also write the command as `spanning-tree portfast edge` (and `spanning-tree portfast edge default`); the meaning is the same. The 2960 in Packet Tracer uses the form without `edge`.

**What if someone connects a switch to an edge port?** In RSTP, an edge port that receives a BPDU **loses** its edge status and becomes a normal port again: STP treats it as a link between switches. This is a form of protection, but it still lets a switch that nobody planned for into the network. That is why PortFast should always go together with BPDU Guard.

<a id="q-l31-03"></a>
**Stop and try · Q-L31-03** · *multiple choice (more than one correct answer)*

On which ports of SW2-STOREROOM does PortFast make sense? Select all the correct answers.

- **A.** The label printer's access port, VLAN 20.
- **B.** `Gi0/1`, the trunk to SW1.
- **C.** The access port of a storeroom PC.
- **D.** `Fa0/23`, the trunk to SW3.
- **E.** The port of an IP phone with the PC connected behind it (data and voice VLANs, L29).

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct: a single end device.
- **B.** It leads to a switch: PortFast would risk a temporary loop.
- **C.** Correct.
- **D.** Same as B.
- **E.** Correct: the phone with the PC behind it does not forward BPDUs or create loops; it is an access port with a voice VLAN, and PortFast is recommended.

</details>

---

<a id="l31_6"></a>
## 31.6 BPDU Guard and the err-disabled port

**BPDU Guard** is a very simple rule: “a BPDU must **never** arrive on this port; if one does, **shut the port down**”. The switch puts the port in a special state, **err-disabled** (disabled because of an error): the port is down as if you had typed `shutdown`, but it was the switch that shut it down, and it records this in the log.

You enable it on an individual port, or globally for all the ports with PortFast:

```
SW1-OFFICE(config-if)# spanning-tree bpduguard enable
```

```
SW1-OFFICE(config)# spanning-tree portfast bpduguard default
```

Here is the answer to **P-L31-01**: it is **B**. The assistant's used switch, like every managed switch with STP running, sent BPDUs to the port; the clinic's `Fa0/5` had BPDU Guard, and it shut down at the first message. The cable (**A**) was fine: if a BPDU arrived, and the log says it did, the cable was working. The light went off afterward, because the switch closed the port. The small switch did not become the root (**C**): BPDU Guard shuts the port down **before** any BPDU is taken into account, whatever it contains. And DHCP (**D**) has nothing to do with it: the port shut down before the PC even asked for an address.

<a id="es-l31-02"></a>
**Worked example · ES-L31-02** · getting reception back online

**1. Find the err-disabled ports.**

```
Clinic# show interfaces status err-disabled

Port      Name               Status       Reason               Err-disabled Vlans
Fa0/5     RECEPTION          err-disabled bpduguard
```

The reason is right there: `bpduguard`. The first line of `show interfaces fastEthernet0/5` shows the state too: `FastEthernet0/5 is down, line protocol is down (err-disabled)`.

**2. Remove the cause.** The small switch must be disconnected. If reception really needs two outlets, the solution is an extra outlet, or a switch installed and configured by the company, not a device brought from home.

**3. Bring the port back up.** An err-disabled port does **not** come back up on its own (except with the automatic feature described below). You shut it down and bring it back up by hand:

```
Clinic(config)# interface fastEthernet0/5
Clinic(config-if)# shutdown
Clinic(config-if)# no shutdown
```

If the cause is still there, the port goes back to err-disabled at the first BPDU: that is the sign that you have not finished step 2.

**The reasoning in brief:** read the reason, remove the cause, then `shutdown` and `no shutdown`.

**Automatic recovery.** You can ask the switch to bring back up, by itself, the ports that were shut down for a certain reason, after an interval:

```
Clinic(config)# errdisable recovery cause bpduguard
Clinic(config)# errdisable recovery interval 300
```

With these commands, the switch tries again 300 seconds after the shutdown (this is the default value of the interval). If the cause is still there, the port shuts down again. This is convenient in networks with many ports, but it hides the problem: someone still has to read the log. `show errdisable recovery` shows which causes are enabled and how much time is left. Packet Tracer does not have these commands: there, recovery is manual only.

> **In the real world · BPDU Filter.** There is also a feature called *BPDU Filter*. Configured on an individual port, it does not shut the port down: it **ignores** incoming BPDUs and sends none. Enabled globally, it applies to the ports with PortFast and is more cautious: if a BPDU arrives, the filter turns itself off on that port and STP goes back to work. Used badly, especially on an individual port, it blinds STP exactly where it needs to see, and one wrong cable creates a loop. It is not among the objectives of the v2.0 exam; if you come across it, always ask yourself why it is there.

<a id="q-l31-04"></a>
**Stop and try · Q-L31-04** · *single choice*

You have disconnected the unauthorized switch. What do you do to get the err-disabled port working again right away?

- **A.** Nothing: now that no BPDUs are arriving, it comes back up on its own.
- **B.** `no spanning-tree bpduguard enable` on the port.
- **C.** `shutdown` and then `no shutdown` on the port.
- **D.** You restart the switch with `reload`.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Without `errdisable recovery` the port stays down; and even with automatic recovery you would have to wait for the interval.
- **B.** You would remove the protection without bringing the port back up: the error state remains.
- **C.** Correct: this is the normal way out of err-disabled, once the cause is gone.
- **D.** It would work, but you would stop the clinic's whole network for one port.

</details>

---

<a id="l31_7"></a>
## 31.7 Root guard and loop guard

BPDU Guard protects the ports toward end devices. The other two guards protect the ports **between switches**, where BPDUs must arrive, but only of a certain kind.

**Root guard: “the root cannot come from here”.** You put it on a **designated** port toward a switch that must never become the root or be on the path to the root. If a **better** BPDU arrives on that port (one that announces a root with a lower bridge ID than the current one), the switch does not accept it: it puts the port in a blocked state called **root-inconsistent**. When the better BPDUs stop arriving, the port goes back to working **on its own**. There is no err-disabled here.

On the test bench, SW3 is an access switch: it must never become the root. In its network designs, Cisco puts root guard in exactly this place: on the central switches, on the ports that go **down** to the access switches. Here the central switches are SW1 and SW2, and there are **two** ports: `Fa0/23` on SW1 and `Fa0/23` on SW2. If you protect only SW1, the rogue BPDU enters SW2, SW2 passes the information on to SW1 over the `Gi0/1` link, and SW1 accepts it from there.

```
SW1-OFFICE(config)# interface fastEthernet0/23
SW1-OFFICE(config-if)# spanning-tree guard root
```

On `SW2-STOREROOM` the command is the same, on its own `Fa0/23`; but on that port the guard has a **price**, and in a moment you will decide **when** to add it.

First let's see what it does, with the guard on both ports. If one day someone lowered SW3's priority to 0 by mistake, SW1 would see this:

```
%SPANTREE-2-ROOTGUARD_BLOCK: Root guard blocking port FastEthernet0/23 on VLAN0010.

SW1-OFFICE# show spanning-tree vlan 10 | include Fa0/23
Fa0/23              Desg BKN*19        128.23   P2p *ROOT_Inc

SW1-OFFICE# show spanning-tree inconsistentports
Name                 Interface                Inconsistency
-------------------- ------------------------ ------------------
VLAN0010             FastEthernet0/23         Root Inconsistent

Number of inconsistent ports (segments) in the system : 1
```

`BKN*` stands for *broken*: the port is blocked because of an inconsistency, not because of a normal STP choice. SW1 stays the root, SW2 blocks its `Fa0/23` too, and the tree for the office and the storeroom does not change. The one that pays the price is SW3, which believes it is the root and is cut off for as long as the mistake remains: better to have the workshop floor isolated for a few minutes than the whole network reorganized around the wrong switch.

**The price on SW2.** A port with root guard can only act as a designated port: **it can never become a root port**. For SW1 this is not a problem: it is the root, and it has no root ports. For SW2 it is. Follow what happens if the SW1–SW2 link breaks:

1. SW2 loses its root port, `Gi0/1`. The only path left to SW1 goes through SW3.
2. SW1's BPDUs, which are perfectly **legitimate**, reach SW2 from SW3, on `Fa0/23`.
3. SW2, left without a root, believes that it is the root itself: so SW1's BPDUs are “better”, and they arrive on a port with the guard. The guard cannot tell a broken cable from a rogue switch, and it blocks `Fa0/23`.
4. SW2 and the whole storeroom stay isolated until the SW1–SW2 link comes back.

Without the guard, in step 3 `Fa0/23` would become the root port and the storeroom would keep working, more slowly, through the workshop floor. So, for that failure, the guard **cancels** the redundancy of the triangle. (SW3 loses nothing: if one of **its own** two cables breaks, the other takes over as before.)

How do you decide? You compare the two risks. With a **single** cable between SW1 and SW2, a broken cable is more likely than a wrong priority on a switch that you configure yourself: the guard on SW2 would do more harm than it prevents. With two cables combined into a single link, **both** would have to break: in that case the guard is worth it. So today you will try it on a copy of the lab (A-L31-02), and at the garage you will add it in **L32**, after doubling the SW1–SW2 link.

**Loop guard: “if the BPDUs disappear, do not forward”.** Think of `Gi0/2` on SW3, the alternate port. It stays blocked because it **receives** SW2's BPDUs. Now imagine a strange failure: the cable, or a fiber transceiver, works in one direction only (a *unidirectional link*). SW3's frames reach SW2, but SW2's BPDUs no longer reach SW3. After 6 seconds SW3 concludes that there is no longer a switch on the other end and makes `Gi0/2` a designated port. Nobody answers its proposal, so it falls back on the timers: after about half a minute it starts to **forward**, and the loop can close. (Some switches notice this failure by themselves and block the port, but it is better not to count on it.)

With **loop guard**, a root or alternate port that stops receiving BPDUs does not move to forwarding: it goes into **loop-inconsistent** and stays blocked until the BPDUs come back.

```
SW3-GARAGE(config)# interface range gigabitEthernet0/1 - 2
SW3-GARAGE(config-if-range)# spanning-tree guard loop
```

Or, for all the point-to-point ports of the switch: `spanning-tree loopguard default`. When loop guard steps in, you see `%SPANTREE-2-LOOPGUARD_BLOCK: Loop guard blocking port GigabitEthernet0/2 on VLAN0010.`, and `*LOOP_Inc` in the port table.

Root guard and loop guard do **not** go together on the same port: the first goes where the switch is designated, the second where it is not.

<a id="t-l31-03"></a>
**Table 31.3 · T-L31-03** · PortFast and the three guards

| Feature | Where | What it does | State when it steps in | How the port returns to normal |
| --- | --- | --- | --- | --- |
| **PortFast** | access ports toward end devices | immediate forwarding (edge) | — (loses its edge status if it receives a BPDU) | — |
| **BPDU Guard** | ports with PortFast | shuts the port down if a BPDU arrives | **err-disabled** | by hand (`shutdown`/`no shutdown`) or with `errdisable recovery` |
| **Root guard** | designated ports behind which the root must never be found, **even** if a cable breaks | rejects better BPDUs | **root-inconsistent** | on its own, when the better BPDUs stop |
| **Loop guard** | root and alternate ports between switches | prevents forwarding if the BPDUs disappear | **loop-inconsistent** | on its own, when the BPDUs come back |

<a id="f-l31-02"></a>
**Figure 31.2**

![Map of the STP protections on the test bench. The ports toward the PCs and the label printer have PortFast and BPDU Guard. The ports of SW1 and SW2 toward the access switch SW3 have root guard; the one on SW2 is also its backup path to the root, so the guard is added only after the link to SW1 has been doubled. The two ports of SW3 toward SW1 and SW2 have loop guard.](../figure/L31/F-L31-02.svg)

Where each protection goes on the test bench: PortFast and BPDU Guard toward end devices, root guard on the ports toward the access switch (on SW2 only after L32), loop guard on the ports that receive BPDUs.

> **Common mistake · Looking only at the healthy network.** Today `Fa0/23` on SW2 is designated, and root guard looks harmless. But roles change after a failure. Before you type `spanning-tree guard root`, ask yourself: “if a cable breaks, can the root end up **legitimately** behind this port?” If not, add it. If so, on that day the guard will isolate someone: either make that failure very unlikely, or leave the guard out.

> **On the exam · Four terms not to mix up.** *err-disabled* belongs only to BPDU Guard (among these features) and needs someone to act; *root-inconsistent* and *loop-inconsistent* clear on their own. PortFast does not protect anything: it speeds things up.

<a id="q-l31-05"></a>
**Stop and try · Q-L31-05** · *matching*

Match each problem with the feature that prevents it.

| Problem | Feature |
| --- | --- |
| 1. A PC waits 30 s before it has network access | a. root guard |
| 2. Someone connects a switch to a PC's outlet | b. loop guard |
| 3. An access switch with priority 0 steals the root role | c. PortFast |
| 4. A unidirectional link makes an alternate port forward | d. BPDU Guard |

<details>
<summary>Feedback</summary>

**1–c, 2–d, 3–a, 4–b.**

</details>

---

<a id="l31_8"></a>
## 31.8 Rapid PVST+ in the lab

<a id="a-l31-01"></a>
**Activity · A-L31-01** · root, PortFast, and BPDU Guard on the test bench

Open `L30_triangolo.pkt`.

1. **Mode.** On all three switches: `spanning-tree mode rapid-pvst`. Check with `show spanning-tree summary`.
2. **Root.** On SW1 `spanning-tree vlan 1-1005 root primary`; on SW2 `spanning-tree vlan 1-1005 root secondary`. In the lab this range is enough, although it is shorter than the one in 31.4: all your VLANs have a number below 1005. If your version of Packet Tracer rejects it, list the VLANs: `spanning-tree vlan 1,10,20,30,40,50,60,99,999 root primary` (and the same list with `root secondary` on SW2).
3. **Check.** `show spanning-tree vlan 10` on the three switches. First predict on paper, with the L30 rules, which port will be `Altn BLK`; then check. Also read `show running-config | include spanning-tree` on SW1.
4. **A PC.** `PC-OFF2` is on `Fa0/2` of SW1, an access port in VLAN 10. Add `spanning-tree portfast` and `spanning-tree bpduguard enable` to the port. Unplug the PC's cable and plug it back in: does the light turn green almost immediately?
5. **The intruder.** Unplug the PC and connect a fourth 2960 switch (`SW-TEST`, with no configuration) to `Fa0/2`. Watch SW1's console.
6. **Recovery.** `show interfaces status` and `show interfaces fastEthernet0/2`: what state is the port in? Remove `SW-TEST`, reconnect the PC, then `shutdown` and `no shutdown` on `Fa0/2`.
7. **Save** as `L31_rapid.pkt`.

<details>
<summary>What to expect</summary>

1. `Switch is in rapid-pvst mode`.
2. No message, but the configuration shows it: `spanning-tree vlan 1-1005 priority 24576` on SW1 and `28672` on SW2.
3. `protocol rstp` on all three. SW1 has `This bridge is the root`; the blocked port is `Gi0/2` on SW3, whatever the MAC addresses in your file are, because now the priorities decide. If SW1 is not the root in some VLAN, that VLAN was not in the list.
4. The light turns green in an instant, not after 30 s: this is the proof that PortFast is working. In `show spanning-tree vlan 10` a real device shows `P2p Edge`; Packet Tracer may show only `P2p`.
5. A few seconds later, the messages `%SPANTREE-2-BLOCK_BPDUGUARD` and `%PM-4-ERR_DISABLE`; the light of `Fa0/2` goes off (red in Packet Tracer).
6. The port shows as `err-disabled`. Packet Tracer does not have `show interfaces status err-disabled`, so you read the reason, `bpduguard`, in the messages from step 5; on a real device you also find it in the *Reason* column from 31.6. After `no shutdown`, with the PC connected, the port comes back up.

</details>

<a id="a-l31-02"></a>
**Activity · A-L31-02** · variation without instructions: the rogue root and root guard

On a copy of the file (`L31_guardie.pkt`), put root guard on the ports of SW1 and SW2 toward SW3. Then simulate a colleague's mistake by lowering SW3's priority for VLAN 10 to 0. What happens to the root of VLAN 10? What does SW1 show for the port? What happens when you put SW3's priority right again (`no spanning-tree vlan 10 priority 0`)? Then, with the guards still active, unplug the SW1–SW2 cable: can a PC on SW2 in VLAN 10 (add one if there isn't one) reach `PC-OFF2`? Remove the guard on SW2 only (`no spanning-tree guard root`) and try again. Finally, reconnect the cable, repeat the priority mistake **without** any root guard, and compare.

<details>
<summary>What to expect</summary>

With root guard: SW1 stays the root of VLAN 10 for itself and for SW2; `Fa0/23` on SW1 and on SW2 both move to `BKN*` with `*ROOT_Inc` (and the `ROOTGUARD_BLOCK` message). SW3 believes it is the root and is isolated in VLAN 10. Once the mistake is fixed, the ports return to normal on their own after a few seconds, without `shutdown`. In Packet Tracer the abbreviation and the message may be slightly different: what matters is that the port no longer forwards and that SW1 stays the root. For as long as the mistake lasts, `show spanning-tree inconsistentports` lists the ports stopped by the guard: the 2960 in Packet Tracer has this command; the 3560 and the 3650 do not, and there the port table is enough. If a port does not unblock on its own, shut it down and bring it back up. If you had put the guard only on SW1, SW3 would have become the root anyway: the rogue BPDU would have reached SW1 through SW2.

With the SW1–SW2 cable unplugged and the guards active, `Fa0/23` on SW2 goes to `*ROOT_Inc` even though nobody made any mistake, and the ping fails: this is the price described in 31.7. Once the guard on SW2 is removed, `Fa0/23` becomes the root port with cost 38 and the ping succeeds, going through SW3.

Without any root guard, with priority 0: SW3 becomes the root of VLAN 10, and the tree goes back to the wrong one from L30.

</details>

<a id="ct-l31-01"></a>
**Your turn · CT-L31-01** · the protections on SW2-STOREROOM

For each port of SW2, decide which of PortFast, BPDU Guard, root guard, and loop guard to configure, and give the reason in one line.

1. `Fa0/1`–`Fa0/3`: label printer, storeroom PC, phone with the PC behind it (access, VLAN 20).
2. `Gi0/1`: trunk to SW1, root port.
3. `Fa0/23`: trunk to SW3, designated.

<details>
<summary>Solution</summary>

1. **PortFast and BPDU Guard**: end devices; no BPDU should ever arrive. Root guard and loop guard are not needed on edge ports.
2. **Loop guard** (optional but sensible): it is a root port; if SW1's BPDUs disappeared because of a unidirectional failure, it must not turn into a designated port. **No root guard**: this is exactly where the root's BPDUs have to come from.
3. **Root guard, but not today.** Without it, a rogue BPDU from SW3 enters here and reaches SW1 through SW2: the guard on SW1 alone is not enough. But this port is also SW2's backup path to SW1: with a single cable between the two switches, a break in that cable would isolate the storeroom (31.7). So first you double the SW1–SW2 link (L32), then you add the guard. What counts is naming **both** risks and giving a reason for your choice: “I am not adding it, because we are the only ones who configure SW3” is also an answer you can defend. No PortFast; loop guard is not needed, because on that port SW2 is designated and sends BPDUs rather than waiting for them.

A good answer always asks: “can BPDUs arrive on this port? Can they come from the root, even after a failure?”

</details>

---

<a id="l31_9"></a>
## 31.9 Explain it in your own words

<a id="e-l31-01"></a>
**Explain it in your own words · E-L31-01** · *open answer*

Write the message, 5–7 lines long, that the company's technician sends to the assistant at the Mancini clinic: what happened on Monday, why the switch shut the outlet down “on purpose”, and what to do next time. No acronyms without an explanation.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the outlet is reserved for **a single device** and that the switch notices when there is another switch on the other end;
- explains that the shutdown is a **protection** against loops and unknown devices, not a fault;
- says what to do: do not connect your own devices, ask the company for an outlet or a switch; the port was brought back up by hand.

**Example:** “Good morning. The reception outlet turned itself off because the clinic's switch recognized another switch on the other end: the one you brought from home. The outlets are meant for a single computer or printer, and when they find a device that ‘talks like a switch’ they turn off for safety: one wrong connection could bring down the network of the whole clinic. It is not a fault. I have turned the outlet back on; if you need more outlets, tell us and we will install a properly configured device. Thank you!”

</details>

---

<a id="l31_r2"></a>
## Summary

- **Rapid PVST+** = RSTP (802.1w) per VLAN. The calculations are the same as in STP: bridge ID, root, costs, root ports, designated ports. You turn it on with `spanning-tree mode rapid-pvst`.
- **Roles:** root, designated, **alternate** (backup path to the root), **backup** (second port on the same link, rare), disabled. **States:** *discarding*, *learning*, *forwarding* (in the outputs `BLK`, `LRN`, `FWD`). **Types:** `P2p`, `Shr`, `Edge`.
- **It is fast because:** the alternate port becomes the root port at once; **proposal/agreement** with synchronization on point-to-point links; BPDUs from every switch, neighbor lost after 3 hellos (6 s); edge ports forward immediately.
- **Root:** `spanning-tree vlan X root primary` (24576, or 4096 below the current root), `root secondary` (28672), or `priority` in multiples of 4096. The configuration keeps `priority`. One root per VLAN.
- **PortFast** (`spanning-tree portfast`): access ports, immediate forwarding, type `P2p Edge`. **BPDU Guard** (`spanning-tree bpduguard enable`): incoming BPDU → **err-disabled**; you recover with `shutdown`/`no shutdown` or with `errdisable recovery`.
- **Root guard** (`spanning-tree guard root`): designated ports behind which the root must never be found, **even if a cable breaks** → *root-inconsistent*, automatic recovery. A port with root guard cannot become a root port. **Loop guard** (`spanning-tree guard loop`): root/alternate ports → *loop-inconsistent* if the BPDUs disappear.

---

<a id="l31_v"></a>
## 31.10 Lesson quiz

Twelve questions; the last four review L30, L27, and L28. Write down how sure you are, then check your answers in section 31.11.

<a id="v-l31-01"></a>
### V-L31-01 · single choice

Which RSTP role describes a port that already has a different path to the root, ready to replace the root port?

- **A.** Designated
- **B.** Backup
- **C.** Alternate
- **D.** Edge

<a id="v-l31-02"></a>
### V-L31-02 · matching

Match each original STP state with its RSTP state.

| Old STP | RSTP |
| --- | --- |
| 1. *blocking* | a. *forwarding* |
| 2. *listening* | b. *learning* |
| 3. *learning* | c. *discarding* |
| 4. *forwarding* | |

<a id="v-l31-03"></a>
### V-L31-03 · calculation

In VLAN 20 the current root has a configured priority of 8192. On another switch you type `spanning-tree vlan 20 root primary`. Which priority does it set? Which number will you see as the bridge ID priority in `show spanning-tree vlan 20`?

<a id="v-l31-04"></a>
### V-L31-04 · find the mistake

A colleague wants to make SW2 the root of VLAN 30 and types:

```
SW2-STOREROOM(config)# spanning-tree vlan 30 priority 20000
```

What does IOS answer? Correct the command with a value that makes SW2 the root, knowing that SW1 has 24576.

<a id="v-l31-05"></a>
### V-L31-05 · read an output

*Fictional case.* From a company's switch:

```
SW-OFFICES# show interfaces status err-disabled

Port      Name               Status       Reason               Err-disabled Vlans
Fa0/12    MEETING-ROOM       err-disabled bpduguard
```

What most likely happened to `Fa0/12`? Which two steps do you take to get it working again?

<a id="v-l31-06"></a>
### V-L31-06 · true or false, with reasons

“A port in the root-inconsistent state must be brought back up by hand with `shutdown` and `no shutdown`.”

<a id="v-l31-07"></a>
### V-L31-07 · single choice

Where does loop guard make sense?

- **A.** On access ports with PortFast.
- **B.** Only on half-duplex ports.
- **C.** On all the ports of the root.
- **D.** On root and alternate ports between switches.

<a id="v-l31-08"></a>
### V-L31-08 · scenario

On the test bench, with SW1 as the root and SW2 as the secondary, and **without** the guards from 31.7, the SW1–SW2 cable is unplugged. Which switch is the root now? Which port does SW2 use to reach it, and at what cost? What happens to `Gi0/2` on SW3?

<a id="v-l31-09"></a>
### V-L31-09 · review L30 · single choice

Two switches have equal priorities. Which one becomes the root?

- **A.** The one with more ports.
- **B.** The one with the lowest MAC address.
- **C.** The one that was turned on first.
- **D.** The one with the highest MAC address.

<a id="v-l31-10"></a>
### V-L31-10 · review L30 · calculation

With short path costs, a switch has two paths to the root: the first leaves through a 1 Gbit/s port and then through two more 1 Gbit/s ports, on the next switches; the second leaves through a 100 Mbit/s port connected directly to the root. Which one wins, and what are the costs?

<a id="v-l31-11"></a>
### V-L31-11 · review L27 · single choice

Which pair of commands makes `Fa0/1` an access port in VLAN 10?

- **A.** `switchport mode access` and `switchport access vlan 10`
- **B.** `switchport mode trunk` and `switchport trunk native vlan 10`
- **C.** `vlan 10` and `name OFFICE`
- **D.** `switchport mode access` and `spanning-tree vlan 10`

<a id="v-l31-12"></a>
### V-L31-12 · review L28 · scenario

Why should PortFast not be configured on the trunks between SW1, SW2, and SW3? And in which special case can a trunk have `spanning-tree portfast trunk`?

---

<a id="l31_s"></a>
## 31.11 Explained solutions

<a id="s-v-l31-01"></a>
### Solution V-L31-01

**Correct answer: C.**

- **A.** The designated port forwards onto a link; it is not on standby.
- **B.** The backup port stands by for **its own** designated port on the same link, not for the root port.
- **C.** Correct.
- **D.** Edge is the type of a port toward an end device, not a role.

Reread [31.2](#l31_2).

<a id="s-v-l31-02"></a>
### Solution V-L31-02

**1–c, 2–c, 3–b, 4–a.** *Blocking* and *listening* are merged into *discarding* (together with *disabled*). Reread [31.2](#l31_2).

<a id="s-v-l31-03"></a>
### Solution V-L31-03

The root has 8192, less than 24576: the macro sets **4096 less**, that is, **4096**. In `show spanning-tree vlan 20` you will see **4116** (4096 + 20). Reread [31.4](#l31_4).

<a id="s-v-l31-04"></a>
### Solution V-L31-04

IOS rejects the command: the priority goes in steps of 4096, and 20000 is not a multiple of 4096. To beat SW1 (24576) you need a lower value that is also allowed: **`spanning-tree vlan 30 priority 20480`** (or less: 16384, 12288…). Alternatively, `spanning-tree vlan 30 root primary` would do the calculation by itself and would set exactly 20480. Reread [31.4](#l31_4).

<a id="s-v-l31-05"></a>
### Solution V-L31-05

A **BPDU** arrived on `Fa0/12`, a port with BPDU Guard: someone connected a switch to the outlet in the meeting room (or a cable created a loop with another outlet). Steps: **1.** find and remove the cause; **2.** `shutdown` and `no shutdown` on the port (or wait for `errdisable recovery`, if it is configured). Reread [31.6](#l31_6).

<a id="s-v-l31-06"></a>
### Solution V-L31-06

**False.** Root-inconsistent is the state used by **root guard**: the port goes back to working **on its own** when the better BPDUs stop arriving. Manual action is needed for BPDU Guard's **err-disabled**. Reread [31.7](#l31_7).

<a id="s-v-l31-07"></a>
### Solution V-L31-07

**Correct answer: D.**

- **A.** BPDUs should not arrive on edge ports: there you need BPDU Guard.
- **B.** It is the other way around: loop guard is designed for point-to-point links, that is, full duplex.
- **C.** The root's ports are all designated: they send BPDUs, they do not wait for them.
- **D.** Correct: these are the ports that **receive** BPDUs and must not start forwarding if the BPDUs disappear.

Reread [31.7](#l31_7).

<a id="s-v-l31-08"></a>
### Solution V-L31-08

The root **is still SW1**: a cable broke, not the switch. SW2 loses its root port `Gi0/1` and has to reach SW1 through SW3: its `Fa0/23` becomes the **root port**, with cost 19 + 19 = **38**. `Gi0/2` on SW3, which was the alternate port, becomes **designated** toward SW2 and moves to forwarding: the safety cable does its job. With root guard on SW2's `Fa0/23`, instead, that port would go into root-inconsistent and the storeroom would be isolated: this is the price explained in 31.7. Reread [31.3](#l31_3) and [31.7](#l31_7).

<a id="s-v-l31-09"></a>
### Solution V-L31-09

**Correct answer: B.**

- **A.** The number of ports is not part of the bridge ID.
- **B.** Correct: when the priorities are equal, the lowest MAC address decides.
- **C.** The order in which they are turned on does not matter: a switch that arrives later with a better BID takes over.
- **D.** The lowest wins, not the highest.

Reread [30.4 in L30](L30_stp.md#l30_4).

<a id="s-v-l31-10"></a>
### Solution V-L31-10

First path: 4 + 4 + 4 = **12**. Second: **19**. The **first** one wins, even though it goes through more switches: what counts is the sum of the costs, not the number of hops. Reread [30.5 in L30](L30_stp.md#l30_5).

<a id="s-v-l31-11"></a>
### Solution V-L31-11

**Correct answer: A.**

- **A.** Correct.
- **B.** These are trunk commands; the native VLAN does not assign an access port.
- **C.** They create and name the VLAN, but they do not assign any port to it.
- **D.** The first one is right; `spanning-tree vlan 10` is about STP, not about assigning the port.

Reread [27.4 in L27](L27_vlan.md#l27_4).

<a id="s-v-l31-12"></a>
### Solution V-L31-12

Because there is a **switch** on the other end: a port that forwards immediately could close a loop before STP notices. You use `spanning-tree portfast trunk` only when the trunk leads to a **host** with several VLANs, for example a virtualization server (L29), which does not forward frames between its ports as a switch does. Reread [28.2 in L28](L28_trunk.md#l28_2) and [31.5](#l31_5).

---

<a id="l31_k"></a>
## 31.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L31-01 | Command to turn on Rapid PVST+? | `spanning-tree mode rapid-pvst` |
| K-L31-02 | Port roles in RSTP? | Root, designated, alternate, backup (plus disabled) |
| K-L31-03 | RSTP states? | Discarding, learning, forwarding |
| K-L31-04 | Which priorities do root primary and root secondary set? | Primary 24576 (or 4096 below the current root); secondary 28672 |
| K-L31-05 | What is proposal/agreement? | The exchange that lets a designated port move to forwarding right away on a point-to-point link, after its neighbor has synchronized |
| K-L31-06 | What does PortFast do, and how does it appear? | Immediate forwarding on ports toward end devices; type `P2p Edge` |
| K-L31-07 | What does BPDU Guard do? | It puts a port that receives a BPDU into err-disabled |
| K-L31-08 | How do you bring an err-disabled port back up? | Once the cause is removed, `shutdown` and `no shutdown` (or `errdisable recovery`) |
| K-L31-09 | Root guard: where, and with what effect? | Designated ports behind which the root must never be found, even if a cable breaks; root-inconsistent, automatic recovery |
| K-L31-10 | Loop guard: where, and with what effect? | Root and alternate ports; loop-inconsistent if the BPDUs disappear |

---

<a id="l31_f"></a>
## Lesson sources

- IEEE Std 802.1w-2001 (RSTP), now in IEEE Std 802.1Q-2022, clause 13: roles, states, proposal/agreement.
- Cisco, *Layer 2 Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* and *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)*: Rapid PVST+, `root primary`/`secondary`, PortFast, BPDU Guard, root guard, loop guard; *Recover Errdisable Port State on Cisco IOS Platforms* (document 69980): `errdisable recovery`.
- Cisco, system messages `SPANTREE-2-BLOCK_BPDUGUARD`, `PM-4-ERR_DISABLE`, `SPANTREE-2-ROOTGUARD_BLOCK`, `SPANTREE-2-LOOPGUARD_BLOCK`.
- Cisco, *Enhance STP with Root Guard* (document 10588): root guard on all the ports where the root must not appear. Cisco, *Understand STP Loop Guard and UDLD Features* (document 218321): root and alternate ports, incompatibility with root guard.
- Cisco, [*Unified Communications SRND Based on Cisco Unified Communications Manager 5.x*](https://www.cisco.com/en/US/docs/voice_ip_comm/cucm/srnd/5x/50nstrct.html), chapter on the network infrastructure: PortFast on all access ports; phones, PCs, and servers connected there do not forward BPDUs.
- Cisco Press, *CCNP and CCIE Enterprise Core ENCOR 350-401 Official Cert Guide*, [*Advanced STP Tuning*](https://www.ciscopress.com/articles/article.asp?p=2995351&seqNum=3): `P2p Edge` and `*LOOP_Inc` in the outputs.
- Cisco Live EMEA 2023, BRKENS-2031, *Enterprise Campus Design: Multilayer Architectures and Design Principles*: root guard on the ports toward the access switches, loop guard on the uplink ports.
- Cisco Networking Academy, Packet Tracer online help, [list of 2960 commands](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html) (`spanning-tree guard`, `show spanning-tree inconsistentports`; no `errdisable` entry) and [Layer 2 model](https://tutorials.ptnetacad.net/help/default/model_layer2.htm) (effect of root guard) (version 9.2, accessed December 22, 2026).
- Cisco Networking Academy, Packet Tracer activity [12.5.13, *Troubleshoot Enterprise Networks*](https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/12.5.13%20Packet%20Tracer%20-%20Troubleshoot%20Enterprise%20Networks.docx): `spanning-tree vlan 1-1005 root primary`. Student copy hosted by Radford University, accessed December 22, 2026.
- Cisco, official exam topics for 200-301 v2.0: objective 2.5.a–d.

The Mancini Veterinary Clinic is a fictional case. The outputs are reconstructed in the format of a 2960 with IOS 15 and shortened. Still to be checked: the default STP mode on the garage's IOS XE switches, the `portfast edge` syntax on the different versions and, in Packet Tracer, the exact text of the root guard output and the port's automatic return to normal.

---

[← Lesson 30 · Why we need STP and the root bridge](L30_stp.md) · [Contents](../README.md#contents) · [Lesson 32 · EtherChannel and LACP →](L32_etherchannel.md)
