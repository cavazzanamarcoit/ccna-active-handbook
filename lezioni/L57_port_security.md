<a id="l57"></a>
# Lesson 57 · Port security and storm control

*Part VIII · Defending the network*

| | |
| --- | --- |
| **Time** | About an hour and three quarters, lab included. The natural break is after section 57.5. |
| **You need** | A notebook, and Packet Tracer for the lab in 57.8. |
| **Before this lesson** | [L27 VLANs and access ports](L27_vlan.md#l27_4) (access ports) and [L12 How a switch learns and forwards](L12_switch.md#l12_2) (the MAC address table). It helps if you have already seen the err-disabled state in [31.6](L31_rapid_pvst.md#l31_6). |
| **CCNA v2.0 exam** | 4.7.c: configure storm control. 4.7.e: configure port security. (Here you also learn to verify them.) |

**By the end of this lesson, you will be able to:**

1. explain what **port security** protects: a maximum number of MAC addresses per port;
2. configure it with `maximum`, static addresses, and **sticky**;
3. tell the three **violation modes**, `protect`, `restrict`, and `shutdown`, apart exactly: traffic, counter, log, port status;
4. recognize an **err-disabled** port and bring it back up, by hand or with `errdisable recovery`;
5. read `show port-security interface` and `show port-security address`;
6. configure and verify **storm control** for broadcast traffic, with thresholds and actions.

---

<a id="l57_1"></a>
## 57.1 Today's problem: the switch brought from home

Let's leave the garage for a made-up case. **Sarti & Co.**, an architecture firm, has twelve workstations. Each one has a wall outlet that leads to a port on the switch `SW-STUDIO`, a Catalyst running IOS XE. The firm's network administrator has turned on port security on all the desk ports: **only one** MAC address per port, learned and remembered (*sticky*).

On Monday morning Davide, the newest employee, wants to use his laptop **and** the small printer he has brought from home. There is only one outlet. So he also brings a five-port unmanaged switch from home: wall outlet → home switch → laptop and printer. He unplugs the firm's desktop PC: “I don't need it today anyway.”

A second later, the laptop says “Unidentified network, No Internet access”: the cable to the home switch works, but nothing beyond it answers. The port's LED, in the network cabinet, is **no longer green** (on many Catalyst switches it turns amber). Davide tries plugging the firm's desktop PC back in: nothing there either.

<a id="l57_p"></a>
### Take a guess

<a id="p-l57-01"></a>
**Take a guess · P-L57-01** · *prediction*

Davide's port allows only one MAC address, already learned (the desktop PC's), with the default violation setting. What happens when the laptop's first frame arrives?

- **A.** The laptop is blocked; the desktop PC, once plugged back in, works again.
- **B.** The port shuts down in an error state, and nothing gets through anymore.
- **C.** The switch logs a warning, but lets everything through.
- **D.** The switch forgets the desktop PC's MAC address and learns the laptop's.

<a id="p-l57-02"></a>
**Take a guess · P-L57-02** · *prediction*

The administrator would like a gentler mode: unknown traffic dropped, the port always up for the right device, but a **message in the log** and a **counter** that goes up, so that the problem gets noticed. Which mode is the right choice?

- **A.** `protect`
- **B.** `shutdown`
- **C.** `restrict`
- **D.** None: to get the log message, you have to shut the port down.

The answers will come in sections 57.4 and 57.5.

<a id="l57_r"></a>
### What you need to know already

<a id="r-l57-01"></a>
**Quick check · R-L57-01**

From which field of the frame does a switch learn a MAC address, and what does it write in the table?

<details>
<summary>Feedback</summary>

