<a id="l24"></a>
# Lesson 24 · First meeting with Cisco IOS

*Part IV · Hands on the devices*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural place for a break is after section 24.5. |
| **You need** | A notebook and Packet Tracer (keep it open from section 24.3 on: you can try every command in this lesson). |
| **Before this lesson** | [L02 Your lab](L02_il_tuo_laboratorio.md) (Packet Tracer, the terminal) and [L08 Devices and topologies](L08_dispositivi_e_topologie.md) (what a switch does). [Section 12.7 in L12](L12_switch.md#l12_7), where you typed your first command on a switch, is useful too. |
| **CCNA v2.0 exam** | Foundation for all of Part IV and for objective 2.4: getting into a device, moving between modes, using `show` commands, and saving the configuration. The exam includes simulations in which you type real commands. |

**By the end of this lesson, you will be able to:**

1. connect to a Cisco switch through the **console**, with the right cable and the terminal settings **9600 8N1**;
2. recognize the **mode** from the prompt and move between modes with `enable`, `configure terminal`, `exit`, `end`, and `disable`;
3. get help from the command line: the **question mark**, the **Tab** key, **abbreviations**, and **error messages**;
4. tell the **running-config** from the **startup-config**, save, undo a command, and return the switch to its factory state;
5. read the first pieces of information about a device with `show version` and `show running-config`.

---

<a id="l24_1"></a>
## 24.1 Today's problem: the first Cisco switch arrives

On Monday morning there is a new box on the office counter. Inside is a **24-port Cisco Catalyst switch**, with PoE to power the cameras Marta has been dreaming of for a while (L09). It is the garage's first **managed** device: unlike the 8-port switch from L12, this one can be configured, monitored, and protected. Marta bought it so that the addressing plan from L17 does not stay on paper.

The technician puts it on a small table next to the network cabinet: this will be the **test bench**. The old network, the flat `192.168.10.0/24` one with the provider's box, keeps working as always; no PC will move to the new network until it is ready and has passed acceptance testing. Then, for the first time ever, the technician hands you a thin light blue cable and offers you the chair.

> “From today, the keyboard is yours. I'll watch, and I'll stop you if you're about to cause trouble.”

Marta looks at the switch with suspicion: no screen, no keys, just rows of sockets and a few little lights.

> “But how do you talk to a box with no screen? And if you get a command wrong, does it break?”

By the end of this lesson you will be able to answer both questions, and the switch will have its own name: **`SW1-OFFICE`**.

<a id="l24_p"></a>
### Take a guess

<a id="p-l24-01"></a>
**Take a guess · P-L24-01** · *prediction*

The switch is new, just turned on, and has never been configured. How do you connect to it the first time to configure it?

- **A.** You open the browser and type `192.168.10.226`, the address it will have on the management network.
- **B.** With a console cable between the PC and the switch's CONSOLE port, and a terminal program.
- **C.** With SSH from Marta's PC, across the office network.
- **D.** You connect it to the provider's box, which configures it automatically.

<a id="p-l24-02"></a>
**Take a guess · P-L24-02** · *prediction*

You give the switch a new name and see it appear on the screen right away. An hour later the power goes out. When the switch comes back on, what is its name?

- **A.** The new name: the switch saves every command as soon as you type it.
- **B.** It depends: at startup, the switch asks whether you want to recover your changes.
- **C.** The factory name, if you did not save in the meantime.
- **D.** No name at all: after a power outage the configuration is always lost, even if it was saved.

The answers are in sections 24.3 and 24.6.

<a id="l24_r"></a>
### What you need to know already

<a id="r-l24-01"></a>
**Quick check · R-L24-01**

What does a switch do, and at which layer does it work?

<details>
<summary>Feedback</summary>

It connects the devices of a **local network** and delivers each frame to the right port; it works at **Layer 2**, with MAC addresses. Reread [8.2 in L08](L08_dispositivi_e_topologie.md#l08_2).

</details>

<a id="r-l24-02"></a>
**Quick check · R-L24-02**

What is a terminal (or command line)?

<details>
<summary>Feedback</summary>

A window where you type **text commands** and the system answers with text, with no icons or menus. Reread [2.3 in L02](L02_il_tuo_laboratorio.md#l02_3).

</details>

<a id="r-l24-03"></a>
**Quick check · R-L24-03**

In L12, in the CLI tab of the Packet Tracer switch, you typed a command that started with `show`. Which one, and what did it display?

<details>
<summary>Feedback</summary>

`show mac address-table`: the **MAC address table**, which tells you which MAC address the switch has learned on which port. Reread [12.7 in L12](L12_switch.md#l12_7).

</details>

---

<a id="l24_2"></a>
## 24.2 IOS, and what is inside the switch

A managed switch is a small specialized computer: it has a processor, memory, and an **operating system**. On Cisco devices the system is called **IOS** (*Internetwork Operating System*). Newer devices, like the garage's switch and the router that will arrive in L34, use **IOS XE**: it is built differently inside (it runs on top of a Linux kernel), but the command line is almost identical. What you learn here applies to both; when there is an important difference, I will point it out.

The switch has three things you care about right away. The first two are on the front; the CONSOLE port is on the front or on the back, depending on the model:

- the numbered RJ-45 **ports**, for the copper cables from L09;
- a few **uplink** ports, empty slots for the SFP modules from L10, used to connect other switches, over fiber too;
- a socket marked **CONSOLE**: it carries no network traffic, it is only for talking to the switch.

**Port names.** In IOS every port has a name made of a **type** and **numbers**. The garage's real switch has 24 Gigabit ports, called `GigabitEthernet1/0/1` … `GigabitEthernet1/0/24` (switch 1, module 0, port 1…24). In the labs you will use Packet Tracer's **2960**, which has 24 ports named `FastEthernet0/1` … `FastEthernet0/24` and two ports named `GigabitEthernet0/1` and `GigabitEthernet0/2`. The name tells you the maximum speed, as you saw in L06: FastEthernet goes up to 100 Mbit/s, GigabitEthernet up to 1 Gbit/s. In the examples in this part of the book I use the names of Packet Tracer's 2960, so that you can repeat everything: on the real switch only the port name would change.

**The memories.** To understand saving (24.6) you need four memories, each with its own job.

<a id="t-l24-01"></a>
**Table 24.1 · T-L24-01** · the memories of a Cisco device

| Memory | What it contains | When the power goes out |
| --- | --- | --- |
| **ROM** | the small startup and diagnostic program | kept (it is not erased) |
| **Flash** | the **IOS file** (the operating system) and other files | kept |
| **NVRAM** | the **startup-config**, the saved configuration | kept |
| **RAM** | the **running-config**, the configuration in use; the MAC address and ARP tables | **lost** |

Here is what happens at power-on: the ROM runs its checks and starts the loading process, IOS is copied from flash to RAM and starts, then IOS reads the startup-config from NVRAM and copies it into RAM, where it becomes the running-config. From then on, the switch works with that one.

> **Under the hood · NVRAM on modern devices.** NVRAM is not always a separate chip: for Catalyst 9300 switches, for example, a Cisco guide describes it as a section of flash memory. The name you see in IOS is still `nvram:`. Nothing changes for you: the commands and the behavior are the same.

<a id="q-l24-01"></a>
**Stop and try · Q-L24-01** · *single choice*

Which memory holds the configuration that the switch is using **right now**?

- **A.** Flash
- **B.** NVRAM
- **C.** RAM
- **D.** ROM

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Flash holds the operating system, not the configuration in use.
- **B.** NVRAM holds the **saved** configuration, which is read at startup: it can be different from the one in use.
- **C.** Correct: it is the running-config, in RAM.
- **D.** ROM contains only the startup program.

</details>

---

<a id="l24_3"></a>
## 24.3 The console: the first connection

A new switch has no IP address, no users, and no service turned on that would let you in over the network. To talk to it you need a path that does not depend on the network: the **console**.

Here is the answer to **P-L24-01**: it is **B**. You connect a **console cable** between your computer and the switch's CONSOLE port, and you open a **terminal program**. You will give the switch the address `192.168.10.226` (**A**) yourself in the next lesson: today it does not exist yet. SSH (**C**) also has to be configured before you can use it, and it needs an address (L25). The provider's box (**D**) knows nothing about the switch and does not configure it.

**The cable.** The classic console cable is light blue, with an RJ-45 connector at one end and, at the other, a **DB-9** connector for the **serial** port (a port that sends bits one at a time, one after another). Today's computers no longer have a serial port, so you add a small **USB-to-serial adapter**. Many recent devices also have a **USB** console port (mini-USB or USB-C): all you need is a USB cable and sometimes a *driver* (the program that teaches the computer to use that port). Watch out: even though the connector is an RJ-45, the CONSOLE port is **not** a network port; plugging an ordinary network cable into it does nothing useful.

**The program.** On Windows, people use programs such as PuTTY or Tera Term: you choose the **Serial** connection type and enter the name of the port, for example `COM3` (you will find it in *Device Manager*, under *Ports (COM & LPT)*, after you plug in the adapter). On macOS and Linux you can use the `screen` command followed by the name of the serial port and the speed, for example `screen /dev/ttyUSB0 9600` on Linux; the port name changes from computer to computer. In Packet Tracer, the PC already has a terminal ready to use.

**The settings.** The console of a Cisco device talks at **9600 bit/s**, with **8** data bits, **no** parity, **1** stop bit, and **no** flow control. The short form is **9600 8N1**. If you get the speed wrong, you see meaningless characters, or nothing at all.

<a id="f-l24-01"></a>
**Figure 24.1**

![A laptop is connected to the CONSOLE port of a switch with a light blue console cable and a USB-to-serial adapter. The terminal program is set to 9600 bits per second, 8 data bits, no parity, 1 stop bit, no flow control.](../figure/L24/F-L24-01.svg)

The laptop and the switch connected through the console: light blue cable, USB-to-serial adapter, terminal program set to 9600 8N1. On many models the RJ-45 CONSOLE port is on the back.

**The first power-on.** The switch has no power button: it turns on when you plug it in. An IOS XE switch takes a few minutes; many startup lines scroll by in the terminal. On a device with no saved configuration, a question appears at the end:

```
         --- System Configuration Dialog ---

Would you like to enter the initial configuration dialog? [yes/no]: no

Press RETURN to get started!
```

This is a guided setup made of questions. Answer **`no`**: you will learn to configure by hand, which is the skill you really need and the one the exam asks for. Press Enter and the prompt appears:

```
Switch>
```

`Switch` is the factory name. The `>` sign tells you which mode you are in: you will see this in the next section.

(On a real switch there may be more questions. If you see `Would you like to terminate autoinstall? [yes]:`, press Enter. From IOS XE version 17.7 on, even if you answer `no`, the switch makes you choose an *enable* password right away: write it down, you will need it in the next section. The garage's switch has an earlier version, and the switch in Packet Tracer usually starts without asking you anything.)

> **In the real world · Why the console still matters later.** Once the switch has an address and SSH (L25), you will almost always get in over the network. But the console remains the **out-of-band** path: it works even if the network is down or if a wrong command has locked you out. This is exactly why, in large companies, the consoles of many devices are connected to a *console server* that you can reach over a separate network.

<a id="q-l24-02"></a>
**Stop and try · Q-L24-02** · *multiple choice (more than one correct answer)*

Which statements about the console are true? Select all the correct answers.

- **A.** It works even if the switch has no IP address.
- **B.** The typical terminal settings are 9600 bit/s, 8 data bits, no parity, 1 stop bit.
- **C.** You use an ordinary network cable connected to any port, for example `FastEthernet0/1`.
- **D.** It is the emergency path if a mistake locks you out of network access.
- **E.** It is the normal way to manage the switch from home.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D.**

- **A.** Correct: the console does not use the network.
- **B.** Correct: it is the famous 9600 8N1.
- **C.** You need the console cable in the CONSOLE port; a network port is not a console, and plugging a cable into one does not open a command line.
- **D.** Correct: it is out-of-band access.
- **E.** The console requires you to be physically next to the device (or to have a console server); from home you use SSH, over the network and through a protected connection (the VPN, L59).

</details>

---

<a id="l24_4"></a>
## 24.4 Modes and the prompt

IOS does not let you do everything right away. It works like a building with rooms that are more and more restricted: from the entrance you can only look; to change something you have to go into specific rooms. Each room is a **mode**, and the **prompt** always tells you where you are.

<a id="t-l24-02"></a>
**Table 24.2 · T-L24-02** · the main modes

| Mode | Prompt | How you get in | What you do there |
| --- | --- | --- | --- |
| **User EXEC** | `Switch>` | it is the first one you find | look at a little information; you change nothing |
| **Privileged EXEC** | `Switch#` | `enable` | all the `show` commands, saving, restarting, copying files |
| **Global configuration** | `Switch(config)#` | `configure terminal` | commands that apply to the whole switch, such as its name |
| **Interface configuration** | `Switch(config-if)#` | `interface FastEthernet0/1` | the settings of one port |
| **Line configuration** | `Switch(config-line)#` | `line console 0` | the settings of the console or of remote access (L25) |

To get out:

- `exit` takes you up **one level** (from `(config-if)#` to `(config)#`, from `(config)#` to `#`);
- `end`, or **Ctrl+Z**, takes you **straight** back to privileged EXEC from any configuration mode;
- `disable` takes you from `#` back to `>`;
- `exit` (or `logout`) in an EXEC mode closes the session.

> **How to read the examples.** On lines that start with a prompt, you type **only the part after** the prompt: for `Switch>enable` you type `enable`, because the switch has already put `Switch>` there. Then press **Enter**: without Enter, nothing happens. Lines without a prompt are the switch's answers. Uppercase and lowercase do not matter in commands (they do matter in passwords). The mouse does not move the cursor: to correct something, use the arrow keys and Backspace, or Ctrl+U to delete from the cursor to the start of the line (the whole line, if the cursor is at the end).

Here is a full tour.

```
Switch>enable
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#interface FastEthernet0/1
Switch(config-if)#exit
Switch(config)#line console 0
Switch(config-line)#end
Switch#
%SYS-5-CONFIG_I: Configured from console by console
Switch#disable
Switch>
```

Two things to notice. The `%SYS-5-CONFIG_I` message is a **log message**: the switch records that someone, from the console, has been in configuration mode. You will see many of these messages; you will learn to read them in L46. And none of the commands above changed anything: you only walked through the rooms.

<a id="f-l24-02"></a>
**Figure 24.2**

![Map of the IOS modes. From user EXEC you move to privileged EXEC with enable, to global configuration with configure terminal, and from there to interface and line configuration with interface or line. Exit goes up one level, disable returns to user EXEC, end or Ctrl+Z return straight to privileged EXEC.](../figure/L24/F-L24-02.svg)

The IOS modes as rooms that are more and more restricted: the commands on the arrows take you in and out, the prompt tells you where you are.

**EXEC commands from configuration mode: `do`.** The `show` commands live in the EXEC modes. If you type them in a configuration mode, IOS does not understand them:

```
Switch(config)#show running-config
               ^
% Invalid input detected at '^' marker.
```

You can leave with `end` and try again, or put **`do`** in front: `do show running-config` runs the EXEC command without leaving configuration mode.

> **Common mistake · Typing the command in the wrong room.** The `% Invalid input detected` message looks scary, but nine times out of ten it only means “this command does not exist **here**”. Before you suspect a typo, look at the prompt: are you in the right mode?

<a id="q-l24-03"></a>
**Stop and try · Q-L24-03** · *single choice*

The prompt is `Switch(config-if)#`. You type `end`. Where are you now?

- **A.** `Switch#`
- **B.** `Switch(config)#`
- **C.** `Switch>`
- **D.** The session closes.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: `end` (or Ctrl+Z) always takes you back to privileged EXEC.
- **B.** You would get there with `exit`, which goes up only one level.
- **C.** To get to `>` you would also need `disable`.
- **D.** You close the session with `exit` or `logout` in an EXEC mode.

</details>

---

<a id="l24_5"></a>
## 24.5 Getting help: question mark, Tab, abbreviations, errors

Nobody remembers all the IOS commands. People who work with these devices use the built-in help all the time, and you should too, right from the start.

**The question mark.** It works in three ways.

- `?` on its own: the list of commands available **in this mode**, each with a short description.
- `sh?` (letters **attached** to the question mark): the words that start with those letters. Useful when you remember only the beginning.
- `show ?` (word, **space**, question mark): what can come **next**. If the list includes `<cr>` (*carriage return*, the Enter key), the command can also end there.

The question mark does not need Enter: the list appears as soon as you type it. Right after that, IOS **writes your line again as it was**, without the question mark, and you can continue from there. If you want to type a different command instead, first delete what is left.

**The Tab key.** Type the beginning of a word and press Tab: IOS completes it, if the beginning is enough to identify it. `conf` + Tab becomes `configure`.

**Abbreviations.** You do not even need to complete the word: IOS accepts any beginning of a word that is not ambiguous. `en` means `enable`, `conf t` means `configure terminal`, `sh run` means `show running-config`, `int fa0/1` means `interface FastEthernet0/1`. In the book I write commands in full, so that they are easy to read; at the keyboard, feel free to abbreviate.

**Command history.** The **up** arrow (or Ctrl+P) brings back earlier commands, the **down** arrow (or Ctrl+N) the later ones. It saves you from retyping a long command just to change one letter.

**Pages.** When an output is longer than the screen, it stops at `--More--`. **Space** shows the next page, **Enter** a single line, and any other key stops the output.

**Error messages.** There are only a few, and each one tells you something precise.

<a id="t-l24-03"></a>
**Table 24.3 · T-L24-03** · the error messages of the command line

| Message | What it means | What to do |
| --- | --- | --- |
| `% Invalid input detected at '^' marker.` | IOS does not understand the command from the point marked with `^` | check the mode and the spelling |
| `% Incomplete command.` | the command is right but a piece is missing | repeat the command with ` ?` at the end |
| `% Ambiguous command: "co"` | the abbreviation matches more than one command | add a few letters |
| `Translating "sow"...domain server (255.255.255.255)` | in an EXEC mode you typed a word that is not a command: IOS thinks it is the name of a computer to connect to and tries to look it up | wait a few seconds; you can try to interrupt it with **Ctrl+Shift+6**, but it does not always work |

The last one is the most annoying: when IOS takes your typo for the name of a computer, the terminal freezes for a few seconds while the switch waits for an answer from a DNS server that does not exist. You can avoid the wait with a global configuration command that you will use on every device in the book:

```
Switch(config)#no ip domain-lookup
```

The word **`no`** in front of a command turns it off or removes it: here it turns off name lookup, and after a typo the message arrives right away, with no wait. (On recent versions of IOS XE the command is also written `no ip domain lookup`, with a space.) Using “no” this way is a general rule of IOS, and you will see it again shortly.

<a id="es-l24-01"></a>
**Worked example · ES-L24-01** · finding a command you do not know

You want to know which version of IOS the switch is running, but you do not remember the command. You only know that you use `show` to look at things.

1. In privileged EXEC, type `show ?`. A long list appears, with `--More--`. Scroll with the space bar.
2. Among the lines you find `version  System hardware and software status`. That is the one you are looking for.
3. Type `show version` (or `sh ver`) and press Enter.

Here is part of the output on Packet Tracer's 2960 (the exact lines change with the version of the program):

```
Switch#show version
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2013 by Cisco Systems, Inc.
…
Switch uptime is 12 minutes
System returned to ROM by power-on
System image file is "flash:c2960-lanbasek9-mz.150-2.SE4.bin"
…
24 FastEthernet interfaces
2 Gigabit Ethernet interfaces
…
Model number                    : WS-C2960-24TT-L
…
Configuration register is 0xF
```

From this you can read the system **version** (15.0), how long the switch has been on (*uptime*), the **IOS file** in flash, how many **ports** it has, and the **model**. The garage's real switch shows `Cisco IOS XE Software` and a version 17 in place of the first line. The *configuration register* is a number that controls some details of the startup process; for now it is enough to know that it exists.

**The reasoning in brief:** when you do not know the command, start from the word you do know and use `?` to ask IOS what can come next.

<a id="q-l24-04"></a>
**Stop and try · Q-L24-04** · *single choice*

In privileged EXEC you type `copy running-config` and press Enter. The switch answers `% Incomplete command.`. What do you do?

- **A.** You restart the switch: the command left the memory in an incomplete state.
- **B.** You type `no copy running-config` to undo it.
- **C.** You enter global configuration and repeat the command there.
- **D.** You type `copy running-config ?` to see what has to come next.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** Nothing happened: the command was rejected before it did anything.
- **B.** There is nothing to undo, and `no` is used with configuration commands.
- **C.** `copy` is an EXEC command; in configuration mode you would get `% Invalid input`.
- **D.** Correct: the command is right but the destination is missing; the question mark after a space shows you the options.

</details>

> **Break.** Stop here if you need to. When you start again, try to draw the map of the modes from memory, with the commands on the arrows, and to say what the difference is between `sh?` and `sh ?`.

---

<a id="l24_6"></a>
## 24.6 Running-config and startup-config

Now you can give the switch its name. In global configuration:

```
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname SW1-OFFICE
SW1-OFFICE(config)#
```

The prompt changes **right away**: in IOS, every configuration command takes effect the moment you press Enter. There is no “Apply” button. The command has gone into the **running-config**, the configuration in use, in RAM.

But RAM is emptied when the power goes out. To keep the configuration, you have to copy it to the **startup-config**, in NVRAM, the one the switch reads at startup. The command is:

```
SW1-OFFICE#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

At the question `Destination filename [startup-config]?` you just press Enter: the name in square brackets is the suggested answer. You will often come across the older command **`write memory`** too (short form `wr`), which does the same job: it still works almost everywhere.

Here is the answer to **P-L24-02**: it is **C**. If you did not copy the running-config to the startup-config, when the switch comes back on it reads the saved configuration, which does not contain the new name, and its name is `Switch` again. IOS does **not** automatically save each command to permanent memory (**A**), and at startup it does **not** ask anything about the lost changes (**B**): it simply does not have them. What you did save, on the other hand, is still there (**D**): NVRAM is not erased when the power goes out.

<a id="f-l24-03"></a>
**Figure 24.3**

![Every command changes the running-config, in RAM. The command copy running-config startup-config copies it to the startup-config, in NVRAM. If the power goes out, RAM is erased; at power-on the switch loads the startup-config back into RAM. Whatever was not saved is lost.](../figure/L24/F-L24-03.svg)

The running-config is the whiteboard the switch works on; the startup-config is the notebook that keeps things. `copy running-config startup-config` copies the whiteboard into the notebook; at power-on the notebook is copied onto the whiteboard. Here the switch had already been saved once with its factory name, so the notebook says `hostname Switch`. On a switch that has never been saved the notebook would be empty (`startup-config is not present`), but the result would be the same: after a restart the name is `Switch`.

**Looking at the two configurations.**

- `show running-config` shows the configuration in use.
- `show startup-config` shows the saved one. On a switch that has never been saved, the answer is `startup-config is not present`.

Here are the beginning and the end of the running-config on Packet Tracer's 2960, after the `hostname` command (lines have been removed where you see `…`):

```
SW1-OFFICE#show running-config
Building configuration...

Current configuration : 1083 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname SW1-OFFICE
!
…
interface FastEthernet0/1
!
interface FastEthernet0/2
!
…
interface GigabitEthernet0/2
!
interface Vlan1
 no ip address
 shutdown
!
…
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
end
```

How to read it: each line is a **command**, written the way you would type it; the exclamation marks `!` are only separators; indented lines belong to the block above them (for example, `login` belongs to `line vty 0 4`). The configuration shows **only** what differs from the default values, plus a few lines that IOS always shows. The number of bytes changes from device to device. The lines `line con 0` and `line vty …` are the entrances for the console and for remote access: you will protect them in L25.

**Undoing a command.** All you need is the word `no`: `no hostname` changes the name back to `Switch`. It works almost every time: to remove a command, you type the same command with `no` in front.

**Restarting.** The `reload` command restarts the switch. If the running-config is different from the saved one, IOS warns you:

```
SW1-OFFICE#reload
System configuration has been modified. Save? [yes/no]:no
Proceed with reload? [confirm]
```

You answer the first question by typing `yes` or `no` and pressing Enter: with `no` you throw away the unsaved changes. `[confirm]`, on the other hand, means that you just press Enter to go ahead. If there are no changes to save, the `Save?` question does not appear. This gives you a **safety net**: if you made a mess in the lab and have not saved yet, a restart without saving takes you back to the last good configuration. On devices in production, however, a restart interrupts the service: you do it only when it is planned.

**Starting from scratch.** To return the switch to its factory state, you erase the saved configuration and restart:

```
SW1-OFFICE#erase startup-config
Erasing the nvram filesystem will remove all configuration files! Continue? [confirm]
[OK]
Erase of nvram: complete
%SYS-7-NV_BLOCK_INIT: Initialized the geometry of nvram
SW1-OFFICE#reload
System configuration has been modified. Save? [yes/no]:no
Proceed with reload? [confirm]
```

Be careful with the `reload` question, if it appears: if you answer `yes`, IOS **copies** the running-config back into the NVRAM you have just erased, and the switch comes back on exactly as it was. (On switches, VLANs, which you will see in L27, are saved in a separate file and have to be deleted separately.)

> **Common mistake · “I erased everything, but after the restart it's still there”.** It is almost always the `yes` given to the `Save?` question after `erase startup-config`. After erasing, the right answer at `reload` is **no**.

<a id="q-l24-05"></a>
**Stop and try · Q-L24-05** · *single choice*

You have been configuring the switch for an hour and have never saved. You type `reload` and answer `no` to the question `Save? [yes/no]`. What happens?

- **A.** The switch restarts with all the changes from the last hour.
- **B.** The switch restarts with the last saved configuration, without the changes from the last hour.
- **C.** The switch does not restart until you save.
- **D.** The switch restarts with the factory configuration, even if you had saved in the past.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The changes were only in the running-config, in RAM: the restart erases them.
- **B.** Correct: at startup the switch loads the startup-config, which has not changed since the last time you saved.
- **C.** IOS asks whether you want to save, but it lets you restart without saving too.
- **D.** You would go back to the factory configuration only after erasing the startup-config.

</details>

<a id="cg-l24-01"></a>
**Guided case · CG-L24-01** · from the prompt to saving

Starting from `Switch>`, you want to turn off name lookup, set the name `SW1-OFFICE`, return to privileged EXEC, and save. Fill in the commands and the prompts.

1. `Switch>` **____** → the prompt becomes **____**.
2. `Switch#` **____** → the prompt becomes `Switch(config)#`.
3. `Switch(config)#` **____** (no more freezes caused by typos).
4. `Switch(config)#hostname SW1-OFFICE` → the prompt becomes **____**.
5. `SW1-OFFICE(config)#` **____** → the prompt becomes `SW1-OFFICE#`.
6. `SW1-OFFICE#` **____** → at the question about the file name, you press **____**.
7. To check that the name has been saved, you type **____**.

<details>
<summary>Feedback</summary>

1. `enable` → `Switch#`.
2. `configure terminal`.
3. `no ip domain-lookup`.
4. `SW1-OFFICE(config)#`: the name changes right away, because the command is already in the running-config.
5. `end` (or Ctrl+Z).
6. `copy running-config startup-config`; press **Enter**, which accepts the suggested name `startup-config`.
7. `show startup-config`: `hostname SW1-OFFICE` must appear among the first lines.

</details>

---

<a id="l24_7"></a>
## 24.7 Lab: your first switch

<a id="a-l24-01"></a>
**Activity · A-L24-01** · console, modes, help, and saving in Packet Tracer

In Packet Tracer the switch also has a **CLI** tab that stands in for the console. Here, though, we use the actual console, with the cable, because it is the same procedure you will follow on a real device.

1. **The topology.** In a new file, drag in a **2960** switch and a **PC**. Among the connections (the lightning bolt), choose the **Console** cable, which is light blue. Click the PC and choose the **RS 232** port, then click the switch and choose **Console**.
2. **The terminal.** Click the PC, then the **Desktop** tab, then **Terminal**. You see the settings: check that they are *Bits Per Second* 9600, *Data Bits* 8, *Parity* None, *Stop Bits* 1, *Flow Control* None. Press **OK**, then Enter once or twice. Usually `Switch>` appears directly; if you get the initial dialog question instead, answer `no`. If nothing appears, check the two ends of the cable (**RS 232** on the PC, **Console** on the switch) and the settings.
3. **The tour of the modes.** Type the commands of the tour in 24.4, one per line: `enable`, `configure terminal`, `interface FastEthernet0/1`, `exit`, `line console 0`, `end`, `disable`. After each command, look at the prompt.
4. **The help.** At `Switch>`, type `?` and count roughly how many commands you see. (When it stops at `--More--`, continue with Space.) Then type `enable` and `?` again: are there more? Try `sh?`, then `show ?`, then `conf` + Tab. Between one test and the next, use Backspace to delete the letters left on the line.
5. **A typo.** At `Switch#`, type `sow` and press Enter. What happens?
6. **The two configurations.** Type `show startup-config`, then `show running-config`. In the running-config, look for the `hostname` line, the interfaces, and the `line` blocks. How many FastEthernet interfaces do you count?
7. **The name and saving.** Enter global configuration and type `no ip domain-lookup` and `hostname SW1-OFFICE`. Return with `end` and save with `copy running-config startup-config`. Repeat `show startup-config`.
8. **The restart test.** Enter configuration mode and type `hostname TEST`, **without saving**. Return with `end`, type `reload`, answer `no` to the `Save?` question, and press Enter; press Enter again at the `[confirm]` question. Wait for the startup to finish and press Enter: what is the switch's name?
9. **Save the file** in Packet Tracer as `L24_primo_switch.pkt`, in your labs folder.

<details>
<summary>What to expect</summary>

3. The prompt changes at every step: `Switch#`, `Switch(config)#`, `Switch(config-if)#`, `Switch(config)#`, `Switch(config-line)#`, `Switch#` (with the `%SYS-5-CONFIG_I` message), `Switch>`.
4. In privileged EXEC there are many more commands: it is the mode you work in. `sh?` shows the words that start with “sh” (in this mode, `show`); `show ?` shows a long list of topics with `--More--`; `conf` + Tab becomes `configure`.
5. You see `Translating "sow"...domain server (255.255.255.255)` and, after a few seconds, a message about an unknown command or computer. This is the freeze from Table 24.3: after step 7 the error will appear right away, with no wait.
6. `startup-config is not present`. The interfaces are **24 FastEthernet** plus **2 GigabitEthernet**, and there is a `Vlan1` interface, which is virtual (you will use one like it, in another VLAN, in L25).
7. After saving, `show startup-config` shows the configuration with `hostname SW1-OFFICE` and `no ip domain-lookup`.
8. The switch restarts: in Packet Tracer it takes only a few seconds, and you see the startup lines scroll by. At the end the name is **`SW1-OFFICE`**, not `TEST`: the test name had not been saved. If you see `TEST`, you answered `yes` to the `Save?` question.

</details>

<a id="a-l24-02"></a>
**Activity · A-L24-02** · variation without instructions: back to the factory

In the same file, without looking at the steps in this lesson:

1. return the switch exactly to its **factory state**;
2. prove with **two commands** that you succeeded;
3. give it the name `SW1-OFFICE` again, turn off name lookup, and make both survive a restart. Check with an actual restart.

<details>
<summary>What to expect</summary>

1. `erase startup-config`, confirm with Enter, then `reload`. If the `Save?` question appears, answer **no** (it does not appear if you have no unsaved changes).
2. After the restart the prompt is `Switch>` (first clue) and, in privileged EXEC, `show startup-config` answers `startup-config is not present`. Also, `show running-config` no longer contains `no ip domain-lookup`.
3. `enable`, `configure terminal`, `no ip domain-lookup`, `hostname SW1-OFFICE`, `end`, `copy running-config startup-config`; then `reload` (this time the `Save?` question does not appear, because there are no changes to save) and, at the end, the prompt is `SW1-OFFICE>`.

If after step 1 the switch is still called `SW1-OFFICE`, reread the common mistake at the end of 24.6.

</details>

<a id="ct-l24-01"></a>
**Your turn · CT-L24-01** · the Monday after the storm

*A separate case, with made-up names.* On a Friday afternoon, a technician from a company called Lanzi spends three hours configuring a customer's new switch: name, ports, everything. Before leaving, the technician checks with `show running-config`: it is all there. Over the weekend a storm causes a power outage. On Monday the switch is called `Switch` and has none of its configuration left.

Explain what happened, what the technician should have done on Friday, and which command would have revealed the problem before leaving.

<details>
<summary>Solution</summary>

The technician checked the **running-config**, which was complete, but never copied it to the **startup-config**. Without power, the RAM was emptied; when the switch came back on, it loaded the startup-config, which was empty, and started up as if it were new.

The technician should have finished the job with `copy running-config startup-config` (or `write memory`). To notice the problem, `show startup-config` was enough: it would have answered `startup-config is not present`, or it would have shown a configuration different from the one in use.

A good answer tells the two configurations apart, names RAM and NVRAM, and gives both the command to save and the one to check. A habit to pick up right away: **when you finish a job, save; before you leave, compare.**

</details>

---

<a id="l24_8"></a>
## 24.8 Explain it in your own words

<a id="e-l24-01"></a>
**Explain it in your own words · E-L24-01** · *open answer*

Marta asked you: “If you get a command wrong, does it break?”. Answer her in 5–7 lines, using the terms configuration in use, saved configuration, and `no`.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that a wrong command changes only the **configuration in use**, not the hardware;
- says that you can undo almost any command by typing it with **`no`** in front;
- explains that until you save, the **saved configuration** stays as it was, and a restart brings it back;
- warns that a wrong command on a working network can still interrupt the service, and that this is why you work on the test bench.

**Example:** “The switch doesn't break: a wrong command only changes the configuration it is working with right now. You can undo almost any command by typing it again with ‘no’ in front. And until I save, the switch keeps the good configuration safe: if I make a mess, I restart it without saving and it goes back to how it was. The real risk is a different one: a mistake on a switch that people are using can leave someone without a network for a few minutes. That's why we're trying everything out here, on the small table, while the old network keeps working.”

</details>

---

<a id="l24_r2"></a>
## Summary

- **IOS** (and the newer **IOS XE**) is the operating system of Cisco devices; the command line is almost the same.
- Memories: **ROM** (startup), **flash** (IOS file), **NVRAM** (**startup-config**, kept), **RAM** (**running-config**, lost without power).
- The first access is through the **console**: console cable (RJ-45 ↔ DB-9, often with a USB adapter, or a USB port), terminal at **9600 8N1**. It is **out-of-band** access. Answer `no` to the initial dialog.
- Modes: **user EXEC** `>` → `enable` → **privileged EXEC** `#` → `configure terminal` → **global configuration** `(config)#` → `interface …` / `line …`. `exit` goes up one level, `end` or Ctrl+Z return to `#`, `disable` returns to `>`. `do` runs an EXEC command from configuration mode.
- Help: `?`, `sh?`, `show ?`, Tab, abbreviations, arrow keys for the history, `--More--`. Errors: *Invalid input*, *Incomplete command*, *Ambiguous command*, *Translating…* (avoid it with `no ip domain-lookup`).
- Every command takes effect **right away** in the running-config. **`copy running-config startup-config`** (or `write memory`) saves. `no` in front of a command undoes it. `reload` restarts; `erase startup-config` + `reload` (answering **no** to `Save?`) returns the switch to its factory state.
- `show version`: version, uptime, IOS file, ports, model. `show running-config` and `show startup-config`: the two configurations.

---

<a id="l24_v"></a>
## 24.9 Lesson quiz

Twelve questions; the last four review L06, L10, L12, and L22. Write down how sure you are, then check your answers in section 24.10.

<a id="v-l24-01"></a>
### V-L24-01 · single choice

The prompt is `Switch#`. Which mode are you in?

- **A.** User EXEC
- **B.** Privileged EXEC
- **C.** Global configuration
- **D.** Interface configuration

<a id="v-l24-02"></a>
### V-L24-02 · put in order

Starting from `Switch>`, put the commands in order to give the switch a name and save it.

- **A.** `copy running-config startup-config`
- **B.** `hostname SW-TEST`
- **C.** `enable`
- **D.** `end`
- **E.** `configure terminal`

<a id="v-l24-03"></a>
### V-L24-03 · single choice

What does `show ?` display, with the space before the question mark?

- **A.** The words that can come after `show`.
- **B.** The commands that start with “show”.
- **C.** A detailed explanation of the `show` command.
- **D.** The last `show` commands you typed.

<a id="v-l24-04"></a>
### V-L24-04 · read an output

What happened, and how do you fix it?

```
Switch(config)#show interfaces
               ^
% Invalid input detected at '^' marker.
```

- **A.** The command does not exist on this switch model.
- **B.** The switch has no configured interfaces.
- **C.** A piece is missing: you have to type the name of the interface.
- **D.** `show` is an EXEC command: leave with `end` or type `do show interfaces`.

<a id="v-l24-05"></a>
### V-L24-05 · true or false, with reasons

“`copy startup-config running-config` is another way to save the configuration.”

<a id="v-l24-06"></a>
### V-L24-06 · multiple choice (more than one correct answer)

The switch loses power. What is lost? Select all the correct answers.

- **A.** A name changed with `hostname` and never saved.
- **B.** The IOS file in flash.
- **C.** The MAC address table.
- **D.** The startup-config.
- **E.** The ARP table.

<a id="v-l24-07"></a>
### V-L24-07 · scenario

In privileged EXEC you type `sohw` by mistake. The terminal freezes for a few seconds with a message that starts with `Translating "sohw"`. Why does this happen? How do you stop it from happening again?

<a id="v-l24-08"></a>
### V-L24-08 · open answer

The switch will soon have an address and SSH access. Why is the console still important? What does it mean to say that it is “out-of-band” access?

<a id="v-l24-09"></a>
### V-L24-09 · review L06 · single choice

A port is called `FastEthernet0/5`. What is its maximum speed?

- **A.** 10 Mbit/s
- **B.** 100 Mbit/s
- **C.** 1 Gbit/s
- **D.** 10 Gbit/s

<a id="v-l24-10"></a>
### V-L24-10 · review L10 · single choice

The uplink slots on the new switch are empty and accept SFP modules. You want to connect one of them to another switch at 1 Gbit/s over multimode fiber, 200 m away. What do you insert at the two ends?

- **A.** A 1000BASE-SX SFP module
- **B.** A 10GBASE-LR SFP+ module
- **C.** A console cable
- **D.** A 1000BASE-SX SFP module at one end and a 1000BASE-LX one at the other

<a id="v-l24-11"></a>
### V-L24-11 · review L12 · read an output

In `show mac address-table` you find the line `1    0060.2f84.7c11    DYNAMIC     Fa0/2`. What does `DYNAMIC` mean, and what does `Fa0/2` tell you?

<a id="v-l24-12"></a>
### V-L24-12 · review L22 · single choice

In the next lesson you will connect to the switch remotely with SSH. Which transport protocol and which port does SSH use?

- **A.** UDP, port 22
- **B.** TCP, port 23
- **C.** TCP, port 22
- **D.** TCP, port 443

---

<a id="l24_s"></a>
## 24.10 Explained solutions

<a id="s-v-l24-01"></a>
### Solution V-L24-01

**Correct answer: B.**

- **A.** User EXEC has the prompt `>`.
- **B.** Correct: the `#` without parentheses is privileged EXEC.
- **C.** Global configuration shows `(config)#`.
- **D.** Interface configuration shows `(config-if)#`.

Reread [24.4](#l24_4).

<a id="s-v-l24-02"></a>
### Solution V-L24-02

**Correct order: C, E, B, D, A.** `enable`, `configure terminal`, `hostname SW-TEST`, `end`, `copy running-config startup-config`. Saving is an EXEC command: you do it after returning to `#`.

<a id="s-v-l24-03"></a>
### Solution V-L24-03

**Correct answer: A.**

- **A.** Correct: with the space, IOS lists the next piece of the command.
- **B.** That is what `sh?` does, without a space.
- **C.** IOS help gives one-line descriptions, not detailed explanations.
- **D.** You bring back the command history with the up arrow or with `show history`.

Reread [24.5](#l24_5).

<a id="s-v-l24-04"></a>
### Solution V-L24-04

**Correct answer: D.**

- **A.** The command exists, but in the EXEC modes.
- **B.** The interfaces are always there; the problem is the mode.
- **C.** A missing piece would give `% Incomplete command`, not `Invalid input`; and `show interfaces` on its own is valid.
- **D.** Correct: the prompt `(config)#` says that you are in global configuration.

Reread [24.4](#l24_4).

<a id="s-v-l24-05"></a>
### Solution V-L24-05

**False.** The command copies **from** the saved configuration **to** the one in use: it does the opposite of saving. Also, it does not replace the running-config: it **merges** the saved configuration into it. To save, you use `copy running-config startup-config`: the first name is the source, the second is the destination.

<a id="s-v-l24-06"></a>
### Solution V-L24-06

**Correct answers: A, C, E.**

- **A.** Correct: it was only in the running-config, in RAM.
- **B.** Flash keeps its files without power.
- **C.** Correct: the MAC address table is in RAM and is rebuilt as the switch learns again (L12).
- **D.** The startup-config is in NVRAM, which is not erased.
- **E.** Correct: the ARP table is in RAM too.

<a id="s-v-l24-07"></a>
### Solution V-L24-07

In an EXEC mode, a word that is not a command is taken for the **name of a computer** to connect to; IOS tries to translate it with DNS and waits for an answer that never comes. Just wait a few seconds (sometimes Ctrl+Shift+6 shortens the wait). You avoid it with **`no ip domain-lookup`** in global configuration (and then you save). Reread [24.5](#l24_5).

<a id="s-v-l24-08"></a>
### Solution V-L24-08

The console does not depend on the network: it works even if the switch has no address, if the network is down, or if a wrong command has blocked remote access (for example after a mistake with users or addresses). This is exactly what “out-of-band” means: the management path does not go through the network you are managing. A good answer mentions at least the “I locked myself out” case and the first startup.

<a id="s-v-l24-09"></a>
### Solution V-L24-09

**Correct answer: B.**

- **A.** 10 Mbit/s is the speed of the original Ethernet.
- **B.** Correct: FastEthernet is the name of 100 Mbit/s ports.
- **C.** 1 Gbit/s is GigabitEthernet.
- **D.** 10 Gbit/s is TenGigabitEthernet.

Reread [6.4 in L06](L06_velocita_e_misure.md#l06_4).

<a id="s-v-l24-10"></a>
### Solution V-L24-10

**Correct answer: A.**

- **A.** Correct: SFP for 1 Gbit/s, SX for multimode, which reaches about 550 m at 1 Gbit/s. The same type of module at both ends.
- **B.** SFP+ LR is for 10 Gbit/s over single-mode: wrong speed and wrong fiber.
- **C.** The console cable does not go into the uplink ports and does not carry traffic.
- **D.** The two ends must match: SX with SX.

Reread [10.6 in L10](L10_fibra_e_moduli.md#l10_6).

<a id="s-v-l24-11"></a>
### Solution V-L24-11

`DYNAMIC` means that the switch **learned** that MAC address from frames, by reading the source MAC address; `Fa0/2` is the port where those frames came in, so it is the port that leads to the device with MAC address `0060.2f84.7c11`. Reread [12.7 in L12](L12_switch.md#l12_7).

<a id="s-v-l24-12"></a>
### Solution V-L24-12

**Correct answer: C.**

- **A.** SSH needs a reliable connection: it uses TCP.
- **B.** Port 23 is Telnet, which gives access in clear text.
- **C.** Correct.
- **D.** Port 443 is HTTPS.

Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

---

<a id="l24_k"></a>
## 24.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L24-01 | Terminal settings for the Cisco console? | 9600 bit/s, 8 data bits, no parity, 1 stop bit, no flow control (9600 8N1) |
| K-L24-02 | Where are the running-config and the startup-config? | Running in RAM (lost); startup in NVRAM (kept) |
| K-L24-03 | Prompts of the main modes? | `>` user EXEC; `#` privileged EXEC; `(config)#` global; `(config-if)#` interface; `(config-line)#` line |
| K-L24-04 | `exit` or `end`: what is the difference? | `exit` goes up one level; `end` (or Ctrl+Z) returns straight to privileged EXEC |
| K-L24-05 | `sh?` or `show ?`: what is the difference? | Without a space: words that start that way. With a space: what can come next |
| K-L24-06 | How do you save the configuration? | `copy running-config startup-config` (or `write memory`) |
| K-L24-07 | How do you undo a configuration command? | Type it again with `no` in front |
| K-L24-08 | How do you return to the factory state? | `erase startup-config`, then `reload`, answering no to `Save?` |
| K-L24-09 | How do you avoid the “Translating…” freeze after a typo? | `no ip domain-lookup` in global configuration |
| K-L24-10 | How do you run a `show` command from configuration mode? | With `do` in front: `do show running-config` |

---

<a id="l24_f"></a>
## Lesson sources

- Cisco, *Security Configuration Guide, Cisco IOS XE Cupertino 17.7.x (Catalyst 9500 Switches)*, chapter *Controlling Switch Access with Passwords and Privilege Levels* (mandatory *enable* password at first startup).
- Cisco, *Command Reference, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*, *Using the Command-Line Interface* (modes, help, error messages), and *System Management Configuration Guide, Cisco IOS XE 17.x*, *Managing Configuration Files*.
- Cisco, *System Management Configuration Guide, Cisco IOS XE Everest 16.5.1a (Catalyst 9300 Switches)*, chapter *Working with the Flash File System* (NVRAM as a section of flash). https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/16-5/configuration_guide/sys_mgmt/b_165_sys_mgmt_9300_cg/working_with_the_flash_file_system.html.
- Cisco, *Catalyst 2960 Switch Getting Started Guide* (2006; console port, 9600 8N1 settings) and *Catalyst 2960 Switch Hardware Installation Guide* (2008; initial dialog).
- Cisco, *Cisco Catalyst 9200 Series Switches Hardware Installation Guide* (July 19, 2022; RJ-45 and USB console ports), as an example of a 24-port IOS XE switch with PoE.
- Cisco Networking Academy, Packet Tracer: 2960-24TT model, console cable, PC terminal, output of `show version` and `show running-config`.
- Cisco, official exam topics for 200-301 v2.0: objective 2.4.

The outputs are those of Packet Tracer's 2960, shortened with `…`: version numbers, bytes, and times change with the version of the program and of the device. The Lanzi case is fictional.

---

[← Lesson 23 · The client: configuring and checking](L23_client.md) · [Contents](../README.md#contents) · [Lesson 25 · Basic configuration and SSH access →](L25_configurazione_base_ssh.md)
