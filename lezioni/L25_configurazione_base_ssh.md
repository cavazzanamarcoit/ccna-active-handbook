<a id="l25"></a>
# Lesson 25 · Basic configuration and SSH access

*Part IV · Hands on the devices*

| | |
| --- | --- |
| **Time** | About two hours. The natural break is after section 25.4. |
| **You need** | Your notebook, Packet Tracer, and the file `L24_primo_switch.pkt` from activity A-L24-01. |
| **Before this lesson** | [L24 First meeting with Cisco IOS](L24_ios.md) (modes, saving). You also need the SSH and Telnet ports from [22.5 in L22](L22_tcp_udp.md#l22_5) and the management network from the plan in [17.4 in L17](L17_subnetting_3.md#l17_4). |
| **CCNA v2.0 exam** | 4.1: configuring devices with **local users** for management (the AAA part, with central servers, is in L54). 2.1.d: the switch's virtual interface (**SVI**). This is also the starting configuration for almost every simulation on the exam. |

**By the end of this lesson, you will be able to:**

1. protect access with **`enable secret`**, **local users**, and `login local`, and explain the **limits** of `service password-encryption`;
2. write a warning **banner** and set `exec-timeout` and `logging synchronous`;
3. give the switch a **management address** on an SVI in VLAN 99, with **`ip default-gateway`**;
4. turn on **SSH version 2** (domain name, RSA keys, `vty` lines) and close the door to Telnet;
5. check your work with `show running-config`, `show ip interface brief`, `show ip ssh`, `show users`, and a test login.

---

<a id="l25_1"></a>
## 25.1 Today's problem: “nobody gets into the switch”

The day after your first meeting with the switch, Marta brings it up again. Yesterday she saw something she did not like: you connected the light blue cable, pressed Enter, typed `enable`, and the switch gave you the prompt with the `#`. No password, no questions.

> “So anyone who walks into the office with that little cable can do whatever they want with our switch? Once it is in service, everything will go through it: the shop software, the invoices, the cameras. Nobody gets into the switch except you two.”

The technician adds a request: once the switch is in the cabinet, it should be possible to manage it **from the technician's laptop**, over the network, without bringing the cable every time. “But not in plaintext”, the technician says, with a look that suggests you should know what that means.

Today you will close the doors of the switch, one by one, and open just one, a secure one.

<a id="l25_p"></a>
### Take a guess

<a id="p-l25-01"></a>
**Take a guess · P-L25-01** · *prediction*

The technician logs in to the switch over the network with **Telnet** and types a password. A snoop on the same network records the traffic with a program like the one in L20. What does the snoop see?

- **A.** Nothing: Cisco devices always encrypt passwords.
- **B.** The password in plaintext, letter by letter, and all the commands.
- **C.** Only that there was a connection on port 22.
- **D.** The password, but in its encrypted “type 7” form.

<a id="p-l25-02"></a>
**Take a guess · P-L25-02** · *prediction*

After the command `service password-encryption`, a password appears in the configuration like this: `password 7 0804544F040909125F24020833660829317870`. How well is it protected?

- **A.** Very well: unless you know the password, you cannot get back to the text.
- **B.** Not at all: it is the password written letter by letter in hexadecimal.
- **C.** As well as the `enable secret` password.
- **D.** Poorly: you cannot read it at a glance, but it can be decrypted in an instant.

The answers will come in sections 25.3 and 25.6.

<a id="l25_r"></a>
### What you need to know already

<a id="r-l25-01"></a>
**Quick check · R-L25-01**

Starting from `SW1-OFFICE>`, which commands take you to global configuration? What does the prompt look like then?

<details>
<summary>Feedback</summary>

`enable` and then `configure terminal`: the prompt becomes `SW1-OFFICE(config)#`. Reread [24.4 in L24](L24_ios.md#l24_4).

</details>

<a id="r-l25-02"></a>
**Quick check · R-L25-02**

Which transport protocol and which port do Telnet and SSH use?

<details>
<summary>Feedback</summary>

Both use **TCP**: Telnet on port **23**, SSH on port **22**. Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

</details>

<a id="r-l25-03"></a>
**Quick check · R-L25-03**

In the garage's VLSM plan, what is the **management** network, and which address is the gateway?

<details>
<summary>Feedback</summary>

`192.168.10.224/28`, and the gateway is the first host, **`192.168.10.225`**. The hosts go from `.225` to `.238`; the broadcast is `.239`. Reread [17.4 in L17](L17_subnetting_3.md#l17_4).

</details>

---

<a id="l25_2"></a>
## 25.2 The ways into a switch

Before you fit the locks, it helps to count the doors. There are three ways to get in and control a switch.

- **The console**, which you already know: in IOS it is the **line** `line console 0`.
- **Remote access**, over the network, with Telnet or SSH. Each remote session occupies one **virtual line** (*vty*, *virtual teletype*). The 2960 has sixteen of them, numbered from 0 to 15: that is why the running-config in L24 contained `line vty 0 4` and `line vty 5 15`. Sixteen lines mean at most sixteen remote sessions at the same time (with SSH, the 2960 stops earlier, at five).
- **Privileged EXEC**: this is not a physical way in, but an inner door. Whoever comes in from the console or remotely lands at `>`; to get to `#`, where everything can be changed, you need `enable`.

<a id="t-l25-01"></a>
**Table 25.1 · T-L25-01** · the ways in and their locks

| Way in | Where you configure it | New switch | After this lesson |
| --- | --- | --- | --- |
| Console | `line console 0` | anyone with the cable gets in, with no password | username and password (`login local`) |
| Remote access | `line vty 0 15` | nobody: the switch has no address, and the lines ask for a password that does not exist | only **SSH**, with username and password |
| Privileged EXEC | `enable secret` | typing `enable` is enough | you need the enable password |

So there are two locks, one after the other: **who you are** (at the way in) and **whether you may make changes** (at `enable`). It looks like a complication, but it is useful: later on, you will be able to give someone “look only” access without giving them the power to change anything.

> **Under the hood · Privilege levels.** IOS has sixteen privilege levels, from 0 to 15. User EXEC is level **1**, privileged EXEC is level **15**. `enable` means “take me to 15”. You can give a user an intermediate level, or let them start directly at 15 (`username … privilege 15 …`); in this lesson we leave users at level 1, so the `enable secret` remains a second lock.

---

<a id="l25_3"></a>
## 25.3 Passwords: `enable secret`, the console, and plaintext

**A word about the passwords in this book.** All the passwords in this lesson are **examples**: `Example-Only-Lab-1`, `Example-Only-Lab-2`, and so on. They are for the lab only. On a real device, use long passwords, different for each device and each person, kept in a password manager, and **never** use the ones from a book.

**The enable password.** There are two commands, an old one and the right one.

- `enable password …` saves the password **in plaintext** in the configuration: anyone who sees the running-config, or a backup of it, can read it.
- `enable secret …` saves only a **hash** of the password: a kind of fingerprint calculated with a one-way function (the same idea as the FCS in L11, but designed so that nobody can work backward from it). When you type `enable`, IOS calculates the hash of what you enter and compares the two.

If both are present, **`enable secret` wins**, and IOS ignores the other one. Always use `enable secret`, and only that.

```
SW1-OFFICE(config)#enable secret Example-Only-Lab-1
```

In the running-config it looks like this (the hash is shortened):

```
enable secret 5 $1$…
```

The number after `secret` is the **type** of hash: **5** is an MD5 hash, the one you see in Packet Tracer and on older IOS versions; recent versions of IOS XE usually use type **9** (*scrypt*), which is much more resistant to guessing.

**The console password.** You configure it on the line:

```
SW1-OFFICE(config)#line console 0
SW1-OFFICE(config-line)#password Example-Only-Lab-2
SW1-OFFICE(config-line)#login
SW1-OFFICE(config-line)#exec-timeout 5 0
SW1-OFFICE(config-line)#logging synchronous
SW1-OFFICE(config-line)#exit
```

- `password` sets the password; **`login`** tells the line to **ask for it**. Without `login`, the password is there, but the line never asks for it: this is the most common mistake.
- `exec-timeout 5 0` closes the session after **5 minutes and 0 seconds** with no activity, so a console left open is not available to the first person who walks by. (If you do not set anything, the default is 10 minutes. `exec-timeout 0 0` would mean “never”: avoid it.)
- `logging synchronous` stops log messages from cutting the command you are typing in half: after a message, IOS prints your line again.

**The problem with plaintext.** Look at how the console now appears in the running-config:

```
line con 0
 exec-timeout 5 0
 password Example-Only-Lab-2
 logging synchronous
 login
```

Anyone who sees the screen or a backup of the configuration can read the password. That is why there is a global command:

```
SW1-OFFICE(config)#service password-encryption
```

From then on, the plaintext passwords in the configuration (line passwords, `enable password`, users created with `password`) are **obfuscated**, that is, disguised:

```
line con 0
 exec-timeout 5 0
 password 7 0804544F040909125F24020833660829317870
 logging synchronous
 login
```

Here is the answer to **P-L25-02**: it is **D**. “Type 7” is an encoding with a key that is **known to everyone**: it only protects you from someone looking at the screen over your shoulder. Any number of programs, or even a web page, will turn it back into plaintext in an instant. It is not true that you cannot get back to the text without the password (**A**): the key for doing so has been public for decades. It is not the same protection as `enable secret` (**C**), which is a one-way hash. And it is not the password written letter by letter in hexadecimal (**B**): there is some obfuscation, but it is extremely weak.

<a id="t-l25-02"></a>
**Table 25.2 · T-L25-02** · how a password can appear in the configuration

| In the configuration | What it is | How much it protects |
| --- | --- | --- |
| `password Example-Only-Lab-2` | **type 0**: plaintext | not at all |
| `password 7 0804…` | **type 7**: obfuscated by `service password-encryption` | hardly at all: it can be decrypted at once |
| `secret 5 $1$…` | **type 5**: MD5 hash | fairly well, but it is no longer the best choice |
| `secret 9 $9$…` | **type 9**: scrypt hash (recent IOS XE) | the best of these |

> **Common mistake · “I turned on password encryption, so I'm safe”.** `service password-encryption` changes nothing about what travels over the network, and it does not make passwords strong: it only makes them unreadable at a glance. Use it, because it costs nothing, but the real protection comes from `secret`, from long passwords, and from SSH.

<a id="q-l25-01"></a>
**Stop and try · Q-L25-01** · *single choice*

The configuration contains both `enable password Example-Only-Lab-8` and `enable secret Example-Only-Lab-1`. You type `enable`: which password lets you in?

- **A.** Either one: IOS tries them both.
- **B.** Only `Example-Only-Lab-8`, because `enable password` is older and takes precedence.
- **C.** Only `Example-Only-Lab-1`, the one from `enable secret`.
- **D.** Neither: with two different passwords, IOS blocks privileged EXEC.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** IOS does not try them both: if `enable secret` exists, the other one is ignored.
- **B.** It is the other way around: the older command is the one that loses.
- **C.** Correct: `enable secret` always takes precedence.
- **D.** Nothing is blocked: only one of the two counts. It is still a good idea to delete the other one with `no enable password`.

</details>

<a id="q-l25-02"></a>
**Stop and try · Q-L25-02** · *multiple choice (more than one correct answer)*

What does `service password-encryption` do? Select all the correct answers.

- **A.** It obfuscates plaintext line passwords with type 7.
- **B.** It encrypts Telnet traffic.
- **C.** It makes the passwords in a configuration backup unreadable at a glance.
- **D.** It turns `enable secret` into a stronger hash.
- **E.** It protects you from people who know how to decrypt type 7.

<details>
<summary>Feedback</summary>

**Correct answers: A, C.**

- **A.** Correct.
- **B.** It does not touch the traffic: Telnet stays in plaintext (25.6).
- **C.** Correct, but only at a glance.
- **D.** `enable secret` is already a hash, and it is not touched.
- **E.** Type 7 can be decrypted with tools that anyone can get.

</details>

---

<a id="l25_4"></a>
## 25.4 Local users

A shared password has two flaws. Anyone who knows it can pass it on, and if someone makes a mess, you do not know who it was. It is better for each person to log in with **their own name** and **their own password**. The switch keeps a small list of **local users**, meaning users written in its own configuration.

```
SW1-OFFICE(config)#username tech secret Example-Only-Lab-3
SW1-OFFICE(config)#username student secret Example-Only-Lab-4
```

One user for the technician and one for you (the name `student` was the technician's idea of a joke). Here too, use **`secret`**, not `password`: with `password`, the user's password would be saved in plaintext, or at best as type 7.

Then you tell the line to ask for the **name and password** of a local user instead of the line password. The command is **`login local`**:

```
SW1-OFFICE(config)#line console 0
SW1-OFFICE(config-line)#login local
SW1-OFFICE(config-line)#no password
SW1-OFFICE(config-line)#end
```

With `login local`, the line password is no longer needed: you remove it with `no password`, so that no useless lock is left in the configuration. The next time you log in from the console, the switch asks:

```
User Access Verification

Username: student
Password:
SW1-OFFICE>enable
Password:
SW1-OFFICE#
```

The password does not appear while you type it: that is normal. First comes `student` with its password, then the `enable secret`.

<a id="t-l25-03"></a>
**Table 25.3 · T-L25-03** · what a line asks for

| On the line | What happens at login |
| --- | --- |
| nothing (neither `login` nor `password`) | you get in **with no questions asked**: this is the factory state of the console. The `vty` lines have `login` by default; removing it with `no login` would open remote access to anyone |
| `password …` without `login` | the password is there, but the line **never asks for it** |
| `login` without `password` | the console warns you that login stays disabled until there is a password; a remote session is closed with `Password required, but none set` |
| `password …` and `login` | it asks for the line password, the same for everyone |
| `login local` | it asks for the **username and password** of a local user |

> **Common mistake · Locking yourself out.** If you put `login local` on the console **before** creating the users, and then log out, the switch will ask for a name that does not exist when you come back. If you had not saved yet, you can get out of it: turn the power off and on, and the switch starts again from the earlier configuration (L24). If you had saved, the only way left is a password recovery procedure, which means restarting the switch and interrupting its startup. The safe order is: **create the user**, turn on `login local`, **test** the login with a second session (or with `exit` and a new login from the console while the technician watches), and **only then** save.

> **In the real world · One list on every device?** With three switches, a list of users on each one is manageable. With thirty, it becomes a nightmare: every time someone changes a password or leaves the company, you have to go through them all. That is why larger networks use a central user server (**AAA**, with TACACS+ or RADIUS) and keep only one local emergency user on the device, for when the server does not answer. It is what you and the technician will do for the outside consultant in L54.

<a id="q-l25-03"></a>
**Stop and try · Q-L25-03** · *scenario*

The console line has `password Example-Only-Lab-2` and nothing else. The user `tech` exists. The technician connects the cable and presses Enter: what does the switch ask for? And what do you have to configure on the line to make it ask for a username?

<details>
<summary>Feedback</summary>

**Nothing**: without `login`, the password is there, but the line never asks for it, and the technician goes straight to `SW1-OFFICE>`. To make the switch ask for the user's name and password, you need **`login local`** under `line console 0` (and it is best to remove the line password with `no password`). Reread table 25.3.

</details>

> **Break.** If you need one, stop here and save the lab. When you come back, say out loud: why `secret` and not `password`, what `login local` does, and why type 7 is not real protection.

---

<a id="l25_5"></a>
## 25.5 An address for the switch: the management SVI

To be reachable over the network, the switch needs an **IP address**, like any other host. But on which port? Remember L12: a switch forwards frames by looking at MAC addresses, and it does not need an IP address to do that. Its access ports are **Layer 2** ports, and they do not have addresses.

So the address goes on a **virtual** interface, one that does not correspond to any physical port: the **SVI** (*Switch Virtual Interface*). It is as if there were a small host inside the switch, connected to one of its networks.

**A bridge to VLANs.** Which network? Here we need an idea that you will study properly in L27: a **VLAN** is a **separate** local network, created inside the switch. The ports in a VLAN can talk to each other, but not to the ports in another VLAN, as if they were on different switches. Each VLAN has a number. By default, all ports are in **VLAN 1**, and that is why you saw an interface called `Vlan1` in L24: it is the SVI for VLAN 1.

The plan from L17 sets aside a separate network for managing the devices, `192.168.10.224/28`, away from the users: it is **VLAN 99, MGMT**. Separating management is good practice: the users' PCs, even if they are infected with a hostile program, cannot easily reach the network devices. VLAN 1, which switches all over the world use by default, is best not used for management; you will learn more about the reasons in L27 and L28.

In the plan, the technician has already assigned the addresses for this network: `SW1-OFFICE` gets **`192.168.10.226/28`**, and the gateway is the first host, **`192.168.10.225`**. On the test bench, the technician connects a laptop to port **`FastEthernet0/22`**, with the address `192.168.10.233/28`.

There are three steps: create the VLAN, put the laptop's port in the VLAN, and give the SVI its address.

```
SW1-OFFICE(config)#vlan 99
SW1-OFFICE(config-vlan)#name MGMT
SW1-OFFICE(config-vlan)#exit
SW1-OFFICE(config)#interface FastEthernet0/22
SW1-OFFICE(config-if)#description Management - technician's laptop (test bench)
SW1-OFFICE(config-if)#switchport mode access
SW1-OFFICE(config-if)#switchport access vlan 99
SW1-OFFICE(config-if)#exit
SW1-OFFICE(config)#interface vlan 99
SW1-OFFICE(config-if)#description SW1 management
SW1-OFFICE(config-if)#ip address 192.168.10.226 255.255.255.240
SW1-OFFICE(config-if)#no shutdown
SW1-OFFICE(config-if)#exit
SW1-OFFICE(config)#ip default-gateway 192.168.10.225
```

Here is what you did, line by line:

- `vlan 99` creates the VLAN and takes you to `(config-vlan)#`; `name MGMT` gives it a readable name.
- On port `FastEthernet0/22`: `description` is a label for humans (you will see it again in L26); `switchport mode access` says that the port serves a single end device; `switchport access vlan 99` puts it in VLAN 99. The precise meaning of these commands is in L27; for now, the idea is enough.
- `interface vlan 99` creates the SVI; `ip address` gives it an address and a **mask** (`/28` = `255.255.255.240`, L15); **`no shutdown`** turns it on.
- `ip default-gateway` tells the switch **where to send** packets for networks other than its own, exactly like the gateway on a PC (L13). Without it, the switch would answer only the hosts on its management network.

When the SVI comes up, the switch announces it:

```
%LINK-5-CHANGED: Interface Vlan99, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan99, changed state to up
```

**When an SVI is really active.** An SVI works only if three conditions are all true: the **VLAN exists**, at least one **port in that VLAN is up** (here `Fa0/22`, with the laptop on and connected), and the SVI **is not shut down** (`no shutdown`). You check it with `show ip interface brief`, a command you will use every day:

```
SW1-OFFICE#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/1        unassigned      YES unset  down                  down
…
FastEthernet0/22       unassigned      YES unset  up                    up
…
Vlan1                  unassigned      YES unset  administratively down down
Vlan99                 192.168.10.226  YES manual up                    up
```

For each interface you see the IP address, how it was assigned (`manual`, by hand), and two states. **Status** tells you whether the interface is on and connected, **Protocol** whether it really works. `administratively down` means “turned off with `shutdown`”: it is `Vlan1`, which we do not use. The combinations of these two states are the heart of L26. (In Packet Tracer the *Method* column may show `manual` even for interfaces with no address, and the order of the lines may be different.)

If the laptop's port were disconnected, `Vlan99` would show **`up` / `down`**: turned on, but with no active port in its VLAN.

> **Under the hood · Why `ip default-gateway` and not a route.** A Layer 2 switch does not route: it does not choose paths for others, it only needs to know where to send its **own** replies. That is exactly what `ip default-gateway` is for, and it is used as long as the switch does no routing. On Layer 3 switches with routing turned on (L36), you use a default route instead, which you will see in L37.

**Is the gateway there today?** No: `192.168.10.225` will be the address of the router, which arrives in L34 and starts working for the VLANs in L36. You configure it now because it is part of the plan and because, when the router arrives, the switch will be ready. Meanwhile, on the test bench, the technician's laptop is on the **same network** as the switch and does not need the gateway to reach it.

<a id="q-l25-04"></a>
**Stop and try · Q-L25-04** · *read an output*

The technician has disconnected the laptop to take it out to the car. You type `show ip interface brief` and see:

```
Vlan99                 192.168.10.226  YES manual up                    down
```

What is the most likely explanation?

- **A.** The IP address is wrong.
- **B.** No port in VLAN 99 is up.
- **C.** `ip default-gateway` is missing.
- **D.** The SVI was turned off with `shutdown`.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** A wrong address does not change the state of the interface: the SVI would be `up/up` with the wrong address.
- **B.** Correct: the only port in VLAN 99 was `Fa0/22`, and the laptop has been disconnected.
- **C.** The gateway is for reaching other networks; it has no effect on the state of the SVI.
- **D.** In that case you would see `administratively down`.

</details>

<a id="cg-l25-01"></a>
**Guided case · CG-L25-01** · the management addresses of the other switches

The garage's plan includes two more switches, still to come: `SW2-STOREROOM` (L28) with `.227` and `SW3-GARAGE` (L30) with `.228`, both on the network `192.168.10.224/28`. Fill in the blanks.

1. The mask to type in `ip address` is **____**.
2. On `SW2-STOREROOM`, the command on the SVI is `ip address` **____** **____**.
3. The command for the gateway, the same on all three switches, is **____**.
4. The highest address you can give to a device on this network is **____**; the broadcast is **____**.
5. The technician suggests giving `SW3-GARAGE` the address `192.168.10.240`, “because it is a nice round number”. Does it work? **____**

<details>
<summary>Feedback</summary>

1. `/28` → **255.255.255.240** (28 ones: three whole octets plus 4 bits, 128 + 64 + 32 + 16 = 240).
2. `ip address 192.168.10.227 255.255.255.240`.
3. `ip default-gateway 192.168.10.225`.
4. The block has 16 addresses, from `.224` to `.239`: the last host is **`.238`**, the broadcast **`.239`**.
5. **No**: `.240` is outside the block `.224`–`.239`. It is the first address of the next block, which in the L17 plan is the **link** `192.168.10.240/30` between the garage and the body shop. Also, with the `/28` mask, `.240` is the **network** address of that block, not a host address: IOS would reject the `ip address` command. Reread [15.6 in L15](L15_subnetting_1.md#l15_6).

</details>

---

<a id="l25_6"></a>
## 25.6 SSH: remote access, but encrypted

There are two protocols for logging in remotely.

- **Telnet** (TCP, port 23) was born when networks were small and trusted: it sends **everything in plaintext**, passwords included.
- **SSH** (*Secure Shell*, TCP, port 22) does the same job, but it **encrypts** the session from start to finish. Before any password is sent, the client and the server agree on a secret key that nobody can work out by watching the traffic; after that, everything travels encrypted. The server also presents a **public key** of its own, which lets the client recognize it on later connections.

Here is the answer to **P-L25-01**: it is **B**. With Telnet, anyone who records the traffic sees the password **letter by letter** and every command, because nothing is encrypted. Cisco devices do not encrypt normal Telnet traffic (**A**): Telnet, as it is normally used, sends everything in plaintext. Port 22 (**C**) belongs to SSH; with Telnet you would see port 23, and all the contents. Type 7 (**D**) is only about how the password is written in the configuration, not how it travels.

<a id="f-l25-01"></a>
**Figure 25.1**

![With Telnet, the username, password, and commands travel in plaintext, and anyone who intercepts the traffic can read them. With SSH, the client and the server agree on a key, the switch identifies itself with its public key, and from then on anyone who intercepts the traffic sees only encrypted data.](../figure/L25/F-L25-01.svg)

Telnet and SSH compared: with Telnet, an eavesdropper reads passwords and commands; with SSH, they see only encrypted data.

**The recipe for SSH.** To turn on SSH in IOS you need a few ingredients, in this order.

<a id="t-l25-04"></a>
**Table 25.4 · T-L25-04** · the ingredients of SSH

| No. | Ingredient | Command | Why |
| --- | --- | --- | --- |
| 1 | a name other than `Switch` | `hostname SW1-OFFICE` | the hostname becomes part of the name of the keys |
| 2 | a domain name | `ip domain-name rossisgarage.example` | this also becomes part of the name of the keys |
| 3 | the RSA keys | `crypto key generate rsa` (2048 bits) | they are the switch's public and private keys; generating them **turns on** SSH |
| 4 | version 2 only | `ip ssh version 2` | version 1 has known weaknesses |
| 5 | the users | `username … secret …` | SSH always asks for a username |
| 6 | the remote lines | `line vty 0 15` with `login local` and `transport input ssh` | remote logins ask for a user and accept **only** SSH |
| 7 | reachability | SVI and `ip default-gateway` (25.5) | without an address, nobody can reach the switch |

The domain name `rossisgarage.example` is the garage's domain in this book: `.example` is a domain reserved for examples, like the documentation addresses. On recent versions of IOS XE, the command is also written `ip domain name` (with a space); the form with the hyphen is still accepted.

Here are steps 2, 3, 4, and 6 on the switch (the hostname and the users are already there):

```
SW1-OFFICE(config)#ip domain-name rossisgarage.example
SW1-OFFICE(config)#crypto key generate rsa
The name for the keys will be: SW1-OFFICE.rossisgarage.example
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 2048
% Generating 2048 bit RSA keys, keys will be non-exportable...[OK]

%SSH-5-ENABLED: SSH 1.99 has been enabled
SW1-OFFICE(config)#ip ssh version 2
SW1-OFFICE(config)#line vty 0 15
SW1-OFFICE(config-line)#login local
SW1-OFFICE(config-line)#transport input ssh
SW1-OFFICE(config-line)#exec-timeout 5 0
SW1-OFFICE(config-line)#logging synchronous
SW1-OFFICE(config-line)#end
```

A few details:

- When it asks for the number of bits, answer **2048**: the suggested 512 is too weak, and SSH version 2 requires at least 768 on older versions, and 2048 on recent versions of IOS XE (from 17.10 or 17.11: the Cisco documents do not agree). In Packet Tracer, the range offered ends at 2048 or goes up to 4096, depending on the model and the version: 2048 is fine in every case. You can also type everything on one line: `crypto key generate rsa modulus 2048` on IOS XE, `crypto key generate rsa general-keys modulus 2048` in recent versions of Packet Tracer.
- The message `SSH 1.99 has been enabled` means that SSH is on and accepts **both** version 1 **and** version 2. `ip ssh version 2` leaves only version 2.
- **`transport input ssh`** is the command that closes the door to Telnet: the remote lines accept only SSH. The default, if you do not set anything, varies between devices and versions; do not rely on it: always type the command.
- The keys do **not** appear in the running-config: IOS keeps them in a hidden part of NVRAM. But they get there only when you save the configuration: if you restart without saving, according to Cisco's documentation you lose the keys too. So at the end, save as always.

**If an ingredient is missing**, IOS tells you, with messages like these (the wording varies a little between versions):

```
Switch(config)#crypto key generate rsa
% Please define a hostname other than Switch.
SW1-OFFICE(config)#crypto key generate rsa
% Please define a domain-name first.
```

**Checking.** `show ip ssh` tells you whether SSH is on and in which version:

```
SW1-OFFICE#show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3
```

On a real device, the output has a few more lines (the authentication methods, the algorithms), sometimes in between these two: look for the line that starts with `SSH Enabled`. Then comes the real test, from the technician's laptop. In the Command Prompt of a Packet Tracer PC you type `ssh -l` followed by the username and the address; on real Windows, macOS, and Linux, the command is `ssh tech@192.168.10.226`.

```
C:\>ssh -l tech 192.168.10.226

Password:

Authorized personnel only.

SW1-OFFICE>
```

Here too, the password does not appear while you type it. The message “Authorized personnel only.” is the banner you will write in 25.7. To close the session and return to the PC's prompt, type `exit`.

The first time you connect with a real SSH client, it asks you to accept the **fingerprint** of the switch's key: if you can, compare it with the one shown on the switch, and then accept it. From the next time on, the client will notice if someone is pretending to be the switch.

Finally, who is connected? `show users` lists the open sessions; the asterisk marks yours:

```
SW1-OFFICE#show users
    Line       User       Host(s)              Idle       Location
*  0 con 0     student    idle                 00:00:00
   1 vty 0     tech       idle                 00:00:41 192.168.10.233
```

And if the technician tries with Telnet, the connection is **refused**: exactly what you wanted.

> **On the exam.** These are classic questions: the ingredients of SSH (non-default hostname, `ip domain-name`, `crypto key generate rsa`, users, `login local`, `transport input ssh`); the difference between `login` and `login local`; `enable secret` versus `enable password`; the limits of `service password-encryption`; an SVI that is `up/down` or a missing `ip default-gateway`. In the simulations, remember to **save**.

<a id="q-l25-05"></a>
**Stop and try · Q-L25-05** · *single choice*

The `vty` lines have `login local`, but not `transport input ssh`. On this device, the lines accept both Telnet and SSH. What is the risk?

- **A.** Someone may log in with Telnet, sending their username and password in plaintext.
- **B.** None: with `login local`, Telnet is encrypted too.
- **C.** SSH may stop working.
- **D.** The switch may ask for the password twice.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: to close Telnet, you need `transport input ssh`.
- **B.** `login local` decides **what** to ask for, not **how** it travels: Telnet stays in plaintext.
- **C.** SSH still works, alongside Telnet.
- **D.** The switch asks for the user's name and password once.

</details>

---

<a id="l25_7"></a>
## 25.7 The complete picture

One final touch is missing: the **banner**, a message shown to anyone who connects.

```
SW1-OFFICE(config)#banner motd # Authorized personnel only. #
```

`motd` stands for *message of the day*. On the console you see it **before** you are asked for a username; with SSH, it usually appears only **after** the password, as in the example in 25.6. (If you want a warning that appears before the password with SSH too, there is `banner login`, which you write in the same way; not all clients show it.) The character `#` acts as the **delimiter**: the message is everything between the first and the second `#`, so it cannot contain that character. In the running-config, IOS shows the delimiter as `^C`. Two pieces of advice: write a **warning**, not a welcome (in many countries a clear warning helps in cases of unauthorized access); and do not put information in the banner that would be useful to an intruder, such as the model or the addresses. It is best to avoid accented letters, which some terminals display badly.

<a id="es-l25-01"></a>
**Worked example · ES-L25-01** · the basic configuration of `SW1-OFFICE`

Here is everything you did in this lesson, in the order that works best on a new switch, starting from the factory configuration. The passwords are examples.

```
enable
configure terminal
 hostname SW1-OFFICE
 no ip domain-lookup
 ip domain-name rossisgarage.example
 enable secret Example-Only-Lab-1
 service password-encryption
 username tech secret Example-Only-Lab-3
 username student secret Example-Only-Lab-4
 banner motd # Authorized personnel only. #
 vlan 99
  name MGMT
 interface FastEthernet0/22
  description Management - technician's laptop (test bench)
  switchport mode access
  switchport access vlan 99
 interface vlan 99
  description SW1 management
  ip address 192.168.10.226 255.255.255.240
  no shutdown
 ip default-gateway 192.168.10.225
 crypto key generate rsa
 ip ssh version 2
 line vty 0 15
  login local
  transport input ssh
  exec-timeout 5 0
  logging synchronous
 line console 0
  login local
  exec-timeout 5 0
  logging synchronous
 end
copy running-config startup-config
```

(The indentation is only for you, to make the blocks visible: IOS ignores it. When `crypto key generate rsa` asks, answer 2048.) The users are created **before** `login local`, and the console is changed only at the end: this is the safe order from 25.4.

Here are the main parts of the resulting running-config, on the 2960 in Packet Tracer (the hashes are shortened):

```
SW1-OFFICE#show running-config
…
service password-encryption
!
hostname SW1-OFFICE
!
enable secret 5 $1$…
!
no ip domain-lookup
ip domain-name rossisgarage.example
!
username tech secret 5 $1$…
username student secret 5 $1$…
!
ip ssh version 2
!
…
interface FastEthernet0/22
 description Management - technician's laptop (test bench)
 switchport access vlan 99
 switchport mode access
!
…
interface Vlan1
 no ip address
 shutdown
!
interface Vlan99
 description SW1 management
 ip address 192.168.10.226 255.255.255.240
!
ip default-gateway 192.168.10.225
!
banner motd ^C Authorized personnel only. ^C
!
line con 0
 exec-timeout 5 0
 logging synchronous
 login local
!
line vty 0 4
 exec-timeout 5 0
 logging synchronous
 login local
 transport input ssh
line vty 5 15
 exec-timeout 5 0
 logging synchronous
 login local
 transport input ssh
!
end
```

How to read it, and what is **not** there:

- `line vty 0 15` has become two blocks, `0 4` and `5 15`, with the same commands: IOS shows them separately, but the result is what you wanted.
- `no shutdown` on the SVI does not appear: it is the normal state, and IOS shows only `shutdown`, when it is present.
- **VLAN 99** does not appear: on switches, VLANs are saved in a file of their own (L27). You can see it with `show vlan brief`.
- The **RSA keys** do not appear: they are saved separately.
- No password is readable: the user and enable passwords are hashes; the console no longer has a line password.

**The reasoning in brief:** first the identity (hostname, domain), then the locks (enable, users), then the address (VLAN, SVI, gateway), then SSH, with the console last. At the end, **save** and **test** from a second session.

<a id="ct-l25-01"></a>
**Your turn · CT-L25-01** · three mistakes in one configuration

*A separate case, with made-up names.* In a small studio, a switch is configured like this (extract). The owner cannot log in with SSH from a laptop that is on **another network**, `10.20.30.0/24`; from the laptops on the management network it is possible to log in, but with Telnet. Find **three** problems and write how to fix them.

```
hostname SW-STUDIO
ip domain-name studio.example
username owner secret 5 $1$…
!
interface Vlan50
 ip address 10.50.0.2 255.255.255.0
!
line vty 0 15
 login local
 transport input telnet
```

The device has 2048-bit RSA keys, and the SVI is `up/up`. The router for the network `10.50.0.0/24` is `10.50.0.1`.

<details>
<summary>Solution</summary>

1. **`transport input telnet`**: the lines accept only Telnet, which is why logins travel in plaintext and SSH is refused. Fix: `transport input ssh`.
2. **`ip default-gateway` is missing**: the switch answers only the hosts on its own network; the laptop on `10.20.30.0/24` never gets a reply. Fix: `ip default-gateway 10.50.0.1`.
3. **`ip ssh version 2` is missing**: SSH would also accept version 1, which is weak. Fix: `ip ssh version 2`.

Other correct observations count too: for example, there is no `enable secret` to be seen (either whoever logs in cannot get to `#`, or the enable password is in plaintext on another line); `service password-encryption` is missing. Then: `copy running-config startup-config`, and a test from a second session before you close the first.

A good answer links each symptom to its cause: “logins are in plaintext” → `transport input`; “no access from the other network” → gateway.

</details>

---

<a id="l25_8"></a>
## 25.8 Lab: closing and opening the doors

<a id="a-l25-01"></a>
**Activity · A-L25-01** · users, management SVI, and SSH in Packet Tracer

1. **The file.** Open `L24_primo_switch.pkt` and save it right away with the name `L25_ssh.pkt`. The switch is already called `SW1-OFFICE` and has `no ip domain-lookup`; the PC is connected to the console.
2. **The technician's laptop.** Add a **Laptop** (under the end devices) and connect it with a copper **straight-through** cable (*Copper Straight-Through*) from its FastEthernet0 port to port **`FastEthernet0/22`** on the switch. On the laptop, go to *Desktop → IP Configuration*: address `192.168.10.233`, mask `255.255.255.240`, gateway `192.168.10.225`.
3. **The locks.** From the console (or the CLI tab), in global configuration: `enable secret`, `service password-encryption`, and the two users, as in ES-L25-01. Check with `show running-config` that no password is readable.
4. **Management.** With the commands from 25.5, create VLAN 99, put `Fa0/22` in VLAN 99, and configure the SVI and the gateway. Wait for the cable's indicator to go from orange to green (about half a minute: the reason is in L30). Go back to privileged EXEC and run `show ip interface brief`: what is the state of `Vlan99`?
5. **The ping.** From the laptop's Command Prompt: `ping 192.168.10.226`.
6. **SSH.** `ip domain-name rossisgarage.example`, `crypto key generate rsa` (2048), `ip ssh version 2`, then the `vty` lines with `login local`, `transport input ssh`, `exec-timeout`, `logging synchronous`. Check with `show ip ssh`.
7. **The banner and the console.** Add the banner; only at the end, on the console, `login local`. Save with `copy running-config startup-config`.
8. **The test.** From the laptop: `ssh -l tech 192.168.10.226`. Type the password for the user `tech`, then `enable` and the enable password. Leave the session open, go back to the switch's console, and run `show users`. When you are done, close the session on the laptop with `exit`: you should see `C:\>` again.
9. **The cross-check.** From the laptop: `telnet 192.168.10.226`.
10. **The console.** From the console's `SW1-OFFICE#` prompt, close the session with `exit` and press Enter: what does the switch ask you for?

<details>
<summary>What to expect</summary>

3. The lines `enable secret 5 …` and `username … secret 5 …` show a hash; in Packet Tracer all type 5 hashes start with the same sequence, because the simulator always uses the same “salt” (a value mixed in with the password before hashing). On a real device every hash is different.
4. `Vlan99  192.168.10.226  YES manual up  up` (if you see `up/down`, check that the laptop really is connected to `Fa0/22` and that the cable's indicator is green; if you see `administratively down`, `no shutdown` is missing). `Vlan1` stays `administratively down`.
5. The ping gets replies. The first packet may be lost while the laptop uses ARP to find `.226`: it is the same routine you saw in L20.
6. `SSH Enabled - version 2.0`.
7. No particular response, apart from `[OK]` after you save. The console session that is already open stays open: the new rule applies from the next login.
8. The password request and the banner (usually in this order); the prompt is `SW1-OFFICE>`, and after `enable` it becomes `SW1-OFFICE#`. In `show users` you see the console session and a `vty 0` line with the user `tech` and the address `192.168.10.233`.
9. The connection is refused: the lines accept only SSH. The exact message depends on your version of Packet Tracer.
10. You see the banner and `Username:`: the console, too, now wants a user.

If SSH does not respond, go through the ingredients in table 25.4 in order: it is almost always a missing piece.

</details>

<a id="a-l25-02"></a>
**Activity · A-L25-02** · a variation with no instructions: the dress rehearsal for the storeroom

`SW2-STOREROOM` will arrive in L28. Do a dress rehearsal without looking at the steps. Work on a **copy**: save the file with the name `L25_prova_sw2.pkt`, so that `L25_ssh.pkt` stays as it is for L26.

1. add a second 2960 and connect the laptop to it (delete the cable between the laptop and SW1 and run a new one to `Fa0/22` on the new switch). For the commands, use the **CLI** tab of the new switch;
2. configure it as `SW2-STOREROOM`, with management in VLAN 99 at the address `192.168.10.227/28`, gateway `.225`, the same users, SSH version 2, no Telnet, a banner, and the console with `login local`;
3. check it from the laptop with SSH, and save.

<details>
<summary>What to expect</summary>

The configuration is the one in ES-L25-01 with three differences: `hostname SW2-STOREROOM`, `ip address 192.168.10.227 255.255.255.240` on the SVI, and the name of the keys, which becomes `SW2-STOREROOM.rossisgarage.example`. The laptop keeps its address: it is on the same management network. `ssh -l tech 192.168.10.227` takes you to the prompt `SW2-STOREROOM>`.

Now that SW1 no longer has the laptop, its `Vlan99` is `up/down`: that is normal, as you saw in Q-L25-04. The two switches are not connected to each other yet: you will do that with a trunk in L28.

</details>

---

<a id="l25_9"></a>
## 25.9 Explain it in your own words

<a id="e-l25-01"></a>
**Explain it in your own words · E-L25-01** · *open answer*

Marta asks you: “So, who can get into the switch now, and how?”. Answer her in 6–8 lines, using the words console, user, enable password, SSH, and Telnet.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- separates **console** access (physical, with the cable) from access over the network with **SSH**;
- explains that both ask for a personal **user** and its password, and that making changes also takes the **enable password**;
- says that **Telnet** is closed because it sends everything in plaintext;
- does not promise absolute security (someone with the cable and enough time can try password recovery: the switch must be kept in a locked cabinet).

**Example:** “There are two ways to get in. The first is the light blue cable, plugged straight into the switch: now it asks for a username and a password, and the only users are me and the technician. The second is over the network, but only with SSH, which encrypts everything: even if someone recorded the traffic, they would see only meaningless characters. Telnet, which sends everything in plaintext, is closed. And even once you are in, you need a second password to change anything. One physical rule remains: the switch has to be locked in the cabinet, because anyone who has their hands on it can always try to break in.”

</details>

---

<a id="l25_r2"></a>
## Summary

- Three ways in: **console** (`line console 0`), **remote access** (`line vty 0 15`), **privileged EXEC** (`enable`). Two locks: who you are, and whether you may make changes.
- **`enable secret`** saves a hash (type 5 MD5, type 9 scrypt on recent IOS XE) and wins over `enable password`, which is in plaintext.
- On the line: `password` + **`login`** asks for the line password; **`login local`** asks for a local username and password. `exec-timeout 5 0` closes inactive sessions; `logging synchronous` keeps commands from being cut in half.
- **`service password-encryption`** obfuscates plaintext passwords with **type 7**: it can be decrypted at once and protects only against a glance at the screen. It does not touch `secret` or the traffic.
- **Local users:** `username NAME secret …`. Create the users **before** `login local`, test from a second session, then save.
- **Management SVI:** `vlan 99` (+ `name`), a port with `switchport access vlan 99`, `interface vlan 99` with `ip address` and `no shutdown`, **`ip default-gateway`** for the other networks. An SVI is `up/up` only if the VLAN exists, the VLAN has at least one active port, and the SVI is not shut down.
- **SSH:** non-default hostname, `ip domain-name`, `crypto key generate rsa` (2048), `ip ssh version 2`, users, `line vty` with `login local` and **`transport input ssh`**. Telnet (TCP 23) is in plaintext; SSH (TCP 22) is encrypted.
- Checks: `show running-config`, `show ip interface brief`, `show ip ssh`, `show users`, a test login. **Banner:** `banner motd # … #`, a warning, not a welcome.

---

<a id="l25_v"></a>
## 25.10 Lesson quiz

Twelve questions; the last four review L15, L20, L22, and L24. Write down how sure you are, then check in section 25.11.

<a id="v-l25-01"></a>
### V-L25-01 · single choice

Which command, on the `vty` lines, prevents Telnet logins?

- **A.** `login local`
- **B.** `ip ssh version 2`
- **C.** `transport input ssh`
- **D.** `service password-encryption`

<a id="v-l25-02"></a>
### V-L25-02 · find the mistake

A student types this on a new switch:

```
Switch(config)#hostname SW-LAB
SW-LAB(config)#crypto key generate rsa
% Please define a domain-name first.
```

What is missing, and which command fixes it?

<a id="v-l25-03"></a>
### V-L25-03 · multiple choice (more than one correct answer)

Which of these steps are **necessary** to generate the RSA keys with the command from 25.6, with no other options, and turn on SSH on a switch? Select all the correct answers.

- **A.** A hostname other than the default one.
- **B.** `enable password …`
- **C.** `crypto key generate rsa`
- **D.** `service password-encryption`
- **E.** `ip domain-name …`

<a id="v-l25-04"></a>
### V-L25-04 · read an output

In a running-config you find these two lines. Which password works for `enable`, and why?

```
enable secret 5 $1$…
enable password 7 112C01041A02070949052528317E1923114A4E
```

- **A.** The one on the `enable secret` line, because when it is present it always wins.
- **B.** The one on the `enable password` line, because type 7 is newer than type 5.
- **C.** Both: you can use either one.
- **D.** Neither: type 7 blocks the other one.

<a id="v-l25-05"></a>
### V-L25-05 · true or false, with reasons

“With `service password-encryption`, the passwords that the technician types in a Telnet session travel encrypted too.”

<a id="v-l25-06"></a>
### V-L25-06 · scenario

The switch has the SVI `192.168.10.226/28`, `up/up`. From the laptop `192.168.10.233`, SSH works. Later on, an office PC is moved to another network: from there, no reply, even though the router between the two networks works. What do you check first on the switch?

<a id="v-l25-07"></a>
### V-L25-07 · put in order

You want to switch the console to `login local` without the risk of locking yourself out. Put the steps in order.

- **A.** You save with `copy running-config startup-config`.
- **B.** Under `line console 0` you type `login local`.
- **C.** You create the user with `username … secret …`.
- **D.** You try to log in with the new user, keeping a second session open.

<a id="v-l25-08"></a>
### V-L25-08 · open answer

Why is it better for each person to have their own user instead of sharing a single password? Give at least two reasons.

<a id="v-l25-09"></a>
### V-L25-09 · review L15 · calculation

The SVI of `SW3-GARAGE` will have `192.168.10.228/28`. Write the mask in dotted decimal, the network address, the broadcast address, and the number of usable hosts.

<a id="v-l25-10"></a>
### V-L25-10 · review L20 · scenario

The technician's laptop (`192.168.10.233/28`) sends its first ping to the switch (`192.168.10.226`) with an empty ARP table. Which IP address does it send the ARP request for: the switch's or that of the gateway, `.225`? Why?

<a id="v-l25-11"></a>
### V-L25-11 · review L22 · single choice

What do Telnet and SSH have in common?

- **A.** They both use UDP.
- **B.** They both encrypt the session.
- **C.** They both use port 22.
- **D.** They both use TCP, on different ports.

<a id="v-l25-12"></a>
### V-L25-12 · review L24 · single choice

You have configured everything in this lesson but you have not saved. The technician pulls the plug to move the switch. When it is turned back on, what do you find?

- **A.** Everything as before, because the RSA keys save the configuration too.
- **B.** The last saved configuration: in this case, only the hostname and `no ip domain-lookup` from L24.
- **C.** The switch back in its factory state, with the default hostname too.
- **D.** A locked switch, which asks for a user that does not exist.

---

<a id="l25_s"></a>
## 25.11 Explained solutions

<a id="s-v-l25-01"></a>
### Solution V-L25-01

**Correct answer: C.**

- **A.** `login local` decides what to ask for (username and password), not which protocol to accept.
- **B.** `ip ssh version 2` is about the version of SSH, not about Telnet.
- **C.** Correct: the lines accept only SSH.
- **D.** This is about how passwords are written in the configuration.

Reread [25.6](#l25_6).

<a id="s-v-l25-02"></a>
### Solution V-L25-02

The **domain name** is missing: together with the switch's hostname, it forms the name of the keys. You fix it with `ip domain-name` followed by a domain, for example `ip domain-name rossisgarage.example`, and then you repeat `crypto key generate rsa`. Reread table 25.4.

<a id="s-v-l25-03"></a>
### Solution V-L25-03

**Correct answers: A, C, E.**

- **A.** Correct: with the name `Switch`, IOS refuses to generate the keys.
- **B.** It is not needed, and it is also not recommended: use `enable secret`.
- **C.** Correct: generating the keys turns on SSH.
- **D.** Useful, but it has nothing to do with SSH.
- **E.** Correct: without a domain, IOS refuses to generate the keys.

There is also the form `crypto key generate rsa label NAME`, which gives the keys a name and requires neither a hostname nor a domain: on the exam, the classic procedure is the one that counts.

To **log in** with SSH, you then also need a user and configured `vty` lines.

<a id="s-v-l25-04"></a>
### Solution V-L25-04

**Correct answer: A.**

- **A.** Correct.
- **B.** Type 7 is not newer: it is weak obfuscation, and in any case `enable password` always loses to `enable secret`.
- **C.** IOS uses only `enable secret` when it is present.
- **D.** Nothing is blocked. But it is a good idea to remove the useless line with `no enable password`: among other things, that type 7 can be decrypted in an instant.

<a id="s-v-l25-05"></a>
### Solution V-L25-05

**False.** `service password-encryption` changes only the way passwords are **written in the configuration**. What travels in a Telnet session stays in plaintext; to encrypt the session, you need SSH. Reread [25.3](#l25_3) and [25.6](#l25_6).

<a id="s-v-l25-06"></a>
### Solution V-L25-06

First of all, **`ip default-gateway`**: the switch can answer hosts on its own network without it, but to answer a host on another network it has to know where to deliver the reply. Check that it is there (`show running-config | include default-gateway`, if the filter is available, or by scrolling through the configuration) and that the address is the right one, `192.168.10.225`, **on the same network** as the SVI. Reread [25.5](#l25_5).

<a id="s-v-l25-07"></a>
### Solution V-L25-07

**Correct order: C, B, D, A.** First the user, then `login local`, then the test (with one session still open, so you can fix things if something goes wrong), and only at the end the save: if the test fails and you have not saved, a restart takes you back to the earlier configuration.

<a id="s-v-l25-08"></a>
### Solution V-L25-08

Possible reasons:

- **accountability**: you know who logged in and, with the logs (L46), who did what;
- **revocation**: if someone leaves the company or loses their password, you delete or change only their user, without changing the password for everyone;
- a shared password tends to get around, to be written on sticky notes, and never to be changed.

A good answer gives at least two of them.

<a id="s-v-l25-09"></a>
### Solution V-L25-09

Mask **255.255.255.240**; the block has 16 addresses, and `.228` is in the block that starts at **`192.168.10.224`** (224 is the largest multiple of 16 that does not exceed 228). Broadcast **`192.168.10.239`**; usable hosts 16 − 2 = **14** (from `.225` to `.238`). It is the same network as SW1's. Reread [15.6 in L15](L15_subnetting_1.md#l15_6).

<a id="s-v-l25-10"></a>
### Solution V-L25-10

For the **switch's**, `192.168.10.226`. The laptop compares the networks: `.226` with a `/28` mask is on the laptop's own network, `192.168.10.224/28`, so the destination is **local** and the gateway is not needed. The switch's SVI replies, with its MAC address. Reread [20.4 in L20](L20_arp.md#l20_4).

<a id="s-v-l25-11"></a>
### Solution V-L25-11

**Correct answer: D.**

- **A.** Both need a reliable connection: TCP.
- **B.** Only SSH encrypts.
- **C.** Port 22 belongs only to SSH.
- **D.** Correct: Telnet 23, SSH 22.

Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l25-12"></a>
### Solution V-L25-12

**Correct answer: B.**

- **A.** Generating the keys does not save the configuration. In fact, according to Cisco's documentation, if you do not save, the keys are lost at restart too.
- **B.** Correct: at startup the switch loads the startup-config, which has not changed since you saved it in L24. VLAN 99 is still there too, because VLANs are saved in a separate file (L27); port `Fa0/22` and the SVI, however, have to be configured again.
- **C.** The hostname from L24 had been saved, so it stays.
- **D.** `login local` had not been saved: the console goes back to the way it was in L24 and does not ask for a user.

Reread [24.6 in L24](L24_ios.md#l24_6).

---

<a id="l25_k"></a>
## 25.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L25-01 | `enable secret` or `enable password`? | `enable secret`: it saves a hash and, if both are present, it wins |
| K-L25-02 | What does `service password-encryption` do? | It obfuscates the plaintext passwords in the configuration with type 7; it is easy to decrypt |
| K-L25-03 | `login` versus `login local`? | `login`: asks for the line password. `login local`: asks for a local username and password |
| K-L25-04 | How do you create a secure local user? | `username NAME secret PASSWORD` |
| K-L25-05 | The ingredients of SSH? | Non-default hostname, `ip domain-name`, `crypto key generate rsa` (2048 bits; the minimum for v2 is 768 on older versions, 2048 on recent IOS XE versions), `ip ssh version 2`, users, `line vty` with `login local` and `transport input ssh` |
| K-L25-06 | Ports and differences: Telnet and SSH? | Telnet TCP 23, in plaintext; SSH TCP 22, encrypted |
| K-L25-07 | Commands for the management SVI? | `interface vlan 99`, `ip address …`, `no shutdown`; plus `ip default-gateway …` in global configuration |
| K-L25-08 | When is an SVI `up/up`? | The VLAN exists, at least one port in that VLAN is active, and the SVI is not in `shutdown` |
| K-L25-09 | What is `ip default-gateway` for on a Layer 2 switch? | For replying to hosts on other networks (remote management) |
| K-L25-10 | What do `exec-timeout 5 0` and `logging synchronous` do? | The first closes sessions after 5 minutes of inactivity (default: 10); the second reprints your line after a log message |

---

<a id="l25_f"></a>
## Lesson sources

- Cisco, *Security Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* (passwords, `enable secret`, types 5/7/9, local users, lines); banners and the default value of `transport input`: → source not yet confirmed.
- Cisco, *Security and VPN Configuration Guide, Cisco IOS XE 17.x*, *Secure Shell Version 2 Support* (SSH requirements, `crypto key generate rsa`, `ip ssh version 2`, minimum modulus of 2048 bits from 17.10), and *Secure Shell Configuration Guide, Cisco IOS XE Release 2* (minimum modulus of 768 bits for SSH v2 on earlier versions).
- Cisco, *Catalyst 2960, 2960-S, 2960-C, and 2960-Plus Switches Software Configuration Guide, Cisco IOS Release 15.0(2)SE and Later*, sections on SVIs, `ip default-gateway`, and vty lines. Same guide, [*Using the Command-Line Interface*](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-0_2_se/configuration/guide/scg2960/swcli.html) (up to 16 Telnet sessions and 5 SSH sessions) and [*Configuring VLANs*](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-0_2_se/configuration/guide/scg2960/swvlan.html) (VLANs 1–1005 saved in `vlan.dat`).
- Cisco, *Cisco IOS Security Command Reference: Commands A to C*, [`crypto key generate rsa`](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/security/a1/sec-a1-cr-book/sec-cr-c4.html) (the keys are lost at restart if the configuration is not saved).
- Cisco, *Configure SSH on Routers* (document 4145, July 30, 2026): `banner motd` after login with SSH version 2, `banner login` before it; full example of `show ip ssh`. <https://www.cisco.com/c/en/us/support/docs/security-vpn/secure-shell-ssh/4145-ssh.html>.
- T. Ylonen, C. Lonvick, *The Secure Shell (SSH) Protocol Architecture*, RFC 4251, 2006; RFC 4253 (transport and key exchange).
- J. Postel, J. Reynolds, *Telnet Protocol Specification*, RFC 854, 1983.
- RFC 2606 and RFC 6761 (reserved domains, `.example`).
- Cisco Networking Academy, Packet Tracer: the PC commands `ssh -l` and `telnet`, output of `show ip ssh` and `show ip interface brief`.
- Cisco Networking Academy, Packet Tracer online help, [list of 2960 commands](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): `crypto key generate rsa general-keys modulus`, from 360 to 4096 bits (version 9.2, consulted on December 22, 2026).
- Cisco, official exam topics for 200-301 v2.0: objectives 4.1 and 2.1.d.

The passwords are examples and must not be used on real devices. The outputs are from the 2960 in Packet Tracer or from IOS, shortened with `…`; the hashes are truncated. The type 7 encoding shown really does correspond to `Example-Only-Lab-2`: that is the very proof that it can be decrypted. The studio in CT-L25-01 is fictional.

---

[← Lesson 24 · First meeting with Cisco IOS](L24_ios.md) · [Contents](../README.md#contents) · [Lesson 26 · Interfaces: status, speed, duplex, and errors →](L26_interfacce.md)
