<a id="l48"></a>
# Lesson 48 · Managing configurations and software

*Part VI · Services that make everything work*

| | |
| --- | --- |
| **Time** | About two hours. The natural break is after section 48.5. |
| **You need** | A notebook, and Packet Tracer for the lab in 48.8. |
| **Before this lesson** | [L24 First meeting with Cisco IOS](L24_ios.md) (running-config and startup-config), [L25 Basic configuration and SSH access](L25_configurazione_base_ssh.md), and [L22 TCP and UDP](L22_tcp_udp.md) (ports). The story brings back the two routers from [L42](L42_hsrp_vrrp.md) and the management server from [L46](L46_syslog_ntp.md). |
| **CCNA v2.0 exam** | 4.2: manage device configuration files and software files with secure transfers, **SFTP** and **SCP**. |

**By the end of this lesson, you will be able to:**

1. say what must be kept **outside** a device, and why;
2. choose between **TFTP**, **FTP**, **SFTP**, and **SCP**, knowing their ports and protections;
3. save and restore a configuration with **SCP** and **SFTP**, knowing when `copy` **merges** and when it **replaces**;
4. keep a history of configurations with **`archive`**, compare them, and go back with **`configure replace`**;
5. upgrade a router's image: space, copy, **MD5 verification**, `boot system`, reload, checks;
6. prepare a **maintenance window** with a plan for going back.

---

<a id="l48_1"></a>
## 48.1 Today's problem: the Saturday upgrade

It is a Thursday in mid-July. The technician tells you that on Saturday afternoon the two of you will upgrade the software on the routers, `R1-GARAGE` and `R2-GARAGE`: the version they run has known vulnerabilities, fixed in the new one. Before letting you touch a key, though, the technician tells you about a colleague's Saturday that went wrong.

*Separate case, with invented names.* **Lodi Dairy** has a single router, `RT-DAIRY`. One Saturday, with the dairy closed, the colleague does this:

1. downloads the new IOS XE image to a laptop; near the end the connection drops, but the file is there in the folder, and the colleague does not notice;
2. the router's flash is almost full: to make room, the colleague **deletes the image in use**;
3. copies the file with TFTP. The router answers `[OK]`;
4. types `boot system` with the name of the new file, saves, and enters `reload`.

The router does not come back up as before. The console shows only this:

```
rommon 1 >
```

At five o'clock on Monday morning the milk trucks arrive, and the office cannot print the delivery notes. The colleague rushes over with a spare router, the same model. But it is **empty**, and nobody has a copy of the configuration: the addresses, NAT, and the routes were written only inside the failed router. The network is back up at four in the afternoon, rebuilt from memory.

> “It wasn't a wrong command,” says the technician. “It was the wrong order, plus two skipped checks that take a minute each. Find them before Saturday.”

<a id="l48_p"></a>
### Take a guess

<a id="p-l48-01"></a>
**Take a guess · P-L48-01** · *prediction*

Which check, done **before** the reload, would have revealed that the copied file was damaged?

- **A.** Looking at the configuration with `show running-config`.
- **B.** A ping from the router to the laptop.
- **C.** Calculating the hash of the file on the router and comparing it with the one published by Cisco.
- **D.** None: the copy had answered `[OK]`.

<a id="p-l48-02"></a>
**Take a guess · P-L48-02** · *prediction*

A router's running-config contains a wrong line, added today. You copy yesterday's saved file, which does not have that line, **to the running-config**. What happens to the wrong line?

- **A.** It disappears: yesterday's file takes the place of the configuration.
- **B.** It stays: yesterday's file is added to what is there.
- **C.** The router refuses the copy because the two configurations are different.
- **D.** It disappears, but only after a minute.

The answer to the second question comes in section 48.2, the answer to the first in 48.6.

<a id="l48_r"></a>
### What you need to know already

<a id="r-l48-01"></a>
**Quick check · R-L48-01**

Where are the running-config, the startup-config, and the IOS image stored? Which ones survive a power outage?

<details>
<summary>Feedback</summary>

