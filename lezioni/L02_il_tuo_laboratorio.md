<a id="l02"></a>
# Lesson 2 · Your lab

*Part 0 · Before you begin*

| | |
| --- | --- |
| **Time** | About two hours, including the time to install Packet Tracer. You can split it into two sessions: first sections 2.2–2.5, on your PC; then 2.6–2.8, with the simulator. |
| **You need** | Your computer (Windows, macOS, or Linux), an Internet connection, and an email address to create your free Cisco account. Your study log. |
| **Before this lesson** | [L01 How to use this book (and how learning really works)](L01_come_usare_il_libro.md) |
| **CCNA v2.0 exam** | No direct objective. It prepares you for 2.4 (*ping* and connectivity troubleshooting), which you will study in L21 and L65. |

**By the end of this lesson, you will be able to:**

1. tell apart the three “labs” you will use in this book: paper and pencil, your PC, and the simulator;
2. open a terminal on your system and read your IP address;
3. use `ping` and read its result: reply, time, loss;
4. install Cisco Packet Tracer and build your first small network;
5. watch, in a simulation, a message travel from one PC to another.

---

<a id="l02_1"></a>
## 2.1 Today's problem: “don't touch the garage's network!”

You have decided to help Marta, and your first idea is the one everybody has: start playing with the garage's network right away. Marta stops you with a smile, but she means it:

> “The shop software has to keep running, the estimates have to go out, and the accountant is coming on Friday. Experiment all you want, but not here.”

She is right. No professional learns on a network that has to work. Electricians practice on a training panel, pilots in a flight simulator. We need a **lab**: a place to try things, make mistakes, break everything, and start over, with no consequences.

The good news is that you don't have to buy anything. This book's lab fits entirely inside your computer.

<a id="l02_p"></a>
### Take a guess

<a id="p-l02-01"></a>
**Take a guess · P-L02-01** · *prediction*

You unplug the network cable and turn off the Wi-Fi on your computer. Then you ask it to send a test message (a *ping*) to the special address `127.0.0.1`. What happens?

- **A.** An error: without a network, nothing can be sent.
- **B.** The message leaves and gets lost along the way.
- **C.** A reply arrives: the message never even leaves the computer.
- **D.** The computer reconnects by itself in order to send it.

<a id="p-l02-02"></a>
**Take a guess · P-L02-02** · *prediction*

Packet Tracer, the program we are going to install, is a network simulator. What do you expect it to do?

- **A.** It lets you build virtual networks with simulated Cisco devices, which you configure like real ones.
- **B.** It checks your home network and tells you what is wrong with it.
- **C.** It is a video game about networks, with no real commands.
- **D.** It is only for drawing network diagrams.

The answers will come in sections 2.5 and 2.6.

<a id="l02_r"></a>
### What you need to know already

<a id="r-l02-01"></a>
**Quick check · R-L02-01**

What must you always do before you look at the feedback?

<details>
<summary>Feedback</summary>

