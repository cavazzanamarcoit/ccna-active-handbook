<a id="l46"></a>
# Lesson 46 · Syslog and clocks

*Part VI · Services that make everything work*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural break is after section 46.4. |
| **You need** | Your notebook, and Packet Tracer for the lab in 46.8. |
| **Before this lesson** | [L26 Interfaces: status, speed, duplex, and errors](L26_interfacce.md#l26) (interface status and line protocol status) and [L22 TCP and UDP](L22_tcp_udp.md) (UDP and ports). |
| **CCNA v2.0 exam** | 5.6: interpret the content of syslog messages, the severity levels, and the *facilities*. NTP is not an explicit objective in v2.0, but without a correct clock you cannot interpret the messages. |

**By the end of this lesson, you will be able to:**

1. read a syslog message from a Cisco device: **date and time**, **facility**, **severity**, **mnemonic**, and description;
2. list the eight **severity levels**, from 0 to 7, with the right names, and predict which messages get through at a given level;
3. send messages to the console, to SSH sessions, to the device's memory, and to a **syslog server**, and check them with `show logging`;
4. explain why every device must have the **correct time**, and configure **NTP**, the time zone, and timestamps;
5. reconstruct a sequence of events from the logs of different devices.

---

<a id="l46_1"></a>
## 46.1 Today's case: reconstructing the night of the failure

The technician arrives at the garage with a folder. “Before we install the management server, I want to show you why you need it. This happened last month at another customer's.”

**Bassani Printers** also works at night: the print server sends jobs to the printing press, which runs on its own until morning. On Friday, May 7, the owner arrived and found the job stopped halfway through. The log on the print server, which has the correct time, says only: “03:12:31, connection to the printing press lost”. The owner is convinced that the router is to blame.

The print shop's network has three Cisco devices: the router `RT-BASSANI`; the switch `SW-PRINT`, in the press room, which connects the server and the printing press; and the switch `SW-OFFICES`. `SW-PRINT` is connected both to the router (the router's port `G0/0/1`) and to `SW-OFFICES` (port `Gi1/0/48` on `SW-OFFICES`). In the morning, the technician copied the messages logged by the three devices.

```
RT-BASSANI# show logging
…
May  7 03:18:52.005 CEST: %LINK-3-UPDOWN: Interface GigabitEthernet0/0/1, changed state to down
May  7 03:18:53.005 CEST: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/1, changed state to down
May  7 03:22:40.441 CEST: %LINK-3-UPDOWN: Interface GigabitEthernet0/0/1, changed state to up
May  7 03:22:41.441 CEST: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/1, changed state to up
```

```
SW-OFFICES# show logging
…
May  7 01:12:30.005: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/48, changed state to down
May  7 01:12:31.007: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/48, changed state to down
May  7 01:16:18.441: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/48, changed state to up
May  7 01:16:19.443: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/48, changed state to up
```

```
SW-PRINT# show logging
…
*Mar  1 00:00:52.311: %SYS-5-RESTART: System restarted --
…
*Mar  1 00:01:47.400: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/24, changed state to up
*Mar  1 00:01:47.402: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/23, changed state to up
*Mar  1 00:01:48.400: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/24, changed state to up
*Mar  1 00:01:48.402: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/23, changed state to up
```

> “The router says 3:18, one switch says 1:12, the other says the first of March. Who is right? And what really happened?”

<a id="l46_p"></a>
### Take a guess

<a id="p-l46-01"></a>
**Take a guess · P-L46-01** · *prediction*

How many different failures do the three logs describe?

- **A.** Three failures, at three different times.
- **B.** Just one, seen by three devices with different clocks.
- **C.** Two: one on the router and one on the switches.
- **D.** None: the logs are corrupted.

<a id="p-l46-02"></a>
**Take a guess · P-L46-02** · *prediction*

The messages contain a **3** (`%LINK-3-UPDOWN`) and a **5** (`%LINEPROTO-5-UPDOWN`). These are severity levels. Which of the two messages is more severe?

- **A.** The one with the 3: a lower number means a more serious problem.
- **B.** The one with the 5: a higher number means a bigger problem.
- **C.** They are the same: the number is just a code for the type of message.
- **D.** It depends on the interface.

The answers will come in sections 46.3 and 46.5.

<a id="l46_r"></a>
### What you need to know already

<a id="r-l46-01"></a>
**Quick check · R-L46-01**

In `show interfaces`, what is the difference between the interface status (*up/down*) and the *line protocol* status?

<details>
<summary>Feedback</summary>