The **running-config** is in **RAM** and is lost without power. The **startup-config** is in **NVRAM** and the **image** is in **flash**: both are kept. Reread [24.6 in L24](L24_ios.md#l24_6) and [24.2 in L24](L24_ios.md#l24_2).

</details>

<a id="r-l48-02"></a>
**Quick check · R-L48-02**

Which port does SSH use, and with which transport protocol? What about TFTP?

<details>
<summary>Feedback</summary>

**SSH:** TCP **22**. **TFTP:** UDP **69**. Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

</details>

<a id="r-l48-03"></a>
**Quick check · R-L48-03**

What does SSH protect that Telnet leaves exposed?

<details>
<summary>Feedback</summary>

SSH **encrypts** the whole session, including the password; Telnet sends everything in plaintext. Reread [25.6 in L25](L25_configurazione_base_ssh.md#l25_6).

</details>

---

<a id="l48_2"></a>
## 48.2 What to keep, and how `copy` behaves

A router is made of three things: the **hardware**, which you can buy again; the software **image**, which you can download again; and the **configuration**, which exists only inside that router. The third is the smallest (a few kilobytes) and the only one you cannot replace.

`copy running-config startup-config` saves it, but **inside the same router**. That protects you from a power outage, not from a router that is burned out, stolen, or erased by mistake. A real backup lives **on another machine**. At the garage it will be `SRV-MGMT`, `192.168.10.234`, which already collects the syslog messages (L46).

**The form of `copy`.** Read it from left to right: `copy` **from** **to**.

```
copy <source> <destination>
```

The source and the destination can be a configuration (`running-config`, `startup-config`), a file in flash (`flash:name`), or a server (`tftp:`, `ftp:`, `scp:`, `sftp:`).

The destination also decides **how** the data is written, and this is where the trap lies.

<a id="t-l48-01"></a>
**Table 48.1 · T-L48-01** · replace or merge

| Command | What it does to the destination |
| --- | --- |
| `copy running-config startup-config` | **replaces** the startup-config |
| `copy running-config scp:` | creates (or replaces) the file on the server |
| `copy scp: startup-config` | **replaces** the startup-config; takes effect at the next reload |
| `copy scp: running-config` | **merges** the file into the running-config, immediately |
| `copy startup-config running-config` | **merges** the startup-config into the running-config, immediately |
| `configure replace flash:name` | **replaces** the running-config, immediately (48.5) |

Copying to the running-config is like **typing** the file line by line in global configuration mode. This leads to three behaviors:

- a command that takes **only one value** (`hostname`, the IP address of an interface) is overwritten by the one in the file;
- a command that can be **repeated** (a route, an NTP server) is added to the ones already there;
- a line that is on the router but **missing** from the file **stays**: the file contains no `no` command to remove it.

Here is the answer to **P-L48-02**: it is **B**. The wrong line stays, because yesterday's file is merged into today's configuration. **A** describes what `configure replace` does, not `copy`. The router compares nothing and refuses nothing (**C**), and there is no delay (**D**).

> **Common mistake · “I restored it, but the interfaces are down”.** The interfaces of a new router are in `shutdown`. The configuration saved from the old router does not contain `no shutdown`, because IOS writes the disabled state but not the enabled one. If you copy it to the **running-config** of the new router, the addresses arrive but the interfaces stay disabled. The fix: after the restore, check `show ip interface brief` and enter `no shutdown` where it is needed.

<a id="f-l48-01"></a>
**Figure 48.1**

![When you copy a file to the running-config, its lines are added or update the existing ones, but an extra line on the router stays. With configure replace, the running-config becomes identical to the file and the extra line disappears.](../figure/L48/F-L48-01.svg)

When the destination is the running-config, `copy` merges; `configure replace` replaces.

<a id="q-l48-01"></a>
**Stop and try · Q-L48-01** · *single choice*

The running-config has `ntp server 203.0.113.123`. With `copy`, you copy a file to it that contains `hostname R1-GARAGE` and `ntp server 192.0.2.123`. Which NTP servers are configured afterward?

- **A.** Only `203.0.113.123`
- **B.** Only `192.0.2.123`
- **C.** Neither
- **D.** Both

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The file is executed line by line: its server is added too.
- **B.** This would be true if the file replaced the configuration, or if NTP allowed only one server.
- **C.** No line contains a `no`.
- **D.** Correct: `ntp server` can be repeated, so the second one is added to the first.

</details>

---

<a id="l48_3"></a>
## 48.3 Four ways to transfer a file

A configuration is a sensitive document. It contains addresses, users, password hashes, community strings, and keys: whoever reads it has a map of the network. So it matters **how** it travels.

<a id="t-l48-02"></a>
**Table 48.2 · T-L48-02** · TFTP, FTP, SFTP, and SCP

| Protocol | Transport and port | Asks who you are? | Encrypts? | To remember |
| --- | --- | --- | --- | --- |
| **TFTP** (*Trivial File Transfer Protocol*) | UDP **69** | no | no | the simplest; no file listing |
| **FTP** (*File Transfer Protocol*) | TCP **21** (commands) and **20** (data, in active mode) | yes, username and password | no, not even the password | reliable, but in plaintext |
| **SFTP** (*SSH File Transfer Protocol*) | TCP **22** | yes | **yes** | copies, lists, renames, and deletes files, inside an SSH session |
| **SCP** (*Secure Copy Protocol*) | TCP **22** | yes | **yes** | copies files and nothing else, inside an SSH session |

SFTP and SCP do not provide their own security: they get it from **SSH**, which you configured in L25. That is why they share port 22, encrypt everything, and ask for a username.

TFTP deserves a few more words, because you will still see it often in labs. It has no users and no encryption: anyone who can reach the server can read the files, if they know the name, and anyone who captures the traffic can rebuild the whole file. It uses UDP, but it is not completely helpless against loss: TFTP itself acknowledges every block and retransmits the lost ones. It is fine over a cable in the lab, not for the configuration of a real network.

> **Common mistake · SFTP and FTPS.** **SFTP** is not “FTP with security on top”: it is a different protocol, which lives inside SSH, on port 22. FTP protected with TLS is called **FTPS**, and it is something else. The two acronyms look alike; the protocols do not.

> **On the exam.** Objective 4.2 names SFTP and SCP. You need three reflexes: SFTP and SCP = SSH = **TCP 22**, encrypted and authenticated; TFTP = **UDP 69**, no users and no encryption; FTP = **TCP 20 and 21**, with the password in plaintext.

<a id="q-l48-02"></a>
**Stop and try · Q-L48-02** · *single choice*

There is a firewall between the router and the server. You want to save configurations with SCP and, on other days, with SFTP. Which ports must it allow toward the server?

- **A.** TCP 22
- **B.** TCP 22 and TCP 21
- **C.** UDP 69 and TCP 22
- **D.** TCP 20 and TCP 21

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: both travel inside SSH.
- **B.** Port 21 belongs to FTP, which shares only part of its name with SFTP.
- **C.** UDP 69 belongs to TFTP.
- **D.** These are the FTP ports.

</details>

---

<a id="l48_4"></a>
## 48.4 Backing up to a server, and restoring

On `SRV-MGMT` the technician has set up an SSH service and a user, `backup`, who can read and write only in their own folder. On Friday afternoon you sit down at the keyboard of `R1-GARAGE`.

```
R1-GARAGE# copy running-config scp:
Address or name of remote host []? 192.168.10.234
Destination username [student]? backup
Destination filename [r1-garage-confg]? r1-garage-2027-07-16.cfg
Writing r1-garage-2027-07-16.cfg
Password:
!
7412 bytes copied in 4.812 secs (1540 bytes/sec)
```

The questions are always the same: **where**, **as which user**, **with which name**. The square brackets show the suggested answer: for the username, it is the one you used to log in to the router. Here the router acts as the SCP **client** and `SRV-MGMT` as the server. The order and the exact text of the lines vary between versions.

With SFTP, only one word changes in the copy command. However, Cisco's guide to the SFTP client, written for Catalyst switches with IOS XE, asks you to specify first the interface the SSH session starts from. Enter it on routers too: it is a good habit, because you always know which address the copy comes from. At the garage it is the management interface:

```
R1-GARAGE# configure terminal
R1-GARAGE(config)# ip ssh source-interface GigabitEthernet0/0/1.99
R1-GARAGE(config)# end
R1-GARAGE# copy running-config sftp:
```

The line applies to all the SSH sessions opened by the router, so it covers SCP as well.

Not every version has the SFTP client: if `sftp:` does not appear among the choices of `copy running-config ?`, use SCP.

You can also write everything on one line, with a **URL**:

```
R1-GARAGE# copy running-config scp://backup@192.168.10.234/r1-garage-2027-07-16.cfg
```

> **Common mistake · The password in the URL.** IOS also accepts `scp://user:password@server/file`. Do not do it: the password stays in the command history and, if the line ends up in the configuration, there too. Let the router ask for it.

**A backup nobody has looked at is not a backup.** Open the file on the server: it must contain `hostname R1-GARAGE` and your interfaces, and it must finish with `end`.

<a id="f-l48-02"></a>
**Figure 48.2**

![The configuration goes from RAM to NVRAM with copy running-config startup-config, and from the router to the server with SCP inside an encrypted SSH session. If the router fails, the copy on the server remains and can be loaded onto a new router.](../figure/L48/F-L48-02.svg)

The backup flow: from RAM to NVRAM to survive a reload, from the router to the server to survive the loss of the router.

**The restore.** There are two situations.

- **A new, empty router.** By hand, you give it the minimum it needs to reach the server: an address, `no shutdown`, and a route if necessary. Then you copy the file to the startup-config and reload. When it asks whether to save, answer **`no`**; otherwise the minimal configuration replaces the one that has just arrived.

```
Router# copy scp://backup@192.168.10.234/r1-garage-2027-07-16.cfg startup-config
…
Router# reload
System configuration has been modified. Save? [yes/no]: no
Proceed with reload? [confirm]
```

- **A working router that you want to take back to an earlier state.** You copy the file to flash and use `configure replace` (48.5).

In both cases, you check the interfaces at the end. And there are two things that the file does **not** contain: the **RSA keys** for SSH, which you generate again with `crypto key generate rsa` (L25), and the **SNMPv3 users with authentication**, such as `panel`, which normally do not appear in it (L47). Make a note of this next to the backup.

> **Under the hood · The other direction: the router as an SCP server.** Sometimes it is handy to send a file to the router from your own computer. Then the router has to act as the server: `ip scp server enable`. It needs SSH already running and a user with privilege level 15, authorized to open the session. In the form described by Cisco's guides:
>
> ```
> Router(config)# username filecopy privilege 15 secret Example-Only-Lab-10
> Router(config)# aaa new-model
> Router(config)# aaa authentication login default local
> Router(config)# aaa authorization exec default local
> Router(config)# ip scp server enable
> ```
>
> The `aaa` commands change how **everyone** logs in to the router: you will study them in L54, and until then do not enter them on a real device. From the computer, you then type `scp file.bin filecopy@10.0.0.1:flash:file.bin`. Recent versions of OpenSSH, however, use the SFTP protocol even when you type `scp`: if the router refuses, add the `-O` option, which goes back to the old SCP. At the garage you do not need any of this: it is the router that fetches the files.

<a id="q-l48-03"></a>
**Stop and try · Q-L48-03** · *single choice*

For which operation do you need `ip scp server enable` on the router?

- **A.** `copy running-config scp:` entered on the router.
- **B.** An `scp` command entered on the laptop to send a file to the router.
- **C.** `copy scp: flash:` entered on the router.
- **D.** Logging in to the router with SSH.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** Here the router is the client: it is enough for the server to answer.
- **B.** Correct: the copy starts from the laptop, and the router has to answer as an SCP server.
- **C.** Here too the router makes the request, so it is the client.
- **D.** SSH access has worked since L25 without this command.

</details>

---

<a id="l48_5"></a>
## 48.5 `archive`: the history of your configurations

A single backup tells you what the router was like last time. Often you need more: *what has changed since Tuesday?* The **archive** feature keeps a series of numbered copies.

```
R1-GARAGE# mkdir flash:archive
Create directory filename [archive]?
Created dir bootflash:/archive
R1-GARAGE# configure terminal
R1-GARAGE(config)# archive
R1-GARAGE(config-archive)# path flash:archive/$h
R1-GARAGE(config-archive)# maximum 10
R1-GARAGE(config-archive)# write-memory
R1-GARAGE(config-archive)# time-period 1440
R1-GARAGE(config-archive)# end
```

- `path`: where to put the copies and what to call them. `$h` becomes the hostname; IOS adds the date, the time, and a number. On these routers, `flash:` and `bootflash:` are two names for the same memory, and in the outputs you will often see the second one.
- `maximum 10`: how many copies to keep; after that, the oldest is deleted.
- `write-memory`: makes a copy every time you save the configuration.
- `time-period 1440`: also makes one every 1440 **minutes**, that is, every day.

You can ask for one right away with `archive config`. To read the list, use `show archive`:

```
R1-GARAGE# archive config
R1-GARAGE# show archive
The maximum archive configurations allowed is 10.
There are currently 2 archive configurations saved.
The next archive file will be named flash:archive/R1-GARAGE-<timestamp>-2
 Archive #  Name
   1        flash:archive/R1-GARAGE-Jul-16-15-40-12.318-CEST-0
   2        flash:archive/R1-GARAGE-Jul-16-15-41-55.902-CEST-1 <- Most Recent
   3
…
```

**Comparing.** `show archive config differences` compares two configurations. If you give it only one, it compares that one with the running-config. A line with **`+`** is in the **second** and not in the first; a line with **`-`** is in the **first** and not in the second.

**Going back.** `configure replace` makes the running-config **identical** to the file: it adds what is missing and removes what is extra, without a reload.

<a id="es-l48-01"></a>
**Worked example · ES-L48-01** · the test that won't go away

On Friday, at 15:50, you try something with HSRP on `R2-GARAGE`: in VLAN 30, the workshop floor's VLAN, you give it priority 120 and preempt. Shortly afterward Marta calls you: “The diagnostic station has stopped downloading updates. The shop software still works, though.” You see what happened: `R2-GARAGE` has become the active gateway for VLAN 30, and R2 has no exit to the Internet (L42). You want to go back to the previous configuration, which is the saved one.

1. **The first attempt.** `copy startup-config running-config`. The router says it has copied the file. But `show standby brief` still shows R2 active in group 30: the startup-config contains no line about the priority of group 30, so there is nothing to overwrite the 120.
2. **You look at the difference.** You have enabled `archive` on R2 too, and the latest copy is from 15:44, before the test.

```
R2-GARAGE# show archive config differences flash:archive/R2-GARAGE-Jul-16-15-44-31.207-CEST-0
!Contextual Config Diffs:
interface GigabitEthernet0/0/1.30
 +standby 30 priority 120
 +standby 30 preempt
```

   The two lines with `+` are in the running-config (the second) and not in the archive (the first): they are exactly today's test, and nothing else.

3. **You replace.**

```
R2-GARAGE# configure replace flash:archive/R2-GARAGE-Jul-16-15-44-31.207-CEST-0
This will apply all necessary additions and deletions
to replace the current running configuration with the
contents of the specified configuration file, which is
assumed to be a complete configuration, not a partial
configuration. Enter Y if you are sure you want to proceed. ? [no]: Y
Total number of passes: 1
Rollback Done
```

4. **You check.** A new comparison shows no more differences, R1 becomes active again in group 30 (it has a higher priority and preempt), and the updates start again.

**The reasoning in brief:** to go back, it is not enough to reapply the old file; you also have to **remove** what was added. First look at the difference, then replace.

> **In the real world · Two safety nets for working remotely.** If you are about to change something that could cut you off, for example the address of the interface you logged in through, first enter `reload in 15`: if you get locked out, after 15 minutes the router reloads with the startup-config, the good one. If everything goes well instead, type **`reload cancel`**, and only then save. Alternatively, with `archive` configured, `configure terminal revert timer 15` takes the configuration back by itself, without a reload, if you do not confirm within 15 minutes with `configure confirm`.

> **Common mistake · The archive in flash as your only backup.** The `archive` copies are in the flash of the same router: if the router dies, they die with it. They are there to help you go back quickly. The backup on `SRV-MGMT` is for when the router is gone. Keep both.

<a id="q-l48-04"></a>
**Stop and try · Q-L48-04** · *read an output*

```
R1-GARAGE# show archive config differences flash:archive/R1-GARAGE-Jul-16-15-41-55.902-CEST-1
!Contextual Config Diffs:
interface GigabitEthernet0/0/2
 +description Test
interface GigabitEthernet0/0/2
 -description Link to the body shop
 -ip nat inside
```

What has changed compared with the archive? Who will notice first?

<details>
<summary>Feedback</summary>

On `G0/0/2` the description has become “Test” and `ip nat inside` has disappeared: the lines with `-` were in the archive and are no longer there. **Luca** will notice first: without `ip nat inside`, packets from the body shop are not translated, and the Internet does not work from there, while the shop software keeps working. It is the fault you saw in [45.8 in L45](L45_nat.md#l45_8).

</details>

> **Break.** If you need one, stop here. When you come back, try to explain from memory the difference between `copy … running-config` and `configure replace`, with an example.

---

<a id="l48_6"></a>
## 48.6 Upgrading the image

Now for the part that went wrong at the dairy. The **image** is a single file, with the extension `.bin`, stored in flash. Its name tells you almost everything: in `c1100-universalk9.17.09.04a.SPA.bin`, `c1100` is the router family, `universalk9` the type (with encryption included), and `17.09.04a` the version.

There are three reasons to upgrade: to close **vulnerabilities**, to fix **bugs**, and to get new **features**. The *release notes* say what changes and how much memory you need. You get the image only from the manufacturer's website, with a support contract, and it must be for the right family.

In this example you go from 17.09.04a to 17.12.04. These are example versions: Cisco's website tells you which one is recommended today.

**1. Where you are starting from.**

```
R1-GARAGE# show version
Cisco IOS XE Software, Version 17.09.04a
…
R1-GARAGE uptime is 15 weeks, 6 days, 21 hours, 18 minutes
…
System image file is "bootflash:c1100-universalk9.17.09.04a.SPA.bin"
…
Configuration register is 0x2102
```

Four pieces of information: the version, how long the router has been on, **which file** it used to boot, and the *configuration register*, the number you saw in L24 that controls how the router boots. `0x2102` is the normal value: it loads the image according to the `boot system` instructions and then reads the startup-config.

**2. Is there room?**

```
R1-GARAGE# dir flash:
Directory of bootflash:/
…
   13  -rw-        706422784   Sep 8 2026 09:31:07 +02:00  c1100-universalk9.17.09.04a.SPA.bin
…
2908606464 bytes total (2096480256 bytes free)
```

The new image is 745,218,304 bytes. There are 2,096,480,256 bytes free: it fits, **without touching** the old one.

**3. The copy.** The technician has put the file on `SRV-MGMT`. You can copy it as early as Friday: until you reload, the router keeps working with the previous image.

```
R1-GARAGE# copy scp: flash:
Address or name of remote host []? 192.168.10.234
Source username [student]? backup
Source filename []? c1100-universalk9.17.12.04.SPA.bin
Destination filename [c1100-universalk9.17.12.04.SPA.bin]?
Password:
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
…
745218304 bytes copied in 312.406 secs (2385416 bytes/sec)
```

**4. The verification.** On the page where you download the image, Cisco publishes its **hash**: a number calculated from the entire content, which changes completely if even a single bit changes. The `verify /md5` command calculates it on the file you have **in flash** and compares it with the one you give it.

```
R1-GARAGE# verify /md5 flash:c1100-universalk9.17.12.04.SPA.bin 94a93e0a15dcb95e0929b9d489ec7dbe
....................................................Done!
Verified (bootflash:c1100-universalk9.17.12.04.SPA.bin) = 94a93e0a15dcb95e0929b9d489ec7dbe
```

`Verified`: the file is identical to the published one. If it were different, you would see an error with the two hashes, the one the router calculated (*computed*) and the one you supplied (*submitted*).

Here is the answer to **P-L48-01**: it is **C**. The copy at the dairy had answered `[OK]` (**D**), but that message only says that the router received everything the laptop had: a file that was **already** incomplete, copied perfectly. The configuration (**A**) and a ping (**B**) say nothing about the content of the file. The size shown by `dir` would also have raised suspicion, but it cannot reveal a file of the right length with a damaged part inside.

> **Under the hood · MD5, SHA-512, and the signature.** MD5 is fine for detecting a file **damaged by accident**. Against someone who deliberately builds a fake file, it is weak: that is why Cisco also publishes the **SHA-512** hash and **signs** its images. The command `verify flash:name`, without `/md5`, checks the integrity using data contained in the file itself. It also matters **where** you get the hash: from the manufacturer's website, not from the message that came with the file.

**5. Which image to boot.** The router reads the `boot system` lines **in order** and boots the first image that works.

```
R1-GARAGE(config)# no boot system
R1-GARAGE(config)# boot system flash:c1100-universalk9.17.12.04.SPA.bin
R1-GARAGE(config)# boot system flash:c1100-universalk9.17.09.04a.SPA.bin
R1-GARAGE(config)# end
R1-GARAGE# copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
R1-GARAGE# show bootvar
BOOT variable = flash:c1100-universalk9.17.12.04.SPA.bin,1;flash:c1100-universalk9.17.09.04a.SPA.bin,1;
…
Configuration register is 0x2102
```

`no boot system` removes the earlier lines, if there are any. Then the **new** image goes first and the **old** one second, as a fallback. If you swapped the two lines, the router would come back up with the previous version. And if you forgot to **save**, the new lines would disappear with the reload.

**6. The reload**, in the maintenance window (48.7).

```
R1-GARAGE# reload
Proceed with reload? [confirm]
```

**7. The checks.** `show version` (version and file), `show ip interface brief`, `show ip route`, `show standby brief`, `show ip nat statistics`, `show logging`, and then a test from a real PC. Wait until everything has worked well for a few days before you even think about deleting the old image with `delete flash:name`. If there is room, it is better to keep it.

<a id="f-l48-03"></a>
**Figure 48.3**

![Seven steps in order: check the version, check the space, copy the image, verify its MD5 hash, set boot system and save, reload, check the service. Only the reload interrupts the network. If the hash does not match, you copy the file again; if the checks fail, you go back to the old image.](../figure/L48/F-L48-03.svg)

The seven steps of an upgrade. Up to the fifth you can go back without anyone noticing; the service stops only at the sixth.

> **Under the hood · If the router stops in ROMMON.** **ROMMON** is the small boot program that runs before IOS. If it finds no valid image, it stops at the `rommon 1 >` prompt. From the console you can look at what is there (`dir bootflash:`) and boot a good image by hand (`boot bootflash:name.bin`). This is why you do not delete the old image: at the dairy, with that image still in flash, the outage would have lasted only a few minutes.

> **Under the hood · Bundle and install.** Booting the `.bin` file directly is called **bundle mode**, and it is what you have just seen. Many IOS XE devices, starting with recent Catalyst switches, work in **install mode** instead: the image is split into packages, and the boot instruction points to a file, `packages.conf`. The `System image file is` line in `show version` tells you which mode you are in: a `.bin` or `packages.conf`.
>
> In install mode the steps before the reload (backup, space, copy, verification) stay the same, but you do not touch `boot system`, which must point to `packages.conf`. You enter three commands:
>
> 1. `install add file flash:name.bin` splits the image into packages in flash, without stopping anything;
> 2. `install activate` **reloads** the device with the new version;
> 3. `install commit` makes it permanent, **after** your checks.
>
> If the commit does not arrive within a time limit (usually 120 minutes), the device goes back to the previous version by itself; `install abort` does so immediately. It is a ready-made plan for going back. The all-in-one form, `install add file flash:name.bin activate commit`, skips this safety net. After the commit you go back with `install rollback`, as long as the old packages are there: `install remove inactive` deletes them, so enter it only when everything is settled. Cisco recommends install mode on routers too, and has announced that bundle mode will disappear in future versions.

<a id="q-l48-05"></a>
**Stop and try · Q-L48-05** · *single choice*

You have copied the new image, and `verify /md5` shows two **different** hashes. What do you do?

- **A.** You reload: if the file is bad, the router uses the old one anyway.
- **B.** You repeat the command, giving it the hash the router has just calculated.
- **C.** You delete the old image to make room and copy again.
- **D.** You do not reload; you delete the file you just copied and check the one on the server before copying it again.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** It might boot with the old one, if you added the second `boot system` line, but a safety net is not a way of working.
- **B.** The right hash is the one published by the manufacturer. Comparing the file with its own hash always says “identical”.
- **C.** The old image is the only one you know works.
- **D.** Correct: the file may have been damaged during the copy or, as at the dairy, even earlier.

</details>

---

<a id="l48_7"></a>
## 48.7 The maintenance window

A reload stops the network for a few minutes. Doing it well takes more organization than commands. A **maintenance window** is an agreed period of time during which the service may stop.

<a id="t-l48-03"></a>
**Table 48.3 · T-L48-03** · the maintenance window sheet

| Question | Saturday, July 17, at the garage |
| --- | --- |
| When, and who has been told? | from 14:00 to 16:00, with the garage closed; Marta and Luca have known since Tuesday |
| What stops? | the Internet and the body shop, while R1 reloads; between VLANs only a short pause |
| What is ready already? | backup on the server, images copied and verified on Friday |
| How do I know it is working? | list of tests: shop software, Internet, body shop, phone system, printing |
| When do I stop? | if R1 does not pass every test by **15:15**, we go back |
| How do I go back? | `boot system` with 17.09.04a first, save, `reload` |
| How do I get in if the network is down? | console cable, at the garage, in person |

The time at which **you stop trying** is the line people forget most often. Without it, you keep “trying one more thing” until the end of the window, and there is no time left to go back.

> **In the real world · One change at a time.** Upgrading the software and, while you are at it, changing NAT and tidying up the routes is a bad idea: if something breaks, you do not know which of the three things caused it. In larger companies, every change starts with a written, approved request (*change management*), which contains exactly the lines in this table.

<a id="cg-l48-01"></a>
**Guided case · CG-L48-01** · which router first?

The two routers are the same model, and `R2-GARAGE` is the standby router in all the HSRP groups. Complete the plan.

1. The first one to reload is **____**, because while it restarts **____** keeps acting as the gateway and as the exit to the Internet.
2. Before moving on to the second router, you check on R2 with `show version` that **____**, and with `show standby brief` that it is back to **____** in all the groups.
3. When you reload R1, the traffic between VLANs goes through **____**, after an interruption of about ten seconds at most. The Internet, however, **____**, because **____**.
4. When R1 has restarted, it becomes active again by itself, because it has a higher priority and **____**.

<details>
<summary>Feedback</summary>

1. **`R2-GARAGE`**; **R1**. Nobody notices when the standby router reloads, and meanwhile you try the new version on an identical router.
2. The version is **17.12.04** (and the boot file is the new one); **Standby**.
3. **R2**; **stays down** until R1 is back; the WAN is connected **only to R1** (L42, L45). The same goes for the body shop. DNS and DHCP are on R1 too: a device that already has an address keeps it.
4. **Preempt** (L42).

</details>

**Saturday, at the garage.** By Friday evening, both routers have their backup on the server and the new image, verified and listed in the `boot system` lines. On Saturday at 14:10 you reload R2; six minutes later it is in Standby with 17.12.04, and nobody has noticed anything. At 14:30 it is R1's turn. The ping to the shop server loses a few packets and picks up again through R2; the ping to the Internet stops. At 14:36 R1 is active again. Marta tries the shop software and the printer, the technician calls Luca, and you run through the commands in step 7. At 15:00 it is done, a quarter of an hour before the time you would have stopped. The last job is a new backup and a line in the documentation: date, version, who.

And at the dairy? The two one-minute checks were the **configuration backup** on another machine and the **hash verification**. The wrong order was deleting the good image **before** knowing whether the new one worked.

<a id="ct-l48-01"></a>
**Your turn · CT-L48-01** · the veterinary clinic (invented case)

The Sala Clinic has a single router. You want to move it to 17.12.04: the image is 745,218,304 bytes and is already verified on the SFTP server `10.30.0.5` (user `backup`), which is reachable from the router's `GigabitEthernet0/0/1` interface. Here is the flash:

```
R-SALA# dir flash:
Directory of bootflash:/
…
   12  -rw-        655360000   Feb 3 2025 08:12:44 +01:00  c1100-universalk9.17.06.05.SPA.bin
   13  -rw-        706422784  Jan 20 2026 18:40:02 +01:00  c1100-universalk9.17.09.04a.SPA.bin
…
2908606464 bytes total (610000000 bytes free)
R-SALA# show version | include image
System image file is "bootflash:c1100-universalk9.17.09.04a.SPA.bin"
```

1. Is there enough room? If not, what do you delete, and how many bytes are free **after** the copy?
2. Write the commands, in order, up to the moment before the reload (including the backup).
3. The clinic has an emergency room that is open 24 hours a day. What do you agree on beforehand?

<details>
<summary>Solution</summary>

1. **No**: 610,000,000 < 745,218,304. You delete **17.06.05**, which is not in use. 17.09.04a is the one that is running, and it is the fallback. The free space becomes 610,000,000 + 655,360,000 = 1,265,360,000; after the copy, **520,141,696**.
2. A correct sequence:

```
R-SALA# configure terminal
R-SALA(config)# ip ssh source-interface GigabitEthernet0/0/1
R-SALA(config)# end
R-SALA# copy running-config startup-config
R-SALA# copy running-config sftp://backup@10.30.0.5/r-sala-before.cfg
R-SALA# delete flash:c1100-universalk9.17.06.05.SPA.bin
R-SALA# copy sftp://backup@10.30.0.5/c1100-universalk9.17.12.04.SPA.bin flash:
R-SALA# verify /md5 flash:c1100-universalk9.17.12.04.SPA.bin <hash from the Cisco website>
R-SALA# configure terminal
R-SALA(config)# no boot system
R-SALA(config)# boot system flash:c1100-universalk9.17.12.04.SPA.bin
R-SALA(config)# boot system flash:c1100-universalk9.17.09.04a.SPA.bin
R-SALA(config)# end
R-SALA# copy running-config startup-config
R-SALA# show bootvar
```

   The first three lines prepare the SFTP client (48.4). You have to repeat the verification on the router, even though the file on the server had already been checked: the file has made one more trip, and it could have been damaged on the way. If there is no SFTP client, use `scp:`.
3. The clinic never closes, so there is no time when nobody needs the network. You agree on: the **quietest** time, chosen with whoever runs the emergency room; how long the interruption should last, and a way to work without the network (cell phone, paper records); the time at which you stop trying; someone on site with the console cable. And a proposal for the future: a second router.

</details>

---

<a id="l48_8"></a>
## 48.8 Lab: save, lose, recover

<a id="a-l48-01"></a>
**Activity · A-L48-01** · backup and restore in Packet Tracer

Packet Tracer simulates **TFTP** and **FTP** servers, while `archive` and `verify` are not available. Copies with `scp:` and `sftp:` exist in version 9.2, but not in all the earlier ones: you do not need them here. The procedure is the same: only the protocol changes, and here we are in a lab.

Build this network and save it as `L48_backup.pkt`: an ISR4331 router `R1-GARAGE` (`G0/0/1` `192.168.10.237/28`, with at least one user and a default route, as in L46), a 2960 switch `SW1-OFFICE` (`192.168.10.226/28`, gateway `192.168.10.237`), and `SRV-MGMT` (`192.168.10.234`) with the TFTP service on.

1. From `R1-GARAGE`, ping `192.168.10.234`, then save: `copy running-config startup-config`.
2. `copy running-config tftp:`; server `192.168.10.234`, name `r1-before.cfg`. On `SRV-MGMT`, *Services* → *TFTP*, look for the file.
3. Add a wrong line: `ip route 10.99.0.0 255.255.0.0 192.168.10.234`. Also change the hostname to `TEST`.
4. `copy tftp: running-config`, with `r1-before.cfg`. Look at the prompt and then at `show running-config`, searching for the `ip route` lines. What has gone back to normal, and what has not?
5. Remove the wrong line with `no`. Then simulate the disaster: `erase startup-config` and `reload`, **without** saving.
6. The router is empty. Answer `no` to the initial configuration dialog, then give it the minimum: on the `G0/0/1` interface, the address `192.168.10.237 255.255.255.240` and `no shutdown`. Restore with `copy tftp: startup-config` and `reload`, answering `no` if it asks whether to save.
7. Check the hostname, the routes, and `show ip interface brief`.

<details>
<summary>What to expect</summary>

2. One or more `!` and the number of bytes copied; the file appears in the server's list.
4. The prompt goes back to `R1-GARAGE#`, because the hostname has only one value and the file overwrites it. The route to `10.99.0.0` **stays**: `copy` to the running-config merges. This is P-L48-02 in action.
5. After the reload the router looks brand new: the initial configuration dialog question and then `Router>`.
6. and 7. After the second reload everything is as in the file. If an interface shows `administratively down`, give it `no shutdown`. You have to generate the RSA keys again if you want to use SSH.

</details>

<a id="a-l48-02"></a>
**Activity · A-L48-02** · variation without instructions: changing the switch's image

On `SRV-MGMT`, *Services* → *TFTP*, there are already several IOS images. They are old: what matters is the procedure. Without guided steps:

1. find out which image `SW1-OFFICE` uses, and how much free space it has;
2. bring another image **for the 2960** into its flash, without deleting the one in use;
3. make it use the new one at the next boot; reload and prove it;
4. go back to where you started.

<details>
<summary>What to expect</summary>

1. `show version` (the *System image file is* line) and `dir flash:` (last line, *bytes free*).
2. `copy tftp: flash:` with a file whose name starts with `c2960`. An image from another family would not boot. Type the name exactly as it is on the server. If the file does not appear in the server's list, turn the TFTP service off and on again.
3. `boot system flash <name>` in global configuration mode (on the 2960 in Packet Tracer, put a **space** after `flash`, not the colon you saw in 48.6; if it refuses, type only the file name), `copy running-config startup-config`, `reload`; after the boot, `show version` shows a different file and a different version. On 2960 switches you usually specify a single image: the old one stays in flash anyway.
4. The same procedure with the name of the original image. You have just practiced **going back**, the part that people usually never practice.

The names and versions of the images change with the version of Packet Tracer.

</details>

---

<a id="l48_9"></a>
## 48.9 Explain it in your own words

<a id="e-l48-01"></a>
**Explain it in your own words · E-L48-01** · *open answer*

Marta asks: “But if the router works, why upgrade it? And if something goes wrong on Saturday, can we work on Monday?” Answer in 6–8 lines, using the words vulnerability, copy, check, and go back.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains why you upgrade: the current version has **vulnerabilities** that are already known, and so can be exploited;
- says what you do first: a **copy** of the configuration on another machine and a **check** of the new file;
- explains how you can **go back**: the old version stays in the router;
- is honest about the interruption: a few minutes without Internet, on Saturday afternoon, and a time after which you stop trying;
- avoids acronyms.

**Example:** “The router works, but vulnerabilities have been found in its version, and anyone who wants to attack us knows about them as well as we do: the upgrade closes them. Before starting, we make a copy of all the settings on the server, so if the router breaks we can quickly set up another one just like it. Then we check the new program: we make sure it arrived in one piece before using it. On Saturday the Internet will stop for a few minutes, when we restart. If something is wrong at a quarter past three, we stop: the old program is still in the router, and to go back we just restart it one more time. On Monday you work, with the new version or with the previous one.”

</details>

---

<a id="l48_r2"></a>
## Summary

- The configuration is the only part of a device that you cannot replace. `copy running-config startup-config` protects you from a reload; a **backup on another machine** protects you from losing the device.
- `copy` to the **running-config merges**; to the **startup-config** or a file it **replaces**. `configure replace` replaces the running-config.
- **TFTP** UDP 69, no users and no encryption; **FTP** TCP 20/21, in plaintext; **SFTP** and **SCP** inside SSH, **TCP 22**, authenticated and encrypted.
- `copy running-config scp:` (or `sftp:`, after setting `ip ssh source-interface`): the router is the client. `ip scp server enable`: the router is the server.
- **`archive`**: `path`, `maximum`, `write-memory`, `time-period` (minutes). `show archive config differences`: `+` only in the second, `-` only in the first.
- **Upgrade:** backup → `show version` → `dir flash:` → `copy scp: flash:` → `verify /md5` → `boot system` (new, then old) and save → `reload` → checks. You do not delete the old image. In **install mode** (`packages.conf`), instead of `boot system` and `reload` you use `install add`, `install activate` and, after the checks, `install commit`.
- **Maintenance window:** the time and the people told, the list of tests, the time at which you stop trying, the way to go back, console access. With two routers you start with the **standby** one.

---

<a id="l48_v"></a>
## 48.10 Lesson quiz

Twelve questions; the last four review L24, L25, L46, and L42. Note how sure you are, then check in section 48.11.

<a id="v-l48-01"></a>
### V-L48-01 · single choice

Which protocol transfers files with authentication and encryption, using TCP port 22?

- **A.** TFTP
- **B.** FTP
- **C.** SFTP
- **D.** SNMPv2c

<a id="v-l48-02"></a>
### V-L48-02 · true or false, with reasons

“After `copy startup-config running-config`, the running-config is always identical to the startup-config.”

<a id="v-l48-03"></a>
### V-L48-03 · multiple choice (more than one correct answer)

Which statements about TFTP are correct? Select all the correct answers.

- **A.** It uses UDP, port 69.
- **B.** It asks for a username and a password.
- **C.** It sends the content of the files in plaintext.
- **D.** It travels inside SSH.
- **E.** It does not let you list the files on the server.

<a id="v-l48-04"></a>
### V-L48-04 · read an output

```
Router# verify /md5 flash:c1100-universalk9.17.12.04.SPA.bin 94a93e0a15dcb95e0929b9d489ec7dbe
....................................................Done!
%Error verifying bootflash:c1100-universalk9.17.12.04.SPA.bin
Computed signature  = a3ad193a0c21765c2901adb526cd39e5
Submitted signature = 94a93e0a15dcb95e0929b9d489ec7dbe
```

What does this mean? The copy, a little earlier, had finished without errors: how is that possible?

<a id="v-l48-05"></a>
### V-L48-05 · put in order

Put the steps of an upgrade in the right order.

- **A.** `reload`
- **B.** `verify /md5` on the file in flash
- **C.** Backup of the configuration on the server
- **D.** `boot system` and saving the configuration
- **E.** `copy scp: flash:`

<a id="v-l48-06"></a>
### V-L48-06 · single choice

The startup-config contains these lines. The new image is 17.12.04. Which version does the router boot with, if both files are intact?

```
boot system flash:c1100-universalk9.17.09.04a.SPA.bin
boot system flash:c1100-universalk9.17.12.04.SPA.bin
```

- **A.** 17.12.04, because it is the most recent.
- **B.** 17.09.04a, because it is the first in the list.
- **C.** 17.12.04, because the last line cancels the first.
- **D.** Neither: it stays in ROMMON, because there are two lines.

<a id="v-l48-07"></a>
### V-L48-07 · scenario

A colleague working from home is connected over SSH to the router of a customer who is far away. They want to change the address of the interface they are connected through. There is nobody on site. Which command do you advise them to enter **first**, what happens if they get locked out, and what must they remember if everything goes well?

<a id="v-l48-08"></a>
### V-L48-08 · matching

Match each goal with the command.

| Goal | Command |
| --- | --- |
| 1. see how much free space there is | a. `show archive config differences` |
| 2. make the running-config identical to a file | b. `dir flash:` |
| 3. see which file booted the router | c. `configure replace` |
| 4. see what has changed compared with a copy | d. `show version` |

<a id="v-l48-09"></a>
### V-L48-09 · review L24 · single choice

You change a switch's hostname and then enter `reload`, answering `no` to the question about saving. What name does the switch have after the reload?

- **A.** The one in the startup-config.
- **B.** The new one.
- **C.** Always `Switch`.
- **D.** It asks for it at startup.

<a id="v-l48-10"></a>
### V-L48-10 · review L25 · multiple choice (more than one correct answer)

What does a router need in order to accept SSH logins with local users? Select all the correct answers.

- **A.** An RSA key pair.
- **B.** `service password-encryption`.
- **C.** At least one user created with `username`.
- **D.** `login local` on the vty lines.
- **E.** A banner.

<a id="v-l48-11"></a>
### V-L48-11 · review L46 · read an output

On `SRV-MGMT` you find this message from `R1-GARAGE`. What is its severity? What happened, and what do you check to find out **what** changed?

```
Jul 16 16:02:44.871 CEST: %SYS-5-CONFIG_I: Configured from console by student on vty0 (192.168.10.234)
```

<a id="v-l48-12"></a>
### V-L48-12 · review L42 · single choice

After the reload, `R1-GARAGE` (priority 110) must become the active router for group 10 again by itself, in place of `R2-GARAGE` (priority 100). Which HSRP command do you need on R1?

- **A.** `standby 10 track`
- **B.** `standby 10 priority 90`
- **C.** `standby version 2`
- **D.** `standby 10 preempt`

---

<a id="l48_s"></a>
## 48.11 Explained solutions

<a id="s-v-l48-01"></a>
### Solution V-L48-01

**Correct answer: C.**

- **A.** TFTP uses UDP 69, with no users and no encryption.
- **B.** FTP asks for the password but sends it in plaintext, and it uses TCP ports 20 and 21.
- **C.** Correct: SFTP works inside SSH.
- **D.** SNMPv2c reads variables from devices, over UDP 161, and does not encrypt.

Reread [48.3](#l48_3).

<a id="s-v-l48-02"></a>
### Solution V-L48-02

**False.** Copying to the running-config **merges**: lines that are only in the running-config stay. To make the two identical, you use `configure replace`, or you reload without saving. Reread [48.2](#l48_2).

<a id="s-v-l48-03"></a>
### Solution V-L48-03

**Correct answers: A, C, E.**

- **A.** Correct.
- **B.** TFTP has no users: it is one of its limits.
- **C.** Correct: anyone who captures the traffic can read the file.
- **D.** SFTP and SCP are the ones that travel inside SSH.
- **E.** Correct: it can only read and write a file whose name you know.

Reread [48.3](#l48_3).

<a id="s-v-l48-04"></a>
### Solution V-L48-04

The two hashes are different: the file in flash is **not** the one published by the manufacturer. Do not reload. The end of the copy only says that the transfer is finished, not that the content is right: the file could have been damaged already on the server. Delete it, check the hash of the file on the server, download it again if necessary, and copy it again. Also check that you supplied the hash for the right version. Reread [48.6](#l48_6).

<a id="s-v-l48-05"></a>
### Solution V-L48-05

**Correct order: C, E, B, D, A.**

First what saves you if things go wrong, then the copy and its verification, then the boot instruction, saved, and last the reload. Reread [48.6](#l48_6).

<a id="s-v-l48-06"></a>
### Solution V-L48-06

**Correct answer: B.**

- **A.** The router does not compare versions: it follows the order in which the lines are written.
- **B.** Correct: it boots the first image in the list that works. To use the new one, you have to put it first.
- **C.** `boot system` lines add up; they do not replace each other.
- **D.** Having more than one line is normal: the others are the fallback.

Reread [48.6](#l48_6).

<a id="s-v-l48-07"></a>
### Solution V-L48-07

Before starting: **`reload in 15`** (or another number of minutes), after checking that the startup-config is the good one. If the colleague gets locked out, when the time runs out the router reloads and loads the startup-config, with the previous address: the colleague can log in again. If everything goes well, they must enter **`reload cancel`**, and only then save; otherwise the router reloads anyway. They must not save before testing, because the reload would load the mistake again too. `configure terminal revert timer` is also fine, if `archive` is configured. Reread [48.5](#l48_5).

<a id="s-v-l48-08"></a>
### Solution V-L48-08

**1–b, 2–c, 3–d, 4–a.**

Reread [48.5](#l48_5) and [48.6](#l48_6).

<a id="s-v-l48-09"></a>
### Solution V-L48-09

**Correct answer: A.**

- **A.** Correct: at startup the switch reads the startup-config, which contains the last saved name.
- **B.** The new name was only in the running-config, in RAM.
- **C.** This happens only if you have never saved another name.
- **D.** At startup the switch does not ask for lost commands.

Reread [24.6 in L24](L24_ios.md#l24_6).

<a id="s-v-l48-10"></a>
### Solution V-L48-10

**Correct answers: A, C, D.**

- **A.** Correct: without keys, SSH does not start.
- **B.** It hides some passwords in the configuration, but SSH works without it too.
- **C.** Correct: SSH always asks for a username.
- **D.** Correct: it tells the lines to use the local users.
- **E.** The banner is a notice, useful but not necessary.

Reread [25.6 in L25](L25_configurazione_base_ssh.md#l25_6).

<a id="s-v-l48-11"></a>
### Solution V-L48-11

Severity **5**, *notifications*. At 16:02:44 the user `student`, connected from `192.168.10.234`, changed the configuration. The message says who, when, and from where, but not **what**: for that you need `show archive config differences` with the latest copy in the archive, or a comparison with the backup on the server. Reread [46.2 in L46](L46_syslog_ntp.md#l46_2).

<a id="s-v-l48-12"></a>
### Solution V-L48-12

**Correct answer: D.**

- **A.** Tracking lowers the priority when an interface or a route goes down: that is a different purpose.
- **B.** With 90, it would lose to R2.
- **C.** The version does not decide who takes the role back.
- **D.** Correct: without preempt R1, even with a higher priority, would stay standby as long as R2 is alive.

Reread [42.4 in L42](L42_hsrp_vrrp.md#l42_4).

---

<a id="l48_k"></a>
## 48.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L48-01 | `copy … running-config`: does it merge or replace? | It merges: extra lines on the router stay |
| K-L48-02 | How do you replace the running-config with a file? | `configure replace flash:name` |
| K-L48-03 | Port used by SFTP and SCP? | TCP 22: they work inside SSH |
| K-L48-04 | Port and limits of TFTP? | UDP 69; no users, no encryption |
| K-L48-05 | When do you need `ip scp server enable`? | When another computer, with `scp`, sends files to the router or gets them from it |
| K-L48-06 | In `show archive config differences`, what are `+` and `-`? | `+` only in the second configuration, `-` only in the first |
| K-L48-07 | Unit of `time-period` in `archive`? | Minutes (1440 = one day) |
| K-L48-08 | How do you detect a damaged image? | `verify /md5` and comparison with the hash published by Cisco |
| K-L48-09 | In what order do you write the `boot system` lines? | First the new one, then the old one as a fallback; then you save |
| K-L48-10 | What must you not delete before an upgrade? | The image in use |

---

<a id="l48_f"></a>
## Lesson sources

- K. Sollins, *The TFTP Protocol (Revision 2)*, RFC 1350, 1992 (UDP 69, block acknowledgment).
- J. Postel, J. Reynolds, *File Transfer Protocol (FTP)*, RFC 959, 1985.
- T. Ylonen, C. Lonvick (eds.), *The Secure Shell (SSH) Transport Layer Protocol*, RFC 4253, 2006 (TCP 22). SFTP is described in an IETF Internet-Draft that never became an RFC; SCP has no standard of its own.
- Cisco, IOS XE 17.x configuration guides: *Secure Copy*, SFTP client, *Configuration Replace and Configuration Rollback* (`archive`, `configure replace`), *Contextual Configuration Diff*, image verification (`verify`); *Cisco IOS Configuration Fundamentals Command Reference* (`configure terminal revert`); `boot system`: → source not yet confirmed.
- Cisco, *Installing the Software using install Commands* (Catalyst 8000V guide, IOS XE 17.x): `install add`, `activate`, `commit`, `abort`, `rollback`, 120-minute time limit. Cisco, *Cisco IOS XE Bundle Boot Mode Will Be Discontinued After Release 27.01* (product bulletin, March 31, 2026): bundle mode dropped after 27.01.x.
- Cisco, *Change Between Bundle and Install Mode on Catalyst 9500*: in install mode the boot line points to `packages.conf`, https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9500-series-switches/224890-change-between-bundle-install-mode-on.html.
- Cisco, *Cisco IOS XE Software Integrity Assurance* (responses of `verify /md5`), https://sec.cloudapps.cisco.com/security/center/resources/ios_xe_integrity_assurance.html.
- Cisco Trust Center, image integrity verification (MD5 and SHA-512 hashes), https://www.cisco.com/c/en/us/about/trust-center/downloads.html.
- OpenSSH, release notes for 9.0 (2022): `scp` uses SFTP by default; `-O` option.
- Cisco Networking Academy, Packet Tracer activities 10.6.10 *Back Up Configuration Files* and 10.7.6 *Use a TFTP Server to Upgrade a Cisco IOS Image* (ENSA v7 course), university copy at https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/ ; Cisco Packet Tracer, online help, https://tutorials.ptnetacad.net/help/default/CLI_switchIOS.htm.
- Cisco, official exam topics for 200-301 v2.0: objective 4.2.

The outputs are reconstructed and shortened for teaching purposes. The software versions, file sizes, and MD5 hashes are examples: do not use them to verify a real image. Lodi Dairy and the Sala Clinic are invented; the password is an example and must be replaced.

---

[← Lesson 47 · SNMP](L47_snmp.md) · [Contents](../README.md#contents) · [Lesson 49 · Radio waves and Wi-Fi →](L49_wifi_radio.md)