From the **source MAC address**: it writes the pair MAC → port (and the VLAN). Reread [12.2 in L12](L12_switch.md#l12_2).

</details>

<a id="r-l57-02"></a>
**Quick check · R-L57-02**

Which two commands make port Gi1/0/7 an access port in VLAN 10?

<details>
<summary>Feedback</summary>

In interface configuration mode: `switchport mode access` and `switchport access vlan 10`. Reread [27.4 in L27](L27_vlan.md#l27_4).

</details>

<a id="r-l57-03"></a>
**Quick check · R-L57-03**

What does it mean that a port is **err-disabled**, and what is the simplest way to bring it back up?

<details>
<summary>Feedback</summary>

The switch **shut it down by itself** because it detected a problem (with BPDU Guard, for example, a BPDU on a PortFast port). It stays down until someone brings it back up with `shutdown` and then `no shutdown`, after removing the cause. Reread [31.6 in L31](L31_rapid_pvst.md#l31_6).

</details>

---

<a id="l57_2"></a>
## 57.2 The idea: counting the MAC addresses on a port

A wall outlet is an open door to the network. Anyone who plugs in a cable gets access to that port's VLAN: a guest with a laptop, an unauthorized device, a switch that turns one outlet into many.

**Port security** does one simple thing: for each port, it keeps a list of **secure MAC addresses** and a **maximum number**. If a frame arrives with a source MAC address that is not on the list, and the list is already full, that is a **violation**, and the switch reacts. There is a second case of violation too: a MAC address that is already secure on one port shows up on another port that has port security and is in the same VLAN, even if there is still room there.

There are three ways to get secure addresses.

<a id="t-l57-01"></a>
**Table 57.1 · T-L57-01** · the three types of secure addresses

| Type | How it is created | Where it is kept | After a reboot |
| --- | --- | --- | --- |
| **Static** | you type it: `switchport port-security mac-address 5c26.0a7b.11f0` | in the running-config | it stays, if you saved |
| **Dynamic** | the switch learns the first MAC addresses it sees, up to the maximum | only in memory | **lost**: the switch learns again. On many models the address is also lost when the link goes down |
| **Sticky** | the switch learns the first MAC addresses it sees and **writes them** in the running-config | in the running-config | it stays, **if you saved** the configuration |

Sticky addresses combine the advantages of the first two types: you do not have to type the MAC addresses by hand, but once learned, they stay “stuck” to the port.

> **In the real world · A limit, not a lock.** A MAC address can be changed in software in a few seconds: anyone who knows the desktop PC's MAC address can copy it. Port security stops the most common mistakes and abuses (the home switch, the guest's laptop, the device that was moved), not a skilled attacker. To really authenticate whoever connects, you need **802.1X**, which you saw for Wi-Fi in [51.5](L51_sicurezza_wifi.md#l51_5) and which also exists for wired ports ([L73](L73_sicurezza_avanzata.md#l73)).

<a id="q-l57-01"></a>
**Stop and try · Q-L57-01** · *single choice*

The administrator configures port security with **dynamic** addresses, maximum 1, and saves the configuration. The desktop PC connects and works all day. During the night the power goes out. The next day, Davide is the first to plug in, with his laptop. What happens?

- **A.** A violation: the switch remembers the desktop PC's MAC address.
- **B.** A violation, because dynamic MAC addresses stay in the startup-config.
- **C.** No violation, because port security turns itself off at reboot.
- **D.** No violation: the laptop becomes the secure address.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** Dynamic addresses are kept only in memory: after the reboot they are gone.
- **B.** Dynamic addresses are never written to the configuration; sticky ones are.
- **C.** Port security is in the saved configuration and stays on; it is the learned addresses that disappear. (Without saving, port security would disappear too.)
- **D.** Correct: after the reboot the list is empty, and the first MAC address seen takes the free place. This is why you use sticky, and why you save.

</details>

---

<a id="l57_3"></a>
## 57.3 Configuring port security

Here is Davide's port, `Gi1/0/7`, as the administrator configured it:

```
SW-STUDIO(config)# interface GigabitEthernet1/0/7
SW-STUDIO(config-if)# description Desk-Davide
SW-STUDIO(config-if)# switchport mode access
SW-STUDIO(config-if)# switchport access vlan 10
SW-STUDIO(config-if)# switchport port-security
SW-STUDIO(config-if)# switchport port-security maximum 1
SW-STUDIO(config-if)# switchport port-security mac-address sticky
SW-STUDIO(config-if)# switchport port-security violation shutdown
```

Line by line:

- `switchport mode access`: port security needs an **access** port (or a trunk configured by hand). On a port left in **dynamic** mode, where trunks are negotiated automatically (DTP), IOS rejects the command with a message such as `Command rejected: GigabitEthernet1/0/7 is a dynamic port.`. You cannot enable it on an EtherChannel either (L32);
- `switchport port-security`: **turns on** the feature. Without this line the feature stays off, even if you have typed all the others;
- `maximum 1`: at most one secure address. This is also the **default** value;
- `mac-address sticky`: learns the MAC addresses and writes them in the running-config;
- `violation shutdown`: the reaction to a violation. This is also the **default** value: the line is there only to make it obvious.

After the desktop PC has sent its first frame, a line that you did not type appears in the running-config:

```
interface GigabitEthernet1/0/7
 …
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky 5c26.0a7b.11f0
```

And here is the state of the port:

```
SW-STUDIO# show port-security interface GigabitEthernet1/0/7
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 5c26.0a7b.11f0:10
Security Violation Count   : 0
```

The lines to look at: **Port Security** (on or off), **Port Status** (`Secure-up` = all is well), **Violation Mode**, **Maximum** and **Total**, **Sticky**, the **last MAC address seen** with its VLAN, and the **violation counter**. *Aging Time 0* means that the secure addresses never expire (you will see this in 57.6).

> **Common mistake · Everything configured, nothing turned on.** You type `maximum`, `sticky`, and `violation`, but you forget the line `switchport port-security` on its own. The feature stays off, and `show port-security interface` answers `Port Security : Disabled`. Always check that first line.

<a id="q-l57-02"></a>
**Stop and try · Q-L57-02** · *find the mistake*

On a new port, a coworker types only this:

```
interface GigabitEthernet1/0/9
 switchport port-security
```

IOS answers `Command rejected: GigabitEthernet1/0/9 is a dynamic port.`. What is missing? And once that is corrected, which values will port security have if nothing else is added?

<details>
<summary>Feedback</summary>

What is missing is `switchport mode access` (with the right VLAN, `switchport access vlan …`): the port is still in the default dynamic mode. Once the mode is corrected, `switchport port-security` with its default values means: **maximum 1** address, **dynamic** (not sticky), violation mode **shutdown**, no expiration.

</details>

---

<a id="l57_4"></a>
## 57.4 The three violation modes: `protect`, `restrict`, `shutdown`

When a frame arrives with a new MAC address and the list is full, the switch does one of three things, which you choose with `switchport port-security violation`. The differences are few but precise, and on the exam they all matter.

<a id="t-l57-02"></a>
**Table 57.2 · T-L57-02** · the three modes compared

| | `protect` | `restrict` | `shutdown` (default) |
| --- | --- | --- | --- |
| Frames from the unknown MAC | dropped | dropped | dropped, and **everything else** with them |
| Traffic from the secure MACs | continues | continues | **stops**: port down |
| Syslog message | **no** | **yes** | **yes** |
| SNMP notification (trap), if enabled | no | yes | depends on the model |
| *Security Violation Count* | **does not increase** | **increases** at every violation | goes to **1** (then the port is down) |
| Port status | `Secure-up` | `Secure-up` | **err-disabled**, `Secure-shutdown` |

In words:

- **`protect`** drops silently. Nobody will ever know, except the user who cannot get online. It is useful where silence is acceptable, and inconvenient when you need to understand what is going on.
- **`restrict`** drops, **counts**, and **writes to the log**. The port stays up for the authorized device.
- **`shutdown`** shuts the port down at the first violation and puts it in **err-disabled**. It is the safest mode and the one you notice most: the authorized device stops working too.

> **On the exam · The log row for `shutdown`.** Cisco's documents do not agree with one another: for `shutdown` mode, the table in the configuration guides of several Catalyst models says “no” in the syslog and trap columns, while other Cisco documents say “yes”. In practice, the shutdown always leaves a trace in the log: the message `%PM-4-ERR_DISABLE` that you will see in 57.5. Two points are not in dispute: the counter increases, and the port goes to err-disabled.

There is also a fourth variant, `shutdown vlan`, which on some switches shuts down only the VLAN where the violation happened (useful on ports with the IP phone and the PC in two VLANs). For the exam, the three main modes are enough.

Here is the answer to **P-L57-02**: it is **C**, `restrict`. `protect` (**A**) drops the traffic but leaves no trace: no log message, and the counter does not move. `shutdown` (**B**) leaves a trace but shuts the port down, so it is not “gentle”. You do not have to shut the port down to get the log message (**D**): `restrict` writes it and keeps the port up.

Here is what a port in `restrict` mode writes to the log (the message can repeat as long as frames from the unknown MAC address keep arriving):

```
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address a0ce.c8d4.2e01 on port GigabitEthernet1/0/7.
```

<a id="es-l57-01"></a>
**Worked example · ES-L57-01** · ten frames from an intruder, three ports

Three identical ports (maximum 1, secure MAC address already learned, counter at 0) each receive **ten** frames from the same intruder. Then the authorized device sends one frame.

| | `protect` | `restrict` | `shutdown` |
| --- | --- | --- | --- |
| Intruder's frames forwarded | 0 | 0 | 0 |
| *Security Violation Count* after the ten frames | still 0 | has gone up | 1 |
| `PSECURE_VIOLATION` messages in the log | none | yes, possibly more than one | yes, plus the err-disabled message |
| *Port Status* | `Secure-up` | `Secure-up` | `Secure-shutdown` |
| Does the authorized device's frame get through? | yes | yes | **no** |

With `shutdown` the counter stops at 1: after the first frame the port is down, and the other nine are never even examined.

**The reasoning in brief:** ask yourself three questions: does the port stay up? Does the counter go up? Is there a trace in the log? `protect` answers yes, no, no; `restrict` yes, yes, yes; `shutdown` no, once, yes.

<a id="f-l57-01"></a>
**Figure 57.1**

![Three switch ports receive the same frame from an unauthorized MAC address. With protect the frame is dropped and nothing is recorded; with restrict it is dropped, the violation counter increases, and a message appears in the log; with shutdown the port goes to err-disabled and lets nothing through anymore.](../figure/L57/F-L57-01.svg)

The same frame from an unknown MAC address and three different reactions: `protect` drops it silently, `restrict` drops it and records it, `shutdown` shuts the port down.

<a id="q-l57-03"></a>
**Stop and try · Q-L57-03** · *matching*

Match each observation with the violation mode configured on the port.

| Observation | Mode |
| --- | --- |
| 1. The violation counter is at 37, the port is `Secure-up` | a. `protect` |
| 2. The counter is at 0, but a new device cannot get online | b. `restrict` |
| 3. The counter is at 1, the port is `Secure-shutdown` | c. `shutdown` |

<details>
<summary>Feedback</summary>

**1–b, 2–a, 3–c.** Only `restrict` makes the counter go up while keeping the port up; `protect` drops without counting; `shutdown` counts the first violation and shuts the port down.

</details>

---

<a id="l57_5"></a>
## 57.5 Err-disabled and getting back in service

Back to Davide. The port is in `shutdown` mode, and the laptop's first frame is a violation. In the switch's log:

```
%PM-4-ERR_DISABLE: psecure-violation error detected on Gi1/0/7, putting Gi1/0/7 in err-disable state
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address a0ce.c8d4.2e01 on port GigabitEthernet1/0/7.
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/7, changed state to down
%LINK-3-UPDOWN: Interface GigabitEthernet1/0/7, changed state to down
```

Here is the answer to **P-L57-01**: it is **B**. With the default violation mode, `shutdown`, the port goes to **err-disabled**: nothing gets through anymore, not even the desktop PC once it is plugged back in, although its MAC address is the secure one. It is not **A**: keeping out only the unknown device is what `protect` and `restrict` do. The switch does not let the violation pass with a warning (**C**), and it does not replace the sticky MAC address with the new one (**D**): the list is full, and the sticky MAC address stays until you remove it.

How to recognize it:

```
SW-STUDIO# show interfaces status err-disabled
Port      Name               Status       Reason               Err-disabled Vlans
Gi1/0/7   Desk-Davide        err-disabled psecure-violation

SW-STUDIO# show port-security interface GigabitEthernet1/0/7
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
…
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : a0ce.c8d4.2e01:10
Security Violation Count   : 1
```

The secure (sticky) MAC address is still the desktop PC's; the **last MAC address seen** is the laptop's, and the laptop caused the violation.

**Bringing it back up by hand.** First remove the cause (the home switch), then:

```
SW-STUDIO(config)# interface GigabitEthernet1/0/7
SW-STUDIO(config-if)# shutdown
SW-STUDIO(config-if)# no shutdown
```

If the home switch is still there, the port goes back to err-disabled at the laptop's first frame.

**Letting it come back up on its own.** With automatic recovery, the switch tries again after an interval:

```
SW-STUDIO(config)# errdisable recovery cause psecure-violation
SW-STUDIO(config)# errdisable recovery interval 300
```

**300 seconds** is in fact the default interval. The command applies to all the ports that were err-disabled for that cause. To check:

```
SW-STUDIO# show errdisable recovery
ErrDisable Reason            Timer Status
-----------------            --------------
…
psecure-violation            Enabled
…
Timer interval: 300 seconds

Interfaces that will be enabled at the next timeout:

Interface       Errdisable reason       Time left(sec)
---------       -----------------       --------------
Gi1/0/7         psecure-violation          273
```

When the time runs out, `%PM-4-ERR_RECOVER: Attempting to recover from psecure-violation err-disable state on Gi1/0/7` appears in the log. If the cause is still there, the port falls back into err-disabled: automatic recovery does not solve anything, it only saves a phone call if the problem was temporary.

> **In the real world · How Davide's story ends.** The administrator removes the home switch and brings the port back up: the desktop PC works again. For the laptop and the printer there are two options, and the choice belongs to whoever manages the network, not to Davide: a second outlet or, in place of the home switch, a switch supplied by the firm, with `maximum` raised to 3 on that port: desktop PC, laptop, and printer. An unmanaged switch brought from home does not send BPDUs, so BPDU Guard would not have stopped it; port security did.

<a id="cg-l57-01"></a>
**Guided case · CG-L57-01** · reading the summary

The next day, the administrator runs this command:

```
SW-STUDIO# show port-security
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
                (Count)       (Count)          (Count)
---------------------------------------------------------------------------
    Gi1/0/5              1            1                  0         Shutdown
    Gi1/0/7              3            3                  0         Shutdown
    Gi1/0/8              1            1                 52         Restrict
    Gi1/0/9              1            1                  0          Protect
---------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 2
Max Addresses limit in System (excluding one mac per port) : 4096
```

1. Which option did the administrator choose for Davide? **____**
2. On which port is someone trying an unauthorized device, now or recently? How do you know? **____**
3. On Gi1/0/9 the counter is 0. Can you conclude that nobody has ever connected an unknown device there? **____**

<details>
<summary>Feedback</summary>

1. On **Gi1/0/7** the maximum is 3 and there are 3 secure MAC addresses: the administrator installed one of the firm's switches and raised the maximum for the desktop PC, laptop, and printer.
2. On **Gi1/0/8**: in `restrict` mode the counter goes up at every violation, and it is at **52**. In the log you will find the `PSECURE_VIOLATION` messages with the device's MAC address.
3. **No**: Gi1/0/9 is in `protect` mode, which does not make the counter go up. An unknown device would have been dropped silently.

The total “excluding one mac per port” is 2: the two extra MAC addresses on Gi1/0/7. The system limit (here 4096) depends on the model.

</details>

> **Break.** If you need to, stop here. When you come back, answer these: which mode drops without counting? Which one shuts the port down? How do you bring an err-disabled port back up?

---

<a id="l57_6"></a>
## 57.6 Sticky, aging, and phones

A few details that make a difference in everyday work.

**Sticky addresses must be saved.** Sticky MAC addresses are in the **running-config**. If the switch reboots before a `copy running-config startup-config`, they are gone after the reboot, and the switch learns the first MAC addresses it sees, as in Q-L57-01.

**Removing a sticky MAC address.** If the desktop PC is replaced, the new MAC address is a violation. There are two ways to free the place:

```
SW-STUDIO(config-if)# no switchport port-security mac-address sticky 5c26.0a7b.11f0
```

or, from privileged EXEC mode, `clear port-security sticky interface GigabitEthernet1/0/7`. The new PC will be learned at its first frame.

**List of the secure addresses on the whole switch** (here, of the four ports in CG-L57-01, only the Gi1/0/7 lines are shown):

```
SW-STUDIO# show port-security address
               Secure Mac Address Table
-----------------------------------------------------------------------------
Vlan    Mac Address       Type                          Ports   Remaining Age
                                                                   (mins)
----    -----------       ----                          -----   -------------
  10    3c2a.f4e1.9b07    SecureSticky                  Gi1/0/7        -
  10    5c26.0a7b.11f0    SecureSticky                  Gi1/0/7        -
  10    a0ce.c8d4.2e01    SecureSticky                  Gi1/0/7        -
…
-----------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 2
Max Addresses limit in System (excluding one mac per port) : 4096
```

**Aging.** With `switchport port-security aging time 60`, **dynamic** secure addresses expire after 60 minutes: in `absolute` mode (the default) after 60 minutes in any case, in `inactivity` mode (`aging type inactivity`) after 60 minutes without traffic. This is useful, for example, for an outlet in a meeting room used by different people. Sticky addresses do not expire.

**Phone and PC on the same outlet.** On the desks at the garage, the PC sits behind the IP phone ([29.4](L29_bordo_rete.md#l29_4)): the port sees **two** legitimate devices, the PC in VLAN 10 and the phone in voice VLAN 50. With the default maximum, 1, the second one to send a frame causes a violation, and with `shutdown` both of them lose the network. For this reason, on a port with a voice VLAN, the maximum must be raised to **at least 2**:

```
SW1-OFFICE(config)# interface FastEthernet0/1
SW1-OFFICE(config-if)# switchport port-security maximum 2
SW1-OFFICE(config-if)# switchport port-security violation restrict
SW1-OFFICE(config-if)# switchport port-security
```

On some switches, the phone's MAC address can also be learned in the data VLAN, in addition to the voice VLAN. It is then counted twice, once per VLAN, and the right maximum becomes **3**. How do you find out? With `show port-security address`, which shows the VLAN next to each MAC address. You can also set a limit for each VLAN, with `maximum 1 vlan access` and `maximum 1 vlan voice`. Finally, be careful with sticky: some models do not accept it in the voice VLAN.

<a id="q-l57-04"></a>
**Stop and try · Q-L57-04** · *true or false, with reasons*

“With `mac-address sticky`, the learned addresses survive a reboot of the switch even if you do not save the configuration.”

<details>
<summary>Feedback</summary>

**False.** Sticky addresses are written in the **running-config**, which is lost at reboot. They survive only if you save with `copy running-config startup-config`.

</details>

---

<a id="l57_7"></a>
## 57.7 Storm control: a ceiling on broadcast traffic

In [30.2](L30_stp.md#l30_2) you saw what a **broadcast storm** is: a loop of cables, frames that circulate endlessly, switches and PCs overwhelmed. STP prevents loops between switches, but it does not prevent everything: a faulty network card that floods the network with broadcasts, a loop created with an unmanaged switch under a desk, software gone haywire.

**Storm control** sets a ceiling. For each port, and for each type of traffic (broadcast, multicast, unicast), it measures the **incoming** traffic **every second**. If the traffic exceeds the threshold, it reacts. Watch out: on the Catalyst 9300, `storm-control unicast` counts all unicast traffic, including normal traffic; to limit only unknown unicast (L12), there is the keyword `unknown-unicast`.

```
SW-STUDIO(config)# interface GigabitEthernet1/0/7
SW-STUDIO(config-if)# storm-control broadcast level 5.00 3.00
SW-STUDIO(config-if)# storm-control action trap
```

- `storm-control broadcast level 5.00 3.00`: **rising** (upper) threshold at **5%** of the port speed, **falling** (lower) threshold at 3%. If broadcast traffic reaches 5%, the switch **blocks the broadcast traffic** coming in on that port: all of it, not just the excess. It starts forwarding it again when it drops below 3%. The rest of the traffic gets through. If you type only one threshold, the falling one is equal to the rising one.
- Instead of a percentage, you can use `level pps 500 300` (packets per second) or `level bps …` (bits per second), where the platform allows it.
- `storm-control action`: what to do **in addition**. With no action configured, the switch only **filters**, that is, it blocks that type of traffic as just described. With `trap` it also sends an SNMP notification ([47.3](L47_snmp.md#l47_3)). With `shutdown` it puts the port in **err-disabled**, like port security (cause `storm-control`, which you can recover from with `errdisable recovery cause storm-control`).

To verify:

```
SW-STUDIO# show storm-control GigabitEthernet1/0/7 broadcast
Interface  Filter State   Upper        Lower        Current
---------  -------------  -----------  -----------  ----------
Gi1/0/7    Forwarding         5.00%        3.00%        0.12%
```

*Filter State* `Forwarding` means “below the threshold, everything forwarded”; during a storm it becomes `Blocking`. *Current* is the current level of that type of incoming traffic. When the threshold is crossed, you find a message like this in the log:

```
%STORM_CONTROL-3-FILTERED: A Broadcast storm detected on Gi1/0/7. A packet filter action has been applied on the interface.
```

**Which threshold should you choose?** On an office port, normal broadcast traffic (ARP, DHCP, a few announcements) is a tiny fraction of the speed: you can see it in the *Current* column. A threshold that is too low also drops legitimate ARP and DHCP traffic at peak times (everyone turns on their PC at 8:30); one that is too high protects nothing. Start by watching *Current* for a few days, then choose a threshold with a good margin.

<a id="t-l57-03"></a>
**Table 57.3 · T-L57-03** · port security and storm control compared

| | Port security | Storm control |
| --- | --- | --- |
| What it counts | **how many different MAC addresses** use the port | **how much traffic** of one type comes in on the port |
| Protects against | unauthorized devices, added switches | broadcast, multicast, or unicast storms |
| Default reaction | `shutdown` (err-disabled) | block that type of traffic until it drops |
| Verification | `show port-security interface` | `show storm-control` |

<a id="q-l57-05"></a>
**Stop and try · Q-L57-05** · *single choice*

A port has `storm-control broadcast level 10.00` and no `storm-control action`. Incoming broadcast traffic rises to 40% for one minute. What happens?

- **A.** The switch blocks only the broadcast traffic, until it drops.
- **B.** The port goes to err-disabled.
- **C.** The switch only sends an SNMP trap, without dropping anything.
- **D.** Nothing: without `action`, storm control does not do anything.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the default action is to filter the type of traffic that exceeded the threshold, until it drops back below the falling threshold (here equal to the rising one, 10%). The port stays up and the rest of the traffic gets through.
- **B.** Err-disabled happens only with `storm-control action shutdown`.
- **C.** The trap is added only with `action trap`, and in any case it does not replace the filter.
- **D.** The filter works even with no action configured.

</details>

<a id="ct-l57-01"></a>
**Your turn · CT-L57-01** · the meeting room

At Sarti & Co., the meeting room outlet (`Gi1/0/12`, VLAN 10) is used every day by different customers with their own laptops, one at a time, to give presentations. The administrator wants: only one device at a time; no manual work when the customer changes; no port shut down by mistake; a trace in the log if someone plugs in a switch; a ceiling of 10% on broadcast traffic. Write the interface configuration and explain your choices.

<details>
<summary>Solution</summary>

```
interface GigabitEthernet1/0/12
 description Meeting-room
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security aging time 10
 switchport port-security aging type inactivity
 storm-control broadcast level 10.00
```

- **No sticky**: the laptops change every day; with **dynamic** addresses that expire after 10 minutes of silence, the next customer is learned automatically. On many switches, dynamic addresses are also cleared when the link goes down (cable unplugged); aging covers the cases where the link stays up, for example with a docking station that is always connected.
- **`restrict`**: drops the second device, keeps the port up for the first one, and writes to the log.
- **`maximum 1`**: only one device at a time (it is also the default; typing it makes it obvious).
- **Storm control** at 10%, with the default action (filter).

Acceptable variations: `aging type absolute` with a time that suits the length of the meetings. In real life, a room open to customers would often use a separate VLAN, like the guest one.

</details>

---

<a id="l57_8"></a>
## 57.8 Lab: the ports in the car lift area

Back to the garage, and to the third step of Marta's plan ([53.7](L53_sicurezza_concetti.md#l53_7)): the switch ports. `SW3-GARAGE` is in the car lift area, where customers, suppliers, and sales reps come and go. Its port Fa0/2 connects the **diagnostic station** (VLAN 30, `192.168.10.210`); the two trunks to SW1 and SW2 are on Gi0/1 and Gi0/2, and all the other ports are free. The technician asks you to restrict the diagnostic station's port to that station's MAC address only, and to park the free ports as the plan requires: VLAN 998 and port shut down.

<a id="a-l57-01"></a>
**Activity · A-L57-01** · port security on the diagnostic station in Packet Tracer

Use the file `L57_port_security.pkt`. If you do not have it: a **2960-24TT** switch named `SW3-GARAGE`; on Fa0/2, a PC named “Diagnostic-station” (`192.168.10.210/28`); on Fa0/3, a PC named “PC-TEST” (`192.168.10.212/28`); both ports in VLAN 30. In Packet Tracer you do not need the router: the tests are between the two PCs.

1. Create VLANs 30 and 998 and put Fa0/2 and Fa0/3 in VLAN 30 as access ports. Check with a ping from the station to PC-TEST.
2. On Fa0/2, turn on port security: maximum 1, sticky, violation mode `shutdown`. Send a ping from the station, then run `show port-security interface fa0/2` and `show running-config`: scroll down to the Fa0/2 section.
3. Simulate the intruder: unplug the station's cable and connect a **third PC** (`192.168.10.213/28`) to Fa0/2. Ping PC-TEST from the new PC.
4. Read `show port-security interface fa0/2`, `show interfaces status`, and the messages on the console.
5. Reconnect the station and bring the port back up by hand.
6. Park the free ports in VLAN 998 and shut them down: `interface range fa0/1 , fa0/4 - 24`, then `switchport mode access`, `switchport access vlan 998`, `shutdown`.
7. Save the configuration.

<details>
<summary>What to expect</summary>

- Step 2: `Port Status : Secure-up`, `Sticky MAC Addresses : 1`, and in the running-config the line `switchport port-security mac-address sticky` followed by the station's MAC address.
- Step 3: the ping fails. The err-disabled and violation messages appear on the console, and the port goes down (in Packet Tracer, the link indicators on the cable turn red).
- Step 4: `Port Status : Secure-shutdown`, `Security Violation Count : 1`, `Last Source Address` with the third PC's MAC address; in `show interfaces status`, Fa0/2 is `err-disabled`.
- Step 5: `shutdown` and `no shutdown` on Fa0/2; the station can ping again, because its MAC address is the sticky one.
- Step 7: with `copy running-config startup-config`, the sticky MAC address survives a reboot. Try reloading the switch to check.

Packet Tracer simulates port security well; the messages may differ slightly from those of a real Catalyst. For storm control, the simulator's 2960 accepts only the basic form: you can type `storm-control broadcast level 50` on a port and read `show storm-control broadcast`. The second threshold, the actions, and the thresholds for multicast and unicast are not available there; to see the threshold being crossed, you need a real device.

</details>

<a id="a-l57-02"></a>
**Activity · A-L57-02** · a variation without instructions: `restrict` and `shutdown` compared

On Fa0/3, PC-TEST's port, configure port security with at most **2** addresses, sticky, violation mode **`restrict`**. Put a hub (*Hub-PT*) in front of it with three PCs: PC-TEST and two more, `192.168.10.214/28` and `192.168.10.215/28`. Have all three ping the diagnostic station and watch who gets through, the counter, and the port status. Then change the violation mode on Fa0/3 to `shutdown` and have the third PC ping again. Bring the port back up by hand twice: the first time **without** removing the third PC, which you then have ping once more; the second time after unplugging it. Finally, on paper: which two commands would you type on a real device to make the port come back up on its own after 30 seconds?

<details>
<summary>What to expect</summary>

With `restrict`, the first two PCs that transmit become sticky and work; the third does not get through, the port stays `Secure-up`, and the violation counter goes up. With `shutdown`, the third PC sends the port into err-disabled, and the first two stop as well: that is the price of this mode. With `shutdown` and `no shutdown` the port comes back up, but at the third PC's first frame it goes down again; once that PC is unplugged, it stays up.

On paper: `errdisable recovery cause psecure-violation` and `errdisable recovery interval 30`, in global configuration mode. The port would come back up on its own every 30 seconds, and it would go down again as long as the third PC is there, as in 57.5. Packet Tracer does not have these commands: that is why you bring the port back up by hand here.

When you finish the activity, put Fa0/3 back to the configuration from step 1 of A-L57-01, so that the file is clean for whoever opens it next.

</details>

---

<a id="l57_9"></a>
## 57.9 Explain it in your own words

<a id="e-l57-01"></a>
**Explain it in your own words · E-L57-01** · *open answer*

Explain to Davide, in 5–7 lines, why his outlet went dead and why it did not start working again even with the desktop PC. Use the words MAC address, maximum, and violation.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the port accepts a **maximum** number of MAC addresses and that it had already stored the desktop PC's;
- explains that the laptop has a different MAC address, so it is a **violation**;
- explains that the chosen reaction shuts down the whole port until someone brings it back up.

**Example:** “Each outlet in the firm is like a reserved parking space: the switch remembers the license plate, meaning the MAC address, of the PC that normally uses it, and the maximum is one. When you connected the laptop through your home switch, the switch saw an unknown plate: a violation. For security, it is configured to close the space completely, not just to send the intruder away. That is why not even the desktop PC worked: the outlet stays closed until the administrator removes the home switch and opens it again.”

</details>

---

<a id="l57_r2"></a>
## Summary

- **Port security** limits the number of secure **MAC addresses** per port. It needs an **access** port (or a static trunk); on a dynamic port the command is rejected. You turn it on with `switchport port-security`.
- Defaults: **maximum 1**, **dynamic** addresses, violation mode **`shutdown`**, no expiration.
- Secure addresses: **static** (typed by hand), **dynamic** (lost at reboot), **sticky** (learned and written in the running-config: they must be **saved**).
- **`protect`**: drops, no log message, counter does not move. **`restrict`**: drops, log message and trap, the counter increases at every violation. **`shutdown`**: err-disabled, a trace in the log, counter at 1, port `Secure-shutdown`.
- **IP phone and PC** on the same port: maximum **at least 2**, or 3 if the phone also shows up in the data VLAN.
- **Err-disabled:** `shutdown` + `no shutdown` after removing the cause, or `errdisable recovery cause psecure-violation` (default interval 300 s).
- Verification: `show port-security interface`, `show port-security`, `show port-security address`, `show interfaces status err-disabled`, `show errdisable recovery`.
- **Storm control:** a threshold for each type of incoming traffic (`broadcast`, `multicast`, `unicast`), as a percentage, in pps, or in bps, with a rising and a falling value. Default: **filter**; `action trap` adds the trap, `action shutdown` puts the port in err-disabled. Verify with `show storm-control`.

---

<a id="l57_v"></a>
## 57.10 Lesson quiz

Twelve questions; the last four review L12, L27, L30, and L56. Write down how sure you are of each answer, then check it in section 57.11.

<a id="v-l57-01"></a>
### V-L57-01 · single choice

What are the default values of the maximum and the violation mode when you turn on port security with no other lines?

- **A.** Maximum 1, `restrict`
- **B.** Maximum 2, `shutdown`
- **C.** Maximum 1, `shutdown`
- **D.** Maximum 132, `protect`

<a id="v-l57-02"></a>
### V-L57-02 · read an output

```
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Restrict
Maximum MAC Addresses      : 2
Total MAC Addresses        : 2
Sticky MAC Addresses       : 2
Last Source Address:Vlan   : 0c1d.4e7f.2290:20
Security Violation Count   : 15
```

What can you say about the port? Is this output enough to tell whether `0c1d.4e7f.2290` is one of the two authorized devices? How do you check?

<a id="v-l57-03"></a>
### V-L57-03 · multiple choice (more than one correct answer)

Which statements about `protect` mode are true? Select all the correct answers.

- **A.** It drops the frames from unauthorized MAC addresses.
- **B.** It makes the violation counter increase.
- **C.** It keeps the port up for the secure MAC addresses.
- **D.** It writes a syslog message at every violation.
- **E.** It is the default mode.

<a id="v-l57-04"></a>
### V-L57-04 · put in order

Put in order the steps for returning a port to service after port security has err-disabled it, so that it does not go down again right away.

- **A.** `no shutdown` on the interface.
- **B.** You identify the cause with `show port-security interface` (last MAC address seen) and the log.
- **C.** `shutdown` on the interface.
- **D.** You remove the unauthorized device, or you update the configuration if the device should be allowed.

<a id="v-l57-05"></a>
### V-L57-05 · find the mistake

```
interface GigabitEthernet1/0/4
 switchport mode access
 switchport access vlan 10
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```

A user connects three devices to the port, and they all work. `show port-security interface Gi1/0/4` says `Port Security : Disabled`. What is missing?

<a id="v-l57-06"></a>
### V-L57-06 · scenario

The PC at a workstation with a sticky MAC address is replaced. The new PC cannot get online, and the port is err-disabled. Describe the commands that put the workstation back in service with the new PC, without removing port security.

<a id="v-l57-07"></a>
### V-L57-07 · single choice

`storm-control broadcast level 20.00 10.00` on a 1 Gbit/s port. Broadcast traffic rises to 300 Mbit/s, then drops to 150 Mbit/s and stays there. What does the switch do once broadcast traffic has dropped to 150 Mbit/s, if no action is configured?

- **A.** It forwards broadcast traffic again: it has dropped below the rising threshold, 20%.
- **B.** It keeps blocking broadcast traffic: it is still above 10%.
- **C.** It puts the port in err-disabled.
- **D.** It blocks all the port's traffic, unicast included.

<a id="v-l57-08"></a>
### V-L57-08 · matching

Match each command with what it does.

| Command | Effect |
| --- | --- |
| 1. `errdisable recovery cause psecure-violation` | a. lists the err-disabled ports and the cause |
| 2. `show interfaces status err-disabled` | b. automatically brings back up the ports shut down by port security |
| 3. `clear port-security sticky interface Gi1/0/7` | c. removes the port's sticky addresses |
| 4. `storm-control action shutdown` | d. puts the port in err-disabled when the threshold is exceeded |

<a id="v-l57-09"></a>
### V-L57-09 · review L12 · single choice

An unmanaged switch brought from home connects a laptop and a printer to a port on the firm's switch. How many source MAC addresses does the port on the firm's switch see, under normal conditions?

- **A.** One: the home switch's.
- **B.** Three: home switch, laptop, and printer.
- **C.** Two: the laptop's and the printer's.
- **D.** None: the home switch hides the MAC addresses.

<a id="v-l57-10"></a>
### V-L57-10 · review L27 · single choice

A port in the “parking” VLAN 998, shut down, is brought up by mistake with `no shutdown`, and someone connects a PC to it. What can the PC reach?

- **A.** VLAN 1, the default one.
- **B.** The management VLAN.
- **C.** All the VLANs, because the port is an access port and does not filter anything.
- **D.** Only the other devices in VLAN 998, which means none.

<a id="v-l57-11"></a>
### V-L57-11 · review L30 · single choice

Why does a broadcast storm, in a loop without STP, not die out on its own?

- **A.** Because Ethernet frames have no field like the TTL in IP.
- **B.** Because switches also send every broadcast back out the port it came in on.
- **C.** Because the network's routers multiply it.
- **D.** Because broadcast traffic has the highest priority.

<a id="v-l57-12"></a>
### V-L57-12 · review L56 · single choice

You want to prevent the PCs in VLAN 10 (`192.168.10.160/27`) from opening Telnet sessions to the management address of the office switch, `192.168.10.226`, while keeping everything else. Which line, followed by `permit ip any any`, does the job in an extended ACL?

- **A.** `deny tcp host 192.168.10.226 eq 23 192.168.10.160 0.0.0.31`
- **B.** `deny tcp 192.168.10.160 0.0.0.31 host 192.168.10.226 eq 23`
- **C.** `deny udp 192.168.10.160 0.0.0.31 host 192.168.10.226 eq 23`
- **D.** `deny tcp 192.168.10.160 0.0.0.31 eq 23 host 192.168.10.226`

---

<a id="l57_s"></a>
## 57.11 Explained solutions

<a id="s-v-l57-01"></a>
### Solution V-L57-01

**Correct answer: C.**

- **A.** You have to choose `restrict` explicitly.
- **B.** The default maximum is 1.
- **C.** Correct: one address, violation mode `shutdown`.
- **D.** Neither value is a default.

Reread [57.3](#l57_3).

<a id="s-v-l57-02"></a>
### Solution V-L57-02

The port is up (`Secure-up`) in `restrict` mode, with two sticky MAC addresses: the list is full. The counter at **15** tells you that there have been 15 violations: frames from unauthorized MAC addresses arrived on the port and were dropped, with a trace in the log. **No**, the output is not enough: “Last Source Address” is just the last source MAC address seen on the port, which can belong to an authorized device or to the intruder. To find out, compare it with `show port-security address` (the two sticky MAC addresses are listed there) and with the `PSECURE_VIOLATION` messages in the log, which give the MAC address that caused each violation. Reread [57.4](#l57_4).

<a id="s-v-l57-03"></a>
### Solution V-L57-03

**Correct answers: A, C.**

- **A.** Correct.
- **B.** With `protect` the counter does not increase.
- **C.** Correct: the secure MAC addresses keep working.
- **D.** `protect` does not write to the log.
- **E.** The default is `shutdown`.

<a id="s-v-l57-04"></a>
### Solution V-L57-04

**Correct order: B, D, C, A.** First you find out what caused the violation, then you remove the cause (or make it legitimate), then you shut the port down and bring it back up.

<a id="s-v-l57-05"></a>
### Solution V-L57-05

The line **`switchport port-security`**, which turns on the feature, is missing. The other lines adjust the feature but do not turn it on: that is why the port lets three devices through. Reread the common mistake in [57.3](#l57_3).

<a id="s-v-l57-06"></a>
### Solution V-L57-06

```
SW-STUDIO(config)# interface GigabitEthernet1/0/7
SW-STUDIO(config-if)# no switchport port-security mac-address sticky 5c26.0a7b.11f0
SW-STUDIO(config-if)# shutdown
SW-STUDIO(config-if)# no shutdown
SW-STUDIO(config-if)# end
SW-STUDIO# copy running-config startup-config
```

You remove the old PC's sticky MAC address (or use `clear port-security sticky interface …`) and bring the port back up; the new PC is learned as sticky at its first frame. Finally, you **save**, so that the new sticky MAC address survives a reboot. The old PC's MAC address in this example is the one from 57.3.

<a id="s-v-l57-07"></a>
### Solution V-L57-07

**Correct answer: B.**

- **A.** The filter starts above the rising threshold (20%) and is removed only below the **falling** one (10%): 150 Mbit/s is 15%.
- **B.** Correct: between the two thresholds the state does not change; it stays `Blocking` until broadcast traffic drops below 10%.
- **C.** Without `action shutdown` the port stays up.
- **D.** Storm control filters only the configured type of traffic, here broadcast.

<a id="s-v-l57-08"></a>
### Solution V-L57-08

**1–b, 2–a, 3–c, 4–d.**

<a id="s-v-l57-09"></a>
### Solution V-L57-09

**Correct answer: C.**

- **A.** An unmanaged switch forwards frames without changing them and usually sends none of its own: it has no MAC address that shows up on the network.
- **B.** The home switch does not transmit frames of its own under normal conditions.
- **C.** Correct: the port sees the source MAC addresses of the laptop and the printer. With `maximum 1`, this is a violation.
- **D.** The switch does not touch the source MAC addresses.

Reread [12.2 in L12](L12_switch.md#l12_2).

<a id="s-v-l57-10"></a>
### Solution V-L57-10

**Correct answer: D.**

- **A.** The port is in VLAN 998, not in VLAN 1: that is exactly the purpose of the parking VLAN.
- **B.** Management is VLAN 99.
- **C.** An access port belongs to **one** VLAN.
- **D.** Correct: VLAN 998 has no hosts and no gateway; the PC stays isolated.

Reread [27.4 in L27](L27_vlan.md#l27_4).

<a id="s-v-l57-11"></a>
### Solution V-L57-11

**Correct answer: A.**

- **A.** Correct: an IP packet dies when its TTL reaches zero; an Ethernet frame has nothing like that, and in a loop it circulates forever.
- **B.** The switch floods a broadcast out all ports **except** the one it came in on.
- **C.** Routers do not forward broadcasts.
- **D.** Broadcast traffic has no special priority.

Reread [30.2 in L30](L30_stp.md#l30_2).

<a id="s-v-l57-12"></a>
### Solution V-L57-12

**Correct answer: B.**

- **A.** Source and destination are swapped: it describes the switch's replies.
- **B.** Correct: TCP from the office network to the switch, destination port 23.
- **C.** Telnet uses TCP, not UDP.
- **D.** `eq 23` after the source means the PCs' **source** port.

Reread [56.3 in L56](L56_acl_estese.md#l56_3).

---

<a id="l57_k"></a>
## 57.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L57-01 | What does port security limit? | The number of secure MAC addresses on a port |
| K-L57-02 | Default values of port security? | Maximum 1, violation mode shutdown, dynamic addresses, no expiration |
| K-L57-03 | On which ports can you turn it on? | Access or static trunk; not on dynamic ports |
| K-L57-04 | What does `mac-address sticky` do? | Learns the MAC addresses and writes them in the running-config (to be saved) |
| K-L57-05 | `protect`: log and counter? | No log message, counter does not move; it only drops |
| K-L57-06 | `restrict`: what does it do? | Drops, writes to the log, sends the trap, makes the counter increase; port up |
| K-L57-07 | `shutdown`: what does it do? | Err-disabled, a trace in the log, counter at 1, status Secure-shutdown |
| K-L57-08 | Two ways to bring back an err-disabled port? | `shutdown` + `no shutdown`; `errdisable recovery cause …` (300 s by default) |
| K-L57-09 | Default action of storm control? | Filter: it blocks that type of traffic from the rising threshold until it drops below the falling one |
| K-L57-10 | Commands to verify storm control and port security? | `show storm-control`; `show port-security interface`, `show port-security address` |

---

<a id="l57_f"></a>
## Lesson sources

- Cisco, *Security Configuration Guide*, Catalyst 9300, IOS XE Dublin 17.12.x, chapters *Port Security* and *Port-Based Traffic Control* (violation modes, voice VLAN, default values, aging, sticky, thresholds and actions; accessed December 20, 2026).
- On the log message and the trap in `shutdown` mode, compared with the Catalyst 9300 guide: Cisco, Catalyst 2960 configuration guide, 12.2(55)SE, [chapter on port-based traffic control](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swtrafc.html) (it says “no”); Cisco, Catalyst 1000 command reference, 15.2(7)E, [security commands](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst1000/software/releases/15_2_7_e/command_reference/b_1527e_1000_cr/security_commands.html) (it says “yes”).
- Cisco, *Recover Errdisable Port State on Cisco IOS Platforms*, document 69980, and the Catalyst 2960-X *Consolidated Command Reference* (err-disabled and `errdisable recovery`, default interval of 300 seconds).
- Cisco, *System Message Guide* for the messages `PORT_SECURITY-2-PSECURE_VIOLATION`, `PM-4-ERR_DISABLE`, `STORM_CONTROL-3-FILTERED`. for `PM-4-ERR_DISABLE`; the other two are in the message guide for the IE 3000 switch, IOS 15.0(2)SE: https://www.cisco.com/c/en/us/td/docs/switches/lan/cisco_ie3000/software/release/15-0_2_se/system/message/smg_ie3000/msg_desc.html.
- Cisco, *Layer 2 Security Features on Cisco Catalyst Layer 3 Fixed Configuration Switches Configuration Example*, document 72846 (rejection on a dynamic port, counter at 1 after the violation in `shutdown` mode): https://www.cisco.com/c/en/us/support/docs/switches/catalyst-3750-series-switches/72846-layer2-secftrs-catl3fixed.html.
- Cisco, *Catalyst 2960 Switch Command Reference*, IOS 15.0(2)EZ (`switchport port-security`, `show storm-control` with its columns and states): https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-0_2_ez/command/reference/cr2960.pdf.
- Cisco, *VLAN Configuration Guide*, Catalyst 9300, IOS XE 17.13, chapter *Configuring Voice VLANs* (the phone's MAC address in the voice VLAN and, sometimes, in the data VLAN too): https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-13/configuration_guide/vlan/b_1713_vlan_9300_cg/configuring_voice_vlans.html.
- IEEE Std 802.1X-2020 (port authentication), mentioned as a comparison.
- Cisco Networking Academy, Packet Tracer online help, [list of 2960 commands](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): port security, `storm-control broadcast level` with a single threshold; no `errdisable` entry (version 9.2, accessed December 22, 2026).
- Cisco Networking Academy, Packet Tracer activity [11.1.10, *Implement Port Security*](https://sites.radford.edu/~hlee3/classes/cs451_spring2026/lab/Cisco/CCNA2_v7_SRWE_spring2024/SRWE%20v7%20Student%20Packet%20Tracer%20Source%20Files/11.1.10%20Packet%20Tracer%20-%20Implement%20Port%20Security.docx): sticky with `violation restrict`. Student copy hosted by Radford University, accessed December 22, 2026.
- Cisco, official exam topics for 200-301 v2.0, objectives 4.7.c and 4.7.e.

The MAC addresses in the examples are invented. The system address limit, the availability of thresholds in pps and bps, and the `shutdown vlan` variant depend on the switch model. Sarti & Co. and Davide are invented.

---

[← Lesson 56 · Extended ACLs](L56_acl_estese.md) · [Contents](../README.md#contents) · [Lesson 58 · DHCP snooping, DAI, and RA guard →](L58_snooping_dai.md)
