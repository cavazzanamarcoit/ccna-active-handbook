<a id="l54"></a>
# Lesson 54 · AAA with TACACS+ and RADIUS

*Part VIII · Defending the network*

| | |
| --- | --- |
| **Time** | About two hours, including the lab. The natural break is after section 54.4. |
| **You need** | Your notebook, and Packet Tracer for the lab in 54.8. |
| **Before this lesson** | [L25 Basic configuration and SSH access](L25_configurazione_base_ssh.md#l25) (local users, `secret`, VTY lines, SSH) and [L53 Thinking about security](L53_sicurezza_concetti.md) (least privilege, logging of access). |
| **CCNA v2.0 exam** | 4.1: controlling access to devices with local users and **AAA**; comparing **TACACS+** and **RADIUS** (ports, encryption, separation of functions, typical use). |

**By the end of this lesson, you will be able to:**

1. explain the three As, **authentication**, **authorization**, and **accounting**, with an example of each;
2. say why a **central server** is better than local users as the number of devices and people grows;
3. compare **TACACS+** (TCP 49, encrypts the whole body, separates the three As) and **RADIUS** (UDP 1812/1813, encrypts only the password, combines authentication and authorization);
4. configure an IOS XE device as an AAA client with `aaa new-model`, `tacacs server`, `aaa group server`, and **method lists**, with **local fallback**;
5. check the configuration and **avoid locking yourself out** of the devices.

---

<a id="l54_1"></a>
## 54.1 Today's problem: the garage hires an outside technician

After the suspicious email in L53, Marta signed a support contract with an outside company. It covers Saturday emergencies and work outside business hours, when the technician is not available. The company's **consultant** will start next month and will work on site, with a laptop connected to a **service port** in **VLAN 99** (management), using the address `192.168.10.235`.

The service port is Fa0/22 on `SW1-OFFICE`. Normally it stays the way you left it in L29: in VLAN 998 and shut down. You or the technician reopen it in VLAN 99 for as long as the work lasts, from the console or from `SRV-MGMT`, and park it again at the end. The technician's laptop connects there too, when needed.

> “Can't we just give them the password you use? Wouldn't that be quicker?” asks Marta.
>
> “Not a chance”, the technician answers. “And not a new local user on every device, either. Look how many there are.”

The technician counts them off: `SW1-OFFICE`, `SW2-STOREROOM`, `SW3-GARAGE`, `R1-GARAGE`, `R2-GARAGE`, `R-BODYSHOP`. Six devices. On each one you created the local users with the procedure from L25, one by one. Adding the consultant would mean six changes today, plus six more to remove that user on the day the contract ends (if anyone remembers). And nobody would know **what** the consultant did, or when.

> “We need one single place where the users live. It should tell the devices who can get in and what they can do, and it should write everything down. We already have the management server.”

That is **AAA**, and the single place is `SRV-MGMT` (`192.168.10.234`, on Fa0/9 of `SW1-OFFICE`, VLAN 99). This server already collects the syslog messages (L46) and answers the RADIUS requests for the employees' Wi-Fi (L51).

<a id="l54_p"></a>
### Take a guess

<a id="p-l54-01"></a>
**Take a guess · P-L54-01** · *prediction*

The router is configured like this: “for login, ask the management server first; if that does not work, use the local users”. One Saturday the server is down because of a fault. The technician tries to log in to the router. What happens?

- **A.** Nobody can log in until the server comes back on.
- **B.** The router lets anyone in, so that work is not blocked.
- **C.** After a wait, the router checks the local users.
- **D.** The router restarts to find the server again.

<a id="p-l54-02"></a>
**Take a guess · P-L54-02** · *prediction*

Same configuration, but the server **is working**. The consultant types the wrong password and the server answers “rejected”. Does the router now try the local users?

- **A.** No: it moves on to the next method only if the server **does not answer**.
- **B.** Yes: it always tries all the methods in the list, in order.
- **C.** Yes, but only if the consultant is connected to the console.
- **D.** No, and it blocks the username for 24 hours.

The answers will come in section 54.5.

<a id="l54_r"></a>
### What you need to know already

<a id="r-l54-01"></a>
**Quick check · R-L54-01**

On a Cisco device, how do you create a local user whose password is saved as a hash? And what do you write on the VTY lines so that they ask for a local username and password?

<details>
<summary>Feedback</summary>

`username tech secret …` (with `secret`, not `password`) in global configuration, and `login local` under `line vty`. With `transport input ssh`, the lines accept only SSH. Reread [25.4](L25_configurazione_base_ssh.md#l25_4) and [25.6 in L25](L25_configurazione_base_ssh.md#l25_6).

</details>

<a id="r-l54-02"></a>
**Quick check · R-L54-02**

What does TCP offer that UDP does not? A one-line answer is enough.

<details>
<summary>Feedback</summary>

A **connection** opened with the three-way handshake, acknowledgments and retransmission of lost pieces, and ordering. UDP just sends. Reread [22.3 in L22](L22_tcp_udp.md#l22_3).

</details>

<a id="r-l54-03"></a>
**Quick check · R-L54-03**

What does the principle of **least privilege** say?

<details>
<summary>Feedback</summary>

Each person has only the access they need for their job, and only for as long as they need it. Reread [53.6 in L53](L53_sicurezza_concetti.md#l53_6).

</details>

---

<a id="l54_2"></a>
## 54.2 The three As

Think of a hotel.

- At the front desk you show an ID: you prove **who you are**. This is **authentication**.
- They give you a key card that opens your room and the gym, but not the other rooms or the kitchen. The card decides **what you can do**. This is **authorization**.
- The minibar and your dinner go on the bill, with the date and time: the hotel records **what you did**. This is **accounting** (in networking, the word means keeping a record of activity; it has nothing to do with bookkeeping).

The initials form **AAA**, which is read “triple A”. On network devices, the three As become:

<a id="t-l54-01"></a>
**Table 54.1 · T-L54-01** · the three As on a network device

| A | Question | On the garage's router |
| --- | --- | --- |
| Authentication | Who are you? | the consultant types a username and password; the server checks them |
| Authorization | What can you do? | the server tells the router the consultant's **privilege level** (for example 15, meaning all commands) or which commands the consultant can use |
| Accounting | What did you do? | the router sends the server the start and end of every session and the commands that were run, with the user, the time, and the source address |

The order matters: you cannot authorize someone you have not identified yet, and accounting records what an **authorized** person did.

> **Common mistake · Authentication and authorization.** The two words look alike, and people mix them up all the time. A trick: auth**ent**ication is the **ent**rance (who you are, at the door); auth**oriz**ation is the h**oriz**on of what you can do once you are inside.

<a id="q-l54-01"></a>
**Stop and try · Q-L54-01** · *matching*

Match each fact with the right A.

| Fact | A |
| --- | --- |
| 1. The server confirms that the password for `consultant` is correct | a. authorization |
| 2. The server tells the router that `consultant` has privilege level 15 | b. accounting |
| 3. The line “consultant, R1-GARAGE, 10:04, configure terminal” appears on the server | c. authentication |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–b.** Checking the password is authentication; deciding the level is authorization; recording the command is accounting.

</details>

---

<a id="l54_3"></a>
## 54.3 Local users or a central server

With the **local users** from L25, each device keeps its own list. It is simple and it always works, even when the network is down. But with six devices and three people you have eighteen lines to keep in sync, and no central record of who did what.

With **centralized AAA**, the devices become **AAA clients** (in RADIUS jargon they are called **NAS**, *Network Access Server*): when someone tries to log in, the device **asks** the **AAA server**. The users live in one place only.

<a id="t-l54-02"></a>
**Table 54.2 · T-L54-02** · local users and an AAA server compared

| | Local users (L25) | AAA server |
| --- | --- | --- |
| Where the users are | on every device | on the server, just once |
| Adding or removing a person | on every device | on the server, one change |
| Authorization | privilege level written on every device | decided by the server, even command by command |
| Records | only the syslog messages, if configured | accounting of sessions and commands |
| If the network or the server is down | still works | you need a **backup plan**: the local users |

The last row is the reason why the local users **do not disappear**: they stay as a **fallback**, for the day when the server does not answer. You will see this in 54.5.

<a id="f-l54-01"></a>
**Figure 54.1**

![The consultant's laptop opens an SSH session to the router. The router asks the TACACS+ server to check the username and password, and then to say which privilege level to assign; the server answers positively and the consultant enters privileged EXEC mode. From then on, every command is recorded on the server through accounting.](../figure/L54/F-L54-01.svg)

The AAA flow: the consultant connects to the router with SSH; the router asks the management server who this person is and what they can do, and then reports what they did.

<a id="q-l54-02"></a>
**Stop and try · Q-L54-02** · *single choice*

The consultant's contract ends. With centralized AAA, what is enough to keep the consultant out of all six devices?

- **A.** Remove the consultant's user account from each device.
- **B.** Shut down the service port in VLAN 99.
- **C.** Change the key shared by the devices and the server.
- **D.** Disable the consultant's user account on the AAA server.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** This is exactly the work that AAA saves you: the consultant's account was never on the devices.
- **B.** Shutting down the port is a good extra defense, but it is not enough: the consultant could connect through another outlet in VLAN 99, and the credentials would still be valid.
- **C.** The key protects the conversation between the devices and the server. Changing it does not remove the account, and if you do not change it everywhere at the same moment, you block everyone's logins.
- **D.** Correct: the devices ask the server, and the server now answers “rejected”.

</details>

---

<a id="l54_4"></a>
## 54.4 Two protocols: TACACS+ and RADIUS

The router and the AAA server need a protocol to talk to each other. There are two, and the exam asks you to compare them.

**TACACS+** (*Terminal Access Controller Access-Control System Plus*) was created at Cisco; today it is described in a public IETF document (RFC 8907). Its features:

- it uses **TCP**, port **49**. There is a real connection, and if the server does not answer, the connection does not open. The router finds out at once if the service is stopped (the connection is refused), or after a wait if the computer is off;
- it **encrypts the whole body** of the message: username, password, commands, responses. Only a small header stays in plaintext;
- it **separates** the three As: authentication, authorization, and accounting are distinct exchanges. You can use TACACS+ for just one of the three, and you can authorize **command by command**;
- it is the typical choice for **device administration**: who gets into the switches and routers, with which privileges, and what they type.

**RADIUS** (*Remote Authentication Dial-In User Service*) is an **open standard** from the IETF (RFC 2865 and 2866), supported by all vendors:

- it uses **UDP**: port **1812** for authentication and authorization, **1813** for accounting (many devices, including Cisco's, still use the old ports **1645** and **1646** by default, so it is best to always write the ports explicitly);
- it **encrypts only the password**; the username and all the other data travel in plaintext;
- it **combines** authentication and authorization: the same response that says “accepted” (*Access-Accept*) also contains what the user can do (for example, which VLAN to put them in);
- it is the typical choice for **network access**: enterprise Wi-Fi with 802.1X (L51), switch ports with 802.1X, remote access VPNs.

<a id="t-l54-03"></a>
**Table 54.3 · T-L54-03** · TACACS+ and RADIUS compared

| | TACACS+ | RADIUS |
| --- | --- | --- |
| Origin | Cisco (now documented in RFC 8907) | IETF standard (RFC 2865, 2866) |
| Transport and ports | **TCP 49** | **UDP 1812** (authentication) and **1813** (accounting); old ports 1645/1646 |
| What it encrypts | **the whole body** of the message | **only the password** |
| The three As | **separate** | authentication and authorization **combined**; accounting separate |
| Authorization of individual commands | **yes** | not in a standard way |
| Typical use | **device administration** | **network access** (802.1X, Wi-Fi, VPN) |

So, at the garage: TACACS+ for the people who log in to the devices (the technician, you, the consultant); RADIUS for the employees who connect to the `Rossi-Staff` Wi-Fi, as in L51. The same `SRV-MGMT` does both jobs.

<a id="f-l54-02"></a>
**Figure 54.2**

![Comparison between a TACACS+ message, where only the header is readable and everything else is encrypted, and a RADIUS message, where the username and other attributes are readable and only the password is hidden.](../figure/L54/F-L54-02.svg)

What someone intercepting the traffic sees: in TACACS+ the whole body is unreadable; in RADIUS only the password is.

> **Under the hood · How strong is that encryption?** Neither TACACS+ nor RADIUS uses modern encryption: both mix the data with a sequence derived from the **shared key** (*shared secret*, the key that both sides know) using the MD5 algorithm, which is now considered weak. That is why the key must be long and the AAA traffic must travel on a separate management network, such as VLAN 99. There are versions of both protocols protected by **TLS**, the same encryption used by HTTPS websites: for RADIUS it is known as *RadSec*; for TACACS+ it has been a standard since the end of 2025 (RFC 9887). Not all devices support these versions yet.

> **On the exam.** You need to know table T-L54-03 by heart, above all these four pairs: **TCP 49** versus **UDP 1812/1813**; **the whole body** versus **only the password**; **three separate As** versus **authentication and authorization combined**; **device administration** versus **network access**.

<a id="q-l54-03"></a>
**Stop and try · Q-L54-03** · *multiple choice (more than one correct answer)*

Which statements are true of **TACACS+**? Select all the correct answers.

- **A.** It uses TCP on port 49.
- **B.** It encrypts only the password.
- **C.** It can authorize individual commands.
- **D.** It is the most widely used standard for enterprise Wi-Fi with 802.1X.
- **E.** It keeps authentication, authorization, and accounting separate.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct.
- **B.** RADIUS is the one that encrypts only the password; TACACS+ encrypts the whole body.
- **C.** Correct: this is one of the reasons why it is used for device administration.
- **D.** 802.1X uses RADIUS.
- **E.** Correct.

</details>

> **Break.** If you need one, stop here. When you come back, recite the four pairs from the “On the exam” box without looking.

---

<a id="l54_5"></a>
## 54.5 Method lists and fallback

On IOS, you turn on AAA with a single command, in global configuration:

```text
R1-GARAGE(config)# aaa new-model
```

From that moment, the device no longer uses the old rules of the lines (`login`, `login local`, the line `password`): to decide who gets in, it looks at the **method lists**. Until you write one, the VTY lines check the local users: that is why you must create the local user **before** this command. A method list says **where to ask, and in what order**. You read it from left to right:

```text
aaa authentication login default group MGMT-TACACS local
```

- `aaa authentication login`: the list is about the **authentication** of anyone who does a **login** (console, VTY);
- `default`: this is the **default** list, used by all the lines that do not specify another one. Instead of `default` you can write a name (for example `CONSOLE`) and assign the list to a line with `login authentication CONSOLE`;
- `group MGMT-TACACS`: the first method, the servers in the group `MGMT-TACACS`;
- `local`: the second method, the local users (`username … secret …`).

**The fallback rule.** The router moves on to the next method **only if the previous one does not answer** (in Cisco jargon, the previous method returns an *error*). If the method answers, even with a “no”, the decision is made.

| The server… | Result | Does the router try `local`? |
| --- | --- | --- |
| answers “accepted” (*PASS*) | the user gets in | no |
| answers “rejected” (*FAIL*) | the user stays out | **no** |
| does not answer (off, unreachable, no response within the timeout) | error | **yes** |

Here is the answer to **P-L54-01**: it is **C**. A server that is off **does not answer**: after the timeout (a few seconds for each server in the group), the router moves on to the next method, `local`, and the technician logs in with the local user. Logins are not blocked (**A**): preventing that is exactly the purpose of `local` at the end of the list. The router never lets just anyone in (**B**): to get access with no checks, you would have to write the method `none` on purpose, and that is never used for administrative access. And it does not restart (**D**).

Here is the answer to **P-L54-02**: it is **A**. The server **did answer**, with a rejection: the decision is made and `local` is not consulted. If the router tried the local users anyway (**B**), an attacker would have two chances to guess instead of one. Using the console does not change the rule (**C**). And blocking after too many attempts (**D**) does exist, but you configure it separately; it is not an effect of the list.

<a id="es-l54-01"></a>
**Worked example · ES-L54-01** · the emergency user

`R1-GARAGE` has the local user `emergency` (its password is in a sealed envelope in Marta's safe). The server knows `tech` and `consultant`, but **not** `emergency`. The list is `group MGMT-TACACS local`. Who gets in?

| Situation | Who tries | What the server answers | Do they get in? |
| --- | --- | --- | --- |
| Server on | `tech`, correct password | PASS | **yes** |
| Server on | `consultant`, wrong password | FAIL | **no** (`local` is not tried) |
| Server on | `emergency`, password from the envelope | FAIL: for the server, the user does not exist | **no** |
| Server off | `emergency`, password from the envelope | no answer | **yes**, after the wait, with the local user |
| Server off | `consultant`, correct password | no answer | **no**: `consultant` does not exist locally |

**The reasoning in brief:** first ask yourself whether the server **answers**. If it answers, the server decides. The next method decides only if the server does not answer. The emergency user works **only** when the server does not answer, and that is exactly what you want.

<a id="q-l54-04"></a>
**Stop and try · Q-L54-04** · *single choice*

A switch has the list `aaa authentication login default group MGMT-TACACS none`. The server is off, and a person with no credentials opens an SSH session to the switch. What is the risk?

- **A.** None: without the server, nobody can get in.
- **B.** That they get in: `none` means “no check”.
- **C.** None: the switch moves on to the local users by itself.
- **D.** That the switch freezes until the server is back.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** This would be true if the list ended with the server group; here there is another method after it.
- **B.** Correct: the server does not answer, so the switch moves on to the next method, and `none` accepts **without checking anything**. Knocking out the server is enough to get in.
- **C.** The local users are used only if `local` is written in the list.
- **D.** The switch keeps working: only the way it decides who gets in changes.

</details>

> **Under the hood · `local` first.** What about the opposite order, `local group MGMT-TACACS`? The local users are consulted **first**, even when the server is working: anyone who knows the password for `emergency` always gets in, and the central server no longer decides for everyone. What happens to a user who does not exist locally depends on the IOS version. The practical rule: **the server first, `local` after**.

---

<a id="l54_6"></a>
## 54.6 Configuring the AAA client on IOS XE

Now you configure `R1-GARAGE`. The technician has already prepared `SRV-MGMT`: the TACACS+ service is running, and it knows the users `tech`, `student` (yours, from L25), and `consultant` (with level 15, active only for the length of the contract). Among its clients, the server has registered `R1-GARAGE` with the address `192.168.10.237` and the shared key. How you do this on the server depends on the product (Cisco ISE, or free programs such as `tac_plus`): here we are interested in the device.

**Rule zero.** Before you touch AAA, **open a second session** (or stay connected to the console), and do not close it until you have checked that you can log in again. If you make a mistake, it is your way back in.

**Step 1 · the emergency user.**

```text
R1-GARAGE(config)# username emergency privilege 15 secret Example-Only-Lab-8
```

The password is an example: the real one, long and different for each device, goes in a sealed envelope. The local users from L25 can stay, but remember the worked example: when the server is on, the server decides.

**Step 2 · turning on AAA.**

```text
R1-GARAGE(config)# aaa new-model
```

**Step 3 · the server and the key.** With the current IOS XE syntax, you give the server a name, and then an address and a shared key:

```text
R1-GARAGE(config)# tacacs server SRV-MGMT
R1-GARAGE(config-server-tacacs)# address ipv4 192.168.10.234
R1-GARAGE(config-server-tacacs)# key Example-Key-Lab-2
R1-GARAGE(config-server-tacacs)# exit
```

The key must be **identical** to the one registered on the server for this client. This one is an example too: replace it with a long, random one.

**Step 4 · the server group.** Method lists point to a **group**, not to a single server. That way, if you add a second server tomorrow, you change the group and not the lists:

```text
R1-GARAGE(config)# aaa group server tacacs+ MGMT-TACACS
R1-GARAGE(config-sg-tacacs+)# server name SRV-MGMT
R1-GARAGE(config-sg-tacacs+)# exit
```

**Step 5 · the authentication lists.** One default list for everything, and one just for the console, **local only**: the console is your last resort and must not depend on the network.

```text
R1-GARAGE(config)# aaa authentication login default group MGMT-TACACS local
R1-GARAGE(config)# aaa authentication login CONSOLE local
R1-GARAGE(config)# line console 0
R1-GARAGE(config-line)# login authentication CONSOLE
R1-GARAGE(config-line)# exit
```

The VTY lines use the `default` list without you having to write it; the `transport input ssh` from L25 stays as it is.

**Step 6 · authorization.** The server decides the privilege level of anyone who logs in through the VTY lines: a user with level 15 goes straight to the `#` prompt, without `enable`.

```text
R1-GARAGE(config)# aaa authorization exec default group MGMT-TACACS local
```

Here too, `local` is the fallback: if the server is silent, the `privilege 15` written next to `emergency` applies. Be careful not to forget this line: with AAA on, it is `exec` authorization that assigns the level at login. Without it, even a user with `privilege 15` can end up at level 1, the default, and has to use `enable`. And on the **console**, `exec` authorization does not apply unless you configure `aaa authorization console`: there you log in at the `>` prompt and move to `#` with `enable` and the *enable secret* from L25.

**Step 7 · accounting.** The start and end of every session, and every level 15 command:

```text
R1-GARAGE(config)# aaa accounting exec default start-stop group MGMT-TACACS
R1-GARAGE(config)# aaa accounting commands 15 default start-stop group MGMT-TACACS
```

For accounting, the `local` method **does not exist**: the records go to a server. If no server in the group answers, the router discards those records once its attempts run out (this is why the syslog messages to `SRV-MGMT`, L46, are still useful).

**The result.** Here is what the AAA part of the configuration looks like:

```text
R1-GARAGE# show running-config | section aaa
aaa new-model
aaa group server tacacs+ MGMT-TACACS
 server name SRV-MGMT
aaa authentication login default group MGMT-TACACS local
aaa authentication login CONSOLE local
aaa authorization exec default group MGMT-TACACS local
aaa accounting exec default start-stop group MGMT-TACACS
aaa accounting commands 15 default start-stop group MGMT-TACACS
aaa session-id common
```

IOS adds the last line, `aaa session-id common`, by itself: it makes all the records of the same session carry the same ID number. The `tacacs server` block appears separately, further down in the configuration.

> **In the real world · The old syntax.** In many examples online (and in Packet Tracer) you will find `tacacs-server host 192.168.10.234 key …` and `radius-server host …`, all on one line. This is the syntax of earlier versions: on recent IOS XE it is deprecated or already replaced by the `tacacs server` and `radius server` blocks you used here. Both may appear on the exam.

**What about RADIUS?** The pattern is identical; the names of the blocks and the ports change:

```text
R1-GARAGE(config)# radius server SRV-MGMT-R
R1-GARAGE(config-radius-server)# address ipv4 192.168.10.234 auth-port 1812 acct-port 1813
R1-GARAGE(config-radius-server)# key Example-Key-Lab-3
R1-GARAGE(config-radius-server)# exit
R1-GARAGE(config)# aaa group server radius MGMT-RADIUS
R1-GARAGE(config-sg-radius)# server name SRV-MGMT-R
R1-GARAGE(config-sg-radius)# exit
R1-GARAGE(config)# aaa authentication login default group MGMT-RADIUS local
```

The garage keeps TACACS+ for device administration: this block is only here so that you recognize the form.

**Checking.** Three checks, starting with the simplest.

1. **Does the server answer?** `test aaa group` tries an authentication without opening a session:

```text
R1-GARAGE# test aaa group MGMT-TACACS consultant Example-Only-Lab-7 legacy
Attempting authentication test to server-group MGMT-TACACS using tacacs+
User was successfully authenticated.
```

(The password stays in the command history: use a test user, or change the password afterward. Cisco's documentation is not consistent about this command: the TACACS+ troubleshooting guide uses it this way, while the command reference says that it does not work with TACACS+. If you get an error, test with a real login from a second session.)

2. **Is the conversation with the server healthy?** `show tacacs` counts connections and messages (output shortened; the fields vary a little between versions):

```text
R1-GARAGE# show tacacs

Tacacs+ Server -  public  :
               Server name: SRV-MGMT
            Server address: 192.168.10.234
               Server port: 49
              Socket opens:          6
             Socket closes:          6
             Socket aborts:          0
             Socket errors:          0
           Socket Timeouts:          0
   Failed Connect Attempts:          0
        Total Packets Sent:         14
        Total Packets Recv:         14
```

As many connections closed as opened, no errors or timeouts, as many messages received as sent: all is well. If **Socket Timeouts** or **Failed Connect Attempts** go up and the received messages stay the same, the router cannot talk to the server: wrong address, server off, or a filter that blocks TCP 49.

3. **The real login.** From the consultant's laptop (or from another session), with the server on:

```text
C:\> ssh consultant@192.168.10.237
consultant@192.168.10.237's password:

R1-GARAGE# show privilege
Current privilege level is 15
```

The consultant arrived **directly** at the `#` prompt: level 15 came from the server (authorization). Meanwhile, the accounting records appear on the server. The format depends on the product; the content is this:

| Time | User | Device | From | Event |
| --- | --- | --- | --- | --- |
| 10:02:11 | consultant | 192.168.10.237 | 192.168.10.235 | session start (exec start) |
| 10:04:37 | consultant | 192.168.10.237 | 192.168.10.235 | command `configure terminal` |
| 10:05:02 | consultant | 192.168.10.237 | 192.168.10.235 | command `interface GigabitEthernet0/0/2` |
| 10:05:20 | consultant | 192.168.10.237 | 192.168.10.235 | command `description Link to body shop` |
| 10:09:48 | consultant | 192.168.10.237 | 192.168.10.235 | session end (exec stop) |

Notice that `show privilege`, which the consultant ran right after logging in, is missing. Like many `show` commands, it is a level 1 command, and the line `aaa accounting commands 15` records only level 15 commands (`show running-config` is one of them). To record the others too, you need `aaa accounting commands 1 …`.

<a id="q-l54-05"></a>
**Stop and try · Q-L54-05** · *read an output*

After some work on the server, the technician runs `show tacacs` twice, one minute apart, while you try to log in. Between the two runs you see: Socket opens from 6 to 6, Failed Connect Attempts from 0 to 2, Total Packets Recv from 14 to 14. You got in with `emergency`. What happened?

- **A.** The server rejected your password.
- **B.** The router encrypted the password incorrectly, with the wrong key.
- **C.** The router could not open the TCP connection to the server, and moved on to the local users.
- **D.** All normal: with `emergency`, the server is not consulted.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** A rejection needs a successful connection and a received message; here no connection was opened. And with a rejection, you would not have gotten in.
- **B.** With a wrong key, the TCP connection would still open (Socket opens would go up); the problem would be in the content.
- **C.** Correct: the failed connection attempts tell you that the server did not answer on TCP 49. The router treated this as an error in the first method and used `local`. Someone should check the TACACS+ service on the server.
- **D.** With the `default` list, the router **always** asks the server first, whatever the username is.

</details>

---

<a id="l54_7"></a>
## 54.7 Don't lock yourself out

AAA is one of the few topics where a configuration mistake can leave you **locked out of your own device**. The typical cases:

- a list **without `local`** at the end, and a server that does not answer: nobody gets in;
- no local user, or local users with a password that nobody remembers;
- the `default` list used **by the console too**, which then depends on the network;
- command authorization (`aaa authorization commands`) that is misconfigured: you get in, but every command is denied;
- a different key on the device and on the server.

If you lock yourself out remotely, you still have the console. If you are locked out of the console too, check the server first: if it is off, unreachable, or has a different key, fixing the problem there is often enough. If it is not, what is left is the **password recovery procedure**: you go to the device, restart it and interrupt the startup, boot it without the saved configuration, and correct the configuration. It works, but it means going to the garage at night with your laptop and the console cable.

> **In the real world · The `reload in` safety net.** Before a risky change made remotely, some technicians type `reload in 15`: if they do not cancel it with `reload cancel` within 15 minutes, the device restarts with the **saved** configuration, that is, the one from before the change. This works only if you have not yet saved with `copy running-config startup-config`. And a restart interrupts traffic: on a live network, use it with care, at a time agreed with Marta.

<a id="cg-l54-01"></a>
**Guided case · CG-L54-01** · Friday night

On `SW3-GARAGE`, another technician wrote this configuration and saved it. On Saturday morning, `SRV-MGMT` is off for disk maintenance.

```text
aaa new-model
tacacs server SRV-MGMT
 address ipv4 192.168.10.234
 key Example-Key-Lab-2
aaa group server tacacs+ MGMT-TACACS
 server name SRV-MGMT
aaa authentication login default group MGMT-TACACS
```

1. The technician tries to log in with SSH. The server does not answer; is there a next method in the list? **____**. Result: **____**.
2. The technician goes to the console. Which list does the console use? **____**. Result: **____**.
3. What is missing? Write the lines that would have prevented the problem: **____**.

<details>
<summary>Feedback</summary>

1. **No**: the list has only `group MGMT-TACACS`. The method returns an error and there is no fallback: **access denied**.
2. The console does not have a list of its own, so it uses **`default`**: it depends on the server too. **Access denied** on the console as well.
3. The local user, the fallback, and the list just for the console are missing:

```text
username emergency privilege 15 secret Example-Only-Lab-8
aaa authentication login default group MGMT-TACACS local
aaa authentication login CONSOLE local
line console 0
 login authentication CONSOLE
```

With these lines, when the server is off, SSH works with `emergency` after the wait, and the console always works. Without them, nobody gets in until the server answers again; if the server cannot come back, the only thing left is password recovery in front of the switch.

</details>

> **Common mistake · “I tried it and it works.”** Testing with the server **on** proves only half of the configuration. Before you save, also test the case where the server does not answer (in the lab, stop the service; on a live network, run an agreed test). The fallback is the part that saves your Saturday morning.

---

<a id="l54_8"></a>
## 54.8 Lab: the consultant gets in, and the server goes down

<a id="a-l54-01"></a>
**Activity · A-L54-01** · AAA with TACACS+ in Packet Tracer

Open the network from L53 and save it as `L54_aaa.pkt`. Add one more laptop, `LAPTOP-CONS`, in VLAN 99 (`192.168.10.235/28`, gateway `.225`). Without HSRP, `R1-GARAGE` has the address `192.168.10.225` in VLAN 99. Turn on SSH on the router, as in L25, with an example *enable secret*, `Example-Only-Lab-1`.

> In Packet Tracer, routers use the **old syntax** (`tacacs-server host …`); the block syntax from 54.6 is available starting with version 9.2. **Authentication** works. **Authorization** does not: the commands are accepted but have no effect. **Accounting** is not part of this lab: you study it in 54.6.

1. **The server.** Click `SRV-MGMT` → *Services* → **AAA**. Set the service to *On*. In *Network Configuration*, add a client: *Client Name* `R1-GARAGE`, *Client IP* `192.168.10.225`, *Secret* `Example-Key-Lab-2`, *ServerType* **Tacacs**; click *Add*. In *User Setup*, add the user `consultant` with the password `Example-Only-Lab-7`; click *Add*.
2. **The emergency user.** On the router, in global configuration: `username emergency privilege 15 secret Example-Only-Lab-8`.
3. **AAA and the server.** `aaa new-model`, then `tacacs-server host 192.168.10.234 key Example-Key-Lab-2`.
4. **The lists.** `aaa authentication login default group tacacs+ local` (in Packet Tracer, the default group is simply called `tacacs+`). Then `aaa authentication login CONSOLE local` and, under `line console 0`, `login authentication CONSOLE`. Before you leave the console, check that the user `emergency` is there: from now on, it is the only way in from the console.
5. **The test with the server on.** From `LAPTOP-CONS`, *Desktop → Command Prompt*: `ssh -l consultant 192.168.10.225`, password `Example-Only-Lab-7`. Then log out (`exit`) and try `ssh -l emergency 192.168.10.225`.
6. **The test with the server off** (optional in Packet Tracer). First write down your prediction: which of the two gets in? Then, on `SRV-MGMT`, set the AAA service to *Off* and repeat the two tests from step 5.

<details>
<summary>What to expect</summary>

5. `consultant` **gets in**: the router asked the server, which answered “accepted”. In Packet Tracer, expect the `>` prompt, because nobody has **authorized** a higher level: you move to `#` with `enable` and the *enable secret*. `emergency` **does not get in**: the server answers and does not know this user.
6. On real IOS, `consultant` **does not get in** (the user does not exist locally), while `emergency` **gets in**, after a few seconds of waiting: the server does not answer and the router moves on to `local`. These are the two predictions from this lesson. In Packet Tracer, the move to the fallback is not guaranteed: if `emergency` does not get in either, reread the list (`group tacacs+ local`, in this order); if it is correct, the simulator is the cause. The console, with the `CONSOLE` list, asks the server nothing.

   If, instead, `emergency` already gets in at step 5, check the order of the list. If nobody gets in at step 5, check that *Client IP* and *Secret* on the server match the router's address and key.

Set the AAA service back to *On* when you are done.

</details>

<a id="a-l54-02"></a>
**Activity · A-L54-02** · a variation with no instructions

In the same file, add a second ISR4331 router, `R2-GARAGE`: G0/0/1 `192.168.10.238/28`, connected to a free port on `SW1-OFFICE` set as an access port in VLAN 99, with SSH as in L25. Let the consultant in there too, this time with **RADIUS** instead of TACACS+. You need: a second client on the server (with the right type), the line `radius-server host …` on the router, and a list that uses the `radius` group with local fallback. (On a real switch the commands would be the same; the 2960 in Packet Tracer may not accept them.)

<details>
<summary>What to expect</summary>

On the server: client `R2-GARAGE`, IP `192.168.10.238`, *ServerType* **Radius**, a key of your choice. On R2: `username emergency privilege 15 secret …`, `aaa new-model`, `radius-server host 192.168.10.234 key …`, `aaa authentication login default group radius local`, and SSH on the VTY lines as in L25. With `ssh -l consultant 192.168.10.238` from `LAPTOP-CONS`, the consultant gets in. With the server off, on real IOS, only `emergency` would be able to get in: trying it here is optional, as in step 6 of A-L54-01. If nothing works, check the **ports**: the client and the server must use the same one. If the server's *AAA* tab shows a RADIUS port, for example the old **1645**, write it on the router too: `radius-server host 192.168.10.234 auth-port 1645 key …`. It is the same trap as in 54.4, this time live.

</details>

<a id="ct-l54-01"></a>
**Your turn · CT-L54-01** · Conti Woodworking

*(A separate case; the addresses are made up.)* Conti Woodworking, from L10, now has four IOS XE switches, managed from the network `10.10.99.0/24`. Its AAA server is `10.10.99.20` and speaks **TACACS+**. The owner asks for the following:

- the server decides who gets in, with local fallback if it does not answer;
- the console always works, even with the network down;
- the server decides the privilege level;
- the start and end of every session are recorded.

Write the complete configuration for one switch (server name `AAA-CONTI`, group `CONTI-TACACS`, example key and password of your choice) and say in what order you would apply it so as not to lock yourself out.

<details>
<summary>Solution</summary>

```text
username emergency privilege 15 secret Example-Only-Lab-5
aaa new-model
tacacs server AAA-CONTI
 address ipv4 10.10.99.20
 key Example-Key-Lab-6
aaa group server tacacs+ CONTI-TACACS
 server name AAA-CONTI
aaa authentication login default group CONTI-TACACS local
aaa authentication login CONSOLE local
aaa authorization exec default group CONTI-TACACS local
aaa accounting exec default start-stop group CONTI-TACACS
line console 0
 login authentication CONSOLE
```

A safe order: (1) stay connected on the console or keep a second session open; (2) the **local user** first; (3) `aaa new-model`; (4) the server and the group; (5) the authentication lists, with `CONSOLE` right away; (6) authorization and accounting; (7) test with the server on **and** with the server not answering; (8) save only at the end. A good answer explains why the local user comes before `aaa new-model`: from that moment, the VTY lines look for the local users or the servers, and with neither of them, nobody gets in remotely.

</details>

---

<a id="l54_9"></a>
## 54.9 Explain it in your own words

<a id="e-l54-01"></a>
**Explain it in your own words · E-L54-01** · *open answer*

Marta asks: “Why all this work? We could have just given the consultant the technician's password.” Answer her in 5–7 lines. Use the words authentication, authorization, accounting, and fallback.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that with a **personal user account** on the server you always know **who** logged in (authentication), and you can remove that account in a single place;
- explains that the server decides **what** the person can do (authorization);
- explains that every session and every command is **recorded** (accounting);
- mentions the local **fallback** for when the server does not answer.

**Example:** “If the consultant uses the technician's password, the devices see them as the same person: if something goes wrong, we do not know who did it, and at the end of the contract we would have to change the password everywhere. With the server, the consultant has their own username: the devices ask the server who this person is (authentication) and what they can do (authorization), and the server writes down every session and every command (accounting). When the contract ends, we disable that account once and we are done. And if the server fails, there is a fallback: an emergency password in a sealed envelope in your safe.”

</details>

---

<a id="l54_r2"></a>
## Summary

- **AAA:** **authentication** (who you are), **authorization** (what you can do), **accounting** (what you did). The devices are **AAA clients** (NAS) and ask an **AAA server**.
- Central server: users in one place only, authorization decided by the server, a record of sessions and commands. The **local users** stay as a **fallback**.
- **TACACS+:** TCP **49**, encrypts **the whole body**, three **separate** As, authorization of individual commands, typical for **device administration**. **RADIUS:** UDP **1812/1813** (old ports 1645/1646), encrypts **only the password**, authentication and authorization **combined**, open standard, typical for **network access** (802.1X, Wi-Fi, VPN).
- IOS XE configuration: `aaa new-model`; `tacacs server NAME` with `address ipv4` and `key`; `aaa group server tacacs+ GROUP` with `server name`; `aaa authentication login default group GROUP local`; `aaa authorization exec default group GROUP local`; `aaa accounting exec|commands 15 default start-stop group GROUP`. Old syntax: `tacacs-server host … key …`.
- **Fallback:** the next method is tried only if the previous one **does not answer**; a **rejection** is final. `local` goes **after** the server group. For accounting, `local` does not exist.
- To avoid locking yourself out: local user before `aaa new-model`, a **local-only list for the console**, a second session open, and a test with the server off too. Check with `test aaa group`, `show tacacs`, `show privilege`.

---

<a id="l54_v"></a>
## 54.10 Lesson quiz

Twelve questions; the last four review L25, L22, L53, and L15. Write down how sure you are, then check your answers in section 54.11.

<a id="v-l54-01"></a>
### V-L54-01 · single choice

Which AAA function records the commands run by a user?

- **A.** Authentication.
- **B.** Authorization.
- **C.** Accounting.
- **D.** Fallback.

<a id="v-l54-02"></a>
### V-L54-02 · matching

Match each feature with the protocol.

| Feature | Protocol |
| --- | --- |
| 1. UDP 1812 and 1813 | a. TACACS+ |
| 2. Encrypts the whole body of the message | b. RADIUS |
| 3. Used for 802.1X on Wi-Fi | |
| 4. TCP 49 | |
| 5. Combines authentication and authorization | |

<a id="v-l54-03"></a>
### V-L54-03 · single choice

Which line creates an authentication list that uses the TACACS+ servers in the group `MGMT-TACACS` and, if they do not answer, the local users?

- **A.** `aaa authentication login default local group MGMT-TACACS`
- **B.** `aaa authentication login default group MGMT-TACACS none`
- **C.** `aaa authorization exec default group MGMT-TACACS local`
- **D.** `aaa authentication login default group MGMT-TACACS local`

<a id="v-l54-04"></a>
### V-L54-04 · scenario

On `R2-GARAGE` the list is `group MGMT-TACACS local`. The server is on. The technician tries to log in with the local user `emergency`, which the server does not know. Does the technician get in? Why? And what if the server were off?

<a id="v-l54-05"></a>
### V-L54-05 · find the mistake

A colleague proposes this configuration for `SW2-STOREROOM` and wants to save it right away:

```text
aaa new-model
tacacs server SRV-MGMT
 address ipv4 192.168.10.234
 key Example-Key-Lab-2
aaa group server tacacs+ MGMT-TACACS
 server name SRV-MGMT
aaa authentication login default group MGMT-TACACS
```

There is no `username` on the switch. What is the risk, and what would you add?

<a id="v-l54-06"></a>
### V-L54-06 · true or false, with reasons

“RADIUS encrypts the entire message between the device and the server, just like TACACS+.”

<a id="v-l54-07"></a>
### V-L54-07 · put in order

Put in order the steps for turning on AAA on a device **without the risk of locking yourself out**.

- **A.** Configure `aaa authentication login default group … local`.
- **B.** Create a local user with `username … secret …`.
- **C.** Enter `aaa new-model`.
- **D.** Test the login from a second session, with the server on and off, then save.
- **E.** Define the TACACS+ server and the server group.

<a id="v-l54-08"></a>
### V-L54-08 · multiple choice (more than one correct answer)

Which statements are true? Select all the correct answers.

- **A.** After `aaa new-model`, the VTY lines without a named list use the `default` list.
- **B.** For accounting, you can use the `local` method as a fallback.
- **C.** A server group lets you add a second server without changing the lists.
- **D.** If the server answers “rejected”, the router tries the next method.
- **E.** The AAA server must have the client registered with its address and the same key.

<a id="v-l54-09"></a>
### V-L54-09 · review L25 · single choice

Which command creates a local user whose password is saved as a hash?

- **A.** `username emergency password Example-Only-Lab-8`
- **B.** `password Example-Only-Lab-8` under `line vty 0 4`
- **C.** `enable password Example-Only-Lab-8`
- **D.** `username emergency secret Example-Only-Lab-8`

<a id="v-l54-10"></a>
### V-L54-10 · review L22 · single choice

TACACS+ uses TCP. What advantage does this give the router, compared with a protocol over UDP, when the server computer is on but the TACACS+ service is stopped?

- **A.** None: with UDP and with TCP, the router notices in the same way.
- **B.** The router finds out at once, because the TCP connection is refused.
- **C.** TCP turns the server on remotely.
- **D.** TCP encrypts the data, UDP does not.

<a id="v-l54-11"></a>
### V-L54-11 · review L53 · single choice

Giving the consultant a personal user account that expires at the end of the contract mainly applies the principle of…

- **A.** least privilege.
- **B.** defense in depth.
- **C.** availability.
- **D.** segmentation.

<a id="v-l54-12"></a>
### V-L54-12 · review L15 · calculation

`SRV-MGMT` is `192.168.10.234/28`. The consultant's laptop is `192.168.10.235`, and `R1-GARAGE` has `192.168.10.237` in the same VLAN. What is the network's address range? Do all three addresses fall inside it?

---

<a id="l54_s"></a>
## 54.11 Explained solutions

<a id="s-v-l54-01"></a>
### Solution V-L54-01

**Correct answer: C.**

- **A.** Authentication checks who you are, before you get in.
- **B.** Authorization decides what you can do; it does not record what you did.
- **C.** Correct: accounting records sessions and commands.
- **D.** Fallback is not one of the three As: it is the move to the next method in a list.

Reread [54.2](#l54_2).

<a id="s-v-l54-02"></a>
### Solution V-L54-02

**1–b, 2–a, 3–b, 4–a, 5–b.** Reread [54.4](#l54_4) and table T-L54-03.

<a id="s-v-l54-03"></a>
### Solution V-L54-03

**Correct answer: D.**

- **A.** The order is reversed: the local users would be consulted first, not as a fallback.
- **B.** With `none` as the fallback, **anyone** would get in when the server does not answer.
- **C.** This is an **authorization** list, not an authentication list.
- **D.** Correct: first the group, then `local` as the fallback.

Reread [54.5](#l54_5).

<a id="s-v-l54-04"></a>
### Solution V-L54-04

With the server on, the technician **does not get in**: the server **answers** with a rejection (for the server, `emergency` does not exist) and the router does not try `local`. With the server off, the technician **gets in**, after the wait: the group returns an error and the router moves on to the local users. Reread [54.5](#l54_5) and example ES-L54-01.

<a id="s-v-l54-05"></a>
### Solution V-L54-05

The risk is **getting locked out**: the list has no fallback, and there are no local users. If the server does not answer (off, unreachable, wrong key), nobody gets in, either over SSH or from the **console**, which without its own list uses `default`. You would first have to fix the server (turn it back on, restore the link, or correct the key there); if that is not possible, what is left is password recovery in front of the switch. To add before saving: `username emergency privilege 15 secret …`, `local` at the end of the `default` list, and a local-only `CONSOLE` list assigned to `line console 0`. And test with the server off. Reread [54.7](#l54_7).

<a id="s-v-l54-06"></a>
### Solution V-L54-06

**False.** RADIUS hides **only the password** (the *User-Password* attribute); the username and the other attributes travel in readable form. TACACS+ encrypts the whole body of the message. Reread [54.4](#l54_4).

<a id="s-v-l54-07"></a>
### Solution V-L54-07

**Correct order: B, C, E, A, D.** First the local user (the fallback must exist before AAA starts deciding), then `aaa new-model`, then the server and the group (the list must point to something that exists), then the list, and finally the full test and the save. Reread [54.6](#l54_6) and [54.7](#l54_7).

<a id="s-v-l54-08"></a>
### Solution V-L54-08

**Correct answers: A, C, E.**

- **A.** Correct: `default` applies to all the lines that do not specify another list.
- **B.** For accounting, the `local` method does not exist: the records go to a server.
- **C.** Correct: the lists point to the group; you add the server to the group.
- **D.** A rejection is an answer: the decision is made, and the next method is not tried.
- **E.** Correct: if the client is not registered (right address, same key), the server does not answer or cannot read the messages.

Reread [54.5](#l54_5) and [54.6](#l54_6).

<a id="s-v-l54-09"></a>
### Solution V-L54-09

**Correct answer: D.**

- **A.** With `password`, the password is saved in plaintext (or with weak encryption, if `service password-encryption` is on).
- **B.** This is the line password, with no username: exactly what local users and AAA replace.
- **C.** `enable password` protects the entry to privileged EXEC mode; it does not create users, and it is in plaintext.
- **D.** Correct: `secret` saves it as a hash.

Reread [25.4 in L25](L25_configurazione_base_ssh.md#l25_4).

<a id="s-v-l54-10"></a>
### Solution V-L54-10

**Correct answer: B.**

- **A.** UDP does not open a connection and has no way of its own to refuse one. The computer can report the closed port with an ICMP “port unreachable” message (L22), but that message can be filtered or ignored: then the router waits until the timeout expires. With TCP, the refusal arrives at once. If the computer were off, though, the router would have to wait for the timeout even with TCP.
- **B.** Correct: the computer answers the request to open the connection with an `RST`; the router knows that the method has returned an error and moves on to the next one.
- **C.** No transport protocol turns on a server.
- **D.** TCP does not encrypt anything: the encryption in TACACS+ belongs to TACACS+ itself.

Reread [22.3 in L22](L22_tcp_udp.md#l22_3).

<a id="s-v-l54-11"></a>
### Solution V-L54-11

**Correct answer: A.**

- **A.** Correct: only the access they need, only for as long as they need it.
- **B.** Defense in depth is the sum of several layers; here the point is **how much** access to give one person.
- **C.** Availability is a property to protect, not a principle for granting access.
- **D.** Segmentation divides the network into zones.

Reread [53.6 in L53](L53_sicurezza_concetti.md#l53_6).

<a id="s-v-l54-12"></a>
### Solution V-L54-12

A /28 has blocks of 16 addresses: 224, 240… `.234` is in the block **192.168.10.224–192.168.10.239** (network `.224`, broadcast `.239`, hosts from `.225` to `.238`). `.235` and `.237` fall inside it: all three are on the same network, VLAN 99. Reread [15.6 in L15](L15_subnetting_1.md#l15_6).

---

<a id="l54_k"></a>
## 54.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L54-01 | The three As? | Authentication (who you are), authorization (what you can do), accounting (what you did) |
| K-L54-02 | TACACS+: transport and port? | TCP 49 |
| K-L54-03 | RADIUS: transport and ports? | UDP 1812 (authentication) and 1813 (accounting); old ports 1645/1646 |
| K-L54-04 | What do TACACS+ and RADIUS encrypt? | TACACS+ the whole body; RADIUS only the password |
| K-L54-05 | Typical use of TACACS+ and of RADIUS? | TACACS+ device administration; RADIUS network access (802.1X, Wi-Fi, VPN) |
| K-L54-06 | The command that turns on AAA? | `aaa new-model` |
| K-L54-07 | A login list with a server and local fallback? | `aaa authentication login default group GROUP local` |
| K-L54-08 | When does the device move on to the next method? | Only if the previous one does not answer (error), not if it rejects the login |
| K-L54-09 | How do you protect the console from an unreachable server? | A local-only list (`aaa authentication login CONSOLE local`) and `login authentication CONSOLE` on `line console 0` |
| K-L54-10 | Commands for checking AAA? | A real login from a second session, `show tacacs`, `show privilege`; `test aaa group`, if your version accepts it |

---

<a id="l54_f"></a>
## Lesson sources

- T. Dahm and others, *The Terminal Access Controller Access-Control System Plus (TACACS+) Protocol*, RFC 8907, 2020.
- C. Rigney and others, *Remote Authentication Dial In User Service (RADIUS)*, RFC 2865, 2000; C. Rigney, *RADIUS Accounting*, RFC 2866, 2000.
- S. Winter and others, *Transport Layer Security (TLS) Encryption for RADIUS*, RFC 6614, 2012 (RadSec, experimental); T. Dahm and others, *TACACS+ over TLS 1.3*, RFC 9887, December 2025 (device support still to be checked).
- Cisco, *Security and VPN Configuration Guide*, IOS XE 17.x (chapters “Configuring Authentication” and “Configuring TACACS”), and *Security Configuration Guide*, Catalyst 9300, IOS XE 17.17 (“Configuring RADIUS”): syntax of `tacacs server` and `aaa group server`, method lists, default RADIUS ports 1645/1646. Chapters “Configuring Authorization” and “Configuring Accounting” → source not yet confirmed.
- Cisco, *Troubleshoot TACACS on Catalyst 9000 Series Switches*, document 200467 (`test aaa group` with `legacy`).
- Cisco, *Security Command Reference*, entries `test aaa group`, `show tacacs`, `aaa session-id` (output format still to be checked on real IOS XE).
- Cisco, *User Security Configuration Guide, Cisco IOS Release 15S*, chapter “Configuring Security with Passwords, Privileges, and Logins” (levels 1 and 15, `show privilege`), https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_usr_cfg/configuration/15-s/sec-usr-cfg-15-s-book/sec-cfg-sec-4cli.html.
- Cisco, *System Message Guide*, IOS XE SD-WAN 16.12, AAA messages (`DROPACCTFAIL`: accounting record dropped after the attempts), https://www.cisco.com/c/en/us/td/docs/routers/sdwan/sem/xe-16-12/ISR/b-sem-sd-wan-16-12-x/m-sem-sd-wan-16-12-x-AAA-COMMON_FIB.pdf.
- Cisco Packet Tracer, online help: AAA commands on the router, https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm; frequently asked questions, on authorization having no effect, https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm. Cisco Networking Academy, Packet Tracer activities *Configure AAA Authentication on Cisco Routers* and *Configure Server-based AAA with TACACS+ and RADIUS*, from the courses on netacad.com. → source not yet confirmed.
- R. Braden, *Requirements for Internet Hosts - Communication Layers*, RFC 1122, 1989, § 4.1.3.1 (ICMP “port unreachable” for a closed UDP port).
- Cisco, official exam topics for 200-301 v2.0, objective 4.1.

The consultant's company, the users `consultant` and `emergency`, the keys, and the passwords (`Example-…`) are made up and are only for the lab: never reuse them on real devices. Conti Woodworking is the separate case from L10; its addresses are made up. The format of the accounting records in the table in 54.6 is simplified: every AAA server has its own.

---

[← Lesson 53 · Thinking about security](L53_sicurezza_concetti.md) · [Contents](../README.md#contents) · [Lesson 55 · Standard ACLs →](L55_acl_standard.md)