The first tells you whether there is a **physical signal** (Layer 1: cable connected, device at the other end powered on); the second tells you whether **Layer 2** is working and the line is usable. When you unplug a cable, both go down: without the physical layer, the line protocol cannot stay up. Reread [26.3 in L26](L26_interfacce.md#l26_3).

</details>

<a id="r-l46-02"></a>
**Quick check · R-L46-02**

What does a protocol that uses UDP know if one of its messages gets lost along the way?

<details>
<summary>Feedback</summary>

**Nothing**: UDP has no acknowledgments or retransmissions. If the application needs to know that the message arrived, it must take care of that itself. Reread [22.3 in L22](L22_tcp_udp.md#l22_3).

</details>

---

<a id="l46_2"></a>
## 46.2 Anatomy of a message

Every Cisco device reports what happens to it in short text messages: an interface that goes down, a user who logs in, a configuration change, a lost OSPF neighbor. The format and the way they are sent follow a standard, **syslog**, which is why they are called **syslog messages**.

Take the first message from the print shop's router.

```
May  7 03:18:52.005 CEST: %LINK-3-UPDOWN: Interface GigabitEthernet0/0/1, changed state to down
```

<a id="t-l46-01"></a>
**Table 46.1 · T-L46-01** · the parts of an IOS syslog message

| Part | In the example | What it tells you |
| --- | --- | --- |
| Sequence number (optional) | not present here | a counter that goes up by one with each message, if enabled with `service sequence-numbers`: useful for noticing lost messages |
| Timestamp | `May  7 03:18:52.005 CEST` | when it happened, **according to the device's clock** |
| **Facility** | `LINK` | the part of the system that is speaking: `LINK` for the physical interfaces, `LINEPROTO` for the line protocol, `SYS` for the system, `OSPF`, `HSRP`… |
| **Severity** | `3` | how serious it is, from 0 (extremely serious) to 7 (diagnostic details) |
| **Mnemonic** | `UPDOWN` | a short code that identifies the exact type of event |
| Description | `Interface GigabitEthernet0/0/1, changed state to down` | the sentence for human beings |

The central part always has the same form: **`%FACILITY-SEVERITY-MNEMONIC`**. The `%` symbol opens it, hyphens separate the three pieces, and a colon closes it.

<a id="f-l46-01"></a>
**Figure 46.1**

![A syslog message divided into parts: optional sequence number, date and time, then, between the percent sign and the colon, the facility LINK, the severity 3, and the mnemonic UPDOWN, and finally the description of the event.](../figure/L46/F-L46-01.svg)

Anatomy of an IOS syslog message: timestamp, facility, severity, mnemonic, and description.

<a id="t-l46-02"></a>
**Table 46.2 · T-L46-02** · messages you will see often

| Message | What it means |
| --- | --- |
| `%LINK-3-UPDOWN: Interface …, changed state to down` | the interface has lost the signal (cable unplugged, device at the other end powered off) |
| `%LINK-5-CHANGED: Interface …, changed state to administratively down` | someone has turned off the interface with `shutdown` |
| `%LINEPROTO-5-UPDOWN: Line protocol on Interface …, changed state to up` | the line protocol has come up |
| `%SYS-5-CONFIG_I: Configured from console by student on vty0 (192.168.10.234)` | someone has changed the configuration, and from where |
| `%SYS-5-RESTART: System restarted --` | the device has restarted |
| `%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on …` | the two ends of a trunk have different native VLANs (L28, L33) |
| `%PM-4-ERR_DISABLE: … error detected on …, putting … in err-disable state` | the switch has disabled a port to protect itself (L31, L57) |
| `%HSRP-5-STATECHANGE: … Grp 10 state Standby -> Active` | a router has become active for an HSRP group (L42) |
| `%SYS-2-MALLOCFAIL: Memory allocation of … bytes failed …` | out of memory: a serious problem |

> **Under the hood · Which line comes first?** When a link **comes up**, there is only one normal order: first `%LINK-3-UPDOWN`, then, about a second later, `%LINEPROTO-5-UPDOWN`. When it **goes down**, the order can change from one device to another: some write `LINK` first; others, as Catalyst switches often do, write `LINEPROTO` first and `LINK` about a second later. You can see the two cases in the logs of `RT-BASSANI` and `SW-OFFICES`. The failure is the same: read the two lines together.

> **Under the hood · Two different “facilities”.** In a Cisco message, the word *facility* (`LINK`, `SYS`, `OSPF`) indicates the **component** that generated the message. The syslog protocol also has a *facility* of its own, a number in the packet header that the server uses to sort messages into different files: by default, IOS uses `local7` (you change it with `logging facility`). On the wire, a message with severity 5 starts with the prefix `<189>`: 23 (the code for `local7`) × 8 + 5. For the exam, the first one is what matters: the piece before the severity.

<a id="q-l46-01"></a>
**Stop and try · Q-L46-01** · *read an output*

```
Jun 17 10:02:17.338 CEST: %SYS-5-CONFIG_I: Configured from console by student on vty0 (192.168.10.234)
```

Identify the facility, the severity, and the mnemonic. What happened, and from which address?

<details>
<summary>Feedback</summary>

Facility **`SYS`**, severity **5**, mnemonic **`CONFIG_I`**. Someone, using the account `student` (yours, L25), changed the configuration from a remote session (`vty0`) opened from the address `192.168.10.234`. In this message, “from console” means “from the command line”, not necessarily from the console port: the session is `vty0`, so it is SSH or Telnet.

</details>

---

<a id="l46_3"></a>
## 46.3 The severity scale

Severity is a number from **0** to **7**. The **lower** the number, the **more severe** the message. Each number has a name, which is also the keyword you use in commands.

<a id="t-l46-03"></a>
**Table 46.3 · T-L46-03** · the eight syslog severity levels

| Level | IOS keyword | Meaning | Example |
| --- | --- | --- | --- |
| **0** | `emergencies` | the system is unusable | the device is about to stop |
| **1** | `alerts` | immediate action is needed | temperature above the critical threshold |
| **2** | `critical` | critical condition | `%SYS-2-MALLOCFAIL`, out of memory |
| **3** | `errors` | error | `%LINK-3-UPDOWN`, interface down |
| **4** | `warnings` | warning | `%CDP-4-NATIVE_VLAN_MISMATCH` |
| **5** | `notifications` | normal but significant event | `%LINEPROTO-5-UPDOWN`, `%SYS-5-CONFIG_I` |
| **6** | `informational` | information | `%SYS-6-LOGGINGHOST_STARTSTOP`, start of logging to a server |
| **7** | `debugging` | details for diagnosis | the messages from `debug` commands |

To remember the order of the names, from 0 to 7, students all over the world use a sentence whose initials are those of the keywords: **“Every Awesome Cisco Engineer Will Need Ice cream Daily”** (*E*mergencies, *A*lerts, *C*ritical, *E*rrors, *W*arnings, *N*otifications, *I*nformational, *D*ebugging). If you prefer, make up your own with the same initials, in any language you like: a sentence you build yourself is easier to remember.

Here is the answer to **P-L46-02**: it is **A**. `%LINK-3-UPDOWN` has severity 3, *errors*: an interface that loses its signal is an error. `%LINEPROTO-5-UPDOWN` has severity 5, *notifications*: the line protocol going down is the expected **consequence**, a normal event but one worth noting. A higher number does not mean “more severe” (**B**): it is the opposite. Nor is it a code for the type (**C**): the mnemonic tells you the type. And the severity is set by the message, not by the interface (**D**).

**The level as a threshold.** When you tell a device to log at a certain level, it logs that level **and all the more severe ones**, that is, those with a lower number. With the level `warnings` (4), messages from 0 to 4 get through; levels 5, 6, and 7 are left out.

<a id="f-l46-02"></a>
**Figure 46.2**

![A staircase of eight steps from 0, emergencies, at the top, to 7, debugging, at the bottom. When you choose level 4, messages from levels 0 to 4 get through; those of levels 5, 6, and 7 are discarded.](../figure/L46/F-L46-02.svg)

The severity levels as a staircase: choosing a level lets through that step and all the more severe ones above it.

<a id="q-l46-02"></a>
**Stop and try · Q-L46-02** · *single choice*

You configure a syslog server with the level `notifications`. Which of these messages does **not** reach it?

- **A.** `%LINK-3-UPDOWN`
- **B.** `%SYS-5-CONFIG_I`
- **C.** `%SYS-6-LOGGINGHOST_STARTSTOP`
- **D.** `%CDP-4-NATIVE_VLAN_MISMATCH`

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Severity 3, more severe than 5: it gets through.
- **B.** Severity 5, exactly the threshold: it gets through.
- **C.** Correct: 6 is less severe than 5, so it is left out.
- **D.** Severity 4: it gets through.

</details>

> **Common mistake · “Level 7 is the most severe”.** This is a very common mistake. Level 7 (*debugging*) is the **least** severe and the most talkative. And remember that the level you choose is a threshold: “level 3” means “from 0 to 3”, not “only 3”.

---

<a id="l46_4"></a>
## 46.4 Where the messages go

A Cisco device can send each message to four places, each with its own threshold.

<a id="t-l46-04"></a>
**Table 46.4 · T-L46-04** · the destinations of messages

| Destination | Command (global configuration) | Typical default threshold | Notes |
| --- | --- | --- | --- |
| **Console** | `logging console <level>` | `debugging` (7) | the messages appear on the console cable |
| **Remote sessions** (SSH, Telnet) | `logging monitor <level>` | `debugging` (7) | they appear **only** in sessions that have entered `terminal monitor` |
| **Memory** (buffer) | `logging buffered <bytes> <level>` | `debugging` (7) | you read them with `show logging`; **they are lost on restart** |
| **Syslog server** | `logging host <address>` and `logging trap <level>` | `informational` (6) | the message leaves in a **UDP** packet, port **514** |

The default thresholds and the size of the buffer vary between platforms and versions: always check them with `show logging`.

Now you see why `SW-PRINT` has nothing to say about what happened **before** the restart: the messages were in its memory, and the memory was emptied when it powered off. And an ordinary switch has no time to warn you “I'm losing power”. The messages you want to keep must **leave** the device and go to a server. That is exactly what the technician wants to do at the garage.

The technician has installed the management server **`SRV-MGMT`**, `192.168.10.234`, in the management VLAN, VLAN 99. It is connected to port Fa0/9 on `SW1-OFFICE`, which had been unused and shut down since L29: the two of you turned it back on and put it in VLAN 99. The server will collect the messages from all the devices (and later it will do other jobs). You configure `R1-GARAGE`:

```
R1-GARAGE(config)# logging buffered 64000 informational
R1-GARAGE(config)# logging console warnings
R1-GARAGE(config)# logging host 192.168.10.234
R1-GARAGE(config)# logging trap informational
R1-GARAGE(config)# logging source-interface GigabitEthernet0/0/1.99
```

- `logging buffered 64000 informational`: 64000 bytes of memory for messages of levels 0 to 6 (debug messages do not waste space).
- `logging console warnings`: only messages from 0 to 4 on the console, so whoever is working on the console cable is not flooded.
- `logging host` and `logging trap`: the server, and the threshold for the server. In older versions, the first command was written without the word `host`: `logging 192.168.10.234`.
- `logging source-interface`: the messages always leave with the address of the management interface, whichever interface they go out of. The server recognizes the device by that address.

If you are working over SSH and want to see the messages as they arrive:

```
R1-GARAGE# terminal monitor
```

It applies only to the session where you type it, and only until you log out (`terminal no monitor` turns it off sooner).

You check with `show logging`. The output is long; these are the lines that matter. (The timestamps are already in Italian local time: R1's clock had been set up shortly before, with the commands in 46.5 and 46.6.)

```
R1-GARAGE# show logging
Syslog logging: enabled (0 messages dropped, 0 messages rate-limited, …)
…
    Console logging: level warnings, 12 messages logged, xml disabled,
                     filtering disabled
    Monitor logging: level debugging, 0 messages logged, xml disabled,
                     filtering disabled
    Buffer logging:  level informational, 87 messages logged, xml disabled,
                    filtering disabled
…
    Trap logging: level informational, 87 message lines logged
        Logging to 192.168.10.234  (udp port 514, audit disabled,
              link up),
              3 message lines logged,
…
        Logging Source-Interface:       VRF Name:
        GigabitEthernet0/0/1.99

Log Buffer (64000 bytes):
…
Jun 17 09:41:26.902 CEST: %SYS-6-LOGGINGHOST_STARTSTOP: Logging to host 192.168.10.234 port 514 started - CLI initiated
Jun 17 09:42:03.118 CEST: %SYS-5-CONFIG_I: Configured from console by student on vty0 (192.168.10.234)
```

Read it from the top: for each destination, the threshold (`level …`) and how many messages it has received; for the server, the address, the port **UDP 514**, and how many messages have been sent to it; at the bottom, the contents of the memory.

> **Common mistake · “I don't see the messages over SSH”.** You have configured everything, you unplug a test cable, and nothing appears in your SSH session. `terminal monitor` is missing: without it, the messages go to the memory and to the server, but not to your screen. On the other hand, if you are on the console and the messages interrupt what you are typing, `logging synchronous` under `line console 0` makes them appear without breaking up your command line.

> **In the real world · Syslog over UDP.** Syslog uses UDP: if a message is lost, nobody notices, and nobody can be sure that the server has received everything. That is why `service sequence-numbers` is useful (you see a gap in the numbering right away, although a filter can also cause one), and that is why large networks use syslog over **TCP** or encrypted with **TLS**, which IOS XE supports with options of `logging host`. At the garage, on an internal network with a single server, UDP is enough.

<a id="q-l46-03"></a>
**Stop and try · Q-L46-03** · *single choice*

You configure `logging trap warnings` and `logging buffered informational`. A cable is unplugged, which generates `%LINK-3-UPDOWN` and `%LINEPROTO-5-UPDOWN`. Where do you find them?

- **A.** Both in the memory and on the server.
- **B.** Both in the memory; only `%LINK-3-UPDOWN` on the server.
- **C.** Both on the server; only `%LINK-3-UPDOWN` in the memory.
- **D.** Only in the memory: the server receives only levels 0 to 2.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The server has threshold 4: the level 5 message is left out.
- **B.** Correct: the memory (threshold 6) takes both; the server (threshold 4) takes only the level 3 one.
- **C.** You have swapped the two thresholds.
- **D.** `warnings` is level 4, not 2: levels 0 to 4 get through.

</details>

> **Break.** If you need one, stop here. When you come back, recite the eight severity levels with their numbers from memory, and explain why the messages in memory are not enough.

---

<a id="l46_5"></a>
## 46.5 A log is only as good as its clock

The timestamp is the time **on the device's clock**, not the true time. If the clock is wrong, the log is wrong, even if every message is perfect. Let's go back to the print shop and look at the three clocks.

- **`RT-BASSANI`** shows the time zone `CEST` (Italian daylight saving time), so someone has configured the time zone; but the time was set **by hand** years ago, and since then the clock has been running on its own. In the morning, at 9:30 true time, the technician ran `show clock` on the router and read `09:36:22`: the router is **6 minutes and 22 seconds ahead**.
- **`SW-OFFICES`** gets the correct time from a server, but nobody has told it the time zone: its timestamps are in **UTC**, Coordinated Universal Time, which during daylight saving time is two hours **behind** Italy. Its `01:12:30` is really `03:12:30` in Italy.
- **`SW-PRINT`** has no clock set at all. When a Cisco device does not know what time it is, on restart it starts counting from a conventional date (on many models **March 1**, at midnight), and the **asterisk** in front of the timestamp warns you: “this time is not reliable”. `*Mar  1 00:00:52` only means “52 seconds after the clock started again”. Instead of the asterisk you may find a **dot**: the clock had been synchronized, but it has lost contact with its source.

Here is the answer to **P-L46-01**: it is **B**. The three logs describe **a single** event: at 03:12:30 (Italian time) `SW-PRINT` powered off, the router and `SW-OFFICES` saw their ports to it go down at the **same instant**, and almost four minutes later `SW-PRINT` was running again and the links came back. The router's fast clock (**A**) and the time zone of `SW-OFFICES` create the illusion of separate events; the router did not have a failure of its own (**C**): it only saw its port go down; and the logs are not corrupted (**D**), they are just measured with different clocks. You will prove it step by step in 46.7.

To avoid all this you need three things: a **correct** clock on every device (NTP, in the next section), the right **time zone**, and **complete** timestamps.

```
R1-GARAGE(config)# clock timezone CET 1 0
R1-GARAGE(config)# clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
R1-GARAGE(config)# service timestamps log datetime msec localtime show-timezone
R1-GARAGE(config)# service timestamps debug datetime msec localtime show-timezone
```

- `clock timezone CET 1 0`: the time zone is called CET and is one hour (and zero minutes) ahead of UTC.
- `clock summer-time CEST recurring …`: daylight saving time, from the last Sunday in March at 2:00 to the last Sunday in October at 3:00, as in Italy.
- `service timestamps log datetime msec localtime show-timezone`: in the messages, include the date and time (`datetime`) with milliseconds (`msec`), in **local** time (`localtime`; otherwise it stays in UTC even with the time zone configured, with the same effect you saw on `SW-OFFICES`), and write the name of the time zone (`show-timezone`). The second line does the same for `debug` messages.

Without these commands, what you find in front of the messages depends on the model and the version: the date and time in UTC, the time elapsed since startup (in the form `1w2d:` or `00:03:12:`), or nothing. Writing the commands in full removes any doubt.

<a id="q-l46-04"></a>
**Stop and try · Q-L46-04** · *single choice*

A message from a switch starts with `*Mar  1 02:47:10.113:`. What does the asterisk tell you?

- **A.** That the message is very severe.
- **B.** That the time is in UTC.
- **C.** That the message has been repeated several times.
- **D.** That the switch's clock is not reliable: it is neither set nor synchronized.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The number after the facility tells you the severity, not the asterisk.
- **B.** A time in UTC without an asterisk is a correct time, just in another time zone.
- **C.** IOS reports repetitions in another way, with a separate message.
- **D.** Correct: the time is not authoritative. The switch is probably counting from its last restart, starting from the conventional March 1.

</details>

---

<a id="l46_6"></a>
## 46.6 NTP: everyone on the same time

**NTP** (*Network Time Protocol*) lets a device ask another, more reliable one for the time and adjust its own clock continuously, also correcting for the delay of the messages as they travel across the network. It uses **UDP**, port **123** (L22), and on a normal network it keeps clocks aligned to within a few milliseconds.

**Stratum.** NTP clocks form a hierarchy, and each level is called a **stratum**.

- **Stratum 0:** the actual reference clocks, such as an atomic clock or a GPS receiver. They are not on the network: they are connected directly to a server.
- **Stratum 1:** the servers connected to a stratum 0 clock.
- **Stratum 2:** the devices that get the time from a stratum 1 server; and so on, adding 1 at each step, up to **15**.
- **Stratum 16** means “not synchronized”.

The number does not measure accuracy: it only tells you **how many steps** separate a device from the reference clock. A lower number means closer to the source.

<a id="f-l46-03"></a>
**Figure 46.3**

![NTP hierarchy: reference clocks at stratum 0, two public servers at stratum 1, the garage's router at stratum 2, switches and management server at stratum 3. Each device asks the one above it for the time.](../figure/L46/F-L46-03.svg)

The garage's NTP hierarchy: from the public servers to `R1-GARAGE`, and from there to the switches and the management server.

**The garage's configuration.** `R1-GARAGE` gets the time from two public servers and gives it to all the other devices. On IOS, a device synchronized with NTP answers requests from others on its own: you do not need a command to make it a server.

```
R1-GARAGE(config)# ntp server 203.0.113.123 prefer
R1-GARAGE(config)# ntp server 192.0.2.123
```

Two servers are better than one: if one fails, the other is still there. But if one of the two gives the wrong time, the router cannot know which one is right: to recognize the one that is wrong, you need at least three, and four is better. `prefer` indicates which one to use when they are equivalent. The addresses are examples: in a real case you would use the provider's servers or those of a public service such as the *NTP Pool* project.

On the switches, the server is `R1-GARAGE`, at its **real** address in the management VLAN, `192.168.10.237` (L42):

```
SW1-OFFICE(config)# clock timezone CET 1 0
SW1-OFFICE(config)# clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
SW1-OFFICE(config)# ntp server 192.168.10.237
SW1-OFFICE(config)# service timestamps log datetime msec localtime show-timezone
SW1-OFFICE(config)# logging host 192.168.10.234
SW1-OFFICE(config)# logging trap informational
```

Do the same on `SW2-STOREROOM`, `SW3-GARAGE`, and `R2-GARAGE`. `SRV-MGMT` also gets the time from `R1-GARAGE`: that way, the server that receives the messages and the devices that send them share the same time.

**Checking.** NTP takes a few minutes to trust a server. After about ten minutes:

```
R1-GARAGE# show ntp associations

  address         ref clock       st   when   poll reach  delay  offset   disp
*~203.0.113.123   .GPS.            1     25     64   377 18.310   0.452  1.210
+~192.0.2.123     .PPS.            1     41     64   377 21.002   0.871  1.502
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

- `*` marks the server **chosen** for synchronization; `+` a good candidate, kept in reserve; `~` means that the server was configured by hand.
- `ref clock` is the server's own source: `.GPS.` and `.PPS.` are reference clocks, so those servers are stratum 1 (the `st` column).
- `reach 377` is a record, in octal, of the last eight polls: 377 means “all eight answers received”. `delay` and `offset` are in milliseconds.

```
R1-GARAGE# show ntp status
Clock is synchronized, stratum 2, reference is 203.0.113.123
…
reference time is EFBDFB3D.1C28F5C2 (09:14:05.110 CEST Thu Jun 17 2027)
clock offset is 0.4520 msec, root delay is 18.31 msec
…
system poll interval is 64, last update was 25 sec ago.

R1-GARAGE# show clock detail
09:14:30.512 CEST Thu Jun 17 2027
Time source is NTP
```

The first line is the one that matters: **synchronized**, stratum **2** (one more than the chosen server), with the reference. On a switch you would see `stratum 3, reference is 192.168.10.237`. And `show clock` without an asterisk, with `Time source is NTP`, completes the picture.

**`ntp master`, in brief.** The command `ntp master` (with an optional stratum number; without one, it is 8) tells a device: “trust your internal clock and act as a server for the others”. It is useful in a lab or on an isolated network, where you cannot reach an external server: at least the devices agree **with each other**, even if the time is not the true one. On a network connected to the Internet, a real source is better, as at the garage.

> **In the real world · A clock you can trust.** A fake NTP server can shift the time of the whole network and make the logs useless, or make valid certificates and keys look expired. That is why NTP allows **authentication** between client and server, with shared keys (`ntp authenticate`, `ntp authentication-key`, `ntp trusted-key`), and on IOS you can limit who may ask for the time (`ntp access-group`). The technician makes a note of it for Part VIII.

<a id="q-l46-05"></a>
**Stop and try · Q-L46-05** · *true or false, with reasons*

“`SW3-GARAGE` shows `stratum 3`: so its clock is less accurate than that of a switch showing `stratum 2`.”

<details>
<summary>Feedback</summary>

**False**, or at least: that is not what the stratum tells you. The stratum counts the **steps** from the reference source: `SW3-GARAGE` is three steps away because it gets the time from `R1-GARAGE`, which is two steps away. Accuracy depends on the delay and on how much it varies across the network, and on a LAN both are minimal: `SW3-GARAGE` will almost certainly be within a few milliseconds of `R1-GARAGE`.

</details>

---

<a id="l46_7"></a>
## 46.7 Back to the night of the failure

<a id="es-l46-01"></a>
**Worked example · ES-L46-01** · three logs, one common time

1. **Find the correction for each clock.** `RT-BASSANI` is 6 min 22 s ahead (from the morning's `show clock`): you **subtract** this amount. `SW-OFFICES` is in UTC: during daylight saving time, you **add** two hours. `SW-PRINT` has no time: we leave it aside for now.
2. **Convert the messages.** The router's port to `SW-PRINT` goes down at 03:18:52 − 6:22 = **03:12:30**. The port on `SW-OFFICES` to `SW-PRINT` goes down at 01:12:30 + 2 h = **03:12:30**. The same instant: the two ports lost the signal together, and the only thing they have in common is `SW-PRINT`.
3. **The recovery.** The router sees the port come back up at 03:22:40 − 6:22 = **03:16:18**; `SW-OFFICES` at 01:16:18 + 2 h = **03:16:18**. Again, at the same instant.
4. **Anchor the clock that has no time.** In the log of `SW-PRINT`, the two ports come up at `*Mar 1 00:01:47`: it is the **same event**, which happened at 03:16:18. So its clock started again at 03:16:18 − 1:47 = **03:14:31**, and the message `%SYS-5-RESTART` (`00:00:52`) is from **03:15:23**.
5. **Write the story.**

| True time (CEST) | Event | Source |
| --- | --- | --- |
| 03:12:30 | `SW-PRINT` powers off: the router and `SW-OFFICES` lose their link to it | router, `SW-OFFICES` |
| 03:12:31 | the print server loses the press | print server log |
| 03:14:31 | `SW-PRINT` starts again (its clock begins again from March 1) | `SW-PRINT` |
| 03:15:23 | `SW-PRINT` has finished booting: `%SYS-5-RESTART` | `SW-PRINT` |
| 03:16:18 | the links come back | all three |

**The reasoning in brief:** the router is not to blame. `SW-PRINT` restarted on its own, with no message beforehand: typical of a power outage. The technician later found out that `SW-PRINT` was the only device plugged into an outlet without a UPS (uninterruptible power supply). To reach this conclusion, we had to anchor the clocks to a common event; with NTP and a syslog server, reading the messages would have been enough.

<a id="cg-l46-01"></a>
**Guided case · CG-L46-01** · the morning check

At 09:30:00 true time that morning, the technician ran `show clock` on the three devices, one after another within a few seconds. Fill in the blanks, using the corrections from the example.

1. `RT-BASSANI` shows **____** (CEST).
2. `SW-OFFICES` shows **____** (UTC).
3. `SW-PRINT`, which started again at 03:14:31, shows **____**, with a/an **____** in front.
4. A message from `SW-PRINT` stamped `*Mar  1 05:02:10` corresponds to the true time **____**.

<details>
<summary>Feedback</summary>

1. **09:36:22**: 09:30:00 + 6 min 22 s.
2. **07:30:00**: two hours behind.
3. About **06:15:29** (from 03:14:31 to 09:30:00 is 6 h 15 min 29 s), with an **asterisk** in front: `*06:15:29 UTC Mon Mar 1 1993` or similar, depending on the model. The date is the conventional one and does not matter.
4. **08:16:41**: 03:14:31 + 5 h 2 min 10 s.

</details>

<a id="ct-l46-01"></a>
**Your turn · CT-L46-01** · the first failure with the right clock

Two weeks later, at the garage, with NTP and the syslog server up and running, `SRV-MGMT` collects these messages (the server's program writes the device name in front of the message). Remember the triangle of switches (L30): `SW1-OFFICE` Fa0/23 ↔ `SW3-GARAGE` Gi0/1, `SW2-STOREROOM` Fa0/23 ↔ `SW3-GARAGE` Gi0/2.

```
Jun 30 16:05:41.207 CEST  SW3-GARAGE  %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to down
Jun 30 16:05:41.209 CEST  SW1-OFFICE  %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down
Jun 30 16:05:42.208 CEST  SW3-GARAGE  %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down
Jun 30 16:05:42.211 CEST  SW1-OFFICE  %LINK-3-UPDOWN: Interface FastEthernet0/23, changed state to down
```

1. What happened, and where?
2. Did the users on the workshop floor lose the network?
3. The technician suggests sending the server only messages of level `warnings` and more severe, “so we don't fill it up”. Which of these four lines would still arrive?

<details>
<summary>Solution</summary>

1. At 16:05:41 the link **between `SW1-OFFICE` and `SW3-GARAGE`** was broken: the two ends of the same cable go down 2 milliseconds apart. No restart, no message beforehand: a cable that was unplugged or damaged, or a faulty module. With synchronized clocks, no conversion is needed.
2. Most likely **no**, or only for an instant: `SW3-GARAGE` still has its link to `SW2-STOREROOM`, and Rapid PVST+ (L31) sends the traffic that way. It is the “safety cable” from L30 doing its job.
3. Only the two `%LINK-3-UPDOWN` lines (severity 3) would arrive; the `%LINEPROTO-5` lines (severity 5) would not. Here they are enough, but `%SYS-5-CONFIG_I`, for example, which tells you who changed the configuration, would be lost: it is a level 5 message worth keeping at the garage. It is better to leave `informational`.

</details>

---

<a id="l46_8"></a>
## 46.8 Lab: logs and clocks at the garage

<a id="a-l46-01"></a>
**Activity · A-L46-01** · NTP and syslog to the management server

Build this network and save it as `L46_syslog_ntp.pkt`. The topology is simplified: `R1-GARAGE` (ISR4331) has only the management network on `G0/0/1`, `192.168.10.237/28`; there is one switch, `SW1-OFFICE` (2960), with the management address `192.168.10.226`; the server `SRV-MGMT`, `192.168.10.234`; and a computer, `PC-TEST`, `192.168.10.233`, all with a /28 mask. On `G0/0/0`, toward the router `PROVIDER`, there is the server `NTP-PUBLIC`, `203.0.113.123`, with the NTP service on; on `R1-GARAGE`, also configure PAT, as in L45.

1. On `SRV-MGMT`, *Services* tab: turn on **SYSLOG**. On `NTP-PUBLIC`, *Services* tab → **NTP**: check that the service is on.
2. On `R1-GARAGE` and `SW1-OFFICE`: `show clock`. Write down the time and the asterisk, if there is one.
3. On `R1-GARAGE`: `clock timezone CET 1 0`, `ntp server 203.0.113.123`, `service timestamps log datetime msec`, `logging host 192.168.10.234`, `logging trap debugging`. In Packet Tracer versions before 9.2, you may find only the level `debugging`; use that one, which 9.2 also has: everything goes to the server. On a real device you would use `informational`, as in 46.4.
4. On `SW1-OFFICE`: the same commands, **except** `ntp server`. In Packet Tracer versions before 9.2, the 2960 may not accept it: here you will set the time by hand, in a moment. (Optional, from 9.2 on: try it with `ntp server 192.168.10.237`. It is not certain that the switch will then synchronize.)
5. Wait a few minutes (you can use *Fast Forward Time*), then, on `R1-GARAGE`: `show ntp status`, `show ntp associations`, and `show clock` again. Read the time on R1 and enter it on the switch, from the `#` prompt: for example, `clock set 10:30:00 15 July 2027`. Compare `show clock` on the two devices.
6. On `SW1-OFFICE`, turn off the port that connects `PC-TEST` and turn it back on (`shutdown`, then `no shutdown`).
7. On `SRV-MGMT`, *Services* → *SYSLOG*: read the messages that have arrived. Then run `show logging` on `SW1-OFFICE`.

<details>
<summary>What to expect</summary>

2. Different times on the two devices, with the asterisk: neither has a synchronized clock.
3. and 4. No message; in some versions `%SYS-6-LOGGINGHOST_STARTSTOP` appears.
5. `R1-GARAGE`: `Clock is synchronized, stratum 2, reference is 203.0.113.123`. In `show ntp associations`, the chosen server has the asterisk and stratum 1. `show clock` on R1 shows the server's time. The switch has **almost** the same time: you lost a few seconds while typing, and from now on nothing will correct it. That is the difference between setting a clock and **synchronizing** it. On a real 2960, `ntp server 192.168.10.237` would be enough, and you would read `stratum 3, reference is 192.168.10.237`.
6. On the console: `%LINK-5-CHANGED: Interface FastEthernet0/…, changed state to administratively down`; then, when the port is turned back on, `%LINK-3-UPDOWN` and `%LINEPROTO-5-UPDOWN`. In Packet Tracer, the first of these two may be `%LINK-5-CHANGED: …, changed state to up`: the meaning is the same; look at the state written at the end of the line.
7. On the server, the same messages with the address of `SW1-OFFICE` and the device's time. Automatic daylight saving time (`clock summer-time`, 46.5) is not part of this lab: do not count on finding it in Packet Tracer.

</details>

<a id="a-l46-02"></a>
**Activity · A-L46-02** · variation without instructions

You do this variation **on paper**: in Packet Tracer the thresholds depend on the version, and you cannot count on having the memory threshold or sequence numbers. For the real `R1-GARAGE`, the technician wants:

1. the console to show only messages of level `warnings` and more severe, and the memory to keep those of level `informational` and more severe;
2. every message to have a sequence number;
3. the server to receive the same messages as the memory.

Write the commands, and the command you use to check the thresholds. Then imagine shutting down G0/0/0 (`shutdown`) and turning it back on, and say where each of these four messages ends up: `%LINK-5-CHANGED`, `%LINK-3-UPDOWN`, `%LINEPROTO-5-UPDOWN`, and a debug message (severity 7).

<details>
<summary>What to expect</summary>

Commands: `logging console warnings`, `logging buffered informational` (with or without a size), `logging trap informational`, `service sequence-numbers`. The check is `show logging`: `Console logging: level warnings`, `Buffer logging: level informational`, `Trap logging: level informational`.

| Message | Severity | Console | Memory | Server |
| --- | --- | --- | --- | --- |
| `%LINK-5-CHANGED` | 5 | no | yes | yes |
| `%LINK-3-UPDOWN` | 3 | yes | yes | yes |
| `%LINEPROTO-5-UPDOWN` | 5 | no | yes | yes |
| debug message | 7 | no | no | no |

In the memory, each line is preceded by a number that increases by one each time. If one is missing, the message may have been lost, or the device may have discarded it on purpose, because of a filter or a rate limit: the gap is a clue to check, not proof. If you have CML or a real router, try the same commands there.

</details>

---

<a id="l46_9"></a>
## 46.9 Explain it in your own words

<a id="e-l46-01"></a>
**Explain it in your own words · E-L46-01** · *open answer*

Marta has heard the print shop's story and asks: “What do we need this log server for? And why does the technician insist so much on the time?” Answer in 5–7 lines, using the words message, severity, server, and clock.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that devices write a **message** for every event, with a **severity** that says how serious it is;
- explains that messages kept on the device are lost if it powers off, and that the **server** keeps them all in one place;
- explains that, if the devices do not all show the same time on their **clock**, you cannot tell what happened first and what happened next.

**Example:** “Routers and switches keep a diary: every time something happens, they write a message, with a number that says how severe it is. But the diary is in their memory, and if a device powers off, it loses the diary just when we need it. The server copies everything, from all the devices, to a safe place. The time matters because, after a failure, we have to put the messages from different devices in order: if each one has its own wrong clock, a single failure looks like three. With NTP they all have the same time, and we can read the story from start to finish.”

</details>

---

<a id="l46_r2"></a>
## Summary

- IOS syslog message: (sequence number), **timestamp**, **`%FACILITY-SEVERITY-MNEMONIC`**, description. The facility is the component that is speaking (`LINK`, `LINEPROTO`, `SYS`…).
- **Severity:** 0 emergencies, 1 alerts, 2 critical, 3 errors, 4 warnings, 5 notifications, 6 informational, 7 debugging. Lower number = more severe. A level is a **threshold**: that level and the more severe ones get through.
- **Destinations:** console (`logging console`), remote sessions (`logging monitor` + `terminal monitor`), memory (`logging buffered`, lost on restart), server (`logging host` + `logging trap`, **UDP 514**, default threshold `informational`). Check: `show logging`.
- A log is only as good as its **clock**. Asterisk = unreliable time. `clock timezone`, `clock summer-time`, `service timestamps log datetime msec localtime show-timezone`.
- **NTP**, **UDP 123**: stratum 0 = reference clock, 1 = server connected to it, +1 at each step, 16 = not synchronized. `ntp server`; `ntp master` only on isolated networks or in a lab. Check: `show ntp status`, `show ntp associations` (`*` = chosen server), `show clock detail`.
- At the garage: `SRV-MGMT` `192.168.10.234` collects the logs; `R1-GARAGE` gets the time from two public servers and gives it to the switches and the server.

---

<a id="l46_v"></a>
## 46.10 Lesson quiz

Twelve questions; the last four review L26, L22, L45, and L24. Write down how sure you are, then check your answers in section 46.11.

<a id="v-l46-01"></a>
### V-L46-01 · single choice

What is the severity of `%OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/0/2 from FULL to DOWN`?

- **A.** 2, critical
- **B.** 1, alerts
- **C.** 5, warnings
- **D.** 5, notifications

<a id="v-l46-02"></a>
### V-L46-02 · matching

Match each level with its name.

| Level | Name |
| --- | --- |
| 1. 0 | a. warnings |
| 2. 3 | b. debugging |
| 3. 4 | c. emergencies |
| 4. 7 | d. errors |

<a id="v-l46-03"></a>
### V-L46-03 · single choice

With `logging trap errors`, which levels reach the syslog server?

- **A.** Only 3.
- **B.** From 3 to 7.
- **C.** From 0 to 3.
- **D.** From 0 to 4.

<a id="v-l46-04"></a>
### V-L46-04 · put in order

Put the parts of an IOS syslog message in order, from left to right.

- **A.** Mnemonic
- **B.** Timestamp
- **C.** Severity
- **D.** Description
- **E.** Facility

<a id="v-l46-05"></a>
### V-L46-05 · read an output

```
SW2-STOREROOM# show ntp associations

  address         ref clock       st   when   poll reach  delay  offset   disp
*~192.168.10.237  203.0.113.123    2     41     64   377  0.912   0.188  0.944
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

Where does `SW2-STOREROOM` get the time from? What stratum is its server, and what stratum will the switch have? Where does its server get the time from?

<a id="v-l46-06"></a>
### V-L46-06 · find the mistake

A colleague wants the server to also receive the messages about who changes the configuration (`%SYS-5-CONFIG_I`). The colleague wrote:

```
logging host 192.168.10.234
logging trap warnings
```

The messages about interfaces going down arrive, but those about changes do not. Why, and how do you correct it?

<a id="v-l46-07"></a>
### V-L46-07 · scenario

Two switches have their time synchronized with NTP and the same time zone configured. For the same event, the messages from the first show `Jun 17 09:14:05.110 CEST`, and those from the second show `Jun 17 07:14:05.110`. What is the most likely difference in their configuration?

<a id="v-l46-08"></a>
### V-L46-08 · single choice

On an isolated lab network, with no Internet access, you want all the devices to have at least the **same** time. Which command do you use on the central router?

- **A.** `ntp master`
- **B.** `ntp server 127.0.0.1`
- **C.** `clock timezone CET 1 0`
- **D.** `service timestamps log datetime`

<a id="v-l46-09"></a>
### V-L46-09 · review L26 · single choice

You connect a powered-on PC to an enabled but free port on a switch. Which messages appear, and in what order?

- **A.** First `%LINEPROTO-5-UPDOWN … up`, then `%LINK-3-UPDOWN … up`.
- **B.** First `%LINK-3-UPDOWN … up`, then `%LINEPROTO-5-UPDOWN … up`.
- **C.** Only `%LINK-5-CHANGED … administratively down`.
- **D.** None: connecting a cable does not generate messages.

<a id="v-l46-10"></a>
### V-L46-10 · review L22 · single choice

Syslog to the server uses UDP, port 514. What is one consequence of this choice?

- **A.** Every lost message is retransmitted.
- **B.** The server must open a connection with each device.
- **C.** A message lost along the way is neither reported nor sent again.
- **D.** The messages always arrive in the right order.

<a id="v-l46-11"></a>
### V-L46-11 · review L45 · scenario

`R1-GARAGE` does PAT with `access-list 1 permit 192.168.10.0 0.0.0.255`. Are the NTP requests from `SW1-OFFICE` to `192.168.10.237` translated? And those from `R1-GARAGE` to `203.0.113.123`?

<a id="v-l46-12"></a>
### V-L46-12 · review L24 · single choice

You have configured NTP, the time zone, and syslog on `SW3-GARAGE`. What must you do so that the configuration is still there after a restart?

- **A.** Nothing: configuration commands save themselves.
- **B.** `show running-config`.
- **C.** `copy startup-config running-config`.
- **D.** `copy running-config startup-config`.

---

<a id="l46_s"></a>
## 46.11 Explained solutions

<a id="s-v-l46-01"></a>
### Solution V-L46-01

**Correct answer: D.**

- **A.** The number after the facility is 5, not 2.
- **B.** You read the “1” of the OSPF process, which is part of the description.
- **C.** Level 5 is *notifications*; *warnings* is 4.
- **D.** Correct: 5, *notifications*. A lost OSPF neighbor is logged as a normal but significant event.

Reread [46.3](#l46_3).

<a id="s-v-l46-02"></a>
### Solution V-L46-02

**1–c, 2–d, 3–a, 4–b.**

<a id="s-v-l46-03"></a>
### Solution V-L46-03

**Correct answer: C.**

- **A.** The level is a threshold: it also includes the more severe ones.
- **B.** You thought that the highest number was the most severe.
- **C.** Correct: *errors* is 3, so 0, 1, 2, and 3 get through.
- **D.** Level 4 is *warnings*, less severe than *errors*.

Reread [46.3](#l46_3).

<a id="s-v-l46-04"></a>
### Solution V-L46-04

**Correct order: B, E, C, A, D.**

Timestamp, then `%FACILITY-SEVERITY-MNEMONIC`, then the description. Reread [46.2](#l46_2).

<a id="s-v-l46-05"></a>
### Solution V-L46-05

`SW2-STOREROOM` gets the time from **`192.168.10.237`**, that is, `R1-GARAGE` (the asterisk marks it as the chosen server). The server is stratum **2** (the `st` column), so the switch will be stratum **3**. `R1-GARAGE` in turn gets the time from `203.0.113.123` (the `ref clock` column). Reread [46.6](#l46_6).

<a id="s-v-l46-06"></a>
### Solution V-L46-06

With `logging trap warnings`, levels 0 to **4** get through. `%SYS-5-CONFIG_I` is level **5**, so it is left out; the messages about interfaces going down (`%LINK-3`) get through. Correction: `logging trap notifications` (or `informational`, the default value). Reread [46.4](#l46_4).

<a id="s-v-l46-07"></a>
### Solution V-L46-07

The second switch has `service timestamps log datetime msec` **without** `localtime` (and without `show-timezone`): it writes timestamps in **UTC** even though the time zone is configured. The effect is the same as on `SW-OFFICES` at the print shop, where, however, the time zone was missing too. Reread [46.5](#l46_5).

<a id="s-v-l46-08"></a>
### Solution V-L46-08

**Correct answer: A.**

- **A.** Correct: `ntp master` makes the router a source based on its internal clock; the others use it with `ntp server`.
- **B.** Making the router a client of itself does not create a time source.
- **C.** The time zone does not synchronize anything.
- **D.** It only changes the format of the timestamps.

Reread [46.6](#l46_6).

<a id="s-v-l46-09"></a>
### Solution V-L46-09

**Correct answer: B.**

- **A.** The line protocol (Layer 2) cannot come up before the physical signal (Layer 1).
- **B.** Correct: first the physical layer comes up, then the line protocol.
- **C.** `administratively down` appears when someone enters `shutdown`, not when a cable is connected.
- **D.** Every change in the state of a port generates a message.

Reread [26.3 in L26](L26_interfacce.md#l26_3).

<a id="s-v-l46-10"></a>
### Solution V-L46-10

**Correct answer: C.**

- **A.** Retransmission is a TCP feature.
- **B.** UDP does not open connections.
- **C.** Correct: UDP has no acknowledgments. `service sequence-numbers` helps you notice the gaps.
- **D.** UDP does not guarantee the order; on a LAN messages usually arrive in order, but it is not guaranteed.

Reread [22.3 in L22](L22_tcp_udp.md#l22_3).

<a id="s-v-l46-11"></a>
### Solution V-L46-11

**No, in both cases.** The requests from `SW1-OFFICE` do not go out of the `ip nat outside` interface: they go from an internal network to an address on the router itself, and NAT does not come into play. The requests from `R1-GARAGE` start from the router itself, already with its public address `198.51.100.37` as the source: there is nothing to translate (like the ping from the router in 45.1). Reread [45.5 in L45](L45_nat.md#l45_5).

<a id="s-v-l46-12"></a>
### Solution V-L46-12

**Correct answer: D.**

- **A.** Commands change the *running-config*, in memory: on restart they are lost if you do not save them.
- **B.** It shows the configuration; it does not save it.
- **C.** That is the opposite direction: it loads the saved configuration into the running one.
- **D.** Correct: it copies the running configuration to the startup configuration.

Reread [24.6 in L24](L24_ios.md#l24_6).

---

<a id="l46_k"></a>
## 46.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L46-01 | Form of the central part of an IOS syslog message? | `%FACILITY-SEVERITY-MNEMONIC` |
| K-L46-02 | The eight severity levels? | 0 emergencies, 1 alerts, 2 critical, 3 errors, 4 warnings, 5 notifications, 6 informational, 7 debugging |
| K-L46-03 | Sentence to remember them? | Every Awesome Cisco Engineer Will Need Ice cream Daily |
| K-L46-04 | `logging trap warnings` lets through…? | Levels 0 to 4 |
| K-L46-05 | Port and transport of syslog and NTP? | Syslog UDP 514; NTP UDP 123 |
| K-L46-06 | Why are the messages in memory not enough? | They are lost when the device restarts or powers off |
| K-L46-07 | What do you need to see messages over SSH? | `terminal monitor` in the session |
| K-L46-08 | What does the asterisk in front of the time mean? | The clock is not reliable (neither set nor synchronized) |
| K-L46-09 | Stratum 1 and stratum 16? | Server connected to a reference clock; not synchronized |
| K-L46-10 | Which option of `service timestamps` writes local time? | `localtime` (with `show-timezone` for the name of the time zone) |

---

<a id="l46_f"></a>
## Lesson sources

- R. Gerhards, *The Syslog Protocol*, RFC 5424, 2009 (severity and facility in the protocol).
- C. Lonvick, *The BSD syslog Protocol*, RFC 3164, 2001 (traditional format, UDP 514; made obsolete by RFC 5424).
- D. Mills et al., *Network Time Protocol Version 4: Protocol and Algorithms Specification*, RFC 5905, 2010 (stratum, UDP 123).
- D. Reilly, H. Stenn, D. Sibold, *Network Time Protocol Best Current Practices*, RFC 8633, 2019, section 3.2 (how many servers to use), https://www.rfc-editor.org/rfc/rfc8633.txt.
- Cisco, *System Management Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*: message format, `logging`, `service timestamps`, default thresholds.
- Cisco, *System Management Configuration Guide, Cisco IOS XE 17.x*, NTP chapter, and *Cisco IOS Basic System Management Command Reference*: `ntp server`, `ntp master` (default stratum 8), `show ntp status`, `show ntp associations`, meaning of the asterisk in `show clock`.
- Cisco, *Cisco IOS Basic System Management Command Reference*, A through M, entry `clock save interval` (starting date: March 1, 1993 or 2002), https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/bsm/command/bsm-cr-book/m_bsm-cr-a1.html.
- Cisco, *Use Best Practices for Network Time Protocol* (a client can act as a server for the next strata), https://www.cisco.com/c/en/us/support/docs/availability/high-availability/19643-ntpm.html.
- Cisco, *Troubleshoot Port Flaps on Catalyst 9000 Switches* (order of `LINK` and `LINEPROTO` in the logs), https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9500-series-switches/218397-troubleshoot-port-flaps-on-catalyst-9000.html.
- Cisco, *System Management Configuration Guide, Cisco IOS XE 17.x*, chapter *Reliable Delivery and Filtering for Syslog* (gaps in sequence numbers caused by filters), https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_reliable-del-filter-0.html.
- Cisco Networking Academy, Packet Tracer activity 10.3.4 *Configure and Verify NTP* (ENSA v7 course), university copy at https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/ ; activity 8.1.2.5 *Configuring Syslog and NTP*, https://ccna.ilkom.unsri.ac.id/4/course/files/8.1.2.5%20Packet%20Tracer%20-%20Configuring%20Syslog%20and%20NTP%20Instructions.pdf (the switches are set with `clock set`).
- Cisco Packet Tracer, online help: `logging` commands on the router and the switch, https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm and https://tutorials.ptnetacad.net/help/default/CLI_switchIOS.htm; command list for the 2960 (version 9.2: `ntp server`, `logging trap` with the levels), https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html.
- Cisco, official exam topics for 200-301 v2.0: objective 5.6.

The outputs are reconstructed and shortened for teaching purposes. Bassani Printers is an invented company. The addresses of the public NTP servers are examples, taken from the documentation blocks.

---

[← Lesson 45 · NAT and PAT](L45_nat.md) · [Contents](../README.md#contents) · [Lesson 47 · SNMP →](L47_snmp.md)