**Answer**, even if you only write the letter or the result in your notebook, and note how sure you are (*sure*, *unsure*, *guessing*). If you could not remember, reread [1.5 in L01](L01_come_usare_il_libro.md#l01_5).

</details>

<a id="r-l02-02"></a>
**Quick check · R-L02-02**

Yesterday you reviewed a card and got it right. Which box does it go into?

<details>
<summary>Feedback</summary>

It depends on where it was. Each correct answer moves it up **one** box: from “tomorrow” to “in 3 days”, from “in 3 days” to “in 1 week”, and so on. If you got stuck, reread the [card example in L01](L01_come_usare_il_libro.md#es-l01-01).

</details>

<a id="r-l02-03"></a>
**Quick check · R-L02-03**

What do you write in your study log next to each answer, besides the answer itself?

<details>
<summary>Feedback</summary>

How **sure** you are: *sure*, *unsure*, or *guessing*. Then, after the feedback, whether you were right; and if you got stuck, where, what help you used, and your new attempt. Reread [1.7 in L01](L01_come_usare_il_libro.md#l01_7).

</details>

---

<a id="l02_2"></a>
## 2.2 Three labs

In this book you will use three kinds of lab, one after the other.

<a id="f-l02-01"></a>
**Figure 2.1**

![Three panels: paper and pencil for calculations and reasoning, your own PC for observing a real network, and the Packet Tracer simulator for configuring virtual Cisco devices.](../figure/L02/F-L02-01.svg)

The three labs of this book: you start with paper and pencil, move on to your own PC, and then reach the simulator.

| Lab | What you do there | When |
| --- | --- | --- |
| **Paper and pencil** | Conversions, address calculations, diagrams, reasoning | Mostly in Parts I–III, but you will use it throughout the book |
| **Your PC** | You observe a real network, the one in your home: your address (your PC's “house number” on the network), your gateway (the device that connects you to the rest of the world, at home usually the router supplied by your Internet provider), the path to the Internet. Only commands that **look**, not commands that change things | From this lesson on, throughout the book |
| **Packet Tracer** | You build virtual networks with simulated PCs and network devices (switches, routers: you will get to know them along the way) and configure them like real ones | From this lesson for a first taste; every day from Part IV on |

> **Under the hood · Other labs.** Professionals also use real devices (often secondhand, bought for a few euros) and more powerful tools that run real Cisco software: Cisco Modeling Labs, GNS3, containerlab. You don't need them to follow this book. When a lab does need them, we will tell you, and we will give you an alternative in Packet Tracer.

> **Common mistake · Experimenting on someone else's network.** The network at your office, your school, or your neighbor's house is not a lab. Even a harmless command, if you repeat it or misuse it, can disrupt someone's work; and trying to “get into” devices that are not yours is not allowed. In this book, on your PC you will only use commands that **observe**. You will use the simulator for everything that **changes** a network.

<a id="q-l02-01"></a>
**Stop and try · Q-L02-01** · *single choice*

You want to try configuring a Cisco switch for the first time. Where do you do it?

- **A.** In Packet Tracer.
- **B.** On the garage's switch, in the evening, when nobody is there.
- **C.** On your home router.
- **D.** With paper and pencil.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: in the simulator you can make mistakes and start over with no consequences.
- **B.** Even in the evening a business network has to work, for example for backups or security cameras. And you would only discover a mistake on Monday morning.
- **C.** Your home router is not a Cisco switch, and if you misconfigure it you lose your Internet connection.
- **D.** Paper and pencil are for reasoning and calculating, but a configuration has to be tried on a device, even a simulated one.

</details>

---

<a id="l02_3"></a>
## 2.3 Opening the terminal

The **terminal** (or *command prompt*, or *command line*) is a window where you type text commands and the computer answers with text. No icons, no menus: at first it looks bare, but it is the main tool of people who work with networks. You configure Cisco devices this way too, as you will see in L24.

Here is how to open it.

| System | How to open it |
| --- | --- |
| **Windows** | Press the **Windows** key, type `cmd`, and press **Enter**. The *Command Prompt* opens. (*PowerShell* is fine too, on its own or inside the *Terminal* app: the commands in this lesson work the same way. Later on, a few commands will work only in PowerShell: we will tell you each time.) |
| **macOS** | Press **Cmd + Space**, type `Terminal`, and press **Enter**. |
| **Linux** | Usually **Ctrl + Alt + T**, or look for “Terminal” in the applications menu. |

You will see a line that ends with a symbol such as `>`, `%`, or `$`, followed by a blinking cursor. This is the **prompt**: the computer is waiting for a command. In this book, the commands you type look `like this`. Type them exactly as they are and confirm with **Enter**.

> **Under the hood · Why text?** You can write a text command in a document, repeat it exactly, send it to a colleague, or run it on a hundred devices at once with a script. With mouse clicks, none of this is possible. This is also why you will use automation in Part IX: it is made of commands.

---

<a id="l02_4"></a>
## 2.4 Your first command: who am I on this network?

Every device connected to a network has an **IP address**, a kind of house number that lets the others find it. You will find out exactly what it is in Part III. For now, it is enough to know that it is made of **four numbers separated by dots**, like `192.168.1.23`, and that we can read it.

In the terminal, type the command for your system:

| System | Command |
| --- | --- |
| Windows | `ipconfig` |
| macOS | `ipconfig getifaddr en0` (if you get no answer, try `en1`) |
| Linux | `ip -4 addr` |

On Windows you will see a list similar to this one. The numbers on your PC will be different: these are just an example.

```text
Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::1c2b:9a4f:6d3e:21a7%12
   IPv4 Address. . . . . . . . . . . : 192.168.1.23
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1
```

<a id="f-l02-02"></a>
**Figure 2.2**

![Output of the ipconfig command with three lines highlighted: IPv4 address, subnet mask, and default gateway, each with a reference to the lesson that explains it.](../figure/L02/F-L02-02.svg)

The three lines to look for: your IPv4 address, the mask, and the gateway. For now you mostly need the first one.

**Watch out for the adapters.** On Windows the list can contain many adapters (network interfaces, real or virtual): a disconnected Ethernet adapter, Bluetooth, virtual adapters with names like “vEthernet” or “VirtualBox”. The right one is the adapter that also has a **Default Gateway** filled in.

On Linux you will find the address in the line that starts with `inet`, followed by a slash and a number, for example `inet 192.168.1.23/24`. **Skip the `lo` block**: it is the loopback (`127.0.0.1`), which we will talk about shortly, not your network interface card (NIC). On macOS the command answers with just the address.

Don't worry about the other lines: we will learn to read them one at a time. Today we only need to find our own address.

<a id="a-l02-01"></a>
**Activity · A-L02-01** · your address

1. Open the terminal and type the command for your system.
2. Find your IPv4 address and write it in your study log, with the date and the place (“home, Wi-Fi”).
3. If you can, repeat this from another place (the office, a library, your phone's hotspot) and compare: has the address changed?

<details>
<summary>What to expect</summary>

At home you will most likely find an address that starts with `192.168.`, with `10.`, or with something from `172.16.` to `172.31.` (for example, on some phone hotspots). When you change networks, your address usually changes too: the network you join is the one that assigns it, as you will find out in L43. If you find an address that starts with `169.254.`, your computer did not receive an address from the network: we talk about this in L14. If the command finds nothing, check that you are connected and, on macOS, try `en1`.

</details>

<a id="q-l02-02"></a>
**Stop and try · Q-L02-02** · *single choice*

On Windows, which line in the output of `ipconfig` contains the address by which your PC is known on the network?

- **A.** Subnet Mask
- **B.** Default Gateway
- **C.** IPv4 Address
- **D.** Connection-specific DNS Suffix

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The subnet mask tells you how large the network is (L13), not who you are.
- **B.** The gateway is the address of *another* device, the one that leads out of your network.
- **C.** Correct.
- **D.** The DNS suffix has to do with names (L44), and it is often empty.

</details>

---

<a id="l02_5"></a>
## 2.5 `ping`: “are you there?”

The second command is the one that people who work with networks use most of all. It is called **ping**, like the sound of a sonar. Your computer sends a small message to an address and asks: “Are you there? Answer me”. If someone answers at the other end, you know that the message got there and back, and how long it took.

Let's try it, in three steps.

**Step 1. Ping yourself.**

| System | Command |
| --- | --- |
| Windows | `ping 127.0.0.1` |
| macOS and Linux | `ping -c 4 127.0.0.1` |

On macOS and Linux, without `-c 4` the ping goes on forever: you stop it with **Ctrl + C**. Windows sends four messages and stops by itself.

On Windows you will see something like this:

```text
Pinging 127.0.0.1 with 32 bytes of data:
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128

Ping statistics for 127.0.0.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

For now, ignore `bytes=` and `TTL=`: you will understand them later (TTL in L21).

And now the answer to **P-L02-01**: it is **C**. The address `127.0.0.1` is special: it is called the **loopback** address and it means “myself”. A message sent there never leaves the computer: the computer itself sends it and receives it, with or without a cable. That is why the reply arrives even with the Wi-Fi off, and in less than a millisecond. So what is it for? It checks that the computer's network software works. If even this ping failed, the problem would be in the computer, not in the network. If you answered **A**, you thought that every ping has to go through a cable; **B** and **D** imagine a journey that never actually takes place.

**Step 2. Ping your gateway.** The gateway is the device that connects your network to the rest of the world: at home, usually your Internet router. On Windows you found it with `ipconfig`, in the “Default Gateway” line. On macOS, type `route -n get default` and read the `gateway:` line. On Linux, type `ip route` and read the line that starts with `default`: the address after `via` is the gateway. Type `ping` followed by that address, for example `ping 192.168.1.1`.

**Step 3. Ping a website.** Try `ping www.cisco.com` (on macOS and Linux, `ping -c 4 www.cisco.com`). This time the message leaves your network and crosses the Internet.

> **Don't be alarmed if…** On Windows you may see a different name from the one you typed, for example something that ends with `akamaiedge.net`: many large sites rely on content delivery networks, and one of their servers near you is the one that replies. If the replies come from an address with colons (“:”) in it, you are using IPv6 (L18): on Windows you can type `ping -4 www.cisco.com` to stay on IPv4. If you see “Ping request could not find host”, check that you are connected and that you typed the name correctly.

<a id="f-l02-03"></a>
**Figure 2.3**

![Three pings at increasing distances: to yourself with the loopback address, to your home router, and to a site on the Internet. The response time grows with distance.](../figure/L02/F-L02-03.svg)

Three pings, three distances: to yourself (the message does not leave the PC), to the gateway (it stays in your home), to a website (it crosses the Internet). The farther it goes, the longer it takes.

**How to read the result.** There are three things to look at:

| What | Where to find it | What it tells you |
| --- | --- | --- |
| **Reply** | “Reply from …” / “bytes from …” | The message got there and came back |
| **Time** | “time=12ms” / “time=12.3 ms” | How long the round trip took, in milliseconds (ms) |
| **Loss** | “Lost = 0 (0% loss)” / “0% packet loss” | How many messages did not come back |

> **Common mistake · “The ping gets no reply, so the device is off.”** Not necessarily. Many devices and many websites **choose** not to answer pings, for security or to avoid being disturbed. Windows too, with its default settings, often does not answer pings that come from other computers. A ping that gets a reply tells you a lot; a ping that does **not** get one tells you only that you received no reply, and you have to interpret that. We will come back to this in L21 and L65.

<a id="q-l02-03"></a>
**Stop and try · Q-L02-03** · *single choice*

The ping to `127.0.0.1` gets replies, but the ping to the gateway does not. Where do you look for the problem?

- **A.** In your computer's network software, which is not working.
- **B.** Between the PC and the gateway, or in the gateway itself.
- **C.** On the Internet, in the stretch beyond the gateway.
- **D.** In the website www.cisco.com, which is down.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The loopback replies: the PC's network software works.
- **B.** Correct: the problem is somewhere between the PC and the gateway (cable, Wi-Fi) or in the gateway; or, as you saw in the box above, the gateway may simply not answer pings. You will have to check.
- **C.** The gateway comes before the Internet. If you can't reach it, the Internet has not come into play yet.
- **D.** You have not tried the website yet: the problem shows up earlier.

</details>

<a id="q-l02-04"></a>
**Stop and try · Q-L02-04** · *read an output*

Read this result and answer: how many messages came back, and how long did the slowest one take?

```text
Reply from 192.168.1.1: bytes=32 time=3ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Request timed out.
Reply from 192.168.1.1: bytes=32 time=15ms TTL=64

Ping statistics for 192.168.1.1:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
```

<details>
<summary>Feedback</summary>

**3 messages out of 4 came back** (25% loss). The slowest took **15 ms**. “Request timed out” means that no reply to that message arrived within the waiting time. An occasional loss on a Wi-Fi network is not serious; if it happens often, it is a symptom to investigate.

If you answered “4”, you counted the lines and not the replies: the third line is not a reply.

</details>

---

<a id="l02_6"></a>
## 2.6 Packet Tracer: the simulator

Here is the answer to **P-L02-02**: it is **A**. **Cisco Packet Tracer** is a free program from Cisco that lets you build virtual networks: you drag PCs, switches, routers, servers, and access points onto the screen, connect them with virtual cables, and configure them with the same commands as real devices. Then you can watch the messages travel, one by one, in slow motion. It does not check your home network (**B**). It is not a game without real commands (**C**), even if it is sometimes as much fun as one. And it does much more than draw diagrams (**D**).

It has limits, and we will look at them when they matter. It simulates many features of Cisco devices, but not all of them. For the CCNA, though, it is the right tool, and it is the one Cisco itself uses in its courses.

### Installation

The procedure may change slightly over time; at the time of writing (December 2026) it works like this:

1. Go to the official **Cisco Networking Academy** website (`netacad.com`) and create a **free account**.
2. Enroll in the free introductory course on Packet Tracer (*Getting Started with Cisco Packet Tracer*). Inside the course, or in the resources section of the site, you will find the link to download the program.
3. Choose the version for your system: **Windows**, **macOS**, or **Linux** (a package for Ubuntu).
4. Install the program like any other.
5. The first time it starts, Packet Tracer asks you to **log in** with the account you just created.

> **Common mistake · Downloading Packet Tracer from unofficial sites.** You can find “ready to use” or “unlocked” copies online. Avoid them: they may contain malware, and you don't need them, because the official one is free. Download it only from `netacad.com`.

If something does not match this description, because the site has changed or your version is newer, search for “Packet Tracer” on the Networking Academy site: the general idea stays the same.

<a id="f-l02-04"></a>
**Figure 2.4**

![Diagram of the Packet Tracer window with four areas: the workspace in the center, the device and cable selection at the bottom left, and the controls for switching from real time to simulation at the bottom right.](../figure/L02/F-L02-04.svg)

The four areas of Packet Tracer you will use right away: the workspace, the device selection, the cables, and the switch between real time and simulation.

---

<a id="l02_7"></a>
## 2.7 Your first virtual network

Let's build the simplest possible network together: two PCs connected to a switch. A **switch** is the “smart power strip” that the devices on a local network plug into. You will find out how it works in L12; today we just use it.

<a id="f-l02-05"></a>
**Figure 2.5**

![Two PCs, with addresses 192.168.1.10 and 192.168.1.11, connected to a switch.](../figure/L02/F-L02-05.svg)

The first lab: two PCs connected to a switch, each with its own address.

<a id="es-l02-01"></a>
**Worked example · ES-L02-01** · two PCs and a switch

Follow the steps in Packet Tracer. Each step describes the result you should see.

1. **The switch.** At the bottom left, choose the switch category and drag any switch into the workspace (for example, the 2960 model). “Switch0” appears.
2. **The PCs.** Choose the *End Devices* category and drag in two PCs. “PC0” and “PC1” appear.
3. **The cables.** Among the connections (the lightning bolt), choose the automatic one: Packet Tracer will pick the right cable. Click PC0, then Switch0. Do the same for PC1. Colored indicators appear at the ends of each cable, small triangles or dots depending on the version: first orange, then **green**. Green means “the link is up”. On the switch side it can take **a little over half a minute**: the switch is checking that the new link does not cause problems (you will understand this in L30). If you don't want to wait, you can press *Fast Forward Time*, at the bottom: each press moves the simulated time forward by 30 seconds. **Wait for green before you ping.**
4. **PC0's address.** Click PC0, open the **Desktop** tab, then **IP Configuration**. Type `192.168.1.10` under *IPv4 Address* and `255.255.255.0` under *Subnet Mask*. Close the window: the settings are saved.
5. **PC1's address.** Do the same: `192.168.1.11` and `255.255.255.0`.
6. **The ping.** Click PC0, the **Desktop** tab, then **Command Prompt**. A simulated terminal opens. Type `ping 192.168.1.11` and press Enter.
7. **The result.** You will see lines that say “Reply from 192.168.1.11”. Sometimes the **first** request is lost (“Request timed out”) and the other three get a reply. If all four get a reply, that's perfectly fine.
8. **Save.** Menu *File* → *Save As*, name `L02_primo_lab.pkt`, in the folder where you will keep the labs from this book. The `.pkt` files do not come with the handbook: you build them yourself, following the description of each lab, and save them with the name we suggest. You will need some of them in later lessons.

> **Under the hood · Why does the first ping sometimes get lost?** Before it sends the first message, PC0 has to find out something about PC1, by asking the whole network a preliminary question. While it waits for the answer, the first request may be lost. The mechanism is called ARP, and you will study it properly in L20: there you will also understand why, from the second ping on, everything runs smoothly.

<a id="l02_8"></a>
## 2.8 Watching a message travel

Now for the best part. Packet Tracer has a **simulation mode** in which time stops and you can follow the messages one at a time.

1. At the bottom right, switch from **Realtime** to **Simulation**. The simulation panel opens, with the event list.
2. Open PC0's Command Prompt again and run `ping 192.168.1.11`.
3. In the simulation panel, press the button to **move forward one step** (*Capture / Forward*). In the workspace you will see a small envelope move from PC0 to the switch, then from the switch to PC1, and then back. The name of the button varies a little between versions (*Capture/Forward*, *Capture then Forward*).

   You will also see **other envelopes**, which you did not send: at regular intervals the switch sends small service messages of its own (STP, CDP), and PC0's ARP question may appear before the ping. You will learn about them later. To follow only the ping, open *Edit Filters* in the simulation panel and leave only **ICMP** selected, the protocol that ping uses.
4. Click an envelope: Packet Tracer shows you what is inside, layer by layer. For now it will look like a foreign language; by the end of Part III you will be able to read almost all of it.
5. When you have finished, go back to **Realtime**.

<a id="f-l02-06"></a>
**Figure 2.6**

![A ping request leaves PC0, passes through the switch, and reaches PC1; the reply goes from PC1 back through the switch to PC0.](../figure/L02/F-L02-06.svg)

In simulation mode, the ping request goes from PC0 to the switch and on to PC1; the reply takes the reverse path.

<a id="cg-l02-01"></a>
**Guided case · CG-L02-01** · a third PC

Add a third PC to the network.

1. Drag in a PC: it becomes **____**. Connect it to the switch with the automatic cable and wait for the triangles to turn **____**.
2. Give it the address `192.168.1.12` and the mask **____**, like the others.
3. From PC2, ping PC0 (address **____**) and PC1 (address **____**).
4. Save the file.

<details>
<summary>Feedback</summary>

1. **PC2**; the triangles turn **green**.
2. Mask **255.255.255.0**.
3. PC0 is **192.168.1.10**, PC1 is **192.168.1.11**. Both pings must get replies: the first request may be lost, as you saw before. Remember to wait until PC2's indicators are green before you start them.

If a ping gets no reply at all, check that you typed the address and mask correctly in *IP Configuration*: a typing error is the most common cause. Also check that the triangles are green.

</details>

<a id="ct-l02-01"></a>
**Your turn · CT-L02-01** · PC2 changes address

Change PC2's address to `192.168.2.12`, still with the mask 255.255.255.0. **Before you try it**, write in your notebook: do you think the ping from PC2 to PC0 will work? Then try it and note the result.

<details>
<summary>Solution</summary>

**The ping does not work**, even though PC2 is connected to the same switch and the cable is green. Depending on the version, you will see “Request timed out” or an error message.

Why? With that mask, PC2 considers only the addresses that start with `192.168.2.` to be “neighbors”, and for it PC0 (`192.168.1.10`) is on another network. To reach another network you would need a router, and there isn't one here. You will understand this properly in L13. For now, keep the most important lesson in mind: **being connected to the same switch is not enough; the addresses matter too.** If you predicted that it would work, perfect: you have just made the discovery that is the reason for a whole part of this book. Set PC2 back to `192.168.1.12` and save.

</details>

<a id="q-l02-05"></a>
**Stop and try · Q-L02-05** · *single choice*

In Packet Tracer, what do the **green** triangles at the ends of a cable tell you?

- **A.** That the two devices have correct addresses.
- **B.** That the ping is certain to work.
- **C.** That the cable is the automatic type.
- **D.** That the physical link is up.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The color is about the link, not the addresses: in CT-L02-01 the triangles were green, but the ping failed.
- **B.** An active link is necessary, but it is not enough: the addresses must also be consistent with each other.
- **C.** You choose the type of cable; the color shows the state of the link.
- **D.** Correct.

</details>

---

<a id="l02_9"></a>
## 2.9 Explain it in your own words

<a id="e-l02-01"></a>
**Explain it in your own words · E-L02-01** · *open answer*

Marta asks you: “Why don't you just try things on our network? It would be quicker!” Explain to her in 3–5 lines why you use a simulator and what you do with it.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that on the garage's network a mistake would have **consequences** (the shop software down, estimates stuck);
- says that in the simulator you can **make mistakes and start over**;
- mentions what you do in the simulator: build and configure networks with simulated devices, and observe the messages.

**Example:** “If I get something wrong on your network, tomorrow morning the shop software won't work and the estimates won't print. In the simulator I build a pretend network with the same devices and the same commands. I try things, make mistakes, and start over as many times as I like, and I can even see the messages traveling. When I know exactly what to do, I'll do it at the garage, once and properly.”

</details>

---

<a id="l02_r2"></a>
## Summary

- The three labs in this book are **paper and pencil**, **your PC** (only commands that observe), and **Packet Tracer** (where you can change and break things without doing any damage).
- You open the **terminal** with `cmd` on Windows, *Terminal* on macOS, and Ctrl+Alt+T on Linux.
- `ipconfig` (Windows), `ipconfig getifaddr en0` (macOS), and `ip -4 addr` (Linux) show your **IPv4 address**.
- `ping` asks “are you there?”. Look at the **reply**, the **time**, and the **loss**. On macOS and Linux, use `-c 4` or stop it with Ctrl+C.
- `127.0.0.1` is the **loopback** address: the message does not leave the computer, and it checks the PC's network software.
- A ping **with no reply** does not prove that the destination is off: many devices choose not to answer.
- You download Packet Tracer for free, **only** from `netacad.com`, with a Networking Academy account.
- In Packet Tracer, **green** triangles = the link is up. **Simulation** mode shows the messages step by step.
- The same switch does not mean the same network: **the addresses matter too**.

---

<a id="l02_v"></a>
## 2.10 Lesson quiz

Ten questions; the last three are about Lesson 1. Answer them all, note how sure you are, and then check your answers in section 2.11.

<a id="v-l02-01"></a>
### V-L02-01 · single choice

On a Linux PC, which command shows your IPv4 address?

- **A.** `ipconfig`
- **B.** `ping 127.0.0.1`
- **C.** `ip -4 addr`
- **D.** `ipconfig getifaddr en0`

<a id="v-l02-02"></a>
### V-L02-02 · true or false, with reasons

“If the ping to `127.0.0.1` gets a reply, then my computer is connected to the Internet.”

<a id="v-l02-03"></a>
### V-L02-03 · read an output

Read the result of a ping on Linux and answer: how many messages were sent, how many came back, and what is the loss percentage?

```text
--- 192.168.1.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 1.912/2.403/3.118/0.451 ms
```

<a id="v-l02-04"></a>
### V-L02-04 · scenario

You `ping` a website and get no reply. A colleague concludes: “The site is down”. Assess this conclusion and suggest a useful check.

<a id="v-l02-05"></a>
### V-L02-05 · multiple choice (more than one correct answer)

Which of these activities are suitable for the “your PC” lab? Select all the correct answers.

- **A.** Reading your IP address.
- **B.** Pinging your gateway.
- **C.** Trying to configure the switch at your office.
- **D.** Pinging `127.0.0.1`.
- **E.** Changing the settings on your home router “to see what happens”.

<a id="v-l02-06"></a>
### V-L02-06 · put in order

Put in order the steps for building and trying out the network in ES-L02-01.

- **A.** Assign an address and mask to the PCs.
- **B.** Drag the switch and the PCs into the workspace.
- **C.** Run `ping` from the Command Prompt of one PC.
- **D.** Connect the PCs to the switch and wait for the green triangles.

<a id="v-l02-07"></a>
### V-L02-07 · find the mistake

A colleague describes their lab like this: “I connected PC0 (`192.168.1.10`, mask 255.255.255.0) and PC1 (`192.168.10.11`, mask 255.255.255.0) to the same switch, the cables are green, but the ping doesn't work. The switch must be broken”. Where is the mistake most likely to be?

<a id="v-l02-08"></a>
### V-L02-08 · review L01 · single choice

Which of these habits takes advantage of the **spacing effect**?

- **A.** Reviewing your cards after 1, 3, 7, and 14 days.
- **B.** Doing 20 identical exercises in a row.
- **C.** Rereading the lesson as soon as you finish it.
- **D.** Studying for three hours the night before the quiz.

<a id="v-l02-09"></a>
### V-L02-09 · review L01 · single choice

A week ago, in the L01 quiz, you got V-L01-04 wrong and then read the solution. What is the best thing to do with that question today?

- **A.** Reread the explained solution.
- **B.** Skip it: you have already seen the solution.
- **C.** Copy the solution into your notebook three times.
- **D.** Do it again with the book closed, then check.

<a id="v-l02-10"></a>
### V-L02-10 · review L01 · open answer

Before the ping in CT-L02-01, we asked you to write down a prediction. Which principle from L01 were we applying, and why does it help even if the prediction was wrong?

---

<a id="l02_s"></a>
## 2.11 Explained solutions

<a id="s-v-l02-01"></a>
### Solution V-L02-01

**Correct answer: C.**

- **A.** `ipconfig` is the Windows command.
- **B.** `ping 127.0.0.1` checks the network software, but does not show your address.
- **C.** Correct.
- **D.** This is the command for macOS.

<a id="s-v-l02-02"></a>
### Solution V-L02-02

**False.** `127.0.0.1` is the **loopback** address: the message does not leave the computer. The reply proves only that the PC's network software works; it says nothing about the link, the gateway, or the Internet. To check those, you need a ping to the gateway and one to the outside. Reread [2.5](#l02_5).

<a id="s-v-l02-03"></a>
### Solution V-L02-03

**4 sent, 4 came back, 0% loss.** The last line gives the round-trip times: minimum, average, and maximum (about 1.9, 2.4, and 3.1 ms) and how much they vary. You did not need it to answer, but it is useful to know where to find it.

<a id="s-v-l02-04"></a>
### Solution V-L02-04

The conclusion is **not proven**. Many websites choose not to answer pings. The problem could also be on your side of the path: your link, your gateway, or your Internet connection.

**Useful checks:**
- try to open the site in a browser: if it opens, the site is up and simply does not answer pings;
- ping your gateway and another site, to find out whether the problem is on your side or on that site's side.

A good answer suggests at least one check that **distinguishes** between the possible explanations.

<a id="s-v-l02-05"></a>
### Solution V-L02-05

**Correct answers: A, B, D.**

- **A.** Correct: this is a command that observes.
- **B.** Correct: pinging your gateway is harmless and useful.
- **C.** The office network is not your lab: you try out configurations in the simulator.
- **D.** Correct.
- **E.** Changing your home router's settings “to see what happens” can leave you without the Internet. You make changes in Packet Tracer.

<a id="s-v-l02-06"></a>
### Solution V-L02-06

**Correct order: B, D, A, C** (**B, A, D, C** is fine too). You can assign the addresses (A) before or after you connect the cables (D). But you must first drag the devices into the workspace (B), and the ping always comes last (C), when everything is ready.

<a id="s-v-l02-07"></a>
### Solution V-L02-07

The mistake is almost certainly in the **addresses**: PC0 is `192.168.1.10` and PC1 is `192.168.10.11`. With that mask, the two PCs consider themselves to be on different networks (`192.168.1.` and `192.168.10.`), just as in CT-L02-01. It is probably a typing error: the intended address was `192.168.1.11`. The switch has nothing to do with it: the green cables tell you that the link is up.

<a id="s-v-l02-08"></a>
### Solution V-L02-08

**Correct answer: A.**

- **A.** Correct: reviews spread out at increasing intervals.
- **B.** This is the opposite of **mixing**, and it has nothing to do with spacing.
- **C.** Rereading right away is recognition, not spacing.
- **D.** This is *cramming*, everything packed into one evening: the opposite of spacing.

If you got stuck, reread [1.6 in L01](L01_come_usare_il_libro.md#l01_6).

<a id="s-v-l02-09"></a>
### Solution V-L02-09

**Correct answer: D.**

- **A.** Rereading the solution is recognition: it will seem clear, but you don't know whether you could answer on your own.
- **B.** Having seen the solution does not mean knowing it: this is the recognition trap.
- **C.** Copying keeps your eyes on the text: it does not force you to remember.
- **D.** Correct: this is recall, several days later. It is exactly the new attempt that you note in your study log.

If you got stuck, reread [1.5](L01_come_usare_il_libro.md#l01_5) and [1.7](L01_come_usare_il_libro.md#l01_7) in L01.

<a id="s-v-l02-10"></a>
### Solution V-L02-10

It is the principle of **prediction**: answering before you have the answer. It helps even when the prediction is wrong, because you then look at the result *searching* for the answer and **compare** it with your own idea: that comparison (“I thought it would work, but it didn't: why?”) is what makes it stick. A good answer also mentions how the prediction makes you curious about the explanation in L13.

---

<a id="l02_k"></a>
## 2.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L02-01 | What are the three labs in this book? | Paper and pencil, your PC (only commands that observe), Packet Tracer |
| K-L02-02 | Which command shows your IP address on Windows, macOS, and Linux? | `ipconfig`; `ipconfig getifaddr en0`; `ip -4 addr` |
| K-L02-03 | What does a ping ask? | “Are you there?”: it sends a message and waits for the reply, measuring the time |
| K-L02-04 | What is 127.0.0.1? | The loopback address: “myself”. The message does not leave the computer |
| K-L02-05 | Three things to read in the result of a ping? | Reply, time (ms), loss (%) |
| K-L02-06 | Does a ping with no reply prove that the destination is off? | No: many devices choose not to answer, or the problem is along the path |
| K-L02-07 | In Packet Tracer, what do the green triangles show? | That the physical link is up (not that the addresses are right) |
| K-L02-08 | Where do you download Packet Tracer from? | Only from netacad.com, with a free Networking Academy account |

---

<a id="l02_f"></a>
## Lesson sources

- Cisco Networking Academy, *Resource Hub* (<https://www.netacad.com/resources/lab-downloads>) and *Cisco Packet Tracer Download and Installation Instructions* (2026): Packet Tracer 9.2.0 for Windows 11, macOS 12 or later, and Ubuntu 22.04, 24.04, and 26.04; you must log in with your account to download it and the first time you start it. Accessed December 22, 2026.
- Cisco Networking Academy, *Cisco Packet Tracer*, <https://www.netacad.com/learning-collections/cisco-packet-tracer?courseLang=en-US>: free program and introductory course.
- Cisco Networking Academy, Packet Tracer online help, frequently asked questions, <https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm>: the STP wait, and messages that routers and switches send on their own.
- Cisco Networking Academy, Packet Tracer online help, *Realtime Mode*, <https://tutorials.ptnetacad.net/help/default/mode_realtime.htm>: *Fast Forward Time*.
- J. Postel, *Internet Control Message Protocol*, RFC 792, 1981: the Echo Request and Echo Reply messages used by ping.
- *Special-Purpose IP Address Registries*, RFC 6890, 2013: 127.0.0.0/8 as the loopback block.
- Microsoft, documentation for the `ipconfig` and `ping` commands; manual pages `ip(8)` and `ping(8)` for Linux; `ipconfig(8)` for macOS; `ipconfig(8)` for macOS (source code published by Apple):.

The outputs are examples made for this lesson: the addresses, times, and adapter names on your computer will be different.

---

[← Lesson 1 · How to use this book (and how learning really works)](L01_come_usare_il_libro.md) · [Contents](../README.md#contents) · [Lesson 3 · What a network is →](L03_che_cos_e_una_rete.md)
